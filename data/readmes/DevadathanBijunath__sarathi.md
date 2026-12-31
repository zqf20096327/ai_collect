# SARATHI

**A tiny genie that lives at the bottom of your screen.** Tell it what you need in plain words, and it does it. For **Mac**, **Windows** and **Android**, and they work together. Free, with no sign-up and no API key needed.

[![Windows](https://github.com/DevadathanBijunath/sarathi/actions/workflows/windows.yml/badge.svg)](https://github.com/DevadathanBijunath/sarathi/actions/workflows/windows.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-8b6ce0.svg)](LICENSE)

<img src="images/demo.gif" width="640" alt="An animation: the genie adds milk to a list, starts a maths timer, works out 15% of 240, then dances">

**[Get it for Windows](#install-on-windows)** · **[Get it for Mac](#install-on-a-mac)** · **[Get it for Android](docs/android.md)** · **[Teach it a sentence](#teach-it)**

<img src="images/panel.png" width="420" alt="The SARATHI panel on a Mac, with small genies in different outfits"> <img src="images/windows.png" width="330" alt="SARATHI on Windows, showing a sum, a focus timer and a to-do list">

*Sarathi* means charioteer: the one who guides you.

## What it does

Press **Control-Option-C** on a Mac, or **Ctrl+Alt+C** on Windows, and type:

| You type | It does |
|---|---|
| `we're out of milk` | adds milk to your to-do list |
| `start a 25 minute maths timer` | starts a focus timer, and hides distracting apps |
| `remind me tomorrow at 7am to pack my bag` | sets a reminder |
| `set volume to 30`, `pause the music`, `close chrome` | does it |
| `open youtube, gmail and notes` | opens all three |
| `open github in chrome`, `open bbc.com` | opens the site, in the browser you name |
| `search for shoes on flipkart`, `google red pandas` | goes straight to the results |
| `directions to the airport`, `show me pictures of red pandas` | opens Google Maps or Google Images |
| `find my essay file`, `open downloads`, `take a screenshot` | does it |
| `open settings and then privacy`, `record my screen for 30 seconds`, `stop recording`, `turn off wifi`, `new tab`, `scroll down`, `type hello`, `open notes and write buy milk` | does it, in the app you are using |
| `what's 15% of 240`, `5 km to miles` | works it out exactly |
| `email my teacher that I'm ill` | opens a draft. You press Send |
| `make a birthday invitation` | opens free designs to start from |
| `open notes and remind me at 5pm to call sam` | does both |
| `why is the sky blue` | looks it up, answers in a sentence or two, and links the pages it used |
| `remember that I parked on level 3`, then `where did I park` | remembers, and tells you later. It won't keep passwords or card numbers |
| `every morning at 8 give me my brief`, `remind me to water the plants every sunday at 6pm` | does it by itself at that time, while the computer is on. `my daily jobs` lists them, `stop my daily jobs` ends them |
| `when I say movie time, volume 40 and open Netflix` | learns it. Then just say `movie time` |
| `open paint and draw a house`, `draw a rocket in paint` | draws it in Paint with the real mouse, then colours it in, with the genie flying beside the pen (Windows; ask from your Mac or phone and it draws on your PC). Move the mouse or press Esc to stop it |
| `draw a dragon` on a Mac | draws it in glowing light, right over your screen, then it fades away |
| `stop spotify from opening when i log in`, `the cursor is too slow` | finds the right settings page from everyday words, opens it, and remembers for next time |
| `good morning` | the date, weather, reminders, to-dos and top news |
| `weather in Paris`, `I live in Kochi` | today and tomorrow, in words |
| `what's on my screen`, `summarize my clipboard` | reads the words and explains them, on your computer |
| `what am I holding`, `read this label with the camera` | takes one photo when you ask, then names what it sees or reads the words (on Windows it only reads) |
| `how's my computer`, `what apps did I use today` | memory, disk space, and time in each app |
| `when's my first meeting`, `am I free tomorrow at 3pm` | reads your Google Calendar |
| `add dentist to my calendar on Friday at 4pm` | fills in the event. You press Save |
| `any new emails`, `read my latest email from Priya` | reads your Gmail. It never sends, moves or deletes |
| `abre a calculadora`, `adiciona leite na minha lista` | understands Portuguese and answers in it. Hindi too, once you download it (Mac only) |
| `talk to me`, `start listening` | answers out loud, and wakes to "Sarathi" or "Hey Sarathi" |
| `why is the sky blue`, then `and at sunset?` | follows on from what you said before, even after a restart |
| `what's the news`, `latest news about India` | today's stories, each with a link to the newspaper |

**What it won't do:** pay, book, post or delete. On a computer it doesn't send messages or call people either (the phone app can, after you say yes). It opens the right place or a draft and leaves the last step to you. In Pilot mode, it asks before it presses anything like that.

## Talk to it

Say **"Hey Sarathi"**, then what you want. It answers in a natural voice, and you can choose from ten.

- **Reply without the name.** After an answer, it listens for about 8 more seconds.
- **Interrupt it.** Say "Hey Sarathi" while it's talking and it stops to listen.
- **Only you, if you like.** Press **Learn my voice** and say "Hey Sarathi" five times. After that it ignores other people. It saves numbers that describe your voice, not a recording, and they stay on your computer. It isn't a lock: someone who sounds a lot like you, or a recording of you, can get past it.
- **It comes to you.** Say "Hey Sarathi" and its window opens over whatever you're doing, without taking your keyboard, then closes itself when it's done.
- **Change your mind.** Ask for something else while it's still working. Quick jobs happen straight away, a new question replaces the old one, and `stop` stops it.
- **You can see it listening.** The edge of your screen glows, and moves with your voice. It stays off if you've turned animations off.
- **Take your time.** If you pause on "and" or "to", it waits for the rest.

Get the voice in the **Setup** tab on a Mac (123 MB) or the **AI** tab on Windows (232 MB). It all runs on your computer. On an M-series Mac, speech starts in about a second the first time and faster after that. On Windows, listening uses about 350 MB of memory while it's on.

I trained the name detector for this project. With computer-made voices it had never heard, the Windows version answered to "Hey Sarathi" 24 times out of 30 in Indian accents. In 2 hours of people reading aloud, it never woke by mistake. "Sarathi" on its own is harder for it to catch. It hasn't been tested with many real people yet, so please [tell me how it does with your voice](https://github.com/DevadathanBijunath/sarathi/issues/new/choose).

## All your devices, one Sarathi

Join your computers and phone with a one-time code, then ask any of them to do something on another:

| You type or say | What happens |
|---|---|
| `open YouTube on the Dell` | it opens there |
| `send my essay from the MacBook to my phone` | the file goes straight across |
| `take a screenshot of the Dell and show me here` | the picture appears here |
| `find my phone`, `lock all my devices` | it rings, or they all lock |

There's no server and no password. Your devices talk straight to each other, encrypted, over your own [Tailscale](https://tailscale.com) or home Wi-Fi. It asks before it restarts anything, calls or texts. **[How to join them, and how it's kept safe](docs/devices.md)**.

The **[Android app](docs/android.md)** also works by itself: "Hey Sarathi", opening apps, tapping and typing, alarms, reading notifications, and calls and texts once you say yes. It answers weather, news, simple facts and "where did I park" without a computer, a key or an AI. It's new, and tested on a Samsung Galaxy M31.

## Pilot mode: it uses your apps for you

Off until you turn it on: type `pilot mode on`. On a Mac, macOS also asks you to allow SARATHI under Accessibility. Then the genie flies to each button and presses it:

| You type | It does |
|---|---|
| `open Calculator and add 12 and 30` | presses the buttons and tells you the answer |
| `click Save`, `turn on dark mode`, `scroll down` | does it in the app you were using |
| `in Notes, click New Note and type buy milk` | does each step in order |
| `open YouTube, search for lofi and click Shorts` | searches, then presses the button on the page |
| `drag Essay into the Science folder` | drags it with the mouse |
| `open Clock and set an alarm for 7` | works out the steps by itself, and carries on until it's done |
| `show me how to change the font`, `where is the save button` | draws a ring around the right button and lets you press it |
| `describe this chart`, `look at my screen` | asks first, then sends a picture of that window to your online brain and tells you what it sees |
| `carry on` | finishes the job after you took the mouse or pressed Esc |
| `watch me start a backup`, then do it once and say `done` | remembers the steps. Say `start a backup` and it does them again |
| `always use Apple Mail for email`, `never open links in Safari` | keeps to it whenever the online brain works out a job |

**On the phone too:** say `pilot mode on` in the Android app, then something like `open settings and turn on dark theme`. It needs an online brain: your own key on the phone, or one of your computers that has a key. It's new, so watch it while it works, and tap **Stop** if it goes wrong.

**How it works:** it reads the names of the buttons in one window. If the button you named isn't listed, it takes a picture of that window, finds the words on your computer, shows you what it found, and clicks only if you say yes. The picture is thrown away. (The whole thing is tested on Windows. On a Mac only finding the words is, so tell me how the click goes.) It does one step, looks again, and tells you what it really pressed.

**Staying safe:** it asks before buttons like Send, Buy or Delete. It stops at password boxes, and stays out of password, money and command-line apps. Press **Esc twice** or move the mouse to stop it. While you show it a job, it notes the names of what you click and what you type in boxes, only on your computer. It never reads password boxes, and leaves out anything that looks like a password, a long number or an email address. It only types words you said, and only puts someone you named in a "To" box. If you've added a key for the online brain, harder jobs use it, and the names on the window it's working in go to that AI. Card numbers, long codes and email addresses are taken out first. It can then also write the message. These checks go by names, so a badly named button could slip through. Watch it while it works.

**How good is it?** With a real free AI (GPT-OSS 120B on Groq), the quicker Pilot mode picked the right first step on 37 of 44 made-up screens, usually in under half a second. Most of its mistakes came from one confusing line in its instructions, fixed in version 2.3.1 but not scored again yet. That test only checked the first step, not whole jobs in real apps. Pilot mode on the phone and looking at pictures have only been tested with a stand-in AI. Naming the button works best. For jobs in everyday words, like "take back the last line I drew", it's hit and miss. On 30 made-up jobs written by an AI that hadn't seen how Sarathi works, it finished 21 on a Mac and 19 on Windows. Version 1.4 finished 20 and 13 of the same jobs. An earlier version of this page gave higher numbers, from easier jobs I wrote myself. When it gets lost, it stops and says so. On Windows, where the AI is smaller, it asks before its first guess. For harder jobs you can add your own [OpenRouter](https://openrouter.ai) key. The words in the window it's using then go to OpenRouter and the AI it picks, with long numbers and email addresses taken out. The score above is with Groq, not OpenRouter.

## Your calendar, Gmail and Telegram

All three are optional and off until you add them, in the **Setup** tab.

- **Calendar:** paste your calendar's "Secret address in iCal format" from Google Calendar's settings. Other calendars that give an `.ics` link should work too. Google can take a few hours to show new events there.
- **Gmail:** add your address and an [app password](https://myaccount.google.com/apppasswords), never your normal password. An app password can do more than read, so remove it at Google if you stop using this. Sarathi opens the inbox read-only.
- **Telegram:** make a bot with @BotFather and paste its token. Send the bot the 6-digit code Sarathi shows you, and it answers that one chat only. From there it does lists, reminders, timers, your calendar, the weather and questions. It won't open, press or send anything, or read your email. Telegram can see those chats.

I tested these with stand-ins, not real accounts, so please tell me how it goes.

## How it understands you

Three steps, fastest first:

1. **Rules** catch clear commands at once.
2. **A tiny brain** learns from [`app/examples.txt`](app/examples.txt), a plain list of example sentences. It trains in under a second when the app opens. Both versions learn from the same list.
3. **An AI on your computer** answers questions: Apple's own model on a Mac, or a small open model (Qwen3.5) on Windows. On both you can add a **more powerful one** (Gemma 4 E2B, a 2.6 GB download).

Whatever step understands you, the result is always one of a fixed list of skills. The AI never runs commands of its own, and nothing it reads online can make it do something.

**The more powerful AI:** get it in the **Setup** tab on a Mac or the **AI** tab on Windows. On my 35 harder questions it got 32 right, against 24 for Apple's model and 21 for the small Windows one. Replies usually take 1 to 3 seconds, or longer on a busy computer. It uses about 2.7 GB of memory on Windows, starts when you call Sarathi, and closes about 4 minutes after your last question. It can take up to 30 seconds to start on a busy 8 GB Mac, and Apple's model answers until then. A 4.2 GB one scored no better and was slower, so I left it out.

**Online brain (optional, off by default):** a small AI on a laptop can't think as well as a very big one. If you'd like the big one, add your own free key from [OpenRouter](https://openrouter.ai/settings/keys), [Groq](https://console.groq.com/keys) or [Google Gemini](https://aistudio.google.com/apikey). It's in **Setup** on a Mac or phone, and in the **AI** tab on Windows.

- When one service is busy or its free limit is used up, the next one answers. If none can, the AI on your device takes over. More keys mean it runs out less often. Free limits still apply. In my first tests with a free OpenRouter key, most questions took 4 to 9 seconds, and one took 20. Now, if a service hasn't begun to answer after 10 seconds, the next one has a go, and then the AI on your device.
- Simple commands like "open YouTube" never go online.
- It can't do anything by itself. It can only answer, or name commands Sarathi already has, and those go through the same rules. Words in a message or reminder have to come from you.
- On a Mac or PC, it also works with a server of your own, such as [OmniRoute](https://github.com/cheaper-inference/OmniRoute).

**Looking things up:** facts and news come from Wikipedia and [Wikidata](https://www.wikidata.org), with no account needed. It starts speaking as soon as the first sentence is ready. To search the whole web, add your own [Brave Search key](https://brave.com/search/api/) in the **Setup** tab on a Mac or the **AI** tab on Windows. Brave asks for a card and may charge you if you go past its free monthly credit. I tested that part with a stand-in for Brave, not a real key, so please tell me how it goes.

**How good is it?** On 30 requests it had never seen, the Windows version got 25 right and the Mac version 26. I then fixed what it missed. When it gets yours wrong, [tell me the sentence](https://github.com/DevadathanBijunath/sarathi/issues/new/choose) or teach it yourself.

## Install on Windows

You need 64-bit Windows 10 or 11. Commands, timers and to-dos use about 40 MB of memory.

**Quick way:** download `SARATHI.exe` from the [latest release](https://github.com/DevadathanBijunath/sarathi/releases/latest) and open it. Windows may warn you that it doesn't know the app, because it isn't signed with a paid certificate. GitHub builds it from the code you see here.

**Or build it yourself:** [download this project](https://github.com/DevadathanBijunath/sarathi/archive/refs/heads/main.zip), unzip it, open PowerShell in the `windows` folder, and run this. It uses the compiler that's already in Windows, so there's nothing else to install.

```powershell
powershell -ExecutionPolicy Bypass -File install.ps1
```

Web answers work straight away, showing the closest passage it finds. For proper answers in a sentence or two, open the **AI** tab and press **Download it**. It's a 0.6 GB download and uses about 0.9 GB of memory, only while you're asking. On a 2019 laptop processor, most answers took 2 to 6 seconds. It's sized for PCs with 4 GB of memory, though I haven't tried it on one yet, so please tell me how it goes.

## Install on a Mac

You need a Mac with Apple silicon, macOS 26 or later, and Apple Intelligence turned on (for questions). Apple Intelligence needs 8 GB of memory, which these Macs all have.

```bash
xcode-select --install   # Apple's free developer tools, if you don't have them
git clone https://github.com/DevadathanBijunath/sarathi.git
cd sarathi
bash install.sh
```

To open it at login, add `~/Applications/SARATHI.app` in System Settings > General > Login Items. macOS will ask before Sarathi can take screenshots, write notes or control Spotify.

## Teach it

Open `app/examples.txt`, add your sentence under the right skill, and run `bash install.sh` again. Then check nothing else broke:

```bash
~/Applications/SARATHI.app/Contents/MacOS/SARATHI --eval tests/requests.txt   # Mac
```

On Windows, run `windows\install.ps1` again, then `cmd /c "%LOCALAPPDATA%\Programs\Sarathi\SARATHI.exe --eval tests\requests.txt"`.

That only checks understanding. Nothing is carried out. **Example sentences are the easiest way to contribute**, especially ones it got wrong.

## The genie

- Click it to open the panel. It stays still while you use it. Double-click for a trick, drag it to throw it, right-click for a menu.
- Hats, colors, sizes and a switch to stop it moving around are in the Style tab.
- On a Mac, to turn on Do Not Disturb during focus time, make two shortcuts in the Shortcuts app named `Focus On` and `Focus Off`.

## Claude chats, phone and laptop (Mac only, optional)

It shows your **Claude Code** chats as little genies, tells you when one finishes or needs you, and opens it with a click.

Settings are in `~/.config/sarathi/config`, which the gear button opens. Press refresh after you save.

**Android phone.** Run `brew install scrcpy` and `brew install --cask android-platform-tools`, turn on USB debugging on the phone, and put its serial number from `adb devices` in `PHONE_SERIAL`. You get mirroring, screenshots, recording, camera, sending files, and alerts when a Claude chat finishes. For wireless use, plug it in once, press Reconnect, and fill in `PHONE_LAN_IP` or `PHONE_TS_IP`. Only do this on networks you trust: wireless debugging gives strong control of a phone.

**Another laptop.** Put [Tailscale](https://tailscale.com) on both, then part of its Tailscale name in `LAPTOP_MATCH`. The screen opens with Windows App (Windows Pro), Screen Sharing (Linux with VNC) or RustDesk. Sleep, restart and shut down use an SSH key and ask first. Wake needs Wake-on-LAN and the same home network.

## Privacy

Your commands, to-dos, reminders, routines and what you ask it to remember stay on your computer. The one exception is the online brain, if you turn it on: your questions, requests it isn't sure about and the last few things you both said then go to the AI services you added. Card numbers, long codes and email addresses are taken out first, and OpenRouter is told to use only AIs that don't keep what you send, unless you allow the others. Groq and Google have their own rules about what they keep, so read those before adding their keys. What you ask it to remember is never added, except instructions that start with "always" or "never", which go along with Pilot jobs. Anything you say in the chat can be sent too. A picture of a window is only sent after you say yes, each time, and nothing can be taken out of it. In Pilot mode on the phone, the words on the app's screen go to the online brain. If the phone has no key, they go through your own computer, which uses its key. Keys are kept in the Mac's Keychain, locked to your Windows account, or locked by the phone's own safe. For the weather, the name of the place goes to [Open-Meteo](https://open-meteo.com). On the phone, the news and general questions come from Wikipedia. When it doesn't know how to draw something, the name of that thing goes to [Iconify](https://iconify.design). Your calendar link, Gmail password and Telegram token are kept in the Mac's Keychain, or encrypted for your account on Windows. Listening for "Sarathi" is off until you turn it on. Then the microphone stays on, and your computer listens for the name by itself. On a Mac, all the listening happens on the Mac. On Windows it's the same once you download the voice. Without that download, what you say after the name goes through Windows' own voice typing, which uses Microsoft's online service. Time in each app is only counted once you ask for it, and is kept for a week. If you add them, Sarathi connects to Google for your calendar and Gmail, and to Telegram for your bot. Email text is only read on your computer. The camera is only used when you ask, for one photo that stays on your computer and isn't saved. It never says who somebody is. There's no analytics. General questions, like "how deep is the ocean", are sent to Wikipedia, or to Brave Search if you added a key. Questions with words like I, my, you, he or she aren't sent, but a name you type in a general question is. Turn off **Look up questions online** to keep every question on your computer. Pilot mode reads windows on your computer only, unless you add a key for the online brain. Your keys are kept in the Mac's Keychain, or encrypted for your Windows account. Searching or opening a site uses your browser as usual. Claude limits come from Claude Code's own `/usage` command, and chats are read from its local files.

## Good to know

- Small AIs that run on your own computer can get facts wrong. Check anything important.
- Reading chats and limits relies on how Claude Code works today, so an update could break that part.
- Phone and laptop control has been tried with one Samsung phone and one Windows laptop.

## Remove it

**Windows:** turn off "Open when I sign in" in the Style tab, quit Sarathi, then delete `%LOCALAPPDATA%\Programs\Sarathi`, `%LOCALAPPDATA%\Sarathi` and its Start menu shortcut.

**Mac:** quit Sarathi, then delete `~/Applications/SARATHI.app`, `~/.local/share/sarathi`, `~/.config/sarathi`, `~/.cache/sarathi` and `~/.cache/claude-usage`.

## Credits

Made by [Devadathan B](https://github.com/DevadathanBijunath), with some help from AI. Phone mirroring uses [scrcpy](https://github.com/Genymobile/scrcpy). The downloadable AIs use [llama.cpp](https://github.com/ggml-org/llama.cpp) (MIT) with [Gemma 4](https://ai.google.dev/gemma) (Apache 2.0) and [Qwen3.5](https://huggingface.co/Qwen/Qwen3.5-0.8B) (Apache 2.0). The voice is [Supertonic 2](https://huggingface.co/Supertone/supertonic-2) (model under OpenRAIL-M), run by [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) (Apache 2.0). When it can't draw something yet, it looks it up once and remembers. Those drawings come from the open icon sets at [Iconify](https://iconify.design), each under its own free licence. Telling voices apart uses a [3D-Speaker](https://github.com/modelscope/3D-Speaker) model (Apache 2.0). On Windows, speech becomes text with [Moonshine](https://github.com/moonshine-ai/moonshine) (MIT). The name detector builds on two models from [openWakeWord](https://github.com/dscripka/openWakeWord), including Google's speech embedding (both Apache 2.0). I trained it on made-up speech from [Piper](https://github.com/rhasspy/piper) voices based on LibriTTS-R and VCTK, and on recordings from [LibriSpeech](https://www.openslr.org/12) (all CC BY 4.0). Some features were inspired by [OpenUltron](https://github.com/codeWithNitish01/OpenUltron). The genie is an original design. This is an independent project, not made or endorsed by Anthropic, Apple, Microsoft, Alibaba or Tailscale. Web answers use text from [Wikipedia](https://en.wikipedia.org), under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). [MIT licence](LICENSE).
