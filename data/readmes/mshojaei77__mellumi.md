<div align="center">
  <h1>Mellumi</h1>
  <p><strong>A little companion for getting things done.</strong></p>
  <p>Open-source personal AI · Your models · Your tools · Your workspace</p>
  <p>
    <a href="https://github.com/mshojaei77/mellumi/stargazers"><img src="https://img.shields.io/github/stars/mshojaei77/mellumi?style=flat-square" alt="GitHub stars" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-15803d?style=flat-square" alt="MIT license" /></a>
    <a href="https://github.com/mshojaei77/mellumi/actions/workflows/ci.yml"><img src="https://github.com/mshojaei77/mellumi/actions/workflows/ci.yml/badge.svg" alt="CI workflow status" /></a>
    <img src="https://img.shields.io/badge/status-in%20development-orange?style=flat-square" alt="In development" />
  </p>
  <p><a href="#quick-start">Quick start</a> · <a href="#desktop-development">Desktop</a> · <a href="ROADMAP.md">Roadmap</a> · <a href="CONTRIBUTING.md">Contribute</a> · <a href="#partners-and-sponsors">Partner with us</a></p>
</div>

Mellumi is a local-first personal AI companion built to help people turn questions and goals into useful work they can inspect, review and keep. It brings configurable language models, MCP tools, research, personal context and scheduled work into one open workspace.

The project pairs a Windows-first desktop interface with the existing **ReActMCP** Python agent engine. Run compatible models locally or connect a hosted provider of your choice. Keep control of tools, permissions and spending rather than giving an assistant unrestricted access to your computer.

> **Development preview:** The Python engine, personal services and initial native chat workspace are in this repository. A complete consumer desktop workflow is not yet verified. No downloadable public installer is published as of this documentation revision. The application and its package identifiers still contain historical ReActor names; a tested migration is planned.

## Why Mellumi?

- **Your choice of model.** Configure local or hosted OpenAI-compatible inference, including Ollama, vLLM and OpenRouter.
- **Useful actions, not just chat.** Discover and call MCP tools with deterministic policy checks, approval gates, bounded execution and redacted traces.
- **Context that stays with you.** Local conversation storage, searchable personal memory and persistent task services.
- **An approachable workspace.** A native desktop experience that exposes real activity and errors rather than simulated progress.
- **Transparent trade-offs.** Local-first does not mean every operation stays offline: selected hosted models and connected tools can receive data. Actual cost, latency and capability depend on configuration.

## What works today

| Capability | State | Scope |
| --- | --- | --- |
| Agent execution and MCP | Implemented | Python/CLI runtime; stdio and Streamable HTTP, schema validation, tool profiles and bounded calls |
| Model configuration | Implemented | OpenAI-compatible model adapters and local model endpoints; live compatibility varies |
| Research | Implemented adapters | Exa search and Firecrawl tools require authorized credentials; independent live evaluations remain necessary |
| Personal context | Python services | SQLite conversations, FTS5 memory retrieval, export and deletion |
| Scheduled work | Python services | Durable task states, leases, cancellation and safe recovery; engine must run for tasks to execute |
| Integrations | Python registry | Catalog and connection records; not every listed service has a working connector |
| Desktop chat | Initial implementation | Native host, sidecar protocol, history, completed turns, activity and cancellation; real native acceptance remains open |
| Windows distribution | Build pipeline | NSIS and portable ZIP scripts; historical local backend/package smoke evidence, not a verified public release |
| Streaming, setup UI, full task and memory workspaces | Planned / partial | Current desktop source exposes completed turns and readiness; provider setup is not available in the initial chat UI |
| Voice, computer use, companion character | Future direction | Not shipped on this branch |

See the [implementation ledger](docs/engineering/IMPLEMENTATION_LEDGER.md) for historical test evidence and remaining gates. No fresh runtime tests or new release claims are made by this documentation update.

## Quick start

Install Python 3.11+ and [uv](https://docs.astral.sh/uv/). Start with the CLI while the desktop product matures.

```bash
git clone https://github.com/mshojaei77/mellumi.git
cd mellumi
uv sync --locked --extra agent
```

Create a local configuration file named `mellumi.local.yaml`:

```yaml
version: 2
models:
  default:
    provider: openai
    model: gpt-4o-mini
    api_key_env: OPENAI_API_KEY
default_model: default
execution:
  max_usd: 0.25
```

Set `OPENAI_API_KEY` in your local environment or ignored `.env`. Use a model available to your account. The example uses a hosted service and may incur costs. Unpriced usage cannot be guaranteed to fit a monetary ceiling.

For local inference, replace the model definition with an installed, tool-capable Ollama model:

```yaml
  default:
    provider: ollama
    model: qwen2.5:7b
```

Start Ollama yourself. The example does not configure a cloud fallback.

```bash
uv run --extra agent reactor doctor --config mellumi.local.yaml
uv run --extra agent reactor run "Help me plan a focused workday" --config mellumi.local.yaml
```

The existing `reactor` and `reactmcp` commands are intentionally preserved. Follow the [configuration guide](docs/configuration.md) before enabling tools. Do not commit credentials or personal configuration containing secrets. These commands are derived from the current source and previous setup documentation, not a freshly executed installation.

### Research with MCP

The bundled `reactmcp.yaml` includes Exa and Firecrawl server definitions. Review the file, model configuration and permissions first; set the authorized provider key plus `EXA_API_KEY` and `FIRECRAWL_API_KEY` locally.

```bash
uv sync --locked --extra agent --extra exa --extra firecrawl
uv run --extra agent --extra exa --extra firecrawl reactor tools --config reactmcp.yaml --profile research
uv run --extra agent --extra exa --extra firecrawl reactor run "Research the Model Context Protocol and cite primary sources" --config reactmcp.yaml --profile research --interactive
```

Live tools may incur charges and transmit inputs to external services. Use public test inputs and verify source claims yourself.

## Desktop development

Mellumi's native application uses Tauri 2, Rust, SolidJS and TypeScript with a supervised Python sidecar. Windows x64 is the initial target.

See the [desktop development guide](desktop/README.md) for toolchain, development launch, packaging and limitations. The [Releases page](https://github.com/mshojaei77/mellumi/releases) is the intended public distribution channel once release gates pass.

## Architecture

```mermaid
flowchart TD
  UI["SolidJS desktop workspace"] --> Host["Tauri / Rust host"]
  Host --> RPC["Private JSON-RPC sidecar"]
  RPC --> Personal["Chat, memory and task services"]
  Personal --> Store[("Local SQLite")]
  CLI["CLI / Python API"] --> Engine["ReActMCP runtime"]
  Personal --> Engine
  Engine --> Policy["Permissions, approvals, budget"]
  Policy --> Model["Configured local or hosted models"]
  Policy --> Tools["MCP tool servers"]
  Engine --> Trace["Redacted execution traces"]
```

| Path | Responsibility |
| --- | --- |
| `desktop/` | Native UI, host and packaging configuration |
| `src/reactmcp/desktop/` | Sidecar protocol, dispatcher and backend workspace |
| `src/reactmcp/personal/` | Conversations, memory, tasks and integration registry |
| `src/reactmcp/agents/`, `core/`, `mcp/` | Shared agent execution, permissions, budgets and tool connections |
| `src/reactmcp/providers/`, `decisions/`, `observability/` | Model adapters, restrictive/advisory decisions and tracing |
| `servers/` | Standalone MCP tool servers |
| `scripts/`, `tests/` | Build, smoke checks and regression tests |

[Architecture](docs/architecture.md) · [Chat sessions](docs/assistant-sessions.md) · [Memory](docs/personal-storage.md) · [Tasks](docs/tasks.md) · [Integrations](docs/integrations.md) · [MCP configuration](docs/mcp_servers.md)

## Roadmap

The next release goal is a complete Windows workflow: configure a model, chat, research, inspect tool activity, approve and save a document, schedule a follow-up, and recover the same state after restart.

Read [ROADMAP.md](ROADMAP.md) for public milestones, [PLAN.md](docs/engineering/PLAN.md) for the detailed M1–M12 contracts, and the [implementation ledger](docs/engineering/IMPLEMENTATION_LEDGER.md) for evidence. The [historical design references](docs/design-reference.md) are concepts, not screenshots of shipped features.

## Contributing

Contributions to desktop UX, model compatibility, MCP integrations, memory, scheduling, security, accessibility and reproducible evaluation are welcome.

```bash
uv sync --locked --all-extras
uv run ruff format --check .
uv run ruff check .
uv run mypy
uv run pytest -m "not network"
```

Start with [CONTRIBUTING.md](CONTRIBUTING.md), [development guide](docs/development.md), and [open issues](https://github.com/mshojaei77/mellumi/issues). Read [AGENTS.md](AGENTS.md) when using an engineering agent.

## Partners and sponsors

Mellumi welcomes API-credit sponsors, compute providers, open-source grants, technology partners and early-stage investment conversations. Support would fund bounded real-provider tests, model compatibility, source-grounded research evaluations, desktop acceptance and release security.

Useful collaborations include inference, embeddings, search, extraction, MCP infrastructure, GPU access and developer tooling. Evaluation remains independent: sponsorship does not buy favorable results or exclusive placement. No provider is represented as an existing sponsor or partner without evidence.

[Discuss API credits or a technical partnership](https://github.com/mshojaei77/mellumi/issues/new?title=API%20credits%20or%20technology%20partnership) · [Request a private investment conversation](https://github.com/mshojaei77/mellumi/issues/new?title=Request%20for%20a%20private%20conversation)

## Security and license

Read [SECURITY.md](SECURITY.md) and [security and cost controls](docs/security.md). Local storage is not encrypted by the application; protect your device and exports. MCP servers are not automatically sandboxed. Model suggestions and tool output do not grant authority.

Mellumi is distributed under the [MIT License](LICENSE). Existing copyright and third-party notices remain applicable. Source documents and external services retain their own terms.

Mellumi is the product name; ReActMCP remains the existing engine/package identity. Historical ReActor technical identifiers are retained for compatibility until migration is verified.
