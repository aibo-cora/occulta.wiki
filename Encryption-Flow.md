# Encryption Flow

Once you have a contact's verified public key, you can encrypt any data for them. The flow depends on which of the contact's keys the sender holds: a one-time prekey, their last-resort key, or neither. Since 2.0.1 the in-person exchange hands over each phone's first batch of prekeys, so a new contact's first message is forward secret too (see [Forward Secrecy](https://github.com/aibo-cora/occulta/wiki/Forward-Secrecy)).

---

## Forward Secret (One-Time Prekey)

```
1. Pop oldest prekey from contact's stored batch
2. generateEphemeralKeyPair() → throwaway key, never persisted
3. If contact has QuantumKeyMaterial:
     HKDF(ECDH(ephPriv, prekey) || ML-KEM_secrets, info: kHybridFSTransportKeyInfo) → sessionKey
   Else:
     HKDF(ECDH(ephPriv, prekey), info: kTransportKeyInfo) → sessionKey
4. Encode SealedPayload { message, prekeyBatch: pendingBatch or nil }
5. AES-GCM.seal(SealedPayload, using: sessionKey, authenticating: AAD)
6. Ephemeral private key discarded; recipient removes the prekey from its record once it opens the message
```

---

## Temporary Key (Last-Resort Prekey)

```
1. No one-time prekey left → use the contact's last-resort key; it stays stored
2. generateEphemeralKeyPair() and derive sessionKey as above
3. prekeyID = HMAC-SHA256(key: last-resort key ID, ephemeralPublicKey), as a UUID
4. Wrap as above; only in the group bundle format, whose sender signature authenticates it
5. Recipient keeps the key until the contact moves to a newer batch, and deletes it 30 days after that
```

---

## Long-Term Key (No Prekey Held)

```
1. Retrieve contact's stored public key (decrypted from SwiftData): their pair agreement key
   for a pairing made on 2.0.1 or later, else their identity key
2. If contact has QuantumKeyMaterial:
     HKDF(ECDH_secret || ML-KEM_secrets, info: kHybridTransportKeyInfo) → sessionKey
   Else:
     HKDF(ECDH_secret, info: kTransportKeyInfo) → sessionKey
3. Encode SealedPayload { message, prekeyBatch: pendingBatch or nil }
4. AES-GCM.seal(SealedPayload, using: sessionKey, authenticating: AAD)
5. Contact sees we hold none of their keys → generates a batch for us, unless one is on its way → it rides their next message
```

A pairing made on 2.0.1 or later derives with its own info strings, `Occulta-v1-pairwise-transport-2026` and `Occulta-v2-pairwise-hybrid-transport-2026`.

---

## Decryption

Decryption mirrors encryption: the recipient reconstructs the session key using their Secure Enclave prekey private key and the sender's ephemeral public key (plus ML-KEM secrets if available), verifies the GCM tag, and decodes the payload. A one-time prekey is removed from the contact's record as soon as it has opened the message, before any later check; a last-resort key stays. The session key never existed in persistent storage on either side.
