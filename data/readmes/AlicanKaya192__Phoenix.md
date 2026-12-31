<p align="center"><img src="assets/phoenix-logo.svg" alt="Phoenix logo" width="128"></p>

<h1 align="center">Phoenix</h1>

<p align="center">A desktop program that answers to its name, uses your computer for you and brings your AI agents into one window.</p>

<p align="center">
  <strong>English</strong> · <a href="docs/readme/README.tr.md">Türkçe</a> · <a href="docs/readme/README.de.md">Deutsch</a> · <a href="docs/readme/README.fr.md">Français</a> · <a href="docs/readme/README.id.md">Bahasa Indonesia</a> ·
  <a href="docs/readme/README.ja.md">日本語</a> · <a href="docs/readme/README.ko.md">한국어</a> · <a href="docs/readme/README.pt-BR.md">Português (Brasil)</a> · <a href="docs/readme/README.ru.md">Русский</a> · <a href="docs/readme/README.zh.md">中文</a>
</p>

<p align="center"><a href="docs/video/phoenix.mp4"><img src="docs/images/video.webp" alt="Watch the introduction to Phoenix" width="820"></a></p>

You say “Phoenix, open VS Code and write a neural network from scratch”. Phoenix opens the program, writes the code, runs it and tells you when it is done. Meanwhile a small window at the top of the screen, the island, shows which step it is on.

You use the same program to write with Claude, Codex, Gemini and the models on your own computer. These are called agents: AI that answers questions and can also write files, run commands and use programs. The agents work with your account, on your computer. Phoenix sells no accounts and charges nothing.

To begin, [install Phoenix](#installation), connect one of your agents and write your first message. Once the voice models are installed, you can also turn on talking.

**Contents:** [Island and voice](#the-island-and-your-voice) · [Agents](#working-with-agents) · [Permissions](#permissions-and-security) · [Control room](#control-room-and-team) · [Vault](#vault) · [Phone](#phone) · [Automation](#automation) · [Developer tools](#developer-tools) · [Appearance](#appearance-and-shortcuts) · [Privacy](#privacy) · [Installation](#installation) · [Building](#building-from-source) · [Questions](#frequently-asked-questions)

## The island and your voice

![The island at the top edge of the screen shows the step the agent is on](docs/images/island.png)

The island is a small window at the top edge of the screen. Whatever program you are in, you see there what Phoenix is doing, and you talk to it there.

### How a request runs

1. **You call it.** The microphone waits only for the word “Phoenix”. When the island opens, it has heard you; you can say what you want in the same sentence.
2. **Phoenix does the work.** The agent opens the program it needs and looks at its window. There it clicks, types, drags or draws.
3. **The island shows the steps.** The current step is written in plain words. Rest the pointer on the island to see the steps and the number of the current one.
4. **You hear the result.** When the work is done, Phoenix says so in a short sentence. When it asks you something, you can answer without saying its name.

![Phoenix writing a neural network in VS Code, with the current step on the island](docs/images/computer.png)

### What you can say

| You say | What happens |
|---|---|
| “Phoenix, open VS Code and write a neural network from scratch” | It opens VS Code, writes the code, runs it and tells you when it is done |
| “Phoenix, open the calculator” | The program opens without asking an AI |
| “Phoenix, will it rain tomorrow?” | It tells you the weather in a few words; the first time, it asks for your city |
| “Phoenix, remind me to turn off the oven in twenty minutes” | It reminds you when the time is up |
| “Phoenix, set the volume to thirty percent” | It sets the volume of the computer |
| “Phoenix, take a screenshot” | It puts the picture in your Pictures folder |
| “Phoenix, how far are you?” | It tells you where the running work stands |
| “Phoenix, stop, make the house blue” | It drops the running work and turns to the new request |
| “Phoenix, open a new chat” | Your next request begins in a separate chat |
| “Phoenix, switch to Opus with low effort” | The chat goes on with that model; if you name no effort, it works at high effort |
| “Phoenix, have Claude write a calculator” | Claude does this one job in a chat of its own; you keep talking with the model you chose |
| “Phoenix, which model are you using?” | It tells you the model and its effort, and shows them on the island |
| “Phoenix, step back” | It leaves the screen; running work goes on |

You can ask for something else while work is running. If it is about that work, it is added to it. If it is not, Phoenix answers it separately and the first work does not stop. If you say its name while it is talking, it goes quiet and listens to you. Short commands for volume, brightness, music, time, battery, screen lock, folders and page scrolling are carried out without going to an AI.

When you call Phoenix, the island shows below “Listening” which model you are speaking with. A new chat begins with the one you chose last, here or in the main window. In the settings, under Island window, you can also fix the model and the effort it begins with. If the model you name belongs to another agent, the same chat goes on with that one. With your next message Phoenix gives it what was said until then; text that looks like a key or a password is hidden first, and thoughts and tool output are left out. A job you give to another model without switching is different: only that request goes to it, and where it refers to what you said before, your previous sentence as well.

### What it asks about

- For spoken requests, it waits for no permission to open programs, draw, write files or search the web. You can turn this setting off.
- It asks before it deletes, sends, downloads from the internet or installs a program. A “yes” or “no” is enough.
- Commands that delete data are confirmed by hand only; your voice is not enough for them.
- If you say “allow everything”, it stops asking in that chat. What cannot be undone is still asked. “Ask me again” brings the questions back.

### Settings and limits

Talking and using the computer come switched off. You turn on talking in Settings → Island window. For now, both work only on Windows.

- If a spoken request needs another program, Phoenix switches that setting on and tells you. If “Do what I say without asking” is off, it asks first.
- Terminals, system settings, password managers and Phoenix's own window are closed to agents. You can open each of them separately in the settings.
- Password boxes are covered in the picture the agent sees. Phoenix knows these boxes by what the program says about them.
- The picture of the window in use goes to the agent's model. Claude, Codex and Gemini can use the computer; local models cannot.
- `Ctrl+Alt+Esc` stops agents from using the computer at once, whichever program you are in.
- The microphone button on the island turns listening off completely. Running work goes on. You can set keys of your own for the same, in the introduction or in the settings; they work in any program.
- Phoenix understands and speaks the ten languages of the interface. It begins with Turkish where the interface is Turkish and with English elsewhere; you pick another one in the settings. The Chinese voice is a download of its own. You can hear the answers in a woman's or a man's voice, or see them as text on the screen. The voice is made by AI on your computer.

### What else is on the island

- **Asking in writing:** Press `Ctrl+Shift+Space` briefly to open a text box. If you hold the keys and speak, your words are sent when you let go.
- **Permission card:** When an agent asks for permission, the card appears on the island too. You hold the button to allow, so an accidental click does not count.
- **Showing the way:** An agent can mark on your screen where you have to click, without clicking itself.
- **More cards:** Clipboard history, a to-do list and the notifications of programs you pick. All of them come switched off.
- **Staying hidden:** The island is not seen in screen sharing and recordings, and it does not cover full screen programs. You can change both.

## Working with agents

![A chat with an agent: the answer, the tools it used and the message box](docs/images/chat.png)

| Agent | How it runs |
|---|---|
| Claude | With the Claude Code program on your computer and your own account |
| Codex | With the Codex CLI program on your computer and your own account |
| Gemini | With Google's Antigravity CLI program (`agy`) and your own account |
| Local models | With Ollama, LM Studio, llama.cpp, vLLM or Jan; they only chat and use no tools |
| Plugin agents | Programs that speak the Agent Client Protocol (ACP) and come with a plugin |

A CLI is a program that runs from the command line. Phoenix starts these programs for you. Connecting one of them is enough to begin. The list of models also comes from the agent itself, so a new model shows up in it.

- **Chat and Code:** In Chat you ask questions and have texts and files made. In Code you choose a folder, and the agent works with the files in it.
- **Side by side:** You can open two, four or six chats in one window.
- **Writing while it works:** Your message joins the queue, reaches the running agent at once, or stops the work and takes its place. You choose which.
- **Branching:** You can fork a chat from any message, open a sub-chat under it, or ask about a selected passage in a side chat.
- **Threads:** An agent can split work into parts. Each part opens on the right with its own conversation.
- **Calling with `@`:** Type `@` in the message box and pick another agent, or one you defined yourself. Your message goes to it together with the last answer, and opens in a chat of its own.
- **Another agent in the same chat:** Pick a model of any agent in the model menu and the chat goes on with it at once. The new agent reads what was said so far, so that part goes to its company as well.
- **Bringing your chats:** From the menu you can bring in the chats you had in Claude Code, Codex and Antigravity, a whole project at once if you like, and go on with them here. ChatGPT and claude.ai chats come from the data export of your account. Chats are copied; the originals do not change.
- **Plan first:** You can ask an agent for a plan first. You comment on a line of the plan, and the work does not begin until you approve it.
- **Scheduling a message:** A message goes out in an hour, in the morning or when your usage allowance renews.
- **Dictating:** The microphone in the message box turns what you say into text in ten languages.
- **Model routing:** Phoenix picks a model for each task by rules you write. It comes switched off.
- **Usage:** It shows how much of your account's allowance is used, as the agent reports it. It does not estimate a value that was not reported.

![Four chats open side by side in one window](docs/images/side-by-side.png)

You can also define agents of your own. You give each one a name, a role, permissions, rules and a character. If you like, you also choose its model and how hard that works. The definition holds whichever model runs underneath.

## Permissions and security

![The permission card for a command, with the possible answers](docs/images/permission.png)

When an agent wants to run a command, a card appears. You can allow it once, tell it not to ask again for the same thing in this session, or refuse and write what to do instead. Commands that look destructive are asked about every time.

- **Command rules:** For a pattern you say “allow”, “ask” or “deny”. A denial holds even under the “don't ask” setting. You can type a command and see beforehand what your rules make of it.
- **Closed places:** The sign-in files of the agents are closed to begin with. Phoenix asks before files of keys such as `.env` are read.
- **Asking for a secret:** If an agent needs a password or a key, a separate card appears. Phoenix gives the value only to that command and hides it in the chat and the log.
- **Encrypted history:** The session history is stored encrypted on your computer. Its key is in the operating system's keychain.
- **Container:** You can run Claude and Codex in a Docker container. There the agent does not see your files outside the project folder. It comes switched off.
- **Watcher:** A second model can look at the tool calls and warn you. It stops nothing. It comes switched off.
- **Audit and policy:** The security audit shows loosened settings in one list. Whoever manages a computer can limit with a policy file how far the settings may be loosened.

There are two limits you should know. Command rules look at the text of a command; they do not recognise a command that reaches a file without naming it. If you loosen the setting for Codex, Codex does some things without asking, and Phoenix cannot check those. This warning also appears on the screen when you change the setting.

## Control room and team

![The control room with the running agents, their activity and the state of the computer](docs/images/control-room.png)

The control room shows all running agents on one screen: what they are doing, which ones wait for approval, how much usage they have spent and how busy the computer is. “Stop all” suspends all agents.

- **Handing over:** You give an answer and your note to another agent. Phoenix, and not the model, writes who sent it.
- **Team room:** Agents in the same project write to each other in a shared room. You write there too, call one with `@` or choose a leader. It comes switched off, and the number of turns agents can start for each other is limited.
- **Task board:** You write tasks as cards and start an agent from a card. The agent works in its own working copy.
- **Merge queue:** It tries branches together in a separate folder and looks for the one that causes trouble. The main branch changes only with your approval.
- **Project memory:** An agent suggests something it has learned. If you approve, later sessions in the same project can find it.

## Vault

![The vault map with the notes arranged around the brain](docs/images/vault-map.png)

The vault is an ordinary folder that holds your notes, and the notes are plain Markdown files. You turn it on if you want it.

- When a new chat begins, you are asked whether to save it there. If you say yes, its note is written as the chat goes on.
- If you use Obsidian, you can connect your own vault, and both programs use the same notes. You can also copy your notes over.
- The map has three views. In the ring, notes that changed lately stand near the brain in the middle; in the groups view, folders are balloons; in the plane, lines show the links between notes.
- Agents read your notes only if you allow it. Writing needs a separate permission and is asked about for each note.
- Deleted and overwritten notes stay in the trash. They do not go until you empty it.

## Phone

![The list of chats in the Android app and a task that waits for approval](docs/images/phone.png)

With the Android app you go on with your chats from your phone when you leave the desk. The phone connects to the computer directly in the same network, with no server in between. The computer has to be on, and there is no connection from outside your home. To connect, open Settings → Phone and pairing on the computer, scan the code with the phone and confirm once both screens show the same verification code.

- You read your chats, write to the agent and start new chats. You can also change the agent and the model of a chat.
- You answer permission requests. When you approve, the phone asks for your fingerprint or screen lock.
- Statistics are kept day by day. Tap a day to see its hours, models and chats.
- While the app is in the background, a notification tells you that an agent has finished or waits for your answer. It never shows what was written.
- You read the notes of your vault on the phone, or copy them into a folder you pick. A note you changed on the phone is not overwritten.
- You can write a message with the microphone, open the help page and update the app from within.

### The agent uses your phone too

This part is not in the app file on the releases page, because many phones refuse an app from outside the store that asks for Android's accessibility service. If you want it, build the app from source with `PHOENIX_HANDS=1` set.

Say “open the settings on my phone and see how much battery is left”, and the agent opens the app, reads what is on the screen, taps, scrolls and types. You see each step in the chat on the computer. It takes three separate permissions: the phone's rights at the computer, the switch in the app, and Android's accessibility setting. All three come switched off.

- It asks before it sends, buys or deletes anything, and before it taps anything in the phone's settings.
- It does not type into password fields. It does not touch Phoenix's own app or Android's permission dialogs.
- While the phone is locked, it does nothing.

A newly paired phone only reads the chats you chose to show on the phone. You allow writing and approving at the computer. Work begun at the phone runs in strict mode, which means the agent asks before every command.

You can also write from your own Telegram bot without installing the app. This way comes switched off, the messages pass through Telegram's servers, and permissions are still given at the computer.

## Automation

![The list of scheduled tasks: time, last result and the switch](docs/images/routines.png)

- **Scheduled tasks:** An agent does the work by itself at a time or interval you set. You give the task only the permissions it needs. A request outside its rules waits for you or is refused. You can put an upper limit on its usage.
- **Triggers:** A task starts when a signed web request (webhook) arrives, or when a pull request or an issue is opened in a GitHub repository you pick.
- **Hooks:** A command you approved runs when an agent writes a file, when a turn ends or when the agent of a chat closes. If the command changes, it needs approval again.
- **Recipes and batches:** A recipe is a file that describes work step by step and runs the same work again with other values. You approve the steps one by one first. A batch runs a recipe for each value you give it, one after the other, and keeps a report.
- **Standing instructions:** The agent is reminded of them in every turn of the project until they run out.
- **Finish notice:** After each run it sends a short message to an address you give. What you write is not sent.

A new task, the triggers and the finish notice come switched off. Phoenix has to be open for a task to run; a missed run is made up for once at most.

## Developer tools

- **Terminal:** It opens beside the chat. The agent cannot see it; you can add lines you select to your message.
- **Preview:** The page you are making opens beside the chat. You select an element or draw on the page and write what should change.
- **Diff:** It shows the changed lines. You comment on a line and send it to the agent. Patterns that look risky are marked.
- **Separate working copy (worktree):** Each agent task can run in a copy of the project on its own branch.
- **Checkpoints:** In a folder with a git repository, a record is made after each message. You can bring the files back to that point.
- **Agent browser:** The agent visits sites you allow in a separate browser that starts empty. It can fill in sign-in forms with your approval and without seeing your password. It comes switched off.
- **MCP:** The Model Context Protocol is a common way to give agents tools from outside. You add a server, import the ones you have, or connect your account at a service.
- **Skills:** Skills are texts that tell an agent how to do a certain kind of work. You turn on the ready ones, write your own or search GitHub.
- **Blender, Unity and Unreal Engine:** If one of these programs is on your computer, Phoenix turns on the skill for it by itself. The agent makes the model, the scene or the code in the background, or, if you like, in the open program while you watch. It asks before its commands as it always does. You can remove the skill at any time. The Blender part was tried with the Python package of Blender 5.3. The parts for Unity and Unreal Engine follow their makers' documentation and have not been tried in the real programs yet.
- **Plugins:** A plugin is installed from a folder on your computer and runs as a separate program. The [plugin guide](docs/plugins.md) explains how to write one.
- **Local API and browser tab:** A script of your own can read the chats, but it cannot start work or give approval. You can also use Phoenix in a tab of the browser on the same computer. Both come switched off.

## Appearance and shortcuts

![The Security and permissions page in the settings window](docs/images/settings.png)

The interface is in ten languages: Turkish, English, German, French, Indonesian, Japanese, Korean, Brazilian Portuguese, Russian and Chinese. The theme can be Phoenix, dark, light or the one of your system. Text size, density and motion can be set as well.

The most used shortcuts: `Ctrl+N` new chat, `Ctrl+K` search the chats, `Ctrl+Shift+P` command palette, `Ctrl+Shift+K` control room, `Ctrl+Shift+T` terminal. You can change all of them in Settings → Shortcuts.

## Privacy

Phoenix sends no usage data and no crash reports. There is no Phoenix server that collects your data. This is what leaves your computer:

| What | Where it goes |
|---|---|
| Your messages, attachments and what the agent reads | To the service of the agent you chose: Anthropic, OpenAI or Google |
| What you write to a local model | It does not leave the computer |
| What you say at the computer | Speech is turned into text on the computer and no recording is kept; the text goes to the agent like a message |
| What you dictate on the phone | To the phone's own speech recognition; if the language is not installed on the phone, the sound goes to the phone's speech service (Google on most phones) |
| The picture of the program in use | To the agent's model, if using the computer is on |
| The words on your phone's screen | To the agent's model, if you let agents use the phone |
| Weather | The name and position of the place and the day go to open-meteo.com when you ask aloud |
| Checking for a new version | To github.com; nothing about you is sent, and it can be turned off on the computer |
| Downloading the voice models | To huggingface.co, when you ask for it |
| Sending backups | To the git repository you enter, only encrypted; it comes switched off |
| Searching for skills, and the GitHub trigger | The words you search for or the name of the repository you watch go to github.com |
| Telegram | What you and your bot write passes through Telegram's servers; it comes switched off |
| Discord status | That you use Phoenix and how many agents are working; it comes switched off |
| The phone app | Directly to your computer in the same network, encrypted end to end |

MCP servers and plugins you add can connect to addresses of their own. Phoenix cannot check where they connect. You can back up your settings, rules and chats, encrypted, to a folder you choose. If you like, each backup also goes to a git repository of yours. You can also write all your chats out at once, as Markdown or plain text files. The vault is not part of the backup; it stays in its own folder.

## Installation

The installers are on the [releases page](../../releases): the large package comes with the voice models (about 1.2 GB), and with the small package you download them from inside the program whenever you like. Install one of the packages on Windows 10 or 11, and the app file on a phone with Android 9 or later. If you have a suitable graphics card, you can download one more model of 1.9 GB in the settings; Phoenix then hears you faster and with fewer mistakes.

Phoenix does not install the agent programs itself. After the installation:

1. Install the program of the agent you will use from its own page: [Claude Code](https://code.claude.com/docs/en/setup), [Codex CLI](https://developers.openai.com/codex/cli) or [Antigravity CLI](https://antigravity.google/download). For local models, a server such as Ollama is enough.
2. Open Phoenix and connect the agent. You sign in on the agent's own screen; Phoenix does not see your password.
3. Write your first message. To talk, turn on “Listen for ‘Phoenix’” in Settings → Island window.

There are no packages for macOS and Linux yet. Talking and using the computer do not work on these two systems. Phoenix checks for a new version by itself. It does not install one until you say “Update”, and it never installs a file whose signature is not verified.

## Building from source

You need:

- Rust 1.99. The version is set by `rust-toolchain.toml`.
- Node 24.
- A C and C++ compiler. OpenSSL and whisper.cpp are built from source, so the first build takes long.
- On Windows, Strawberry Perl. The Perl that comes with Git cannot build OpenSSL. Before you build, say in PowerShell where it is: `$env:OPENSSL_SRC_PERL = "C:/Strawberry/perl/bin/perl.exe"`.
- On Linux, `libwebkit2gtk-4.1-dev`, `libayatana-appindicator3-dev`, `librsvg2-dev` and `libxdo-dev`.

In the main folder of the repository:

```sh
cd apps/desktop
npm ci --ignore-scripts
cd ../..
node tools/installer.mjs
```

The package is written to `apps/desktop/src-tauri/target/release/bundle`. On Windows, the first build downloads the installer tool NSIS from github.com.

For the tests, run `cargo test --workspace --locked` in the main folder, and `npm run typecheck`, `npm run lint` and `npm test` in the `apps/desktop` folder. The source of the phone app is in the `apps/mobile` folder.

## Frequently asked questions

- **Does Phoenix cost anything?** No. For Claude, Codex and Gemini you need an account of your own, and the prices and limits of those services apply. Local models need no account.
- **Does it see the password of my account?** No. You sign in on the agent's own screen. Phoenix neither sees nor stores your sign-in details.
- **Is the microphone always on?** Talking comes switched off. If you turn it on, the microphone stays on and waits for the word “Phoenix”. The sound is processed on your computer and no recording is kept. The button on the island turns it off at any time.
- **Which languages can I speak?** You can talk to Phoenix, and into the microphone in the message box, in the ten languages of the interface. Most of what is done at once, such as reminders, the weather and scrolling, is there in Turkish and English; in the other languages the agent does it.
- **Does it work without the internet?** Chatting with a local model works without the internet. The voice models need no internet either, once they are downloaded. Claude, Codex and Gemini need it.
- **Can I connect from my phone when I am away from home?** No. The phone and the computer have to be in the same network.
- **What if an agent breaks something?** In a folder with a git repository you can go back to a checkpoint. Secret files such as `.env` are not part of checkpoints. In a folder without a git repository, no checkpoints are made.

## License and notices

Phoenix is free and its source is open, under the [Apache License 2.0](LICENSE). You may use it, change it and pass it on. The name and the logo of Phoenix are not part of that license.

Phoenix is an independent project. It works with Claude Code, Codex and Gemini and is not affiliated with Anthropic, OpenAI or Google. Names and logos belong to their owners.

- Speech is turned into text by [Whisper](https://github.com/openai/whisper), which runs with [whisper.cpp](https://github.com/ggml-org/whisper.cpp).
- The voice of Phoenix is made by [Supertonic](https://github.com/supertone-inc/supertonic) and, for the Turkish woman's voice, by [EMA Lightning](https://huggingface.co/canberkkkkkk/ema-lightning). These voices are made by AI and may not be presented as the voice of a real person. The Chinese voice is made by [MeloTTS](https://github.com/myshell-ai/MeloTTS).
- Weather data is provided by [Open-Meteo.com](https://open-meteo.com/).

Code taken from other projects and its licenses are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). The licenses of the voice models are in the [licenses](licenses) folder.
