# Agent Memory

<p align="center">
  <strong>Four-Tier Cognitive Long-Term Memory for Coding Agents &amp; Engineering Teams</strong><br/>
  <em>Working Core Blocks · Episodic Ebbinghaus Memory · Bi-Temporal Graph · AST Drift Guard · Dual-Transport MCP</em>
</p>

<p align="center">
  <a href="https://github.com/jk-craft/agent-memory/actions/workflows/ci.yml"><img src="https://github.com/jk-craft/agent-memory/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <img src="https://img.shields.io/badge/Node.js-%3E%3D22.13-339933?logo=node.js&logoColor=white" alt="Node.js >= 22.13" />
  <img src="https://img.shields.io/badge/OS-macOS%20%7C%20Linux%20%7C%20Windows-0ea5e9" alt="macOS | Linux | Windows" />
  <img src="https://img.shields.io/badge/MCP-stdio%20%2B%20Streamable%20HTTP-2563eb" alt="MCP Dual Transport" />
  <img src="https://img.shields.io/badge/License-MIT-blue" alt="MIT License" />
  <img src="https://img.shields.io/badge/Dependencies-0%20Runtime-10b981" alt="Zero Runtime Dependencies" />
</p>

<p align="center">
  <strong>English</strong> | <a href="README.zh-CN.md">简体中文</a>
</p>

---

**Agent Memory v4.0** is a local-first, **four-tier cognitive memory engine** built on a single embedded **SQLite WAL** database (zero Docker, zero external databases, zero runtime dependencies):
1. **Tier 1 · Working Core Memory Blocks** — Letta/MemGPT-style self-editing hot blocks (`user_preferences`, `active_task`, `project_context`, `hot_constraints`) hot-injected in `0ms` via `UserPromptSubmit` Hooks and `memory://core`.
2. **Tier 2 · Episodic Memory** — records cross-session trial-and-error experiences (`goal → attempts → failures → resolution`) governed by an **Ebbinghaus / ACT-R decay & spaced-repetition reinforcement curve**.
3. **Tier 3 · Bi-Temporal Semantic Triples & Knowledge Graph** — `(Subject, Predicate, Object)` facts that automatically supersede contradictory old beliefs (`Redis → Valkey`) while preserving time-travel history and SQLite `WITH RECURSIVE` multi-hop traversal.
4. **Tier 4 · Procedural Code-Anchored Rules & AST Drift Guard** — recurring episodic lessons automatically promote into immutable, source-anchored rules verified by a lexer state-machine AST parser, normalized content hashes, Git rename tracking, and a reusable **GitHub Actions PR Drift Guard**.

One local core powers every interface out of the box:
- **Dual-Transport MCP Server (`agent-memory-mcp`)** — **22 tools & 4 resources** over both local `stdio` and **2025-06-18 Streamable HTTP** (`agent-memory mcp --http --port 3457`) for **Claude Code, OpenAI Codex, Google Antigravity, Cursor, Windsurf, Cline, Claude Desktop, and VS Code Copilot**.
- **Local Web Workbench (`agent-memory ui`)** — prebuilt **React 19 + shadcn/ui** console (`127.0.0.1` loopback-only, CSRF/Host/CSP protected) featuring the **Cognitive Brain** editor, Human Review Diff Gate with batch actions, 1-click Drift Re-anchor & Expiry Renewal, Git PR sync, and 7 optional IM connectors.
- **Standalone CLI (`agent-memory`) & GitHub Actions PR Guard** — ergonomic terminal commands (`core`, `episode`, `fact`, `consolidate`, `drift --fix`, `graph`, `pr-guard`, `bootstrap`, `ui`) plus `.github/actions/drift-guard`.
- **Optional Companion Skill (`SKILL.md`)** — still included for users who also want Skill-based workflows.

---

## Architecture (Four-Tier Cognitive Memory · Embedded SQLite WAL)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture-en-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/architecture-en-light.svg" />
    <img alt="Agent Memory v4.0 — Four-Tier Cognitive Memory Architecture" src="docs/assets/architecture-en-light.svg" width="100%" />
  </picture>
</p>

> Want a deep dive into every underlying technology (SQLite WAL, Bi-Temporal Ledger, Recursive CTE Graph, Ebbinghaus Decay, RRF Hybrid Search, Lexer AST, Streamable HTTP MCP)? Open [`docs/architecture-guide.html`](docs/architecture-guide.html) locally in any browser for interactive diagrams and live simulators.

---

## Local Web Workbench (`agent-memory ui`)

Prebuilt **React 19 + shadcn/ui** console served locally on `127.0.0.1:3456` with **zero runtime dependencies** and automatic light/dark theme switching:

**1. Cognitive Brain (`Core Working Memory Blocks` · `Episodic Ebbinghaus Activation` · `Bi-Temporal Semantic Triples`)**

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/workbench-cognitive-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/workbench-cognitive-light.png" />
    <img alt="Agent Memory Workbench — 4-Tier Cognitive Brain" src="docs/assets/workbench-cognitive-light.png" width="100%" />
  </picture>
</p>

**2. Active Procedural Memories, Live Recall & Evidence Drift Detection** (`Verified` vs. `Line Shifted → L30`)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/workbench-memories-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/workbench-memories-light.png" />
    <img alt="Agent Memory Workbench — Active Memories and Evidence Drift Detection" src="docs/assets/workbench-memories-light.png" width="100%" />
  </picture>
</p>

**3. Human Review Gate & Immutable Revision Diff** (`Accept` / `Revise` / `Defer` / `Reject` + Batch Actions)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/workbench-review-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/workbench-review-light.png" />
    <img alt="Agent Memory Workbench — Human Review and Revision Diff" src="docs/assets/workbench-review-light.png" width="100%" />
  </picture>
</p>

---

## Zero-Clone `npx` & One-Command Setup

The package has **zero runtime dependencies (~368 KB packed, including the strict-TypeScript v4.0 Cognitive Core and prebuilt React + shadcn/ui Workbench; supports Node.js >= 22.13 / 24 / 25+)** — run it directly from GitHub via `npx` without cloning:

```bash
# 1. Register MCP server for Claude Code, Codex & Antigravity (auto-pins persistent npx spec, never temporary cache)
npx -y github:jk-craft/agent-memory install --all

# 2. Initialize your project & open the Local Web Review Console
npx -y github:jk-craft/agent-memory init --project my-app
npx -y github:jk-craft/agent-memory ui
```

Or configure any MCP client directly (Claude Code, Codex, Antigravity, Cursor, Windsurf, Claude Desktop):

```json
{
  "mcpServers": {
    "agent-memory": {
      "command": "npx",
      "args": ["-y", "github:jk-craft/agent-memory", "mcp"]
    }
  }
}
```

### Local Clone + Auto-Install Node.js 24 (`scripts/install.sh`)

If your machine doesn't have Node.js 24 yet, clone and run `scripts/install.sh` — it **automatically detects and downloads Node.js 24** across `PATH`, `nvm`, `fnm`, `mise`, `asdf`, `volta`, and Homebrew (use `--no-auto-install` to opt out, or `--dry-run` to preview):

```bash
git clone https://github.com/jk-craft/agent-memory.git
cd agent-memory

# Auto-detect/install Node 24, link CLI, and register MCP for Claude Code & Codex
./scripts/install.sh --all

# Optional: also install the companion SKILL.md skill
./scripts/install.sh --all --with-skill

# Optional: auto-download hybrid semantic search deps + offline BGE model
./scripts/install.sh --all --with-hybrid
# (China HuggingFace mirror: HF_ENDPOINT=https://hf-mirror.com ./scripts/install.sh --all --with-hybrid)
```

**Windows (PowerShell):**

```powershell
# Auto-detect/install Node 24 (fnm / nvm-windows / winget) & register MCP for Claude Code, Codex & Antigravity
.\scripts\install.ps1 --all
# Or zero-clone npx registration:
npx -y github:jk-craft/agent-memory install --all
```

### Connecting Any MCP Client (Cursor, Windsurf, Claude Desktop, etc.)

Print the exact ready-to-paste MCP configuration for your environment:

```bash
node scripts/cli.cjs mcp-config --client claude
node scripts/cli.cjs mcp-config --client codex
node scripts/cli.cjs mcp-config --client generic   # Cursor / Windsurf / Claude Desktop / Antigravity
```

Client guides:
- [Claude Code Setup (MCP + Optional Skill)](integrations/claude-code/README.md)
- [OpenAI Codex Setup (MCP + Optional Skill)](integrations/codex/README.md)
- [Google Antigravity Setup (MCP + Optional Skill)](integrations/antigravity/README.md)

---

## 2-Minute Quick Start (CLI + Web Review Console)

```bash
# 1. Initialize your project's local memory store (zero external deps, SQLite FTS5)
agent-memory init --scope local --project my-app

# 2. Launch the Local Web Review Console in your browser (127.0.0.1:3456)
agent-memory ui
```

In the Web UI you can:
- Submit a verified candidate with live privacy/secret pre-check (`capture --check`)
- Run **Consolidate (Dream)** and visually **Accept / Revise / Defer / Reject / Withdraw** proposals
- Test live **Recall Search** against active snapshots
- Inspect `doctor --full` health checks and optional IM plugins

Prefer pure terminal? Every action also works from CLI:

```bash
CANDIDATE='{"project":"my-app","topic":"cache-lease","kind":"rule","condition":"Reading hot config via read-only cache","finding":"Read path validates cache version only without refreshing lease","exception":"Write path refreshes lease separately","evidence":"src/CacheService.java:42","aliases":["cache-check"]}'
printf '%s\n' "$CANDIDATE" | agent-memory capture --check
printf '%s\n' "$CANDIDATE" | agent-memory capture
agent-memory dream --include-today
agent-memory pending
agent-memory recall my-app 'cache lease'
```

---

## MCP Tools Exposed to AI Agents

When connected via MCP (`agent-memory-mcp`), your AI agent receives structured tools, resources, and prompts:

| Tool | Purpose |
| --- | --- |
| `memory_recall` | Recall approved project memories (`HIT` / `MISS` / `SAMPLE`) before analyzing code |
| `memory_assess` | Submit per-candidate verdicts (`direct` / `lead` / `discard`) and fetch verified quotes + `evidence` |
| `memory_feedback` | Log adopted memories or explicit user corrections for a tracked `usageId` |
| `memory_capture_check` | Dry-run schema & PII/secret check (no writes) |
| `memory_capture` | Submit a verified candidate into the `pending` queue (never auto-published) |
| `memory_dream` | Consolidate candidates, deduplicate, and surface cross-topic conflicts |
| `memory_pending` | List pending & historical proposals |
| `memory_review` | Apply explicit owner decision (`accept` / `revise` / `reject` / `defer` / `withdraw`) |
| `memory_stats` | Read-only anonymized hit-rate & adoption-rate metrics |
| `memory_doctor` | Read-only environment, SQLite, hybrid model, and plugin diagnostics |
| `memory_drift` | Detect source code evidence drift (`verified` / `shifted` / `out_of_range` / `missing` + `expiringSoon`) |
| `memory_bootstrap` | Cold-start extract candidates from existing ADRs / docs (`apply=false` previews; `apply=true` stages to `pending`) |
| `memory_plugins` | List optional office & IM plugins and enabled state |
| `memory_init` | Initialize a workspace after explicit user confirmation |

Built-in MCP Resources: `memory://status`, `memory://plugins`
Built-in MCP Prompts: `project-qa-with-memory`, `daily-memory-dream`

---

## Evidence Drift Detection (Catch Stale Rules When Code Changes)

Every memory in Agent Memory is anchored to live source evidence (`file:line`). As code evolves, `agent-memory drift` (also exposed via MCP tool `memory_drift` and the **Memories** tab in the Local Web Workbench) verifies active memories against your repository without returning raw code:

- **`verified`** — file exists, line is in bounds, and key symbols match nearby (`±10` lines)
- **`shifted`** — key symbols moved to another line (reports `suggestedLine` and `lineDelta`) or a secondary source doc drifted
- **`out_of_range`** — file shrank below the cited line number (still scans for moved symbols)
- **`missing`** — evidence file was deleted or renamed
- **`expiringSoon`** — flags rules expiring within 14 days

```bash
agent-memory drift                        # Check all shared projects against current workspace
agent-memory drift --project my-app --repo /path/to/repo
```

---

## Anti-Hallucination & Recall Benchmark

Most RAG/memory systems blindly return top-K chunks even when no relevant rule exists, polluting agent context with hallucinations. Agent Memory's local SQLite FTS5 engine enforces keyword coverage, facet/unit checks, and subject-hijack defense.

Reproduce locally with `npm run benchmark` (runs on every CI build across Linux, macOS & Windows):

| Category | Passed | Accuracy |
| --- | ---: | ---: |
| Bilingual Natural Recall (ZH & EN) | 24 / 24 | 100.0% |
| Facet, Unit & Exception Precision | 16 / 16 | 100.0% |
| Anti-Hallucination: Unrelated Rejection | 15 / 15 | 100.0% |
| Anti-Hallucination: Facet-Hijack Defense | 18 / 18 | 100.0% |
| Strict Cross-Project Isolation | 10 / 10 | 100.0% |
| **Overall** | **83 / 83** | **100.0%** |

- **Recall@1 / Recall@3**: `100.0%` / `100.0%` across 40 positive bilingual queries
- **Hallucination / False Positive Rate**: **`0.0%`** across 43 adversarial, missing-attribute & cross-project queries
- **Local FTS5 Latency**: **p50 `0.26 ms` · p95 `0.46 ms`** (zero runtime dependencies, 100% offline) — see [benchmarks/recall-benchmark.cjs](benchmarks/recall-benchmark.cjs)

---

## Optional Office & IM Plugins

Everything above runs **100% locally** with no chat app required. When your team wants daily report notifications or review workflows, enable any optional plugin (`agent-memory plugins`):

| Plugin (`type`) | Region | Extra CLI | Capabilities |
| --- | --- | --- | --- |
| **`feishu`** | CN / Global | None (Webhook) / Optional (`lark-cli`) | **Feishu / Lark Custom Bot v2 Webhook** (`open.feishu.cn` / `open.larksuite.com`, Interactive Card + HMAC-SHA256) + optional full `lark-cli` Bitable/Docx/DM |
| **`wecom`** | China | None | WeCom (企业微信) Robot Markdown with UTF-8 4096-byte safe truncation |
| **`dingtalk`** | China | None | DingTalk (钉钉) Robot Markdown + HMAC-SHA256 (`SEC...`) signing |
| **`slack`** | Global | None | Slack Incoming Webhooks + Block Kit cards & action buttons |
| **`teams`** | Global | None | Microsoft Teams **Workflows (Power Automate)** Adaptive Card v1.4 (HTTP 202) |
| **`discord`** | Global | None | Discord Webhook Embeds (`?thread_id` supported, HTTP 204) |
| **`webhook`** | Global | None | Generic HTTPS JSON Webhook + HMAC-SHA256 header (n8n, Zapier, Make, Mattermost, custom bots) |

> Webhook URLs and signing secrets are **never stored in `config.json`** — only env var names (`webhookEnv`, `secretEnv`). Strict HTTPS host allowlists, SSRF blocking, and daily idempotent send locks apply to every plugin. See [Optional Plugins Guide](plugins/README.md).

---

## Two-Way Hooks, Nightly Schedule & Cold-Start Bootstrap (Auto-Capture Loop)

### 1. Two-Way Hooks: Auto-Recall (`UserPromptSubmit`) + Auto-Capture (`Stop`)

Don't rely only on the AI remembering to recall or capture lessons:
- **Pre-turn (`UserPromptSubmit`)**: automatically recalls relevant leads (< 1 ms via local SQLite FTS5) and injects them into context.
- **Post-turn (`Stop`)**: detects high-signal corrections or code-referenced pitfalls (`stop_hook_active` loop-guarded + cooldown dedup) and either:
  - **`nudge` mode (default, zero extra API keys)** — gently prompts the active coding agent to stage a sanitized candidate via `memory_capture_check` + `memory_capture` into `pending` review.
  - **`extract` mode (optional local Ollama / OpenAI-compatible LLM)** — extracts structured candidates in the background into `pending` via strict schema & PII filters (never auto-published).

```bash
# Print ready-to-paste ~/.claude/settings.json with BOTH Auto-Recall and Auto-Capture Stop hooks
agent-memory hook config --client claude --with-stop
# Or zero-clone npx:
npx -y github:jk-craft/agent-memory hook config --client claude --with-stop --npx github:jk-craft/agent-memory
```

### 2. Automated Nightly Reflection (`agent-memory schedule`)

Run daily `dream` consolidation (and optional IM digest push) automatically using your OS native scheduler (`launchd` on macOS, `cron` on Linux, Task Scheduler on Windows):

```bash
agent-memory schedule install --time 21:00 --notify --dry-run   # Preview OS schedule definition
agent-memory schedule install --time 21:00 --notify             # Install native nightly job
agent-memory schedule run --notify --dry-run                    # Test one reflection cycle immediately
```

### 3. Cold-Start Bootstrap from Existing Repo Docs (`agent-memory bootstrap`)

Starting from an empty memory store? Auto-scan existing `docs/adr/`, `ARCHITECTURE.md`, `CONTRIBUTING.md`, `RUNBOOK.md`, or postmortems to stage validated candidates into `pending` review (also available in the Workbench **Capture** tab and MCP `memory_bootstrap`):

```bash
agent-memory bootstrap --project my-app                  # Dry-run preview (no writes)
agent-memory bootstrap --project my-app --apply          # Stage validated candidates into pending queue
```

---

## Git PR-Driven Team Memory Sharing (Zero-Server)

Small & medium teams can share and review approved memories directly through **GitHub Pull Requests** — no database server or Feishu required:

```bash
# 1. Export active approved memories into clean, git-diffable JSON + INDEX.md
agent-memory export --out .agent-memory-shared
git add .agent-memory-shared && git commit -m "docs(memory): share verified project rules"

# 2. Teammates pull and import:
agent-memory import --from .agent-memory-shared             # Safe mode: lands in pending review queue
agent-memory import --from .agent-memory-shared --approve   # Trusted PR-merged repo: activates immediately
```

---

## Environment Variables & Multilingual Models

Works out of the box with **zero env vars** (`agentId = default`, `workDir = cwd`). Override when needed:

| Variable | Purpose | Resolution Order / Default |
| --- | --- | --- |
| `AGENT_MEMORY_WORK_DIR` | Persistent `.agent-memory/` root | `AGENT_MEMORY_WORK_DIR` > `CLAUDE_PROJECT_DIR` > `CLAUDE_WORK_DIR` > `CODEX_WORK_DIR` > `cwd` |
| `AGENT_MEMORY_AGENT_ID` | Agent instance ID | `AGENT_MEMORY_AGENT_ID` > `AGENT_CONFIG_ID` > `agent_config_id` > `default` |
| `AGENT_MEMORY_SCOPE` | Environment / workspace scope | Auto-detected when unique; required when multiple scopes exist |
| `AGENT_MEMORY_TIMEZONE` | IANA timezone for daily rollups & expiry | Default `Asia/Shanghai` (e.g. `UTC`, `America/New_York`, `Europe/London`) |
| `AGENT_MEMORY_NODE24` | Explicit Node.js 24 path | Auto-detected across `PATH`, NVM, fnm, mise, asdf, Volta, Homebrew |

**Offline Hybrid Embedding Model Presets** (`./scripts/install.sh --all --with-hybrid --model <preset>`):
- `bge-small-zh-v1.5` *(default, 512-dim)* — Chinese & zh/en mixed repos
- `bge-small-en-v1.5` *(384-dim)* — English repos
- `multilingual-e5-small` *(384-dim)* — 100+ languages

---

## Testing

```bash
# Run full test suite (MCP + Web UI + CLI + Plugins + Storage + Retrieval + Security)
npm test
```

---

## Documentation Index

- **中文文档**: [README.zh-CN.md](README.zh-CN.md)
- **Integrations**: [Claude Code](integrations/claude-code/README.md) | [OpenAI Codex](integrations/codex/README.md) | [Google Antigravity](integrations/antigravity/README.md) | [Optional Plugins](plugins/README.md)
- **Detailed SOPs**: [Recall](references/recall.md) | [Adoption Criteria](references/adoption.md) | [Capture](references/capture.md) | [Daily Dream](references/dream.md) | [Human Review](references/review.md) | [Usage Stats](references/usage.md) | [Setup & Doctor](references/setup.md) | [Feishu SOP](references/feishu.md)
- **Companion Skill**: [SKILL.md](SKILL.md) | [agents/openai.yaml](agents/openai.yaml)
- **Project Policies**: [Contributing](CONTRIBUTING.md) | [Security](SECURITY.md) | [Changelog](CHANGELOG.md)

---

## License

[MIT](LICENSE)
