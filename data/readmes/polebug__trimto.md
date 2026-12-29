<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/trimto-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./docs/assets/trimto.svg" />
    <img src="./docs/assets/trimto.svg" alt="TrimTo" width="248" />
  </picture>
</p>

<h3 align="center">Trim the token waste. Keep the quality.</h3>

<p align="center">
  Audit LLM spend across code and logs, generate an actionable report, verify fixes with real-log replay, and ship only proven savings.
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/trimto"><img src="https://img.shields.io/npm/v/trimto?style=flat-square&color=171613" alt="npm version" /></a>
  <a href="https://github.com/polebug/trimto/actions/workflows/ci.yml"><img src="https://github.com/polebug/trimto/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-FF5E18?style=flat-square" alt="Apache-2.0 License" /></a>
  <img src="https://img.shields.io/badge/Node-%3E%3D22.18-475569?style=flat-square" alt="Node >= 22.18" />
  <img src="https://img.shields.io/badge/Rules-84%20built--in-171613?style=flat-square" alt="84 built-in rules" />
</p>

<p align="center">
  <a href="https://trimto.polebug.com">Website</a> ·
  <a href="#what-trimto-does">Overview</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#how-trimto-keeps-savings-honest-and-safe">Quality Controls</a> ·
  <a href="#what-it-catches">Rules</a> ·
  <a href="#commands-and-ci">CLI &amp; CI</a> ·
  <a href="./README.zh-CN.md">简体中文</a>
</p>

<br/>

<p align="center">
  <img src="./docs/assets/report-showcase.png" alt="TrimTo audit summary, quality benchmark verification, and CLI output" width="100%" />
</p>

<p align="center">
  <em>Sample report generated locally via <code>trimto demo</code> (14-day synthetic workload: 36,600 calls, $9,552 spend).</em>
</p>

> [!IMPORTANT]
> **Production test (anonymized multi-agent SaaS, `$10k+/mo` LLM spend)**
> - Found mid-run cache drops and short-window cache misses with zero prompt changes.
> - Verified `$1,300–$2,300/mo` in real savings on core workflows while keeping response and conversation quality intact.

---

## What TrimTo Does

As AI agents add more tools and longer contexts, LLM bills grow quickly. TrimTo turns cost reduction into a clear, local workflow:

- **84 built-in audit rules:** Catches real waste across prompt caching, MCP and tool payloads, agent loops, RAG pipelines, multimodal inputs, and model selection.
- **Actionable PDF reports:** Maps production spend directly to modules and code lines, with before-and-after spend ranges and concrete fixes.
- **Real-log replay:** Replays multi-day historical logs locally (offline, no LLM calls) to measure actual cache and TTL savings before you touch production.
- **Conversation quality checks:** Benchmarks prompt, history, and model changes on real business cases so response quality never drops.

---

## Quick Start

Requires **Node.js 22.18+** and one local coding agent CLI (**Claude Code**, **Codex CLI**, or **agy**).

```bash
npm i -g trimto
cd your-ai-repo
trimto
```

> [!TIP]
> Want to preview a full report offline without installing first? Run `npx trimto demo -o trimto-demo.pdf`. It uses built-in sample data and needs no agent CLI or live model calls.

**What happens when you run `trimto`:**
1. Connects to your local agent CLI and wires TrimTo's read-only tools automatically, with no manual config editing.
2. Scans your codebase for LLM callsites and log tables, and creates `.trimto/.gitignore` so local reports stay out of git.
3. Asks once before exporting numeric usage logs. You can approve export, pass a local CSV or JSONL file, or run a code-only scan.
4. Runs the code-and-log audit, replays multi-day cache behavior locally, benchmarks quality on critical cases, and writes one PDF report to `.trimto/reports/`.

**Running cost:** Audit, cache replay, CI checks, and post-deploy comparison run offline with no LLM API cost. Only response quality verification (`trimto bench`) calls live models, capped by `budgetUsd` in `trimto.yaml` (default `$2`, overridable via `--budget`).

---

## How It Works

TrimTo pairs your local coding agent with a deterministic local engine:

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/workflow-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./docs/assets/workflow-light.svg" />
    <img src="./docs/assets/workflow-light.svg" alt="TrimTo 4-stage workflow: Diagnose, Verify, Ship PR-by-PR, Prove in Prod" width="100%" />
  </picture>
</p>

- **Your local coding agent** reads your log schemas, exports numeric traces after you approve, writes minimal code fixes, builds test cases, and opens PRs.
- **TrimTo's local engine** handles AST scanning, token pricing, multi-day cache replay, response quality verification, and post-deploy bill comparison.

---

## How TrimTo Keeps Savings Honest and Safe

### 1. Fix pure waste before touching user experience

Findings are automatically ordered by risk to end users:

- **First:** Zero-risk waste with identical outputs, such as cache drops, duplicate billing, and wasted retries.
- **Next:** Architectural or latency changes, verified with offline cache replay.
- **Last:** Quality-sensitive changes such as model downgrades or history trimming, gated by live benchmarks.

### 2. No guessed savings percentages

- Cleans up duplicate telemetry and excludes fixed-quota subscriptions before running any math.
- Shows current spend honestly on unverified items instead of guessing "save 50%".
- Displays a savings range only when backed by exact math, log replay, or benchmark proof.

### 3. Quality regressions are blocked automatically

- Runs your current setup and candidate fixes side by side on real business conversations via `trimto bench`.
- Checks JSON schemas, required tool calls, and custom business assertions.
- Mark critical workflows as must-pass; any failure blocks the change no matter how cheap it looks.

<details>
<summary>Report tier and accounting code reference</summary>

- **Risk tiers:** `L0` zero user impact, `L1` architecture or latency check, `L2` output quality sensitive (bench required).
- **Accounting basis:** `E` exact arithmetic, `S` multi-day log simulation, `A` unverified spend pool, `B` production-calibrated benchmark.

</details>

---

## What It Catches

TrimTo ships with **84 built-in rules**. Run `trimto rules` to inspect the full list. Coverage spans six areas:

| Area | Examples |
|---|---|
| Prompt caching | Misplaced breakpoints, mid-run cache drops, short-window misses, wrong cache TTLs, unstable tool order |
| Tool and MCP payloads | Oversized tool outputs re-read across steps, MCP double payloads, verbose JSON tables, double serialization |
| Retries and loops | Terminal 4xx retries, stacked retry layers, repeating tool error storms, re-reading unchanged files |
| Agent architecture | Volatile prompt prefixes, too many unused tools, multi-step query chains, long searches polluting main chat |
| RAG and multimodal | High chunk overlap, large unthresholded retrieval, missing reranker, uncached embeddings, high-res vision and video FPS |
| Models and reasoning | Flagship model tiering, high thinking budgets, long history compaction, oversized output caps, search fees |

You can add private repo rules under `.trimto/rules/*.mjs` or contribute built-in rules with `npm run new-rule`. See [CONTRIBUTING.md](./CONTRIBUTING.md).

---

## Commands and CI

| Command | Description |
|---|---|
| `trimto` | Run the full audit, offline cache replay, quality checks, and PDF report |
| `trimto fix` | Apply verified fixes on separate branches and open one PR per fix (never pushes to `main`) |
| `trimto check --base origin/main` | Fast CI cost check (`~2s`, offline); fails on high regressions or `>= 2×` pricier models |
| `trimto compare` | Compare 1–7 days of production logs before and after deploy, adjusted for traffic shifts |
| `trimto rules` | List all active built-in and local plugin rules |

### GitHub Actions PR guard (`~2s`, no LLM calls)

```yaml
name: TrimTo Cost Guard
on: [pull_request]
jobs:
  cost-guard:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - uses: actions/setup-node@v4
        with: { node-version: 22 }
      - run: npx trimto check . --base origin/${{ github.base_ref }} --fail-on high --format markdown
```

<details>
<summary>More flags, standalone CLI usage, and IDE setup</summary>

```bash
# Language, agent, and PR options
trimto --lang zh                                   # Chinese output (default: en)
trimto --agent codex                               # Choose claude | codex | agy
trimto fix 3.1 --draft --base main                 # Open one fix as a Draft PR
trimto --dry-run                                   # Print resolved command and MCP config without launching

# Direct CLI commands (no agent spawned, no LLM calls)
trimto audit . --traces traces.csv --replay .trimto/replays --bench .trimto/runs -o final.pdf
trimto audit . --static -o static-audit.pdf
trimto compare --traces prod-14d.csv --split-at 2026-12-27T12:00:00Z -o post-deploy.pdf

# Install user-scope skills for existing IDE agent sessions (optional)
trimto setup
```

Includes current public pricing for OpenAI, Anthropic, Google Gemini, and DeepSeek. Override custom rates in `~/.config/trimto/prices.json`.

</details>

---

## Supported Stack and Privacy

- **Codebases:** TypeScript, JavaScript (Vercel AI SDK, OpenAI SDK, Anthropic SDK, Google GenAI), and Python (openai, anthropic, google-genai, litellm, langchain, langgraph, pydantic-ai).
- **Logs:** CSV, JSONL, OpenTelemetry, Langfuse, PostHog, Helicone, and Portkey.
- **Privacy:** Runs 100% locally with no cloud backend or telemetry. Never reads `.env` or queries databases without approval. Exports numeric token and latency metrics only, with zero prompt or completion text. Creates `.trimto/.gitignore` automatically and supports `--share` redaction.

## Contributing and License

Rule proposals, bug reports, and PRs are welcome. See [CONTRIBUTING.md](./CONTRIBUTING.md) and the [Rule Proposal Template](./.github/ISSUE_TEMPLATE/rule-proposal.yml).

Licensed under the [Apache-2.0 License](./LICENSE).
