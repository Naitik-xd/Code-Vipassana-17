# Prompt Routing & Field Troubleshooting Reference

## 1. Documented Engine-Routing Keyword Triggers

Use these exact phrasing patterns when prompting the Gemini Data Science Agent in Colab Enterprise (`Gemini 3.0 Flash`):

* **Python Runtime (`pandas` / `seaborn`):** Omit engine keywords for bounded EDA, hygiene checks, and joining uploaded local CSVs (`sample_marketing_campaigns.csv`).
* **BigQuery DataFrames 2.0:** Include `"BigQuery DataFrames"` or `"BigFrames"` and specify `allow_large_results = False`.
* **BigQuery ML SQL:** Include `"SQL"` and `"BigQuery ML"` alongside persistent model names (`churn_boosted_tree_v1`, `revenue_arima_plus_v1`) and options (`AUTO_CLASS_WEIGHTS = TRUE`, `ENABLE_GLOBAL_EXPLAIN = TRUE`).
* **Managed Service for Apache Spark 4.0:** Include `"PySpark"` and `"Managed Service for Apache Spark (Spark Connect via DataprocSparkSession)"`.

---

## 2. Field-Tested Troubleshooting Notes

1. **BigQuery Verification Query `Syntax error: Unexpected keyword ROWS`:**
   * **Cause:** `ROWS` is a reserved keyword in GoogleSQL. Using `COUNT(*) AS rows` fails in `bq query`.
   * **Fix:** Alias the column as `row_count` (fixed in [`infra/02_load_bigquery_dataset.sh`](../../../../challenge-01-agentic-data-scientist/infra/02_load_bigquery_dataset.sh)).
2. **Non-Interactive IAM Binding Fails on Conditional Policy Projects:**
   * **Cause:** `gcloud projects add-iam-policy-binding` prompts or errors if the project already has conditional IAM bindings.
   * **Fix:** Always pass `--condition=None` (included in [`infra/01_enable_apis_and_iam.sh`](../../../../challenge-01-agentic-data-scientist/infra/01_enable_apis_and_iam.sh)).
3. **`XGBClassifier` / `BOOSTED_TREE_CLASSIFIER` Takes 10+ Minutes on On-Demand Slots:**
   * **Cause:** 40–50 sequential boosting iterations execute multiple BigQuery ML SQL training rounds on shared on-demand slots (`Slot-time` reflects parallel slot-hours, not wall-clock minutes).
   * **Fix:** Monitor progress in **BigQuery -> Jobs Explorer -> Performance**; for interactive demos, use `n_estimators=10` in BigFrames or `MAX_ITERATIONS = 15` with `EARLY_STOP = TRUE` in BigQuery ML SQL.
4. **Uploaded `.ipynb` Fails to Open from Runtime `/content/` Pane:**
   * **Cause:** The Colab runtime `/content/` pane is only for ephemeral data files (e.g., `sample_marketing_campaigns.csv`).
   * **Fix:** Upload `.ipynb` files via **BigQuery Explorer -> `<project>` -> Notebooks -> `⋮` -> Upload notebook**.
5. **BigFrames `.to_pandas()` Response Size Error:**
   * **Cause:** BigQuery DataFrames 2.0 enforces `allow_large_results = False` by default.
   * **Fix:** Aggregate in BigQuery first, or explicitly call `.to_pandas(allow_large_results=True)` only on verified bounded outputs.
