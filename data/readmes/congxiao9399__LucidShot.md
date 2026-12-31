<div align="center">

<img src="docs/assets/app-icon.png" width="92" height="92" alt="LucidShot App Icon" />

# LucidShot

**Replace $130+/yr of CleanShot X + Screen Studio + Snipaste + OCR with one ~15 MB native MIT open-source studio.**
*Pure Swift (macOS Universal) & native .NET 8 WPF (Windows 10/11) — zero Electron, offline PII Auto-Redact (`Z`), Auto-Zoom Recording & 1-Click GIF, and 10 live languages.*

[![GitHub Stars](https://img.shields.io/github/stars/congxiao9399/LucidShot?style=social)](https://github.com/congxiao9399/LucidShot/stargazers)
[![Downloads](https://img.shields.io/github/downloads/congxiao9399/LucidShot/total?color=2563EB&label=Downloads)](https://github.com/congxiao9399/LucidShot/releases/latest)
[![Release](https://img.shields.io/github/v/release/congxiao9399/LucidShot?color=22C55E&label=Download)](https://github.com/congxiao9399/LucidShot/releases/latest)
[![macOS 14+](https://img.shields.io/badge/macOS-14.0%2B_Universal-0071E3?logo=apple&logoColor=white)](https://github.com/congxiao9399/LucidShot/releases/latest)
[![Windows 10/11](https://img.shields.io/badge/Windows-10%2F11_Native-0078D6?logo=windows&logoColor=white)](https://github.com/congxiao9399/LucidShot/releases/latest)
[![macOS CI](https://github.com/congxiao9399/LucidShot/actions/workflows/ci.yml/badge.svg)](https://github.com/congxiao9399/LucidShot/actions/workflows/ci.yml)
[![Windows CI](https://github.com/congxiao9399/LucidShot/actions/workflows/windows-ci.yml/badge.svg)](https://github.com/congxiao9399/LucidShot/actions/workflows/windows-ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-22C55E.svg)](LICENSE)

🌐 **English** · [简体中文](README_CN.md) · [繁體中文](docs/i18n/README_zh-TW.md) · [日本語](docs/i18n/README_ja.md) · [한국어](docs/i18n/README_ko.md) · [Español](docs/i18n/README_es.md) · [Français](docs/i18n/README_fr.md) · [Italiano](docs/i18n/README_it.md) · [Deutsch](docs/i18n/README_de.md) · [العربية](docs/i18n/README_ar.md)

🔗 [**Official Website**](https://congxiao9399.github.io/LucidShot/) · [**Download macOS & Windows**](https://github.com/congxiao9399/LucidShot/releases/latest) · [**Watch Full HD Demo (MP4)**](docs/assets/lucidshot-showcase.mp4) · [**Vote on Roadmap 🗺️**](https://github.com/congxiao9399/LucidShot/issues/1)

<br />

<img src="docs/assets/lucidshot-showcase.gif" alt="LucidShot Full-Feature Product Tour — Capture, PII Auto-Redact, Beautify, Auto-Zoom Recording, OCR, Table, Translate, AI Vision & 10 Languages" width="880" />

*Full-feature walkthrough: Smart Capture & Vector Annotations → Offline Smart PII Auto-Redact (`Z`) → Beautify & Watermark → Auto-Zoom Screen & GIF Recording → Offline OCR & Smart Table → Image Translation & AI Vision → 10-Language Live Switcher (macOS & Windows).*

</div>

> **⚡ Install in 10 seconds:**
> - **macOS (Homebrew — auto-clears Gatekeeper & links global `lucidshot` CLI):** `brew install --cask congxiao9399/tap/lucidshot`
> - **Windows 10/11 & Direct DMG:** Download `Setup.exe`, `~7 MB Lite ZIP`, `Portable ZIP`, or `Universal .dmg` from [**GitHub Releases**](https://github.com/congxiao9399/LucidShot/releases/latest)
> - ⭐ **Enjoying LucidShot?** Give it a **Star** above — it helps other developers discover a free, zero-Electron native tool!

---

## Why LucidShot?

Most capture tools force a painful trade-off: either pay $80+/year across separate apps (CleanShot X + Screen Studio + Snipaste + OCR tool), or settle for bloated Electron wrappers eating 400+ MB RAM.

**LucidShot** is 100% free, MIT open-source, and built natively on both desktop platforms:
- **macOS (`Swift + AppKit + SwiftUI + ScreenCaptureKit + Apple Vision`)**: Universal Binary (`arm64` + `x86_64`), transient `VisionWorker` subprocess reclaims ML/GPU memory immediately — staying around **~15 MB idle RAM**, with official Homebrew Tap & global `lucidshot` CLI.
- **Windows (`C# + .NET 8 WPF + Win32/DWM + WinRT OCR`)**: Zero Electron overhead, native multi-DPI (`125%–250%`) capture precision, built-in offline OCR, embedded video playback, CLI subcommands, portable `.zip`, ~7 MB Lite ZIP & `Setup.exe` installer.

### How LucidShot Compares

| Feature | **LucidShot** | CleanShot X | Screen Studio | Snipaste | ShareX |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Platform** | **macOS Universal & Win** | macOS only | macOS only | macOS & Win | Windows only |
| **Price & License** | **Free · MIT OSS** | Paid | Paid | Freemium | Free · GPL |
| **Offline Smart PII Auto-Redact (`Z`) + Regex** | ✅ | ❌ | ❌ | ❌ | ❌ |
| **Smart Snap + 11 Vector Annotations + Magnifier** | ✅ | ✅ | ❌ | ✅ | ✅ |
| **Floating Pin + Click-Through Ghost Mode** | ✅ | ✅ | ❌ | ✅ | ❌ |
| **Beautify Studio + Corner Watermark** | ✅ | ✅ | ❌ | ❌ | ❌ |
| **Auto-Zoom Recording + Trim, Speed & GIF** | ✅ | ❌ | ✅ | ❌ | ❌ |
| **Built-in Offline OCR + Smart Table CSV** | ✅ Both OS | OCR only | ❌ | ❌ | Plugin |
| **In-Place Image Translation + AI Vision Chat** | ✅ | ❌ | ❌ | ❌ | ❌ |
| **10-Language Live UI (incl. Arabic RTL)** | ✅ | English | English | Multi | Multi |

---

## Complete Feature Gallery

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/assets/showcase-capture-overlay.png" alt="Smart Capture Overlay, Annotations & 8x Magnifier" />
      <sub><b>1. Precision Capture & Vector Annotations (<code>⌥A</code> / <code>Alt+A</code>)</b><br />Window/UI snapping, 8× magnifier + HEX copy, filled vector arrows, <code>Shift</code> lock, steps ①② & blur</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/assets/showcase-pii-redact.png" alt="Smart PII Auto-Redact Studio" />
      <sub><b>2. Smart PII Auto-Redact (<code>Z</code>) — 100% Offline</b><br />Auto-detect API keys, JWTs, emails, phones, IPs & cards — per-item toggles, drag boxes & custom regex</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/assets/beautify-studio.png" alt="One-Click Beautify Studio" />
      <sub><b>3. One-Click Beautify Studio & Watermark (<code>U</code>)</b><br />6 studio backdrops, padding, corner radius, shadow, 5 aspect presets & optional corner watermark</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/assets/recording-studio-light.png" alt="Auto-Zoom Screen Recording Studio (Light)" />
      <sub><b>4. Auto-Zoom Recording Studio (<code>⌥⇧R</code> / <code>Alt+Shift+R</code>)</b><br />Click-clustered zoom, trim in/out, 0.75×–2× speed, manual keyframes, 1-click GIF & optional TTS</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/assets/showcase-ocr.png" alt="Offline OCR & QR Recognition" />
      <sub><b>5. Built-in Offline OCR & QR Scanner (<code>O</code>)</b><br />Native Apple Vision (macOS) & Windows 10/11 OCR — instant text extraction & QR links</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/assets/showcase-table.png" alt="Smart Table Extraction" />
      <sub><b>6. Smart Table Extraction (<code>E</code>)</b><br />Reconstruct screenshot tables on macOS & Windows — copy TSV / Markdown or export Excel CSV</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/assets/showcase-translate.png" alt="Image Translation" />
      <sub><b>7. In-Place & Bilingual Image Translation (<code>L</code>)</b><br />Translate screenshots across 10 languages with fast no-key mode or AI Vision</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/assets/showcase-ai-vision.png" alt="Multimodal AI Vision Chat" />
      <sub><b>8. Multimodal AI Vision Chat (<code>A</code>)</b><br />Streaming Q&A with reasoning trace — DeepSeek, Gemini, OpenAI, OpenRouter & Ollama</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/assets/settings-dark.png" />
        <source media="(prefers-color-scheme: light)" srcset="docs/assets/settings-light.png" />
        <img src="docs/assets/settings-light.png" alt="macOS Settings & 10-Language Switcher" />
      </picture>
      <sub><b>9. macOS Universal Edition & 10-Language Switcher</b><br />Apple Silicon & Intel · Homebrew Tap · global <code>lucidshot</code> CLI & in-app update checker</sub>
    </td>
    <td width="50%" align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/assets/windows-settings-dark.png" />
        <source media="(prefers-color-scheme: light)" srcset="docs/assets/windows-settings-light.png" />
        <img src="docs/assets/windows-settings-light.png" alt="Windows Native WPF Edition" />
      </picture>
      <sub><b>10. Native Windows 10/11 Edition (.NET 8 WPF)</b><br />Zero Electron · HiDPI precision, WinRT OCR, Scroll HUD, embedded player, CLI & ~7 MB Lite ZIP</sub>
    </td>
  </tr>
</table>

---

## Core Capabilities

### Smart PII Auto-Redact (`Z`) — 100% Offline Privacy
- Automatically detects and redacts **API Keys** (`sk-`, `ghp_`, `AIza`, `AKIA`, `xoxb-`), **JWT / Bearer Tokens**, **Email Addresses**, **Phone Numbers**, **IPv4 Addresses**, and **Luhn-validated Bank Cards** directly on-device before you share screenshots in Slack, GitHub issues, or docs.
- Fine-grained controls on both **macOS** and **Windows**: switch live between **Pixel Mosaic**, **Gaussian Blur**, and **Solid Privacy Bar**, toggle **individual items** via checkboxes, **drag on the preview** to add manual redaction boxes (`Undo Box`), add **Custom Keywords / `/regex/`** patterns, and click **Compare Original**.

### 10-Language Native Interface (English Default)
- Launches in **English** by default and switches live without restart via **Settings → General → Interface Language** or **Menu Bar / System Tray → Language**.
- 100% parity across **10 languages** (706 strings):
  `English` · `简体中文` · `繁體中文` · `日本語` · `한국어` · `Español` · `Français` · `Italiano` · `Deutsch` · `العربية` *(full Right-to-Left RTL layout)*

### Precision Capture, Vector Annotations, Beautify Watermark & Floating Pins
- **Smart Snapping (`Tab`)**: Auto-detects windows and macOS Accessibility UI elements; full Windows HiDPI (`125%–250%`) precision; Rectangle/Circle (`X`), Reuse Last Region (`Q`), `3s` / `5s` Delay, Scrolling Long Screenshot (`W`) with floating **Stop & Stitch HUD**, and 8× Pixel Magnifier + HEX copy (`C`).
- **11 Annotation Tools**: Select (`D`), Rectangle (`R`, `Shift` for Square), Ellipse (`C`, `Shift` for Circle), Filled Vector Arrow (`V`, `Shift` for 45°), Brush (`B`), Highlighter (`H`), Step Numbers (`N`), Text (`T`), 170+ Emojis & Custom Stickers (`K`), Mosaic (`M`), Gaussian Blur (`F`), and Undo (`⌘Z` / `Ctrl+Z`).
- **Beautify Studio (`U`) & Floating Pin (`P`)**: 6 studio backdrops, 5 aspect presets, **optional Corner Watermark**, always-on-top desktop pins with scroll-to-zoom, `Option/Alt + Scroll` opacity, edge-docking (`M`), and Click-Through Ghost Mode (`X` / global exit `⌥⇧X` or `Alt+Shift+X`).

### Auto-Zoom Screen Recording (`⌥⇧R` / `Alt+Shift+R`) & 1-Click Auto-Zoom GIF
- **Click-Tracking Auto-Zoom + Trim, Speed & GIF**: Smooth click clustering, Catmull-Rom cursor smoothing, click ripples, zero-letterbox clamping, **Trim In/Out**, **Playback Speed (`0.75×`–`2.0×`)**, **Manual Zoom Keyframes**, **1-click Auto-Zoom GIF export** on macOS, and **embedded inline MP4 player** on Windows.
- **Optional Custom HTTP TTS Narration**: Connect any self-hosted HTTP TTS server to generate voiceover + UTF-8 `.srt` subtitles with `-18 dB` background audio ducking ([`docs/TTS_SERVER_API.md`](docs/TTS_SERVER_API.md)).

### Offline Vision, Translation, AI Chat, Cross-Platform CLI & Cloud Archive
- **Built-in Offline OCR (`O`) & Smart Table (`E`)**: Apple Vision on macOS and built-in **Windows 10/11 `Windows.Media.Ocr`** on Windows (zero external dependencies) extract text, QR codes, and structured TSV/CSV/Markdown tables.
- **Image Translation (`L`) & AI Vision Chat (`A`)**: Free fast translation plus built-in presets for **DeepSeek**, **Google Gemini**, **OpenAI**, **OpenRouter**, and **offline local Ollama**.
- **Cross-Platform CLI Automation (Raycast / Alfred / PowerShell / Shell)**:
  ```bash
  # macOS (global `lucidshot` symlink installed automatically via Homebrew Cask)
  lucidshot capture --redact --output shot.png
  lucidshot redact secrets.png clean.png --style mosaic --custom "acme-corp,/EMP-\d{4}/"

  # Windows
  LucidShot.exe redact secrets.png clean.png --style blur --custom "acme-corp,/EMP-\d{4}/"
  ```
- **Searchable History & Google Drive Sync (`G`)**: Local OCR-indexed screenshot history and automatic Google Drive for Desktop monthly archiving (`LucidShot Captures/YYYY-MM/`).

---

## Download & Install

### macOS (macOS 14+ Universal — Apple Silicon & Intel)
- **Homebrew (Recommended — 1 command, auto-clears quarantine & links global `lucidshot` CLI):**
  ```bash
  brew install --cask congxiao9399/tap/lucidshot
  ```
- **Direct Universal DMG:**
  1. Download **`LucidShot-<version>.dmg`** from [**GitHub Releases**](https://github.com/congxiao9399/LucidShot/releases/latest) and drag **`LucidShot.app`** into **`Applications`**.
  2. Run once before first launch (ad-hoc signed open-source build):
     ```bash
     xattr -cr /Applications/LucidShot.app
     ```
  3. Launch **LucidShot** and grant **Screen & System Audio Recording** in **System Settings → Privacy & Security**.

### Windows (Windows 10/11 x64)
- **Installer (Recommended)**: Download **`LucidShot-<version>-win-x64-Setup.exe`** from [**GitHub Releases**](https://github.com/congxiao9399/LucidShot/releases/latest) *(self-contained, no runtime needed)*.
- **Portable**: Download **`LucidShot-<version>-win-x64-portable.zip`**, unzip anywhere, and run **`LucidShot.exe`**.
- **Ultra-Light Lite ZIP (~7 MB)**: Download **`LucidShot-<version>-win-x64-lite.zip`** if you already have the .NET 8 Desktop Runtime installed.
- **Optional FFmpeg (for MP4/GIF export)**:
  ```powershell
  winget install Gyan.FFmpeg
  ```

### Build from Source

<details>
<summary><b>Build macOS from Source (Swift 5.10+)</b></summary>

```bash
git clone https://github.com/congxiao9399/LucidShot.git
cd LucidShot
bash scripts/build_app.sh --install   # or --dmg
swift test
```
</details>

<details>
<summary><b>Build Windows from Source (.NET 8 SDK)</b></summary>

```powershell
git clone https://github.com/congxiao9399/LucidShot.git
cd LucidShot
dotnet test windows/tests/LucidShot.Core.Tests/LucidShot.Core.Tests.csproj -c Release
dotnet publish windows/src/LucidShot.Windows/LucidShot.Windows.csproj -c Release -r win-x64 --self-contained true -o windows/publish/win-x64
```
</details>

---

## Keyboard Shortcuts

| Action | macOS | Windows |
| :--- | :---: | :---: |
| Start Smart Capture | `⌥ A` | `Alt + A` |
| Auto-Zoom Screen Recording | `⌥ ⇧ R` | `Alt + Shift + R` |
| Exit Click-Through Ghost Pins | `⌥ ⇧ X` | `Alt + Shift + X` |
| Toggle Window Snap / Freeform | `Tab` | `Tab` |
| Reuse Last Region / Copy HEX Color *(before lock)* | `Q` / `C` | `Q` / `C` |
| Pin / Beautify / PII Redact / GIF / MP4 | `P` / `U` / `Z` / `I` / `Y` | `P` / `U` / `Z` / `I` / `Y` |
| OCR / Table / Translate / AI Vision Chat | `O` / `E` / `L` / `A` | `O` / `E` / `L` / `A` |
| Save Drive / Save Local / Copy to Clipboard | `G` / `S` / `↩` | `G` / `S` / `Enter` |

---

## Data & Privacy

- All screenshots, history indices, recordings, and API credentials are stored **100% locally** (`~/Library/Application Support/LucidShot/` on macOS, `%APPDATA%\LucidShot\` on Windows).
- Offline capture, annotation, PII auto-redact, beautify, pinning, GIF/MP4 recording, and offline OCR require **zero internet access**.
- Network calls occur **only** when you explicitly trigger AI Vision chat, online translation, or an optional self-hosted TTS endpoint.

---

## Support, Community & Star History

If **LucidShot** saves you time or replaces paid utilities in your workflow, please consider giving it a ⭐ **Star** on GitHub and sharing it with your developer friends!

<p align="left">
  <a href="https://twitter.com/intent/tweet?text=LucidShot%20%E2%80%94%20Free%20MIT%20open-source%20native%20alternative%20to%20CleanShot%20X%20%2B%20Screen%20Studio%20%2B%20Snipaste%20for%20macOS%20(%7E15MB%20Swift)%20%26%20Windows%20(.NET%208)%20with%20offline%20PII%20auto-redact%20%26%20auto-zoom%20recording!&url=https%3A%2F%2Fgithub.com%2Fcongxiao9399%2FLucidShot"><img src="https://img.shields.io/badge/Share%20on-X%20%2F%20Twitter-000000?style=for-the-badge&logo=x&logoColor=white" alt="Share on X" /></a>
  <a href="https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fcongxiao9399%2FLucidShot&title=LucidShot%20%E2%80%94%20Free%20open-source%20native%20macOS%20%26%20Windows%20screenshot%2C%20offline%20PII%20auto-redact%20%26%20auto-zoom%20screen%20recorder"><img src="https://img.shields.io/badge/Share%20on-Reddit-FF4500?style=for-the-badge&logo=reddit&logoColor=white" alt="Share on Reddit" /></a>
  <a href="https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fcongxiao9399%2FLucidShot&t=Show%20HN%3A%20LucidShot%20%E2%80%93%20Native%20macOS%20%26%20Windows%20screenshot%2C%20offline%20PII%20auto-redact%20%26%20auto-zoom%20recorder"><img src="https://img.shields.io/badge/Discuss%20on-Hacker%20News-FF6600?style=for-the-badge&logo=ycombinator&logoColor=white" alt="Share on Hacker News" /></a>
</p>

- 🗺️ Public Roadmap & Feature Voting: [GitHub Discussions](https://github.com/congxiao9399/LucidShot/discussions)
- 🐛 Bug Reports & Feature Requests: [GitHub Issues](https://github.com/congxiao9399/LucidShot/issues)
- 🤝 Contributing Guide: [`CONTRIBUTING.md`](CONTRIBUTING.md)

<details>
<summary><b>📈 Star History</b></summary>
<br />
<a href="https://star-history.com/#congxiao9399/LucidShot&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=congxiao9399/LucidShot&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=congxiao9399/LucidShot&type=Date" />
    <img alt="LucidShot Star History Chart" src="https://api.star-history.com/svg?repos=congxiao9399/LucidShot&type=Date" width="680" />
  </picture>
</a>
</details>

## License

Released under the [MIT License](LICENSE).
