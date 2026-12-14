# Jist (working name)

A post-quantum cryptocurrency prototype written in Rust. Transactions are signed with **Falcon-512**, all hashing uses **SHA3-256**, and the ledger, wallet, mempool, peer-to-peer sync, and a BFT-style finality layer are implemented from scratch.

> **WARNING: prototype, not audited, do not use with real funds.**
> The consensus layer in particular has known gaps (see [Known limitations](#known-limitations)). Do not issue, sell, or trade a token on this code. A public token also carries legal and tax obligations that depend on your jurisdiction.

---

## Why post-quantum

Shor's algorithm breaks ECDSA and Ed25519, the signature schemes used by almost every current chain. A large enough quantum computer could forge signatures and steal funds from any address whose public key is known. Hash functions are far less affected: Grover's algorithm only halves their effective strength, so SHA3-256 stays at roughly 128-bit security.

This project uses:

| Job | Primitive | Status |
|---|---|---|
| Signatures | Falcon-512 (NIST level 1) via liboqs | Being standardized as FN-DSA; treat as near-final |
| Hashing | SHA3-256 | Final (FIPS 202) |
| Wallet encryption | Argon2 + ChaCha20-Poly1305 | Classical symmetric crypto, fine against quantum attacks at these key sizes |

Falcon and SHA-256/SHA3 are not alternatives: signatures and hashes do different jobs, and a chain needs both.

## Features

- **Crypto-agile addresses.** `address = SHA3-256(scheme_id || public_key)` (32 bytes), displayed as bech32m with the `pq` prefix. The public key stays hidden until the first spend, and new signature schemes (for example ML-DSA or SLH-DSA) can be added later without changing the address format.
- **Account-based ledger** with per-account balance and nonce, replay protection (nonce plus chain ID in the signed bytes), and overflow-checked arithmetic.
- **Size-based fees.** Falcon signatures are about 656 bytes, so fees are charged per kilobyte and blocks are capped in bytes.
- **Blocks and Merkle roots** with domain-separated hashing and tamper detection.
- **Full re-verification on load and on sync.** A node never trusts a file or a peer; it replays every block from genesis.
- **Encrypted wallet file** (Argon2 key derivation, ChaCha20-Poly1305).
- **Mempool** and a CLI for sending transactions.
- **Block rewards** that halve over time, plus fees paid to the block proposer.
- **Validator-signed blocks** with Falcon, in timed slots (`slot = timestamp / 6s`, proposer = `slot mod N`).
- **BFT-style finality:** a block is final once more than two-thirds of validators have signed a commit for it. Validators persist a signed-height record before voting to avoid honest double-signing.
- **Peer-to-peer sync and gossip** over a simple length-framed TCP protocol.
- **30 unit tests** covering replay, forgery, overflow, atomic blocks, tampering, framing, finality, and slots.

## Design at a glance

```
Wallet (Falcon-512 keypair, encrypted)
   |
   v
Transaction { scheme_id, pubkey, to, amount, fee, nonce, signature }
   |  signed bytes = "PQCHAIN-TX-V1" || chain_id || scheme_id || sender || to || amount || fee || nonce
   v
Mempool --> Proposer (owns the slot) --> Block { header, txs, proposer_pk, proposer_sig, commits }
                                              |
                                              v
                              Validators sign commits (Falcon); quorum = 2N/3 + 1
```

Everything is hashed with domain-separation prefixes (`PQCHAIN-TX-V1`, `PQCHAIN-BLOCK-V1`, `PQCHAIN-PROPOSE-V1`, `PQCHAIN-COMMIT-V1`) so a signature made for one purpose can never be replayed for another.

## Requirements (Windows)

1. **Rust** (MSVC toolchain). Check `rustc --version --verbose` shows `host: x86_64-pc-windows-msvc`.
2. **Visual Studio Build Tools** with the "Desktop development with C++" workload (includes CMake).
3. **LLVM** (provides `libclang.dll`, needed by `bindgen`). Set the environment variable once:
   ```
   setx LIBCLANG_PATH C:\path\to\LLVM\bin
   ```
   then open a new terminal.
4. **Git**.

Linux and macOS: install `cmake`, a C compiler, and `libclang` through your package manager.

`Cargo.toml` uses the OpenSSL-free build of liboqs, so no OpenSSL install is needed:

```toml
oqs = { version = "0.11", default-features = false, features = ["std", "falcon"] }
```

The first build compiles liboqs and takes several minutes.

## Build and test

```
cargo build
cargo test
```

On Windows, **stop any running node before `cargo build`**: a running `.exe` is locked and cannot be replaced.

## CLI

| Command | What it does |
|---|---|
| `new` | Create `wallet.json` (prompts for a password) and print the address |
| `address` | Print the address of `wallet.json` |
| `init <address> <amount>` | Create a new chain with `<amount>` in genesis for `<address>` |
| `validators-init` | Create `validators.json` with this wallet as the first validator |
| `validators-add <wallet file>` | Add another validator (before the chain starts) |
| `send <address> <amount>` | Queue a signed transaction in the mempool |
| `balance <address>` | Show balance and nonce |
| `supply` | Total supply and next block reward |
| `verify` | Re-verify the whole chain, including proposers and finality |
| `sync <host:port>` | Pull and fully verify blocks from a peer |
| `push <host:port>` | Send pending transactions to a peer |
| `node <port> [--mine] [--peer host:port ...] [--interval secs]` | Run a node; `--mine` makes it a validator |

Addresses accept bech32m (`pq1...`) or 64-character hex.

## Run a local four-validator test network

1. Build, then copy the exe to `net\falcon.exe` and create folders `net\v1` to `net\v4`.
2. In each folder run `..\falcon.exe new`.
3. In `net\v1`: `validators-init`, then `validators-add ..\v2\wallet.json` (and `v3`, `v4`), then `init <v1 address> 1000`.
4. Copy `chain.json` and `validators.json` to the other three folders.
5. In four terminals (one per folder) start the nodes, listing the other three as peers:
   ```
   ..\falcon.exe node 20001 --mine --interval 2 --peer 127.0.0.1:20002 --peer 127.0.0.1:20003 --peer 127.0.0.1:20004
   ```
   (use ports 20002 to 20004 for the others)
6. Send a transaction with `..\falcon.exe send <address> 10` and watch the blocks get proposed, voted, and finalized. `..\falcon.exe verify` should agree in every folder.

Never commit `wallet*.json`, `chain.json`, `mempool.json`, or `signed.json`. They are in `.gitignore`.

## Known limitations

These are real and unfixed. They are the reason this is a prototype.

1. **Fork deadlock.** If two validators produce different blocks at the same height, votes can split and the chain stops. A correct fix needs two-phase voting with locks (Tendermint-style), not a patch.
2. **No staking, slashing, or open validator entry.** The validator set is fixed at genesis.
3. **No wallet mnemonic backup.** The `oqs` Rust crate does not expose seeded Falcon key generation. Lose the password or the file and the funds are gone.
4. **Unauthenticated, unencrypted, JSON-encoded P2P.** Listens on localhost only. Transport encryption would need hybrid post-quantum key exchange (for example ML-KEM).
5. **Clock dependence.** Slot assignment comes from timestamps, so validators need synced clocks.
6. **Secrets in memory.** The wallet password and secret key are not zeroized.
7. **No external security audit.** Required before any real value.

## Roadmap

- [x] Falcon-512 signatures, SHA3 hashing, agile addresses
- [x] Ledger, mempool, fees, rewards, persistence, wallet
- [x] P2P sync, validator-signed blocks, finality votes, timed slots
- [ ] Port the Falcon transaction layer onto an audited consensus engine
- [ ] Post-quantum validator consensus keys (decision pending)
- [ ] Staking and open validator set
- [ ] Mnemonic backup using a deterministic Falcon implementation
- [ ] Binary wire format, rate limiting, parser fuzzing
- [ ] Hybrid post-quantum transport encryption
- [ ] Independent security audit and legal review

## Security

Please report vulnerabilities privately (add a contact address here before publishing) rather than opening a public issue.

## License

Choose one before publishing (Apache-2.0 or MIT are common for open-source chains). Add a `LICENSE` file at the repository root.
