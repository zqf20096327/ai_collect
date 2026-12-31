<div align="center">

<img src="build/icons/256x256.png" width="88" height="88" alt="">

# Uvi

**Open-source AI voice companion with a 3D avatar that lives on your desktop**

macOS · Windows · Linux

![TypeScript 5.9](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Electron 39](https://img.shields.io/badge/Electron-39-47848F?style=flat-square&logo=electron&logoColor=white)
[![Hugging Face — OpenANI-1 ONNX](https://img.shields.io/badge/Hugging%20Face-OpenANI--1%20ONNX-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/eldaruma/OpenANI-1-ONNX)
[![MIT License](https://img.shields.io/badge/license-MIT-3FB950?style=flat-square)](LICENSE.txt)

[**Download Uvi**](https://uviapp.ai/en/#download) · [User guide](https://docs.uviapp.ai/en) · [Quick start](#quick-start) · [Run from source](#install) · [Developers](#project-guide)

</div>

Uvi is a personal AI companion you can chat with by voice or text. You can shape
its personality, ask it to remember things for next time and connect it to
services you already use, like Google Calendar and Spotify. Run AI models
locally, use your own API keys for cloud services or combine the two.

<p align="center">
  <img src=".github/images/companion-demo.webp" width="832" alt="Uvi speaks and gestures beside the main window. The window minimizes, and Uvi is dragged to the center of the desktop and flashes a peace sign.">
</p>

## Highlights

- **Voice and text.** Turn on the microphone to talk hands-free.
  Follow replies in subtitles or a separate chat window.
- **Your own avatar.** Import a VRM model. Uvi syncs lip movements to speech,
  and [OpenANI-1](#openani-weights) generates gestures from the audio.
  Both run on your computer.
- **Profiles and memory.** Give each companion its own instructions, memory,
  conversation history and voice. Review what it remembers in **Character**.
- **Your choice of providers.** Mix local and cloud models for speech recognition,
  conversation and speech synthesis. You can change each one independently.
- **Skills and tools.** Add a skill, schedule a task or connect an MCP server.
  Review **Settings → Security** before granting access to files.

## Quick start

1. Open **Modules → Setup assistant**. Choose **Minimal** for text chat or
   **Recommended** to set up voice as well. Cloud providers may require an API
   key and charge for usage.
2. On **Home**, type a message or turn on the microphone and start talking.
   In the default **ALWAYS** mode, Uvi listens continuously while the microphone is on.
3. Select **Run Companion** to move the avatar onto your desktop. Closing the
   main window keeps Uvi running in the system tray. Choose **Quit** to exit.

### Home controls

To switch to push-to-talk (**PTT**), click **ALWAYS** next to the microphone.
Hold the talk button while speaking. You can also hold <kbd>Space</kbd> when
the text field is out of focus. Uvi remembers your listening mode and starts
with the microphone off.

<p align="center">
  <img src=".github/images/home.webp" width="740" alt="Uvi Home with the microphone and chat input at the bottom and Run Companion at the top right">
</p>

### Documentation for AI agents

Start with [llms.txt](https://docs.uviapp.ai/llms.txt) for an index of the user
guide or use [llms-full.txt](https://docs.uviapp.ai/llms-full.txt) for the full
guide in one file. Both are in English. For a single page in your language,
use its [Markdown URL](https://docs.uviapp.ai/en/ai-llms), such as the
[Uvi overview](https://docs.uviapp.ai/en/llms.mdx/content.md).

## Install

To run Uvi from source, install **Node.js 24.x** (minimum **24.18.0**) and
**npm**. You’ll also need **Swift** on macOS or **Go 1.26 or newer** on
Windows and Linux.

**Already using Uvi?** The development build can open your existing profile,
start its connectors and run the scheduler. Use a separate OS account to
isolate a development session.

Run these commands from the project root.

```sh
npm ci
npm run dev
```

The avatar should appear on Home. You can install, run, test and build Uvi
without a `.env` file or provider keys.
Follow the [quick start](#quick-start) to connect a model and begin chatting.

### Optional build settings

Usage statistics and automatic updates are off by default in builds from source.
To enable either feature, copy [`.env.example`](.env.example) to `.env` in the
project root and configure it before building.

- Set `UVI_UPDATE_FEED_URL` to the HTTPS base URL of your own update server. The
  packager appends `/mac/g1`, `/win/g1` or `/linux/g1`. Leave it empty to keep
  automatic updates off.
- GA4 requires both `GA4_MEASUREMENT_ID` and `GA4_API_SECRET`. Anyone with the
  built app can extract these values. Configure AI provider keys in **Modules**.

### Platform requirements and workspace paths

Node.js 24.18.0 fixes a [ZIP extraction bug](https://github.com/nodejs/node/issues/63487)
that can leave Electron partially installed even when `npm ci` succeeds.
We built and ran Uvi on macOS x64 with Node.js 24.24.0.

Building `uvi-window-list` also requires a compiler for the target platform.

| Platform | Required tools | Check |
| --- | --- | --- |
| macOS | Xcode or Command Line Tools with Swift | `xcrun swiftc --version` |
| Windows | Go 1.26 or newer on your PATH | `go version` |
| Linux | Go 1.26 or newer on your PATH and access to the [X11 module](native/companion-seat/x11/go.mod) dependencies or a populated module cache | `go version` |

We recommend the [latest Go 1.27 patch release](https://go.dev/dl/) for Windows
and Linux builds, including cross-compilation from macOS. We verified both
helpers with Go 1.26.12 and 1.27.5. The desktop installer includes the helper.

The [build script](build/seat-helper.cjs) uses the local compiler with
`GOTOOLCHAIN=local` and `CGO_ENABLED=0`. To cache the X11 dependencies ahead
of time, run `go -C native/companion-seat/x11 mod download`.

The root `postinstall` prepares Electron dependencies, installs the
[nested MCP package](resources/mcp-stdio/package.json) from its lockfile with
scripts disabled, and checks the weights. Disabling the root `postinstall`
skips all three steps.

The usual workspace paths are `~/Library/Application Support/Uvi/workspace/` on
macOS, `%APPDATA%\Uvi\workspace\` on Windows and `~/.config/Uvi/workspace/` on Linux.
On Windows and Linux, starting Uvi again may bring an existing window to the
front. Choose **Quit** from the tray menu before switching builds.

### Animation packs

In official builds, you can ask your companion to wave (**Uvi Motions**) or
dance (**Uvi Dances**). We exclude both packs from the public repository
because the licenses for some third-party clips restrict how we can share
them outside the app.

You can build and run Uvi without either pack.

### OpenANI weights

Uvi generates body motion locally with [OpenANI-1](https://huggingface.co/howdeploy/OpenANI-1)
from [OpenANImates](https://github.com/howdeploy/OpenANImates).
Our ONNX export is on Hugging Face at
[eldaruma/OpenANI-1-ONNX](https://huggingface.co/eldaruma/OpenANI-1-ONNX).

During `npm ci`, the [installer](scripts/ensure-openani.cjs) automatically
downloads `body.onnx` and `decoder.onnx` (about 100 MB total) from the
[pinned revision](src/main/openani/release.json). It verifies each file’s size
and SHA-256 checksum and reuses valid local copies.

#### Local weights and download issues

To skip the download, copy the full `models/body.onnx` and `models/decoder.onnx`
files from the same revision into `resources/openani/` before running `npm ci`.
Check that you have the actual models instead of Git LFS pointers.

Run `node scripts/ensure-openani.cjs --check` to verify the graphs offline.
Use `npm run models:install` to download missing or damaged files.
The installer and [model loader](src/main/openani/model.ts) both verify the manifest.

Keep the manifest and data tables in `resources/openani/` byte-for-byte intact.
Git ignores the graphs. In development, `UVI_OPENANI_DIR` overrides the model
directory for the gesture process. The installer and packager still use
`resources/openani/`.

## Project guide

For a map of the codebase and a walkthrough of a conversation, see
[Architecture](#architecture).

### Tests and builds

Run the [project scripts](package.json) from the repository root.

```sh
npm run typecheck
npm run lint
npm test
npm run build
```

After setup, the tests run offline without launching Electron or reading your profile.
Use development mode for UI checks and a packaged build to verify what ships to users.

#### Test coverage and manual checks

| Command | What it checks |
| --- | --- |
| `npm run typecheck` | Separate TypeScript projects for main and preload, the renderer and the tests |
| `npm run lint` | [ESLint rules](eslint.config.mjs) with a local cache |
| `npm test` | Speech, animation and models without launching Electron or reading a profile |

[Speech tests](tests/speech.test.ts) cover queues and synchronization.
[Animation tests](tests/animation.test.ts) cover body and facial animation layers.
[Model tests](tests/models.test.ts) need both graphs. The repair test uses a
temporary copy and a simulated download, leaving the installed weights intact.

Check UI changes on Home and in any secondary window that shares the component.
For audio changes, stop a reply halfway through and start the next turn. For
settings, check that values survive a restart and a profile switch.

#### Packaging for macOS, Windows and Linux

| Command | Output |
| --- | --- |
| `npm run build` | Type checking and a JavaScript build in `out/` |
| `npm start` | Preview of the built app |
| `npm run build:unpack` | Unpacked app in `dist/` |
| `npm run build:win` | Windows installer |
| `npm run build:mac` | Packages for the current macOS architecture |
| `npm run build:mac:unsigned` | Local packages for the current macOS architecture without signing or notarization |
| `npm run build:mac:all` | Packages for Intel and Apple Silicon and a shared update file |
| `npm run build:linux` | AppImage and deb packages |

Run the type check separately before packaging. Some platform scripts invoke the
bundler directly.

**macOS.** To test locally without an Apple certificate, run
`npm run build:mac:unsigned`. This disables signing, notarization and publishing
for this build only. The packages appear in `dist/`.

With `npm run build:mac`, the packager [searches your keychain for a signing certificate](https://www.electron.build/v26/docs/features/code-signing/code-signing-mac/).
It skips signing if it finds no suitable certificate. [Uvi’s configuration](electron-builder.yml)
enables notarization. Official releases require a **Developer ID Application**
certificate and Apple credentials for notarization.

**Windows.** Before building, clear any `CSC_*` environment variables left over
from macOS signing. The first Windows installer build downloads the
[Visual C++ v14 Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist)
from Microsoft. The [packaging hook](build/vc-redist.cjs) verifies the size and
SHA-256 of `build/VC_redist.x64.exe` on every build and reuses a valid copy.
The [installer](build/vc-redist.nsh) checks the native libraries needed by
ONNX Runtime before replacing Uvi. If they are missing or outdated, the Uvi
installer shows the Visual C++ installation step and runs the bundled runtime
installer silently. Windows may still ask for administrator approval.

- In development, the [build plugin](electron.vite.config.ts) warns if the
  window helper fails to compile. Packaging stops on that error. For Windows
  and Linux targets, the build checks the local Go version even when the helper
  is cached in `out/seat/`. Changing Go versions triggers a rebuild.
- The [Linux launcher](build/linux-launcher.sh) checks for X11 before Electron
  starts. It selects X11 when an X server is available, including through XWayland.
  An explicit selection takes precedence. Test the package using its desktop shortcut.
- The `beforePack` hook checks the weights offline. In the packaged app, check
  the `openani/` resource directory for both graphs, data files, `LICENSE` and `NOTICE`.
  [ONNX Runtime cleanup](build/prune-onnxruntime.cjs) removes unused binaries
  from `app.asar.unpacked`. For entries marked `unpacked`, verify the files on disk.

#### Decoding a release stack trace

1. Find the version on the `[logger] session start` line in
   `workspace/logs/main-YYYY-MM-DD.log`. In a separate working copy, check out
   the corresponding `v<version>` tag.
2. Use the same Node.js and npm versions as the release build. Run `npm ci` and
   `npm run build`. Hidden source maps appear alongside the JavaScript in `out/`.
   The packaged app excludes them.
3. Compare the hashes of the relevant JavaScript files with their counterparts in
   the release’s `app.asar`. If they differ, the line and column numbers are
   unreliable even when the tag matches.
4. For matching files, run `node scripts/decode-stack.mjs out error.log`.
   The [decoder](scripts/decode-stack.mjs) also accepts stdin. It leaves lines
   unchanged when a source map or column number is missing.

### Architecture

Electron’s main process manages the conversation. You can start by speaking in the
main window, type a follow-up in the separate chat window and hear the reply while
the avatar floats over your desktop. In all three cases, the main window (Home)
handles the microphone and audio playback.

#### Project map and startup

| Where to look | What it handles |
| --- | --- |
| [Main process](src/main/index.ts) | Profiles, windows, system tray, files, providers and background services |
| [IPC handlers](src/main/ipc/index.ts) | Commands from windows, input validation and state updates |
| [Preload](src/preload/index.ts) | Typed `window.electron…` methods available to the windows |
| [Renderer](src/renderer/src/main.tsx) | Window selection, interface language and animation setup |
| [Routes](src/renderer/src/router.tsx) and [state](src/renderer/src/store/) | Home, history, modules, profiles and settings |
| [Native helpers](native/companion-seat/) | Window geometry for seating the avatar and the X11 input region |
| [Resources](resources/) | Models, animation clips, starter skills and bundled MCP servers |

At startup, Uvi initializes [profiles](src/main/profiles/) before it registers
IPC handlers because the handlers read the active profile’s settings as they start.
All windows share a renderer entry point. The `mode` parameter selects the chat,
approval or companion window. Without it, Uvi opens the main window.

#### From speech to a reply

1. **Capture.** [VoiceInput](src/renderer/src/lib/cognitive/voice-input.ts)
   detects speech on the device. In continuous listening mode, transcription can
   start during a pause, before the client decides the speaker has finished.
   [AgentClient](src/renderer/src/lib/cognitive/agent-client.ts) passes the recording
   through the [window API](src/preload/api/agent.ts) to the [IPC handler](src/main/ipc/agent.ts).
2. **Recognition.** The [orchestrator](src/main/agent/orchestrator.ts) gets a
   transcript from the speech recognition provider. Optional speaker identification
   runs locally in parallel. Uvi checks the transcript for the wake word before
   adding the speaker’s name. Typed messages skip this step.
3. **Conversation.** [System 2](src/main/agent/loop.ts) calls the language model.
   The [system prompt](src/main/agent/config.ts) reflects the available tools,
   skills and character documents. A tool call may require
   [approval](src/main/agent/approval.ts). The model receives the tool result
   and continues its reply.
4. **Output.** Text streams into Home. With voice enabled, the
   [text chunker](src/main/agent/text-chunker.ts) splits the stream into phrases
   for [speech synthesis](src/main/ai/tts/). The
   [audio bus](src/renderer/src/lib/audio-bus.ts) plays the chunks in order.
   Chat and subtitles share the same text stream, so words can appear on screen
   before you hear them.

When debugging the end of a turn, distinguish two events. `speechEnd` means that
no more audio chunks will arrive. Home sends `playbackDone` when the playback
queue is empty. The `turnId` ties both events to the same turn. On cancellation,
the client stops playback immediately, increments `playEpoch` to discard late
chunks and asks the main process to cancel outstanding requests.

#### Avatar and windows

[System 1](src/renderer/src/lib/avatar-engine.ts) loads a VRM avatar and blends
breathing, blinking and idle poses with gestures, facial expressions and VRMA clips.
[Audio analysis](src/main/speech/) feeds two independent consumers.
[Speech formants](src/renderer/src/lib/lipsync/) drive lip movement, and
[OpenANI](src/main/openani/child.ts) generates body motion in a separate process.
Both follow the [playback clock](src/renderer/src/lib/speech-clock.ts).
Audio must start on time even when the next pose is still being computed.

- When changing an animation, check which layer writes to each bone and when it
  restores the base pose. Keep corrections that prevent hands from passing through
  the torso out of the model’s motion history.
- Zoom in the editor moves the camera. Scaling the skeleton would invalidate the
  spring bone lengths used to simulate hair and clothing.
- When you leave Home, the [avatar store](src/renderer/src/store/useAvatarStore.ts)
  pauses the engine and keeps the model loaded. Once the [companion window](src/renderer/src/pages/Companion/)
  starts successfully, Home disposes of its engine. The
  [animation receiver](src/renderer/src/lib/animation-receiver.ts) checks which
  window is visible and ready.
- The [separate chat window](src/renderer/src/lib/chat-window-link.ts) receives
  state updates from Home and sends commands back. Closing Home hides it in the
  system tray. To exit the app, choose **Quit** from the tray menu.

#### Profiles and history

[Workspace paths](src/main/paths.ts) start at `userData/workspace/`.
The [registry](src/main/profiles/registry.ts) tracks the active profile ID.
The [settings store](src/main/store.ts) routes profile settings to
`profiles/<id>/config.json` and shared settings to the top-level `config.json`.

Each profile gets its own `AGENTS.md`, `USER.md` and `MEMORY.md` from the
[character templates](src/main/context/templates.ts). The first two go into
the prompt. The model reads long-term memory through the `recall` tool. The
developer instructions at the repository root are separate from these documents.

[Sessions](src/main/sessions/) live in the profile directory. The history list
reads only `.meta.json` files. Opening a conversation reads its `.jsonl` log.
The [write queue](src/renderer/src/store/useSessionStore.ts) preserves message
order. Before [switching profiles](src/main/ipc/profiles.ts), wait for the
current turn to finish and pending history writes to complete. The main process
closes secondary windows, switches profiles, refreshes the context and connections,
and reloads Home.

#### Adding a setting, tool or provider

**Settings.** Decide whether a setting is shared or belongs to a profile. For a
profile setting, update `ProfileSettings` and `PROFILE_KEYS`. For a new IPC domain,
register handlers in the [main process](src/main/ipc/index.ts), add an
[API wrapper](src/preload/api/), expose it through [preload](src/preload/index.ts)
and declare its type on [Window](src/preload/index.d.ts). Test with two profiles
and with no saved value.

**Tools.** Start with the [built-in tool catalog](src/main/agent/tools/native/index.ts).
Check the risk level and [availability rules](src/main/agent/tools/registry.ts).
The tools offered to the model and the instructions in the system prompt must follow
the same rules. Add the tool description to the settings translations. External
tools go through the [MCP manager](src/main/mcp/manager.ts).

**Providers.** Check the [types and options](src/main/modules/types.ts),
[storage](src/main/modules/index.ts), [adapters](src/main/ai/),
[model loop](src/main/agent/loop.ts) and [forms](src/renderer/src/pages/Modules/).
Test both an unconfigured provider and a disabled module.

## License and credits

Uvi’s original code and documentation are licensed under the [MIT License](LICENSE.txt)
unless a file or directory specifies other terms.

Uvi’s MIT license does not cover the Uvi name, logos, icons, character artwork,
avatar files, screenshots, animation clips or model weights.
See the [branding guidelines](brand/BRANDING.md) for forks, local builds and reviews.

Uvi dedicates the idle animations [Uvi-WeightShift.vrma](resources/animations/idle/Uvi-WeightShift.vrma)
and [Uvi-WristGlance-v3.vrma](resources/animations/idle/Uvi-WristGlance-v3.vrma)
to the public domain under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).

Third-party components retain their own licenses. See the [third-party notices](build/third-party-notices.txt).
The OpenANI-1 model and inference code are licensed under
[Apache 2.0](resources/openani/LICENSE). See the [OpenANI-1 notice](resources/openani/NOTICE) for attribution.
