![DocSpeaker](system/sat-db-web/src/assets/docspeaker-logo-light.svg)

# RAG Study — Developer Onboarding

Public repository: https://github.com/stxnext/docspeaker

## Legacy naming

The name users see in the browser is **DocSpeaker**. The identifiers below are the same product under older names. They stay in the repository, the Python package, the CLI, pipelines, and service layout.

| Legacy name | Where it still appears | Same as |
| --- | --- | --- |
| `rag-study` | repository directory, Python distribution name, Phoenix project, infrastructure tags | DocSpeaker |
| `rag_study` | Python package `src/rag_study` | DocSpeaker |
| `rag-index` | CLI entry point `uv run rag-index` | DocSpeaker indexing CLI |
| `rag_*` (`rag_simple`, `rag_hyde`, and the other strategy ids) | strategy registry, stored pipeline config, API ids | DocSpeaker retrieval strategies. `GET /v1/strategies` returns `name: DocSpeaker` and keeps `id` as `rag_simple`. |

`Table RAG` and `Multimodal RAG` in the UI name those retrieval features. They are not the product name.

A modular **Elastic RAG Architecture**: every pipeline stage (Parsing, Chunking, Retrieval,
Generation) is a hot-swappable strategy plugin assembled via configuration. Built on LlamaIndex
with local LLMs (Ollama / DeepSeek R1, Bielik) and cloud providers. All LLM and embedding traffic
is routed through LiteLLM, with direct SDK mode as the default and LiteLLM Proxy as an optional
control-plane layer. Production deployment runs as a Docker Compose stack of microservices.

---

## Project policy docs

- License: [LICENSE](LICENSE)
- Contributing guide: [CONTRIBUTING.md](CONTRIBUTING.md)
- Security policy: [SECURITY.md](SECURITY.md)
- Code of Conduct: [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
- Support: [SUPPORT.md](SUPPORT.md)
- Release process: [RELEASING.md](RELEASING.md)

---

## Prerequisites

| Tool             | Version | Install                                                      |
| ---------------- | ------- | ------------------------------------------------------------ |
| Python           | 3.12    | [python.org](https://www.python.org/)                        |
| UV               | latest  | `curl -LsSf https://astral.sh/uv/install.sh \| sh`           |
| Docker + Compose | latest  | [docker.com](https://www.docker.com/products/docker-desktop) |
| Git              | any     | system package manager                                       |

---

## First-Time Setup

```bash
# 1. Clone the repository and enter it
git clone https://github.com/stxnext/docspeaker.git
cd docspeaker

# 2. Install all dependencies (library + dev tools)
uv sync --all-extras

# 3. Install pre-commit hooks (format + lint + type-check on commit, tests on push)
uv run poe pre-commit-install

# 4. Create the environment file and fill in the required variables (see below)
cp system/.env.example system/.env

# 5. Start the full system stack and verify it
uv run poe system-start
uv run poe system-status

# 6. First-time model warmup (once)
cd system && docker compose --profile init up ollama-init hf-init
```

### Required environment variables

Every variable is documented in [`system/.env.example`](system/.env.example). Docker Compose
refuses to start until these are set:

| Variable                                                           | Purpose                                                                      |
| ------------------------------------------------------------------ | ---------------------------------------------------------------------------- |
| `JWT_SECRET_KEY`                                                   | JWT signing secret — any long random string, **change in production**        |
| `API_KEY_ENCRYPTION_KEY`                                           | Fernet key for stored API keys (`cryptography.fernet.Fernet.generate_key()`) |
| `LITELLM_MASTER_KEY`                                               | LiteLLM proxy key — required even when the proxy profile is off              |
| `REDIS_PASSWORD`                                                   | Redis password for the worker task queue                                     |
| `METADATA_POSTGRES_PASSWORD`                                       | Metadata Postgres password                                                   |
| `PGVECTOR_USER`, `PGVECTOR_PASSWORD`, `PGVECTOR_DB`                | PGVector credentials                                                         |
| `CHAT_POSTGRES_USER`, `CHAT_POSTGRES_PASSWORD`, `CHAT_POSTGRES_DB` | Chat + Phoenix database credentials                                          |
| `ADMIN_USERNAME`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`                  | Bootstrap admin account                                                      |

The rest are optional: LiteLLM Proxy routing (`LITELLM_PROXY_URL`), S3 blob storage (production
overlay only), NeMo guardrails, PGVector hybrid search, GPU builds, and E2E test URLs. Note that
`.env.example` turns on Phoenix eval and anonymous Grafana access for local development; when
those variables are unset, Compose falls back to eval disabled.

Model providers are configured in [`system/config/llm_providers.yml`](system/config/llm_providers.yml).
Each entry keeps the `requested_provider` name in config and payloads, while `runtime_provider` is
what LiteLLM actually receives.

The default Compose stack uses SQLite for the auth registry, which is unsafe for multiple
concurrent writers; production-like stacks should use PostgreSQL — see
[the cutover runbook](docs/runbooks/auth-sqlite-to-postgres-cutover.md).

---

## System Stack

| Service             | Local URL               | Purpose                                                      |
| ------------------- | ----------------------- | ------------------------------------------------------------ |
| **sat-db-api**      | `http://localhost:8030` | FastAPI — document ingestion and query                       |
| **sat-db-web**      | `http://localhost:3000` | React/Vite frontend                                          |
| **sat-chat-api**    | `http://localhost:8000` | Chat API                                                     |
| **sat-db-worker**   | internal only           | Celery worker for long-running indexing tasks                |
| **Ollama**          | internal only           | Local LLM server (DeepSeek R1, Bielik)                       |
| **PGVector**        | `localhost:5434`        | Vector and metadata storage                                  |
| **Redis**           | internal only           | Message broker for worker task queue                         |
| **Blob storage**    | internal only           | Figure bytes on a shared volume (S3 in production overlay)   |
| **Arize Phoenix**   | `http://localhost:6006` | Observability / LLM tracing                                  |
| **Grafana**         | `http://localhost:3001` | Dashboards                                                   |
| **Prometheus**      | `http://localhost:9090` | Metrics and probe collection                                 |
| **Loki / Promtail** | internal only           | Log aggregation and shipping                                 |
| **NeMo Guardrails** | `http://localhost:8090` | Content guardrails — opt-in: `docker compose --profile guardrails up` |

---

## Day-to-Day Commands

All tasks are defined in [`pyproject.toml`](pyproject.toml) under `[tool.poe.tasks]`:

```bash
uv run poe <task-name>
uv run poe ci-no-tests     # format + lint + types
uv run poe ci-checks       # full gate: all checks + all tests
```

---

## Project Layout

```text
rag-study/
├── src/rag_study/           # Core library (the RAG engine)
│   ├── core/                # EngineContext, config models, observability
│   │   ├── config/          # Pydantic config models, provider catalog, LiteLLM compat
│   │   ├── engine/          # EngineContext, registry factory, router, strategies, unified query, citation
│   │   ├── llm/             # LLM domain files (config, errors, events, model strings) + re-export shims
│   │   ├── models/          # Shared metadata and utility models
│   │   ├── observability/   # Generic OpenTelemetry utilities (spans, otel_compat)
│   │   ├── ports/           # 33 hexagonal boundary contracts (storage, llm, retrieval, verification, …)
│   │   └── prompt/          # Prompt definitions, registry, executor, loader, types
│   ├── indexing/            # Ingestion pipeline: parsers, enhancers, storage port definitions + re-export shims
│   ├── retrieval/           # Retrieval strategies: HyDE, BM25 fusion, multi-query, RAPTOR
│   ├── generation/          # Response synthesis, chat interface
│   ├── evaluation/          # Evaluation framework, metrics (RAGAS, ROUGE, BERTScore)
│   ├── output/              # Reporter, formatters (no print() — use Reporter)
│   ├── config_utils/        # Configuration loading and validation helpers
│   ├── locales/             # i18n / translation files
│   └── utils/               # Shared utility functions
├── system/                  # Production deployment
│   ├── sat-db-api/          # FastAPI ingestion/query service
│   ├── sat-chat-api/        # Chat API service
│   ├── sat-db-web/          # React/Vite frontend
│   ├── adapters/            # Driven adapters (hexagonal boundary implementations)
│   │   ├── llm/             # LiteLLM adapter, embedding adapter, error mapping, callbacks
│   │   └── storage/         # LocalFileSystem, PGVector adapters and factories
│   ├── shared/              # Shared system utilities
│   │   ├── auth/            # Auth registry, JWT service, types, factory, health, migration
│   │   │   └── protocols/   # ISP-decomposed auth sub-protocols (7 focused interfaces)
│   │   ├── storage_profiles.py
│   │   └── operations.py
│   ├── e2e-tests/           # Playwright end-to-end tests
│   ├── phoenix_integration/ # Arize Phoenix tracing, annotations, and eval runners (opt-in)
│   ├── litellm/             # LiteLLM proxy configuration
│   ├── monitoring/          # Prometheus, Loki, Promtail configuration
│   ├── grafana/             # Grafana dashboards and provisioning
│   ├── config/              # Provider catalog and runtime configuration
│   ├── scripts/             # Deployment and maintenance scripts
│   ├── docker-compose.yml   # Full stack orchestration
│   ├── docker-compose.dev.yml
│   ├── docker-compose.production.yml
│   └── docker-compose.proxy.yml
├── tests/
│   ├── unit/                # Fast isolated tests (mirror src/ structure)
│   ├── integration/         # Multi-component tests (thread safety, settings isolation)
│   ├── system/              # API-level system tests
│   ├── fixtures/            # Shared test fixtures and sample data
│   └── manual_verification/ # Manual QA scripts and checklists
├── docs/                    # Core project documentation
│   ├── architecture.md
│   ├── architecture-src.md
│   ├── architecture-system.md
│   ├── architecture-decision-record.md
│   ├── dependency-versioning.md
│   ├── mcp-servers.md
│   ├── planned-tasks.md
│   ├── user-flows.md
│   ├── ci/                  # Release automation, pipeline reference, GitHub migration
│   ├── deployment/          # OSS and internal deployment guides
│   ├── runbooks/            # Operational runbooks
│   └── specs/
├── infrastructure/          # Terraform infrastructure (main cloud)
├── infrastructure_aws/      # Terraform infrastructure (AWS)
├── scripts/                 # Project-level utility scripts
├── config/
│   └── eval_config.yml      # Evaluation metrics configuration
└── pyproject.toml           # All project config: deps, poe tasks, ruff, pyright, pytest
```

---

## Architecture

The library is built around the **Registry Pattern**: every strategy (parser, retriever, enhancer)
is a plugin registered by name and assembled via configuration. The central `EngineContext` manages
all engine dependencies and is injected — never imported as a global singleton. LlamaIndex's global
`Settings` object is intentionally banned project-wide (only `src/rag_study/settings.py` may
import it).

Start with [docs/architecture.md](docs/architecture.md), then
[architecture-src.md](docs/architecture-src.md) and
[architecture-system.md](docs/architecture-system.md). Decisions are recorded in
[docs/architecture-decision-record.md](docs/architecture-decision-record.md), user journeys in
[docs/user-flows.md](docs/user-flows.md).

---

## Further Reading

- Contribution workflow, branch naming, and which docs to update: [CONTRIBUTING.md](CONTRIBUTING.md)
- AI tooling: [MCP servers](docs/mcp-servers.md)
- CI and deployment: [docs/ci/](docs/ci/), [docs/deployment/](docs/deployment/)
- Runbooks: [docs/runbooks/](docs/runbooks/)
- External: [LlamaIndex](https://docs.llamaindex.ai/) · [Pydantic](https://docs.pydantic.dev/) ·
  [Ollama](https://ollama.com/) · [Arize Phoenix](https://phoenix.arize.com/) ·
  [PoeThePoet](https://poethepoet.natn.io/)
