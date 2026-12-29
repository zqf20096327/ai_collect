<div align="center">

<p>
  <strong>English</strong> ·
  <a href="./README.zh-CN.md">简体中文</a> ·
  <a href="./README.zh-TW.md">繁體中文</a> ·
  <a href="./README.ja.md">日本語</a> ·
  <a href="./README.ko.md">한국어</a> ·
  <a href="./README.de.md">Deutsch</a> ·
  <a href="./README.es.md">Español</a> ·
  <a href="./README.fr.md">Français</a>
</p>

<img src="./packaging/assets/logo.svg" width="68" height="68" alt="Dive Makeup Logo" />

<h1>Dive Makeup</h1>

<p>
  <strong>Say it, watch it happen.</strong><br />
  An open-source AI companion for your desktop. It sees your screen, then points the way or does it for you.<br />
  <sub>macOS · Windows · Linux · native pure Go, about 30 MB of RAM, no Electron</sub>
</p>

<p>
  <a href="https://dive.makeup"><img src="https://img.shields.io/badge/Website-dive.makeup-121418?style=flat-square&labelColor=f6f5f2" alt="Website" /></a>
  <a href="https://github.com/web-casa/divemakeup/releases"><img src="https://img.shields.io/github/v/release/web-casa/divemakeup?style=flat-square&label=Release&labelColor=f6f5f2&color=121418" alt="Latest Release" /></a>
  <a href="https://github.com/web-casa/divemakeup/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/web-casa/divemakeup/ci.yml?branch=main&style=flat-square&label=CI&labelColor=f6f5f2" alt="CI Status" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0-121418?style=flat-square&labelColor=f6f5f2" alt="Apache-2.0 License" /></a>
</p>

<p>
  <a href="https://www.aat.ee/projects/dive-makeup" target="_blank" rel="noopener" title="aat.ee Top 1 Daily Winner"><picture><source media="(prefers-color-scheme: dark)" srcset="https://www.aat.ee/images/badges/top1-dark.svg" /><img src="https://www.aat.ee/images/badges/top1-light.svg" alt="aat.ee Top 1 Daily Winner" height="44" /></picture></a>&nbsp;&nbsp;<a href="https://hicyou.com" target="_blank" rel="dofollow" title="Featured on HiCyou"><picture><source media="(prefers-color-scheme: dark)" srcset="https://hicyou.com/badge/featured-dark.svg" /><img src="https://hicyou.com/badge/featured-light.svg" alt="Featured on HiCyou" height="44" /></picture></a>
</p>

<p>
  <a href="#just-say-it">Just say it</a> ·
  <a href="#two-ways-to-help">Two ways to help</a> ·
  <a href="#downloads">Downloads</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="https://dive.makeup">Website</a> ·
  <a href="https://dive.makeup/skills">Skills</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/readme/en/hero-dark.webp" />
  <img src="./docs/assets/readme/en/hero-light.webp" width="100%" alt="The floating island hearing a request, thinking and working, next to Quick Settings" />
</picture>

</div>

> [!NOTE]
> **Official Sources Only**: **[dive.makeup](https://dive.makeup)** and **[github.com/web-casa/divemakeup](https://github.com/web-casa/divemakeup)** are the only official channels. Domains like `divemakeup.cn` or `divemakeup.com` are **not** affiliated with us. Always verify `SHA256SUMS.txt`.

## Just say it

| You say | It does |
| :--- | :--- |
| “Tell Grace that Tuesday at 10 works” | Opens the email and writes the reply. Sending is up to you. |
| “Find a video on repotting a monstera” | Opens the browser, searches and plays it |
| “Book physio for Thursday at 3:30” | Picks the slot, fills the form, **asks before paying** |
| “Put the receipts in Downloads into one folder” | Creates the folder and moves them in |
| “The text is too small. How do I make it bigger?” | Circles the slider on screen. You drag it. |
| “Delete the old screenshots in Downloads” | Finds and selects them, **asks before deleting** |

<sub>Examples in “AI Auto”, the default in direct downloads. How well it goes depends on your model and on what is on screen.</sub>

## Two ways to help

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/readme/en/ways-dark.webp" />
  <img src="./docs/assets/readme/en/ways-light.webp" width="100%" alt="The first-run choice beside guide mode marking mistakes on a practice poster" />
</picture>

- **Do it for me** — it clicks and types for you. Except in Full Auto, it asks first for terminal commands, payments and deletions.
- **Just show me** — it circles the spot and explains each step while you keep the mouse and keyboard. 14 signed desktop skills give you something to practise.

## Safe to hand over

- **It sees only the screen you authorize.** API keys stay in your system’s credential store.
- **Four safety modes:** Full Auto (never asks; meant for virtual machines), AI Auto, Approval and Read-Only. Approvals appear in a window run by a separate process.
- **Stop any time:** press `Esc`, type or click, and control is back within 15 ms.
- **Undo and replay:** reversible actions undo in one click without calling a model, and the latest task can be replayed step by step.

<details>
<summary><strong>Security architecture and design records</strong></summary>

Dive Makeup splits its native GPU UI from a **Zero-MyGo pure-Go core**. Starting in `v0.11.0` (`ADR-0007`), Direct and Microsoft Store builds ship a **single unified `dive-launcher` binary** (~34–37 MB) hosting isolated internal roles (`--internal-supervisor`, `--internal-approval`, `--mcp-stdio`), while the Mac App Store `cmd/dive` target remains strictly `0-SPI` read-only with zero write, broker, executor, or SQLite links. Write execution is fenced behind OS-verified peer credentials, HMAC-SHA256 IPC, a live physical takeover monitor, and the isolated `internal/approvalui` channel.

<p align="center">
  <img src="./docs/assets/readme/en/architecture.svg" width="100%" alt="Dive Makeup multi-process defense-in-depth architecture" />
</p>

| Component | Role | Isolation Gate |
| :--- | :--- | :--- |
| `cmd/dive-launcher` | Unified `.app` / MSIX / Linux single binary &amp; orchestrator (`--internal-supervisor`, `--internal-approval`, `--mcp-stdio`) | Hosts isolated internal packages below; `0` write links in MAS `cmd/dive` |
| `cmd/dive` | Mac App Store / M1 read-only native GPU UI (Floating Island, Task Panel, Control Center, Overlay) | ADR-0002/0004 read-only allowlist, `0-SPI` MAS target, zero write links |
| `internal/brokerhost` | `SafetyBroker`, HMAC IPC, OS executor, `ActionJournal`, SQLite WAL | Zero-MyGo, fail-closed takeover &amp; target verification |
| `internal/approvalui` | Minimal isolated approval window (`120ms` armed click or `CmdOrCtrl+Enter`) | Zero DSL/UI/Broker/Store links |
| `internal/supervisorhost` | Broker watchdog &amp; crash-recovery key/button releaser | Zero-MyGo |
| `internal/runtimehost` | Realtime + Classic dual-engine planner &amp; CLI subscription bridges | Zero-MyGo, zero Broker/Executor/Store |
| `internal/mcphost` | Official Go MCP 2.0 (`stdio` + loopback HTTP/SSE) | Zero-MyGo, Observe-First guard |

- **Docs &amp; Specs**: [Skydive-Arena Benchmark](docs/SKYDIVE_ARENA_BENCHMARK.md) · [Design System](docs/DESIGN.md) · [Product Overview](PRODUCT.md) · [Changelog](CHANGELOG.md) · [Roadmap](docs/ROADMAP.md) · [QA &amp; Real-OS E2E](qa/README.md)
- **ADRs**: [ADR-0001](docs/adr/0001-architecture-baseline.md) · [ADR-0002](docs/adr/0002-m1-readonly-boundaries.md) · [ADR-0003](docs/adr/0003-m15-controlled-execution.md) · [ADR-0004](docs/adr/0004-unified-launcher-roleui-ipc.md) · [ADR-0005](docs/adr/0005-m15-optional-accessibility-boundaries.md) · [ADR-0006](docs/adr/0006-cli-subscription-bridge-trust-boundary.md) · [ADR-0007](docs/adr/0007-v0110-unified-single-binary-and-ux-first-safety.md)
- **Compliance**: [Code Signing Policy](docs/CODE_SIGNING_POLICY.md) · [Privacy Policy](https://dive.makeup/privacy) · [Support](https://dive.makeup/support) · [Apache-2.0 License](LICENSE)

[Security policy](./SECURITY.md)

</details>

## Bring your own model

- **Cloud, with live voice:** Qwen, Gemini, OpenAI, Doubao, MOSS and others. Platforms such as OpenRouter or OpenCode Go give several models on one key.
- **Local, at no cost:** the built-in `llama-server`, or Ollama, LM Studio, Lemonade and oMLX.
- **Subscriptions you already have:** bridge CLIs such as Claude Code, Codex, OpenCode or Pi for full desktop actions &amp; screen Q&amp;A on Direct builds (automatic text-only fallback when vision is unsupported).
- **For other agents:** an MCP 2.0 server over `stdio` or HTTP.

<details open>
<summary><strong>Measured on real Windows 11: the Skydive-Arena benchmark</strong></summary>

Evaluated end-to-end on a real **Windows 11 LTSC 2024 (`26100.1742`)** desktop via pure screenshots, native `SendInput`, and `SafetyBroker` (**zero DOM/CDP injection**, upstream `MiG-NJU/MiniSkydive` @ `ff8065f`):

<p align="center">
  <img src="./docs/assets/readme/en/benchmark.svg" width="100%" alt="Dive Makeup v0.10.0 Skydive-Arena Core 5 benchmark progression on Windows 11" />
</p>

| Run / Reference | Mode / Channel | Core 5 Mean | vs `20.0` | KV-Cache Hit |
| :--- | :--- | :---: | :---: | :---: |
| **`GLM-5.4`** (`Sys12`) | OpenCode Go · `prefix_cache` (`64f`) | **`443.0`** | **`22.15×`** | `53.7%` |
| **`DeepSeek-V4.1-Flash`** (`Sys12`, peak) | OpenCode Go · `prefix_cache` (`64f`) | **`416.6`** (2-run mean `342.1`) | **`20.83×`** | `61.1%` |
| **`MiniMax-M4`** (`Sys12`) | OpenCode Go · `prefix_cache` (`64f`) | **`319.2`** | **`15.96×`** | **`67.8%`** |
| `Baseline CUA` *(Paper Core 5)* | `arXiv:2612.35593` multi-modal ref. | `618.8` | — | — |
| `v0.9.3 Early Baseline` | `deepseek-v4.1-flash` · `single_turn + off` | `20.0` | `1.00×` | — |

<sub>Single-stream visual runs (`0.1–0.5 Hz`) surpass paper real-time CUAs `Open-Skydive` (`292.0`) and `Freefall` (`335.2`) on Core 5. Full scoreboard, methodology, real-OS bug fixes, screenshots &amp; `dive-eval` reproduction: **[`docs/SKYDIVE_ARENA_BENCHMARK.md`](./docs/SKYDIVE_ARENA_BENCHMARK.md)**.</sub>

</details>

## Downloads

Download verified installers from **[GitHub Releases](https://github.com/web-casa/divemakeup/releases/latest)** or **[dive.makeup](https://dive.makeup)**.

| Platform | Architectures | Packages | Notes |
| :--- | :--- | :--- | :--- |
| **macOS 14+** | `arm64`, `amd64` | `.dmg`, `.app.tar.gz` | Apple Developer ID signed &amp; notarized |
| **Windows 10/11** | `amd64`, `arm64` | `-portable.zip`, `.msix` | DXGI capture, HDR tone-mapping, UIA grounding ([signing policy](docs/CODE_SIGNING_POLICY.md)) |
| **Linux** | `amd64`, `arm64` | `.deb`, `.rpm`, `.pkg.tar.zst`, `.tar.gz`, AUR `divemakeup-bin` | Wayland Portal/PipeWire &amp; X11 (`CGO_ENABLED=0` via `purego`) |

What changed in each version: [CHANGELOG](./CHANGELOG.md) · [Releases](https://github.com/web-casa/divemakeup/releases)

## Quick Start

Requires **Go 1.27.5** (`GOTOOLCHAIN=local`). Always launch through `dive-launcher`:

```bash
# Build the unified dive-launcher binary and launch Dive Makeup
go build -o bin/dive-launcher ./cmd/dive-launcher
./bin/dive-launcher --lang en

# Print ready-to-paste MCP 2.0 config (antigravity | claude | cursor | codex | opencode | all)
./bin/dive-launcher --print-mcp-config --mcp-host claude
```

<details>
<summary><strong>Developer Verification, Diagnostics, Fuzzing &amp; Local Packaging</strong></summary>

```bash
# Read-only diagnostics, benchmarks & offline sandbox eval
./bin/dive-launcher --doctor --json
./bin/dive-launcher --bench --json
./bin/dive-launcher --eval

# Full CI security, AST allowlist, 6-arch CGO_ENABLED=0 build & -race test gates
./scripts/check_gates.sh
./scripts/check_third_party_licenses.sh

# Fuzzing, micro-benchmarks & deterministic visual tests
make fuzz FUZZ_TIME=10s
make bench
make visual-offline

# Local installers
VERSION=0.11.2 ARCH=arm64 ./scripts/package_macos.sh
VERSION=0.11.2 ARCH=amd64 ./scripts/package_windows.sh
VERSION=0.11.2 ARCH=amd64 ./scripts/package_linux.sh
```

</details>

## Contact

- **Email**: [contact@web.casa](mailto:contact@web.casa)
- **WeChat (Base64-encoded — please decode yourself)**: `aGctY3V0ZQ==`

---

<p align="center">
  <sub>An open-source project under the <a href="https://web.casa">web.casa</a> open-source organization · <a href="LICENSE">Apache-2.0</a> License · Independent project, not affiliated with OpenAI or Skydive.</sub>
</p>
