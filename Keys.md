# Keys

Every key Occulta uses, as of version **2.0.5**: what it protects, how it is made, where it is kept and when it goes. The last section lists what 2.1.0 adds.

The other pages explain the protocols these keys belong to. This page is the inventory.

---

## Terms

| Term | Meaning |
|---|---|
| Secure Enclave | The separate security chip in the iPhone. A key made in it can be used through it, but its private part can't be read out. |
| P-256 | The elliptic curve used for key agreement and signatures. |
| ECDH | Two P-256 keys combined into one shared secret. |
| ML-KEM-1024 | The quantum-resistant way to agree on a secret. Needs iOS 26. |
| HKDF | The function that turns a secret into a key. Its *label* (`info`) keeps keys made for different purposes from ever being equal. |
| AES-GCM | The cipher that seals data. Opening fails if a single byte was changed. |
| Key blob | A Secure Enclave key in wrapped form. It works only on the phone that made it. |
| Tier secret | 32 random bytes kept in the Keychain and mixed into every key of the same protection level. |

All Keychain items below are `WhenUnlockedThisDeviceOnly`: readable only while the phone is unlocked, never in a backup and never synced.

---

## 1. Long-term keys on the phone

### Secure Enclave keys

| Key | Tag | Used for | Face ID or passcode |
|---|---|---|---|
| Identity key (P-256) | `master.key.privacy.turtles.are.cute` | Who you are to your contacts. Signs identity challenges, message sender proofs and backup pieces, and takes part in key agreement. | No |
| Local database key (P-256) | `local.db.se.key.occulta` | Enclave part of the local database key and the compose staging key. | No |
| Vault key (P-256) | `vault.key.occulta.v1` | Enclave part of the vault key. | **Yes** |
| Custody key (P-256) | `shard.custody.occulta` | Enclave part of the custody key and the restore key. | No |
| PIN key (P-256) | `app.layer.key.occulta.v1` | PIN verifiers. | No |
| Share staging key (P-256) | `share.index.se.key.occulta` | Files handed over by the share extension. Lives in the group shared by the app and its extension. | No |

The share staging key keeps "index" in its name from an earlier use. Renaming it would make the existing key unreachable.

### Keychain items

| Item | Account | What it is |
|---|---|---|
| Tier secret, device unlock | `local.db.random.key.occulta` | 32 random bytes, mixed into the local database, compose staging, custody, restore and PIN wrap keys |
| Tier secret, vault | `vault.random.key.occulta` | 32 random bytes, mixed into the vault key. Read only after Face ID or the passcode |
| Tier secret, share staging | `share.staging.random.key.occulta` | 32 random bytes, mixed into the share staging key |
| Post-quantum records | `local.db.pq.key.occulta`, `vault.pq.key.occulta`, `share.staging.pq.key.occulta` | On iOS 26+, the blob of an Enclave ML-KEM-1024 key and the ciphertext it opens. One record per tier |

---

## 2. Keys that seal data on the phone

None of these is stored. Each is worked out when needed, all in the same way:

```
t  = ECDH(the Enclave key, P)       done inside the Secure Enclave
ss = ML-KEM-1024 secret             from the tier's record, iOS 26+ only
r  = the tier secret                from the Keychain

iOS 26+:       HKDF-SHA256(t || ss || r,  salt: the Enclave key's public key,  info: label || SHA-256(ML-KEM ciphertext))
below iOS 26:  HKDF-SHA256(t || r,        salt: the Enclave key's public key,  info: label)
```

`P` is a fixed point on the curve whose private key nobody knows. It is found by hashing the text `Occulta-NUMS-P256-v1`, so anyone can check that it wasn't chosen to hide a backdoor.

| Key | Enclave key | Label, iOS 26+ | Label, below iOS 26 | Seals |
|---|---|---|---|---|
| Local database key | Local database | `Occulta-v3-local-db-pq-2026` | `Occulta-v3-local-db-2026` | Contacts, groups, drafts, prekey records, exchange secrets, Secure Mode settings |
| Compose staging key | Local database | `Occulta-v2-compose-staging-pq-2026` | `Occulta-v2-compose-staging-2026` | Attachments of a draft to a group, and files to or from someone whose key you don't hold, such as an introduction card contact |
| Vault key | Vault | `Occulta-v2-vault-pq-2026` | `Occulta-v2-vault-2026` | Each vault entry's own key, and the backup key |
| Custody key | Custody | `Occulta-v2-shard-custody-pq-2026` | `Occulta-v2-shard-custody-2026` | Backup pieces you hold for other people |
| Restore key | Custody | `Occulta-v2-restore-buffer-pq-2026` | `Occulta-v2-restore-buffer-2026` | Your own pieces as trustees return them |
| PIN wrap key | PIN | `Occulta-v2-secure-mode-pin-wrap-pq-2026` | `Occulta-v2-secure-mode-pin-wrap-2026` | The outer seal of every PIN verifier |
| Share staging key | Share staging | `Occulta-v2-share-staging-pq-2026` | `Occulta-v2-share-staging-2026` | Files waiting to pass from the share sheet to the app |

### Keys made from those

| Key | Made from | Label | Used for |
|---|---|---|---|
| Vault entry key | 32 random bytes per entry | none | One entry's label and content. Stored sealed under the vault key |
| Attachment base key | ECDH between your identity key and the contact's public key | `Occulta-v2-attachment-base-2026` | Attachments of a draft to that contact, and files received from them while their message is open. Never leaves the phone |
| File key | An attachment base, compose staging or share session key, with a random salt per file | `Occulta-v1-file-key-2025` | One attachment file |
| Share session key | The share staging key, with the session's ID | `Occulta-v1-share-session-2026` | One share, so a file can't be moved into another. A share not picked up goes stale after an hour |
| PIN check key | The PIN key's inner key and the PIN | `Occulta-v1-secure-mode-pin-2026` for the inner key | Opens the inner seal of a PIN verifier. A PIN is never stored |

---

## 3. Keys for each contact

Kept in the contact's sealed record. The Secure Enclave ones are blobs there and not Keychain items, so the Keychain doesn't show how many contacts or pairings exist.

| Key | Made | Used for | Goes when |
|---|---|---|---|
| The contact's public identity key | By their phone | Key agreement, checking their signatures | You revoke the key or delete the contact |
| Exchange ML-KEM secrets (two, 32 bytes each) | At the exchange, iOS 26+ on both phones | Mixed into every message key with that contact | As above |
| Pair agreement key (P-256, Enclave) | At the exchange, since 2.0.1 | Long-term message key and routing key, for this contact only | As above |
| Pair signing keys (P-256 and, on iOS 26+, ML-DSA-87, Enclave) | At the exchange, since 2.0.1 | Reserved: made and exchanged, nothing signs with them yet | As above |
| Routing key (32 bytes) | At the exchange, since 2.0.1 | Finding which contact a message is from, and binding it to that pairing | As above |
| One-time prekeys (P-256, Enclave), 15 a batch | At the exchange, then as they run low | Forward secrecy: one message each | The moment one opens a message |
| Last-resort prekey (P-256, Enclave), 1 a batch | With each batch | Messages after the one-time keys run out | 30 days after the contact moves to a newer batch |

Prekeys made before 2.0.0 are Keychain items named `prekey.<contactID>.<uuid>`. They are deleted 30 days after the contact first uses a newer one.

### Routing key

```
HKDF-SHA256(pair ECDH || identity ECDH || ML-KEM secrets,
            salt: the two pair keys XORed,
            info: "Occulta-v2-routing-key-committed-2026" || shape || both nonces || exchange transcript)
```

Three uses, each with its own label:

| Label | Use |
|---|---|
| `occulta-pairing-routing-tag-v1` | A tag on each message, different every time, that only the two phones can recognise |
| `occulta-pairing-proof-v1` | Proof of the sender, which no other member of a group can make |
| `occulta-pairing-bind-v1` | Mixed into the message key, so a message opens only for the pairing it was sealed to |

---

## 4. Keys for one exchange

They exist only while two phones are pairing.

| Key or value | Used for |
|---|---|
| ML-KEM-1024 key (Enclave) | Agreeing on the two ML-KEM secrets. Released once they are made |
| Nonce, 16 random bytes on each phone | Makes the words different every time. Each phone first sends a hash of its nonce (`occulta-exchange-commit-v1`) and shows the nonce last, so nobody in the middle can pick values that make the words match |
| Transcript | A hash of every message of the exchange (`occulta-exchange-transcript-v1`) |
| Words key, `Occulta-v2-exchange-words-committed-2026` | Turned into the five words you read to each other. It says nothing about any other key |

---

## 5. Keys for one message

Each message has a random 32-byte **session key** that seals its content. For each recipient, the session key is sealed under a **slot key** only that recipient can work out.

| Slot key | Made from | Label |
|---|---|---|
| Forward secret, with ML-KEM | ECDH(throwaway key, prekey) and the exchange's ML-KEM secrets | `Occulta-v2-hybrid-pq-fs-transport-2026` |
| Forward secret, without | ECDH(throwaway key, prekey) | `Occulta-v1-transport-2025` |
| Long-term, pair keys, with ML-KEM | ECDH(pair keys) and the ML-KEM secrets | `Occulta-v2-pairwise-hybrid-transport-2026` |
| Long-term, pair keys, without | ECDH(pair keys) | `Occulta-v1-pairwise-transport-2026` |
| Long-term, contact paired before 2.0.1, with ML-KEM | ECDH(identity keys) and the ML-KEM secrets | `Occulta-v2-hybrid-pq-transport-2026` |
| Long-term, contact paired before 2.0.1, without | ECDH(identity keys) | `Occulta-v1-transport-2025` |

Also per message:

- **Throwaway key** (P-256, in memory only): the sender's half of a forward-secret slot key. Dropped once the message is sealed.
- **Stream key** (`occulta-body-stream-v1`): made from the session key, seals a large message in chunks so a big video never has to fit in memory.

No message key is stored on either side.

---

## 6. Introduction card keys

Made for one card and kept as blobs in that contact's sealed record. Needs iOS 26.

| Key | Used for |
|---|---|
| Card agreement key (P-256, Enclave) | Key agreement for the card's conversation |
| Card signing key (P-256, Enclave) | Signs the card (`Occulta-introduction-card-v1`), the reply that introduces you (`Occulta-card-introduction-v1`) and the check when you meet (`Occulta-card-meeting-proof-v1`) |
| Card ML-KEM-1024 key (Enclave) | Quantum-resistant part of the first messages |
| First-message key, `Occulta-v2-card-bootstrap-2026` | Inner seal of the first messages, before both sides hold prekeys |

None of these is your identity key. A card lasts 24 hours.

---

## 7. Backup keys

| Key | What it is |
|---|---|
| Backup key | 32 random bytes that seal the `.occbak` file. Stored sealed under the vault key, a separate one for each Secure Mode layer |
| Backup pieces | The backup key split with Shamir's Secret Sharing, one piece per trustee. Fewer pieces than the number you chose say nothing about the key |
| Backup key ID, `occulta-backup-key-id` | 16 bytes that show whether the key has changed since your last export |

Removing a trustee makes a new backup key. The file is random-keyed, not password-protected, because a password would be the weakest part of it.

---

## 8. Signatures

Every signature starts with a label that says what it is for, so one made for a purpose can't be passed off as another.

| Label | Signs |
|---|---|
| `occulta-sender-ephemeral-v1` | The throwaway key of a message, which proves the sender |
| `occulta-identity-challenge-v1` | Identity challenges and their answers |
| `occulta-signed-attribute-v2` | Backup pieces |
| `Occulta-introduction-card-v1`, `Occulta-card-introduction-v1`, `Occulta-card-meeting-proof-v1` | Introduction cards (section 6) |

---

## 9. When keys are deleted

| What you do | What goes |
|---|---|
| Open a message | The one-time prekey it used |
| Revoke a contact's key | Everything stored for that key |
| Delete a contact | Everything in their record |
| Erase All Data | The app's Enclave keys, tier secrets, post-quantum records, prekeys and share staging keys |
| Move to a new phone | Nothing moves. Your keys work only on the old phone, so contacts pair with the new one in person |

---

## 10. Older labels

Still recognised so that data from earlier versions can be read and moved to today's keys, never used to seal new data:

`Occulta-v1-encryption-key-2025`, `Occulta-v2-local-db-pq-2026`, `Occulta-v1-vault-2026`, `Occulta-v1-shard-custody-2026`, `Occulta-v1-recovery-buffer-2026`, `Occulta-v1-share-index-2026`.

Kept only so the format tests can check them: `Occulta-v2-routing-key-2026`, `Occulta-v2-pairwise-diceware-2026`.

---

## 11. Coming in 2.1.0

In development and may change. See [Features](Features#in-development-for-210).

| Key | Used for |
|---|---|
| ML-KEM-1024 half of each prekey | Makes a forward-secret message quantum-resistant through a key that is itself deleted after use |
| Seed wrap key, `Occulta-prekey-kem-seed-wrap-v1` | Seals that half's 64-byte seed under the prekey's Enclave key |
| Slot key, `Occulta-v3-hybrid-pq-fs-kem-transport-2026` | ECDH, the prekey's ML-KEM secret and the exchange's ML-KEM secrets together |
| Account key | One per account, made from its PIN or passphrase and this phone's Secure Enclave. Replaces the shared local database key for that account's data |
