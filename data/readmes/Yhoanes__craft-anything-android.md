<div align="center">

  <br/>

  <img src="docs/assets/logo.png" alt="Craft Anything for Android Logo" width="96" height="96" style="border-radius: 22px; margin-bottom: 12px;" />

  <h1 align="center">Craft Anything for Android</h1>

  <p><font color="#7d8590">Standalone <b>Craft Anything (<code>storytold/craft-anything v0.7.0</code>)</b> clean-room reverse-engineering studio, autonomous software builder &amp; native <b>100% Pure-Rust GPU (<code>egui</code> + <code>wgpu</code>) Android ARM64</b> APK — created and engineered by <a href="https://github.com/Yhoanes"><b>Yhoanes</b></a> (zero PRoot, zero Electron, zero Termux dependency, zero Gradle).</font></p>

  <p>
    <code>v0.7.0-r7</code> &nbsp;&bull;&nbsp;
    <code>Android 9.0+ (API 28+)</code> &nbsp;&bull;&nbsp;
    <code>Native GPU UI (egui + eframe + wgpu)</code> &nbsp;&bull;&nbsp;
    <code>18 UI Languages (incl. Arabic العربية)</code> &nbsp;&bull;&nbsp;
    <code>335+ Pure-Rust Dissection &amp; Build Tools</code> &nbsp;&bull;&nbsp;
    <code>Zero-Login Free Models + 1-Tap Browser OAuth</code> &nbsp;&bull;&nbsp;
    <code>On-Device Ghidra 12.1.4 ARM64</code> &nbsp;&bull;&nbsp;
    <code>Live ARM64 MCP Marketplace + OTA</code>
  </p>

  <!-- arm64-suite-badges -->
  <p align="center">
    <a href="https://yhoanes.github.io/craft-anything-android/"><img src="https://img.shields.io/badge/Website-yhoanes.github.io-5e9eff?style=flat-square&amp;labelColor=0d1117" alt="Official Website" /></a>
    <a href="https://github.com/Yhoanes/craft-anything-android/releases/latest"><img src="https://img.shields.io/github/v/release/Yhoanes/craft-anything-android?label=APK%20Release&amp;color=34d399&amp;labelColor=0d1117&amp;style=flat-square" alt="Latest APK Release" /></a>
    <a href="https://discord.gg/BuMGkGCtBv"><img src="https://img.shields.io/badge/Discord-ARM64%20%26%20AI%20Lab-5865F2?style=flat-square&amp;logo=discord&amp;logoColor=white&amp;labelColor=0d1117" alt="Discord Community" /></a>
    <a href="https://yhoanes.github.io/#support"><img src="https://img.shields.io/badge/Sponsor-USDT%20%C2%B7%20Binance-4c8dff?style=flat-square&amp;logo=tether&amp;logoColor=white&amp;labelColor=0d1117" alt="Sponsor Project" /></a>
  </p>

  <br/>

  <img src="docs/assets/05_home_workspace.jpg" alt="Craft Anything for Android — Native GPU Clean-Room &amp; Deep Studio on Android Tablet" width="58%" />

</div>

<br/>

---

## Architectural Overview

**Craft Anything for Android (`v0.7.0-r7`)** brings the full open-source **Craft Anything `v0.7.0`** reverse-engineering workbench and autonomous **Study &rarr; Build &rarr; Check &rarr; Refine** software creation engine directly to Android phones and tablets as a self-contained `85.2 MB` native ARM64 APK (`com.ca.ide`).

Unlike WebView wrappers, emulated Linux VMs, or slow `proot-distro` containers, **Craft Anything for Android** renders the authentic upstream **`crates/ui-egui`** studio interface directly on mobile GPUs via **`eframe` + `wgpu`** (`CraftNativeActivity` + `libcraft_anything_app.so`) and executes all **335+ binary analysis, archive extraction, disassembly, decompilation, and autonomous build tools** directly on ARM64 silicon via Linux kernel `execve()`.

> [!IMPORTANT]
> **10-Byte Native Prefix Parity (`com.ca.ide` == `com.termux`):** By engineering an exact 10-byte Android package identifier (`com.ca.ide` for production releases, `com.ca.dev` for isolated side-by-side dev builds), the embedded Bionic userspace (`/data/user/0/com.ca.ide/files/usr`) preserves binary path-length parity with native Bionic packages — enabling direct hardware-speed execution of `craft-anything-cli`, `ca-box`, `Ghidra 12.1.4` (`decompile` + `sleigh` + `OpenJDK 21`), `rustc`, `cargo`, `clang`, `rg`, `git`, and native ARM64 MCP servers with **zero `PRoot` syscall translation overhead**.

```mermaid
flowchart LR
    GPU["Native GPU Studio (libcraft_anything_app.so)<br/>Upstream crates/ui-egui + eframe + wgpu"]
    HOST["Android Java Host (com.ca.ide)<br/>CraftNativeActivity + IME + SAF + APK Bridge + OTA"]
    BOOT["Rust JNI Bootstrap (libca_bootstrap.so)<br/>mmap ZIP_STORED + Zstd + SHA-256 + ELF Fixup"]
    ENG["Pure-Rust Craft Engine (335+ Tools)<br/>Clean-Room / Deep Seal + Evidence Ledger"]
    AI["Built-In Rust Agent Loop (crates/ai)<br/>FreeGatewayModel + 1-Tap OAuth + BYOK"]
    DEEP["On-Device Engines &amp; Bionic Userspace<br/>Ghidra 12.1.4 ARM64 + Godot 4 + Rust/Clang + ca-box"]
    MCP["Live ARM64 Plugin Marketplace<br/>Yhoanes/antigravity-android-plugins (SHA-256)"]

    BOOT -->|"~2s Cold Extract / <1ms Warm"| DEEP
    GPU <-->|"Lock-Free JNI Bridge (Insets, IME, SAF)"| HOST
    GPU <-->|"In-Process Rust Arc<Engine>"| ENG
    GPU <-->|"Streaming SSE + Tool Consent"| AI
    AI <-->|"EngineHost (335+ Tools)"| ENG
    ENG -->|"Direct Kernel execve()"| DEEP
    ENG <-->|"stdio / HTTP MCP + Skills"| MCP
```

---

## Core Engineering Pillars

| Subsystem | Technical Implementation |
| :--- | :--- |
| **Authentic Upstream GPU UI (`egui` + `wgpu`)** | Runs the exact upstream `CraftApp` (`crates/ui-egui`) in-process on Android ARM64 via `CraftNativeActivity` — adapted for portrait and landscape touch screens with dynamic `WindowInsets` soft-keyboard resizing, WCAG AA contrast tokens, HarfBuzz (`harfrust`) cursive script shaping + UAX #9 BiDi (`unicode-bidi`), bundled **Noto Sans Arabic** + direct `/system/fonts` multi-script fallback, **18 UI languages** (`ar`, `en`, `es`, `pt-br`, `fr`, `de`, `it`, `ja`, `ko`, `zh-hans`, `zh-hant`, `ru`, `cs`, `vi`, `tr`, `th`, `et`, `ka`), and **268 automated UI &amp; zero-overlap tablet geometry tests**. |
| **Zero-Login Free Models + Automatic Failover** | Works **immediately on first launch** with zero account, zero API key, and zero terminal CLI setup. Pre-configured **`Free Models`** defaults to `kilo-auto/free` (*Auto Free &middot; Smart Router*) backed by `FreeGatewayModel` — a pure-Rust failover layer across 8 live-verified 0-cost tool-calling models (up to `1M` context) that transparently switches models on `422` daily caps or `429` rate limits without interrupting Chat or Project Builds. |
| **1-Tap Browser OAuth &amp; Direct API Keys (BYOK)** | Built-in pure-Rust **Device-Code &amp; RFC 7636 S256 PKCE OAuth** flows in `cloud_oauth.rs` connect **OpenCode** (Zen Free &amp; Go), **OpenRouter**, and **GitHub Copilot** (`GPT-4.1`, `Claude Sonnet 4`, `Gemini 2.5 Pro`) in one tap via the system browser, alongside a 1-tap **Google AI Studio (`Gemini`)** clipboard connector and full BYOK support for **Anthropic**, **OpenAI**, **Gemini**, **OpenRouter**, and local/LAN OpenAI-compatible servers (`Ollama`, `LM Studio`, `llama.cpp`, `vLLM`). |
| **335+ Clean-Room &amp; Deep Dissection Tools** | Hardware-style **Clean room / Deep** seal in the top ribbon backed by an immutable **Evidence Ledger (`ev_...`)**. Inspects ELF, PE, Mach-O, Android APK/DEX/resources (including 1-tap selection of installed device apps), `.NET` / NativeAOT, WASM, JVM `.class`/`.jar`, JS/Electron/asar bundles, Unity (IL2CPP / AssetBundles), Unreal (`.pak` / IoStore), Godot `.pck`, GameCube/Wii `.dol`, UF2/ESP32 firmware, archives, PCAP, and HAR files. |
| **On-Device ARM64 Ghidra 12.1.4 + Game/Code Engines** | Ships pre-compiled Android ARM64 `decompile` and `sleigh` ELF64 binaries plus a 1-tap **`Settings → Engines`** installer that downloads and wires **OpenJDK 21 ARM64 + Ghidra 12.1.4** with automatic device-RAM heap sizing, **Godot 4 Android Editor** (SHA-512 verified), and native **ARM64 Rust (`cargo`/`rustc`) &amp; Clang** via `ca-box`. |
| **Live ARM64 Plugin Catalog &amp; Signed OTA Updater** | **`Settings → Plugins`** syncs live with [`Yhoanes/antigravity-android-plugins`](https://github.com/Yhoanes/antigravity-android-plugins) for 1-tap SHA-256-verified installation of native ARM64 MCP servers and `SKILL.md` packs. **`Settings → About`** checks GitHub Releases for RSA-4096-signed updates and installs in-place via **Shizuku (`rish`)** or Android's package installer without losing projects. |

---

## Visual Walkthrough

### 1. Guided First-Run, Zero-Login Free Models &amp; 1-Tap Browser Sign-In
Open Craft Anything and start chatting or building immediately — choose between **Beginner** (*Simple*) and **Full Workbench** (*Advanced*) layouts, use pre-selected **Free Models (`Auto Free · Smart Router`)** with zero login, or sign in to **OpenCode**, **OpenRouter**, or **GitHub Copilot** in one tap in your browser:

<p align="center">
  <img src="docs/assets/01_onboarding_welcome.jpg" alt="Craft Anything for Android — First-Run Welcome Screen" width="48%" />
  &nbsp;
  <img src="docs/assets/02_ai_free_models_oauth.jpg" alt="Craft Anything for Android — Zero-Login Free Models &amp; 1-Tap Browser OAuth" width="48%" />
</p>

<p align="center">
  <img src="docs/assets/03_build_limits.jpg" alt="Craft Anything for Android — Build Time &amp; Spend Guardrails" width="48%" />
  &nbsp;
  <img src="docs/assets/04_clean_room_intent.jpg" alt="Craft Anything for Android — Local Clean-Room Purpose Selection" width="48%" />
</p>

---

### 2. Clean-Room &amp; Deep Creation Studio, Tablet Navigation &amp; Dissection Workbench
Recreate websites, apps, or games in **Clean room** mode (studying only observable behavior and generating original code &amp; art) or switch to **Deep** mode to inspect functions, disassembly, decompiled C, strings, call graphs, imports/exports, and hex bytes alongside the built-in streaming Rust AI agent:

<p align="center">
  <img src="docs/assets/06_sidebar_projects.jpg" alt="Craft Anything for Android — Collapsible Tablet Project Sidebar &amp; Creation Studio" width="48%" />
  &nbsp;
  <img src="docs/assets/07_workbench_agent.jpg" alt="Craft Anything for Android — Functions, Code &amp; Inspector Workbench with Streaming AI Agent" width="48%" />
</p>

---

### 3. Native Settings, On-Device ARM64 Ghidra 12.1.4 &amp; Live ARM64 Plugin Marketplace
Configure themes (`System`, `Studio`, `Studio Light`), **18 UI languages** (including full **Arabic `العربية`** with cursive shaping &amp; BiDi), UI DPI scale, and Android workspace folders in **Settings &rarr; General**; provision **Ghidra 12.1.4 + OpenJDK 21 ARM64**, **Godot 4 Android Editor**, and **Rust &amp; Clang ARM64** in **Settings &rarr; Engines**; and install SHA-256-verified native ARM64 MCP servers in **Settings &rarr; Plugins**:

<p align="center">
  <img src="docs/assets/08_settings_general.jpg" alt="Craft Anything for Android — Settings General (Themes, 18 Languages, UI Scale)" width="32%" />
  <img src="docs/assets/09_settings_engines_ghidra.jpg" alt="Craft Anything for Android — Settings Engines (1-Tap Native ARM64 Ghidra 12.1.4)" width="32%" />
  <img src="docs/assets/10_settings_plugins_arm64.jpg" alt="Craft Anything for Android — Settings Plugins (Live Android ARM64 MCP Catalog)" width="32%" />
</p>

| Native ARM64 Plugin | Version | Capabilities on Android |
| :--- | :---: | :--- |
| **AGY Video Studio 3D (Rust)** | `v3.0.2` | 18 native Rust MCP tools + **Blender 5.0.0 Headless** (`Cycles` + `OpenImageDenoise`), `blender-3d-director` skill, 48 kHz Rust music/SFX DSP, `h264_mediacodec` 60 FPS GPU encode, CapCut &amp; Shizuku. |
| **PeakCut Pro: Live &amp; AI Clipper** | `v1.0.0` | 12 native Rust MCP tools for hot live-stream clipping (YouTube, Twitch &amp; Kick) &amp; `9:16` Shorts with `auto_face` speaker tracking, Split-Screen, karaoke captions &amp; offline `sherpa-onnx`. |
| **Remotion Studio Android** | `v1.0.1` | 10 native Rust MCP tools + ported **Remotion `4.0.544`** engine (`musl` Rust compositor + Headless Chromium + `h264_mediacodec` GPU) for programmatic 60 FPS React/TypeScript video rendering. |
| **CLI-Anything Studio &amp; Hub** | `v1.0.0` | 10 native Rust MCP tools + `cli-hub v0.4.1` to browse/install **103+ agent-native CLIs** in `<3s`, run Capability Matrices, and scaffold/validate PEP 420 harnesses. |
| **ARTEX Security Suite (3 Plugins)** | `v1.0.0` | **`artex-audit`** (Dual-Graph SQLite WAL + `127.0.0.1:8787` console), **`artex-recon`** (JS bundle/SPA RBAC/Shadow API recon), and **`artex-defense`** (Sigma, Suricata, MITRE ATT&amp;CK v16 &amp; host triage). |
| **Game Studio 2D/3D** | `v2.0.0` | 16 native Rust MCP tools + ARM64 `GDExtension` (`C++`/`Rust`) compiler + 100% local offline signed `.apk` builder and Vulkan profiler for **Godot 4**. |
| **Unity Studio Android** | `v1.0.0` | 13 native Rust MCP tools + ported **Unity CLI `v1.0.0`** for Unity 6.3 LTS URP 2D/3D scaffolding, deterministic `.meta`/YAML auditing, GameCI builds, and live `rish` debugging. |
| **AGY ADB Bridge** | `v1.0.1` | Standalone native Rust wireless ADB 6-digit pairing (`127.0.0.1:5555` offline TCP mode — **no external Shizuku app required**), mDNS discovery, and 2s Shizuku fallback. |
| **GitHub MCP** | `v2.1.1` | 91 native ARM64 GitHub tools (repositories, PRs, code reviews, Issues, Actions CI/CD logs, security alerts) + native Bionic OAuth setup. |
| **Chrome DevTools MCP** | `v2.0.0` | Headless native ARM64 Chromium automation via Chrome DevTools Protocol (DOM snapshots, network inspection, screenshots, a11y/cookie/memory debugging &amp; Core Web Vitals). |
| **AGY Office Studio (Rust ARM64)** | `v1.0.0` | 12 native Bionic Rust MCP tools (zero Python, zero LibreOffice) for Word (`.docx`), Excel (`.xlsx` with live formulas), PowerPoint (`.pptx`), and PDF 1.4 (APA 7, IEEE, Vancouver, Corporate). |
| **AGY Device Hub (Rescue Bridge)** | `v1.0.0` | 14 native Rust MCP tools + `agy-hub` CLI for cross-device diagnostics across PCs (LAN/Tailscale/USB), sibling Android devices (USB-C OTG / Wireless ADB), and UART consoles. |

---

## System Requirements

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **OS Version** | Android 9.0 Pie (`API 28`) | Android 12 – 16+ |
| **CPU Architecture** | `arm64-v8a` (`aarch64`) | Snapdragon 870 / 8 Gen 1+ / Tensor G2+ / Dimensity 9000+ |
| **GPU** | OpenGL ES 3.1 / Vulkan 1.1 (`wgpu`) | Adreno 650+ / Mali-G710+ / Xclipse |
| **Memory (RAM)** | `4 GB` | `8 GB – 16 GB` (recommended for on-device Ghidra 12.1.4 Deep analysis) |
| **Free Storage** | `500 MB` (`85.2 MB` APK + extracted Bionic runtime) | `4 GB+` (when installing OpenJDK 21 + Ghidra 12.1.4, Rust/Clang, and Godot 4) |
| **Root Access** | **Not Required** | Optional **Shizuku** or **AGY ADB Bridge** for silent in-place OTA updates |

---

## Package &amp; Edition Matrix

| Edition | Package ID (10-Byte Exact) | Signing Certificate | Output APK |
| :--- | :--- | :--- | :--- |
| **Production Release** | `com.ca.ide` | Dedicated RSA-4096 Release Keystore (`v1 + v2 + v3`) | `dist/CraftAnything-v0.7.0-r7.apk` |
| **Side-by-Side Dev** | `com.ca.dev` | Local Debug Keystore (`v1 + v2 + v3`) | `dist/CraftAnything-Dev-v0.7.0-r7.apk` |

---

## Installation &amp; Building From Source

### Option A — Install Official Signed Release APK (OTA-Enabled)
1. Download `CraftAnything-v0.7.0-r7.apk` from [**GitHub Releases**](https://github.com/Yhoanes/craft-anything-android/releases/latest).
2. Install on your Android phone or tablet (future releases update seamlessly in-place via **Settings &rarr; About &rarr; Check for Updates…**):
   ```bash
   # Via ADB from PC:
   adb install -r CraftAnything-v0.7.0-r7.apk

   # Or on-device via Shizuku / AGY ADB Bridge:
   rish -c "pm install -r /sdcard/Download/CraftAnything-v0.7.0-r7.apk"
   ```

### Option B — Deterministic Zero-Gradle Build Pipeline
**Craft Anything for Android** compiles end-to-end **without Gradle or Android Studio** using Rust (`aarch64-linux-android`), Android NDK, Python 3.14 (`compression.zstd`), `aapt`, `javac`, `d8` (`r8.jar`), `zipalign`, and `apksigner`:

```bash
# 1. Cross-compile native GPU app (libcraft_anything_app.so) and CLI (craft-anything-cli)
cargo build --target aarch64-linux-android --release \
  -p craft-anything-android-ui -p craft-anything-cli

# 2. Copy & strip ARM64 ELF binaries into core/prebuilt/arm64-v8a/
llvm-strip --strip-unneeded core/prebuilt/arm64-v8a/libcraft_anything_app.so
llvm-strip --strip-unneeded core/prebuilt/arm64-v8a/craft-anything-cli

# 3. Package & sign Production APK -> dist/CraftAnything-v0.7.0-r7.apk (com.ca.ide)
python build.py

# Optional: force-rebuild libca_bootstrap.so & ca-box first
python build.py --rebuild
```

---

## Frequently Asked Questions

**Do I need an API key or terminal CLI agent (`claude`, `gemini`, `codex`, `opencode`) to start?**  
No. **Craft Anything for Android** needs zero external CLI binaries or `npm install` steps. It runs Craft Anything's native pure-Rust autonomous agent loop out of the box with pre-configured **Free Models** (`Auto Free · Smart Router` + automatic multi-model failover), and also supports 1-tap browser OAuth (**OpenCode**, **OpenRouter**, **GitHub Copilot**), 1-tap **Google AI Studio (`Gemini`)** clipboard setup, and direct API keys.

**Does Craft Anything for Android require Root, Termux, or PRoot?**  
No. Everything runs **100% natively in Android userspace** inside `com.ca.ide` with hardware GPU rendering (`wgpu`) and direct Linux kernel `execve()` execution.

**How do Unity and Unreal Engine work on Android?**  
Unity Editor and Unreal Editor are desktop-only authoring suites, so on Android **Craft Anything** dissects and extracts **Unity** (`IL2CPP` / `AssetBundles`) and **Unreal Engine** (`.pak` / `IoStore`) games locally in **Deep** mode, rebuilds games natively on-device using **Godot 4 Android Editor**, **Rust**, or **Web (Three.js / HTML5)**, and can also drive a desktop PC builder remotely over **SSH**.

**How does on-device Ghidra 12.1.4 work?**  
Open **Settings &rarr; Engines &rarr; Get Ghidra**. Craft Anything verifies and installs **OpenJDK 21 ARM64** and **Ghidra 12.1.4**, pairs them with its pre-compiled Android ARM64 `decompile` and `sleigh` native ELF64 binaries, tunes JVM memory automatically for your device's RAM, and unlocks full C decompilation in **Deep** mode.

---

## Repository Structure

```text
craft-anything-android/
├── app/src/main/           # Hardened Java 17 Android Host (com.ca.ide), CraftNativeActivity, IME, SAF, APK Bridge & OTA
├── build.py                # Deterministic 12-phase zero-Gradle APK build & ELF64/Zstd/v1-v3 signature verifier
├── build/tools/            # BuildConfig.java & Android resource generator from config/app.env
├── config/app.env          # Canonical 10-byte package identity (com.ca.ide / com.ca.dev) & release metadata
├── core/                   # Stripped ARM64 libcraft_anything_app.so, craft-anything-cli & native Ghidra 12.1.4 binaries
├── dist/                   # Output directory for aligned & RSA-4096 v1/v2/v3-signed APKs (gitignored)
├── docs/assets/            # Official app icon & tablet UI walkthrough screenshots
├── env/                    # Bionic Linux bootstrap.tar.zst & pure-Rust ca-box multicall userspace toolkit
├── patches/                # Upstream Craft Anything v0.7.0 Android ARM64 GPU/OAuth/FreeGateway patch & runner crate
└── tools/                  # Standalone android.jar, r8.jar, and Rust JNI bootstrap engine (libca_bootstrap.so)
```

---

## License, Copyright &amp; Attribution Terms

**Copyright &copy; 2026 [Yhoanes](https://github.com/Yhoanes)** — Created and engineered by **Yhoanes**. All rights reserved over the standalone Android ARM64 host architecture (`CraftNativeActivity` JNI/IME/SAF/APK bridge), native Rust `libca_bootstrap.so` Zstandard bootstrap engine, `ca-box` Bionic multicall runtime, built-in zero-login `FreeGatewayModel` &amp; 1-tap Browser OAuth integration, on-device ARM64 Ghidra 12.1.4 &amp; Godot 4 provisioning, live GitHub ARM64 Plugin Marketplace integration, signed OTA updater, zero-Gradle build pipeline, documentation, visual assets, and compiled APK distributions.

Built upon upstream open-source **Craft Anything** ([`storytold/craft-anything`](https://github.com/storytold/craft-anything), dual-licensed under `MIT OR Apache-2.0`). Pursuant to **Section 4 of the Apache License, Version 2.0**, **Craft Anything for Android** is distributed under the **Non-Commercial &amp; Mandatory Attribution License (`BY-NC`)** (see [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE)):

* **Mandatory Attribution (`BY`):** Any copy, fork, redistribution, modified version, derivative work, or binary/APK distribution **must** retain the [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE) files intact, prominently credit **Yhoanes** as the creator and author of **Craft Anything for Android**, retain upstream attribution to `storytold/craft-anything`, and include a visible link to [https://github.com/Yhoanes/craft-anything-android](https://github.com/Yhoanes/craft-anything-android).
* **Strict Non-Commercial Use Only (`NC`):** Selling, monetizing, charging any fee/subscription/paywall, commercial hardware/software bundling, or commercial distribution of **Craft Anything for Android**, modified versions, or its compiled APK binaries is **strictly prohibited** without prior written authorization from **Yhoanes**.

<div align="center">
  <p><font color="#7d8590">Copyright &copy; 2026 <a href="https://github.com/Yhoanes">Yhoanes</a> &nbsp;&bull;&nbsp; <a href="LICENSE">Non-Commercial &amp; Mandatory Attribution License (BY-NC)</a></font></p>
</div>
