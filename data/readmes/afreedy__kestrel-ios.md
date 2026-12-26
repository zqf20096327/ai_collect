<p align="center"><img src="Docs/Images/kestrel-logo.svg" alt="Kestrel logo" width="96" height="96"></p>

<h1 align="center">Kestrel for iPhone &amp; iPad</h1>

<p align="center">Say what you want. Kestrel taps, swipes, types and switches apps on your iPhone or iPad, using the AI you already pay for.</p>

<p align="center"><a href="Docs/Setup.md"><b>Set up</b></a> · <a href="https://kestrel-lyart-ten.vercel.app">Website</a> · <a href="Docs/Planner.md">How it works</a> · <a href="Docs/Troubleshooting.md">Fix a problem</a> · <a href="PRIVACY.md">Privacy</a></p>

<p align="center">
  <img width="23%" src="Docs/Images/guest.webp" alt="First screen: Your iPhone, by voice, with a Pair this iPhone button">
  <img width="23%" src="Docs/Images/ready.webp" alt="Ready to talk: a kestrel hovering over a meadow above a Talk button">
  <img width="23%" src="Docs/Images/question.webp" alt="Kestrel asking which of two free restaurant tables to book">
  <img width="23%" src="Docs/Images/providers.webp" alt="Your AI page listing ChatGPT plan, Your Mac, API keys and other servers">
</p>

**Early developer alpha.** You build it yourself with Xcode. There is no TestFlight or App Store version. Expect rough edges.

## What it does

- **Runs on your iPhone or iPad.** The app sees the screen and sends taps to the same device, in portrait or landscape on iPad. No cable or test runner is needed after setup.
- **Uses the AI you have.** Claude Code, Codex or Antigravity on your Mac, a ChatGPT plan, an API key, or your own server.
- **Keeps your voice on the phone.** Speech becomes text on the iPhone. The AI gets your words and pictures of the screen.
- **Plans several steps at once.** The app does each step and checks it, and asks the AI again only when the screen isn't what the plan expected.
- **Starts from anywhere.** Use the Action button, Control Center or the app. The kestrel in the Dynamic Island hovers while it listens and dives while it works.

Try “Play a cooking video on YouTube”, “Find a coffee shop open near me” or “Multiply 47 by 29 in Calculator”. Say “wait”, “continue” or “stop” at any time.

## Quick start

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

### Or ask your agent

Paste this into Claude Code, Codex or another agent on your Mac.

```text
Set up Kestrel on my iPhone using
https://github.com/afreedy/kestrel-ios/blob/main/Docs/Setup.md
Stop and tell me when something needs my hands on the phone.
```

## Choose your AI

| Service | What it uses | What you need |
| --- | --- | --- |
| Your Mac | Claude Code, Codex or Antigravity, as signed in there | The [bridge](Docs/Planner.md#the-bridge) running on your Mac |
| ChatGPT plan | Your subscription | Sign in from the app |
| OpenAI, Claude, Gemini, OpenRouter | Your API account | An API key |
| Other server | Your own hardware | An address that speaks OpenAI's chat completions, such as Ollama or LM Studio |

The Mac route is the one we've used on a real iPhone. ChatGPT sign-in and API keys have passed offline tests only. Your Mac can also be reached [from any network](Docs/Planner.md#from-anywhere).

## Before you use it

- **Your AI sees the whole screen during a call**, notifications included. Keep passwords, codes and private chats off it.
- **It doesn't ask before it acts.** If you ask it to send, delete or buy something, it does so without a second confirmation. It can also pick the wrong target, so stay with it and say “stop” if it goes wrong.
- **It uses a local VPN** to reach the phone's own developer services. iOS runs one VPN at a time, so yours may be replaced during a call. [Keep your own](Docs/Troubleshooting.md#keep-your-own-vpn).
- **On cellular alone**, iOS needs Airplane Mode for a moment when a call starts.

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
| [Development](Docs/Development.md) | Tests, releases and working on the code |

## On a Mac

The same kestrel can work your Mac: press Control + Option + K and say what you want. It is newer than the iPhone app. See [Kestrel on a Mac](Docs/Mac.md).

The [Kestrel MCP tool](https://github.com/afreedy/kestrel) is something else. It lets an agent on your Mac use an iPhone over USB or Wi-Fi.

## License

[Apache License 2.0](LICENSE). See [NOTICE](NOTICE) for third-party notices. The bird is from [American Kestrel](https://commons.wikimedia.org/wiki/File:American_Kestrel_(32312986168).jpg) by Andy Reago & Chrissy McClarren, [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/), cut out and animated.

An independent project, unaffiliated with Apple, OpenAI, Anthropic or Google.
