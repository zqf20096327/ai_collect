<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/saipen-wordmark-dark.png">
  <img src="assets/saipen-wordmark-light.png" alt="SAIPEN" width="480">
</picture>

# AI does the thinking. SAIPEN remembers.

**A small, local memory and continuity toolkit for AI coding agents.**

[![Rust](https://img.shields.io/badge/Rust-1.89%2B-D4B86A?style=flat-square&logo=rust&logoColor=white)](Cargo.toml) [![dependencies](https://img.shields.io/badge/dependencies-0-D4B86A?style=flat-square)](Cargo.lock) [![license](https://img.shields.io/badge/license-MIT-D4B86A?style=flat-square)](LICENSE)

### 🌍 Read in your language

**English** · [Eesti](docs/readme/et.md) · [Русский](docs/readme/ru.md) · [Дедовский](docs/readme/ru-ded.md) · [Українська](docs/readme/uk.md) · [日本語](docs/readme/ja.md) · [简体中文](docs/readme/zh-Hans.md) · [繁體中文](docs/readme/zh-Hant.md) · [Español](docs/readme/es.md) · [Français](docs/readme/fr.md) · [Deutsch](docs/readme/de.md) · [Português (Brasil)](docs/readme/pt-BR.md) · [Italiano](docs/readme/it.md) · [한국어](docs/readme/ko.md) · [العربية](docs/readme/ar.md) · [हिन्दी](docs/readme/hi.md) · [Türkçe](docs/readme/tr.md) · [Polski](docs/readme/pl.md) · [Bahasa Indonesia](docs/readme/id.md) · [Tiếng Việt](docs/readme/vi.md) · [Nederlands](docs/readme/nl.md)

[Quick start](#quick-start) · [How it works](#how-it-works) · [Claude Code & other hosts](#connect-your-agent) · [Technical reference](README.reference.md)
</div>

---

Ever reopened an AI coding session and discovered that your agent forgot the goal, the constraints, or what it was doing? Or watched it announce “done” when the tests hadn't run on the current code?

**SAIPEN helps your agent pick up where it left off.** No new AI model, database, or background service. Just a small Rust CLI and readable Markdown in your project.

## How it works

| Problem | What SAIPEN keeps |
| --- | --- |
| The agent forgets the assignment | Your original goal and acceptance criteria |
| A session ends or the context is compacted | A checkpoint: what is done and what comes next |
| Useful lessons get lost | Searchable project memory, recalled when needed |
| The agent says “done” too early | Check results tied to the current file tree |

**You set the goal. The agent chooses how to work. SAIPEN keeps the thread.**

## Quick start

**Windows:** download and start [**SAIPEN-Setup.exe**](https://github.com/vacterro/saipen/releases/latest/download/SAIPEN-Setup.exe). It needs no administrator rights. Then open a terminal in your project folder and type `saipen init --claude` (or `--codex`). To remove it, use Windows Settings → Apps → SAIPEN; your project memory stays. The file has no paid signature: if Windows asks, press **More info**, then **Run anyway**.

**From source, on any system:** you need [Rust 1.89 or newer](https://rustup.rs/) and Git. Then:

```sh
git clone https://github.com/vacterro/saipen.git
cd saipen
cargo install --path . --locked
```

> [!NOTE]
> **Windows:** Rust's default toolchain links with the Visual Studio C++ Build Tools. Without them `cargo install` stops with `linker link.exe not found`. Install the Build Tools (the "Desktop development with C++" workload), or use Rust's self-contained GNU toolchain instead:
> `rustup toolchain install stable-x86_64-pc-windows-gnu --profile minimal` and then `cargo +stable-x86_64-pc-windows-gnu install --path . --locked`

If you have a prepared Windows x64 release archive, unzip it, verify its `SHA256SUMS`, and use the bundled `saipen.exe` (or copy it to a stable path such as `~/.saipen/bin/saipen.exe`). The [technical reference](README.reference.md#install-and-verify) covers release archives, upgrade and uninstall.

In your own project directory (replace the example goal with your own):

```sh
saipen init
saipen goal set "Improve the parser" --accept "all fixtures pass"
```

After installing, switch to your own project before running `saipen init`. If you already have another SAIPEN generation on your PATH, use the exact new executable path instead.

Put your project's real check commands in `.saipen/checks`, one per line (for example `cargo test` in a Rust project). Then run:

```sh
saipen check
saipen goal done --met 1="30 of 30 fixtures"
saipen
```

`goal done` normally requires current-tree evidence. A failed, stale, or invalid check is not a pass. Each `--accept` criterion is answered by its number with `--met`. The [technical reference](README.reference.md#use) explains the ad-hoc checks, explicit evidence and override exceptions.

To **upgrade**, run `cargo install --path . --locked --force` from the new source, or replace the stable binary the hooks call (such as `~/.saipen/bin/saipen.exe`) with the new release binary. Your `.saipen/` store, `~/.saipen/style.md` and journal stay in place. To **uninstall**, remove the binary (`cargo uninstall saipen` or delete the stable copy) and remove the seven `saipen ... hook claude` entries (SessionStart, Stop, UserPromptSubmit, SubagentStart, PreCompact, PostCompact, PreToolUse) from each project's `.claude/settings.local.json` (and from `~/.claude/settings.json` if you put any there), and the four `saipen ... hook codex` entries (SessionStart, UserPromptSubmit, Stop, SubagentStart) from `.codex/config.toml` where you installed them; your project memory stays. The [technical reference](README.reference.md#upgrade-and-uninstall) covers both.

## Connect your agent

**Claude Code:** from a stable installed binary, run `saipen init --claude` in the project. In chat, type `cc <your task>` to capture a goal, or just `cc` to resume after restarting or clearing the session. A bare `cc` (or `cc all`, `/goal cc`) makes `saipen brief` the mandatory first action: it is compact, current, and shows the next unfinished task first; `saipen json` is reserved for machine integrations and explicit detailed inspection. The agent then picks the next unfinished task and carries it to the end; communication style applies only to the user-facing reply, and with nothing left to do it answers `IDLE`. SAIPEN's hooks provide the brief, encourage continued progress within the active host session, and carry [findings not saved yet](README.reference.md#context-compaction) over a context compaction.

**Codex (CLI 0.179.0):** from the same stable installed binary, run `saipen init --codex` in the project. It writes `[[hooks.SessionStart]]`, `[[hooks.UserPromptSubmit]]`, `[[hooks.Stop]]` and `[[hooks.SubagentStart]]` command handlers into `.codex/config.toml` (`command` for POSIX shells, `command_windows` for PowerShell) calling `<path> hook codex`. Codex reads project config for trusted repositories and asks you to review new hooks once at startup; `codex exec --dangerously-bypass-hook-trust` runs them without the persisted approval for one invocation. Codex 0.179.0 speaks the same hook JSON dialect as Claude Code, so the same adapter answers both hosts.

**OpenCode, Gemini, FreeBuff and other hosts:** run `saipen brief` at session start (plain `saipen` defaults to it) and provide its output to the model; on `cc`, `cc all`, `/goal cc` and every recovery, `saipen brief` is the first action, never `saipen json`. For programmatic integration, use `saipen json` ([schema and interface](docs/INTERFACE.md)).

**SAIPEN FIRST (all hosts):** [saipen/POLICY.md](saipen/POLICY.md) is the single canonical policy block. `saipen policy` prints it; `saipen policy install --global` installs or updates it in every host instruction file in your home (replacing older `SAIPEN0` blocks, repairing damaged, nested or duplicate markers, preserving all other text, and merging concurrent external edits — revalidating before every swap, restoring and retrying a differing edit, and keeping an unrecoverable original as a recovery sidecar); `saipen policy check --global` reports drift with exit 1. The policy makes SAIPEN the primary, vendor-independent source of project memory and state, requires every important result to be persisted immediately and verified by read-back, keeps vendor memory secondary, hands the brief and handback rules to subagents, and stages results durably if SAIPEN is unreachable.

**Working with other agents:** send and claim Markdown handoffs through `audit/ingest/`. See the [handoff guide](docs/HANDOFF.md).

## Your project stays yours

The goal, checkpoint and memory are readable files under `.saipen/`. SAIPEN stores check results there as well. It is not a model or a background worker; work stops when the host session ends. Checks only prove what their commands actually tested. Project memory does not guarantee that the model will interpret every requirement correctly.

## Why a new 0.0.1?

This is a new, intentionally small Rust generation, not a downgrade of 8.x. No external Rust dependencies, no mandatory phases or crews. The previous generation is [archived](https://github.com/vacterro/saipen/tree/archive/saipen-8.1.3-public). Its 8.x `.saipen/` (unmarked) stays untouched until you run `saipen migrate`, which parks it inside the canonical `.saipen/` as `.saipen/legacy-8x/`. Read the [migration guide](docs/MIGRATION.md) before switching an existing installation.

To disable 0.x without losing knowledge, rename `.saipen/` to `.saipen-off/`. **Do not delete your memory.**

## See the evidence, not just the promises

The [benchmark](docs/BENCHMARK.md) documents startup, hooks, concurrency and a small interrupted-session pilot, including limitations. This is early-stage software, not a guarantee of better results for every task or model.

## Explore, contribute, make it better

[Technical reference (EN)](README.reference.md) · [Interface (EN)](docs/INTERFACE.md) · [Handoffs (EN)](docs/HANDOFF.md) · [Benchmark (EN)](docs/BENCHMARK.md) · [Migration (EN)](docs/MIGRATION.md) · [Issues](https://github.com/vacterro/saipen/issues)

Bug reports, reproducible examples and translation corrections are welcome. Localized pages are friendly introductory guides; the English technical reference is the detailed behavioral specification. Translations are AI-assisted and welcome native-speaker review.

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/saipen-emblem-dark.png">
  <img src="assets/saipen-emblem-light.png" alt="SAIPEN emblem" width="120">
</picture>

*Keep the goal. Keep the progress. Keep going.*

[MIT License](LICENSE)
</div>
