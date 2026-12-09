# chain-audit-engine — Phase 1 Core Rust Workspace

This directory contains the **Phase 1 MVP** Rust workspace for **ChainAudit Engine (CAE)**: deterministic EVM transaction ingestion, exact-precision token parsing, PostgreSQL ledger persistence, and an HTTP inspection API.

For the full platform overview, architectural roadmap (Phases 1–4), and project context, see the root [README.md](../README.md).

---

## Workspace Structure

The module is organized as a Cargo workspace with three crates:

* **`cae-types`** — Shared domain models, transaction intent definitions, and ledger entry structures.
* **`cae-core`** — Asynchronous EVM ingestion engine, RPC data fetching, `bigdecimal` precision parsing, and PostgreSQL persistence.
* **`cae-api`** — Axum REST API and lightweight HTML dashboard for inspecting ingested ledger records.

---

## Tech Stack

* **Language & Runtime:** Rust (`tokio`, `alloy`, `sqlx`, `bigdecimal`, `axum`, `tracing`)
* **Database:** PostgreSQL (metadata and audit ledger layer)
* **Infrastructure:** Docker for local database deployment
* **Inspection UI:** Static HTML dashboard (`cae-api/public/index.html`)

---

## Quick Start

### 1. Database Preparation
Start PostgreSQL and apply the schema from `docker/init/init.sql` using `psql` or your preferred database client.

### 2. Environment Setup
Copy `.env.example` to `.env` in the workspace root and provide your RPC endpoint URLs, API keys, and PostgreSQL connection string.

### 3. Run the Modules
Use `cargo run --bin` to launch the ingestion worker and the API server:

```bash
# Run the ingestion engine
cargo run --bin cae-core

# Start the inspection API server
cargo run --bin cae-api
```

Once `cae-api` is running, open `cae-api/public/index.html` in your browser to inspect the ledger output.
