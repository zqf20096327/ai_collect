<p align="center">
  <img src="website/docs-site/docs/assets/Kultura.png" alt="Kultura" width="260" />
</p>

<p align="center">
  <strong>Your organization's self-hosted AI gateway, coding endpoint, and model UI — deployed with <code>git clone</code> and <code>docker compose up -d</code>.</strong>
</p>

<p align="center">
  <a href="https://github.com/aceintelligence-systems/kultura/actions/workflows/ci.yml"><img src="https://github.com/aceintelligence-systems/kultura/actions/workflows/ci.yml/badge.svg" alt="CI Status" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-blue.svg" alt="Apache 2.0 License" /></a>
  <a href="https://github.com/aceintelligence-systems/kultura/issues"><img src="https://img.shields.io/github/issues/aceintelligence-systems/kultura" alt="Open Issues" /></a>
  <a href="https://github.com/aceintelligence-systems/kultura/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22"><img src="https://img.shields.io/badge/contributions-welcome-brightgreen.svg" alt="Contributions Welcome" /></a>
</p>

<p align="center">
  <img src="docs/assets/demo.gif" alt="Kultura AI Gateway Demo" width="100%" />
</p>

Kultura lets teams run private, OpenAI-compatible AI infrastructure instead of sending every chat and coding prompt to external cloud APIs. It combines a FastAPI inference gateway, a Next.js chat and telemetry UI, live GPU/VRAM orchestration, and pre-built IDE/CLI integration configs behind a single `/v1` endpoint.

> **Status (`v0.1.0`):** Kultura runs today against Ollama, llama.cpp, KoboldCpp, LM Studio, Jan, and an in-process zero-GPU mock engine. Production enterprise features and hardening tasks are open for community contributors — browse the [open issues](https://github.com/aceintelligence-systems/kultura/issues) and help us ship them.

---

## Product Showcase

| Chat & Streaming Reasoning | Multi-Modal Model Hub |
| :---: | :---: |
| <img src="client/public/images/chatarea.png" alt="Kultura Chat Interface" width="100%" /> | <img src="client/public/images/modelhub.png" alt="Kultura Model Hub" width="100%" /> |
| **Observability & Traces** | **Energy & Cost Ledger** |
| <img src="client/public/images/observability.png" alt="Kultura Observability" width="100%" /> | <img src="client/public/images/energy.png" alt="Kultura Energy Ledger" width="100%" /> |

---

## Why Kultura?

Organizations evaluating AI coding and chat tools typically want one controllable stack they can run inside their own VPC or on-prem GPU nodes:

| Product Pillar | What Kultura Delivers Today (`v0.1.0`) | Target Roadmap (Tracked in Issues) |
| :--- | :--- | :--- |
| **One-command org deployment** | `git clone` + `docker compose up -d` boots gateway, Next.js UI, PostgreSQL, `docker-socket-proxy`, and Ollama (plus optional voice, RAG, and MCP profiles). | Nightly green Docker Hub builds (`:nightly`), versioned release tags, fresh-boot Compose smoke test in CI, and AWS GPU deployment presets. |
| **Own your coding endpoint (VS Code & CLIs)** | OpenAI-compatible `POST /v1/chat/completions` & `GET /v1/models` with scoped `kult_...` API keys, monthly USD budgets, and `/api/integrations/coding-agents` manifests for **Cursor IDE, Cline / Continue.dev, Claude Code CLI, OpenAI Codex CLI, and Gemini CLI**. | Automated contract test suite verifying streaming, tool calls, and model switching across OpenAI SDKs and IDE clients. |
| **Local GPU + Cloud/AWS engine harness** | Unified `BaseProvider` + `openai_passthrough.py` supporting Ollama, llama.cpp, KoboldCpp, LM Studio, Jan, and zero-GPU `mock` mode. | First-class **vLLM / SGLang** adapter and AWS GPU (`docker-compose` / cloud) deployment guide. |
| **Model switching & smart routing** | Single-GPU VRAM orchestration (`asyncio.Lock` load/unload + eviction planning), preflight health checks, model capability/thinking controls, and offline curated catalog fallback (17 models). | Policy-driven **smart model routing** (fast small models for simple tasks, larger models for complex coding/reasoning) with fallback chains and audit logging. |
| **Clean UI & enterprise observability** | Next.js chat UI with streaming reasoning/content, RAG document grounding, web search, model hub, live VRAM view, per-key usage/cost ledger, and 10 Hz NVML Joule power telemetry. | Modular backend splits (`chat.py`, `stream_normalizer.py`, `openai_compat.py`), Alembic migrations, non-root all-in-one image, and blocking `mypy` / `eslint` / `pip-audit` CI gates. |

---

## Architecture

```mermaid
flowchart TD
    UI[Next.js Web UI] -->|HttpOnly JWT + CSRF| AUTH[Auth & RBAC Middleware]
    IDE[VS Code / Cursor / Cline / CLIs] -->|Bearer kult_... /v1| OAI[OpenAI-Compat Router]
    AUTH --> PRE[preflight_check_provider]
    OAI --> PRE
    PRE -->|provider offline| ERR[Structured error / SSE error]
    PRE -->|provider online| AUG{RAG or web search requested?}
    AUG -->|yes| RETR[Retrieve context: pgvector / SearxNG / Tavily / Brave]
    AUG -->|no| ADAPT
    RETR --> ADAPT[Provider adapter: chat_completion_stream]
    ADAPT --> NORM[stream_normalizer: reasoning / content / tool_calls SSE]
    NORM --> UI
    NORM --> IDE
    NORM --> DB[(PostgreSQL: sessions, metrics, traces, ledger)]
    JOULE[joule_meter: 10 Hz NVML sampling] -.->|independent loop| DB

    LOADREQ[POST /api/providers/-provider-/load] --> LOCK[orchestrator.load_model - asyncio.Lock]
    LOCK --> VRAM[vram_manager: estimate + plan evictions]
    VRAM --> BOOT[Start/recreate container or host bridge]
    BOOT --> READY[Mark model ready in ModelStateTracker]
```

The chat/coding request path (top) and the model-load path (bottom) are decoupled: `orchestrator.load_model()` serializes concurrent load/unload calls with an `asyncio.Lock` so two requests cannot fight over GPU VRAM during swaps. `joule_meter.py` samples GPU power at 10 Hz on its own background loop and writes idle/active energy accounting to PostgreSQL.

---

## Supported Engines

| Engine | Kind | Vision | Notes |
| :--- | :--- | :---: | :--- |
| Ollama | Docker-managed | No (adapter default) | Native `/api/chat`; starts by default with `docker compose up -d` |
| llama.cpp | Docker-managed | Yes | GPU `on-demand` / `all` profile; recreated per model swap |
| KoboldCpp | Docker-managed | Yes | GPU `on-demand` / `all` profile; recreated per model swap |
| LM Studio | External host bridge | Yes | Reached via `LMSTUDIO_BASE_URL` or Host Bridge |
| Jan | External host bridge | Yes | Same as LM Studio |
| Mock (`ENABLE_MOCK_PROVIDER=true`) | In-process, simulated | Yes | Zero GPU, Docker, or network required for contributors and tests |

### Optional Sidecars

| Sidecar | Compose profile | Purpose |
| :--- | :--- | :--- |
| Whisper (`faster-whisper`) | `voice` | OpenAI-compatible speech-to-text |
| Kokoro | `voice` | OpenAI-compatible text-to-speech |
| Embeddings (`bge-small-en-v1.5`) | `rag` | `/v1/embeddings` for document retrieval |
| Docling | `rag` | PDF/DOCX/XLSX/HTML to Markdown parsing |
| MCP tool gateway | `mcp` | Model Context Protocol JSON-RPC 2.0 tool server |

Start everything, including optional sidecars:

```bash
docker compose --profile all up -d
```

---

## Quickstart: Docker Compose

PostgreSQL is required (no SQLite or in-memory fallback). A GPU is optional when using LM Studio, Jan, or the mock contributor-mode engine.

```bash
git clone https://github.com/aceintelligence-systems/kultura.git
cd kultura
cp .env.example .env
docker compose up -d
```

Open `http://localhost:3000`. If `ADMIN_PASS` was left empty, a random password is generated and printed once in the gateway startup logs:

```bash
docker compose logs gateway | grep "Generated random Admin password" -A 2
```

Set or reset passwords (or create additional admins) via the CLI:

```bash
docker compose exec gateway python scripts/admin_cli.py set-password \
  --email admin@example.com --password "YourNewSecurePassword123!"
```

Verify the stack is healthy:

```bash
curl -f http://localhost:8000/healthz
curl -f http://localhost:8000/readyz
```

---

## Connect VS Code, IDEs & Coding CLIs

1. Sign in to the web UI (`http://localhost:3000`) and generate a scoped `kult_...` API key.
2. Fetch ready-to-paste client configs from `GET /api/integrations/coding-agents` (templates cover **Cursor IDE**, **Cline / Continue.dev**, **Claude Code CLI**, **OpenAI Codex CLI**, and **Gemini CLI**).
3. Test the OpenAI-compatible endpoint directly:

```bash
curl -N http://localhost:8000/v1/chat/completions \
  -H "Authorization: Bearer kult_..." \
  -H "Content-Type: application/json" \
  -d '{
        "model": "qwen3.5:4b",
        "messages": [{"role": "user", "content": "Say hello in one sentence."}],
        "stream": true
      }'
```

Interactive OpenAPI docs are available at `http://localhost:8000/docs` (Swagger) and `http://localhost:8000/redoc`.

Key endpoints:
- `GET /healthz`, `GET /readyz` — liveness and readiness probes.
- `GET /api/providers`, `GET /api/providers/vram`, `GET /api/providers/{provider}/models` — engine status, live VRAM, and model discovery.
- `POST /api/providers/{provider}/load`, `POST /api/providers/unload` — serialized model swap (SSE) and eviction.
- `POST /api/chat/completions` — web UI streaming chat with optional RAG, web search, and vision.
- `POST /v1/chat/completions`, `GET /v1/models` — OpenAI-compatible API for coding agents and SDKs.
- `GET /api/integrations/coding-agents` — generated IDE/CLI setup manifests.
- `GET/POST/PATCH/DELETE /api/sessions` — chat history management.
- `GET /api/observability/overview` — latency, throughput, token, energy, and cost telemetry.

---

## Quickstart: Local Development

```bash
docker compose up -d db
cp .env.example .env   # point DATABASE_URL at 127.0.0.1:5434 (see POSTGRES_HOST_PORT)

cd server
pip install -r requirements.txt
uvicorn main:app --reload --port 8000

cd ../client
npm install
npm run dev
```

### Zero-GPU Contributor Mode

Set `ENABLE_MOCK_PROVIDER=true` in `.env` and restart the gateway. A `mock` provider appears alongside the real engines — it answers health checks immediately, simulates model load/unload with `orchestrator.load_model()` locking and VRAM accounting, and streams reasoning + content tokens through the real `stream_normalizer.py` path.

Optional additive demo telemetry:

```bash
cd server
python scripts/seed_demo_telemetry.py --confirm
```

See [docs/adding-an-engine-adapter.md](docs/adding-an-engine-adapter.md) to add a new engine adapter.

---

## Baseline Security

- Production mode (`ENVIRONMENT=production`) refuses to start with a weak/default admin password (`server/database.py`) or missing/insecure `JWT_SECRET_KEY` (`server/config.py`).
- Docker access goes through `docker-socket-proxy` (no raw `/var/run/docker.sock` mount in `gateway`); see [docs/security_docker_socket.md](docs/security_docker_socket.md).
- PostgreSQL binds to `127.0.0.1` by default (`POSTGRES_BIND_HOST`).
- `server/Dockerfile` and `client/Dockerfile` run as non-root users. The root all-in-one `Dockerfile` is still awaiting migration off root (contributions welcome in the issue tracker).
- CORS defaults to the local frontend origin; override `CORS_ORIGINS` for org deployments.
- HttpOnly JWT cookie sessions with double-submit CSRF protection for the UI, and Bearer `kult_...` API keys with monthly budget limits for `/v1`.

Report security vulnerabilities privately via GitHub Private Vulnerability Reporting — see [SECURITY.md](SECURITY.md).

---

## Repository Structure

```text
.
├── .github/workflows/ci.yml   # Backend lint/mypy/pytest/SBOM/audit & frontend tsc/build
├── caddy/                     # Reverse proxy config (docker-compose.proxy.yml)
├── client/                    # Next.js web UI, chat, model hub, observability, IDE setup
├── docker-services/           # Optional sidecars: whisper, kokoro, embeddings, docling, mcp
├── docs/                      # Architecture, engine adapter guide, security notes
├── server/
│   ├── core/                  # Central provider/port registry & shared config
│   ├── data/                  # Offline curated model catalog (curated_models.json)
│   ├── routers/               # FastAPI routes (chat, openai_compat, integrations, hub, ...)
│   ├── services/              # Orchestrator, VRAM manager, Joule meter, RAG, providers/
│   ├── scripts/               # admin_cli, demo seeding, Docker Hub publish & metadata sync
│   └── tests/                 # Backend unit, contract, and QA tests
├── docker-compose.yml         # Full local/org deployment stack
└── stack-check.sh             # Local stack verification helper
```

---

## Contributing & Help Us Improve

Kultura is built in the open. If you want to help make self-hosted AI production-ready for real organizations, pick up a task from the issue tracker, test it, and send a PR:

- **[Browse all open issues](https://github.com/aceintelligence-systems/kultura/issues)** — every task is scoped separately with clear acceptance criteria and validation steps.
- **[Good first issues](https://github.com/aceintelligence-systems/kultura/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)** — great starting points for new contributors.
- **[Help wanted](https://github.com/aceintelligence-systems/kultura/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22)** — core engineering work across CI/CD, nightly Docker builds, routing, AWS deployment, vLLM/SGLang adapters, observability, and security.
- **[Urgent issues](https://github.com/aceintelligence-systems/kultura/issues?q=is%3Aissue+is%3Aopen+label%3Aurgent)** — highest-priority bugs blocking day-to-day usage.

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

---

## Known Limitations

- **No schema migration tool yet:** `server/database.py` uses `Base.metadata.create_all()` plus hand-written `ALTER TABLE ... ADD COLUMN IF NOT EXISTS` statements.
- **PostgreSQL is mandatory:** there is no SQLite or in-memory fallback.
- **No published benchmark numbers:** latency, tokens/sec, and VRAM depend on your GPU, model, and quantization. None are claimed here until reproducible benchmark scripts exist.
- **Large backend modules awaiting modularization:** `server/routers/chat.py`, `server/services/stream_normalizer.py`, and `server/routers/openai_compat.py` are scheduled to be split into smaller, testable modules.
- **CI checks partly advisory:** `mypy`, `eslint`, and `pip-audit` currently run non-blocking while the existing backlog is cleaned up.

---

## Troubleshooting

- **Gateway exits immediately on `docker compose up`:** usually Postgres isn't healthy yet. Check `docker compose logs db` and `docker compose logs gateway`.
- **Provider shows "Offline":** start Docker-managed engines from the UI provider menu; verify `LMSTUDIO_BASE_URL` / `JAN_BASE_URL` for host bridges.
- **Login works but no providers appear:** check `GET /api/providers/health`; ensure `docker-socket-proxy` is running.
- **No response with no obvious error:** enable `ENABLE_MOCK_PROVIDER=true` to verify the gateway/UI pipeline independently of local GPU engines.

---

## License & Maintainers

Apache License 2.0 — see [LICENSE](LICENSE) and [NOTICE](NOTICE). Copyright 2026 Ace Intelligence Systems.

See [MAINTAINERS.md](MAINTAINERS.md) for maintainers and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for community guidelines.
