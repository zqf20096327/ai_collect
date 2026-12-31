<p align="center">
  <img src="apps/hamnava-desktop/public/pet/states.png" alt="Hamnava's pet: idle, listening, thinking, working and speaking" width="720">
</p>

<h1 align="center">Hamnava</h1>

<p align="center"><em>ہمنوا, "hum-na-vaa": Urdu for a companion who sings along with you.</em></p>

<p align="center">
  A small desktop pet that sees your screen, answers out loud, draws on what you're looking at, and can do the task for you.
</p>

<p align="center">
  <a href="https://github.com/rebalhassan/hamnava/releases/latest">Download for Windows and macOS</a> ·
  <a href="#build-from-source">Build from source</a> ·
  <a href="CONTRIBUTING.md">Contribute</a>
</p>

<p align="center">
  <a href="https://youtu.be/M8Es1QBIv3M"><img src="https://i.ytimg.com/vi/M8Es1QBIv3M/hqdefault.jpg" alt="Watch the demo on YouTube" width="480"></a><br>
  <a href="https://youtu.be/M8Es1QBIv3M">Watch the demo</a>
</p>

Hold a key, ask "where do I change the export format?", and let go. Hamnava looks at your screen and circles the button. Ask how a jet engine works and it builds a 3D model you can turn around. Ask it to do something and it uses your mouse and keyboard, checking with you before the steps that matter.

You choose the model: local through Ollama, or a cloud provider with your own API key. Answers are spoken through ElevenLabs, so you need a voice key too, or starter credits.

> [!NOTE]
> Hamnava is early software (0.2). It works best on Windows. Expect rough edges, and watch it while it drives.

## What it does

- **Answers about your screen.** Hold the talk key, circle something if you like, and speak. The answer can be drawn right on top of the app you're in.
- **Draws explanations.** A canvas for 2D diagrams and 3D scenes, built part by part while you watch.
- **Does tasks.** Clicks, types, opens apps, reads and writes files in folders you allow, and searches the web. It can hand work to up to four background agents.
- **Types what you say.** Dictation into any text field, transcribed on your machine (Windows).
- **Remembers.** Facts go into an encrypted database on your computer that you can read, edit and wipe.
- **Connects to tools.** Add any local [MCP server](docs/agent-and-mcp.md). Connectors for Notion, Fusion and Anki are [still being tested](docs/connectors-verification.md).

## Get started

1. Download Hamnava from the [latest release](https://github.com/rebalhassan/hamnava/releases/latest). The builds aren't signed with a paid certificate yet, so your system will warn you:
   - **Windows:** open the `setup.exe`, choose **More info**, then **Run anyway**.
   - **macOS:** open the `.dmg` and drag Hamnava to Applications. Open it once, then go to **System Settings → Privacy & Security** and choose **Open Anyway**.
2. Open **Settings → Model** and pick a provider.
3. Open **Settings → Voice output**, add an ElevenLabs API key and accept the notice.
4. Hold **Alt+C** (**Option+C** on a Mac), ask something, and let go.

The model that turns your speech into text downloads by itself the first time you open Hamnava: 386 MB on Windows, 60 MB on macOS and Linux. The welcome card in Settings shows its progress, and you can cancel it there. On a metered Windows connection, Hamnava asks first. You can type until it's ready.

To try it without any keys, sign in under **Settings → Model** and turn on starter credits. That stores your email; see the [privacy policy](PRIVACY.md).

| | Windows | macOS | Linux |
|---|---|---|---|
| Talk about your screen (hold) | `Alt+C` | `Option+C` | `Super+Shift+S` |
| Open chat | `Alt+A` | `Option+Space` | `Super+Space` |
| Take back control | `Ctrl+Alt+X` | `Ctrl+Option+X` | `Ctrl+Alt+X` |
| Dictate (hold, once enabled) | `Ctrl+Alt+D` | not available | not available |

You can change these in Settings.

On Windows and macOS, other people in a meeting can't see Hamnava when you share your screen. To let them, turn on **Settings → Pet → Show Hamnava in meetings and recordings**. Permission prompts stay hidden.

### Models

| Provider | You need |
|---|---|
| Ollama | A local model. Pick one that accepts images for screen questions. |
| Anthropic | An API key |
| OpenAI-compatible | An API key and base URL |
| Custom API | Gemini and Z.ai presets, or [describe your own endpoint](docs/custom-api.md) |

Agent mode needs a model that supports tool calls.

### Voice

Hamnava answers out loud and does not show its answers as text on screen, so voice output needs to be set up. It uses ElevenLabs, with your own key or starter credits. Past conversations are under **Settings → Conversations**.

## Platforms

| Platform | State |
|---|---|
| Windows 10 and 11 | Main platform. Installers and automatic updates. |
| macOS 13+, Apple silicon | Download available. Dictation is not. |
| Linux, KDE and GNOME on Wayland | Experimental, from source only. The automated tests pass, but it has not been tried on a real desktop for months. GNOME uses a [bundled extension](docs/notes/gnome-wayland.md). |
| Linux, X11 | Not supported yet. |

## Safety and privacy

Hamnava can act on your computer, so here is what stands between a model and your mouse.

- **A policy decides, not the model.** Every action is checked against [a fixed set of rules](crates/hamnava-agent/policy.toml). Clicking, typing, opening apps, and editing, moving or deleting files ask first by default. Looking, reading, and writing new files in allowed folders do not.
- **Some things are always refused**, such as typing into a password prompt or a system permission window.
- **You can stop it at any time** with the take-back-control key. On platforms where Hamnava can follow the pointer, moving the mouse pauses it.
- **No shell.** The agent has no tool for running commands. MCP servers you add are ordinary programs with your permissions, so add only ones you trust.
- **Speech is transcribed locally.** Recordings and screenshots are held in memory and not written to disk.
- **Keys live in your system keychain**, never in the config file.

- **Conversations are saved on your computer as ordinary files**, not encrypted. Delete them under **Settings → Conversations**.

What leaves your computer:

- Your prompt, any screenshot and any recalled memories go to the model provider you picked. With Ollama they stay on your machine.
- The text of every spoken answer goes to ElevenLabs, even when the model runs on your machine.
- Web searches go to Tavily, and pages are fetched from the sites involved. Connectors and MCP servers get what the model sends them.
- With starter credits, all of this passes through Hamnava's own server on its way to Anthropic, ElevenLabs and Tavily. The server keeps your email, balance and usage counts, not your prompts, screenshots or answers.

Release builds send anonymous usage and error reports to PostHog, never your text. They are on by default. Turn them off under **Settings → Privacy**. Builds you make yourself send nothing unless you set a key. [Everything that is sent](docs/telemetry.md) is listed.

The [privacy policy](PRIVACY.md) says what is stored if you sign in, and how to have it deleted. Read [the threat model](docs/threat-model.md) for the details and known gaps, and [SECURITY.md](SECURITY.md) to report a problem.

Hamnava has not had an outside security audit. AI models make mistakes, so check what it is about to do before you approve it.

## Build from source

You need:

- Rust (stable) and Node.js 22
- [Tauri's prerequisites](https://v2.tauri.app/start/prerequisites/) for your system
- CMake, a C++ compiler and libclang, for the speech models
- **Windows:** a native Perl such as Strawberry Perl, and ONNX Runtime. [The audio guide](crates/hamnava-audio/README.md#windows-onnx-runtime-selection) explains `ORT_LIB_LOCATION`.
- **Linux:** the packages listed in [ci.yml](.github/workflows/ci.yml)

```sh
git clone https://github.com/rebalhassan/hamnava.git
cd hamnava/apps/hamnava-desktop
npm ci
npm run tauri -- dev
```

The first build compiles the speech engines and takes a while.

## How it's put together

A Rust workspace does the work. The React windows only show it: they have no network access.

| Path | What's there |
|---|---|
| `apps/hamnava-desktop` | The Tauri app: windows, pet, settings, canvas |
| `crates/hamnava-core` | The session: turns, configuration, connectors, sub-agents |
| `crates/hamnava-agent` | Agent loop, tools, policy and action ledger |
| `crates/hamnava-llm` | Model providers |
| `crates/hamnava-audio` | Speech to text, voice output, dictation |
| `crates/hamnava-vision` | Screen capture, in memory |
| `crates/hamnava-memory` | Encrypted memory |
| `crates/hamnava-tools` | Files, documents and web, limited to allowed folders |
| `crates/hamnava-mcp` | MCP client |
| `crates/hamnava-platform*` | Windows, macOS, Wayland and X11 |
| `supabase` | The optional starter-credits server |

More: [agent tools and MCP](docs/agent-and-mcp.md) · [custom APIs](docs/custom-api.md) · [architecture decisions](docs/adr) · [releasing](docs/releasing.md)

## Contributing

Bug reports and pull requests are welcome. Linux, macOS and unusual display setups need testing most. Start with [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

[Apache License 2.0](LICENSE). Third-party code in this repository keeps its own licence, listed in [NOTICE](NOTICE). Notices for the libraries inside the installers are attached to each release. Speech models are downloaded separately under their own terms.

Hamnava is an independent project. It is not affiliated with or endorsed by the companies whose products it works with.
