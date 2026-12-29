<div align="center">

<img src="assets/fluffy-cloud.gif" width="132" alt="Scold, an animated cloud">

# Scold

**Get more done on Windows by just saying it.**<br>
A free, open-source AI agent that works in your apps, browser and files while you watch.

[![Download for Windows](docs/media/download.svg)](https://github.com/realahmad07/Scold/releases/latest/download/Scold-Setup.exe)
[![Latest release](https://img.shields.io/github/v/release/realahmad07/Scold?style=for-the-badge&label=Latest%20release&labelColor=2b2440&color=6c4ce5)](https://github.com/realahmad07/Scold/releases/latest)
[![GitHub stars](https://img.shields.io/github/stars/realahmad07/Scold?style=for-the-badge&logo=github&label=Star&labelColor=2b2440&color=6c4ce5)](https://github.com/realahmad07/Scold)

[![Tests](https://github.com/realahmad07/Scold/actions/workflows/ci.yml/badge.svg)](https://github.com/realahmad07/Scold/actions/workflows/ci.yml)
[![Windows checks](https://github.com/realahmad07/Scold/actions/workflows/windows-ci.yml/badge.svg)](https://github.com/realahmad07/Scold/actions/workflows/windows-ci.yml)
[![MIT license](https://img.shields.io/badge/license-MIT-2ea44f)](LICENSE)

[Website](https://realahmad07.github.io/Scold/) · [Install](#install) · [Features](#features) · [Safety](#you-stay-in-control) · [User guide](docs/user-guide.md) · [Benchmarks](benchmarks/README.md)

<img src="docs/media/demo.gif" width="860" alt="Scold on Windows: it asks for a name and an API key, sorts a messy desktop into folders, then opens Notepad and writes a shopping list">

<sub>Recorded on Windows. The app, files and windows are real; the AI's answers were prepared for the recording. Shown at 1.5× speed.</sub>

</div>

## What it saves you from

| Instead of… | Just say… |
| --- | --- |
| Dragging files into folders | “Tidy up my desktop” |
| Opening an app, then typing it all out | “Open Notepad and write a shopping list” |
| Building a sheet from nothing | “Make a weekly budget spreadsheet” |
| Clicking through search results | “Search the web for the weather this weekend” |
| Hunting through Settings | “Turn on dark mode” |

## Features

### Work

- **Uses your apps.** Works in Windows apps, your browser, and Word, Excel and PowerPoint.
- **Follows the screen.** Notices a dialog, an error or a finished page [as it happens](docs/general-windows.md#following-the-screen), and checks each step against what the app really shows.
- **Takes corrections while it works.** Type or say “pause”, “undo that”, “skip this” or “let me do it”. It remembers where it was, even after a restart.
- **Searches with sense.** Puts the best match first, leaves out advertisements, and can open the right page for you.
- **Helps with assignments.** Reads your Google Classroom work, does it with you in Word, an app or an Ubuntu [virtual machine](docs/classroom-and-virtual-machines.md), and leaves a draft to check. It always asks before handing in. *New: tried on a practice class page, not yet on a live Classroom account.*
- **Attends meetings.** Joins Google Meet, Teams or Zoom as your assistant, takes notes and passes decisions to you. Say “catch me up”, “tell them I’m late” or “any questions for me” [while it is there](docs/meeting-assistant.md#commands-during-a-meeting). *Tested in a practice meeting, not yet in a live Meet, Teams or Zoom call. The Meeting window shows what has worked on your PC.*
- **Connects.** Gmail, Calendar, Drive, Outlook, Teams, Slack, Notion and Dropbox, plus [MCP](docs/mcp.md) for Claude Code, Codex and Cursor.

### Voice

- **Starts while you are still talking.** Say “open Notepad and write a list” and Notepad opens before you finish. Change your mind mid-sentence (“open Word… no, Excel”) and it closes Word again. [How it stays safe](docs/user-guide.md#start-while-you-are-talking).
- **Listens and talks.** Press the cloud and speak. You can interrupt it at any time. “Volume down”, “next song” or “remind me in an hour to call Ali” run [at once](docs/workflows.md#quick-voice-commands).
- **A voice and a personality you choose.** Natural voices, speaking speed, and styles from focused to sarcastic.

### Your PC

- **Runs your PC.** Arranges and closes windows, sets the volume, brightness and dark mode, opens the right Settings page, and tells you the battery level. Right-click a document and choose [Ask Scold](docs/workflows.md#scold-in-windows).
- **Tidies your desktop.** Sorts loose files into folders by what belongs together. One click puts everything back.
- **Frees up space.** Finds leftovers, duplicates and large files, and removes only what you tick.
- **Warns you in time.** Scold Guard spots a missing attachment, a fake sign-in page, or remote control while your bank is open. It works without AI.

### Your AI, your limits

- **Works with your key.** Gemini, Groq, OpenAI, Anthropic, OpenRouter, or a model on your own PC: Scold finds Ollama and LM Studio by itself.
- **Makes free limits last.** With Gemini and Groq keys, everyday requests start with a light model and hard tasks with a stronger one. When one runs out, [the next continues](docs/user-guide.md#several-keys-automatic-switching).

## More demos

| Talk to it | Send it to a meeting |
| :---: | :---: |
| <img src="docs/media/voice.gif" alt="Scold hears two spoken requests, sets a timer and writes a list in Notepad"> | <img src="docs/media/meeting.gif" alt="Scold joins a practice call, answers a question, passes on a budget decision and writes notes"> |
| [Video with sound](docs/site/voice.mp4) | [Video with sound](docs/site/meeting.mp4) |
| **Search the web** | **Do a Linux lab in Ubuntu** |
| <img src="docs/media/browser.gif" alt="Scold searches the web and reads the height of the Eiffel Tower from Wikipedia"> | <img src="docs/media/classroom.gif" alt="Scold reads an assignment, runs the commands in an Ubuntu virtual machine and writes a draft"> |
| [Video](docs/site/browser.mp4) | [Video](docs/site/classroom.mp4) |

<sub>The app, windows, web search and Ubuntu machine are real, and a computer voice speaks for the people. The speech recognition and AI answers were prepared for the recordings. The meeting is a practice call on one PC, and a practice class page stands in for Google Classroom. Shown faster than real time.</sub>

## Screenshots

| Say your name | Add a key | Start talking |
| :---: | :---: | :---: |
| <img src="docs/media/name.png" alt="Scold asks what to call you"> | <img src="docs/media/key.png" alt="Scold asks for an AI key"> | <img src="docs/media/home.png" alt="Scold's home screen with suggestions"> |

## Install

1. [Download Scold-Setup.exe](https://github.com/realahmad07/Scold/releases/latest/download/Scold-Setup.exe) and run it. Windows 10 or 11, 64-bit. The installer is not signed yet, so Windows may warn you: choose **More info**, then **Run anyway**.
2. Type your name.
3. Paste an AI key. [Gemini](https://aistudio.google.com/apikey) and [Groq](https://console.groq.com/keys) offer free keys with limits.

Then press the cloud and try one of these:

> “Tidy up my desktop”<br>
> “Open Notepad and write a shopping list”<br>
> “Search the web for the weather this weekend”<br>
> “Make a weekly budget spreadsheet”

[More examples](docs/user-guide.md#more-task-examples) · [Something not working?](docs/user-guide.md#setup-and-troubleshooting)

## You stay in control

- **It asks first** before sending, deleting or paying.
- **Esc twice stops everything**, in any app.
- **It never types** passwords, card numbers or codes, and password managers are hidden from it.
- **Stored on your PC.** Your chats and keys stay there, and Scold has no server of its own. Requests, and screenshots when a task needs them, go to the AI service you choose. See [privacy](docs/privacy.md).

AI makes mistakes. Check anything important.

## How it works

```mermaid
flowchart LR
  A[You speak or type] --> B[Plan]
  B --> C{Risky?}
  C -- yes --> D[Ask you]
  C -- no --> E[Act: app controls, files, browser or pointer]
  D --> E
  E --> F[See what changed]
  F -- not done or something came up --> B
  F -- looks done --> G[Check the result]
  G -- no --> B
  G -- yes --> H[Tell you]
  I[You step in at any time] -.-> E
```

The Windows checks run the same steps in a classic, a WPF and an Electron app on every change. With Gemini 3.5 Flash-Lite, Scold 0.4.7 finished 26 of 27 test tasks on a pretend computer. Those tasks also guided fixes, so they are not an unseen test. [Method and results](benchmarks/README.md).

## Build from source

Needs Node.js 22 or newer.

```bash
git clone https://github.com/realahmad07/Scold.git
cd Scold
npm install
npm start
```

Run `npm test` for the tests and `npm run dist:win` for the installer. Mac and Linux run as previews without desktop control.

## Documentation

[User guide](docs/user-guide.md) · [Keys and models](docs/providers-and-keys.md) · [Meetings](docs/meeting-assistant.md) · [Scold Guard](docs/scold-guard.md) · [Tidying](docs/tidy-and-clean-up.md) · [MCP](docs/mcp.md) · [Plugins](docs/plugin-sdk.md) · [Architecture](docs/architecture.md) · [Development](docs/development.md) · [Comparison with other agents](docs/competitive-review.md)

## Contributing

[Issues](https://github.com/realahmad07/Scold/issues) and [pull requests](https://github.com/realahmad07/Scold/pulls) are welcome. The [repository map](docs/repository-map.md) shows where things are. If Scold saves you time, a star helps others find it.

## License

[MIT](LICENSE). The cloud artwork has [its own terms](docs/artwork.md).
