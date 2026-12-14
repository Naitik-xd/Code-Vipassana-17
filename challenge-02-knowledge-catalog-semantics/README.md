[← Back to Code Vipassana 17 Master README](../README.md)

# Challenge 02: Semantic Data Prep, Unstructured Enrichment & Context Sets with Google Cloud Knowledge Catalog

> **Skill-Ville Challenge 02 Submission (GitHub Repo + Agent Skill + Verified Live Implementation)**
>
> **Agent Skill:** [`.agents/skills/auraretail-kc-lab/SKILL.md`](../.agents/skills/auraretail-kc-lab/SKILL.md)
> **Executed Walkthrough Notebook:** [`notebooks/02_semantic_prep_and_grounded_ds.ipynb`](./notebooks/02_semantic_prep_and_grounded_ds.ipynb)

This folder contains my end-to-end live implementation of **Project 2: Semantic Data Prep, Unstructured Enrichment & Context Sets with Google Cloud Knowledge Catalog** from Google Cloud's *A Day in the Life of an Agentic Data Scientist* series, executed in GCP project **`gdp-event-7jweq3`** in region **`asia-south1`** alongside the reusable **`auraretail-kc-lab`** Agent Skill.

![Google Cloud Knowledge Catalog Architecture](./docs/images/kc_architecture.jpg)

---

## Included Agent Skill

This challenge ships an interactive Antigravity-compatible Agent Skill at **[`../.agents/skills/auraretail-kc-lab/SKILL.md`](../.agents/skills/auraretail-kc-lab/SKILL.md)** (stored in the root `.agents/skills/` directory for automatic discovery) with field troubleshooting notes at **[`troubleshooting.md`](../.agents/skills/auraretail-kc-lab/references/troubleshooting.md)**.

The skill encodes:
* **3-identity IAM discipline:** Separate roles for User (`contentCreator`, `contentAdmin`, `dataScanEditor`, `mcp.toolUser`), Execution Service Account (`auraretail-kc-enrichment-sa`), and Knowledge Catalog Service Agent (`serviceAccountTokenCreator`).
* **Zero-improvised-SQL guardrail:** Always inspect [`sql/`](./sql/), [`okf_bundle/`](./okf_bundle/), or `LookupContext` before authoring queries.
* **Dual Context Set workflows:** Knowledge Studio Cloud Enrichment (UI) and Metadata-as-Code with **OKF v0.2 (`okf_bundle/`)** + **`@google-cloud/kcmd`**.
* **Field-tested `asia-south1` & API fixes:** Dataplex glossary LRO polling, `compute/region` configuration for `kcmd init`, `MCP-Protocol-Version: 2025-11-25` + `Authorization`, and routing BigQuery ML remote Gemini calls via `global/publishers/google/models/gemini-3-flash-preview`.

---

## Architecture & End-to-End Execution Summary

Building directly on Challenge 01's `auraretail_ds` dataset (`customers`, `orders`, `support_tickets`, `web_events`, and analytics views loaded into `gdp-event-7jweq3` in `asia-south1`), I closed the **5:00 PM Semantic Gap** across structured tables and unstructured policy PDFs:

| Stage | Capability / Surface | Key Verified Outcome (`gdp-event-7jweq3` / `asia-south1`) |
|---|---|---|
| **1. APIs & 3-Identity IAM** | `infra/01_enable_apis_and_iam.sh` | Enabled 10 APIs (`dataplex`, `bigquery`, `aiplatform`, etc.) + configured User, `auraretail-kc-enrichment-sa`, and KC Service Agent |
| **2. Unstructured Signals & Object Table** | `infra/02_upload_unstructured_signals.sh` | Generated `refund_policy.pdf` (`2,452` B) & `vip_tier_sla_handbook.pdf` (`2,489` B), uploaded to `gs://gdp-event-7jweq3-auraretail-kc-signals`, built `auraretail_ds.obj_policy_documents` |
| **3. Data Profiling & AutoDQ** | `infra/03_run_profiling_and_dq_scans.sh` | Completed Data Profile scans (`auraretail-profile-customers`, `auraretail-profile-orders`) and AutoDQ scan (`auraretail-dq-orders`) with 4 governance rules |
| **4. Business Glossary & Query Template** | `infra/04_setup_glossary_and_templates.py` | Created `auraretail-business-glossary` (2 categories, 4 canonical terms) and published certified `queries/vip-refund-eligible-net-revenue` |
| **5. OKF v0.2 Context Set (`kcmd`)** | `okf_bundle/` + `@google-cloud/kcmd` `0.2.6` | Pushed **9/9 changes** (`auraretail-churn-context` in `asia-south1`), bound `roles/dataplex.contentUser`, verified 10 total entries in Knowledge Studio |
| **6. `LookupContext` & Remote MCP** | `scripts/01_lookup_context_demo.py`, `02_remote_mcp_discovery.py` | `LookupContext` returned `3,103` chars of YAML context; `https://dataplex.googleapis.com/mcp` (`2025-11-25`) returned **15 live MCP tools** |
| **7. Grounded Notebook Proof** | `notebooks/02_semantic_prep_and_grounded_ds.ipynb` | Gemini (`gemini-3-flash-preview`) extracted `FIN-POL-2026-04` JSON from PDF; Before vs. After Q3 revenue dropped from **`$605,831.91`** (ungrounded) to **`$17,653.70`** (grounded) |

---

## Live Execution Results & Screenshots

### 1. Knowledge Catalog Data Profiling & AutoDQ Quality Rules
Configured Data Profile scans on `customers` & `orders` and AutoDQ rules ([`infra/dq_specs/orders_dq_spec.json`](./infra/dq_specs/orders_dq_spec.json)) checking `customer_id` completeness, `order_id` uniqueness, `rev_adj_flg` valid set (`Y,N`), and `net_amount_usd > 0` validity.

![Knowledge Catalog AutoDQ rules for auraretail_ds.orders](./screenshots/ss_01_profile_and_dq.png)

---

### 2. AuraRetail Business Glossary (`asia-south1`)
Created `auraretail-business-glossary` with categories **Customer Tiers & Channels** and **Revenue & Finance Metrics** and 4 canonical terms (`Enterprise VIP Customer`, `30-Day VIP Refund Exception`, `Net Revenue`, `Revenue Adjustment Flag (rev_adj_flg)`).

![AuraRetail Business Glossary in Knowledge Catalog](./screenshots/ss_02_business_glossary.png)

---

### 3. OKF v0.2 Context Set (`auraretail-churn-context`) & Entry Semantics
Published the full [`okf_bundle/`](./okf_bundle/) via `@google-cloud/kcmd` (**9/9 created**) plus the certified `queries/vip-refund-eligible-net-revenue` Query Template, and inspected `auraretail_ds.orders` semantics directly inside Knowledge Studio.

| Knowledge Studio Context Set Entries (`10` Entries) | `auraretail_ds.orders` Semantic Details & Verified SQL |
|---|---|
| ![Published entries in auraretail-churn-context](./screenshots/ss_03_kcmd_context_set_entries.png) | ![auraretail_ds.orders semantic rules and OKF metadata](./screenshots/ss_04_context_set_graph.png) |

---

### 4. Programmatic `LookupContext` API & Live Remote MCP Discovery
Verified single-call YAML grounding via `LookupContext` (`3,103` characters of schema & metadata context) and live `tools/list` against `https://dataplex.googleapis.com/mcp` (`MCP-Protocol-Version: 2025-11-25`), discovering **15 live MCP tools**.

![LookupContext YAML output and 15 live Remote MCP tools](./screenshots/ss_05_lookup_context_and_mcp.png)

---

### 5. Grounded Notebook Proof (`ML.GENERATE_TEXT` + Before vs. After 5:00 PM Query)
Executed [`notebooks/02_semantic_prep_and_grounded_ds.ipynb`](./notebooks/02_semantic_prep_and_grounded_ds.ipynb) in BigQuery Studio (`asia-south1`):

1. **Unstructured PDF Extraction (`ML.GENERATE_TEXT` over `obj_policy_documents`):**
   Extracted exact JSON rules from `refund_policy.pdf` (`FIN-POL-2026-04`): `vip_tier_code: 1`, `min_tenure_days: 180`, `min_escalated_tickets: 1`, `max_avg_csat: 3.0`, `excluded_category: "Beauty"`, `clean_order_flag: "N"`, `return_window_days: 30`.
2. **Quantified 5:00 PM Executive Query Delta (Q3 FY2026):**

| Mode | Eligible Customers | Orders | Q3 Revenue (USD) |
|---|---:|---:|---:|
| **Part 1: Ungrounded Guess** (`cust_tier_cd = 3`, no `rev_adj_flg`, no PDF policy) | `1,473` | `3,545` | `$605,831.91` |
| **Part 2: Knowledge Catalog Grounded (`FIN-POL-2026-04`)** | `35` | `58` | `$17,653.70` |

| Stage 1B: Gemini PDF Extraction via Object Table | Stage 4: Before vs. After Revenue Comparison |
|---|---|
| ![Gemini ML.GENERATE_TEXT extraction from refund_policy.pdf](./screenshots/ss_06a_gemini_pdf_extraction.png) | ![Before vs After 5:00 PM query revenue comparison](./screenshots/ss_06_before_after_notebook.png) |

---

## Fixes & Operational Learnings Applied in This Repo

1. **Dataplex Glossary Async LRO Polling & Idempotent Re-runs in [`infra/04_setup_glossary_and_templates.py`](./infra/04_setup_glossary_and_templates.py):**
   `POST .../glossaries` returns an async Long-Running Operation (`operations/...`), which previously caused immediate category creation to fail with `404 NOT_FOUND`, and Dataplex returns `HTTP 400 INVALID_ARGUMENT ("already exists")` on duplicate categories/terms instead of `409`. Added `wait_for_operation()` polling and `already exists` handling so `PUBLISH_QUERY_TEMPLATE=true` re-runs cleanly.
2. **`gcloud config set compute/region` for `kcmd init` & Dropping Invalid `--condition=None`:**
   `kcmd init --entry-group ... --format okf` requires `compute/region` in the active `gcloud` config (and must not be combined with `--bigquery-dataset`), while `gcloud dataplex entry-groups add-iam-policy-binding` does not accept `--condition=None` (fixed in [`docs/IMPLEMENTATION_GUIDE.md`](./docs/IMPLEMENTATION_GUIDE.md)).
3. **Live Remote MCP Protocol Version & Auth in [`scripts/02_remote_mcp_discovery.py`](./scripts/02_remote_mcp_discovery.py) & Notebook Stage 3:**
   `https://dataplex.googleapis.com/mcp` returned `HTTP 400 Unsupported protocol version` on `"2026-07-28"` and `400 Bad Request` without `Authorization` in Stage 3. Updated both to `MCP-Protocol-Version: 2025-11-25` with `Authorization: Bearer ...` and `x-goog-user-project`, returning all **15 live tools** with HTTP 200.
4. **Vertex AI Global Endpoint for BigQuery Remote Gemini Models in `asia-south1`:**
   Regional `gemini-2.5-flash` / `gemini-2.0-flash` endpoints returned `404 Publisher model not found` in `gdp-event-7jweq3` (`asia-south1`). Updated Stage 1B in [`notebooks/02_semantic_prep_and_grounded_ds.ipynb`](./notebooks/02_semantic_prep_and_grounded_ds.ipynb) to use `https://aiplatform.googleapis.com/v1/projects/{PROJECT_ID}/locations/global/publishers/google/models/gemini-3-flash-preview`.
5. **Local Validation Script Fix in [`tests/validate_project.py`](./tests/validate_project.py):**
   Removed the broken upstream reference to missing `docs/BLOG_POST.md` and pointed the skill check to the root [`../.agents/skills/auraretail-kc-lab/`](../.agents/skills/auraretail-kc-lab/) directory so `python tests/validate_project.py` passes cleanly.

---

## Challenge Folder Structure

```text
challenge-02-knowledge-catalog-semantics/
├── docs/
│   ├── IMPLEMENTATION_GUIDE.md                 # Step-by-step runbook (CLI + Studio + kcmd)
│   └── images/                               # Architecture, OKF hierarchy & Before/After diagrams
├── eval/
│   └── enrichment_eval_set.template.jsonl    # Official Knowledge Studio JSONL golden SQL eval template
├── infra/
│   ├── dq_specs/orders_dq_spec.json          # AutoDQ rules for auraretail_ds.orders
│   ├── 01_enable_apis_and_iam.sh             # APIs + 3-identity IAM matrix
│   ├── 02_upload_unstructured_signals.sh     # PDFs, GCS signals, BQ connection & Object Table
│   ├── 03_run_profiling_and_dq_scans.sh      # Data Profiling & AutoDQ scan runner
│   ├── 04_setup_glossary_and_templates.py    # Business Glossary (with LRO polling) + Query Template
│   └── 99_cleanup.sh                         # Safe Challenge 2 teardown (preserves auraretail_ds)
├── knowledge_signals/
│   ├── generate_policy_pdfs.py               # Pure-Python PDF 1.4 generator
│   ├── refund_policy.md                      # FIN-POL-2026-04: 30-day VIP Refund Exception rules
│   ├── vip_tier_and_channel_dictionary.md    # Decodes cust_tier_cd, chnl_src_id, rev_adj_flg
│   └── churn_metric_charter.md               # Official ML target & hygiene charter
├── notebooks/
│   └── 02_semantic_prep_and_grounded_ds.ipynb # Executed notebook with live outputs & metrics
├── okf_bundle/                               # Git-versioned OKF v0.2 Context Set (9 markdown files)
├── screenshots/                              # 7 verified GCP Console & Cloud Shell screenshots
├── scripts/
│   ├── 01_lookup_context_demo.py             # Knowledge Catalog LookupContext API (`format=yaml`)
│   └── 02_remote_mcp_discovery.py            # Live Remote MCP (`2025-11-25`) tool discovery
├── sql/
│   ├── 01_unstructured_object_table.sql      # BigQuery Object Table over GCS policy PDFs
│   └── 02_grounded_5pm_query.sql             # Verified SQL solving Part 1's 5:00 PM question
├── tests/
│   └── validate_project.py                   # Zero-cost local validation suite
├── .env.example
├── README.md
└── requirements.txt
```

> **Note:** The companion Agent Skill lives at [`../.agents/skills/auraretail-kc-lab/`](../.agents/skills/auraretail-kc-lab/) at the repository root so Antigravity and compatible coding agents auto-discover it.

---

## Reproducing Locally / In Your Own GCP Project

1. Ensure Challenge 01's `auraretail_ds` dataset is loaded in your project & target region (see [`../challenge-01-agentic-data-scientist/README.md`](../challenge-01-agentic-data-scientist/README.md)).
2. Move into this challenge folder and configure `.env` from [`.env.example`](./.env.example):
   ```bash
   cd challenge-02-knowledge-catalog-semantics
   cp .env.example .env
   # Set PROJECT_ID, REGION, BQ_LOCATION, CONTEXT_SET_LOCATION, GCS_SIGNALS_BUCKET, and PRINCIPAL_EMAIL
   ```
3. Bootstrap APIs, 3-identity IAM, unstructured PDFs + Object Table, DataScans, and Business Glossary:
   ```bash
   chmod +x infra/*.sh
   ./infra/01_enable_apis_and_iam.sh
   ./infra/02_upload_unstructured_signals.sh
   ./infra/03_run_profiling_and_dq_scans.sh
   source .env && python3 infra/04_setup_glossary_and_templates.py
   ```
4. Publish the OKF Context Set via `@google-cloud/kcmd` (or run Knowledge Studio Enrichment in Console):
   ```bash
   npm install -g @google-cloud/kcmd
   gcloud config set project "${PROJECT_ID}"
   gcloud config set compute/region "${REGION}"
   mkdir -p kc_workspace && cd kc_workspace
   kcmd init --entry-group "${PROJECT_ID}.${CONTEXT_SET_LOCATION}.${CONTEXT_SET_ID}" --format okf
   cp -r ../okf_bundle/* bundle/
   kcmd push --dry-run
   kcmd push
   gcloud dataplex entry-groups add-iam-policy-binding "${CONTEXT_SET_ID}" \
     --location="${CONTEXT_SET_LOCATION}" --project="${PROJECT_ID}" \
     --member="${PRINCIPAL_EMAIL}" --role="roles/dataplex.contentUser"
   cd .. && PUBLISH_QUERY_TEMPLATE=true python3 infra/04_setup_glossary_and_templates.py
   ```
5. Verify programmatic grounding and run the notebook:
   ```bash
   source .env
   python3 scripts/01_lookup_context_demo.py
   python3 scripts/02_remote_mcp_discovery.py
   ```
   Upload [`notebooks/02_semantic_prep_and_grounded_ds.ipynb`](./notebooks/02_semantic_prep_and_grounded_ds.ipynb) via **BigQuery Explorer → Notebooks → Upload notebook**, configure `PROJECT_ID`, `BQ_LOCATION`, and `KC_LOCATION`, and execute Stages 0–4.
6. Run local validation (zero cloud spend) or clean up Challenge 2 resources when done:
   ```bash
   python3 tests/validate_project.py
   ./infra/99_cleanup.sh
   ```

## Attribution & License

Based on Project 2 of Google Cloud's *A Day in the Life of an Agentic Data Scientist* series ([`AbiramiSukumaran/project-02-knowledge-catalog-semantics`](https://github.com/AbiramiSukumaran/project-02-knowledge-catalog-semantics)), licensed under the [Apache License 2.0](../LICENSE).
