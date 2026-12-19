<p align="center">
  <img src="screenshots/omnitor-icon-192.webp" width="96" height="96" alt="OmniTor icon">
</p>

<h1 align="center">OmniTor</h1>

<p align="center"><img alt="Downloads" src="https://img.shields.io/github/downloads/1tordroid/OmniTor-Releases/total?label=downloads"> <img alt="Latest" src="https://img.shields.io/github/v/release/1tordroid/OmniTor-Releases?label=version"></p>

<p align="center"><b>The first all-in-one AI app for Android.</b><br>
Connect Claude, ChatGPT, Gemini, Grok and 390+ more, merge them into one, and let the Assistant do the work.<br>
Official OmniTor, an OmniRoute client fork for Android: one OpenAI-compatible address for every app.</p>

<p align="center">
  <a href="https://github.com/1tordroid/OmniTor-Releases/releases/latest"><b>Download the latest APK</b></a> ·
  <a href="https://omnitor.tordroid.com/">Website</a> ·
  <a href="GUIDE.md">Guide</a> ·
  <a href="FEATURES.md">All features</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

<p align="center">
  <img src="screenshots/omnitor-v209-home.webp" width="200" alt="OmniTor 2.0.9: Home">
  <img src="screenshots/omnitor-v209-dashboard.webp" width="200" alt="OmniTor 2.0.9: Dashboard">
  <img src="screenshots/omnitor-v209-build.webp" width="200" alt="OmniTor 2.0.9: Build">
  <img src="screenshots/omnitor-v209-settings.webp" width="200" alt="OmniTor 2.0.9: Settings">
  <img src="screenshots/omnitor-v209-chat.webp" width="200" alt="OmniTor 2.0.9: Chat">
  <img src="screenshots/omnitor-v209-chat-answer.webp" width="200" alt="OmniTor 2.0.9: An answer in chat">
  <img src="screenshots/omnitor-v209-search.webp" width="200" alt="OmniTor 2.0.9: Search everything">
  <img src="screenshots/omnitor-v209-connect.webp" width="200" alt="OmniTor 2.0.9: Connect an AI">
  <img src="screenshots/omnitor-v209-rescued.webp" width="200" alt="OmniTor 2.0.9: Rescued files: a repaired photo and video">
</p>

## Screenshots

The screens above are OmniTor 2.0.9 on a phone (Coral colour, dark mode). Indigo is the default; Blue, Gold, Coral and Teal are in Settings, each in light and dark.

**Withdrawn for now, coming back** (Settings → OmniTor AI → Details): offline uncensored chat with 10 models, offline video, offline photo, offline AI photo to video and offline build tools. Built, then taken out in 1.16.0 because it ran only on the phone's processor and was too slow.

<p align="center">
  <img src="screenshots/omnitor-v209-withdrawn-1.webp" width="200" alt="OmniTor 2.0.9: Phone AI, withdrawn for now">
</p>

## Only in OmniTor

Things no on-device chat app, AI company app or PC gateway does today, checked against what they publicly offer:

- **Gateway, sign-in and Assistant on one phone.** A full OmniRoute AI gateway, sign-in with your own Claude, ChatGPT, Gemini and Grok accounts (no API key), and an Assistant that acts. No PC, no server.
- **Two of your AIs talk to each other.** Gemini and ChatGPT (or any two you connect) take turns in a debate, review or brainstorm.
- **Merge all, on the phone.** One model name for every AI and account. At 99% quota the next takes over mid-task with a summary of the chat.
- **Photo → video with no AI quota.** The Assistant makes a short video from a photo right on the phone, free and unlimited.
- **Photo and video edits by asking.** "Make it vintage", "compress this video", "make a GIF": done on the phone, saved to your gallery.
- **Build apps on the phone.** One-tap toolchains for Android, Python, Go, Rust, .NET and more.
- **An engine that updates itself.** The gateway engine checks for updates every day and goes back by itself if a new one does not start.
- **Account safety built in.** Paced requests, ban-sign detection and a 99% quota stop.
- **The Assistant uses your phone like you do.** It opens apps, reads the screen, taps and types, and asks before anything that sends, pays, deletes or calls.
- **Damaged files, repaired before the AI reads them.** A cut-off photo or a broken video becomes a working copy; the original is never touched.

## What it does

- **One AI gateway on your phone.** A full OmniRoute server runs on the phone at `http://127.0.0.1:20128/v1`. Any app that speaks the OpenAI API can use it. No PC, no cloud, no monthly fee.
- **Connect any AI your way.** Sign in with the account you already pay for, or paste an API key. Your password goes only to the AI company.
- **Sign in with your website account, no API key.** Free plans work. ChatGPT, Gemini, Claude, Grok, DeepSeek, Microsoft Copilot, Perplexity, Kimi, HuggingChat and Poe: on the Dashboard, tap **Connect**, then **Or sign in with your website account**. The site's own Google, Microsoft and Apple buttons work there. Several accounts of each join Merge all.
- **Merge all AIs and accounts.** One model name, `omnitor`, for all of them. Several accounts of the same AI work too (for example 3 Claude and 2 Gemini), each with its own place. Pin them as 1, 2, 3 in any order; at 99% quota the next one takes over mid-task and gets a summary of the chat, so the work carries on.
- **An Assistant that does things.** It always uses Merge all, so a long job keeps going when one account runs out. Talk (in-app voice typing with a live bar, no Google popup) or type in English, Hindi or Hinglish, in any mix. It starts the server, merges and tests your AIs, signs into sites with your saved logins, downloads files and videos, reads your GitHub repos, installs plugins and runs real coding jobs. MCP connectors are supported. It remembers lasting facts about you, checks news, prices and versions on the web before answering, and keeps a checklist for multi-step jobs.
- **Voice call.** Tap the phone icon in the Assistant and talk. It answers out loud, then listens again; tap while it speaks to cut in. Leave the app and the call keeps going; its notification shows what OmniTor is doing.
- **Phone control.** The Assistant opens apps, reads the screen, taps, types and scrolls for you. It asks before anything that sends, pays, deletes or calls, and never types passwords.
- **Search everything.** One box with filter chips finds chats, messages, settings, tools, AIs, tasks, memory and files.
- **Reads almost any file up to 50 MB** (PDF, Word, Excel, PowerPoint, e-books, code, video, audio, zip) and makes PDF, Word, Excel and PowerPoint files. A damaged photo, video or audio file is repaired first: the working copy goes to Download/OmniTor Rescued, missing parts of a photo can be filled by your own image AI, and Settings → Rescued files lists every repair with its report.
- **Pictures and videos from text** with your strongest AI, or with two or three AIs at once to keep the best. **Audio overview** makes a two-voice spoken summary on the phone, with no AI quota.
- **Projects, Study mode, Translator, your own personas, chat import** from ChatGPT and Claude, a preview for web pages the AI writes, and replies that finish in the background.
- **Research and compare.** Deep research writes a report with sources from many web pages, and web answers cite sources [1] [2]. **Compare all my AIs** shows each AI's answer side by side, and **Two AIs talk** lets two of your AIs (for example Gemini and ChatGPT) take turns in a debate, review or brainstorm.
- **Scheduled tasks.** For example "every day at 08:00 give me the news". The result arrives as a notification and a new chat.
- **Your phone's assistant.** Long-press the power button to talk to OmniTor (Settings → Phone assistant). Quick-settings tile, app-icon shortcuts, Share to OmniTor and Ask OmniTor on selected text.
- **Phone actions.** Alarms and timers (OmniTor rings itself if the phone has no clock app), flashlight, music, battery, calendar, SMS, email and calls by contact name, maps, navigation, apps and the Wi-Fi, Bluetooth and volume panels. Calls, SMS and email open for you to confirm; nothing is sent by itself.
- **Home-screen widgets:** Ask, Talk, Photo, Video and File, plus a 1×1 Talk button.
- **Safe accounts.** Paced requests, ban-sign detection and a 99% quota stop help keep your AI accounts in good standing.
- **OmniTor AI, your own AI on the phone: withdrawn for now, coming back.** Offline chat, offline photo and video generation, offline AI photo to video and offline build-tool support were withdrawn on 5 December 2026 (1.16.0) because they ran on the phone's processor only and were too slow. They come back in a later update once they are fast and reliable. [What it did and why it was withdrawn](#omnitor-ai-on-the-phone-withdrawn-for-now).
- **Photos and videos.** Quick edits on the phone, photo → video on the phone with no AI quota, a sharp photo from any video, or use your AI accounts to enhance, restyle and turn a photo into a video.
- **Build on the phone.** One-tap toolchains for Android, iOS, Windows, Linux, macOS and media editing, plus **Coding languages**: Python, Kotlin, Java, C/C++, Go, Rust, Zig, .NET, Bun, Deno, PHP, Ruby and Lua, all newest versions.
- **Dashboard tab.** Today's answers by the hour and your AIs in merge order. Details show today's requests, success %, tokens and cost, every account's live quota (5-hour and weekly, % left, reset time) and the latest requests. The full dashboard for providers, keys, usage and combos is one tap away.

See every feature in [FEATURES.md](FEATURES.md).

## OmniTor AI on the phone: withdrawn for now

> **Withdrawn for now, coming back.**
> - **What:** OmniTor AI on the phone (offline chat with Mini, Max, Pro, Ultra and the other uncensored models), offline video generation, uncensored offline photo generation, offline AI photo to video, and offline support for the build tools. The quick photo → video made on the phone (no AI) works now.
> - **When:** withdrawn on 5 December 2026, in version 1.16.0.
> - **Why:** it ran on the phone's processor only (there is no graphics-chip engine for it yet), so answers were slow; it was not yet as smart as the online AIs; and offline video took hours per clip. Rather than ship it half-done, the developer pulled it to fix it properly.
> - **When it comes back:** in a later update, once it is fast and reliable. There is no date yet; What's new in the app will say when it is back.
> - **Until then:** the Assistant and Builder use the online AIs you connect. In the app these features are greyed out as Coming soon, and models you downloaded can be deleted in Settings → OmniTor AI to free space.

**What OmniTor AI did before it was withdrawn (versions 1.14.0 to 1.15.1):**
- Offline, uncensored chat with no internet, account, quota or monthly bill: OmniTor AI Mini (4B, 2.5 GB), Max (8B, 5 GB), Pro (14B, 9 GB) and Ultra (35B).
- More uncensored models: Gemma 3 12B and Gemma 3n (Google), Mistral Nemo 12B, DeepSeek R1 14B, Dolphin 3 8B and Llama 3.1 8B (Meta).
- Sat last in Merge all and answered when every online AI was out of quota. The Assistant worked offline out of the box.
- Picked the right model for the phone's RAM, marked bigger ones Experimental and went back to the recommended one by itself if one crashed.
- The engine shipped inside the app, tuned for the phone's AI instructions (about 5x faster in 1.15.1): Max loaded in about 2 seconds and answered at about 10 words a second.
- Every app on the phone could use it at `http://127.0.0.1:20128/v1`; model downloads had Pause, Resume and Cancel.
- Uncensored offline photo generation and offline video were being built when it was withdrawn.

Built on Qwen3 (Alibaba, Apache-2.0), uncensored by huihui-ai, GGUF by mradermacher, engine llama.cpp (MIT).

## How OmniTor compares

OmniTor is the first all-in-one AI app of its kind: a full AI gateway, your own AI accounts and an Assistant that does the work, together on one Android phone. As far as we know, no other app puts all of this in one place.

| | **OmniTor** | On-device chat apps<br><sub>e.g. PocketPal, AI Edge Gallery</sub> | AI company apps<br><sub>e.g. ChatGPT, Gemini</sub> | Gateways on a PC/server<br><sub>e.g. OmniRoute, LiteLLM</sub> |
|---|:-:|:-:|:-:|:-:|
| Runs on the phone, no PC | Yes | Yes | Yes (cloud) | No |
| Uses the AI accounts you already have | Yes | No | one company | Yes |
| Sign in with your website account, no API key (free plans work) | Yes | No | one company | partly |
| 390+ AI providers in one place | Yes | No | No | Yes |
| Merge all AIs, next one at 99% quota | Yes | No | No | Yes |
| Several accounts of the same AI, each in your order | Yes | No | No | Yes |
| Switch AI mid-task with a chat handoff | Yes | No | No | Yes |
| One OpenAI-compatible address for every app | Yes | No | No | Yes |
| Usage dashboard with each account's live quota | Yes | No | partly | Yes |
| Voice call: talk and hear the answer | Yes | No | Yes | No |
| Deep research with sources | Yes | No | Yes | No |
| Compare your AIs side by side | Yes | No | No | partly |
| Two of your AIs talk to each other (debate, review) | Yes | No | No | No |
| Scheduled tasks | Yes | No | Yes | No |
| Home-screen widget | Yes | No | Yes | No |
| Be the phone's assistant (long-press power) | Yes | No | Yes | No |
| Uncensored model on the phone, works offline | coming soon | Yes | No | No |
| Phone model as the last fallback in the merge | coming soon | No | No | No |
| Assistant that acts: logins, downloads, repos, MCP | Yes | No | partly | No |
| Photo and video editing on the phone | Yes | No | No | No |
| Photo → video on the phone, no AI quota | Yes | No | No | No |
| AI photo → video with your own accounts | Yes | No | own models only | API only |
| Gateway engine updates itself, goes back if a new one fails | Yes | No | No | you update it |
| Builds apps on the phone (Android, Python, Go, Rust and more) | Yes | No | No | No |
| Account safety (paced requests, ban-sign pause) | Yes | No | No | Yes |
| Free | Yes | Yes | free tier / paid | Yes (self-hosted) |

<sub>Based on what these apps publicly offer as of December 2026. Names are examples of each kind of app.</sub>



## Install

1. Download `OmniTor-<version>.apk` from the [latest release](https://github.com/1tordroid/OmniTor-Releases/releases/latest) or from [omnitor.tordroid.com](https://omnitor.tordroid.com/).
2. Open it and allow installs from your browser or file manager if Android asks.
3. Open OmniTor. The first start unpacks the server (about a minute), then it runs by itself.
4. Tap **Connect**, pick an AI and sign in or paste a key.

Works on phones and tablets, in portrait and landscape.

Coming from v1.12.7 or v1.12.8? Uninstall the old app once first. Every newer version updates over the top.

**Needs:** Android 15 or newer, 64-bit (ARM64) only; there is no 32-bit version. Any such phone works; the build tools need a few GB free. (12 GB RAM, a Snapdragon 8 Gen 3 or newer and 512 GB storage were recommended for the offline OmniTor AI, which is withdrawn for now; that advice applies again when it comes back.) Tested on: 2.0.9 on OP12; earlier versions also on OP15.

New to it? Read the [Guide](GUIDE.md).

## Updates

OmniTor checks for new versions by itself and installs them in one tap. **Settings → Check for updates** also updates the engine when the new release needs no new parts, and goes back by itself if the new one does not start. If the phone stays offline for a long time, the app asks you to connect once to keep going.

## Support

Open an [issue](https://github.com/1tordroid/OmniTor-Releases/issues) with what happened. From the app, use **Settings → Help → Server log → Share** and attach the log.

Read the [privacy page](https://omnitor.tordroid.com/privacy/) and the [terms](https://omnitor.tordroid.com/terms/).

## Credits

Made by [Tordroid](https://github.com/1tordroid) · Website: [omnitor.tordroid.com](https://omnitor.tordroid.com/)
Gateway engine: [OmniRoute](https://github.com/cheaper-inference/omniroute) (MIT).

© 1tordroid (Tordroid Universal Labs). Free to use.

## License

OmniTor by Tordroid. Copyright (c) 2025-2026 Tordroid. All rights reserved. See [LICENSE](LICENSE). Credit is required; modified or re-signed copies do not start.
