+++
title = "PDX BitDevs Socratic Seminar #53"
template = "post.html"
[extra]
meetup_id = ""
+++

## Announcements

Please join us for our next Socratic Seminar. A special thank you to our host <a href="https://dicksprimalburger.com/" data-no-summary>Primal Burger</a>, for the event space. Please support them by buying their delicious food or a beverage.

If you can't make it to the main event please join us at Lutz Tavern around 9PM **<a href="https://www.lutztavern.com/" data-no-summary>here</a>.**

### Special Thanks | Mentions

- Thank you to everyone who shows up each month!
- Special guest C. - [Spaces Explorer](https://explorer.spacesprotocol.org/), a sovereign DNS project

### Rules

- Respect people's privacy
- [Chatham House Rules](https://www.chathamhouse.org/about-us/chatham-house-rule)
- Interaction and asking questions are encouraged!

### Requests

- A guest speaker for January 2027

### Schedule

- **6:30pm - 7:00pm:** Arrive, socialize, and grab some food.
- **7:00pm - 7:10pm:** Spaces Explorer Presentation by C.
- **7:10pm - 7:40pm:** Portland.HODL Discussion + Demo, [SHRINCSnet](https://shrincsnet.com/) and [shrincs.review](https://shrincs.review/)
  - [First Fedimint SHRINCS transaction](https://x.com/EricSirion/status/2131907168463110537) (elsirion)
  - [SHRINCS multisig spend, coordinated over nostr](https://x.com/jarolrod/status/2131396220971069889) (jarolrod)
  - [Stateful SHRINCS + P-521 signing on a Ledger in 2.1 seconds](https://x.com/Rob1Ham/status/2130891307447177674) (Rob Hamilton)
  - [SeedSigner signs with SHRINCS and P-521 within hours of launch](https://x.com/PortlandHODL/status/2130866143598666197) (Portland.HODL)
  - [Hashcover activated, plus 19 new post-quantum Lightning channels](https://x.com/evankaloudis/status/2131865682060910745) (Evan Kaloudis)
- **7:40pm - 8:30pm:** Developer Topics and Discussion

## Bitcoin Dev News

- [BIP Draft: Canonical Form for Output Script Descriptors](https://github.com/craigraw/bips/blob/canonical-descriptor/bip-canonical-descriptor.md) ([PR #2422](https://github.com/bitcoin/bips/pull/2422), [mailing list](https://groups.google.com/g/bitcoindev/c/RAgajcn-gp4), [slides](/presentations/canonical-descriptors/))
  - By Craig Raw of Sparrow: one standard way to write a descriptor, so matching backups give the same string and checksum
  - Today the same wallet can be written many ways (`h` vs `'`, hex case, `sortedmulti()` key order), each with its own checksum
  - Sorts keys in `sortedmulti()`, `sortedmulti_a()`, and `musig()` by their text, so no key derivation is needed and people can check the order by eye
  - Always uses `h` for hardened steps; never reorders `multi()` keys or multipath tuples like `<0;1>`
  - For backup, display, export, and comparison only: wallets must still accept non-canonical descriptors, and scripts don't change

## ECC Under Pressure

- [Joint Statement from Anthropic and OpenAI on Recent Advances in Cryptography](https://www.anthropic.com/news/joint-statement-cryptography)
  - Both labs separately found mathematical weaknesses in some widely used cryptography while testing unreleased models
  - Reported to the US government; methods and exact discovery timelines are not being published
  - NIST's post-quantum standards are not affected; both labs aim to migrate their own systems in the first half of 2027
- [NSA Advises Immediate Transition to Post-Quantum Cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
  - Released 2026-12-02; tells National Security System owners, operators, and vendors to speed up their move
  - Cites discoveries disclosed by frontier AI companies
- [Keeping HTTPS Connections Safe in Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/)
  - Chrome intends to stop trusting ECDSA P-256 (secp256r1) CA keys on 2027-03-15 for chains to a Chrome Root Store root
  - Affected sites need a new certificate or visitors get a full-page warning; locally trusted private PKIs are exempt
  - Site operators are urged to move their own keys off P-256 and adopt hybrid X25519MLKEM768

## PQC + Large Curves Proposals

- [Hashstone: Hashcover + P-521](https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835) (jamesob, 2026-12-19)
  - Soft fork with three changes: P2MR outputs (BIP360), SHRINCS hash-based signatures, and P-521 Schnorr signatures
  - Keeps standalone secp256k1 in P2MR: spend cheaply as today, with P-521 or SHRINCS leaves as fallback
  - P-521 overloads `CHECKSIG` (66-byte keys, 131-byte signatures); SHRINCS gets its own opcode
  - Matt Corallo's objection: the fallback only helps if public keys stay hidden, but xpubs are shared with hardware wallets, multisig co-signers, and L2s
  - [Greg Maxwell prefers Hashstone over Waystone](https://x.com/jamesob/status/2135261666510008360): "(IMO) clearly superior, more bitcoin-aligned, and more publicly acceptable" ([full post](https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835/142))
    - Says the choice to use secp256k1 alone belongs to users and wallets, not consensus rules
    - Sees [bad nonces, bad key generation, and reused SHRINCS state](https://delvingbitcoin.org/t/hashstone-hashcover-p-521/3835/57) as bigger risks than people choosing secp256k1
  - BIP drafts in progress; binaries planned for Bitcoin Core, rbitcoin, and libbitcoin
- [Waystone: Bitcoin Cryptography Upgrade Proposal](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789) (sipa, 2026-12-17)
  - P2MR with a single leaf type; a key prefix byte selects P-521, SHRINCS, or a hybrid, each with optional secp256k1
  - No standalone secp256k1, so a `bc1z` address signals "safe against a weakened secp256k1"
  - Drops the earlier Tripwire and mandatory SHRINCS backup branches after community push-back
  - SHRINCS signatures: 5,777 bytes stateless, 548 to 4,615 bytes stateful
  - Main debate: should consensus rules or wallet policy decide whether secp256k1 can be used alone?
- [Anthropic: Notes on a Design for a Bitcoin Cryptography Upgrade](https://github.com/anthropics/crypto-notes/tree/main/notes/000011-bitcoin-upgrade) (written by Claude, 2026-12-22)
  - A review with suggested rules, not a rival proposal; it covers the [earlier design by Poinsot and others](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338), which still had the Tripwire
  - The Tripwire is effectively optional: publish the SHRINCS half of a hybrid key and P-521 alone still spends after disabling
  - Channels need more than a backup leaf: exits must be pre-signed for the SHRINCS leaf too, or either side can freeze the funds
  - A backup leaf can spend from day one, so hardware wallets must check it as well as the everyday leaf
  - Don't port BIP340 to P-521 line by line: a 256-bit nonce leaks the private key from a single signature
  - Two-input payments per block: about 4,700 with Taproot, 3,400 with P-521, and 320 with stateless SHRINCS
  - Includes 156 test vectors for SHRINCS verifiers, plus Lean proofs for some of the theorems

## LN Dev News

## Bitcoin General News

- [Cleaning Up Anyone-Can-Spend Outputs](https://x.com/mononautical/status/2133587023130759236)
  - F2Pool swept the remaining undefined segwit version dust in four huge zero-fee transactions, recovering 0.2718 BTC
  - [Earlier sweep](https://x.com/mononautical/status/2132408109314490472): almost 50k of these malformed outputs were still left for any miner to take
  - No signature is needed, so spends use very little weight: about as profitable as a normal block at ~13 sats/vB
- [High Transaction Count Blocks Appear](https://x.com/mononautical/status/2132321569913631016)
  - Block 980072 has the 2nd highest transaction count and 6th most outputs of all time
  - Mostly thousands of chained, out-of-band rune mints; P2A anchor outputs keep each one to just 80 vB
- [23 BTC Up for Grabs](https://x.com/mononautical/status/2131039395256078398)
  - 23.217 BTC ($1.13M) accidentally sent to undefined segwit version outputs, which are anyone-can-spend with a miner's help
  - [Claimed two days later](https://x.com/mononautical/status/2131749623480152561): someone mined a solo block just to take it, since these spends are nonstandard and not relayed

## Tech News
