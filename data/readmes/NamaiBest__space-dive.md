<p align="center">
  <img src="../assets/banner.png" alt="Space Dive: your AI agent for tasks on your phone. A phone with a glowing edge sets a 7:00 alarm inside the Orbit logo." width="100%">
</p>

# Space Dive

*Your AI agent for tasks on your phone.*

[![CI](https://github.com/NamaiBest/space-dive/actions/workflows/ci.yml/badge.svg)](https://github.com/NamaiBest/space-dive/actions/workflows/ci.yml)
[![Licence: GPL-3.0](https://img.shields.io/badge/licence-GPL--3.0-A3AAFF)](../LICENSE)
[![Android 12+](https://img.shields.io/badge/Android-12%2B-78F3F7)](COMPATIBILITY.md)
[![Download APK](https://img.shields.io/badge/download-APK-F0A8FF)](https://github.com/NamaiBest/space-dive/raw/main/download/SpaceDive.apk)

Tap the start button, the home screen widget or the power button, and say what you need. Space Dive opens your apps, taps, holds, swipes, scrolls, types and fills in forms until it is done. Light goes slowly around the edge of the screen, soft while it listens, full while it works and amber when it needs you. A pill around the camera shows each step. It plans with **your own ChatGPT plan or Claude API key**, and it has no server in between.

<p align="center">
  <img src="../assets/pill.webp" alt="The Space Dive pill during one task. It opens from the camera and listens, shows the words Open Messages and tell Sam I’m on my way, opens the app, taps and types while its logo changes shape, asks before it presses Send, reports that the message was sent, is muted and unmuted, and closes." width="860">
</p>

> Note: This is an independent open-source project. It is not affiliated with, endorsed by or sponsored by OpenAI, Anthropic, Google or Samsung. Their names are used only to describe what it works with.
>
> This project has **no cryptocurrency, token or paid sponsorship**. Anything claiming otherwise is a scam.

## What this is

Most assistants answer questions. Space Dive uses the apps you already have, the way you would: by looking at the screen and pressing things.

```
  You say it            Space Dive works            You decide
      |                        |                        |
      v                        v                        v
 "Open LinkedIn        Look at the screen        Anything that sends,
  and look for   --->  Plan the next step  --->  pays, posts, books or
  design jobs"         Check it is allowed       deletes waits for
      ^                Press, swipe, type        your tap
      |                        |
      |                        v
 Say more while        Look again, until
 it is working         it is done
```

It reads the labels Android gives to accessibility services, so it works with ordinary apps without special support from them.

<p align="center">
  <img src="../assets/home.png" alt="The home page of Space Dive: Your phone, by voice. A round start button in front of streaming stars, then the permission mode and the ways to start." width="30%">
  &nbsp;
  <img src="../assets/hold.webp" alt="An example task, with asking before it sends turned off. A hand holds a phone. Space Dive hears Open WhatsApp and text Mom that I’ll be there in 5, opens WhatsApp, taps Mom, types the message and sends it, while light moves around the edge of the screen." width="63.4%">
</p>

## Prerequisites

- An Android phone with **Android 12 or later** and on-device speech recognition in English
- One of:
  - a **ChatGPT plan**. You sign in in the browser, with no API key
  - a **Claude API key** from the [Claude Console](https://platform.claude.com). Anthropic bills it for what you use
- Torch, volume, alarms and other simple commands need no account
- Optional: an **OpenAI API key**, only if you want OpenAI's voice model beside your ChatGPT plan

## Quick start

### 1. Install the app

On your phone, open **[Download SpaceDive.apk](https://github.com/NamaiBest/space-dive/raw/main/download/SpaceDive.apk)**, then open the downloaded file and tap **Install**. The first time, Android asks you to allow installs from your browser. [Step by step](../download/README.md).

You can also [build it yourself](#build-it-yourself).

> [!IMPORTANT]
> Space Dive uses **accessibility access**, which lets an app read the screen and press buttons. Give that only to apps you trust. Read [SECURITY.md](SECURITY.md) first, and install only from this repository or your own build.

### 2. Set it up

Open **Space Dive** and tap **Set up**. It asks for accessibility access, your account and the microphone, and shows only what is still missing. For accessibility access, a small guide floats over Android's settings and shows what to tap. If Android calls the setting restricted, see [docs/SETUP.md](SETUP.md#2-turn-on-accessibility-access).

### 3. Say something

Tap the start button:

```
"Turn on the torch"
"Set an alarm for 7 tomorrow morning"
"Open LinkedIn and look for design jobs"
```

To start from the home screen, open **Home screen widget** in Space Dive and add it. To start from any app, open **Power button** in Space Dive and choose it as your digital assistant in place of Gemini. Then hold the power button. [More about this](SETUP.md#5-start-with-the-power-button).

### 4. Stop it

Tap the red button in the pill, say "stop", or lock the phone. It also stops listening by itself after 30 minutes without a request.

## Things to say

| Kind | Examples |
|---|---|
| **Apps** | "Open YouTube and play lo-fi music". "Linked in", "insta" and "my email" are understood too |
| **Phone** | "Volume to 40 percent", "take a screenshot", "open Wi-Fi settings", "go back" |
| **Forms** | "Fill in this form with the name Alex and choose vegetarian" |
| **Two apps** | "Open Clock and Calculator side by side", "leave split screen", "previous app" |
| **Follow-ups** | "No, the other one", "that's wrong", "now do the same for Friday", "send it to her instead" |

- **It starts before you finish.** Say "open Uber" and Uber opens while you are still talking.
- **It queues.** New requests wait in line. "+2 next" in the pill means two are waiting.
- **It keeps listening** after each task, without a tap and without a beep.
- **It shows you where.** If it needs you, it outlines the field or button on the screen.
- **It remembers** your last 20 requests for up to a week. You can clear them or turn this off.
- **You can mute it.** Tap the voice button in the pill.

## File structure

```
space-dive/
├── app/src/main/
│   ├── AndroidManifest.xml            # Permissions and entry points
│   ├── java/in/namai/halolink/
│   │   ├── ChatLinkService.java       # The accessibility service
│   │   ├── Mic.java                   # One unbroken recording, kept in memory only
│   │   ├── Ear.java, Speech.java      # Listening, and acting before the sentence ends
│   │   ├── Voice.java, Clip.java      # OpenAI's voice model, only with your own API key
│   │   ├── Route.java, Control.java   # Simple commands, no account needed
│   │   ├── PhoneCatalog.java          # Finds apps by how people say their names
│   │   ├── ScreenEngine.java          # Look, plan, check, act, look again
│   │   ├── ScreenFrame.java           # Lists the controls on the screen
│   │   ├── Gesture.java, Touch.java   # Long press, double tap, swipe, drag and zoom
│   │   ├── Guard.java                 # What needs your tap, what is masked, what stays closed
│   │   ├── HaloPlanner.java           # Instructions for the planner
│   │   ├── Claude.java, PlanAuth.java # The two accounts
│   │   ├── Lessons.java               # Learns from mistakes, on the phone
│   │   ├── Form.java, Details.java    # Your details for forms, encrypted on the phone
│   │   ├── Recall.java, Memory.java   # Your recent requests, encrypted on the phone
│   │   ├── HaloOverlay.java           # The light, the pill and the outline
│   │   ├── Glass.java, Guide.java     # The look of the pages, and the floating setup guide
│   │   ├── Assist.java, SpaceWidget.java # Start from the power button or the home screen
│   │   └── ...
│   └── res/                           # Icon, texts, shipped lessons
├── tests/                             # Tests and a simulated phone. No device needed
├── tools/check_api_levels.py          # Finds calls that older Android versions lack
├── assets/                            # Banner, poster, logo and the script that draws them
├── download/SpaceDive.apk             # The app, ready to install
├── docs/
│   ├── README.md                      # This page
│   ├── SETUP.md                       # Step-by-step setup and fixes
│   ├── SECURITY.md                    # What it may do, and what can still go wrong
│   ├── PRIVACY.md                     # What leaves the phone, and when
│   ├── ARCHITECTURE.md                # How the parts fit together
│   ├── COMPATIBILITY.md               # Phones and Android versions
│   ├── CONTRIBUTING.md                # How to help
│   └── CODE_OF_CONDUCT.md
├── .github/                           # CI, issue forms, pull request template
├── build.sh                           # Builds the APK without Gradle
├── test.sh                            # Runs every test and release guard
├── CHANGELOG.md
└── LICENSE
```

## How a task works

1. **Hear.** Android turns your speech into text on the phone. If you add an OpenAI API key, OpenAI's voice model then corrects the words of each request.
2. **Try the short way.** Torch, volume and alarms are done at once, without the internet.
3. **Look.** The text and controls on the screen are listed. Codes and long numbers are masked.
4. **Plan.** ChatGPT or Claude proposes the next steps as text. It cannot touch the phone.
5. **Check.** Code on the phone decides whether each step is allowed, needs your tap, or is refused.
6. **Act.** The screen is checked again just before each press.
7. **Look again**, and repeat until the screen shows that it is done.

### What makes it different

- **Your account, no middleman.** There is no Space Dive server, account or tracking.
- **The safety rules are code.** The AI proposes. It cannot switch off the check that asks you before something is sent or paid.
- **You can see it working.** The glow and the pill show when it acts, and the red button stops it.
- **It learns on your phone.** When something fails and it finds what works, it keeps a one-line hint for next time. You can read, delete or share these.
- **Small enough to read.** Plain Java, no libraries, no Gradle, about 400 KB.

## What it will not do

- **Press a button it recognises as sending, paying, posting, booking, deleting, calling or sharing without your tap.** Saying "yes" is not enough. You can turn most of this off with **Permission mode**; spending money still needs your tap.
- **Type words you did not say into a web page without your tap**, because a page can read what is typed.
- **Read or type passwords, codes or card numbers.** You type them, and it continues.
- **Work inside banking, payment, password or identity apps it knows.** It can open them and stops there.
- **Answer Android's own permission questions.** It brings the question up, and you tap the answer.

These rules rest on lists of words and apps, so they can miss some. [SECURITY.md](SECURITY.md) says where the limits are.

## Customization

| To change | Edit |
|---|---|
| Which words need a tap | `Guard.java` |
| Which apps stay closed | `Guard.java` |
| How app names are heard | `PhoneCatalog.java` |
| Hints about where things are in an app | `app/src/main/res/raw/lessons.txt` |
| Curves and durations | `Motion.java` |
| The shapes of the mark | `MarkShape.java` |

Run `bash test.sh` after each change.

## Build it yourself

You need JDK 17, Bash, `zip`, and Android SDK platform 36 with build tools 35.0.0.

```sh
git clone https://github.com/NamaiBest/space-dive.git
cd space-dive
bash test.sh
```

```sh
export ANDROID_HOME=/path/to/android-sdk
export HALO_STORE_PASS='choose a signing password'
bash build.sh
```

This writes `SpaceDive.apk`. The first build makes a signing key at `~/.android/halo-local.p12`. Keep it, because Android only installs updates signed with the same key. For the same reason, your build cannot update the app from the download folder. Set `HALO_KEYSTORE` to use another PKCS12 file with the alias `halo`.

`test.sh` needs no phone or SDK. It checks the rules and parsers, then runs the real service and engine against a simulated phone. It cannot show how speech recognition or a particular app behaves.

## Tips for better results

- **Name the app.** "Search for headphones on Amazon" is quicker than "find me headphones".
- **Give the details up front**, such as the name, date and place, so that it does not have to ask.
- **Say what went wrong.** "That's wrong, I meant Friday" makes it try another way and helps it learn.
- **Mute it near other people.** It cannot tell voices apart.

## Known limits

- English speech only. On screens in another language it asks for your tap more often, and may miss an unusual button.
- It reads labels, not pictures. Games, maps and unlabelled drawings do not work.
- It works on the screen in front of you, not in a small window or in the background.
- A task ends after 10 minutes, 60 planning rounds, or five steps without effect.
- There is no wake word.
- Android's on-device speech recognition turns speech into text. It can mishear names, so ChatGPT or Claude also sees its other guesses. [ChatGPT plans do not include audio for other apps](https://developers.openai.com/siwc/token-sharing-open-source/preview-limitations), and Claude's API takes no audio. With ChatGPT you can add an OpenAI API key to use OpenAI's voice model instead. Android's recognition works best with the speech model for your own English, such as Indian English. If that model is missing, Space Dive asks Android to download it and uses US English until then.
- It is not on Google Play, whose rules do not allow accessibility access for this kind of app.

## Contributing

Reports from new phones, failed tasks and pull requests are welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md). Please report security problems [privately](SECURITY.md).

If Space Dive is useful to you, a star helps other people find it.

## Acknowledgements

The motion follows published guidance by [Emil Kowalski](https://emilkowal.ski) and [Jakub Krehel](https://jakub.kr).

## Licence

Copyright (C) 2026 Namai and the Space Dive contributors.

Free software under the [GNU General Public License v3.0](../LICENSE). You may use, study, share and change it. If you distribute a changed version, you must share its source under the same licence. There is no warranty. The licence does not cover the Space Dive name and logo.
