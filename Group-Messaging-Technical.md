# Group Messaging — Technical Details

See [Group Messaging](https://github.com/aibo-cora/occulta/wiki/Group-Messaging) for the non-technical overview.

---

## Wire Format

### New Bundle Mode

```swift
case group
```

Old builds decode `.group` as `.unsupported` → `BundleError.unsupportedMode` → "requires a newer version of Occulta."

### OccultaBundle (top level)

```
OccultaBundle
├── version
├── secrecy
│   ├── mode = .group
│   ├── ephemeralPublicKey      // Data() — empty; per-recipient ephemeral lives in Recipient
│   └── prekeyID               // nil
├── ciphertext                  // AES-GCM(SealedPayload, sessionKey)
├── fingerprintNonce
├── senderFingerprint
└── group: GroupEnvelope?       // nil for all single-recipient bundles
```

### GroupEnvelope

```
GroupEnvelope
├── version: UInt8              // envelope format version; 1 = trial-decryption slot-finding
├── blind: Data                 // HMAC-SHA256(key: groupID.rawBytes, msg: blindNonce) — fresh per bundle
├── blindNonce: Data            // 16 random bytes
└── recipients: [Recipient]     // one entry per member in the active layer at send time
```

`blind` carries no stable group identifier. The actual `groupID` lives only inside the AES-GCM-encrypted `SealedPayload`. A passive observer cannot correlate bundles with a stored `Group` record or across transports without the local DB key.

### Recipient

```
Recipient
├── secrecyContext: SecrecyContext
│   ├── mode                   // .forwardSecret or .longTermFallback
│   ├── ephemeralPublicKey     // sender's ephemeral P-256 public key for this recipient
│   └── prekeyID               // UUID of consumed prekey, or nil on longTermFallback
└── wrappedPayload: Data        // AES-GCM(RecipientPayload, wrappingKey, AAD: blind)
```

```
RecipientPayload
├── sessionKey: Data            // 32 bytes — decrypts the shared ciphertext
└── prekeyBatch: PrekeySyncBatch?
```

No cleartext identity hint in any recipient slot. The receiver finds their slot by trial-decryption — an observer with a target's public key cannot confirm membership without deriving a valid wrapping key.

ML-KEM shared secrets are never transmitted on the wire — they are retrieved from the stored contact record at wrap time.

### Additional Authenticated Data

**Outer ciphertext:**
```
"v4".utf8 || JSON(.sortedKeys, SecrecyContext{mode:.group, ephemeralPublicKey:Data(), prekeyID:nil}) || blind
```

**Per-recipient `wrappedPayload`:**
```
blind
```

Binds the session key and prekey batch to this specific bundle's blind. A compromised wrapping key cannot substitute a session key from a different bundle — `blind` differs per send.

---

## Crypto Flows

### Encrypt

1. Generate random 256-bit `sessionKey`
2. Generate `blindNonce` (16 random bytes); compute `blind = HMAC-SHA256(key: groupID.rawBytes, msg: blindNonce)`
3. Encode `SealedPayload` (message + `groupID` inside; `prekeyBatch = nil`)
4. `AES.GCM.seal(payload, using: sessionKey, authenticating: outerAAD)` → `ciphertext`
5. For each member in the active layer:
   - If prekey available: generate ephemeral P-256 keypair, derive `wrappingKey` via ECDH + ML-KEM, consume prekey, set `mode = .forwardSecret`
   - If no prekey: derive `wrappingKey` via long-term identity ECDH + ML-KEM, set `mode = .longTermFallback`
   - Build `RecipientPayload(sessionKey:, prekeyBatch: batchIfNeeded(for:))`
   - `AES.GCM.seal(RecipientPayload, using: wrappingKey, authenticating: blind)` → `wrappedPayload`
   - Assemble `Recipient(secrecyContext, wrappedPayload)`
6. Assemble `GroupEnvelope(version: 1, blind, blindNonce, recipients)`, attach to bundle, serialize

### Decrypt

1. Decode bundle — `group != nil` → take group path; check `GroupEnvelope.version == 1`, else reject
2. For each `Recipient` entry (trial-decryption):
   - Derive candidate `wrappingKey` from `secrecyContext.mode` (`.forwardSecret` or `.longTermFallback` path)
   - Attempt `AES.GCM.open(wrappedPayload, authenticating: blind)` — first success is our slot
3. If no slot opened → throw `GroupDecryptError.recipientSlotNotFound`
4. Decode `RecipientPayload` from the opened bytes
5. If `RecipientPayload.prekeyBatch != nil` → store batch for the sender
6. `AES.GCM.open(ciphertext, authenticating: outerAAD, using: sessionKey)` → `SealedPayload`
7. Read `SealedPayload.groupID` — if nil, throw `GroupDecryptError.missingGroupID`
8. Verify `SealedPayload.senderProof == HMAC-SHA256(key: sessionKey, msg: senderPublicKey)`

---

## SwiftData — Group Entity

```swift
@Model Group
├── encryptedID: Data?           // UUID, encrypted
├── encryptedName: Data?         // display name
├── realMemberSlots: [Data]      // always 32 entries — real layer members + random filler
├── duressMemberSlots: [Data]    // always 32 entries — duress layer members + random filler
└── encryptedCreatedAt: Data?    // second-precision TimeInterval
```

All fields encrypted under the local DB key. `persistentModelID` is the only plaintext identifier and reveals nothing about the group.

### Fixed-Slot Model

Each array always contains exactly 32 entries. Real member slots hold `AES-GCM(padded contactIdentifier)` — identifiers are zero-padded to 128 bytes before encryption, producing a fixed 156-byte ciphertext (12-byte nonce + 128-byte data + 16-byte tag). Unused slots hold 156 cryptographically random bytes, indistinguishable in size and appearance.

On every add or remove, both arrays are fully recomputed with fresh nonces. A database diff between any two snapshots shows all 64 entries changed — no slot position, no modified entry, no touched array is identifiable.

`currentDepth == 0` reads/writes `realMemberSlots`. `currentDepth > 0` reads/writes `duressMemberSlots`.

---

## Version Gating

A contact can be added to a group only if their `maxBundleVersion` reflects app version ≥ 1.9.0:

```swift
resolveTargetVersion(for: contact) >= .groupCapable
```

Version is proven by receipt, not self-reported. A contact who has never sent a bundle has `maxBundleVersion == nil` and cannot be added.

---

## Forensic Trace Properties

- No plaintext fields on any group record
- Two fixed-size arrays (32 × 156 bytes each) per group — member count in either layer is not derivable without the local DB key
- Full recompute with fresh nonces on every write — no diff attack can identify which slot changed
- `GroupEnvelope.blind` is per-bundle and derived from `groupID` via HMAC — bundles for the same group produce distinct values across sends; an interceptor cannot cluster them without knowing `groupID`, which is only inside the encrypted payload
- `encryptedCreatedAt` stored at second precision — millisecond correlation attacks not possible
- Hard deletion only — no tombstones
- **Accepted:** bundle recipient count (N) and bundle size are visible to anyone holding the bundle — inherent to the one-bundle design
