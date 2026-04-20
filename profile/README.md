# Lahara Quantum-1 (LQ-1)

**Post-quantum Layer 1 blockchain — quantum-resistant from block zero.**

LQ-1 is a clean-slate Layer 1 protocol engineered for the post-quantum era. Every cryptographic operation uses NIST-standardized post-quantum primitives from genesis. No retrofitting, no hybrid fallbacks.

---

## Protocol Stack

| Layer | Implementation |
|---|---|
| **Digital Signatures** | Falcon-1024 (FIPS 206) — 1,793-byte public keys, ~1,280-byte signatures |
| **Consensus** | HotStuff-2 BFT — deterministic BLAKE3 leader election, 3-phase commit |
| **Execution** | ORCA — DAG-based parallel transaction scheduler, O(n) conflict detection |
| **Key Exchange** | ML-KEM-1024 (FIPS 203) — post-quantum authenticated key encapsulation |
| **Transport** | ChaCha20-Poly1305 AEAD over Falcon-authenticated TCP channels |
| **State** | Poseidon2 sparse Merkle trie over BN254 |
| **Virtual Machine** | NexaVM (RISC-V) |
| **Zero-Knowledge** | Plonky3 + zkJIT (95,704 R1CS constraints) |

---

## Testnet Results

### Phase 6 — 64-Node Distributed Testnet

Deployed across 4 AWS c6i.xlarge instances (us-east-1, us-west-2, eu-west-1, ap-south-1). Real Falcon-1024 key generation, signing, and verification on every round.

| Metric | Value |
|---|---|
| Validators | 64 |
| Median finality | **420ms** |
| Byzantine fault tolerance | f ≤ 21 (quorum = 43) |
| Safety violations | **0** |
| Fault scenarios passed | **7/7** (node kill, BFT limit, proposer death, latency, packet loss, malicious signatures) |

### Phase 7 — Throughput

| Configuration | Transactions per second |
|---|---|
| Localhost | **121,031 TPS** |
| Distributed (multi-region AWS) | **50,983 TPS** |

End-to-end measurement: transaction ingestion, ORCA scheduling, execution, Falcon-1024 block signing, and Poseidon2 state root commitment.

---

## Repositories

| Repository | Description |
|---|---|
| [**LQ1-TESTNET**](https://github.com/LaharadevLQ1/LQ1-TESTNET) | Phase 6 testnet results, benchmark report, and fault tolerance validation data |
| [**whitepaper**](https://github.com/LaharadevLQ1/whitepaper) | Technical whitepaper v1.0 — architecture, cryptography, tokenomics, security model |
| [**lq1-ec-proofs**](https://github.com/LaharadevLQ1/lq1-ec-proofs) | Mechanized security proofs (EasyCrypt / Z3 / Alt-Ergo) — BFT soundness, ORCA serializability |
| [**cpqc-agg-paper**](https://github.com/LaharadevLQ1/cpqc-agg-paper) | cPQC-Agg research paper — compact post-quantum cryptographic aggregation |
| [**cpqc-agg-benchmark**](https://github.com/LaharadevLQ1/cpqc-agg-benchmark) | SNARK sub-circuit benchmark — Poseidon Merkle verification + CBDS derivation (Groth16) |
| [**lq1-interactive-simulator**](https://github.com/LaharadevLQ1/lq1-interactive-simulator) | Browser-based protocol visualization — block production, ORCA lanes, tokenomics |

---

## Technology

`Rust` · `Falcon-1024` · `ML-KEM-1024` · `HotStuff-2` · `ORCA` · `Poseidon2` · `RISC-V` · `Plonky3` · `BLAKE3` · `ChaCha20-Poly1305`

---

**Lahara Protocol Foundation** · pavi@lq1.org · [lq1.org](https://lq1.org)
