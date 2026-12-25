# Design Decisions

The choices that shape Occulta, and why each was made. Dated entries with the full context are in [`Docs/General/decisions.md`](https://github.com/aibo-cora/occulta/blob/release/v2.1.0/Docs/General/decisions.md); this page is the summary.

---

## Foundations

| Decision | Why |
|---|---|
| **No server** | What doesn't exist can't be hacked, subpoenaed or shut down. The cost: no sync, no push messages, and delivery is up to you. |
| **Keys are exchanged in person, within 25 cm** | Being next to someone is the one check a remote attacker can't fake at scale. Ultra-wideband measures the distance, and five spoken words confirm nobody sat in the middle. |
| **No key vouches for another** | A new phone needs its own in-person exchange. If one key could introduce another, stealing one would open the rest. |
| **The identity key never leaves the Secure Enclave** | It can't be copied, backed up or handed over. The cost: a new phone is a new identity, and contacts pair again. |
| **Apple's cryptography only, no third-party code** | Nothing to trust or update but iOS. The Diceware list, secret sharing and file formats are our own code, and tests pin them byte for byte. |
| **Open source, AGPL-3.0** | Claims about privacy should be checkable. |

---

## Messages

| Decision | Why |
|---|---|
| **A message is a file** | It works over any channel, and its protection doesn't depend on the channel. |
| **One random key per message, sealed once per recipient** | A group message is one file, and no recipient learns another's key. |
| **One-time prekeys, not a Double Ratchet** | A ratchet needs both sides to stay in step. Files can arrive late, twice, out of order or never. The cost: no recovery after a phone is compromised, which we say plainly. |
| **A last-resort key instead of failing** | After 15 messages with no reply the one-time keys are gone. A temporary key that expires beats the long-term key, and the compose screen says which one applies. |
| **A prekey goes the moment it opens a message** | If later checks reject the message, the key is still gone, so a rejected message can't be opened again later. |
| **Quantum-resistant and classical together** | ML-KEM-1024 is new and P-256 is proven. Breaking a message takes breaking both. |
| **A separate key pair and routing key for each contact** (2.0.1) | A message names its sender only to the person it is for, and opens only for that pairing. |
| **Both phones commit before they reveal** (2.0.5) | Each phone fixes its random value before seeing the other's, so nobody in the middle can search for values that make the words match. Phones on older versions are refused, because an exception would be the way in. |
| **Large files are sealed in chunks** (2.0.0) | A long video never has to fit in memory, and no unsealed copy is written. |

---

## Data on the phone

| Decision | Why |
|---|---|
| **Everything personal is sealed before it reaches the database** | iOS file protection ends once the phone is unlocked. Our own seal needs this phone's Secure Enclave as well. |
| **Each key mixes in an Enclave secret, a Keychain secret and, on iOS 26, ML-KEM** (2.0.0) | A copy of the app's files is not enough, even with the Keychain secret. |
| **One key per purpose** | Every use has its own label, so no key does two jobs. See [Keys](Keys). |
| **Prekeys live in the contact's record, not in the Keychain** (2.0.0) | Deleting the record deletes the keys, and a list of Keychain items doesn't show how many contacts you have. |
| **Encoded values have fixed sizes** | A length can give away what a sealed value says without opening it. |
| **Deleted data should not stay in the file** | A database normally keeps deleted rows until the space is reused, so Occulta has it cleared. 2.1.0 does this after every removal. |

---

## Secure Mode

| Decision | Why |
|---|---|
| **A decoy looks and behaves like the real app** | A hint is as bad as an admission. Every change is checked for anything that differs by layer. |
| **The settings record exists on every install** | Its presence says nothing. Unused slots hold random bytes of the same size as real ones. |
| **Turning Secure Mode on changes only PINs** (1.11.0) | It used to re-encrypt every contact, which was slow, fragile and left traces of having happened. |
| **The lock can be turned off in any layer** | Refusing would tell a coercer there is something to refuse for. |
| **We state the limits** | Layers are filtered by the app, not by separate keys. That stops someone using the app, not someone who can extract data from an unlocked phone. 2.1.0 is the work to change this. |

---

## Vault and backup

| Decision | Why |
|---|---|
| **The backup is sealed with a random key, not a password** | A password would be the weakest part of it, and forgetting it would lose everything. |
| **Trustees hold pieces of the key, never the file** | A piece alone is useless, and so is the file alone. |
| **Only the backup key is split** (1.11.0) | Splitting each entry's key didn't help on a new phone, where the entries themselves are missing. |
| **Removing a trustee makes a new key** | Otherwise the removed person's piece would still count. |
| **A restore is one attempt and the file is never kept** | A stored file or a waiting prompt would be a trace, and would carry over between layers. |
| **The vault locks after five minutes without your own actions** | Background work used to keep it open. |

---

## Introduction cards

| Decision | Why |
|---|---|
| **Cards exist, marked Not verified** | People need to write before they can meet. Whoever carried the card could have swapped it, so the app says so until you meet. |
| **A card uses its own keys** | It doesn't reveal your identity key to whoever sees it on the way. |
| **Meeting checks the earlier conversation** | The exchange confirms that the person in front of you holds the keys you were writing to. |
| **iOS 26 on both phones** | A card has no in-person step to fall back on, so its first messages are always quantum-resistant. |

---

## Code

| Decision | Why |
|---|---|
| **Shared code is in one package, `OccultaCore`** | `OccultaCore` holds building blocks other apps can use. `OccultaFormats` holds Occulta's own file formats, for the app only. |
| **Formats are pinned by recorded examples** | A change that would break existing contacts fails the tests. |
| **Upgrades are checked before anything old is removed** | New data is read back and compared first. |

---

## Accounts (2.1.0, in development)

Today every layer's data is sealed under one key for the whole phone. In 2.1.0 each layer becomes an **account** with its own key, made from its own PIN or passphrase.

| Decision | Why |
|---|---|
| **Accounts are independent** | No account's key opens or lists another. No account is marked as the real one, so any of them can be. |
| **The key comes from what you type and from this phone** | Guessing has to be paid for on every try, and a copied file is useless without the phone's Secure Enclave. |
| **A PIN or a passphrase, your choice** | A PIN is quicker and weaker, and the app says so. Passphrases are seven random words from a list of 7,776, made by the app, because people pick guessable ones. |
| **One way to make a key for every kind of lock** | Unlocking takes the same time whichever was typed. |
| **PBKDF2, not Argon2id** | It comes with iOS. Argon2id would mean third-party or home-made cryptography. |
| **An unknown PIN or passphrase is refused** | Opening an empty account instead would let a typo look like lost data. |
| **Plain SQLite in place of SwiftData** | We control what is written, in what order, and what is overwritten. |
| **Every small record is the same size, among rows of random bytes** | The file doesn't show how many contacts, or accounts, there are. |
| **Contacts are named by random IDs** | An address book ID would tie a sealed record to a person. |
| **Five minutes of grace, through a copy only the Enclave can open** | Switching apps for a moment doesn't mean typing seven words again. |

**Known limit.** Someone who copies the phone's storage more than once can compare the copies and see that something changed. No fix is known, and the setup guidance will say so.

---

## Ideas we turned down

| Idea | Why not |
|---|---|
| A slot that holds each layer's key | One more thing to find, and to count |
| Rejecting messages from hidden contacts with their own error | A coercer could use the error to test for a decoy |
| Password-protected backups | A password would be the weakest part of the backup |
| A week of keeping old data after an upgrade | It would leave the weaker copy around for the same week |
| Reminders to practise the decoy passphrase | A reminder is a trace |
