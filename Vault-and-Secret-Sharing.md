# Vault & Secret Sharing

Occulta Vault stores encrypted entries (label + content). Each entry has its own randomly generated **per-entry key (PEK)** — the vault master key only wraps the PEK, not the content directly. A backup file, sealed under a separate **backup key**, protects against losing the phone. The backup key is split among people you choose, your trustees.

---

## Encryption Model

```
vault key (SE-derived)
  └── encryptedEntryKey  →  per-entry key (PEK, 32 random bytes)
        ├── encryptedLabel    (AES-GCM, AAD = entry.aad())
        └── encryptedContent  (AES-GCM, AAD = entry.aad())
```

---

## Backup File and Backup Key

```
backup key  = 32 random bytes, stored sealed under the vault key
.occbak     = AES-GCM(all entries of this layer, key: backup key)
pieces      = Shamir split of the backup key, one per trustee
```

Trustees hold pieces of the key and never the file. The file alone can't be read, and neither can the pieces. Someone needs both, so keep the file away from your trustees.

Each Secure Mode layer has its own backup key. Removing a trustee makes a new key, and a trustee whose identity key changes is sent a new piece automatically.

---

## Shamir's Secret Sharing

The backup key is split using SSS over GF(2⁸) (Lagrange interpolation, field polynomial 0x11B). Any k of the n pieces give the key back. Fewer than k say nothing about it, however much computing power someone has.

Pieces from different splits don't combine: the result fails to open the file.

Up to 1.10.3 each entry's own key could also be split. That was retired in 1.11.0. On a new phone the entry itself is missing, so having its key back didn't help.

---

## Shard Signing

Each shard is wrapped in a `SignedAttribute(category: .shard)` signed by the owner's SE identity key. The v2 signing payload binds:

```
"occulta-signed-attribute-v2" ∥ attrID ∥ "shard" ∥ entryID
∥ createdAt UInt64 BE ∥ expiry flag ∥ shardBytes
```

For a backup piece, `entryID` is the ID of that distribution, so a piece of an old backup key isn't accepted for a new one. `createdAt`/`expiresAt` in the payload prevent a trustee from extending validity by editing stored JSON — any modification invalidates the ECDSA signature.

On a new device the owner's SE key is gone; signature verification is skipped. GCM authentication on reconstruction substitutes as the integrity check.

---

## Shard Delivery

Pieces travel inside ordinary messages, sealed to a one-time prekey and with **ML-KEM always required**. If no one-time key is left for that trustee, the piece waits for a later message. A contact paired without ML-KEM can't be chosen as a trustee, and neither can someone you know only through an introduction card.

A piece is worth recording for years, so it is never sent under protection a future quantum computer could break.

---

## What a Trustee Stores

A trustee stores a `CustodyShard` row containing only:
- A random per-row `id` (plaintext SwiftData key).
- An `encryptedPayload` blob — AES-GCM seal of `{ ownerKeyFingerprint, ownerContactIdentifier, signedAttribute }` under the shard custody key, AAD = `id`.

No plaintext column links a shard to a specific contact. Cold-disk forensics learns "N shards stored" — nothing about ownership, timing, or which entries are covered.

---

## Custody Keys

A Secure Enclave key of its own (tag `shard.custody.occulta`, no Face ID) is used only for backup pieces. Two keys are derived from it:

| Key | HKDF info, iOS 26+ | Below iOS 26 | Seals |
|---|---|---|---|
| Custody key | `Occulta-v2-shard-custody-pq-2026` | `Occulta-v2-shard-custody-2026` | Pieces you hold for others |
| Restore key | `Occulta-v2-restore-buffer-pq-2026` | `Occulta-v2-restore-buffer-2026` | Your own pieces as they return |

There is no Face ID on them so that a piece can be stored as soon as it arrives. How they are derived: [Keys](Keys#2-keys-that-seal-data-on-the-phone).

---

## Restoring on a New Phone

1. Pair with your trustees again in person. Their phones notice that your key changed and return your pieces with their next message.
2. The pieces are kept sealed under the restore key. Only pieces from trustees visible at the current Secure Mode layer count.
3. Choose Restore from Backup in the Vault tab and open the `.occbak` file. It is one attempt, and the file is not kept.
4. The pieces are combined, and the whole backup is checked before anything is written. If a piece is damaged, other combinations are tried.
5. The entries are sealed again under the new phone's vault key.

A new phone can't check the pieces' signatures, because the key that made them stayed on the old phone. The backup file itself is the check: it opens only with the right key.

---

## Threat Model

| Threat | Defence |
|--------|---------|
| < k shards | Information-theoretically zero leakage |
| Pieces of an old backup key | The file doesn't open |
| Tampered shard | ECDSA fails (normal); GCM fails on new device |
| Pieces of different splits mixed | The file doesn't open |
| HNDL (quantum adversary archives bundles) | Mandatory ML-KEM-1024 in session key |
| Trustee device loss | Owner detects fingerprint change → marks shard `.lost`; UI prompts redistribution |

---

## Recovery Status

The Vault tab shows where your backup stands:

- **Trustees:** how many have confirmed their piece and how many you need, for example "1 of 3 trustees confirmed · 2 needed". Export opens once enough have confirmed.
- **Backup out of date:** entries were added since the last export, the backup key changed (the old file can no longer be restored), or the trustees changed. Each leads to the export screen.
