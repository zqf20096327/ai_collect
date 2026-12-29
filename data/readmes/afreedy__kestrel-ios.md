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

**Early developer alpha.** The repo is named `kestrel-ios` because it began on the iPhone. It now holds all four apps, and they are all on `main`. You can [download](https://github.com/afreedy/kestrel-ios/releases/latest) all of them or build them yourself. There is no TestFlight or App Store version. Expect rough edges.

| | Needs | Start a call | Tried so far |
| --- | --- | --- | --- |
| **iPhone** | iOS 27, and a Mac or Windows PC to install it | Action button, Control Center or the app | The oldest of the four. Used on a real iPhone, planning through a Mac |
| **iPad** | iPadOS 27, and a Mac or Windows PC to install it | Control Center or the app | The same app as on iPhone. Used on a real iPad |
| **Mac** | Apple Silicon, macOS 26 | Control + Option + K | Newer. Used on a real Mac |
| **Windows** | Windows 11 on x64 | Ctrl + Alt + K | The newest. Used on one laptop, mostly with Codex |


## What it does

- **Works on the device in front of you.** Kestrel sees the screen and uses it the way you would. On iPhone and iPad it needs no cable after setup.
- **Uses the AI you have.** Claude Code, Codex or Antigravity on every platform, with the iPhone and iPad reaching them through your Mac or Windows PC. They can also use a ChatGPT plan, an API key or your own server.
- **Keeps your voice on the device.** Speech becomes text there. The AI gets your words and pictures of the screen.
- **Plans several steps at once.** The app does each step and checks it, and asks the AI again only when the screen isn't what the plan expected.
- **Does simple things by itself.** On iPhone, iPad and Mac, common commands such as opening an app or scrolling can run without asking the AI.
- **Remembers workflows on iPhone, iPad and Mac.** Kestrel can replay an exact request and reuse verified steps in Clock and Settings when you ask for something new. With Shared memory on, your iPhone and iPad learn from each other.
- **Keeps itself up to date on Mac and Windows.** On iPhone and iPad it tells you when there is a new version.
- **Listens while it works.** Say “wait”, “continue” or “stop” at any time.
- **Remembers what you tell it, on all your devices.** Mention something on your iPhone and ask about it on your computer or iPad, in any words. It's off until you turn on **Shared memory** in Kestrel Settings on the computer. See [Shared memory](Docs/Planner.md#shared-memory).

Try “Play a cooking video on YouTube”, “Make a checklist for the beach” or “Draw a house”.

<p align="center">
  <img width="23%" src="Docs/Images/guest.webp" alt="First screen on iPhone: Your iPhone, by voice, with a Pair this iPhone button">
  <img width="23%" src="Docs/Images/ready.webp" alt="Ready to talk: a kestrel hovering over a meadow above a Talk button">
  <img width="23%" src="Docs/Images/question.webp" alt="Kestrel asking which of two free restaurant tables to book">
  <img width="23%" src="Docs/Images/providers.webp" alt="Your AI page listing ChatGPT plan, Your Mac, API keys and other servers">
</p>

## Get started

Everything is on the [releases page](https://github.com/afreedy/kestrel-ios/releases/latest). Start with the computer. That is where you sign in to your AI: a Claude plan through Claude Code, a ChatGPT plan through Codex, or a Google account through Antigravity. Your iPhone and iPad then use the same sign-in.

### 1. Mac or Windows

**Mac** (Apple Silicon, macOS 26 or later)

1. Download **Kestrel-Mac.dmg**, open it and drag Kestrel to Applications.
2. Open Kestrel. Apple hasn't checked this app, so macOS stops it once: open System Settings → Privacy & Security, scroll down and choose **Open Anyway**.
3. Allow the four permissions it asks for and choose **Sign in** next to at least one AI.
4. Press **Control + Option + K**.

**Windows** (Windows 11, x64)

1. Download **Kestrel-Windows.zip** and unzip it.
2. Right-click `Install.ps1` and choose **Run with PowerShell**. If SmartScreen stops Kestrel, choose **More info → Run anyway**.
3. Open Kestrel from the Start menu and choose **Sign in** next to at least one AI.
4. Press **Ctrl + Alt + K**.

More in [Kestrel on a Mac](Docs/Mac.md) and [Kestrel on Windows](Windows/README.md).

### 2. iPhone and iPad

You need iOS / iPadOS 27 or later, a cable and an Apple account. A free account works, but the app has to be installed again every 7 days, and it needs a free app called Clash Mi.

In Kestrel on your computer, open **Settings**, turn on **iPhone & iPad** and choose **Copy prompt**. Paste it into Claude Code or Codex. Your agent does what it can and tells you what to tap. Or paste this yourself:

```text
Install Kestrel on my iPhone or iPad from this computer. Follow
https://github.com/afreedy/kestrel-ios/blob/main/Docs/InstallWithAgent.md
exactly. Do every step you can yourself, and stop and tell me when something
needs my hands or my Apple account. Never ask me for my Apple password.
```

You can also [follow the same steps by hand](Docs/InstallWithAgent.md), or [build it with Xcode](Docs/Setup.md).

### 3. Connect them

In Kestrel on the computer, choose **Show code** under **iPhone & iPad** and scan it with the iPhone or iPad's camera. Each code works once, and you can remove a device there at any time.

For use away from home, turn on **Use it away from home** below the code and sign in to a free Tailscale account. See [From anywhere](Docs/Planner.md#from-anywhere).

Two extras for later: [start calls on cellular](Docs/CellularShortcut.md) and [share what Kestrel remembers](Docs/Planner.md#shared-memory) between your devices.

### Build it yourself

Each app builds from this repository: [iPhone and iPad](Docs/Setup.md), [Mac](Docs/Mac.md#build-it), [Windows](Windows/README.md#build-and-test).

## Choose your AI

On a Mac or PC, you sign in to Claude Code, Codex or Antigravity inside Kestrel, in setup or under **Settings → AI accounts**. Kestrel fetches the program from its maker if it isn't there, and doesn't use sign-ins you made elsewhere. On iPhone and iPad you can choose:

| Service | What it uses | What you need |
| --- | --- | --- |
| Your computer | The accounts signed in to Kestrel there. Nothing to sign in to on the device | Kestrel open on your Mac or PC, or the [bridge](Docs/Planner.md#the-bridge) on its own |
| ChatGPT plan | Your subscription | Sign in from the app |
| OpenAI, Claude, Gemini, OpenRouter | Your API account | An API key |
| Other server | Your own hardware | An address that speaks OpenAI's chat completions, such as Ollama or LM Studio |

The computer route is the one we've used on real devices, through a Mac and a Windows PC. Either can also be reached [from any network](Docs/Planner.md#from-anywhere).

## Before you use it

- **Your AI sees the whole screen during a call**, notifications included. Keep passwords, codes and private chats off it.
- **It doesn't ask before it acts.** If you ask it to send, delete or buy something, it does so without a second confirmation. It can also pick the wrong target, so stay with it and say “stop” if it goes wrong.
- **Some things are off limits.** On Mac and Windows it doesn't type into password fields. On Windows it can't control apps that run as administrator or the secure permission screen.
- **On iPhone and iPad it uses a local VPN** to reach the phone's own developer services. The system runs one VPN at a time, so yours may be replaced during a call. [Keep your own](Docs/Troubleshooting.md#keep-your-own-vpn).
- **On cellular alone**, iOS needs a brief Airplane Mode switch when a call starts. [A shortcut](Docs/CellularShortcut.md) can handle it.

Read [Privacy](PRIVACY.md) and [Security](SECURITY.md) for the details.

## Documentation

| Page | For |
| --- | --- |
| [Install on iPhone or iPad](Docs/InstallWithAgent.md) | Installing from a Mac or PC, with or without an agent |
| [Setup with Xcode](Docs/Setup.md) | Building, installing, pairing and connecting your AI |
| [Troubleshooting](Docs/Troubleshooting.md) | Every code the app shows, such as MD-31 |
| [Control Center and Action button](Docs/ControlCenter.md) | Starting without opening the app |
| [Start on cellular](Docs/CellularShortcut.md) | The shortcut for calls away from Wi-Fi |
| [Planner and Mac bridge](Docs/Planner.md) | How requests are planned, checked and sent |
| [Architecture](Docs/Architecture.md) | Pairing, the local route, capture and input |
| [Kestrel on a Mac](Docs/Mac.md) | Building and using the Mac app |
| [Kestrel on Windows](Windows/README.md) | Installing, using and building the Windows app |
| [iPhone and iPad with a Windows PC](Docs/Windows.md) | Installing the app from a PC and planning through it |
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
