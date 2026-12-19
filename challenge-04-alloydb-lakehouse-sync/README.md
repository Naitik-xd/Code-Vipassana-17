[← Back to Code Vipassana 17 Master README](../README.md)

# Challenge 04: AlloyDB PostgreSQL 18 Lakehouse Federation, Managed Sync & Direct Apache Iceberg

> **Skill-Ville Challenge 04 Submission (GitHub Repo + Agent Skill + Verified Live Implementation)**
>
> **Agent Skill:** [`.agents/skills/auraretail-alloydb-lab/SKILL.md`](../.agents/skills/auraretail-alloydb-lab/SKILL.md)
> **Step-by-Step Guide:** [`docs/IMPLEMENTATION_GUIDE.md`](./docs/IMPLEMENTATION_GUIDE.md)

This folder contains my end-to-end live implementation of **Project 4: AlloyDB PostgreSQL 18 Lakehouse Federation, Managed Sync & Direct Apache Iceberg** from Google Cloud's *A Day in the Life of an Agentic Data Scientist* series, executed in GCP project **`gdp-event-7jweq3`** in region **`asia-south1`** alongside the reusable **`auraretail-alloydb-lab`** Agent Skill.

![AuraRetail Part 4 Architecture](./docs/images/alloydb_lakehouse_arch.jpg)

---

## Included Agent Skill

This challenge ships an interactive Antigravity-compatible Agent Skill at **[`../.agents/skills/auraretail-alloydb-lab/SKILL.md`](../.agents/skills/auraretail-alloydb-lab/SKILL.md)** (stored in the root `.agents/skills/` directory for automatic discovery) with field troubleshooting notes at **[`troubleshooting.md`](../.agents/skills/auraretail-alloydb-lab/references/troubleshooting.md)**.

The skill encodes:
* **All 3 AlloyDB PostgreSQL 18 integration patterns:** `bigquery_fdw` (`bigquery_server`), `alloydb_sync` (`import_bq_table` + `create_bq_sync_table`), and direct `USING iceberg` + Columnar Engine (`google_columnar_engine_add`).
* **Zero-improvised-SQL guardrail:** Always inspect [`sql/`](./sql/) or rendered SQL before authoring queries.
* **Verified PG 18 constraints:** Per-cluster `serviceAccountEmail` with `roles/bigquery.readSessionUser` (prevents silent empty FDW results), 3-part materialized sync tables, `end-user` BigLake catalog (`databases/` URI segment), and `CREATE EXTENSION alloydb_sync CASCADE` in its own committed transaction.
* **Field-tested fixes:** Passing `--location="${BQ_LOCATION}"` in `03_prepare_euc_iceberg_catalog.sh`, case-insensitive matching for AlloyDB PG 18's lowercase `Custom Scan (columnar scan)`, and AlloyDB Studio web editor `EXPLAIN` guidance.

---

## Architecture & End-to-End Execution Summary

Building directly on `auraretail_ds` and `auraretail_lakehouse` in `gdp-event-7jweq3` (`asia-south1`), I wired all three AlloyDB PostgreSQL 18 lakehouse patterns into **`auraretail-pg18-cluster`** (`2 vCPU` primary instance `auraretail-pg18-primary`):

| Pattern / Stage | Mechanism / Script | Key Verified Outcome (`gdp-event-7jweq3` / `asia-south1`) |
|---|---|---|
| **Setup & Cluster** | `infra/01_enable_apis_and_psa.sh`, `02_create_alloydb_cluster.sh` | Configured VPC Private Services Access; created PG 18.6 cluster (`auraretail-pg18-cluster`) with all 6 lakehouse flags + 5 per-cluster SA IAM roles |
| **Companion EUC Catalog** | `infra/03_prepare_euc_iceberg_catalog.sh`, `01_seed_euc_iceberg_table.py` | Created `auraretail_lakehouse_euc` (`end-user` mode), seeded append-only Iceberg tables (`carrier_sla_metrics`, `historical_vip_fulfillment_log`), and materialized 3-part BQ sync tables |
| **Pattern 1: `bigquery_fdw`** | `sql/02_pattern1_bigquery_fdw.sql` | Real-time pushdown join of `live_checkout_carts` with Part 3's `v_vip_fulfillment_risk` & 4-part `vended-credentials` Iceberg (`3,746.75 ms` SQL / `2,148.3 ms` script) |
| **Pattern 2: `alloydb_sync`** | `sql/03_pattern2_alloydb_sync.sql` | Synced `warehouse_inventory_mirror` (1h mirror, **`0.20 ms`** in-DB) + writable `vip_reroute_queue` (`133` `AUTO_ESCALATED` = `$66,169.39`, `5,927` `PENDING` = `$1,531,974.97`, **`1.71 ms`** in-DB) |
| **Pattern 3: `USING iceberg`** | `sql/04_pattern3_direct_iceberg_tam.sql` | Mounted both EUC Iceberg tables directly; populated Columnar Engine (`status=Usable`); `EXPLAIN (ANALYZE, COSTS OFF)` verified **`Custom Scan (columnar scan)`** in **`2.741 ms`** (`Rows Removed by Columnar Filter: 1169`) |
| **Part 5 Handoff & Rescue** | `sql/05_part5_agent_ready_views.sql`, `06_verify_part4_end_to_end.sql` | Published `v_live_vip_checkout_guard`; executed `trigger_vip_priority_reroute('CART-2026-0001')` logging **`$2,499.00`** protected (`0.22 ms` audit read) |

---

## Live Benchmark Results (`verify_part4_end_to_end()`)

Measured in-database via `SELECT * FROM public.verify_part4_end_to_end();` (`clock_timestamp()`) and over `alloydb-auth-proxy` (`03_verify_part4_end_to_end.py`):

| Pattern / Surface | Storage / Cache | In-DB Latency (`verify_part4_end_to_end`) | Proxy Script Latency | Result Rows | Notes |
|---|---|---:|---:|---:|---|
| **1. `bigquery_fdw` (live view)** | Zero-copy (via BQ) | `3,746.75 ms` | `2,148.3 ms` | `4` | Real-time pushdown |
| **2a. `alloydb_sync` (1h mirror)** | Local AlloyDB heap | **`0.20 ms`** | `62.6 ms` | `4` | Read-only 1h mirror |
| **2b. `alloydb_sync` (writable queue)** | Local AlloyDB heap | **`1.71 ms`** | `65.4 ms` | `2` | Writable copy (`reroute_status` updated) |
| **3. `USING iceberg` (Columnar Engine)** | `status=Usable` | **`4.46 ms`** | `66.5 ms` | `16` | `Custom Scan (columnar scan)` (`2.741 ms` in `EXPLAIN ANALYZE`) |
| **4. Unified Checkout Guard View** | OLTP + Sync + Iceberg | `154.95 ms` | `252.8 ms` | `4` | Part 5 MCP ready |
| **5. VIP Priority Interventions** | Local OLTP audit ledger | **`0.22 ms`** | — | `1` | Revenue protected: **`$2,499.00`** |

---

## Live Execution Screenshots

### 1. AlloyDB PostgreSQL 18 Cluster & Primary Instance (`asia-south1`)
Provisioned `auraretail-pg18-cluster` and `auraretail-pg18-primary` (`POSTGRES_18`, `2 vCPU`) with all 6 lakehouse flags and per-cluster service account IAM bindings.

![AlloyDB PG 18 cluster and primary instance in asia-south1](./screenshots/ss_01_alloydb_pg18_cluster_flags.png)

---

### 2. Pattern 1 (`bigquery_fdw`) Live Checkout Join in AlloyDB Studio
Joined operational `live_checkout_carts` and `storefront_customers` with Part 3's live BigQuery governed view `ft_vip_fulfillment_risk` in AlloyDB Studio (`2.0 s`), showing all 7 operational, synced, and Iceberg tables in the `public` schema.

![Pattern 1 bigquery_fdw live join in AlloyDB Studio](./screenshots/ss_02_pattern1_bigquery_fdw_join.png)

---

### 3. Pattern 2 (`alloydb_sync`) Writable Queue & Periodic Mirror
Verified `vip_reroute_queue` in AlloyDB Studio (`13.8 ms`), confirming **`133`** `AUTO_ESCALATED` VIP orders (`$66,169.39`) alongside **`5,927`** `PENDING` orders (`$1,531,974.97`).

![Pattern 2 alloydb_sync writable queue status in AlloyDB Studio](./screenshots/ss_03_pattern2_alloydb_sync_status.png)

---

### 4. Pattern 3 (`USING iceberg` + Columnar Engine `Custom Scan (columnar scan)`)
Verified both `carrier_sla_metrics_iceberg` and `historical_vip_fulfillment_log_iceberg` as `Usable` in `g_columnar_relations`, with `EXPLAIN (ANALYZE, COSTS OFF)` proving **`Custom Scan (columnar scan)`** (`Rows Removed by Columnar Filter: 1169`, `Seq Scan ... (never executed)`, `Execution Time: 2.741 ms`).

![Pattern 3 USING iceberg Columnar Engine EXPLAIN ANALYZE plan](./screenshots/ss_04_pattern3_columnar_scan_plan.png)

---

### 5. End-to-End Verification & Benchmark Summary (`$2,499.00` VIP Rescue)
Executed both `verify_part4_end_to_end()` and `scripts/03_verify_part4_end_to_end.py`, confirming all 3 patterns, `Custom Scan (columnar scan)`, and `$2,499.00` revenue protected via `trigger_vip_priority_reroute('CART-2026-0001')`.

![Part 4 end-to-end verification and latency benchmark summary](./screenshots/ss_05_live_vip_rescue_ledger.png)

---

## Fixes & Operational Learnings Applied in This Repo

1. **Regional `bq query` Flag in [`infra/03_prepare_euc_iceberg_catalog.sh`](./infra/03_prepare_euc_iceberg_catalog.sh):**
   Added `--location="${BQ_LOCATION}"` to Step `[5/5]` (`sql/00_bq_materialize_sync_sources.sql`) so non-`US` datasets (`asia-south1`) execute consistently.
2. **Case-Insensitive `Custom Scan (columnar scan)` Detection in [`sql/06_verify_part4_end_to_end.sql`](./sql/06_verify_part4_end_to_end.sql) & [`scripts/03_verify_part4_end_to_end.py`](./scripts/03_verify_part4_end_to_end.py):**
   AlloyDB PostgreSQL 18 outputs lowercase `Custom Scan (columnar scan)` in `EXPLAIN` plans rather than CamelCase `ColumnarScan`. Updated both checks to match case-insensitively (`columnarscan` or `columnar scan`) so `ColumnarScan=YES` reports accurately.
3. **AlloyDB Studio Web Editor `EXPLAIN` Behavior in [`docs/IMPLEMENTATION_GUIDE.md`](./docs/IMPLEMENTATION_GUIDE.md):**
   AlloyDB Studio's web Run button wraps queries for pagination and raises `Syntax error at or near "ANALYZE"` on raw `EXPLAIN` statements. Documented using Studio's **Explain** button or running `EXPLAIN (ANALYZE, COSTS OFF)` via `alloydb-auth-proxy` + `psycopg`.
4. **Local Validation Script Fixes in [`tests/validate_project.py`](./tests/validate_project.py):**
   Removed the missing `docs/BLOG_POST.md` check, pointed skill/`AGENTS.md` checks to root `.agents/skills/auraretail-alloydb-lab/` and `AGENTS.md`, and added Windows Git Bash detection via `shutil.which("bash")`.

---

## Challenge Folder Structure

```text
challenge-04-alloydb-lakehouse-sync/
├── data/
│   └── generate_storefront_ops_data.py        # Synthetic storefront customers, carts & EUC Iceberg logs
├── docs/
│   ├── IMPLEMENTATION_GUIDE.md                # Step-by-step runbook (Studio UI + Auth Proxy CLI)
│   └── images/                                # Architecture, 3-pattern matrix & VIP rescue diagrams
├── infra/
│   ├── 01_enable_apis_and_psa.sh              # APIs, Private Services Access & user IAM
│   ├── 02_create_alloydb_cluster.sh           # PG 18 cluster + instance flags + cluster SA IAM
│   ├── 03_prepare_euc_iceberg_catalog.sh      # Companion end-user catalog + BQ sync source tables
│   └── 99_cleanup.sh                          # Safe Challenge 4 teardown (preserves Challenges 1–3)
├── okf_extension/
│   └── alloydb_operational_context.md         # OKF v0.2 context extension for AlloyDB ops views
├── screenshots/                               # 5 verified GCP Console, Studio & Cloud Shell screenshots
├── scripts/
│   ├── 01_seed_euc_iceberg_table.py           # PyIceberg client (`end-user` mode) seeding Iceberg
│   ├── 02_run_sql_suite.py                    # Renders/executes SQL 01–06 + CSV load + sync polling
│   └── 03_verify_part4_end_to_end.py          # Automated latency benchmark & EXPLAIN verification
├── sql/
│   ├── 00_bq_materialize_sync_sources.sql     # 3-part BQ serving tables for alloydb_sync
│   ├── 01_setup_operational_storefront.sql    # Operational storefront & interventions tables
│   ├── 02_pattern1_bigquery_fdw.sql           # Pattern 1: bigquery_fdw (`bigquery_server`)
│   ├── 03_pattern2_alloydb_sync.sql           # Pattern 2: alloydb_sync writable queue + 1h mirror
│   ├── 04_pattern3_direct_iceberg_tam.sql     # Pattern 3: USING iceberg + Columnar Engine
│   ├── 05_part5_agent_ready_views.sql         # v_live_vip_checkout_guard & trigger_vip_priority_reroute()
│   └── 06_verify_part4_end_to_end.sql         # Pure-SQL benchmark & ColumnarScan check
├── tests/
│   └── validate_project.py                    # Zero-cost local validation suite
├── .env.example
├── README.md
└── requirements.txt
```

> **Note:** The companion Agent Skill lives at [`../.agents/skills/auraretail-alloydb-lab/`](../.agents/skills/auraretail-alloydb-lab/) at the repository root so Antigravity and compatible coding agents auto-discover it.

---

## Reproducing Locally / In Your Own GCP Project

1. Ensure Challenges 01 & 03 (`auraretail_ds`, `auraretail_lakehouse`, and `v_vip_fulfillment_risk`) are active in your project & region (`US` or e.g. `asia-south1`).
2. Move into this challenge folder and configure `.env` from [`.env.example`](./.env.example):
   ```bash
   cd challenge-04-alloydb-lakehouse-sync
   cp .env.example .env
   # Set PROJECT_ID, REGION, BQ_LOCATION, EUC_PRIMARY_LOCATION, GCS_LAKEHOUSE_BUCKET, ALLOYDB_PASSWORD, PRINCIPAL_EMAIL
   ```
3. Enable APIs/PSA, provision AlloyDB PostgreSQL 18 (~10–15 min), and prepare the companion `end-user` Iceberg catalog + BigQuery sync tables:
   ```bash
   chmod +x infra/*.sh
   ./infra/01_enable_apis_and_psa.sh
   ./infra/02_create_alloydb_cluster.sh
   python3 -m venv .venv && source .venv/bin/activate
   pip install -r requirements.txt
   ./infra/03_prepare_euc_iceberg_catalog.sh
   ```
4. Execute SQL 01–06 via AlloyDB Auth Proxy (or render with `--render-only` for AlloyDB Studio UI):
   ```bash
   curl -fsSL -o alloydb-auth-proxy \
     https://storage.googleapis.com/alloydb-auth-proxy/v1.18.0/alloydb-auth-proxy.linux.amd64
   chmod +x alloydb-auth-proxy
   set -a && source .env && set +a
   nohup ./alloydb-auth-proxy \
     "projects/${PROJECT_ID}/locations/${REGION}/clusters/${ALLOYDB_CLUSTER_ID}/instances/${ALLOYDB_INSTANCE_ID}" \
     --public-ip --port=5432 >/tmp/alloydb_proxy.log 2>&1 &
   python3 scripts/02_run_sql_suite.py
   python3 scripts/03_verify_part4_end_to_end.py
   ```
5. Run local validation (zero cloud spend) or tear down Challenge 4 resources when done *(keep `auraretail-pg18-cluster` running if moving directly to Challenge 05 ADK + MCP Toolbox!)*:
   ```bash
   python3 tests/validate_project.py
   ./infra/99_cleanup.sh
   ```

## Attribution & License

Based on Project 4 of Google Cloud's *A Day in the Life of an Agentic Data Scientist* series ([`AbiramiSukumaran/project-04-alloydb-lakehouse-sync`](https://github.com/AbiramiSukumaran/project-04-alloydb-lakehouse-sync)), licensed under the [Apache License 2.0](../LICENSE).
