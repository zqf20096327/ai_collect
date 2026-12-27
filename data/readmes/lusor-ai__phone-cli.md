# phone-cli

<p align="center">
  <a href="https://github.com/lusor-ai/phone-cli/actions/workflows/ci.yml"><img src="https://github.com/lusor-ai/phone-cli/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://www.npmjs.com/package/phone-cli"><img src="https://badgen.net/npm/v/phone-cli" alt="npm version"></a>
  <a href="LICENSE"><img src="https://badgen.net/badge/license/MIT/blue" alt="License: MIT"></a>
  <a href="https://glama.ai/mcp/servers/lusor-ai/phone-cli"><img src="https://glama.ai/mcp/servers/lusor-ai/phone-cli/badges/score.svg" alt="phone-cli MCP server"></a>
</p>

<p align="center">
  <a href="https://x.com/lusor_ai"><img src="https://shieldcn.dev/badge/Follow_on_X-000000.svg?size=sm&logoColor=fff&logo=x" alt="Follow on X"></a>
  <a href="https://discord.gg/9tET4gQPV4"><img src="https://shieldcn.dev/badge/Join_the_Discord-5865F2.svg?size=sm&logoColor=fff&logo=discord" alt="Join the Discord"></a>
  <a href="https://lusor.ai"><img src="https://shieldcn.dev/badge/Visit_lusor.ai-111111.svg?size=sm&logoColor=fff" alt="Visit lusor.ai"></a>
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> · <a href="#platform-support">Platform support</a> · <a href="#1-prompt-agent-setup">1-prompt setup</a> · <a href="#mcp-server-setup">MCP (1-click)</a> · <a href="#commands">Commands</a>
</p>

<!-- Keep these links. Translations will automatically update with the README. -->
[Deutsch](https://zdoc.app/de/lusor-ai/phone-cli) | 
[English](https://zdoc.app/en/lusor-ai/phone-cli) | 
[Español](https://zdoc.app/es/lusor-ai/phone-cli) | 
[Français](https://zdoc.app/fr/lusor-ai/phone-cli) | 
[日本語](https://zdoc.app/ja/lusor-ai/phone-cli) | 
[한국어](README.ko.md) | 
[Português](https://zdoc.app/pt/lusor-ai/phone-cli) | 
[Русский](https://zdoc.app/ru/lusor-ai/phone-cli) | 
[中文](https://zdoc.app/zh/lusor-ai/phone-cli)

![phone-cli: control real iPhones and Androids. Zero Xcode. Zero keys.](.github/assets/phone-cli-hero.jpg)

Let your agent control any phone.

`phone-cli` gives coding agents a single command-line tool and stdio MCP server for real iPhones, Android phones, emulators, and optional cloud phones. Local mode runs directly on your machine with no Lusor account, no model API key, and no telemetry.

## Quick start

```bash
npm install -g phone-cli
phone devices
phone doctor
phone snapshot
```

You can also run without installing globally via `npx -y phone-cli devices`. Global installation provides both the `phone` binary and the `phone-cli` alias.

In `v0.6.0`, prebuilt npm and GitHub Release binaries ship for macOS (`arm64`, `x64`) and Linux (`x64`). Windows and Linux (`arm64`) require building from source with Rust (`git clone https://github.com/lusor-ai/phone-cli && cd phone-cli/crates && cargo build --release -p phone-cli`).

## Included in v0.6.0

`phone-cli` `v0.6.0` on npm and [github.com/lusor-ai/phone-cli](https://github.com/lusor-ai/phone-cli) ships all 20 flat CLI commands, `--format <compact|markdown|json>` (alias `md`), all 4 embedded skill files, and all 16 MCP tool names:

- **Live View overlays, Stop button, and `READ-ONLY` fix (`v0.6.0`).** `phone live` renders browser-only animated tap rings, directional swipe trails, and a top action banner for both browser and local CLI/MCP actions (device screenshots stay clean), adds a one-click `Stop` button (`POST /stop`), and fixes the `READ-ONLY` badge visibility.
- **Multi-agent `phone skill install` auto-detection (`v0.6.0`).** Running `phone skill install` without `--agent` or `--target`/`--dir` detects installed local agent roots (`.claude`, `.codex`, `.cursor`, `.gemini`, `.openclaw`, `.hermes`, `.pi/agent` or `.pi`, and `.agents`) and installs all 4 bundled skill files together (`SKILL.md`, `onboarding.md`, `install.md`, and `setup-prompt.md`), alongside `--agent gemini` and `--dir`.
- **Android TV, Fire TV, and Wear OS over `adb` (`v0.6.0`).** Automatic `formFactor` and `deviceOs` detection during `phone devices` and `phone doctor`, TV D-pad/media and Wear OS crown/stem keys in `phone press`, and `[focused]` state badges in snapshots.
- **Local `vphone-cli` 3.x virtual Apple device driver (`v0.6.0`).** Auto-discovers running `vphone-cli` 3.x VMs from `~/.vphone/machines/*/vphone.sock` on Apple Silicon Macs with Full SIP enabled and zero Xcode, or connects via `--vphone-sock <path>` or loopback `--vphone-url http://127.0.0.1:<port>`.
- **Upstream `idevice 0.1.69` and OS `File::try_lock()` hardening (`v0.6.0`).** Upgrades the native iOS 27+ CoreDevice stack to `idevice 0.1.69` and protects device aliases, WDA state, and Live View event logs with OS `File::try_lock()`.
- **Mac Xcode WDA auto-setup and launch.** `phone wda` (`setup`, `start`, `stop`, `status`) builds, signs, launches, and forwards WebDriverAgent automatically on macOS for pre-iOS 27 iPhones (such as iOS 26) and booted iOS/iPhone Simulators, using a pure-Rust in-process `usbmuxd` forwarder with zero `iproxy` dependency.
- **Real device names, aliases, smart selection, and CLI iPhone Wi-Fi.** `phone devices` displays real iPhone names, iOS versions, and Android models; `phone devices rename <id-or-name> <alias>` (alias `name`, `--clear`, `unname`) saves custom aliases in `~/.phone-cli/devices.json` resolvable via `-d <name-or-alias>`; bare commands auto-select the sole ready device; `phone devices wifi` (and best-effort auto-enable on paired USB iPhones) turns on iOS Wi-Fi lockdown access without Finder.
- **Combined snapshot and screenshot.** `phone snapshot --screenshot [path] [--base64]` and `phone read --screenshot [path] [--base64]` capture the UI tree and PNG screenshot in one call (zero overhead when omitted), and MCP `phone_snapshot` / `phone_read` return an inline `image` block when `screenshot: true`.
- **Core control, browser inspection, app maps, recording, and MCP.** Flat verbs (`devices`, `doctor`, `snapshot`/`tree`, `read [-i]`, `tap`, `type`, `swipe`, `scroll`, `press`, `open`, `screenshot`), `phone browser` (alias `phone cdp`, including `phone browser call` and the iOS 27+ WebKit Inspector `--cdp-compat` bridge), `phone map`, `phone walk`, `phone record`, `phone watch`, and `phone mcp` (16 tool names: 15 listed in `tools/list` plus the `phone_cdp` alias).

## Platform support

`phone-cli` combines native iOS 27+ accessibility tree and HID input, Android `adb` control across USB, Wi-Fi, and emulators, generational `{ ref, seq }` snapshot refs, built-in agent skills and MCP, and an optional `--cloud` flag in one CLI.

| Target | Connection and OS | Screen reading and input | Browser inspection | Account and cost |
| --- | --- | --- | --- | --- |
| Real iPhone (iOS 27+) | USB, Wi-Fi, or Tailscale built directly into the single `phone` binary (with automatic CLI Wi-Fi enablement on paired USB iPhones). Prebuilt `v0.6.0` binaries ship for macOS (`arm64`, `x64`) and Linux (`x64`); build from source with Rust on Windows and Linux (`arm64`). No Xcode, WebDriverAgent, Apple Developer signing, or separate `phone-ios` binary required. | Reads the iOS accessibility tree directly with native HID touch and keyboard input, without capturing a Mac iPhone Mirroring window or relying on Vision OCR. | Safari and WebView WebKit Inspector with optional `--cdp-compat` bridge. | Free locally, no account, no model API key, no telemetry. |
| Real iPhone (pre-iOS 27) & Xcode Simulator | On macOS with Xcode, `phone wda start` (or `phone wda start --simulator`) auto-builds, launches, and forwards WebDriverAgent in-process (`usbmuxd`, zero `iproxy`) for pre-iOS 27 iPhones and booted iOS/iPhone Simulators. `--wda-url <url>` also connects to any external WebDriverAgent runner over an isolated tunnel, USB `iproxy`, or Simulator. | Reads the iOS accessibility tree with `{ ref, seq }` refs, tap, type, swipe, scroll, and combined `snapshot --screenshot`. | Use native iOS 27+ or Android for browser/CDP inspection. | Free locally, no account, no model API key, no telemetry. |
| Local `vphone-cli` 3.x virtual Apple device | On Apple Silicon Macs with Full SIP enabled and zero Xcode, `phone devices` discovers running `vphone-cli` 3.x VMs from `~/.vphone/machines/*/vphone.sock` (and Launchpad sockets) automatically, or connects via `--vphone-sock <path>` or loopback `--vphone-url http://127.0.0.1:<port>` (`VPHONE_API_TOKEN`). | Reads the native iOS accessibility tree (`ui.tree`) with generational `{ ref, seq }` refs, HID touch, Unicode typing, hardware keys, FrontBoard URL open, and PNG screenshots. | Use physical iOS 27+ or Android for browser/CDP inspection. | Free locally, no account, no model API key, no telemetry. |
| Real Android and emulators (phones, tablets, Android TV, Fire TV, Wear OS) | USB `adb`, Wireless Debugging or `adb connect` over Wi-Fi, and Android Emulators. Automatic `formFactor` and `deviceOs` detection (`android`, `android-tv`, `fire-tv`, `wear-os`) during `phone devices` and `phone doctor` with zero extra calls on tap or action paths. Prebuilt `v0.6.0` binaries ship for macOS (`arm64`, `x64`) and Linux (`x64`); build from source with Rust on Windows and Linux (`arm64`). | Reads the Android UI accessibility tree with `{ ref, seq }` refs, `[focused]` state badges for D-pad navigation, TV remote and Wear OS keys, plus ASCII and Unicode typing. | Chrome and WebView CDP, including `phone browser call`. | Free locally, no account, no model API key, no telemetry. |
| Optional `--cloud` | Same flat control commands against hosted Lusor Cloud iPhones and Cloud Androids using `LUSOR_API_KEY`. | Same control commands, `{ ref, seq }` refs, and `phone mcp` tools for unattended, Linux-accessible, or parallel runs with real App Store and Play Store apps. | `phone --cloud --device <id> browser ws` (or `cdp ws`) returns the Cloud Android CDP WebSocket URL (`tabs`, `eval`, `url`, and `call` are local-only). | Optional Lusor Cloud account and credits when you pass `--cloud`. |

Native iOS 27+ accessibility tree and HID input are built directly into the single `phone` binary with no Xcode, no WebDriverAgent, and no separate `phone-ios` binary required. `PHONE_IOS_DRIVER_BIN` remains an optional override, `--wda-url <url>` supports older iOS runners and Xcode Simulators, and local `vphone-cli` 3.x VMs are auto-discovered over `vphone.sock` (or targeted via `--vphone-sock` / loopback `--vphone-url`). Carryseed is a separate local Mac iOS userland sandbox with OCR-only screens and no encrypted App Store apps; `phone-cli` stays the single CLI and MCP across physical iPhones, Xcode Simulators, local `vphone-cli` 3.x VMs, Android, and `--cloud` with native accessibility trees and generational refs.

## 1-prompt agent setup

Paste this prompt into Claude Code, Codex, Cursor, Gemini CLI, OpenClaw, Hermes, or Pi:

```text
Install phone-cli (`npm install -g phone-cli`, or run each command below with `npx -y phone-cli`), register the skill (`phone skill install`, or `phone skill install --agent <claude|codex|cursor|gemini|openclaw|hermes|pi> --scope user`, or `phone skill install --dir <client-skills-dir>`), run `phone doctor`, and walk me through connecting my iPhone or Android phone using https://github.com/lusor-ai/phone-cli/blob/main/skills/phone/onboarding.md and https://github.com/lusor-ai/phone-cli/blob/main/skills/phone/install.md.
```

Running `phone skill install` without `--agent` or `--dir`/`--target` scans your home directory (`--scope user`, default) or current workspace (`--scope project`) for existing agent roots (`.claude`, `.codex`, `.cursor`, `.gemini`, `.openclaw`, `.hermes`, `.pi/agent` or `.pi`, and `.agents`), installs the full 4-file skill bundle into every detected agent directory in one command, and reports every installed path. When none of those directories exist yet, it falls back to `.agents/skills/phone/SKILL.md`. You can also target one specific agent with `--agent <name>` or a custom folder with `--dir <dir>` (alias `--target <dir>`).

```bash
phone skill show
phone skill install
phone skill install --agent claude --scope user
phone skill install --agent codex --scope user
phone skill install --agent cursor --scope project
phone skill install --agent gemini --scope user
phone skill install --agent openclaw --scope user
phone skill install --agent hermes --scope user
phone skill install --agent pi --scope user
phone skill install --dir ./custom-skills-dir
```

`phone skill install` embeds and installs all 4 bundled files together (`SKILL.md`, `onboarding.md`, `install.md`, and `setup-prompt.md`).

### MCP server setup

`phone mcp` starts a stdio JSON-RPC 2.0 MCP server locally, or against Lusor Cloud phones when you pass `--cloud`. It exposes 16 MCP tool names (15 tools listed in `tools/list` plus the backwards-compatible `phone_cdp` alias):

- **Core control and browser (13 tool names).** `phone_devices`, `phone_doctor`, `phone_snapshot`, `phone_read`, `phone_tap`, `phone_type`, `phone_swipe`, `phone_scroll`, `phone_press`, `phone_open`, `phone_screenshot`, and `phone_browser` (with `phone_cdp` kept as an alias).
- **Read-only inline app maps (3 tools).** `phone_map_show`, `phone_map_route`, and `phone_map_validate`. The three `phone_map_*` MCP tools accept inline `map` JSON objects only and reject host file `path` arguments for safety; use local CLI `phone map` to read files on disk.

Install in 1 click or 1 line:

- **Cursor:** [Install in Cursor](https://cursor.com/en/install-mcp?name=phone-cli&config=eyJjb21tYW5kIjoibnB4IiwiYXJncyI6WyIteSIsInBob25lLWNsaSIsIm1jcCJdfQ==)
- **VS Code:** [Install in VS Code](https://insiders.vscode.dev/redirect/mcp/install?name=phone-cli&config=%7B%22type%22%3A%22stdio%22%2C%22command%22%3A%22npx%22%2C%22args%22%3A%5B%22-y%22%2C%22phone-cli%22%2C%22mcp%22%5D%7D)
- **Pi:** run `pi install npm:pi-phone-cli` (native zero-dependency Pi extension with 18 flat `phone_*` tools, `/phone` command, and bundled `SKILL.md`)
- **Claude Code marketplace:** run `/plugin install phone-cli --marketplace lusor-ai/phone-cli`

```bash
# Pi (native extension + skill)
pi install npm:pi-phone-cli

# Claude Code (1-line MCP install)
claude mcp add phone-cli -- npx -y phone-cli mcp

# Codex (1-line MCP install)
codex mcp add phone-cli -- npx -y phone-cli mcp
```

Or add the stdio server directly to any MCP client config:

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
| `--device <id-or-name>`, `-d <id-or-name>` | Target a specific phone by device ID, custom alias (`phone devices rename`), or display name. When omitted, auto-selects the sole ready local phone. |
| `--platform <ios\|android>` | Restrict device resolution to `ios` (also accepts `iphone`) or `android`. |
| `--wda-url <url>` | Connect to an isolated WebDriverAgent runner URL (tunnel, USB `iproxy`, or iOS Simulator) instead of native iOS 27+. |
| `--vphone-sock <path>` | Connect directly to a local `vphone-cli` 3.x Unix socket (`vphone.sock`; also configurable via `VPHONE_SOCK`). |
| `--vphone-url <url>` | Connect to a loopback-only `vphone-cli` 3.x HTTP RPC endpoint (`http://127.0.0.1:<port>`, optional `VPHONE_API_TOKEN`; also configurable via `VPHONE_API_URL`). Non-loopback URLs are rejected. |
| `--cloud` | Run the command against Lusor Cloud phones using `LUSOR_API_KEY`. |
| `--session <name>`, `--id <name>` | Override the default per-device session stored in `~/.phone-cli/sessions/`. |
| `--format <compact\|markdown\|json>` | Select output format (`compact`, `markdown`, `md`, or `json`; `phone map show` also accepts `mermaid`). |
| `--json` | Emit strict JSON output instead of compact text. |

### Commands

All 20 flat CLI commands live in `v0.6.0`:

| Command | Usage | Description |
| --- | --- | --- |
| `devices` | `phone devices [rename <id-or-name> <alias> \| rename <id-or-name> --clear \| unname <id-or-name> \| wifi [id-or-name]]` | List connected local Apple devices (iPhones, iPads, Simulators, `vphone-cli` 3.x virtual iOS/iPadOS/tvOS/watchOS/visionOS guests), Android devices (phones, tablets, Android TV, Fire TV, Wear OS), or workspace devices with `--cloud`, including `formFactor` and `deviceOs` metadata in compact, Markdown, and JSON output; save custom aliases (`~/.phone-cli/devices.json`); enable iPhone Wi-Fi lockdown access from the CLI. |
| `doctor` | `phone doctor [ios\|android\|cloud]` | Check driver health, transport readiness, actionable `phone wda start` hints on macOS, and credentials for `ios`, `android`, or `cloud`. |
| `wda` | `phone wda setup [--simulator] [--team <id>] [--bundle-prefix <id>] [--wda-source <dir>] [--rebuild] [--timeout-s <n>]` / `phone wda start [--port <n>] [--simulator] [--team <id>] [--bundle-prefix <id>] [--wda-source <dir>] [--rebuild] [--foreground] [--timeout-s <n>]` / `phone wda stop [--port <n>] [--timeout-s <n>]` / `phone wda status [--port <n>]` | macOS Xcode WebDriverAgent auto-setup and lifecycle manager for pre-iOS 27 iPhones (with in-process `usbmuxd` forwarding) and booted iOS/iPhone Simulators. Local-only, CLI-only. |
| `snapshot` | `phone snapshot [-i] [--screenshot [path]] [--base64]` (alias `phone tree`) | Read the active UI accessibility tree and stamp `seq` plus `e0..eN` element refs. Pass `-i` for interactive elements only, and `--screenshot` to capture a PNG in the same call. |
| `read` | `phone read [-i] [--screenshot [path]] [--base64]` | Read the active screen as clean Markdown by default (override with `--format compact` or `--json`), with optional `--screenshot` capture. |
| `tap` | `phone tap <ref> [--seq <n>]` / `phone tap <x> <y>` / `phone tap --text\|--desc\|--res <val> [--index <n>]` | Tap a snapshot ref with optional `seq` guard, exact coordinates, or a live 0-based selector. |
| `type` | `phone type <text> [--ref <eN> [--seq <n>] \| --text\|--desc\|--res <val> [--index <n>]] [--clear] [--submit]` | Enter ASCII or Unicode text into the focused field or a targeted element, with optional `seq` guard, 0-based selector `--index`, clear, and submit. |
| `swipe` | `phone swipe <x1> <y1> <x2> <y2> [--ms <n>]` / `phone swipe <up\|down\|left\|right> [--ms <n>]` | Perform a coordinate swipe or a directional swipe, with optional duration in milliseconds (`--ms`, `1` to `60000`, default `300`). |
| `scroll` | `phone scroll <up\|down\|left\|right> [--amount <0.05..0.95>]` | Scroll in a direction by a screen fraction (recommended `0.05` to `0.95`, accepted `(0.0, 1.0]`, default `0.6`). |
| `press` | `phone press <key>` | Send a core key (`home`, `back`, `enter`, `backspace`, `tab`, `escape`, `up`, `down`, `left`, `right`, `recent`, `search`, `volume-up`, `volume-down`, `power`), TV D-pad or media remote key (`dpad_up`, `dpad_down`, `dpad_left`, `dpad_right`, `dpad_center`/`select`/`ok`, `menu`, `play_pause`, `media_play`, `media_pause`, `media_next`, `media_prev`, `rewind`, `fast_forward`, `channel_up`, `channel_down`, `mute`, `captions`, `guide`, `info`), or Wear OS / Watch key (`stem_primary`/`crown`/`watch_button`, `stem_1`, `stem_2`, `stem_3`, `sleep`, `wakeup`). |
| `open` | `phone open <app-or-url>` | Launch an app by bundle ID, package name, app alias, or URL. |
| `screenshot` | `phone screenshot [path] [--base64]` | Save a PNG screenshot to the given path or a default file path, or print base64-encoded PNG data with `--base64`. |
| `browser` (`cdp`) | `phone browser <tabs\|ws\|url [new-url]\|eval <js>\|call <method> [params-json]> [--port <n>] [--tab <id-or-index>] [--protocol <webkit\|cdp>] [--cdp-compat]` | Inspect browser tabs, print or serve WebSocket endpoints, evaluate JavaScript, read or navigate URLs, or send raw JSON-RPC calls across Android Chrome/WebViews and the iOS 27+ WebKit Inspector bridge. `--protocol <webkit\|cdp>` and `--cdp-compat` apply only to `phone browser ws` (cannot combine `--protocol webkit` with `--cdp-compat`). In `--cloud` mode, only `ws` with `--device <id>` is supported (Cloud Android CDP WebSocket URL). |
| `map` | `phone map <show\|route\|validate\|sanitize\|record> ...` | Render (`--format compact\|markdown\|json\|mermaid`), route (`--to`, `--app`, `--from-title`, `--max-depth`), validate (`--strict`), scrub PII and raw point edges (`--out`, `--in-place`, `--drop-points`), or record (`--out`, `--steps`, `--interval-ms`, `--sanitize`, local-only) canonical `app-map.json` files. |
| `walk` | `phone walk [--app <app>] [--max-steps <n>] [--max-depth <n>] [--out <path>] [--checkpoint <path>] [--resume <path>] [--sanitize] [--dry-run]` | Explore a local app via BFS with zero LLM API keys, a safety denylist, and atomic checkpoints (`0600`). Local-only. |
| `live` | `phone live [--port <0..65535>] [--interval-ms <100..10000>] [--read-only] [--open]` | Serve a local `127.0.0.1` browser Live View with interactive element overlays, browser-only animated tap rings, directional swipe trails, and top action banner for both browser and local CLI/MCP actions (screenshots stay clean), a one-click Stop button, CSRF-protected controls, and copyable `phone` commands. Local-only. |
| `record` | `phone record [--out <dir>] [--max-steps <1..500>] [--interval-ms <200..10000>] [--duration-s <1..600>] [--video] [--audio [--audio-device <name>]] [--sanitize] [--script]` | Record timestamped UI steps (`0600` `steps.json`) and PNG keyframes into a private `0700` directory, with optional `recording.mp4`, `audio.wav`, PII redaction, and `0700` `replay.sh`. Local-only (rejects `--cloud`). If a recording process is forcibly terminated mid-run, use a fresh `--out` directory or remove `.phone-record.lock` only after confirming no recorder is running. |
| `watch` | `phone watch <recording-dir-or-video> [--ocr auto\|tesseract\|byok\|none] [--transcribe auto\|whisper\|none] [--byok-url <url>] [--byok-model <name>] [--max-frames <1..500>] [--fps <0.1..10.0>] [--loop-threshold <2..20>] [--out <path>] [--format compact\|markdown\|json]` | Analyze a `phone record` directory or standalone video file offline for scene changes and stall or period 2 to 4 cycle loops in pure Rust, plus optional local `tesseract` OCR, local Whisper audio transcription (`PHONE_CLI_WHISPER_MODEL`), or opt-in BYOK vision OCR (`https://` or loopback `http://` `--byok-url` plus `--byok-model` and `PHONE_CLI_API_KEY` or `OPENAI_API_KEY`; zero network calls otherwise). Local-only, CLI-only (rejects `--cloud`). |
| `skill` | `phone skill [show\|install] [--agent claude\|codex\|cursor\|gemini\|openclaw\|hermes\|pi] [--scope user\|project] [--target\|--dir <dir>]` | Print or install all 4 bundled `phone-cli` agent skill files (`SKILL.md`, `onboarding.md`, `install.md`, `setup-prompt.md`). When `--agent` and `--target`/`--dir` are omitted, auto-detects installed local agent directories (falling back to `.agents/skills/phone/SKILL.md` if none exist) and reports every installed path. |
| `mcp` | `phone mcp` | Start the stdio JSON-RPC 2.0 MCP server locally or with `--cloud` (16 tool names: 15 listed in `tools/list` plus `phone_cdp` alias). |

## Need unattended or parallel phones?

Local mode runs on your own iPhone, Android device, or emulator with no account and no model key. When you need unattended runs, clean wipes, or parallel phones, create `LUSOR_API_KEY` at [app.lusor.ai](https://app.lusor.ai) and pass `--cloud` to run control commands and `phone mcp` against Lusor Cloud iPhones and Cloud Androids. In `--cloud` mode, browser inspection supports `phone --cloud --device <id> browser ws` (or `cdp ws`) for Cloud Android while `tabs`, `eval`, `url`, and `call` are local-only; `map record`, `walk`, `live`, `record`, and `watch` are local-only (use the hosted Cloud Live View in the Lusor dashboard for Cloud Phones). Source lives at [github.com/lusor-ai/phone-cli](https://github.com/lusor-ai/phone-cli), `phone-cli` documentation lives at [docs.phone-cli.dev](https://docs.phone-cli.dev), and Lusor Cloud documentation lives at [docs.lusor.ai](https://docs.lusor.ai).

## Good to know

- **Prebuilt binaries vs source builds.** Prebuilt `v0.6.0` archives ship for macOS (`arm64`, `x64`) and Linux (`x64`). On Windows and Linux (`arm64`), build from source with Rust (`git clone https://github.com/lusor-ai/phone-cli && cd phone-cli/crates && cargo build --release -p phone-cli`).
- **iOS 27+ vs older iOS and Simulators.** Real iPhones on iOS 27+ work over USB, Wi-Fi, or Tailscale with zero Xcode and zero WebDriverAgent. Pre-iOS 27 iPhones (such as iOS 26) and booted iOS/iPhone Simulators use `phone wda` on macOS with Xcode, or `--wda-url <url>` against an external WebDriverAgent runner. `phone devices` also discovers and classifies booted iPad, Apple TV, Apple Watch, and Vision Pro Simulators on macOS.
- **Local privacy by default.** Local commands require no Lusor account, no model API key, and emit no telemetry. Cloud calls run only when you pass `--cloud` with `LUSOR_API_KEY`.

## Companion packages

- `pi-phone-cli` ([npm](https://www.npmjs.com/package/pi-phone-cli)). Native zero-dependency Pi extension and skill wrapping `phone-cli` (`pi install npm:pi-phone-cli`).
- [`blood-phone`](https://github.com/lusor-ai/blood-phone) ([npm](https://www.npmjs.com/package/blood-phone)). The first phone control built in Blood (1.45 MiB stripped single binary, 1.17 ms cold startup, zero external dependencies).
- `device-cli` ([npm](https://www.npmjs.com/package/device-cli), [crates.io](https://crates.io/crates/device-cli)). Multi-device wrapper over `phone-cli` across phones, tablets, TVs, watches, simulators, emulators, and local `vphone-cli` 3.x guests.
- `tvos-cli` ([npm](https://www.npmjs.com/package/tvos-cli), [crates.io](https://crates.io/crates/tvos-cli)). Wrapper over `phone-cli` with Apple platform defaults for tvOS and TV remote workflows.
- `watchos-cli` ([npm](https://www.npmjs.com/package/watchos-cli), [crates.io](https://crates.io/crates/watchos-cli)). Wrapper over `phone-cli` with Apple platform defaults for watchOS workflows.
- `wear-cli` ([npm](https://www.npmjs.com/package/wear-cli), [crates.io](https://crates.io/crates/wear-cli)). Wrapper over `phone-cli` with Android platform defaults and Wear OS key examples.

## Contributing

`github.com/lusor-ai/phone-cli` is the pull request home for the CLI, platform drivers, documentation, and sanitized app maps (`app_maps/<app>/app-map.json`). Report a reproducible issue with sanitized command output at [github.com/lusor-ai/phone-cli/issues](https://github.com/lusor-ai/phone-cli/issues), and read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. App map pull requests follow [app_maps/SCHEMA.md](app_maps/SCHEMA.md) and must pass `phone map validate <path> --strict`.

Until the app skills catalog cutover completes, mobile app skills go to [github.com/lusor-ai/lusor](https://github.com/lusor-ai/lusor) following [CONTRIBUTING.md#app-skills](https://github.com/lusor-ai/lusor/blob/main/CONTRIBUTING.md#app-skills). Submit new skills and hiring challenges under `skills-unverified/<app>/SKILL.md`, and submit verified updates under `skills/<app>/`.

## Credits

`phone-cli` builds on these open-source projects and standards:

- [`idevice`](https://github.com/jkcoxson/idevice) and [`jktcp`](https://github.com/jkcoxson/jktcp) by Jackson Coxson (MIT License). CoreDevice tunnel, RSD, DDI/Cryptex1, HID, and WebInspector protocol stack powering zero-Xcode iOS 27+ control.
- Android Platform Tools (`adb` and `uiautomator`) and Chrome DevTools Protocol (CDP). Android device control, UI accessibility tree, and browser inspection.
- [Appium WebDriverAgent](https://github.com/appium/WebDriverAgent) (BSD-3-Clause). Optional `--wda-url` fallback for older iOS versions and iOS Simulators.
- [Model Context Protocol (MCP)](https://modelcontextprotocol.io). Stdio JSON-RPC 2.0 server exposed by `phone mcp`.

**Why it exists.** Coding agents already drive terminals and browsers well, while real phones still stall behind Xcode signing, brittle OCR loops, and one-off scripts. `phone-cli` puts real iPhones, Android devices, simulators, and optional cloud phones behind one fast binary, one accessibility-tree ref model, and one stdio MCP server.
