# Agent Instructions

This monorepo houses all 5 **Code Vipassana 17** challenge implementations (`challenge-01-agentic-data-scientist/` through `challenge-05/`), with reusable **Agent Skills** registered under `.agents/skills/` for automatic discovery.

## Available Challenge Skills

* **Challenge 01 (`challenge-01-agentic-data-scientist/`):** [`auraretail-agentic-ds`](.agents/skills/auraretail-agentic-ds/SKILL.md) (supporting notes in [`prompt-routing-and-troubleshooting.md`](.agents/skills/auraretail-agentic-ds/references/prompt-routing-and-troubleshooting.md)).
  * When working in Challenge 01 on BigQuery, BigQuery DataFrames (`bigframes`), BigQuery ML, or Managed Service for Apache Spark 4.0 tasks, load and follow `auraretail-agentic-ds` to enforce schema introspection, cost-safe `allow_large_results = False` defaults, Shapley explainability, and Spark Connect DataFrame APIs.
* **Challenge 02 (`challenge-02-knowledge-catalog-semantics/`):** [`auraretail-kc-lab`](.agents/skills/auraretail-kc-lab/SKILL.md) (supporting notes in [`troubleshooting.md`](.agents/skills/auraretail-kc-lab/references/troubleshooting.md)).
  * When working in Challenge 02 on Knowledge Catalog, BigQuery Object Tables, Data Profiling / AutoDQ, Business Glossaries, OKF v0.2 Context Sets (`kcmd`), `LookupContext` API, or Remote MCP (`https://dataplex.googleapis.com/mcp`), load and follow `auraretail-kc-lab` and never invent SQL/columns without reading `sql/`, `okf_bundle/`, or `LookupContext`.
* **Challenge 03 (`challenge-03-borderless-lakehouse/`):** [`auraretail-lakehouse-lab`](.agents/skills/auraretail-lakehouse-lab/SKILL.md) (supporting notes in [`troubleshooting.md`](.agents/skills/auraretail-lakehouse-lab/references/troubleshooting.md)).
  * When working in Challenge 03 on BigLake Metastore (Iceberg REST Catalog, `vended-credentials`), Managed Service for Apache Spark 2.3 Iceberg jobs, BigQuery 4-part `P.C.N.T.` joins, BigQuery Time Travel (`FOR SYSTEM_TIME AS OF`), or PyIceberg, load and follow `auraretail-lakehouse-lab` and inspect `sql/`, `spark/`, or `notebooks/` verbatim before authoring queries.
* **Challenge 04 (`challenge-04-alloydb-lakehouse-sync/`):** [`auraretail-alloydb-lab`](.agents/skills/auraretail-alloydb-lab/SKILL.md) (supporting notes in [`troubleshooting.md`](.agents/skills/auraretail-alloydb-lab/references/troubleshooting.md)).
  * When working in Challenge 04 on AlloyDB for PostgreSQL 18 (`bigquery_fdw`, `alloydb_sync`, `USING iceberg` + Columnar Engine, or Part 5 views/functions), load and follow `auraretail-alloydb-lab` and read `sql/` verbatim before authoring queries.
* **Challenge 05 (`challenge-05/`):** Register new challenge skills under `.agents/skills/<skill-name>/SKILL.md` and list them here as each challenge is completed.
