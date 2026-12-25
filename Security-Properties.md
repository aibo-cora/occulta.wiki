# Security Properties

| Property | Status | Notes |
|---|---|---|
| Private key extraction | ✅ Not possible | SE-wrapped; operations performed inside SE chip |
| Private key at rest | ✅ SE-wrapped in Keychain | Protected by SE hardware key, not stored inside the SE |
| Key agreement (classical) | ✅ ECDH P-256 | Industry standard |
| Key agreement (PQ) | ✅ Hybrid ECDH + ML-KEM-1024 | NIST Level 5, SE-backed, iOS 26+ |
| Session key derivation | ✅ HKDF-SHA256 | Domain-separated info strings per path |
| Content encryption | ✅ AES-256-GCM | Authenticated encryption, quantum-resistant |
| Nonce reuse | ✅ Random per message | Each seal call generates a fresh nonce |
| Bundle integrity | ✅ AAD covers version + key-exchange fields | Tampering causes GCM failure |
| Forward secrecy | ✅ Per message, while a one-time prekey is held | Ephemeral + one-time prekeys; first batch at the in-person exchange (2.0.1+), refilled at 5; a prekey is removed from the record once it opens a message. Otherwise a temporary last-resort key or the long-term key, and the compose screen says which |
| Post-compromise security | ❌ Not provided | No Double Ratchet: whoever gets into a device can open what is still sealed to keys it holds |
| FS quantum resistance | ✅ Direct (PQ contacts) | ML-KEM secrets mixed into every FS session key |
| FS quantum resistance | ⚠️ Transitive only (classical contacts) | Prekeys protected by classical encryption: the delivering message's, or Multipeer's for the first batch |
| Prekey confidentiality | ⚠️ Except the first batch | Later batches travel inside AES-GCM ciphertext. The first travels in the exchange under Multipeer's encryption only, which a relay that forwards the exchange can read (Bug 243, open, needs a decision) |
| Metadata leakage | ✅ No contact identifiers on wire | WirePrekey carries id + publicKey only |
| ML-KEM private key isolation | ✅ Secure Enclave | SE reference released after decapsulation, never persisted |
| ML-KEM secret storage | ⚠️ Encrypted under a Secure Enclave-derived key | The Enclave can hold an ML-KEM private key but not a shared secret, so the secrets are stored encrypted, under a key only this device's Enclave can help derive, and are in app memory while used. Code running as Occulta on an unlocked, compromised phone can read them |
| Attachment names, types and sizes | ✅ Encrypted in the bundle | The total size of the `.occ` file is visible and not padded; with one attachment it is close to that file's size |
| MITM during exchange | ✅ Diceware verification + peer ID guard | Five words over every message of the exchange; both phones commit to their nonces first (2.0.5) |
| Proximity spoofing | ✅ UWB hardware enforcement | ≤ 0.25m threshold |
| Server-side exposure | ✅ None | No backend exists |
| Remote account takeover | ✅ No attack surface | No phone number, server account, or password |
| Identity re-verification | ✅ Challenge-response | Signed ECDSA challenge; proves SE key continuity without re-exchange |
| Backward compatibility | ✅ Classical fallback | v1 peers and iOS < 26 exchange classically, no breakage |
| Android interoperability | ❌ Not supported | iOS + Secure Enclave only |
| PIN app lock | ✅ Implemented | AES-GCM verifier under a key that needs the Secure Enclave; constant-time 500ms gate; incremental lockout; grace period |
| Duress PIN / decoy view | ✅ Static + live-protocol indistinguishability | Visually identical at rest and behaviorally identical live — inbound bundles are never rejected because of restriction state, closing the accept/reject test a coercer could otherwise use to detect duress mode. Accepted residuals: a hidden contact's genuinely new message can still render on screen during a coercion window (decryption itself must not vary by depth); a contact created during duress before this protection existed can't be identified retroactively |
| Coercion-resistant toggle | ✅ Implemented | Gate lowers without removing verifiers; unknown PIN at depth > 0 silently creates new layer |
| Separate encryption per layer | ❌ Not yet | Layers are filtered by the app under one key for the whole phone. Planned for 2.1.0, as accounts |
| Multi-layer duress | ✅ Implemented | 32 layers: the real one and up to 31 nested duress layers |
| Clearing deleted data from the database file | ⚠️ Being improved | `secure_delete` is set at launch. 2.1.0 also clears the file's free space after every removal |
| Store file protection | ✅ `completeFileProtection` | Stamped on store, WAL, and SHM on every `ModelContext` save; excluded from backup |
