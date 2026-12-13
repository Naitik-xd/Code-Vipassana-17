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
| **02** | *Challenge 02 — TBD* | ⏳ Upcoming | [`challenge-02/`](./challenge-02/README.md) | *TBD* | Placeholder ready for Challenge 02 implementation & docs |
| **03** | *Challenge 03 — TBD* | ⏳ Upcoming | [`challenge-03/`](./challenge-03/README.md) | *TBD* | Placeholder ready for Challenge 03 implementation & docs |
| **04** | *Challenge 04 — TBD* | ⏳ Upcoming | [`challenge-04/`](./challenge-04/README.md) | *TBD* | Placeholder ready for Challenge 04 implementation & docs |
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

---

## Repository Structure

```text
Code-Vipassana-17/
├── .agents/
│   └── skills/                                 # Auto-discovered Agent Skills across all challenges
│       └── auraretail-agentic-ds/              # Challenge 01 skill + troubleshooting reference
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
├── challenge-02/                               # ⏳ Challenge 02 workspace + flexible README template
│   └── README.md
├── challenge-03/                               # ⏳ Challenge 03 workspace + flexible README template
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
