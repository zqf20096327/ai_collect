<div align="center">
  <img src="docs/images/icon.png" width="128" alt="">
  <h1>Spaceleap</h1>
  <p><strong>Say what you need, and Spaceleap does it in your Mac's apps while you watch.</strong></p>
  <p>Free and open source. Works with your ChatGPT plan, with Claude Code, or with the AI model you choose.</p>

  [![Download](https://img.shields.io/github/v/release/darshan260802/spaceleap?label=download&color=f2551f)](https://github.com/darshan260802/spaceleap/releases/latest)
  [![Total downloads](https://img.shields.io/github/downloads/darshan260802/spaceleap/total?label=downloads&color=black)](https://github.com/darshan260802/spaceleap/releases)
  ![macOS 26 or later](https://img.shields.io/badge/macOS-26%2B-black)
  ![Apple silicon](https://img.shields.io/badge/Apple%20silicon-required-black)
  [![MIT licence](https://img.shields.io/github/license/darshan260802/spaceleap?color=black)](LICENSE)

  [Website](https://spaceleap.darshanpatel.app/) · [Install](#install) · [What you can say](#what-you-can-say) · [Models](#choose-a-model) · [Talking to it](#ways-to-talk) · [Speech](#choose-how-it-hears-you) · [Privacy](#privacy) · [FAQ](#faq)
</div>

<p align="center">
  <a href="https://spaceleap.darshanpatel.app/#film"><img src="docs/images/film.jpg" width="812" alt="Watch the launch film: 1 minute 40 seconds, with sound"></a>
</p>

Press **Control-Space** and talk, hold **right ⌘**, or say **"Hey buddy"**. Spaceleap reads your screen, moves the pointer, clicks and types. Speak while it works to
change course, or say "Stop". It asks before it sends, buys or deletes anything.

> [!NOTE]
> Spaceleap controls your real apps and can make mistakes. Watch it while it works, and press Esc twice to stop it at once.

## Features

- **Does things for you** in ordinary Mac apps and on websites, one visible step at a time.
- **Shows you instead**, when you'd rather do it yourself. It points at the right button and waits for you to press it.
- **Draws on your screen**: pictures, diagrams, charts, and notes on what is there.
- **Paints in your drawing app.** With one open, on the Mac or in the browser, it uses that app's own brush on your canvas, stroke by stroke.
- **Listens as you speak**, with speech turned into text on your Mac. It leaves out the "umms", and can learn your voice and ignore other people.
- **Answers out loud**, if you like. Choose from 27 natural English voices, or talk in Hindi, Gujarati and 38 other languages and get the answer in the same one. All made on your Mac.
- **Opens hands-free.** Choose a phrase such as "Hey buddy", or hold right ⌘ to talk from any app.
- **Gives you time to think.** It hears from your words and your tone whether you have finished a sentence.
- **Knows when it isn't being spoken to**, so people talking nearby don't disturb a task.
- **Asks first, unless you'd rather it didn't.** Hold the shield on the bar and it stops asking until the bar closes.
- **Is good company.** The little planet follows your pointer, nods when you pause, dozes off when nothing happens, and giggles when you click it.
- **Has a pointer of its own**, and borrows yours only to drag, draw or hover.
- **Knows its own settings.** Say "Switch to push to talk" or "Open your settings".
- **Speaks your language.** English, Chinese, Hindi, Spanish, French, Japanese and every other language Apple's recogniser on your Mac knows. You can mix a second
  one into English, as in "Play Arz Kiya Hai on YouTube".
- **Lets you choose the speech model.** Use a compatible one that is already on your Mac, or download one that fits its memory.
- **Answers simple requests at once.** Opening apps and sites, searching, scrolling and finding a button need no AI model.
- **Gets to know you.** It remembers what you like, and when you show it how something is done, it does it that way the next time.
- **Keeps itself up to date**, and asks before it installs anything unless you tell it not to.
- **Uses the model you want**, from OpenAI, Anthropic or any compatible service, including one on your own Mac.

## Install

Needs a Mac with Apple silicon and macOS 26 or later.

1. Download the `.dmg` from the [latest release](https://github.com/darshan260802/spaceleap/releases/latest) and open it.
2. Drag Spaceleap into Applications, then open it from there. macOS says it can't check the app and doesn't open it.
3. Go to **System Settings > Privacy & Security**, scroll down to Security and click **Open Anyway**. Confirm with your password.
4. Open Spaceleap again if it doesn't start by itself. The setup then goes through the model, voice, memory, permissions and the rest,
   one step at a time. You can skip it, and start it again under **Settings > General**.

[Why does macOS warn me?](#why-does-macos-warn-me-about-the-app)

<p align="center">
  <img src="docs/images/setup.png" width="480" alt="A step of the setup, which explains talking to Spaceleap and has its settings below">
</p>

## What you can say

| To | Say |
|---|---|
| Open something | "Open Notes" · "Go to GitHub" |
| Search and pick | "Search YouTube for lofi songs", then "Play the third one" |
| Mix languages | "Play Arz Kiya Hai on YouTube" · "Meri saari notification dikhao" |
| Get a task done | "Make a new note called Groceries and add milk and eggs" |
| Find something | "Where is the export button?" · "Where's my battery?" |
| Learn how | "Show me how to add a signature" |
| Draw | "Draw a house with a garden", then "Make the roof blue" |
| Mark up the screen | "Divide the screen into three columns" · "Number these buttons" |
| Play | "Draw a tic tac toe board", then "X in the center" |
| Teach it | "Remember that I prefer window seats" · after showing it the steps, "This is how we do it" · "What do you know about me?" |
| Change Spaceleap itself | "Switch to push to talk" · "Open your voice settings" · "Turn on spoken replies" |

You can also click the bar and type.

**While it works:** say "Stop" or press Esc twice to stop. You can choose another key, and two or three presses, under **Settings > Control**. Click or type in another app to take over; Spaceleap carries
on when you pause. Say "Clear" to remove drawings.

**If the bar is in the way:** point at it, hold the small handle at its top for three seconds, and drag it anywhere. Double-click the handle
to put it back.

### It draws

The model describes a drawing as a small program, and Spaceleap works out the exact positions on your screen. These were drawn
from one sentence each by Claude Haiku, a small and quick model:

<p align="center">
  <img src="docs/images/drawings.png" width="812" alt="A bicycle, a house with a garden, a weekly calendar, a clock, a cat and a snowflake, all drawn by Spaceleap">
</p>

**In a drawing app** or on a drawing site, it paints on the open canvas with that app's brush instead of drawing over the screen. You see each stroke
as it is made. How good the picture is depends on your model: stronger ones draw much better.

### Its face tells you what it's doing

<p align="center">
  <img src="docs/images/moods.png" width="812" alt="The orange planet character while idle, listening, thinking, working, asking and done">
</p>

It also looks away when somebody else is talking, sticks its tongue out while it paints, and moves its mouth when it speaks. Click it to tickle it; four quick
clicks make it dizzy. A gold moon means it does everything without asking. With macOS's Reduce Motion on, only its expression changes.

## Ways to talk

Choose these under **Settings > Voice**:

| Way | How |
|---|---|
| **Live** | Press Control-Space and talk. The microphone turns off after 45 seconds of quiet. |
| **Hold to talk** | Hold **right ⌘** in any app, speak, and let go. It works whatever else you choose. |
| **Push to talk only** | Keeps the microphone off until you hold the key. |
| **Hands-free** | Type or record a phrase, such as "Hey buddy". Say it all in one go: "Hey buddy, open my calendar." There is no need to wait for the bar. |

- **Time to think** sets how long Spaceleap waits when you pause: Quick, Natural or Patient. It waits longest when a sentence is clearly unfinished.
- **Hands-free keeps the microphone on** while Spaceleap waits, so macOS shows its orange dot. Nothing heard is kept or leaves your Mac. It is off at first.
- **Holding the key leaves your music alone.** It uses the Mac's own microphone when your headphones are on Bluetooth.
- **Only listen to me** learns your voice from three sentences. Do this once for each microphone you use, such as your headphones and your Mac:
  the same voice sounds different on each. If it turns you away, or lets others in, change **Voice match**. It is a filter, not a
  lock: voices can be alike, and anyone may still say the opening phrase. "Stop" is obeyed unless the voice is clearly somebody else's.
  Then Spaceleap waits for a moment and asks, and a second "Stop" always counts.
- **Press the talk key twice** to switch between live and push to talk. A task under way carries on.
- **Meant for Spaceleap** decides how sure it must be that you are talking to it and not to a friend or on a call: Relaxed, Balanced or Strict.
  When your words don't make it clear, your AI model is asked. Saying "Spaceleap" or holding the talk key always counts.
- **Allow everything** for a short while: point at the bar and hold the shield for a second. Spaceleap then no longer asks before it sends, buys or
  deletes, until the bar closes or you press Esc twice. The moon is gold meanwhile. To always allow it, see **Settings > Control**.
- **Approve steps by voice** lets you answer in your own words when Spaceleap asks: "Yes", "go ahead", "that's good", "haan kar do" or "no, leave it". Your AI model is asked what
  you meant when it isn't a plain yes or no. A short "yes" can't be told apart by its voice, so somebody next to you could say it too.

## Choose a model

Spaceleap needs a model that can read images. Open **Settings > Model** and pick a connection:

| Connection | What you need |
|---|---|
| **ChatGPT plan** | Sign in with your Plus or Pro account. It uses your plan's allowance. |
| **Claude Code** | Claude Code installed on your Mac and signed in with your own Claude plan, such as Pro or Max. It uses your plan's limits. Spaceleap doesn't include it. |
| **OpenAI compatible** | An address, a model name and usually a key. Works with OpenAI, many cloud services and local servers. |
| **Anthropic compatible** | An address, a model name and a key. |

Then press **Test Connection**. It checks that the model reads images and which thinking levels it accepts.

- **For speed**, set Thinking to **Instant**, and use **Compare Speeds** to time your own setup.
- **Time limit** is off, so a model may think for as long as it needs, and the bar counts the seconds. Set a limit here if you prefer one.
- **For accuracy**, choose a stronger model. Small models make more mistakes in long tasks.
- Your provider may charge for what you use.

## Choose how it hears you

Speech is always turned into text on your Mac. Apple's recogniser works at once, with nothing to download. Under **Settings > Voice >
Recognition** you can pick another:

| Recogniser | Download | Good to know |
|---|---|---|
| **Apple** | None | The default. Works in every language macOS can recognise. |
| **Cohere Transcribe 2** | 2.35 GB, or 1.4 GB on Macs with less than 16 GB of memory | Better with names and accents. Spaceleap picks the size for you. |
| **Cohere 2 Nano** | 528 MB | Smaller and quicker, a little less accurate. |
| **Found on this Mac** | None | Compatible models that another app already downloaded. |

**Models you already have.** Spaceleap looks in the shared Hugging Face folder (`~/.cache/huggingface/hub`), where many apps keep their
downloads. If Cohere Transcribe 2 or Nano is there, it is used where it is instead of being downloaded again. Other models are listed if they:

- are speech recognition models in **GGUF** format that [transcribe.cpp](https://github.com/handy-computer/transcribe.cpp) can run, such as Parakeet, and
- understand English.

Models in other formats, such as MLX or Core ML, can't be used, and neither can files kept in other folders. Spaceleap never changes or removes
another app's files.

**Good to know**
- These models are used for **English** only. While one is loading, or if it stops working, Apple's recogniser takes over.
- **Also understand** adds a second language to English, such as Spanish or Hindi, using Apple's recogniser. It is on by default if your Mac's
  region is India, or if Hindi or Gujarati is one of its languages.
- The model for speech is separate from the [AI model](#choose-a-model) that carries out your requests.

## Choose how it sounds

Turn on **Speak replies** under **Settings > Voice**. Replies and short updates are spoken in live voice and with push to talk. Switch the microphone off with its button and they stay silent
too, unless you turn on **Speak when the mic is off**.

Talk over a reply to end it. With **Only listen to me** on, only your voice does that, and only when you are talking to Spaceleap. What you say becomes your next request.

- **Natural** voices need one free download of 153 MB. After that they work offline, and your replies are never uploaded. Until then, Apple's voice speaks.
- Pick female or male, then young, adult or middle-aged, then a voice, and press **Play** to hear it. The age is how the voice's maker describes
  its sound. **Speed** goes from 0.8 to 1.3.
- The first time, the voice can take up to a minute to get ready.
- With replies spoken, your AI model is asked to write them the way people talk, with a little feeling. The voice follows the words; there is no switch for a mood.
- **Other languages** have natural voices too, under **Spoken replies in other languages**. Spaceleap answers in the language you use and picks the voice by itself, also
  when English words are mixed in. Each is a free download:
  - **Best voices for Hindi, Gujarati, Marathi, Bengali, Tamil, Telugu, Kannada, Malayalam, Punjabi and Odia**, 1.1 GB for all. They need about 1.3 GB of memory while they
    speak and give it back 90 seconds later.
  - Small voices for the same languages and Assamese, for Macs with 8 GB: 91 MB for Hindi, Gujarati or Odia (37 MB for each further one), 124 MB for the others together.
  - Spanish, French, German, Japanese and 25 more, 217 MB together.
- Without a download, Apple's voice speaks if macOS has one for the language. Chinese, Thai and Hebrew always use Apple's. Slovenian and Estonian are only recognised
  when your Mac is set to them.

## Privacy

There is no Spaceleap server, no account and no analytics.

**Stays on your Mac**
- Your speech. Only the text of your request goes further.
- Your voice, if you let it learn it. It keeps numbers that describe the voice, sealed by your Mac's security chip, and no recording.
- Your keys and sign-in, sealed the same way.
- What it has learned about you and your tasks. See, change or forget it under **Settings > Memory**. A small model inside the app finds what fits a request, so
  there is nothing to download and nothing to wait for.
- Your name, email address and the like, saved only after you say yes, and sealed like your keys.
- What it hears while it waits for your phrase. It is forgotten at once.

**Goes to the model you chose, while you use it**
- Your request, and recent ones for context.
- Words that may or may not have been meant for Spaceleap, to find out which, and the reply it is reading if you talk over it.
- What you say when it asks before a step, together with that step, unless it is a plain yes or no.
- What it remembers that fits the request. Saved personal details go along only when a task needs them.
- The text and buttons on your screen, the names of open windows and apps, and the date and battery level.
- A picture of your screen, when the task needs one. Spaceleap doesn't save these pictures. Your provider's own rules apply to what it receives.

**Goes to GitHub:** when Spaceleap opens and once a day, it asks for the newest version number. You can turn this off under **Settings > General**.

## Safety

- It asks before steps that look like sending, buying, deleting, installing or sharing, and before clicking in System Settings.
- You can switch these questions off, for a while or for good. Then it makes such steps at once, mistakes included. Only you can do that: a spoken request or text on a page can't.
- It doesn't type into password fields, and it doesn't control password managers. You can block more apps in Settings.
- Text on the screen is treated as information, not as instructions. No protection of this kind is perfect, so be careful with pages you don't trust.
- It recognises risky buttons by their **English** names only. In other languages, watch closely.

## FAQ

### Why does macOS warn me about the app?
Apple checks apps only from members of its paid developer programme, and Spaceleap isn't registered there. Only continue if you
downloaded it from this page. You can compare your download with the checksum in the release notes:

```sh
shasum -a 256 ~/Downloads/Spaceleap-*.dmg
```

Or [build it yourself](#build-from-source).

### Why does it need these permissions?
**Accessibility** lets it read buttons, click and type. **Screen Recording** lets it see what is on the screen. macOS asks for the
**Microphone** when you allow it in the setup or first speak to it.

### I allowed a permission, but Spaceleap says it's missing
Quit and reopen Spaceleap. If that doesn't help, remove it from the list in System Settings > Privacy & Security, then add it again.

### It mishears me
Under **Settings > Voice**, choose your own kind of English or another language, and [try another recogniser](#choose-how-it-hears-you).
Spaceleap also compares unusual words with the names of your apps and popular sites by their sound.

### It points at the wrong thing
That is usually the model. Press **Test Connection** to see whether yours points accurately, or try a stronger one.

### How do I update?
From version 1.2.0 on, Spaceleap looks for new versions and asks whether to install them. It can also do it by itself: see
**Settings > General > Updates**. Before installing, it checks that the download is complete and signed by the same maker. Your settings and
permissions stay.

Older versions can't do this yet. Download the new version once and replace the old one.

### How do I uninstall it?
Quit Spaceleap and move it to the Bin. To remove its data too:

```sh
rm -r ~/Library/Application\ Support/app.spaceleap.Spaceleap
defaults delete app.spaceleap.Spaceleap
```

## Build from source

Needs Apple's Command Line Tools (`xcode-select --install`). Xcode is not required. The first build downloads
the speech engine, [transcribe.cpp](https://github.com/handy-computer/transcribe.cpp), and [ONNX Runtime](https://github.com/microsoft/onnxruntime) and the engine of [ZONOS3-Mini](https://github.com/Zyphra/ZONOS3-Mini), and checks them.

```sh
git clone https://github.com/darshan260802/spaceleap.git
cd spaceleap
./scripts/build-app.sh     # creates dist/Spaceleap.app
./scripts/test.sh          # runs the tests
```

macOS ties permissions to an app's signature, so without a certificate it asks again after every build. Set `SIGN_ID` to the name
of a code signing certificate to avoid that. A free self-signed one works.

## Contributing

Bug reports and ideas are welcome in [Issues](https://github.com/darshan260802/spaceleap/issues). To change the code, start with
[CONTRIBUTING.md](CONTRIBUTING.md), which explains how the project is laid out.

## Licence

Spaceleap is available under the [MIT licence](LICENSE).

It includes the fonts Figtree and Geist Mono (SIL Open Font License, in `Resources/Fonts`), the CAM++ voice model from 3D-Speaker
(Apache License 2.0), Silero VAD and transcribe.cpp (MIT), Smart Turn (BSD 2-Clause, all in `Resources/Voice`), and potion-base-8M (MIT, in `Resources/Memory`). The optional speech model is Cohere Transcribe 2
(Apache License 2.0), downloaded from Hugging Face. The natural English voices are Phonon by Gradium, run with FluidAudio (both Apache License 2.0).
The best voices for Indian languages are [ZONOS3-Mini](https://huggingface.co/Zyphra/ZONOS3-Mini) by Zyphra (Apache License 2.0), run with Zyphra's own engine and ggml (both MIT).
The small voices for Hindi, Gujarati and Odia are [Indic Tiny TTS](https://huggingface.co/sulabhkatiyar) by Sulabh Katiyar, trained on Rasa by AI4Bharat, and those for the other Indian
languages are [VITS Rasa 13](https://huggingface.co/ai4bharat/vits_rasa_13) by AI4Bharat, [converted](https://huggingface.co/MatiasLin/sherpa-onnx-vits-rasa-13) by Matias Lin (all CC BY 4.0; Spaceleap
adjusts their loudness, pace and melody). They run with ONNX Runtime (MIT). The voices for the remaining languages are Supertonic 3 by Supertone, under the
[OpenRAIL-M licence](Resources/Speech/LICENSE-Supertonic.txt), whose use restrictions also apply to you. The licences are in `Resources/Speech`.
Spaceleap is not affiliated with Apple, OpenAI, Anthropic, Cohere, Gradium, Fluid Inference, AI4Bharat, Supertone, Zyphra or Microsoft.
