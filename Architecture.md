# Architecture

```
Occulta/
├── App/                     Launch, lock screen, opening files from other apps
├── Services/
│   ├── Key+Manager          Secure Enclave and Keychain keys, key derivation
│   ├── KeyReseal*           Moves data sealed by older versions to today's keys
│   ├── Crypto+Manager       Sealing and opening, on the phone and for messages
│   ├── Contact+Manager*     Contacts, groups, sending and receiving
│   ├── Exchange+Manager     The in-person key exchange
│   └── Attachment+Manager   Files, sealed in pieces
│
├── Features/
│   ├── Forward+Secrecy/     Prekeys: making, choosing, storing and deleting them
│   ├── Pairing/             Keys made for one contact at the exchange
│   ├── PostQuantum/         ML-KEM secrets from the exchange
│   ├── IntroductionCards/   Cards and the check when you meet
│   ├── IdentityChallenge/   Proving it is still you
│   ├── SecureMode/          PINs, layers, lockout
│   ├── Vault/               Entries, backup, trustees
│   └── ShareExtension/      Files handed over from the share sheet
│
├── Data Models/             SwiftData models
├── Protocols/               KeyManagerProtocol, so tests can use software keys
└── UI/

OccultaCore/                 First-party package, no dependencies
├── OccultaCore              Building blocks other apps can use: secret sharing, ML-KEM
└── OccultaFormats           Occulta's own formats: messages, cards, exchange, pairing

ShareExtension/              The share sheet
```

The bundle wire format (`OccultaBundle.swift`: version, SecrecyContext, SealedPayload) is in the first-party `OccultaCore` package, under `Sources/OccultaFormats/`.

**Dependencies:** All cryptographic operations use Apple-native frameworks only — `CryptoKit`, `Security.framework`, `NearbyInteraction`, and `MultipeerConnectivity`. No third-party code (no CocoaPods, Carthage or remote Swift packages).

Why it is built this way: [Design Decisions](Design-Decisions). What changes in 2.1.0: [Features](Features#in-development-for-210).
