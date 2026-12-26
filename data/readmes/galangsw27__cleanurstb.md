<div align="center">

# STB Unlock

**Unlock Developer options & USB debugging on locked Android TV set-top boxes.**
*No root. No exploits. No factory reset.*

[![Tests](https://github.com/galangsw27/cleanurstb/actions/workflows/tests.yml/badge.svg)](https://github.com/galangsw27/cleanurstb/actions/workflows/tests.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Stdlib only](https://img.shields.io/badge/dependencies-none-brightgreen.svg)](#requirements)

[Quick Start (ID)](QUICKSTART.md) · [AI Agent Mode](#-ai-agent-mode) · [How It Works](#-how-it-works) · [Testimoni](#-testimoni) · [Safety](docs/SAFETY.md)

</div>

---

Many operator set-top boxes (Transvision Xstream, ISP IPTV boxes, carrier Android TV sticks) hide or disable the Developer options menu, even though the box still runs Android underneath. Without ADB you cannot debloat, replace the launcher, take screenshots, or automate the box.

**STB Unlock** detects what access already exists, enables the two relevant Android settings through the safest available route, provisions your ADB public key when needed, verifies the result, and gives you a clear manual playbook when nothing is reachable yet.

## At a glance

| | |
|---|---|
| **Works with** | Locked Android TV STBs / operator boxes |
| **Needs** | Python 3.10+ and the same Wi-Fi as the STB |
| **Install** | None — standard library only, no `pip install` |
| **Changes** | Two global settings + optional ADB public key |
| **Never does** | Root, exploits, uninstall, firmware flash, factory reset |
| **AI ready** | One prompt: `help clean my stb` |

## How it works

| Route | When it applies | What the tool does |
|---|---|---|
| **A. Existing ADB** | `adb connect <ip>:5555` already returns `device` | Runs `settings put global development_settings_enabled 1` and `adb_enabled 1` over the authenticated session, then verifies both read back as `1`. |
| **B. SysRemote helper** | An installed helper app answers on port `8889` (uid 1000) | Calls `/set` for both settings, pushes `~/.android/adbkey.pub` through `/adbkey`, restarts ADB, and reconnects. |
| **C. Manual / locked** | Neither ADB nor the helper is reachable | Does not touch anything. Prints the exact TV steps (Build x7, Developer options, USB debugging) plus alternatives: Settings variants, USB mouse/keyboard, owner profile, and starting the helper app. |

Nothing is exploited, nothing is uninstalled, and no factory reset is performed. If the TV is completely locked with no pre-existing authorized ADB session and no privileged helper, the honest answer is that this repo guides you through the visible UI path — it cannot bypass a vendor lock remotely.

## AI agent mode

This repo is built to be driven by a coding agent (OpenCode, Claude Code, Codex, Gemini CLI, Cursor, and anything else that reads `AGENTS.md`).

Open the repo in your agent, then just say:

```text
help clean my stb
```

The agent reads [AGENTS.md](AGENTS.md), runs the read-only probe, picks the safest route, unlocks, and verifies the result. It asks only for the STB IP when the target is not the default, and it never runs root, exploits, uninstall, or factory reset.

Full agent prompt: [PROMPT.md](PROMPT.md).

## Quick start

```powershell
# 1. Probe the box (read-only)
python tools/stb.py detect --host 192.168.100.10

# 2. See the three routes and the manual fallback
python tools/stb.py guide

# 3. Preview what unlock would do
python tools/stb.py unlock --host 192.168.100.10 --dry-run

# 4. Run it
python tools/stb.py unlock --host 192.168.100.10

# 5. Confirm both settings are 1
python tools/stb.py verify --host 192.168.100.10

# 6. Optional: open Developer options on the TV
python tools/stb.py intent --action dev --host 192.168.100.10
```

Windows PowerShell wrapper:

```powershell
.\tools\unlock.ps1 -Host 192.168.100.10 -DryRun
.\tools\unlock.ps1 -Host 192.168.100.10
```

macOS / Linux wrapper:

```bash
./tools/unlock.sh --host 192.168.100.10 --dry-run
./tools/unlock.sh --host 192.168.100.10
```

Indonesian walkthrough with the locked-STB fallback: **[QUICKSTART.md](QUICKSTART.md)**.

## What it does

| Command | Purpose |
|---|---|
| `detect` / `status` | Probes ADB, SysRemote, open ports, device identity, and current settings — read-only. |
| `unlock` | Enables `development_settings_enabled` and `adb_enabled` via route A or B, or prints the manual plan. `--dry-run` shows the plan without writing. |
| `guide` | Prints the three routes and the locked-STB fallback playbook. |
| `key` | Pushes this PC's `~/.android/adbkey.pub` to `/data/misc/adb/adb_keys` via SysRemote. |
| `intent` | Opens the Developer options (`dev`) or About (`about`) panel on the TV when ADB/SysRemote is alive. |
| `verify` | Exits `0` only when both settings are confirmed `1`. |
| `report` | Writes a Markdown + JSON snapshot into `reports/` for sharing or bug reports. |

## What it does not do

- No root, no bootloader unlock, no firmware flashing, no exploit chains.
- No hidden ADB enabling when the TV exposes zero existing access paths.
- No package uninstalling or debloat lists — that is [CleanYourTV](https://github.com/Gathin23/cleanyourtv)'s job once ADB works.
- No bypass of FRP, parental controls, or someone else's device.
- No bundled privileged helper APK. Route B (SysRemote) only works when a compatible uid-1000 helper is already running on the box; the helper in the reference setup is signed with platform keys taken from that specific device and cannot be redistributed generically. For a random locked STB, Route A (already-enabled ADB) or Route C (TV UI) is the realistic path.

## Get it

```powershell
git clone https://github.com/galangsw27/cleanurstb.git
cd cleanurstb
python tools/stb.py guide
```

No install step and no `pip install`: the CLI uses only the Python standard library. Downloading the ZIP works too.

## Requirements

- Python 3.10+ (standard library only, no pip installs).
- Optional: Android SDK `adb` in `PATH`, or set `STB_ADB_BIN` / `--adb-bin`. Without `adb`, SysRemote operations still work.
- Optional: Android SDK platform-tools key at `~/.android/adbkey.pub`.
- The STB and the computer must be on the same LAN / Wi-Fi.

Environment variables: `STB_HOST`, `STB_ADB_BIN`, `STB_ADB_PUBKEY`.

## Example device

`examples/transvision-trv-xstream-seru/` contains the real device profile that motivated this repo: a Transvision Xstream `TRV-Xstream SeRu` (Allwinner `sun50iw9p1`, `eros-p3`, Android 10 / SDK 29) with ADB TCP on `5555` and a uid-1000 SysRemote helper on `8889`.

```powershell
python tools/stb.py unlock --host 192.168.100.10
```

See [examples/transvision-trv-xstream-seru/README.md](examples/transvision-trv-xstream-seru/README.md) and [docs/DEVICE-NOTES.md](docs/DEVICE-NOTES.md).

## Testimoni

Bukti nyata dari perangkat uji **Transvision Xstream `TRV-Xstream SeRu`** (Android 10 / SDK 29) setelah diproses. Semua screenshot diambil langsung dari STB lewat ADB.

<table>
  <tr>
    <td align="center" width="33%">
      <img src="docs/screenshots/home-launcher.png" alt="Home launcher after unlock" width="360"><br>
      <sub><b>Home launcher</b><br><code>com.gathin.tvhome</code> aktif</sub>
    </td>
    <td align="center" width="33%">
      <img src="docs/screenshots/settings-about.png" alt="Settings Tentang page" width="360"><br>
      <sub><b>Settings → Tentang</b><br>Nama perangkat, model, Android 10</sub>
    </td>
    <td align="center" width="33%">
      <img src="docs/screenshots/settings-developer-options.png" alt="Developer options menu highlighted" width="360"><br>
      <sub><b>Preferensi Perangkat</b><br>Menu <b>Opsi developer</b> muncul</sub>
    </td>
  </tr>
</table>

**Hasil verifikasi:**

- `adb connect 192.168.100.10:5555` → `device`
- `development_settings_enabled = 1`
- `adb_enabled = 1`
- SmartTube `org.smarttube.stable` v32.99 terpasang lewat ADB

> Punya hasil uji di STB lain? Buka issue atau kirim PR berisi screenshot dan catatan singkat — testimoni dari perangkat nyata membantu orang lain tahu apa yang realistis.

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Success / target reachable / verification passed |
| `1` | Command ran but verification failed or ADB not authorized yet |
| `2` | Blocked: no existing access path or manual action needed on the TV |

## Repository layout

```text
cleanurstb/
├── tools/
│   ├── stb.py            # main CLI (stdlib only)
│   ├── unlock.ps1        # Windows wrapper
│   └── unlock.sh         # macOS/Linux wrapper
├── docs/
│   ├── DEVICE-NOTES.md   # Transvision Xstream notes
│   ├── SAFETY.md         # what is safe / off-limits
│   └── TROUBLESHOOTING.md
├── examples/
│   └── transvision-trv-xstream-seru/
├── tests/
│   └── test_stb.py       # unittest suite, no TV required
├── QUICKSTART.md         # panduan cepat (Bahasa Indonesia)
├── PROMPT.md             # coding-assistant prompt
├── AGENTS.md             # one-prompt AI agent playbook
├── CONTRIBUTING.md
├── SECURITY.md
└── LICENSE
```

## Development

```powershell
python -m unittest discover -s tests -v
python tools/stb.py guide
python tools/stb.py detect --host 192.168.100.10 --json
```

The test suite mocks ADB and HTTP, so it runs without a TV. Please keep new behavior covered by a test.

## Safety

- `detect`, `status`, `guide`, and `unlock --dry-run` are read-only.
- `unlock` only flips two global settings and optionally adds a public key; it never uninstalls or resets anything.
- Do not expose ADB port `5555` or SysRemote port `8889` to the internet.
- Do not factory reset a converted box: it erases `adb_keys` and any installed helper, and Developer options remain off by default.
- Read [docs/SAFETY.md](docs/SAFETY.md) before running against a device you do not own.

## License

MIT — see [LICENSE](LICENSE).
