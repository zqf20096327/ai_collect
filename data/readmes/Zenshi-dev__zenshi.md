<h1 align="center">Zenshi</h1>

<p align="center">
  Run a coding agent on your own machine across OpenAI, Anthropic, Gemini, DeepSeek, OpenRouter, and Ollama.<br/>
  Pool multiple API keys with automatic 429/5xx failover, run parallel subagents or a multi-agent Swarm, and roll back workspace edits with a diff preview.<br/>
  Use the desktop app on Windows, macOS, and Linux, or drive the same engine from the CLI, JSON-RPC 2.0, ACP, or TypeScript SDK.
</p>

<p align="center">
  <a href="https://github.com/Zenshi-dev/zenshi/releases/latest">Download desktop</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="https://github.com/Zenshi-dev/zenshi-plugins">Plugins</a> ·
  <a href="./README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="./docs/assets/shot-hero-workbench.png"><img src="./docs/assets/shot-hero-workbench.png" alt="Zenshi desktop workbench with chat canvas, model router, and sidebar" width="960"/></a>
</p>

<p align="center">
  <a href="https://github.com/Zenshi-dev/zenshi/releases/latest"><img src="https://img.shields.io/github/v/release/Zenshi-dev/zenshi?style=flat-square&color=2563C9" alt="Latest release"/></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-Apache_2.0-2563C9?style=flat-square" alt="Apache-2.0 License"/></a>
  <a href="https://github.com/Zenshi-dev/zenshi/stargazers"><img src="https://img.shields.io/github/stars/Zenshi-dev/zenshi?style=flat-square&color=111215" alt="GitHub stars"/></a>
</p>

**Download**: installers for Windows (`.exe` setup and portable), macOS (Apple Silicon `.dmg` and `.zip`), and Linux (`.AppImage` and `.deb`) are on [GitHub Releases](https://github.com/Zenshi-dev/zenshi/releases/latest). Every build bundles the compiled Rust `zenshi-native` binary and built-in streaming auto-updates. You do not need to build anything to use it.

## Screenshots

| Model console and reasoning controls | Multi-agent Swarm board |
| --- | --- |
| [![Model picker with Orchestrator, reasoning slider, and persistent reasoning toggle](./docs/assets/shot-model-picker-sakura.png)](./docs/assets/shot-model-picker-sakura.png) | [![Dark theme workbench showing the Swarm coordinator and live worker topology graph](./docs/assets/shot-swarm-board.png)](./docs/assets/shot-swarm-board.png) |
| Pick a model or dual-model Orchestrator, adjust reasoning effort, or turn on persistent reasoning (`∞`). | Coordinate parallel workers on a shared board with a live topology graph and git worktree isolation. |

<details>
<summary>More screens: smart routing topology and plugin marketplace</summary>

<br/>

| Smart routing and failover pipeline | Plugin marketplace |
| --- | --- |
| [![Smart routing strategies, live route topology, and endpoint failover order](./docs/assets/shot-route-graph.png)](./docs/assets/shot-route-graph.png) | [![Plugin marketplace with verified badges, rankings, and local install](./docs/assets/shot-plugins-market.png)](./docs/assets/shot-plugins-market.png) |
| Switch between `smart`, `orchestrator`, `sequential`, `round-robin`, `weighted`, and extra strategies. Inspect hops in a draggable chat HUD or reorder fallback nodes. | Browse official and community plugins sorted by trending, likes, or usage. Filter by verified status, load a local folder, or install from a Git URL. |

</details>

## What Zenshi does

| Area | Details |
| --- | --- |
| Coding agent and memory | Runs on 4 core tools (`read`, `write`, `edit`, `bash`) with deterministic output budgets, live step folding during runs, steering and follow-up turn queues, and cross-session memory in `~/.zenshi/USER.md` and `.zenshi/MEMORY.md`. Background memory review picks your configured auxiliary model, falls back to a fast/free endpoint in your pool, or reuses the active model with reasoning turned off and capped output tokens, writing deduplicated entries with an audit log. |
| Multi-provider router | Translates streaming requests across OpenAI Chat, OpenAI Responses, Anthropic Messages, and Gemini. Supports multiple API keys per provider with per-key cooldowns, automatic failover on 429 and 5xx responses, 5 core routing strategies plus expandable strategies, a draggable live route HUD, and streaming secret redaction. |
| Swarm and subagents | Spawns isolated parallel subagents with per-worker model and reasoning effort settings, or runs a multi-agent Swarm with a shared message board, live topology graph, and git worktree isolation. |
| File undo and OS sandbox | Revert to any earlier user turn with a preview of created, modified, and deleted files plus inline diffs. Choose whether to restore workspace files or rewind the conversation only, with the original prompt and attachments placed back in the composer. Bundled Rust (`crates/zenshi-native`) handles OS write confinement and warm `glob`, `grep`, and symbol indexing. |
| Plugins, skills, and MCP | Extends the runtime through a versioned `apiVersion: "1.0"` SDK supporting `request:beforeSend`, `context:transform`, `turn:before`, `turn:after`, custom tools, and slash commands. Drop local `.ts` extensions into `.zenshi/extensions/` and run `/reload`, install signed `.lpkg` packages from the [plugin registry](https://github.com/Zenshi-dev/zenshi-plugins), connect MCP servers, or use the 16 built-in skills. |
| Desktop tools and privacy | Includes a sandboxed preview browser, multi-tab code editor, persistent terminals, scheduled cron jobs, voice dictation, 30 languages, and Light / Sakura / Dark themes. Streamer mode masks API keys, emails, and IPs and blurs local file paths, filenames, and usernames until hovered. |
| Footprint | Keeps the base system prompt under 1,000 tokens (checked in CI), runs around 237 MB idle working set across Electron processes, ships in a ~94 MB Windows installer, and applies ~210 KB sidecar hot-update deltas. See [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) for measurements and invariants. |

## Supported providers and interfaces

- **Model providers**: OpenAI, Anthropic, Google Gemini, DeepSeek, OpenRouter, Ollama, and any custom OpenAI-compatible or Anthropic-compatible endpoint.
- **Desktop app**: Native installers for Windows, macOS, and Linux, with system-proxy-aware streaming auto-updates.
- **CLI and programmatic modes**:
  - `node packages/cli/dist/bin.js` (interactive terminal UI)
  - `node packages/cli/dist/bin.js -p "Inspect src/index.ts"` (single-shot print mode)
  - `node packages/cli/dist/bin.js --mode json -p "Summarize repo"` (NDJSON event stream)
  - `node packages/cli/dist/bin.js --mode rpc` (JSON-RPC 2.0 stdio sidecar)
  - `node packages/cli/dist/bin.js --mode acp` (Agent Client Protocol stdio adapter)
  - `import { createAgentSession } from "@zenshi/cli"` (in-process TypeScript SDK)

## Quick start

### Desktop app

Download the latest build from [GitHub Releases](https://github.com/Zenshi-dev/zenshi/releases/latest), add one or more provider API keys (or point to a local Ollama server), and open a project folder.

### Build from source

Requirements: Node.js 22+, pnpm 9+ (Rust 1.85+ only if you rebuild `crates/zenshi-native`).

```bash
pnpm install
pnpm build

# Run desktop workbench in dev mode
pnpm --filter @zenshi/desktop dev

# Build production Electron bundle
pnpm --filter @zenshi/desktop build:electron
```

On Windows PowerShell 5.1, use `pnpm.cmd` instead of `pnpm`.

## Repository layout

| Path | What it is |
| --- | --- |
| `packages/ai/` | Streaming IR, 4-protocol translators, multi-key smart router, failover, and secret masker |
| `packages/session/` | Append-only JSONL session tree, branching (`forkAt`), and tool-boundary-safe compaction |
| `packages/core/` | Core 4-tool agent loop, `<1K`-token prefix-stable prompt builder, and turn queues |
| `packages/cli/` | 6-mode CLI, JSON-RPC and ACP servers, filesystem checkpoints, persistent memory, and embedded SDK |
| `packages/desktop/` | Electron + React 19 + Tailwind v4 desktop app, Swarm board, route graph, browser, editor, and updater |
| `packages/plugin-sdk/` | Versioned `apiVersion: "1.0"` public plugin SDK and mock test host |
| `packages/plugin-host/` | Plugin loader, compatibility negotiation, signature verification, and quarantine |
| `packages/skills/` | Progressive-disclosure skill loader, rule token budgeting, and lifecycle hooks |
| `bundles/` | Optional modules: `mcp-client`, `sandbox`, `scheduler`, `search`, `swarm`, `ui-slop-linter`, `ui-playwright-audit` |
| `crates/zenshi-native/` | Rust 2024 OS sandbox and warm file-search / symbol-outline worker |
| `skills/` and `profiles/` | 16 built-in skills and declarative runtime profiles |
| `docs/` | Architecture, plugin development, skills, routing, and release documentation |

## Tests

```bash
pnpm check:all       # Brand hygiene, <1K token budget, workspace typecheck, and Vitest suites
pnpm check:licenses  # Apache-2.0 dependency license check
```

## Documentation

- [Architecture and package boundaries](./docs/ARCHITECTURE.md)
- [Plugin development guide](./docs/PLUGIN-DEVELOPMENT.md)
- [Skills and hooks guide](./docs/SKILLS-GUIDE.md)
- [Smart routing and failover](./docs/SMART-ROUTING.md)
- [Release and QA workflow](./docs/RELEASE-AND-QA-WORKFLOW.md)
- [Contributing](./CONTRIBUTING.md) · [Third-party notices](./THIRD-PARTY-NOTICES.md)

## License

[Apache License, Version 2.0](./LICENSE). Copyright 2026 `koko <kokozenshii0308@gmail.com>`.
