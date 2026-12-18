# Tai'e AIOS (`taie-aios`)

[中文说明 (README_ZH.md)](README_ZH.md) | [Documentation Index](docs/index.md) | [Security Policy](SECURITY.md)

**Tai'e AIOS** (named after the ancient Chinese sword *Tai'e* / 太阿) is a custom **AOSP 15** AI-native mobile operating system built for **Google Pixel 8 Pro (`husky`)**.

Instead of relying on fragile Accessibility overlays or Shizuku workarounds that hijack your foreground screen, Tai'e AIOS integrates AI agents directly into the Android OS layer: a dedicated **virtual workspace display** for concurrent background app automation, an **on-device Debian Bookworm ARM64 Linux runtime** with multiple native coding and phone-control agents, **system-level direct `InputEvent` injection**, **Pixel AoC hardware low-power wakeword**, and **instant human handoff**.

![Tai'e AIOS Real-Device Showcase on Pixel 8 Pro](docs/assets/taie-aios-showcase.png)

---

## Real-Device Live Demos (Pixel 8 Pro, AOSP 15)

Recorded directly on a physical Pixel 8 Pro (`user / release-keys`) with zero external PC:

<table>
  <tr>
    <th width="50%">1. Background Virtual Display: Jianying AI Video Gen + GitHub Multitasking</th>
    <th width="50%">2. On-Device Codex: Write, Sign, Install &amp; UI-Test an Android APK</th>
  </tr>
  <tr>
    <td align="center">
      <img src="docs/assets/demo-jianying-virtual-display.gif" width="320" alt="Background virtual display running Jianying while browsing GitHub" />
    </td>
    <td align="center">
      <img src="docs/assets/demo-codex-build-apk.gif" width="320" alt="On-device Codex building, signing, installing, and testing FocusTimer.apk" />
    </td>
  </tr>
  <tr>
    <td>
      Codex launches <b>Jianying</b> in an isolated background virtual display (<code>Display #2</code>), drives Text-to-Video end-to-end via OS-level direct <code>InputEvent</code> injection, and renders a 1:06 intro video while you freely browse GitHub on the main screen — with a live floating preview and one-tap fullscreen manual takeover.
    </td>
    <td>
      Inside the built-in <b>Debian 12 ARM64</b> runtime (<code>uid=7501</code>), <code>codex-cli</code> writes a dark-mode Pomodoro app, compiles and verifies <code>FocusTimer.apk</code> (<code>apksigner</code> v2/v3 + <code>zipalign</code>), installs it on the phone, verifies Start/Pause/Reset controls in the virtual workspace, and hands it off with one tap.
    </td>
  </tr>
</table>

Additional real-device screenshots & diagrams: [Native Client UX, MCP Toggle, Voice, Multi-Hop SSH & Dev Keybar](docs/assets/demo-client-ux-live.png) | [Native Debian 12 ARM64 Terminal](docs/assets/demo-debian-terminal.png) | [5-Layer SELinux Enforcing Debian Container](docs/assets/arch-debian-selinux.png) | [Pixel AoC Hardware Wakeword Tuning](docs/assets/demo-aoc-wakeword.png) | [Jianying Fullscreen Takeover](docs/assets/demo-jianying-takeover.png) | [FocusTimer Manual Handoff](docs/assets/demo-codex-apk-takeover.png)

---

## Engineering Deep-Dives & Narrated Video Walkthroughs

- **All-In-One Full-Feature Narrated Walkthrough & Maker Story (Live Pixel 8 Pro Capture)**
  - Video: [YouTube Shorts (EN, 2:06)](https://www.youtube.com/shorts/EPN7kpMBS4s) | [Bilibili (ZH, 2:30)](https://www.bilibili.com/video/BV1paUhzaEDo/) | [60s Quick Intro](https://www.youtube.com/shorts/rT6LUzyJjJ8)
  - Maker Story: [DEV.to (EN)](https://dev.to/_744916e3b59240015446c/over-a-week-long-holiday-at-home-i-built-an-ai-native-android-15-os-taie-aios-daily-driven-for-4bie) | [Hashnode (EN)](https://aiopsterm.hashnode.dev/i-built-an-ai-native-android-15-os-taie-aios-open-source) | [CSDN (ZH)](https://blog.csdn.net/woai110120130/article/details/172668227) | [Qiita (JA)](https://qiita.com/leeeccoo/items/fcc80cfe41771200795f)
  - Community Thread: [XDA Forums (Pixel 8 Pro Development)](https://xdaforums.com/t/rom-15-0-husky-open-source-taie-aios-custom-aosp-15-ai-native-os-virtual-display-on-device-debian-arm64-aoc-wakeword.4812519/) | [GitHub Discussions](https://github.com/TangGee/taie-aios/discussions)
- **Deep Dive #1: Patched `InputDispatcher`, `CodexTouchGuard` & Virtual Workspace Display (Zero Accessibility Hooks)**
  - Narrated Walkthrough: [YouTube Shorts](https://www.youtube.com/shorts/WgNi_XN_db8) | [Bilibili](https://www.bilibili.com/video/BV1BLCQzKEkZ/)
  - Articles: [DEV.to (EN)](https://dev.to/_744916e3b59240015446c/no-accessibility-hacks-how-we-patched-aosp-15-inputdispatcher-codextouchguard-for-safe-5bhn) | [Hashnode (EN)](https://aiopsterm.hashnode.dev/no-accessibility-hacks-aosp-15-inputdispatcher-codextouchguard) | [CSDN (ZH)](https://blog.csdn.net/woai110120130/article/details/172423512) | [Qiita (JA)](https://qiita.com/leeeccoo/items/96481be0dddbc8b33fbc) | [Zenn (JA)](https://zenn.dev/lunarli/articles/91ff7c174023f7)
- **Deep Dive #2: In-Place Logit Threshold & CRC32 Tuning on Pixel 8 Pro's `116,676`-Byte AoC Hotword Model**
  - Narrated Walkthrough: [YouTube Shorts](https://www.youtube.com/shorts/VykUzR1ISOw) | [Bilibili](https://www.bilibili.com/video/BV1DPmDzbEnc/)
  - Articles: [DEV.to (EN)](https://dev.to/_744916e3b59240015446c/reverse-engineering-pixel-8-pros-116676-byte-aoc-hotword-model-in-place-logit-threshold-tuning--19c8) | [Hashnode (EN)](https://aiopsterm.hashnode.dev/reverse-engineering-pixel-8-pro-s-116-676-byte-aoc-hotword-model-in-place-logit-threshold-tuning-crc32) | [CSDN (ZH)](https://blog.csdn.net/woai110120130/article/details/172569953) | [Qiita (JA)](https://qiita.com/leeeccoo/items/b50b9fde84659e216e01)
- **Deep Dive #3: Full Debian 12 ARM64 (Read-Only EROFS) & Multi-Agent Runtime Under SELinux Enforcing (`uid=7501`)**
  - Architecture Index & Device Porting Tracker: [Engineering Deep-Dive Index (#2)](https://github.com/TangGee/taie-aios/discussions/2) | [AOSP 15 Multi-Device Porting Tracker (#1)](https://github.com/TangGee/taie-aios/discussions/1)

---

## Why a Custom OS Instead of a Regular Android App?

| Capability | Typical Accessibility / Shizuku App | Tai'e AIOS (Custom AOSP 15) |
| --- | --- | --- |
| Background app automation | Hijacks the foreground screen; blocks normal phone usage | Runs apps inside a dedicated **Virtual Workspace Display** concurrently while you keep using the main screen |
| Input & stealth reliability | Accessibility injection APIs are easily flagged by anti-automation checks and blocked by `FLAG_SECURE` | Patched `InputDispatcher` injects native Android `InputEvent` streams directly at the OS layer (full touch fields, timestamps, and swipe trajectories) without Accessibility hooks, avoiding standard Accessibility detection |
| Local developer runtime | Limited Termux sandbox or external PC required | Built-in **Debian Bookworm ARM64** rootfs (read-only EROFS + persistent writable `/home/codex` and `/usr/local`), SELinux Enforcing |
| Always-on voice wakeword | Continuous CPU `AudioRecord` polling drains battery | Native **Pixel AoC DSP** hardware SoundTrigger pipeline with zero idle app recording and in-place logit-space threshold tuning |
| Human-in-the-loop safety | Awkward pause/resume | Live floating task preview, one-tap **manual takeover** (for login, payment, CAPTCHA), and one-tap handback to the agent |

---

## Key Features

- **Direct OS-Level Input & Virtual Workspace (`android/controller`, `runtime/phone_tools`)**
  - Injects native Android `InputEvent` touch and swipe streams directly via patched `InputDispatcher` (no Accessibility injection hooks), avoiding standard Accessibility-based automation detection while preserving natural trajectories and timing.
  - Runs Android apps in an isolated virtual display (`Codex workspace`) with full MCP phone tools (`phone_launch`, `phone_apps`, `phone_view_tree`, `phone_screenshot`, `phone_tap`, `phone_gesture`, `phone_wait_for_change`, etc.), including multi-user / app-cloning (`userId`) support.
  - Real-time floating preview window with live status, manual takeover, and seamless continuation.
- **Multi-Agent On-Device Linux Runtime (`runtime/`)**
  - Runs **Codex**, **Kimi Code**, **DSH (DeepSeek)**, **ARTEMIS**, and **OpenGCUA** locally inside a Debian Bookworm ARM64 rootfs on the phone (UID `7501`), with isolated per-project workspaces and shared terminal CLI (`runtime/terminal/agent_cli.py`).
  - Supports native permission review cards, interactive questionnaires, plan mode, durable message queuing, and live conversation restoration.
- **Native System Integration (`patches/aosp-r34/`, `android/client/`)**
  - **Bottom Assistant** (long-press navigation bar), Quick Settings tile, and **two-finger screen drag** to attach the current screen directly into an agent task.
  - **Local Terminal & Multi-Hop SSH Host Manager** (`android/terminal`, `runtime/terminal`) with Apache-2.0 Termux terminal libraries, voice dictation, and multi-session management.
  - **Offline & Online Speech**: local ASR/punctuation/VAD, optional online speech recognition, and foreground streaming TTS playback.
- **Pixel AoC Hardware Wakeword (`android/client/src/dev/codex/assistant/HotwordModelTuning.java`)**
  - Uses Pixel 8 Pro's native AoC SoundTrigger path with zero idle CPU recording.
  - In-place `BasicClassifier` threshold + CRC32 tuning preserving the exact `116676`-byte AoC slot boundary, with four logit-space presets (`strict` 99.0%, `balanced` 98.0% default, `relaxed` 96.0%, `high` 42.1% stock), automatic call/VoIP suppression, and optional media-playback suppression.
- **Self-Signed `user / release-keys` Builds (`scripts/generate-release-keys.py`, `scripts/sign-pixel-release.py`)**
  - Reproducible `aosp_husky` `user` builds signed with your own platform, APEX, OTA, and AVB keys, with data-preserving update workflows and static release verification.

---

## Architecture

```
+-----------------------------------------------------------------------+
|  User Space (Pixel 8 Pro - AOSP 15 r34, user / release-keys)          |
|                                                                       |
|  +---------------------------+    +--------------------------------+  |
|  | dev.codex.assistant       |    | dev.codex.phone (Platform UID) |  |
|  | - Bottom Assistant & Chat |<-->| - Virtual Workspace Display    |  |
|  | - Floating Task Preview   |    | - Input / Screenshot / ViewTree|  |
|  | - Terminal & SSH Client   |    | - App Cloning (Multi-User)     |  |
|  | - AoC Wakeword Service    |    +---------------+----------------+  |
|  +-------------+-------------+                    |                   |
|                | Local IPC                        | MCP / Control IPC |
|                v                                  v                   |
|  +-----------------------------------------------------------------+  |
|  | On-Device Linux Runtime (Debian Bookworm ARM64, UID 7501)       |  |
|  | Read-only EROFS + persistent /home/codex & /usr/local           |  |
|  | - Codex / Kimi Code / DSH / ARTEMIS / OpenGCUA                  |  |
|  | - Bridge Server, Queue, Terminal Sessions, Phone MCP Tools      |  |
|  +-----------------------------------------------------------------+  |
|                                                                       |
|  +-----------------------------------------------------------------+  |
|  | System & Hardware Layer (patches/aosp-r34/)                     |  |
|  | - InputDispatcher / WMShell / SystemUI / ReadableSoundModel     |  |
|  | - Pixel AoC DSP SoundTrigger + Custom SELinux Policies          |  |
|  +-----------------------------------------------------------------+  |
+-----------------------------------------------------------------------+
```

---

## Reference Hardware & Porting

- **Reference device**: Currently verified on **Google Pixel 8 Pro (`husky`)**, Android 15 r34 (`BP1A.250505.005.B1`), 6.1 phone kernel.
- **Porting**: Core framework patches (`patches/aosp-r34/`), platform controller, and the ARM64 Debian Linux agent runtime are cleanly decoupled from device-specific blobs so other AOSP 15 devices can be ported as needed — see [docs/usage/porting-aosp15.md](docs/usage/porting-aosp15.md).

---

## Building From Source

### Prerequisites

- Linux x86_64 build host (Ubuntu 22.04 / 24.04 recommended), 32+ GB RAM, ~350+ GB free disk space for full AOSP 15 + kernel sources and build outputs.
- Android SDK Platform 35 + Build-Tools `36.1.0` (`ANDROID_SDK_ROOT` set or installed at `$HOME/Android/Sdk`).
- JDK 11+, Python 3.12+, `git`, `repo`, `openssl`, `adb`, `fastboot`.

### High-Level Workflow

1. **Fetch pinned AOSP 15 r34, kernel, and official Pixel 8 Pro stock blobs** (verified against `manifests/`):
   ```bash
   python3 scripts/prepare-pixel-stock.py --artifact all
   ```
   See [docs/usage/pixel-stock-artifacts.md](docs/usage/pixel-stock-artifacts.md) and [docs/usage/installation.md](docs/usage/installation.md) for the exact source sync and patch-application commands.

2. **Generate your own release signing keys** (stored locally under `.local/signing/`, ignored by Git; record the printed public certificate SHA-256 map in `manifests/release-signing.json` following `manifests/release-signing.example.json`):
   ```bash
   python3 scripts/generate-release-keys.py
   ```

3. **Build client, device controller, agent bundles, and ARM64 Linux rootfs**:
   ```bash
   bash scripts/build-client.sh
   bash scripts/build-device-service.sh
   bash scripts/build-client-test.sh
   python3 scripts/build-agent-bundle.py
   python3 scripts/build-phone-runtime.py --arch arm64 --assemble-only
   ```

4. **Build and sign the Pixel 8 Pro `user / release-keys` image**:
   ```bash
   PHONE_PRODUCT=aosp_husky PHONE_BUILD_VARIANT=user KERNEL_VARIANT=phone bash scripts/build-aosp.sh release-input
   python3 scripts/sign-pixel-release.py --target-files out/aosp15-husky/target/product/husky/obj/PACKAGING/target_files_intermediates/<TARGET_FILES>.zip
   python3 scripts/check-signed-pixel-release.py --directory out/pixel-release/<OUTPUT_DIR>
   ```

5. **Run host regression tests**:
   ```bash
   mkdir -p .local/tmp
   bash scripts/test-conversation-ipc.sh
   python3 -m unittest tests.test_hotword_threshold_tuning tests.test_hotword_model tests.test_hotword_hardware_probe
   ```

For detailed flashing, data-preserving upgrade, and recovery guides, read [docs/usage/pixel-flashing.md](docs/usage/pixel-flashing.md) and [docs/usage/quick-start.md](docs/usage/quick-start.md).

---

## Repository Structure

```
android/     Android client (dev.codex.assistant), controller (dev.codex.phone), terminal, tests
runtime/     On-device Linux runtime: agent bridge, MCP phone tools, terminal/SSH, local ASR/TTS
patches/     AOSP 15 r34 framework, SystemUI, WMShell, SELinux, and kernel patches
scripts/     Reproducible source fetch, build, signing, release verification, and device test runners
manifests/   Pinned source, kernel, stock artifact, and dependency manifests
tests/       Host Java/Python unit tests, protocol boundaries, and device instrumentation suites
docs/        Usage guides, technical architecture, verification records, and design index
```

---

## Third-Party Notices

This project builds on AOSP 15 and incorporates third-party open-source components (including Termux `terminal-emulator` / `terminal-view` under their Apache-2.0 exception, `wcwidth`, `sherpa-onnx` / `onnxruntime` notices, and `pypinyin` notices). See:
- [android/terminal/assets/terminal-licenses.txt](android/terminal/assets/terminal-licenses.txt)
- [runtime/asr/licenses/](runtime/asr/licenses/)
- [runtime/wakeword/licenses/](runtime/wakeword/licenses/)

---

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
