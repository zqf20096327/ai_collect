<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/logo-dark.svg">
  <img src="docs/images/logo-light.svg" alt="Yardcat" width="320">
</picture>

**An AI app for Windows, Mac and Linux. Run models on your own computer, on your own server, or in the cloud.**

![Release](https://img.shields.io/badge/release-V1.19.0-brightgreen)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Mac%20%7C%20Linux-blue)
![.NET](https://img.shields.io/badge/.NET-10-purple)
![License](https://img.shields.io/badge/license-MIT-green)

### [⬇ Download Yardcat](https://github.com/YoMosa2009/Yardcat/releases/latest)

Formerly Axiom · Free with local models or your own key · Open source (MIT) · Windows 10/11, macOS 14 or later, Linux

The installers are not code-signed, so Windows and macOS may show a warning the first time. It is expected: see [what to click](#getting-started) and [how to check your download](#signing-and-checking-your-download).

[Getting started](#getting-started) · [Changelog](CHANGELOG.md) · [Privacy](PRIVACY.md) · [Terms](TERMS.md) · [Feedback](#feedback)

![Yardcat Workplace: an agent run with its steps and file changes](docs/images/workplace.png)

</div>

---

## Why Yardcat

- **Native, not a web wrapper.** C# on .NET 10 (WPF on Windows, Avalonia on Mac and Linux), with no
  Electron.
- **One app on three systems.** They share one codebase and are released together. The few
  differences are listed under [Getting started](#getting-started).
- **Your model, your choice.** Use a local GGUF model, your own OpenAI-compatible server, or the
  cloud. Some features need a model that can see images or call tools.
- **Fits small models.** Yardcat checks the model you load and gives small ones shorter prompts and
  fewer tools.
- **Your data stays with you.** Chats, keys and models are stored on your computer. What you send to
  a cloud model, your own server or a connected tool goes there. Anonymous diagnostics are on until
  you switch them off in Settings (see [PRIVACY.md](PRIVACY.md)).

## Three ways to run a model

| | Runs on | You need |
|---|---|---|
| **Local** | Your GPU or CPU (llama.cpp) | A GGUF model; the first-run guide can download one that fits |
| **Hybrid Local** | Your own server | Any OpenAI-compatible endpoint |
| **Cloud** | Yardcat Cloud or OpenRouter | A Yardcat Cloud subscription ($9/month; free trial spots are offered on [yardcat.app/yard](https://yardcat.app/yard/) from time to time), or your own OpenRouter key |

## What's inside

### Chat

One conversation with every tool: attachments with previews, web search, Python that runs locked in, a
calculator, Skills and Plugins, and Persona notes that tell the model about you. Type
`@ProjectCanvas` to see an answer as a live HTML, SVG or Markdown page beside the chat.

![Chat: a reply with a formatted table, and the composer with Skills, Plugins, effort and web search](docs/images/chat.png)

### Workplace

An agent for work that takes more than one step. It plans, uses tools, checks its own result, and
asks you one short question when something unclear would change the outcome.

- **Works in your folder:** it runs commands and edits files in a folder you pick, following its
  `AGENTS.md` or `CLAUDE.md`. Approve each change (Manual) or let it run (Auto).
- **Easy to undo:** every run lists its file changes with one-click **Undo**, and **Rewind** takes
  you back to before any of your messages, even after a restart.
- **Review:** open a run's changes, comment on any line, and the agent fixes them.
- **Build checks:** in Auto mode it runs your project's own build or type check before finishing.
- **Goals:** type `/goal` and a bigger task, and it works over several runs until it is done or
  needs you.
- **Talk while it works:** change the task or ask a question mid-run without stopping it.
- **Remote Control:** click **Remote Control**, scan the code with your phone, and follow the work,
  answer questions and approve steps from its browser. Your phone must be in the same network. It is
  off until you turn it on.
- **Background browser:** it reads and clicks web pages in a hidden browser, away from your own
  browser and logins. Buttons that look like they buy, delete or submit always ask first. On a Mac or
  Linux it needs Chrome, Chromium, Edge or Brave installed.
- **`@ComputerUse`:** it drives your desktop with a vision model and checks that each action landed.

### Everywhere

- **Your own MCP servers:** add them in Settings › Connectors to give Chat and the agent more tools,
  with cloud models and with local models that can call tools. A server that asks for a sign-in opens
  it in your browser. Yardcat asks before such a tool runs; one that says it only reads is asked about
  once, and again if it changes.
- **Skills:** reusable procedures you attach once. Some answer in chat; others make a finished
  slide deck, print-ready PDF or charted report.
- **Effort:** pick Light to Ultra per message. Higher levels think longer and use more tool rounds.
- **Reply as context:** right-click an AI reply, or select part of it and press Ctrl+Shift+L, to
  attach it to your next message.
- **Themes and shortcuts:** switch themes in Settings › General. Ctrl+N starts a chat, Ctrl+K
  searches chats, and Ctrl+/ lists every shortcut.

<img src="docs/images/skills.png" alt="Skills panel: built-in Skills to attach, and Create custom Skill" width="360">

## What code and commands can reach

The model can run code and commands on your computer. This is how far they get. They **can use the
network** on all three systems.

| | Windows | Mac and Linux |
|---|---|---|
| **Python and Java in Chat** | Run locked in. They can use their own run folder, not your files. Windows and program files can be read. Java runs only if the lock can read your JDK. | Run in a sandbox. They can use their own run folder, not your home folder. System files can be read. |
| **Agent commands in Workplace** | Can change the project folder, its temporary folder and a package cache. They **can read** whatever your account can read. | Run in a sandbox with the project folder, a temporary folder and a cache. System files and some developer tool folders in your home folder can be read. |

- When a command needs to go outside the project, Yardcat asks you first. If you say yes, or give a
  project access to the whole computer, these limits are wider or gone.
- Windows cannot lock agent commands into a folder that holds more than one project (your user
  folder, a whole drive) or that is on a network drive or a drive without Windows file permissions.
  Commands there run with your rights, so Yardcat asks before the first one.
- On Linux the sandbox needs kernel 6.2 or newer and `/usr/bin/unshare`. Without it, code from Chat
  does not run.
- A sandbox lowers the risk. It is not a guarantee.

## Models you can pick

| Name in Yardcat | What it runs | Good for |
|---|---|---|
| **DeepSeek 4.1F-1017** | DeepSeek V4.1 Flash 1017, through Yardcat Cloud or your own OpenRouter key | Long context, coding, images |
| **Edios 1.5** | Google Gemma 4 26B A4B (free) | General chat, documents, images |
| **Hepha 2.5 Coder** | NVIDIA Nemotron 3.5 Super VL (free) | Coding, images |
| **Your Endpoint** | The model on your own server | Hybrid Local |

- In the app, DeepSeek 4.1F-1017 on your own OpenRouter key is marked **(your key)**.
- Your Endpoint appears under the name of the model your server runs.
- Workplace starts on Nemotron 3.5 Super VL, the same free model as Hepha 2.5 Coder. A run uses the
  one model you picked for every step, with no silent fallback.
- Yardcat Cloud sends each request to the cheapest healthy provider at fp8 precision or better. Your
  3-hour and weekly usage is on the Usage page.

---

## Getting started

Download the file for your computer from the
[latest release](https://github.com/YoMosa2009/Yardcat/releases/latest):

| Your computer | File |
|---|---|
| Windows 10 or 11 (64-bit) | `Yardcat-Setup-…-win-x64.exe` |
| Mac with an Apple chip (M1 or later) | `Yardcat-Setup-…-osx-arm64.dmg` |
| Mac with an Intel processor | `Yardcat-Setup-…-osx-x64.dmg` |
| Linux, 64-bit Intel or AMD | `Yardcat-Setup-…-linux-x64.run` |
| Alpine Linux | `Yardcat-Setup-…-linux-musl-x64.run` |

### Windows

1. Run **`Yardcat-Setup-…-win-x64.exe`**. It installs
   for your account only, with no admin prompt. (Or download the `…-clean.zip`, extract the whole
   folder and run `Yardcat.exe`.)
2. Windows may show **"Windows protected your PC"**, because the Windows files are not code-signed
   (see [Signing and checking your download](#signing-and-checking-your-download)). Click **More info**, then **Run anyway**.

### Mac

1. Open the `.dmg` and drag **Yardcat** onto **Applications**.
2. Open Yardcat. macOS says it was not opened, because the app is not notarized by Apple. Choose **Done**.
3. Open **System Settings › Privacy & Security**, scroll down to the line about Yardcat, choose
   **Open Anyway** and confirm. You need to do this once.

### Linux

Run the file in a terminal, without `sudo`:

```bash
sh Yardcat-Setup-*-linux-x64.run
```

- Yardcat is then in your app menu. The same command with `--remove` removes it and keeps your chats
  and settings.
- Showing chats and pages needs WebKitGTK 4.1, which most desktops have or offer as a package.
- The agent's commands run in a sandbox. Ubuntu 23.10 and later block that until you allow it once;
  Yardcat shows you the command. Alpine needs the package `util-linux-misc`.

### First start

1. The first-run guide asks how you want to run AI: on this computer, with Yardcat Cloud, with free
   cloud models, or with your own server. For a local model it checks your hardware and downloads
   one that fits.

   <img src="docs/images/welcome.png" alt="First-run guide: choose to run AI on this computer, with Yardcat Cloud, free cloud models or your own server" width="560">

   <img src="docs/images/first-run.png" alt="Picking a local model: hardware check and the models that fit this PC" width="560">

2. Open **Chat**, or head to **Workplace**.

**Updates:** Yardcat looks for a new version when it starts and every few hours while it is open. A
failed check is tried again later. Nothing is downloaded or installed until you press the button. A
file without a checksum is refused. You
can also check in Settings › General. Where a release has a small update package, only that is
downloaded; otherwise the full package. Your chats, settings and models are kept. Your
data lives in its own folder, never in the install folder, so every new install starts empty:
`%LOCALAPPDATA%\Axiom` on Windows, `~/Library/Application Support/Axiom` on a Mac and
`~/.local/share/Axiom` on Linux.

**Requirements:** Windows 10 or 11 (64-bit), macOS 14 or later, or a 64-bit Linux desktop; 4 GB RAM
(16 GB recommended for local models). A graphics card makes local models faster: NVIDIA, AMD or
Intel on Windows and Linux, and Apple chips on a Mac.

**Not the same on every system yet:** Google and Todoist plugins on Mac and Linux need your own app
ID, and Yardcat shows the steps. On Linux, `@ComputerUse` works with X11, GNOME and KDE Plasma, not
with other Wayland desktops. Python comes with the app on all three; Java needs a JDK you install.

### Signing and checking your download

No release file is signed with a paid or Apple-issued certificate:

- **Windows:** the app and the setup file are not code-signed.
- **Mac:** the app has only a local ("ad-hoc") signature. It is not signed with an Apple developer
  certificate and not notarized.
- **Linux:** the files are not signed.

So Windows and macOS warn you before the first start. The warning says who published the file is not
verified; it is not a virus scan result.

- GitHub builds and packages each release from the public source with the
  [Release workflow](.github/workflows/release.yml). Logs are on the
  [Actions](https://github.com/YoMosa2009/Yardcat/actions) page.
- The release page shows a SHA-256 digest for each file. `Get-FileHash` in PowerShell,
  `shasum -a 256` on a Mac or `sha256sum` on Linux should print the same value.
- Installing needs no admin rights.
- Updates inside the app come from this repository's releases. Each download is checked against the
  size and SHA-256 digest that GitHub lists before it is installed.

---

## Feedback

- **In the app:** Settings › General › **Send feedback** (adds your app version and recent error
  lines; never your chats, files or keys).
- **On GitHub:** [open an issue](https://github.com/YoMosa2009/Yardcat/issues/new/choose). Issues are
  public, so leave out keys and personal files.
- **By email:** malxshrouds@gmail.com

## Contributing

Fork the repo, work on a branch and open a pull request; every change is reviewed before it is
merged. See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems privately as described in
[SECURITY.md](SECURITY.md).

## License

[MIT License](LICENSE), from V1.19.0 on: use, study, change and share Yardcat's source code for any purpose,
including commercial use, as long as you keep the copyright and license notice. Versions before V1.19.0 keep
the license they were published under (PolyForm Noncommercial 1.0.0 from V1.11.0, CC BY-NC-ND 4.0 before that).
Yardcat Cloud is a paid hosted service run by the author ([YoMosa2009](https://github.com/YoMosa2009));
the app itself is free to use and build on. See
[CONTRIBUTING.md](CONTRIBUTING.md#licensing-of-contributions) for how contributions are licensed.

### Branding

The MIT License applies only to the source code and its documentation. It does not grant any rights to Yardcat's
trademarks, branding or trade dress, including the Yardcat name, wordmark, cat logos and application icons. That
includes the artwork for them in this repository, whether it is an image file or drawn in code.

If you fork, redistribute or build on Yardcat's source code:

- **Use your own branding.** Replace the Yardcat name, wordmark, cat logos and application icons in any public fork,
  redistributed build, website, package or app store listing.
- **Be explicitly clear that your project is unofficial.** Do not use the Yardcat name, wordmark, logos or branding in
  your own projects without making it unmistakably clear that your project is unofficial and not affiliated with or
  endorsed by Yardcat or its author, Mosa.

A fork made only to send a pull request to this repository may stay as it is.

Using the Yardcat name, wordmark, logos or branding in a way that suggests official status or affiliation is trademark
infringement and unlawful. Any project indicating or implying that it is an official version of Yardcat when it is not
will be pursued to the full extent of the law. The same text is in [BRANDING.md](BRANDING.md).

<div align="center">

Built by [YoMosa2009](https://github.com/YoMosa2009) ·
[Yardcat AI](https://Yardcat.app/)

</div>
