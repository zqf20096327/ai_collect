<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="asset/github/readme-header-dark.svg">
  <img src="asset/github/readme-header-light.svg" width="520" alt="SightPilot">
</picture>

**An open-source Windows desktop assistant. Tell it what to do by voice or text, and change your mind at any time.**

Works with DeepSeek and other vision models that offer an OpenAI-compatible API, using your own key.
Speech recognition runs locally. No dedicated GPU needed.

[![version](https://img.shields.io/github/v/release/Thomasff/SightPilot?label=version)](https://github.com/Thomasff/SightPilot/releases/latest)
![platform](https://img.shields.io/badge/platform-Windows%2011-0078D4)
![language](https://img.shields.io/badge/language-C%23-512BD4)
![license](https://img.shields.io/badge/license-MIT-green)

**English** · [简体中文](README.zh-CN.md)

</div>

---

## Overview

SightPilot understands what is on the screen and can use the mouse and keyboard. Double-tap `Ctrl`, say or type what you need, and it starts working in the current app.

You can cut in while it works, or take over the mouse and keyboard yourself. It can also watch for something to happen and carry on when it does.

<div align="center">
  <img src="https://github.com/Thomasff/SightPilot/raw/assets/demo-email-en.gif" width="880" alt="While SightPilot writes an email, the user cuts in to change the day. It stops, applies the change, and asks before sending">
  <br><br>
  <img src="https://github.com/Thomasff/SightPilot/raw/assets/demo-install-en.gif" width="880" alt="SightPilot asks before installing an app, watches until the installation is finished, then opens the app">
  <br>
  <sub>Animated demos based on real recordings. Waiting is sped up.</sub>
</div>

## Features

- **Change your mind at any time** — Give a new instruction while it works. Outdated actions are dropped at once, and work continues from where it is.
- **Watches and waits** — Carries on when an installation finishes, a reply arrives or an error appears. The screen is watched locally, so most waits use no tokens.
- **Stays out of the way** — Pauses when you use the mouse or keyboard, and doesn't steal focus after you switch to another window.
- **Voice and text** — Type, hold to talk, or keep it always listening. Switch whenever you like.
- **Safeguards and custom rules** — Asks before sending, deleting or installing. For messages, it shows the recipient and the full text. You can add rules for specific buttons or shortcuts. They are checked by local code before every click and key press, not left to the model.
- **Learns as it goes** — Notes what worked and uses it next time. Preferences and routine workflows are saved once you approve them.
- **On-screen marks** — Circles things on the screen and adds a note, to explain an app or show where to click.
- **File work in the background** — Reads and writes Word, PDF and other files without using the mouse or keyboard.
- **Edits open Office files** — Applies bulk changes directly to the Excel or PowerPoint file you have open, with no cell-by-cell clicking.

## Quick start

1. You need a Windows 11 PC and a model API key. [DeepSeek](https://platform.deepseek.com/api_keys) is recommended.
2. Download the installer (about 80 MB) from [Releases](https://github.com/Thomasff/SightPilot/releases), and enter your key when the app first starts.
3. Follow the quick tour to download the speech model (about 700 MB, skip it if you only type) and complete a sample task in Calculator.

The installer is not code-signed. If Windows says it protected your PC, choose **More info**, then **Run anyway**. PCs with Smart App Control turned on block it outright and are not supported yet.

| Action | How |
| --- | --- |
| Open the bar, or change your mind | Double-tap `Ctrl` |
| Hold to talk | Hold the right `Ctrl`, or double-tap `Ctrl` and hold the second tap |
| Always listening | Click the microphone on the left of the bar |
| Stop the task | Press `Esc` twice, or say “stop” |

Usage is billed by your model provider. A simple Office task costs about CN¥0.01 to 0.03 (less than half a US cent), estimated at DeepSeek's December 2026 prices.

## Screenshots

<div align="center">
  <img src="https://github.com/Thomasff/SightPilot/raw/assets/screenshots-en.png" width="880" alt="Four screenshots: the Page number button circled in a document app, the record of a task, rules and tips for Excel, and token usage over seven days">
  <br>
  <sub>On-screen marks, chats, memory and rules, and usage. All content is sample data.</sub>
</div>

## What you can ask

| Task | Example |
| --- | --- |
| Watch a job | “I'm going to bed. Keep an eye on this agent, and use a reset when it runs out of quota. Keep the PC awake.” |
| Wait for an installation | “Open it when it's installed, and tell me if there's an error.” |
| Chat | “Tell Alex the meeting has moved to three.” |
| Learn an app | “Show me how to add page numbers. I'll click.” |
| Slides | “Align these three boxes and make the title dark blue.” |
| Spreadsheets | “Total this by department and make a bar chart.” Then, while it works: “Only the top five.” |
| Files | “Turn the main points of this PDF into a Word document.” |

## Privacy and safety

- **Sent to the model provider**: screenshots, text from windows, transcribed speech, the content of files it reads, and command output. This happens only during a task, during background work, or while always listening is on. Some time after a task, its text record may be sent once more, to note what is worth remembering.
- **Password fields**: never read, and blacked out in screenshots. You enter passwords yourself.
- **Stored on your PC**: chats, memory, settings, action logs and your encrypted key. Recordings are not uploaded, and screenshots are not saved.
- **Needs your OK**: sending, deleting, installing, shutting down, high-risk commands, and access to files outside trusted folders.
- **Reverting**: originals of directly edited files are kept for 30 days. Files changed by a command can't always be restored.

Risky actions are recognized mainly by button names and keys, so icon buttons without a name and default buttons in dialogs may be missed. Commands run under your Windows account, without a sandbox.

## Known limitations

- For safety, it can't control apps that run as administrator.
- Confirmation before a click depends on recognizing the button's text. Send, delete and pay buttons are recognized in Chinese, English, Japanese, Korean, German, French, Spanish, Portuguese and Russian; close, install and similar buttons only in Chinese and English. For other languages, add your own rule, such as “Ask me before clicking Installieren”.
- Drawing apps, games and similar interfaces have no readable text, so it has to rely on screenshots. This is slower, and clicks may miss.
- “Stop” may not be heard while the PC is playing sound through its speakers. Use `Esc` instead.
- To leave it watching the screen unattended for a long time, turn off automatic sleep first.

## Compared with Skydive

| | SightPilot | Skydive |
| --- | --- | --- |
| Cost | Pay for model usage, which can be cheaper | ChatGPT Pro or Business Premium subscription |
| Model | Your choice | OpenAI |
| Screen input | Text from controls, screenshots when needed | Video stream |
| Voice input | Transcribed locally | Audio goes straight to the model |
| Source code | Open | Closed |

Information about Skydive comes from the [official documentation](https://learn.chatgpt.com/docs/features/skydive), as of December 25, 2026.

## Measurements

| Item | Result |
| --- | --- |
| Web tasks with a change midway | 107 of 108 correct, median reaction to the change about 1.1 s |
| Random interruptions | 12,158 simulated orders of events, 0 outdated actions carried out |
| 16 tasks in a drawing app | About half the time and tokens of the same model working step by step from screenshots |
| Local speech recognition | Text about 0.7 s after speech ends (median), CPU only |
| Core startup | 0.08 to 0.14 s |

Measured with `deepseek-flash` on an i7-14650HX and RTX 4060 Laptop. Tasks were in Chinese.

## Building from source

You need the .NET 10 SDK and Node.js. `parts.ps1` downloads the text recognition models and llama.cpp.

```powershell
powershell -ExecutionPolicy Bypass -File app/parts.ps1
npm --prefix app/web ci
npm --prefix app/web run build
dotnet run --project app/src/Shell
```

To make the installer, you also need the C++ tools of Visual Studio and Inno Setup 7. Run `app/pack.ps1`.

## License

SightPilot is released under the [MIT License](LICENSE). For the third-party software and models in the installer, see the [third-party notices](app/licenses/THIRD-PARTY-NOTICES.txt).

Speech recognition uses [Qwen3-ASR](https://github.com/QwenLM/Qwen3-ASR), [llama.cpp](https://github.com/ggml-org/llama.cpp), [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) and [Silero VAD](https://github.com/snakers4/silero-vad). Text recognition uses [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) and [RapidOCR](https://github.com/RapidAI/RapidOCR).
