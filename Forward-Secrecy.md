# Forward Secrecy

## The Problem

Without forward secrecy, every message to a contact is encrypted under the same long-term key: ECDH between the two identity keys, or, for a pairing made on 2.0.1 or later, between the pair keys the two phones made for each other at the exchange. Anyone who later gets into either device can open every saved copy of every message between the pair.

---

## The Solution: One-Time Prekeys

Each phone makes batches of P-256 key pairs in the Secure Enclave for each contact: 15 one-time keys and one last-resort key (below). The private halves never leave the phone that made them. They are Secure Enclave key blobs kept in that contact's prekey record, which is sealed in the local database, and a blob is useless on any other device's Enclave. The public halves go to the contact.

To send, the sender uses the oldest one-time key it holds from the recipient:

```
1. Take the oldest one-time prekey held from the recipient, and remove it
2. Generate a throwaway ephemeral P-256 key pair (in memory, never stored)
3. Session key = HKDF(ECDH(ephemeralPriv, prekeyPub) [|| ML-KEM secrets], ...)
4. AES-GCM.seal(payload, using: sessionKey, authenticating: AAD)
5. Discard the ephemeral private key
```

The recipient finds its private key by the prekey ID in the bundle, derives the same session key and opens the message. As soon as the key has opened it, before any later check, the recipient removes the key from the contact's prekey record, so a bundle rejected afterwards doesn't leave its key behind. Neither side ever stores the session key.

---

## Where the Keys Come From

**At the exchange.** Since 2.0.1, each phone puts its first batch for the other in the identity message of the in-person exchange. The batch's digest is in the transcript the verification words cover, so a batch changed in transit changes the words. The first message to a new contact is therefore forward secret too.

**Refills.** When a message from the contact leaves them holding 5 or fewer of your one-time keys, your phone makes a new batch, and it rides your next message to them. It keeps riding every message until the contact uses a key from it, which shows it arrived. Only one new batch waits at a time.

**The last-resort key.** If the contact has used every one-time key of yours they hold, for example after 15 messages with no reply, their phone seals to the last-resort key from your batch. The message key still comes from a fresh ephemeral key, but the last-resort key can be used for more than one message, so it is kept until the contact moves to a newer batch, and deleted 30 days after that. A message sealed to it tells your phone the contact is out of keys, and your next message brings them a new batch. The bundle doesn't carry the last-resort key's ID: it carries HMAC-SHA256 of the ephemeral public key, keyed with that ID, so two such bundles don't share an ID. The last-resort key is used only in the group bundle format, whose sender signature authenticates it. Every build since 1.9.0 sends that format.

**The long-term key.** A message goes under the long-term key only when the sender holds none of the recipient's keys, not even a last-resort key. That happens:
- with a contact paired before 2.0.1, or in an exchange where a phone couldn't make its batch, until a message from the contact brings you their keys;
- with a contact whose introduction card you imported, until their first reply brings you their keys.

---

## What the Compose Screen Shows

Before you send, the compose screen shows which key the message will be sealed to:

| Label | Key | What it means |
|---|---|---|
| Single View · Forward Secret | A one-time prekey | Once the recipient opens it, their phone can no longer open saved copies. |
| Multiple Views · Temporary Key | The last-resort key | Anyone who gets into the recipient's device can open it for 30 days or more, until the temporary key expires. |
| Multiple Views · Long-Term Key | The long-term key | Anyone who gets into either device can open it, with no time limit. |

Messages to a contact whose introduction card you imported, sealed to their card key, are labelled Standard Encryption.

---

## Limits

**No recovery after a compromise.** Occulta has no Double Ratchet. Forward secrecy protects messages whose key is already gone. Someone who gets into a phone can open whatever is still sealed to a key it holds: messages not yet opened, temporary-key messages still in their window, and long-term messages.

**The first batch's privacy (Bug 243).** The batch handed over at the exchange travels under Multipeer Connectivity's encryption only, which doesn't authenticate the other phone. A relay that forwards the exchange unchanged keeps the verification words matching and can read the batch's key IDs, and then recognize the bundles sealed to that batch. It learns nothing of their content, and forward secrecy and the sender proof hold. **Open, needs a decision:** see Bug 243 in `Docs/Features/Secure Mode/bugs.md`.

---

## Quantum Resistance

Prekey public keys are P-256: classically secure, but not quantum-resistant on their own.

**Contacts with ML-KEM material** (exchanged with both phones on iOS 26+). Every session key, forward-secret or not, mixes in the ML-KEM shared secrets from the exchange. Breaking the P-256 ECDH between the ephemeral key and the prekey is not enough to open a message: the ML-KEM component remains unbroken. Batches after the first travel inside such messages. The first batch travels in the exchange under Multipeer's encryption, which Apple doesn't describe as post-quantum, so a recorded exchange may someday show its key IDs, though it opens no message.

**Classical-only contacts** (no ML-KEM material). Messages, and the batches that ride them, are protected by P-256 alone, and the first batch by Multipeer's encryption. A future quantum attacker who recorded the exchange or the messages could recover the prekey public keys and then open individual messages. Re-exchange in person with both phones on iOS 26+ to move to hybrid protection.
