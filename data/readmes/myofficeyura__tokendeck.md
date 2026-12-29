# tokendeck

**100% local-first live quota dashboard for Claude Code, Codex, and Antigravity — calm, clutter-free, zero guesswork.**

[![MIT License](https://img.shields.io/badge/license-MIT-zinc.svg)](LICENSE)
[![100% Local](https://img.shields.io/badge/privacy-100%25%20local-emerald.svg)](#100-local--private)
[![Cross-Platform](https://img.shields.io/badge/os-Windows%20%7C%20macOS%20%7C%20Linux-zinc.svg)](#quickstart)

---

## Preview

### Home View, Tokenmeter
![tokendeck home view with tokenmeter dials](docs/hero-screenshot.png)

### Home View, Bold Bars
![tokendeck home view with bold bars](docs/bars-view.png)

### Drill-Down Detail View (Phone-Settings Style)
![tokendeck Agent Detail View](docs/detail-view.png)

---

## Quickstart (One Command)

**Windows, with a desktop icon and tray:**

```bash
npx.cmd --yes --allow-git=all github:myofficeyura/tokendeck --install
```

Installs into `~/.tokendeck/app`, stops any older tokendeck that is still running, and replaces its desktop, Start menu and autostart entries (old shortcuts go to the Recycle Bin). Needs [Node.js](https://nodejs.org) 20+ and [Git](https://git-scm.com).

**Any system, without installing:**

```bash
npx --yes --allow-git=all github:myofficeyura/tokendeck
```

Starts a local server bound strictly to `127.0.0.1:3847` and opens `http://localhost:3847` automatically. `--allow-git=all` is what npm 12 needs to run a package from GitHub.

**Updating:** Settings → Data & Updates → **Check for Updates** → **Download & Restart**.

Optional flags, added at the end of the second command:

```text
--demo                 Preview showcase data
--lan                  Enable read-only Wi-Fi QR access for a second phone
--usb                  Connect plugged-in Android phone over USB (adb reverse)
--tray                 Launch native Windows system tray indicator
--background           Keep running without a terminal window
--check-update         Check GitHub for a newer version
--install-claude-hook  Optional: instant updates from terminal sessions
--port 4000            Custom local port
--no-open              Don't auto-open browser
```

---

## How Each Agent Syncs Live (Zero Guesswork)

| Agent | Source | What Updates Automatically |
|---|---|---|
| **Claude Code** | Official `claude` CLI, the same data as its `/usage` screen (no prompt sent, no quota used). Optional `statusLine` hook for instant updates while you work in a terminal | Exact 5h & weekly **% left**, reset timers, every 2 minutes, including use from the desktop app, claude.ai and other devices |
| **Codex** | Local `~/.codex/sessions/**/*.jsonl` (`event_msg.rate_limits`) | Exact 5h & weekly **% left**, reset timers & credits |
| **Antigravity** | Official `agy usage --json` CLI (1.5.22 or later) | Exact 5h & weekly **% left** for **Gemini Models** and **Claude / GPT Models** |

The `claude` and `agy` CLIs must be installed and signed in with the same account as your apps. tokendeck never reads your login; each CLI signs in by itself.

**No guessed numbers.** When a source can't be read, the card shows how old the reading is (`Updated 3h ago`), and once that window has reset it shows `—` instead of a made-up 0%.

---

## Design & Features

- **Fullscreen Desk Mode & Wake Lock** — Click the Fullscreen icon (or press `F`) for a distraction-free display that keeps your monitor or phone awake automatically.
- **Second Phone Companion (Wi-Fi QR & USB Cable)** — Click the Phone icon in the header to turn any spare phone into a live read-only desk panel:
  - **Wi-Fi / QR:** Toggles a read-only LAN listener (settings & hooks stay locked to your PC) and generates a local scannable QR code.
  - **USB Cable (ADB):** Detects plugged-in Android phones, sets up `adb reverse tcp:3847 tcp:3847`, and opens `tokendeck` right on your phone.
  - **Fullscreen PWA:** Install via **Add to Home Screen** on Android or iOS for a dedicated always-on display.
- **Balanced 50/50 Split Deck** — Left half holds **Claude Code** (top, 2 bars) and **Codex** (bottom, 2 bars). Right half holds **Antigravity** (full height, 4 bars). Zero scroll on desktop, tablet, mobile landscape, and mobile portrait — with larger, easier-to-read text on phones.
- **Burn-Rate ETA & Live Tab Indicator** — Warns when a bar is burning fast enough to hit 100% before reset (`~42m to 100%`), updates the browser tab title & icon with your lowest remaining %, and supports a native Windows system tray (`--tray`).
- **Tokenmeter: Usage, Time and Speed in One Dial** — The colored arc is how much you have used, the white mark is how much of the time has passed, and the **needle is how fast you are using it right now**. Straight up (`1×`) uses up the limit exactly at the reset; further right is too fast. Speed is measured over the last 10 minutes for 5-hour limits and the last 24 hours for weekly ones, and the needle disappears when no fresh reading is known.
- **Appearance Settings** — Switch between the tokenmeter and bold bars (where a lighter part shows where you end up at the reset at your current speed), show lifetime **token usage** on each card (off by default), or turn on **OLED Dim Mode**. Each device remembers its own choice.
- **Quiet Settings Extras** — **Sound Chime** alerts, **CSV/JSON Backup Export**, and on-demand **Check for Updates** with one-click download and restart, cleanly inside Settings.
- **Instant Local Response** — Persistent file-index caching (`~/.tokendeck/file_index.json`), non-blocking Stale-While-Revalidate updates for the `claude` and `agy` CLIs, `localStorage` instant paint, and live SSE push (`/api/events`) keep dashboard loads instant.
- **Dual 5-Hour & Weekly Bars (8 Total)** — Claude Code (2 bars), Codex (2 bars), and Antigravity (4 bars: Gemini 5h/weekly + Claude/GPT 5h/weekly), each with a **white time mark** showing how much of the window has passed, and colored green (safe), amber (near/slightly ahead of time), or red (far ahead of time) — plus a red countdown alert when your current average pace won't finish remaining quota before reset.
- **Phone-Settings Drill-Down** — Tap any agent to slide into **Sync & Credits** (live sync, Smart Paste, plan & balance) and **Activity & Tokens** (`7D` · `30D` · `Lifetime` · `Custom` date range with daily tokens & sessions).
- **1:1 Share Card** — Exports crisp `1080×1080` square PNG cards featuring **total lifetime tokens & sessions** across every agent alongside exact `% left`.
- **Date-Aware 2x Promo Tracking** — Shows Claude's Holiday 2x Promo through Jan 3, 2027 4:00 PM PT and reverts automatically after expiry.
- **Privacy Shield, Demo Mode & Alerts** — Toggle Privacy Shield (blur balances & paths) and Demo Mode cleanly inside Settings, and get notified before credit overflow, on resets, and when a needle enters the red: *At 1.7× speed the 5-hour limit runs out in ~25m*. Turn it on in **Settings → Alerts** and keep the page open.
- **100% Local & Private** — Strictly bound to `127.0.0.1`. Zero logins, zero cookies, zero cloud telemetry.

---

## License

[MIT](LICENSE)
