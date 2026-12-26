# phone-cli

[![CI](https://github.com/lusor-ai/phone-cli/actions/workflows/ci.yml/badge.svg)](https://github.com/lusor-ai/phone-cli/actions/workflows/ci.yml) [![npm version](https://img.shields.io/npm/v/phone-cli.svg)](https://www.npmjs.com/package/phone-cli) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE) [![phone-cli MCP server](https://glama.ai/mcp/servers/lusor-ai/phone-cli/badges/score.svg)](https://glama.ai/mcp/servers/lusor-ai/phone-cli)

![phone-cli controlling a real iPhone and Android from the terminal](.github/assets/phone-cli-demo.png)

Let your agent control any phone.

`phone-cli` gives coding agents a single command-line tool and stdio MCP server for real iPhones, Android phones, emulators, and optional cloud phones. Local mode runs directly on your machine with no Lusor account, no model API key, and no telemetry.

```bash
npm install -g phone-cli
phone devices
phone doctor
phone snapshot
```

You can also run without installing globally via `npx -y phone-cli devices`. Global installation provides both the `phone` binary and the `phone-cli` alias.

In `v0.4.0`, prebuilt npm release binaries ship for macOS (`arm64`, `x64`) and Linux (`x64`). Windows and Linux (`arm64`) require building from source with Rust (`cd crates && cargo build --release -p phone-cli` from [github.com/lusor-ai/phone-cli](https://github.com/lusor-ai/phone-cli)).

## Included in v0.4.0

`phone-cli` `v0.4.0` on npm and [github.com/lusor-ai/phone-cli](https://github.com/lusor-ai/phone-cli) ships all 19 flat CLI commands, `--format <compact|markdown|json>` (alias `md`), all 4 embedded skill files, and all 16 MCP tool names:

- **Core control and screen reads.** `devices`, `doctor`, `snapshot`/`tree`, `read [-i]` (Markdown output by default), `tap`, `type`, `swipe`, `scroll`, `press`, `open`, `screenshot`, and `--format <compact|markdown|json>`.
- **Browser and WebView inspection.** `phone browser` (keeping `phone cdp` as an alias), `phone browser call`, and an iOS 27+ Safari and WebView loopback WebKit Inspector WebSocket bridge (`phone browser ws` only: `--protocol <webkit|cdp>` and `--cdp-compat`, which cannot combine `--protocol webkit` with `--cdp-compat`).
- **App maps, exploration, and Live View.** `phone map <show|route|validate|sanitize|record>`, zero-LLM-key local app exploration with `phone walk`, and local loopback browser Live View with `phone live`.
- **Session recording and offline analysis.** `phone record` (timestamped `steps.json`, PNG keyframes, optional `recording.mp4`, `audio.wav`, `--sanitize`, and `replay.sh`) and `phone watch` (pure-Rust scene-change and stall/cycle loop detection, optional local `tesseract` OCR, optional local Whisper transcription, and opt-in BYOK vision OCR).
- **Agent skills and MCP.** `phone skill install` embeds and installs all 4 skill files together (`SKILL.md`, `onboarding.md`, `install.md`, and `setup-prompt.md`), and `phone mcp` exposes all 16 MCP tool names (15 listed in `tools/list` plus the `phone_cdp` alias).

## Platform support

`phone-cli` combines native iOS 27+ accessibility tree and HID input, Android `adb` control across USB, Wi-Fi, and emulators, generational `{ ref, seq }` snapshot refs, built-in agent skills and MCP, and an optional `--cloud` flag in one CLI.

| Target | Connection and OS | Screen reading and input | Browser inspection | Account and cost |
| --- | --- | --- | --- | --- |
| Real iPhone (iOS 27+) | USB, Wi-Fi, or Tailscale built directly into the single `phone` binary. Prebuilt `v0.4.0` npm binaries ship for macOS (`arm64`, `x64`) and Linux (`x64`); build from source with Rust on Windows and Linux (`arm64`). No Xcode, WebDriverAgent, Apple Developer signing, or separate `phone-ios` binary required. | Reads the iOS accessibility tree directly with native HID touch and keyboard input, without capturing a Mac iPhone Mirroring window or relying on Vision OCR. | Safari and WebView WebKit Inspector with optional `--cdp-compat` bridge. | Free locally, no account, no model API key, no telemetry. |
| Real Android and emulators | USB `adb`, Wireless Debugging or `adb connect` over Wi-Fi, and Android Emulators. Prebuilt `v0.4.0` npm binaries ship for macOS (`arm64`, `x64`) and Linux (`x64`); build from source with Rust on Windows and Linux (`arm64`). | Reads the Android UI accessibility tree with `{ ref, seq }` refs, plus ASCII and Unicode typing. | Chrome and WebView CDP, including `phone browser call`. | Free locally, no account, no model API key, no telemetry. |
| Optional `--cloud` | Same flat control commands against hosted Lusor Cloud iPhones and Cloud Androids using `LUSOR_API_KEY`. | Same control commands, `{ ref, seq }` refs, and `phone mcp` tools for unattended or parallel runs. | `phone --cloud --device <id> browser ws` (or `cdp ws`) returns the Cloud Android CDP WebSocket URL (`tabs`, `eval`, `url`, and `call` are local-only). | Optional Lusor Cloud account and credits when you pass `--cloud`. |

Native iOS 27+ accessibility tree and HID input are built directly into the single `phone` binary with no Xcode, no WebDriverAgent, and no separate `phone-ios` binary required. `PHONE_IOS_DRIVER_BIN` remains an optional override, and `--wda-url <url>` remains available for older iOS runners over an isolated tunnel or `iproxy`, or for iOS Simulator.

## 1-prompt agent setup

Paste this prompt into Claude Code, Codex, Cursor, OpenClaw, Hermes, or Pi:

```text
Install phone-cli (`npm install -g phone-cli`, or run each command below with `npx -y phone-cli`), register the skill for this client (`phone skill install --agent <claude|codex|cursor|openclaw|hermes|pi> --scope user`, or `phone skill install --target <client-skills-dir>` for another client skill path), run `phone doctor`, and walk me through connecting my iPhone or Android phone using https://github.com/lusor-ai/phone-cli/blob/main/skills/phone/onboarding.md and https://github.com/lusor-ai/phone-cli/blob/main/skills/phone/install.md.
```

You can also inspect or install the skill directly for a specific agent. For Claude Code, always pass `--agent claude` so the skill installs to `~/.claude/skills/phone/SKILL.md` (or `./.claude/skills/phone/SKILL.md` with `--scope project`). Omitting `--agent` writes `.agents/skills/phone/SKILL.md`, which Claude Code does not discover automatically. Pass `--target <dir>` to write to a custom directory.

```bash
phone skill show
phone skill install --agent claude --scope user
phone skill install --agent codex --scope user
phone skill install --agent cursor --scope project
phone skill install --agent openclaw --scope user
phone skill install --agent hermes --scope user
phone skill install --agent pi --scope user
phone skill install --target ./custom-skills-dir
```

`phone skill install` embeds and installs all 4 bundled files together (`SKILL.md`, `onboarding.md`, `install.md`, and `setup-prompt.md`).

### MCP server setup

`phone mcp` starts a stdio JSON-RPC 2.0 MCP server locally, or against Lusor Cloud phones when you pass `--cloud`. It exposes 16 MCP tool names (15 tools listed in `tools/list` plus the backwards-compatible `phone_cdp` alias):

- **Core control and browser (13 tool names).** `phone_devices`, `phone_doctor`, `phone_snapshot`, `phone_read`, `phone_tap`, `phone_type`, `phone_swipe`, `phone_scroll`, `phone_press`, `phone_open`, `phone_screenshot`, and `phone_browser` (with `phone_cdp` kept as an alias).
- **Read-only inline app maps (3 tools).** `phone_map_show`, `phone_map_route`, and `phone_map_validate`. The three `phone_map_*` MCP tools accept inline `map` JSON objects only and reject host file `path` arguments for safety; use local CLI `phone map` to read files on disk.

```json
{
  "mcpServers": {
    "phone": {
      "command": "npx",
      "args": ["-y", "phone-cli", "mcp"]
    }
  }
}
```

Pass `["-y", "phone-cli", "mcp", "--cloud"]` with `LUSOR_API_KEY` in the server environment to expose your Lusor Cloud workspace phones through the same `phone_*` tools.

## Safe first run and actions

Most commands print compact, token-efficient text by default (`phone read` defaults to Markdown output instead). Add `--json` for strict JSON output, or `--format <compact|markdown|json>` (alias `md` for `markdown`) to choose the format.

Start with read-only checks to confirm your driver and inspect what is on screen:

```bash
phone doctor
phone devices
phone snapshot
```

Before acting, read the refs printed by `phone snapshot` and pick the control you want. Element refs such as `e4` and `e2` below are illustrative examples from a snapshot; always run a fresh `phone snapshot` after an action before referencing new elements:

```bash
# 1. Open an app or URL and capture a snapshot (seq + e0..eN refs)
phone open com.apple.Preferences
phone snapshot

# 2. Tap a ref from your snapshot output with a --seq guard
phone tap e4 --seq 1

# 3. Take a fresh snapshot before targeting elements on the new screen
phone snapshot
phone type "Wi-Fi" --ref e2 --clear --submit

# 4. Scroll, swipe, and return to the home screen (back and recent are Android keys)
phone scroll down --amount 0.6
phone swipe up
phone press home

# 5. Save a screenshot or inspect browser tabs
phone screenshot ./screen.png
phone browser tabs
```

### Generational refs and `StaleRefError`

`phone snapshot` (alias `phone tree`, pass `-i` for interactive elements only) assigns a monotonic `seq` number and `e0..eN` element refs to the current screen. Session state is stored automatically per device under `~/.phone-cli/sessions/` (override with `--session` or `--id`).

Passing `--seq <n>` on `phone tap` or `phone type --ref` rejects stale refs when the snapshot sequence has advanced after prior actions or waits, returning a fresh screen instead of acting on an outdated ref. You can also target elements live by 0-based selector (`--text`, `--desc`, or `--res`, with optional `--index`) or by coordinates (`phone tap 540 1200`).

## Command reference

### Global flags

| Flag | Description |
| --- | --- |
| `--device <id>`, `-d <id>` | Target a specific device ID or serial when more than one phone is connected. |
| `--platform <ios\|android>` | Restrict device resolution to `ios` (also accepts `iphone`) or `android`. |
| `--wda-url <url>` | Connect to an isolated WebDriverAgent runner URL (tunnel, USB `iproxy`, or iOS Simulator) instead of native iOS 27+. |
| `--cloud` | Run the command against Lusor Cloud phones using `LUSOR_API_KEY`. |
| `--session <name>`, `--id <name>` | Override the default per-device session stored in `~/.phone-cli/sessions/`. |
| `--format <compact\|markdown\|json>` | Select output format (`compact`, `markdown`, `md`, or `json`; `phone map show` also accepts `mermaid`). |
| `--json` | Emit strict JSON output instead of compact text. |

### Commands

All 19 flat CLI commands live in `v0.4.0`:

| Command | Usage | Description |
| --- | --- | --- |
| `devices` | `phone devices` | List connected local iOS and Android devices, or workspace devices with `--cloud`. |
| `doctor` | `phone doctor [ios\|android\|cloud]` | Check driver health, transport readiness, and credentials for `ios`, `android`, or `cloud`. |
| `snapshot` | `phone snapshot [-i]` (alias `phone tree`) | Read the active UI accessibility tree and stamp `seq` plus `e0..eN` element refs. Pass `-i` for interactive elements only. |
| `read` | `phone read [-i]` | Read the active screen as clean Markdown by default (override with `--format compact` or `--json`). |
| `tap` | `phone tap <ref> [--seq <n>]` / `phone tap <x> <y>` / `phone tap --text\|--desc\|--res <val> [--index <n>]` | Tap a snapshot ref with optional `seq` guard, exact coordinates, or a live 0-based selector. |
| `type` | `phone type <text> [--ref <eN> [--seq <n>] \| --text\|--desc\|--res <val> [--index <n>]] [--clear] [--submit]` | Enter ASCII or Unicode text into the focused field or a targeted element, with optional `seq` guard, 0-based selector `--index`, clear, and submit. |
| `swipe` | `phone swipe <x1> <y1> <x2> <y2> [--ms <n>]` / `phone swipe <up\|down\|left\|right> [--ms <n>]` | Perform a coordinate swipe or a directional swipe, with optional duration in milliseconds (`--ms`, `1` to `60000`, default `300`). |
| `scroll` | `phone scroll <up\|down\|left\|right> [--amount <0.05..0.95>]` | Scroll in a direction by a screen fraction (recommended `0.05` to `0.95`, accepted `(0.0, 1.0]`, default `0.6`). |
| `press` | `phone press <key>` | Send a key: `home`, `back` (Android), `enter`, `backspace`, `tab`, `escape`, `up`, `down`, `left`, `right`, `recent` (Android), `search`, `volume-up`, `volume-down`, or `power`. |
| `open` | `phone open <app-or-url>` | Launch an app by bundle ID, package name, app alias, or URL. |
| `screenshot` | `phone screenshot [path] [--base64]` | Save a PNG screenshot to the given path or a default file path, or print base64-encoded PNG data with `--base64`. |
| `browser` (`cdp`) | `phone browser <tabs\|ws\|url [new-url]\|eval <js>\|call <method> [params-json]> [--port <n>] [--tab <id-or-index>] [--protocol <webkit\|cdp>] [--cdp-compat]` | Inspect browser tabs, print or serve WebSocket endpoints, evaluate JavaScript, read or navigate URLs, or send raw JSON-RPC calls across Android Chrome/WebViews and the iOS 27+ WebKit Inspector bridge. `--protocol <webkit\|cdp>` and `--cdp-compat` apply only to `phone browser ws` (cannot combine `--protocol webkit` with `--cdp-compat`). In `--cloud` mode, only `ws` with `--device <id>` is supported (Cloud Android CDP WebSocket URL). |
| `map` | `phone map <show\|route\|validate\|sanitize\|record> ...` | Render (`--format compact\|markdown\|json\|mermaid`), route (`--to`, `--app`, `--from-title`, `--max-depth`), validate (`--strict`), scrub PII and raw point edges (`--out`, `--in-place`, `--drop-points`), or record (`--out`, `--steps`, `--interval-ms`, `--sanitize`, local-only) canonical `app-map.json` files. |
| `walk` | `phone walk [--app <app>] [--max-steps <n>] [--max-depth <n>] [--out <path>] [--checkpoint <path>] [--resume <path>] [--sanitize] [--dry-run]` | Explore a local app via BFS with zero LLM API keys, a safety denylist, and atomic checkpoints (`0600`). Local-only. |
| `live` | `phone live [--port <0..65535>] [--interval-ms <100..10000>] [--read-only] [--open]` | Serve a local `127.0.0.1` browser Live View with element overlays, CSRF-protected controls, and copyable `phone` commands. Local-only. |
| `record` | `phone record [--out <dir>] [--max-steps <1..500>] [--interval-ms <200..10000>] [--duration-s <1..600>] [--video] [--audio [--audio-device <name>]] [--sanitize] [--script]` | Record timestamped UI steps (`0600` `steps.json`) and PNG keyframes into a private `0700` directory, with optional `recording.mp4`, `audio.wav`, PII redaction, and `0700` `replay.sh`. Local-only (rejects `--cloud`). If a recording process is forcibly terminated mid-run, use a fresh `--out` directory or remove `.phone-record.lock` only after confirming no recorder is running. |
| `watch` | `phone watch <recording-dir-or-video> [--ocr auto\|tesseract\|byok\|none] [--transcribe auto\|whisper\|none] [--byok-url <url>] [--byok-model <name>] [--max-frames <1..500>] [--fps <0.1..10.0>] [--loop-threshold <2..20>] [--out <path>] [--format compact\|markdown\|json]` | Analyze a `phone record` directory or standalone video file offline for scene changes and stall or period 2 to 4 cycle loops in pure Rust, plus optional local `tesseract` OCR, local Whisper audio transcription (`PHONE_CLI_WHISPER_MODEL`), or opt-in BYOK vision OCR (`https://` or loopback `http://` `--byok-url` plus `--byok-model` and `PHONE_CLI_API_KEY` or `OPENAI_API_KEY`; zero network calls otherwise). Local-only, CLI-only (rejects `--cloud`). |
| `skill` | `phone skill [show\|install] [--agent claude\|codex\|cursor\|openclaw\|hermes\|pi] [--scope user\|project] [--target <dir>]` | Print or install all 4 bundled `phone-cli` agent skill files (`SKILL.md`, `onboarding.md`, `install.md`, `setup-prompt.md`). Pass `--agent claude` for Claude Code discovery (omitting `--agent` writes `.agents/skills/phone/SKILL.md`). |
| `mcp` | `phone mcp` | Start the stdio JSON-RPC 2.0 MCP server locally or with `--cloud` (16 tool names: 15 listed in `tools/list` plus `phone_cdp` alias). |

## Need unattended or parallel phones?

Local mode runs on your own iPhone, Android device, or emulator with no account and no model key. When you need unattended runs, clean wipes, or parallel phones, create `LUSOR_API_KEY` at [app.lusor.ai](https://app.lusor.ai) and pass `--cloud` to run control commands and `phone mcp` against Lusor Cloud iPhones and Cloud Androids. In `--cloud` mode, browser inspection supports `phone --cloud --device <id> browser ws` (or `cdp ws`) for Cloud Android while `tabs`, `eval`, `url`, and `call` are local-only; `map record`, `walk`, `live`, `record`, and `watch` are local-only (use the hosted Cloud Live View in the Lusor dashboard for Cloud Phones). Source lives at [github.com/lusor-ai/phone-cli](https://github.com/lusor-ai/phone-cli), `phone-cli` documentation lives at [docs.phone-cli.dev](https://docs.phone-cli.dev), and Lusor Cloud documentation lives at [docs.lusor.ai](https://docs.lusor.ai).

## Contributing

`github.com/lusor-ai/phone-cli` is the single pull request home for code, documentation, mobile app skills (`skills/`), and sanitized app maps (`app_maps/`). Report a reproducible issue with sanitized command output at [github.com/lusor-ai/phone-cli/issues](https://github.com/lusor-ai/phone-cli/issues), and read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. App map pull requests follow [app_maps/SCHEMA.md](app_maps/SCHEMA.md) and must pass `phone map validate <path> --strict`.

## Credits

`phone-cli` builds on these open-source projects and standards:

- [`idevice`](https://github.com/jkcoxson/idevice) and [`jktcp`](https://github.com/jkcoxson/jktcp) by Jackson Coxson (MIT License). CoreDevice tunnel, RSD, DDI/Cryptex1, HID, and WebInspector protocol stack powering zero-Xcode iOS 27+ control.
- Android Platform Tools (`adb` and `uiautomator`) and Chrome DevTools Protocol (CDP). Android device control, UI accessibility tree, and browser inspection.
- [Appium WebDriverAgent](https://github.com/appium/WebDriverAgent) (BSD-3-Clause). Optional `--wda-url` fallback for older iOS versions and iOS Simulators.
- [Model Context Protocol (MCP)](https://modelcontextprotocol.io). Stdio JSON-RPC 2.0 server exposed by `phone mcp`.
