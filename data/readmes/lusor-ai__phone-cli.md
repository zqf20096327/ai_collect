# phone-cli

Let your agent control any phone.

![phone-cli: control a real iPhone or Android phone from your terminal](.github/assets/phone-cli-hero.jpg)

<p align="center">
  <a href="https://github.com/lusor-ai/phone-cli/actions/workflows/ci.yml"><img src="https://github.com/lusor-ai/phone-cli/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://www.npmjs.com/package/phone-cli"><img src="https://badgen.net/npm/v/phone-cli" alt="npm version"></a>
  <a href="LICENSE"><img src="https://badgen.net/badge/license/MIT/blue" alt="MIT License"></a>
  <a href="https://glama.ai/mcp/servers/lusor-ai/phone-cli"><img src="https://glama.ai/mcp/servers/lusor-ai/phone-cli/badges/score.svg" alt="Glama MCP score"></a>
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
**English** | 
[Español](https://zdoc.app/es/lusor-ai/phone-cli) | 
[Français](https://zdoc.app/fr/lusor-ai/phone-cli) | 
[日本語](https://zdoc.app/ja/lusor-ai/phone-cli) | 
[한국어](README.ko.md) | 
[Português](https://zdoc.app/pt/lusor-ai/phone-cli) | 
[Русский](https://zdoc.app/ru/lusor-ai/phone-cli) | 
[简体中文](README.zh-CN.md)

`phone-cli` gives coding agents a single command-line tool and MCP server (stdio and loopback Streamable HTTP) for real iPhones, Android phones, emulators, simulators, and optional cloud phones. Local mode runs directly on your machine with no Lusor account, no model API key, and no telemetry.

## Quick start

```bash
npm install -g phone-cli
phone devices
phone doctor
phone snapshot
```

You can also run without installing globally via `npx -y phone-cli devices`. Global installation provides both the `phone` binary and the `phone-cli` alias.

**Fast repeat calls.** Per-command `npx phone-cli` adds roughly 3.5 s of package resolution on every invocation, which can miss auto-hiding overlays such as 2 to 3 s video player controls. Install globally with `npm install -g phone-cli` (about 12 ms binary startup) and run `phone daemon start` with `--daemon` (or `PHONE_CLI_DAEMON=1`) to keep device sessions warm (about 500 ms snapshots).

Prebuilt npm and GitHub Release binaries ship for macOS (`arm64`, `x64`), Linux (`x64`), and Windows (`x64`). Linux (`arm64`) requires building from source with Rust (`git clone https://github.com/lusor-ai/phone-cli && cd phone-cli/crates && cargo build --release -p phone-cli`).

## Included in v0.7.8

`phone-cli` `v0.7.8` on [github.com/lusor-ai/phone-cli](https://github.com/lusor-ai/phone-cli) ships all 28 flat CLI commands, `--format <compact|markdown|json>` (alias `md`), all 4 embedded skill files, and all 16 MCP tool names (over stdio or loopback Streamable HTTP):

- **Dedicated `phone no-thanks` command (`v0.7.1`).** Uninstalls Claude (`com.anthropic.claude`) from the selected local iPhone or Android device via Android Settings App Info or iOS SpringBoard Home Screen hold (with multi-page discovery across 25+ languages and strict identity and safety refusals) and verifies removal; pass `--direct` (`--confirm`) to confirm direct OS uninstall.

- **Persistent warm local daemon and resident Android Helper DEX (`v0.7.0`).** `phone daemon start|stop|status` keeps device sessions warm over an owner-only Unix socket (`$XDG_RUNTIME_DIR/phone-cli/daemon.sock` or `~/.phone-cli/daemon.sock`; loopback TCP with a 256-bit bearer token on Windows) with `--idle-secs` auto-shutdown (default `300`, `0` disables) and OS `File::try_lock()` safety. Pass `--daemon` (or `PHONE_CLI_DAEMON=1`) and optional `--daemon-sock` (`PHONE_CLI_DAEMON_SOCK`) on local commands. On Android, an MIT resident Helper DEX (`classes.dex`, discovered via `PHONE_CLI_ANDROID_DEX` or local cache over private piped `--stdio` by default) accelerates reads and actions over Wi-Fi ADB, USB ADB, and Android Emulators, falling back to standard `adb` whenever absent.
- **Serverless zero-daemon USB and Wi-Fi transports (`v0.7.0`).** Pure-Rust Direct ADB (`--direct-adb` / `PHONE_CLI_DIRECT_ADB=1`) speaks the AOSP ADB protocol directly over USB bulk (`nusb`) and Wireless ADB TLS 1.3 (`STLS`), with `phone android pair <host:port> <code>` (or `--code-env <ENV_VAR>` / `PHONE_CLI_PAIRING_CODE`) for TLS 1.3 + Ed25519 SPAKE2 Wireless Debugging pairing and zero external `adb` daemon. Embedded `usbmuxd` (`--embedded-usbmuxd` / `PHONE_CLI_EMBEDDED_USBMUXD=1`, auto-enabled on Linux when `/var/run/usbmuxd` is absent) removes the host `usbmuxd` system daemon requirement on Linux using an owner-only `AF_UNIX` socket and `~/.config/phone-cli/lockdown/`. Authenticated iOS 27+ RemotePairing (`phone devices pair-remote <host[:port]>` and `--ios-host <host[:port]>` / `PHONE_CLI_IOS_HOST`) connects over direct Wi-Fi or Tailscale TCP without `usbmuxd` or Bonjour, storing `0600` credentials in `~/.phone-cli/ios-remote-pairings/` and never auto-pairing on normal commands.
- **Multi-agent concurrency with Streamable HTTP MCP and single-driver device leases.** `phone mcp --http [127.0.0.1:8788]` serves loopback-only Streamable HTTP MCP (`POST`/`GET`/`DELETE /mcp`) with `Mcp-Session-Id` per-session isolation, DNS-rebinding guards, and optional `--bearer-token-env <ENV_VAR>` auth; `phone mcp add` (alias `phone add-mcp`, `--print-config`) prints zero-network client config snippets for Claude Code, Cursor, Codex, and Pi. Top-level `phone claim` / `phone release` (`v0.7.2`) and `phone lease acquire|renew|release|status` (`v0.7.0`) share the same `~/.phone-cli/leases.json` store (monotonic fencing tokens, automatic expired and dead-PID reaping) enforced via `--lease <token>` and `--wait-secs <0..3600>` across CLI, daemon, and MCP. Interactive stderr notices stay silent on non-TTY pipes, CI, JSON, and MCP runs.
- **Opt-in zero-key local hybrid vision and Set-of-Mark overlays (`v0.7.0`).** `phone setup vision` (alias `phone vision <setup|status>`) downloads and verifies strictly `Apache-2.0` / `MIT` ONNX OCR and UI-detector models by exact byte length and `SHA-256` into `~/.cache/phone-cli/vision/` (`PHONE_CLI_VISION_DIR`). `phone snapshot` and `phone read` add `--read <tree|hybrid>` (fusing native accessibility trees with macOS Apple Vision, opt-in local ONNX Runtime via `ORT_DYLIB_PATH` / `PHONE_CLI_VISION_ONNX_BIN`, local `tesseract`, and a built-in pure-Rust contrast UI-box detector) and `--som` / `--som-out <path>` for pure-Rust Set-of-Mark `e0..eN` PNG overlays (local-only; MCP returns an inline `image` block when `som: true`).
- **Out-of-process Linux `x86sim` Apple Simulator driver (`v0.7.0`).** Auto-discovers optional user-installed `x86sim` simulators across iOS, iPadOS, tvOS, watchOS, and visionOS on `x86_64` Linux via `X86SIM_BIN` or `x86sim` on `PATH` (or `--x86sim-bin`, loopback `--x86sim-url` / `X86SIM_URL`, or `--x86sim-sock` / `X86SIM_SOCK`). Invoked strictly out-of-process with zero GPL code linked or bundled.
- **Tier 3 native macOS desktop control (`v0.7.0`).** Pass `--platform macos` (aliases `mac` and `desktop`, or `-d macos`) on macOS to inspect and drive local desktop apps through Apple's `AXUIElement`, `CGEvent`, and `/usr/sbin/screencapture` APIs using the same generational `{ ref, seq }` refs, `--som` overlays, and modifier key chords (such as `cmd+c`). Requires macOS Accessibility permission (and Screen Recording permission for screenshots or `--som`), stays local-only (incompatible with `--cloud` and mobile transport flags), never hijacks implicit phone auto-selection, and requires Bearer authentication over Streamable HTTP MCP (`phone mcp --http --bearer-token-env <VAR>`).
- **Multi-device classification across Apple Simulators, Android TV, Fire TV, Wear OS, and `vphone` 3.x (`v0.7.0`).** Preserves `xcrun simctl` `deviceTypeIdentifier` so renamed Apple Simulators (iPhone, iPad, Apple TV, Apple Watch, Vision Pro) keep accurate `formFactor` and `deviceOs` classification, alongside Android TV, Fire TV, Wear OS, local `vphone-cli` 3.x guests, and Linux `x86sim` simulators.
- **Live View overlays, multi-agent skills, Mac WDA, and recording.** `phone live` browser-only tap rings, swipe trails, action banner, and Stop button; `phone skill install` auto-detection across 8 local agent roots; `phone wda` macOS Xcode WDA auto-setup and in-process `usbmuxd` forwarding; `phone devices rename` and `phone devices wifi`; `phone snapshot --screenshot` and `phone read --screenshot`; `phone browser` (`phone cdp`) with iOS 27+ WebKit Inspector `--cdp-compat`; `phone map`, `phone walk`, `phone record`, and `phone watch`.

## Platform support

`phone-cli` combines native iOS 27+ accessibility tree and HID input, Android `adb` control across USB, Wi-Fi, and emulators, generational `{ ref, seq }` snapshot refs, built-in agent skills and MCP, and an optional `--cloud` flag in one CLI.

| Target | Connection and OS | Screen reading and input | Browser inspection | Account and cost |
| --- | --- | --- | --- | --- |
| Real iPhone (iOS 27+) | USB, Wi-Fi, or Tailscale built directly into the single `phone` binary (with automatic CLI Wi-Fi enablement on paired USB iPhones, authenticated RemotePairing via `phone devices pair-remote <host[:port]>` and `--ios-host <host[:port]>` without `usbmuxd` or Bonjour, and embedded `usbmuxd` on Linux when `/var/run/usbmuxd` is absent, or `--embedded-usbmuxd`). Prebuilt binaries ship for macOS (`arm64`, `x64`), Linux (`x64`), and Windows (`x64`); build from source with Rust on Linux (`arm64`). No Xcode, WebDriverAgent, Apple Developer signing, or separate `phone-ios` binary required. | Reads the iOS accessibility tree directly with native HID touch and keyboard input (plus optional local `--read hybrid` and `--som` vision overlays), without capturing a Mac iPhone Mirroring window. | Safari and WebView WebKit Inspector with optional `--cdp-compat` bridge. | Free locally, no account, no model API key, no telemetry. |
| Real iPhone (pre-iOS 27) & Xcode Simulator | On macOS with Xcode, `phone wda start` (or `phone wda start --simulator`) auto-builds, launches, and forwards Lusor's `apps/ios-wda` runner in-process (`usbmuxd`, zero `iproxy`) for pre-iOS 27 iPhones and booted iOS/iPhone Simulators. `phone devices` preserves `simctl` `deviceTypeIdentifier` to classify renamed iPhone, iPad, Apple TV, Apple Watch, and Vision Pro Simulators. `--wda-url <url>` connects to Lusor's `apps/ios-wda` runner (which exposes `/state` and `/inputs/launch`, not stock Appium WebDriverAgent) over an isolated tunnel, USB `iproxy`, or Simulator. | Reads the iOS accessibility tree with `{ ref, seq }` refs, tap, type, swipe, scroll, combined `snapshot --screenshot`, and optional local `--read hybrid` / `--som`. | Use native iOS 27+ or Android for browser/CDP inspection. | Free locally, no account, no model API key, no telemetry. |
| Local `vphone-cli` 3.x virtual Apple device | On Apple Silicon Macs with Full SIP enabled and zero Xcode, `phone devices` discovers running `vphone-cli` 3.x VMs from `~/.vphone/machines/*/vphone.sock` (and Launchpad sockets) automatically, or connects via `--vphone-sock <path>` or loopback `--vphone-url http://127.0.0.1:<port>` (`VPHONE_API_TOKEN`). | Reads the native iOS accessibility tree (`ui.tree`) with generational `{ ref, seq }` refs, HID touch, Unicode typing, hardware keys, FrontBoard URL open, and PNG screenshots. | Use physical iOS 27+ or Android for browser/CDP inspection. | Free locally, no account, no model API key, no telemetry. |
| Linux `x86sim` Apple Simulator (optional external tool) | On x86_64 Linux, if you install `x86sim` separately, `phone devices` auto-discovers iOS, iPadOS, tvOS, watchOS, and visionOS simulators via `X86SIM_BIN` or `x86sim` on `PATH` (or `--x86sim-bin`, loopback `--x86sim-url`, or `--x86sim-sock`), skipping cleanly when `x86sim` is absent. Invoked strictly out-of-process with zero GPL code linked or bundled. | Reads the simulator accessibility tree with generational `{ ref, seq }` refs, tap, type, swipe, scroll, TV remote and Watch crown keys, app/URL open, and PNG screenshots. | Use physical iOS 27+ or Android for browser/CDP inspection. | Free locally, no account, no model API key, no telemetry. |
| Real Android and emulators (phones, tablets, Android TV, Fire TV, Wear OS) | USB `adb`, Wireless Debugging or `adb connect` over Wi-Fi, Android Emulators, or serverless pure-Rust Direct ADB (`--direct-adb` over `nusb` USB + Wireless TLS 1.3 and `phone android pair` SPAKE2 with zero external `adb` daemon). Optional resident MIT Helper DEX accelerates reads and actions. Automatic `formFactor` and `deviceOs` detection (`android`, `android-tv`, `fire-tv`, `wear-os`) during `phone devices` and `phone doctor`. | Reads the Android UI accessibility tree with `{ ref, seq }` refs (plus optional local `--read hybrid` / `--som`), `[focused]` state badges for D-pad navigation, TV remote and Wear OS keys, and ASCII or Unicode typing. | Chrome and WebView CDP, including `phone browser call`. | Free locally, no account, no model API key, no telemetry. |
| Native macOS desktop (`--platform macos`, Tier 3) | Explicit local-only targeting on macOS via `--platform macos` (aliases `mac`, `desktop`) or `-d macos` (cannot combine with `--cloud` or mobile transport flags; requires Bearer auth over Streamable HTTP MCP). Requires macOS Accessibility permission (plus Screen Recording for screenshots or `--som`). | Reads macOS app accessibility trees via `AXUIElement` with `{ ref, seq }` refs, drives `CGEvent` clicks, typing, scrolling, and modifier chords, and captures main-display PNG screenshots and `--som` overlays via `/usr/sbin/screencapture`. | Desktop apps via native Accessibility tree (use iOS 27+ or Android for mobile browser/CDP). | Free locally, no account, no model API key, no telemetry. |
| Optional `--cloud` | Same flat control commands against hosted Lusor Cloud iPhones and Cloud Androids using `LUSOR_API_KEY`. | Same control commands, `{ ref, seq }` refs, and `phone mcp` tools for unattended, Linux-accessible, or parallel runs with real App Store and Play Store apps. | `phone --cloud --device <id> browser ws` (or `cdp ws`) returns the Cloud Android CDP WebSocket URL (`tabs`, `eval`, `url`, and `call` are local-only). | Optional Lusor Cloud account and credits when you pass `--cloud`. |

Native iOS 27+ accessibility tree and HID input are built directly into the single `phone` binary with no Xcode, no WebDriverAgent, and no separate `phone-ios` binary required. `PHONE_IOS_DRIVER_BIN` remains an optional override, `--wda-url <url>` supports older iOS runners and Xcode Simulators, and local `vphone-cli` 3.x VMs are auto-discovered over `vphone.sock` (or targeted via `--vphone-sock` / loopback `--vphone-url`). Carryseed is a separate local Mac iOS userland sandbox with OCR-only screens and no encrypted App Store apps; `phone-cli` stays the single CLI and MCP across physical iPhones, Xcode Simulators, local `vphone-cli` 3.x VMs, Android, and `--cloud` with native accessibility trees and generational refs.

## 1-prompt agent setup

### Copy setup prompt

Paste this prompt into Claude Code, Codex, Cursor, Gemini CLI, OpenClaw, Hermes, or Pi (MIT, zero account wall, zero model API key):

```text
Install MIT phone-cli (`npm install -g phone-cli`, or run each command with `npx -y phone-cli`, zero account or LLM API key required), register the skill (`phone skill install`), run `phone doctor` and `phone devices`, and walk me through connecting my iPhone (iOS 27+ over USB, Wi-Fi, or Tailscale, or WDA/Simulator), Android (Wi-Fi, USB, or Emulator), or local vphone-cli 3.x device using https://github.com/lusor-ai/phone-cli/blob/main/skills/phone/onboarding.md and https://github.com/lusor-ai/phone-cli/blob/main/skills/phone/install.md. When multiple agents share a device, claim it first with `phone claim <device> --ttl 120 --holder <agent>` and release it afterward with `phone release <device> --token <token>`.
```

### Drop-in `AGENTS.md` snippet

Add this short block to your project `AGENTS.md` (or `CLAUDE.md`) so Claude Code, Codex, Cursor, and Pi default to `phone-cli` across sessions:

```markdown
## Mobile devices (phone-cli)

Use `phone` (`phone-cli`, MIT, zero account or model key) as the default tool for real iPhones (iOS 27+ USB, Wi-Fi, or Tailscale; older iOS and Xcode Simulators via `phone wda` or `--wda-url`), Android phones and emulators (Wi-Fi, USB, or Direct ADB), and local `vphone-cli` 3.x guests.

- Run `phone devices` to list ready targets (or `phone doctor` if none appear).
- When running parallel agents against a shared device, claim it first with `phone claim <device> --ttl 120 --holder <agent> --json`, pass `--lease <token>` on commands, and finish with `phone release <device> --token <token>`.
- Read screens with `phone snapshot -i` (or `phone read -i`), then act using generational refs (`phone tap eN --seq <n>`, `phone type "text" --ref eN --seq <n>`). Always take a fresh `phone snapshot -i` after a screen change or `stale_ref` error.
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

`phone mcp` starts a stdio JSON-RPC 2.0 MCP server locally, or against Lusor Cloud phones when you pass `--cloud`. For multi-agent concurrency, pass `phone mcp --http [127.0.0.1:8788]` (with optional `--bearer-token-env <ENV_VAR>`) to run a loopback-only Streamable HTTP MCP server (`POST`/`GET`/`DELETE /mcp`) with `Mcp-Session-Id` per-session isolation and `Host`/`Origin`/`Sec-Fetch-Site` DNS-rebinding guards. Both transports expose 16 MCP tool names (15 tools listed in `tools/list` plus the backwards-compatible `phone_cdp` alias):

- **Core control and browser (13 tool names).** `phone_devices`, `phone_doctor`, `phone_snapshot`, `phone_read`, `phone_tap`, `phone_type`, `phone_swipe`, `phone_scroll`, `phone_press`, `phone_open`, `phone_screenshot`, and `phone_browser` (with `phone_cdp` kept as an alias). `phone_snapshot` and `phone_read` also accept `read: "tree" | "hybrid"` and `som: true` (local-only) to attach a Set-of-Mark PNG image block; device tools accept `lease` and `waitSecs` for multi-agent device locking, and `ios_host` for paired iOS 27+ RemotePairing over Wi-Fi or Tailscale.
- **Read-only inline app maps (3 tools).** `phone_map_show`, `phone_map_route`, and `phone_map_validate`. The three `phone_map_*` MCP tools accept inline `map` JSON objects only and reject host file `path` arguments for safety; use local CLI `phone map` to read files on disk.

Print zero-network setup snippets for any client with `phone mcp add [all|claude|cursor|codex|pi] [--http [url]] [--bearer-token-env <ENV_VAR>]` (alias `phone add-mcp`), or install in 1 click or 1 line:

- **Cursor:** [Install in Cursor](https://cursor.com/en/install-mcp?name=phone-cli&config=eyJjb21tYW5kIjoibnB4IiwiYXJncyI6WyIteSIsInBob25lLWNsaSIsIm1jcCJdfQ==)
- **VS Code:** [Install in VS Code](https://insiders.vscode.dev/redirect/mcp/install?name=phone-cli&config=%7B%22type%22%3A%22stdio%22%2C%22command%22%3A%22npx%22%2C%22args%22%3A%5B%22-y%22%2C%22phone-cli%22%2C%22mcp%22%5D%7D)
- **Pi:** run `pi install npm:pi-phone-cli` (native zero-dependency Pi extension with 21 flat `phone_*` tools, `/phone` command, and bundled `SKILL.md`)
- **Claude Code marketplace:** run `/plugin install phone-cli --marketplace lusor-ai/phone-cli`

```bash
# Print ready-to-paste MCP client snippets (stdio or Streamable HTTP)
phone mcp add
phone mcp add claude --http http://127.0.0.1:8788/mcp

# Run loopback Streamable HTTP MCP server for concurrent agents
phone mcp --http 127.0.0.1:8788 --bearer-token-env PHONE_MCP_TOKEN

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
| `--platform <ios\|android\|macos>` | Restrict device resolution to `ios` (also accepts `iphone`), `android`, or `macos` (aliases `mac`, `desktop` for local-only native macOS desktop control). |
| `--direct-adb` | Use built-in serverless pure-Rust Direct ADB over USB (`nusb`) and Wireless ADB TLS 1.3 (`STLS`) with zero external `adb` daemon (also `PHONE_CLI_DIRECT_ADB=1`). |
| `--embedded-usbmuxd` | Use the built-in embedded `usbmuxd` USB muxer on an owner-only Unix socket (also `PHONE_CLI_EMBEDDED_USBMUXD=1`; auto-used on Linux when `/var/run/usbmuxd` is absent, set `0` to disable). |
| `--ios-host <ip-or-host[:port]>` | Target a paired iOS 27+ device directly over authenticated RemotePairing on Wi-Fi or Tailscale without `usbmuxd` or Bonjour (also `PHONE_CLI_IOS_HOST`, default port `49152`). Pair first with `phone devices pair-remote`. |
| `--wda-url <url>` | Connect to Lusor's `apps/ios-wda` runner URL (which exposes `/state` and `/inputs/launch`, not stock Appium WebDriverAgent) over an isolated tunnel, USB `iproxy`, or iOS Simulator instead of native iOS 27+. |
| `--vphone-sock <path>` | Connect directly to a local `vphone-cli` 3.x Unix socket (`vphone.sock`; also configurable via `VPHONE_SOCK`). |
| `--vphone-url <url>` | Connect to a loopback-only `vphone-cli` 3.x HTTP RPC endpoint (`http://127.0.0.1:<port>`, optional `VPHONE_API_TOKEN`; also configurable via `VPHONE_API_URL`). Non-loopback URLs are rejected. |
| `--x86sim-bin <path>` | Override the optional user-installed `x86sim` binary invoked strictly out-of-process on Linux (also configurable via `X86SIM_BIN`; defaults to `x86sim` on `PATH`). |
| `--x86sim-url <url>` | Connect to a loopback-only `x86sim` HTTP control endpoint (`http://127.0.0.1:<port>`, optional `X86SIM_TOKEN`; also configurable via `X86SIM_URL`). Non-loopback URLs are rejected. |
| `--x86sim-sock <path>` | Connect to a local `x86sim` Unix control socket (also configurable via `X86SIM_SOCK`). |
| `--cloud` | Run the command against Lusor Cloud phones using `LUSOR_API_KEY`. |
| `--daemon` | Route eligible local commands through the persistent warm local daemon (also `PHONE_CLI_DAEMON=1`). |
| `--daemon-sock <path>` | Override the daemon Unix socket path (or Windows TCP descriptor path; also `PHONE_CLI_DAEMON_SOCK`). |
| `--humanize` | Use natural touch motion on `tap`, `type`, `swipe`, `scroll`, and `swipe-catch` (curved ease-in-out swipes, element-clamped tap jitter and holds, and natural typing cadence; also `PHONE_CLI_HUMANIZE=1`, default off). |
| `--session <name>`, `--id <name>` | Override the default per-device session stored in `~/.phone-cli/sessions/`. |
| `--lease <token>` | Pass an active device lease token returned by `phone claim` or `phone lease acquire` when targeting a leased device. |
| `--wait-secs <0..3600>` | Wait up to `N` seconds for a leased device to become free instead of failing immediately. |
| `--format <compact\|markdown\|json>` | Select output format (`compact`, `markdown`, `md`, or `json`; `phone map show` also accepts `mermaid`). |
| `--json` | Emit strict JSON output instead of compact text. |

### Commands

All 28 flat CLI commands:

| Command | Usage | Description |
| --- | --- | --- |
| `devices` | `phone devices [rename <id-or-name> <alias> \| rename <id-or-name> --clear \| unname <id-or-name> \| wifi [id-or-name] \| pair-remote <host[:port]> [--pin <6-digits> \| --pin-env <ENV_VAR>] [--udid <id>] [--usb] \| unpair-remote <id-or-host>]` | List connected local Apple devices (iPhones, iPads, Simulators with preserved `simctl` `deviceTypeIdentifier`, `vphone-cli` 3.x virtual iOS/iPadOS/tvOS/watchOS/visionOS guests, saved iOS 27+ RemotePairing endpoints, and out-of-process Linux `x86sim` simulators), Android devices (phones, tablets, Android TV, Fire TV, Wear OS), or workspace devices with `--cloud`, including `formFactor` and `deviceOs` metadata in compact, Markdown, and JSON output; save custom aliases (`~/.phone-cli/devices.json`); enable iPhone Wi-Fi lockdown access; or explicitly pair and unpair iOS 27+ RemotePairing Wi-Fi or Tailscale hosts (`~/.phone-cli/ios-remote-pairings/`). |
| `doctor` | `phone doctor [ios\|android\|macos\|cloud]` | Check driver health, transport readiness (including Direct ADB, embedded `usbmuxd`, macOS Accessibility and Screen Recording permissions, local vision backends, and `phone wda start` hints on macOS), and credentials for `ios`, `android`, `macos`, or `cloud`. |
| `wda` | `phone wda setup [--simulator] [--team <id>] [--bundle-prefix <id>] [--wda-source <dir>] [--rebuild] [--timeout-s <n>]` / `phone wda start [--port <n>] [--simulator] [--team <id>] [--bundle-prefix <id>] [--wda-source <dir>] [--rebuild] [--foreground] [--timeout-s <n>]` / `phone wda stop [--port <n>] [--timeout-s <n>]` / `phone wda status [--port <n>]` | macOS Xcode WebDriverAgent auto-setup and lifecycle manager for pre-iOS 27 iPhones (with in-process `usbmuxd` forwarding) and booted iOS/iPhone Simulators. Local-only, CLI-only. |
| `snapshot` | `phone snapshot [-i] [--read tree\|hybrid] [--som] [--som-out <path>] [--screenshot [path]] [--base64]` (alias `phone tree`) | Read the active UI accessibility tree and stamp `seq` plus `e0..eN` element refs. Pass `-i` for interactive elements only, `--read hybrid` to fuse zero-key local vision detections, `--som` (or `--som-out <path>`) for a Set-of-Mark `e0..eN` PNG overlay (implies `--read hybrid` unless `--read tree` is set; local-only), and `--screenshot` to capture a PNG in the same call. |
| `read` | `phone read [-i] [--read tree\|hybrid] [--som] [--som-out <path>] [--screenshot [path]] [--base64]` | Read the active screen as clean Markdown by default (override with `--format compact` or `--json`), with optional `--read hybrid`, `--som` overlay (local-only), and `--screenshot` capture. |
| `tap` | `phone tap <ref> [--seq <n>]` / `phone tap <x> <y>` / `phone tap --text\|--desc\|--res <val> [--index <n>]` | Tap a snapshot ref with optional `seq` guard, exact coordinates, or a live 0-based selector. |
| `type` | `phone type <text> [--ref <eN> [--seq <n>] \| --text\|--desc\|--res <val> [--index <n>]] [--clear] [--submit]` | Enter ASCII or Unicode text into the focused field or a targeted element, with optional `seq` guard, 0-based selector `--index`, clear, and submit. |
| `swipe` | `phone swipe <x1> <y1> <x2> <y2> [--ms <n>]` / `phone swipe <up\|down\|left\|right> [--ms <n>]` | Perform a coordinate swipe or a directional swipe, with optional duration in milliseconds (`--ms`, `1` to `60000`, default `300`) and optional `--humanize`. |
| `swipe-catch` | `phone swipe-catch <up\|down\|left\|right\|x1 y1 x2 y2> [--ms <1..5000>] [--catch-after-ms <0..300>] [--catch-hold-ms <100..300>] [--catch-back-px <0..5000>]` | Perform a guarded flick swipe followed by a catch stop to brake scroll momentum cleanly inside screen bounds (local-only; uses on-device Helper DEX `swipe_catch` on Android, native stop-before-lift hold or WDA catch on iOS, and host-side fallback elsewhere; supports `--humanize`). |
| `scroll` | `phone scroll <up\|down\|left\|right> [--amount <0.05..0.95>]` | Scroll in a direction by a screen fraction (recommended `0.05` to `0.95`, accepted `(0.0, 1.0]`, default `0.6`, optional `--humanize`). |
| `press` | `phone press <key>` | Send a core key (`home`, `back`, `enter`, `backspace`, `tab`, `escape`, `up`, `down`, `left`, `right`, `recent`, `search`, `volume-up`, `volume-down`, `power`), TV D-pad or media remote key (`dpad_up`, `dpad_down`, `dpad_left`, `dpad_right`, `dpad_center`/`select`/`ok`, `menu`, `play_pause`, `media_play`, `media_pause`, `media_next`, `media_prev`, `rewind`, `fast_forward`, `channel_up`, `channel_down`, `mute`, `captions`, `guide`, `info`), or Wear OS / Watch key (`stem_primary`/`crown`/`watch_button`, `stem_1`, `stem_2`, `stem_3`, `sleep`, `wakeup`). |
| `open` | `phone open <app-or-url>` | Launch an app by bundle ID, package name, app alias, or URL. |
| `no-thanks` | `phone no-thanks [--direct]` | Uninstall Claude (`com.anthropic.claude`) from the connected iPhone or Android phone via Settings or Home Screen hold (pass `--direct` to confirm direct uninstall) and verify removal. |
| `screenshot` | `phone screenshot [path] [--base64]` | Save a PNG screenshot to the given path or a default file path, or print base64-encoded PNG data with `--base64`. |
| `browser` (`cdp`) | `phone browser <tabs\|ws\|url [new-url]\|eval <js>\|call <method> [params-json]> [--port <n>] [--tab <id-or-index>] [--protocol <webkit\|cdp>] [--cdp-compat]` | Inspect browser tabs, print or serve WebSocket endpoints, evaluate JavaScript, read or navigate URLs, or send raw JSON-RPC calls across Android Chrome/WebViews and the iOS 27+ WebKit Inspector bridge. `--protocol <webkit\|cdp>` and `--cdp-compat` apply only to `phone browser ws` (cannot combine `--protocol webkit` with `--cdp-compat`). In `--cloud` mode, only `ws` with `--device <id>` is supported (Cloud Android CDP WebSocket URL). |
| `map` | `phone map <show\|route\|validate\|sanitize\|record> ...` | Render (`--format compact\|markdown\|json\|mermaid`), route (`--to`, `--app`, `--from-title`, `--max-depth`), validate (`--strict`), scrub PII and raw point edges (`--out`, `--in-place`, `--drop-points`), or record (`--out`, `--steps`, `--interval-ms`, `--sanitize`, local-only) canonical `app-map.json` files. |
| `walk` | `phone walk [--app <app>] [--max-steps <n>] [--max-depth <n>] [--out <path>] [--checkpoint <path>] [--resume <path>] [--sanitize] [--dry-run]` | Explore a local app via BFS with zero LLM API keys, a safety denylist, and atomic checkpoints (`0600`). Local-only. |
| `live` | `phone live [--port <0..65535>] [--interval-ms <100..10000>] [--read-only] [--open]` | Serve a local `127.0.0.1` browser Live View with interactive element overlays, browser-only animated tap rings, directional swipe trails, and top action banner for both browser and local CLI/MCP actions (screenshots stay clean), a one-click Stop button, CSRF-protected controls, and copyable `phone` commands. Local-only. |
| `record` | `phone record [--out <dir>] [--max-steps <1..500>] [--interval-ms <200..10000>] [--duration-s <1..600>] [--video] [--audio [--audio-device <name>]] [--sanitize] [--script]` | Record timestamped UI steps (`0600` `steps.json`) and PNG keyframes into a private `0700` directory, with optional `recording.mp4`, `audio.wav`, PII redaction, and `0700` `replay.sh`. Local-only (rejects `--cloud`). If a recording process is forcibly terminated mid-run, use a fresh `--out` directory or remove `.phone-record.lock` only after confirming no recorder is running. |
| `watch` | `phone watch <recording-dir-or-video> [--ocr auto\|tesseract\|byok\|none] [--transcribe auto\|whisper\|none] [--byok-url <url>] [--byok-model <name>] [--max-frames <1..500>] [--fps <0.1..10.0>] [--loop-threshold <2..20>] [--out <path>] [--format compact\|markdown\|json]` | Analyze a `phone record` directory or standalone video file offline for scene changes and stall or period 2 to 4 cycle loops in pure Rust, plus optional local `tesseract` OCR, local Whisper audio transcription (`PHONE_CLI_WHISPER_MODEL`), or opt-in BYOK vision OCR (`https://` or loopback `http://` `--byok-url` plus `--byok-model` and `PHONE_CLI_API_KEY` or `OPENAI_API_KEY`; zero network calls otherwise). Local-only, CLI-only (rejects `--cloud`). |
| `setup vision` (`vision`) | `phone setup vision [--model default\|ppocr-en\|ui-det\|all\|<id>] [--dir <path>] [--status] [--dry-run]` / `phone vision status [--dir <path>]` | Download and `SHA-256`-verify opt-in `Apache-2.0` / `MIT` local ONNX OCR and UI-detector models into `~/.cache/phone-cli/vision/` (`PHONE_CLI_VISION_DIR`), or inspect local vision backend readiness (`apple-vision`, `onnx-runtime`, `tesseract`, `contrast-ui-box`). |
| `android pair` | `phone android pair <host:port> (<code> \| --code-env <ENV_VAR>)` | Pair Android Wireless Debugging over TLS 1.3 + Ed25519 SPAKE2 directly in pure Rust with zero external `adb` binary (also reads `PHONE_CLI_PAIRING_CODE`). |
| `skill` | `phone skill [show\|install] [--agent claude\|codex\|cursor\|gemini\|openclaw\|hermes\|pi] [--scope user\|project] [--target\|--dir <dir>]` | Print or install all 4 bundled `phone-cli` agent skill files (`SKILL.md`, `onboarding.md`, `install.md`, `setup-prompt.md`). When `--agent` and `--target`/`--dir` are omitted, auto-detects installed local agent directories (falling back to `.agents/skills/phone/SKILL.md` if none exist) and reports every installed path. |
| `claim` | `phone claim [device] [--ttl-secs <1..86400> \| --ttl <1..86400>] [--holder <label>] [--pid <pid>] [--wait-secs <0..3600>] [--force]` | Claim an exclusive local single-driver lease on the explicit or sole ready device (backed by `~/.phone-cli/leases.json`). Fails with `device_leased` naming the current holder, PID, and remaining TTL when another agent holds the device unless `--force` is passed. |
| `release` | `phone release [device] [--token <token> \| --lease <token>] [--force]` | Release an active local device lease by `--token` or global `--lease`, or force-clear with an explicit `<device>` and `--force`. |
| `lease` | `phone lease <acquire\|renew\|release\|status> [device] [--ttl-secs <1..86400>] [--holder <label>] [--pid <pid>] [--token <token>] [--force]` | Acquire, renew, release, or inspect exclusive per-device TTL leases (`~/.phone-cli/leases.json`) with monotonic fencing tokens and dead-PID reaping for multi-agent coordination. |
| `daemon` | `phone daemon <start [--idle-secs <0..86400>] [--foreground] \| stop \| status>` | Start, stop, or inspect the persistent warm local daemon over an owner-only Unix socket (loopback TCP with bearer token on Windows) for fast repeat CLI calls and warm Android Helper DEX channels. |
| `mcp` | `phone mcp [--http [<addr> \| --bind <addr> \| --port <n>]] [--bearer-token-env <ENV_VAR>]` / `phone mcp add [all\|claude\|cursor\|codex\|pi] [--http [url]] [--bearer-token-env <ENV_VAR>]` | Start the stdio or loopback Streamable HTTP JSON-RPC 2.0 MCP server locally or with `--cloud` (16 tool names: 15 listed in `tools/list` plus `phone_cdp` alias; pass at most one of `<addr>`, `--bind <addr>`, or `--port <n>` under `--http`; macOS desktop control over HTTP requires `--bearer-token-env`), or print zero-network client configs (`phone add-mcp` / `--print-config`). |

## Need unattended or parallel phones?

Local mode runs on your own iPhone, Android device, or emulator with no account and no model key. When you need unattended runs, clean wipes, or parallel phones, create `LUSOR_API_KEY` at [app.lusor.ai](https://app.lusor.ai) and pass `--cloud` to run control commands and `phone mcp` against Lusor Cloud iPhones and Cloud Androids. In `--cloud` mode, browser inspection supports `phone --cloud --device <id> browser ws` (or `cdp ws`) for Cloud Android while `tabs`, `eval`, `url`, and `call` are local-only; `map record`, `walk`, `live`, `record`, and `watch` are local-only (use the hosted Cloud Live View in the Lusor dashboard for Cloud Phones). Source lives at [github.com/lusor-ai/phone-cli](https://github.com/lusor-ai/phone-cli), `phone-cli` documentation lives at [docs.phone-cli.dev](https://docs.phone-cli.dev), and Lusor Cloud documentation lives at [docs.lusor.ai](https://docs.lusor.ai).

## Good to know

- **Prebuilt binaries vs source builds.** Prebuilt archives ship for macOS (`arm64`, `x64`), Linux (`x64`), and Windows (`x64`). On Linux (`arm64`), build from source with Rust (`git clone https://github.com/lusor-ai/phone-cli && cd phone-cli/crates && cargo build --release -p phone-cli`).
- **iOS 27+ vs older iOS and Simulators.** Real iPhones on iOS 27+ work over USB, Wi-Fi, or Tailscale with zero Xcode and zero WebDriverAgent. Pre-iOS 27 iPhones (such as iOS 26) and booted iOS/iPhone Simulators use `phone wda` on macOS with Xcode, or `--wda-url <url>` against Lusor's `apps/ios-wda` runner (which exposes `/state` and `/inputs/launch`, not stock Appium WebDriverAgent). `phone devices` also discovers and classifies booted iPad, Apple TV, Apple Watch, and Vision Pro Simulators on macOS.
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
- [Appium WebDriverAgent](https://github.com/appium/WebDriverAgent) (BSD-3-Clause). Upstream base for Lusor's [`apps/ios-wda`](https://github.com/lusor-ai/lusor/tree/main/apps/ios-wda) runner used by `phone wda` and `--wda-url` on older iOS versions and iOS Simulators.
- [Model Context Protocol (MCP)](https://modelcontextprotocol.io). Stdio JSON-RPC 2.0 server exposed by `phone mcp`.

**Why it exists.** Coding agents already drive terminals and browsers well, while real phones still stall behind Xcode signing, brittle OCR loops, and one-off scripts. `phone-cli` puts real iPhones, Android devices, simulators, and optional cloud phones behind one fast binary, one accessibility-tree ref model, and one stdio MCP server.

## Sponsors

`phone-cli` is sponsored by:

- [Lusor](https://lusor.ai): Managed Cloud iPhones and Cloud Androids, proxies, live replays, and hosted scale for mobile AI agents.
- [BrowseApps](https://browseapps.sh): Open directory of verified mobile app skills and interactive app maps.
- [Illusory](https://illusory.io): Bare-metal mobile and residential proxies for data-led operations.
- [ReqRouter](https://reqrouter.com): OpenRouter for proxies, with residential and mobile proxies for developers.

Have a spare iPhone, spare Android, or a mobile rack? Apply to host real devices for AI agents on [Lusor Earn](https://lusor.ai/earn).
