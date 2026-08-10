# PRISM-Duck: Local-First AI Workspace with DuckDB Orchestration

A deterministic, privacy-first multi-node architecture combining 57 specialized DuckDB tools, 64 Google Apps Script microservices, and single-agent (Pris) reasoning with dynamic context switching (hats).

## Mission

Enable real-time, local-first analytics and AI reasoning over sensitive family/clinical data while maintaining:
- **Zero cloud lock-in** (data lives on your hardware)
- **Cryptographic privacy** (DRUSE encrypted atoms, TTL expiration)
- **Deterministic reproducibility** (same inputs → same outputs, every time)
- **Sub-5-second latency** (DuckDB analytical speed)
- **HIPAA/Medicaid alignment** (Karen scrub validator, audit trails)

## What This Is

A 14-node distributed workspace where:
- **Node 00 (Sentinel)** observes and indexes your entire filesystem via semantic search
- **Node 08 (Librarian)** stores immutable 4KB encrypted atoms in a content-addressed vault
- **Node 01 (Orchestrator)** routes real-time event streams into processing pipelines
- **Nodes 02–13** specialize: budget tracking (CEO), security audits (Security), clinical search (Advocate), etc.
- **Google Fingers** (64 cloud services) handle intake, webhooks, mobile access, and async scheduling
- **Pris + Hats** (single agent + context switching) replace multi-agent swarms, solving VRAM and non-determinism

## Quick Start

### Prerequisites
- Fedora 44
- Python 3.10+
- 8GB+ RAM (Node 08 uses ~6-7GB for Ollama SLM)
- Optional: Obsidian, Flatpak, Podman

### Installation

```bash
# Clone repo
git clone https://github.com/[your-org]/prism-duck.git
cd prism-duck

# Set up playground
mkdir -p ~/PRISM/playground
bash scripts/init.sh

# Load environment
source SHARED/config/env.sh

# Bootstrap Node 00 (Sentinel)
bash SHARED/scripts/bootstrap-sentinel.sh

# Bootstrap Node 08 (Librarian vault)
bash SHARED/scripts/bootstrap-librarian.sh

# Run end-to-end test with synthetic PSL-4 data
bash SHARED/scripts/test_chain.sh
# Query atoms via DuckDB
duckdb ~/PRISM/playground/08_LIBRARIAN/vault/atoms.db

# Search files via Sentinel
source ~/PRISM/playground/SHARED/config/env.sh
agent-fusion --search "query text" --index-path $PRISM_SENTINEL/data/file_index.db

# Start MCP server (bridges AI to workspace)
python3 ~/PRISM/playground/SHARED/scripts/mcp_server.py

# Monitor TTL expiration
duckdb -c "SELECT atom_id, ttl_expires FROM 08_LIBRARIAN/data/ttl_index WHERE ttl_expires < NOW()"
┌─────────────────────────────────────────────────────────────┐
│              PRISM DUCK (14-Node Network)                   │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  NODE 00: SENTINEL (Central Brain / FS Observer)    │   │
│  │  - Agent Fusion (RAG semantic search)                │   │
│  │  - fsquery (SQL file system introspection)           │   │
│  │  - MCP Bridge (AI ↔ Workspace)                       │   │
│  │  - duckdb_zim (offline knowledge)                    │   │
│  │  - anofox-tabular (PII redaction audit)              │   │
│  └──────────────────────────────────────────────────────┘   │
│                          ↑ (Observes all 13 nodes)           │
│  ┌────────────────────────────────────────────────────┐     │
│  │ NODE 08: LIBRARIAN (Immutable Atom Vault)          │     │
│  │ - DuckDB Core (query engine)                        │     │
│  │ - Iceberg, Delta, DuckLake (data lakehouses)       │     │
│  │ - Lance (vector search)                             │     │
│  │ - MinIO (self-hosted S3)                            │     │
│  │ - SQLit, chDB, Apache Iceberg                       │     │
│  └────────────────────────────────────────────────────┘     │
│                   ↑ (Queried by all nodes)                   │
│                                                               │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  NODE 01: ORCHESTRATOR                              │   │
│  │  - Tributary (Kafka streams)                         │   │
│  │  - Dagster-DuckDB (workflow DAGs)                    │   │
│  │  - Routes: Node 00 → Nodes 02–13                    │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                               │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  NODES 02–13 (Specialized Processors)               │   │
│  │  02: CEO (budget/resource) | 03: Architect (schema) │   │
│  │  04: Security (SIEM/audit) | 05: UI (dashboards)   │   │
│  │  06: QA (testing/quality)  | 07: Bridge (federation)│   │
│  │  09: DevOps (ML/synth data)| 10: Auditor (scrub)   │   │
│  │  11: Chaos (stress test)   | 12: Advocate (clinical)│   │
│  │  13: Strategist (geo/graph)                         │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                               │
└─────────────────────────────────────────────────────────────┘
       ↓ (Cloud Sync / Mobile Access)
┌─────────────────────────────────────────────────────────────┐
│         GOOGLE FINGERS (64 Cloud Microservices)             │
├─────────────────────────────────────────────────────────────┤
│  Core (13) | Utility (17) | Extended (34)                   │
│  Status Tracker | Tablet UI | TTL Sync | SSH Bridge        │
└─────────────────────────────────────────────────────────────┘
~/PRISM/playground/
├── 00_SENTINEL/          → File indexing, semantic search, MCP
├── 01_ORCHESTRATOR/      → Event streams, workflow DAGs
├── 02-13_[NODES]/        → Specialized processors
├── 08_LIBRARIAN/
│   └── vault/            → Encrypted atoms (4KB chunks, SHA256 addressed)
├── SHARED/
│   ├── config/
│   │   ├── env.sh        → Environment loader
│   │   ├── duckdb.conf   → DuckDB settings
│   │   └── extensions.sql → Load all 57 extensions
│   └── scripts/
│       ├── init.sh       → Bootstrap all nodes
│       ├── test_chain.sh → End-to-end validation
│       └── mcp_server.py → MCP bridge to local workspace
└── README.md             → This file
User: "Find all IEP discrepancies from August"
  ↓
Node 00 (Sentinel): Semantic search → finds matching clinical notes
  ↓
Node 12 (Advocate): RHealth parser → extracts IEP goals
  ↓
Node 08 (Librarian): DuckDB query → retrieves encrypted atoms
  ↓
Node 10 (Auditor): Splink dedup → flags contradictions
  ↓
Node 04 (Security): Tailpipe anomaly detection → flags unusual patterns
  ↓
Node 05 (UI): PyGWalker dashboard → renders results
  ↓
Response: Visual summary + link to atom records (no raw PHI)
retriever.pysmelter.pyquery_interface.py
---

# DETAILED ARCHITECTURE REPORT

## SYSTEM OVERVIEW

**Total Components:** 57 DuckDB tools + 64 Google Fingers + 4 orchestration layers  
**Nodes:** 14 (each with specialized role)  
**Hardware Target:** Single 8GB VRAM machine (Fedora 44)  
**Retrieval Paradigm:** Atom-based (4KB encrypted chunks, content-addressed)  
**Query Engine:** DuckDB (analytical columnar database)  
**AI Engine:** Ollama (local SLM, single-agent with context-switching hats)  
**Cloud Layer:** Google Apps Script (intake, webhooks, mobile sync) + MotherDuck (DuckDB cloud replica)

---

## THE 57 DUCKS — COMPLETE INVENTORY

### NODE 00: SENTINEL (6 Ducks) — MASTER BRAIN

| # | Name | Purpose | Node |
|---|---|---|---|
| 1 | Agent Fusion | Background filesystem crawler, semantic embeddings → DuckDB index | 00 |
| 2 | fsquery | SQL-queryable file hierarchy (permissions, sizes, timestamps) | 00 |
| 3 | MCP DuckDB Hub | Bridges AI agents to workspace queries (human language → automation) | 00 |
| 4 | duckdb_zim | Offline knowledge aggregator (local Wikipedia, medical wikis) | 00 |
| 5 | Obsidian RAG + MotherDuck | Persistent cloud sync + WAL resilience for vault backups | 00 |
| 6 | anofox-tabular | NER/regex PII detection and redaction validation | 00 |

**Role:** Observes all 13 other nodes. Provides context to AI agents. Validates PII before ingestion.

---

### NODE 01: ORCHESTRATOR (5 Ducks) — EVENT ROUTING

| # | Name | Purpose | Node |
|---|---|---|---|
| 7 | Tributary | Kafka → DuckDB streaming, micro-batching | 01 |
| 8 | Dagster-DuckDB IOManager | Workflow DAGs, versioned asset dependencies | 01 |
| 9 | Duckle | MCP server for AI-safe workspace queries | 01 |
| 10 | Quack Client/Server | Binary serialization over HTTP, inter-node communication | 01 |
| 11 | Agent Data Tracer | Logs autonomous agent conversations as SQL tables | 01 |

**Role:** Routes events from Sentinel → Nodes 02–13. Manages workflow DAGs.

---

### NODE 02: CEO (1 Duck) — BUDGET & RESOURCES

| # | Name | Purpose | Node |
|---|---|---|---|
| 12 | treeline | Budget tracking, resource allocation, transaction modeling | 02 |

**Role:** Tracks FIBI project budgets, waiver allocations, sprint resource planning.

---

### NODE 03: ARCHITECT (3 Ducks) — SCHEMAS & DESIGN

| # | Name | Purpose | Node |
|---|---|---|---|
| 13 | PRQL | Ergonomic pipelined query language (compiles to DuckDB SQL) | 03 |
| 14 | OrionBelt | YAML semantic schemas → optimized DuckDB structures | 03 |
| 15 | Obsidian | Design documentation + embedded DuckDB queries | 03 |

**Role:** Defines canonical schemas, tracks design docs, validates data structures.

---

### NODE 04: SECURITY (1 Duck) — AUDIT & ANOMALY DETECTION

| # | Name | Purpose | Node |
|---|---|---|---|
| 16 | tailpipe | SIEM (Security Information & Event Management), anomaly detection | 04 |

**Role:** Parses multi-cloud logs, detects intrusions, flags access anomalies.

---

### NODE 05: UI (4 Ducks) — DASHBOARDS & VISUALIZATION

| # | Name | Purpose | Node |
|---|---|---|---|
| 17 | Evidence | Markdown → static analytical websites from DuckDB queries | 05 |
| 18 | PyGWalker | Tableau-like interactive drag-drop dashboards | 05 |
| 19 | Obsidian | Text-first design with embedded query execution | 05 |
| 20 | DataCharter | Unified visual explorer + MCP-masked AI sharing | 05 |

**Role:** Renders dashboards for Nodes 02–13. Serves data to mobile/tablet.

---

### NODE 06: QA (7 Ducks) — TESTING & QUALITY GATES

| # | Name | Purpose | Node |
|---|---|---|---|
| 21 | Harlequin | SQL IDE + query history + database explorer | 06 |
| 22 | Rainfrog | Vim-driven terminal TUI viewer | 06 |
| 23 | Marimo | Reactive notebooks (modify query → auto-recalculate downstream) | 06 |
| 24 | Linux eBPF Toolsets | Kernel metrics piped into DuckDB for health verification | 06 |
| 25 | DuckDB Tools Pro / VS Code | Autocomplete, DB explorer, query history | 06 |
| 26 | dbt-duckdb | Data transformation lineage, testing, SQL model sequencing | 06 |
| 27 | Soda Core | Data quality validation, schema drift detection | 06 |

**Role:** Tests all atoms before Karen scrub gate. Validates data integrity.

---

### NODE 07: BRIDGE (6 Ducks) — EXTERNAL DATA FEDERATION

| # | Name | Purpose | Node |
|---|---|---|---|
| 28 | Arrow Database Connectivity (ADBC) | Zero-copy streaming from remote structures | 07 |
| 29 | Airport (Arrow Flight) | Arrow Flight network endpoints for external queries | 07 |
| 30 | Postgres Wire-Protocol Gateway | MotherDuck Postgres-compatible bridge | 07 |
| 31 | pg_duckdb | Embeds DuckDB inside PostgreSQL for analytical offload | 07 |
| 32 | BemiDB | Auto-replicates Postgres write traffic → analytical DuckDB | 07 |
| 33 | Bodo / DuckDB Federation | Join SQLite + Postgres + S3 Parquet in single query | 07 |

**Role:** Federates data from clinic EHRs, cloud storage, provider systems.

---

### NODE 08: LIBRARIAN (10 Ducks) — IMMUTABLE ATOM VAULT

| # | Name | Purpose | Node |
|---|---|---|---|
| 34 | **DuckDB Core** | CENTRAL: Query engine for atom catalog, TTL/TTT indexing | 08 |
| 35 | SQLit Universal TUI | Browser: DuckDB ↔ SQLite ↔ Postgres seamlessly | 08 |
| 36 | DuckLake | Parquet lakehouse with ACID guarantees | 08 |
| 37 | chDB | Embedded ClickHouse OLAP for heavy analytics | 08 |
| 38 | Delta Lake | Transaction-safe enterprise data tables | 08 |
| 39 | Duck Tails | Git-aware queries: query git_log(), file diffs as SQL | 08 |
| 40 | Apache Iceberg | Enterprise data lake catalogs, row pruning, metadata optimization | 08 |
| 41 | Lance DB | Embedded vector search (zero-copy, disk-based ANNS) | 08 |
| 42 | MinIO | Self-hosted S3-compatible object storage | 08 |

**Role:** Central storage. Receives encrypted atoms. Serves queries to all 13 nodes. Immutable ledger.

---

### NODE 09: DEVOPS (8 Ducks) — ML & EXTENSIBILITY

| # | Name | Purpose | Node |
|---|---|---|---|
| 43 | DuckDB .NET ExtensionKit | C# AOT → DuckDB C-API custom extensions | 09 |
| 44 | Manifold-SQL | Java type-safe execution (raw SQL logic → typed classes) | 09 |
| 45 | Kotlin DataFrame | Kotlin scripts + JDBC DuckDB storage | 09 |
| 46 | DuckDB C/C++ Template | Boilerplate for custom C++ extensions | 09 |
| 47 | Ibis | Python DataFrame abstraction → DuckDB SQL | 09 |
| 48 | SQLFrame | PySpark pipelines → optimized local DuckDB SQL | 09 |
| 49 | DuckDB Faker UDF | Synthetic data generation (anonymized schemas) | 09 |
| 50 | Feast | ML feature store (training-serving skew elimination) | 09 |

**Role:** Builds ML pipelines, generates synthetic PSL-4 test data, manages infrastructure as code.

---

### NODE 10: AUDITOR (1 Duck) — PII & HIPAA REDACTION

| # | Name | Purpose | Node |
|---|---|---|---|
| 51 | Splink | Statistical record linkage, deduplication, PHI flagging | 10 |

**Role:** Detects duplicate records (especially duplicated PII). Flags for Karen scrub gate.

---

### NODE 11: CHAOS (1 Duck) — ADVERSARIAL STRESS TESTING

| # | Name | Purpose | Node |
|---|---|---|---|
| 52 | chaoslake | Injects failures (null mutations, duplication, drift), tracks resilience | 11 |

**Role:** Tests pipeline robustness. Analyzes failure patterns.

---

### NODE 12: ADVOCATE (1 Duck) — CLINICAL CASE MANAGEMENT

| # | Name | Purpose | Node |
|---|---|---|---|
| 53 | RHealth | EHR mapping, clinical event narrative search, IEP query | 12 |

**Role:** Searches clinical notes, tracks IEP discrepancies, queries case records.

---

### NODE 13: STRATEGIST (3 Ducks) — SPATIAL & TEMPORAL ANALYTICS

| # | Name | Purpose | Node |
|---|---|---|---|
| 54 | QuackOSM | OpenStreetMap → GeoParquet via DuckDB | 13 |
| 55 | DuckDB-Spatial / httpfs | Time-series, Parquet row-group skipping, remote bucket querying | 13 |
| 56 | DuckDB-Graph | Recursive CTEs, network traversal, knowledge graphs | 13 |

**Role:** Geospatial analysis (venue locations), time-series metrics, graph analytics.

---

## THE 4 ORCHESTRATION LAYERS

### Layer 1: STATUS TRACKER (Step 53)

**What:** One boolean cell in Google Sheet (tower online/offline status)

**Why:** Tells all 64 Google Fingers whether to route data locally or to cloud

**Implementation:**
```javascript
function checkTowerStatus() {
  var sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName("Status");
  return sheet.getRange("B1").getValue(); // true = tower online, false = offline
}
function doGet() {
  return HtmlService.createHtmlOutputFromFile('TabletDashboard');
}
-- Identify conflicts (different values, same record_id)
-- Resolve by last_modified timestamp
-- Archive old local copies before updating
WHERE NOT INssh user@tower-local-ip[ DuckDB / GitHub / Reddit / Tech RSS ] 
                  ↓ (24/7 cloud polling)
      [ GOOGLE FINGERS: Cloud Ingest ]
                  ↓
       [ Google Sheet: "The Duck Nest" ]
                  ↓
   ┌──────────────┴──────────────┐
   ↓ (Tower On)                  ↓ (Tower Off)
[ Local DuckDB httpfs ]        [ MotherDuck Sync ]
   ↓                              ↓
[ Sentinel Morning Report ]  [ Tablet UI View ]
fetchDuckNestUpdates()smelter.pyretriever.pyquery_interface.py~/PRISM/playground/
├── 00_SENTINEL/
│   ├── bin/                    # Agent Fusion, fsquery scripts
│   ├── config/                 # MCP server config, Obsidian sync settings
│   ├── data/
│   │   ├── file_index.db       # fsquery results
│   │   └── semantic_cache.db   # Agent Fusion embeddings
│   └── logs/                   # Crawler logs, sync logs
│
├── 01_ORCHESTRATOR/
│   ├── bin/                    # Tributary, Dagster configs
│   ├── config/                 # DAG definitions, event routes
│   ├── data/                   # Stream buffers, job queue
│   └── logs/
│
├── 02_CEO/ ... 13_STRATEGIST/  # (Similar structure for each node)
│
├── 08_LIBRARIAN/               # CENTRAL VAULT
│   ├── vault/
│   │   ├── atoms/              # 4KB encrypted chunks (by TTL)
│   │   └── indexes/            # TTL/TTT metadata
│   ├── data/
│   │   ├── iceberg/            # Iceberg data lake
│   │   ├── delta/              # Delta Lake tables
│   │   ├── parquet/            # Parquet lakehouses
│   │   └── vectors/            # Lance vector indexes
│   └── bin/                    # DuckDB startup script
│
├── SHARED/
│   ├── config/
│   │   ├── env.sh              # Environment loader (all paths, keys)
│   │   ├── duckdb.conf         # DuckDB settings
│   │   └── extensions.sql      # Load all 57 extensions
│   ├── scripts/
│   │   ├── init.sh             # Bootstrap all nodes
│   │   ├── test_chain.sh       # End-to-end validation
│   │   ├── mcp_server.py       # MCP bridge
│   │   └── backup.sh           # Snapshot playground
│   ├── logs/                   # Centralized logging
│   └── docs/
│       ├── ARCHITECTURE.md     # This structure
│       ├── INSTALLATION.md     # Step-by-step
│       └── NODE_ROLES.md       # What each node does
│
└── README.md                   # Entry point
retriever.pyquery_interface.pyIngress → anofox-tabular (PII detect)
       → Presidio/scrubadub (mask tokens)
       → Karen validator (redaction check)
       → SOURCE_LOG (SHA256 entry)
       → Only then: Atom write to vault
~/PRISM/playground/mnt/project/PRISM_PROD/~/PRISM/playground
