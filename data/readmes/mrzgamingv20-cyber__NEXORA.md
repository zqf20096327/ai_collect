<h1 align="center">Nexora</h1>

<p align="center">
  A small Android chat client for AI models, with <b>your own API key</b>.<br>
  No backend, no account, no analytics. Formerly <i>AiChat</i>.
</p>

<p align="center">
  <a href="https://github.com/mrzgamingv20-cyber/AiChat/actions/workflows/build.yml"><img alt="Build APK" src="https://github.com/mrzgamingv20-cyber/AiChat/actions/workflows/build.yml/badge.svg"></a>
  <img alt="Android 8.0+" src="https://img.shields.io/badge/Android-8.0%2B-3ddc84?logo=android&logoColor=white">
  <img alt="Kotlin 2.0" src="https://img.shields.io/badge/Kotlin-2.0-7f52ff?logo=kotlin&logoColor=white">
  <a href="LICENSE"><img alt="License: Apache-2.0" src="https://img.shields.io/badge/license-Apache--2.0-blue"></a>
</p>

<p align="center">
  <img src="docs/screenshots/sign-in.png" width="23%" alt="Sign-in screen">
  <img src="docs/screenshots/chat.png" width="23%" alt="A conversation with a code block">
  <img src="docs/screenshots/plugins.png" width="23%" alt="Slash commands from plugins">
  <img src="docs/screenshots/settings.png" width="23%" alt="Settings">
</p>
<p align="center"><sub>The real interface rendered at phone size with sample data.</sub></p>

Nexora sends your messages straight from the phone to the provider you choose and
keeps the history on the device. The shell is Kotlin; the interface is plain
HTML/CSS/JavaScript in a locked-down `WebView`. Networking, storage and secrets
all live in Kotlin, and the web layer talks to it through one narrow JSON bridge.

> **Upgrading from AiChat?** The package changed to `com.nexora.chat`, so Android
> installs Nexora as a separate app. Chats and keys from AiChat are not carried over.

## Highlights

- **Bring your own key.** OpenAI-compatible servers, OpenRouter, Anthropic and Google
  Gemini. Local servers such as Ollama or LM Studio work without a key.
- **Three ways to sign in:** a free Gemini key through Google (you pick the account),
  OpenRouter OAuth, or any provider's API key.
- **Streaming answers** with a Stop button, Markdown, code blocks with a copy
  button, Regenerate, and Edit-and-resend.
- **Plugins:** slash commands such as `/translate`, `/summarize` or
  `/read <url> <question>`, plus your own. Plugins are text templates and never run code.
- **Local history** in Room: rename, delete, export everything as JSON, or wipe it.
- **Black by default.** True-black surfaces, neutral gray text, Material 3 shapes and
  type. Also *System* (light/dark) and *Material You* (colors from your wallpaper).
- **Smooth.** Rows are updated in place, the drawer follows your finger, and motion
  respects the system's "reduce motion" setting.
- **Clear errors** for missing keys, 401/403, 404, 429, 5xx, timeouts and network
  failures, with the partial reply kept.

## Signing in

The first launch shows a sign-in screen. It disappears on its own as soon as a
provider is ready.

| Option | What happens |
| --- | --- |
| **Continue with Google** | Opens Google's account chooser, then AI Studio, where you create a free Gemini key. Back in the app, **Paste key from clipboard**. "Use a different account" adds another Google account. |
| **Continue with OpenRouter** | OAuth (PKCE) in a Chrome Custom Tab. The redirect is caught by a one-shot server on `http://localhost:<port>/callback`, then the app brings itself back to the front. If that fails, paste the address of the last page, or just the code. |
| **Continue with API key** | Pick a provider, paste the key, **Connect**. The key is checked with a real request; if that fails you can still *Save anyway*. |

Google does not let a third-party app use your free Gemini allowance through a plain
"Sign in with Google", since OAuth tokens are billed to the Cloud project that owns the
client. A key from AI Studio is the supported free route. Free-tier limits apply, and
Google may use free-tier prompts to improve its products.

### Providers

| Provider | Default base URL |
| --- | --- |
| OpenAI compatible | `https://api.openai.com/v1` |
| OpenRouter | `https://openrouter.ai/api/v1` (free-model browser included) |
| Anthropic | `https://api.anthropic.com/v1` |
| Google Gemini | `https://generativelanguage.googleapis.com/v1beta` |

For Ollama, LM Studio, vLLM or a proxy, choose **OpenAI compatible** and enter the base
URL *including* the version segment, for example `http://127.0.0.1:11434/v1`. *Load
model list* in Settings asks the provider for the models it offers.

`http://` is accepted only for `localhost`, `127.0.0.1` and `10.0.2.2`
(`res/xml/network_security_config.xml`). Everything else must be `https://`, so an
API key never travels in plaintext to a remote host. To reach a server on your LAN, put
it behind HTTPS or forward it with `adb reverse` to `127.0.0.1`.

## Plugins

Type `/` in the message box, or tap the puzzle button, to see the commands of the
enabled plugins. Built in: **Translate**, **Summarize** (`/summarize`, `/tldr <url>`),
**Read web page** (`/read <url> <question>`), **Code helper** (`/review`, `/explain`),
**Rewrite**, **Date and time**, **Reply in Indonesian** and **Concise**.

Add your own in *Settings → Manage plugins* by pasting JSON or an `https://` link:

```json
{
  "id": "shout",
  "name": "Shout",
  "description": "Replies in capital letters.",
  "commands": [
    { "name": "shout", "args": "<text>", "template": "Reply in ALL CAPS: {{input}}" }
  ]
}
```

A plugin is **data, not code**: a command is a text template, and a plugin can add
instructions to the system prompt. Installing one from a stranger can only change what
is sent to the model, and only when you type its command. `/read` downloads the page in
Kotlin (https only, size-capped) and sends its readable text with your question; it does
not run JavaScript. Full format and examples: [docs/PLUGINS.md](docs/PLUGINS.md).

## Privacy and security

- **No backend, no telemetry.** The only network traffic is the request you trigger, the
  OpenRouter sign-in and model catalog, and a page you ask `/read` to fetch.
- **Keys stay in Kotlin.** They live in `EncryptedSharedPreferences` (AES-256-GCM values,
  AES-256-SIV names) backed by the Android Keystore. The web layer can only ask whether a
  key exists, save one, or delete one; it can never read one back.
- `ProviderConfig.toString()` prints `***`, the logger redacts bearer tokens and `sk-`
  keys, and no request headers or bodies are logged.
- **Hardened WebView.** Assets are served from a virtual origin by `WebViewAssetLoader`;
  file and content access are off, cookies are off, mixed content is blocked, requests to
  other hosts are refused, and the page ships a strict Content-Security-Policy. Links to
  real websites open in the browser.
- **OAuth.** The PKCE verifier and state never leave Kotlin. The callback server listens on
  loopback only, accepts one request and closes itself.
- Cleartext HTTP is limited to loopback hosts, and the only permission requested is `INTERNET`.

## Install

Grab an APK from the Actions artifacts or Releases, or build it yourself (below). The
debug APK is signed with the debug key and installs directly; it updates an earlier debug
build only if both were signed with the same key.

## Build

Requirements: JDK 17 or newer, Android SDK platform 35 with build-tools 35.0.0. Gradle
8.13 is downloaded by the wrapper. `minSdk 26`, `targetSdk 35`.

```bash
echo "sdk.dir=$HOME/Android/Sdk" > local.properties
./gradlew assembleDebug
# app/build/outputs/apk/debug/app-debug.apk
./gradlew installDebug        # or: adb install -r <apk>
```

**GitHub Actions (no PC needed).** Push the repository, open *Actions → Build APK → Run
workflow* and download the `nexora-debug-apk` artifact. *Release* (manual, takes a tag)
builds a release APK and attaches it to a GitHub Release. It is signed when these secrets
exist, otherwise the APK is unsigned:

| Secret | Meaning |
| --- | --- |
| `KEYSTORE_BASE64` | the keystore file, base64-encoded |
| `KEYSTORE_PASSWORD` | keystore password |
| `KEY_ALIAS` | key alias |
| `KEY_PASSWORD` | key password |

**Termux.** The Gradle build needs an ARM `aapt2`: `pkg install aapt2`, then add
`android.aapt2FromMavenOverride=$PREFIX/bin/aapt2` to `~/.gradle/gradle.properties`.

**A VPS.** Install a JDK and the SDK command-line tools, accept the licenses with
`yes | sdkmanager --licenses`, create `local.properties` as above and run
`./gradlew assembleDebug`.

## How it works

```
WebView (assets/web)                      Kotlin
┌──────────────────────────┐  JSON RPC  ┌────────────────────────────────────────┐
│ app  chat  settings      │ ─────────► │ NativeBridge (@JavascriptInterface)    │
│ connect  apikey  plugins │ ◄───────── │  ├─ ChatRepository ── Room             │
│ theme  markdown  bridge  │  onMessage │  ├─ SettingsStore ─── SharedPreferences│
└──────────────────────────┘  onEvent   │  ├─ SecureKeyStore ── Keystore         │
                                        │  ├─ ProviderRegistry ─ OkHttp + SSE    │
                                        │  ├─ OpenRouter (PKCE, models)          │
                                        │  └─ PluginFetcher, DynamicColors       │
                                        └────────────────────────────────────────┘
```

- The page calls `AndroidHost.postMessage({id, method, params})`. Replies come back as
  `NativeBridge.onMessage({id, ok, result | error})`; background updates (`stream.*`,
  `oauth.result`, `export.done`, `theme.changed`) arrive through `NativeBridge.onEvent`.
- Providers implement one interface and stream text as a Kotlin `Flow<String>`.
  OpenAI, OpenRouter and any compatible server share `OpenAiStyleProvider`.
- The conversation is written **before** the request starts: the user turn and an empty
  assistant placeholder are inserted, then streamed into. A stopped or failed reply keeps
  its partial text; if the process dies mid-stream, the next launch marks the placeholder
  `stopped`.
- Plugin instructions are synced to Kotlin and appended to the system prompt for every
  request (`{{now}}` is filled in natively).
- Theme roles (Material 3) are CSS variables. `theme.js` fills them for *Black* and for
  *Material You* (tones read from `system_accent*` / `system_neutral*`); *System* uses the
  CSS defaults.

## Project layout

```
app/src/main/
├── AndroidManifest.xml
├── assets/web/
│   ├── index.html
│   ├── css/style.css                 Material 3 roles, shapes, motion
│   └── js/  bridge  app  chat  markdown  settings  connect
│            apikey  plugins  theme
├── kotlin/com/nexora/chat/
│   ├── NexoraApp.kt  MainActivity.kt
│   ├── bridge/NativeBridge.kt        JSON bridge, streaming pump, OAuth
│   ├── data/                         ChatRepository, SecureKeyStore, SettingsStore, db/ (Room)
│   ├── openrouter/                   OAuth (PKCE), model catalog, free-model policy
│   ├── plugin/PluginFetcher.kt       page download and text extraction
│   ├── provider/                     AiProvider, OpenAiStyleProvider, Anthropic, Gemini,
│   │                                 ProviderRegistry, Http, Sse
│   ├── theme/DynamicColors.kt
│   └── util/                         AppError, HttpErrors, Logger
└── res/                              themes, colors, icon, network security config
docs/PLUGINS.md   docs/screenshots/   CHANGELOG.md
```

## Adding a provider

For a server that speaks the OpenAI chat-completions protocol, subclass the shared
implementation:

```kotlin
class GroqProvider : OpenAiStyleProvider(
    id = ID,
    displayName = "Groq",
    defaultBaseUrl = "https://api.groq.com/openai/v1",
    defaultModel = "llama-3.3-70b-versatile"
) {
    companion object { const val ID = "groq" }
}
```

For any other protocol implement `AiProvider` (`streamChat`, `testConnection`, optionally
`listModels`) and emit plain text deltas from a `Flow<String>` built on `sseFlow(...)`.
Honour cancellation (Stop cancels the collector), throw `AppError` for anything the
person should see, and never log the key. Then register it in `ProviderRegistry`:

```kotlin
private val providers = listOf(
    OpenAiCompatProvider(), OpenRouterProvider(), AnthropicProvider(), GeminiProvider(),
    GroqProvider()            // <- here
).associateBy { it.id }
```

Add model hints for the new id to `MODEL_HINTS` in `assets/web/js/settings.js`. The
provider list, key storage, validation and streaming are generic.

## Errors

| Situation | Code | What the person sees |
| --- | --- | --- |
| No key stored | `auth` | "No API key saved for …" and Settings opens |
| 401 / 403 | `auth` | "Authentication failed (401). Check your API key in Settings." |
| 404 | `not_found` | "Endpoint not found (404). Check the Base URL and the model name." |
| 429 | `rate_limit` | "Rate limit or quota reached (429). Wait a moment and try again." |
| 400 / 422 | `config` | "The provider rejected the request (400)." plus the provider's detail |
| 5xx | `server` | "The provider had a server error (500). Try again later." |
| Timeout | `timeout` | "The request timed out. Check your connection and try again." |
| DNS / connect / TLS | `network` | "Cannot reach the server…" / "The secure connection failed…" |

Failed replies keep their partial text and show an inline error with **Try again** and
**Settings**. Provider error bodies are trimmed to 300 characters.

## Troubleshooting

- **OpenRouter sign-in does not return to the app.** Tap **Open Nexora** on the result
  page, or paste the address of that page (or only the code) into the waiting dialog. If
  the system killed the app meanwhile, the attempt is kept for 15 minutes so pasting still
  works.
- **"Only https:// pages can be read."** `/read` refuses plain `http://`.
- **"The page has no readable text."** The content is produced by JavaScript, which
  `/read` does not run.
- **Debug APK will not install over another.** The two were signed with different debug
  keys. Uninstall first (this removes the app's data), or always build on the same machine.
- **Gradle says the license is not accepted.** Run `yes | sdkmanager --licenses`.

## Known limitations

- The whole conversation is sent on every request; there is no context trimming yet, so
  very long chats will hit the model's limit and cost more.
- Markdown has no tables, task lists or math, and no syntax highlighting.
- No image or file attachments, no voice input, no search inside the history.
- One reply streams at a time, and a reply stops if the app is closed.
- `security-crypto` is an alpha release that Google has deprecated; it should eventually
  give way to using the Android Keystore directly.

## Development

- Syntax-check the web assets: `node --check app/src/main/assets/web/js/*.js`.
- Room exports its schema to `app/schemas/`. Debug builds enable WebView remote debugging
  (`chrome://inspect`); release builds do not.
- Release history: [CHANGELOG.md](CHANGELOG.md).

## License

Apache License 2.0, see [LICENSE](LICENSE).
