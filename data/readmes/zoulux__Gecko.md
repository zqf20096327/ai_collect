<div align="center">
  <img src="Resources/icon.svg" width="92" height="92" alt="Gecko Logo" />
  <h1>Gecko</h1>
  <p><strong>Native macOS Screenshot, Floating Pin, Scrolling Capture, Live Screen/GIF Recorder, and Dual-Engine OCR &amp; Translation Tool</strong></p>
  <p>
    1:1 interaction &amp; menu parity with <strong>Snipaste</strong>, combined with <strong>PixPin</strong>-style scrolling long screenshots and non-jumping live-annotated screen recording.<br/>
    Built 100% natively with <code>Swift + AppKit + ScreenCaptureKit + Vision + Translation + AVFoundation</code> (~1.8 MB archive, zero Electron overhead).
  </p>
  <p>
    <strong>English</strong> · <a href="README_ZH.md">简体中文</a>
  </p>
  <p>
    <a href="https://github.com/zoulux/Gecko/releases"><img src="https://img.shields.io/github/v/release/zoulux/Gecko?color=0A84FF&label=Release" alt="Latest Release" /></a>
    <a href="https://github.com/zoulux/Gecko/releases"><img src="https://img.shields.io/github/downloads/zoulux/Gecko/total?color=30D158&label=Downloads" alt="Total Downloads" /></a>
    <img src="https://img.shields.io/badge/Platform-macOS%2015%2B%20(Apple%20Silicon)-blue" alt="Platform" />
    <img src="https://img.shields.io/badge/Language-Swift%206-orange" alt="Swift" />
    <img src="https://img.shields.io/badge/Homebrew-Cask-FBB040" alt="Homebrew" />
    <img src="https://img.shields.io/badge/License-MITNC--1.0-green" alt="License" />
  </p>
</div>

---

## Installation

### 1. Homebrew One-Liner (Recommended)

```bash
brew install --cask zoulux/gecko/gecko
```

Once installed, launch **Gecko** from Launchpad or `/Applications/Gecko.app` (the Cask automatically clears macOS quarantine attributes).

```bash
# Upgrade to the latest release
brew upgrade --cask gecko

# Uninstall (append --zap to also remove ~/.gecko config directory)
brew uninstall --cask gecko
```

### 2. Direct Download

Download the latest `Gecko-v*-macos-arm64.zip` from [GitHub Releases](https://github.com/zoulux/Gecko/releases), unzip it, and open `Gecko.app` (when launched from `~/Downloads` or another folder, Gecko automatically moves itself to `/Applications/Gecko.app`).

### 3. Build from Source

Requirements: **macOS 15.0 (Sequoia)** or later on Apple Silicon (`arm64`) with Xcode Command Line Tools (Swift 6+).

```bash
git clone https://github.com/zoulux/Gecko.git
cd Gecko

# Run all 10 automated & chaos stress test suites (295 assertions)
make test

# Build Release bundle and install to /Applications/Gecko.app
make app

# Build and launch immediately
make run
```

---

## Key Features

### 1. 1:1 Snipaste Instant Multi-Monitor Capture & Pixel Loupe
- **Instant Freeze-Frame Snipping (`F1` / customizable e.g. `⌃⌘A`)**: Captures all Retina displays concurrently via `ScreenCaptureKit` and auto-detects windows and inner UI controls under the cursor (use the mouse wheel to step through parent/child element depth).
- **`15×15` Physical Pixel Magnifier**: Press `Shift` to toggle `RGB` / `HEX` readout live, `C` to copy the exact pixel color under the cursor, and arrow keys for `1px` cursor nudging.
- **History Replay & Quick Modes**: Press `,` / `.` during snipping to replay previous capture regions and vector annotations; supports `⌘F1` (Snip & Auto-Copy), `⇧F1` (Custom Last-Region Snip), `1px` arrow-key movement, and `⇧` / `⌘` + arrow-key edge shrinking/expansion.

### 2. Vector Annotation Suite & Path-Based Partial Eraser
- **Complete Annotation Tools**: Rectangle / Ellipse (stroke & fill), Polyline / Tapered Arrow, Smooth Pencil, Highlighter Marker, `CoreImage` Pixelate Mosaic & Gaussian Blur (brush or rectangle), Inline Text, and Auto-Incrementing Counter Badges.
- **Path-Based Partial Eraser & Per-Tool Independent Stroke Widths**: Every tool (Rectangle, Ellipse, Arrow, Line, Pencil, Marker, Mosaic, Eraser, etc.) **remembers its own independent `2px / 4px / 8px` stroke width and style settings**; the Eraser uses `CGContext.beginTransparencyLayer` + `.clear` blend mode to erase **only the exact pixels along your stroke**. Supports `Tab` paired sub-tool switching, `1/2` or `[/]` or scroll-wheel sizing, `⌘Z` / `⇧⌘Z` undo/redo, and post-draw shape dragging.

### 3. `F3` Always-on-Top Floating Pins
- **Pin Anything**: Press `F3` during snipping to lift the selection directly onto the screen without flicker, or press `F3` anytime to pin images, plain text, or color codes from the clipboard as crisp floating cards.
- **Rich Pin Gestures & 1:1 Context Menu**: Cursor-centered wheel zoom, `⌘ + Wheel` opacity, `1 / 2` 90° rotation, `3 / 4` horizontal/vertical flip, grayscale & invert filters, double-click close, `⇧ + Double-Click` quick thumbnail, **right-button drag crop thumbnail**, `Space` secondary annotation toolbar on pins, `⌥ + Left-Drag` to drag out as a PNG file into any app, 5 pin groups (`⌘F3`), mouse click-through, and automatic crash-safe session backup & restore.

### 4. Non-Jumping Scrolling Long Screenshot (`L`)
- Click the Long Screenshot icon or press `L` on the snip toolbar: the **primary screenshot toolbar stays completely motionless** while unfolding the scrolling capture bar underneath and a live stitched preview panel on the right.
- Supports **Vertical (`↕`) and Horizontal (`↔`)** stitching, `A` auto-scroll, sticky header/footer and scrollbar deduplication, backward-scroll protection, and `J` / `K` (or slider) non-destructive start/end trimming.

### 5. Non-Jumping Live Video & Animated GIF Recording (`G`) with Live Drawing
- Click the Video icon or press `G` to expand the recording control bar directly beneath the screenshot toolbar (`5–60 FPS`, countdown, cursor & click-ripple highlights, system audio, and microphone voiceover).
- **Draw Live Into Your Recording**: Keep using Rectangle, Arrow, Pencil, Marker, Text, and Path Eraser tools directly inside the recording region while capturing—annotations are encoded live into the video, and deselecting a tool immediately restores mouse pass-through to underlying apps.
- **Trim & Dual Export**: Preview recorded clips immediately, trim start/end points, and export hardware-encoded **MP4 (H.264)** or optimized **Animated GIF** (`10/15/24 FPS`, `100%/75%/50%` scaling, optional bottom playback progress bar).

### 6. Dual-Engine OCR, QR Code Decoding (`⌘O`) & Automatic Translation
- **Right-Docked Dark HUD Card (OCR + QR Unified)**: Pressing `⌘O` (or clicking `OCR` on a snip or pin) keeps your selection open and docks a dark HUD card right beside it. **QR codes and barcodes are prioritized automatically at the top** (supporting multiple codes per image, tightly-cropped zero-margin recovery, dark-mode inverted QR codes, one-click **Open Link** for URLs, and **Copy Key** for Wi-Fi codes), above the editable text well with soft line-break merge/restore and one-click Pin.
- **Dual-Engine OCR**:
  - **Native Apple Vision (Default)**: Uses the precompiled [vision_ocr.swift](scripts/vision_ocr.swift) helper for instant, 100% offline multilingual text recognition (custom `.swift` scripts also supported).
  - **OpenAI-Compatible Multimodal LLM**: Connects to any `/v1/chat/completions` vision model (OpenAI, Qwen-VL, Gemini, local **Ollama** / LM Studio, etc.) with **live SSE token streaming**, automatic Chain-of-Thought suppression (`reasoning_effort: "none"`), and automatic proxy bypass & keyless support for `localhost` / LAN servers.
- **Dual-Engine Translation**:
  - Defaults to **Auto Detect**, translating recognized text into Gecko's active display language (automatically complementing Chinese ⇄ English).
  - Prioritizes macOS 15+ on-device **`TranslationSession`** (prompting and offering one-click system language-pack download when needed), with seamless fallback or switching to OpenAI-compatible LLM streaming translation.

### 7. Progressive On-Demand Permissions & Modular YAML Configuration
- **Zero-Permission Basic Snipping**: Basic region capture, annotations, pins, and OCR work out of the box **without** requiring macOS Screen Recording permission; permissions are requested strictly on demand for freeze-frame loupe, scrolling capture, or video recording. All 4 macOS permissions (Screen Recording, Accessibility, Microphone, Notifications) are monitored live in **Preferences → About**.
- **Toggleable Feature Modules**: Long Screenshot, Video Recording, and OCR can each be enabled or disabled in Preferences—hiding their toolbar icons, menu items, and shortcuts when turned off.
- **Annotated YAML Config & Live Bilingual UI**: All 124 preferences persist to `~/.gecko/config.yaml` with full inline comments and enum documentation, alongside instant **简体中文 / English** UI switching.

---

## Keyboard & Mouse Shortcuts

### Global Shortcuts (Customizable in Preferences → Control)

| Default Shortcut | Action |
| :--- | :--- |
| `F1` (or custom e.g. `⌃⌘A`) | Start Snipping |
| `⌘F1` | Snip and Auto-Copy to Clipboard |
| `⇧F1` | Custom Snip (re-select last region) |
| `F3` | Pin clipboard image/text/color to screen (or pin active snip selection) |
| `⇧F3` | Hide / Show all pinned images |
| `⌘F3` | Switch to next pin group (5 groups) |

### In-Snip & On-Pin Controls

| Shortcut / Gesture | Scope | Description |
| :--- | :--- | :--- |
| `Tab` | Editing & Detecting | Toggle `Rectangle ⇄ Ellipse`, `Arrow ⇄ Line`, `Mosaic ⇄ Blur`; toggle `Window ⇄ UI Element` detection |
| `Wheel` or `1 / 2` or `[ / ]` | Annotation Editing | Decrease / Increase active tool's independent stroke width or font size |
| `Space` | Snip & Pin | Show / Hide the annotation paint toolbar |
| `Shift` / `C` | Snipping | Toggle magnifier `RGB` / `HEX` format / Copy pixel color & exit |
| `R` / `,` / `.` | Snipping | `R` reuses last snipping region; `,` / `.` replay previous / next snip history |
| `WASD` / `↑ ↓ ← →` | Snipping | Nudge cursor `1px` (detecting) or move selection `1px` (`⇧` shrink / `⌘` expand edge) |
| `⌘T` / `F3` | Snipping | Pin current selection and annotations directly to screen |
| `L` | Snipping | Toggle Scrolling Long Screenshot bar (`A` auto-scroll, `J` / `K` trim) |
| `G` | Snipping | Toggle Live Video / GIF Recording bar (supports live drawing while recording) |
| `⌘O` | Snip & Pin | Extract text via OCR (with built-in one-click Translation) |
| `⌘S` / `⇧⌘S` | Snip & Pin | Save Image As... / Quick Save without dialog |
| `Wheel` / `⌘ + Wheel` | On Pin | Smooth zoom around cursor / Adjust pin opacity |
| `1` / `2` / `3` / `4` / `5` / `6` | On Pin | `1` Rotate 90° CW / `2` 90° CCW / `3` Flip H / `4` Flip V / `5` Grayscale / `6` Invert |
| `⇧ + Double-Click` / `Right-Drag` | On Pin | Toggle quick thumbnail / Crop sub-region thumbnail |
| `⌥ + Left-Drag` | On Pin | Drag pin out as a PNG file directly into Finder, Slack, WeChat, or Browser |
| `Esc` / `⇧Esc` | On Pin | Close pin (recoverable from tray) / Destroy permanently |

> Matching original Snipaste, annotation tools do not hijack single keys by default—custom shortcuts for every tool can be freely assigned in **Preferences → Control → In-App Shortcuts**.

---

## Configuration (`~/.gecko/config.yaml`)

Gecko stores all settings in `~/.gecko/config.yaml` (and logs in `~/.gecko/gecko.log`). Every setting edited in **Preferences (`⌘,`)** syncs back to YAML while preserving all comments. Example local **Ollama** multimodal setup:

```yaml
# Primary OCR engine: "vision" (instant offline Apple Vision) or "llm" (OpenAI-compatible multimodal LLM)
ocrPrimaryEngine: "llm"
ocrLLMBaseURL: "http://localhost:11434/v1"
ocrLLMAPIKey: ""           # Optional for localhost / LAN; bypasses system HTTP proxies automatically
ocrLLMModel: "gemma4:12b"  # Or qwen2.5vl / minicpm-v / gpt-4o-mini

# Primary Translation engine: "apple" (on-device TranslationSession) or "llm"
translationPrimaryEngine: "apple"
translationDefaultDirection: "auto" # Auto-detects source & translates into active app UI language
```

---

## License

Released under the [MITNC-1.0 (MIT + NO CLAUDE License 1.0)](LICENSE).
