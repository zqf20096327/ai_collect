# SayPill

**You talk, it types. You point, it reads. And if you want, it translates.** SayPill is a free dictation app for your Mac. Hold **Fn**, say it, let go, and your words appear in any app. It also reads your screen to you. Everything runs on your Mac: no cloud, no account.

**[Download for Mac](https://github.com/universal-everything/saypill-mac/releases/latest/download/SayPill.dmg)** or see [saypill.com](https://saypill.com).

![Someone says an email with “um” and “uh”, and SayPill writes it tidily. Below it are the pill and its emojis.](pictures/dictation.jpg)

- **Private:** your voice is gone as soon as it’s text, and pictures of your screen are gone as soon as they’re read. No server, no tracking.
- **Offline:** SayPill only goes online for its models and voices, and once a day to look for a new version, which you can turn off. Your Mac may also get languages for the translation and German word types from Apple. What you say or see is never sent.
- **Free:** no trial and no subscription, also at work.
- **Public code:** everything is here, so anyone can check it.

## You talk, it types
Hold **Fn** while you talk, or tap it twice to talk with your hands free. **Esc** throws a recording away. No Fn key on your keyboard? Choose the right Command, Option or Control key instead, for dictating and for reading.

- **Tidy text:** no “um” and “uh”, short paragraphs, and email greetings and sign-offs on their own lines (in English and German).
- **Fits into your sentence:** select a word and say a new one, or add something in the middle. Capital letters, spaces and full stops come out right.
- **Numbers, dates and addresses:** 200K, the 3rd of January, anna@example.com.
- **Emojis:** click one below the pill while you talk, or say “heart emoji”. Just an emoji? Hold **Fn**, tap **Tab** until you have the right one, and let go.
- **Your words:** a dictionary for names and special words, and shortcuts such as “my email”.
- **Nothing gets lost:** without a text field, your words wait on the clipboard. You can search your last 200 dictations in the history and translate them later, only on your Mac. You can turn it off.
- **37 languages:** tell SayPill which ones you speak, and it gets the right speech models: Cohere Transcribe 2.0 Nano (454 MB, 14 languages), Parakeet Ultra (632 MB, 25 languages), or both. For Bulgarian, Estonian, Hindi, Indonesian, Latvian, Lithuanian, Norwegian, Persian, Serbian, Slovenian, Thai and Turkish, there are small TinyASR models of about 40 MB each. If you speak several languages, SayPill hears which one it is. The models leave memory when they aren’t used.

## You point, it reads
Point at a text and press **Control + Fn**. SayPill reads from that sentence on.

![SayPill reads a Spanish page in English, with a line under the words it is at](pictures/reading.jpg)

- **In every app:** it reads the text in the window under your mouse, also in PDFs and pictures.
- **Easy to follow:** a line shows where it is. The **space bar** pauses and goes on, and the arrow keys **←** and **→** jump back or ahead 10 seconds.
- **Long texts:** you scroll and it keeps reading, or it scrolls by itself if you allow that.
- **Ten voices for 31 languages** (219 MB). For English, Spanish, French, Japanese and Chinese, there are voices that sound more natural.

## And if you want, it translates
Translation is optional. Without it, SayPill types in the language you speak and reads in the language of the page.

![Someone answers a Spanish chat in English, and SayPill writes it in Spanish](pictures/translation.jpg)

- **When you talk:** SayPill can recognize the language of a chat and write in it. Or begin with “In Spanish, …”. One click brings your own words back.
- **When it reads:** hear a page in your language. Texts that are already in your language stay as they are.
- **Your choice, any time:** **Shift** turns the translation off and on, **Tab** picks another language.
- **On your Mac:** Apple’s translation does the work, between 25 languages on the newest macOS. On Macs with Apple silicon, a second translation model (2.1 GB) adds 11 more, such as Hungarian, Czech and Greek. It only comes if you choose one of them, or if you want translations that sound more natural.

## The pill
A small pill at the bottom of the screen shows what SayPill is doing. Move the mouse over it to dictate, to open the emojis, or to write one of the three you used last. You can hide it when it isn’t in use.

![The pill while waiting, recording, writing, translating, reading and showing a note](pictures/pill.jpg)

## The settings
The app comes in 39 languages. It follows the language of your Mac, or you choose one.

| Dictation | Languages |
|---|---|
| ![How to dictate, with a film and a box to try it](pictures/settings-dictation.jpg) | ![The languages you speak and translate into](pictures/settings-languages.jpg) |
| **Translation** | **Read Screen** |
| ![Two ways to translate](pictures/settings-translation.jpg) | ![Read Screen settings](pictures/settings-reading.jpg) |

## Requirements
- **macOS 14 or later.** The translation needs macOS 26, and the more natural voices need macOS 15.
- **Made for Macs with Apple silicon.** The download also has an Intel version, but it’s slower and hasn’t been tested on a real Intel Mac. The more natural voices and the second translation model don’t run on it.

## Permissions
- **Microphone:** to hear you.
- **Input Monitoring:** to notice the dictation key. SayPill looks at other keys only while you dictate or while it reads to you.
- **SayPill Input:** to type for you. It’s a small input source of the same kind as Apple’s dictation. It can put text at the cursor, but can’t control other apps. SayPill copies it to `~/Library/Input Methods`, and you can remove it in the settings under Permissions. The two check each other’s signature, so no other program can type through it.
- **Screen Recording, optional:** for Read Screen, and to recognize the language of a chat. The pictures are never saved or sent.
- **Accessibility, optional:** to scroll by itself while it reads, and to paste into the few apps that don’t accept SayPill Input. This permission lets an app control your Mac, so SayPill also works without it.

## Build it yourself
You need Xcode with Swift 6.2 or later and the macOS 27.3 SDK or later.

```bash
./build.sh              # builds SayPill.app in this folder
./build.sh universal    # also includes Intel Macs
swift test              # runs the tests
NETWORK_TESTS=1 swift test   # also tests the model download
```

`./.build/release/saypill-dev screenshots <folder>` draws the pictures above again as PNG files (after `swift build -c release`).

Without an Apple Development certificate, SayPill can’t prove who it is to SayPill Input. It then needs access to all apps instead, and macOS asks for the permissions again after every rebuild.

On first start, SayPill downloads the speech model for your languages from Hugging Face, or from the copy in this repository’s [models release](https://github.com/universal-everything/saypill-mac/releases/tag/models-1) if that doesn’t work. The voices come with Read Screen, which the setup turns on and where you can turn it off. The second translation model only comes if you choose it, or a language that needs it. SayPill checks every file against a fingerprint in the code.

## Add a speech model
Add an entry to `SpeechModel.all` in [Models.swift](Sources/SayPillKit/Models.swift): a name, the Hugging Face repository with its exact version, its files with their fingerprints ([ModelFiles.swift](Sources/SayPillKit/ModelFiles.swift)), and how to load it. The files also go into a new models release. A model needs one function: audio samples in, text out. The app takes care of the download, checks, switching and memory. Add its credit to [AboutView.swift](Sources/SayPillKit/AboutView.swift) and [NOTICE.md](NOTICE.md); a test checks this.

## Publisher
SayPill is made and published by [Universal Everything GmbH](https://universaleverything.io).

## Licence
© 2026 Universal Everything GmbH. The source is available under the [PolyForm Shield License 1.0.0](LICENSE.md): you may read, use, change and share it, also at work, but not to provide a product that competes with SayPill.

SayPill uses [FluidAudio](https://github.com/FluidInference/FluidAudio), speech models by Cohere and Moondream, voices by Supertone and hexgrad, and a translation model by Bilibili’s Index team. They all keep their own licences. See [NOTICE.md](NOTICE.md).
