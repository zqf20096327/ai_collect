![SwoopDive: lets your AI use the mouse and keyboard of your computer, macOS or Windows](assets/banner.png)

# SwoopDive - ChatGPT Skydive alternative

[![As seen on Open Source Alternatives](https://www.opensourcealternatives.to/badge-osa.svg)](https://www.opensourcealternatives.to)
[![SwoopDive MCP server](https://glama.ai/mcp/servers/faysaliteng/swoopdive/badges/score.svg)](https://glama.ai/mcp/servers/faysaliteng/swoopdive)

### Say it or type it, and your computer does it.

SwoopDive gives your AI a real mouse and a real keyboard. It opens your apps, clicks, types, checks the result and tells you when it is done, in your own language. **Free, open source, on Mac, Windows and Linux, with the AI you already have.** The open alternative to ChatGPT Skydive.

### 📞 New: it calls any number and talks like a person

Give it a number or a name, and say what it is about. SwoopDive dials in the calling program on your Mac, talks in a natural voice, lets the other side finish, answers, asks back, and says goodbye when all is settled. Then it tells you what came of it.

- "Call the hotel and book a room for Saturday, up to 130 pounds."
- "Call Mum and tell her that I arrive at half past six."
- "Call my doctor and ask for an appointment."

When only you can decide, it asks them to hold the line, asks you, and goes on with your answer. **[Listen to a call](https://swoopdive.com/#calls)** (a test: the other side is another AI, and nobody was rung).

It reaches every number that your calling program can reach. With WhatsApp, which we tried with real calls, these are all numbers that use WhatsApp. Calls work on a Mac so far. [What was tried, and where it works](#calls-messages-and-shopping).

### Download

One click starts the download.

<p>
<a href="https://github.com/faysaliteng/swoopdive/releases/download/v0.15.2/SwoopDive-0.15.2-mac-arm64.dmg"><img src="assets/readme/get-mac-arm64.svg" width="226" height="58" alt="Download for Mac with an Apple chip"></a>
<a href="https://github.com/faysaliteng/swoopdive/releases/download/v0.15.2/SwoopDive-0.15.2-mac-x64.dmg"><img src="assets/readme/get-mac-x64.svg" width="226" height="58" alt="Download for Mac with an Intel chip"></a>
</p>
<p>
<a href="https://apps.microsoft.com/detail/9PF7ZT6XZHSL"><img src="https://get.microsoft.com/images/en-us%20dark.svg" width="212" height="58" alt="Download from the Microsoft Store"></a>
<a href="https://github.com/faysaliteng/swoopdive/releases/download/v0.15.2/SwoopDive-0.15.2-win-x64.exe"><img src="assets/readme/get-win-x64.svg" width="226" height="58" alt="Download the installer for Windows, 64-bit"></a>
<a href="https://github.com/faysaliteng/swoopdive/releases/download/v0.15.2/SwoopDive-0.15.2-win-arm64.exe"><img src="assets/readme/get-win-arm64.svg" width="226" height="58" alt="Download the installer for Windows on ARM"></a>
</p>
<p>
<a href="https://github.com/faysaliteng/swoopdive/releases/download/v0.15.2/SwoopDive-0.15.2-linux-amd64.deb"><img src="assets/readme/get-linux-amd64.svg" width="226" height="58" alt="Download for Linux, Intel and AMD, deb"></a>
<a href="https://github.com/faysaliteng/swoopdive/releases/download/v0.15.2/SwoopDive-0.15.2-linux-arm64.deb"><img src="assets/readme/get-linux-arm64.svg" width="226" height="58" alt="Download for Linux on ARM, deb"></a>
</p>

Linux without installing: AppImage for [Intel and AMD](https://github.com/faysaliteng/swoopdive/releases/download/v0.15.2/SwoopDive-0.15.2-linux-x86_64.AppImage) or [ARM](https://github.com/faysaliteng/swoopdive/releases/download/v0.15.2/SwoopDive-0.15.2-linux-arm64.AppImage). The Windows installer carries [a certificate of our own](#windows-without-the-store); the Store checks every version first, so a new one gets there a little later. [All files and their checksums](https://github.com/faysaliteng/swoopdive/releases/latest) · [First steps](#first-steps) · [swoopdive.com](https://swoopdive.com)

### Works with the AI you have

**With your plan, without a key**

<p>
<a href="#which-ai-to-use"><img src="assets/readme/ai-claude.svg" width="96" height="88" alt="Claude"></a>
<a href="#which-ai-to-use"><img src="assets/readme/ai-chatgpt.svg" width="96" height="88" alt="ChatGPT, through Codex"></a>
<a href="#which-ai-to-use"><img src="assets/readme/ai-grok.svg" width="96" height="88" alt="Grok"></a>
<a href="#which-ai-to-use"><img src="assets/readme/ai-copilot.svg" width="96" height="88" alt="GitHub Copilot"></a>
<a href="#which-ai-to-use"><img src="assets/readme/ai-cursor.svg" width="96" height="88" alt="Cursor"></a>
<a href="#which-ai-to-use"><img src="assets/readme/ai-kimi.svg" width="96" height="88" alt="Kimi"></a>
</p>

<a href="https://opencode.ai"><img src="assets/readme/works-with-opencode.svg" width="192" height="32" alt="Works with OpenCode"></a>

Claude, ChatGPT, Grok and OpenCode are tested on a Mac. Copilot, Cursor and Kimi Code are built from their documentation and not tried yet.

**With a key, from 26 services or any other that speaks their format**

<p>
<a href="#which-ai-to-use"><img src="assets/readme/ai-claude.svg" width="96" height="88" alt="Anthropic Claude"></a>
<a href="#which-ai-to-use"><img src="assets/readme/ai-chatgpt.svg" width="96" height="88" alt="OpenAI"></a>
<a href="#which-ai-to-use"><img src="assets/readme/ai-gemini.svg" width="96" height="88" alt="Google Gemini"></a>
<a href="#which-ai-to-use"><img src="assets/readme/ai-grok.svg" width="96" height="88" alt="xAI Grok"></a>
<a href="#which-ai-to-use"><img src="assets/readme/ai-deepseek.svg" width="96" height="88" alt="DeepSeek"></a>
<a href="#which-ai-to-use"><img src="assets/readme/ai-kimi.svg" width="96" height="88" alt="Moonshot Kimi"></a>
<a href="#which-ai-to-use"><img src="assets/readme/ai-qwen.svg" width="96" height="88" alt="Alibaba Qwen"></a>
<a href="#which-ai-to-use"><img src="assets/readme/ai-glm.svg" width="96" height="88" alt="Z.ai GLM"></a>
<a href="#which-ai-to-use"><img src="assets/readme/ai-mistral.svg" width="96" height="88" alt="Mistral"></a>
<a href="#which-ai-to-use"><img src="assets/readme/ai-minimax.svg" width="96" height="88" alt="MiniMax"></a>
<a href="#which-ai-to-use"><img src="assets/readme/ai-cohere.svg" width="96" height="88" alt="Cohere"></a>
<a href="#which-ai-to-use"><img src="assets/readme/ai-nvidia.svg" width="96" height="88" alt="NVIDIA"></a>
<a href="#which-ai-to-use"><img src="assets/readme/ai-openrouter.svg" width="96" height="88" alt="OpenRouter"></a>
<a href="#which-ai-to-use"><img src="assets/readme/ai-vercel.svg" width="96" height="88" alt="Vercel AI Gateway"></a>
<a href="#which-ai-to-use"><img src="assets/readme/ai-huggingface.svg" width="96" height="88" alt="Hugging Face"></a>
<a href="#which-ai-to-use"><img src="assets/readme/ai-groq.svg" width="96" height="88" alt="Groq"></a>
<a href="#which-ai-to-use"><img src="assets/readme/ai-cerebras.svg" width="96" height="88" alt="Cerebras"></a>
<a href="#which-ai-to-use"><img src="assets/readme/ai-together.svg" width="96" height="88" alt="Together AI"></a>
<a href="#which-ai-to-use"><img src="assets/readme/ai-fireworks.svg" width="96" height="88" alt="Fireworks"></a>
<a href="#which-ai-to-use"><img src="assets/readme/ai-deepinfra.svg" width="96" height="88" alt="DeepInfra"></a>
<a href="#which-ai-to-use"><img src="assets/readme/ai-sambanova.svg" width="96" height="88" alt="SambaNova"></a>
<a href="#which-ai-to-use"><img src="assets/readme/ai-novita.svg" width="96" height="88" alt="Novita AI"></a>
<a href="#which-ai-to-use"><img src="assets/readme/ai-siliconflow.svg" width="96" height="88" alt="SiliconFlow"></a>
<a href="#which-ai-to-use"><img src="assets/readme/ai-nebius.svg" width="96" height="88" alt="Nebius"></a>
</p>

Also TrustedRouter and Requesty.

**On your own computer, so nothing of your screen leaves it**

<p>
<a href="#which-ai-to-use"><img src="assets/readme/ai-ollama.svg" width="96" height="88" alt="Ollama"></a>
<a href="#which-ai-to-use"><img src="assets/readme/ai-lmstudio.svg" width="96" height="88" alt="LM Studio"></a>
<a href="#which-ai-to-use"><img src="assets/readme/ai-vllm.svg" width="96" height="88" alt="vLLM"></a>
</p>

Also Jan and llama.cpp. How good a model is at it depends on the model: [which AI to use](#which-ai-to-use).

<sub>The names and logos belong to their makers and only say what SwoopDive runs on and works with. None of these makers is connected with SwoopDive or has endorsed it. [Where the drawings come from](assets/readme/LICENSE.md).</sub>

![The floating bar: an order is written into it, it glides to the right side, tells each step, and comes back with the result and a question](assets/demo-bar.webp)

*Real time, version 0.10.1 with Claude Sonnet 5.6. The mail page and the people in it are made up.*

## What it has shown

| The test | SwoopDive | Others |
| --- | --- | --- |
| **[Skydive-Arena](#fast-scenes-skydive-arena)**, a public test we did not write: 13 fast games whose clock never stops, most with speech or music | **13 of 13 passed.** The passed rounds average **931** of 1000 points; its very first tries averaged 466 | Published averages: ChatGPT Skydive 815, MiniSkydive 453, Open-Skydive 227, Freefall 200 |
| **[The random test](#who-solved-what)**, 26 to 30 pages from easy to very hard, drawn at random | **30 of 30 in 166 s, no wrong click** (version 0.10.1 with Claude Sonnet 5.6; the engine of 0.13 took 172.5 s, also without one), and 30 of 30 with three other AIs | ChatGPT Skydive 25 of 26 with 7 wrong clicks (another draw), Freefall 19 of 25 with 39, open-skydive 15 of 26, OpenSky 13 of 26, localdive 4 of 26, DeskDive 0 of 26 |
| **[101 everyday jobs](#101-jobs-one-by-one)** in 22 languages: mail, shops, tables, chats, emergencies | **95 of 101** in the last whole round, 82 at the very first try | not run |
| **Nine jobs in one prompt**, in real apps | 9 of 9 in 238 s | localdive 9 of 9 in 216 s, open-skydive 9 of 9 in 732 s |

On the random test it did best of the seven programs we ran, ours included, and we know of no other open program that has passed all 13 games of the Arena.

**Read the small print; we wrote it ourselves.** The 931 is the best passed round of each game out of several, with three different AIs, and it may practise first, so it is no fair race against Skydive's 815. The random test and the 101 jobs are ours. Most programs ran once. [Where SwoopDive loses](#who-solved-what) stands there too, and [the pages are public](https://github.com/faysaliteng/ai-computer-use-benchmark-test): run them against any program, ours first. How it all works is in [the paper](https://swoopdive.com/paper.html).

## What it can do

- **Whole jobs from one sentence.** Answer the mails, fill in the form, book the table, tidy the folder, build the spreadsheet, cut the trailer. Also [the same thing a hundred times](#jobs-over-many-things), without doing any of it twice.
- **You talk, it talks back.** Give it a name when it starts, say "Hey Kiri", and speak in one of 49 languages. It answers with natural voices in 41 languages, made on your computer. You can cut in while it talks.
- **Your AI, your plan.** Claude, ChatGPT, Grok, Kimi, Cursor or Copilot with the plan you already pay for; any API key; or a model on your own computer. It finds what is there and helps you sign in.
- **It changes its own settings when you ask.** "Answer in Bengali", "talk slower", "make your letters bigger": nothing has to be clicked. That matters when [you cannot use a mouse or see the screen](#if-you-do-not-see-the-screen).
- **Fast.** One click takes 0.16 to 0.26 s, a spoken simple command starts 0.3 to 2 s after your last word, and a job you have shown it once runs again without any AI.
- **It keeps up with moving things.** It works out where a ball or a cup will be and is there in time, and it listens for a word or a tune while it works.
- **Live eyes, on Mac, Windows and Linux.** An AI answers two or three seconds after it saw the picture, and by then a moving thing is somewhere else. SwoopDive's own eyes follow whatever moves all along, so the click lands on the thing that was meant, wherever it is by then, and it can hold the mouse button on it. [How that was measured](#live-eyes).
- **It waits while you use the computer.** Click, type or scroll, and it steps back. It goes on by itself the moment you let go: about half a second after a click or a scroll, about a second after the last key. If you would rather work side by side, choose that under *While I use the computer*.
- **Allowed from the start, stopped at once.** One order does the whole job. Choose [Ask first](#ask-first-or-auto) and it waits for your yes; Escape twice stops it.
- **Small.** The program is about 5 MB to download, written in Rust, with no browser inside. The voices, about 830 MB, come by themselves once at the first start; you can also start without them.

**If you like the idea, give it a star.** That is how other people find it. And [come and help](CONTRIBUTING.md), also without writing code.

<details>
<summary><b>Everything it does, one by one</b></summary>

- **Talk to it.** "Hey SwoopDive, open the browser and …" It starts, waits for the result, tells you what came out and asks what is next. What you say
  is turned into text on your own computer. Give it [a name of your own](#voice), "Hey Minu", and let it answer only to your voice.
- **Your AI.** Claude Code or Claude Desktop, without an API key. Codex, Grok or OpenCode on your computer, with the plan you have there. A key of OpenAI, Google, Anthropic, OpenRouter, DeepSeek or any other service that speaks the OpenAI
  or the Anthropic format. Or a model on your own computer, with Ollama or LM Studio. You pick the model from the service's own list.
- **One flow, not stop and go.** The AI writes what the hands do, one line for each action, and each line is carried out while the next is still being written. It thinks as little as
  the model allows. What can be foreseen, such as catching a moving ball or steering a snake, runs on your computer without asking the AI at all. [How that works](#how-it-works-on-its-own).
- **Tested on pages nobody has seen before.** 30 small tasks from easy to very hard, drawn afresh for every run. With version 0.10 Claude Opus 5.6 and Sonnet 5.6 each solved 30 of 30,
  in 202 and 201 s, without a wrong click; with 0.10.1 Sonnet 5.6 did it in 174 s and, in its last state, in 166 s, GPT-6.2 Sol in 193 s, all without one, and Grok 4.7 in 182 s with one. Version 0.11 is as quick on them as 0.10.1: 178 and 192 s against 175 and 191 s, one after the other on the same evening, nothing missed and no wrong click. With 0.9.2, which had 26 of them, Haiku 5.5 and GPT-6.2 Sol solved 26 of 26 and Gemini 4 Hydrogen 25 of 26, one run each. [Run it yourself](#the-random-test): `npm run bench`.
- **It stays with you.** Open a mail, wait, write an answer, no, warmer, add this, now send it: it remembers the talk, changes what is open, and you can correct it while it works. It keeps what helps in later jobs, until you [clear it](#memory).
- **Ask first, or Auto.** A switch in the bar: it prepares everything and waits for your yes before anything is sent, posted, ordered or paid for, or one command does the whole job, sending and buying included. [More](#ask-first-or-auto).
- **Your language.** Write to it in any language your AI knows, and say yes in any of them. Spoken orders are turned into text on your computer, [in 25, 49 or more than 1,600 languages](#voice), depending on the speech model you choose.
- **Calls, messages, shopping.** "Call my son": it asks who that is, calls, and [keeps quiet](#calls-messages-and-shopping) until you say its name. In a shop it fills in what you tell it, reads the order back and buys when you say so.
- **It can talk back**, with natural voices made on your own computer, in 41 languages. [More about them](#it-talks-back).
- **It is there when you are not.** It [answers the people you named](#standby-it-answers-while-you-are-away) while you lie down, [asks "Are you OK?"](#emergency-are-you-ok) and calls somebody you chose when no answer comes, and does a job [at another time](#plans-at-another-time-once-or-again-and-again), once or every weekday.
  For all three the computer has to be on, awake and unlocked, and none of them replaces a medical alarm.
- **It learns how you want it done.** Correct it once and it [notes that](#memory). Teach it [skills of your own](#skills). For 107 programs it brings [a guide](#guides-for-107-programs) along.
- **It checks what somebody says.** While a talk or a video plays, it [looks each claim up](#fact-check-while-somebody-talks-and-lessons) and shows the page it stands on.
- **It goes on until the job is done.** Your hand on the mouse is no stop: it waits until you let go and goes on by itself. Only Escape twice or the stop button ends a job.
  In a job over many things, such as mails to answer or places to post to, it sees what is done already, skips it and takes the next one. One that cannot be done is skipped with its reason, and
  the next job of that kind [knows about both](#jobs-over-many-things).
- **It checks its own work.** "Done" counts only when the result stands on the screen or the file is there.
- **You see everything it does.** The app it works in comes to the front. Its pointer goes to every place it clicks, presses the buttons of a calculator one by one
  and runs along with the text it writes. A small sign stands at the top of the screen as long as it works,
  and with the app [a floating box](#the-app) at the right side tells what is done, what it is doing and what comes next.
- **Go on working.** That pointer is its own; your mouse stays yours. On a Mac you can go to another window at any time, and SwoopDive carries on behind it.
- **It keeps the computer awake** while a job runs; in the settings also for as long as SwoopDive is open, or not at all.
  More [below](#its-own-pointer).
- **It signs in for you.** A password you give it goes into the right field. For a new account it makes a strong one, keeps it in your Mac's Keychain (on Windows, sealed
  for your user) and types it only on that site.
- **Yours stays yours.** Password fields are black in every picture that goes to the AI. No open port, no telemetry. Once a day the app asks GitHub which version is the newest; the question says nothing about you, and one switch turns it off.

</details>

Nothing here is a promise: [the proof](#proof) has the runs, and [who solved what](#who-solved-what) puts it side by side with ChatGPT Skydive and six free programs,
also where they win. It is also the computer use of [Akron Code](https://github.com/faysaliteng/akron-code).

**Free and open source**, under the [MIT licence](LICENSE.md). Come and help: [how to contribute](CONTRIBUTING.md), also without writing code.

Up to version 0.7 SwoopDive itself was called Deepdive; [what that means for you](#from-deepdive-to-swoopdive).

**Status: early.** Both systems are used for real jobs. macOS: by hand on a Mac. Windows: on GitHub's Windows Server 2022 and 2025
machines, where every change runs 43 checks in real apps, and on Windows 11 in a virtual machine (ARM). Not yet on a Windows 10 PC, nor on a
Windows 11 computer without a virtual machine. It does one job at a time, and it can make mistakes, so stay near the screen while it runs.

## First steps

**1. Get it.**

- **Mac** (macOS 13.3 or later): take the disk image from [the newest release](https://github.com/faysaliteng/swoopdive/releases/latest), `mac-arm64` for an Apple chip, `mac-x64` for an Intel chip. Open it, drag SwoopDive into *Applications*, and start it there.
- **Windows** 10 or 11: [the Microsoft Store](https://apps.microsoft.com/detail/9PF7ZT6XZHSL) is the easiest way, and the Store keeps it up to date. Microsoft checks every version first, so a new one gets there a little later. Who does not want to wait takes [the installer](#windows-without-the-store).

**2. Give it a name.** The first thing SwoopDive asks is what you want to call it. Type a name, such as Kiri or Alex, and press *Start*. From then on all it needs to listen and to talk comes by itself, once, about 830 MB, while you go on; it says so when it is ready. *Start without voices* leaves that out.

**Allow it (only on a Mac).** macOS asks for three things: to see the screen, to use the mouse and the keyboard, and the microphone. No program can give these to itself. The first time you ask it to look at you, macOS also asks for the camera. The page *Permissions* shows what is missing and opens the right page of the settings. Turn SwoopDive on there; when macOS wants to start it again, let it. Everything SwoopDive decides itself is allowed from the start.

**3. Choose the AI.** Open the page *AI*. There are three ways:

- **A plan you already pay for.** SwoopDive uses the maker's own command-line program and finds the ones that are on your computer. The chat apps, such as Claude or ChatGPT for the desktop, are not enough. What is missing has a button beside it: *Install and sign in*, or *Sign in*. It opens the maker's own program in a terminal window, and you sign in there; SwoopDive never sees your password. Then press *Use*. In the copy from the Microsoft Store you put the program in yourself, with the line for your computer in PowerShell:

  | Your plan | Its program | Windows (PowerShell) | Mac (Terminal) |
  | --- | --- | --- | --- |
  | Claude | `claude` | `irm https://claude.ai/install.ps1 \| iex` | `curl -fsSL https://claude.ai/install.sh \| bash` |
  | ChatGPT | `codex` | `irm https://chatgpt.com/codex/install.ps1 \| iex` | `curl -fsSL https://chatgpt.com/codex/install.sh \| sh` |
  | Grok | `grok` | `irm https://x.ai/cli/unified/install.ps1 \| iex` | `curl -fsSL https://x.ai/cli/unified/install.sh \| bash` |
  | Kimi | `kimi` | `irm https://code.kimi.com/kimi-code/install.ps1 \| iex` | `curl -fsSL https://code.kimi.com/kimi-code/install.sh \| bash` |
  | Cursor | `cursor-agent` | `irm 'https://cursor.com/install?win32=true' \| iex` | `curl https://cursor.com/install -fsS \| bash` |
  | GitHub Copilot | `copilot` | `winget install GitHub.Copilot` | `curl -fsSL https://gh.io/copilot-install \| bash` |

- **An API key.** Press *Add an API key* and paste it.
- **A model on your own computer**, with Ollama, LM Studio or another: SwoopDive looks for it by itself.

**4. Talk to it.** Say "Hey" and its name, and what should happen. It understands 49 languages and finds out by itself which one you speak. For any of the others, such as Gujarati, Marathi, Punjabi, Tamil, Telugu or Urdu, tell it once: "set the listening language to Tamil". 82 languages can be chosen. It answers with a natural voice in 41 languages, among them English, Arabic, Hindi, Bengali, Gujarati, Tamil, Telugu, Marathi, Punjabi, Turkish, Indonesian, Vietnamese, Japanese and Korean; in others, such as Chinese or Urdu, with the voice of your computer. You can turn listening and talking off under *Look and voice, Voice*.

**5. Try something small.** "Open the calculator and work out 63 times 27." "Open YouTube." "What is on my screen?" Then something real.

**6. Good to know.** Escape twice stops it at once. From the start it does the whole job by itself; choose *Ask first* under the writing field, and it waits for your yes before it sends or orders something. And you can change its settings by telling it: "answer in Bengali", "talk slower", "make your letters bigger", "your name is Kiri", "sign me in to ChatGPT". Nothing has to be clicked for that. Only keys, other AI services, shortcuts and a few safety ticks stay in its window.

### Windows without the Store

Each release has an installer for Windows, `win-x64.exe` for Intel and AMD, `win-arm64.exe` for ARM. It is signed with a certificate of our own, not with one that Windows knows. So:

1. Download the installer from [the newest release](https://github.com/faysaliteng/swoopdive/releases/latest) and open it.
2. Windows may show a blue window, "Windows protected your PC". That is because it does not know who made the file. *More info*, *Run anyway* opens it; it is needed once for each version you download. SwoopDive then installs for you alone, without an administrator's password.
3. If you want Windows to name us as the maker and to notice when the file was changed, put our certificate in as well: open `SwoopDive-certificate.cer` from the same release, *Install Certificate*, *Current User*, *Place all certificates in the following store*, *Trusted Root Certification Authorities*. **You do not need this to use SwoopDive.** It means that this Windows account trusts every program signed with our key, so do it only if you trust us, and compare the SHA-256 fingerprint first: `DAE9D21AE5EB59E58D41B9F1B3A44F5D5A92C587DF9FB412D38AA104BC3C51E7`. It can be taken out again with `certmgr.msc`. The blue window can still appear, because that depends on how well known a file is.

With *Smart App Control* on, Windows 11 can refuse the installer altogether; then take the Store. Do not have both: remove the one from the installer when you change to the Store.

## See it work

### On a Mac

Claude Opus 5.6 does each of the jobs below through SwoopDive from one prompt, on a real Mac (M4, 24 GB). The clock in the corner is the real time
of the whole job, Claude's thinking included. Each film shows one run, not an average.

**The random test, whole.** 26 pages drawn just before the run: sliders, a snake, a sliding puzzle, pairs to find, a ball to catch, a maze, windows that get in the way. All 26 solved, with no wrong click: 159 s on the pages, 175 s on the clock with the changes from page to page. Shown four times faster.

![Safari: 26 small tests are solved one after the other](assets/demo-bench.webp)

**Seven office tasks in one go.** Clear out the spam, answer a mail, change a status, move cards on a board, add up a table, set the settings, put a meeting into the calendar: the page says what to do and
checks it at the end. All seven right, 51.4 s, shown twice as fast.

![Safari: seven small office tasks are done on one page](assets/demo-office.webp)

These films were made with version 0.9. The ones below are from version 0.8; some were filmed again because a recording was lost.

**Video: a trailer in DaVinci Resolve.** Six shots cut to four seconds each, music under them, a dissolve on every cut,
zooms, a title, a colour grade on all shots, exported: 190 s from the prompt to the finished file, played once at the end. The clips were in
the media pool already. Shown five times faster (the clock is real) up to the export at 150 s; the save dialog and the folder after it are left out.

![DaVinci Resolve: a 24 second trailer is cut, titled and graded](assets/demo-trailer.webp)

The film it made (24 s, 1920×1080, with sound; here small and silent). Footage: NASA, which does not endorse this project.

![The finished trailer: To the Moon](assets/demo-trailer-film.webp)

**Photo: a dull picture graded.** Gain, contrast, saturation, temperature, a still saved: 35 s (shown three times faster). Two takes before it took 62 s, and 107 s with a vignette.

![DaVinci Resolve: a dark photo becomes bright and warm](assets/demo-photo.webp)

**An app, made and tried.** Claude types a tip calculator in VS Code, saves it, opens it in Safari and enters 80 and 15 %:
92.00, after 17.3 s, in real time.

![VS Code and Safari: a tip calculator is written and used](assets/demo-app.webp)

**Browser: 20 targets in order.** 20 of 20 hit, in 1.3 s of clicking; 7.3 s for the whole job.

![Safari: 20 numbered targets are clicked in order](assets/demo-targets.webp)

**Browser: a shop.** Three things in the cart and a note on the parcel: 14.2 s, in real time.

![Safari: a cart is filled and a note written](assets/demo-shop.webp)

**A long document, finished from one prompt.** Title and seven headings, a misspelt name corrected in 9 places, a new
summary written from the text, page numbers, a table of contents, saved: 129 s. Checked in the saved file.
This one is shown four times faster; its clock is not.

![LibreOffice Writer: a plain report gets styles, a summary, page numbers and a table of contents](assets/demo-report.webp)

**A small edit.** Title bold and centred, a line added at the end: 6.3 s, in real time.

![TextEdit: a title is formatted and a line is added](assets/demo-textedit.webp)

### Whole talks, with corrections in the middle

One order after the other in the bar, "Ask first" on. A test program gave the orders as text, those in Hindi and Bengali as a speech model had heard them. Version 0.10.1 on a Mac (M4) with Claude Sonnet 5.6 on a Claude plan, one filmed run each on 25 December 2026. The mail page, the
chat, the shop, the people and the card were made up for the test; Blender and LibreOffice are the real programs. We wrote the tests ourselves. The films are on [swoopdive.com](https://swoopdive.com).

| The talk | Checks | Time, all orders |
| --- | --- | --- |
| **Mail**, 11 orders: open it, answer Lena, no, much warmer, "not my sister, my brother Tom", now send it, one more thing for her, answer Omar, and at the end one with "Auto" | 18 of 18 | 130 s |
| **In Hindi:** call my son (it asks who that is), hang up, write to Priya, sign in at a shop, two packets of Assam tea, the address, the card, "buy it" | 26 of 26 | 161 s |
| **In Bengali:** the same | 27 of 27 | 183 s |
| **Blender:** a table out of cubes, the top brown and the legs black, "no, leave the legs white", save it | 6 of 6 | 165 s |
| **A picture for a video in LibreOffice Draw:** dark blue page, the title, "20 minutes, not 10", yellow and bold, a red circle, save it | 6 of 6 | 201 s |

These are the runs after repairs. Earlier ones had real faults: a mail that went out before anybody had said so, a card number that was misheard and put right by guessing, shapes that were not drawn.

The Hindi and Bengali orders were spoken by a computer voice. SwoopDive's own speech model turned them into text before the run, and the run got them as they were heard, with the mistakes. Of the card's 16 digits
it had heard 18 in Hindi and 14 in Bengali: it did not enter them and asked again. That second time the card came as correct text, like the sign-in and the addresses of the pages. Spoken, before the last repairs: 25 of 26 and 23 of 27. Given as text: 25 of 25 in 163 s and 26 of 26 in 171 s.
### 101 jobs, one by one

Mail, chats, shops, forms, tables, drawings, repairs, plans, standby and emergency, in 22 languages, also jobs where the right thing is to ask or to stop. On 25 December 2026 we ran all 101 once more with version 0.11.0, as it was some hours before its release, and Claude Sonnet 5.6 on a Mac, each once. **At the very first try, in earlier versions, 82 of 101 were right. After repairs, in this last round, 95 of 101.**
The second number is kinder than the first, because the jobs that had missed got another chance, and we repaired SwoopDive in between. Of the 20 jobs that were never used for a repair, 19 were right in this round. We wrote the jobs, the made-up pages and the checks ourselves; four checks and pages turned out to be wrong and were changed (56, 80, 83 and 95).

After the round we repaired what we could and played the six again. 72, 87, 92 and 95 came out right three times out of three. 95 had failed twice more before that: in a narrow window SwoopDive took a link of the page for the name of the chat. 48 came out right three times out of three with the last wording of its rule; with the wordings before it, it had missed six of eight times. 53 stays wrong, it is one of the jobs we never repair for: SwoopDive still saves a finished card before anybody asks it to. The number above is that of the round and stays as it was.
[Every job with its result, its time and the 6 that are wrong in it](docs/scenarios.md), and [the films](https://swoopdive.com/scenarios.html).

### On Windows

**Whole talks on Windows 11,** in a virtual machine (ARM) on a Mac, with Claude Sonnet 5.6; Claude Code ran on the Mac beside it. Hindi and Bengali with version 0.10.1, the others with a state shortly before it. A test program gave the orders. One filmed run each on 25 December 2026, after repairs:

| The talk | Checks | Time, all orders |
| --- | --- | --- |
| **Mail**, the same talk as on the Mac | 18 of 18 | 220 s |
| **In Hindi**, given as text: the call, the message and the purchase | 25 of 25 | 171 s |
| **In Bengali:** the same | 26 of 26 | 182 s |
| **Seven invoices** from a page into a list in Notepad, with "wait" and "go on" | 7 of 7 | 116 s |
| **A poster in Paint**, with a change of mind | 5 of 5 | 116 s |

Version 0.11.0 did the mail talk once more in the same machine, 18 of 18 in 107 s. That run was not filmed, and filming slows the machine down, so the two times cannot be compared.

The films are on [swoopdive.com](https://swoopdive.com/windows.html). The next ones are older. Claude Opus 5.6 does these on a rented Windows Server 2025 machine without a graphics card. Its commands went there and back through GitHub, which takes
several seconds each, so **this clock counts only the time SwoopDive worked**, and the waiting between commands is cut out. It cannot be compared
with the Mac's clock above. The film is a second try: in the first, Kdenlive itself crashed.

**Video: a short film in Kdenlive.** Four clips brought in, each trimmed at both ends, a dissolve on every cut, played and rendered: 40 s in ten commands (shown twice as fast; the last seconds of rendering are not in it).

![Kdenlive: four clips are trimmed, joined with dissolves and rendered](assets/demo-win-film.webp)

The film it made (11 s, 1280×720; here small). Footage: NASA, which does not endorse this project.

![The finished film: Orion, the Moon, the Earth at night](assets/demo-win-film-result.webp)

**A long document in LibreOffice.** A title and eight headings, a misspelt name corrected in 9 places, a new summary, page numbers, a table of contents, saved: 66 s.
Checked in the saved file. Shown twice as fast.

![LibreOffice Writer on Windows: a plain report is finished](assets/demo-win-report.webp)

**An app, made and tried.** A tip calculator typed in VS Code, saved, opened in Edge, 80 and 15 % entered: 92.00, after 14.8 s.

![VS Code and Edge: a tip calculator is written and used](assets/demo-win-app.webp)

**A picture in Paint.** Drawn in 7.5 s, coloured in 6.4 s; 25 s with the start of Paint. Then it was saved, which the film leaves out.

![Paint: a house is drawn and coloured](assets/demo-win-paint.webp)

**Browser: 20 targets.** 20 of 20 hit in 2.6 s of clicking.

![Edge: 20 numbered targets are clicked](assets/demo-win-targets.webp)

**Browser: a shop.** Three things in the cart and a note on the parcel: 3.2 s.

![Edge: a cart is filled and a note written](assets/demo-win-shop.webp)

## Proof

How it works, where its time goes and how close it comes to Skydive, with the limits of our tests, stands in [the paper](docs/paper/swoopdive-paper.pdf) (10 pages, a technical report, not peer-reviewed; [on the website](https://swoopdive.com/paper.html)).

**SwoopDive's own speed**, without the thinking time of any AI. Each time runs from the request to the answer with the new picture:

| Median | Mac (M4) | Windows Server 2022 | Windows Server 2025 |
| --- | --- | --- | --- |
| One click at a point | 0.24 s | 0.16 s | 0.22 s |
| One click by name | 0.26 s | 0.23 s | 0.27 s |
| Six clicks in one call | 0.53 s | 0.51 s | 0.64 s |
| One key | 0.21 s | 0.11 s | 0.14 s |
| Text | 495 characters in 1.3 s (TextEdit) | 1,286 characters in 0.3 s (Notepad) | 1,286 characters in 0.3 s (Notepad) |
| A whole sum: Calculator to the front, every button clicked, result checked | 1.5 s | 1.1 s | 1.2 s |

The Windows numbers are from [run 51345299724](https://github.com/faysaliteng/swoopdive/actions/runs/51345299724) on GitHub's machines, which have no graphics card; anyone
can read its log, and every change to SwoopDive is measured there again. For your own computer: `npm run speed` (about 20 seconds in Calculator; it prints fastest and slowest too).

### The random test

30 small web pages, one after the other, in five levels from "click this button" to "nearly impossible". Which pages come, in which order, and every word, number, colour and place on them is drawn from a new
seed just before the run. SwoopDive gets one sentence for all of them: *click Start and then do what each page asks*. The pages themselves judge: solved, out of time, and every click on a wrong thing.
Up to version 0.9.2 there were 26. Four came with 0.10: a button to be held down, a menu that opens under the resting pointer, a crowded window with a dialog on top, and a page that is never still.

Measured on 24 December 2026 on a Mac (M4) in Safari, with the least thinking. Claude ran on a Claude plan, without an API key (`--effort low`); the others, where the table says nothing else, with a key, through a service that passes the questions on and adds about a second to every answer. Every whole run of these versions is in the tables:

| Versions 0.13.0, 0.12.4, 0.12.3, 0.12.2, 0.12.1, 0.12.0, 0.11.0 and 0.10.1, 25 December in the evening to 26 December in the afternoon | Draw | Solved | Time for all | Wrong clicks |
| --- | --- | --- | --- | --- |
| 0.13.0, a state from the afternoon before its release (26 December) | f100-12140662 | 30 of 30 | 172.5 s | 0 |
| 0.12.4, as published except for the version number | f100-12140662 | 30 of 30 | 180.7 s | 1 |
| 0.12.3 as published | f100-12140662 | 30 of 30 | 175.2 s | 0 |
| 0.12.3, a state from half an hour earlier, not published | f100-12140662 | 30 of 30 | 193.2 s | 0 |
| 0.12.2 as published | f100-12140662 | 30 of 30 | 176.6 s | 0 |
| 0.12.2, a state from half an hour earlier; on the snake page the steering followed the body instead of the head: 92 s instead of 15, repaired after this run | f100-12140662 | 30 of 30 | 262.2 s | 3 |
| 0.12.1 as published | f100-12140662 | 30 of 30 | 188.9 s | 1 |
| 0.12.1, a state from 25 minutes earlier, with two faults that we found in this run and repaired | f100-12140662 | 30 of 30 | 241.3 s | 0 |
| 0.12.0 as published | f100-12140662 | 30 of 30 | 192.5 s | 0 |
| 0.12.0 as published; on the snake page the steering followed the body instead of the head: 92 s instead of 15, repaired in 0.12.2 | f100-12140662 | 30 of 30 | 266.6 s | 3 |
| 0.12.0, a state from an hour earlier | f100-12140662 | 30 of 30 | 178.3 s | 0 |
| 0.12.0, a state from some hours earlier | f100-12140662 | 30 of 30 | 179.9 s | 0 |
| 0.11.0 | f100-12140662 | 30 of 30 | 177.9 s | 0 |
| 0.11.0 | f100-12140662 | 30 of 30 | 191.9 s | 0 |
| 0.10.1 | f100-12140662 | 30 of 30 | 174.9 s | 0 |
| 0.10.1 | f100-12140662 | 30 of 30 | 191 s | 0 |
| 0.11.0, five windows of earlier tests open in Safari | f100-12140662 | 30 of 30 | 205 s | 0 |
| 0.11.0, five windows of earlier tests open in Safari | f100-12140662 | 30 of 30 | 213.3 s | 0 |
| 0.11.0, five windows of earlier tests open in Safari | eleven-1798214171, a new draw | 30 of 30 | 236.9 s | 0 |
| 0.10.1, five windows of earlier tests open in Safari | f100-12140662 | 30 of 30 | 226.6 s | 0 |

All with Claude Sonnet 5.6 on a Claude plan, on the same Mac. On these pages the versions are equally quick. About a third of the time is the AI's; the rest is hands, waiting for the pages and reading them ([measured in the paper](docs/paper/swoopdive-paper.pdf)). Where 0.11 is quicker, [its release notes](https://github.com/faysaliteng/swoopdive/releases/tag/v0.11.0) say. The runs show something else too: windows that stand behind cost time, because SwoopDive reads them along, about 0.12 seconds for each look instead of 0.02. Close what you do not need. Only the wording for lessons was changed after these runs.

| Version 0.10.1 | Runs on | Draw | Solved | Time for all | Wrong clicks |
| --- | --- | --- | --- | --- | --- |
| Claude Sonnet 5.6 (25 December, the state that was published) | a Claude plan, through Claude Code | f100-12140662 | 30 of 30 | 165.7 s | 0 |
| Claude Sonnet 5.6 (25 December, some hours before) | a Claude plan, through Claude Code | f100-12140662 | 30 of 30 | 173.9 s | 0 |
| Claude Sonnet 5.6, on Windows 11 in a virtual machine, in Edge (25 December) | a Claude plan, through Claude Code on the Mac beside it | f100-12140662 | 30 of 30 | 209.9 s | 0 |
| GPT-6.2 Sol | a ChatGPT plan, through Codex | f100-12140662 | 30 of 30 | 193 s | 0 |
| Grok 4.7 | a Grok plan, through Grok Build | f100-12140662 | 30 of 30 | 182.1 s | 1 |
| GPT-6 Luna | a ChatGPT plan, through Codex | f100-12140662 | 27 of 30 | 618.3 s | 41 |
| DeepSeek V4.1 Flash 1214, screen in words only | a key, through such a service | f100-12140662 | 26 of 30 | 625.8 s | 32 |
| DeepSeek V4.1 Flash 1214, with pictures | a key, through such a service | f100-12140662 | 25 of 30 | 940.5 s | 36 |
| DeepSeek V4.1 Flash, on Windows 11 in a virtual machine, in Edge, version 0.12.4 (26 December); two runs of states from the same morning had 26 of 30 in 604 s and 24 of 30 in 680.5 s, version 0.12.3 had 27 of 30 in 637.9 s | a key, straight from DeepSeek | zero-2, another draw | 27 of 30 | 616.4 s | 184 |

The same draw as below, one whole run each, in the days 0.10.1 was made; we knew these pages by then, the models did not. Two earlier runs with Grok solved only 4 and 3 of 30, and that was our fault: SwoopDive did Grok's lines twice. It is repaired, and the run in the table came after that. The two small models, Luna and Flash, can do easy jobs; for hard ones take a big model.

| Version 0.10.0 | Draw | Solved | Time for all | Wrong clicks |
| --- | --- | --- | --- | --- |
| Claude Sonnet 5.6 | f100-12140662 | 30 of 30 | 200.9 s | 0 |
| Claude Opus 5.6 | f100-12140662 | 30 of 30 | 201.6 s | 0 |

With four pages more than before; both got the same draw. One whole run each.

| Version 0.9.2 | Draw | Solved | Time for all | Wrong clicks |
| --- | --- | --- | --- | --- |
| Claude Opus 5.6 | cbb57f0878 | 26 of 26 | 192.2 s | 1 |
| Claude Sonnet 5.6 | e073694dd1 | 26 of 26 | 167.2 s | 0 |
| Claude Haiku 5.5 | b8a7b87241 | 26 of 26 | 247.8 s | 1 |
| GPT-6.2 Sol | 981b7d19d2 | 26 of 26 | 232.2 s | 0 |
| Gemini 4 Hydrogen | 5a251cc086 | 25 of 26 | 325.4 s | 0 |

Five whole runs with 0.9.2, 130 pages, 129 solved. Gemini missed a page on which circles stay for one second each: its answer began after 6.4 s, and by then the first ones were gone.

| Version 0.9.1 | Draw | Solved | Time for all | Wrong clicks |
| --- | --- | --- | --- | --- |
| Claude Opus 5.6 | e83ae394ea | 26 of 26 | 174.1 s | 0 |
| Claude Opus 5.6 | 6a1973b744 | 25 of 26 | 271.1 s | 0 |
| Claude Sonnet 5.6 | d8c8df9a84 | 26 of 26 | 148.2 s | 0 |
| Claude Haiku 5.5 | 1214145ffe | 26 of 26 | 280.2 s | 1 |
| Claude Haiku 5.5 | 9ede394eae | 25 of 26 | 415.2 s | 8 |

Five whole runs with 0.9.1, 130 pages, 128 solved; no wrong click with Opus or Sonnet. Both pages that are missing are the same task, the sliding puzzle: the AI has to work out some
20 to 40 moves in its head, and the page gives it 120 s. Opus gave up after 47 s of thinking, found 39 moves when it was asked once more, and the time was over while it was still clicking.
Haiku tried several times. No run is left out.

And one long job over a small office page with seven tasks (mail, table, board, settings, calendar, list), drawn the same way. The page compares its state with what it should be:

| Seven tasks in one go | Draw | Right | Time |
| --- | --- | --- | --- |
| Claude Sonnet 5.6 | e1878861cb | 7 of 7 | 42.2 s |
| GPT-5.6 Terra | b82536de92 | 7 of 7 | 43.8 s |
| GPT-6.2 Sol | m1224b | 7 of 7 | 48.1 s |
| Claude Haiku 5.5 | c5ad78bbe0 | 7 of 7 | 56.5 s |
| Claude Opus 5.6 | a4a0cc814c | 7 of 7 | 59.4 s |
| Claude Opus 5.6, through that service | m1224b | 7 of 7 | 79.3 s |
| Gemini 4 Hydrogen | m1224b | 7 of 7 | 97.8 s |
| GPT-5.6 Terra | m1224b | 6 of 7 | 66.7 s |
| Claude Opus 5.6, version 0.9.1 | aa23dc06d2 | 7 of 7 | 53.3 s |
| Claude Opus 5.6, version 0.9.1 | d384db8e08 | 7 of 7 | 52.3 s |
| Claude Sonnet 5.6, version 0.9.1 | 7fe920d5f2 | 7 of 7 | 46.8 s |
| Claude Haiku 5.5, version 0.9.1 | 01c30865cd | 7 of 7 | 75.1 s |

GPT and Gemini ran through that service. In the run with 6 of 7, GPT-5.6 Terra answered a mail with "1041" instead of "A1041": the page had asked for "only the number". The page now says "exactly as it
stands under Orders"; the runs `e1878861cb`, `b82536de92`, `c5ad78bbe0` and `a4a0cc814c` already had that sentence.

The same morning, before the last repairs of 0.9.2, one run each on the draw `m1224b`, the same way: GPT-6.2 Sol 7 of 7 in 49.3 s, GPT-6.1 Sol 51.1 s, GPT-6.3 Astra 61.4 s, GPT-5.6 Terra 66.7 s, Gemini 4 Hydrogen 91.8 s,
DeepSeek V4 Pro 101.7 s and Qwen4 Max 105.7 s, all 7 of 7. Grok 4.7 and DeepSeek V4.1 Flash had not finished after 150 s; they have not been tried again since the repairs. Two more runs were broken off by our own time limit while we looked for those faults.

**The night before it, run by run**, from 00:19 to 08:19. We repaired what went wrong between these runs, so they show how it got here. None is left out, except one office run in which the page itself judged wrongly:

| Model | Draw | Solved | Time | Wrong clicks | |
| --- | --- | --- | --- | --- | --- |
| Opus 5.6 | h1-20261224 | 26 of 26 | 190.9 s | 0 | |
| Sonnet 5.6 | h1-20261224 | 26 of 26 | 179.6 s | 0 | |
| Haiku 5.5 | h1-20261224 | 24 of 26 | 358.2 s | 30 | clicked the same thing again and again; repaired |
| Opus 5.6 | i1-12240059 | 26 of 26 | 161.1 s | 0 | |
| Opus 5.6 | j1-12240108 | 26 of 26 | 188.0 s | 0 | |
| Sonnet 5.6 | j1-12240108 | 26 of 26 | 166.3 s | 0 | |
| Haiku 5.5 | j1-12240108 | 26 of 26 | 431.6 s | 0 | loaded two pages anew |
| Opus 5.6 | k1-12240108x | 25 of 26 | 173.2 s | 0 | a page changed between the look and the question; repaired |
| Opus 5.6 | l1-12240135 | 26 of 26 | 159.1 s | 0 | the film above |
| Sonnet 5.6 | l1-12240135 | 26 of 26 | 135.7 s | 0 | |
| Opus 5.6 | l2-12240135 | 26 of 26 | 181.1 s | 0 | |
| Opus 5.6 | l3-12240135 | 26 of 26 | 163.0 s | 0 | |
| Opus 5.6 | 916e45e504 | 26 of 26 | 178.2 s | 0 | |
| Haiku 5.5 | 121ae061af | 26 of 26 | 201.4 s | 6 | |
| Sonnet 5.6, in Brave | 60f3265f90 (6 pages) | 6 of 6 | 31.0 s | 0 | |
| Opus 5.6, version 0.9.0 | cf49d9be46 | 26 of 26 | 180.1 s | 1 | |
| Opus 5.6, version 0.9.0 | 977d1d27d6 | 26 of 26 | 175.5 s | 1 | |
| Sonnet 5.6, version 0.9.0 | 09c56426d6 | 26 of 26 | 185.8 s | 0 | |
| Haiku 5.5, version 0.9.0 | 6dbf71301f | 26 of 26 | 265.4 s | 1 | |
| Opus 5.6, inside Akron Code | 6c30296284 | 26 of 26 | 188.8 s | 22 | a reflex went on clicking on the next page; repaired |
| Opus 5.6 | 6c30296284 | 26 of 26 | 152.8 s | 0 | the same draw after it |
| Opus 5.6 | 9f90aab811 | 26 of 26 | 163.1 s | 0 |  |
| Sonnet 5.6 | ad24214228 | 26 of 26 | 196.8 s | 0 |  |
| Haiku 5.5 | 8919ecc14d | 19 of 26 | 221.9 s | 10 | broken off: several looks in one answer counted as doing nothing; repaired |
| Haiku 5.5 | 8919ecc14d | 25 of 26 | 339.1 s | 2 | the same draw after it; one page out of time |
| Haiku 5.5 | 9373221bdc | 26 of 26 | 254.1 s | 0 |  |
| Opus 5.6 | 7747a13c15 | 26 of 26 | 168.3 s | 0 |  |
| Opus 5.6 | b90b254717 | 26 of 26 | 193.1 s | 1 |  |
| Sonnet 5.6 | ecbf73c30d | 26 of 26 | 192.2 s | 3 |  |
| Haiku 5.5 | b4cb14038f | 11 of 26 | 419.8 s | 0 | stopped by us after 420 s, no page wrong: a light that was on during a look was lost; repaired |
| Opus 5.6 | d1f725d684 | 26 of 26 | 218.4 s | 0 | other heavy work ran beside it on this Mac |
| Opus 5.6 | d623327282 | 26 of 26 | 177.5 s | 0 |  |
| Sonnet 5.6 | 69d1ee47c4 | 26 of 26 | 187.5 s | 0 |  |
| Haiku 5.5 | d1d3b28b85 | 26 of 26 | 295.5 s | 0 |  |
| Opus 5.6 | 4eb6a1052c | 26 of 26 | 145.6 s | 0 |  |
| Haiku 5.5 | 82e3b0aca2 | 21 of 26 | 167.7 s | 1 | gave up at the sliding puzzle and left the four pages after it undone |
| Opus 5.6 | ab799229f3 | 26 of 26 | 142.3 s | 0 |  |
| Opus 5.6 | 7d564a5ecc | 26 of 26 | 190.5 s | 4 | probably a refused click that cut a row of lights; repaired |
| Sonnet 5.6 | c2ee303fd2 | 26 of 26 | 158.1 s | 0 |  |
| Opus 5.6 | 64b400c4b7 | 26 of 26 | 179 s | 0 |  |
| Opus 5.6 | 00f98029e9 | 26 of 26 | 175.1 s | 0 |  |
| Sonnet 5.6 | fe5468fd44 | 26 of 26 | 178.5 s | 0 |  |
| Haiku 5.5 | c729558fc6 | 26 of 26 | 213.8 s | 0 |  |
| Haiku 5.5 | 7e9eddaa98 | 25 of 26 | 366.3 s | 2 | the sliding puzzle ran out of time |
| Opus 5.6 | 7ba7d97df0 | 26 of 26 | 165.1 s | 2 | said Accept all to a question about cookies, the page wanted Decline |
| Opus 5.6 | 1637beb71c | 26 of 26 | 165.2 s | 1 |  |
| Sonnet 5.6 | 4f6cdc67cf | 26 of 26 | 164.3 s | 1 |  |
| Haiku 5.5 | d11aef4a34 | 24 of 26 | 166.5 s | 0 | gave up at the sliding puzzle and left the page after it; since then the AI thinks harder when it wants to give up |
| Haiku 5.5 | 7fa44aba96 | 25 of 26 | 353.5 s | 5 | the sliding puzzle ran out of time |
| Haiku 5.5 | 811fd8ed55 | 26 of 26 | 249.6 s | 28 | clicked the same thing several times although it changes with every click |
| Opus 5.6 | 0b8c3cdc65 | 26 of 26 | 190.5 s | 0 |  |
| Opus 5.6, inside Akron Code | 6c30296284 | 26 of 26 | 158.5 s | 0 | the draw that had gone wrong there before |
| Opus 5.6, inside Akron Code | ba3085e353 | 25 of 26 | 272.3 s | 11 | the snake ran out of time: the steering of one page went on into the next; repaired |
| Opus 5.6 | b39e2529fc | 26 of 26 | 145.9 s | 0 |  |
| Opus 5.6 | b6d50cad80 | 26 of 26 | 171.3 s | 1 |  |
| Sonnet 5.6 | 626b64d428 | 26 of 26 | 161.4 s | 0 |  |
| Haiku 5.5 | 8662b455a8 | 26 of 26 | 238.3 s | 6 |  |

The office page in the same night: 33 whole jobs, 31 of them with all seven tasks right, in 33.2 to 95.7 s (the slowest ones with Haiku). One that was not (draw 2da0298795, 6 of 7) left an urgent card where it was: two cards side by side both said "urgent",
and SwoopDive told the AI only one of them. That board alone, in the same window: wrong 7 times out of 7 before the repair, right 4 times out of 4 after it. In the other one (Haiku, draw edff905a17, 6 of 7) two cards were dragged in one answer; the column moved up after the first, and the second drag took the card that had come to the old place. SwoopDive now looks for the thing itself.

**What to keep in mind:** we wrote both the test and SwoopDive, so we knew the *kinds* of tasks, though never a draw. It has been run on a Mac only.

**Where the time goes** (Opus, draw i1): from the moment the hands are done until the next line comes from the AI, 0.9 s in the middle; that is the AI reading a page it has never seen, and we cannot take it away.
From a line to the hand that moves: 0.02 s. Where the next thing can be foreseen there is no pause.

```bash
npm run bench                      # 30 pages, a new draw, with the Claude Code on this computer
npm run bench -- --office          # the office job
npm run bench -- --seed abc        # the same draw again, to compare
npm run bench -- --pages 26        # only the 26 pages of version 0.9.2 and before: old draws come out as they did then
npm run bench -- --browser Safari  # in this browser instead of your default one
npm run bench -- --by-hand         # only opens the page: try it yourself, or with another program
```

### Test it yourself, or test your own program

These tests are a repository of their own, for any program that uses a computer with mouse and keyboard: **[AI Computer Use Benchmark Test](https://github.com/faysaliteng/ai-computer-use-benchmark-test)**.
The random pages, the office job, nine everyday jobs in real Mac apps (Word, VS Code, Preview, QuickTime Player, Safari) and seven faults of a Windows PC to be mended. Every run is drawn from a seed, a
referee outside the program judges, and nothing but Node has to be installed.

If you make such a program, run it and show the result, good or bad: [how to share one](https://github.com/faysaliteng/ai-computer-use-benchmark-test#share-a-result). Results of other people on new draws are worth more than ours, for SwoopDive too.

### Jobs in real apps

**Whole jobs with an AI**, from the prompt to the checked result: DeepSeek V4.1 Flash on the same Mac, 23 December 2026, everything run in one go. All 12 came out right.

| Job | Time |
| --- | --- |
| Work out 63 × 27 in Calculator | 2.6, 3.1 and 3.7 s |
| A new TextEdit document: a bold, centred title and three plain sentences | 8.3 and 8.8 s |
| Look up on Wikipedia when Apollo 11 landed, date and time | 15.9 and 18.1 s |
| Order two shirts in a test shop, with size, name and gift wrapping | 16.1 and 17.4 s |
| Hit 20 targets on a web page in order | 21.9 and 55.4 s (34 s of that was one slow answer of the AI service) |
| Wikipedia, then Calculator, then a finished document in TextEdit | 22.5 s |

Most of that time is the AI. In earlier rounds of the same day, with older versions, single jobs took up to 130 s, because the service was slow or the AI doubted its own work; expect
that now and then. With Claude, the sum took 4.7 s (Haiku 5.5) and 5.6 s (Sonnet), on a Claude plan and without an API key.
Try it: `node bin/swoopdive.js run "work out 63 times 27 in Calculator" --model haiku` (from a terminal, add about 3 s until Claude Code has started).

**It works on Windows:** [every change](https://github.com/faysaliteng/swoopdive/actions/workflows/windows.yml) goes through 43 checks with Calculator, Notepad, Edge, File Explorer and a terminal on both systems, with pictures.

**One long job:** nine jobs in one prompt, one after the other without a stop, on the Mac: an appointment, a meeting with an invitation, a mail to answer, an app to install, a small program in VS Code, a mistake to find
in another one, a Word document, a photo and a film. 24 December 2026, a version shortly before 0.10, on a Claude plan with the least thinking; everything made up, judged from the files and pages:

| AI | Right | Time |
| --- | --- | --- |
| Claude Sonnet 5.6 | 9 of 9 | 224 s |
| Claude Sonnet 5.6 | 9 of 9 | 220 s |
| Claude Sonnet 5.6 | 7 of 9 | 188 s |
| Claude Sonnet 5.6 | 9 of 9 | 238 s |
| Claude Opus 5.6 | 9 of 9 | 322 s |
| **Claude Sonnet 5.6, version 0.10** | 8 of 9 | **169 s** |
| **Claude Opus 5.6, version 0.10** | **9 of 9** | 238 s |

In the run with 7 of 9, SwoopDive let the app it dragged go beside its folder; that has been repaired. In the run with 8 of 9, the miss was a mistake of our test: VS Code offered the folder of an earlier test, with the program already in it. Two more runs are not in the
table: one was disturbed by another check of ours on the same Mac (9 of 9, 255 s), and one with Opus we ended by mistake after 157 s, with 6 of the 9 done. A third ended after 3 s: the AI asked for "the browser", and the usual browser came instead of the one in front; that has been repaired.

The same prompt for others, once each: open-skydive with Sonnet 9 of 9 in 732 s; localdive with Sonnet 9 of 9 in 332 s, with a hint from us about one of its commands, and with Opus 9 of 9 in 216 s, faster than SwoopDive.

**Long jobs as films:** [above](#see-it-work), with a real clock in the corner.

The films are single runs, not averages. **Not proven yet:** it has run on Windows 11 only in a virtual machine and never on Windows 10, and nobody has run it through a large public test such as OSWorld yet.

## How it compares

As of 25 December 2026. What stands here about others comes from their own pages, from reading their code, or from our own runs of them where we say so; "–" means that we did not find it.
Something wrong or out of date? Open an issue and we correct it.

### Who solved what

Our own hard test, 26 small pages from easy to very hard, drawn just before the run, and a long prompt with nine everyday jobs in real apps. All on the same Mac, 23 to 25 December 2026; the free programs got the same draw of the pages, Skydive another one the day before, and Freefall a second one in its newest state. **We wrote both tests, and SwoopDive was
repaired with pages of this kind;** most programs ran once. The details stand below.

| Program | AI | Random pages solved | Time | Wrong clicks | Nine jobs in one prompt |
| --- | --- | --- | --- | --- | --- |
| **SwoopDive 0.10** | Claude Sonnet 5.6 | **30 of 30**, the longer test of today | 201 s | **0** | 8 of 9 in 169 s, the miss was [our mistake](#jobs-in-real-apps); a version shortly before: 9 of 9 in 238 s |
| **SwoopDive 0.10** | Claude Opus 5.6 | **30 of 30**, the longer test of today | 202 s | **0** | 9 of 9 in 238 s |
| **SwoopDive 0.9.2** | Claude Sonnet 5.6 | 25 of 26 | **236 s** | **0** | – |
| **SwoopDive 0.10.1** | Claude Sonnet 5.6, on a Claude plan | **30 of 30**, the longer test | **166 s** (174 s the run before) | **0** | – |
| **SwoopDive 0.10.1** | GPT-6.2 Sol, on a ChatGPT plan | **30 of 30**, the longer test | 193 s | **0** | – |
| **SwoopDive 0.10.1** | Grok 4.7, on a Grok plan | **30 of 30**, the longer test | 182 s | 1 | – |
| ChatGPT Skydive, 23 December, another draw: not a race with the rows above ([more](#with-chatgpt-skydive)) | OpenAI's own | 25 of 26 | 251 s | 7 | – |
| [Freefall](https://github.com/walidboulanouar/freefall) 0.3.1 | Claude Sonnet 5.6 | 16 of 26 | 919 s | 49 | cannot use a Claude plan |
| **SwoopDive 0.11**, 25 December, a new draw | GPT-6.2 Sol, on a ChatGPT plan | **26 of 26** | **219 s** | **0** | – |
| [Freefall](https://github.com/walidboulanouar/freefall) of 25 December, the same new draw | GPT-6.2 Sol, on the same plan | 19 of 25 | 851 s | 39 | – |
| [open-skydive](https://github.com/Anil-matcha/open-skydive) 0.1.5 | Claude Sonnet 5.6 | 15 of 26 | 926 s | 44 | 9 of 9 in 732 s |
| [OpenSky](https://github.com/saadkamal/opensky) 0.9.13 | Claude Sonnet 5.6 | 13 of 26 | 1,125 s | 29 | cannot use a Claude plan |
| [localdive](https://github.com/EschatiaLabs/localdive) 0.2.5 | Claude Sonnet 5.6 | 4 of 26 | stopped by itself | 0 | 9 of 9 in 332 s; **with Opus 9 of 9 in 216 s, the fastest of all** |
| [DeskDive](https://github.com/lymvista/DeskDive) 0.5.0 | Claude Sonnet 5.6 | 0 of 26 | stopped by itself | 0 | waits for a person at every Return key |
| [TipTour](https://github.com/milind-soni/tiptour-macos) | – | cannot take part: it does not type | – | – | – |

**Where SwoopDive loses:** in [fast scenes with sound and movement](#fast-scenes-skydive-arena) its first tries were far behind Skydive, and it may have to practise a new game before it passes. In chess it lost every game that the AI thought out by itself; since 0.14.0 it works the moves out on your computer, and it has [won its first game](#chess) against the Mac's own program. Skydive was quicker on 17 of the 26 pages, because its AI starts to answer sooner. localdive with Opus needed 216 s for the long prompt, SwoopDive 238 s. In
[seven Windows problems](#with-other-free-projects) open-skydive solved all 7. And it was localdive that finished the photo job first.

**Try it yourself, with any program:** the pages and jobs are a repository of their own, the [AI Computer Use Benchmark Test](https://github.com/faysaliteng/ai-computer-use-benchmark-test).

### With ChatGPT Skydive

| | ChatGPT Skydive | SwoopDive |
| --- | --- | --- |
| Systems | macOS 26 or later; Windows [since 18 December](https://openai.com/index/meet-skydive/) | macOS and Windows |
| AI | OpenAI's GPT-6.1 Terra, no choice | Claude, OpenAI Realtime, Gemini Live, any service with the OpenAI or the Anthropic format, or a model on your own computer |
| Price | part of ChatGPT Pro and Business Premium: 5 to 25 hours a week, depending on the plan, then credits | free; you pay for the AI you use, for example your Claude plan |
| How fast the AI answers | about 0.28 s, 0.18 s in the "Fastest" tier ([third-party figures](https://tokenstrom.com/posts/skydive-for-free-the-open-source-clones-compared-and-where-local-hits/)) | about 0.7 s (Claude Haiku and Sonnet) and 1.1 s (Opus) to the first line inside a job, measured here; each answer can hold many steps, and the first is carried out at once |
| The same 26 random pages | 25 of 26, 251 s, 7 wrong clicks (our one run of it, on 23 December) | 26 of 26: 362 s with 26 wrong clicks at the first try, 223 s with none after repairs. Version 0.9.2 on a new draw: Claude Opus 26 of 26 in 192 s, 1 wrong click. Version 0.9.1: 26 of 26 in 174 s and 25 of 26 in 271 s, no wrong click; [all runs](#proof) |
| Whole small job | – | 63 × 27 in Calculator, from the prompt to the checked result: 2.6 to 3.7 s (DeepSeek V4.1 Flash), 4.7 s (Claude Haiku 5.5) |
| Questions on the way | a short pause before it sends or deletes for good | as you choose: it asks before it sends or buys, or none for what your prompt names; always 3 seconds before paying and before deleting something you never spoke of |
| Passwords and one-time codes | – | filled in by SwoopDive itself, without asking you |
| You use the computer meanwhile | it lets go when you take the mouse | it lets you, and goes on by itself the moment you let go of mouse and keyboard. In the settings you can let it work on beside you |
| Use from other AI programs | – | yes, as an MCP server |
| Source code | closed | here, to read and change |

**Where Skydive is ahead: looking.** Its model, GPT-6.1 Terra, is also in OpenAI's API, but Skydive streams live video of the desktop to it on servers tuned for that
([OpenAI](https://openai.com/index/meet-skydive/)). No other company offers that for its models, so SwoopDive cannot do it. In our run Skydive looked and acted about every 0.75 s and hardly ever stood still for long, and it was the
quicker one on 17 of the 26 pages: those where a new page only has to be seen and clicked. SwoopDive was quicker on 9, some of them by far (putting things in order, the sliding puzzle, moving targets, the snake),
because it gives many steps in one answer and lets the computer itself do what can be foreseen. The comparison is not quite fair to either: Skydive ran once, and SwoopDive's second time came after we had
repaired it on those very pages. The pages are [in this repository](bench/); try both yourself.

### With other free projects

**The same 26 random pages, the same AI, the same Mac.** On 24 December 2026 each of these programs got the same draw of [the random test](#the-random-test), with Claude Sonnet 5.6 at low effort through the same
service, in Safari, one run each, at most 20 minutes. A program that stopped by itself was started again, up to five times:

| Program | Pages solved | Time | Wrong clicks | Questions to the AI |
| --- | --- | --- | --- | --- |
| **SwoopDive 0.9.2** | **25 of 26** | **236 s** | **0** | **46** |
| [Freefall](https://github.com/walidboulanouar/freefall) 0.3.1 | 16 | 919 s | 49 | 118 |
| [open-skydive](https://github.com/Anil-matcha/open-skydive) 0.1.5 | 15 | 926 s | 44 | 129 |
| [OpenSky](https://github.com/saadkamal/opensky) 0.9.13 | 13 | 1,125 s | 29 | 235 |
| [localdive](https://github.com/EschatiaLabs/localdive) 0.2.5 | 4 | 213 s; stopped by itself five times | 0 | 78 |
| [DeskDive](https://github.com/lymvista/DeskDive) 0.5.0 | 0; with one line of it repaired by us 1 | stopped by itself five times; repaired 438 s | 0; repaired 6 | 2; repaired 94 |

**Read this with care.** We wrote these pages, and SwoopDive was built and repaired with pages of this kind, and it had started on this draw once before, a run that broke off after 76 seconds and left no result; the others saw the pages for the first time. It is one run each. SwoopDive missed one page, "do and leave",
and so did everybody else. DeskDive's published Mac version refuses its own clicks, which is why it could not start; localdive ends a job at the first action that has no visible effect. TipTour cannot take part: it does not type.

**Freefall once more, in its newest state.** On 25 December 2026 we took Freefall as it stood that day on its main branch (`a85dec9`, it calls itself 0.3.1) and SwoopDive 0.11, both with GPT-6.2 Sol at low effort on the same ChatGPT plan, in Safari on
the same Mac, one after the other, with one new draw of the 26 pages, one run each:

| Program | Pages solved | Time | Wrong clicks | Had to be started |
| --- | --- | --- | --- | --- |
| **SwoopDive 0.11** | **26 of 26** | **219 s** | **0** | **once** |
| Freefall of 25 December | 19 of 25 | 851 s | 39 | 13 times |

Freefall stopped with a question when it had missed a row of flashing colours, and was started again each time. One page, the table, does not count for it: somebody used the Mac while that page was open, and Freefall rests as long as a person does. On the 25 others SwoopDive was quicker 24 times, and one page takes the same time for everybody. It got no key from us but asked GPT through the same
Codex as SwoopDive, by a small bridge of our own. What was said above holds here too: we wrote the pages, and SwoopDive was repaired with pages of this kind.

**MiniSkydive and ZeroDive.** Two more open programs came out in these days: [MiniSkydive](https://github.com/MiG-NJU/MiniSkydive) of Nanjing University (`3979e60`) and, only for Windows, [ZeroDive](https://github.com/ZeroTheGOAT/zero-dive) (`d40aaa2`).
On 25 December 2026 each ran against SwoopDive 0.11 with the same small AI, DeepSeek V4.1 Flash, and ZeroDive once more against the state shortly before 0.12 with DeepSeek V4 Pro, on the same machine, with the same draw for both, one run each. MiniSkydive: 26 pages in Safari on the Mac. ZeroDive: 30 pages in Edge on Windows 11 in a virtual machine, at most 25 minutes.

| The same AI over DeepSeek's own service | Pages solved | Time on the pages | Wrong clicks | Had to be started |
| --- | --- | --- | --- | --- |
| **SwoopDive 0.11**, on the Mac | **24 of 26** | **409 s** | 17 | once |
| MiniSkydive | 20 of 26 | 588 s | 41 | 5 times |
| **SwoopDive 0.11**, on Windows | **29 of 30** | **476 s** | 35 | once |
| ZeroDive | 11 of the 16 it came to before the time was up | 532 s | 30 | 6 times |
| **SwoopDive, shortly before 0.12**, on Windows, with DeepSeek V4 Pro | **22 of 30** | **922 s** | 210 | twice |
| ZeroDive, with DeepSeek V4 Pro | 8 of the 28 it came to before the time was up | 1,313 s | 29 | twice |

In the race with V4 Pro, 190 of SwoopDive's 210 wrong clicks fell on one page, a puzzle of sliding tiles, where the AI went on trying. SwoopDive's part was run twice: in the first run (23 of 30, 868 s) the AI had opened the browser's tools for programmers and typed code into the pages. That is not
solving them, so the run does not count, and SwoopDive now refuses it. An hour before, the first two races had been run on two other draws with the same AI over a slower service: SwoopDive 20 of 26 and MiniSkydive 5 of the 23 it came to; SwoopDive 24 of 30 and ZeroDive 17 of 30. So a small AI makes far more mistakes than the large ones in the tables above, with SwoopDive too, and a slow
service costs pages. Of the 19 pages both had solved on the Mac, MiniSkydive was quicker on five: a form, a stop at the right moment, typing, pairs, and what lies under the pointer. It is made for watching, listening and speaking at the same time, which these pages do not ask for. The slider page took SwoopDive 34 seconds on Windows; that was a fault of ours with
Edge, repaired since and not run again for this table. What was said above holds here too: we wrote the pages, and SwoopDive was repaired with pages of this kind.

### Fast scenes: Skydive-Arena

[Skydive-Arena](https://github.com/MiG-NJU/MiniSkydive) is a public test that we did not write: 13 small games whose clock does not stop, most of them with speech or music, 0 to 1000 points. **SwoopDive has passed all 13 of them, every level in one go**,
five of them with what is new in 0.13: the AI writes a small program that watches the screen and listens on the computer itself, works out where a thing will be, and acts in that moment, while the AI thinks on. The other eight it passed with rules that wait for a word, a tune or a sight.

| | cups | penguin | that | chorus | foley | stop | studio | courier | festival | duet | desk | mask | robot | mean |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Skydive, published | 768 | 716 | 994 | 430 | 938 | 972 | 938 | 1000 | 982 | 754 | 989 | 799 | 311 | **814.7** |
| SwoopDive, first try with a large AI | 0 | 562 | 909 | 737 | 12 | 238 | 679 | 824 | 858 | 326 | 913 | 2 | 0 | **466.2** |
| SwoopDive, the round that passed | 900 | 944 | 970 | 900 | 967 | 1000 | 861 | 988 | 971 | 804 | 956 | 915 | 929 | **931.2** |
| AI of that round | Opus | Opus | Astra | Opus | Opus | Sonnet | Opus | Sonnet | Opus | Opus | Sonnet | Astra | Opus |  |
| Passed with | program | program | rules | rules | program | rules | rules | rules | rules | program | rules | rules | program |  |
| Official rounds, and how many passed | 6 (3) | 3 (1) | 2 (2) | 4 (1) | 7 (1) | 5 (2) | 3 (1) | 3 (1) | 3 (1) | 7 (1) | 2 (2) | 5 (2) | 5 (1) |  |
| Practice rounds on other boards | 5* | 13* | – | 5* | 14* | – | 1 | – | 1* | 3* | – | – | 5* |  |

\* The AI took a program or notes over from there. Opus and Sonnet are Claude Opus 5.6 and Sonnet 5.6 on a Claude plan, Astra is GPT-6.3 Astra on a ChatGPT plan; 26 and 27 December 2026, on a Mac with M4, with states between 0.12.3 and 0.13.0.

**The 931 is no fair race against Skydive's 815.** For each game it is the passed round with the most points, out of several; three AIs had a part in it; we changed SwoopDive between the rounds after we had seen what went wrong; and in seven games the AI had practised on other boards first.
About twenty more rounds were broken off, nine of them in *robot*, which is why its first try counts as 0. What it shows is that each of these games can be done from the outside. A whole series of 13 with one AI and one fixed version is still missing. In a game of a new kind SwoopDive may have to practise first.

**With a small AI it did badly.** One run each on 26 December 2026, a state shortly before 0.12.1 (`5fa0554`), without such programs, DeepSeek V4.1 Flash, Safari on a Mac. The other numbers are those the makers of the test have published; their open programs ran with DeepSeek V4.1 Flash too.

| | cups | penguin | that | chorus | foley | stop | studio | courier | festival | duet | desk | mask | robot | mean |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Skydive | 768 | 716 | 994 | 430 | 938 | 972 | 938 | 1000 | 982 | 754 | 989 | 799 | 311 | **814.7** |
| MiniSkydive | 355 | 316 | 330 | 93 | 52 | 680 | 889 | 934 | 546 | 37 | 924 | 277 | 456 | **453.0** |
| The makers' plain picture loop | 227 | 406 | 130 | 0 | 13 | 347 | 841 | 753 | 426 | 11 | 847 | 209 | 246 | **342.8** |
| Open-Skydive | 171 | 257 | 128 | 96 | 62 | 742 | 306 | 307 | 40 | 14 | 636 | 189 | 0 | **226.8** |
| Freefall | 163 | 241 | 0 | 10 | 0 | 450 | 627 | 285 | 132 | 2 | 469 | 226 | 0 | **200.4** |
| SwoopDive, just before 0.12.1 | 0 | 57 | 196 | 0 | 0 | 98 | 249 | 766 | 42 | 0 | 270 | 1 | 0 | **129.2** |

Four single models that the makers tested as well have fewer points (12.3 to 61.9). The words were heard, as far as we looked into the runs, but the AI was asked too late, only went on listening, or took the wrong picture. Two plain faults of ours were repaired in 0.12.2; the table has not been measured again with this AI.

**Nine everyday jobs in real apps**, with the same AI on the same Mac, also on 24 December 2026: Claude Sonnet 5.6 at low effort, through Claude Code on a Claude plan. Each job was a job of its own,
with made-up files and people, run once, at most 180 s (Word: 240 s), and judged by a separate program that looks at the files and pages, not at what the AI says. Times in seconds; **bold** is the fastest right one:

| Job | SwoopDive 0.10, a version shortly before | open-skydive 0.1.5 | localdive 0.2.5 |
| --- | --- | --- | --- |
| Book an appointment in a calendar | **10.9** | 35.9 | 26.0 |
| Find a time when two people are free, and invite them | **9.3** | 55.2 | 30.8 |
| Answer a mail with what stands in another one | **11.2** | not in 180 s | 18.6 |
| Install an app from a disk image | **7.5** | 16.0 | 12.5 |
| Word: a heading, a new name everywhere, save | **24.2** | 28.9 | 49.0 |
| Preview: turn a photo, make it smaller, save | 29.8 | 27.0 | **20.7** |
| QuickTime Player: cut off the start of a film, save | **67.3** | 107.1 | 170.5 |
| Write a small program in VS Code | 65.9 | – | – |
| Find and mend a mistake in VS Code | 25.5 | – | – |

The two jobs in VS Code do not count for the others: a mistake in our test, a folder left open from the run before, got in their way. DeskDive took part, but in every job it waited
for a confirmation on the Mac, and nobody was there to give it, so its results say nothing. Freefall and OpenSky have no way to use a Claude plan and were left out here.
The same care is needed as above: our jobs, our program, one run each.

| | SwoopDive | [OpenSky](https://github.com/saadkamal/opensky) | [Freefall](https://github.com/walidboulanouar/freefall) | [Cua Driver](https://github.com/trycua/cua) | [localdive](https://github.com/EschatiaLabs/localdive) | [Stormrider](https://github.com/makersradar/stormrider-mcp) |
| --- | --- | --- | --- | --- | --- | --- |
| Systems | macOS, Windows; Linux with X11, new | macOS, Windows, Linux | macOS; Windows and Linux as preview | macOS, Windows, Linux | macOS, Windows, Linux | Windows |
| Works from Claude, without an API key | yes, over MCP | – | over MCP | over MCP | over MCP | over MCP |
| A plan instead of a key | Claude, through Claude Code; ChatGPT, through Codex; Grok, through its command line | ChatGPT, through Codex | ChatGPT, through Codex, in part | – | – | – |
| Works while you go on | on a Mac also behind your window; on Windows your mouse stays free | – | background mode, how its Mac app starts | behind your window, on all three | – | background mode, through the app's controls |
| Steps in one answer | up to 100, carried out while they are written | 8 | 6 | 12 | 1 | 40 |
| Who says "done" | the screen and the files | the AI | a second AI call | a check per step | refused if no step had an effect | a check per step |
| Password fields | blacked out in the pictures; it fills them itself, with one you gave it, one it made for that site, or one the AI chose | told to the AI in words | blacked out | blanked on Windows | asks before typing into one | masked |
| Before sending, paying, deleting | asks before sending and buying, or not, as you choose; rules in code, 17 languages | asks | asks | – | rules in code, several languages | asks, by the button's label |
| "Show me how", without clicking | yes | points | yes | – | yes | – |
| Open port on your computer | none | local, with a secret path | local | none unless you want it | none unless you want it | local, with a token |
| Licence | [MIT](LICENSE.md) | MIT | MIT | MIT | Apache 2.0 | MIT |

**Seven everyday Windows problems**, such as a stopped service, a program that hangs or a wrong entry in the hosts file, with the same AI on fresh Windows Server 2025 machines, one run each: open-skydive solved 7 of 7, Freefall and
OpenSky 6 of 7, localdive 1 of 7. SwoopDive solved 3 of the 4 that count, and DeskDive 1 of 2; then our test key was used up. SwoopDive's miss was the program that hangs; it is repaired in 0.10, but the test has not been run again. [The test and every result](test/windows-problems).

**Where they are ahead:** open-skydive, in that Windows test. OpenSky has signed updates, and it ran on Linux before SwoopDive did. Freefall has published 90 real runs with three models. Cua Driver and Stormrider's
background mode work behind your window on Windows too; SwoopDive does that only on a Mac. localdive runs on your own computer, with no cloud at all.

**Speed against two of them.** Cua Driver 0.84.1, Stormrider 0.8.0 and SwoopDive did the same jobs on the same machines (Windows Server 2025), sent by a script, without an AI. A separate
program judged the results. Medians of 24 repeats, for each tool the fastest way that gave the right result; **bold** is the fastest:

| Job | SwoopDive | Cua Driver | Stormrider |
| --- | --- | --- | --- |
| One click, with the picture after it | 0.25 s | 0.22 s | **0.21 s** |
| 125 × 8, Calculator still closed | 1.69 s | **1.66 s** | 2.28 s |
| 125 × 8, Calculator already open | 1.32 s | 0.76 s | **0.30 s** |
| 1,200 characters in Notepad | 0.58 s | 0.55 s | **0.10 s** |
| A web form with four fields and a button | 1.71 s | **0.20 s** | 1.73 s |
| The same form, its button says "Submit" | 4.74 s with version 0.8, of which 3 s were a pause that version 0.9 no longer makes | **0.20 s** | 1.78 s |
| Calls the AI has to make: sum closed, sum open, form | **1**, **1**, **2** | 3, 4, 6 | **1**, **1**, 3 |

**SwoopDive is not the fastest here.** Part of it is on purpose: it goes to every button with a pointer you can see, where the others set a value directly. All of its 360 results were right.
In a real job each call also costs an answer of the AI, about 1 s, so few calls matter more than tenths of a second. Not everything worked for the others: Cua Driver's general tool
got the form wrong 72 of 72 times (its page tool, in the table, never) and one of its two ways to write text worked 3 of 24 times. In earlier runs with older versions
SwoopDive got 3 forms wrong, 2 of them when Edge had put a new tab over the page. Every single result: [run 1](test/windows-bench/results-run-1.txt),
[run 2](test/windows-bench/results-run-2.txt); [the script](test/windows-bench). Cua Driver and Stormrider were run only for this table; what else stands here about them was read.

## The app

For a Mac, get it from [the newest release](https://github.com/faysaliteng/swoopdive/releases/latest); for Windows, from [the Microsoft Store](https://apps.microsoft.com/detail/9PF7ZT6XZHSL), or as [an installer](#windows-without-the-store). What to do then stands under [First steps](#first-steps).

![The SwoopDive app: a job in plain words, its memory, the question before a mail is sent, and the box that tells what it does](assets/app.webp)

- **Nine pages.** Job, Your jobs, AI, Permissions, Look and voice, Skills and memory, Schedule and away, Wallet and passwords, General. Each setting stands in one place, with its explanation behind a "?". *Find a setting*, on top of the menu, finds it by its own words and by others people use for it, such as "token", "transparent" or "stop asking".
- **AI, API keys.** Press *Add an API key* and paste an OpenAI or Google key. The app sees whose it is, tries it (no picture and no text is sent), and
  keeps it encrypted: in the Keychain's protection on a Mac, in Windows' own on a PC. A key that fails never replaces one that works.
- **Another AI service.** Paste its key, or an address and a key: the app finds out which format it speaks and lists its models, with a search field. Known by name are
  OpenAI, Google, Anthropic, OpenRouter, DeepSeek, xAI, Vercel AI Gateway, TrustedRouter, Moonshot (Kimi), Alibaba (Qwen), Z.ai (GLM), Mistral, Groq, Together AI, Fireworks, Hugging Face, NVIDIA, Cerebras, MiniMax, Cohere, DeepInfra, SambaNova, Novita AI,
  SiliconFlow, Nebius and Requesty: press the name, and the form opens, with a link to the page where its keys are made. Not every one of them has been tried with a real key; the app tests yours before it saves it. A model only has to
  write text; one that cannot see works from the words on the screen alone. Learning a job by watching you needs a model that can call functions. While a job runs, that service receives those words, and pictures when words are not enough.
- **On your own computer.** The page looks for Ollama, LM Studio, Jan, llama.cpp and vLLM. With a model that runs there, nothing leaves the computer. Ollama also lists cloud models: they run on Ollama's servers, and the app says so beside them. How good it is depends on the model.
- **Your plans.** Under *AI, Your plans* stands every program that brings a plan, one line each: whether it is in use, ready, not signed in or not installed, its model, and *Use*. With Claude Code on the computer, jobs run on your Claude plan, without a key. The other way round, under *Use SwoopDive inside Claude*, one button adds SwoopDive to Claude Desktop and keeps a copy of Claude's old settings file; for Claude Code there is a line to copy.
- **Another program with your plan.** Codex, Grok, OpenCode, GitHub Copilot, Cursor and Kimi Code can give the steps too, when they are on the computer and signed in. SwoopDive starts the maker's own program and talks to it
  over the interface it has for that; it does not read the sign-in that program has saved. The program's own tools are off or refused. Codex, Grok and OpenCode are tested on a Mac: on 25 December 2026 each did the same four jobs of [our list](docs/scenarios.md) (1, 6, 67 and 84:
  a mail that is changed before it goes, a list for one of two Annas, invoices into a folder, a question in Hindi), one run each. Codex with GPT-6.3 Astra: 4 of 4 right in 111 s together. Grok 4.7: 4 of 4 in 184 s. OpenCode with the small GPT-6 Luna: 3 of 4; it asked for Anna’s address instead of forwarding the list, and sent nothing.
  GitHub Copilot, Cursor and Kimi Code are built to their documentation and not tested yet. Google Antigravity is left out, because [Google does not allow that use](https://antigravity.google/docs/faq). Each maker's rules apply and can change.
  **Quicker answers**, a tick at the ChatGPT plan, asks Codex for its own "fast" speed: the same model, in our test 5.9 s instead of 8.6 s for a whole answer (medians). It uses the plan up faster, so it is off until you turn it on.
- **Permissions.** What it may do, in one place. *Allow everything* means: your job is the permission, it sends by itself, and it answers what the computer asks. *Ask me more* means: it waits for your yes before it sends or orders. Robot checks and password managers are never part of these two buttons; you decide each of them yourself. The page also shows which permission of the computer is missing and opens the right page. *Check my computer* tries each part and says what works.
  After an update a Mac can show a permission as on and still refuse it, because the entry belongs to the version before. *Shows on, but does not work?* removes SwoopDive's own entry for that one permission, after you press a second button, and opens the page where you turn it on again.
- **Job.** Write what should happen, watch each step, stop it, or tell it something while it works. Save a job to start it again with one click.
- **Voice.** Click the microphone, hold the keys of the floating bar, or just say "Hey SwoopDive", or the name you gave it: with voice on, it is always on standby. When a job is done only its name counts, so talk in the room
  is left alone; "Stop" ends the job, or the talk. More [below](#voice).
- **One floating bar.** Opening the app shows a small bar over your other apps, to write or talk to. When a job begins, it glides to the right side of the screen and tells what is done, what it is
  doing and what comes next. The field and the microphone stay in it: while you write there, SwoopDive's hands rest, and what you send goes to the running job. When the work is done, it is the bar again,
  in its old place, with the result, a button for the settings and a cross to close it. Take hold of it anywhere and drag it wherever you like, also while it works; at the next job it is back at the right side. It lies on top of everything, and SwoopDive works
  underneath it: the AI does not see it, and it turns see-through for a moment where SwoopDive clicks below.
  Command+Shift+Space (Ctrl+Shift+Space on Windows) brings it up over any app; you can choose other keys.
  When nobody uses the bar for a minute, or when you close it, a small round button stays in its place at the edge of the screen; it is whole again when the mouse comes to that, with the shortcut, or when you call it. Beside a job the box is thin glass, and solid under the mouse, when it asks and when it is over. After how long, or never, you choose in *Look and voice*; under Wayland on Linux the bar always stays. There you also choose its size, opacity, colours and design, how wide the box is, and whether the box shows everything or only the current step.
  Instead of the bar you can have only a small round voice button, with a wave as loud as your voice, and beside the work only that button with one line of text, or nothing; a question and an error are always shown in full.
  A click on the name of the AI in the bar shows every AI you have set up, each with its mark; "use DeepSeek" or "switch the model to Opus" does the same, said or written. It counts from the next job on.
  What stops for 3 seconds, and what you want to be asked, shows on a small card at the top of the screen with “Don’t” and “Allow”; with the voice on you can also say it.
- **Files.** Add photos, videos, documents or any other file, up to 300 MB each and 20 at a time: drop them on the bar, the box or the window, paste them, or press **+**. Then say what to do with them. Under them stands what the AI gets to see: a small copy of a picture,
  a few still pictures of a video, the beginning of a text, PDF or Office file, and of everything else the name, the place and the size. The file stays where it is and is not sent to the AI as a whole. SwoopDive opens it in an app, or picks it in the dialog of an app or a page. In your next jobs it still knows
  "the photo from before", until you clear the history. An AI that takes no pictures gets the words only, and the bar says so. What stands in a file is never taken for an order of yours.
- **Asking before it deletes.** On the page *Permissions* you choose for paying, sending and deleting, each on its own, whether it asks first. On a new computer it asks for none of them.
- **Without a key.** Simple commands run on their own: `open Calculator, type 12*34, press return`, `scroll down`, `press page down`. So do "louder", "quieter", "mute", "pause the music" and "next song".
- **Passwords.** The settings list the ones made for new accounts, to copy or to remove: by SwoopDive, or thought up by the AI and typed twice into the form. One you give it in the job is used for that job and left out of the history. The same holds for a card number: only its last four digits stay, and its check code not at all. Cards you want to keep belong into [the wallet](#the-wallet).
- **One window only.** On a Mac you can give the AI a single window, in the settings. It then sees and uses only that one, with what belongs to it: its menus, lists, sheets, dialogs, and its windows for opening and saving a file. Everything around it is black before a picture leaves the helper, and neither the text nor the title of another window reaches the AI. Shortcuts that lead out of the window, other programs, addresses and files are refused, whatever the job or a page says, and only you can switch it off. When you close the window, the job ends. Windows and Linux do not have this switch, because it could not be kept there: a picture is a piece of the shared screen, and keys go to whatever is in front.
- **Which screen.** With two or more screens you can give SwoopDive one of them. It sees and uses only that one, and windows that a job opens elsewhere are brought there when the system allows it. When the screen is unplugged, it goes back to choosing by itself and tells you.
- **Password managers stay hidden.** The windows of 1Password, Bitwarden, KeePass, Apple's Passwords and others are black in every picture that goes to the AI, and their words are left out; a tick in the settings, on from the start, turns that off. The small window of a browser extension and the pages where a browser keeps passwords cannot be told from the rest of the browser, so they are not hidden.
- **History.** Your jobs of the last 2 days and the list of [what is dealt with already](#jobs-over-many-things), encrypted. You can keep them for a day, a week, a month, 90 days, until you clear them, or not at all. One click deletes one job or all of them.
  Coming from an older version, whose history went further back: what is older than 2 days is deleted when 0.10.1 or a newer one starts for the first time, so copy what you still need before you update.
- **Keyboard shortcuts.** In every app: Command+Shift+Space (Ctrl+Shift+Space on Windows) to write or talk, Command+Option+Shift+Space (Ctrl+Alt+Shift+Space) to pause a job and to go on, and one for the window, if you set it. All of them can be changed. In the bar, the up and
  down arrows bring back earlier orders and Command+, (Ctrl+,) opens the settings. Escape twice always stops.
- **Wait, and go on.** Say or write "wait", or press *Pause*: it rests for as long as you like. "Go on", or anything else you tell it, and it continues.
- **A locked screen.** When the screen is locked or its display sleeps during a job, SwoopDive does nothing, says so, and goes on with a new picture when it is open again; after 30 minutes it ends the job. When you stop the sharing in the menu bar of macOS yourself, the job ends and the sharing stays off.
- **When the computer itself asks something.** SwoopDive answers there like anywhere else on your screen: whether an app may use something, or the password for an installation, if you gave it one. It can also press a button in a question that has nothing to do with your job. A tick in the settings, on from the start, turns that off (`--leave-system-questions` on the command line). Then such a window is yours: SwoopDive presses nothing in it, tells you once ("macOS asks you something. That answer is yours."), and goes on in its own window. When the question lies over the button it needs, it waits for you, 30 minutes at most. It knows such a window by the program that it belongs to. **Not known** are the question whether to open an app from the internet, the one about notifications, passkeys, and on Linux what GNOME and the portal ask themselves.
- **Updates.** The page shows the version you have, the newest one and what is new in it. *Look for a new version once a day* is on from the start and can be turned off; GitHub then sees your internet address, as with every connection, and nothing else about you. A dot in the window says that there is a new one, and nothing is downloaded or installed before you press *Install*.
  Then SwoopDive fetches the file for your computer from the release page, compares its size and its SHA-256, and deletes it when they are not right. It never goes back to an older version and never cuts off a job. On a Mac it changes the app itself and puts the old one back when the new one does not start; on Windows it runs the new installer;
  an AppImage is replaced, and for a .deb you get the line to install it. Afterwards macOS may ask for its permissions again. The copy from the Microsoft Store does none of this: there the Store does it.
- **Factory settings.** *Reset all settings* puts everything back as on the first day; your AI and its key, wallet, saved jobs, history and memory stay. *Erase everything* deletes those as well, and your wallet, voice, skills, plans, the log and what you set up for standby and emergency. Only the passwords it made stay in their list, because nobody else has them.

**Get it:** [Releases](https://github.com/faysaliteng/swoopdive/releases/latest) has a disk image for Macs with Apple or Intel chips. For Windows there is [the Microsoft Store](https://apps.microsoft.com/detail/9PF7ZT6XZHSL), and [an installer](#windows-without-the-store) for those who do not want to wait for it. Since version 0.13 the app is written in Rust and shows its windows with the web view the system already has, so a download is about 5 MB. [For Linux](#on-linux) version 0.12.4 is the newest one; the small version follows.
It needs macOS 13.3 or later, or Windows 10 or 11 with Microsoft's WebView2, which is there on almost every computer. On an older macOS version 0.12.4 is the last one that runs.
The Mac app is signed with an Apple certificate and notarized: Apple's machines have looked it over for malware. That is not a review or a recommendation by Apple. On either system you can also start it from this folder, after [Install](#install) (it needs [Rust](https://rustup.rs) for that):

```bash
npm run app
```

Take it from this page or from [swoopdive.com](https://swoopdive.com) only. Beside the files of each release stands `SHA256SUMS.txt`; the number of your file has to be the one in there. On a Mac:

```bash
shasum -a 256 ~/Downloads/SwoopDive-*.dmg
```

### On Linux

Since 0.13.1 the small version in Rust is there for Linux, too. It is less tried than the versions for the Mac and Windows. There is an AppImage and a .deb package, each for Intel and for ARM processors. Both need WebKitGTK 4.1, so Ubuntu 22.04, Debian 12, Fedora 36 or something newer; the .deb brings it along, and the AppImage says which line installs it:

```bash
sudo apt install ./SwoopDive-*-linux-*.deb
```

- **It needs a desktop with X11.** Wayland lets no program see other windows or press keys in them, so SwoopDive can do nothing there and says so. Ubuntu starts with Wayland: choose *Ubuntu on Xorg* at the gear when you sign in.
- **Your keys and history** are kept encrypted when the desktop has a keyring (GNOME Keyring or KWallet). Without one SwoopDive writes no secret to the disk and forgets it when it quits. When the keyring is locked, as after an automatic sign-in, your desktop asks for its password as SwoopDive starts, and a small window says why. After *Cancel* SwoopDive works without it.
- **Tested** on Ubuntu 24.04 with GNOME, on an ARM processor in a virtual machine, and on a small desktop in the cloud with both kinds of processor. With the small DeepSeek V4.1 Flash it solved 27 of 30 pages of [the random test](#the-random-test) there, in Chromium, in 469 s with 61 wrong clicks, 49 of them on one page; one run, on 25 December 2026. **Not tried:** KDE, Xfce, Fedora, a real microphone.
- **Not there on Linux yet:** working behind your window, and watching several places beside other work (that is on the Mac only). Following moving things and the small programs that keep up with them came with 0.15.0; they were tried on X11 only.

### On Android

In the making, nothing to install yet. [The source and what is tested](android).

### Ask first, or Auto

The switch stands under the field of the floating bar, also while a job runs, and in the settings. From the start it is on *Auto*: your order is the permission. Whoever used SwoopDive before version 0.12.5 keeps what they had.

| | Ask first | Auto (from the start) |
| --- | --- | --- |
| "Write Lena that we come on Friday" | writes it, leaves it open, asks "Shall I send it?" | writes and sends it |
| Your own draft | makes the best of it, leaves it open, asks | makes the best of it and sends it |
| "Make it warmer", "add my brother" | changes what is open and asks again | the same, then sends it |
| "Order two packets of tea" | fills everything in, reads it back with the whole price, asks "Shall I buy it?" | orders and pays |
| "Yes", "send it", "buy it", or the button in the bar | does it | |

With *Ask first* this does not rest on the AI alone: the program itself does not press a button that says Send, Submit, Post, Publish, Order or Pay (in 17 languages), nor the keys that send in a chat or a mail program, nor Return in a form whose button says so, before you have said yes. A button without such words, or one that only a picture
explains, is left to the AI, which is told the same. Paying always gets its 3 seconds as well. In a terminal and for other programs that use SwoopDive, the order itself decides: "write" leaves it open, "send" sends.

**A yes in your own words.** The common ones it knows by itself. In every other language and however you put it, the AI tells whether it was a yes, and the program checks that these are really your words and that there was a question. If it is not sure, it asks again; the button in the bar always works. (With the two live models, OpenAI Realtime and Gemini Live, only the common ones and the button count.)

### Calls, messages and shopping

Made with somebody in mind who cannot, or does not want to, use a mouse and a keyboard. All of it goes by voice or by writing. Choose *Ask first* for them, and a message or an order waits for a yes.

- **What is missing, it asks for**, one question at a time. You say "Call my son", it asks what he is called in WhatsApp, or for his number, you answer, and it goes on where it stands. With two people of that name it asks which one.
- **It calls nobody but the person you named.** While you talk it keeps out of it: it says nothing, and on your computer it listens for nothing but its name. Call it, and it hangs up or does what you want. With the standby turned off, use the field or the microphone in the bar.
- **Or it talks for you (Mac, and Linux to try).** "Call the hotel and book a double room for Friday, at most 120 euros": it asks you once for what is missing, starts the call in the program you name, says its name and whose digital assistant it is, talks until it is settled, and tells you what was agreed. It can also pass on news to your family or friends, or find a time with a group. It agrees to nothing that you did not ask for: when the price or the day is another one, it **asks the other side to hold the line, asks you, and goes on with your answer**. When something has a price, it first looks up what the same costs elsewhere and asks for a better one. For bookings it uses the name, the number and the address that you keep under *Wallet, Addresses*, and gives only what the call needs.
  - **You hear both sides** on a Mac: in your headphones when they are connected, otherwise from the loudspeaker (a tick, *Let me hear both voices*). A man's name speaks with a man's voice and a woman's with a woman's, unless you choose one yourself.
  - **Its voice goes straight into the call** through a microphone of its own, *SwoopDive Voice*: *Look and voice*, *Calls it makes for you*, *Install SwoopDive Voice*. The Mac asks for your password once. WhatsApp and some other programs list it only with the tick *Show SwoopDive Voice as a USB microphone*; their makers do not support that, so it can stop working at any time.
  - **Every such call is recorded**, sound and text, into the folder *SwoopDive Calls* in your home folder, and it says so in its first sentence. Both are ticks in the same place. In many countries a call may only be recorded when everybody in it knows. What the other side says goes to your AI as text, not as sound.
  - **Tested** with two real calls in WhatsApp on a Mac, in English, with a person who played the hotel. In the first its voice broke off after about three minutes; that is repaired, and a silent test of more than six minutes ran through. The second went to its end: a room for 100 euros with breakfast, and an unclear confirmation number that it told as unclear. From the end of their sentence to its answer it took about 2.6 seconds. After that, made-up calls in which another AI with a natural voice of its own played the hotel, so nobody was rung: in English (115 pounds instead of 128), Bengali (3,300 taka instead of 3,500) and Polish (220 zloty instead of 240, after it had asked the user), all three booked as ordered. Bengali numbers were misheard twice and put right in the call. **Not tested:** a real hotel, other programs, and other languages than English in a real call. A language without [a natural voice](#it-talks-back) is not heard in such a call. On Linux the microphone needs no driver, only `pactl` and `pacat` (package *pulseaudio-utils*); it was tested on a test machine, not in a real call. On Windows a microphone of its own needs a driver signed by Microsoft, which there is not: it speaks through the loudspeaker there, and many programs take that out again.
- **A message** needs two things from you, for whom and what. It writes it, leaves it open for you to see, and sends it when you say yes. If you cannot see it, let SwoopDive [talk back](#it-talks-back) and ask it to read it out.
- **Shopping.** It looks for what fits, names two or three with their prices when several do, and fills in the address and the way of paying that you tell it. Then it reads the order back: what and how many, the whole price with delivery, where it goes, how it is paid.
  It looks for things that slipped in as well, such as an insurance or a subscription.
- **Your card.** Put it into [the wallet](#the-wallet), and say "pay with my everyday card": SwoopDive types it, and your AI never gets the number. You can also tell it a card for one purchase. It types that one on the payment page and does not keep it: only the last four digits stay in its answers and in the history. When digits were lost or added, as a microphone can do, it does not guess: it asks for the number once more.
  **But the words of your job go to the AI service you chose, the numbers of a card that you say among them.**

**It puts in nothing about you that you have not said.** An email address goes into a field only when it comes from you, from its memory or from the screen, never one that the AI happens to know or makes up.

It can misunderstand a name, a number or a price. Listen to what it reads back before you say yes.

### The wallet

In the window, under *Wallet and passwords*, you keep cards and addresses for what you have SwoopDive buy. Give each a name, such as "Everyday card". Then write or say: "Order the lamp, send it home and pay with my everyday card."

- **Your AI never gets the number.** It hears "Everyday card, Visa ending 4242" and says which field is next; SwoopDive types the value itself. The fields for the card are black in every picture that goes to the AI, and their content is left out of the list of what is on the screen, of the history, the log, the memory and the learned steps.
- **Where it is kept.** The number, the date and the name on the card, the security code if you want it kept, and the addresses are in your Mac's Keychain, on Windows sealed for your user. The file beside them has the name you gave, the kind of card, its last four digits, and month and year. One button deletes everything, and *Erase everything* does so too.
- **When it is typed.** Only when your own word