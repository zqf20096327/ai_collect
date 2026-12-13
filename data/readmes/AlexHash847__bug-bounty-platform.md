# Bug Bounty Platform

A local-first workbench for authorized bug bounty research. Nine agents collect facts, propose checks, validate findings and draft reports. A separate controller decides which requests they may send. One Python process, SQLite, no Docker and no queue.

The platform does not discover targets. You add a program and its assets, confirm the scope, and every active request passes through the scope controller. Anything outside the confirmed scope is blocked and logged. A finding stays a hypothesis until it is validated.

[![Tests](https://github.com/AlexHash847/bug-bounty-platform/actions/workflows/tests.yml/badge.svg)](https://github.com/AlexHash847/bug-bounty-platform/actions/workflows/tests.yml)
[![Release](https://img.shields.io/github/v/release/AlexHash847/bug-bounty-platform?label=release)](https://github.com/AlexHash847/bug-bounty-platform/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## What you get

- **Nine roles plus a supervisor.** Coordinator, recon, asset intelligence, web analysis, code analysis, vulnerability research, validation, triage and reporting. The supervisor is a chat agent tied to one research run.
- **Scope enforcement.** The controller hashes the confirmed asset set with SHA-256 and checks scheme, port, method, domain, URL, CIDR and exclusions. It also handles DNS-rebinding protection, rate limits, a request log, one-time approvals and a kill switch.
- **Deterministic checks.** More than 30 rules mapped to CWE-79/89/22/601/942/538/548/614/1021/326/298/350/1035 and others. A rule fires on evidence, not on a missing header alone.
- **Evidence-first findings.** Every claim in a finding can be rechecked from the panel without another model call.
- **Model routing.** Any OpenAI-compatible API. Save a key, fetch the provider's model list, pick one default model and optionally override it per agent. The list is cached; the key is never returned by the API.
- **Reports.** Markdown, JSON and PDF from the same finding data.
- **Local by default.** The panel listens on `127.0.0.1`, has no login and keeps data in the user profile. Server mode with password and TOTP is a separate deployment.
- **Small footprint.** FastAPI, SQLite WAL and a worker thread in one process. It fits a 3 vCPU / 8 GB VPS with one or two concurrent runs.

## At a glance

| | |
|---|---|
| Runtime | Python 3.12+, FastAPI, SQLite WAL |
| Agents | 9 specialized roles + supervisor |
| Checks | 30+ deterministic rules |
| Models | Any OpenAI-compatible API; optional model per agent |
| Reports | Markdown, JSON, PDF |
| Windows | One-file `BugBountyPlatform.exe`, no Python required |
| Linux | One-file x86_64 binary or `./start.sh` from source |
| Auth | Loopback local mode; optional password + TOTP for server mode |
| License | MIT |

## How it works

```
browser ──HTTP/HTTPS──► FastAPI (api.py) ──► SQLite (WAL)
                       │
                       ├── orchestrator.py ──► agents.py ──► llm.py ──► provider /chat/completions
                       │        │                 │
                       │        │                 └── model_for(agent): agent_models[agent] || model
                       │        └──► checks.py (30+ rules)
                       │
                       └── collectors.py / deep.py
                                │
                                └──► security/controller.py ──► security/netguard.py
                                          scope, rate limits, approvals, request_log
```

The orchestrator moves a run through `plan → recon → intel → web → code → checks → research → validation → escalate → triage → report`. A failed optional stage is marked skipped; a failed `plan`, `recon` or `research` stops the run. Runs that were `running` when the process stopped return to the queue at the same stage.

## Screenshots

| Dashboard | Model settings |
|---|---|
| ![Dashboard](docs/screenshots/dashboard.png) | ![Model settings](docs/screenshots/settings-models.png) |
| **Agents** | **Programs** |
| ![Agents](docs/screenshots/agents.png) | ![Programs](docs/screenshots/programs.png) |

## Quick start

### Windows

Download [BugBountyPlatform-windows-x64.zip](https://github.com/AlexHash847/bug-bounty-platform/releases/latest), unpack it and run `BugBountyPlatform.exe`. It is one file and needs no Python. Data goes to `%LOCALAPPDATA%\BugBountyPlatform`, the panel opens at `http://127.0.0.1:8765`.

The exe is signed with Authenticode using a self-signed certificate. The public certificate is in the archive; adding it to Trusted Publishers removes the unknown-publisher warning. SmartScreen may still warn until the file builds reputation.

Change the port with `BugBountyPlatform.exe --port 9000`.

To run from source, use `start.bat` with Python 3.12+. The first launch creates `.venv`, installs dependencies and opens the browser. To build the exe:

```powershell
powershell -ExecutionPolicy Bypass -File packaging\build_windows.ps1
```

The result is `dist\BugBountyPlatform-windows-x64.zip`. CI does the same on `windows-latest` for `v*` tags.

### Linux

Download [BugBountyPlatform-linux-x86_64.tar.gz](https://github.com/AlexHash847/bug-bounty-platform/releases/latest):

```bash
wget https://github.com/AlexHash847/bug-bounty-platform/releases/latest/download/BugBountyPlatform-linux-x86_64.tar.gz
tar -xzf BugBountyPlatform-linux-x86_64.tar.gz
chmod +x BugBountyPlatform
./BugBountyPlatform
```

One binary, no Python required. Data goes to `~/.local/share/BugBountyPlatform`, the panel opens at `http://127.0.0.1:8765`. The binary is built on Debian 13 (glibc 2.41); on older distributions use the source launcher.

From source:

```bash
git clone https://github.com/AlexHash847/bug-bounty-platform.git
cd bug-bounty-platform
./start.sh
```

Python 3.12+ is required. On Debian/Ubuntu install `python3-venv` first. The first launch creates `.venv`, installs dependencies and opens the browser.

macOS uses the same `start.sh`; it is not separately tested.

## Server mode

Local mode is the default and is all most users need. Server mode is a separate deployment for a Linux VPS with password + TOTP, TLS and systemd.

Read the full guide in [docs/server.md](docs/server.md). It covers the service user, `/opt/bounty` and `/srv/bounty` layout, TLS, database initialization, the systemd unit, firewall rules and backups.

Do not expose local mode to a network. It has no login by design and holds your API key.

## Models

1. Open **Settings → API models**.
2. Enter a Base URL and key. Any OpenAI-compatible API works: `https://api.deepseek.com`, `https://openrouter.ai/api/v1`, a local gateway or your own proxy.
3. Save. The panel calls `GET {base_url}/models`, parses the response, stores the list in `config.json` and shows the model count.
4. Pick a default model and, if needed, a different model for each agent. The list is grouped by provider. If a model is missing, choose **other model…** and type it.

The **Load all models** button tests the list before saving. The key is not written to logs and is not returned by the API. The cache is cleared when the key or Base URL changes.

`llm` fields in the config:

| field | meaning |
|---|---|
| `base_url` | OpenAI-compatible endpoint |
| `api_key` | provider key, shown masked in the panel |
| `model` | default model |
| `agent_models` | `{"web": "...", "triage": "..."}` — per-agent model |
| `models_cache` | last model list, without the key |
| `max_output_tokens` | response limit, default 8000 |
| `timeout_s`, `max_retries` | API timeout and retries |

## API

```
POST /api/auth/login|logout            GET /api/me
GET|PUT /api/settings                  GET /api/models[?refresh=1]
POST /api/models                       POST /api/settings/test-llm|test-telegram
GET|POST /api/programs                 GET|PUT|DELETE /api/programs/{id}
POST /api/programs/{id}/assets         POST /api/programs/{id}/confirm-scope
POST /api/programs/{id}/start          GET /api/programs/{id}/versions
GET /api/agents                        GET /api/agents/{key}/events
GET /api/runs                          GET /api/runs/{id}
POST /api/runs/{id}/stop|resume|deepen GET|POST /api/runs/{id}/chat
GET /api/approvals                     POST /api/approvals/{id}/approve|reject|revoke
GET|PATCH /api/findings/{id}           POST /api/findings/{id}/verify
GET|PUT|DELETE /api/reports/{id}       GET /api/reports/{id}/export?fmt=md|pdf|json
GET /api/logs?source=agent|controller|audit|llm|notifications
POST /api/kill-switch                  GET /api/security/status
GET /api/health
```

`POST /api/models` accepts `{"base_url": "...", "api_key": "..."}` and checks the key before saving. The response contains `models`, `items` (`id`, `owned_by`, `context_length`, `pricing`), `count` and `fetched_at`. `GET /api/models` returns the cache; `?refresh=1` calls the provider again.

## Tests

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt pytest
.venv/bin/python -m pytest tests -q
```

57 tests cover the controller, scope, approvals, kill switch, auth and local mode, settings API, deterministic checks and model-list parsing. Tests do not use the network; the provider is mocked.

## Limitations

- Concurrency is configurable (`max_concurrent_runs`, `max_parallel_tasks`); the service uses about 50–150 MB of RAM.
- PDF output uses fpdf2; complex Markdown tables are not rendered.
- No Prometheus or Grafana. Monitoring is `/api/health`, journald and cron.
- Server mode ships with a self-signed certificate by default. A public deployment needs a domain, a proper certificate and a restricted port.
- Code analysis does not clone repositories: it looks at JS inside the scope and at repo assets you provide.
- Reports are exported, not submitted to platforms automatically.
- Every finding remains a hypothesis until it is validated.

## License and authorized use

MIT, see [LICENSE](LICENSE).

Use this project only within published bug bounty programs and with the asset owner's permission. Do not use it against systems you do not own or have permission to test, outside scope, for DoS, social engineering or data exfiltration. The operator is responsible for following the law and each program's rules.

---

## Search tags

`bug bounty automation` · `AI bug bounty` · `bug bounty tools` · `bug bounty platform` · `security research` · `vulnerability research` · `recon` · `reconnaissance` · `penetration testing` · `ethical hacking` · `red team` · `offensive security` · `web security` · `API security` · `scope control` · `authorized testing` · `OpenAI-compatible` · `LLM agents` · `model routing` · `local-first` · `self-hosted` · `Windows` · `Linux` · `HackerOne` · `Bugcrowd` · `SQLite` · `FastAPI` · `Python`
