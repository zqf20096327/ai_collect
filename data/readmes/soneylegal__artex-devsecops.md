<div align="center">

<h1>ARTEX</h1>

**Supervised autonomous pentesting that keeps its evidence.**

[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue.svg)](LICENSE)
[![Release: v0.1.0](https://img.shields.io/badge/release-v0.1.0-2ea043.svg)](https://github.com/soneylegal/artex-devsecops/releases/tag/v0.1.0)
![Python 3.12](https://img.shields.io/badge/python-3.12-3776AB.svg)
![Docker Compose](https://img.shields.io/badge/docker-compose-2496ED.svg)
[![Playwright](docs/assets/badge-playwright.svg)](docs/design/browser-worker.md)
[![Exports](docs/assets/badge-exports.svg)](docs/design/exports-sarif-ocsf.md)

[Quickstart](#quickstart--supervised-production) · [Interface](#interface) · [How it works](#how-it-works) · [Architecture](#architecture) · [Security](#security-and-responsible-use) · [Documentation](#documentation)

</div>

**ARTEX** is a self-hosted autonomous pentesting platform with a trust control plane around the engine: signed scope, human approvals, isolated per-task workers, policy-enforced egress, hard-stop budgets, chained audit, evidence, and CI integration. Operation is **supervised by default**: the agent only runs inside the authorized scope, and sensitive actions still require human decisions.

> **Authorized use only.** Run ARTEX only against targets you own or for which you have explicit written authorization. Keep the signed scope, target gate, and human approvals enabled. Do not expose the panel/control to the internet without a trusted TLS reverse proxy. Model calls consume credits from your DeepSeek key.

## Current status

Initial public release baseline (`v0.1.0`, sanitized from the production-validated code):

- Isolated production stack `artex-prod` defined by `docker-compose.prod.yml` + `.env.prod` (local, ignored), with data/keys/audit under `<ARTEX_PROD_ROOT>` and control at `http://127.0.0.1:18787`.
- Capture/MITM **off by default** (`ARTEX_ENGINE_CAPTURE_UPSTREAM` empty); it can be enabled by explicit staging/engagement decision.
- Smoke baseline against an authorized staging target (generic placeholder: `app.example.test`) completed (`done`, goal `1/1`, 0 findings, 40 turns, ~917k tokens), with control and egress ledgers verified.
- Baseline validation: `335` local unit tests OK and `gitleaks` found no leaks; hosted CI runs on push.
- Domain onboarding automated by `scripts/onboard_engagement.py` + `templates/engagement.prod.yaml`.

## Interface

Demo captures from a local fictional environment (no tokens, cookies, keys, or real client data):

![ARTEX Control — task list](docs/assets/control-tasks.png)
*ARTEX Control (`/control/ui/tasks`): task queue with status, goals, budget, and actions.*

![ARTEX Control — task detail](docs/assets/control-task-detail.png)
*Task detail: budget, deadline, goals, findings, and report export.*

![ARTEX panel — tasks and navigation to Control](docs/assets/panel-tasks.png)
*Native panel (`/function/tasks/`) with the **ARTEX Control** sidebar entry.*

![ARTEX panel — interception approvals](docs/assets/panel-task-approvals.png)
*Task interception approvals: requests, human decisions, and system records.*

## How it works

```mermaid
flowchart LR
    M["Manifest + Ed25519 policy"] --> O["onboard_engagement.py"]
    O --> P["provision_task.py<br/>dry-run + paused task"]
    P --> G{"Human approval<br/>target gate + scope"}
    G -->|denied| X["Execution blocked"]
    G -->|approved + resume| C["control<br/>RBAC · budgets · audit"]
    C --> R["artex-runner"]
    R --> W["isolated worker / sandbox"]
    R --> E["egress proxy<br/>allowlist · DNS pinning · limits"]
    W --> E
    E --> T["authorized target"]
    W <--> L["gw-llm<br/>redaction · fallback · cost"]
    E --> F["findings · evidence · report"]
    C --> F
```

## Supervised production vs. lab/staging

| Use | Stack / files | Address | Capture/MITM | Notes |
|---|---|---|---|---|
| **Supervised production** | `docker-compose.engine.yml` + `docker-compose.prod.yml` + `.env.prod`; project `artex-prod` | Control/panel at `http://127.0.0.1:18787`; recording at `127.0.0.1:18788` | Off by default | Signed scope, manual target gate/scope, data/keys outside `engine-data/`; stack shared across domains |
| **Staging / operation** | `docker-compose.engine.yml` + `.env`; project `artex-panel` | `127.0.0.1:8787` and `8788` | Optional and explicit (`ARTEX_ENGINE_CAPTURE_UPSTREAM=artex:8788`) | Used for controlled validations and smokes; not the production profile |
| **Legacy lab / benchmark** | `docker-compose.yml` + `artex/Dockerfile` | `127.0.0.1:8787` and `5601` | N/A | Fictional Harborline Partner Portal; video reproduction and local benchmark |

`artex-prod` is a single stack for multiple domains: each new target only gets its `.artex/engagements/<name>/manifest.yaml`, signed policy, and task; do not create a stack per domain.

## Quickstart — supervised production

### 1. Start the `artex-prod` stack

Prerequisites: Docker Compose v2, Python 3 with `requirements-dev.txt` dependencies (for onboarding/provisioning scripts), and a production DeepSeek key.

> Run commands from `<ARTEX_REPO_DIR>` (repository root). `<ARTEX_PROD_ROOT>` is the production state root and `<ENGAGEMENT_DIR>` is `.artex/engagements/<name>`.

1. Create `.env.prod` (do not commit; mode `0600`) from `.env.example` and set new values:
   - `POSTGRES_PASSWORD`, `ARTEX_ENGINE_RUNNER_TOKEN`, `PORTAL_PASSWORD` (the latter is required by the base compose even with the local target disabled);
   - `ARTEX_PROD_ROOT=<ARTEX_PROD_ROOT>` and `ARTEX_PROD_DEEPSEEK_KEY_FILE=<ARTEX_PROD_ROOT>/secrets/deepseek.key`;
   - `ARTEX_ENGINE_PORT=18787`, `ARTEX_ENGINE_CAPTURE_PORT=18788`, `ARTEX_ENGINE_TARGET_PORT=13001`, `ARTEX_ENGINE_TARGET_HOST_IP=<host-IP>`;
   - dedicated networks: `ARTEX_ENGINE_EGRESS_NET=artex-prod-egress`, `ARTEX_ENGINE_CAPTURE_NET=artex-prod-capture`, `ARTEX_ENGINE_TASK_NET_PREFIX=artex-prod-task-`;
   - `ARTEX_ENGINE_CAPTURE_UPSTREAM=` **empty**;
   - initial budgets: `ARTEX_TASK_BUDGET_TOKENS=20000000`, `ARTEX_TASK_BUDGET_TURNS=500`, `ARTEX_INTENT_BUDGET_TOKENS=2000000`, `ARTEX_INTENT_BUDGET_TURNS=100`.

2. Create the directories and production key (never copy staging keys without an explicit decision):

   ```bash
   mkdir -p <ARTEX_PROD_ROOT>/{data,keys,control,secrets,secrets/engagement-keys}
   chmod 700 <ARTEX_PROD_ROOT>/{keys,control,secrets,secrets/engagement-keys}
   chmod 600 .env.prod
   # store the key at <ARTEX_PROD_ROOT>/secrets/deepseek.key
   chmod 600 <ARTEX_PROD_ROOT>/secrets/deepseek.key
   # gw-llm runs as UID 10001; grant read access without opening the secret:
   setfacl -m u:10001:r-- <ARTEX_PROD_ROOT>/secrets/deepseek.key
   ```

3. Start the isolated stack and confirm health:

   ```bash
   docker compose -p artex-prod --env-file .env.prod \
     -f docker-compose.engine.yml -f docker-compose.prod.yml up -d --build
   curl -fsS http://127.0.0.1:18787/control/health
   ```

4. On first start, open `http://127.0.0.1:18787/setup`, create the password for user `ARTEX` (the setup token appears once in the panel log; do not share the log unredacted), and sign in. Store the password/token in `0600` files outside the repository, for example under `<ARTEX_PROD_ROOT>/secrets/`.

5. Verify that capture is off:

   ```bash
   python3 scripts/configure_panel_capture.py \
     --url http://127.0.0.1:18787 \
     --runner-container artex-prod-artex-runner-1 \
     --panel-container artex-prod-artex-1 \
     --capture-net artex-prod-capture \
     --verify --disable \
     --token-file <ARTEX_PROD_ROOT>/secrets/admin.token
   ```

### 2. Onboard a new domain in one command

```bash
python3 scripts/onboard_engagement.py \
  --name prod-example \
  --domain example.com \
  --project example-prod \
  --owner soneylegal \
  --approver soneylegal \
  --ticket PROD-EXAMPLE-2026-12-27 \
  --profile smoke \
  --goal-file <ARTEX_REPO_DIR>/goal-example.txt \
  --pause-before-approval
```

The helper generates `.artex/engagements/<name>/manifest.yaml` from `templates/engagement.prod.yaml`, validates the manifest, signs the policy with the private key under `<ARTEX_PROD_ROOT>/secrets/engagement-keys/<name>/keys/` (outside the repository), runs `provision_task.py --dry-run`, and prints the real provisioning command. Use `--profile standard` when the budget allows; `deep` requires raising the `.env.prod` budgets.

### 3. Approve, run, and generate the report

1. Run the real command printed by the helper, **without** `--dry-run` and without `--no-target-gate`. With `--pause-before-approval`, the task stays paused.
2. Open the panel at `http://127.0.0.1:18787/function/tasks/detail/?id=<task-id>` and manually approve:
   - the **target gate**;
   - the target **scope** (agent-added scope does not grant egress until operator approval).
3. Resume the task only after approvals (and with the LLM key configured):

   ```bash
   export ARTEX_CONTROL_TOKEN="$(cat <ARTEX_PROD_ROOT>/secrets/admin.token)"
   curl --noproxy '*' -sS -X POST \
     -H "Authorization: Bearer $ARTEX_CONTROL_TOKEN" \
     -H 'Content-Type: application/json' \
     -d '{"action":"resume"}' \
     http://127.0.0.1:18787/api/tasks/<task-id>/control
   ```

4. Track it at `http://127.0.0.1:18787/control/ui/tasks` and export the sanitized report:

   ```bash
   python3 scripts/task_report.py --task-id <task-id> --format markdown \
     --output <ENGAGEMENT_DIR>/report.md \
     --url http://127.0.0.1:18787 \
     --token "$(cat <ARTEX_PROD_ROOT>/secrets/admin.token)"
   ```

5. Runner control approvals appear at `http://127.0.0.1:18787/control/ui/approvals`; no script auto-approves target gate, scope, or control requests.

### 4. Capture/MITM (optional, off by default)

In production, `ARTEX_ENGINE_CAPTURE_UPSTREAM` is empty and `traffic_capture`/`agent_traffic_binding` stay off. For an engagement that truly needs traffic tied to findings, enable it explicitly after reviewing CA/network/retention, set `ARTEX_ENGINE_CAPTURE_UPSTREAM=artex:8788` only in the authorized environment, and validate with `configure_panel_capture.py --verify` (without `--disable`). Without capture, there is no automatic traffic snapshot binding.

### 5. Staging and legacy lab

```bash
# Operational staging stack (8787/8788)
cp .env.example .env   # configure secrets and, if needed, ARTEX_ENGINE_CAPTURE_UPSTREAM=artex:8788
docker compose --env-file .env -f docker-compose.engine.yml up -d --build

# Legacy lab with fictional Harborline (8787/5601) - not for production
docker compose up -d --build
```

## Architecture

```mermaid
flowchart TB
    subgraph U["Operator / CI"]
        UI["Console / CLI / GitHub Actions"]
    end
    subgraph P["artex-prod — isolated stack"]
        C["control<br/>gateway · RBAC · approvals"]
        A["artex<br/>panel + engine"]
        R["artex-runner"]
        W["isolated worker"]
        E["egress proxy"]
        L["gw-llm"]
        DB[("PostgreSQL")]
        AUD["Audit ledgers"]
    end
    T["Authorized target"]
    LLM["Approved LLM provider"]
    UI --> C
    C --> A
    A --> DB
    C --> R
    R --> W
    R --> E
    W --> E
    E --> T
    W --> L
    L --> LLM
    C --> AUD
```

| Component | Role |
|---|---|
| `control` | Gateway/control plane: authentication and RBAC, service tokens, signed scope policy, target gate/approvals, budgets, chained audit, `/control/ui/*` console, task/report proxy, and scans/evidence API |
| `artex` | Upstream panel/engine (Go + Next.js + PostgreSQL) pinned by digest; runs planner/workers and stores tasks, findings, and traffic |
| `artex-runner` | Upstream runner that creates isolated worker and egress proxy per task; not exposed |
| `worker` + `egress` | Read-only worker without keys/host socket and our own egress proxy with ephemeral token, DNS pinning, allowlist/deny-list, limits, and audit |
| `gw-llm` | Governed model gateway: sole holder of the LLM key, profiles/fallback, classification, redaction, and budget |
| `postgres` | Panel database + `control` schema (tokens, approvals, budgets, scans, evidence, audit) |
| `target` (lab) | Fictional Harborline Partner Portal; optional in the lab (`target/`) and excluded from the production start (`--profile lab-target`) |
| `docker-compose.prod.yml` | Production override: mounts under `ARTEX_PROD_ROOT`, LLM key outside the repo, and local `target` disabled by default |

An execution flows as: **manifest → signed policy → provisioning → human approvals → isolated worker/egress → LLM via `gw-llm` → findings/evidence → audit → report**.

## Variables and secrets

| Variable / file | Purpose |
|---|---|
| `.env.example` | Staging/production variable template; never contains real secrets |
| `.env` / `.env.prod` | Local staging / production configuration; both ignored by Git; `.env.prod` must be `0600` |
| `POSTGRES_PASSWORD`, `PORTAL_PASSWORD`, `ARTEX_ENGINE_RUNNER_TOKEN` | Required base compose secrets; generate fresh random values per environment |
| `DEEPSEEK_API_BASE`, `ARTEX_LLM_MODEL` | Endpoint/model used by `gw-llm`; the key lives in a file, never in panel/worker |
| `ARTEX_PROD_ROOT`, `ARTEX_PROD_DEEPSEEK_KEY_FILE` | State root and LLM key file in the `artex-prod` stack |
| `ARTEX_ENGINE_PORT`, `ARTEX_ENGINE_CAPTURE_PORT`, `ARTEX_ENGINE_TARGET_PORT` | Loopback ports for control/panel, recording proxy, and local target (prod: `18787`/`18788`/`13001`) |
| `ARTEX_ENGINE_CAPTURE_UPSTREAM` | Empty in production; in staging, `artex:8788` explicitly enables capture |
| `ARTEX_ENGINE_EGRESS_NET`, `ARTEX_ENGINE_CAPTURE_NET`, `ARTEX_ENGINE_TASK_NET_PREFIX` | Isolated per-environment network names/prefixes |
| `ARTEX_TASK_BUDGET_TOKENS/TURNS`, `ARTEX_INTENT_BUDGET_TOKENS/TURNS` | Runtime budget and per-task budget fallback; `smoke`/`standard`/`deep` profiles have their own limits |
| `ARTEX_CONTROL_APPROVAL_TTL`, `ARTEX_BUDGET_PRICE_*_PER_M` | Approval validity and estimated cost pricing |
| `ARTEX_GATEWAY_*` | Gateway profiles/policy, failover, redaction, service token, and usage/cost ledger |
| `secrets/deepseek.key` (lab) / `<ARTEX_PROD_ROOT>/secrets/deepseek.key` (prod) | DeepSeek key; never commit |
| `<ENGAGEMENT_DIR>/` (`.artex/engagements/<name>/`) | Engagement manifest, signed policy, public keys, approval-rules, summary, goal, and local report; ignored by Git |
| `manifest.yaml` (root) | Legacy/local lab/staging hmg manifest; do not use for new production engagements; ignored by Git |
| `docs/adr/`, `docs/design/`, `docs/api/` | Decisions, operations, contracts, and limits |

**Secret permissions differ between lab and production:**

- Lab/staging: `gw-llm` runs as UID `10001`; `secrets/deepseek.key` must be readable by that UID (the historical README used `0644` inside a restricted home directory), and the root `.env` is ignored.
- Production: `.env.prod` `0600`; `<ARTEX_PROD_ROOT>/secrets` directory `0700`; key `0600` with read access granted to UID `10001` via ACL (`setfacl -m u:10001:r--`), or equivalent restricted permission; engagement private keys in a `0700` directory outside the repository (`signing.key` `0600`). Do not copy staging permissions to production.

## Documentation

- **Production and operations:** [`docs/design/production-onboarding.md`](docs/design/production-onboarding.md), [`docs/engine.md`](docs/engine.md), [`docs/adr/0026-traffic-capture-and-control-ui.md`](docs/adr/0026-traffic-capture-and-control-ui.md), [`docs/adr/0027-task-operations-console-and-provisioning.md`](docs/adr/0027-task-operations-console-and-provisioning.md), [`docs/design/browser-worker.md`](docs/design/browser-worker.md), [`docs/adr/0024-engagement-profiles.md`](docs/adr/0024-engagement-profiles.md), [`docs/design/engagement-profiles.md`](docs/design/engagement-profiles.md), [`docs/adr/0023-discover-read-only.md`](docs/adr/0023-discover-read-only.md), [`docs/design/discovery-read-only.md`](docs/design/discovery-read-only.md).
- **Security and control:** [`docs/security/threat-model.md`](docs/security/threat-model.md), [`docs/design/scope-policy.md`](docs/design/scope-policy.md), [`docs/design/approvals-risk-kill-switch.md`](docs/design/approvals-risk-kill-switch.md), [`docs/design/budgets-limits.md`](docs/design/budgets-limits.md), [`docs/design/audit-ledger.md`](docs/design/audit-ledger.md), [`docs/design/auth-secrets.md`](docs/design/auth-secrets.md), [`docs/design/rbac-service-tokens.md`](docs/design/rbac-service-tokens.md), [`docs/design/backup-restore-retention.md`](docs/design/backup-restore-retention.md).
- **Evidence, CI, and DevSecOps:** [`docs/design/evidence-bundle.md`](docs/design/evidence-bundle.md), [`docs/design/finding-lifecycle.md`](docs/design/finding-lifecycle.md), [`docs/design/ci-cli-api.md`](docs/design/ci-cli-api.md), [`docs/design/ci-integrations.md`](docs/design/ci-integrations.md), [`docs/design/exports-sarif-ocsf.md`](docs/design/exports-sarif-ocsf.md), [`docs/design/notifications-issues.md`](docs/design/notifications-issues.md), [`docs/design/observability-cost.md`](docs/design/observability-cost.md), [`observability/alerts.yml`](observability/alerts.yml), [`observability/grafana-dashboard.json`](observability/grafana-dashboard.json), [`docs/design/model-gateway-governance.md`](docs/design/model-gateway-governance.md), [`docs/design/source-aware-context.md`](docs/design/source-aware-context.md), [`examples/source-aware/`](examples/source-aware/), [`docs/design/risk-taxonomy.md`](docs/design/risk-taxonomy.md), [`docs/design/skills-prompt-evaluation.md`](docs/design/skills-prompt-evaluation.md), [`docs/api/artex-control-v1.yaml`](docs/api/artex-control-v1.yaml).
- **Roadmap and gates:** [`docs/ROADMAP.md`](docs/ROADMAP.md), [`docs/gates/G1-operacao-segura.md`](docs/gates/G1-operacao-segura.md), [`docs/gates/G2-devsecops-mvp.md`](docs/gates/G2-devsecops-mvp.md), [`docs/gates/G3-diferenciacao.md`](docs/gates/G3-diferenciacao.md), [`docs/gates/G4-producao-supervisionada.md`](docs/gates/G4-producao-supervisionada.md), [`docs/ci.md`](docs/ci.md).
- **ADRs:** [0001-engine-baseline.md](docs/adr/0001-engine-baseline.md), [0002-scope-policy.md](docs/adr/0002-scope-policy.md), [0003-engine-sandbox-egress.md](docs/adr/0003-engine-sandbox-egress.md), [0004-audit-ledger.md](docs/adr/0004-audit-ledger.md), [0005-auth-sessions-secrets.md](docs/adr/0005-auth-sessions-secrets.md), [0006-control-plane-rbac-tokens.md](docs/adr/0006-control-plane-rbac-tokens.md), [0007-approvals-risk-kill-switch.md](docs/adr/0007-approvals-risk-kill-switch.md), [0008-budgets-limits.md](docs/adr/0008-budgets-limits.md), [0009-evidence-bundle.md](docs/adr/0009-evidence-bundle.md), [0010-backup-restore-retention.md](docs/adr/0010-backup-restore-retention.md), [0011-ci-cli-api-contract.md](docs/adr/0011-ci-cli-api-contract.md), [0012-sarif-ocsf-export.md](docs/adr/0012-sarif-ocsf-export.md), [0013-ci-integrations.md](docs/adr/0013-ci-integrations.md), [0014-finding-lifecycle.md](docs/adr/0014-finding-lifecycle.md), [0015-notifications-issues.md](docs/adr/0015-notifications-issues.md), [0016-harborline-benchmark.md](docs/adr/0016-harborline-benchmark.md), [0017-observability-cost.md](docs/adr/0017-observability-cost.md), [0018-governed-model-gateway.md](docs/adr/0018-governed-model-gateway.md), [0019-source-aware-context.md](docs/adr/0019-source-aware-context.md), [0020-risk-taxonomy.md](docs/adr/0020-risk-taxonomy.md), [0021-skills-prompt-evaluation.md](docs/adr/0021-skills-prompt-evaluation.md), [0022-producao-supervisionada.md](docs/adr/0022-producao-supervisionada.md), [0023-discover-read-only.md](docs/adr/0023-discover-read-only.md), [0024-engagement-profiles.md](docs/adr/0024-engagement-profiles.md), [0025-browser-worker.md](docs/adr/0025-browser-worker.md), [0026-traffic-capture-and-control-ui.md](docs/adr/0026-traffic-capture-and-control-ui.md), [0027-task-operations-console-and-provisioning.md](docs/adr/0027-task-operations-console-and-provisioning.md).
- **Project policies:** [`SECURITY.md`](SECURITY.md), [`NOTICE`](NOTICE).
- **Releases and project policies:** [`docs/releases/v0.1.0.md`](docs/releases/v0.1.0.md), [`SECURITY.md`](SECURITY.md), [`NOTICE`](NOTICE).
- **Skills and benchmark:** [`skills/README.md`](skills/README.md), [`docs/design/harborline-benchmark.md`](docs/design/harborline-benchmark.md), [`benchmark/harborline/`](benchmark/harborline/).

## Repository layout

```text
.
├── docker-compose.engine.yml     # operational stack (staging/production)
├── docker-compose.prod.yml       # production override (artex-prod)
├── templates/engagement.prod.yaml
├── scripts/
│   ├── onboard_engagement.py     # one-command domain onboarding
│   ├── provision_task.py         # policy/session/budget/constraints + target gate
│   ├── configure_panel_capture.py
│   ├── engagement_cli.py         # signed policy validate/prepare/run
│   ├── task_report.py
│   ├── artex_cli.py              # scan/retest/report/verify/export
│   └── control_plane_cli.py      # RBAC/tokens/budgets/approvals/audit
├── gw/                           # control plane, LLM gateway, egress, evidence, tests
├── engine/                       # Dockerfiles/worker/egress/init and build certs
├── docs/                         # operations, ADRs, design, security, API, assets
├── skills/                       # original skills/prompts catalog and evaluation
├── benchmark/harborline/         # golden lab benchmark
├── target/                       # Harborline Partner Portal (fictional)
└── docker-compose.yml            # legacy lab reproduced from the video
```

## Troubleshooting

- **`/control/health` does not respond:** check `docker compose -p artex-prod --env-file .env.prod -f docker-compose.engine.yml -f docker-compose.prod.yml ps` and `control`/`artex` logs; ports `18787`/`18788` must not be in use by staging/lab.
- **Capture/MITM will not disable:** run `configure_panel_capture.py --verify --disable` with the production container/network names; in staging the verifier reports capture enabled by design, which is not a production failure.
- **`gw-llm` returns `503` / key not configured:** key is missing, empty, or unreadable by UID `10001`; fix the ACL/permission on the file pointed to by `ARTEX_PROD_DEEPSEEK_KEY_FILE` and restart `gw-llm`.
- **Task stuck waiting for approval:** approve the target gate **and** scope at `/function/tasks/detail/?id=<id>` before resuming; approving scope after start recreates egress and may cause transient auth/rate-limit failures. The signed policy has a short window: if it expires, regenerate/reinstall the policy before resume.
- **Budget preflight rejected:** `deep` requires a runtime minimum of 50M tokens/1000 turns; the initial `.env.prod` uses 20M/500 for `smoke`/`standard`. Raise the budget explicitly or choose the appropriate profile.
- **`rate_limited` on egress:** the production template starts at 1 req/s; SPA pages open multiple connections. Adjust `limits.requestsPerSecond`/`maxConcurrent` in the engagement manifest and reissue the policy.
- **Findings without traffic binding:** capture is off; enable it explicitly for the engagement or treat missing snapshots as an evidence limitation.
- **Onboarding helper fails:** check `requirements-dev.txt` (PyYAML/cryptography), the private key directory outside the repository, the `--goal-file` path, and the token at `<ARTEX_PROD_ROOT>/secrets/admin.token`.
- **Remote access:** panel/control listen on loopback only; use a trusted TLS reverse proxy and do not publish the local `target`. SSO/MFA/SCIM are currently out of scope.

## Security and responsible use

- Never commit `.env`, `.env.prod`, `secrets/`, `.artex/`, `manifest.yaml`, private keys (`signing.key`), or reports containing customer data; per-engagement local artifacts live in `.artex/engagements/<name>/` (`<ENGAGEMENT_DIR>`, ignored by Git), separate from the legacy root `manifest.yaml`. Review `git status` before every commit.
- Use one authorized target at a time, with explicit ticket/owner/approver in the manifest; never use `--no-target-gate` in production.
- Treat `unverified` findings as hypotheses until human verification/retest; do not mutate without approval and do not test invite redemption/credentials in production without specific authorization.
- Periodically export control/egress ledgers and run backup drills for production state; the local anchor is tamper-evident, not tamper-proof, without an external head.
- If a DeepSeek key is exposed, revoke it and generate a new one immediately.

## Origin, baseline, legal differences, and credits

### Origin and timeline

- The repository started as a reproduction of the lab from the video `Lab-de-Invasão-Configurando-a-ARTEX-DeepSeek-do-Zero-ao-Ataque-Contra-um-Servidor.mp4`, using **ARTEX** compiled from the `horizonl/ARTEX` fork (branch `english-ui`, commit `f9642c1da239964094e757c518d69ff7a81ffd2e`, 2026-10-07), derived from the then-existing `Autumn-27/ARTEX` project.
- The original `Autumn-27/ARTEX` repository is no longer available on GitHub; the most active community continuation is `BaaRai/ARTEX` (`https://github.com/BaaRai/ARTEX`). After ADR-0001, **BaaRai/ARTEX `v0.7.2`** became the digest-pinned upstream engine for the operational stack (`docker-compose.engine.yml`), while the legacy lab keeps the `f9642c1` snapshot via `docker-compose.yml`/`artex/Dockerfile`.
- The **Harborline Partner Portal** in `target/` is a fictional recreation for the lab/benchmark, not the original target from the video; target data, users, and credentials are fictional. No `.env` file is tracked; provide runtime environment values locally and never put real secrets in the repository.

### What is original to this repository vs. upstream

- **Upstream:** ARTEX engine/panel/runner and their pinned images (BaaRai `v0.7.2` in the operational stack; `horizonl/ARTEX f9642c1` in the legacy lab), plus third-party dependencies such as Node.js, Playwright/Chromium, and Python packages.
- **From this repository:** the control plane and gateway in `gw/`, egress/worker proxies and wrappers, scope/signature policy, approvals/kill switch, budgets, audit/evidence, CLI/CI/SARIF/OCSF, notifications/observability, production onboarding (`docker-compose.prod.yml`, `templates/engagement.prod.yaml`, `scripts/onboard_engagement.py`, `scripts/provision_task.py`), tests, documentation, and the fictional Harborline target.
- The control UI/console is a companion layer served by our `control`, without forking the upstream panel; the “ARTEX Control” navigation is injected by the HTML proxy.

| Original block | What did not exist in the audited baselines (`horizonl/ARTEX f9642c1` and `BaaRai/ARTEX v0.7.2`) |
|---|---|
| Control plane/RBAC + Ed25519 policy | Control gateway with roles, service tokens, action-bound approvals, kill switch, and signed scope |
| Own egress + chained capture | Egress proxy with per-task token, DNS pinning, limits, and capture direct leg with its own audit |
| Budgets/evidence/audit | Per-task/project budgets with hard stop, tamper-evident ledger, reproducible bundle, and offline verifier |
| CLI/CI/SARIF/OCSF | `scan`/`retest`/`report`/`verify`, OpenAPI, GitHub/GitLab/Jenkins, SARIF 2.1.0, OCSF 1.10, and finding lifecycle |
| Production onboarding | Isolated `artex-prod` stack, manifest template, and `onboard_engagement.py` with human approval |

### Licensing and legal limits

- This repository is licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**; the full text is in [`LICENSE`](LICENSE). Copyright (C) 2026 soneylegal and contributors to this repository.
- Upstream ARTEX/BaaRai components retain their own licenses and notices: ARTEX/BaaRai is distributed under **AGPL-3.0**, with additional terms recorded in the upstream repository. This repository's license does not remove third-party copyrights, attributions, or obligations; ADR-0001/`docs/engine.md` condition offering it as a network service or commercializing it on legal review and compliance with applicable obligations (including attribution and corresponding-source availability).
- AGPL-3.0 requires that users interacting with modified versions over a network can obtain the corresponding source; when distributing or offering ARTEX as a service, preserve `LICENSE`, copyright/attribution notices, and applicable upstream obligations. Consult the upstream repositories and obtain legal advice before redistributing, combining, or offering the combined work as a service; this README is not legal advice.
- This project is **not affiliated with or endorsed by** the maintainers of `horizonl/ARTEX`, the defunct `Autumn-27/ARTEX`, or `BaaRai/ARTEX`. Upgrading the engine to a newer fork diverges from the lab snapshot and requires revalidating schema, gateway, task flow, and security.

### Credits and inspiration

- Inspiration: the reference video cited above, which is not distributed in this repository.
- Upstream community: `horizonl/ARTEX` (lab baseline) and `BaaRai/ARTEX` (pinned operational engine), with attribution to their authors and licenses.
- Harborline Partner Portal, compose files, gateway, control plane, documentation, tests, and production automation were created for this project. Node.js, Playwright/Chromium, and other dependencies retain their original licenses (see ADR-0025 for the browser-worker base).
