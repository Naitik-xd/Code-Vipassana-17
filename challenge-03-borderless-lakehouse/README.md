[← Back to Code Vipassana 17 Master README](../README.md)

# Challenge 03: Borderless Lakehouse on Apache Iceberg, BigLake Metastore & Credential Vending

> **Skill-Ville Challenge 03 Submission (GitHub Repo + Agent Skill + Verified Live Implementation)**
>
> **Agent Skill:** [`.agents/skills/auraretail-lakehouse-lab/SKILL.md`](../.agents/skills/auraretail-lakehouse-lab/SKILL.md)
> **Executed Walkthrough Notebook:** [`notebooks/03_borderless_lakehouse_walkthrough.ipynb`](./notebooks/03_borderless_lakehouse_walkthrough.ipynb)

This folder contains my end-to-end live implementation of **Project 3: Borderless Lakehouse on Apache Iceberg, BigLake Metastore & Credential Vending** from Google Cloud's *A Day in the Life of an Agentic Data Scientist* series, executed in GCP project **`gdp-event-7jweq3`** in region **`asia-south1`** alongside the reusable **`auraretail-lakehouse-lab`** Agent Skill.

![AuraRetail Borderless Lakehouse Architecture](./docs/images/borderless_lakehouse_arch.jpg)

---

## Included Agent Skill

This challenge ships an interactive Antigravity-compatible Agent Skill at **[`../.agents/skills/auraretail-lakehouse-lab/SKILL.md`](../.agents/skills/auraretail-lakehouse-lab/SKILL.md)** (stored in the root `.agents/skills/` directory for automatic discovery) with field troubleshooting notes at **[`troubleshooting.md`](../.agents/skills/auraretail-lakehouse-lab/references/troubleshooting.md)**.

The skill encodes:
* **Credential Vending IAM separation:** Analysts access Apache Iceberg tables via BigLake catalog roles without blanket GCS bucket IAM.
* **Zero-improvised-SQL guardrail:** Always inspect [`sql/`](./sql/), [`spark/`](./spark/), or [`notebooks/`](./notebooks/) before authoring queries.
* **Multi-engine interoperability:** Managed Service for Apache Spark (`2.3.47` / `GoogleAuthManager`), BigQuery 4-part `P.C.N.T.` joins + Time Travel (`FOR SYSTEM_TIME AS OF`), open-source `PyIceberg` (`X-Iceberg-Access-Delegation: vended-credentials`), and Knowledge Catalog `LookupContext`.
* **Field-tested fixes:** Spark inter-job quota cooldown & `250g` disk sizing, BigQuery `CREATE TEMP TABLE` / split Time Travel queries, dynamic `BQ_LOCATION` for `LookupContext`, and `snapshots=refs` behavior on BigLake REST `loadTable`.

---

## Architecture & End-to-End Execution Summary

Building directly on `auraretail_ds` in `gdp-event-7jweq3` (`asia-south1`), I built an open Apache Iceberg lakehouse with **zero ETL data movement**:

| Stage | Engine / Surface | Key Verified Outcome (`gdp-event-7jweq3` / `asia-south1`) |
|---|---|---|
| **1. APIs, PGA & IAM** | `infra/01_enable_apis_and_iam.sh` | Enabled `biglake`, `dataproc`, `bigquery`, `dataplex`, etc.; enabled Private Google Access on `default` (`asia-south1`); created `auraretail-spark-lakehouse-sa` |
| **2. BigLake Iceberg Catalog** | `infra/02_create_lakehouse_catalog.sh` | Created GCS warehouse `gs://gdp-event-7jweq3-auraretail-lakehouse`, BigLake catalog `auraretail_lakehouse` (`CREDENTIAL_MODE_VENDED_CREDENTIALS`), and namespace `fulfillment` |
| **3. Managed Spark (`v1 -> v3`)** | `spark/01_ingest_partner_iceberg.py` & `02_acid_update_and_schema_evolve.py` | Loaded 3 Iceberg tables (`48` inventory, `30,000` shipments, `16` carrier SLA rows); fixed `583` `BATCH-2026-Q3-C` `CAR-SKYLINE` glitch rows; restocked `WH-APAC-SIN` Apparel (`+600`); evolved `priority_reroute_eligible` & `restock_eta_days` (`v1 -> v2 -> v3`) |
| **4. Open-Source PyIceberg** | `scripts/01_pyiceberg_vended_reader.py` | Read `partner_shipments` & `warehouse_inventory` via `PyArrow` using vended credentials; confirmed evolved columns `PRESENT` and `2,724` priority-reroute-eligible shipments |
| **5. BigQuery 4-Part `P.C.N.T.` Join** | `notebooks/03_borderless_lakehouse_walkthrough.ipynb` | Joined `auraretail_ds` × `auraretail_lakehouse.fulfillment.*` live; surfaced `WH-EU-FRA / CAR-EUROFAST` (`$47,250.21`) and `WH-APAC-SIN / CAR-APACX` (`$43,102.22`) as top VIP revenue-at-risk lanes |
| **6. BigQuery Time Travel Audit** | `sql/02_bq_time_travel_audit.sql` & Notebook Stage 3 | Audited Snapshot `v1` (`2026-12-19 15:41:12 UTC`) vs. current `v3`: proved **`CAR-SKYLINE`** dropped from **`360`** breached VIP orders (**`$91,093.17`**) to **`233`** (**`$57,127.20`**) = **`-127` orders / `-$33,965.97` recovered** |
| **7. Governed View & KC Grounding** | `sql/03_bq_iceberg_write_back_and_kc_view.sql` & `scripts/02_verify_kc_lakehouse_governance.py` | Created `auraretail_ds.v_vip_fulfillment_risk` (`133` `CRITICAL_REROUTE_AND_RESTOCK` orders = `$66,169.39`); verified `5` `@biglake` entries + `LookupContext` YAML in Knowledge Catalog |

---

## Live Execution Results & Screenshots

### 1. BigLake Iceberg REST Catalog (`CREDENTIAL_MODE_VENDED_CREDENTIALS`)
Provisioned `auraretail_lakehouse` in `asia-south1` with auto-provisioned BigLake service account (`blirc-263989049584-0cvrdbhb@gcp-sa-biglakerestcatalog.iam.gserviceaccount.com`) and namespace `fulfillment`.

![BigLake Iceberg REST Catalog describe and namespace output](./screenshots/ss_01_biglake_catalog.png)

---

### 2. Managed Service for Apache Spark (`2.3.47`): Snapshot v1 & Day-2 ACID + Schema Evolution
Executed both Dataproc Serverless PySpark batches in `asia-south1` (`auraretail-p3-ingest-20261219-153925` in `1 min 59 sec` and `auraretail-p3-evolve-20261219-154418` in `2 min 3 sec`), fixing `583` `CAR-SKYLINE` glitch shipments and evolving `partner_shipments` across Snapshots `v1 -> v2 -> v3`.

![Managed Spark Dataproc Serverless Batches succeeded in asia-south1](./screenshots/ss_02_managed_spark_batches.png)

---

### 3. Open-Source `PyIceberg` Read via Credential Vending
Connected standalone Python (`PyIceberg` + `PyArrow`) to `https://biglake.googleapis.com/iceberg/v1/restcatalog` with `X-Iceberg-Access-Delegation=vended-credentials`, verified both evolved columns (`priority_reroute_eligible`, `restock_eta_days`), scanned critical stockout hubs (`WH-APAC-SIN`, `WH-EU-FRA`, `WH-NA-LAX`), and confirmed `2,724` priority-reroute-eligible shipments.

![PyIceberg vended-credentials reader output](./screenshots/ss_03_pyiceberg_vended_read.png)

---

### 4. BigQuery 4-Part `P.C.N.T.` Zero-Copy Join & Time Travel Audit
Executed [`notebooks/03_borderless_lakehouse_walkthrough.ipynb`](./notebooks/03_borderless_lakehouse_walkthrough.ipynb) in BigQuery Studio (`asia-south1`):

#### Top Warehouse & Carrier VIP Revenue-at-Risk Lanes (Stage 1)
* `WH-EU-FRA / CAR-EUROFAST` (`COMPLIANT`): `162` breached VIP orders, **`$47,250.21`** at risk
* `WH-APAC-SIN / CAR-APACX` (`COMPLIANT`): `145` breached VIP orders, **`$43,102.22`** at risk
* `WH-NA-ORD / CAR-SKYLINE` (`COMPLIANT`): `77` breached VIP orders, **`$20,514.05`** at risk

#### Finance Time Travel Audit: Snapshot `v1` vs. Current `v3` (Stage 3)

| Carrier | `v1` Breached VIP Orders | Current Breached VIP Orders | Orders Delta | `v1` Revenue at Risk | Current Revenue at Risk | Revenue Delta (USD) |
|---|---:|---:|---:|---:|---:|---:|
| **`CAR-SKYLINE`** | `360` | `233` | **`-127`** | `$91,093.17` | `$57,127.20` | **`-$33,965.97`** |
| `CAR-APACX` | `206` | `206` | `0` | `$56,013.35` | `$56,013.35` | `$0.00` |
| `CAR-EUROFAST` | `287` | `287` | `0` | `$79,030.41` | `$79,030.41` | `$0.00` |
| `CAR-METROHAUL` | `159` | `159` | `0` | `$46,062.66` | `$46,062.66` | `$0.00` |

| Stage 1: Zero-Copy 4-Part `P.C.N.T.` VIP Risk Chart | Stage 3: BigQuery Time Travel Audit (`CAR-SKYLINE` Fix) |
|---|---|
| ![BigQuery 4-part PCNT VIP revenue-at-risk chart](./screenshots/ss_04_bq_pcnt_vip_risk_chart.png) | ![BigQuery Time Travel audit delta table](./screenshots/ss_05_bq_time_travel_audit.png) |

---

### 5. Governed Executive View (`v_vip_fulfillment_risk`) & Knowledge Catalog Governance
Published `auraretail_ds.v_vip_fulfillment_risk` (`HEALTHY`: `5,175` orders / `$1,359,910.74`; `ELEVATED_SLA_MONITOR`: `725` / `$166,729.26`; `CRITICAL_REROUTE_AND_RESTOCK`: `133` / `$66,169.39`; `HIGH_CHURN_SLA_RECOVERY`: `27` / `$5,334.97`) and verified all `5` `@biglake` entries + `LookupContext` YAML in Knowledge Catalog.

![v_vip_fulfillment_risk action tiers and Knowledge Catalog BigLake entries](./screenshots/ss_06_kc_governance_and_view.png)

---

## Fixes & Operational Learnings Applied in This Repo

1. **Managed Spark Quota Cooldown & Disk Sizing in [`infra/03_run_spark_ingest_and_evolve.sh`](./infra/03_run_spark_ingest_and_evolve.sh):**
   Job 2 initially failed with `Insufficient 'CPUS_ALL_REGIONS' quota` / `DISKS_TOTAL_GB` because `sleep 15` was too brief for Job 1's 12 vCPUs and 1,200 GB default disk allocation to release. Increased cooldown to `sleep 45` and set `spark.dataproc.driver.disk.size=250g` + `spark.dataproc.executor.disk.size=250g` (`750 GB` total).
2. **BigQuery Single-Query `FOR SYSTEM_TIME AS OF` Constraint in [`sql/02_bq_time_travel_audit.sql`](./sql/02_bq_time_travel_audit.sql) & Notebook Stage 3:**
   BigQuery rejects referencing the same table in two CTEs with and without `FOR SYSTEM_TIME AS OF`. Updated `sql/02_bq_time_travel_audit.sql` to materialize `before_fix_v1` into a `CREATE TEMP TABLE`, and updated Stage 3 of [`notebooks/03_borderless_lakehouse_walkthrough.ipynb`](./notebooks/03_borderless_lakehouse_walkthrough.ipynb) to query `v1` and `current` separately and merge in `pandas` (with `AS s` placed before `FOR SYSTEM_TIME AS OF`).
3. **Regional `LookupContext` Location in [`scripts/02_verify_kc_lakehouse_governance.py`](./scripts/02_verify_kc_lakehouse_governance.py):**
   Replaced hardcoded `locations/us` with `os.environ.get("BQ_LOCATION", "US").lower()` so regional BigLake & BigQuery entries (`asia-south1`) resolve cleanly.
4. **BigLake REST `loadTable` Snapshot Ref Behavior:**
   BigLake's Iceberg REST `loadTable` defaults to returning only the active `main` ref snapshot (`v3`) in `PyIceberg` (`snapshots=refs`), whereas Spark's `partner_shipments.snapshots` metadata table and BigQuery `FOR SYSTEM_TIME AS OF` preserve full `v1 -> v2 -> v3` history.
5. **Local Validation Script Fixes in [`tests/validate_project.py`](./tests/validate_project.py):**
   Removed the missing `docs/BLOG_POST.md` check, pointed skill/`AGENTS.md` checks to the root `.agents/skills/auraretail-lakehouse-lab/` and `AGENTS.md`, and added Windows Git Bash detection via `shutil.which("bash")`.

---

## Challenge Folder Structure

```text
challenge-03-borderless-lakehouse/
├── data/
│   └── generate_partner_logistics_data.py        # Deterministic partner logistics CSV generator
├── docs/
│   ├── IMPLEMENTATION_GUIDE.md                   # Step-by-step runbook + screenshot checklist
│   └── images/                                   # Architecture, credential vending & impact diagrams
├── infra/
│   ├── 01_enable_apis_and_iam.sh                 # APIs, Private Google Access & Spark/analyst IAM
│   ├── 02_create_lakehouse_catalog.sh            # GCS bucket + BigLake Iceberg REST catalog
│   ├── 03_run_spark_ingest_and_evolve.sh         # Managed Spark Jobs 1 & 2 (with 45s cooldown + 250g disk)
│   └── 99_cleanup.sh                             # Safe Challenge 3 teardown (preserves auraretail_ds)
├── notebooks/
│   └── 03_borderless_lakehouse_walkthrough.ipynb # Executed notebook with live outputs & charts
├── okf_extension/
│   └── fulfillment_tables_context.md             # OKF v0.2 extension for Part 2 auraretail-churn-context
├── optional_aws_federation/
│   ├── README.md                                 # Optional BYO-AWS Glue / S3 federation blueprint
│   └── setup_aws_glue_federated_catalog.sh       # Verified GA `gcloud biglake` Glue federation script
├── screenshots/                                  # 6 verified GCP Console & Cloud Shell screenshots
├── scripts/
│   ├── 01_pyiceberg_vended_reader.py             # OSS PyIceberg client via vended credentials
│   └── 02_verify_kc_lakehouse_governance.py      # Knowledge Catalog SearchEntries + LookupContext check
├── spark/
│   ├── 01_ingest_partner_iceberg.py              # Managed Spark Job 1: Snapshot v1 ingest
│   └── 02_acid_update_and_schema_evolve.py       # Managed Spark Job 2: ACID UPDATE + schema evolution
├── sql/
│   ├── 01_bq_zero_copy_vip_risk_join.sql         # 4-part P.C.N.T. join with auraretail_ds
│   ├── 02_bq_time_travel_audit.sql               # Snapshot v1 vs. current audit (TEMP TABLE fix)
│   └── 03_bq_iceberg_write_back_and_kc_view.sql  # Governed view auraretail_ds.v_vip_fulfillment_risk
├── tests/
│   └── validate_project.py                       # Zero-cost local validation suite
├── .env.example
├── README.md
└── requirements.txt
```

> **Note:** The companion Agent Skill lives at [`../.agents/skills/auraretail-lakehouse-lab/`](../.agents/skills/auraretail-lakehouse-lab/) at the repository root so Antigravity and compatible coding agents auto-discover it.

---

## Reproducing Locally / In Your Own GCP Project

1. Ensure `auraretail_ds` from Challenge 01 is loaded in your project & target region (`US` or e.g. `asia-south1`).
2. Move into this challenge folder and configure `.env` from [`.env.example`](./.env.example) (match `BQ_LOCATION` and `LAKEHOUSE_PRIMARY_LOCATION` to `auraretail_ds`):
   ```bash
   cd challenge-03-borderless-lakehouse
   cp .env.example .env
   # Set PROJECT_ID, REGION, BQ_LOCATION, LAKEHOUSE_PRIMARY_LOCATION, GCS_LAKEHOUSE_BUCKET, PRINCIPAL_EMAIL
   ```
3. Enable APIs/IAM, provision BigLake Iceberg REST Catalog, and run Managed Spark Jobs 1 & 2:
   ```bash
   chmod +x infra/*.sh
   ./infra/01_enable_apis_and_iam.sh
   ./infra/02_create_lakehouse_catalog.sh
   ./infra/03_run_spark_ingest_and_evolve.sh
   ```
4. Verify open-source `PyIceberg` Credential Vending, create the governed view, and verify Knowledge Catalog governance:
   ```bash
   python3 -m venv .venv && source .venv/bin/activate
   pip install -r requirements.txt
   source .env
   python3 scripts/01_pyiceberg_vended_reader.py
   sed "s/YOUR_PROJECT_ID/${PROJECT_ID}/g" sql/03_bq_iceberg_write_back_and_kc_view.sql \
     | bq --project_id="${PROJECT_ID}" query --location="${BQ_LOCATION}" --use_legacy_sql=false
   python3 scripts/02_verify_kc_lakehouse_governance.py
   ```
5. Upload [`notebooks/03_borderless_lakehouse_walkthrough.ipynb`](./notebooks/03_borderless_lakehouse_walkthrough.ipynb) via **BigQuery Explorer → Notebooks → Upload notebook**, set `PROJECT_ID` and `BQ_LOCATION`, and run Stages 0–4.
6. Run local validation (zero cloud spend) or tear down Challenge 3 resources when done *(keep active if moving directly to Challenge 04 AlloyDB Lakehouse Federation!)*:
   ```bash
   python3 tests/validate_project.py
   ./infra/99_cleanup.sh
   ```

## Attribution & License

Based on Project 3 of Google Cloud's *A Day in the Life of an Agentic Data Scientist* series ([`AbiramiSukumaran/project-03-borderless-lakehouse`](https://github.com/AbiramiSukumaran/project-03-borderless-lakehouse)), licensed under the [Apache License 2.0](../LICENSE).
