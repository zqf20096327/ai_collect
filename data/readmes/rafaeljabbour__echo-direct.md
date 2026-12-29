# Echo Direct: control your coding agents by voice, from an old Amazon Echo

<a href="https://github.com/rafaeljabbour/echo-direct/releases/latest"><img src="docs/img/echo-direct-loop.webp" width="830" alt="Animation: an Echo on a shelf says 'The agent in shop wants to run npm test. Say: allow 47, or deny.' Somebody in the next room answers 'Alexa, allow 47', and the agent goes on"></a>
<br><sub>An animation. [With sound, 48 seconds](https://github.com/rafaeljabbour/agents-on-alexa/releases/download/v0.1.0/agents-on-alexa.mp4)</sub>

**Your coding agent tells you out loud when it is done or stuck, and you answer from the couch.**

- **It speaks up:** "The agent in shop is done." Or that it hit its limit.
- **"Alexa, what did it do?"** It reads you a sentence or two. "What are my agents doing?" tells of all.
- **It asks you:** "Postgres or SQLite?" You say "Alexa, answer shop: SQLite".
- **"Ask shop to fix the failing test."** At your "start 31" it goes to work, in [projects you name](docs/wiki/Coding-agents.md#tasks-by-voice).
- **"Allow 47"** lets it run a command, if [it asks](docs/wiki/Coding-agents.md#claude-code).

Works with Claude Code and OpenCode 2. Codex is built in, but nobody has run it yet: [tell me](https://github.com/rafaeljabbour/echo-direct/discussions) if you do. [How it works](docs/wiki/Coding-agents.md), and [a skill](https://github.com/rafaeljabbour/agents-on-alexa) that teaches your agent when to speak up.

**What it takes:** an Echo [from this list](#supported-echos) that you unlock yourself, and a key for an AI. Gemini's free one will do. A Claude or ChatGPT plan alone is not a key.

**It is a whole voice assistant, too.** Echos have really good hardware, but Alexa's AI is bad. So this keeps the hardware and swaps out the AI: Claude, ChatGPT, Gemini or a model on your own server.

- **The Echo talks to the AI by itself**, with no server in between. It works alone or with Home Assistant.
- **It does the normal stuff**: timers, alarms, reminders, lists, weather, radio, podcasts. Lights and the rest of your home through Home Assistant.
- **It still hears you across the room**, over its own music. With several Echos the nearest one answers.
- **It doesn't talk to Amazon**, and there are no ads. The one exception is a button that downloads extra wake words, if you press it. [What leaves the Echo](docs/direct.md#what-leaves-the-echo).

It is built on [echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist) and R0rt1z2's unlocks, which do the hard parts. [Thanks](#thanks).

## Is it for you?

- **How hard.** You unlock it by hand, in a terminal, as a forum thread says. My estimate: an evening if a cable is enough, a weekend if you have to open it.
- **What you need.** A PC running Linux, and a key for an AI. A [live USB stick](docs/start.md#from-a-live-usb-stick) will do, a virtual machine will not. A Mac with Apple's own chip cannot start from such a stick.
- **What it costs.** The software is free. The AI is [about $4 a month](docs/direct.md#what-a-question-costs) for 30 questions a day, or nothing with Gemini's free tier (it has a daily limit) or your own server.
- **What you lose.** The Alexa app, Alexa's skills and ordering from Amazon. Songs by name, from Spotify say, need [Music Assistant](docs/direct.md#music-assistant), and lights need [Home Assistant](docs/direct.md#connections). Both run on a computer of yours.

> [!WARNING]
> **It can break the Echo for good.** Use one you can do without. And **keep it off Wi-Fi and out of the Alexa app from now on**: an update from Amazon can close the way in.

## Supported Echos

I only own the two marked **tried**. The others should work the same, but nobody has told me yet.
Turn yours over: the model number is on the bottom, and here it leads to the details.
Read the unlock thread before you buy anything: it may say whether yours still opens.

**A cable is enough for these:**

| Number | Echo | Unlock |
|---|---|---|
| [C7H6N3](devices/crown/README.md) | Echo Show 8 (1st gen, 2019), **tried** | [thread](https://xdaforums.com/t/unlock-root-twrp-unbrick-amazon-echo-show-8-1st-gen-2019-crown.4766687/) |
| [RS03QR](devices/biscuit/README.md) | Echo Dot 2 (2016). [One](https://github.com/Gamer92000/echo-dot-assist/issues/477) with a bootloader from 2022 stayed locked | [thread](https://xdaforums.com/t/unlock-root-twrp-unbrick-amazon-echo-dot-2nd-gen-2016-biscuit.4761416/) |
| [H23K37](devices/checkers/README.md) | Echo Show 5 (1st gen, 2019) | [thread](https://xdaforums.com/t/unlock-root-twrp-unbrick-amazon-echo-show-5-1st-gen-2019-checkers.4762900/) |
| [C76N8S](devices/cronos/README.md) | Echo Show 5 (2nd gen, 2021) | [thread](https://xdaforums.com/t/unlock-root-twrp-unbrick-amazon-echo-show-5-2nd-gen-2021-cronos.4772596/) |
| [A8H3N2](devices/athena/README.md) | Echo Show 8 (2nd gen, 2021) | [thread](https://xdaforums.com/t/unlock-root-twrp-unbrick-amazon-echo-show-8-2nd-gen-2021-athena.4804958/) |
| [C1125P](devices/cupcake/README.md) | Echo Input (2018), needs a speaker | [thread](https://xdaforums.com/t/unlock-root-twrp-unbrick-amazon-echo-input-2018-cupcake.4797603/) |

<details>
<summary><b>You have to open these: Echo 2 (tried), Dot 3, Dot 4, Dot 5, Echo 4</b></summary>

You connect a USB cable to the board inside, usually by soldering. The last three have no guided setup: you follow their page by hand.

| Number | Echo | Unlock |
|---|---|---|
| [XC56PY](devices/radar/README.md) | Echo 2 (2017), **tried** | [thread](https://xdaforums.com/t/unlock-root-twrp-unbrick-amazon-echo-2nd-gen-2017-radar.4801290/) |
| [D9N29T](devices/donut/README.md) | Echo Dot 3 (2018) | [thread](https://xdaforums.com/t/unlock-root-twrp-unbrick-amazon-echo-dot-3rd-gen-2018-donut.4801400/) |
| [B7W64E](devices/brownie/README.md) | Echo Dot 4 (2020) | [steps](devices/brownie/README.md#install) |
| [L4S3RE](devices/laser/README.md) | Echo 4 (2020) | [steps](devices/laser/README.md#install) |
| [C2N6L4](devices/cannoli/README.md) | Echo Dot 5 (2022) | [steps](devices/cannoli/README.md#install) |

</details>

**Not on the list? Then it does not work with Echo Direct today**, and that includes look-alikes such as the Echo Dot 3 with C78MP8 or with a clock.
Several people [have the C78MP8 running](https://github.com/Gamer92000/echo-dot-assist/pull/380) with a test version of the original, by an unlock that [can break it for good](https://github.com/Devily0204/echo-mt8167-installer). [Every other Echo](devices/MODELS.md).

## Install

1. On the Linux PC, run:

   ```sh
   curl -fsSL https://raw.githubusercontent.com/rafaeljabbour/echo-direct/main/install.sh | bash
   ```

   It guides you. Two or three steps [are yours](docs/start.md#what-happens-in-this-order), and nothing touches the Echo until you type `yes`. Stop whenever you like and run it again to go on. Only looking? Put `-s -- --dry-run` after `bash`.
2. Open the address it shows, `http://<the Echo's address>:28931/`, and press the Echo's action button to log in (on an Echo Show both
   volume keys together, briefly).
3. Press **Set up…** and paste your key. Gemini or OpenAI is enough on its own; Claude also needs [a service for the voice](docs/start.md#give-it-an-ai). At "Ready", say "Alexa, why is the sky blue?"
4. **Connect your coding agent.** On the computer where it runs, open the same page: **AI** > **Coding agents** > **Connect a coding agent…**. Paste the line it shows into a terminal,
   start the agent anew and say "Alexa, what are my agents doing?"

**Next: [the first day](docs/start.md)**, with updates and [going back to Alexa](docs/start.md#going-back). Is your Echo unlocked already? You can also set it up
[from Windows](docs/WINDOWS.md). Does it run echo-dot-assist? Then it needs [no cable and no PC](docs/start.md#from-echo-dot-assist).

## What you can say

| Say "Alexa, ..." | What happens |
|---|---|
| "why is the sky blue?", then "Alexa, and at sunset?" | your usual AI answers, and knows what you mean |
| "ask Gemini ...", "talk to Gemini" | another AI answers, or you just talk with it until you say "stop" |
| "wake me at seven", "set a timer for ten minutes" | they ring without the internet too |
| "play some jazz radio", "play the latest Daily" | radio and podcasts, no account |
| "drop in on the kitchen" | you talk to whoever is there |

[Everything it can do](docs/direct.md#what-it-can-do). Not "Alexa"? There are [other wake words](docs/wiki/Wake-words.md).

<img src="docs/img/show-weather.png" width="560" alt="An Echo Show's screen: the question 'What's the weather like?' with the answer below it, and a card beside it with the weather in Oslo for seven days">

<sub>An answer on an Echo Show, drawn on the PC by the Echo's own code. Echos without a screen just say it.</sub>

## Documentation

- [The first day](docs/start.md): from the drawer to the first answer, a second Echo, a new router
- [Direct mode](docs/direct.md): everything it can do, and [what to do when it does not answer](docs/direct.md#when-something-fails)
- [Speech at home](docs/helper.md): your voice stays in your own network
- [The original's features](docs/echo-dot-assist.md) and [wiki](docs/wiki/Home.md): buttons, ring, sounds, Bluetooth
- [Security](docs/SECURITY.md), and [found a hole?](SECURITY.md)
- For developers: [architecture](docs/architecture.md), [development](DEVELOPMENT.md), [contributing](CONTRIBUTING.md)

## Help out

If you try it, [let me know how it went](https://github.com/rafaeljabbour/echo-direct/issues/new?template=it-works.yml), I need more people testing it.
Something [went wrong](https://github.com/rafaeljabbour/echo-direct/issues/new/choose), or you have [a question](https://github.com/rafaeljabbour/echo-direct/discussions)? Ask.

## Thanks

**Echo Direct is built on [echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist) by
[Julian Imhof](https://github.com/Gamer92000) and its contributors.** What runs on the Echo, `hassmic`, is their work: microphones, wake word, light ring, music, Bluetooth, settings page and
installer. Echo Direct adds direct mode and its AI page. Getting into the Echo at all is [R0rt1z2](https://github.com/R0rt1z2)'s work
([amonet](https://github.com/R0rt1z2/amonet), [kamakiri](https://github.com/R0rt1z2/kamakiri),
[kaeru](https://github.com/R0rt1z2/kaeru) and the XDA threads). Live conversations with Gemini build on [saferayar](https://github.com/saferayar)'s
[work for echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist/pull/439).

## License

[MIT](LICENSE), as the original. Third-party code keeps its own licence: [NOTICE](NOTICE).
