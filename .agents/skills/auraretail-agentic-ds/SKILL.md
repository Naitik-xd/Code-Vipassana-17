---
name: auraretail-agentic-ds
description: >-
  Multi-engine BigQuery and Colab Enterprise data science workflow skill for the
  AuraRetail churn and revenue-at-risk domain. Use when guiding or automating
  BigQuery schema audits, Python/pandas EDA with local CSV enrichment, zero-copy
  BigQuery DataFrames 2.0 (bigframes) pipelines, BigQuery ML (BOOSTED_TREE_CLASSIFIER,
  Shapley explainability, ARIMA_PLUS forecasting), Managed Service for Apache Spark 4.0
  (Spark Connect) segmentation, or INFORMATION_SCHEMA semantic-gap diagnostics.
---

# AuraRetail Multi-Engine Agentic Data Science Skill

Use this skill to execute, audit, or adapt the end-to-end **AuraRetail Customer Churn & Revenue Intelligence** workflow across Google Cloud's four analytics engines from a single BigQuery Studio + Colab Enterprise workspace.

## Core Guardrails

1. **Introspect before querying:** Never invent BigQuery table or column names. Inspect `INFORMATION_SCHEMA.COLUMNS` or read the exact scripts in [`challenge-01-agentic-data-scientist/sql/`](../../../challenge-01-agentic-data-scientist/sql/) before authoring SQL.
2. **Enforce cost-safe BigFrames 2.0 defaults:** Keep `bpd.options.bigquery.allow_large_results = False` during feature engineering and aggregate down before calling `.to_pandas()`.
3. **Require imbalanced-class rigor & XAI:** Use `AUTO_CLASS_WEIGHTS = TRUE` / `auto_class_weights=True`, report `ROC-AUC`, `Precision`, `Recall`, and `F1` (never accuracy alone), and enable `ENABLE_GLOBAL_EXPLAIN = TRUE` + `ML.EXPLAIN_PREDICT` for BigQuery ML classifiers.
4. **Use Spark Connect APIs only:** For Managed Service for Apache Spark 4.0, initialize `DataprocSparkSession` and use DataFrame / `pyspark.ml` APIs only (never legacy `SparkContext` or RDDs), and always call `spark.stop()`.
5. **Never commit credentials or secrets:** Parameterize `PROJECT_ID`, `REGION`, `BQ_DATASET`, and `PRINCIPAL_EMAIL` via `.env` (gitignored).

---

## Engine Routing Decision Table

| Stage | Engine / Surface | Prompt Keyword Trigger | When to Use | Reference Asset |
|---|---|---|---|---|
| **1. Discovery** | BigQuery Data Canvas | Natural-language SQL | Visual DAG joins and quick regional aggregation | [`notebooks/dsa_prompt_playbook.md`](../../../challenge-01-agentic-data-scientist/notebooks/dsa_prompt_playbook.md) |
| **2. EDA & Hygiene** | Local Python (`pandas`, `seaborn`) | *(Default — no engine keyword)* | Bounded tables, NULL/outlier audits, and local CSV enrichment | [`data/sample_marketing_campaigns.csv`](../../../challenge-01-agentic-data-scientist/data/sample_marketing_campaigns.csv) |
| **3. Zero-Copy ML** | BigQuery DataFrames 2.0 (`bigframes`) | `"BigFrames"` / `"BigQuery DataFrames"` | Server-side ratio features + sklearn-style `Pipeline` / `XGBClassifier` | [`notebooks/01_day_in_the_life_dsa_walkthrough.ipynb`](../../../challenge-01-agentic-data-scientist/notebooks/01_day_in_the_life_dsa_walkthrough.ipynb) |
| **4. Governed SQL ML** | BigQuery ML (`BOOSTED_TREE`, `ARIMA_PLUS`) | `"SQL"` / `"BigQuery ML"` | Persistent SQL models, Shapley XAI, and multi-series forecasting | [`sql/02_bqml_churn_model.sql`](../../../challenge-01-agentic-data-scientist/sql/02_bqml_churn_model.sql) |
| **5. Clustering** | Managed Spark 4.0 (`DataprocSparkSession`) | `"PySpark"` / `"Managed Service for Apache Spark"` | Distributed `StandardScaler` -> `PCA` -> `KMeans` cohorting | [`notebooks/01_day_in_the_life_dsa_walkthrough.ipynb`](../../../challenge-01-agentic-data-scientist/notebooks/01_day_in_the_life_dsa_walkthrough.ipynb) |
| **6. Governance Audit** | `INFORMATION_SCHEMA` | Metadata inspection | Detect undocumented cryptic columns before productionizing | [`config/custom_instructions.md`](../../../challenge-01-agentic-data-scientist/config/custom_instructions.md) |

---

## Execution Workflow & Verification

### Step 1: Provision APIs, IAM, and Synthetic Data
1. Inside `challenge-01-agentic-data-scientist/`, copy `.env.example` to `.env` and populate `PROJECT_ID`, `REGION` (default `us-central1`), `BQ_DATASET` (`auraretail_ds`), and `PRINCIPAL_EMAIL`.
2. Run [`infra/01_enable_apis_and_iam.sh`](../../../challenge-01-agentic-data-scientist/infra/01_enable_apis_and_iam.sh) and verify `bigquery.googleapis.com`, `cloudaicompanion.googleapis.com`, `dataform.googleapis.com`, and `dataproc.googleapis.com` are enabled.
3. Run [`infra/02_load_bigquery_dataset.sh`](../../../challenge-01-agentic-data-scientist/infra/02_load_bigquery_dataset.sh) and verify the 4 tables (`customers`: 5,000; `orders`: 29,300; `support_tickets`: 2,493; `web_events`: 43,614) and 2 views (`v_customer_churn_features`, `v_daily_region_revenue`) via `bq ls`.

### Step 2: Run Multi-Engine Analysis & Validate Outputs
1. Upload [`notebooks/01_day_in_the_life_dsa_walkthrough.ipynb`](../../../challenge-01-agentic-data-scientist/notebooks/01_day_in_the_life_dsa_walkthrough.ipynb) via **BigQuery Explorer -> Notebooks -> Upload notebook** (not the runtime `/content/` Files pane).
2. Apply [`config/custom_instructions.md`](../../../challenge-01-agentic-data-scientist/config/custom_instructions.md) to Gemini Custom Instructions (or a top Markdown cell).
3. Verify each stage completes cleanly:
   - **EDA Audit:** Confirms intentional data hygiene traps (~3.88% empty `age_band`, ~6.18% NULL `csat_score`, 78 negative order rows, 34 outliers > `$3,000`, ~19.30% churn rate).
   - **BigFrames 2.0:** Confirms server-side `CREATE MODEL` and `ML.EVALUATE` jobs in BigQuery Jobs Explorer.
   - **BigQuery ML:** Persists `churn_boosted_tree_v1` and `revenue_arima_plus_v1` inside `auraretail_ds`.
   - **Spark 4.0:** Prints 4 customer behavioral segments and closes the Dataproc Serverless session via `spark.stop()`.
   - **Semantic Gap Check:** Queries `INFORMATION_SCHEMA.COLUMN_FIELD_PATHS` to flag `MISSING SEMANTIC DESCRIPTION` on `cust_tier_cd`, `rev_adj_flg`, and `chnl_src_id`.

### Step 3: Teardown
Run [`infra/99_cleanup.sh`](../../../challenge-01-agentic-data-scientist/infra/99_cleanup.sh) when finished and shut down idle Colab Enterprise runtimes and Dataproc Interactive Sessions.

For detailed keyword prompts, slot-time tuning tips, and production troubleshooting fixes, read [prompt-routing-and-troubleshooting.md](./references/prompt-routing-and-troubleshooting.md).
