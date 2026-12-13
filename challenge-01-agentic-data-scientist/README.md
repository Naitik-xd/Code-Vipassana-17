[← Back to Code Vipassana 17 Master README](../README.md)

# Challenge 01: A Day in the Life of an Agentic Data Scientist

> **Skill-Ville Challenge 01 Submission (GitHub Repo + Agent Skill + Verified Implementation)**
>
> **Agent Skill:** [`.agents/skills/auraretail-agentic-ds/SKILL.md`](../.agents/skills/auraretail-agentic-ds/SKILL.md)
> **Executed Walkthrough Notebook:** [`notebooks/01_day_in_the_life_dsa_walkthrough.ipynb`](./notebooks/01_day_in_the_life_dsa_walkthrough.ipynb)

This repository contains my end-to-end live implementation of **Project 1: Agents for Data Scientists on Gemini (BigQuery & Colab Enterprise)** from Google Cloud's *A Day in the Life of an Agentic Data Scientist* series, executed in GCP project `gdp-event-dp5kqq` alongside a reusable **Agent Skill** (`auraretail-agentic-ds`) for multi-engine BigQuery and Colab Enterprise workflows.

---

## Included Agent Skill

This challenge ships an Antigravity-compatible Agent Skill at **[`../.agents/skills/auraretail-agentic-ds/SKILL.md`](../.agents/skills/auraretail-agentic-ds/SKILL.md)** (stored in the root `.agents/skills/` directory for automatic agent discovery) with a troubleshooting reference at **[`prompt-routing-and-troubleshooting.md`](../.agents/skills/auraretail-agentic-ds/references/prompt-routing-and-troubleshooting.md)**.

The skill encodes:
* **Schema-first SQL discipline:** Introspect `INFORMATION_SCHEMA` or read `sql/` templates before writing queries.
* **Engine-routing policy:** Route across **Python (`pandas`)**, **BigQuery DataFrames 2.0 (`bigframes`)**, **BigQuery ML (`BOOSTED_TREE_CLASSIFIER`, `ARIMA_PLUS`)**, and **Managed Service for Apache Spark 4.0 (`DataprocSparkSession`)**.
* **Cost & ML guardrails:** Enforce `allow_large_results = False`, `AUTO_CLASS_WEIGHTS = TRUE`, `ENABLE_GLOBAL_EXPLAIN = TRUE`, and Spark Connect DataFrame-only APIs (`spark.stop()`).
* **Field fixes discovered during execution:** BigQuery reserved-keyword aliasing (`AS row_count` instead of `AS rows`), `--condition=None` on IAM bindings, and slot-time tuning for interactive boosted-tree runs.

---

## Architecture & End-to-End Workday Summary

Using **AuraRetail** (5,000 synthetic customers, 29,300 orders, 2,493 support tickets, 43,614 web events, and a local `sample_marketing_campaigns.csv` file), I drove all four analytics engines inside **BigQuery Studio + Colab Enterprise**:

| Time | Stage | Engine / Surface | Key Verified Outcome |
|---|---|---|---|
| **Setup** | APIs, IAM & Data Load | Cloud Shell (`gcloud` & `bq`) | Enabled `bigquery`, `cloudaicompanion`, `dataform`, `dataproc`; loaded 4 tables & 2 views into `auraretail_ds` |
| **9:00 AM** | Visual DAG Discovery | BigQuery Data Canvas | Joined `customers` & `orders`, computed regional net revenue & churn, plotted visualization |
| **10:30 AM** | Python EDA & Hygiene | Python Runtime (`pandas`, `seaborn`) | Audited 3.88% empty `age_band`, 6.18% NULL `csat_score`, 78 negative orders, 34 outliers > `$3,000`, 19.30% churn; joined 6 CSV campaigns |
| **12:30 PM** | Zero-Copy ML Pipeline | BigQuery DataFrames 2.0 (`bigframes`) | Trained server-side `XGBClassifier` (`allow_large_results = False`); **ROC-AUC = `0.894091`**, Precision = `0.828358`, F1 = `0.664671` |
| **2:30 PM** | Governed SQL ML & Forecast | BigQuery ML (`BOOSTED_TREE`, `ARIMA_PLUS`) | Persisted `churn_boosted_tree_v1` (**ROC-AUC = `0.883982`**) with `ML.GLOBAL_EXPLAIN` / `ML.EXPLAIN_PREDICT` + 30-day `revenue_arima_plus_v1` forecast |
| **4:00 PM** | Distributed Clustering | Managed Spark 4.0 (`DataprocSparkSession`) | Ran `StandardScaler` -> `PCA (k=3)` -> `KMeans (k=4)` across 4 cohorts (churn ranging from `2.1%` VIP to `55.4%` at-risk) |
| **5:00 PM** | Semantic Gap Audit | `INFORMATION_SCHEMA.COLUMN_FIELD_PATHS` | Confirmed `MISSING SEMANTIC DESCRIPTION` on `cust_tier_cd`, `rev_adj_flg`, `chnl_src_id`, `net_amount_usd` |

---

## Live Execution Results & Screenshots

### 1. 9:00 AM — BigQuery Data Canvas Discovery & Visualization
Loaded `customers`, `orders`, `support_tickets`, and `web_events` in BigQuery Data Canvas and generated a grouped visualization of net revenue and churn rate by region.

| Data Canvas Table Selection | Data Canvas Regional Visualization |
|---|---|
| ![BigQuery Data Canvas tables](./screenshots/01_data_canvas_tables.png) | ![BigQuery Data Canvas chart](./screenshots/02_data_canvas_chart.png) |

---

### 2. 10:30 AM — Python EDA, Data Hygiene Audit & CSV Join
Merged BigQuery tables with [`data/sample_marketing_campaigns.csv`](./data/sample_marketing_campaigns.csv) (`6` campaigns) and uncovered the intentional data-quality traps:
* `age_band` NULL/empty: **`3.88%`**
* `csat_score` NULL: **`6.18%`**
* Negative order `net_amount_usd`: **`78` rows**
* Extreme outliers (`> $3,000`): **`34` rows**
* Overall customer churn rate: **`19.30%`**

![Python EDA and CSV merge charts](./screenshots/03_python_eda_charts.png)

---

### 3. 12:30 PM — Zero-Copy ML with BigQuery DataFrames 2.0 (`bigframes`)
Built a server-side `bigframes.ml.pipeline.Pipeline` (`ColumnTransformer` + `StandardScaler` + `OneHotEncoder` + `XGBClassifier`) with `bpd.options.bigquery.allow_large_results = False`, verified in BigQuery Jobs Explorer (**Validate -> Preprocess -> Train** executed server-side with zero raw table rows pulled into Colab RAM):

| Metric | Value |
|---|---|
| **ROC-AUC** | `0.894091` |
| **Precision** | `0.828358` |
| **Recall** | `0.555000` |
| **F1 Score** | `0.664671` |
| **Accuracy** | `0.888000` |
| **Log Loss** | `0.310807` |

| Server-Side BigQuery Job Graph | BigFrames XGBClassifier Evaluation |
|---|---|
| ![BigQuery Jobs Explorer execution](./screenshots/04_bigframes_job_execution.png) | ![BigFrames XGBClassifier evaluation metrics](./screenshots/05_bigframes_xgb_eval.png) |

---

### 4. 2:30 PM — Persistent BigQuery ML, Shapley XAI & 30-Day `ARIMA_PLUS` Forecast
Persisted `churn_boosted_tree_v1` (`BOOSTED_TREE_CLASSIFIER` with `AUTO_CLASS_WEIGHTS = TRUE`, `ENABLE_GLOBAL_EXPLAIN = TRUE`) and `revenue_arima_plus_v1` (`ARIMA_PLUS` partitioned by `region`):
* **`churn_boosted_tree_v1` (`ML.EVALUATE`):** ROC-AUC = **`0.883982`**, Recall = **`0.756219`**, Precision = **`0.591440`**, F1 = **`0.663755`**, Accuracy = **`0.846000`**
* **Top Global Churn Drivers (`ML.GLOBAL_EXPLAIN`):** `recency_days`, `escalated_tickets`, `return_rate`, `web_events_90d`, `net_lifetime_spend_usd`
* **Local Explainability (`ML.EXPLAIN_PREDICT`):** Generated top-3 per-customer churn attributions for high-LTV accounts (`net_lifetime_spend_usd >= 1000`)

| `ML.GLOBAL_EXPLAIN` Top 10 Churn Drivers | 30-Day `ARIMA_PLUS` Regional Forecast (95% CI) |
|---|---|
| ![BigQuery ML Global Feature Attributions](./screenshots/06_bqml_global_explain.png) | ![BigQuery ML ARIMA_PLUS 30-day forecast](./screenshots/07_bqml_arima_forecast.png) |

---

### 5. 4:00 PM — Managed Service for Apache Spark 4.0 Segmentation
Executed a distributed `pyspark.ml` pipeline (`VectorAssembler` -> `StandardScaler` -> `PCA(k=3)` -> `KMeans(k=4, seed=42)`) via **Spark Connect (`DataprocSparkSession`)** and closed cleanly with `spark.stop()`:

| `segment_id` | Customers | Avg LTV (USD) | Avg Recency (Days) | Avg Return Rate | Churn Rate |
|---:|---:|---:|---:|---:|---:|
| `0` | `3,002` | `$562.77` | `109.7` | `4.5%` | `16.7%` |
| `1` | `473` | `$588.56` | `136.1` | `7.4%` | `55.4%` |
| `2` | `404` | `$192.76` | `138.3` | `67.9%` | `43.8%` |
| `3` | `1,121` | `$2,921.52` | `21.1` | `8.3%` | `2.1%` |

![Apache Spark 4.0 Dataproc Spark Connect cohort segmentation](./screenshots/08_spark4_segmentation.png)

---

### 6. 5:00 PM — The Semantic Gap Diagnostic
Queried `INFORMATION_SCHEMA.COLUMN_FIELD_PATHS` across `auraretail_ds`, confirming **`MISSING SEMANTIC DESCRIPTION`** on `cust_tier_cd`, `rev_adj_flg`, `chnl_src_id`, and `net_amount_usd`—demonstrating why ungrounded agents need **Knowledge Catalog & Context Sets** (Part 2) so business definitions and PDF policies aren't guessed.

![Semantic Gap metadata audit output](./screenshots/09_semantic_gap_audit.png)

---

## Fixes & Operational Learnings Applied in This Repo

1. **BigQuery Reserved Keyword Fix in [`infra/02_load_bigquery_dataset.sh`](./infra/02_load_bigquery_dataset.sh):** Replaced `COUNT(*) AS rows` with `COUNT(*) AS row_count` in the verification query because `ROWS` is a reserved keyword in GoogleSQL.
2. **Non-Interactive Conditional IAM Fix in [`infra/01_enable_apis_and_iam.sh`](./infra/01_enable_apis_and_iam.sh):** Added `--condition=None` on `gcloud projects add-iam-policy-binding` calls so script execution succeeds without interactive prompts on projects with conditional policies.
3. **Interactive Boosting Iteration Tuning:** Adjusted `n_estimators=10` in BigFrames and `MAX_ITERATIONS=15` (`EARLY_STOP=TRUE`) in BigQuery ML SQL for interactive demo turnaround on shared on-demand BigQuery slots.

---

## Challenge Folder Structure

```text
challenge-01-agentic-data-scientist/
├── config/custom_instructions.md               # Gemini in Colab Enterprise guardrails
├── data/
│   ├── generate_auraretail_data.py             # Synthetic dataset generator (seed=42)
│   └── sample_marketing_campaigns.csv          # Local CSV uploaded to Gemini Data Science Agent
├── infra/
│   ├── 01_enable_apis_and_iam.sh               # API enablement & least-privilege IAM setup
│   ├── 02_load_bigquery_dataset.sh             # Data generation, BQ load & views (with row_count fix)
│   └── 99_cleanup.sh                           # Clean dataset teardown
├── notebooks/
│   ├── 01_day_in_the_life_dsa_walkthrough.ipynb  # Executed notebook with live outputs & charts
│   └── dsa_prompt_playbook.md                  # Engine-routing prompts for Data Canvas & DSA
├── screenshots/                                # 9 timestamped GCP Console screenshots (01–09)
├── sql/
│   ├── 01_create_analytics_views.sql           # Customer-360 & daily regional revenue views
│   ├── 02_bqml_churn_model.sql                 # BOOSTED_TREE_CLASSIFIER + Shapley explainability
│   └── 03_bqml_revenue_forecast.sql            # Multi-region ARIMA_PLUS 30-day revenue forecast
├── .env.example
├── README.md
└── requirements.txt
```

> **Note:** The companion Agent Skill lives at [`../.agents/skills/auraretail-agentic-ds/`](../.agents/skills/auraretail-agentic-ds/) at the repository root so Antigravity and compatible coding agents auto-discover it.

---

## Reproducing Locally / In Your Own GCP Project

1. Move into this challenge folder and configure `.env` from [`.env.example`](./.env.example):
   ```bash
   cd challenge-01-agentic-data-scientist
   cp .env.example .env
   # Set PROJECT_ID, REGION (e.g., us-central1), and PRINCIPAL_EMAIL
   ```
2. Enable APIs & IAM and load BigQuery tables/views:
   ```bash
   chmod +x infra/*.sh
   ./infra/01_enable_apis_and_iam.sh
   ./infra/02_load_bigquery_dataset.sh
   ```
3. Upload [`notebooks/01_day_in_the_life_dsa_walkthrough.ipynb`](./notebooks/01_day_in_the_life_dsa_walkthrough.ipynb) via **BigQuery Explorer -> Notebooks -> Upload notebook**, update `PROJECT_ID`, and run stages 1–6.
4. Tear down when finished:
   ```bash
   ./infra/99_cleanup.sh
   ```

## Attribution & License

Based on Project 1 of Google Cloud's *A Day in the Life of an Agentic Data Scientist* series ([`AbiramiSukumaran/project-01-data-science-agent`](https://github.com/AbiramiSukumaran/project-01-data-science-agent)), licensed under the [Apache License 2.0](../LICENSE).
