# Features

What Occulta does today, what is being built, and what has only been designed. Current version: **2.0.5**.

---

## Available now

| Feature | What it does | Since | Read more |
|---|---|---|---|
| Encrypted contact book | Contacts sealed on the phone, readable only through its Secure Enclave | 1.0.0 | [Cryptographic Protocol](Cryptographic-Protocol) |
| In-person key exchange | Two phones within 25 cm swap keys directly, and you compare five words | 1.0.0 | [Key Exchange Flow](Key-Exchange-Flow) |
| Encrypted messages and files | Text, links, photos, videos and files in one `.occ` file, sent over any channel | 1.1.0 | [Encryption Flow](Encryption-Flow) |
| Forward secrecy | A key of its own for each message, deleted when it is opened | 1.2.0 | [Forward Secrecy](Forward-Secrecy) |
| Post-quantum protection | ML-KEM-1024 next to P-256, on iOS 26 and later | 1.3.0 | [Post-Quantum Protection](Post-Quantum-Protection) |
| Share extension | Send a file to Occulta from any app's share sheet | 1.4.0 | |
| Identity challenge | Ask a contact to prove it is still them, when a request looks suspicious | 1.4.0 | |
| Vault | Seed phrases, API keys and notes, behind Face ID or your passcode | 1.6.0 | [Vault and Secret Sharing](Vault-and-Secret-Sharing) |
| Vault backup | A backup file that opens only with pieces held by people you trust | 1.7.0 | [Vault and Secret Sharing](Vault-and-Secret-Sharing) |
| PIN lock and Secure Mode | A second PIN opens a decoy, up to 31 of them | 1.8.0 | [Secure Mode](Secure-Mode) |
| Group messages | One file for up to 32 people, each with their own sealed key | 1.9.0 | [Group Messaging](Group-Messaging) |
| Drafts | An unfinished message is kept, sealed | 1.10.0 | |
| Trust Check | What to do about a suspicious call, message or request, starting from the situation | 1.10.0 | |
| Introduction cards | Write to someone before you meet, marked Not verified until you do. iOS 26 on both phones | 2.0.0 | [Keys](Keys#6-introduction-card-keys) |
| Protection shown before sending | The compose screen says which kind of key a message will use | 2.0.0 | [Forward Secrecy](Forward-Secrecy) |
| Large files | Videos and files of any practical size, sealed in chunks | 2.0.0 | [Encryption Flow](Encryption-Flow) |
| Keys for each contact | Every pairing has its own key pair and routing key | 2.0.1 | [Keys](Keys#3-keys-for-each-contact) |
| App switcher cover | The screen is covered whenever you leave the app | 2.0.2 | |

Release by release: [Releases](https://github.com/aibo-cora/occulta/releases).

---

## In development for 2.1.0

Nothing here has shipped, and details may change.

### Accounts

Each Secure Mode layer becomes an account with its own contacts, groups, vault, drafts and key. The key comes from that account's PIN or passphrase together with the phone's Secure Enclave, so a layer is protected by encryption and not only by what the app shows. Any account can be the one that matters to you: work in one, family in another.

- A PIN or a seven-word passphrase for each account
- A new database that doesn't show how many contacts or accounts it holds
- Existing data is moved over, and checked before the old copy is removed

Why it is built this way: [Design Decisions](Design-Decisions#accounts-210-in-development). Plan: [`ACCOUNTS_REFACTOR_PLAN.md`](https://github.com/aibo-cora/occulta/blob/release/v2.1.0/Docs/v2.0.0/ACCOUNTS_REFACTOR_PLAN.md).

### Also in 2.1.0

| Change | What it does |
|---|---|
| Quantum-resistant one-time keys | Each one-time key gets an ML-KEM half, so a message stays closed to a future quantum computer even if a phone is seized later. The compose screen marks these messages Quantum-Resistant. [Design](https://github.com/aibo-cora/occulta/blob/release/v2.1.0/Docs/Features/Crypto/PQ_FORWARD_SECRECY.md) |
| Message text kept from the system | Left out of screenshots and screen recordings, and away from third-party keyboards and Writing Tools |
| Photos and files | Less hidden information travels with an attachment |
| Browse contacts | Pick people from your address book without giving Occulta access to it |
| Trust Check | Situations sorted by urgency, on one screen |

---

## Designed, not scheduled

Written up so the thinking isn't lost. None has a release.

| Idea | In short | Where it stands |
|---|---|---|
| Moving to a new phone | Copy contacts and vault from the old phone directly. Contacts still pair again | Early design |
| Several devices for one contact | One message opens on any of a person's paired devices | Early design, scope reduced |
| Do Not Disturb | Hold all incoming messages, the same way in every account | Proposed |
| Message ban | Ask contacts not to write for a while | Agreed in principle |
| Message history | Keep sent and received messages | Put off; drafts came first |
| Group conversations | A lasting thread between several people | Early design |
| Verified payment details | Confirm bank details really come from the person you met | Held |
| Presence check | Prove live that the person on a call is your contact | Delayed: relaying the check to the real person is not solved |
| Occulta for organizations | Keys for roles in a company, still received in person | Proposed |

Designs are in [`Docs/Features`](https://github.com/aibo-cora/occulta/tree/release/v2.1.0/Docs/Features).

---

## What it won't do

No accounts on a server, no phone numbers, no cloud sync, no advertising and no Android version. See [Threat Model](Threat-Model) for what Occulta can't protect against.
