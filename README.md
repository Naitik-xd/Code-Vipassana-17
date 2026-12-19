# Code Vipassana 17 — Skill-Ville Challenges

> **Single-Repository Portfolio for All 5 Code Vipassana 17 Challenges**
>
> **Repository:** [`Naitik-xd/Code-Vipassana-17`](https://github.com/Naitik-xd/Code-Vipassana-17)
> **Agent Instructions:** [`AGENTS.md`](./AGENTS.md)

This repository consolidates all **5 Code Vipassana 17 (Skill-Ville) challenges** into a single, modular monorepo. Each challenge lives in its own self-contained folder with its own `README.md`, code, infrastructure scripts, notebooks, and verification screenshots, while reusable **Agent Skills** are registered at the repository root under [`.agents/skills/`](./.agents/skills/) for automatic discovery.

---

## Challenges Index

| # | Challenge | Status | Folder & README | Agent Skill | Core Stack & Highlights |
|---:|---|---|---|---|---|
| **01** | **A Day in the Life of an Agentic Data Scientist** | ✅ Completed | [`challenge-01-agentic-data-scientist/`](./challenge-01-agentic-data-scientist/README.md) | [`auraretail-agentic-ds`](./.agents/skills/auraretail-agentic-ds/SKILL.md) | BigQuery Data Canvas, Colab Enterprise DSA, `bigframes` 2.0 (`ROC-AUC 0.894`), BQML (`BOOSTED_TREE` + `ARIMA_PLUS`), Managed Spark 4.0 |
| **02** | **Semantic Data Prep, Unstructured Enrichment & Context Sets** | ✅ Completed | [`challenge-02-knowledge-catalog-semantics/`](./challenge-02-knowledge-catalog-semantics/README.md) | [`auraretail-kc-lab`](./.agents/skills/auraretail-kc-lab/SKILL.md) | Knowledge Catalog, Object Tables + Gemini PDF extraction, Data Profiling & AutoDQ, Business Glossary, OKF v0.2 (`kcmd`), `LookupContext` API, Remote MCP (`15` tools), `$605.8k → $17.7k` delta |
| **03** | **Borderless Lakehouse (Apache Iceberg & BigLake)** | ✅ Completed | [`challenge-03-borderless-lakehouse/`](./challenge-03-borderless-lakehouse/README.md) | [`auraretail-lakehouse-lab`](./.agents/skills/auraretail-lakehouse-lab/SKILL.md) | BigLake Iceberg REST Catalog (`vended-credentials`), Managed Spark `2.3.47` (`v1 -> v3` ACID + Schema Evolution), PyIceberg, BigQuery 4-part `P.C.N.T.` + Time Travel (`-$33,965.97` delta), `v_vip_fulfillment_risk` |
| **04** | **AlloyDB PG 18 Lakehouse Federation, Sync & Direct Iceberg** | ✅ Completed | [`challenge-04-alloydb-lakehouse-sync/`](./challenge-04-alloydb-lakehouse-sync/README.md) | [`auraretail-alloydb-lab`](./.agents/skills/auraretail-alloydb-lab/SKILL.md) | AlloyDB PG 18 (`bigquery_fdw`, `alloydb_sync` `0.20 ms` mirror + `133` `AUTO_ESCALATED` queue, `USING iceberg` + Columnar Engine `2.741 ms`), `$2,499.00` live VIP rescue |
| **05** | *Challenge 05 — TBD* | ⏳ Upcoming | [`challenge-05/`](./challenge-05/README.md) | *TBD* | Placeholder ready for Challenge 05 implementation & docs |

---

## Completed Highlights

### Challenge 01 — A Day in the Life of an Agentic Data Scientist
* **Full Walkthrough & Metrics:** [`challenge-01-agentic-data-scientist/README.md`](./challenge-01-agentic-data-scientist/README.md)
* **Executed Notebook:** [`01_day_in_the_life_dsa_walkthrough.ipynb`](./challenge-01-agentic-data-scientist/notebooks/01_day_in_the_life_dsa_walkthrough.ipynb)
* **Agent Skill:** [`auraretail-agentic-ds/SKILL.md`](./.agents/skills/auraretail-agentic-ds/SKILL.md)
* **Verified Outcomes (GCP Project `gdp-event-dp5kqq`):**
  * Loaded 4 AuraRetail BigQuery tables (`customers`, `orders`, `support_tickets`, `web_events`) and 2 analytics views, plus joined `sample_marketing_campaigns.csv`.
  * Built a zero-copy `bigframes` 2.0 `XGBClassifier` pipeline (`ROC-AUC = 0.894091`, `allow_large_results = False`).
  * Persisted BigQuery ML `churn_boosted_tree_v1` (`ROC-AUC = 0.883982`) with `ML.GLOBAL_EXPLAIN` / `ML.EXPLAIN_PREDICT` and a 30-day `ARIMA_PLUS` forecast (`revenue_arima_plus_v1`).
  * Segmented 5,000 customers via Managed Spark 4.0 (`DataprocSparkSession` + `PCA` + `KMeans`) and audited cryptic column metadata gaps via `INFORMATION_SCHEMA.COLUMN_FIELD_PATHS`.

### Challenge 02 — Semantic Data Prep, Unstructured Enrichment & Context Sets
* **Full Walkthrough & Metrics:** [`challenge-02-knowledge-catalog-semantics/README.md`](./challenge-02-knowledge-catalog-semantics/README.md)
* **Executed Notebook:** [`02_semantic_prep_and_grounded_ds.ipynb`](./challenge-02-knowledge-catalog-semantics/notebooks/02_semantic_prep_and_grounded_ds.ipynb)
* **Agent Skill:** [`auraretail-kc-lab/SKILL.md`](./.agents/skills/auraretail-kc-lab/SKILL.md)
* **Verified Outcomes (GCP Project `gdp-event-7jweq3`, Region `asia-south1`):**
  * Configured the 3-identity Knowledge Catalog IAM matrix, generated policy PDFs (`refund_policy.pdf`, `vip_tier_sla_handbook.pdf`), and indexed them in BigQuery Object Table `auraretail_ds.obj_policy_documents`.
  * Ran Knowledge Catalog Data Profiling (`customers`, `orders`), AutoDQ (`auraretail-dq-orders`), and created `auraretail-business-glossary` (2 categories, 4 terms) + certified `queries/vip-refund-eligible-net-revenue`.
  * Published [`okf_bundle/`](./challenge-02-knowledge-catalog-semantics/okf_bundle/) (`9/9` entries) to `auraretail-churn-context` via `@google-cloud/kcmd`, verified `LookupContext` (`3,103` YAML chars), and discovered **15 live tools** via Remote MCP (`https://dataplex.googleapis.com/mcp`, `2025-11-25`).
  * Extracted `FIN-POL-2026-04` JSON rules via Gemini (`gemini-3-flash-preview`) and proved the 5:00 PM query accuracy delta: **`$605,831.91`** (ungrounded) → **`$17,653.70`** (grounded).

### Challenge 03 — Borderless Lakehouse on Apache Iceberg, BigLake Metastore & Credential Vending
* **Full Walkthrough & Metrics:** [`challenge-03-borderless-lakehouse/README.md`](./challenge-03-borderless-lakehouse/README.md)
* **Executed Notebook:** [`03_borderless_lakehouse_walkthrough.ipynb`](./challenge-03-borderless-lakehouse/notebooks/03_borderless_lakehouse_walkthrough.ipynb)
* **Agent Skill:** [`auraretail-lakehouse-lab/SKILL.md`](./.agents/skills/auraretail-lakehouse-lab/SKILL.md)
* **Verified Outcomes (GCP Project `gdp-event-7jweq3`, Region `asia-south1`):**
  * Provisioned GCS warehouse `gs://gdp-event-7jweq3-auraretail-lakehouse` + BigLake Iceberg REST Catalog `auraretail_lakehouse` in `CREDENTIAL_MODE_VENDED_CREDENTIALS` mode (`fulfillment` namespace).
  * Executed Managed Spark (`2.3.47`) Jobs 1 & 2 to ingest `48` inventory, `30,000` shipment, and `16` carrier SLA rows (`v1`), fix `583` `BATCH-2026-Q3-C` `CAR-SKYLINE` glitch rows, restock `WH-APAC-SIN` Apparel (`+600`), and evolve `priority_reroute_eligible` + `restock_eta_days` (`v1 -> v2 -> v3`).
  * Verified zero-copy OSS reads via `PyIceberg` + `PyArrow` (`2,724` priority-reroute-eligible shipments), BigQuery 4-part `P.C.N.T.` joins, and BigQuery Time Travel proving `CAR-SKYLINE` VIP revenue-at-risk dropped from **`$91,093.17`** (`360` orders) to **`$57,127.20`** (`233` orders, **`-$33,965.97`** delta).
  * Published `auraretail_ds.v_vip_fulfillment_risk` (`133` `CRITICAL_REROUTE_AND_RESTOCK` orders = `$66,169.39`) and verified `5` `@biglake` entries + `LookupContext` YAML in Knowledge Catalog.

### Challenge 04 — AlloyDB PostgreSQL 18 Lakehouse Federation, Managed Sync & Direct Apache Iceberg
* **Full Walkthrough & Metrics:** [`challenge-04-alloydb-lakehouse-sync/README.md`](./challenge-04-alloydb-lakehouse-sync/README.md)
* **Implementation Guide:** [`docs/IMPLEMENTATION_GUIDE.md`](./challenge-04-alloydb-lakehouse-sync/docs/IMPLEMENTATION_GUIDE.md)
* **Agent Skill:** [`auraretail-alloydb-lab/SKILL.md`](./.agents/skills/auraretail-alloydb-lab/SKILL.md)
* **Verified Outcomes (GCP Project `gdp-event-7jweq3`, Region `asia-south1`):**
  * Provisioned AlloyDB PostgreSQL 18.6 (`auraretail-pg18-cluster` / `auraretail-pg18-primary`, `2 vCPU`) with VPC Private Services Access, all 6 lakehouse flags enabled at creation time, and 5 per-cluster SA IAM roles.
  * Created companion `end-user` BigLake catalog `auraretail_lakehouse_euc` (`carrier_sla_metrics`, `historical_vip_fulfillment_log`) + materialized 3-part BigQuery sync serving tables (`vip_fulfillment_risk_snapshot`, `warehouse_inventory_snapshot`).
  * Verified all 3 patterns side-by-side (`verify_part4_end_to_end()`): **`bigquery_fdw`** live pushdown (`3,746.75 ms` SQL / `2,148.3 ms` proxy), **`alloydb_sync`** 1h mirror (`0.20 ms` SQL) & writable `vip_reroute_queue` (`133` `AUTO_ESCALATED` = `$66,169.39`, `1.71 ms` SQL), and **`USING iceberg`** with Columnar Engine `Usable` + **`Custom Scan (columnar scan)`** (`2.741 ms` in `EXPLAIN ANALYZE`).
  * Published `v_live_vip_checkout_guard` and executed `trigger_vip_priority_reroute('CART-2026-0001')` protecting **`$2,499.00`** in live checkout revenue (`0.22 ms` ledger check).

---

## Repository Structure

```text
Code-Vipassana-17/
├── .agents/
│   └── skills/                                 # Auto-discovered Agent Skills across all challenges
│       ├── auraretail-agentic-ds/              # Challenge 01 skill + troubleshooting reference
│       ├── auraretail-kc-lab/                  # Challenge 02 skill + troubleshooting reference
│       ├── auraretail-lakehouse-lab/           # Challenge 03 skill + troubleshooting reference
│       └── auraretail-alloydb-lab/             # Challenge 04 skill + troubleshooting reference
├── challenge-01-agentic-data-scientist/        # ✅ Challenge 01 (complete implementation + 9 screenshots)
│   ├── config/
│   ├── data/
│   ├── infra/
│   ├── notebooks/
│   ├── screenshots/
│   ├── sql/
│   ├── .env.example
│   ├── README.md
│   └── requirements.txt
├── challenge-02-knowledge-catalog-semantics/   # ✅ Challenge 02 (complete implementation + 7 screenshots)
│   ├── docs/
│   ├── eval/
│   ├── infra/
│   ├── knowledge_signals/
│   ├── notebooks/
│   ├── okf_bundle/
│   ├── screenshots/
│   ├── scripts/
│   ├── sql/
│   ├── tests/
│   ├── .env.example
│   ├── README.md
│   └── requirements.txt
├── challenge-03-borderless-lakehouse/          # ✅ Challenge 03 (complete implementation + 6 screenshots)
│   ├── data/
│   ├── docs/
│   ├── infra/
│   ├── notebooks/
│   ├── okf_extension/
│   ├── optional_aws_federation/
│   ├── screenshots/
│   ├── scripts/
│   ├── spark/
│   ├── sql/
│   ├── tests/
│   ├── .env.example
│   ├── README.md
│   └── requirements.txt
├── challenge-04-alloydb-lakehouse-sync/        # ✅ Challenge 04 (complete implementation + 5 screenshots)
│   ├── data/
│   ├── docs/
│   ├── infra/
│   ├── okf_extension/
│   ├── screenshots/
│   ├── scripts/
│   ├── sql/
│   ├── tests/
│   ├── .env.example
│   ├── README.md
│   └── requirements.txt
├── challenge-05/                               # ⏳ Challenge 05 workspace + flexible README template
│   └── README.md
├── challenge-04/                               # ⏳ Challenge 04 workspace + flexible README template
│   └── README.md
├── challenge-05/                               # ⏳ Challenge 05 workspace + flexible README template
│   └── README.md
├── .gitignore
├── AGENTS.md
├── LICENSE
└── README.md                                   # Master index for all 5 challenges
```

---

## Adding or Updating a Challenge (02–05)

Each `challenge-0X/` folder is intentionally flexible so you can drop in new code without restructuring the repo:

1. **Rename (optional) & populate the folder:** Keep `challenge-0X/` or rename it to `challenge-0X-<short-slug>/` and add your `src/`, `notebooks/`, `infra/`, `sql/`, `screenshots/`, `.env.example`, and `requirements.txt`.
2. **Fill in the challenge `README.md`:** Replace the template sections in `challenge-0X/README.md` with your architecture, live metrics, screenshots, and reproduction commands.
3. **Register any new Agent Skill:** Place reusable skills under `.agents/skills/<skill-name>/SKILL.md` and document them in [`AGENTS.md`](./AGENTS.md).
4. **Update the Master Index:** Update the row for Challenge `0X` in the [Challenges Index](#challenges-index) table above (status, title, folder link, skill link, and highlights) and add a short entry under [Completed Highlights](#completed-highlights).

---

## Security & Secrets Hygiene

* Never commit `.env`, service-account JSON keys, or live credentials — root [`.gitignore`](./.gitignore) ignores `.env`, `.env.*`, and `*.json` (while keeping `notebooks/*.ipynb` and `data/schemas/*.json` tracked) across all challenge folders.
* Each challenge should include its own `.env.example` documenting required environment variables.

## License

Licensed under the [Apache License 2.0](./LICENSE).
