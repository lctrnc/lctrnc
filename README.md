# Andrés Sebastián Pirolo

**Independent Researcher & Systems / Computational Scientist** — Buenos Aires, Argentina  
**ORCID:** [0009-0004-3899-1222](https://orcid.org/0009-0004-3899-1222) · **Hugging Face:** [apirolo](https://huggingface.co/apirolo) · **Contact:** `lctrnc1@gmail.com`

---

### Research Focus & Engineering Stack

I design bare-metal, zero-dependency algorithms combining **physical intuition (thermodynamics, non-Hermitian topology, hardware timing noise)** with **low-level C++17, ARM64 NEON (128-bit SIMD), and hardware-level optimization**.

* **Constant-Time Cryptography & Physical Entropy:** Zero-OS-dependency cryptographic engines (`secp256k1` ECDSA, Hedged RFC 6979), compiler value barriers, hardware Data-Independent Timing (`FEAT_DIT`), `dudect` leakage auditing, and NIST SP 800-90B user-space physical seeding.
* **AI Hardware, Quantization & Vector Search:** Quaternary neural networks, non-Hermitian topological low-power GPU/3D-chip routing, Barycentric Simplicial Hashing (ANN search), and projective Shannon sketches for Transformer KV-cache compression.
* **Dynamical Systems, Aerospace & Computational Science:** Distributed Laplacian swarm guidance, chaotic trajectory recovery, deterministic spectral retrosynthesis, and network-level proteome control.

---

### Selected Publications & Repositories

#### Cryptography & Physical Entropy
* **Hardened Constant-Time `secp256k1` Jacobian ECDSA** — Value barriers, hardware DIT, 1,024-byte L1 table, Hedged RFC 6979, 6/6 `dudect` PASS on physical silicon.  
  DOI: [10.5281/zenodo.24964109](https://doi.org/10.5281/zenodo.24964109) · Code: [`lctrnc/secp256k1-hardened-ct-ecdsa`](https://github.com/lctrnc/secp256k1-hardened-ct-ecdsa)
* **NIST SP 800-90B-Audited User-Space Physical Seeder (v2.8)** — Zero-OS-entropy differential timing harvester (`ea_non_iid` + `ea_restart -n`) for PRNGs and cryptographic nonces.  
  DOI: [10.5281/zenodo.19622897](https://doi.org/10.5281/zenodo.19622897) · Code: [`lctrnc/mesi-user-space-seeder-90b`](https://github.com/lctrnc/mesi-user-space-seeder-90b)

#### AI Architectures, Quantization & Memory
* **Dynamic Low-Power GPU Modes: Non-Hermitian Topology and Quaternary Inference Under Adaptive Asymmetry** — Four-state quaternary neural network inference with topological boundary routing and >50% energy reduction.  
  DOI: [10.5281/zenodo.21863492](https://doi.org/10.5281/zenodo.21863492) / [10.5281/zenodo.21856278](https://doi.org/10.5281/zenodo.21856278)
* **Barycentric Simplicial Hashing (BSH)** — Four-state topological hash for Approximate Nearest Neighbor search competitive with Product Quantization at half the memory.  
  DOI: [10.5281/zenodo.20418554](https://doi.org/10.5281/zenodo.20418554) · Model/Repo: [Hugging Face (`apirolo/Barycentric-Simplicial-Hashing`)](https://huggingface.co/apirolo/Barycentric-Simplicial-Hashing)
* **Projective Shannon Sketches for Transformer KV Memory** — Needle rescue under compressed keys on GPT-2.  
  DOI: [10.5281/zenodo.22585939](https://doi.org/10.5281/zenodo.22585939)

#### Dynamical Systems, Aerospace & Scientific Computing
* **Swarm Interceptors: Distributed Laplacian Guidance & Differential Game Defense under Asymmetric Topologies** — 2.31 µs embedded flight kernel with 22.4 KB static footprint.  
  DOI: [10.5281/zenodo.23498190](https://doi.org/10.5281/zenodo.23498190)
* **Information-Theoretic Deficits in Chaotic Trajectory Recovery** — Attractor recurrence, linear participation ratios, and geometric braiding.  
  DOI: [10.5281/zenodo.22683305](https://doi.org/10.5281/zenodo.22683305)
* **PROMETHEUS: 100% Deterministic Spectral Retrosynthesis at Industrial Scale** — Topological first-principles molecular classification and cross-coupling retrosynthesis.  
  DOI: [10.5281/zenodo.18065455](https://doi.org/10.5281/zenodo.18065455) / [10.21203/rs.3.rs-8514617/v1](https://doi.org/10.21203/rs.3.rs-8514617/v1)
* **The Deep Core: Mapping the 0.91% Regulatory Backbone of the Human Proteome** — Network medicine and cancer drug resistance (`DeepDS`).  
  DOI: [10.21203/rs.3.rs-8167100/v1](https://doi.org/10.21203/rs.3.rs-8167100/v1) · Data: [10.5281/zenodo.17646499](https://doi.org/10.5281/zenodo.17646499)

---

### Core Tools & Platforms
`C++17` · `ARM64 NEON (128-bit SIMD)` · `Bare-Metal / Zero-Dependency Systems` · `dudect` · `NIST SP 800-90B` · `Quaternary Neural Networks` · `Spectral Graph Theory` · `LaTeX`

---

### Licensing & Inquiries
Research manuscripts are archived on Zenodo under Creative Commons licenses; original source implementations are released under **PolyForm Noncommercial License 1.0.0** unless otherwise noted. For academic collaborations or licensing inquiries: `lctrnc1@gmail.com`.
