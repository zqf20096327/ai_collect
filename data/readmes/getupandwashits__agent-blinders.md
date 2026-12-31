# agent-blinders

**English** | [简体中文](README.zh-CN.md) | [GitCode Mirror](https://gitcode.com/getupandwashits/agent-blinders)

> **Like blinders on a donkey — give each agent less context so it breaks out of local optima. Minimal · Long-Horizon Anti-Degradation & Anti-Amnesia · Concurrent Collaboration.**

> [!WARNING]
> **Pre-1.0 Agile Development (`0.x`) — No Backward Compatibility**: CLI flags, JSON schemas, internal module paths, and config keys may break cleanly between minor releases rather than carrying legacy shims.

On multi-round engineering and RSI tasks, a single agent hits context degradation, cross-turn amnesia, and concurrency limits: once tests turn green, stale chat anchors it in a **local optimum**, patching a suboptimal design instead of rethinking it. Built on **T3 Code** native primitives, `agent-blinders` isolates context by role over a unidirectional `backbone/` + `workflow/` kernel: it dispatches unanchored **adversarial research** to challenge the current direction, runs `1–8` isolated `git worktree` lanes over an evergreen `main` (with cross-repo coordination), and gates merges with cross-family **cold audits**. Generation handoffs drop redundant chat while keeping version-bound experiment logs (`lineage` v2), single-topic ADRs written in fresh context, and local upstream code/paper archives (`refs/` & `refs/sources/`).

## How It Works

![agent-blinders architecture](docs/architecture.svg)

1. **Keep `main` clean** — Hooks block direct root edits outside designated docs, keeping `main` releasable as a clean base for parallel branches.
2. **Fan out in parallel worktrees** — T3 Code spawns `1–8` isolated `git worktree` lanes via `runOnWorktreeCreate`, zero-copy symlinks `.venv` and `refs/` (including immutable `refs/sources/`), and registers path locks (`claim --mode explore|promote`) with task contracts (`--hypothesis`, `--criteria`) and pre-dedup `matched_rules`.
3. **Cold cross-family audit** — Exclude author chat and route `git diff`, matched `.agents/rules/*.md` (`matched_rules`), `audit_context_cmds` probe outputs, task contract, and gate receipt to another model family; the auditor stamps a 3-gate JSON receipt directly via `--auditor auto` (T3 SQLite identity check), bound to exact code fingerprints with semantic rebase attestation (`inheritance_blocked_by` diagnostics).
4. **Verify and merge atomically** — Run the repo gate to fast-forward single wins or fold waves via `land --batch` (`O(1)` gate, Bors bisection, fail-closed `batch_composition` VSA), or `drop` lanes into the read-only `lineage` v2 ledger (9-enum outcomes, `touched_files`, `<= 8 KiB` `metrics`, and retry-only `last_place_recall`); retry (`max_gate_retries`), review, and stall circuit breakers stop loops.
5. **Rotate with a JSON baton and fresh-context consolidation** — Hand off heavy context via a strict `<= 4 KiB` JSON baton; Gen N+1 enforces external research (`research-stamp`/`research-waive` gate, archiving `refs/sources/`) alongside fresh-context cleanup and single-topic ADRs.

## Quick Start

**Requirements**: **T3 Code** (`delegate_task`, `runOnWorktreeCreate`, Antigravity / Codex / Claude Code routing, live thread state, `t3_thread_*` handoffs), `Python >= 3.12`, `git`, and [`uv`](https://docs.astral.sh/uv/).

1. **Let your agent install and configure it** — Open your repo in T3 Code and send one sentence (triggers the bundled `agent-blinders-init` skill):

   > *"Install and configure `https://github.com/getupandwashits/agent-blinders` for this machine and repository."*

   The agent installs the CLI via `uv tool install agent-blinders`, probes live T3 providers and repo checks, confirms preferences in one Q&A, writes `.blinders.json`, syncs all 7 global skills (`agent-blinders`, `-init`, `-research`, `-slim`, `adr-authoring`, `skill-authoring`, `tech-writing`) and runtime hooks (**Antigravity** & **Codex** `~/.codex/hooks.json`), and verifies health. Author's reference pairing: `gemini-4-neon` (`high`) for mainline/workers/research + Codex `gpt-6.3-astra` (`medium`) for cross-family cold audit.

2. **State goals and acceptance criteria (global vs. project directives)** — Describe what to build and what "done" means. Standing instructions split into two scopes merged on every `SessionStart` / handoff:
   - **Global directive** (`blinders relay directive --global`): shared across all managed repos on the machine (engineering standards, shared hardware limits, reporting preferences).
   - **Project directive** (`blinders relay directive <repo>`): scoped to one repo (milestone goals, accuracy/performance thresholds, phase boundaries).

   The mainline agent drives the `blinders` **Agent-First CLI** (`blinders ... --json`, isolated venv) — factual `next`, `claim --mode explore|promote`, `lineage` v2 (`--code-fingerprint`/`--parent-sha`), and read-only `blinders usage` (5-role & KV-cache `cache_hit_rate` telemetry) — to orchestrate worktrees, cold audits, verified merges, and handoffs, pausing at milestones or when human sign-off is needed.

## In Practice: `inferd` × `hetero-pd`

- **Complementary two-repo collaboration (`blinders coop`)** — `inferd` (C++/CUDA LLM engine on RTX 5060 Ti, 13+ gens, 180+ landed branches) builds CUDA kernels and serving protocol, while `hetero-pd` (RTX 5060 Ti Prefill + Mac MLX Decode over 5GbE KV transport, 20+ gens, 160+ landed branches) consumes `inferd` for cross-machine E2E testing. Both mainlines rotate independently while sharing hardware and slots via `blinders coop` fenced leases (`lease renew --fencing-token` + TTL/PID liveness), durable `open_items`, slot reallocation, and events (`E2E_WINDOW_OPEN` -> `E2E_RESULT` -> `E2E_WINDOW_CLOSE`).
- **Repo-custom rules and read-only AST/ABI probes** — Both repos put domain invariants in path-routed `.agents/rules/*.md` and `audit_context_cmds` probes: `inferd` scans CUDA 32-bit index narrowing, `dim3` bounds, and async stream/event lifecycles; `hetero-pd` parses Python AST and C headers to verify `Hkv1EngineC*` ABI alignment, CUDA pointer aliasing, and false-green traps (swallowed exceptions or hardcoded `passed=True`). Without author chat, cross-family audit caught P1 bugs missed by local tests (FP16 MMA cancellation error, partial pinned-memory falling back to contiguous `cudaMemcpyAsync`, silent CLI/RPC override disablement).
- **Recursive self-improvement & anti-degradation loop (RSI)** — Evaluators stay locked under `immutable_eval_paths` alongside the 6-language tree-sitter AST test-weakening detector. Accuracy gates lane eligibility, `land_gate_cmd` runs merge regression, failed attempts log via `drop` into `lineage`, and `blinders metrics` tracks land and first-round audit pass rates to refine rules, probes, and skills.

## Practical Tips

- **One repo = one T3 project, one mainline per project** — Keep one mainline thread per repository; use T3 Code Side Chat for ad-hoc questions, design debates, and status checks, and fan out concurrent edits via `delegate_task(isolation="worktree")` instead of opening competing mainline threads.
- **Turn recurring failure modes into repo assets** — Put module invariants in path-routed `.agents/rules/*.md`, encode ABI/numeric/false-green checks missed by `git diff` as read-only probes in `audit_context_cmds`, and capture fixed workflows in `.agents/skills/`.
- **Split directives and lock evaluators** — Keep cross-repo rules in the global directive and repo targets in the project directive; lock evaluators with `immutable_eval_paths`, gate lanes on real metrics, and log rejected ideas via `drop` in `lineage`.

## Documentation

- [Architecture & CLI/Config Reference](docs/architecture.md) ([简体中文](docs/architecture.zh-CN.md))
- [Module Map](docs/module-map.md)
- [Architecture Decision Records (ADR-0001–0019)](docs/adr/README.md)
- [Config Examples](examples/README.md)
- [Changelog](CHANGELOG.md)

## License

Licensed under the **Apache License 2.0** (`SPDX-License-Identifier: Apache-2.0`). See [LICENSE](LICENSE).
