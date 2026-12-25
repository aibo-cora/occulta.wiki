# Key Exchange Flow

The exchange uses two Apple frameworks in concert: **MultipeerConnectivity (MC)** for peer discovery and data transport, and **NearbyInteraction (NI)** for proximity measurement. On iOS 26+, a further phase adds ML-KEM-1024 mutual encapsulation for post-quantum protection.

```
Phase 1: Discovery (MC)
  1. Both devices advertise and browse on the local network.
  2. An MC session is set up. The device whose random name sorts lower goes first at every step.
  3. Each device sends its NI discovery token and a hash of a random 16-byte nonce (its commitment).
     A device that sends no commitment, on a version before 2.0.5, is refused here.

Phase 2: Proximity Gate (NI)
  4. NI session starts using the received discovery token.
  5. UWB measures the distance between the devices.
  6. When distance ≤ 0.25m, the proximity gate opens.
  7. Each device sends its P-256 identity public key. With it go:
     - on iOS 26+, its ML-KEM-1024 public key
     - the keys made for this pairing alone, and its first batch of one-time prekeys

Phase 3: ML-KEM Encapsulation (iOS 26+ on both)
  8. Each device encapsulates against the other's ML-KEM public key.
  9. Ciphertexts are exchanged over MC.
 10. Each device decapsulates with its Secure Enclave private key.
 11. Both sides now hold two independent ML-KEM shared secrets.

Phase 4: Reveal and Verification
 12. Each device sends its nonce. The other checks it against the commitment.
 13. Both work out five Diceware words and a routing key from the key material, both nonces and a hash
     of every message of the exchange.
 14. The two people read the words aloud and confirm they match.
 15. On confirmation, the contact is stored.
```

---

## Security Properties of the Exchange

- The P-256 and ML-KEM public keys are only transmitted **after** NI confirms distance ≤ 25 cm.
- Each device uses a **random UUID** as its MC peer display name, preventing fingerprinting across sessions.
- A MITM guard checks that the inbound identity packet came from the **same MC peer ID** confirmed by UWB proximity. The peer ID is set the moment NI confirms proximity, before key generation begins.
- Phase 3 is skipped when the other phone sends no ML-KEM public key (below iOS 26). The words cover that too, so removing the key on the way changes them.
- The ML-KEM-1024 private key lives in the Secure Enclave for the duration of the exchange and is released after decapsulation.
- All delegate callbacks (MC and NI) are dispatched to the main queue for thread safety and `@Observable` correctness.
