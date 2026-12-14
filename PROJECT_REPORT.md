# Project Report: Jist prototype

Status as of 14 December 2026. Author: project owner, with AI-assistance.

## 1. Goal

Build a quantum-resistant cryptocurrency that people can eventually trade. The aim is to be live with post-quantum signatures before major chains migrate. This report covers the working prototype, the decisions behind it, its limits, and the plan to move onto an established consensus engine.

## 2. Corrections to the original planning document

The first plan contained errors, recorded here so they are not repeated:

| Original claim | Correction |
|---|---|
| "Falcon-256 or SHA-256" as alternatives | Falcon is a signature scheme (parameter sets Falcon-512 and Falcon-1024). SHA-256 is a hash. A chain uses both. |
| Timeline dated "Jan/Feb/Mar 2026" | Should be 2027 |
| Mainnet in about 14 weeks | Not realistic for a solo builder: no audit time, no consensus hardening |
| Derive Falcon key "via SLH-DSA" from a mnemonic | Incorrect. Needs a seeded deterministic Falcon keygen, which the `oqs` Rust crate does not expose |
| Several specific claims (Solana deadline of 31 March 2027, Quantachain maturity and licence, wolfCrypt Falcon support date, 3.6 microsecond verify) | Unverified. Check against primary sources before relying on them |

## 3. What has been built

Built from scratch in Rust, solo, on a Windows PC.

| Area | Implementation |
|---|---|
| Crypto | Falcon-512 via liboqs 0.13 (`oqs` 0.11), SHA3-256 for all hashing |
| Addresses | `SHA3-256(scheme_id || pubkey)`, 32 bytes, bech32m with `pq` prefix |
| Transactions | Account model with nonce, chain ID, domain-separated signing bytes |
| Ledger | Checked arithmetic, atomic block application, replay protection |
| Fees and limits | Per-KB fee, 1 MB block cap, 10 KB transaction cap, timestamp rules |
| Wallet | Encrypted key file (Argon2 + ChaCha20-Poly1305) |
| Mempool | File-backed, validated against pending state |
| Economics | Block reward halving every 1000 blocks plus fees to the proposer |
| Persistence | JSON chain file, fully re-verified on every load |
| Networking | Length-framed TCP, block sync, transaction relay, vote messages, locking |
| Consensus (prototype) | Validator-signed blocks in 6-second slots; finality at 2N/3+1 commits; signed-height record |
| Tests | 28 unit tests |

Measured on the development PC: Falcon-512 public key 897 bytes, signature about 656 bytes; the first build of liboqs takes several minutes.

## 4. Key design decisions and reasons

1. **SHA3-256 over SHA-256.** Equivalent strength for this use, a different construction (a useful hedge against a future break of SHA-2), and no length-extension weakness.
2. **32-byte addresses.** A 20-byte address gives only about 80-bit collision resistance, which is thin for a post-quantum chain.
3. **Scheme ID inside the address and signed bytes.** Lets the chain add ML-DSA or SLH-DSA later without redesign.
4. **Hash-committed public keys.** The key is revealed only when spending.
5. **Size-priced fees.** Signatures are about 10 times larger than Ed25519, so bytes are the scarce resource.
6. **Replay and cross-protocol protection.** Chain ID plus per-purpose domain tags in everything that is hashed or signed.
7. **Never trust the disk or a peer.** Load and sync both replay everything from genesis.
8. **Plain TCP instead of libp2p for the prototype.** Easier to reason about; replaceable later.
9. **No custom cryptography.** All primitives come from liboqs and standard crates.

## 5. Threat model summary

| Threat | Status |
|---|---|
| Quantum forgery of transaction signatures | Mitigated: Falcon-512 |
| Quantum preimage attack on hashes | Acceptable: SHA3-256 retains about 128-bit security |
| Replay of a transaction | Mitigated: nonce plus chain ID |
| Spending another account's funds | Mitigated and tested |
| Integer overflow in balances | Mitigated and tested |
| Rewriting history | Detected by hash links and Merkle roots; finality votes add economic weight |
| Malicious peer feeding a bad chain | Mitigated: full re-verification before saving |
| Validator stalls the chain | **Open:** no leader timeout fix beyond timed slots; fork deadlock possible |
| Equivocating validator | **Open:** local double-sign guard only; no slashing |
| Wallet file stolen | Encrypted, but weak passwords are brute-forceable; no hardware support |
| Lost password or file | **Open:** no mnemonic backup |
| Network attacks (DoS, eclipse, sybil) | **Open:** no authentication, rate limiting, or peer reputation |
| Quantum attack on consensus or transport keys | **Open:** validator keys are Falcon in the prototype, but any port onto an existing engine may reintroduce classical keys (see section 7) |
| Bugs in untested, unaudited code | **Open:** the main risk. Written without an independent review |

## 6. Known issues and honest assessment

- The prototype demonstrates the design but is **not production-ready**. The consensus layer is the weakest part. A correct fix for fork deadlock needs two-phase voting with locks, which is where subtle safety bugs usually appear.
- The AI-assisted code was compiled and run by the project owner but never independently reviewed or audited. All issues found so far were compile or wiring mistakes, which does not say anything about hidden logic flaws.
- Putting real value on this code would be irresponsible without an audit.

## 7. Plan: port onto an established consensus engine (Option B)

Keep: the Falcon transaction format, scheme-ID addresses, bech32m encoding, fee model, wallet concepts, and tests as a specification.
Replace: consensus, networking, mempool, block production, and storage with an audited engine.

Candidates:

| Engine | Language | Pros | Cons for this project |
|---|---|---|---|
| **Cosmos SDK + CometBFT** | Go | Modular accounts and signing, instant finality, large ecosystem and tooling, IBC | Falcon needs cgo bindings to liboqs (awkward on Windows; use WSL2 or Linux). Validator consensus keys are Ed25519 or secp256k1 by default |
| **Substrate** | Rust | Rust matches the current code, flexible runtime | Adding a new signature type touches core types; GRANDPA and BABE use classical keys |

**Critical design question:** both engines sign their *consensus* votes with classical keys. Making only user transactions post-quantum leaves a quantum-vulnerable path through validator keys (an attacker able to forge validator votes could forge finality). Options are to fork the engine's key types (substantial and itself needing review), accept the risk for an interim period, or both. This must be decided before launch and stated plainly in the marketing.

Steps:

1. Set up Linux or WSL2 with Go, liboqs, and the chosen SDK.
2. Prototype a custom public-key type (Falcon-512) and verify signatures in the account module.
3. Port address derivation and fee-by-size logic.
4. Port the tests as spec conformance tests.
5. Run a multi-machine testnet with real separate clocks.
6. Commission an independent audit of the Falcon integration and any forked key types.
7. Take legal advice before any token issuance or exchange listing.

## 8. Legal and operational notes

- A tradeable token, any sale, any exchange listing, and any leveraged product are regulated activities in India and most other jurisdictions, with tax implications. Get a qualified lawyer and tax adviser before issuing anything.
- Marketing must not overstate: "quantum-resistant signatures" is accurate; "unhackable" or "quantum-proof" is not.
- Budget for the audit, security bounty, infrastructure, and incident response before launch.

## 9. Open items

- [ ] Pick a project name and licence
- [ ] Choose consensus engine (Cosmos SDK or Substrate)
- [ ] Decide the validator-key quantum-safety strategy
- [ ] Mnemonic backup with a deterministic Falcon implementation
- [ ] Token design (supply, distribution, fee flows) reviewed by legal counsel
- [ ] Audit and bug bounty
