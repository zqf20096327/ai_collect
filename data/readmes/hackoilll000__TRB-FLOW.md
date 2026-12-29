<div align="center">
  <img src="fastlane/metadata/android/en-US/images/icon.png" alt="TRB Flow Official App Icon — 100% Free Offline Autonomous Android AI Agent" width="112" height="112" />
  <h1>TRB Flow (JARVIS Phone OS) — v2.0.0</h1>
  <p>
    <strong>100% Free, Zero-Cloud Autonomous AI Agent &amp; Offline GGUF Runner for Android, Windows, Linux &amp; iOS</strong><br/>
    Built by <a href="https://ayushmondal.cyou">Ayush Mondal</a> (<a href="https://github.com/hackoilll000">@hackoilll000</a> • <a href="https://www.youtube.com/@trbfireops?sub_confirmation=1">@trbfireops</a> — <strong>TRB FireOps</strong>)
  </p>
  <p>
    <a href="releases/README.md">
      <img src="https://img.shields.io/badge/Release-v2.0.0-5CE1E6?style=for-the-badge&logo=github&logoColor=181B20" alt="Release v2.0.0" />
    </a>
    <a href="LICENSE">
      <img src="https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge" alt="MIT License" />
    </a>
    <a href="ORION_STORE.md">
      <img src="https://img.shields.io/badge/Orion%20Store%20%2F%20Obtainium-Ready-3DDC84?style=for-the-badge&logo=android&logoColor=181B20" alt="Orion Store Ready" />
    </a>
    <a href="PRIVACY.md">
      <img src="https://img.shields.io/badge/Telemetry-Zero%20%2F%20Offline-E05252?style=for-the-badge" alt="Zero Telemetry" />
    </a>
  </p>
</div>

---

## Visual Showcase (`v2.0.0` Dark Tech Studio UI)

<p align="center">
  <img src="fastlane/metadata/android/en-US/images/featureGraphic.png" alt="TRB Flow v2.0.0 Feature Banner" width="100%" />
</p>

| 1. Command Hub | 2. Offline Model Manager | 3. Local GGUF Chat (Pro ADK) |
| :---: | :---: | :---: |
| <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/1.png" alt="Home and Command Hub" width="230" /> | <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/2.png" alt="Offline Model Manager" width="230" /> | <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/3.png" alt="Live Local GGUF Chat" width="230" /> |

| 4. 3D Agent Cursor Overlay | 5. Device Diagnostics & ABI | 6. Settings, A2A & Privacy |
| :---: | :---: | :---: |
| <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/4.png" alt="Agent Cursor Overlay" width="230" /> | <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/5.png" alt="Device Diagnostics and ABI Status" width="230" /> | <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/6.png" alt="Settings, A2A Server and Privacy" width="230" /> |

---

## Download for Your Device (`v2.0.0`)

Verify every binary against [`releases/SHA256SUMS.txt`](releases/SHA256SUMS.txt). See [`releases/README.md`](releases/README.md) for checksum instructions.

| Platform / Device | Download File | What's Included |
| :--- | :--- | :--- |
| **Android `arm64-v8a`** *(Recommended)* | [`releases/android/arm64-v8a/TRB-Flow-v2.0.0-android-arm64-v8a.apk`](releases/android/arm64-v8a/TRB-Flow-v2.0.0-android-arm64-v8a.apk) | Modern 64-bit phones & tablets (**Lenovo Tab P12 Dimensity 7050**, **Vivo T4x Dimensity 7300**, Snapdragon, Tensor). Full `librnllama_v8`, `v8_2`, `dotprod`, `i8mm`, `libvosk.so`, CPU-safe `n_gpu_layers=0`. |
| **Android `armeabi-v7a`** *(32-bit)* | [`releases/android/armeabi-v7a/TRB-Flow-v2.0.0-android-armeabi-v7a.apk`](releases/android/armeabi-v7a/TRB-Flow-v2.0.0-android-armeabi-v7a.apk) | Legacy 32-bit devices. Restored `armeabi-v7a/librnllama.so` + `libvosk.so` with strict 450 MB / `ctx 512..1024` / `batch 64` memory protection. |
| **Android `x86_64`** | [`releases/android/x86_64/TRB-Flow-v2.0.0-android-x86_64.apk`](releases/android/x86_64/TRB-Flow-v2.0.0-android-x86_64.apk) | Chromebooks, Android Studio emulators, and Android-x86 PCs (`librnllama_x86_64.so` + `libvosk.so`). |
| **Android `universal`** | [`releases/android/universal/TRB-Flow-v2.0.0-android-universal.apk`](releases/android/universal/TRB-Flow-v2.0.0-android-universal.apk) | Single APK bundling all 3 Android ABIs (`arm64-v8a`, `armeabi-v7a`, `x86_64`). |
| **Windows (`x64`)** | [`releases/windows/TRB-Flow-v2.0.0-windows-x64.zip`](releases/windows/TRB-Flow-v2.0.0-windows-x64.zip) | Cross-platform TRB Flow Desktop console (`TRB-Flow.bat` + JAR), GGUF inspector, local bridge & A2A phone controller. |
| **Linux (`x64`)** | [`releases/linux/TRB-Flow-v2.0.0-linux-x64.tar.gz`](releases/linux/TRB-Flow-v2.0.0-linux-x64.tar.gz) | Linux desktop archive (`trb-flow.sh` + `.desktop` + JAR) with local bridge & A2A support. |
| **iOS / iPadOS (`arm64`)** | [`releases/ios/TRB-Flow-v2.0.0-ios-project.zip`](releases/ios/TRB-Flow-v2.0.0-ios-project.zip) | Complete SwiftUI Xcode project (`ios/TRBFlow.xcodeproj`) built automatically on `macos-latest` CI. |

---

## What Changed in `v2.0.0` (Root-Cause Crash Fixes)
- **Fixed `armeabi-v7a` 32-bit startup/inference crash:** Removed broken `packaging.jniLibs.excludes` filters that previously stripped `armeabi-v7a/librnllama.so` and `libvosk.so`. Added automatic pre-load RAM verification (`availMem`) and a strict 450 MB / batch-64 / `ctx 512..1024` 32-bit profile.
- **Fixed MediaTek `arm64-v8a` crashes (Lenovo Tab P12 Dimensity 7050 & Vivo T4x Dimensity 7300):** Restored `librnllama_v8.so`, `librnllama_v8_2.so`, `librnllama_v8_2_i8mm.so`, and `librnllama_v8_2_dotprod_i8mm.so`; enforced `n_gpu_layers = 0` CPU-safe defaults (preventing Mali GPU Vulkan/OpenCL crashes); capped big.LITTLE MediaTek thread counts (`2..4`); and added responsive two-column tablet layouts.
- **Zero Force-Close Native Guard:** `LocalGgufRuntime` catches `Throwable` (`UnsatisfiedLinkError`, `OutOfMemoryError`, `NoClassDefFoundError`) cleanly and falls back to the built-in offline command router.

---

## Architecture & Quickstart

### 1. Build & Verify From Source
```bash
# Run full JVM + Robolectric + ARTEMIS + ABI Safety unit tests
./gradlew testDebugUnitTest --no-daemon

# Build all 4 Release Split APKs (arm64-v8a, armeabi-v7a, x86_64, universal)
./gradlew assembleRelease --no-daemon
```

### 2. Zero-Cost Local AI Brain (No API Key Required)
- **Backend A — Embedded `llama.cpp`:** Import any `.gguf` via **Models → Import .gguf** or download via the **8x Parallel Range Turbo Downloader**.
- **Backend B — Local OpenAI-Compatible Bridge (`http://127.0.0.1:11434/v1`):** Connect Termux `llama-server` or Ollama (`api_key = "local-free"`).

### 3. Local A2A Protocol Server (`127.0.0.1:8765`)
Enable **Local A2A HTTP Server** in **Settings (⚙)**, then test from Termux or your PC:
```bash
curl -s http://127.0.0.1:8765/.well-known/agent.json

curl -s -X POST http://127.0.0.1:8765/a2a \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer local-token' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tasks/send","params":{"mode":"pro","goal":"Run AutoQA crash check on current UI tree"}}'
```

---

## Live Demo & Legacy Assets

<p align="center">
  <a href="https://youtu.be/SPm7DzKi-fY">
    <img src="docs/assets/trb_flow_social_preview.jpg" alt="Watch TRB Flow Live Demo on YouTube — AI Controls Android Hands-Free in Airplane Mode" width="100%" />
  </a>
  <br/>
  <strong>Watch the Live Demo: AI Controls Android Hands-Free — <a href="https://youtu.be/SPm7DzKi-fY">youtu.be/SPm7DzKi-fY</a></strong>
</p>

<details>
<summary>Original v1.0 UI Reference Gallery (<code>docs/assets/screenshots/</code>)</summary>

| Console | 3D Cursor Stage | Offline AI & Voice Hub | Access Setup |
| :---: | :---: | :---: | :---: |
| <img src="docs/assets/screenshots/01_assistant_console.jpg" alt="Assistant Console" width="190" /> | <img src="docs/assets/screenshots/02_3d_cursor_live.jpg" alt="3D Cursor Stage" width="190" /> | <img src="docs/assets/screenshots/03_offline_ai_voice_hub.jpg" alt="Offline AI Hub" width="190" /> | <img src="docs/assets/screenshots/04_permissions_setup.jpg" alt="Permissions Setup" width="190" /> |

</details>

---

## Privacy, Orion Store & Creator
- **Privacy Guarantee:** Zero analytics, zero ads, zero telemetry — read [`PRIVACY.md`](PRIVACY.md).
- **Store Compliance:** Orion Store, Obtainium, and IzzyOnDroid setup documented in [`ORION_STORE.md`](ORION_STORE.md) and [`COMPATIBILITY_MATRIX.md`](COMPATIBILITY_MATRIX.md).
- **Creator:** **Ayush Mondal** ([`@hackoilll000`](https://github.com/hackoilll000) • [**ayushmondal.cyou**](https://ayushmondal.cyou) • [**YouTube @trbfireops**](https://www.youtube.com/@trbfireops?sub_confirmation=1)).
