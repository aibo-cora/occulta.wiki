# Threat Model

## Occulta Protects Against

- A messaging platform reading your files or contact list
- A cloud provider scanning attachments for advertising
- A network attacker intercepting your encrypted files in transit
- Someone finding an encrypted file on your device or in email
- A remote attacker with no physical access substituting keys
- SIM-swap and phone number hijacking — no phone number exists in the system
- Server-side account compromise or provider-compelled key insertion — no server exists
- Credential phishing — no password
- A passive observer correlating messages to relationships via wire metadata
- Compromise of long-term keys exposing past messages (forward secrecy)
- A quantum adversary recording public keys today for future decryption (hybrid PQ key agreement)
- A quantum adversary targeting individual forward-secret messages (ML-KEM secrets mixed into every FS session key for PQ contacts)
- Coerced device access — entering a duress PIN presents a decoy view that is visually and structurally identical to the real one at rest: same UI, same settings, same layout, filtered share index

---

## Occulta Does Not Protect Against

- An attacker physically present at a key exchange who can observe and intercept the MC channel before NI proximity is confirmed (mitigated but not eliminated by the peer ID guard and Diceware verification)
- Compromise of the device itself (unlocked phone, jailbreak, MDM) — an attacker with full device access can decrypt the SwiftData store and extract ML-KEM shared secrets, breaking the PQ protection for that contact
- Loss of your iPhone — contact keys are device-local with no automatic backup
- Future message confidentiality after device compromise — forward secrecy protects past messages, not future ones
- Contacts exchanged before the PQ upgrade remain classical-only until re-exchanged in person
- A quantum attacker targeting classical-only contacts — prekeys and messages are protected by P-256 ECDH only
- A sophisticated adversary with extended, active access who probes the app's live behavior beyond visual inspection — full indistinguishability between duress and normal mode against this class of testing is not yet guaranteed and is ongoing hardening work
