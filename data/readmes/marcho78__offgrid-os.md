# Off Grid OS

**Unified dual-protocol LoRa mesh firmware & handheld operating system for ESP32-S3** — supporting both **MeshCore** and **Meshtastic** on one device, with a native touchscreen UI, mobile-first Web Console, standalone `/chat` PWA, dual-protocol Repeater Mode, and rock-solid A/B OTA updates.

Built by **Devsec AI** (`@devsec_ai` · [offgrid.devsecai.sh](https://offgrid.devsecai.sh)) · Licensed under **GNU GPL v3.0**.

---

## Supported Boards

Both boards are built from this single unified codebase under **one shared version number** and ship ready-to-flash binaries on every release:

| Feature | [LILYGO T-Deck Plus](boards/lilygo-tdeck-plus/README.md) (`tdeck_plus`) | [Heltec WiFi LoRa 32 V3](boards/heltec-v3/README.md) (`heltec_v3`) |
|---|---|---|
| **Role** | Standalone pocket communicator & mesh terminal | Compact node, mobile BLE companion, Wi-Fi gateway, or 24/7 Repeater |
| **MCU / Memory** | ESP32-S3 · 16 MB Flash · 8 MB OPI PSRAM | ESP32-S3 · 8 MB Flash · 0 MB PSRAM (`COMPACT_RAM`) |
| **Display & Input** | 320×240 IPS Touch, QWERTY Keyboard, Trackball | 128×64 SSD1306 OLED + multi-action `PRG` button |
| **LoRa Radio** | SX1262 (Meshtastic + MeshCore + Raw LoRa) | SX1262 w/ SMA external antenna (Meshtastic + MeshCore + Raw LoRa) |
| **Web Console & `/chat` PWA** | Yes (+ Live Screen Mirror) | Yes (5-tab headless mobile layout + 4×PRG Field Hotspot AP) |
| **BLE Companion Apps** | Official Meshtastic & MeshCore apps | Official Meshtastic & MeshCore apps (2×PRG toggle) |
| **Dual-Protocol Repeater** | Yes (OFF by default) | Yes (OFF by default — ideal 24/7 repeater) |
| **Channel Slots / Peers / Msgs** | 48 channels · 160 peers · 96 msgs | 24 channels · 40 peers · 32 msgs |
| **GPS / Offline Maps / Audio / Lua 5.4 / MicroSD** | Yes (MIA-M10Q/L76K, tile cache, speaker/mic, Lua Studio) | Not present on board (gracefully hidden in UI) |
| **Prebuilt USB Image (`0x0`)** | `offgrid-os-vX.Y.Z-tdeck-plus-factory.bin` | `offgrid-os-vX.Y.Z-heltec-v3-factory.bin` |
| **Prebuilt OTA Image** | `offgrid-os-vX.Y.Z-tdeck-plus-ota.bin` | `offgrid-os-vX.Y.Z-heltec-v3-ota.bin` |

> **Choose your board guide before flashing:**
> - **[LILYGO T-Deck Plus Guide](boards/lilygo-tdeck-plus/README.md)** — pinout, controls, MicroSD layout, and flashing
> - **[Heltec WiFi LoRa 32 V3 Guide](boards/heltec-v3/README.md)** — pinout, `PRG` button cheatsheet, serial console, and flashing

---

## Screenshots

### LILYGO T-Deck Plus — Native LVGL 9 Handheld OS (Lossless 320×240)
![LILYGO T-Deck Plus Native UI Showcase](docs/screenshots/tdeck-screen-showcase.png)

### Heltec WiFi LoRa 32 V3 — Adaptive Mobile Web Console & `/chat` PWA
![Heltec V3 Adaptive Mobile Showcase](docs/screenshots/heltec-mobile-showcase.png)

### Desktop Web Console, Standalone `/chat`, Traceroute & Appearance Studio
| Web Console Overview | Standalone `/chat` PWA (Hop & Route Info) |
|---|---|
| ![Web Console Overview](docs/screenshots/web-console-overview.png) | ![Standalone Chat PWA](docs/screenshots/web-chat-pwa.png) |

| 1-Click Traceroute & Path Diagnostics | Appearance Studio (Themes & Wallpapers) |
|---|---|
| ![Traceroute and Path Diagnostics](docs/screenshots/web-console-traceroute.png) | ![Appearance Studio](docs/screenshots/web-appearance-studio.png) |

---

## Quick Install (No Compiler Required)

> **Antenna Safety Warning:** Always attach a tuned LoRa antenna (e.g., 915 MHz US / 868 MHz EU) **before** powering on or transmitting on either board.

### Option 1: Browser Web Flasher (Chrome / Edge — ~30 seconds)
1. Plug your **LILYGO T-Deck Plus** or **Heltec V3** into USB.
2. Open the **Off Grid OS Web Flasher** (`flasher/index.html`, or hosted via GitHub Pages once published).
3. Pick your exact board card (**T-Deck Plus** or **Heltec V3**), click **Install Off Grid OS**, select the serial port, and wait ~30 seconds.

### Option 2: Prebuilt Firmware + 1-Command CLI Flasher (`tools/flash.sh`)
Download the matching `factory.bin` from [GitHub Releases](../../releases) — or let `tools/flash.sh` fetch, verify SHA-256, and flash it automatically:

```bash
# LILYGO T-Deck Plus (fresh USB install)
./tools/flash.sh --board tdeck_plus --release latest

# Heltec WiFi LoRa 32 V3 (fresh USB install)
./tools/flash.sh --board heltec_v3 --release latest

# Or flash a local downloaded factory binary directly:
./tools/flash.sh --board tdeck_plus --file offgrid-os-v0.18.0-tdeck-plus-factory.bin
./tools/flash.sh --board heltec_v3  --file offgrid-os-v0.18.0-heltec-v3-factory.bin
```

### Option 3: Updating an Existing Off Grid OS Device (Wi-Fi OTA)
1. Download the **`-ota.bin`** file for your board from [GitHub Releases](../../releases) (do **not** upload `-factory.bin` to the OTA tab).
2. Open the device's Web Console (`http://<device-ip>/`) → **System / OTA** → upload the `.bin`.
3. Off Grid OS verifies the image, writes the inactive `app0`/`app1` slot, reboots, runs a self-test, and **automatically rolls back** if the new firmware fails to come up healthy.

---

## Key Features

- **True Dual-Protocol LoRa (1-Tap Switching):** Switch seamlessly between **MeshCore** (`v1.19.0`, companion v14) and **Meshtastic** (`v2.7.26`) with independent saved regional presets, frequencies, and per-profile BLE MACs — plus Raw LoRa mode.
- **MeshCore & Meshtastic Power Tools:**
  - **40+ Channel Catalog** (WCMesh, SoCal, Tech, and Meshtastic presets) on Web Console, `/chat`, and T-Deck touchscreen.
  - **Meshtastic Channel URL Import / Export** (`https://meshtastic.org/e/#...` & `?add=true`).
  - **1-Click Traceroute & Path Diagnostics** (Meshtastic Port 70 Traceroute + MeshCore `0x09` Trace) showing hop-by-hop routes, SNR, and RTT.
  - **Toggleable Message Hop & Relay Route Info** (`0 hops (Direct)`, MeshCore `0xEE → 0x4A`, Meshtastic `via 0x7E`).
  - **Meshtastic `CLIENT_MUTE` / `CLIENT` Role Toggle** (polite `CLIENT_MUTE` default) and **Low-TX-Power Guardrail**.
- **Protocol-Compliant Dual Repeater Mode:** OFF by default; supports flood + direct relay, full-path loop detection, deduplication cache, configurable hop limits, duty-cycle guard, SNR-weighted backoff, and periodic adverts.
- **Built-In Web Console & Standalone `/chat` PWA:** Full mobile/desktop dashboard served directly from the ESP32 — zero external server required. Includes custom **Appearance Studio** (6 curated themes, custom hex color pickers, and photo wallpapers synced live to T-Deck's LCD, Web Console, and `/chat`).
- **T-Deck Plus Handheld OS:** Native LVGL 9 UI (25+ screens, 376-glyph Noto Emoji font, trackball + touch + backlit QWERTY, **Hold Trackball = Home**, Universal Search, Quick Controls, real LCD + Wi-Fi modem sleep, GPS Sky Plot & Offline Map Tiles, Sandboxed **Lua 5.4** MicroSD Apps, E2EE Secure Notes, and AI Away Agent).

---

## Building from Source (PlatformIO)

### Prerequisites
- [PlatformIO Core](https://platformio.org/install/cli) (`pio`)
- Python 3.10+ (only needed when editing `web_console/*.html`)

### Commands

| Command | Description |
|---|---|
| `pio test -e native` | Run all 24 host-side C++17 Unity unit test suites (115+ cases) |
| `pio run -e tdeck_plus` | Build **LILYGO T-Deck Plus** (`firmware.bin` + `firmware.factory.bin`) |
| `pio run -e tdeck_plus -t upload` | Build & USB-flash **LILYGO T-Deck Plus** (`/dev/ttyACM0`) |
| `pio run -e heltec_v3` | Build **Heltec WiFi LoRa 32 V3** (`firmware.bin` + `firmware.factory.bin`) |
| `pio run -e heltec_v3 -t upload` | Build & USB-flash **Heltec WiFi LoRa 32 V3** (`/dev/ttyUSB0`) |
| `python3 scripts/pack_web_console.py` | Gzip-pack `web_console/index.html` & `chat.html` into embedded C flash assets |

---

## Repository Structure

```text
offgrid-os/
├── boards/
│   ├── lilygo-tdeck-plus/     # T-Deck Plus specs, controls, MicroSD & flashing guide
│   └── heltec-v3/             # Heltec V3 specs, PRG button cheatsheet & flashing guide
├── src/
│   ├── main.cpp               # LILYGO T-Deck Plus entry point (full LVGL touchscreen OS)
│   └── main_heltec.cpp        # Heltec V3 entry point (SSD1306 OLED + PRG + Web/BLE)
├── lib/
│   ├── core/                  # Pure C++17 codecs, crypto, models, repeater (host-tested!)
│   ├── bsp/                   # Board HALs (T-Deck Plus & Heltec V3 pins, power, NVS, OLED/TFT)
│   ├── radio_core/            # SX1262 RadioLib HAL, Errata 15.1 RX patch, AGC watchdog
│   ├── mesh_protocols/        # Unified MeshService (Meshtastic + MeshCore + Repeater + Trace)
│   ├── connectivity/          # Wi-Fi, BLE companion bridges, MQTT, AI Agent, Web Console
│   ├── ui_kit/                # T-Deck LVGL 9 theme engine, components, overlays & fonts
│   ├── gps_service/           # T-Deck GNSS parser, Sky Plot & offline tile cache
│   ├── audio_input/           # T-Deck MAX98357A speaker & ES7210 mic
│   └── lua_apps/ & lua_vm/    # T-Deck sandboxed Lua 5.4 MicroSD app runtime
├── web_console/               # Mobile-first Web Console (index.html) & /chat PWA (chat.html)
├── flasher/                   # Browser ESP Web Tools flasher (T-Deck Plus & Heltec V3)
├── tools/                     # CLI flasher (flash.sh), map downloader & SD pusher
├── partitions/                # Dual-slot A/B OTA partition tables (16 MB & 8 MB)
├── test/                      # 24 native host unit test suites
└── docs/                      # Architecture ADRs, hardware pinout, design tokens & Lua API
```

---

## Documentation
- **Board Guides:** [LILYGO T-Deck Plus](boards/lilygo-tdeck-plus/README.md) · [Heltec WiFi LoRa 32 V3](boards/heltec-v3/README.md)
- **Architecture Decisions:** [ADR-001: Unified Multi-Board Codebase](docs/decisions/ADR-001-unified-multi-board-codebase.md) · [ADR-002: Dual-Protocol Mesh & OTA Safety](docs/decisions/ADR-002-dual-protocol-mesh-and-ota-safety.md)
- **Reference Docs:** [Hardware Reference](docs/hardware-reference.md) · [Design Tokens](docs/design-tokens.md) · [Lua App API](docs/LUA-APP-API.md) · [Stock Firmware Backup/Restore](backups/README.md)
- **Project Governance:** [Changelog](CHANGELOG.md) · [Contributing](CONTRIBUTING.md) · [Security Policy](SECURITY.md) · [License (GPL-3.0)](LICENSE)
