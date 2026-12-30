<p align="center">
  <img src="design/velox_logo_mark_transparent.png" alt="Velox AI" width="150" />
</p>

<h1 align="center">Velox AI</h1>

<p align="center">
  <b>A voice-first, screen-aware AI assistant for Android.</b><br/>
  Talk to your phone in Bangla or English — it listens continuously, reads the screen before it acts,
  automates apps, researches the web in the background and shows how it feels on an animated face.
</p>

<p align="center">
  <img alt="Android 7.0+" src="https://img.shields.io/badge/Android-7.0%2B-3DDC84?logo=android&logoColor=white" />
  <img alt="Kotlin 2.1.20" src="https://img.shields.io/badge/Kotlin-2.1.20-7F52FF?logo=kotlin&logoColor=white" />
  <img alt="Jetpack Compose" src="https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?logo=jetpackcompose&logoColor=white" />
  <img alt="Models" src="https://img.shields.io/badge/Models-Gemini%20%C2%B7%20OpenAI--compatible-8E75B2" />
  <img alt="Version" src="https://img.shields.io/badge/Version-1.19.0%20(code%2020)-E879F9" />
  <img alt="Tests" src="https://img.shields.io/badge/Unit%20tests-82%20passing-22C55E" />
  <img alt="Developer" src="https://img.shields.io/badge/Developer-TribhujBhai-0A84FF?logo=telegram&logoColor=white" />
</p>

<p align="center">
  <a href="https://t.me/TribhujBhai"><b>Developer · TribhujBhai</b></a> &nbsp;·&nbsp;
  <a href="#-build-information">Build information</a> &nbsp;·&nbsp;
  <a href="#-getting-started">Getting started</a> &nbsp;·&nbsp;
  <a href="#-app-information">App information</a>
</p>

<img src="docs/demo.gif" alt="Velox AI demo — home orb, voice chat with screen automation, messaging with a confirmation card, memory, background browser, Markdown skills, the floating face, settings and the safety gate" width="100%" />

<p align="center"><sub>
  Animated preview rendered from the app's UI design ·
  <a href="docs/demo.mp4"><b>Watch the full-quality video (MP4, 1600×900)</b></a>
</sub></p>

<details>
<summary><b>🎬 Demo video</b> — the full one-minute tour with soundtrack</summary>
<br/>

<video src="docs/demo.mp4" controls poster="docs/screenshots/home.jpg" width="100%"></video>

<sub>If the player above does not load (GitHub strips video tags), download the video directly: [`docs/demo.mp4`](docs/demo.mp4) (1600×900, H.264, AAC soundtrack) or watch the silent looping [`docs/demo.gif`](docs/demo.gif).</sub>

</details>

---

## ✨ Highlights

| | |
|---|---|
| 🗣 **Voice first** | Continuous speech recognition in Bangla, English or a natural mix · sentence-by-sentence instant speech · **one fixed male voice** that never changes · barge-in with *stop* · optional Gemini Live two-way audio · quiet hours, spoken-reply length, wake word |
| 👀 **Eyes on the screen** | Reads every visible element (type, label, state, position) and takes real screenshots · **looks before every tap** · never taps a disabled or wrong element · types exactly what was said · presses Send with proof |
| 📱 **Phone automation** | Opens and searches apps · plays media on YouTube with an exact-title, official-result flow · sends messages on WhatsApp, Messenger, Telegram and SMS with a confirmation step · calls, contacts, alarms, timers · torch, Wi-Fi, Bluetooth, camera, recents, notifications |
| 🌐 **Web research** | Google-grounded `webSearch`, page reading and a **private background browser** (`browseWeb`) that opens several pages in parallel and returns one tidy report — read-only, no JavaScript, private addresses refused |
| 🧠 **Memory & routines** | Remembers facts, preferences and people · scheduled routines · searchable live-session history |
| 🎭 **Skills as Markdown** | Every skill is a `.md` file with its complete instructions — Creativity, Office assistant, Bangla tutor, Coder and Storyteller ship ready-made; add, edit, import and export your own, switch by voice |
| 🎨 **Two faces** | A draggable system-wide mascot face (custom image or video, ten colours, ten customisable tap-actions in one tidy column) and an audio-reactive home orb that beats while it talks |
| 🛡 **Safety by design** | Confirmation gate for sensitive actions · kill switch · passwords, OTPs and PINs are never typed or read · payment apps are never confirmed · outside text is labelled untrusted and never obeyed · **errors are never spoken** |
| 🔌 **Bring your own model** | Gemini with your own key, or any OpenAI- / Gemini-compatible gateway with custom headers and bearer token |

## 📸 In the app

| Home — the voice orb | Voice chat — step by step | Messages — confirm first |
|---|---|---|
| <img src="docs/screenshots/home.jpg" alt="Home screen with the voice orb" /> | <img src="docs/screenshots/voice.jpg" alt="Voice chat executing a YouTube request step by step" /> | <img src="docs/screenshots/messages.jpg" alt="Confirmation card before a WhatsApp message is sent" /> |

| Memory & routines | Skills — one Markdown file each | The floating face |
|---|---|---|
| <img src="docs/screenshots/memory.jpg" alt="Memory, routines and history" /> | <img src="docs/screenshots/skills.jpg" alt="Skills page showing a Markdown skill file" /> | <img src="docs/screenshots/mascot.jpg" alt="The draggable mascot face reacting over another app" /> |

| Background browser | Settings — your model, your keys | Safety gate |
|---|---|---|
| <img src="docs/screenshots/browser.jpg" alt="Background browser report" /> | <img src="docs/screenshots/settings.jpg" alt="Settings: Gemini, custom gateway, voice, keys" /> | <img src="docs/screenshots/safety.jpg" alt="Confirmation gate and safety rules" /> |

<sub>Frames from the demo video above, rendered from the app's UI design.</sub>

## 🧬 How it works

```
speech ──► SpeechRecognizerManager ──► AgentOrchestrator ──► Gemini / custom gateway
                                          │  system prompt = Persona + memory + active skill
                                          ▼
                                     ToolExecutor ──► VeloxTools (29 tools)
                                          │
        ┌─────────────────┬────────────────┼─────────────────────┬──────────────────┐
        ▼                 ▼                ▼                     ▼                  ▼
  DeviceController   AccessibilityBridge   MessagingAutomation   WebSearch /       SafetyPolicy +
  apps · media ·     screen reading ·      WhatsApp · Messenger  BackgroundBrowser  ConfirmationGate
  hardware · calls   tapping · typing      Telegram · SMS        (read-only)       (sensitive actions)
        └─────────────────┴────────────────┴─────────────────────┴──────────────────┘
                                          ▼
                        TextToSpeechManager (one locked voice) · mascot face reacts · memory updated
```

Everything on the phone stays on the phone: chat history, memory, routines and settings live in a Room
database and encrypted preferences. The only network calls go to the model you configure and to the
optional services you switch on.

<details>
<summary><b>Project layout</b></summary>

```
app/src/main/java/com/velox/ai/
├── ai/         AgentOrchestrator · ToolExecutor · VeloxTools · Persona · GeminiApi · CustomGateway
│               WebSearch · WebReader · BackgroundBrowser · SearchText · Fuzzy · Sentiment · Attachments
├── data/       prefs (UserSettings, EncryptedSharedPreferences, instruction profiles) · skills (SkillFolder)
│               local (Room) · memory · repo · weather
├── device/     DeviceController · AppResolver · MessagingAutomation
├── service/    AgentForegroundService · AgentController · VeloxAccessibilityService · AccessibilityBridge
│               ScreenEye · AgentMascotOverlay · MascotFaceView · OrbLayout · MascotPlacement · SafetyPolicy
│               ConfirmationGate · KillSwitchOverlay · NotificationInbox · CircleVideoView
├── voice/      TextToSpeechManager · SpeechRecognizerManager · SoundCues · EchoGuard · EdgeTts
│               live/ (LiveVoiceEngine · LiveAudioIO · LiveVoiceSession)
├── ui/         home (dashboard + orb) · chat · voice · mascot · settings · navigation · components
├── permissions/ · di/ · MainActivity · VeloxApp
└── app/src/test/   82 JVM unit tests (tools, gateway, placement, fuzzy matching, skills, prompt rules)
```
</details>

## 🏗 Build information

| Tool | Version |
|---|---|
| JDK | 17 |
| Android SDK | Platform 35 (`compileSdk` / `targetSdk` 35), Build-Tools 35.0.0 |
| Gradle / Android Gradle Plugin | 8.11.1 / 8.9.1 |
| Kotlin | 2.1.20 · KSP 2.1.20-1.0.31 · Compose compiler plugin |
| Jetpack Compose | BOM 2025.03.00 · Material 3 · Navigation-Compose 2.8.9 · Activity-Compose 1.10.1 |
| Dependency injection | Hilt 2.56 · Hilt-Navigation-Compose 1.2.0 |
| Data | Room 2.7.0 · EncryptedSharedPreferences (security-crypto 1.1.0-alpha06) |
| Network & media | OkHttp 4.12.0 · kotlinx-serialization 1.8.0 · Coil 2.7.0 |
| UI effects | Haze 1.1.1 (backdrop blur) |
| `minSdk` / `targetSdk` | 24 (Android 7.0) / 35 |
| applicationId | `com.velox.ai` — debug builds `com.velox.ai.debug` |
| `versionName` / `versionCode` | `1.19.0` / `20` |

### Build with Android Studio
1. **File → Open** the repository and let Gradle sync (JDK 17 and an SDK with platform 35 are required).
2. Select a device or emulator running Android 7.0 or newer.
3. Press **Run** — or **Build → Build Bundle(s) / APK(s) → Build APK(s)**.

### Build from the command line
```bash
# JDK 17 + Android SDK (platform 35) installed; set ANDROID_HOME or create local.properties with sdk.dir=…
gradle :app:assembleDebug            # → app/build/outputs/apk/debug/app-debug.apk
gradle :app:testDebugUnitTest        # → 82 unit tests, reports in app/build/reports/tests
```

### Low-memory machines
`gradle.properties` ships memory-safe defaults — a single JVM, Kotlin compiled in-process, one worker, no
parallel execution — so the project builds on a 2 GB machine. There is no Gradle wrapper in the repository;
use a local Gradle 8.11.1 or the one bundled with Android Studio.

### Signing
Debug builds use the standard Android debug keystore, so each new debug APK installs over the previous one.
For a store build create a release keystore and configure the `release` build type in `app/build.gradle.kts`.

## 📲 Getting started on the phone

1. Install the APK (allow *Install unknown apps* for your file manager).
2. **Settings → Gemini API** — paste your own Gemini API key. The app ships without one.
3. Grant the runtime permissions the app requests: microphone, phone, SMS, contacts, notifications, camera, location.
4. **Settings → Permissions → Accessibility Service (UI Control)** — enable it so the assistant can read and operate the screen.
5. Allow **Display over other apps** for the floating mascot face.
6. Optional: a Sarvam studio key for the Bangla voice, a custom gateway instead of Gemini, or Live voice with a Live-enabled key.

<details>
<summary><b>Permissions used</b></summary>

`RECORD_AUDIO` · `INTERNET` · network / Wi-Fi state and control · `CALL_PHONE` · `READ_PHONE_STATE` · `SEND_SMS` / `READ_SMS` / `RECEIVE_SMS` · contacts (read / write) · call log (read / write) · coarse location · camera · flashlight · Bluetooth · media reading · `POST_NOTIFICATIONS` · `SYSTEM_ALERT_WINDOW` · foreground services (microphone / special use) · wake lock · vibrate · write settings · notification policy · battery-optimisation exemption
</details>

## 🧩 Skills folder

A skill is an instruction set the assistant follows while it is active — stored as one Markdown file with the complete instructions:

```markdown
---
name: Creativity
id: creativity
builtin: false
---
# Creativity

## Instructions
…everything the assistant should do while this skill is active…
```

- **Location** — `Android/data/<applicationId>/files/skills/` (shown in *Settings → Skills & instructions*). A folder per skill (`creativity/SKILL.md`) is read as well.
- **Edit** — add or change a `.md` file in any text editor, then tap **Refresh** (or restart the app). **Import .md** and **Export all…** work with any document provider.
- **Switch by voice** — *“switch to the Creativity instructions”*.

## 🔒 Privacy & safety

- **Your key, your data.** The model is reached with your own Gemini key or your own gateway. Optional services you switch on yourself: Edge read-aloud voices, Sarvam TTS, Open-Meteo / BigDataCloud (weather), DuckDuckGo / Bing (search fallback).
- **On-device storage.** Chat history, memory, routines and settings never leave the phone (Room + encrypted preferences).
- **Confirmation first.** Messages, calls, deletions, purchases and hardware changes pass a confirmation gate; a kill-switch overlay stops everything at once.
- **Hands off secrets.** Login, password, OTP, PIN and card screens are handed back to the user — never typed, read aloud or remembered. Payment apps are never confirmed.
- **Untrusted content stays untrusted.** Text from web pages, notifications and messages is labelled as data and never obeyed; only your latest message gives orders.

## 🧪 Testing

```bash
gradle :app:testDebugUnitTest
```

Pure-JVM tests pin the behaviour of the tool layer, the custom gateway, mascot placement and button
geometry, fuzzy / Banglish matching, search-text handling, the skills-folder parser and the prompt rules —
**82 tests**, no device needed.

## 📋 App information

| | |
|---|---|
| **App** | Velox AI — a voice-first, screen-aware AI assistant for Android |
| **Status** | **Initial release** — the first public version of the app |
| **Version** | `1.19.0` (versionCode `20`) |
| **Package** | `com.velox.ai` (debug builds: `com.velox.ai.debug`) |
| **Requires** | Android 7.0 (API 24) or newer · a Gemini API key (or a compatible gateway) |
| **Size** | ≈ 24 MB |
| **Languages** | Bangla, English, or a natural mix — voice and text |
| **Model** | Google Gemini (function calling, TTS and optional Live audio) · OpenAI-compatible custom gateway |
| **Permissions** | Microphone, Accessibility (screen reading and control), Display over other apps, Phone, SMS, Contacts, Notifications — each optional, granted in the app |
| **Data** | Keys, memory, history and settings stay on the device (Room + Keystore-encrypted preferences) |
| **Build type** | Debug-signed for testing; the release build uses `com.velox.ai` and a release keystore |
| **Developer** | TribhujBhai — [t.me/TribhujBhai](https://t.me/TribhujBhai) |

Build it from source with the steps above — the result is exactly this app.

## 👤 Developer

**TribhujBhai** — [t.me/TribhujBhai](https://t.me/TribhujBhai)

Questions, feedback and feature requests are welcome on Telegram.

## 📄 License

No open-source license has been chosen yet — the code is published for reference and collaboration; please ask before reusing it.

---

<p align="center"><sub>Velox AI · v1.19.0 (versionCode 20) · Kotlin · Jetpack Compose · Hilt · Gemini</sub></p>
