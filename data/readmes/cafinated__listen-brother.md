<div align="center">

<img src="logos/listen-brother.svg" width="112" alt="A monkey wearing headphones">

# Listen Brother

**Stop reading. Start listening.**<br>
A free, open source Mac app that reads anything to you, or teaches it to you.<br>
Custom. Transparent. Your own.

[![Download](https://img.shields.io/badge/Download-for_Mac-0b63e5?style=for-the-badge&logo=apple)](https://github.com/cafinated/listen-brother/releases/latest/download/Listen-Brother.zip)
[![Contribute](https://img.shields.io/badge/Contribute-come_build_it-1b7f45?style=for-the-badge&logo=github)](CONTRIBUTING.md)

[![Latest version](https://img.shields.io/github/v/release/cafinated/listen-brother?label=version&color=0b63e5)](https://github.com/cafinated/listen-brother/releases)
[![Tests](https://github.com/cafinated/listen-brother/actions/workflows/test.yml/badge.svg)](https://github.com/cafinated/listen-brother/actions/workflows/test.yml)
[![MIT licence](https://img.shields.io/github/license/cafinated/listen-brother?color=0b63e5)](LICENSE)
[![Help welcome](https://img.shields.io/badge/help-welcome-1b7f45)](CONTRIBUTING.md)

<a href="https://cafinated.github.io/listen-brother/#film"><img src="docs/preview.gif" width="820" alt="Parts of the film: Read aloud, Summarize and Teach me in the app"></a>

**[Watch the film with sound](https://cafinated.github.io/listen-brother/#film)** (65 seconds, spoken by the app's own voices)

</div>

## Why it's different

| Custom | Transparent | Your own |
|---|---|---|
| Pick the AI, the voice, and what reads your pictures and pages. Add models we never heard of. | Every line of code is open, and so is every [prompt](prompts) the AI gets. | Your plan or your own local model. Your lessons are saved on your Mac. MIT licence: change it, share it. |

## Pick your own models

Save your AI credits. The AI only does the thinking. Finding the text and speaking it happen on your Mac.

| Job | What you can use | AI credits |
|---|---|---|
| **Speak** | Kokoro, Pocket, Paradee (with Hindi), Apple's voices, or a voice app of your own | None |
| **Read photos, scans and your screen** | Apple's text recognition, which works best without a download, or a model you choose, like GLM-OCR | None |
| **Clean up web pages** | Defuddle, Readability, the whole page, or a local model | None |
| **Teach, summarize and answer** with your plan | Claude or ChatGPT | Your plan |
| **Teach, summarize and answer** on your Mac | A model on your Mac through Ollama, LM Studio or anything that speaks the OpenAI format | None |

**Read aloud** never uses an AI. With a local model, **Teach me** and **Summarize** are free too. Small local models make simpler lessons.

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/models-dark.jpg"><img src="docs/models-light.jpg" alt="Settings: Claude, ChatGPT and models that run on this Mac"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/voices-dark.jpg"><img src="docs/voices-light.jpg" alt="Settings: the voices, each with its size and a Hear it button"></picture>

## What it does

Give it a link, YouTube video, PDF, photo, Word file, PowerPoint, EPUB book or any text.

- **Teach me** explains it step by step with pictures, then a quiz and one page of notes.
- **Summarize** speaks only the important points.
- **Read aloud** reads every word.

Say how much time you have, from 3 minutes to "Take your time". Didn't get something? Ask, and it explains it another way.

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/lesson-dark.jpg"><img src="docs/lesson-light.jpg" alt="A lesson: three picture cards that light up as the voice speaks about them"></picture>

<details><summary><b>Everything else it can do</b></summary>

- Start playing while the rest of a lesson is still being made, and carry on after a lost connection
- Teach in English, Hinglish or Hindi, for beginners or for an exam, as one teacher or two people talking
- Show the original beside the lesson
- Keep files for one subject together in a project, and line things up in a playlist
- Light up each sentence as it is spoken, and shrink to a small window on top of other apps
- Save a lesson as an audio file
- Take a spoken question, and bring back quiz questions you got wrong some days later
- Read part of your screen (Control Command L), text you select in other apps, or the page open in your browser

</details>

## How it's built

What happens when you press Start:

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/how-it-works-dark.svg"><img src="docs/how-it-works-light.svg" alt="You give it something. Your Mac finds the text. Your AI turns it into a lesson, or Read aloud skips the AI. A voice on your Mac speaks it."></picture>

The parts, and where to find them:

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/parts-dark.svg"><img src="docs/parts-light.svg" alt="The screens in app/web talk to the Mac side in app/Sources/TeachMe, which uses the prompts, page readers, AI and voices."></picture>

It is about 2,000 lines of our own code: Swift, and plain HTML and JavaScript.

## What leaves your Mac

| When | What is sent |
|---|---|
| Read aloud, any built-in voice, text in photos or on screen | Nothing, unless you add a model that runs on another computer |
| Teach me, Summarize and questions | Your material, to the AI you chose. With a local model it stays on your Mac |
| A link | The app opens the page, as a browser would |
| A spoken question | Apple turns it into text, on your Mac when it can and otherwise on Apple's servers |
| Once a day | A question to GitHub: is there a newer version? |
| Installing a voice or model | A download from Hugging Face or Ollama |

The app never sees your password. You sign in on the AI's own page.

## Download

1. [Download Listen Brother](https://github.com/cafinated/listen-brother/releases/latest/download/Listen-Brother.zip), unzip it and move it to Applications.
2. Open it once. Your Mac blocks it, because Apple hasn't checked this app.
3. Go to System Settings > Privacy & Security and press **Open Anyway**.

You need an Apple silicon Mac with macOS 26 or later. A welcome screen helps you pick a voice and connect an AI. Kokoro, the best voice, is a 1.3 GB download. To use Claude or ChatGPT you need [Claude Code](https://claude.com/claude-code) or the [ChatGPT app](https://chatgpt.com/download), signed in.

<details><summary><b>Build it yourself</b></summary>

You also need Xcode. This makes `Listen Brother.app` in this folder:

```bash
app/build.sh
```

</details>

## Come build it with us

Listen Brother is young, and small enough to understand in an evening. You don't have to write code to help.

- **Add a language or a voice.** Yours is probably missing.
- **Try other models that read text** in photos and on the screen, and tell us which work well.
- **Make the teacher better.** The prompts are plain text, so good teachers can help too.
- **Try it and tell us** what broke or confused you. [Open an issue](https://github.com/cafinated/listen-brother/issues/new/choose).

[CONTRIBUTING.md](CONTRIBUTING.md) shows which file to open for each. If you like the idea, a star helps other people find it.

## Licence

[MIT](LICENSE). Code by others is listed in [THIRD-PARTY-LICENSES.md](THIRD-PARTY-LICENSES.md). What changed in each version is in the [changelog](CHANGELOG.md).
