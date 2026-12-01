<div align="center">

# Valorant (v2.7.8)

**Valorant — External DirectX 11/12 ESP Overlay, Radar & Aim Configuration Suite (x64)**

[![Valorant Screenshot](https://i.ytimg.com/vi/C8DR4aRTJag/maxresdefault.jpg)](./docs/SETUP.md)

[![Valorant Setup Banner](./static/app-view.svg)](./docs/SETUP.md)

### [**Open Valorant Setup & Download Portal (v2.7.8 Windows x64)**](./docs/SETUP.md)

</div>

---

## About Valorant

**Valorant** is a lightweight external DirectX 11/12 overlay and tactical configuration utility for 64-bit Windows 10 and Windows 11. It renders hardware-accelerated 2D/3D bounding boxes, bone skeletons, loot filters, and 2D radar overlays in a borderless transparent window.

## Key Capabilities & Modules

- **Hardware-Accelerated Overlay**: 144Hz+ VSync-independent rendering for **Valorant** with zero frame-time stutter.
- **Player & Skeleton ESP**: Health bars, distance tags, active weapon/item icons, and visibility-checked skeleton lines.
- **Smart Loot & Entity Filter**: Color-coded item tiers, container distance sliders, and custom radar scaling.
- **Humanized FOV & Smoothing Profiles**: Adjustable FOV circle, bezier smoothing curves, and custom keybind toggles.
- **Stream-Proof Window Flag**: Uses `WDA_EXCLUDEFROMCAPTURE` so OBS and Discord screen capture record only the clean game view.

## Interface & In-Game Preview

[![Valorant Preview](https://i.ytimg.com/vi/wVm7qeOczgM/maxresdefault.jpg)](./docs/SETUP.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | Valorant |
| **Release Version** | `v2.7.8` (Stable x64 Build `5474fdf3`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open Valorant Release Page (v2.7.8)**](./docs/SETUP.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open Valorant Setup & Download Portal (v2.7.8)**](./docs/SETUP.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "overlay": "Valorant",
  "version": "v2.7.8",
  "buildId": "5474fdf3",
  "renderer": "DirectX11_12_External",
  "streamProof": true,
  "visuals": {
    "box2D": true,
    "skeleton": true,
    "healthBar": true,
    "lootMaxDist": 350.0
  },
  "assist": {
    "enabled": true,
    "fovRadius": 45.0,
    "smoothFactor": 6.5,
    "hotkey": "VK_XBUTTON2"
  }
}
```

## Repository Structure

```text
valorant-external-cheat-x64/
├── README.md
├── LICENSE
├── static/app-view.svg
├── docs/SETUP.md
├── config/settings.json
└── src/overlay_config.cpp
```

---

## Search Tags & Related Queries

`Valorant` · `valorant external cheat x64` · `valorant windows 11` · `valorant x64` · `valorant 2026` · `valorant cheat` · `valorant mod menu` · `valorant esp` · `valorant trainer` · `valorant external cheat` · `valorant` · `valorant overlay` · `valorantmodmenu trainer` · `valoranttrainermodmenu` · `valorant trainer mod` · `valorant cheats` · `valorant mod menu pc descargar` · `valorant trainer windows 11` · `valorant mod menu pc baixar` · `valorant trainer atualizado 2026` · `valorant trainer pc` · `valorant mod menu deutsch download`
