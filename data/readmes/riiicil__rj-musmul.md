![RJ Musmul Preview](docs/assets/preview.jpg)

<p align="center">
  <img src="https://img.shields.io/badge/version-0.1.0-067a6e?style=flat-square" alt="Version" />
  <img src="https://img.shields.io/badge/platform-Windows%20x64-1f2937?style=flat-square" alt="Platform" />
  <img src="https://img.shields.io/badge/Electron-45-2b2e3a?style=flat-square" alt="Electron" />
  <img src="https://img.shields.io/badge/Node-22%2B-2b2e3a?style=flat-square" alt="Node" />
  <img src="https://img.shields.io/badge/license-MIT-0d9488?style=flat-square" alt="License" />
</p>

# RJ Musmul

Local-first, hardened Windows desktop workstation for managing isolated [muse.ai](https://muse.ai) accounts, fail-closed VPN/proxy routing, pure-TS protocol automation, AI workforce workflows, Studio media generation, REST/MCP integrations, and gateway-backed group chat.

Built on **Electron 45 (Hardened) + Node 22+ TypeScript (zero Python sidecar) + Zero-Build Vanilla HTML/CSS/ESM (`Raycast Dark Precision`)**.

> Release: `0.1.0` | Windows-first | Independent open-source project; not affiliated with Meta Platforms, Inc.

## Key Capabilities

- **Deck (`Alt+1`):** Isolated per-account browser partitions (`persist:acc-<id>`) with sleep/wake memory control, Folders/Projects, Agent Radar, unread reply indicators, Decision Inbox, 3-mode opt-in Auto-Approve (`trusted` / `smart` / `all` with hard checkout and destructive blocklists), write-lease coordination, and magic-byte downloads. Supports per-account binding to Global WireGuard VPN (`wireproxy`), Xray (`VLESS`/`VMess`), SSH tunnels, authenticated SOCKS5/HTTP proxies (with front chaining), or opt-in Direct, plus a Network Drawer auto-connect toggle.
- **Workforce (`Alt+2`):** AI Employees powered by the pure-TS Noise XX + Protobuf Direct Gateway (`wss://hatch.metaaivm.com/v1/noise`), Markdown workspace editing (`SOUL.md`, `MEMORY.md`, custom skills), 30-snapshot history, ZIP export/import, 7-step verified Account Swap with failed-swap undo, and `V-0001..` autonomous task turns.
- **Studio (`Alt+3`):** Image 2 and Video 2 generation queue with `Auto` staffed rotation, expandable Batches accordion with formula-safe CSV export, cumulative Video Extend Chains, Library with downscaled WEBP thumbnails, HTTP `206` byte-range streaming Lightbox, `ffmpeg` poster frames, and Trash-safe deletion.
- **Connect (`Alt+4`):** Four-tab integration hub:
  - **Agent API:** Loopback REST `/v1` server (35 OpenAPI 3.1 routes), 33-tool stateless Streamable HTTP MCP server, ES256 OAuth 2.1 (PKCE S256 + 6-digit pairing), and on-demand `cloudflared` tunnel.
  - **Muse Code Proxy:** Local hot-switch OpenAI-compatible proxy (`:18421/v1`, off by default) with 8 presets (incl. OpenRouter, Anthropic, OpenAI, Gemini, DeepSeek, Ollama), live `/models` fetch, parameter sanitization, and optional bearer auth.
  - **Usage Analytics:** Daily/hourly SQLite token ledger, inline SVG stacked chart, CSV/JSON export, and disk diagnostics.
  - **Mobile Relay:** Off-by-default E2EE Mobile Companion PWA (`frontend/mobile/`) over single-interface LAN/Tailscale HTTP or an optional self-hosted Cloudflare Worker Durable Object (`relay-worker/`).
- **Group Chat (`Alt+5`):** Gateway-backed `Group Chat` and `Direct Chat` studio with `Parallel`, `Commander`, `Review`, and `A2A Relay` modes, Muse/OpenAI/allowlisted CLI dispatchers, XSS-safe Markdown + pure-SVG Mermaid rendering, and redacted PNG share export.
- **Settings (`Alt+6` / `Ctrl+,`):** Five auto-saving tabs (`Network & Routing`, `Privacy Isolation`, `Workspace & Hotkeys`, `Backup & Diagnostics`, `About`) featuring opt-in **Close to Tray** (System Tray with live VPN status), rotating 14-day **Daily Auto-Log** (`Open Logs Folder`), encrypted `.rjmmbak` backup export/import, and sanitized `Copy System Info`.

## Quick Start

### End Users (Windows x64)

1. Download either `rj-musmul-installer.exe` (NSIS Setup) or `RJ Musmul-Portable-0.1.0-x64.exe` from the release artifacts.
2. Verify integrity against `SHA256SUMS.txt`:
   ```powershell
   Get-FileHash ".\rj-musmul-installer.exe" -Algorithm SHA256
   ```
3. Run the installer or portable executable. Built-in WireGuard (`wireproxy.exe`) works offline immediately; `xray` and `cloudflared` download on demand with SHA-256 verification.

### Developers

Requires Node `>=22.0.0` and `pnpm >=9.0.0`.

```powershell
pnpm install
pnpm run build:electron
scripts\app.bat
```

- **Dev launcher with CDP:** `powershell -ExecutionPolicy Bypass -File scripts/dev.ps1`
- **Verification gate:** `powershell -ExecutionPolicy Bypass -File scripts/check.ps1` (zero-emoji check, version sync, TypeScript + `esbuild` bundle, core & frontend test suites, and Electron fuse verification when packaged).
- **Release build:** `powershell -ExecutionPolicy Bypass -File scripts/build.ps1` (outputs NSIS installer, Portable exe, `dist/SHA256SUMS.txt`, and `releases/v0.1.0.zip`).
- **Smoke check:** `node scripts/cdp_smoke.mjs --exe "dist/win-unpacked/RJ Musmul.exe"`

### Standalone CLI (Optional)

Because Electron's `runAsNode: false` fuse is locked, `cli/rjmusmul.mjs` talks strictly to the local REST `/v1` API using system Node 22+:

```powershell
node cli/rjmusmul.mjs --help
node cli/rjmusmul.mjs --token <api-key> health
node cli/rjmusmul.mjs --token <api-key> status
```

Set `RJMUSMUL_API_URL` (default `http://127.0.0.1:47821`) and `RJMUSMUL_API_KEY` to omit flags.

## Security & Privacy

- **Zero Telemetry:** No analytics SDKs or phone-home calls.
- **Hardened Electron 45 Shell:** `sandbox: true`, `contextIsolation: true`, `app://rjmm/` CSP, `handleTrustedIpc()`, and 7 locked `electronFuses` verified on every build. Account browser partitions (`persist:acc-<id>`) use an isolated preload with zero shell IPC.
- **Fail-Closed Routing:** Default and error account route state is `Blocked` with `disable_non_proxied_udp` and `proxyBypassRules: "<-loopback>"` — never silently falling back to the real IP.
- **Encrypted Secrets & Redacted Logs:** Secrets live only in OS `safeStorage` (`dpapi:` / loud `plain:` fallback) `vault.json`, never in SQLite (`node:sqlite` WAL) or logs. Daily logs and share exports pass through canonical 12-rule secret redaction.
- **Isolated Dev vs Packaged Sessions:** Packaged builds store data in `%LOCALAPPDATA%\.rjmusmul\` (`electron-session\`); dev builds isolate under `%LOCALAPPDATA%\.rjmusmul\dev\` (`electron-session-dev\`) so DPAPI keys and vaults never collide. (Pre-`5.2` dev logins in `%APPDATA%\Electron\Partitions` require signing in once in packaged `0.1.0`.)

## Documentation & License

- Start with [`AGENTS.md`](AGENTS.md) and [`docs/INDEX.md`](docs/INDEX.md).
- Architecture & security contracts: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).
- Notable changes: [`CHANGELOG.md`](CHANGELOG.md).
- License: [MIT](LICENSE) — Copyright (c) 2026 Riiicil. Third-party attributions, bundled OFL-1.1 fonts, Lucide ISC license, and sidecar license texts live in [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md).
