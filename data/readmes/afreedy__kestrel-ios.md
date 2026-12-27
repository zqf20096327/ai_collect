<p align="center"><img src="Docs/Images/kestrel-logo.svg" alt="Kestrel logo" width="96" height="96"></p>

<h1 align="center">Kestrel</h1>

<p align="center">Say what you want done on your iPhone, iPad, Mac or Windows PC. Kestrel looks at the screen, then taps, clicks and types for you, using the AI you already pay for.</p>

<p align="center"><a href="#get-started"><b>Get started</b></a> · <a href="https://kestrel-lyart-ten.vercel.app">Website</a> · <a href="Docs/Planner.md">How it works</a> · <a href="Docs/Troubleshooting.md">Fix a problem</a> · <a href="PRIVACY.md">Privacy</a></p>

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/afreedy/kestrel-ios@media/kestrel-demo.mp4"><img width="100%" src="Docs/Images/demo.webp" alt="Watch the demo: Kestrel on a Mac, a Windows laptop, an iPhone and an iPad"></a>
  <br>
  <a href="https://cdn.jsdelivr.net/gh/afreedy/kestrel-ios@media/kestrel-demo.mp4"><b>Watch the demo</b></a> (2 min 10 s, with sound)
</p>

## Where it stands

**Early developer alpha.** The repo is named `kestrel-ios` because it began on the iPhone. It now holds all four apps, and they are all on `main`. There are no downloads yet, no TestFlight and no App Store version, so you build each one yourself. Expect rough edges.

| | Needs | Start a call | Tried so far |
| --- | --- | --- | --- |
| **iPhone** | iOS 27, and an Apple Silicon Mac with Xcode 27.3 to build | Action button, Control Center or the app | The oldest of the four. Used on a real iPhone, planning through a Mac |
| **iPad** | iPadOS 27, and the same Mac to build | Control Center or the app | The same app as on iPhone. Used on a real iPad |
| **Mac** | Apple Silicon, macOS 26 | Control + Option + K | Newer. Used on a real Mac |
| **Windows** | Windows 11 on x64 | Ctrl + Alt + K | The newest. Used on one laptop, mostly with Codex |


## What it does

- **Works on the device in front of you.** Kestrel sees the screen and uses it the way you would. On iPhone and iPad it needs no cable after setup.
- **Uses the AI you have.** Claude Code, Codex or Antigravity on every platform, with the iPhone and iPad reaching them through your Mac. They can also use a ChatGPT plan, an API key or your own server.
- **Keeps your voice on the device.** Speech becomes text there. The AI gets your words and pictures of the screen.
- **Plans several steps at once.** The app does each step and checks it, and asks the AI again only when the screen isn't what the plan expected.
- **Does simple things by itself.** On iPhone, iPad and Mac, common commands such as opening an app or scrolling can run without asking the AI.
- **Remembers workflows on iPhone, iPad and Mac.** Kestrel can replay an exact request and reuse verified steps in Clock and Settings when you ask for something new. With Shared memory on, your iPhone and iPad learn from each other.
- **Listens while it works.** Say “wait”, “continue” or “stop” at any time.
- **Remembers what you tell it, on all your Apple devices.** Mention something on your iPhone and ask about it on your Mac or iPad, in any words. Turn on **Shared memory** in Kestrel Settings on the Mac. See [Shared memory](Docs/Planner.md#shared-memory).

Try “Play a cooking video on YouTube”, “Make a checklist for the beach” or “Draw a house”.

<p align="center">
  <img width="23%" src="Docs/Images/guest.webp" alt="First screen on iPhone: Your iPhone, by voice, with a Pair this iPhone button">
  <img width="23%" src="Docs/Images/ready.webp" alt="Ready to talk: a kestrel hovering over a meadow above a Talk button">
  <img width="23%" src="Docs/Images/question.webp" alt="Kestrel asking which of two free restaurant tables to book">
  <img width="23%" src="Docs/Images/providers.webp" alt="Your AI page listing ChatGPT plan, Your Mac, API keys and other servers">
</p>

## Get started

### iPhone and iPad

You need an Apple Silicon Mac with Xcode 27.3 and an iPhone or iPad on iOS / iPadOS 27 or later. The [setup guide](Docs/Setup.md) covers every step, including free Apple accounts.

```bash
git clone https://github.com/afreedy/kestrel-ios.git
cd kestrel-ios
brew install xcodegen node rustup
export PATH="$(brew --prefix rustup)/bin:$HOME/.cargo/bin:$PATH"
rustup toolchain install 1.95.0
rustup target add --toolchain 1.95.0 aarch64-apple-ios

# Build, sign and install. The guide shows how to find both values.
FLIGHT_FETCH_LOCKED=1 TEAM=<team id> DEVICE=<device id> bash Tools/personal.sh

# Let the iPhone use Claude Code, Codex or Antigravity on this Mac.
node Bridge/mac.mjs --copy
```

Then open Kestrel, tap **Pair this iPhone**, and paste the link under **Settings → Your AI → Your Mac**.

### Mac

You need an Apple Silicon Mac on macOS 26 or later, Xcode, [Node.js](https://nodejs.org), and Claude Code, Codex or Antigravity signed in.

```bash
git clone https://github.com/afreedy/kestrel-ios.git
cd kestrel-ios
bash Mac/Tools/bundle.sh
open Mac/build/Kestrel.app
```

Allow the four permissions it asks for, then press **Control + Option + K**. More in [Kestrel on a Mac](Docs/Mac.md).

### Windows

Build the zip on a Mac or Linux with the .NET 10 SDK. On Windows the script needs a Unix-style shell with `zip`.

```bash
git clone https://github.com/afreedy/kestrel-ios.git
cd kestrel-ios
Windows/build.sh    # makes build/Kestrel-Windows.zip
```

Copy the zip to the PC, unzip it, right-click `Install.ps1` and choose **Run with PowerShell**. The PC needs Node.js 20 or newer and Codex, Claude Code or Antigravity's command line signed in. Then press **Ctrl + Alt + K**. More in [Kestrel on Windows](Windows/README.md).

### Or ask your agent

For the iPhone or iPad app, paste this into Claude Code, Codex or another agent on your Mac.

```text
Set up Kestrel on my iPhone using
https://github.com/afreedy/kestrel-ios/blob/main/Docs/Setup.md
Stop and tell me when something needs my hands on the phone.
```

## Choose your AI

On a Mac or PC, Kestrel uses Claude Code, Codex or Antigravity as signed in on that computer. On iPhone and iPad you can choose:

| Service | What it uses | What you need |
| --- | --- | --- |
| Your Mac | Claude Code, Codex or Antigravity, as signed in there | The [bridge](Docs/Planner.md#the-bridge) running on your Mac |
| ChatGPT plan | Your subscription | Sign in from the app |
| OpenAI, Claude, Gemini, OpenRouter | Your API account | An API key |
| Other server | Your own hardware | An address that speaks OpenAI's chat completions, such as Ollama or LM Studio |

The Mac route is the one we've used on real devices. Your Mac can also be reached [from any network](Docs/Planner.md#from-anywhere).

## Before you use it

- **Your AI sees the whole screen during a call**, notifications included. Keep passwords, codes and private chats off it.
- **It doesn't ask before it acts.** If you ask it to send, delete or buy something, it does so without a second confirmation. It can also pick the wrong target, so stay with it and say “stop” if it goes wrong.
- **Some things are off limits.** On Mac and Windows it doesn't type into password fields. On Windows it can't control apps that run as administrator or the secure permission screen.
- **On iPhone and iPad it uses a local VPN** to reach the phone's own developer services. The system runs one VPN at a time, so yours may be replaced during a call. [Keep your own](Docs/Troubleshooting.md#keep-your-own-vpn).
- **On an iPhone with cellular alone**, iOS needs Airplane Mode for a moment when a call starts.

Read [Privacy](PRIVACY.md) and [Security](SECURITY.md) for the details.

## Documentation

| Page | For |
| --- | --- |
| [Setup](Docs/Setup.md) | Building, installing, pairing and connecting your AI |
| [Troubleshooting](Docs/Troubleshooting.md) | Every code the app shows, such as MD-31 |
| [Control Center and Action button](Docs/ControlCenter.md) | Starting without opening the app |
| [Planner and Mac bridge](Docs/Planner.md) | How requests are planned, checked and sent |
| [Architecture](Docs/Architecture.md) | Pairing, the local route, capture and input |
| [Kestrel on a Mac](Docs/Mac.md) | Building and using the Mac app |
| [Kestrel on Windows](Windows/README.md) | Installing, using and building the Windows app |
| [Development](Docs/Development.md) | Tests, releases and working on the code |

## What's in the repo

| Folder | Holds |
| --- | --- |
| `iOS` | The iPhone and iPad app |
| `Mac` | The Mac app, which shares some files with the iPhone app |
| `Windows` | The native Windows app |
| `Bridge` | The link to Claude Code, Codex and Antigravity |
| `Tests` | Tests for the iPhone and iPad app. Mac and Windows keep theirs in their own folders |
| `Docs`, `Design`, `Tools` | Guides, artwork, and build scripts |

The [Kestrel MCP tool](https://github.com/afreedy/kestrel) is something else. It lets an agent on your Mac use an iPhone over USB or Wi-Fi.

Want to help? Start with [Contributing](CONTRIBUTING.md) and [Development](Docs/Development.md).

## License

[Apache License 2.0](LICENSE). See [NOTICE](NOTICE) for third-party notices. The bird is from [American Kestrel](https://commons.wikimedia.org/wiki/File:American_Kestrel_(32312986168).jpg) by Andy Reago & Chrissy McClarren, [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/), cut out and animated.

An independent project, unaffiliated with Apple, OpenAI, Anthropic or Google.
