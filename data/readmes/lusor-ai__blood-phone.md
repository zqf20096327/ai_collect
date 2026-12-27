# blood-phone

<p align="center">
  <a href="https://github.com/lusor-ai/blood-phone/actions/workflows/ci.yml"><img src="https://github.com/lusor-ai/blood-phone/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://www.npmjs.com/package/blood-phone"><img src="https://badgen.net/npm/v/blood-phone" alt="npm version"></a>
  <a href="LICENSE"><img src="https://badgen.net/badge/license/MIT/blue" alt="License: MIT"></a>
  <a href="https://blood-lang.org"><img src="https://badgen.net/badge/written%20in/Blood/B91C1C" alt="Written in Blood"></a>
</p>

<p align="center">
  <a href="https://x.com/lusor_ai"><img src="https://shieldcn.dev/badge/Follow_on_X-000000.svg?size=sm&logoColor=fff&logo=x" alt="Follow on X"></a>
  <a href="https://discord.gg/9tET4gQPV4"><img src="https://shieldcn.dev/badge/Join_the_Discord-5865F2.svg?size=sm&logoColor=fff&logo=discord" alt="Join the Discord"></a>
  <a href="https://lusor.ai"><img src="https://shieldcn.dev/badge/Visit_lusor.ai-111111.svg?size=sm&logoColor=fff" alt="Visit lusor.ai"></a>
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#compared-with-appium-410">Appium comparison</a> ·
  <a href="#cli-commands">Commands</a> ·
  <a href="#mcp-server">MCP (1-click)</a> ·
  <a href="#benchmarks">Benchmarks</a>
</p>

<!-- Keep these links. Translations will automatically update with the README. -->
[Deutsch](https://zdoc.app/de/lusor-ai/blood-phone) | 
[English](https://zdoc.app/en/lusor-ai/blood-phone) | 
[Español](https://zdoc.app/es/lusor-ai/blood-phone) | 
[Français](https://zdoc.app/fr/lusor-ai/blood-phone) | 
[日本語](https://zdoc.app/ja/lusor-ai/blood-phone) | 
[한국어](README.ko.md) | 
[Português](https://zdoc.app/pt/lusor-ai/blood-phone) | 
[Русский](https://zdoc.app/ru/lusor-ai/blood-phone) | 
[中文](https://zdoc.app/zh/lusor-ai/blood-phone)

![blood-phone: control iPhone and Android phones from your terminal](.github/assets/blood-phone-hero.jpg)

The first phone control built in Blood. A single 1.45 MiB pure-Blood binary for controlling Android and iPhone devices from the terminal or MCP.

`blood-phone` has zero third-party dependencies, zero `std.Unsafe`, zero C FFI, and zero Blood TLS or cryptography. It compiles with Blood `0.0.22` into one native executable with a 1.17 ms median cold start, generational `{ ref, seq }` snapshot refs, Markdown screen output, and a built-in stdio JSON-RPC 2.0 MCP server.

- **Binary size.** 1.45 MiB stripped (`1,518,992` bytes, Linux x86_64)
- **Cold startup.** 1.17 ms median (`--version`, 25 runs)
- **Dependencies.** 0 external crates or packages, 0 `std.Unsafe`, 0 C FFI
- **Protocols.** Fixed-argv local Android `adb`, loopback HTTP iPhone WebDriverAgent (`--wda-url`), and stdio JSON-RPC 2.0 MCP (11 tools)

### Compared with Appium 4.1.0

| Metric | Appium 4.1.0 (`xcuitest` + `uiautomator2`) | `blood-phone` 0.1.0 | Difference |
| --- | ---: | ---: | ---: |
| Install footprint | 142 MiB (15,419 files) | 1.45 MiB (1 binary) | 98x smaller |
| Cold `--version` startup (median of 25) | 621 ms | 1.17 ms | Over 500x faster |
| External packages | 205 packages | 0 packages | Zero dependencies |

Measured on Linux x86_64 (AMD EPYC 7F72, Node 22.23.4) with `npm i --omit=dev --ignore-scripts appium appium-xcuitest-driver appium-uiautomator2-driver`. Appium is a full WebDriver server supporting many drivers, and both tools require `adb` for Android and WebDriverAgent for iPhone. Startup numbers measure cold `--version` process startup, not tap latency.

> Blood `0.0.22` is a pre-alpha language and compiler. For production zero-Xcode native iOS 27+ control, browser CDP, or optional cloud phones, use the Rust [phone-cli](https://github.com/lusor-ai/phone-cli) binary or [lusor.ai](https://lusor.ai).

## Quick start

Install the prebuilt binary with `curl`:

```sh
curl -fsSL https://raw.githubusercontent.com/lusor-ai/blood-phone/main/install.sh | sh
```

Or run through `npx` (downloads and verifies the platform binary by SHA-256 on first run):

```sh
npx -y blood-phone devices
npx -y blood-phone doctor
npx -y blood-phone read -i
```

Or install the standalone Pi package ([`pi-blood-phone`](https://www.npmjs.com/package/pi-blood-phone)) for 11 `blood_phone_*` tools and `/blood-phone` inside Pi:

```sh
pi install npm:pi-blood-phone
```

Verify your environment and read your phone screen:

```bash
blood-phone doctor
blood-phone devices
blood-phone snapshot -i
blood-phone read -i
```

## Build from source

Requires the Blood `0.0.22` toolchain (`blood` on `PATH`).

```bash
blood --all-errors check
blood lint
blood test
blood build --release -o ./blood-phone
```

## CLI commands

![blood-phone terminal output for Android and iPhone control](.github/assets/blood-phone-demo.png)

Every command prints compact text by default, or Markdown on `read`. Pass `--format compact`, `--format markdown` (alias `md`), or `--format json` (or `--json`) anywhere in the argument list.

```bash
# Inspect attached phones and local drivers
blood-phone --version
blood-phone devices --json
blood-phone doctor

# Read the screen with generational seq and e0..eN refs
blood-phone snapshot -i
blood-phone snapshot --format md
blood-phone read -i

# Tap by snapshot ref, coordinates, or 0-based live selector
blood-phone tap e4 --seq 1
blood-phone tap 540 659
blood-phone tap --text "Network & internet" --index 0

# Type text into the focused field or a targeted element
blood-phone type "wifi"
blood-phone type "wifi" --ref e2 --seq 2 --clear --submit

# Swipe, scroll, press keys, open apps or URLs, and capture PNG screenshots
blood-phone swipe up --ms 250
blood-phone swipe 540 1600 540 600 --ms 300
blood-phone scroll down --amount 0.4
blood-phone press back
blood-phone press home
blood-phone open com.android.settings
blood-phone open https://example.com
blood-phone screenshot ./screen.png
blood-phone screenshot --base64 --json

# Start the built-in pure-Blood stdio MCP server
blood-phone mcp

# Deterministic offline XML formatting
blood-phone format --file bench/fixtures/medium_feed.xml --format default
blood-phone format --file bench/fixtures/medium_feed.xml --format compact
blood-phone format --file bench/fixtures/medium_feed.xml --format markdown --seq 1
```

### Markdown output

`blood-phone read` and `blood-phone snapshot --format markdown` print clean Markdown that preserves stamped `eN` refs across turns:

```markdown
# com.android.settings

> seq: 1 | screen: 1080x2400

- [e0] text "Settings"
- **[e1]** button "Network & internet"
```

Interactive controls use bold ref labels (`**[e1]**`). Non-interactive nodes use plain ref labels (`[e0]`).

### Global flags

| Flag | Description |
| --- | --- |
| `-d`, `--device <id>` | Target an Android serial or loopback WDA URL when multiple devices are connected. |
| `--wda-url <url>` | Target an iPhone WebDriverAgent loopback `http://` URL (`127.0.0.1`, `localhost`, or `[::1]`). |
| `--session`, `--id <name>` | Session identifier for cross-turn snapshot persistence (auto-defaults per device). |
| `--format <fmt>` | Output format: `compact`, `markdown` (alias `md`), or `json`. |
| `--json` | Emit strict JSON on stdout for every command and error. |
| `-V`, `--version` | Print version. |
| `-h`, `--help` | Print root or per-command usage. |

### Command reference

| Command | Summary |
| --- | --- |
| `devices` | List local Android (`adb`) and loopback iPhone (WDA) devices. |
| `doctor` | Check the Blood runtime, Android `adb`, and loopback iPhone WDA readiness. |
| `snapshot` (`tree`) | Read the UI tree with monotonic `seq` and `e0..eN` refs. Pass `-i` for interactive elements only. |
| `read` | Read the UI tree as Markdown with `seq` and `e0..eN` refs. Pass `-i` for interactive elements only. |
| `tap` | Tap by snapshot ref (`e0 --seq 1`), coordinates (`x y`), or 0-based live selector (`--text`, `--desc`, `--res`, `--index`). |
| `type` | Type ASCII or Unicode text into the focused field or a target element (`--ref`, `--seq`, `--clear`, `--submit`). |
| `swipe` | Swipe by cardinal direction (`up`, `down`, `left`, `right`) or coordinates (`x1 y1 x2 y2`) with `--ms`. |
| `scroll` | Scroll content in a direction with `--amount` in `[0.05, 0.95]`. |
| `press` | Press `home`, `back`, `enter`, `backspace`, `tab`, `escape`, `up`, `down`, `left`, `right`, `recent`, `search`, `volume-up`, `volume-down`, or `power`. |
| `open` | Open an app alias, Android package or iOS bundle ID, or validated URL. |
| `screenshot` | Save a PNG screenshot to disk or emit RFC 4648 base64 (`--base64`). |
| `mcp` | Run the newline-delimited stdio JSON-RPC 2.0 MCP server. |
| `format` | Parse and format an Android `uiautomator dump` XML file offline. |

## MCP server

`blood-phone mcp` runs a pure-Blood stdio JSON-RPC 2.0 MCP server (`protocolVersion` `2025-03-26`). It reads newline-delimited requests with `std.io.StdinLineReader`, writes one response line per request with `std.io.StdoutWriter`, and flushes after every message without writing debug logs to stdout.

Install in one command for Claude Code or Codex:

```sh
claude mcp add blood-phone -- npx -y blood-phone mcp
codex mcp add blood-phone -- npx -y blood-phone mcp
```

Or install in one click in [Cursor](https://cursor.com/en/install-mcp?name=blood-phone&config=eyJjb21tYW5kIjoibnB4IiwiYXJncyI6WyIteSIsImJsb29kLXBob25lIiwibWNwIl19) or [VS Code](https://insiders.vscode.dev/redirect/mcp/install?name=blood-phone&config=%7B%22type%22%3A%22stdio%22%2C%22command%22%3A%22npx%22%2C%22args%22%3A%5B%22-y%22%2C%22blood-phone%22%2C%22mcp%22%5D%7D). In Claude Code, you can also run `/plugin install blood-phone --marketplace lusor-ai/blood-phone`.

Or add it manually to any stdio MCP host:

```json
{
  "mcpServers": {
    "blood-phone": {
      "command": "npx",
      "args": ["-y", "blood-phone", "mcp"]
    }
  }
}
```

If you installed the native binary via `install.sh`, set `"command": "blood-phone"` and `"args": ["mcp"]` to skip Node startup overhead completely.

### Exposed MCP tools

| Tool | Parameters | Description |
| --- | --- | --- |
| `phone_devices` | `wdaUrl?` | List local Android and loopback iPhone devices. |
| `phone_doctor` | `wdaUrl?` | Check local driver readiness. |
| `phone_snapshot` | `interactive?`, `format?` (`compact`, `markdown`, `json`), `device?`, `wdaUrl?`, `session?` | Capture a generational UI snapshot. |
| `phone_read` | `interactive?`, `device?`, `wdaUrl?`, `session?` | Capture the screen as clean Markdown. |
| `phone_tap` | `ref?`, `seq?`, `x?`, `y?`, `text?`, `desc?`, `res?`, `index?`, `device?`, `wdaUrl?`, `session?` | Tap by ref, coordinates, or 0-based live selector. |
| `phone_type` | `text`, `ref?`, `seq?`, `targetText?`, `desc?`, `res?`, `index?`, `clear?`, `submit?`, `device?`, `wdaUrl?`, `session?` | Type into the focused field or target element. |
| `phone_swipe` | `direction?`, `x1?`, `y1?`, `x2?`, `y2?`, `ms?`, `device?`, `wdaUrl?`, `session?` | Swipe by direction or coordinates. |
| `phone_scroll` | `direction`, `amount?`, `device?`, `wdaUrl?`, `session?` | Scroll the current screen. |
| `phone_press` | `key`, `device?`, `wdaUrl?`, `session?` | Press a hardware or keyboard key. |
| `phone_open` | `target`, `device?`, `wdaUrl?`, `session?` | Open an app alias, package or bundle ID, or URL. |
| `phone_screenshot` | `device?`, `wdaUrl?`, `session?` | Capture a PNG screenshot and return it as an inline MCP `image` block (does not write host files). |

On `stale_ref`, `tools/call` returns `isError: true` with both the readable fresh screen text in `content` and the full fresh snapshot object (`expectedSeq`, `currentSeq`, `screen`) in `structuredContent`, so the caller can pick the new ref and retry in one turn.

## Architecture and safety boundaries

- **Android (`src/adb.blood`).** Uses fixed-argv `adb` invocations through `std.sys.Process`. Works with Android phones over Wi-Fi (`adb connect` and Wireless Debugging), USB `adb`, and Android Emulators. Validates RFC 3986 schemes and POSIX single-quotes URL arguments passed to `adb shell am start`.
- **iPhone (`src/wda.blood`).** Speaks plain HTTP/1.1 over loopback TCP (`http://127.0.0.1:8100`, `http://localhost:8100`, or `http://[::1]:8100`) using `std.sys.Net` and `std.sys.Poll`. Works with WebDriverAgent over an isolated local tunnel (`--wda-url`), USB `iproxy`, or iOS Simulators. Rejects `https://`, embedded credentials, query strings, and non-loopback hosts.
- **Typed effects (`src/interact.blood`, `src/mcp.blood`).** Models device I/O as a Blood `service DeviceTransport` effect and MCP dispatch as `service McpExecutor`, so all interaction, stale-ref continuity, and JSON-RPC dispatch tests run against typed fake layers with zero host I/O.
- **Confined session state (`src/session.blood`).** Persists cross-turn snapshots atomically under `~/.blood-phone/sessions/` (or `BLOOD_PHONE_SESSION_DIR` / `PHONE_CLI_SESSION_DIR`) with `0700` directory mode checks, `0600` file permissions, non-blocking exclusive advisory locks, symlink rejection via `lstat`, and fail-closed device mismatch checks.
- **Blood safety invariants.** Zero `std.Unsafe`, zero C FFI, zero third-party packages, and zero Blood TLS or cryptographic code.

## Benchmarks

Measured on Linux x86_64 (AMD EPYC 7F72, Blood `0.0.22`, `rustc 1.94.1`, `bun 1.4.4`, `node v22.23.4`). Full methodology, SHA-256 parity checks, and caveats live in [BENCHMARKS.md](BENCHMARKS.md).

| Metric | TypeScript (Bun / Node) | Rust (`phone` / `lusor-format`) | Blood (`blood-phone`) |
| --- | ---: | ---: | ---: |
| Stripped release binary size | 102.34 MiB (Bun runtime) | 6.60 MiB `phone` / 0.53 MiB bench | 1.45 MiB |
| Cold `--version` startup (25-run median / p95) | 13.24 / 15.02 ms (Bun), 45.48 / 53.42 ms (Node wrapper) | 1.76 / 2.68 ms (`phone`), 1.32 / 2.09 ms (bench) | 1.17 / 1.68 ms |
| Single-shot CLI format (`medium_feed.xml`, median / p95) | 30.61 / 35.55 ms | 1.48 / 2.20 ms | 1.92 / 2.58 ms |
| In-process `large_catalog.xml` default (median / p95) | 5,957.5 / 8,583.8 us | 763.5 / 947.9 us | 1,547.9 / 2,091.1 us |
| In-process `large_catalog.xml` compact (median / p95) | 3,494.2 / 4,820.5 us | 496.2 / 561.0 us | 990.3 / 1,350.7 us |
| Output byte parity across 3 XML fixtures and 269 golden cases | Baseline | Exact match | Exact match |

## Good to know

- **Blood `0.0.22` is pre-alpha.** The compiler and standard library are young, so treat `blood-phone` as a fast local CLI and reference implementation rather than a hardened production runtime.
- **Prebuilt binaries ship for macOS Apple Silicon (`arm64`) and Linux (`x86_64`).** Other architectures require building from source with the Blood `0.0.22` toolchain.
- **No TLS or cloud mode inside the Blood binary.** Android runs through local `adb` (Wi-Fi, USB, or emulator) and iPhone runs through a local loopback WebDriverAgent URL (`--wda-url`). For zero-Xcode native iOS 27+, browser CDP, or `--cloud` phones, use [phone-cli](https://github.com/lusor-ai/phone-cli).

## Need zero-Xcode native iOS 27+ or managed Cloud Phones?

`blood-phone` covers deterministic local Android (`adb`) and loopback iPhone (WebDriverAgent) control with zero TLS and zero external dependencies.

- **Zero-Xcode native iOS 27+ and browser CDP.** Use [phone-cli](https://github.com/lusor-ai/phone-cli) (`npx phone-cli`). Its Rust binary includes native iOS 27+ CoreDevice accessibility trees and HID input over USB, Wi-Fi, or Tailscale without Xcode or WebDriverAgent, plus Safari and Chrome CDP and built-in agent skills.
- **Unattended or parallel Cloud Phones.** Use [Lusor](https://lusor.ai) for managed Cloud iPhones and Cloud Androids with Live View, replays, proxies, and `--cloud` in `phone-cli`.

## License

MIT. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

**Why it exists.** We build [Lusor](https://lusor.ai) to let AI agents control real iPhones and Android phones. We wanted to see how small and fast a zero-dependency phone CLI and MCP server could be when built in Blood.
