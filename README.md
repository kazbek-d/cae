# ChainAudit Engine (CAE)

**Enterprise-Grade Blockchain Financial Reporting & Audit Infrastructure**  
Developed by **CAE Data LLC** (Austin, Texas)

---

## Overview

**ChainAudit Engine (CAE)** bridges raw on-chain blockchain activity and institutional financial auditing. The platform converts unstructured EVM transaction logs into deterministic, audit-ready financial ledgers aligned with **US GAAP / IFRS** standards and U.S. digital asset reporting mandates.

### Regulatory & Compliance Alignment
CAE is engineered to address U.S. institutional reporting and transparency requirements, including:
* **IRS Form 1099-DA:** Granular transaction-level tracking, cost-basis readiness, and reconciled digital asset reporting.
* **FASB ASU 2023-08:** Fair-value accounting and structured ledger outputs for corporate crypto-asset holdings.
* **US GAAP / IFRS & Audit Trail Integrity:** Deterministic arithmetic (zero floating-point drift) and verifiable provenance from raw on-chain hashes to financial statements.
* **Federal Transparency Standards:** Architecture aligned with evolving U.S. financial data transparency (SEC FDTA) and institutional digital asset governance frameworks.

---

## Current Status: Phase 1 MVP (Implemented)

The current repository contains the working **Phase 1 Core Ingestion & Ledger Prototype** built in **Rust** as a modular workspace.

### Workspace Structure
```text
chain-audit-engine/
├── cae-types/   # Core domain models, ledger schemas, and precise decimal types
├── cae-core/    # Alchemy RPC fetcher, EVM log/token parser, and PostgreSQL ledger persistence
└── cae-api/     # Axum REST API and lightweight HTML inspection dashboard
```

### Implemented Capabilities
* **High-Concurrency EVM Ingestion:** Asynchronous data retrieval from EVM networks via **Alchemy** using `tokio`, `reqwest`, and **Alloy (`alloy 2.0` / `alloy-sol-types`)**.
* **Audit-Grade Numerical Precision:** Exact token amount parsing and ledger calculations using `bigdecimal` to prevent floating-point rounding discrepancies required for financial reconciliation.
* **Wallet-Tracked Ledger Persistence:** Structured relational storage in **PostgreSQL** (`sqlx 0.8`) with wallet address tracking and timestamped transaction records (`chrono`).
* **Inspection Interface:** Modular **Axum (`axum 0.8`)** HTTP API with CORS support (`tower-http`) and an embedded HTML dashboard for verifying ingested ledger entries.
* **Structured Observability:** Diagnostic logging and error handling via `tracing` and `eyre`.

### Phase 1 Tech Stack (In Repository)
* **Core Language & Runtime:** Rust, Tokio
* **Blockchain & Decoding:** Alloy (`alloy`, `alloy-sol-types`), Alchemy RPC
* **Storage & Precision:** PostgreSQL, SQLx, BigDecimal
* **API Layer:** Axum, Serde, Tower-HTTP

---

## Target Enterprise Architecture (Phases 2–4 Roadmap)

To scale from the standalone Rust MVP to enterprise multi-entity workloads in the **Microsoft Azure** ecosystem, CAE follows a phased **Medallion Lakehouse** architecture:

```text
  [EVM Networks / RPC]
           │
           ▼
  ┌───────────────────────────────────────────────┐
  │  Phase 1 (Implemented): Rust Ingestion MVP    │
  │  cae-core (Alloy + Alchemy) -> PostgreSQL     │
  │  cae-api  (Axum REST + HTML Dashboard)        │
  └──────────────────────┬────────────────────────┘
                         │  (Planned Phases 2–4)
                         ▼
  ┌───────────────────────────────────────────────┐
  │  Enterprise Lakehouse (Microsoft Fabric)      │
  │  OneLake Medallion: Bronze -> Silver -> Gold  │
  │  Spark / Delta Lake Reconciliation Pipelines  │
  └──────────────────────┬────────────────────────┘
                         │
                         ▼
  ┌───────────────────────────────────────────────┐
  │  Offline Protocol Intelligence (Azure AI)     │
  │  DeFi Protocol Analysis & Rule Generation     │
  │  -> Audit-Ready GAAP/IFRS & 1099-DA Outputs   │
  └───────────────────────────────────────────────┘
```

### Planned Milestones
- [x] **Phase 1 (Completed — v0.1.0-mvp):** Modular Rust workspace (`cae-types`, `cae-core`, `cae-api`), Alchemy ingestion, precise token parsing, wallet ledger tracking in PostgreSQL, and baseline API/HTML dashboard.
- [ ] **Phase 2:** Expanded DeFi protocol decoders (DEX/lending events), automated reconciliation checks, and streaming event ingestion.
- [ ] **Phase 3:** **Microsoft Fabric & OneLake** integration using Medallion Architecture (Bronze → Silver → Gold) with Spark/Delta Lake batch reconciliation for quarterly financial closes.
- [ ] **Phase 4:** Offline **Azure AI** protocol-study agents to classify newly deployed smart contracts and generate deterministic accounting rules for CPA/audit workflows and Power BI reporting templates.

---

## Organization & Contact

**CAE Data LLC** — Austin, Texas, USA  
**Founder & Principal Architect:** Kazbek Dzarasov

* **Website:** [caedata.io](https://www.caedata.io)
* **LinkedIn:** [linkedin.com/in/kazbek-dzarasov-6769a83a](https://linkedin.com/in/kazbek-dzarasov-6769a83a)
* **Repository:** [github.com/kazbek-d/cae](https://github.com/kazbek-d/cae)
