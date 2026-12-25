<div align="center">

<a href="https://os.bunker-255.com">
  <img src="./assets/social-preview.jpg" alt="B255 OS — Android + Ubuntu 24.04 + AI" width="100%">
</a>

<br><br>

[![Release](https://img.shields.io/github/v/release/bunker-255/b255-os?style=for-the-badge&logo=github&label=RELEASE&color=141418&labelColor=0c0c0f)](https://github.com/bunker-255/b255-os/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/bunker-255/b255-os/total?style=for-the-badge&logo=android&logoColor=3ddc84&label=DOWNLOADS&color=141418&labelColor=0c0c0f)](https://github.com/bunker-255/b255-os/releases/latest)
[![Stars](https://img.shields.io/github/stars/bunker-255/b255-os?style=for-the-badge&logo=sparkles&logoColor=e95420&label=STARS&color=141418&labelColor=0c0c0f)](https://github.com/bunker-255/b255-os/stargazers)

[![Ubuntu](https://img.shields.io/badge/Ubuntu_24.04_LTS-ARM64_Rootless-e95420?style=flat-square&logo=ubuntu&logoColor=white)](https://os.bunker-255.com)
[![Android](https://img.shields.io/badge/Android-10%2B_(API_29)-3ddc84?style=flat-square&logo=android&logoColor=0c0c0f)](https://os.bunker-255.com/#download)
[![Wayland](https://img.shields.io/badge/Display-Wayland_Compositor-f3f3f6?style=flat-square&logo=wayland&logoColor=0c0c0f)](https://os.bunker-255.com/#architecture)
[![OWL](https://img.shields.io/badge/UI_Engine-OWL_v32-141418?style=flat-square&logo=codeblocks&logoColor=e95420)](https://os.bunker-255.com/#specs)
[![AI Agents](https://img.shields.io/badge/AI_Agents-Claude_%7C_Codex_%7C_Gemini_%7C_OpenCode-141418?style=flat-square&logo=openai&logoColor=white)](https://os.bunker-255.com/#architecture)

<p>
  <a href="https://os.bunker-255.com"><strong>Official Website</strong></a> ·
  <a href="https://github.com/bunker-255/b255-os/releases/latest"><strong>Download APK</strong></a> ·
  <a href="https://github.com/bunker-255/b255-os-store"><strong>App Store</strong></a> ·
  <a href="#architecture"><strong>Architecture</strong></a> ·
  <a href="#owl-engine--live-restyle"><strong>OWL Engine</strong></a> ·
  <a href="#comparison"><strong>Comparison</strong></a> ·
  <a href="#по-русски"><strong>Русский</strong></a>
</p>

</div>

<br>

> [!TIP]
> **Your phone rewrites itself on demand.** Ask an AI coding agent in plain text or by voice to change themes, soften corners, build a live CPU monitor, or generate a 60fps mini-app — B255 OS compiles and hot-reloads the home screen in **under 1 second**.

---

## Download for Android

<div align="center">

[![Download for Android](https://img.shields.io/badge/Download_APK_for_Android-B255--OS.apk_(60.0_MB)-e95420?style=for-the-badge&logo=android&logoColor=white)](https://github.com/bunker-255/b255-os/releases/latest/download/B255-OS.apk)
&nbsp;
[![Visit Website](https://img.shields.io/badge/Official_Site-os.bunker--255.com-141418?style=for-the-badge&logo=googlechrome&logoColor=white)](https://os.bunker-255.com)

</div>

| Field | Value |
|---|---|
| **Latest Version** | `v1.22.2-b255os` (`versionCode 69`) |
| **Package ID** | `dev.bunkerlauncher` |
| **Platform** | Android 10+ (API 29) · ARM64 (`aarch64`) · **No root required** |
| **Linux Runtime** | Optional 1-tap **Ubuntu 24.04 LTS ARM64** (`proot` + Wayland) |
| **File Size** | `60.0 MB` (`62,870,354` bytes) |
| **SHA-256** | `e04235c660edf10d10c271b135d611c5f7b1226574f2ceba81f06b6d1fb3a48a` |

---

## Core Capabilities

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>01 · AI-Editable Everything</h3>
      <p>Every widget, full-page <strong>Face</strong>, app drawer (<code>drawer.owl</code>), recent strip (<code>strip.owl</code>), terminal keybar (<code>keybar.owl</code>), mini-app, and live shader wallpaper is a plain-text <code>.owl</code> file. AI agents inspect live previews via <code>owl-check</code> and ship updates in &lt; 1s.</p>
    </td>
    <td width="50%" valign="top">
      <h3>02 · Rootless Ubuntu 24.04 ARM64</h3>
      <p>Full rootless <strong>Ubuntu 24.04 LTS ARM64</strong> running natively alongside Android via <code>proot</code>. Install packages with <code>apt-get</code> and <code>mise</code>, run Python, Node.js, and Git — zero root or bootloader unlock required.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>03 · Native Wayland + Android Recents</h3>
      <p>B255 OS ships a built-in <strong>Wayland compositor</strong>. Terminals (<code>foot</code> + built-in JetBrains Mono terminal) and graphical Linux apps open as independent windows with their own cards inside Android Recents.</p>
    </td>
    <td width="50%" valign="top">
      <h3>04 · Voice Agents, Keyboards &amp; Sync</h3>
      <p>Plug in <strong>Claude Code, Codex, Gemini CLI, Copilot, OpenCode, Qwen, or Pi</strong>. Speak via local Android STT, navigate with <code>Super+T / D / 1–9</code>, use 12-column foldable layouts, and sync across devices via <code>b255 devices</code>.</p>
    </td>
  </tr>
</table>

---

## Architecture

<table>
  <tr>
    <td width="52%" align="center">
      <img src="./assets/arch-layers.jpg" alt="B255 OS 3-layer exploded architecture" width="100%">
      <br><sub><strong>Three-layer stack:</strong> OWL v32 UI · Wayland + AI Bridge · Ubuntu 24.04 ARM64</sub>
    </td>
    <td width="48%" align="center">
      <img src="./assets/linux-android.jpg" alt="Linux and Android united in B255 OS" width="100%">
      <br><sub><strong>Linux + Android:</strong> united natively in userspace without root</sub>
    </td>
  </tr>
</table>

---

## OWL Engine & Live Restyle

Every visual token lives in `~/.config/b255-os/style/style.toml`, and every widget is a lightweight declarative `.owl` file:

```toml
# ~/.config/b255-os/style/style.toml
version = 1
theme = "tokyo-night"          # 23 built-in themes (dark & light)
wallpaper = "wallpaper-aurora.owl"

[widgets]
gaps-in = 6
opacity = 0.88
frost = true

[corners]
scale = 0                      # 0 sharp tiling · 0.5 soft · 1 round
```

```qml
// ~/.config/b255-os/widgets/50-memory.owl
widget "memory" {
  meta { owl: 32 }
  size: 3x4

  source mem = cmd("free -b | awk '/Mem:/ {print $2, $3}'") every 5s
  let pct    = num(words(mem)[1]) / num(words(mem)[0]) * 100
  let hist   = history(pct, 40)

  onTap: terminal("btop")

  Column {
    Text { text: "ubuntu memory"; style: muted }
    Text { text: "${round(pct)}%"; style: title; color: pct > 85 ? red : foreground }
    Progress { value: pct; animate value: spring() }
    Sparkline { values: hist; min: 0; max: 100; area: true; weight: 1 }
  }
}
```

> [!NOTE]
> Broken `.owl` files never crash the home screen — errors stay isolated to a single tile (`.errors/`), and system panels automatically fall back to `.stock-*`.

---

## Comparison

| Capability | B255 OS | Stock Android + Termux | Standard Launchers |
|---|:---:|:---:|:---:|
| **Linux Distribution** | **Ubuntu 24.04 LTS (ARM64)** | Termux packages | None |
| **Package Managers** | **`apt-get` + `mise`** | `pkg` | None |
| **Root Required** | No (`proot`) | No | No |
| **Wayland Windows in Recents** | Yes (built-in) | External X11 / VNC | No |
| **AI-Editable Home UI (OWL v32)** | Yes (`< 1s` hot-reload) | No | No |
| **Built-in Color Themes** | 23 palettes (dark & light) | Manual | Static icon packs |
| **Local SSH Device Sync** | `b255 devices` (QR) | Manual | No |

---

<details>
<summary><strong>Full Technical Specifications &amp; Keyboard Shortcuts</strong></summary>

<br>

| Category | Details |
|---|---|
| **Linux Runtime** | Ubuntu 24.04 LTS ARM64 (`proot`, rootless, optional 1-tap install) |
| **Display Server** | Built-in Wayland compositor · standalone Android Recents cards |
| **Terminals** | Built-in terminal (JetBrains Mono) + `foot` |
| **UI Engine** | OWL v32 · `cmd`, `http`, `ws`, `stream`, `file`, `android.*` sources · Canvas, 3D scenes &amp; GLSL Shaders up to 60 fps |
| **Themes** | 23 built-in themes (Tokyo Night, Gruvbox, Catppuccin, Nord, Kanagawa, Rosé Pine, Everforest, Retro-82, etc.) |
| **AI Agents** | Claude Code, Codex, Gemini CLI, Copilot CLI, OpenCode, Grok, Qwen, Pi (`AGENTS.md` auto-context) |
| **Phone CLI Bridge** | `b255 battery`, `location`, `calendar`, `airpods`, `notify`, `share`, `folders`, `get`, `put`, `pick`, `devices`, `version` |
| **Foldables** | Dedicated cover screen &amp; 12-column `unfolded-layout` |
| **Keyboard Shortcuts** | `Super+T` (terminal) · `Super+D` (app drawer) · `Super+1–9` (pages &amp; Faces) · `keybar.owl` (custom Esc/Ctrl/Tab/Vim bar) |

</details>

---

## Quick Start

1. Download **[`B255-OS.apk`](https://github.com/bunker-255/b255-os/releases/latest/download/B255-OS.apk)** (or from [os.bunker-255.com](https://os.bunker-255.com)).
2. Install on Android 10+ (ARM64) and set **B255 OS** as your default home launcher.
3. *(Optional)* Open **Settings → Install Linux** to deploy rootless **Ubuntu 24.04 ARM64** in one tap.
4. Tap the prompt bar at the bottom of your screen and ask your AI agent to redesign your home screen.

---

## По-русски

**B255 OS** — Android-лаунчер с полноценной **Ubuntu 24.04 ARM64 без root**, встроенным **Wayland-композитором**, 23 встроенными темами и строкой **ИИ-агента**, который меняет дизайн, виджеты, живые обои и мини-приложения прямо на телефоне меньше чем за секунду.

- **Официальный сайт:** [https://os.bunker-255.com](https://os.bunker-255.com)
- **Скачать APK (`60.0 MB`):** [GitHub Releases (`v1.22.2-b255os`)](https://github.com/bunker-255/b255-os/releases/latest)
- **Каталог магазина:** [bunker-255/b255-os-store](https://github.com/bunker-255/b255-os-store)
- **Архитектура:** стабильная **Ubuntu 24.04 LTS** (`apt-get` + `mise`), декларативный движок **OWL v32**, `style.toml`, Wayland, горячие клавиши и локальная SSH-синхронизация устройств.

---

<div align="center">

Part of the **[BUNKER-255](https://bunker-255.com)** ecosystem · [Website](https://os.bunker-255.com) · [Telegram](https://t.me/bunker255)

</div>
