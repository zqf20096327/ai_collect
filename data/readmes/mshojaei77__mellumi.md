<div align="center">
  <h1>Mellumi</h1>
  <p><strong>A little help. A lot of possibilities.</strong></p>
  <p>An open-source personal AI companion.</p>
  <p>
    <a href="https://github.com/mshojaei77/mellumi/stargazers"><img src="https://img.shields.io/github/stars/mshojaei77/mellumi?style=flat-square&amp;color=2563eb" alt="GitHub stars" /></a>
    <a href="https://github.com/mshojaei77/mellumi/forks"><img src="https://img.shields.io/github/forks/mshojaei77/mellumi?style=flat-square&amp;color=2563eb" alt="GitHub forks" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-15803d?style=flat-square" alt="MIT license" /></a>
    <img src="https://img.shields.io/badge/Python-3.11%2B-475569?style=flat-square" alt="Python 3.11 and newer" />
  </p>
  <p>
    <a href="#quick-start"><strong>Quick start</strong></a> ·
    <a href="#what-is-in-the-repository"><strong>What’s here</strong></a> ·
    <a href="#project-status"><strong>Status</strong></a> ·
    <a href="CONTRIBUTING.md"><strong>Contribute</strong></a> ·
    <a href="#for-investors"><strong>Investors</strong></a> ·
    <a href="#api-credit-sponsors--technology-partners"><strong>Partners</strong></a> ·
    <a href="ROADMAP.md"><strong>Roadmap</strong></a> ·
    <a href="SECURITY.md"><strong>Security</strong></a>
  </p>
</div>

Mellumi brings a configurable AI model and MCP tools into a personal workspace. The Python engine is packaged as `reactmcp`; the desktop client is built with Tauri 2 and SolidJS. Conversation and task state use a local SQLite database. When you choose a hosted model or remote tool, the inputs needed for that request go to that service.

## Project status

Mellumi is in active development. The repository contains a Python CLI and a Windows-first desktop app, but there is no supported public installer or stable release yet. Full desktop, upgrade, and real-provider acceptance is still in progress.

The Windows desktop source includes Chat, Feed, Ideas, Goals, Library and Settings. The latest local package and native checks are described in the [implementation ledger](docs/engineering/IMPLEMENTATION_LEDGER.md); they do not establish a public release or complete end-to-end acceptance.

## Early interface concepts

These mockups show an earlier direction for the desktop workspace. They are design studies, not screenshots of a released installer.

<img width="1280" height="720" alt="high-fidelity-desktop-ui-mockup-1" src="https://github.com/user-attachments/assets/ecc07a06-7ab5-490e-8775-69654b59727a" />
<img width="1280" height="720" alt="high-fidelity-desktop-ui-mockup-2" src="https://github.com/user-attachments/assets/05f5271c-5054-4138-8200-7a1fb31b323c" />
<img width="1280" height="720" alt="high-fidelity-desktop-ui-mockup-3" src="https://github.com/user-attachments/assets/fb5bac9b-26bf-4845-aac0-cc50a097cc3a" />
<img width="1280" height="720" alt="high-fidelity-desktop-ui-mockup-4" src="https://github.com/user-attachments/assets/fb53e1fa-d0d7-4116-aba0-ab86bed2e733" />
<img width="1280" height="720" alt="high-fidelity-desktop-ui-mockup-5" src="https://github.com/user-attachments/assets/4f7759d9-36c0-4275-960f-805599f82cc2" />
<img width="1280" height="720" alt="high-fidelity-desktop-ui-mockup-6" src="https://github.com/user-attachments/assets/56f45c5d-a7d9-47cf-9bd8-c72a73419d1d" />

## Why Mellumi?

Mellumi aims to help people turn requests into work they can review. It combines configurable inference, MCP tools and local personal context with explicit permissions and cost visibility. Hosted models and remote tools receive the inputs needed for a request when you choose to use them.

Local storage and optional local inference can reduce dependence on hosted services. Actual speed, reliability and cost depend on the model, tools and workload.

Offline tests cover engine, storage, IPC, and frontend behavior. They do not prove every workflow in the installed app. Check the [implementation ledger](docs/engineering/IMPLEMENTATION_LEDGER.md) for current evidence and open work.

## What is in the repository

- **Python engine and CLI:** run a goal with configured models and MCP tools.
- **Personal services:** local conversations, memory, scheduled tasks, goals, and Markdown notes.
- **Desktop source:** Chat, Feed, Ideas, Goals, Library, Settings, provider setup, and MCP connection controls.
- **Safety controls:** local tool policies, explicit approval for sensitive actions, bounded budgets, and redacted diagnostics.

Some desktop workflows and integrations still need native or live-service verification. See the [security notes](docs/security.md) before connecting tools or hosted providers.

| Capability | Current status |
| --- | --- |
| ReAct execution | CLI available with configured models and MCP tools. |
| Local and hosted models | OpenAI-compatible endpoints, OpenRouter, Ollama and vLLM profiles are supported; tool calling depends on the selected model. |
| Web research | Exa and Firecrawl integrations are available. Full research scenarios through the desktop remain unverified. |
| Personal memory and chat | Local Python services and desktop controls are present; full restart and live-provider scenarios remain unverified. |
| Persistent tasks | The Python task engine and desktop controls are present; scheduled restart and notification acceptance remain open. |
| Permissions and cost controls | Tool policies, approvals and reported-usage tracking are available. Unknown or unpriced usage stays unknown. |
| Integration catalog | Python services and desktop connection controls are present; some connectors still need setup or OAuth registration. |
| Windows desktop | Development build only. No public installer or stable release is available. |

## How it fits together

The CLI and desktop share the Python engine. Personal services keep conversations, tasks and artifacts in a local SQLite store. Policies govern tool access, while models and connected MCP servers can receive request data when you use them.

```mermaid
flowchart TD
    Desktop["Mellumi desktop · development"]
    CLI["Mellumi / reactor / reactmcp CLI"]
    Personal["Personal services<br/>chat, memory, tasks"]
    Store[("Local SQLite")]
    Engine["ReActMCP engine"]
    Controls["Permissions, approvals<br/>and cost tracking"]
    Models["Local or hosted models"]
    MCP["MCP tools"]
    Desktop --> Engine
    Desktop --> Personal
    CLI --> Engine
    CLI --> Personal
    Personal --> Store
    Personal --> Engine
    Engine --> Controls
    Controls --> Models
    Controls --> MCP
```

## Quick start

You need Python 3.11 or newer and [uv](https://docs.astral.sh/uv/). Mellumi’s Python package is currently installed from this repository rather than PyPI.

```bash
git clone https://github.com/mshojaei77/mellumi.git
cd mellumi
uv sync --extra agent
uv run mellumi --help
```

Create a local configuration file, for example `mellumi.local.yaml`, and set the credential environment variable it names. Local `*.local.yaml` files are ignored by Git.

```yaml
version: 2
models:
  default:
    provider: openai
    model: your-model-id
    api_key_env: OPENAI_API_KEY
default_model: default
execution:
  max_usd: 0.25
```

Run a configured goal:

```bash
uv run mellumi doctor --config mellumi.local.yaml
uv run mellumi run "Help me plan a focused workday" --config mellumi.local.yaml
```

The selected provider may charge for use. A local Ollama model can keep inference on your device; Mellumi does not download a model or silently switch to a hosted provider.

### Try web research

The repository's `reactmcp.yaml` configures Exa and Firecrawl. Set `OPENAI_API_KEY`, `EXA_API_KEY` and `FIRECRAWL_API_KEY` in your environment or local `.env`, then run:

```bash
uv sync --extra agent --extra exa --extra firecrawl
uv run mellumi tools --config reactmcp.yaml --profile research
uv run mellumi run "Find recent MCP developments and summarize the sources" --config reactmcp.yaml --profile research --interactive
```

These services make external requests and may charge for use. Review the configured budget and tool permissions before running a task.

### Compatibility

The Python import package remains `reactmcp`. The `reactor` and `reactmcp` commands, existing configuration names, `REACTOR_*` environment variables, desktop data directory, and native app identifier remain for compatibility. `mellumi` is the new consumer-facing CLI name.

## Development

```bash
uv sync --all-extras
uv run ruff format --check .
uv run ruff check .
uv run mypy
uv run pytest -m "not network"
pnpm --dir desktop test
pnpm --dir desktop typecheck
pnpm --dir desktop build
```

The [architecture guide](docs/architecture.md), [configuration guide](docs/configuration.md), [integration guide](docs/integrations.md), and [task guide](docs/tasks.md) describe the current interfaces.

## Roadmap

The [public roadmap](ROADMAP.md), [implementation plan](docs/engineering/PLAN.md) and [ledger](docs/engineering/IMPLEMENTATION_LEDGER.md) track the work and its evidence. Current priorities include completing native desktop workflows, provider integrations, persistence and recovery, and Windows installer acceptance. No release date is set.

## Contribute

Engineers, designers, technical writers and people testing the setup are welcome. Useful areas include desktop accessibility and UX, model compatibility, MCP integrations, memory and task recovery, security tests, and documentation.

Start with [CONTRIBUTING.md](CONTRIBUTING.md), [open issues](https://github.com/mshojaei77/mellumi/issues) and the [development guide](docs/development.md). See [docs/EVALUATION.md](docs/EVALUATION.md) for evaluation practice and [docs/PROJECT_IDENTITY.md](docs/PROJECT_IDENTITY.md) for naming and compatibility context. Keep credentials and private data out of issues and pull requests.

## For investors

Consumer AI has room for assistants that complete useful work across tools while keeping people in control. Mellumi’s thesis is that an open, local-first assistant with provider choice and connected tools can make that experience more accessible. MCP provides a path to a broader tool ecosystem without a bespoke integration for every service.

Local storage and optional local inference can reduce Mellumi’s infrastructure needs. Hosted inference and tool APIs still carry usage costs. Consumer adoption and commercial traction have not yet been demonstrated.

We welcome private conversations about early-stage funding and collaboration around desktop delivery, provider evaluations and reliability. [Contact the maintainer through GitHub](https://github.com/mshojaei77/mellumi/issues) to request a private channel.

## API credit sponsors & technology partners

API credits, compute access, model evaluation access and developer support help with integration and reliability testing. Small grants, recurring sponsorships and technical partnerships are welcome across model inference, GPU compute, search and extraction, embeddings, voice, multimodal services and MCP infrastructure.

Credits would support real-provider integration tests, compatibility and tool-calling checks, search and extraction workloads, latency and cost measurement, desktop end-to-end tests, and security work. A scoped partnership can produce maintained examples, reproducible bug reports and transparent evaluation results. Partners can also discuss acknowledgment, joint technical content or a case study.

Evaluation results remain independent. Sponsorship does not buy favorable results or exclusive placement. Naming a provider in code or documentation does not imply its sponsorship or endorsement. Any provider listed as a prospective partner has not necessarily agreed to participate.

Potential collaborators include OpenRouter, OpenAI, Anthropic, Google, Groq, Cerebras, Together AI, Fireworks AI, DeepInfra, Atlas Cloud, Inference.net, Mistral AI, Hugging Face, Exa and Firecrawl.

[Discuss API credits or a developer partnership](https://github.com/mshojaei77/mellumi/issues/new?title=API%20credits%20or%20technology%20partnership)

For a useful first conversation, share the service or endpoint, authentication approach, rate limits, available credits and any evaluation or attribution requirements. Keep keys and private data out of public issues.

## Contact and community

- **Sponsorships and technology partnerships:** [Open a partnership inquiry](https://github.com/mshojaei77/mellumi/issues/new?title=API%20credits%20or%20technology%20partnership).
- **Investment and private collaboration:** [Request a private contact channel](https://github.com/mshojaei77/mellumi/issues/new?title=Request%20for%20a%20private%20conversation).
- **Contributions and feedback:** [Browse issues](https://github.com/mshojaei77/mellumi/issues) or [submit a pull request](https://github.com/mshojaei77/mellumi/pulls).

## Security and license

Read [SECURITY.md](SECURITY.md) and [security and cost controls](docs/security.md) before connecting tools or hosted providers. Local storage is not encrypted by the application; protect your device and exports. MCP servers are not automatically sandboxed. Model suggestions and tool output do not grant authority.

Mellumi is distributed under the [MIT License](LICENSE). Existing copyright and third-party notices remain applicable. Source documents and external services retain their own terms.

Mellumi is the product name; ReActMCP remains the engine/package identity. Historical ReActor technical identifiers are retained for compatibility until migration is verified.
