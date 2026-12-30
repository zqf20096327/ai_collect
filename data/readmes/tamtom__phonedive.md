<div align="center">
  <img src="docs/assets/phonedive-banner.png" alt="PhoneDive: free, open-source Skydive for Android and iOS" width="100%" />
  <h3>Say it or type it. PhoneDive does it on your phone.</h3>
  <p>
    <a href="https://github.com/tamtom/phonedive/releases/latest"><img src="https://img.shields.io/badge/Android-Download%20APK-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Download the APK for Android" /></a>
    <a href="https://testflight.apple.com/join/A5Wsd5dq"><img src="https://img.shields.io/badge/iPhone-Join%20TestFlight-007AFF?style=for-the-badge&logo=apple&logoColor=white" alt="Join the TestFlight beta for iPhone" /></a>
    <a href="https://omartamimi.com/tools/phonedive/?lang=en"><img src="https://img.shields.io/badge/Install%20guide-Step%20by%20step-F59E0B?style=for-the-badge" alt="Read the install guide" /></a>
  </p>
  <p>
    <img src="https://img.shields.io/github/v/release/tamtom/phonedive?style=flat-square&label=Android%20release&color=3DDC84" alt="Latest Android release" />
    <img src="https://img.shields.io/badge/Android-11%20or%20later-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android 11 or later" />
    <img src="https://img.shields.io/badge/iOS-27%20or%20later-007AFF?style=flat-square&logo=apple&logoColor=white" alt="iOS 27 or later" />
    <img src="https://img.shields.io/badge/License-GPLv3-blue?style=flat-square" alt="License: GPLv3" />
    <a href="https://github.com/tamtom/phonedive/actions/workflows/build-apk.yml"><img src="https://img.shields.io/github/actions/workflow/status/tamtom/phonedive/build-apk.yml?branch=main&label=Android%20build&style=flat-square" alt="Android build status" /></a>
  </p>
</div>

<table>
  <tr>
    <td width="300" align="center"><img src="docs/assets/demo-android.gif" alt="PhoneDive opens Settings on an Android phone, finds Dark theme and turns it on" width="280" /></td>
    <td>
      <h3>&ldquo;Open Settings and turn on Dark theme&rdquo;</h3>
      <p>PhoneDive looks at the screen, taps, types and checks the result. You watch the paper plane do it and can stop it at any time.</p>
      <ul>
        <li><b>Works in your apps.</b> It uses the same buttons you do.</li>
        <li><b>Voice or text.</b> Talk hands-free, or choose Type Only and skip the microphone.</li>
        <li><b>Your choice of AI.</b> Skydive, Gemini, ChatGPT, OpenAI Realtime, DeepSeek, OpenRouter or Claude.</li>
        <li><b>You can start free</b> with a <a href="https://omartamimi.com/tools/phonedive/?lang=en#free">Gemini API key</a>.</li>
      </ul>
      <p><sub>Real recording at normal speed: Android 14 emulator, DeepSeek Flash, typed request.</sub></p>
    </td>
  </tr>
</table>

<img src="docs/assets/screenshots.webp" alt="Four PhoneDive screens: the iPhone home screen, the list of 8 AI options, a tap on the Dark theme switch, and the question before it deletes an alarm" width="100%" />

## Highlights

- **Live voice and screen.** The Live options hear you and see your screen at the same time. PhoneDive waits for each screen to settle before the next tap.
- **Instant commands.** *"Stop"*, *"wait"*, *"continue"*, *"be quiet"*, *"close this app"* and more run on the phone, without an AI call.
- **Talk over a video.** On Android 13 and later, echo cancellation lets PhoneDive hear you while YouTube plays.
- **18+ voice languages.** Pick one, use Auto-detect, or add your own BCP-47 code. The app itself is in English and Arabic.
- **Asks before sensitive steps.** When PhoneDive asks for confirmation, silence means no. Detection depends on the AI and on what the screen shows, so watch sensitive tasks and stop before you enter private details.

The app is open source. Your AI provider may charge for access. [Test and measure phone control](docs/phone-control-checks.md)

---

## Supported AI Providers

| Provider | Mode | Highlights | Auth |
|---|---|---|---|
| **Skydive** | Live screen, voice or typed requests | Experimental OpenAI integration, separate from the ChatGPT planner | Eligible account with Skydive access |
| **Gemini Live** | Full-duplex voice + vision | Real-time `BidiGenerateContent` WebSocket, live screen frames, silent-action mode, session resumption | Free / paid Gemini API key |
| **OpenAI Realtime** | Full-duplex voice + vision | `gpt-realtime` WebSocket GA protocol, Whisper transcription locked to your language, live tool calls | OpenAI API key |
| **OpenRouter** | Streaming multimodal turns | Searchable live model picker (100+ vision models, pricing tags, latency-sorted routing, backup model failover) | OpenRouter API key |
| **ChatGPT** | Streaming multimodal turns | Official OpenAI SIWC PKCE OAuth (`Responses API`) with live model & reasoning pickers | Your ChatGPT subscription |
| **DeepSeek** | Fast streaming turns | Line-by-line execution with prompt-cache-friendly layout & adaptive thinking | DeepSeek API key |
| **Gemini Flash** | Streaming multimodal turns | Fast vision + OCR planning with adaptive thinking | Gemini API key |
| **Claude Code** | Local streaming bridge | Runs your local `claude` CLI over `127.0.0.1:8765` (Termux or USB `adb reverse`) | Your Claude Pro/Max login |

---

## Android vs iOS Engine

| Capability | Android (`android/`) | iOS (`ios/`) |
|---|---|---|
| **Screen Vision** | Accessibility tree + API 34+ screenshots + Set-of-Marks (`#N`) + split-screen awareness | On-device screen capture + Apple Vision OCR + Set-of-Marks (`#N`) |
| **Touch & Typing** | `AccessibilityService` + `AccessibilityInputConnection` | Embedded loopback `NEPacketTunnelProvider` + Rust `idevice` HID & Unicode paste |
| **Voice & Echo Defense** | Android 13+ hardware AEC pipe + self-echo filter + Silero VAD + offline *"Hey Jarvis"* | Full-duplex Live AEC/NS + Apple `SFSpeechRecognizer` + Gemini STT |
| **App Launching** | PackageManager & Android Intents + split-screen launch + cross-script matching | Direct `AppService` launch + `InstProxyShim` full installed-app discovery |
| **Triggers & Overlay** | Floating orb, Volume-Down PTT, Quick Settings Tile, Widget, Default Assistant | Dynamic Island & Lock Screen Live Activity, Control Center widget, Action Button & Siri `AppIntents` |

---

## Quick Start

### Android (Android 11–16 / API 30–36)

#### Option A: Download Prebuilt APK
1. Open **[Latest Release](https://github.com/tamtom/phonedive/releases/latest)** on your Android phone and install `PhoneDive.apk`.
2. Enable phone control, test one tap, then connect an assistant. Choose Type Only to skip microphone access.

#### Option B: Build from Source
```bash
cd android
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

#### Where to find PhoneDive in Android Accessibility Settings
The menu name depends on your phone brand:

| Phone Brand | Where PhoneDive is listed in **Settings → Accessibility** |
|---|---|
| **Samsung** | **Installed apps** |
| **Xiaomi, Redmi, POCO** | **Downloaded apps** |
| **OnePlus, Oppo, Realme** | **Downloaded apps** or **Installed services** |
| **Pixel, Motorola, Nothing** | **Downloaded apps** |
| **Vivo, iQOO** | **Installed services** |

> **Switch greyed out or "Restricted setting" (Android 13+)?**
> 1. Open **Settings → Apps → PhoneDive**.
> 2. Tap the **⋮** menu (top right) → **Allow restricted settings** and confirm with your PIN/fingerprint.
> 3. Return to **Accessibility** and turn **PhoneDive Controls** ON.

### iPhone (iOS 27+)

Install PhoneDive from the [public TestFlight beta](https://testflight.apple.com/join/A5Wsd5dq). It needs iOS 27 or later. Pair on a trusted Wi-Fi network and check the target before connecting an assistant. The local VPN can interrupt another VPN. Review the Developer Mode and download prompts.

#### Build from source with Xcode 27

```bash
# 1. Configure your personal Bundle ID and Apple Developer Team ID (gitignored)
cp ios/Config/Local.xcconfig.example ios/Config/Local.xcconfig

# 2. Bootstrap & build native Rust runtime, generate Xcode project, and install to connected iPhone
bash tools/ios-build.sh
```

1. On your iPhone, enable **Settings → Privacy & Security → Developer Mode**.
2. Open **PhoneDive → Pair** once (starts the local loopback tunnel and pairs on-device). After first-time pairing, unplug your Mac — PhoneDive runs standalone on your iPhone.

See [ios/README.md](ios/README.md) for detailed iOS build options and [docs/termux.md](docs/termux.md) for running the Claude bridge on-device.

---

## Security & Privacy

- **Encrypted Local Secrets:** API keys and OAuth tokens are stored strictly on-device in **Android Keystore (AES-GCM)** and **iOS Keychain**. Local config files (`android/local.properties`, `ios/Config/Local.xcconfig`) are gitignored and never checked in.
- **Screen sharing.** AI services may receive visible notifications, screen content, requests and shared audio. Review the selected assistant, bridge and optional backups before starting. End the session before opening private content.
- **No Unwanted Cloud Audio:** Smart PTT keeps the microphone off at rest; *"Hey Jarvis"* wake word detection and Silero VAD run locally on-device.
- **Local-Only Bridge:** `bridge/claude-bridge.mjs` binds exclusively to `127.0.0.1`, disables Claude CLI tools/MCP, and strips API billing environment variables.

---

## Repository Structure

```text
phonedive/
├── .github/   # GitHub Actions CI & signed APK Release workflow
├── android/   # Kotlin Android app (AccessibilityService, AEC, Split-Screen, Vision/SoM, 8 AI options)
├── ios/       # Swift 6 iOS app, Live Activity widget, loopback tunnel & Rust idevice FFI
├── bridge/    # Optional localhost bridge for your own Claude Code CLI login
├── docs/      # Parity matrix, Termux guide & brand assets
└── tools/     # Android (dev.sh) and iOS (ios-build.sh, iphone.sh) developer CLI scripts
```

## License & Attribution

Created by **Omar Altamimi (عمر التميمي)** — [omartamimi.com](https://omartamimi.com) · [@omartamimi.ai](https://instagram.com/omartamimi.ai).

PhoneDive is licensed under the **[GNU General Public License v3.0 (GPL-3.0)](LICENSE)** with **Section 7(b) Attribution Terms**:
- If you use, fork, modify, or redistribute PhoneDive (source or compiled Android/iOS builds), you **must credit Omar Altamimi**, link to **[https://github.com/tamtom/phonedive](https://github.com/tamtom/phonedive)**, and keep the in-app **About** screen attribution intact.
- Any distributed derivative work must also be open-sourced under **GNU GPLv3**.

See [NOTICE.md](NOTICE.md) for full attribution details and bundled open-source components.
