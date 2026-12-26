# Echo Direct: Claude, Gemini or ChatGPT on an Amazon Echo

[![Build](https://github.com/rafaeljabbour/echo-direct/actions/workflows/build.yml/badge.svg)](https://github.com/rafaeljabbour/echo-direct/actions/workflows/build.yml)
[![Release](https://img.shields.io/github/v/release/rafaeljabbour/echo-direct)](https://github.com/rafaeljabbour/echo-direct/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

**Turn an old Amazon Echo into a voice assistant that talks straight to the AI you choose: Claude, Gemini, OpenAI or
your own server (Ollama, LM Studio). No Alexa, no hub, and no PC once it is installed.**

[Supported Echos](#supported-echos) · [Install](#install) · [What you can say](#what-you-can-say) · [Going back](#going-back-to-amazons-software) · [Questions](https://github.com/rafaeljabbour/echo-direct/discussions)

- **A name picks the AI.** "Alexa, ..." asks your usual one, "Alexa, smart ..." a stronger one, "Alexa, local ..." the
  one on your own computer.
- **One key is enough.** The Echo serves its own settings page: paste a key, and it says whether it works.
- **Interrupt it.** Say its name while it speaks, and it listens at once.
- **It still hears you across the room**, and over its own music: Amazon's microphone processing and wake word engine stay.
- **Alarms, timers, reminders, routines, lists, the weather, internet radio, podcasts**: done on the Echo itself.
- **Hands for the house.** Connect Home Assistant, or any MCP server, for the lights, the TV or a PC. Your automations can
  [speak through the Echo](docs/direct.md#from-an-automation), too.
- **It remembers** what you ask it to, and names and tastes from what you say. That is kept on the Echo, and can be [switched off](docs/direct.md#memory).

![The AI page: who answers to which name, the services that listen and speak, your place, and the folded parts below](docs/img/ai-page.png)

## Supported Echos

**Turn your Echo over: the model number is on the bottom.**

| Model number | Echo | Way in | Has run Echo Direct |
|---|---|---|---|
| C7H6N3 | [Echo Show 8](devices/crown/README.md) (1st gen, 2019) | a cable | **yes** |
| RS03QR | [Echo Dot 2](devices/biscuit/README.md) (2016) | a cable | not reported yet |
| H23K37 | [Echo Show 5](devices/checkers/README.md) (1st gen, 2019) | a cable | not reported yet |
| C76N8S | [Echo Show 5](devices/cronos/README.md) (2nd gen, 2021) | a cable | not reported yet |
| A8H3N2 | [Echo Show 8](devices/athena/README.md) (2nd gen, 2021) | a cable | not reported yet |
| C1125P | [Echo Input](devices/cupcake/README.md) (2018), which needs a speaker | a cable | not reported yet |
| XC56PY | [Echo 2](devices/radar/README.md) (2017) | open it and solder | **yes** |
| D9N29T | [Echo Dot 3](devices/donut/README.md) (2018) | open it, wires on test pads | not reported yet |
| B7W64E | [Echo Dot 4](devices/brownie/README.md) (2020) | open it and solder, no guided setup | not reported yet |
| L4S3RE | [Echo 4](devices/laser/README.md) (2020) | open it and solder, no guided setup | not reported yet |
| C2N6L4 | [Echo Dot 5](devices/cannoli/README.md) (2022) | open it and solder, no guided setup | not reported yet |

**Not on the list? Then it does not work today.** Look-alikes such as the Echo Dot 3 with C78MP8, or with a clock (36EBT3), are not
supported: [every other Echo](devices/MODELS.md). Yours is on it? [Tell us how it went](https://github.com/rafaeljabbour/echo-direct/issues/new?template=it-works.yml).

## Before you start

> [!WARNING]
> - **Keep the Echo off Wi-Fi and out of the Alexa app from now on.** An update from Amazon can close the way in.
> - **It can break the Echo for good.** Use one you can do without. No warranty.
> - **You unlock it by hand**, as a forum thread says, on a PC running Linux. If you have never used a command line, have
>   somebody with you who has. Our estimate: an evening with a cable, a weekend with soldering.
> - **On a live USB stick, use a second drive too** ([how](docs/start.md#from-a-live-usb-stick)). The stick forgets everything when the PC restarts.
> - **It is early.** Direct mode gives up [some of what the original does](docs/direct.md#what-direct-mode-does-not-do) with Home Assistant.

## Install

**You need** a PC running Linux (a live USB stick will do, a virtual machine will not) and a key for one AI. Google has a free tier for
Gemini; the others bill you for what you use, so set a spending limit there.

1. On the PC, run:

   ```sh
   curl -fsSL https://raw.githubusercontent.com/rafaeljabbour/echo-direct/main/install.sh | bash
   ```

   It guides you step by step, and nothing touches the Echo until you type `yes`. Stop whenever you like and run it again to go
   on. Only looking? Put `-s -- --dry-run` after `bash`. To read it first: [install.sh](install.sh).
2. Open the address it shows, `http://<the Echo's address>:28931/`, and press the Echo's action button to log in (on an Echo Show both
   volume keys together, briefly).
3. Press **Set up…** and paste a key. At "Ready", say "Alexa".

**[The first day](docs/start.md)** has it all on one page: first questions, a second Echo, a new router. An Echo that is unlocked already can be
set up [from Windows](docs/WINDOWS.md) too, and one that runs the original `hassmic` needs [no cable](docs/start.md#from-echo-dot-assist).

## What you can say

| Say "Alexa, ..." | What happens |
|---|---|
| "why is the sky blue?" | your usual AI answers. Ask again within five minutes ("Alexa, and at sunset?"), and it knows what you mean. When it asks you something, just answer: no wake word |
| "smart, plan my weekend" | the AI you named "smart" answers |
| "talk to Gemini" | a live conversation, until you say "stop" |
| "set a timer for ten minutes", "remind me every weekday at eight to take out the bins" | on the Echo itself |
| "wake me at seven", "snooze" | an alarm that rings without the internet too |
| "put milk on the shopping list" | read it on your phone in the shop, on the Echo's page |
| "send me the shopping list", "where is my phone?" | it comes to your phone, or the phone rings, with the free app ntfy |
| "what was that restaurant you told me about yesterday?" | it looks that up in its past conversations |
| "what's on Monday?" | from your Google, Outlook or iCloud calendar, once you add its address |
| "play some jazz radio" | internet radio, no account |
| "play the latest Daily", "back thirty seconds", "go on where I was" | podcasts, no account. "Play the news" asks once which one you like |
| "turn off the kitchen lights", "open Netflix on the TV" | through Home Assistant or another MCP server, if you connect one |
| "drop in on the kitchen" | you talk to whoever is there |
| "tell everyone that dinner is ready" | your other Echos say it aloud |
| "is it dark in here?", "tell me if something moves" | the Echo's own sensors |

## Updating

On the settings page, set **System** > **Online updates** to **Release**. The Overview then shows **Install…** when there is a new version;
nothing is installed until you press it. Or on the PC you installed from:

```sh
curl -fsSL https://raw.githubusercontent.com/rafaeljabbour/echo-direct/main/install.sh | bash -s -- update <the Echo's address>
```

Your settings stay, and an update that does not start is undone by itself. [More](docs/echo-dot-assist.md#updating).

## Going back to Amazon's software

On the PC you installed from, with the USB cable in, `scripts/install-system.sh --uninstall` takes Echo Direct off. [The other
ways](docs/start.md#going-back), and what differs between models. Once Amazon has updated the Echo, you may not be able to install Echo Direct again.

## When something is wrong

If a speech service is down, a second one takes over, once you have set one up. Otherwise the Echo says aloud why it
cannot answer, and the AI page has [the details](docs/direct.md#when-something-fails). For the rest: [the original's
help](docs/echo-dot-assist.md#when-something-is-wrong).

## How it works

```
"Alexa, smart, why is the sky blue?"
   on the Echo    wake word, microphones, the end of the request
   speech to text                         OpenAI, Gemini, or a server of yours
   the AI that "smart" names              Claude, Gemini, OpenAI, Ollama, LM Studio, vLLM, ...
   text to speech                         OpenAI, Gemini, or a server of yours
   on the Echo    speaker
```

Nothing is uploaded until the wake word or the button, and only when somebody spoke. What you say stays out
of the Echo's log unless you switch that on. Each key goes to its own service only. [Direct mode in
detail](docs/direct.md).

The code has two halves. **The body** hears, speaks and shows: that is echo-dot-assist, and its updates are merged here.
**The brain** decides what to say and do: the AIs, the memory, the tools and the connections. That half is ours.
[Where the line runs, and where it is going](docs/architecture.md).

## Thanks

**Echo Direct is built on [echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist) by
[Julian Imhof](https://github.com/Gamer92000) and its contributors.** The software that runs on the Echo, `hassmic`,
is their work: the microphones, wake word, light ring, music, Bluetooth, settings page and installer. Echo Direct adds
direct mode and its AI page. Getting into the Echo at all is [R0rt1z2](https://github.com/R0rt1z2)'s work
([amonet](https://github.com/R0rt1z2/amonet), [kamakiri](https://github.com/R0rt1z2/kamakiri),
[kaeru](https://github.com/R0rt1z2/kaeru) and the XDA threads). Without them none of this would run. Live conversations
with Gemini build on [saferayar](https://github.com/saferayar)'s
[work for echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist/pull/439).

## Plans

- The brain behind clear contracts, so that a new AI or tool is one file ([the design](docs/architecture.md#the-design))
- Touch buttons on the Show's screen
- Sign-in for services such as Gmail

## Help out

**Have an Echo other than the two that have run it?** [Tell us how it went](https://github.com/rafaeljabbour/echo-direct/issues/new?template=it-works.yml): that helps
most. Then [reports of what went wrong](https://github.com/rafaeljabbour/echo-direct/issues/new/choose), and code:
[CONTRIBUTING.md](CONTRIBUTING.md) says where to start. A star helps others find the project.

## Documentation

- [The first day](docs/start.md)
- [Direct mode](docs/direct.md)
- [Speech at home](docs/helper.md): your voice stays in your own network
- [Everything the original does](docs/echo-dot-assist.md), and the original [wiki](docs/wiki/Home.md)
- [Architecture](docs/architecture.md): what is ours, what is the original's, and why
- [Security](docs/SECURITY.md), [what leaves the Echo](docs/direct.md#what-leaves-the-echo)
- [Contributing](CONTRIBUTING.md) and [development](DEVELOPMENT.md)

## License

[MIT](LICENSE), as the original. Third-party code keeps its own licence: [NOTICE](NOTICE).
