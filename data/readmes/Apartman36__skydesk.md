<!-- mcp-name: io.github.Apartman36/skydesk -->

<p align="center">
  <b>English</b> | <a href="README.zh-CN.md">简体中文</a> | <a href="docs/i18n/README.ru.md">Русский</a> | <a href="docs/i18n/README.ja.md">日本語</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/skydesk-banner.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/skydesk-banner-light.png">
    <img src="docs/assets/skydesk-banner.png" alt="SkyDesk: 222 KB Native Windows Computer Use MCP and CLI Driver" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://pypi.org/project/skydesk/"><img src="https://img.shields.io/pypi/v/skydesk?style=flat-square&color=0EA5E9&v=5.2.1" alt="PyPI"></a>
  <a href="https://github.com/Apartman36/skydesk/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/Apartman36/skydesk/ci.yml?branch=main&style=flat-square&label=CI" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-0F172A?style=flat-square" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/Windows%2010%2F11-Local%20%2B%20SSH-1E293B?style=flat-square" alt="Windows 10/11">
  <a href="https://www.bestpractices.dev/en/projects/18632"><img src="https://img.shields.io/badge/OpenSSF-Best%20Practices-10B981?style=flat-square" alt="OpenSSF"></a>
  <a href="https://glama.ai/mcp/servers/Apartman36/skydesk"><img src="https://img.shields.io/badge/MCP-Glama-0284C7?style=flat-square" alt="Glama"></a>
</p>

<p align="center">
  <b>Native Windows computer use for Claude Code, Codex, Cursor, LM Studio, and Antigravity.</b><br>
  Give any coding agent or local VLM fast Windows eyes and hands locally or over OpenSSH in <b>222 KB</b> with zero pip dependencies and a Fluent 2 tray kill-switch.
</p>

<p align="center">
  <img src="docs/assets/skydesk-v51-demo.gif" alt="SkyDesk Fluent 2 Glass Tray GUI demo: Dark/Light theme, Watch-Only safety, Connect setup, and Motion preview" width="88%"><br>
  <sub>Fluent 2 Glass Tray GUI: one-click Control / Watch-Only / Stop switcher, Connect setup, Dark/Light acrylic, and automatic screenshot exclusion.</sub>
</p>

## Quick Start

Requires Python 3.11+ (`0` third-party pip dependencies). `--auto-init` builds and starts the `222 KB` native Windows listener and Fluent 2 Tray GUI on first call (pass `--no-tray` for headless mode). The unified `default` profile (`7` lean tools, `~1,249` tok) works out of the box for both cloud models and 4B-35B local VLMs.

**1. Let your agent set it up** (`npx skills add Apartman36/skydesk` or paste into Claude Code / Codex / Cursor / Antigravity):

```text
Read https://raw.githubusercontent.com/Apartman36/skydesk/main/SKILL.md and set up SkyDesk locally, then verify with a screenshot.
```

**2. One-line CLI setup (Claude Code & Codex CLI `0.180.0+`):**

```powershell
claude mcp add --scope user skydesk -- uvx --from skydesk skydesk-mcp --local --auto-init
codex mcp add skydesk -- uvx --from skydesk skydesk-mcp --local --auto-init
```

**Cursor** (`~/.cursor/mcp.json`), **Antigravity** (`~/.gemini/config/mcp_config.json`), & **LM Studio** (`~/.lmstudio/mcp.json`):

```json
{
  "mcpServers": {
    "skydesk": {
      "command": "uvx",
      "args": ["--from", "skydesk", "skydesk-mcp", "--local", "--auto-init"]
    }
  }
}
```

<details>
<summary><strong>3. Remote SSH (macOS/Linux to Windows), Parallel Fleets, CLI, 2 Profiles (<code>default</code> | <code>full</code>), <code>--fast</code> &amp; Opt-In <code>--allow-launch</code></strong></summary>

- **Remote OpenSSH (bypasses Session 0):** run `uvx skydesk init` once, then omit `--local --auto-init` in your MCP config. Verify with `uvx skydesk doctor`.
- **Parallel SSH fleet:** pass `--targets fleet.json` to drive multiple Windows PCs or VMs concurrently from one MCP process with per-target FIFO locks and isolated caches.
- **Standalone CLI & legacy aliases:** install with `pip install skydesk` or `pip install win-ssh-gui` (an official compatibility alias that installs `skydesk` `v5.2.1` live on PyPI and provides both `skydesk` / `skydesk-mcp` and backward-compatible `win-ssh-gui` / `win-ssh-gui-mcp` CLI aliases, `WIN_SSH_GUI_*` env fallback, and `win_gui_*` tool names).
- **2 clean MCP profiles + modifiers:**
  - `default` (new default: `7` lean tools, `4,997` chars / `~1,249` tok, `-70.5%` vs `full`): `win_gui_shot`, `win_gui_click`, `win_gui_type`, `win_gui_key`, `win_gui_focus` (incl. `state="close"`), `win_gui_drag_scroll`, `win_gui_status`. Uses compact `e1..eN` lines (`-66%` runtime shot tokens), `coord_space="shot"` default, auto-attached `expected_layout_hash` & `annotation_id`, universal fail-closed `non_editable_element`, and zero forced `reason` overhead.
  - `full` (`--profile full`: `14` tools, `16,914` chars / `~4,228` tok): adds `ping`, `uia` (cache/diff), `wait_for`, `click_uia`, separate `drag`/`scroll`, `clipboard`, and `batch`.
  - `--fast` (or Tray `Fast`): low-latency loop defaults (`wait_ms=0`, `diff_bbox=true`, `if_changed_from="auto"`, `max_width=960`, `quality=60`, sticky ROI).
  - `--allow-launch` (`SKYDESK_ALLOW_LAUNCH=1`, OFF by default): opt-in native `win_gui_launch` (`CreateProcessW`) with hard-blocked UNC paths and 13 LOLBins (`powershell`, `cmd`, `mshta`, `rundll32`, etc.).
  - Legacy `--profile core|frontier|local-sgr|realtime` flags stay 100% supported as silent aliases (`core`/`frontier`/`local-sgr` -> `default`; `realtime` -> `default` + `--fast`).

</details>

## Benchmarks

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/chart_v520_overview_dark.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/chart_v520_overview.png">
    <img src="docs/assets/chart_v520_overview.png" alt="SkyDesk v5.2.1 vs DeskDive v0.5.2 vs Windows-MCP 0.9.1: size, MCP context tax, local VLM pass rate, and OpenSSH" width="100%">
  </picture>
</p>

| Metric | **SkyDesk v5.2.1** | DeskDive v0.5.2 (Rust) | Windows-MCP 0.9.1 (Python) |
| :--- | :--- | :--- | :--- |
| **Footprint & deps** | **222 KB** (`0` pip deps; 88x / 714x smaller) | 19.55 MB (`0` deps) | 158.10 MB (83 pkgs) |
| **MCP context tax** | **~1,249 tok** (`default`, `7` tools) / **~4,228** (`full`, `14`) | ~7,309 tok (6 tools) | ~7,812 tok (21 tools) |
| **1440p shot / UIA** | **139 ms** / **21 ms** fresh (**6.4 ms** cache) | 248 ms / 52 ms (no cache) | 354 ms / 333 ms (no cache) |
| **3-model live Arena** | **7/9 (78%)**, `362.5K` tok, `44` calls | 3/9 (33%), `1,032.6K` tok | 7/9 (78%), `652.3K` tok, `66` calls |
| **4B-35B local VLMs** | **`0/3 -> 2/3`** T4 (`58.3% -> 75.0%` 44-run A/B, `-81%` errs) | Standard schema (T4 FAIL) | Standard schema (T4 FAIL) |
| **OpenSSH Session 0** | **PASS** (local + parallel SSH fleet) | FAIL (`os error 5`) | FAIL (empty `WinDisc`) |

Measured live on Windows 11 Pro (`Ryzen 7 8700F`, `RTX 5060 Ti 16 GB`, `2560x1440`, `227/227` tests PASS, `0` Windows Defender threats, `0.06-0.17%` idle CPU). In our 44-run live A/B stress-test across 5 models (`gpt-6.1-terra`, `gpt-6-luna`, `Qwen3.5-4B`, `Qwen3.5-9B`, `Qwen4-35B-A3B`), compact `e1..eN` lines (`-66%` runtime shot tokens) + fail-closed `non_editable_element` lifted local VLM pass rate from `58.3% -> 75.0%` (`7/12 -> 9/12`) and cut tool errors `-81.3%` (`16 -> 3`, lifting `T4_chrome_form` from `0/3 -> 2/3`), while removing forced `reason` improved `Qwen3.5-4B` from `2/4 -> 3/4` and cut `T2_notepad` tokens `-48.5%`. Trade-offs: DeskDive starts faster locally (`39.6 ms` vs `52.6 ms`) and holds less idle RAM (`16.1 MB` vs `37.3-38.6 MB` with Tray GUI open), while SkyDesk uses 30% less peak RAM under 1440p load (`87.2 MB` vs `124.1 MB` WS). Full telemetry: [`docs/BENCHMARKS.md`](docs/BENCHMARKS.md).

## Use When / Don't Use When

- **Use SkyDesk when:** you want Claude Code, Codex (`0.180.0+`), Cursor, LM Studio, Antigravity, or a custom harness to control local Windows desktops or remote OpenSSH fleets with `6x` lower MCP context tax (`~1,249` tok), opt-in `--allow-launch`, and automatic EN-US layout safety for non-Latin hotkeys.
- **Use SkyDesk when:** you run 4B-35B local VLMs on consumer GPUs and want compact `e1..eN` lines + universal `non_editable_element` guard (`0/3 -> 2/3` on Chrome forms; `58.3% -> 75.0%` overall) instead of 7K-token schemas.
- **Don't use SkyDesk when:** you want a consumer voice-and-video assistant with a built-in LLM planner or floating chat overlay.
- **Don't use SkyDesk when:** you need to click UAC/Administrator prompts (fail-closed Medium Integrity UIPI by design), run under strict Smart App Control blocking local `csc.exe`, or automate macOS/Linux GUIs (macOS and Linux are first-class SSH/MCP control clients).

## Safety & Privacy

- **Human always wins:** move your mouse `>40 px` (15 s post-mutation takeover latch undisturbed by read-only shots), press `Ctrl+Alt+Pause` or `Ctrl+Alt+Backspace`, or switch the tray to `Watch only` / `Stop` (blocking `clipboard(get)` and `shutdown`, zero TCP unpause/unlock endpoints).
- **Hardened execution & verifiable build:** `win_gui_launch` is strictly opt-in (`--allow-launch`) with hard-blocked UNC paths and 13 LOLBins; `SelfPid` self-targeting is blocked (`target_self_blocked`) and hidden from window lists; compiled locally from 8 auditable C# files (`226,816 B`, `0` pip deps, `0` Defender threats) with loopback-only v2 mutual HMAC-SHA256 auth, `WDA_EXCLUDEFROMCAPTURE`, and password/private-clipboard masking.

[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/18632/badge)](https://www.bestpractices.dev/en/projects/18632)

## Deep Engineering Docs

- [`docs/SPEC.md`](docs/SPEC.md): JSON protocol, CLI flags, `default` (`7` tools) & `full` (`14` tools) profiles, `--fast`, `--allow-launch`, and error codes
- [`docs/BENCHMARKS.md`](docs/BENCHMARKS.md): `v5.2.1` 44-run A/B stress-test & `reason` ablation, RTX 5060 Ti traces, head-to-head micro-metrics, and 13-model Arena
- [`docs/HUMAN_INPUT.md`](docs/HUMAN_INPUT.md): opt-in biomechanical cursor and typing cadence (`--human subtle|natural|casual`)
- [`docs/SECURITY.md`](docs/SECURITY.md): threat model, opt-in launch UNC/LOLBin policy, `SelfPid` guard, 15 s mouse takeover latch, v2 HMAC-SHA256, UIPI, CodeQL, Scorecard (`8.1/10`), and SLSA v1.0
- [`SKILL.md`](SKILL.md) | [`llms.txt`](llms.txt) | [`CONTRIBUTING.md`](CONTRIBUTING.md) | [Glama MCP Directory](https://glama.ai/mcp/servers/Apartman36/skydesk) | [MIT License](LICENSE)
