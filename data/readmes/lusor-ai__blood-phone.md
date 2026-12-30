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

The first phone control built in Blood. A single 1.53 MiB pure-Blood binary for controlling Android and iPhone devices from the terminal or MCP, with zero Xcode on iOS 27+.

`blood-phone` has zero third-party Blood packages, zero `std.Unsafe`, zero C FFI, and zero Blood TLS or cryptography. It compiles with Blood `0.0.22` into one native executable with a 1.17 ms median cold start, generational `{ ref, seq }` snapshot refs, Markdown screen output, and a built-in stdio JSON-RPC 2.0 MCP server.

- **Binary size:** 1.53 MiB stripped (`1,605,008` bytes, Linux x86_64)
- **Cold startup:** 1.17 ms median (`--version`, 25 runs)
- **Dependencies:** 0 external Blood packages, 0 `std.Unsafe`, 0 C FFI, 0 Blood TLS
- **Protocols:** fixed-argv local Android `adb` (phones, tablets, Android TV, Fire TV, Wear OS), zero-Xcode iOS 27+ companion `phone` helper (USB, Wi-Fi, Tailscale), native `vphone` 3.x (`3.6.0`) / `vphone-blood` Unix domain sockets (`~/.vphone/machines/*/vphone.sock`, `--vphone-sock`, `VPHONE_SOCK`), loopback HTTP iPhone WebDriverAgent (`--wda-url`), and stdio JSON-RPC 2.0 MCP (12 tools)

### Compared with Appium 4.1.0

| Metric | Appium 4.1.0 (`xcuitest` + `uiautomator2`) | `blood-phone` 0.4.0 | Difference |
| --- | ---: | ---: | ---: |
| Install footprint | 142 MiB (15,419 files) | 1.53 MiB (1 binary) | 93x smaller |
| Cold `--version` startup (median of 25) | 621 ms | 1.17 ms | Over 500x faster |
| External packages | 205 packages | 0 packages | Zero dependencies |

Measured on Linux x86_64 (AMD EPYC 7F72, Node 22.23.4) with `npm i --omit=dev --ignore-scripts appium appium-xcuitest-driver appium-uiautomator2-driver`. Appium is a full WebDriver server supporting many drivers; `blood-phone` uses `adb` for Android, the companion `phone` helper for zero-Xcode iOS 27+, and loopback WebDriverAgent for pre-iOS 27 or Simulators. Startup numbers measure cold `--version` process startup, not tap latency.

> Blood `0.0.22` is a pre-alpha language and compiler. For browser CDP, local Live View, recording, app maps, or optional cloud phones, use the Rust [phone-cli](https://github.com/lusor-ai/phone-cli) binary or [lusor.ai](https://lusor.ai).

## Quick start

Install the prebuilt binary with `curl` (also fetches the SHA-256-verified companion `phone` helper into `~/.blood-phone/bin/phone` when `phone` is not already on `PATH`; set `BLOOD_PHONE_NO_IOS_HELPER=1` to skip):

```sh
curl -fsSL https://raw.githubusercontent.com/lusor-ai/blood-phone/main/install.sh | sh
```

Or run through `npx` (downloads and verifies the platform binary and companion iOS 27+ helper by SHA-256 on first device run):

```sh
npx -y blood-phone devices
npx -y blood-phone doctor
npx -y blood-phone read -i
```

Or install the MIT Pi extension and skill (`pi-blood-phone`, 11 `blood_phone_*` tools with `/blood-phone`):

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

# Tap or long-tap by snapshot ref, coordinates, or 0-based live selector
blood-phone tap e4 --seq 1
blood-phone tap 540 659
blood-phone tap --text "Network & internet" --index 0
blood-phone long-tap e4 --seq 1 --ms 800

# Target a local vphone 3.x or vphone-blood Unix socket directly
blood-phone --vphone-sock ~/.vphone/machines/ios27/vphone.sock devices
blood-phone --vphone-sock ~/.vphone/machines/ios27/vphone.sock apps --filter running
blood-phone --vphone-sock ~/.vphone/machines/ios27/vphone.sock apps --bundle-id com.apple.Preferences
blood-phone --vphone-sock ~/.vphone/machines/ios27/vphone.sock snapshot -i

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
| `-d`, `--device <id-or-name>` | Target an Android serial, iOS 27+ UDID or device name, `vphone:<vm>` id, or loopback WDA URL when multiple devices are connected. |
| `--vphone-sock <path>` | Target a local `vphone` 3.x or `vphone-blood` Unix domain socket (`vphone.sock`; also honored via `VPHONE_SOCK`). |
| `--wda-url <url>` | Target an iPhone WebDriverAgent loopback `http://` URL (`127.0.0.1`, `localhost`, or `[::1]`). |
| `--session`, `--id <name>` | Session identifier for cross-turn snapshot persistence (auto-defaults per device). |
| `--format <fmt>` | Output format: `compact`, `markdown` (alias `md`), or `json`. |
| `--json` | Emit strict JSON on stdout for every command and error. |
| `-V`, `--version` | Print version. |
| `-h`, `--help` | Print root or per-command usage. |

### Command reference

| Command | Summary |
| --- | --- |
| `devices` | List local Android (`adb`), zero-Xcode iOS 27+ (native helper), local `vphone.sock`, and loopback iPhone (WDA) devices with `formFactor` and `deviceOs` metadata (`ios`, `ipados`, `tvos`, `watchos`, `visionos`, `android`, `android-tv`, `fire-tv`, `wear-os`). |
| `doctor` | Check the Blood runtime, Android `adb`, zero-Xcode iOS 27+ helper, local `vphone.sock`, and loopback iPhone WDA readiness. |
| `snapshot` (`tree`) | Read the UI tree with monotonic `seq` and `e0..eN` refs. Pass `-i` for interactive elements only (recovers Android wrapped-child, row, and identical-bounds sibling-overlay labels without altering bounds or emitting duplicate refs). |
| `read` | Read the UI tree as Markdown with `seq` and `e0..eN` refs. Pass `-i` for interactive elements only. |
| `tap` | Tap by snapshot ref (`e0 --seq 1`), coordinates (`x y`), or 0-based live selector (`--text`, `--desc`, `--res`, `--index`). Pass `--long [--ms <50..10000>]` to press and hold. |
| `long-tap` | Press and hold by snapshot ref, coordinates, or 0-based live selector (`--ms 50..10000`, default `600`). |
| `type` | Type ASCII or Unicode text into the focused field or a target element (`--ref`, `--seq`, `--clear`, `--submit`). Refuses horizontal tab (`\t`) upfront on Android, uses paced 12-char `input text` chunks, and prefers SDK-aware clipboard paste for 16+ char ASCII lines with automatic chunked fallback. |
| `swipe` | Swipe by cardinal direction (`up`, `down`, `left`, `right`) or coordinates (`x1 y1 x2 y2`) with `--ms`. |
| `scroll` | Scroll content in a direction with `--amount` in `[0.05, 0.95]`. |
| `press` | Press mobile, TV, or Watch remote keys (`home`, `back`, `enter`, `backspace`, `tab`, `space`, `escape`, `up`, `down`, `left`, `right`, `dpad-center`, `menu`, `recent`, `search`, `volume-up`, `volume-down`, `mute`, `power`, `play-pause`, `media-play`, `media-pause`, `media-next`, `media-prev`, `rewind`, `fast-forward`, `channel-up`, `channel-down`, `captions`, `guide`, `info`, `stem-primary`, `stem-1`, `stem-2`, `stem-3`, `sleep`, `wakeup`). |
| `open` | Open an app alias, Android package or iOS bundle ID, or validated URL. |
| `apps` | List guest apps on a `vphone` session (`--filter all\|user\|system\|running`, `--bundle-id <id>` with `3.6.0` server-side lookup and `3.5.x` fallback). |
| `screenshot` | Save a PNG screenshot to disk or emit RFC 4648 base64 (`--base64`). |
| `mcp` | Run the newline-delimited stdio JSON-RPC 2.0 MCP server. |
| `format` | Parse and format an Android `uiautomator dump` XML file offline. |

## MCP server

`blood-phone mcp` runs a pure-Blood stdio JSON-RPC 2.0 MCP server (`protocolVersion` `2025-03-26`). It reads newline-delimited requests with `std.io.StdinLineReader`, writes one response line per request with `std.io.StdoutWriter`, and flushes after every message without writing debug logs to stdout.

Add it to Claude Code, Cursor, Codex, or any stdio MCP host:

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
| `phone_devices` | `vphoneSock?`, `wdaUrl?` | List local Android, zero-Xcode iOS 27+, `vphone.sock`, and loopback iPhone devices with `formFactor` and `deviceOs`. |
| `phone_doctor` | `vphoneSock?`, `wdaUrl?` | Check local driver readiness. |
| `phone_snapshot` | `interactive?`, `format?` (`compact`, `markdown`, `json`), `device?`, `vphoneSock?`, `wdaUrl?`, `session?` | Capture a generational UI snapshot. |
| `phone_read` | `interactive?`, `device?`, `vphoneSock?`, `wdaUrl?`, `session?` | Capture the screen as clean Markdown. |
| `phone_tap` | `ref?`, `seq?`, `x?`, `y?`, `text?`, `desc?`, `res?`, `index?`, `long?`, `ms?`, `durationMs?`, `device?`, `vphoneSock?`, `wdaUrl?`, `session?` | Tap (or long-tap when `long: true` or `ms` is set) by ref, coordinates, or 0-based live selector. |
| `phone_long_tap` | `ref?`, `seq?`, `x?`, `y?`, `text?`, `desc?`, `res?`, `index?`, `ms?`, `durationMs?`, `device?`, `vphoneSock?`, `wdaUrl?`, `session?` | Press and hold by ref, coordinates, or 0-based live selector (`50..10000` ms, default `600`). |
| `phone_type` | `text`, `ref?`, `seq?`, `targetText?`, `desc?`, `res?`, `index?`, `clear?`, `submit?`, `device?`, `vphoneSock?`, `wdaUrl?`, `session?` | Type into the focused field or target element. |
| `phone_swipe` | `direction?`, `x1?`, `y1?`, `x2?`, `y2?`, `ms?`, `device?`, `vphoneSock?`, `wdaUrl?`, `session?` | Swipe by direction or coordinates. |
| `phone_scroll` | `direction`, `amount?`, `device?`, `vphoneSock?`, `wdaUrl?`, `session?` | Scroll the current screen. |
| `phone_press` | `key`, `device?`, `vphoneSock?`, `wdaUrl?`, `session?` | Press a mobile, TV, or Watch remote key. |
| `phone_open` | `target`, `device?`, `vphoneSock?`, `wdaUrl?`, `session?` | Open an app alias, package or bundle ID, or URL. |
| `phone_screenshot` | `device?`, `vphoneSock?`, `wdaUrl?`, `session?` | Capture a PNG screenshot and return it as an inline MCP `image` block (does not write host files). |

On `stale_ref`, `tools/call` returns `isError: true` with both the readable fresh screen text in `content` and the full fresh snapshot object (`expectedSeq`, `currentSeq`, `screen`) in `structuredContent`, so the caller can pick the new ref and retry in one turn.

## Pi package

Install the MIT Pi extension and bundled skill (`pi-blood-phone`) directly from npm:

```sh
pi install npm:pi-blood-phone
```

`pi-blood-phone` wraps the `blood-phone` binary with 11 flat `blood_phone_*` tools (`blood_phone_devices`, `blood_phone_doctor`, `blood_phone_snapshot`, `blood_phone_read`, `blood_phone_tap`, `blood_phone_type`, `blood_phone_swipe`, `blood_phone_scroll`, `blood_phone_press`, `blood_phone_open`, and inline-PNG `blood_phone_screenshot`), `/blood-phone [devices|doctor|snapshot|read]`, and zero tool-name collisions with `pi-phone-cli` or `@lusor/pi-phone-use`.

## Architecture and safety boundaries

- **Android (`src/adb_socket.blood`, `src/adb.blood`, `src/uiautomator.blood`).** Connects natively to the local ADB daemon over TCP (`127.0.0.1:5037`, honoring `ADB_SERVER_SOCKET` and `ANDROID_ADB_SERVER_PORT`) via `std.sys.Net` and `std.sys.Poll` for `host:devices-l`, `host:transport:<serial>`, `shell:<cmd>`, and `exec:<cmd>` (raw in-memory PNG screenshots with zero temp files). Falls back automatically to fixed-argv `adb` via `std.sys.Process` when the daemon is unreachable. Works with Android phones over Wi-Fi (`adb connect` and Wireless Debugging), USB `adb`, and Android Emulators. Hardens text input with upfront horizontal tab refusal, paced 12-char ASCII chunks, 16+ char SDK-aware clipboard paste (`Ctrl+V` on API 33+, `KEYCODE_PASTE` on older builds) with chunked fallback, Binder `Failure calling service` detection so failed clipboard writes never paste stale content, actionable `uiautomator dump` idle-state hints, and wrapped-child, button/row, and identical-bounds sibling-overlay label recovery in `snapshot -i`. Validates RFC 3986 schemes and POSIX single-quotes URL arguments passed to `adb shell am start`.
- **Pure-Blood Apple wire-protocol foundation (`src/plist.blood`, `src/usbmuxd.blood`, `src/apple_wire.blood`).** Implements XML plist 1.0 and binary plist (`bplist00`) codecs, a native `usbmuxd` client (`AF_UNIX` `/var/run/usbmuxd` on macOS and Linux via `std.sys.Unix`, TCP `127.0.0.1:27015` on Windows via `std.sys.Net`), `lockdownd` 4-byte big-endian plist framing and unauthenticated probes, `CDTunnel` and IPv6 framing, HTTP/2, RemoteXPC, RSD, and DTX/DVT-AX framing. Native `usbmuxd` discovery is wired into `blood-phone devices` and `blood-phone doctor`. See [WIRE_PROTOCOLS.md](WIRE_PROTOCOLS.md) for the Blood `0.0.22` mTLS, CoreDevice tunnel, and DVT-AX readiness matrix.
- **iPhone iOS 27+ zero-Xcode (`src/ios_native.blood`).** Coexists with native `usbmuxd` discovery and handles live mTLS/CoreDevice iOS 27+ control via fixed-argv `std.sys.Process` invocations (30 s timeout, zero shell interpolation) against the companion `phone` binary from [phone-cli](https://github.com/lusor-ai/phone-cli) (`0.7.3` default pin). Discovery checks `BLOOD_PHONE_IOS_HELPER` (fails loudly if set to a missing or non-executable path), `~/.blood-phone/bin/phone`, `phone` on `PATH`, and `phone-cli` on `PATH`. Works over USB, Wi-Fi, and Tailscale with zero Xcode and zero WebDriverAgent, while keeping `blood-phone`'s own `~/.blood-phone/sessions/` ref store, `stale_ref` handling, Markdown output, and 12-tool stdio MCP server. Set `BLOOD_PHONE_NO_IOS_HELPER=1` to opt out of helper auto-download in `install.sh` and `npx blood-phone`.
- **Local `vphone` Unix domain sockets (`src/vphone.blood`).** Discovers `~/.vphone/machines/*/vphone.sock` (and explicit `--vphone-sock <path>` or `VPHONE_SOCK`, refusing symlinks and non-socket files via `lstat` and POSIX socket mode checks) with zero external binaries, zero `std.Unsafe`, and zero C FFI. Speaks both `vphone` 3.x (verified through `3.6.0`, including targeted `apps.list` `bundle_id` lookup with `3.5.x` fallback) newline-delimited RPC (`{"t":"ping"}`, `{"t":"rpc",...}`) and `vphone-blood` (`3.6.0` ABI) JSON-RPC 2.0 over bounded `AF_UNIX` streams (`std.sys.Unix` and `std.sys.Poll`) for virtual iOS, iPadOS, tvOS, watchOS, and visionOS guests, with cross-turn session continuity bound to the socket path.
- **iPhone pre-iOS 27 and Simulators (`src/wda.blood`).** Speaks plain HTTP/1.1 over loopback TCP (`http://127.0.0.1:8100`, `http://localhost:8100`, or `http://[::1]:8100`) using `std.sys.Net` and `std.sys.Poll`. Works with WebDriverAgent over an isolated local tunnel (`--wda-url`), USB `iproxy`, or iOS Simulators. Rejects `https://`, embedded credentials, query strings, and non-loopback hosts.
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

## Need browser CDP, Live View, or managed Cloud Phones?

`blood-phone` covers deterministic local Android (`adb`), zero-Xcode iOS 27+ (via companion `phone` helper), and loopback iPhone (WebDriverAgent) control with zero Blood TLS and zero third-party Blood packages.

- **Browser CDP, Live View, recording, and app maps:** Use [phone-cli](https://github.com/lusor-ai/phone-cli) (`npx phone-cli`). Its Rust binary adds Safari and Chrome CDP, local browser Live View, recording and watch pipelines, app maps, and `phone wda` Xcode setup.
- **Unattended or parallel Cloud Phones:** Use [Lusor](https://lusor.ai) for managed Cloud iPhones and Cloud Androids with Live View, replays, proxies, and `--cloud` in `phone-cli`.

## License

MIT. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
