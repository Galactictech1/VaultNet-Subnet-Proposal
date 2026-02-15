<div align="center">

# 🔐 VaultNet

### Privacy-Preserving AI Data Marketplace on Bittensor

*Unlocking enterprise-grade AI training data through zero-knowledge privacy and decentralized incentives.*

[![Bittensor Subnet Ideathon](https://img.shields.io/badge/Bittensor-Subnet%20Ideathon%202026-7C3AED?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMjQiIGhlaWdodD0iMjQiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+PGNpcmNsZSBjeD0iMTIiIGN5PSIxMiIgcj0iMTAiIGZpbGw9IndoaXRlIi8+PC9zdmc+)](https://www.hackquest.io/hackathons/Bittensor-Subnet-Ideathon)
[![Round I](https://img.shields.io/badge/Round%20I-Ideathon-00C853?style=for-the-badge)]()
[![Status](https://img.shields.io/badge/Status-Submitted-blue?style=for-the-badge)]()

---

**ZK-SNARKs** · **AI Quality Scoring** · **Compliance Automation** · **Bittensor Native**

</div>

---

## 📋 Overview

VaultNet is a proposed Bittensor subnet that creates a **decentralized, privacy-preserving marketplace** for AI training data. It enables enterprises, institutions, and individuals to contribute high-quality datasets for AI model training while **cryptographically guaranteeing** that raw data is never exposed.

The most valuable AI training data like medical records, financial transactions, and legal documents, sits locked behind organizational walls due to privacy regulations and liability concerns. **VaultNet solves this** by combining zero-knowledge proofs, AI-driven quality assessment, and Bittensor's decentralized incentive model.

<div align="center">

| | |
|:--|:--|
| **Subnet Name** | VaultNet |
| **Token** | VAULT (alpha) |
| **Target Market** | AI Training Data |
| **Privacy Tech** | zk-SNARKs (Groth16) + Differential Privacy |
| **Miner Task** | Data Quality Assessment + ZK Proof Generation |
| **Validator Task** | Proof Verification + Quality Scoring |

</div>

---

## 🎯 The Problem

<table>
<tr>
<td width="33%" align="center">
<h3>📊 Data Scarcity</h3>
<p>High-quality, domain-specific datasets are scarce and expensive. Synthetic data cannot replace real-world distributions for critical AI applications.</p>
</td>
<td width="33%" align="center">
<h3>🔒 Regulatory Pressure</h3>
<p>GDPR, CCPA, HIPAA, and the EU AI Act impose severe penalties for improper data sharing. Enterprises cannot risk contributing data without guarantees.</p>
</td>
<td width="33%" align="center">
<h3>🌐 Bittensor's Gap</h3>
<p>129+ subnets and growing institutional interest, but no subnet enables privacy-preserving enterprise data contribution.</p>
</td>
</tr>
</table>

---

## ⚙️ How It Works

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   1. SUBMIT  │────▶│  2. ASSESS   │────▶│  3. VERIFY  │────▶│   4. LIST   │────▶│  5. CONSUME  │
│              │     │              │     │              │     │              │     │              │
│ Data provider│     │ Miners run   │     │ Validators   │     │ Verified     │     │ AI devs buy  │
│ uploads      │     │ AI quality + │     │ verify ZK    │     │ datasets on  │     │ access via   │
│ encrypted    │     │ ZK proofs +  │     │ proofs &     │     │ marketplace  │     │ compute-to-  │
│ dataset      │     │ compliance   │     │ cross-check  │     │ with badges  │     │ data pattern │
└──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
      IPFS              ML + ZK             On-chain              VAULT token          Raw data never
   + Substrate          Groth16           verification            + certificates         exposed
```

---

## 🧠 Mechanism Design

VaultNet qualifies as a genuine **proof of intelligence**, miners must perform computationally non-trivial AI tasks that cannot be shortcut.

### Emission Split
Following Bittensor's standard model: **41% Miners · 41% Validators · 18% Subnet Owner**

### Composite Miner Score

```
Score = 0.40 × DQS + 0.35 × PCS + 0.25 × TTP
```

| Dimension | Weight | What It Measures |
|:--|:--:|:--|
| **Data Quality Score (DQS)** | 40% | AI-assessed completeness, accuracy, diversity, and utility |
| **Privacy Compliance Score (PCS)** | 35% | ZK proof correctness and efficiency; differential privacy rigor |
| **Timeliness & Throughput (TTP)** | 25% | Processing speed, volume per epoch, uptime reliability |

> Miners below a **0.3 threshold** receive zero emissions, no free-riding.

### Anti-Gaming Defenses

| Threat | Defense |
|:--|:--|
| Sybil attacks | Stake-weighted registration + progressive reputation (10+ epochs) |
| Data poisoning | Cross-validation by multiple validators + statistical outlier detection |
| Lazy mining | Unique task assignment with cryptographic commitment |
| ZK proof forgery | On-chain verifier contract; invalid proofs = immediate zero score |
| Validator collusion | Yuma Consensus penalizes deviations from majority |

---

## 🏗️ Technical Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    VAULTNET SUBNET                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │   Data       │  │   Privacy   │  │    AI Quality       │ │
│  │   Ingestion  │  │   Engine    │  │    Engine           │ │
│  │             │  │             │  │                     │ │
│  │  IPFS +     │  │  zk-SNARKs  │  │  PyTorch models,    │ │
│  │  AES-256    │  │  (Groth16)  │  │  statistical        │ │
│  │  encryption │  │  + Google   │  │  profilers,         │ │
│  │             │  │  DP library │  │  anomaly detectors  │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
│                                                             │
│  ┌─────────────────────────┐  ┌───────────────────────────┐ │
│  │     Marketplace         │  │     Consensus Layer       │ │
│  │                         │  │                           │ │
│  │  Bittensor EVM          │  │  Bittensor Substrate      │ │
│  │  Smart contracts for    │  │  Yuma Consensus           │ │
│  │  data access tokens     │  │  Taoflow emission model   │ │
│  └─────────────────────────┘  └───────────────────────────┘ │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Privacy Technology Stack

| Technology | Purpose |
|:--|:--|
| **zk-SNARKs (Groth16)** | Prove data properties without revealing data, via snarkjs + circom circuits |
| **Differential Privacy** | Calibrated noise to prevent re-identification, Google DP library |
| **Compute-to-Data** | AI models train on data without accessing raw data |
| **K-Anonymity / L-Diversity** | Automated generalization pipelines prevent singling out |
| **Homomorphic Encryption** | Planned for v2, compute directly on encrypted data (Microsoft SEAL) |

---

## 📊 Market Opportunity

<div align="center">

| Market Segment | 2025 Size | 2030 Projection | CAGR |
|:--|:--:|:--:|:--:|
| AI Training Data | $4.2B | $30B+ | ~38% |
| Privacy-Enhancing Tech | $2.7B | $25B+ | ~42% |
| Decentralized Data Markets | $0.8B | $12B+ | ~55% |

*Sources: Grand View Research, MarketsandMarkets, Messari (2025 estimates)*

</div>

### Why Now?

- **EU AI Act** in full enforcement (2025–2026), enterprises must prove data compliance
- **TAO halving** (Dec 2025) cut emissions 50%, high-value subnets with real demand are critical
- **Institutional interest surging**: Grayscale Bittensor Trust (GTAO), BitGo custody, Safello Staked TAO ETP
- **No existing Bittensor subnet** addresses privacy-preserving enterprise data exchange

---

## 🏆 Competitive Advantage

### Within Bittensor

| Subnet | What It Does | Gap VaultNet Fills |
|:--|:--|:--|
| Storb (SN26) | Decentralized object storage | No privacy, no quality scoring, no marketplace |
| Dojo (SN52) | Crowdsourced human-labeled data | Not privacy-preserving enterprise data |
| Data Universe (SN13) | Web data scraping at scale | Public data only, can't handle regulated datasets |

### Outside Bittensor

| Competitor | Approach | VaultNet Advantage |
|:--|:--|:--|
| Ocean Protocol | Data marketplace with compute-to-data | Fully decentralized; ZK proofs > container-based trust; AI quality built-in |
| Oasis Network | Privacy-enabled L1 with TEE-based compute | Focused data marketplace, not general L1; ZK > TEE |
| Nillion | Blind computation via MPC | ZK proofs + AI quality; purpose-built for training data |
| Snowflake | Centralized enterprise data exchange | Decentralized, permissionless, privacy-native |

### Defensible Moat

- **Network Effects**: More data providers → more AI consumers → more miners
- **Bittensor Integration**: Native access to 129+ subnets as data sources and consumers
- **ZK-Native Design**: Cryptographic privacy, not hardware-dependent TEEs
- **AI Quality Layer**: Automated, incentivized quality assessment no competitor combines with privacy

---

## 🗺️ Roadmap

| Phase | Timeline | Milestones |
|:--|:--|:--|
| **Foundation** | Q1 2026 | Testnet deployment, core miner/validator code, ZK circuits, synthetic data tests |
| **Launch** | Q2 2026 | Mainnet registration, marketplace UI v1, first 10 miners, 100+ datasets |
| **Growth** | Q3–Q4 2026 | Enterprise API, cross-subnet integrations, 50+ miners, 1K+ datasets |
| **Scale** | 2027 | Homomorphic encryption, multi-chain bridges, $500K+ organic revenue |
| **Ecosystem** | 2027+ | Data DAO governance, automated compliance, default privacy layer for Bittensor |

---

## 📁 Deliverables

| Deliverable | Description |
|:--|:--|
| 📄 [`VaultNet_Subnet_Proposal.pdf`](docs/VaultNet_Subnet_Proposal.pdf) | Full 17-page subnet design proposal |
| 📊 [`VaultNet_Pitch_Deck_Slides.pdf`](docs/VaultNet_Pitch_Deck_Slides.pdf) | 10-slide business pitch deck |
| 📊 [`VaultNet_Pitch_Deck_Slides.pptx`](docs/VaultNet_Pitch_Deck_Slides.pptx) | 10-slide business pitch deck |

---

## 🔧 Proposed Tech Stack

<div align="center">

| Layer | Technologies |
|:--|:--|
| **Privacy Engine** | Circom, snarkjs (Groth16), Google Differential Privacy library |
| **AI Quality** | Python, PyTorch, statistical profilers, anomaly detectors |
| **Storage** | IPFS, AES-256 encryption |
| **Marketplace** | Solidity (Bittensor EVM), React |
| **Consensus** | Bittensor Substrate (Rust), Yuma Consensus, Taoflow |
| **Backend** | Node.js, Python |

</div>

---

## 👥 About

VaultNet was designed for the **Bittensor Subnet Ideathon 2026 Round I**, hosted by [HackQuest](https://www.hackquest.io/hackathons/Bittensor-Subnet-Ideathon) in collaboration with the Opentensor Foundation.

---

<div align="center">

**VaultNet: Where AI meets privacy. Where data meets trust. Where Bittensor meets enterprise.**

---

*Built for the Bittensor ecosystem · Powered by zero-knowledge proofs · Designed for enterprise adoption*

</div>
