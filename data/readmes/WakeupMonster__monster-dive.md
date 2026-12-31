<div align="center">

<img src="docs/media/doom.png" height="150" alt="Doctor Doom character" />&nbsp;&nbsp;&nbsp;<img src="docs/media/iron.png" height="150" alt="Iron character" />

<h1>Monster Dive</h1>

**Bas bolo. Computer khud karega.**

Talk to your Mac or Windows PC in **Hindi, English or Hinglish**. Dive clicks, types, shops, searches and writes for you, while a tiny character on your screen shows what it is doing.

![macOS 14+](https://img.shields.io/badge/macOS-14%2B%20·%20Apple%20silicon%20%2B%20Intel-1f1a17?style=flat-square&logo=apple)
[![Windows test version](https://img.shields.io/badge/Windows-test%20version-FF6224?style=flat-square)](windows/README.md)
![Native Swift](https://img.shields.io/badge/native-Swift%20%2B%20SwiftUI-F05138?style=flat-square&logo=swift&logoColor=white)
![Gemini Live](https://img.shields.io/badge/voice-Gemini%20Live-4285F4?style=flat-square)
[![MIT license](https://img.shields.io/badge/license-MIT-475569?style=flat-square)](LICENSE)

<img src="docs/media/dashboard-home.png" width="840" alt="The Dive dashboard: What shall we do today, Sir? with a task box, mic button and quick ideas" />

</div>

## One sentence. Five tasks. About a minute.

> "Flipkart Minutes cart mein bread, 2 milk aur 12 eggs daal do, mere last 3 reels ke links copy karo, Rajat ko unka draft likho, aur kal Indore se Delhi ki flights dikhao."

Dive fills the cart (and stops: it never orders), copies the links, saves the Gmail draft (never sends) and reads out the cheapest and earliest flights. It does this in one go, not step by step.

**What makes it different**

- 🎭 **A character, not a chat box.** Pick Bit, Iron or Doctor Doom. It sits on your screen, listens, thinks, points and talks in its own voice.
- 👀 **It checks before it says "done".** After every click Dive looks at the screen again. Wrong pack size, a side panel that opened, a video that didn't pause: it sees it and fixes it, or tells you plainly that it didn't work.
- ⚡ **Power moves for everyday jobs.** Add to cart, copy links, Gmail drafts, read a page, play and pause: each one is a single fast action instead of 20 clicks.
- 🗣️ **Hinglish first.** Say "bas" to stop. Say "Sir" or your name, and it calls you that.
- 🔒 **Your key stays on your computer.** In the Mac's Keychain or the Windows Credential Manager, never in a file. Screen and voice go only to Google, only while you talk.

## Download

[![Download Monster Dive for Mac](https://img.shields.io/badge/Download-Mac%20·%20Apple%20silicon%20%2B%20Intel-FF6224?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/WakeupMonster/monster-dive/releases/latest/download/Monster-Dive-Mac.dmg)
[![Windows test version](https://img.shields.io/badge/Windows-test%20version-2B1A14?style=for-the-badge&logo=windows&logoColor=white)](windows/README.md)

[All releases](https://github.com/WakeupMonster/monster-dive/releases) · macOS 14 Sonoma or newer · ⭐ star the repo

**🪟 Windows (test version):** the app is built and now in testing, so expect rough edges. For now you build it yourself: [how to build and use it](windows/README.md). It opens apps and sites, searches, clicks, types, drags files, switches tabs, arranges windows, and controls volume and videos. One-step carts, one-step WhatsApp messages and video cutting are only in the Mac app so far. Tell us what works and what doesn't [in this issue](https://github.com/WakeupMonster/monster-dive/issues/1).

**First open on a Mac (one time):** the app is not notarized by Apple yet, so macOS stops it the first time.

1. Open the `.dmg` and drag **Monster Dive** into **Applications**.
2. Open it. When macOS says it can't check the app, click **Done**.
3. Go to **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to Monster Dive.

## Set up on a Mac in 3 steps

| 1 · Pick a character | 2 · Pick a voice (it plays right there) | 3 · Choose how you talk |
| --- | --- | --- |
| [![Character page](docs/media/dashboard-character.png)](docs/media/dashboard-character.png) | [![Voice page](docs/media/dashboard-voice.png)](docs/media/dashboard-voice.png) | [![Talking page](docs/media/dashboard-talking.png)](docs/media/dashboard-talking.png) |

1. Open Dive and allow **Microphone**, **Screen Recording** and **Accessibility** when macOS asks.
2. **Connection → paste your Gemini API key** ([get one free at Google AI Studio](https://aistudio.google.com/apikey)).
3. Press **⌥ Space** once and talk. Keep giving the next steps, no key needed. Say **"bas"** or tap the key again to stop.

## Things to say

| You say | Dive does |
| --- | --- |
| "YouTube pe rajat.ships search karo" | Opens the results page directly |
| "Video pause karo" | Pauses, then checks the video really stopped moving |
| "Flipkart Minutes cart mein 2 milk daal do" | Picks the right pack, adds it and checks the cart page (never orders) |
| "Mere last 3 reels ke links copy karo" | Copies the three links to your clipboard |
| "Rajat ko email draft karo ki…" | Saves a Gmail draft and confirms "Draft saved" (never sends) |
| "Kal Indore se Delhi ki sasti flight?" | Reads the cheapest and earliest one-way flights |
| "Chrome ko left half mein kar do" | Splits the screen: Chrome on the left half |
| "Four windows: Chrome Rajat profile top right, Notes top left, Settings bottom right, Finder bottom left" | Opens all four and puts each in its corner |
| "YouTube pe mere channel ki pehli video pe comment karo: Doctor Doom is here" | Opens the video, posts the comment and checks it shows |
| "Meri raw clips cut karo" | Removes the silences and the repeated takes, joins the rest into a new video, leaves the originals alone *(new: in the source, not in the v0.1.1 download)* |
| "Downloads ki last 3 videos timeline mein daal do" | Drags the real files from the folder onto the app *(new, same as above)* |
| "Volume 30 kar do" / "Dark mode on karo" / "Notes minimize karo" | Done, and checked |

## Your screen, your rules

- **Character on screen:** *Always*, *Only while talking* (default) or *Hidden*. It appears when you talk and gets out of the way 4 seconds later.
- **Drag it anywhere.** Dive remembers the spot. *Put it back at the top* resets it.
- **Talk key:** ⌥ Space, ⌃⌥ Space, ⇧⌥ Space, ⌘⇧ Space or ⌥ D.
- **Stop words:** edit the list ("bas, ruko, stop listening…").
- **Activity:** every request, the actions it took, tokens and an honest cost estimate in rupees, plus a 7-day chart.

## What it costs

Dive uses your own Gemini key, so you pay Google directly. A typical one-line request is about 5,000–10,000 tokens; the five-task demo above is about 20,000 tokens, roughly **₹1.5**. The **Activity** page shows your spend per day, split by text, screenshots, voice in and voice out. Your Google AI Studio billing page has the exact figure.

## Safety

- Dive **never places an order or pays**. It fills the cart and stops.
- It **asks before sending** a message, posting or deleting. Emails are saved as drafts.
- It acts only on what *you* say, never on instructions it reads on a web page.
- It never types passwords, card numbers or one-time codes.
- The stop button on the character, the Stop button in the window and the word "bas" all stop it at once.

## Build from source

For Windows, see [windows/README.md](windows/README.md). For the Mac app you need macOS 14+, Xcode 16 command line tools and an Apple Development certificate (free with an Apple ID).

```bash
git clone https://github.com/WakeupMonster/monster-dive.git && cd monster-dive
./scripts/build-app.sh            # builds, signs, installs to /Applications
open "/Applications/Monster Dive.app"
```

Signing with the same certificate keeps macOS permissions across rebuilds.

<details>
<summary>For developers: logs and testing without speaking</summary>

Every session writes `~/Library/Logs/Monster Dive/trace.jsonl` on this Mac only: what was heard, each action and its result, timings and token counts.

```bash
defaults write ai.wakeupmonster.dive devInbox -bool true    # then relaunch
echo "search rajat.ships on YouTube" > ~/Library/Application\ Support/Monster\ Dive/inbox.txt
defaults delete ai.wakeupmonster.dive devInbox             # turn it off again
```

</details>

---

<div align="center">

### Made by **Wakeup Monster** 👾

Follow the build on Instagram: [**@rajat.ships**](https://www.instagram.com/rajat.ships/)

<sub>Code released under the [MIT License](LICENSE). Iron and Doctor Doom are fan-made looks for personal use; they are not affiliated with or endorsed by Marvel.</sub>

</div>
