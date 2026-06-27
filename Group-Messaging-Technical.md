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
├── id: UUID                    // stable group identifier — cleartext, included in outer AAD
└── recipients: [Recipient]     // one entry per member in the active layer at send time
```

### Recipient

```
Recipient
├── fingerprint: Data           // SHA-256(recipientPubKey || fingerprintNonce)
├── fingerprintNonce: Data      // 16 random bytes
├── secrecyContext: SecrecyContext
│   ├── mode                   // .forwardSecret or .longTermFallback
│   ├── ephemeralPublicKey     // sender's ephemeral P-256 public key for this recipient
│   └── prekeyID               // UUID of consumed prekey, or nil on longTermFallback
└── wrappedPayload: Data        // AES-GCM(RecipientPayload, wrappingKey, AAD: groupID || fingerprint)
```

```
RecipientPayload
├── sessionKey: Data            // 32 bytes — decrypts the shared ciphertext
└── prekeyBatch: PrekeySyncBatch?
```

ML-KEM shared secrets are never transmitted on the wire — they are retrieved from the stored contact record at wrap time.

### Additional Authenticated Data

**Outer ciphertext:**
```
version.rawValue || JSON(secrecy) || groupID.uuidString
```

**Per-recipient `wrappedPayload`:**
```
groupID.uuidString || recipientFingerprint
```

Binds the session key and prekey batch to this group and this specific recipient. Prevents a compromised wrapping key from substituting a session key for a different recipient or group.

---

## Crypto Flows

### Encrypt

1. Generate random 256-bit `sessionKey`
2. Encode `SealedPayload` (`prekeyBatch = nil`)
3. `AES.GCM.seal(payload, using: sessionKey, authenticating: outerAAD)` → `ciphertext`
4. For each member in the active layer:
   - `fingerprintNonce = SecrecyContext.generateNonce()`
   - `fingerprint = SHA-256(recipientPubKey || fingerprintNonce)`
   - If prekey available: generate ephemeral P-256 keypair, derive `wrappingKey` via ECDH + ML-KEM, consume prekey, set `mode = .forwardSecret`
   - If no prekey: derive `wrappingKey` via long-term identity ECDH + ML-KEM, set `mode = .longTermFallback`
   - Build `RecipientPayload(sessionKey:, prekeyBatch: batchIfNeeded(for:))`
   - `AES.GCM.seal(RecipientPayload, using: wrappingKey, authenticating: recipientAAD)` → `wrappedPayload`
5. Assemble `GroupEnvelope`, attach to bundle, serialize

### Decrypt

1. Decode bundle — `group != nil` → take group path
2. Find `Recipient` where `fingerprint` matches own public key
3. Read `Recipient.secrecyContext.mode`:
   - `.forwardSecret` → derive `wrappingKey` via ephemeral ECDH + ML-KEM using stored prekey (consumed)
   - `.longTermFallback` → derive `wrappingKey` via long-term identity ECDH + ML-KEM
4. `AES.GCM.open(wrappedPayload, authenticating: recipientAAD)` → `RecipientPayload`
5. If `RecipientPayload.prekeyBatch != nil` → store batch for the sender
6. `AES.GCM.open(ciphertext, authenticating: outerAAD, using: sessionKey)` → `SealedPayload`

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

Each array always contains exactly 32 entries. Real member slots hold `AES-GCM(contactIdentifier)` — UUID strings produce a fixed 64-byte ciphertext. Unused slots hold 64 cryptographically random bytes, indistinguishable in size and appearance.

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
- Two fixed-size arrays (32 × 64 bytes each) per group — member count in either layer is not derivable without the local DB key
- Full recompute with fresh nonces on every write — no diff attack can identify which slot changed
- Group UUID stored encrypted — cannot be correlated with the cleartext `GroupEnvelope.id` in an intercepted bundle without the local DB key
- `encryptedCreatedAt` stored at second precision — millisecond correlation attacks not possible
- Hard deletion only — no tombstones
- **Accepted:** bundle recipient count (N) and bundle size are visible to anyone holding the bundle — inherent to the one-bundle design
- **Accepted:** `groupID` is a stable cleartext traffic correlation vector — an interceptor collecting multiple bundles can cluster them by group. Rotating group ID per send would break AAD binding.
