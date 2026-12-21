[← Back to Code Vipassana 17 Master README](../README.md)

# Challenge 05: Putting It All Together — Multi-Agent Data App with Google ADK & MCP Toolbox on Cloud Run

> **Skill-Ville Challenge 05 Submission (GitHub Repo + Agent Skill + Verified Live Cloud Run App)**
>
> **Agent Skill:** [`.agents/skills/auraretail-adk-mcp-lab/SKILL.md`](../.agents/skills/auraretail-adk-mcp-lab/SKILL.md)
> **Implementation Guide:** [`docs/IMPLEMENTATION_GUIDE.md`](./docs/IMPLEMENTATION_GUIDE.md)

This folder contains my end-to-end live implementation of **Project 5: Putting It All Together — Multi-Agent Data App with Google ADK & MCP Toolbox on Cloud Run** from Google Cloud's *A Day in the Life of an Agentic Data Scientist* series, executed in GCP project **`gdp-event-7jweq3`** in region **`asia-south1`** alongside the reusable **`auraretail-adk-mcp-lab`** Agent Skill.

![AuraRetail Part 5 Unified Architecture](./docs/images/part5_command_center_arch.jpg)

---

## Included Agent Skill

This challenge ships an interactive Antigravity-compatible Agent Skill at **[`../.agents/skills/auraretail-adk-mcp-lab/SKILL.md`](../.agents/skills/auraretail-adk-mcp-lab/SKILL.md)** (stored in the root `.agents/skills/` directory for automatic discovery) with field troubleshooting notes at **[`troubleshooting.md`](../.agents/skills/auraretail-adk-mcp-lab/references/troubleshooting.md)**.

The skill encodes:
* **Declarative least-privilege MCP control plane:** Separates `alloydb-readonly-source` (`readOnly: true` + `readOnlyHint: true`) from `alloydb-action-source` (exclusively `alloydb_trigger_vip_reroute`), alongside Knowledge Catalog (`dataplex`) and BigQuery + BigLake Iceberg (`bigquery`) sources in [`toolbox/tools.template.yaml`](./toolbox/tools.template.yaml).
* **4-agent Google ADK hierarchy (`auraretail_agent/agent.py`):** Orchestrates `semantic_guardian_agent`, `lakehouse_analyst_agent`, and `checkout_rescue_agent` under `auraretail_command_agent` on **Gemini Enterprise Agent Platform** (`gemini-3.8-flash` at `global`).
* **Production Cloud Run hygiene:** Native AlloyDB Go Connector + mTLS (zero `alloydb-auth-proxy`), dedicated `auraretail-part5-sa`, and `ALLOYDB_PASSWORD` injected via Secret Manager.
* **Field-tested fixes:** `--server.enableWebsocketCompression=false` for Cloud Shell Web Preview & Cloud Run proxies, `monitoring.googleapis.com` enablement for MCP Toolbox telemetry, and plain `PRINCIPAL_EMAIL` formatting.

---

## Architecture & End-to-End Execution Summary

Connecting all 4 prior challenges (`auraretail_ds`, Knowledge Catalog, `auraretail_lakehouse`, and `auraretail-pg18-cluster`) in `gdp-event-7jweq3` (`asia-south1`):

| Stage | Component / Surface | Key Verified Outcome (`gdp-event-7jweq3` / `asia-south1`) |
|---|---|---|
| **1. APIs & IAM** | `infra/01_enable_apis_and_iam.sh` | Enabled `run`, `cloudbuild`, `artifactregistry`, `aiplatform`, `dataplex`, `secretmanager`, and `monitoring`; verified `global` `gemini-3.8-flash` (`200 OK`) |
| **2. MCP Toolbox & Local Pulse** | `infra/02_run_local.sh` + `toolbox/tools.template.yaml` | Downloaded MCP Toolbox `v1.19.0`; connected to AlloyDB + BQ (`14` open carts, `$25,973.64` at risk, `16` carrier SLA rows, `$2,499.00` protected baseline) |
| **3. Multi-Agent ADK Demo** | `app/command_center.py` + `auraretail_agent/` | Invoked specialist agents (`Policy Guide · Knowledge Catalog`, `Checkout Rescue · AlloyDB`) with read-only & gated MCP tool traces |
| **4. Closed-Loop VIP Rescue** | `alloydb_trigger_vip_reroute` (`FIN-POL-2026-04`) | Rescued **`CART-2026-0009`** (`$3,624.66` / `$3,625`, `CAR-APACX → CAR-SKYLINE`, `Intervention #2` by `adk-gemini-copilot`) |
| **5. Cloud Run Deployment** | `infra/03_deploy_cloud_run.sh` (`auraretail-command-center`) | Deployed container (`auraretail-part5-sa` + Secret Manager); live URL reflected updated KPIs (**`13` orders at risk**, **`$22.3K` exposed**, **`$6,124` VIP Revenue Protected** across `2` saved orders) |

---

## Live Execution Results & Screenshots

### 1. Live Operations & Lakehouse Pulse (Initial Command Center Load)
Loaded the Google-colored Multi-Agent Data App in Cloud Shell Web Preview showing all 5 stack pills (`1 · BigQuery ML` through `5 · ADK + MCP`), 4 source-tagged KPI cards (`14 orders` at risk, `$26.0K` historical exposure, `3 hubs · 2 carriers`, `$2,499` protected), and live AlloyDB checkout data.

![AuraRetail Command Center initial live KPIs and Unified Stack](./screenshots/ss_01_command_center_pulse.png)

---

### 2. Multi-Agent ADK Copilot & Specialist Routing
Queried the Google ADK Multi-Agent Copilot (`gemini-3.8-flash` on **Gemini Enterprise Agent Platform**), activating **Policy Guide · Knowledge Catalog** and **Checkout Rescue · AlloyDB** to surface all `14` live at-risk Enterprise VIP carts (`$25,973.64` exposure across Europe, APAC, and North America).

![Multi-Agent ADK specialist badges and live checkout recommendations](./screenshots/ss_02_multi_agent_trace.png)

---

### 3. Closed-Loop VIP Order Rescue & Immutable Audit Ledger
Triggered the gated write action for **`CART-2026-0009`**, upgrading shipping to `CAR-SKYLINE` (`VIP_PRIORITY_AIR_UPGRADE`), recording **`$3,624.66`** (`$3,625`) as `Intervention #2` by `adk-gemini-copilot`, and persisting both `CART-2026-0009` (`$3,625`) and `CART-2026-0001` (`$2,499`) in the **Saved Orders Log**.

![Closed-loop rescue of CART-2026-0009 and Saved Orders Log](./screenshots/ss_03_live_rescue_ledger.png)

---

### 4. Production Deployment on Google Cloud Run (`auraretail-command-center`)
Deployed to Cloud Run (`asia-south1`) with `auraretail-part5-sa` and Secret Manager (`auraretail-alloydb-password`), serving the refreshed post-rescue state live (`13` VIP orders at risk, `$22.3K` live checkout exposure, **`$6,124`** VIP Revenue Protected across `2` saved & audited orders, and APAC `$9,251` / Europe `$8,714` regional bars).

![Live Cloud Run Command Center showing updated $6,124 VIP Revenue Protected](./screenshots/ss_04_cloud_run_live_url.png)

---

## Fixes & Operational Learnings Applied in This Repo

1. **Streamlit WebSocket Proxy Fix in [`infra/02_run_local.sh`](./infra/02_run_local.sh) & [`entrypoint.sh`](./entrypoint.sh):**
   Cloud Shell Web Preview (`*.cloudshell.dev`) hung indefinitely on initial page load despite `http://127.0.0.1:8080` returning `HTTP 200`. Added `--server.enableWebsocketCompression=false` to both local and container `streamlit run` commands so reverse proxies stream WebSockets immediately.
2. **Cloud Monitoring API Telemetry Fix in [`infra/01_enable_apis_and_iam.sh`](./infra/01_enable_apis_and_iam.sh):**
   Enabled `monitoring.googleapis.com` alongside the core Part 5 APIs to eliminate `Cloud Monitoring API has not been used` `PermissionDenied` RPC logs from MCP Toolbox's AlloyDB Go Connector.
3. **`PRINCIPAL_EMAIL` Formatting Note in [`.agents/skills/auraretail-adk-mcp-lab/references/troubleshooting.md`](../.agents/skills/auraretail-adk-mcp-lab/references/troubleshooting.md):**
   Unlike Challenge 01–04 `.env` files (`user:email@...`), Challenge 05's `infra/01_enable_apis_and_iam.sh` prepends `user:` automatically, so `PRINCIPAL_EMAIL` in `.env` must be the bare email.
4. **Local Validation Script Fixes in [`tests/validate_project.py`](./tests/validate_project.py):**
   Removed the missing `docs/BLOG_POST.md` check, pointed skill/`AGENTS.md`/root file checks to the monorepo root, and added Windows Git Bash detection via `shutil.which("bash")`.

---

## Challenge Folder Structure

```text
challenge-05-adk-mcp-app/
├── app/
│   └── command_center.py                      # Google-colored Streamlit Multi-Agent Data App
├── auraretail_agent/
│   ├── __init__.py                            # Exports root_agent (compatible with adk web / adk run)
│   ├── agent.py                               # 4-agent Google ADK hierarchy + MCP toolsets
│   └── runtime.py                             # Persistent asyncio ADK Runner & dashboard loader
├── docs/
│   ├── IMPLEMENTATION_GUIDE.md                # Step-by-step local + Cloud Run runbook
│   └── images/                                # Architecture, multi-agent & closed-loop diagrams
├── infra/
│   ├── 01_enable_apis_and_iam.sh              # Enables Cloud Run, Build, AI Platform, Monitoring & IAM
│   ├── 02_run_local.sh                        # Starts MCP Toolbox + app on :8080 (Websocket fix)
│   ├── 03_deploy_cloud_run.sh                 # Deploys to Cloud Run with runtime SA + Secret Manager
│   └── 99_cleanup.sh                          # Safe Challenge 5 teardown (preserves Challenges 1–4)
├── screenshots/                               # 4 verified Cloud Shell Web Preview & Cloud Run screenshots
├── tests/
│   └── validate_project.py                    # Zero-cost local validation suite
├── toolbox/
│   ├── render_tools_yaml.py                   # Zero-secret YAML renderer keeping ${ALLOYDB_PASSWORD}
│   └── tools.template.yaml                    # Declarative MCP Toolbox v1.19.0 sources & toolsets
├── .dockerignore
├── .env.example
├── Dockerfile
├── entrypoint.sh
├── README.md
└── requirements.txt
```

> **Note:** The companion Agent Skill lives at [`../.agents/skills/auraretail-adk-mcp-lab/`](../.agents/skills/auraretail-adk-mcp-lab/) at the repository root so Antigravity and compatible coding agents auto-discover it.

---

## Reproducing Locally / Deploying to Cloud Run

1. Ensure Challenges 01–04 (`auraretail_ds`, `auraretail_lakehouse`, Knowledge Catalog entries, and `auraretail-pg18-cluster` with Challenge 04 SQL 01–05) are active in your project & region.
2. Move into this challenge folder and configure `.env` from [`.env.example`](./.env.example):
   ```bash
   cd challenge-05-adk-mcp-app
   cp .env.example .env
   # Set PROJECT_ID, GOOGLE_CLOUD_PROJECT, REGION, BQ_LOCATION, ALLOYDB_PASSWORD, and bare PRINCIPAL_EMAIL
   ```
3. Validate locally, enable APIs/IAM, and test in Cloud Shell Web Preview (`:8080`):
   ```bash
   python3 tests/validate_project.py
   chmod +x infra/*.sh entrypoint.sh
   ./infra/01_enable_apis_and_iam.sh
   python3 -m venv .venv && source .venv/bin/activate
   pip install -r requirements.txt
   ./infra/02_run_local.sh
   ```
4. Deploy to Google Cloud Run (with dedicated SA `auraretail-part5-sa` and Secret Manager):
   ```bash
   ./infra/03_deploy_cloud_run.sh
   ```
5. Tear down Challenge 05 (and Challenge 04 AlloyDB if desired) when finished:
   ```bash
   ./infra/99_cleanup.sh
   ../challenge-04-alloydb-lakehouse-sync/infra/99_cleanup.sh
   ```

## Attribution & License

Based on Project 5 of Google Cloud's *A Day in the Life of an Agentic Data Scientist* series ([`AbiramiSukumaran/project-05-adk-mcp-app`](https://github.com/AbiramiSukumaran/project-05-adk-mcp-app)), licensed under the [Apache License 2.0](../LICENSE).
