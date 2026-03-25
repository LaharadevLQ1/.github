# Lahara Quantum-1 (LQ-1)

**Post-quantum Layer-1 blockchain protocol — quantum-resistant from block zero.**

---

LQ-1 is a clean-slate Layer-1 protocol engineered for the post-quantum computing era. No retrofitting — every cryptographic operation uses NIST-standardized post-quantum primitives from genesis.

### Architecture

| Component | Implementation | Status |
|-----------|---------------|--------|
| **Signatures** | Falcon-1024 (FIPS 206) | Benchmarked |
| **Consensus** | HotStuff-2 BFT + cPQC-Agg | Tested (232ms finality) |
| **Execution** | ORCA parallel DAG scheduler | Benchmarked (95.1% efficiency) |
| **Virtual Machine** | NexaVM (RISC-V) | Specified |
| **Zero-Knowledge** | Plonky3 + zkJIT | Circuit measured (95,704 constraints) |
| **Key Encapsulation** | ML-KEM-1024 (FIPS 203) | Integrated |
| **Backup Signatures** | SLH-DSA (FIPS 205) | Specified |

### Repositories

| Repo | Description |
|------|-------------|
| **[whitepaper](https://github.com/LaharadevLQ1/whitepaper)** | Protocol whitepaper — architecture, cryptography, tokenomics, security |
| **[LQ1-SIMULATOR](https://github.com/LaharadevLQ1/LQ1-SIMULATOR)** | Rust simulator with real Falcon-1024, ORCA, HotStuff-2 |
| **[cpqc-agg-paper](https://github.com/LaharadevLQ1/cpqc-agg-paper)** | cPQC-Agg research paper — novel consensus attestation verification |
| **[cpqc-agg-benchmark](https://github.com/LaharadevLQ1/cpqc-agg-benchmark)** | SNARK circuit benchmark (Circom/Groth16) |
| **[lq1-interactive-simulator](https://github.com/LaharadevLQ1/lq1-interactive-simulator)** | Browser-based protocol visualization |

### Measured Results

```
Falcon-1024 verify throughput    10,121 ops/sec/core
ORCA parallel efficiency         95.1% at 5% conflict rate
HotStuff-2 live testnet finality 232ms (Virginia-Oregon)
cPQC-Agg SNARK constraints      95,704 (Merkle + CBDS)
Safety violations (100 rounds)   0
```

### Stack

`Rust` · `Go` · `Falcon-1024` · `ML-KEM` · `SLH-DSA` · `RISC-V` · `Plonky3` · `HotStuff-2`

### Looking for Collaborators

- **Protocol engineers** (Go/Rust) — ORCA scheduler, consensus implementation
- **Cryptographers** — cPQC-Agg review, Falcon-VRF security analysis
- **ZK engineers** — Plonky3 circuit implementation

pavi@lq1.org · Target mainnet: 2027
