<div align="center">
  <img src="assets/thodar-icon.png" alt="Thodar App Icon" width="120" />

  <h1>Thodar — Your News, Reimagined.</h1>

  <p>
    <strong>A next-generation Liquid Glass RSS reader for Android with on-device curation, hybrid AI summaries, neural narration, and native Indian &amp; English localization.</strong>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Android-10%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android 10+" />
    <img src="https://img.shields.io/badge/Release-v1.2.4-FF6F61?style=for-the-badge" alt="Release v1.2.4" />
    <img src="https://img.shields.io/badge/Ads-Zero-111111?style=for-the-badge" alt="Zero Ads" />
    <img src="https://img.shields.io/badge/Curation-Private%20%26%20On--Device-2563EB?style=for-the-badge" alt="Private & On-Device" />
    <img src="https://img.shields.io/badge/Languages-6-7C3AED?style=for-the-badge" alt="6 Languages" />
  </p>

  <p>
    <a href="https://github.com/Nikhil0311-cod/Thodar-releases/releases/download/v1.2.4/app-arm64-v8a-release.apk">
      <img src="https://img.shields.io/badge/Download%20APK%20(arm64--v8a%20%E2%80%A2%2013.95%20MB)-FF6F61?style=for-the-badge&logo=android&logoColor=white" alt="Download arm64-v8a APK" />
    </a>
    &nbsp;
    <a href="https://github.com/Nikhil0311-cod/Thodar-releases/releases/latest">
      <img src="https://img.shields.io/badge/All%20Downloads%20%26%20Notes-18181B?style=for-the-badge&logo=github&logoColor=white" alt="All Downloads" />
    </a>
  </p>

  <br />

  <table>
    <tr>
      <td align="center" width="25%">
        <img src="assets/screenshot-for-you.jpg" alt="Thodar For You feed with floating Liquid Glass dock" width="200" /><br />
        <sub><b>For You Feed</b><br />Adaptive Liquid Glass dock</sub>
      </td>
      <td align="center" width="25%">
        <img src="assets/screenshot-glass-drawer.jpg" alt="Thodar real-time Liquid Glass feed drawer" width="200" /><br />
        <sub><b>Liquid Glass Drawer</b><br />Real-time shader refraction</sub>
      </td>
      <td align="center" width="25%">
        <img src="assets/screenshot-ai-summary.jpg" alt="Thodar AI structured executive summary brief" width="200" /><br />
        <sub><b>AI Summary Briefs</b><br />Local ONNX &amp; Gemini</sub>
      </td>
      <td align="center" width="25%">
        <img src="assets/screenshot-reader-menu.jpg" alt="Thodar reader glass menu with Summarize, Translate to Tamil, and Read Aloud" width="200" /><br />
        <sub><b>Reader &amp; Narration</b><br />Summarize, Tamil &amp; TTS</sub>
      </td>
    </tr>
  </table>
</div>

---

## Why Thodar?

Modern news apps drown you in popups, clickbait, and cloud tracking. **Thodar** flips the script—combining a fluid, tactile **Liquid Glass** interface with private on-device intelligence and optional cloud superpowers, so you read what matters in seconds instead of scrolling for hours.

- **No accounts. No trackers. No ads.**
- **Under 14 MB** on modern phones (`arm64-v8a`), with optional downloadable AI models only when you want them.
- **Built for clarity & speed**—full-text reading, instant structured briefs, and one-tap listening.

---

## Key Features

### Real-Time Liquid Glass UI & Adaptive Dock
Crafted with custom shader refraction, crisp bevel thickness, chromatic edge splitting, subtle ambient bleed, bouncy spring motion, and tactile haptics across light and AMOLED dark modes. Pin up to **5 favorite feeds** (or **For You**) in a sleek floating dock that adapts spacing automatically.

### Private, On-Device "For You" Curation
Inspired by modern discovery feeds—processed **100% on your device**. Thodar learns from the topics you pick during setup, your reading dwell time, and completed articles (including full Indic script support) while preserving feed diversity so no single source dominates.

### Hybrid AI Summaries (Local & Cloud)
Read the signal, skip the fluff. Get clean, ChatGPT-style **structured executive briefs** with live streaming text:
- **On-Device (Offline & Private):** Downloadable **LaMini-Flan-T5** ONNX models (16 KB-aligned `onnxruntime-android`) run locally with GPU acceleration and automatic CPU fallback—never bloating your initial install.
- **Cloud (Bring Your Own Key):** Optional **Google Gemini 3.5 Flash-Lite** integration with instant SSE typing and customizable **Short**, **Long**, and **Extra** summary depths.

### Neural TTS & Contextual Cloud Translation
Listen to articles on the go with expressive **Google Gemini neural voices** (plus automatic on-device TTS fallback and multi-chunk playback) and translate full articles into natural, idiomatic prose with Gemini 3.5 Flash-Lite.

### 6 Native Languages & 270+ Curated Sources
Punchy, idiomatic localization across **English**, **Tamil (தமிழ்)**, **Hindi (हिन्दी)**, **Telugu (తెలుగు)**, **Kannada (ಕನ್ನಡ)**, and **Malayalam (മലയാളം)**—including the localized launcher name on your home screen. Start fast with **270+ categorized curated feeds**, search/explore discovery, or paste any custom RSS/Atom/JSON Feed URL.

### Privacy & Security by Design
- **Hardware-backed secret storage:** Your optional Gemini API key is encrypted at rest with **Android Keystore AES-256-GCM** and excluded from cloud backups and device transfers.
- **Strict network hardening:** HTTPS-only enforcement on AI/API/model hosts, DNS/redirect SSRF protection, and bounded response reads.
- **Zero telemetry:** No analytics SDKs, no ad networks, no secret logging.

---

## Download Thodar v1.2.4

Pick the APK that matches your device. Not sure? Most Android phones released after 2018 use **`arm64-v8a`**.

| Build | Architecture | Size | Best For |
|---|---|---:|---|
| **[Download arm64-v8a](https://github.com/Nikhil0311-cod/Thodar-releases/releases/download/v1.2.4/app-arm64-v8a-release.apk)** | `arm64-v8a` | **13.95 MB** | **Recommended** — Modern Android phones & tablets |
| [Download Universal](https://github.com/Nikhil0311-cod/Thodar-releases/releases/download/v1.2.4/app-universal-release.apk) | Universal | **35.88 MB** | Works on any Android architecture |
| [Download armeabi-v7a](https://github.com/Nikhil0311-cod/Thodar-releases/releases/download/v1.2.4/app-armeabi-v7a-release.apk) | `armeabi-v7a` | 13.33 MB | Older 32-bit ARM devices |
| [Download x86_64](https://github.com/Nikhil0311-cod/Thodar-releases/releases/download/v1.2.4/app-x86_64-release.apk) | `x86_64` | 15.19 MB | 64-bit emulators & x86 tablets |
| [Download x86](https://github.com/Nikhil0311-cod/Thodar-releases/releases/download/v1.2.4/app-x86-release.apk) | `x86` | 15.2 MB | 32-bit emulators |

> **Verification:** Every APK in this release is signed with the official Thodar release certificate (`CN=Thodar, O=Thodar, C=IN`, SHA-256 `f631cf4025d21c8c5633810cb2b8447fde6830b9327e6fafec14e5f582488ad3`) and optimized with R8 full-mode shrinking.

### Quick 3-Step Install
1. **Download** [`app-arm64-v8a-release.apk`](https://github.com/Nikhil0311-cod/Thodar-releases/releases/download/v1.2.4/app-arm64-v8a-release.apk) on your Android 10+ device.
2. **Open** the downloaded file and allow *"Install unknown apps"* for your browser or file manager if prompted.
3. **Launch Thodar**, pick your language and favorite topics, and start reading.

---

## Feedback & Bug Reports

Found a bug, have a feature request, or want a feed added to the catalog?
[**Open an issue here →**](https://github.com/Nikhil0311-cod/Thodar-releases/issues)

> **48-Hour Guarantee:** Any reported issues, bugs, or feature requests are reviewed and resolved within **48 hours**.

---

<p align="center">
  <strong>Enjoying Thodar?</strong><br />
  Give this repo a <strong>Star</strong> (top right) to support development and get release updates.
</p>

## Proprietary Notice

This repository distributes **compiled, signed Android release APKs only** for **Thodar**. The source code is **proprietary and private** and is not published or licensed here.

© 2026 Thodar. All rights reserved.
