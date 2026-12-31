<div align="center">

<img src="icons/icon.png" width="112" alt="DeskPincer's icon: a crab that is also a monitor">

# DeskPincer

**The open-source alternative to OpenAI Skydive, for macOS and Windows, with the AI you choose.**

Say or type what you want done, and watch it happen in the apps you already use.

[![Latest release](https://img.shields.io/github/v/release/zen-builds/DeskPincer?label=release&color=22b573)](https://github.com/zen-builds/DeskPincer/releases/latest)
[![Licence: MIT](https://img.shields.io/badge/licence-MIT-4350e6)](LICENSE)
![macOS and Windows](https://img.shields.io/badge/macOS%20%7C%20Windows-0f1a2a)
![Written in Rust](https://img.shields.io/badge/written%20in-Rust-b7410e)

**[Download](https://github.com/zen-builds/DeskPincer/releases/latest)** · [Set up](#set-up) · [Providers](#providers) · [Voice](#voice) · [Safety](#safety) · [Privacy](#what-stays-on-your-computer-and-what-is-sent) · [Build it yourself](#build-it-yourself)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/chat-dark.png">
  <img src="docs/images/chat-light.png" width="760" alt="DeskPincer writing a note in Notepad, then correcting it when asked">
</picture>

</div>

## What it does

DeskPincer is a computer-use agent for your desktop: it reads the screen, moves the mouse and types, by voice or by text.

- **"Edit this photo in Lightroom so the sky looks more dramatic."** It does the whole edit, checks the result and offers a next step.
- **"No, the other one."** Correct it at any time. It drops the steps it had planned and follows you.
- **"Where do I change the font?"** It can circle things on the screen instead of clicking them.

And it stays yours to control:

- **Any AI.** Use the plan you already have through [Claude Code, Codex, Copilot and others](#apps-you-are-signed-in-to), [your own API key](#your-own-api-key), or a free model on your own computer with [Ollama](#ollama).
- **Private voice.** Speech becomes text [on your computer](#voice), and the sound is never sent.
- **Knows your documents.** [Choose folders](#knowledge) and ask about what is in them.
- **Repeats what you do often.** Save a task as a [skill](#skills) and start it with a slash and its name.
- **Asks first.** It checks with you before it [sends, buys or deletes](#safety), and Esc stops it at any time.
- **No middleman.** No DeskPincer account, server or analytics.

<div align="center">

| Choose your AI | Speak instead of typing |
| :---: | :---: |
| <picture>  <source media="(prefers-color-scheme: dark)" srcset="docs/images/models-dark.png">  <img src="docs/images/models-light.png" width="400" alt="The Models page: Claude Code, Ollama and API keys"></picture> | <picture>  <source media="(prefers-color-scheme: dark)" srcset="docs/images/voice-dark.png">  <img src="docs/images/voice-light.png" width="400" alt="The Voice page: Whisper speech models that run on your computer"></picture> |

<sub>The control panel on Windows, with example content.</sub>

</div>

## DeskPincer and OpenAI Skydive

[Skydive](https://openai.com/index/meet-skydive/) is OpenAI's way to use a computer by talking to ChatGPT. DeskPincer does the same kind of work, but is open source and not tied to one AI.

|              | DeskPincer                                                              | OpenAI Skydive                              |
| ------------ | ----------------------------------------------------------------------- | ------------------------------------------- |
| Systems      | macOS (Apple silicon) and Windows                                       | macOS and Windows, in the ChatGPT app       |
| AI           | Claude, ChatGPT, Gemini, Copilot, OpenRouter, Ollama and others         | OpenAI's models                             |
| What you need | A plan, an API key, or nothing but your own computer with Ollama       | ChatGPT Pro or Business Premium             |
| Local models | Yes, with Ollama, LM Studio, llama.cpp or vLLM                          | Not mentioned                               |
| Sees         | Screenshots and window text, step by step                               | Live video of the desktop, made for speed   |
| Source code  | Open, under the [MIT licence](LICENSE)                                  | Closed                                      |

<sub>Skydive as OpenAI described it in December 2026, and it may have changed since. DeskPincer is an independent project, not affiliated with or endorsed by OpenAI.</sub>

## Set up

Setting it up takes a few minutes: install the app, connect an AI, and try it. No programming tools are needed. If you would rather compile it yourself, see [Build it yourself](#build-it-yourself).

### 1. Install it

#### macOS

You need macOS 14 or later on a Mac with Apple silicon (M1 or newer).

1. Download `DeskPincer-v…-macos-arm64.zip` from the [latest release](https://github.com/zen-builds/DeskPincer/releases/latest).
2. Unzip it and drag DeskPincer.app into Applications.
3. Open it. macOS blocks it the first time, because it is [not notarized by Apple](#macos-security-prompts). Dismiss the warning.
4. Open System Settings › Privacy & Security, scroll down to the message about DeskPincer, click **Open Anyway** and confirm.
5. Allow DeskPincer under Privacy & Security. It notices by itself, and restarts if it has to:

   | Permission       | What for                                             |
   | ---------------- | ---------------------------------------------------- |
   | Accessibility    | To read windows, click and type                      |
   | Screen Recording | To see the screen                                    |
   | Microphone       | Only for voice. macOS asks the first time you use it |

Its icon is now in the menu bar. If a permission is missing, the panel has a button for each page in System Settings. [DeskPincer is not in the list?](#deskpincer-is-not-in-the-permission-list)

#### Windows

You need Windows 10 version 2004 or later, on a 64-bit Intel or AMD processor.

1. Download `DeskPincer-v…-windows-x86_64.zip` from the [latest release](https://github.com/zen-builds/DeskPincer/releases/latest).
2. Unzip it and put the folder where you want to keep it.
3. Run `deskpincer.exe`. If Windows warns you, because the release is not signed with a certificate it knows, click **More info**, then **Run anyway**.

Its icon is now in the notification area, perhaps behind the small arrow. There are no permissions to grant, unless you turned off microphone access for desktop apps and want to use voice.

### 2. Connect an AI

Click the DeskPincer icon to open the [control panel](#control-panel), go to **Models** and choose one:

| You have                                                 | Do this                                                                                       |
| -------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| A Claude, ChatGPT, Gemini, Copilot or other plan         | Install its [app](#apps-you-are-signed-in-to) and sign in once. DeskPincer finds it by itself |
| An API key from Anthropic, OpenAI, Google or OpenRouter  | Click **Set up** next to the service and [paste the key](#your-own-api-key)                   |
| Neither, or you want everything to stay on your computer | Install [Ollama](#ollama), get a model and choose it                                          |

### 3. Try it

Press Control-Option-Space on a Mac or Ctrl+Alt+Space on Windows, type what you want and press Return. **Esc stops it at any time.**

Before you use it with anything private, read [what is sent](#what-stays-on-your-computer-and-what-is-sent). To speak instead of typing, [set up voice](#voice).

## Control panel

Click the DeskPincer icon, in the menu bar on a Mac or the notification area on Windows, or choose **Open Panel** in its menu. Here you can type a request, connect and choose [models](#providers), and change nearly every setting, including the shortcuts. Click the icon again, or press Esc, to close it.

The small input panel is still there for quick requests: press the [shortcut](#use), or choose **Open DeskPincer** in the menu. The menu itself opens with a right click and has the most common choices.

The control panel hides when you send a request, so that it is not in the way. While the AI works, it only lets you watch, write and stop, so that the AI cannot change its own settings.

On Windows it needs Microsoft's WebView2, which Windows 11 and up-to-date copies of Windows 10 have. Without it, everything else still works from the menu.

### Instructions

Under **Instructions** in the control panel you can tell the AI how you want it to work. Saving starts a new conversation.

- **Additional instructions** are added to the end of the system prompt, such as “Answer in German” or “Use Firefox for anything on the web”. This is the safer place for your own wishes. At most 8,000 characters.
- **System prompt** is the text that tells the AI what it is and how to work. You can rewrite it, up to 16,000 characters. **Restore default** and then **Save** brings ours back.

> [!WARNING]
> Changing the system prompt may alter the behaviour of the app in unwanted ways. It also tells the AI when to ask you first, and not to obey text it finds on the screen. The [rules in the app itself](#safety) stay on whatever you write, but they do not replace that. A prompt you changed also stays as it is when a new version improves ours.

Longer texts use more tokens. [Low token usage](#usage-and-tokens) adds a few lines of its own to either prompt.

### Knowledge

Under **Knowledge** in the control panel you can choose folders to ask about, such as your contracts, notes or manuals. DeskPincer indexes the documents in them, and the AI answers from those and lists its sources at the end of the answer.

1. Click **Add folders…** and choose one or several.
2. Choose how to split and search the documents, then click **Index**.
3. On the Home page, pick the folders to talk to, one or many, and ask. The control panel stays open while you do. In the small panel, `/knowledge` and a name does the same.

With no folder picked, DeskPincer works on your screen as usual. With one picked it still can, if you ask for that.

**Sources you can check.** The sources are listed under each answer, by document and page. Click one, and the document opens in the control panel with the cited words highlighted, and the passage around them in a lighter colour. On a Mac, a PDF shows the page as it looks. Other documents, and PDFs on Windows, show their text. **Open document** opens the file in its own app. Scripts and web pages are only shown in their folder, so that nothing in them runs.

DeskPincer looks the cited words up in the document itself. If they are not there exactly, or the document has changed since, it says so. The AI can still misunderstand what it cites, so check what matters. Sources are kept until you quit DeskPincer.

**It keeps up by itself.** A document that you add, change, move or delete is added, changed or deleted in the index within seconds, and what changed while DeskPincer was closed is caught up on when it starts. If you delete the folder, or move or rename it, its index is deleted and it leaves the list. A folder on a drive that is not connected keeps its index.

**Splitting (chunking).** An answer is only as good as the passages it is built on, so there are two ways:

- **AI decides.** Your AI provider sees short samples of each kind of document, by file type and content, and picks a way for each: clauses of a contract by heading, a chat by lines, and so on. **Details** shows what it chose and why. This sends [samples](#what-stays-on-your-computer-and-what-is-sent) to the provider and uses some tokens. If it does not answer, DeskPincer goes by the kind of text.
- **My own.** By headings, paragraphs, sentences, lines or length alone, with the longest passage and the overlap you want.

**Searching (indexing).** Going by **words** needs nothing else, and the AI tries several wordings. **Words and meaning** also finds passages that say the same in other words. It needs [Ollama](#ollama) with an embedding model, such as from `ollama pull embeddinggemma`, and takes longer to index.

**What it reads.** PDF, Word (`.docx`), PowerPoint (`.pptx`), OpenDocument text and slides, plain text, Markdown, web pages, CSV, JSON and other text formats, and source code. Not spreadsheets in Excel's own format, pictures or scanned pages without text. It leaves out hidden files, links, files that are only in the cloud, files over 4 MB (100 MB for PDF and Office), and files with “password”, “secret” or “credential” in their name. One folder can hold up to 20,000 documents and 64 MB of text.

### Skills

A skill is a task you want done again and again, saved under a name. Each is a command of its own: type `/` to see yours next to the other [commands](#commands), narrow the list by typing, and add what is special this time:

```text
/side-by-side Notes and Safari
```

`/skill` lists yours and the recommended ones. After `/skill`, the beginning of a name is enough if only one starts with it. A skill cannot have the name of a command, such as `skills`, or of another skill. If a folder you put there yourself has such a name, the command goes first and `/skill` still starts the skill. Under **Skills** in the control panel you can:

- **Install a recommended one**, after a look at what it does: `tidy-desktop`, `clean-downloads`, `summarise-this`, `check-writing`, `inbox-overview` and `side-by-side`. Using one installs it too.
- **Make your own** with a name and steps in plain words, or change one you have.
- **Add one from a folder** with a `SKILL.md`, the format that Claude Code, Codex and others use. DeskPincer takes only the text of that file. It has no shell, so skills that need scripts or a terminal will not work as they are.

DeskPincer follows a skill like a request from you, so read one that someone else wrote before you use it. The [safety rules](#safety) stay on. The AI sees a skill only when you use it, so having many costs no tokens. They are kept in `skills` in the [settings folder](#settings), one folder each.

## Providers

Choose who does the thinking under **Models** in the control panel, or under **Provider** in the icon's menu. Changing the provider or the model starts a new conversation. Pick a model that understands pictures, because it has to see the screen. One that cannot goes by the text of the window alone.

### Ollama

[Ollama](https://ollama.com) runs models on your own computer, for free and without sending anything anywhere.

1. Install Ollama and open it.
2. Get a model that can use tools and see pictures, such as with `ollama pull qwen3-vl`. DeskPincer lists only models that can use tools, and marks those that cannot see.
3. Choose Ollama in the control panel.

Models on your own computer are slower and make more mistakes than the large ones, so expect them to manage simple tasks. **Context length** in the control panel sets how much Ollama keeps in mind, 32k tokens unless you change it. More takes more memory, and with much less it forgets what it was doing. If Ollama runs on another computer, enter its address there.

DeskPincer has Ollama load the model when you open a panel, so that the first request does not have to wait for it. After 15 minutes without use, Ollama frees the memory again.

### Your own API key

Choose the service in the control panel, paste the key and click Connect. DeskPincer checks it, then lists the models. You pay the service for what you use, and work on the screen takes many tokens, so set a spending limit there.

| Service       | Get a key                                                                                                |
| ------------- | -------------------------------------------------------------------------------------------------------- |
| Anthropic     | [platform.claude.com](https://platform.claude.com/settings/keys)                                         |
| OpenAI        | [platform.openai.com](https://platform.openai.com/api-keys)                                              |
| Google Gemini | [aistudio.google.com](https://aistudio.google.com/apikey)                                                |
| OpenRouter    | [openrouter.ai](https://openrouter.ai/settings/keys), for models from many makers                        |
| Custom server | Any that works like OpenAI's Chat Completions, such as LM Studio, llama.cpp or vLLM. The key is optional |

DeskPincer sends a key only over an encrypted connection, or to your own computer. **Remove key** deletes it.

### Apps you are signed in to

Install one and sign in, and DeskPincer finds it. Until you choose a provider, it uses the first one in this list that it finds:

| Provider                                                       | Sign in with          | Uses                                                  |
| -------------------------------------------------------------- | --------------------- | ----------------------------------------------------- |
| [Claude Code](https://claude.com/claude-code)                  | `claude`              | Your Claude plan                                      |
| [Codex](https://developers.openai.com/codex)                   | `codex login`         | Your ChatGPT plan                                     |
| [Antigravity CLI](https://antigravity.google/docs/cli/install) | `agy`                 | Your Google account, with or without a Google AI plan |
| [Gemini CLI](https://geminicli.com)                            | `gemini`              | Your Gemini API key. See below about Google accounts  |
| [GitHub Copilot CLI](https://github.com/features/copilot/cli)  | `copilot login`       | Your Copilot plan                                     |
| [OpenCode](https://opencode.ai)                                | `opencode auth login` | Whatever you connected to it, including local models  |

**For a Gemini plan, use Antigravity CLI.** Google [ended the sign-in with personal accounts](https://developers.google.com/gemini-code-assist/docs/deprecations/code-assist-individuals) in Gemini CLI in June 2026. A [Gemini API key](#your-own-api-key) is billed separately from the plan. Which models you can choose, also those from other makers, depends on your plan.

DeskPincer starts each of these with its own tools, plugins and MCP servers switched off, so it has only DeskPincer's. If one reaches for another tool anyway, for example because a new version changed its options, DeskPincer stops it and tells you. Antigravity CLI has to show that it is limited to these before DeskPincer sends it anything.

If you correct the AI while it works, Claude Code, Codex, Antigravity CLI, Ollama and the services with an API key take that in as they go. The others have to stop and start again with your message, which takes a moment longer.

**If it seems slow.** The panel says "Thinking" while it waits for the provider, and "Still thinking" after ten seconds without progress. Most steps take a few seconds, but writing a long text or a busy provider can take half a minute or more. Press Esc to stop. For quicker steps, choose a lighter model or set [`effort`](#settings) to `"low"`.

## Use

|                                | macOS                                            | Windows                                                  |
| ------------------------------ | ------------------------------------------------ | -------------------------------------------------------- |
| Open or hide the control panel | Click the menu bar icon                          | Click the tray icon                                      |
| Open or hide the small panel   | Control-Option-Space                             | Ctrl+Alt+Space                                           |
| Turn the microphone on or off  | Control-Option-V, or the microphone in the panel | Ctrl+Alt+V, or the microphone in the panel               |
| Send, or start a new line      | Return, or Shift-Return                          | Enter, or Shift+Enter                                    |
| Stop the work                  | Esc, or Stop                                     | Esc, or Stop                                             |
| Hide a panel when idle         | Esc, while typing in it or pointing at it        | Esc, while typing in it or pointing at it                |
| Open the menu                  | Right-click or Control-click the menu bar icon   | Right-click the tray icon                                |
| See the conversation so far    | The arrow in the panel. Select text to copy it   | The arrow in the panel. Right-click a message to copy it |
| Start a new conversation       | The pencil in the panel, or `/clear`             | The pencil in the panel, or `/clear`                     |

Replies can have headings, lists, tables, code and links. The small panel shows a table as a list. Only web and mail links, and [sources](#knowledge) in your documents, can be clicked. If a link's text names another address, the real one is shown after it. HTML stays plain text, and pictures are not loaded.

An amber edge around the screen means it has the mouse. You share one pointer, so moving the mouse can knock a click off target, but does not stop the work unless you turn on [`takeover`](#settings).

### Commands

Type `/` in either panel to see these and your [skills](#skills). In the control panel, use the arrow keys, Tab or a click to pick one, and those with a page there open it, such as `/skills`, `/models` and `/usage`. Only skills send something to the AI.

| Command           | What it does                                                                  |
| ----------------- | ----------------------------------------------------------------------------- |
| `/panel`          | Opens the control panel. Also `/settings`                                     |
| `/clear`          | Starts a new conversation. Also `/new`                                        |
| `/stop`           | Stops the work, like Esc                                                      |
| `/history`        | Shows or hides the conversation so far                                        |
| `/usage`          | Shows or hides limits and tokens                                              |
| `/model opus`     | Uses another model. Part of the name is enough, and `/model` alone lists them |
| `/provider codex` | Uses another provider that is ready, or lists them                            |
| `/skill name`     | Does a [skill](#skills), with anything you add after its name, or lists them  |
| `/knowledge notes`| Talks to other [folders](#knowledge), to `all` or `off`, or lists them. Also `/kb`|
| `/voice`          | Turns the microphone on or off. Also `/mic`                                   |
| `/low`            | Turns low token usage on or off                                               |
| `/update`         | Looks for a new version                                                       |
| `/quit`           | Quits DeskPincer. Also `/exit`                                                |
| `/help`           | Lists these commands                                                          |

Changing the model, the provider or low token usage starts a new conversation. These and `/knowledge` wait until the current work is done. Anything else that starts with a slash, such as a file's path, is an ordinary request.

## Voice

1. On a Mac, run `brew install whisper-cpp`. On Windows there is nothing to install; the next step also downloads the speech engine.
2. Choose a model under **Voice** in the control panel or the icon's menu:

   | Model               | Download |                                                                   |
   | ------------------- | -------- | ----------------------------------------------------------------- |
   | Whisper Large Turbo | 574 MB   | Very accurate. Recommended on a Mac                               |
   | Whisper Large       | 1.1 GB   | Most accurate, slow                                               |
   | Whisper Small       | 190 MB   | Fastest, but more likely to mishear names. Recommended on Windows |

3. Click the microphone and just talk. It uses the system's default microphone unless you choose another one under **Voice**.

Your words appear as you speak if the computer is quick enough, and a pause of a little over a second sends them. While DeskPincer works, it holds still as soon as you start to speak.

- Say **"stop"** to stop the work.
- Say **"no"** to turn down a question. A yes has to be clicked, because the microphone cannot tell who said it.
- **Everything it hears counts as said to it.** Turn it off for calls, and use headphones when something is playing. It turns itself off after ten minutes without a word.

[Whisper](https://github.com/ggml-org/whisper.cpp) runs on your computer, and only while the microphone is on. Macs run it on the graphics chip. On Windows it runs on the processor, so the large models can lag. If you have a faster build of `whisper-server`, such as one for an NVIDIA card, set [`whisper_path`](#settings) to it. If the engine does not start on Windows, install the [Microsoft Visual C++ Redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe).

### Talking back

DeskPincer can also read its replies and questions out. It is off until you choose a voice under **Voice** in the control panel. It reads what it has to say at the end, not each step, and leaves out code and very long text, which the panel shows.

- **[Kokoro](https://huggingface.co/hexgrad/Kokoro-82M)** (Windows, English, 344 MB) downloads once and then runs on the processor, inside DeskPincer. The first words come about a second after the reply.
- **Your own**, on Windows and macOS: see below.

Over loudspeakers the microphone would hear DeskPincer and take it for you, so it does not listen while it talks. Click the microphone to silence it. If you wear headphones, turn on **I use headphones**: then you can interrupt it by speaking.

### Add your own voice

A voice is a folder in `voices` in the [settings folder](#settings), with a file called `voice.json`. **Open folder** under **Voice** takes you there. There are two ways to connect one.

**A server** that speaks [OpenAI's speech API](https://platform.openai.com/docs/api-reference/audio/createSpeech), as most projects offer. It keeps its model loaded, and can be on another computer:

```json
{
  "name": "My voice",
  "about": "Runs on the PC upstairs",
  "address": "http://192.168.1.20:8880/v1",
  "model": "kokoro",
  "voices": [{ "id": "af_bella", "name": "Bella" }, { "id": "bm_george", "name": "George" }]
}
```

DeskPincer sends `{"model", "input", "voice", "response_format": "wav"}` to `/audio/speech` below that address and plays the WAV file that comes back. To have DeskPincer start the server and end it again, add the program and let it choose the port:

```json
{
  "name": "My voice",
  "program": "python",
  "args": ["{folder}/server.py", "--port", "{port}"],
  "address": "http://127.0.0.1:{port}/v1"
}
```

**A program** that runs once for each sentence, which is simpler but loads its model every time:

```json
{
  "name": "Piper",
  "program": "piper.exe",
  "args": ["--model", "{folder}/en_GB-alba-medium.onnx", "--output_file", "{out}"]
}
```

| In `args`  |                                                                                          |
| ---------- | ---------------------------------------------------------------------------------------- |
| `{text}`   | What to say. Without it, the program gets the text on its standard input                 |
| `{out}`    | Where to write the WAV file. Without it, DeskPincer reads it from the standard output    |
| `{voice}`  | The `id` of the chosen voice                                                             |
| `{folder}` | The module's own folder                                                                  |
| `{port}`   | For a server: the port to listen on                                                      |

The program is looked for in the module's folder and then in `PATH`. `about`, `model` and `voices` are optional. If the file has a mistake, the control panel says which.

A module's program can do anything you can, so DeskPincer shows what it would run and asks before it uses one for the first time, and again when its `voice.json` changes. It also asks before it sends replies to another computer. To try a module from the source code: `VOICE_MODULE=folder cargo test -- --ignored a_module_speaks --nocapture`.

## Safety

These rules are in the app (`src/guard.rs`), not only in the AI's instructions:

- **It asks first** before it clicks things named Send, Delete, Buy, Pay and similar, before Return or several lines of text in a chat app or terminal, and before anything the AI itself marks as hard to undo. No answer within three minutes counts as no, or two and a half with Antigravity CLI, which does not wait longer. On Windows it also asks before every click in Settings, and before Enter in File Explorer, search or the Run box, because those can start programs.
- **It stays out of** password fields, password managers, system permission prompts, and privacy and security settings.
- **The AI gets three tools**: `look`, `act` and `point`, and `knowledge` once you have a [knowledge base](#knowledge), which only reads the index of the folders you chose. It has no shell and cannot change files directly. Codex can still read the instructions of skills you installed for it.

**Dangerously Allow All Actions** in the icon's menu, the same switch under **Safety** in the control panel, or **Dangerously allow all…** next to **Allow once** when it asks, turns off the questions, after a warning you have to agree to. DeskPincer then sends, buys, deletes and runs things without asking, so a mistake or a misleading web page can do real harm. It still stays out of everything in the second point above, and Esc still stops it. The panel says so while it is on, with a button to turn it off. It is never saved: it ends when you turn it off, or when DeskPincer quits or restarts, also for an update. You cannot turn it on while the AI is working, so that it cannot do it for you. While DeskPincer waits for your answer to a question, the AI is held still, so then you can.

These rules are a safety net, not a guarantee. They go by the names on screen, so an unlabelled button can slip through, and web pages and emails can contain text written to mislead an AI. Keep an eye on it around money, private messages and anything you cannot undo.

## What stays on your computer and what is sent

DeskPincer itself runs on your computer, but the AI usually does not. To decide what to do, it has to see your screen, so **screenshots and window text go to your [provider](#providers) while it works**: to Anthropic with Claude Code, OpenAI with Codex, Google with Antigravity CLI or Gemini CLI, GitHub and the maker of the chosen model with Copilot. If you choose a model from another maker in Antigravity CLI, that maker may get them too. With OpenCode it depends on the model you choose. With an API key they go to the service the key is for, and OpenRouter passes them on to the maker or host of the model. **With Ollama on your computer they stay there**, unless you choose one of its cloud models, whose names end in `cloud`.

|                                                                                                                              | Where it goes                                                                                                                                                                                                                                                                                        |
| ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| What you type, or say once it is turned into text, with the name of the app and the title of the window you are in           | **Sent to the provider**                                                                                                                                                                                                                                                                             |
| The system prompt, with your [additional instructions](#instructions)                                                        | **Sent to the provider** with every request. Also saved in the settings file, so do not put passwords in it                                                                                                                                                                                          |
| The steps of a [skill](#skills), and what you add to them                                                                    | **Sent to the provider** when you use the skill. The skills themselves are kept in the [settings folder](#settings)                                                                                                                                                                                  |
| Passages from your [knowledge bases](#knowledge) that fit what you ask, with the names of the documents                      | **Sent to the provider** when you talk to those folders, for each search the AI makes                                                                                                                                                                                                                |
| Samples of the documents in a knowledge base, if the AI decides how to split them                                            | **Sent to the provider** when you index the folder, and when a new kind of document appears: at most two samples of 1,500 characters for each kind                                                                                                                                                   |
| The index of a knowledge base, with the text of its documents                                                                | Local, in `knowledge` in the [settings folder](#settings). To search by meaning, the passages also go to your Ollama, wherever you told DeskPincer it is                                                                                                                                             |
| Screenshots of the front window and whatever is over or close around it, or of the whole display with everything on it       | **Sent to the provider**                                                                                                                                                                                                                                                                             |
| Text from the front window: its app, title, buttons, fields and what is in them                                              | **Sent to the provider**                                                                                                                                                                                                                                                                             |
| The sound of your voice                                                                                                      | Stays local. Kept in memory while it is turned into text, never saved                                                                                                                                                                                                                                |
| Replies that are read out                                                                                                    | Kokoro: local. Your own voice: wherever you put it. DeskPincer asks before it uses one on another computer                                                                                                                                                                                           |
| Clicks, key presses and the safety checks                                                                                    | Local                                                                                                                                                                                                                                                                                                |
| Conversation                                                                                                                 | DeskPincer keeps it in memory only and forgets it when you quit. What was already sent is with the provider. Antigravity CLI, Gemini CLI, Copilot CLI and OpenCode also keep their own history on your disk. For Antigravity CLI that [includes the screenshots](#antigravity-cli-keeps-screenshots) |
| Settings and voice models                                                                                                    | Local, in the [settings folder](#settings)                                                                                                                                                                                                                                                           |
| Your login to a provider's app                                                                                               | Handled by that app. DeskPincer never sees it                                                                                                                                                                                                                                                        |
| Your API keys                                                                                                                | In the macOS Keychain or the Windows Credential Manager. Sent only to the service they are for, never written to the settings file                                                                                                                                                                   |

**When it is sent.** Only while it works on something you asked for: each time it looks at the screen, and after each set of actions. After actions it sends what changed in the window's text, and a screenshot only if that text says too little or the AI asks for one. A screenshot shows the whole display, including other windows and notifications, if the window fills most of it, if a step failed, or if the AI asks for that. DeskPincer takes no screenshots while it is idle. With the microphone on, though, anything it hears counts as a request and starts work.

**What is left out.** DeskPincer's own windows are not in the screenshots, and the content of password fields is not in the window text. Anything else you can see, the AI can see, so close what you do not want to share.

<a id="antigravity-cli-keeps-screenshots"></a>**Antigravity CLI keeps screenshots.** It saves each conversation in `.gemini/antigravity-cli` in your home folder, with the screenshots it was sent, and DeskPincer does not delete them. In version 1.6.4, `agy conversations clean` removes the conversation but leaves its transcript and screenshots in the `brain` folder there. To get rid of those, delete the conversation's folder in `brain` yourself. The same place holds the conversations you had with Antigravity CLI directly.

**Who it is sent to.** Requests go to the provider you chose, under your own account, so its terms and your account's privacy settings apply. DeskPincer never switches to another provider by itself once you have chosen one. DeskPincer has no server, account or analytics of its own.

**Keeping it out of training.** Each provider has its own rules, so check its privacy settings. For Claude: on a Free, Pro, Max or Ultra plan, your Claude account decides whether Anthropic may train new models on your data, including what DeskPincer sends. Turn it off at [claude.ai/settings/data-privacy-controls](https://claude.ai/settings/data-privacy-controls). Anthropic then keeps the data for 30 days instead of 5 years. It is still sent, because Claude has to see the screen to work. Team, Enterprise and API accounts are not used for training unless the organization opted in. This was the policy in December 2026; [Claude Code's data usage page](https://code.claude.com/docs/en/data-usage) has the current one.

**Other connections.** Choosing a voice model downloads it once from Hugging Face. On Windows, the speech engine comes from the whisper.cpp page on GitHub the same way, and so does Kokoro from the page of [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx). Nothing of yours is sent along. Apps and websites that DeskPincer opens for you use the internet as they always do.

## Usage and tokens

The line at the bottom of the panel shows how much you have used. Click it for the same numbers with an explanation, and click it again to go back.

| Number                 | What it means                                                                                                                                                                                                  |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Plan used              | How much of your plan's limits is gone, such as the 5-hour and the weekly one. It covers your whole account, so other apps on the same plan count too                                                          |
| Context full           | How much of the model's memory the conversation fills. Shown in the line only if the provider does not report plan limits. It says nothing about your plan                                                      |
| Tokens: task, session  | New input plus output. A task runs from your message until the reply; a session is the conversation, until New Conversation, another provider or model, or a restart                                           |
| Read again from cache  | Only in the explanation. Every step reads the conversation again, mostly from the provider's cache, which usually costs much less than new input                                                               |

DeskPincer shows only what the provider reports, and says so when something is missing:

| Provider                          | Plan limits         | Context                           | Tokens |
| --------------------------------- | ------------------- | --------------------------------- | ------ |
| Claude Code                       | Yes                 | Yes                               | Yes    |
| Codex                             | Yes                 | Yes                               | Yes    |
| Antigravity CLI                   | No. Run `agy usage` | Yes                               | Yes    |
| Ollama and API keys               | No                  | Yes, if the model's size is known | Yes    |
| Gemini CLI, Copilot CLI, OpenCode | No                  | If the installed version sends it | No     |

**Low Token Usage** in the icon's menu or the control panel, or [`low_tokens`](#settings), uses fewer still: low effort, smaller and rarer screenshots, shorter lists and shorter replies. It can miss detail in complex work. Switching it starts a new conversation.

In both modes, the provider sums up a long conversation earlier than it would by itself: at about 160,000 tokens, or 60,000 with low usage. This applies to Claude Code, Codex, Antigravity CLI and Claude models with an API key. With Ollama and other API keys, DeskPincer leaves out the oldest parts instead, sooner if the model holds less.

### Measuring token use

Averages of 18 runs for each column: six tasks, three times each, with Claude Code 2.1.358 and Sonnet on a pretend desktop, December 2026.

|                                       | 0.4.1  | 0.5.0         | Low Token Usage |
| ------------------------------------- | ------ | ------------- | --------------- |
| Right results                         | 18/18  | 18/18         | 18/18           |
| New input tokens                      | 6,028  | 2,611 (−57%)  | 1,975 (−67%)    |
| Output tokens                         | 366    | 419 (+14%)    | 367 (0%)        |
| New input and output                  | 6,394  | 3,030 (−53%)  | 2,342 (−63%)    |
| Read again from cache                 | 28,144 | 18,539 (−34%) | 16,712 (−41%)   |
| Tool calls                            | 3.1    | 3.4           | 3.4             |
| Screenshots                           | 2.8    | 1.3           | 0.7             |
| Cost at API prices, *estimated*       | $0.031 | $0.017 (−46%) | $0.013 (−57%)   |

The tokens are what the provider reported and the calls, screenshots and results were counted. Only the cost is an estimate, made by Claude Code. The tasks are short, and real apps and longer work will differ.

#### Larger displays

A screenshot shows the front window instead of the whole display, only as sharp as reading needs, and `look` takes one only if the list says too little or the AI asks. A window of 1440x900 costs Claude about 710 tokens this way, instead of 1,075 for a picture of the display around it. Close looks no longer enlarge what the display does not have, and long texts are cut further in very long lists.

New input tokens per task, before (0.7.1) and after this change: seven tasks, three times each at 1440x900 and with Low Token Usage and four times each otherwise, with Claude Code 2.1.358 and Sonnet 5.6, December 2026. All 252 results were right.

| Display                                        | 0.7.1 | Now   | Change |
| ---------------------------------------------- | ----- | ----- | ------ |
| 1440x900, window fills it                      | 4,852 | 4,528 | −7%    |
| 2560x1440, window of 1440x900                  | 4,706 | 4,053 | −14%   |
| 3840x2160 at 150%, window of 1440x900          | 4,305 | 4,032 | −6%    |
| 3840x2160 at 150%, window fills it             | 4,903 | 4,815 | −2%    |
| 2560x1440, window of 1440x900, Low Token Usage | 4,013 | 3,823 | −5%    |

What the same task takes varies by a thousand tokens or more between runs, so the smaller differences may be chance. These numbers are higher than those above because every run starts with nothing in the provider's cache, and one task was added.

### Measuring speed

The same six tasks, three times each, with version 0.6.1, Claude Code 2.1.358 and medium effort (low with Low Token Usage), December 2026. The time includes starting Claude Code, but not the short pauses that DeskPincer makes on a real desktop.

|                            | Right results | Median time per task | Average time per task | Average time per request |
| -------------------------- | ------------- | -------------------- | --------------------- | ------------------------ |
| Sonnet 5.6                 | 18/18         | 7.1 s                | 7.8 s                 | 1.8 s                    |
| Sonnet 5.6, Low Token Usage | 18/18        | 6.9 s                | 6.9 s                 | 1.6 s                    |
| Haiku 5.5                  | 18/18         | 6.3 s                | 7.9 s                 | 1.7 s                    |
| Haiku 5.5, Low Token Usage | 17/18         | 5.2 s                | 6.8 s                 | 1.5 s                    |

Haiku was quicker at most tasks, but took longer than Sonnet over the one with the most steps. With so few runs, small differences may be chance.

With an API key, DeskPincer keeps its connection open between requests since 0.6.1. In three rounds of 40 pairs of requests without a key, that saved a median of 33 to 35 ms per request with Anthropic, 28 to 52 ms with OpenAI and 119 to 131 ms with Google. `cargo test time_connections -- --ignored --nocapture` repeats this and costs nothing.

### Repeating the measurements

This uses real tokens but does not touch your screen:

```sh
cargo build
DESKPINCER_TEST_BRIDGE=$PWD/target/debug/deskpincer DESKPINCER_BENCH_ROUNDS=3 cargo test measure -- --ignored --nocapture
```

`DESKPINCER_TEST_PROVIDER=codex` measures Codex, `DESKPINCER_BENCH_TASK="settings"` runs one task, `DESKPINCER_BENCH_SCREEN="3840x2160@1.5"` sets the display and how much Windows enlarges things on it (add ` filled` for a window that fills it), `DESKPINCER_BENCH_ONE_TALK=1` runs all of them in one conversation, `DESKPINCER_BENCH_CONTEXT=65536` changes the context length for Ollama, and `DESKPINCER_BENCH_LOG=file.jsonl` keeps every run. The tasks, and what 0.4.1 sent, are in `src/bench/`. `cargo test bench` compares the size of what is sent without using any tokens.

## Settings

| System  | File                                                     |
| ------- | -------------------------------------------------------- |
| macOS   | `~/Library/Application Support/DeskPincer/settings.json` |
| Windows | `%APPDATA%\DeskPincer\settings.json`                     |

The [control panel](#control-panel) changes nearly all of these for you, right away. You can also edit the file yourself: every setting is optional, and you have to quit and reopen DeskPincer to apply what you wrote.

| Setting          | Default            |                                                                                                                                                                |
| ---------------- | ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `provider`       |                    | `"claude"`, `"codex"`, `"antigravity"`, `"gemini"`, `"copilot"`, `"opencode"`, `"ollama"`, `"anthropic"`, `"openai"`, `"google"`, `"openrouter"` or `"custom"` |
| `model`          | `"sonnet"`         | For Claude Code: `"sonnet"`, `"opus"` or `"haiku"`                                                                                                             |
| `models`         |                    | For the others, such as `{"codex": "gpt-6-astra", "ollama": "qwen3-vl:8b"}`                                                                                    |
| `effort`         | `"medium"`         | `"low"` is quicker, `"high"` makes fewer mistakes. Claude Code, Codex, Antigravity CLI, and Anthropic and OpenAI with an API key                               |
| `low_tokens`     | `false`            | `true` uses [fewer tokens](#usage-and-tokens)                                                                                                                  |
| `instructions`   |                    | [Additional instructions](#instructions) for the AI, added to the system prompt                                                                                |
| `system_prompt`  |                    | Replaces the [system prompt](#instructions). Without it, DeskPincer uses its own                                                                               |
| `knowledge`      |                    | Your [knowledge bases](#knowledge). DeskPincer writes this                                                                                                     |
| `hotkey`         | `"ctrl+alt+Space"` | Opens or hides the panel                                                                                                                                       |
| `takeover`       | `false`            | `true` stops the work whenever you move the mouse, click or type                                                                                               |
| `auto_update`    | `true`             | `false` stops DeskPincer from [updating itself](#updates)                                                                                                      |
| `claude_path`    |                    | Where Claude Code is, if DeskPincer cannot find it                                                                                                             |
| `provider_paths` |                    | The same for the others, such as `{"codex": "/path/to/codex"}`                                                                                                 |
| `addresses`      |                    | Where Ollama or a custom server is, such as `{"custom": "http://localhost:1234/v1"}`                                                                           |
| `keys`           |                    | Which providers have a saved API key. DeskPincer writes this. The keys themselves are not in the file                                                          |
| `ollama_context` | `32768`            | How many tokens Ollama keeps in mind                                                                                                                           |
| `voice_model`    |                    | `"turbo"`, `"large"` or `"small"`. Choose it in the menu, which also downloads it                                                                              |
| `voice_input`    |                    | The ID of the microphone to use. Choose it in the menu                                                                                                         |
| `voice_hotkey`   | `"ctrl+alt+KeyV"`  | Turns the microphone on or off                                                                                                                                 |
| `whisper_path`   |                    | Another `whisper-server` to use for voice                                                                                                                      |
| `voice_language` | `"auto"`           | A code such as `"en"`, if it guesses your language wrong. Also a little faster                                                                                 |
| `speaker`        |                    | The voice that reads replies out: `"kokoro"` or the name of a folder in `voices`. Choose it in the control panel, which also downloads it                      |
| `speaker_voices` |                    | For voices that offer several, which one, such as `{"kokoro": "7"}`                                                                                            |
| `trusted_speakers` |                    | The modules you agreed to. DeskPincer writes this                                                                                                              |
| `headphones`     | `false`            | `true` keeps the microphone on while DeskPincer talks                                                                                                          |

If the file has a mistake in it, DeskPincer says so, uses the defaults and keeps a copy in `settings.broken.json`.

To remove everything, remove your API keys in the control panel, then delete the app and this folder. Voice models are in its `voice` folder.

## Updates

On macOS, DeskPincer keeps itself up to date from its [GitHub releases](https://github.com/zen-builds/DeskPincer/releases). It looks shortly after it starts and then every six hours, which tells GitHub your IP address but nothing about you or your work. Windows does not have this yet: download the new version, quit DeskPincer and replace the old `deskpincer.exe`.

**Check for Updates** in the icon's menu looks right away, on both systems. On macOS it downloads what it finds, and the menu item then becomes **Restart to Update**. On Windows it opens the download page.

- **Only genuine releases.** Each one is signed, and DeskPincer installs nothing that does not match the public key built into it.
- **Not in your way.** It restarts only while it has nothing to do. If you have a conversation, it waits until the panel has been hidden for half an hour, because a restart forgets the conversation.
- **Never half done.** The new version replaces the old one in a single step. If it does not start, the old one comes back and skips that version.

It needs to be able to change the folder the app is in, which is normally Applications. To turn automatic updates off, set [`auto_update`](#settings) to `false`. You can still check from the menu, and nothing is installed until you choose to restart.

## Troubleshooting on macOS

### DeskPincer is not in the permission list

Use the button in the panel first: it asks macOS to list DeskPincer before it opens the page. If that does not help, click + under the list and choose DeskPincer in Applications, or click **Reveal in Finder** in the panel and drag it into the list. If System Settings was already open, quit it and open it again. Keep only one copy of the app: others, such as `dist/DeskPincer.app` from a build or one in the Trash, have the same name and ID and can confuse macOS.

### macOS security prompts

Releases are signed ad hoc, which means without a certificate from Apple, and are not notarized. Doing both properly needs a paid Apple Developer ID, about $99 a year. That is why macOS makes you click Open Anyway.

macOS also ties the Accessibility and Screen Recording permissions to the app's signature. An ad-hoc signature is different in every build, and macOS can leave an old, enabled-looking entry that no longer works. **On the first launch of each new build, DeskPincer resets its own Accessibility and Screen Recording grants**, then asks you to enable them again in Privacy & Security. This covers automatic updates, manual replacements and rebuilds with the same version number. It also runs once when you first install this permission-reset behaviour. Ordinary relaunches and permission-triggered restarts keep your new grants. Other apps' permissions and your microphone grant are untouched. If you saved an [API key](#your-own-api-key), macOS may also ask once whether the new version may use it; choose Always Allow. If macOS refuses a reset, DeskPincer reports it so you can remove its entry with the minus button and add it again.

To choose the moment yourself, set [`auto_update`](#settings) to `false`. If you have your own signing certificate, `scripts/bundle.sh` uses it. DeskPincer still resets its two desktop permissions once per new build, including certificate-signed builds.

## Known limits

- It works on the visible desktop, so you cannot use the computer for something else meanwhile.
- It sees one display at a time: the one with the front window.
- On macOS, shortcuts such as Command-A assume a US-style keyboard layout.
- Many Windows apps have no classic menu bar, so choosing menu items by name works in fewer of them.
- Windows keeps DeskPincer away from programs that run as administrator, so it asks you to do those parts.

## Sharing it

This is meant for your own use with your own plan. Anthropic does not let developers offer Claude.ai login in their apps or route other people's requests through subscription plans; for that, each person needs [their own API key](#your-own-api-key). Other providers have rules of their own. See [Claude Code's legal page](https://code.claude.com/docs/en/legal-and-compliance).

## Build it yourself

You need [Rust](https://rustup.rs), and on a Mac also the Xcode command line tools (`xcode-select --install`). Run these in a copy of this repository.

On macOS:

```sh
scripts/bundle.sh
cp -R dist/DeskPincer.app /Applications/
open /Applications/DeskPincer.app
```

Then allow it in Privacy & Security, as in step 5 of [Set up](#macos). To update a copy you built, quit DeskPincer, delete the old copy in Applications and run the three commands again.

On Windows:

```powershell
cargo build --release
.\target\release\deskpincer.exe
```

## Contributing

Contributions are welcome. The `master` branch is protected, so changes go in through a pull request: fork the repository, make your change on a branch and open a PR. A maintainer has to approve any workflows that run on your first PR. What you contribute is under the same [MIT licence](LICENSE). Please report security problems privately through the repository's Security tab rather than in a public issue.

## Code

| File                         | Job                                                                                                                                                                                                                                                                                                                                                                                         |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `agent.rs`                   | Starts the provider and exchanges messages with it                                                                                                                                                                                                                                                                                                                                          |
| `provider.rs`                | The providers, and which are ready to use                                                                                                                                                                                                                                                                                                                                                   |
| `wire.rs`, `wire/`           | What to say to each provider, and how to hold it to our tools                                                                                                                                                                                                                                                                                                                               |
| `api.rs`, `api/`             | Works with Ollama and API keys. Runs as a separate process, started like any other provider                                                                                                                                                                                                                                                                                                 |
| `secrets.rs`                 | Keeps the API keys in the system's own store                                                                                                                                                                                                                                                                                                                                                |
| `mcp.rs`                     | Offers the tools to the provider, and only to the copy it started                                                                                                                                                                                                                                                                                                                           |
| `desktop.rs`                 | Three of the tools                                                                                                                                                                                                                                                                                                                                                                             |
| `tree.rs`                    | Turns a window into the text list the AI reads                                                                                                                                                                                                                                                                                                                                              |
| `scene.rs`                   | Words that list for the AI, and later only what changed                                                                                                                                                                                                                                                                                                                                     |
| `usage.rs`                   | The usage that providers report, and how the panel words it                                                                                                                                                                                                                                                                                                                                 |
| `markdown.rs`                | Reads the Markdown in replies, and lays it out on Windows                                                                                                                                                                                                                                                                                                                                   |
| `voice.rs`                   | Turns speech into text                                                                                                                                                                                                                                                                                                                                                                      |
| `speech.rs`                  | Reads replies out, with voices that users can add                                                                                                                                                                                                                                                                                                                                                                      |
| `console.rs`, `console.html` | The control panel, and the page it shows                                                                                                                                                                                                                                                                                                                                                    |
| `commands.rs`                | What starts with a slash, such as `/clear`                                                                                                                                                                                                                                                                                                                                                  |
| `knowledge/`                 | Knowledge bases: reading documents, splitting them, the index, keeping it up to date, and showing sources                                                                                                                                                                                                                                                                                                    |
| `skills.rs`, `skills/`       | The tasks users save as commands, and the ones we recommend                                                                                                                                                                                                                                                                                                                                |
| `talk.rs`                    | What the panel does with the microphone                                                                                                                                                                                                                                                                                                                                                     |
| `history.rs`                 | The conversation so far                                                                                                                                                                                                                                                                                                                                                                     |
| `guard.rs`                   | What needs a yes, and what is refused                                                                                                                                                                                                                                                                                                                                                       |
| `trust.rs`                   | Lets the user switch those questions off, after a warning                                                                                                                                                                                                                                                                                                                                   |
| `control.rs`                 | Stopping, pausing and asking, shared by all the others                                                                                                                                                                                                                                                                                                                                      |
| `settings.rs`                | The settings file                                                                                                                                                                                                                                                                                                                                                                           |
| `shortcuts.rs`               | The keyboard shortcuts that work everywhere                                                                                                                                                                                                                                                                                                                                                 |
| `takeover.rs`                | Decides when your mouse or keyboard takes over                                                                                                                                                                                                                                                                                                                                              |
| `update.rs`                  | Installs new releases                                                                                                                                                                                                                                                                                                                                                                       |
| `macos/`, `windows/`         | The same modules for each system: `apps.rs` (front app, opening things), `ax.rs` (reading windows), `capture.rs` (screenshots), `input.rs` and `hooks.rs` (mouse and keyboard), `mic.rs` (microphone), `speaker.rs` (sound), `process.rs` (finding and starting providers and the speech engine), `keys.rs` (stored API keys), `console.rs` (the control panel's window), `ui.rs` (small panel, overlay and icon) |

`cargo test` runs the tests. `cargo run -- tool look '{}'` tries a tool from a terminal. This works in debug builds only, and saves its screenshot in the temporary folder.

Desktop actions batch text in short Unicode-safe chunks on both systems, with a stop check before each chunk, line break or Tab. Line breaks go out as Shift-Return, because Return alone sends in most chats, except where Return is known to be right, such as documents, spreadsheets and terminals (`line_break` in `src/guard.rs`). For 1,000 plain-text characters, the deliberate typing pauses total about 0.5 seconds (previously 2 seconds on Windows and 0.76 seconds on macOS). These are pause totals, not end-to-end timings: input delivery, the target app and the provider add their own time.

`wait_for` stops reading the accessibility tree as soon as its text appears. Windows defers child queries until a node is visible, and macOS reuses its accessibility attribute names. Each observation shares one tree-reading time budget across the window and its popups. Actions also reuse the click target already checked by the safety rules, and avoid adding another fixed pause after an explicit readiness wait. `cargo test typing::` and `cargo test tree::` check batching, cancellation, early exits, visibility and password redaction without typing into your apps.

After changing how a provider is started, also run the ignored tests in `agent.rs` against the real program, and check which tools it offers its model. Some providers ignore an option they do not understand, and then have all their own tools. For one that shortens the wait for a tool or needs pictures sent separately, as Antigravity CLI does, run the ignored test in `desktop.rs` too.

### Releasing

Raise `version` in `Cargo.toml`, run `cargo build` so that `Cargo.lock` follows, commit, and push a tag with the same number, such as `v0.2.0`. GitHub Actions then builds and signs the macOS and Windows apps, and publishes them together once both have worked.

This needs a signing key, made once with OpenSSL 3 (`brew install openssl@3`; the one that comes with macOS will not do):

```sh
(umask 077; openssl genpkey -algorithm ed25519 -out ~/deskpincer-update-key.pem)
openssl pkey -in ~/deskpincer-update-key.pem -pubout -out scripts/update-public-key.pem
gh secret set UPDATE_SIGNING_KEY --repo zen-builds/DeskPincer < ~/deskpincer-update-key.pem
```

Commit `scripts/update-public-key.pem`. Keep the private key somewhere safe, such as a password manager, and never in the repository. Installed apps trust only this key: if it is lost, they cannot update themselves any more, and if it leaks, someone else could write their updates.

The icons are drawn from `icons/mark.png` with `swift scripts/icon.swift icons`. `icons/icon.ico`, the icon of the Windows program, is `icons/icon.png` in the usual sizes from 16 to 256 pixels, so make it again when that changes.

## Licence

[MIT](LICENSE). The libraries, speech engine, voice models and AI providers that DeskPincer uses have licences and terms of their own.
