# Mindspace: a Jarvis-style AI assistant for Mac and Windows

**Talk to your computer and a team of AI agents gets the job done: in your apps, your browser, your files and your calendar, while you watch them work together on a live map. Open source, and it runs on your own machine with local models through Ollama, or with your own API keys.**

![Mindspace working on a request: the lead splits it between three teammates, one asks before moving a file to the Trash, and the lead reports back](docs/demo.webp)

https://github.com/user-attachments/assets/61805c0a-b3de-4a46-88f2-047d4303952f

**Demo video** (1 min 45 s, with sound and captions; [download it](docs/demo.mp4)). The moving picture at the top is the scripted demo; the video is a real run on one Mac, with Qwen 4 thinking, Gemma 4 listening and Breeze TTS 2 speaking, and no API keys. Only the web lookup went online. Every voice in it is AI-generated, including the person asking.

## Try it in a minute

No model, no API key and no permissions. This plays the scripted task above through the real interface and touches nothing on your computer:

```bash
git clone https://github.com/kshafeekm/mindspace.git && cd mindspace
./start.sh --demo               # then open http://127.0.0.1:8791
```

On Windows, run `start.cmd --demo` instead. You need [uv](https://docs.astral.sh/uv/) (`brew install uv`, or `winget install astral-sh.uv` on Windows) and a Mac with Apple Silicon or a PC with Windows 10 or 11. When it asks, try **Don't allow** and see what the team does.

## What it does

- **Just talk.** It's a voice assistant first. Press **Talk** and have a conversation: no push-to-talk, nothing to send. Your words appear as you say them, the lead answers out loud, then it listens again. Talk over it to interrupt; say "stop" to stop everything. Typing works too.
- **A team, not one bot.** One AI talks with you and delegates. The others each have a purpose you give them in setup: one operates your apps, one researches the web, one keeps you organised, or anything you describe.
- **It really uses the computer.** This is computer use with your own apps, not a chat window. It works them through the accessibility services built into macOS and Windows (buttons, menus, fields, shortcuts), its own browser (Chromium via Playwright), files through Spotlight or Windows Search, and your calendar, reminders, notes and mail drafts.
- **You watch it think.** A 2D map of the mind: the lead in the middle and its team in orbit. Each AI is drawn live as a glowing cloud of fine grains with neurons firing inside it, in its own colour: calm when idle, folding as it thinks, locked into spinning rings while it uses a tool, rippling with its voice, amber when it needs your OK. Messages fly between them as beams of light over a field of drifting particles, and the side panel lists every step in plain words.
- **You see what it costs.** Panels around the map show the computer's CPU, GPU and memory live (every core, heat, memory pressure, network), which models are loaded and how much memory each holds, how fast replies are generated, how full each AI's context is, and a live feed of what the team is doing. One button hides them.
- **Any model, on almost any computer.** Thinking, listening and speaking each run on your computer or with an API key, and you choose separately: Claude, OpenAI, Gemini, Kimi, Qwen, DeepSeek, Groq, OpenRouter, Deepgram, ElevenLabs, or any service that works like OpenAI's. Each AI can use a different model.
- **Local and careful.** It listens on 127.0.0.1 only. API keys live in the macOS Keychain or Windows Credential Manager. Risky actions wait for your OK, and the most dangerous ones are blocked outright.

The suggested team is **Vizion** (lead), **Jarvys** (operates your apps), **Edyth** (web) and **Fryday** (organiser). The names are only suggestions: setup asks what each AI should do, and you can rename, add or remove AIs.

| It asks before anything hard to undo | Every step, in plain words |
| --- | --- |
| ![A question above the message box: Jarvys wants to move a file to the Trash, with Don't allow and Allow](docs/approval.webp) | ![The Team tab: tasks, reports and each step with how long it took](docs/team.webp) |

## Quick start on a Mac

The steps for Windows are [below](#quick-start-on-windows). You need a Mac with Apple Silicon, [uv](https://docs.astral.sh/uv/) (`brew install uv`), the Xcode command-line tools (`xcode-select --install`), and either [Ollama](https://ollama.com) with a model that can call tools, or an API key. `qwen4` is a 37 GB download, and Mindspace is developed on a Mac with 64 GB of memory. With less, [use an API key](#no-powerful-computer-use-api-keys): then skip both `ollama pull` lines.

```bash
git clone https://github.com/kshafeekm/mindspace.git && cd mindspace
ollama pull qwen4               # the model the team thinks with
ollama pull gemma4:e2b          # listening (speech to text)
macos/build-app.sh              # builds Mindspace.app in this folder
open Mindspace.app              # starts Mindspace and opens http://127.0.0.1:8790
```

Mindspace.app is a small launcher. It runs `start.sh`, which installs the Python packages, downloads the AIs' own Chromium once (about 150 MB), and starts the server. Running it as its own app matters on a Mac: macOS then asks about **Mindspace** for each permission, instead of Terminal (which would give every script you run there the same access). Calendar and Reminders only work this way, because macOS lets an app ask for them only if it says why. Keep the app in this folder; drag it to the Dock if you like. Quit it (⌘Q) to stop the server; click its Dock icon to open the workspace again. Logs go to `data/mindspace.log`.

`./start.sh` in a terminal also works, for everything except Calendar and Reminders.

### Quick start on Windows

You need Windows 10 or 11, [Git](https://git-scm.com/download/win), [uv](https://docs.astral.sh/uv/) (`winget install astral-sh.uv`), and either [Ollama](https://ollama.com) with a graphics card that fits the model, or [an API key](#no-powerful-computer-use-api-keys) (then skip both `ollama pull` lines).

```powershell
git clone https://github.com/kshafeekm/mindspace.git; cd mindspace
ollama pull qwen4               # the model the team thinks with
ollama pull gemma4:e2b          # listening (speech to text)
.\start.cmd                     # then open http://127.0.0.1:8790
```

`start.cmd` installs the Python packages, downloads the AIs' own Chromium once (about 150 MB) and starts the server. Close its window, or press Ctrl+C in it, to stop. Windows needs no permissions for this. What's different from a Mac:

- **Programs running as administrator can't be operated.** Windows keeps them apart from ordinary programs like Mindspace. The same goes for its "Do you want to allow this app…" screen.
- **Reading your calendar and tasks needs classic Outlook** (part of Microsoft 365). The new Outlook and Windows' own calendar don't let other programs read them. Without classic Outlook, events and email drafts open in the apps you use, filled in, for you to save or send. Notes are text files in Documents > Notes.
- **Speaking** uses the voices built into Windows, or a service. Gust needs a Mac.
- **The panels** show graphics use for NVIDIA cards only, and no heat.

**Windows support is new.** The automatic tests run on real Windows, where Mindspace operates Notepad, uses the Recycle Bin and speaks. It hasn't had everyday use on a PC yet. If something misbehaves on your PC, please [open an issue](CONTRIBUTING.md) with what you saw.

### Set it up

The first visit opens setup:

1. **Model**: on this computer or with an API key, and which one the team thinks with. *Test model* times one tool call and checks it can use tools.
2. **Team**: the lead asks "What should *Jarvys* do for you?" for each AI. Answer in your own words and it drafts a profile (purpose, personality, what it may use) for you to edit.
3. **Voice**: how the AIs listen and speak, a voice for each AI, and optional voice design.
4. **Permissions** (Mac only): what macOS needs (below), with buttons to the right System Settings pages.
5. **Safety**: what needs your OK.
6. **Accounts**: sites you're signed in to, and what the AI may do on each. You can skip it.

Everything stays editable in **Settings**.

## No powerful computer? Use API keys

The three heavy jobs can each run somewhere else, and you choose them separately in setup, or later in **Settings → Model** and **Settings → Voice**. Paste a key where you pick the service; one key covers everything that service does.

![The Model page: "With an API key" is chosen, with Kimi as the service, its key saved in the Keychain and its model picked](docs/setup.webp)

| Service | Thinks | Listens | Speaks | Get a key |
| --- | :-: | :-: | :-: | --- |
| OpenAI | ✓ | ✓ | ✓ | [platform.openai.com](https://platform.openai.com/settings/organization/api-keys) |
| Groq | ✓ ¹ | ✓ | ✓ ² | [console.groq.com](https://console.groq.com/keys) |
| Claude | ✓ | | | [platform.claude.com](https://platform.claude.com/settings/keys) |
| Gemini | ✓ | | | [aistudio.google.com](https://aistudio.google.com/apikey) |
| Kimi | ✓ | | | [platform.kimi.ai](https://platform.kimi.ai/console/api-keys) |
| Qwen | ✓ | | | [Model Studio](https://modelstudio.console.alibabacloud.com/model/settings/api-key) |
| DeepSeek | ✓ | | | [platform.deepseek.com](https://platform.deepseek.com/api_keys) |
| OpenRouter | ✓ | | | [openrouter.ai](https://openrouter.ai/keys) |
| Deepgram | | ✓ | ✓ ² | [console.deepgram.com](https://console.deepgram.com/) |
| ElevenLabs | | ✓ | ✓ | [elevenlabs.io](https://elevenlabs.io/app/api/api-keys) |
| Your computer | Ollama, LM Studio | Ollama | The voices built in, Gust (Mac) | No key needed |

¹ Its models can't see screenshots, so the team works from the text of a window. ² English only.

- **One key for everything:** OpenAI or Groq.
- **Cheapest start:** any service that thinks, plus the voices built into your computer, which are free. Add one that listens if you want to talk instead of type.
- **Something else?** Mistral, xAI, your own server: choose **Other** and give its address. It has to work like OpenAI's API.

Services charge for what you use, and what a task needs goes to them: your words, and the text and screenshots of the windows and pages involved. Everything else stays on your computer. Prices and limits are on each service's site.

These connections follow each service's documentation (checked December 2026) and are tested against stand-ins, not with a paid account at every service. If one misbehaves, please [open an issue](CONTRIBUTING.md) with the message you see.

## macOS permissions

Give these to **Mindspace** (or to Terminal, if you run `./start.sh` there). The Permissions page names the app and has buttons to the right System Settings pages. The app is signed for your Mac only, and macOS remembers permissions by that signature, so after rebuilding it you grant them again (see [Troubleshooting](#troubleshooting)).

| Permission | What it's for |
| --- | --- |
| Accessibility | Reading windows and pressing buttons, menus and fields: the fast path |
| Screen & System Audio Recording | Screenshots, when reading the window isn't enough |
| Input Monitoring | The kill switch (Esc twice), and AIs waiting while you use the mouse |

Calendar, Reminders, Notes and Mail ask the first time they're used (Calendar and Reminders only when running as Mindspace.app). The browser asks for the microphone the first time you press Talk. With no microphone (a Mac mini has none built in), voice mode still speaks the replies to what you type, and picks up a mic (AirPods, an iPhone via Continuity, USB) as soon as one connects.

## Models

| Provider | How |
| --- | --- |
| Ollama (default) | Any local model with tool calling. Mindspace asks for a 32K context (`num_ctx`), so models with huge default contexts don't reserve all your memory. |
| LM Studio | Any local model with tool calling, on its default address or one you give. |
| Claude | An API key in Settings → Model, or `ant auth login`. `claude-opus-5-6` is suggested first; if a request is declined, the models that support it retry on another Claude model. |
| OpenAI | An API key. It uses the Responses API, with nothing stored for later turns. |
| Gemini, Kimi, Qwen, DeepSeek, Groq, OpenRouter, or any OpenAI-compatible address | An API key. Each is asked for as little thinking as it allows, so the team answers quickly; an AI set to think more on the Team page does. |

Developed and tested with `huihui_ai/Qwen4-abliterated` in Ollama: about 1 s per tool call on an M5 Pro. An *abliterated* model has had its refusals removed, so it never says no. That's why Mindspace enforces its safety rules in code and doesn't rely on the model.

## Voice

![Voice mode: the team fills the window, with the reply as a caption and a live waveform below](docs/voice.webp)

**Talk** opens voice mode. The map takes the whole window, your words and the reply show as captions, and the message box becomes a live waveform. From there you can mute, type, bring back the panels without hanging up, or end the conversation. Approvals work by voice too: say "yes" or "no".

It decides when you've finished from what you said, not only from the silence. A finished sentence is answered after half a second of quiet; if you stop at "remind me to…", it waits longer for the rest. On an M5 Pro with the default local models, the spoken answer usually starts 1 to 2.5 seconds after you stop talking.

- **Listening**: by default Ollama with `gemma4:e2b` (0.2–0.5 s per sentence), so your voice stays on your computer. Or OpenAI, Groq, Deepgram, ElevenLabs, or any service with an OpenAI-style `/audio/transcriptions` route. *Test listening* checks it without a microphone. Your words appear while you're still talking only when listening is local: a hosted service would charge for every glance.
- **Speaking**: each AI has a voice, written `engine:id`:
  - `gust:<id>` (Mac only): [Gust](https://github.com/Shoofio/gust-breeze-tts-2-mlx-server), a real-time Apple-GPU server for [Breeze TTS 2](https://huggingface.co/BreezeBlue/Breeze-TTS-2), the most natural option. First audio in about 0.1 s.
  - `say:<name>`: the voices built into macOS or Windows. Always available.
  - `openai:<name>`, `deepgram:<name>`, `elevenlabs:<id>`, `groq:<name>`: hosted voices, with a key.
- **Voice design** (with Gust): describe an original voice in words, get three takes, and keep the one you like as that AI's voice. Please describe voices, don't clone real people.

To use Gust, install it and its model by following [its README](https://github.com/Shoofio/gust-breeze-tts-2-mlx-server). In Settings → Voice, point Mindspace at a folder containing `gust/` (with its `.venv`), `models/gust-breeze-tts-2/` and `gust-voices/`. Mindspace starts Gust when it's first needed, bound to 127.0.0.1 only and with no CORS (Gust's own launcher listens on all interfaces), and stops it after 15 idle minutes. If a Gust is already running on 127.0.0.1:8080, Mindspace uses it.

> **Licence note.** Gust's code is Apache 2.0. Breeze TTS 2's weights, and the audio made with them, are under the [BreezeBlue Research and Non-Commercial License](https://huggingface.co/BreezeBlue/Breeze-TTS-2/blob/main/LICENSE). No model weights are included in this repository.

## How it works

```
 you ──speak──▶ lead ──delegate──▶ specialist ──tools──▶ your computer
  ▲               │  ◀───report────┘
  └────speaks─────┘
```

- **The lead** handles one thing at a time: something you said, or a teammate's report. It can't touch the computer itself. Its only tools are `delegate`, `tell` (pass on a correction mid-task), `wrap_up` (stop and report what you have), `cancel_task` and `list_tasks`. Delegating doesn't wait: the teammate works in the background while the lead keeps talking with you.
- **Specialists** run a look → act loop with their skills (`computer`, `browser`, `files`, `organizer`, `shell`), capped at 30 steps, then report back. Several can work at once, but only one at a time drives the mouse and keyboard.
- **Speed**, borrowing from fast computer-use agents:
  - read the window as text (accessibility) before screenshots;
  - act through accessibility (press, set value) before moving the mouse;
  - take direct routes (open the app or URL, menus by path, shortcuts);
  - every action returns a fresh look, so no turn is spent looking;
  - keep models loaded.
- **Everything is an event** on one bus, written to `data/sessions/*.jsonl` and streamed to the page over a WebSocket.

```
mindspace/
  agents/    team profiles, prompts, the runtime (lead + specialists)
  services.py  the hosted services: addresses, suggested models, what each can do. Add one here
  llm/       one message format; adapters for Ollama, Claude, OpenAI and OpenAI-compatible services
  tools/     safety, registry, apps, browser, files, organizer, shell; mac_*.py operate macOS
  windows/   the same for Windows: reading windows, input, screenshots, Outlook, voices
  host.py    which of the two this is, and what things are called there
  voice/     listening, speaking (on this computer, and hosted.py for the rest), voice design
  system.py  live readings for the panels (CPU, GPU, memory, heat, loaded models)
  demo.py    the scripted demo: the real server, with a script where the models would be
  main.py    the server
web/         the workspace: mind map, live WebGL orbs, panels, voice, setup (plain JS, no build step);
             icons.js: icons, and the plain words for every tool
macos/       Mindspace.app: a small launcher, so macOS asks permissions for Mindspace itself;
             icon.icns: the orb icon both apps use (make-icon.swift draws it)
             browser/: Mindspace Browser's colour theme and start page
```

## Safety

- **Always on, whatever the settings say:**
  - no AI types into password fields, or into card or IBAN fields on web pages;
  - dangerous shell commands are refused (`sudo`, `rm -rf`, disk erasing, killing processes, piping downloads into a shell, and the same in PowerShell, plus changes to Windows' security settings, services and registry);
  - SSH keys, cloud credentials, saved passwords and browser profiles can't be read;
  - the AIs can't change what they're allowed to do: Mindspace's own folder (settings, permissions, team, saved logins), its address and its window are off limits to them;
  - the AIs' browser only goes to websites: nothing on this computer or your home network, no files;
  - the file tools only ever move files to the Trash or Recycle Bin, never delete them outright. The exception is the shell skill, which no AI has unless you give it, and which asks before every command unless you change that.
- **Ask first (the default):**
  - sending (buttons labelled Send, ⌘⇧D in Mail, Return in Messages, Ctrl+Enter in Outlook);
  - deleting or overwriting;
  - buying;
  - posting;
  - submitting forms (searches don't count);
  - signing in or accepting terms;
  - every terminal command;
  - opening installers or scripts.

  You answer on screen, or by saying "yes" or "no". No answer within 5 minutes counts as no. A no ends that task: the AI reports back instead of trying another way, and the lead can't hand the job out again until you've spoken. Any category can instead be a 3-second countdown, or blocked.
- **Untrusted text stays data.** Web pages, files, emails and screen text are labelled as data in what the models see, and the prompts tell them never to follow instructions found there. Approval cards show where a request came from.
- **Stopping.** The Stop button, saying "stop", or Esc twice anywhere cancels every task and every waiting approval. While you're using the mouse or keyboard, the AIs wait for you to finish.
- **Local only.**
  - The server binds to 127.0.0.1 and checks the Host header, so DNS rebinding fails.
  - Writes and the WebSocket must come from the page itself.
  - Keys live in the macOS Keychain or Windows Credential Manager.
  - The AIs' browser has its own profile (`data/browser-profile`) and never touches yours.

### Mindspace Browser and signed-in sites

The web teammate has a browser of its own, separate from your everyday one. On a Mac that's **Mindspace Browser**, an app next to Mindspace.app; on Windows it's the plain Chromium. Mindspace makes the Mac app on first use from the Chromium build Playwright downloads: a renamed APFS clone (no extra disk space) with its own name, icon, colour theme and start page, rebuilt when Playwright updates the browser. A few strings compiled into Chromium, deep in its menus, still say "Google Chrome for Testing".

**Settings → Accounts** lists the sites it's signed in to. You sign in yourself, in its window; the AIs never type passwords. For each site you choose what the AI may do: read and search always; sending messages, posting, connecting/following/liking and submitting forms default to *Ask me*; deleting, buying and account settings default to *Never*. **Read only** allows just links, tabs and the site's own search. **Only these sites** keeps the AI to the listed sites, with web search off. These rules are enforced in the browser tools, judged from the wording of what's clicked, and Settings → Safety still wins wherever it says Never.

Some sites forbid automated use of accounts in their terms (LinkedIn does, and restricts accounts it catches). Keep that in mind before letting an AI act on one.

Mindspace operates your real computer. Start with tasks you can watch, and keep approvals on for anything that matters. [SECURITY.md](SECURITY.md) says what it can't promise, and how to report a problem privately.

## Common questions

**Is this like Jarvis?** That's the idea: you talk, it gets things done on your computer, and it answers with good manners. It will even call you "Sir" if you pick that in setup. You can change every AI's name and voice.

**Does it work offline?** Thinking, listening and speaking can all run on your own computer, so your voice and files stay there. Web tasks need the internet, of course, and so does any hosted service you choose to use.

**Is it free?** Yes, under the MIT Licence. Local models cost nothing to run. If you use an API key, that service bills you as usual.

**Can I use ChatGPT, Claude or Gemini models?** Yes, with an API key from OpenAI, Anthropic or Google, among others. See [No powerful computer?](#no-powerful-computer-use-api-keys)

**What computer do I need?** A Mac with Apple Silicon, or a PC with Windows 10 or 11. Running everything locally takes a lot of memory (it's developed on a 64 GB Mac). With an API key, an ordinary computer will do.

**Is it safe to let an AI use my computer?** It asks before risky actions, blocks the most dangerous ones, and stops when you press Esc twice. AI still makes mistakes, so stay nearby and keep backups. [Safety](#safety) has the details.

## Inspiration

The idea of one mind where several AIs live, talk to each other and work together was inspired by the series *VisionQuest*. Mindspace is an independent fan-inspired project: it isn't affiliated with or endorsed by Marvel or Disney, and it uses no footage, artwork, music or actors' voices from the series.

## Planned

- **A phone app,** to talk to your team, watch them work and answer their questions from your phone.
- **More testing on real Windows PCs.** Reports are very welcome.

If you'd like to see Mindspace grow, a star helps other people find it.

## Troubleshooting

**A permission is on, but Mindspace says it's off.** This happens after rebuilding Mindspace.app, because macOS ties a permission to one exact build. In System Settings → Privacy & Security, select Mindspace in that list, remove it with **−**, add it again with **+**, then quit and reopen Mindspace. Switching it off and on isn't enough.

**The AIs can't use Calendar or Reminders.** Start Mindspace.app, not `./start.sh`. macOS only lets an app that says why it wants them ask.

**Web tasks fail right away.** The AIs' browser may not have downloaded. Run `./start.sh` (or `start.cmd`) again while online; it gets the version it needs.

**The model talks but never does anything.** It may not support tool calling. Settings → Model → *Test model* checks.

**The first reply is slow.** The model is loading into memory. After that it stays loaded; the Model panel shows for how long.

**No sound, or no microphone.** Voice mode falls back to the computer's own voices when Gust isn't installed. With no microphone it still reads replies aloud, and picks one up as soon as you connect it.

**Windows: "Windows didn't accept that".** The app in front is running as administrator, or a Windows question is open. Answer it, or start the app normally.

**Windows: files aren't found quickly.** Windows Search may be off or not include that folder (Settings → Privacy & security → Searching Windows). Mindspace then looks through the folders itself, for up to 8 seconds.

**Something else.** Look at the end of `data/mindspace.log`, or at the window you started it in if you used `./start.sh` or `start.cmd`.

## Development

```bash
uv run pytest        # adapters against mocked HTTP, safety rules, the kill switch, the demo, both systems
uv run python -m mindspace
```

[CONTRIBUTING.md](CONTRIBUTING.md) shows how to add a tool, a teammate or a service.

`data/` (settings, team, sessions, screenshots, voices, browser profile) is never committed.

## Licence

Mindspace is free and open source under the [MIT Licence](LICENSE). You can use it, change it, share it and build on it, including in paid or closed-source products. You don't need to ask.

- **The one condition:** keep the copyright notice and licence text in copies, or in large parts you reuse.
- **No warranty:** it comes as it is. Mindspace operates a real computer, so what it does on yours is your responsibility.

The licence covers what's in this repository. What Mindspace downloads or connects to keeps its own terms: the Python packages, the AIs' browser, the models and voices you choose (Breeze TTS 2 is for non-commercial use only, see [Voice](#voice)), and any hosted service you add a key for. The voices in the demo video were made with Breeze TTS 2 too, so [docs/demo.mp4](docs/demo.mp4) is for non-commercial use only and isn't covered by the MIT Licence.
