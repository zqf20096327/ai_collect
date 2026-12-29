<div align="center">

<img src="https://raw.githubusercontent.com/herhu/silicon-harness/main/assets/colo-cover-hero.png" alt="Silicon Harness + Colo — KV-Native Local Agent Harness &amp; macOS Dynamic Island" width="100%" />

<h1>Silicon Harness + Colo</h1>

<p><strong>Fast, KV-cache-friendly agent harness for LM Studio Desktop &amp; LM Studio Bionic</strong> — powered by a persistent Pure Rust Tokio daemon and native macOS Dynamic Island HUD.</p>

<p>
  <a href="https://github.com/herhu/silicon-harness/releases/tag/v4.4.0"><img src="https://img.shields.io/badge/release-v4.4.0-2EE8B6?style=flat-square&amp;labelColor=0E1320" alt="Release v4.4.0" /></a>
  <a href="https://lmstudio.ai/hernanhumana/silicon-harness"><img src="https://img.shields.io/badge/LM%20Studio-hernanhumana%2Fsilicon--harness-38BDF8?style=flat-square&amp;labelColor=0E1320" alt="LM Studio Hub" /></a>
  <a href="https://github.com/herhu/silicon-harness/tree/main/rust"><img src="https://img.shields.io/badge/engine-Rust%20Tokio%20daemon-A855F7?style=flat-square&amp;labelColor=0E1320" alt="Rust Engine" /></a>
  <img src="https://img.shields.io/badge/platform-macOS%2014%2B%20%C2%B7%20Linux%20%C2%B7%20Windows-94A3B8?style=flat-square&amp;labelColor=0E1320" alt="Platforms" />
  <a href="https://github.com/herhu/silicon-harness/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-475569?style=flat-square&amp;labelColor=0E1320" alt="MIT License" /></a>
</p>

<p>
  <a href="#live-demo">Live Demo</a> &nbsp;&middot;&nbsp;
  <a href="#benchmarks">Benchmarks</a> &nbsp;&middot;&nbsp;
  <a href="#quick-start">Quick Start</a> &nbsp;&middot;&nbsp;
  <a href="#colo--macos-dynamic-island-hud--pet">Colo HUD</a> &nbsp;&middot;&nbsp;
  <a href="#lm-studio-bionic-integration">Bionic Companion</a> &nbsp;&middot;&nbsp;
  <a href="#slash-commands">Commands</a>
</p>

</div>

> **Zero bloat, 100% local:** 1 runtime dependency (`@lmstudio/sdk`), zero external Swift packages, zero telemetry, zero cloud calls.

| **`15.3×` Faster TTFT** | **`0.83 ms` Shared Memory** | **Native `Colo` HUD &amp; Pet** |
| :--- | :--- | :--- |
| 91.7% smaller bloated context via KV-safe Rust compaction (`6.1×` faster total turns). | Cross-session SQLite FTS5 Sleep Memory shared seamlessly between LM Studio Desktop &amp; Bionic. | Zero-dependency macOS 14+ Dynamic Island, live particle stream, detachable CRT Pet &amp; Bionic `Needs Action` alerts. |

---

## Live Demo

<div align="center">
  <img src="https://raw.githubusercontent.com/herhu/silicon-harness/main/assets/colo-demo-preview.gif" alt="Silicon Harness and Colo live demo in LM Studio" width="100%" />
  <p><sub>Live capture: <code>Hello!</code> &rarr; violet thinking &amp; emerald particle stream &rarr; inline HUD &rarr; expanding all 3 Dynamic Island tabs (<code>HUD</code>, <code>Plans</code>, <code>Project</code>) + detached Colo Pet.</sub></p>
  <p><a href="https://github.com/herhu/silicon-harness/raw/main/assets/colo-demo.mp4">&#9654; Download / Watch 1080p MP4 Demo (714 KB)</a></p>
</div>

---

## Architecture

Everything lives in one self-contained repository (`rust/` + `src/` + `macos/Colo/`):

```text
┌───────────────────┐   predictionLoopHandler   ┌────────────────────────────────────┐
│ LM Studio Desktop │ ────────────────────────► │ silicon-harness plugin (TS bridge) │
└───────────────────┘                           │ /plan /project /explore /sleep     │
         ┆ conversations + server-logs          └─────────────────┬──────────────────┘
         ┆                                                        │ warm NDJSON (--daemon)
         ┆                                                        ▼
┌───────────────────┐     stdio MCP (--mcp)     ┌────────────────────────────────────┐
│ LM Studio Bionic  │ ────────────────────────► │ Rust Engine  (rust/)               │
└───────────────────┘                           │ compaction · tools · FTS5 memory   │
         ┆ ng-sessions.sqlite + server-logs     └─────────────────┬──────────────────┘
         ┆                                                        ▼
         ┆                                      ┌────────────────────────────────────┐
         ┆                                      │ Shared Local State                 │
         ┆                                      │ ~/.silicon-harness/                │
         ┆                                      │ memory.sqlite · live-hud*.json     │
         ┆                                      └─────────────────┬──────────────────┘
         └────────────────────────────────────────────────────────┼──► Colo.app
                                                                       (macOS 14+ HUD & Pet)
```

---

## Benchmarks

### Local Loop Benchmarks (`qwen/qwen4-35b-a3b` Q4_K_M &middot; Apple Silicon Metal)

Head-to-head comparison of an **unharnessed local loop** vs **Silicon Harness** on LM Studio (`127.0.0.1:1234`):

| Benchmark | Baseline (Unharnessed Local Loop) | Silicon Harness | Measured Delta | Winner |
| :--- | ---: | ---: | :--- | :---: |
| **L1: Routine coding turn** (`parsePort`) | `63` tok &middot; `326` think tok &middot; `35.1s` (PASS) | **`63` tok** &middot; **`325` think tok** &middot; **`26.4s`** (PASS, 0 false trips) | **0 overhead &middot; parity** *(warm KV TTFT `0.38s` vs `3.5s`)* | **Parity (PASS)** |
| **L2: 15-round bloated context** (3 giant logs) | `28,100` tok &middot; TTFT `213.0s` &middot; Total `226.5s` | **`2,332` tok** &middot; TTFT **`13.9s`** &middot; Total **`37.3s`** | **91.7% fewer tokens &middot; 15.3× faster TTFT &middot; 6.1× faster total** (exact line 84 fix preserved) | **Silicon Harness** |
| **L3: Loop-prone constraint trap** | `90.7s` &middot; `1,724` think tok | **`20.7s`** &middot; **`352` think tok** | **4.4× faster &middot; 79.6% fewer thinking tokens** (broke &amp; recovered accurately) | **Silicon Harness** |
| **B1: Compaction engine** (155 KB &rarr; 6.3 KB) | `155,334` chars (`38,977` est. tok) | **`6,326` chars** (`1,726` est. tok) | **95.6% smaller** (warm Rust `op:compact` `p50 20.6 ms` / `p95 22.1 ms`) | **Silicon Harness** |
| **B2: Thinking-loop watchdog** (10k-tok loop) | `10,000` tok | **Tripped at `90` tok** (`phrase_repetition`) | **99.1% tokens saved** (`0.88 ms` CPU overhead) | **Silicon Harness** |
| **B3: Hippocampal Sleep Memory** (8 episodes) | `10,660` chars | **`451` chars** (`8/8` recall) | **23.6× compression** (warm SQLite FTS5 `p50 1.4 ms` / `p95 3.7 ms`) | **Silicon Harness** |

### Bionic Companion MCP Benchmark (`silicon-harness --mcp --memory-only`)

| Metric | Measured Result | Notes |
| :--- | :--- | :--- |
| **Cold boot & discovery** | **`13.35 ms`** `initialize` &middot; **`0.19 ms`** `tools/list` | Measured over stdio JSON-RPC 2.0 |
| **Schema overhead (`--memory-only`)** | **`5` zero-overlap tools** | `sh_memory_recall`, `sh_memory_record`, `sh_memory_list`, `sh_memory_sleep`, `sh_plan_save` — zero overlap with Bionic's built-in file/shell tools |
| **Shared SQLite FTS5 recall (25 calls)** | **`0.83 ms` p50 &middot; `0.96 ms` p95 &middot; `6/6` (100%)** | Shared `~/.silicon-harness/memory.sqlite` (WAL + `busy_timeout = 3000 ms`) |
| **Dual-app HUD isolation** | **`live-hud-bionic.json` only** | `live-hud.json` untouched — zero contention when LM Studio &amp; Bionic are both open |

*Measured against an unharnessed local LM Studio API loop on `qwen/qwen4-35b-a3b` (not Bionic's closed-source UI). Pairing Bionic with `silicon-harness --mcp --memory-only` adds `0.83 ms` shared SQLite FTS5 memory and the `Colo` HUD without duplicating Bionic's built-in tools. Compaction latency reflects a 52 KB capped transcript (`p50 20.6 ms`). Warm KV prefix reuse depends on LM Studio / `llama.cpp` slot retention.*

---

## Quick Start

**All-in-one package — no second repo, no Rust/Cargo required.**

### 1. Install the LM Studio Plugin *(Auto-installs Rust Engine)*
Search **`hernanhumana/silicon-harness`** in LM Studio Plugins, or run:

```bash
lms get hernanhumana/silicon-harness
```

Enable it and start chatting. On **macOS &amp; Linux**, the plugin automatically downloads the **SHA-256 verified prebuilt Rust binary** (`silicon-harness-macos-arm64`, `macos-x86_64`, or `linux-x86_64`) from GitHub Releases into `~/.silicon-harness/bin/silicon-harness` on first run (`autoDownloadRustEngine`, default `true`).

*(Prefer manual install or building from source right inside this repo?)*

```bash
bash scripts/install-rust-engine.sh                 # download prebuilt (zero Cargo)
bash scripts/install-rust-engine.sh --from-source   # compile rust/ locally with Cargo
```

### 2. Install Colo on macOS 14+ *(Optional)*
Inside any LM Studio chat:

```text
/colo install
```

Or from Terminal (zero `sudo` — compiles &amp; ad-hoc signs locally in ~4s with zero Gatekeeper quarantine popup):

```bash
bash macos/Colo/install.sh
```

*(Pass `--system` to install to `/Applications/Colo.app` instead of `~/Applications/Colo.app`. Upgrading from older builds automatically removes &amp; unregisters `SiliconNotch.app` so Spotlight shows only `Colo`.)*

### 3. Connect LM Studio Bionic *(Optional)*
Automatically installs the prebuilt Rust binary (if missing) + all 5 global `@` skills:

```bash
bash scripts/install-bionic-mcp.sh
```

---

## Colo — macOS Dynamic Island HUD &amp; Pet

<div align="center">
  <img src="https://raw.githubusercontent.com/herhu/silicon-harness/main/assets/colo-showcase-strip.png" alt="Colo states: detached Agent Pet, Working particle stream, and Expanded 3-tab HUD" width="100%" />
</div>

A lightweight native SwiftUI accessory app (`0` external dependencies) that lives cleanly in the MacBook camera notch (or top-center pill on non-notched displays) across **both LM Studio and Bionic**:

- **Dual-host lifecycle (`Follow LM Studio & Bionic`):**
  - Auto-launches in the background (`open -g`) when LM Studio loads `silicon-harness` (`autoLaunchNotch`, default `true`). First install is always explicit via `/colo install` or `install.sh`.
  - Watches both `ai.elementlabs.lmstudio` and `ai.elementlabs.bionic` — only auto-quits when **both** apps are closed. Toggle anytime from the menu-bar CPU icon.
  - Built-in single-instance guard prevents duplicate stacked notches.
- **Live telemetry, particle stream & detachable CRT Pet:**
  - Shows active host pill (**`LMS`** or **`BIONIC`**), mode badge (`FAST`, `DEEP`, `EXPLORE`, `PLAN`, `SLEEP`), context bar (`%` and tokens), KV reuse (`f_keep`), TTFT, `tok/s`, consolidated/pending memory count, and rotating state-colored status verbs.
  - Detach the **16×16 CRT Colo Pet** (`4 fps`, `~0% CPU`, 9 live states) anywhere on screen with a floating context pill and hover action dock (`Explore`, `Sleep`, `Dock`).
- **Live Bionic `Needs Action` CTA (`<= 1s`, zero extra processes while idle):**
  - Reads Bionic's SQLite `elicitationRequest` / `elicitationResponse` stream to detect permission prompts, shell approvals, and agent questions immediately.
  - Triggers a magenta-violet **`!`** alert with rotating CTA verbs (`Action!`, `Approve?`, `Your turn!`), a one-shot audio cue when Bionic isn't frontmost, and a clickable **`Open Bionic ↗`** banner.
- **3-tab Dynamic Island hub (hover to expand):**
  - **`HUD`:** Live metrics + host-adaptive quick actions — Desktop (`/sleep`, `/plan`, `/explore`, `/compact`, `/rescue`) or Bionic (`@sleep`, `@plan`, `@explore`, `@learn`, `Open ↗`) — with optional Accessibility **Auto-Send** (`⌘V` + `Return`).
  - **`Plans`:** Scrollable list of saved plans (Latest / All, newest/oldest sort) that open natively in your default Markdown app.
  - **`Project`:** `+ Add Project` folder picker with per-chat isolation, auto-sorted recent list, sandbox badge, `AGENTS.md` / skills indicator, 1-click **Unbind (`×`)**, and open in Finder/Terminal.

---

## LM Studio Bionic Integration

> **Companion, not replacement:** Bionic always runs its own built-in agent loop, system prompt, context manager, and file/terminal tools (`predictionLoopHandler` plugins are LM Studio Desktop only). Use Silicon Harness with Bionic for the **zero-overlap wins** — and pass **`--memory-only`** so you don't expose duplicate shell/file tools or trigger duplicate MCP servers.

| Capability | **LM Studio Desktop** (`silicon-harness` plugin) | **LM Studio Bionic** (`--mcp --memory-only` + Colo) |
| :--- | :---: | :---: |
| **Compaction (`15.3×` TTFT / `6.1×` total)** | Full control | Bionic manages its own context |
| **Thinking-Loop Breaker (`4.4×` faster)** | Full control | Bionic owns the stream |
| **Slash commands (`/plan`, `/explore`, `/rescue`, `/sleep`)** | Full control | Bionic owns slash UI |
| **Shared SQLite FTS5 Memory (`0.83 ms` recall)** | Automatic + `/sleep` | Via `sh_memory_*` MCP |
| **`Colo` Dynamic Island HUD &amp; Pet** | Full telemetry | Live `BIONIC` mode + manual `LMS ↔ BIONIC` switch |
| **Saved Plans (`Plans` tab) &amp; Skills** | Shared (`AGENTS.md` + `/plan`) | Shared (`sh_plan_save` + 5 global `@` skills) |

### What You Get in Bionic
1. **Shared Rust MCP Companion (`silicon-harness --mcp --memory-only`):**
   - Exposes **5 zero-overlap companion tools** (`sh_memory_recall`, `sh_memory_record`, `sh_memory_list`, `sh_memory_sleep`, `sh_plan_save`) over stdio JSON-RPC 2.0 (`p50 0.83 ms` recall). Decisions and dead-ends saved in LM Studio appear in Bionic and vice versa via `~/.silicon-harness/memory.sqlite` (SQLite WAL, `busy_timeout = 3000 ms`), and `@plan` writes live to **Colo's `Plans` tab**.
   - **Auto Episode Sync (`--sync-bionic-sleep`):** Colo periodically runs the pure-Rust read-only SQLite ingester when Bionic is idle (`>= 60s` throttle, 0 GPU VRAM) to buffer completed Bionic turns into `episodes` and light up live **`X mem · Y pend`** counts.
   - Emits live tool telemetry strictly to `~/.silicon-harness/live-hud-bionic.json` so `Colo` never collides with LM Studio Desktop's `live-hud.json`.
2. **5 Global Bionic Skills (`~/.lmstudio/skills/`):**
   - Installs **`@silicon-harness`**, **`@explore`** (incl. `fuse 1+2`), **`@plan`** (synced live to Colo), **`@learn`**, and **`@sleep`** into `~/.lmstudio/skills/<name>/SKILL.md` (active across every Bionic project with zero Settings toggles — type `@` to trigger), mirrored to `~/.agents/skills/` for cross-harness compatibility.
3. **Zero-Contention Dual-Host Monitoring:**
   - Click the **`LMS ↔ BIONIC`** pill in Colo's header (or menu bar → **Switch Host**) to switch manually with zero-spawn `mtime`-gated idle polling.

### 2-Step Bionic Setup
1. **Install the Rust binary (if missing) + all 5 global companion skills:**
   ```bash
   bash scripts/install-bionic-mcp.sh
   ```
2. **Connect in Bionic (`Settings → MCP → + Add custom MCP`):**
   - **Name:** `silicon-harness`
   - **Command:** `~/.silicon-harness/bin/silicon-harness` *(use the full path printed by `install-bionic-mcp.sh`)*
   - **Arguments:** `--mcp --memory-only`

*(Omit `--memory-only` only for bare MCP clients that lack built-in shell/file tools — full `--mcp` exposes all 10 tools including `sh_exec`, `sh_job`, `sh_read`, `sh_grep`, and `sh_edit`.)*

---

## Sandboxed `/project` Workspaces

Bind a real project folder via **Colo → `Project` → `+ Add Project`** or `/project`:

- **Per-chat isolation (no cross-chat bleed):** Bindings stay strictly scoped to the chat they belong to. New chats never inherit another session's project; adding a project from Colo creates a clean one-shot handoff to your next prompt, and you can detach anytime with 1-click **Unbind (`×`)**.
- **Overrides LM Studio's default temp dir:** Bound tools default to your project root instead of `~/.lmstudio/working-directories/<id>`.
- **Write confinement:** `sh_edit` and `sh_fs` realpath-check every write against the project root (blocks `../` and symlink escapes).
- **Project kit (`/project init` or `/project new <name>`):** Scaffolds `AGENTS.md`, `.silicon/skills/`, `.silicon/plans/`, and `.git/` (if absent).
- **Plan mirroring & git undo:** Every `/plan` mirrors into `<project>/.silicon/plans/`; `/project undo` reverts uncommitted edits cleanly via git.
- **Unbound-project nudge:** When coding without a bound project, Silicon Harness shows a concise tip pointing to `+ Add Project` or `/project new <name>`.

---

## Core Capabilities

1. **Adaptive Thinking Budget & Loop Breaker:**
   - Routes short mechanical steps (`continue`, `yes`, `/fast`, approved-plan steps) to `FAST` (`384` tok cap) while giving code-authoring and deep-analysis prompts the full configured budget.
   - Cumulative character-based fallback token tracking prevents short-chunk overcounting.
   - Breaks phrase repetition, dithering spirals, and runaway `<think>` caps mid-stream and recovers with strict `user → assistant → user` alternation.
2. **Inline KV Protection & MCP Resilience:**
   - Caps oversized single tool dumps at **16 KB** (head + tail preserved) before they bloat the next round's KV cache.
   - Redacts accidental secrets (API keys, PATs, PEMs, DB URIs) from tool outputs before model context.
   - Catches MCP `-32001` timeouts and identical tool-call loops cleanly so turns remain recoverable.
3. **Sleep-Phase Memory Consolidation (`/sleep` & `/memory`):**
   - Records compact episode deltas asynchronously after each turn into `~/.silicon-harness/memory.sqlite`.
   - Distills `[FACT]`, `[DECISION]`, and `[DEAD-END]` items during idle (`≥ 10 min`, instant cancel on new user message) or on `/sleep`, with live file-`mtime` auto-invalidation.
4. **Honest `/status` Context Breakdown:**
   - Reports exact message tokens (`msg tok`) + estimated active tool JSON-schema overhead, and shows LM Studio's saved UI ring `%` (including stripped `<think>` tokens) alongside when they differ by `>= 3%` — without overwriting `Colo`'s full-context gauge.

---

## Native Rust Workspace Tools

Enabled by default (`Native Rust Workspace Tools = true`). Runs over one warm persistent Tokio daemon (`silicon-harness --daemon`, or `silicon-harness --mcp` in Bionic) with 16 KB inline head+tail cap and secret redaction:

| Tool | LM Studio | Bionic `--mcp` | What It Does |
| :--- | :---: | :---: | :--- |
| **`sh_exec`** | ✓ | full only | Process-group isolated shell execution (12-pattern safety floor; auto-backgrounds past `20s` into a `job_id`). |
| **`sh_job`** | ✓ | full only | `list` / `status` / `tail` / `kill` (entire PGID) for background jobs. `kill` blocked in read-only `/plan`. |
| **`sh_read`** | ✓ | full only | Streaming line-range file reader (safe on multi-GB files) &amp; directory lister. |
| **`sh_grep`** | ✓ | full only | Multi-core `.gitignore`-aware regex search. |
| **`sh_edit`** | ✓ | full only | 9-stage **FuzzyCascade** code editor or atomic file write (sandboxed when `/project` is bound). |
| **`sh_fs`** | ✓ | — | Safe `mkdir` / `move` / `copy` / `delete` with root protection (sandboxed when `/project` is bound). |
| **`sh_skill`** | ✓ | — | On-demand bounded (16 KB) loader for `.silicon/skills/` and `.agents/skills/*/SKILL.md`. |
| **`sh_memory_recall`** | auto | `--memory-only` | Fast SQLite FTS5 cross-session recall (`p50 ~0.83 ms` over MCP). |
| **`sh_memory_record`** | auto (`/sleep`) | `--memory-only` | Saves a durable `fact` / `decision` / `dead_end` (optional `file_path` for `mtime` invalidation). |
| **`sh_memory_list`** | `/memory` | `--memory-only` | Lists active consolidated memories for a scope/workspace. |
| **`sh_memory_sleep`** | `/sleep` | `--memory-only` | Consolidates pending episodes into durable memories directly from Bionic or Desktop. |
| **`sh_plan_save`** | `/plan` | `--memory-only` | Saves Markdown plans live to `~/.silicon-harness/plans/` so they appear instantly in Colo's `Plans` tab. |

*In Bionic, pass `--mcp --memory-only` to expose only the **5 zero-overlap companion tools** (`sh_memory_recall`, `sh_memory_record`, `sh_memory_list`, `sh_memory_sleep`, `sh_plan_save`).*

---

## Slash Commands

| Command | Description |
| :--- | :--- |
| `/plan <goal>` | Read-only planning mode (blocks mutating tools, `sh_job kill`, `.env`/`.ssh`, and workspace escapes). |
| `/plan approve` / `/approve` | Unlock execution tools and pin the plan. |
| `/plan show \| clear` | View or clear the current chat's plan. |
| `/project [path \| new name \| init \| undo \| clear]` | Bind (per-chat), scaffold (`AGENTS.md`, `.silicon/`, `.git/`), undo, or clear a sandboxed coding project. |
| `/colo [open \| install \| quit \| status]` | Open, compile &amp; install, stop, or inspect the macOS `Colo` Dynamic Island HUD (`/notch` alias). |
| `/explore <topic>` | Latent Synthesis: auto-applies `T=0.92 · Min-P 0.04 · XTC 0.35` (no preset switch). |
| `/explore --deep <topic>` | 2-pass Diverge (`T=1.0 · XTC 0.50`) &rarr; Converge (`T=0.30 · XTC off`) on shared KV prefix. |
| `/explore fuse 1+2` | Collide two prior winners into one concrete prototype spec ready for `/plan`. |
| `/sleep` | Consolidate pending episodes into durable memories right now (auto at 10m idle by default). |
| `/memory [list \| forget <id> \| clear]` | Inspect, delete, or clear consolidated memories. |
| `/scope [name \| unpin]` | Inspect or pin an explicit scope ID across restarts. |
| `/learn [--global] <rule>` | Save a rule immediately (0 LLM calls). |
| `/learn` | Auto-extract rules &amp; skills for review (`/learn save`). |
| `/learn list \| remove \| clear \| mute-global \| unmute-global` | Manage scoped and global memory. |
| `/skill <name \| list>` | Load a learned skill body into the turn. |
| `/compact [--deep]` | Compact context (0-LLM prune or deep summary). |
| `/rescue [--deep]` | Write a fresh low-context LM Studio session file. |
| `/fast <prompt>` / `/deep <prompt>` | Force `384`-tok fast cap or full thinking ceiling for this turn. |
| `/status` / `/help` | Show live engine, workspace/project, context breakdown (`msg tok` + LM Studio ring comparison), or command list. |

---

## LM Studio Model Presets

Three tuned presets in [`presets/`](https://github.com/herhu/silicon-harness/tree/main/presets) (64K context, Flash Attention, `q8_0` KV quantization):

| Preset | When to Use | Key Sampling &amp; Thinking Settings |
| :--- | :--- | :--- |
| **`Silicon-Qwen-FastNoThink`** | Fast execution, tool loops, quick commands (lowest TTFT) | `Temp 0.35`, `Min-P 0.05`, `Thinking OFF` |
| **`Silicon-Qwen-AntiLoop`** | Everyday coding, `/plan`, debugging &amp; reverse engineering | `Temp 0.60`, `Min-P 0.05`, `Presence 1.2`, `Thinking 1536 tok` |
| **`Silicon-Qwen-Diverge`** | Optional preset for long freeform brainstorming | `Temp 0.92`, `Min-P 0.04`, `Presence 0.65`, `Thinking 4096 tok` |

Import via **Model Parameters (`⚙️`) &rarr; Preset &rarr; Import Preset**. Normal turns never override your chosen sampling preset.

---

<details>
<summary><strong>Privacy, Local Storage &amp; Known Limitations</strong></summary>

<br />

- **All local, zero telemetry:** Everything stays under `~/.silicon-harness/` (`memory.sqlite`, `live-hud.json`, `live-hud-bionic.json`, `hud-sessions.json`, `plans/`, `rules/`, `skills/`, `active-project.json`, `projects.json`).
- **Known limitations:**
  - `sh_edit` and `sh_fs` enforce realpath write sandboxing; `sh_exec` defaults `cwd` to your project root but is **not** an OS-level shell sandbox.
  - `/plan` read-only filtering is allowlist/name + argument guarded; external MCP tools with arbitrary side effects should be audited before allowlisting in `planAllowedMcpTools`.
  - Log-derived KV `f_keep` and `tok/s` values are approximate when multiple chats/models run concurrently.
  - On **macOS**, `Colo` requires macOS 14+ and Xcode Command Line Tools (`swiftc`) for local `/colo install` compilation. On Windows/Linux, use the built-in **Bottom HUD Footer Card** (`showBottomHudCard = true`).
  - **Uninstall:** Disable/remove the plugin in LM Studio, quit &amp; remove `~/Applications/Colo.app`, remove the custom MCP server in Bionic if configured, and optionally delete `~/.silicon-harness/`.

</details>

<details>
<summary><strong>Development, CI &amp; Releases</strong></summary>

<br />

```bash
npm ci
npm run typecheck
npm test
```

- **Local macOS Colo build:** `bash macos/Colo/build.sh` (add `--universal` for `arm64` + `x86_64`).
- **CI:** Every push/PR to `main` builds &amp; tests `rust/` (`cargo test` + `cargo build --release`), runs `typecheck` + TS/daemon tests on `ubuntu-24.04` &amp; `macos-15`, and verifies `Colo.app` compiles on `macos-15`.
- **Releases:** Pushing a `v*` tag triggers `.github/workflows/release.yml` to build &amp; attach prebuilt Rust binaries (`silicon-harness-macos-arm64.tar.gz`, `silicon-harness-macos-x86_64.tar.gz`, `silicon-harness-linux-x86_64.tar.gz`), universal `Colo-macOS.zip`, and unified `SHA256SUMS.txt`.

</details>

---

<div align="center">
  <p><sub>Released under the <a href="https://github.com/herhu/silicon-harness/blob/main/LICENSE">MIT License</a> &middot; Built for fast, private local AI on Apple Silicon &amp; beyond.</sub></p>
</div>
