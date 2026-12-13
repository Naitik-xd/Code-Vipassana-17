# Agent Instructions

This monorepo houses all 5 **Code Vipassana 17** challenge implementations (`challenge-01-agentic-data-scientist/` through `challenge-05/`), with reusable **Agent Skills** registered under `.agents/skills/` for automatic discovery.

## Available Challenge Skills

* **Challenge 01 (`challenge-01-agentic-data-scientist/`):** [`auraretail-agentic-ds`](.agents/skills/auraretail-agentic-ds/SKILL.md) (supporting notes in [`prompt-routing-and-troubleshooting.md`](.agents/skills/auraretail-agentic-ds/references/prompt-routing-and-troubleshooting.md)).
  * When working in Challenge 01 on BigQuery, BigQuery DataFrames (`bigframes`), BigQuery ML, or Managed Service for Apache Spark 4.0 tasks, load and follow `auraretail-agentic-ds` to enforce schema introspection, cost-safe `allow_large_results = False` defaults, Shapley explainability, and Spark Connect DataFrame APIs.
* **Challenges 02–05 (`challenge-02/` – `challenge-05/`):** Register new challenge skills under `.agents/skills/<skill-name>/SKILL.md` and list them here as each challenge is completed.
