<p align="center"><img src="docs/images/hero.svg" alt="Volaire. Say it. Watch your Mac do it." width="100%"></p>

<p align="center">
<a href="https://github.com/atatess/Volaire/releases"><img src="https://img.shields.io/badge/release-0.18.0-8b5cf6?style=for-the-badge&labelColor=110e33" alt="Latest release"></a>
<img src="https://img.shields.io/badge/macOS-14%2B-8b5cf6?style=for-the-badge&labelColor=110e33&logo=apple&logoColor=white" alt="macOS 14 or later">
<img src="https://img.shields.io/badge/Swift-6-8b5cf6?style=for-the-badge&labelColor=110e33&logo=swift&logoColor=white" alt="Swift 6">
<img src="https://img.shields.io/badge/dependencies-1-8b5cf6?style=for-the-badge&labelColor=110e33" alt="One dependency">
<a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-8b5cf6?style=for-the-badge&labelColor=110e33" alt="Apache 2.0"></a>
</p>

<p align="center"><b>An open, native Mac assistant that hears you, sees the screen and does the work with your real mouse and keyboard.</b><br>
No plugins. No list of supported apps. No “Hey”. You talk, it is already moving.</p>

<p align="center"><a href="#get-it-running">Get it running</a> · <a href="#it-knows-when-you-mean-it">The magic trick</a> · <a href="#the-numbers">Numbers</a> · <a href="#how-it-works">How it works</a> · <a href="#you-stay-in-charge">Safety</a> · <a href="docs/live.md">Handbook</a></p>

---

> [!WARNING]
> **Early prototype, real power.** Volaire uses your real mouse and keyboard in every app. While a request runs, it sends pictures of **everything on your screens** to ChatGPT, under your own account. It asks before it sends, deletes, buys or publishes, but it can make mistakes, and a web page can try to mislead it. Close what it should not see, and stay near.

## Just say it

| You say | It does |
| --- | --- |
| *“Go to Hacker News, open the newest stories and tell me what the first one is about”* | Hacker News is open **10 seconds before you stop talking** |
| *“Pull up the article about the moon, or no, not the moon, I mean Mars”* | Skips the moon |
| *“Look up Ada Lovelace …” “… actually, make that Grace Hopper instead”* | Changes course without starting over |
| *“Put these receipts into a new Numbers table and tell me if anything looks odd”* | Reads them, types them in, spots the odd one |
| *“Where do I change the password here?”* | Circles it on your screen |
| *“Find the cheapest direct bus to Ankara tomorrow evening. Stop before choosing a seat.”* | Searches, compares, stops |
| *“Wait, stop”* | Stops in about half a second |

No window gets in the way. A small see-through purple pointer shows where it works, answers appear in a bubble beside it, and it can draw on the screen to explain something. English and Turkish by voice, typing with **⌥⇧Space**.

## It knows when you mean it

Volaire listens all the time and has **no wake word**. Talk to a friend, take a call, play music. It works out by itself which words are for it.

<p align="center"><img src="docs/images/room.svg" alt="Nine sentences in a room. Volaire acts on the three that are meant for it and leaves the six between people alone." width="100%"></p>

A tiny neural network on your Mac, 305 KB, makes the first guess in about **0.03 seconds**. Clear talk between people stops there. Clear requests in a quiet room start at once, while ChatGPT double-checks. When it is not sure, it asks ChatGPT first. It only ever sends words, never sound. We trained the network on 26,924 made-up scenes, and [the data, the trainer and the recipe](Scripts/hunch/README.md) are all in this repository.

## The numbers

<p align="center"><img src="docs/images/skybench.svg" alt="Time to fill 15 fields from a CV. Volaire 13 to 18 seconds, Skydive 24 to 27 seconds as published." width="100%"></p>

| Result | On what |
| ---: | --- |
| **12&nbsp;of&nbsp;14** | tasks right that it had never seen, one try each, median 13 s |
| **39&nbsp;of&nbsp;40** | right on tasks we practised on |
| **6&nbsp;of&nbsp;6** | spoken requests done on the real screen in the newest run, with **11 of 11** sentences between people left alone |
| **5%** | of words misheard in hard English recordings, down from 24% with macOS dictation. 3% with Parakeet |
| **1** | library by others, for hearing, [in the repository](Vendor/TinyASR). 37,000 lines of Swift, 33,000 lines of tests |

One Mac, few tasks, recorded computer voices. [What we measured, how, and what went wrong](docs/results.md)

## Get it running

You need a Mac with Apple silicon, macOS 14 or later (**macOS 26 for voice**) and a ChatGPT plan.

<p align="center"><a href="https://github.com/atatess/Volaire/releases/latest/download/Volaire.dmg"><img src="docs/images/install.png" alt="Left: the disk image. “One last thing by hand. Drag Volaire into Applications.” Right: the first launch, a paper plane on its way past hands, eyes, mind and ears." width="100%"></a></p>

**[Download Volaire](https://github.com/atatess/Volaire/releases/latest/download/Volaire.dmg)**, drag it into Applications and open it from there. Signed and checked by Apple.

The first launch asks for what it needs, one thing at a time:

- **Hands:** Accessibility, so it can click and type. macOS 27 calls it Device Control and Data Access, 27.3 System & App Protection Override.
- **Eyes:** Screen Recording, so it can see the screen.
- **A mind:** your own ChatGPT plan. There is no API key, and Volaire never buys credits.
- **Ears:** the Microphone, only if you want to talk to it.

Is Volaire switched on in the list and still waiting? Then the entry belongs to an older copy with another signature. Since 0.17.2 Volaire clears that up itself. By hand: select Volaire in the list, remove it with **–**, open Volaire again and let it ask once more.

Then say what you want. From 0.17 on, Volaire [keeps itself up to date](docs/live.md#speaking-to-it).

<details>
<summary><b>Build it yourself</b></summary>
<br>

With a current Xcode:

```sh
git clone https://github.com/atatess/Volaire.git && cd Volaire
Scripts/build-app.sh --release
open dist/Volaire.app
```

macOS ties the permissions and the saved sign-in to the signature, so a build of your own asks for them again. Sign every build with the same certificate to keep them:

```sh
export VOLAIRE_SIGN_IDENTITY="<fingerprint of your Apple Development certificate>"
Scripts/build-app.sh --release
```

If macOS still refuses after you allowed it, remove Volaire from the list in System Settings, add the exact copy you are running and open it again. Screen Recording takes effect after a restart of Volaire.
</details>

<details>
<summary><b>Better hearing in English</b></summary>
<br>

Volaire reads English speech with [TinyASR](https://github.com/dkaraush/tinyasr) ([Apache 2.0](Vendor/TinyASR/README.md)), a small open speech model that is part of the app. There is nothing to install.

It hears even better with the larger [Parakeet TDT 0.6B v2](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2) by NVIDIA ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)), in the Core ML version by [FluidInference](https://huggingface.co/FluidInference/parakeet-tdt-0.6b-v2-coreml). Parakeet is not part of the app and Volaire never downloads it. If FluidVoice or another app that uses FluidAudio has put it on your Mac, Volaire uses it. For every other language, the dictation of macOS does the work.
</details>

## How it works

<p align="center"><img src="docs/images/flow.svg" alt="Your voice becomes words on the Mac. A small network guesses whether they are for Volaire. Clear talk is forgotten, unclear words go to ChatGPT for a yes or no. Requests enter one loop with a picture of the screen, rules in code hold back serious steps for your yes, and mouse and keyboard do the rest." width="100%"></p>

- **One loop, any app.** The model gets the picture, answers in short command lines, and each line runs the moment it arrives. No integrations and no scripts for single sites.
- **It works while you talk.** The first words already go out. Opening, scrolling and looking around happen during your sentence. What changes something waits for a pause.
- **Names beat pixels.** `click "Save As…"` or `menu File > Export To > PDF…` goes through Accessibility, so a moved button is still the right button.
- **New words steer, they do not restart.** Change your mind in the middle and the work bends.

[The whole story, step by step](docs/live.md#how-it-works)

## You stay in charge

- **Touch the mouse and it steps aside.** **⌥⇧.** or Escape twice stops everything, and so does “stop”.
- **Serious steps wait for you.** Sending, deleting, buying and publishing need your yes. Just say it. What is hard to take back, such as paying, needs more than the bare word: “yes, pay”. With music on or people talking, that takes a click or a key. These rules are code, not a request to the model. They are strong, but [not airtight](docs/live.md#what-it-will-not-do).
- **Passwords are yours.** It does not type into password fields and leaves macOS security prompts alone.
- **Sound never leaves the Mac.** Words can, when Volaire is not sure whom they are for or while it works for you. Pictures go out only while a request runs. [Exactly what leaves, and what stays](docs/live.md#what-leaves-the-mac)

Found a way around any of this? [Tell us privately](SECURITY.md).

## Seven days, thirteen releases

| Version | What it learned |
| --- | --- |
| [**0.18**](https://github.com/atatess/Volaire/releases/tag/v0.18.0) · 31 Dec | Hears English well on every Mac, with nothing to install |
| [**0.17.2**](https://github.com/atatess/Volaire/releases/tag/v0.17.2) · 31 Dec | Gets past an old entry in the permission list |
| [**0.17.1**](https://github.com/atatess/Volaire/releases/tag/v0.17.1) · 31 Dec | The first one that can arrive by itself |
| [**0.17**](https://github.com/atatess/Volaire/releases/tag/v0.17.0) · 30 Dec | Stops missing requests, keeps itself up to date |
| [**0.16.2**](https://github.com/atatess/Volaire/releases/tag/v0.16.2) · 29 Dec | Installs beautifully and shows newcomers the way |
| [**0.16.1**](https://github.com/atatess/Volaire/releases/tag/v0.16.1) · 29 Dec | Keeps talk with others out more strictly |
| [**0.16**](https://github.com/atatess/Volaire/releases/tag/v0.16.0) · 29 Dec | Always listening, no wake word |
| [**0.15.1**](https://github.com/atatess/Volaire/releases/tag/v0.15.1) · 28 Dec | Takes the link it meant after a near miss |
| [**0.15**](https://github.com/atatess/Volaire/releases/tag/v0.15.0) · 28 Dec | Works while you talk, hears far better, gets its own pointer |
| [**0.12**](https://github.com/atatess/Volaire/releases/tag/v0.12.0) · 28 Dec | Tells requests from talk, adds Turkish |
| [**0.11**](https://github.com/atatess/Volaire/releases/tag/v0.11.0) · 27 Dec | First voice, starts before the sentence ends |
| [**0.10.2**](https://github.com/atatess/Volaire/releases/tag/v0.10.2) · 27 Dec | One loop for the whole desktop |
| [**0.9**](https://github.com/atatess/Volaire/releases/tag/v0.9.0) · 26 Dec | Watches a window, checks what it clicks |

## Where it still falls short

It is a prototype, and you will notice. A real voice at a real microphone is barely tested. A sentence that could be for either, such as “Is it raining outside?”, may be taken for a request. It uses your real pointer, so you cannot work on something else meanwhile. Charts and slides are slow. [All known limits](docs/live.md#known-limits)

## Join in

The best help right now: try it on something strange and [tell us what broke](https://github.com/atatess/Volaire/issues). Leave private things out of screenshots. `swift test` runs the tests. A few need a display that is on.

## Thanks

To OpenAI's Skydive for showing what a computer can feel like, to [SkyBench](https://github.com/0xtigerclaw/skybench) for a test anyone can repeat, to [TinyASR](https://github.com/dkaraush/tinyasr) for hearing that fits into an app, and to NVIDIA and FluidInference for Parakeet on the Mac.

[Apache License 2.0](LICENSE), for the code and not for the name “Volaire”. An independent project, not affiliated with OpenAI or Apple.
