<p align="center">
  <img src="ui/assets/logo.svg" alt="Sweat Harness Logo" width="88" height="88" />
</p>

<h1 align="center">Sweat Harness</h1>

<p align="center">
  <strong>Written in Blood and Sweat</strong> — Standalone Meta-Harness &amp; Universal Agent Orchestrator
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-DC2626?style=flat-square" alt="MIT License" /></a>
  <a href="https://github.com/shorastes/sweat-harness/releases"><img src="https://img.shields.io/github/v/release/shorastes/sweat-harness?style=flat-square&color=18181B" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/stack-Pure%20Rust%20%2B%20Tauri%20v2-18181B?style=flat-square" alt="Pure Rust + Tauri v2" />
  <img src="https://img.shields.io/badge/UI-EN%20%2F%20PT--BR-18181B?style=flat-square" alt="Bilingual EN / PT-BR UI" />
  <a href="https://github.com/shorastes/sweat"><img src="https://img.shields.io/badge/companion-Sweat%20Hub-E11D48?style=flat-square" alt="Sweat Hub" /></a>
  <a href="https://github.com/shorastes/sweat-harness/attestations"><img src="https://img.shields.io/badge/provenance-Sigstore-18181B?style=flat-square" alt="Sigstore Provenance" /></a>
</p>

<p align="center">
  <a href="#preview">Preview</a> ·
  <a href="#the-sweat-ecosystem">Ecosystem</a> ·
  <a href="#key-capabilities">Capabilities</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#security--privacy">Security</a> ·
  <a href="#quick-start">Quick Start</a>
</p>

**Sweat Harness** is a standalone, local-first, zero-server **Meta-Harness** engineered to orchestrate hybrid AI coding workers — existing CLI subscriptions (**Claude Code**, **OpenAI Codex**, **OpenCode**, **Hermes**, **Gemini CLI**, **Grok**, **ZCode**, or any custom CLI), **Anthropic / OpenAI-compatible API routers**, and **local LLMs** (**Ollama**, **LM Studio**, **llama.cpp**, **vLLM**) — inside a single pure-Rust runtime, local `/v1` proxy, and dark-mode **Telemetry X-Ray Studio** (available in **English** and **Português (BR)**).

It runs as an **independent program** alongside **[Sweat Hub](https://github.com/shorastes/sweat)**, seamlessly sharing `sweat.yaml`, `~/.sweat/global.yaml`, `~/.sweat/packages/`, and `~/.sweat/profiles/`.

---

## Preview

<p align="center">
  <img src="docs/screenshots/harness-workspace.png" alt="Sweat Harness Studio — 3-pane workspace with project-grouped conversations, chat-driven Swarm, and live API USD spend" width="100%" />
</p>
<p align="center">
  <em>3-pane Telemetry X-Ray Studio (EN / PT-BR) with project-grouped conversations, chat-driven Swarm orchestration, real-time API USD spend tracking, and Shadow-Git rollback.</em>
</p>

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/harness-swarm.png" alt="Bat Swarm Colony UI — Overview, Board, Members, and Graph" width="100%" /><br />
      <sub><strong>Bat Swarm Colony UI</strong> — ask in chat for N subagents &amp; models and monitor Overview, Board, Members, and Colony Graph live.</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/harness-setup.png" alt="Guided 5-step Initial Setup Wizard" width="100%" /><br />
      <sub><strong>Guided Onboarding Wizard</strong> — detect installed CLIs &amp; local LLMs, order failover chains, configure your Key Vault, and pick Ask/Turbo &amp; Instruction Forge profiles.</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="docs/screenshots/harness-hub.png" alt="Live Sweat Hub integration tab inside Sweat Harness" width="76%" /><br />
  <sub><strong>Live Sweat Hub Integration</strong> — toggle synced skills, instructions, and MCP servers with per-agent target badges and inline <code>SKILL.md</code> inspection.</sub>
</p>

---

## The Sweat Ecosystem

Sweat is a modular, zero-server open-source ecosystem of three repositories sharing a unified `sweat.yaml` and `~/.sweat/` store:

| Repository | Role | Stack & Highlights |
| :--- | :--- | :--- |
| **[Sweat Harness (`shorastes/sweat-harness`)](https://github.com/shorastes/sweat-harness)** *(this repo)* | **Standalone Meta-Harness & Multi-Agent Orchestrator** | **100% pure Rust + Tauri v2** desktop Studio (EN / PT-BR) & CLI. Hybrid CLI + API + local LLM orchestration, parallel `git worktree` Swarms, Auto-Failover with `git diff` handoff, Shadow-Git rollback, AES-256-GCM Key Vault, and local `/v1` Anthropic + OpenAI proxy. |
| **[Sweat Hub (`shorastes/sweat`)](https://github.com/shorastes/sweat)** | **Agent Hub, Sync Engine & MCP Gateway** | Hybrid **Blood + Rust + Tauri v2** desktop app & CLI. Manages, scopes (`targets`), and syncs `SKILL.md` skills, instructions, and MCP servers across **13 AI coding agents** (including Claude Code, Codex, OpenCode, and Sweat Harness) plus a token-saving MCP Gateway (`sweat serve`). |
| **[Sweat Registry (`shorastes/sweat-registry`)](https://github.com/shorastes/sweat-registry)** | **Community Open Catalog (`registry.json`)** | Zero-server, PR-curated catalog of **481 verified items** (**223 skills**, **193 instructions**, **65 MCP servers**) across **24 categories**, including official Anthropic & MCP entries. |

All release binaries and native desktop installers (`.exe`/`.msi`, `.dmg`, `.AppImage`/`.deb`) are built in public GitHub Actions and attested with **GitHub Artifact Attestations (Sigstore)**.

---

## Built for Hybrid Coding Workflows

| Integration | How Sweat Harness Works With It |
| :--- | :--- |
| **Claude Code & Anthropic API** | Runs headless `claude` CLI workers keeping your native Claude login (zero double billing), exposes a native Anthropic Messages API proxy (`POST /v1/messages` with SSE streaming), discovers Anthropic/OpenRouter models at zero token cost, and installs the `sweat-image` MCP server directly into Claude Code in one click. |
| **OpenAI Codex & OpenAI API** | Runs `codex` CLI workers natively alongside OpenAI API routers (`POST /v1/chat/completions` with SSE streaming), organizes conversations per project folder (Codex-style), and chains Codex ↔ Claude ↔ OpenCode automatically on `HTTP 429` quota exhaustion. |
| **OpenCode & Other CLIs** | Clean-room architecture crediting OpenCode (MIT), supporting `opencode`, `hermes`, `agy`, `gemini`, `grok`, `zcode`, or any custom script/CLI via configurable `{prompt}` / `{workdir}` / `{model}` arguments. |
| **Local LLMs (Zero Cost)** | Auto-detects running **Ollama**, **LM Studio**, **llama.cpp**, and **vLLM** servers on localhost and routes mechanical tasks (formatting, commit messages, linting) to local models first via Smart Hybrid Routing. |
| **Sweat Hub (`~/.sweat/`)** | Reads `~/.sweat/global.yaml` and project `sweat.yaml` live — respecting per-item `targets` (`all agents` vs `claude · harness`), injecting matching `SKILL.md` skills into context automatically, and letting you toggle/preview them inline. |

---

## Key Capabilities

### Orchestration, Failover & Swarm
- **Hybrid Workers (No Double Billing):** Mix native `api` / `local` tool-calling loops with headless `cli-bridge` workers. CLIs keep their own login — nothing is redirected to the local proxy unless you explicitly opt in (`use_local_proxy`).
- **Auto-Failover with `git diff` Handoff:** Detects HTTP `429` / `402` / `529` and CLI quota exhaustion, preserves partial output, attaches the workspace `git diff`, and seamlessly hands off along `routing.default_chain`.
- **Chat-Driven Universal Swarm & Bat Colony UI (`git worktree` Isolation):** Describe the swarm you want right in chat (*"create a swarm with 3 subagents: Claude for backend, Codex for tests, and Sonnet API for docs"*) — the AI calls `launch_swarm` directly (or `<sweat-handoff>` for CLI workers), resolving CLIs and probed API models on the fly. Track every subagent in the pixel-art **Bat Swarm Studio** (`Overview`, `Board`, `Members`, `Graph`) with isolated `git worktree` lanes, diff review, Auto-Failover, and conflict-safe `--merge`.
- **Real-Time API Key Spend, Prompt Caching & Budget Guardrails:** Enables Anthropic `cache_control: ephemeral` breakpoints and OpenAI `prompt_cache_key` automatically (cutting multi-turn input cost by up to ~60–85%), displays live USD spend and prompt-cache savings in the titlebar and Context X-Ray, and supports an optional per-session USD guardrail (`max_session_usd`) that pauses for approval before exceeding your cap. Subscription CLIs and local LLMs always show `$0.00`.
- **Role Delegation & Lead Agent:** Talk to one lead worker while delegating specialized roles (*Code*, *Architecture / Debug*, *Mechanical*, *Diff Reviewer*, *Images*) automatically inside the same conversation.

### Studio UX & Observability
- **3-Pane Telemetry X-Ray Studio (EN / PT-BR):** Multi-project sidebar with conversation pinning (`★`) and attention badges, desktop notifications & sound alerts, multimodal image paste/drop (`Ctrl+V`) in the composer, per-message **Rewind (`↺`) & Fork (`⑂`)**, live streaming timeline with tool cards and inline approval dialogs, and a right-side inspector with **Context Usage X-Ray** (`System`, `Instructions`, `Skills`, `Tools`, `Conversation` + Prompt Cache hits, automatic tool-output offloading & graduated pruning), **Git Diff Review**, **Files Explorer**, **Integrated Terminal**, **Swarm Lanes**, and **Live SSE Telemetry**. Switch between **English** and **Português (BR)** instantly with zero reload.
- **Guided 5-Step Setup Wizard:** Auto-detects installed CLIs (`PATH`, `PATHEXT`, standard install dirs) and running local LLM servers, builds your initial failover order, probes API routers at **zero token cost** (`GET /v1/models`, `/models`, `/api/v1/models`, `/api/tags`), and configures your default approval mode and instruction profile.
- **Resilient Local Sessions:** Incremental disk persistence after every turn/event with automatic per-project last-session restore, sidecar crash-recovery watchdog in Tauri v2, and backoff SSE reconnection.

### Safety, Forge & Multimodal
- **Shadow-Git Snapshots & 1-Click Rollback:** Captures content-addressed shadow git trees before tools mutate files (never touching your repository's `.git` history) with safety guards blocking `/`, `$HOME`, and system directories.
- **3-Mode Composable Permission Policy (`Plan` / `Ask` / `Turbo`, `Deny > Ask > Allow`) & Hardline Safety Floor:** Layered override + fallback rules with cross-platform wildcard matching, an unbypassable shell safety floor (blocking catastrophic filesystem commands, force-push to `main`/`master`, and `curl | sh` even in Turbo mode), and automatic host secret scrubbing (`*_API_KEY`, `*_SECRET`, `*_TOKEN`) from child shell processes.
- **Native MCP Client (`stdio` + Streamable HTTP) & Lifecycle Hooks:** API-key and local LLM workers can discover and invoke any enabled Sweat Hub MCP server via deferred tools (`mcp_list_tools` / `mcp_call_tool`) without bloating context or breaking prompt caches. Configure `PreToolUse`, `PostEdit`, `PostToolUse`, and `Stop` hooks in *Settings → Hooks* (*exit 0 is silent; failures feed compiler/linter diagnostics directly back to the agent*).
- **Interactive Diff Review:** Comment on any modified file or diff line straight to the agent, revert individual files in 1 click, or commit directly (manually or via **✨ AI Commit**) from the Review inspector pane.
- **Instruction Forge (`/harness`) & Image Bridge (`sweat-mcp-image`):** Built-in OpenCode-inspired system prompt templates, AI-drafted custom profiles saved to `~/.sweat/profiles/`, local `sweat-registry` search, and a `generate_image` MCP server (Google Gemini / Imagen, OpenAI Images, fal.ai Flux, ComfyUI, AUTOMATIC1111, installed agent apps, or custom CLI) with 1-click installation into **Claude Code**, **Codex**, and **OpenCode**.
- **Built-in Verified Self-Update:** Checks `shorastes/sweat-harness` GitHub Releases for your OS/arch, verifies `SHA256SUMS.txt`, and replaces the binary and `ui/` from *Settings → System*.

---

## Architecture

```text
+-----------------------------------------------------------------------+
|  Sweat Harness Studio (Tauri v2 Desktop App / Local Web UI)           |
|  - 3-pane workspace (EN / PT-BR) + Live SSE + Guided Setup Wizard     |
|  - Context X-Ray, Diff Review, Files, Terminal, Swarm, Key Vault UI   |
+-----------------------------------+-----------------------------------+
                                    |  HTTP + SSE (per-launch bearer token)
+-----------------------------------v-----------------------------------+
|  sweat-harness (100% Pure Rust Runtime)                               |
|  - Session Runner & Auto-Failover   (src/session.rs, src/providers.rs)|
|  - Local /v1 Proxy (OpenAI + Claude)(src/proxy.rs, src/server.rs)     |
|  - Universal Swarm (git worktree)   (src/swarm.rs)                    |
|  - Shadow-Git Snapshots & Policy    (src/snapshot.rs, src/policy.rs)  |
|  - AES-256-GCM Local Key Vault      (src/secrets.rs)                  |
|  - Sweat Hub & Forge Context Engine (src/context.rs, src/forge.rs)    |
+-------+-------------------------+-------------------------+-----------+
        |                         |                         |
        v                         v                         v
  Headless CLIs             API Routers               Local LLMs
  (claude, codex,           (Anthropic, OpenAI,       (Ollama, LM Studio,
   opencode, hermes…)        OpenRouter, Gemini…)      llama.cpp, vLLM)
```

---

## Security & Privacy

- **Encrypted Local Key Vault:** API keys are stored outside your repository in `~/.sweat/harness/secrets.json` (never committed to `sweat.yaml`) and masked in the UI. Protect the vault with a password in *Settings → Keys* (or `sweat-harness secrets protect`) to seal every secret with **AES-256-GCM** using a key derived via **PBKDF2-HMAC-SHA256 (600,000 iterations, random salt)**. *(Without a password, secrets rely on OS account permissions; if you forget a vault password, encrypted keys cannot be recovered.)*
- **Local-Only Auth Boundary:** The local HTTP/SSE server binds to `127.0.0.1`, generates a fresh per-launch bearer token, and restricts cross-origin requests.
- **Zero Telemetry & Signed Releases:** No cloud backend, no analytics, and Sigstore-attested GitHub Releases with `SHA256SUMS.txt` verification.

---

## Quick Start

### Option 1 — Download Native Desktop Installer

Download the latest signed installer (`.exe`/`.msi`, `.dmg`, `.AppImage`/`.deb`) from **[GitHub Releases](https://github.com/shorastes/sweat-harness/releases)**.

### Option 2 — Build & Run from Source (100% Pure Rust)

No C compiler or Node.js required:

```bash
# Build release binary
cargo build --release

# Detect installed coding agent CLIs (Claude Code, Codex, OpenCode, Hermes…)
./target/release/sweat-harness detect

# Save an API key in the local vault (reads value securely from stdin)
./target/release/sweat-harness secrets set ANTHROPIC_API_KEY

# Initialize a starter sweat.yaml
./target/release/sweat-harness init

# Probe configured routers at zero token cost
./target/release/sweat-harness probe --json

# Launch Sweat Harness Studio UI + Local /v1 Proxy + Live SSE
./target/release/sweat-harness ui --port 3444
```

On Windows, run `scripts/build-win.ps1 -Release` (zero C toolchain needed) and double-click `Open-Sweat-Harness.bat` to open the Studio.

> **Note on Ask mode & self-approving CLIs:** In **Ask** mode, a CLI that executes its own tools internally (such as Hermes with `-z`) requests your confirmation before starting, since Sweat Harness cannot intercept individual internal tool calls inside an external process.

---

## Agent-Friendly CLI

Every subcommand supports machine-readable automation flags (`--json`, `--yes`, `--no-tty`) and standardized exit codes:
- `0` — Success
- `1` — Configuration or runtime error
- `2` — Rate limit / quota exhausted across the entire failover chain

---

## Contributing, License & Attribution

Contributions, bug reports, and new provider presets are welcome!

- **License:** MIT License — see [LICENSE](LICENSE).
- **Attribution:** Architectural analysis and clean-room specification are documented in [docs/OPENCODE-RE-SPEC.md](docs/OPENCODE-RE-SPEC.md), crediting [OpenCode](https://github.com/anomalyco/opencode) (`anomalyco/opencode`, MIT License).
