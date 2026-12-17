<p align="center">
  <img src="assets/logo.svg" width="72" alt="Saydo logo">
</p>

<h1 align="center">Saydo</h1>

<p align="center">
  <b>Say it. It's done.</b><br>
  The open-source voice agent that uses your computer for you.<br>
  An open-source alternative to Skydive.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-0076de" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0076de" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/status-early%20preview-f5a524" alt="Early preview">
  <a href="https://github.com/ramgopal99/saydo/issues"><img src="https://img.shields.io/github/issues/ramgopal99/saydo?color=0076de" alt="Open issues"></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-welcome-22a06b" alt="Pull requests welcome"></a>
</p>

<p align="center">
  <img src="docs/images/banner.png" alt="Saydo: a small notch at the top of the screen and the Saydo dashboard">
</p>

Tell your computer what to do, by voice or by typing, in your own language. Saydo looks at the screen, makes a plan and clicks and types for you. It asks before anything risky.

It is free, it runs on your computer, and you bring your own AI: OpenAI, Claude, Gemini, Grok, OpenRouter, or a model on your own machine.

> **Early preview.** Saydo works, but it is young. Windows only for now, Mac comes next. See [Known issues](#known-issues) before you trust it with anything important.

## What it does

<p align="center">
  <img src="docs/images/notch.png" alt="The notch: type or talk, it asks before sending, and it shows where it will click">
</p>

- **A small notch, out of your way.** It sits on the edge of the screen. Point at it to type, or press <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>S</kbd> and talk. Drag it to the top, bottom, left or right, or hide it.
- **Three ways to work.** **Practice** shows the plan and clicks nothing (the default). **Show me** points at what you should click. **Do it** clicks and types for you.
- **Keeps listening.** Press the shortcut once and just keep talking. Press it again to stop. Say "stop" to stop a task.
- **Your language.** English by default, about 50 others in Settings, and Hinglish. Mix two languages if you like.
- **Everyday commands with no AI.** Open apps and sites, tabs, media keys, volume, brightness, windows, reminders, timers and quick maths run instantly and cost nothing.
- **Works with your tools.** Start a new Claude chat, a Claude Code or Codex session in VS Code or Cursor, and write prompts for them. It asks before it sends.

## Safety first

- It **asks before** it sends, deletes, pays, changes accounts, uses a terminal or clicks something it cannot identify. The AI cannot turn this off.
- It **never types in password fields**, and blacks them out in pictures before anything is sent.
- It **shares only the app in front**, unless you change that. You can hide apps completely, like your bank or your chats.
- Your **keys stay on your computer**, encrypted by Windows for your account.
- **Esc twice** stops it. Touching the mouse or keyboard pauses it.

The rules look at names and fields on the screen, so a button with a misleading name can fool them. Watch what it does.

## Get started

You need Windows 10 or 11 and [Node.js](https://nodejs.org) 22 or later.

```powershell
git clone https://github.com/ramgopal99/saydo.git
cd saydo
npm install
npm start
```

Then open **Settings**, pick your AI and paste its key. Or pick **This computer** to use Ollama or LM Studio. Voice works with OpenAI, Grok and OpenRouter.

There is no installer yet. That is one of the first things we want to add.

## Screenshots

| Dashboard | Settings |
| --- | --- |
| ![Home: a sky-blue task box, ready tasks and recent tasks](docs/images/dashboard.png) | ![Settings: pick your AI, key and model](docs/images/settings.png) |

![Pick a pointer style and where the notch sits](docs/images/pointer-notch.png)

## Things to say

| | Say or type |
| --- | --- |
| Apps and sites | "open Chrome", "open YouTube in Firefox", "google weather in Indore" |
| Tabs | "new tab", "close tab", "reopen tab", "go to tab 3", "private window" |
| Playing music and videos | "pause", "next song", "volume 40", "mute" |
| YouTube and VLC | "skip 30 seconds", "full screen", "captions", "faster", "next video" |
| Reminders | "remind me in 10 minutes to call Asha", "timer 5 minutes", "show my reminders" |
| Quick answers | "what time is it", "15% of 2400" |
| Computer | "brightness 60", "lock my computer", "again" |
| Windows | "minimize", "switch window", "move window to the left", "take a screenshot" |
| Pages | "scroll down", "go back", "zoom in", "undo" |
| Claude, Codex, editors | "new Claude session", "new Codex session in Cursor", "tell Claude to fix the login page" |

Anything else goes to the AI, like "play lofi music on YouTube" or "open the last PDF I downloaded".

## Known issues

Saydo is an early preview. These are the problems we know about. Each has an [issue](https://github.com/ramgopal99/saydo/issues) where you can help.

- **Scrolling.** "Scroll" now means one scroll, but when you ask it to *find* something on a long page it can still scroll more than needed.
- **Voice can mishear.** Short commands and app names get misheard ("scroll more" became "school more"). Long pauses can split one sentence into two.
- **Mixed languages.** If you speak Hindi with English set, pick Hinglish or add Hindi under "Also speak" for the best results.
- **Voice needs OpenAI, Grok or OpenRouter.** Claude, Gemini and local models can plan tasks, but they cannot hear voice yet.
- **Windows only.** The Mac helper is not written yet.
- **No installer.** You run it from source with Node.js.
- **Reminders need Saydo running.** A reminder missed while Saydo was closed shows when you open it again.
- **VLC needs a click first.** It only takes single-key shortcuts after you click on the picture.
- **Model names go stale.** The default model names in `src/shared/providers.ts` change often and need updating.
- **Safety rules read names on the screen.** A button with a misleading name can slip past them.
- **The notch on several screens** has not been tested much, and display scaling can put it a pixel off the edge.
- **The real-app test needs your hands off.** `npm run test:e2e` drives the real mouse and keyboard, and touching them makes it fail.

## How it works

1. Saydo's Windows helper reads the window in front: its buttons, fields and a picture, with passwords blacked out.
2. The AI you chose decides the next single step.
3. Saydo's safety rules check that step. Risky steps wait for you.
4. The helper clicks or types, then Saydo looks again. Simple commands skip the AI completely.

| Folder | What is in it |
| --- | --- |
| `src/main` | Task loop, AI planner, safety rules, instant commands |
| `src/renderer` | The notch, the pointer, the dashboard and settings |
| `src/shared` | Settings, AI companies, languages and types |
| `native/windows` | The C# helper that sees and controls Windows |
| `tests` | Rule tests and the real-app test |

To add a Mac version, write a helper that follows the `Computer` interface in `src/shared/types.ts`.

## Help build it

Saydo is MIT licensed and open to everyone. Good places to start:

- Try it and [report what goes wrong](https://github.com/ramgopal99/saydo/issues/new/choose).
- Pick an issue marked **good first issue** or **help wanted**.
- Add the risky words of your language to `src/main/risk-words.ts`.
- Help with the Mac helper or an installer.

Read [CONTRIBUTING.md](CONTRIBUTING.md) to set up and send a pull request. Found a security problem? Please read [SECURITY.md](SECURITY.md) instead of opening an issue.

```powershell
npm test           # rule and task loop tests
npm run typecheck  # types
npm run test:e2e   # the real app in a harmless test window (keep your hands off the mouse)
```

## License

[MIT](LICENSE). Free to use, change and share.
