# Hardwire

**Say what you want to build. The AI agent you already use picks the parts, wires them in 3D, writes the firmware, flashes it, and goes on until it works.**
On your real board, or on a virtual one in the page. Free, open source, and on your own computer.

This project has no coin or token. Any that uses its name or links here isn't ours.

<img src="docs/hardwire.png" width="100%" alt="Hardwire running locally: on the left, the chat where an agent plans, builds, and self-checks a thirsty-plant monitor from one sentence; on the right, the completed 3D circuit with a Seeed XIAO ESP32-S3, capacitive soil moisture sensor, round colour display, buzzer, push button, breadboard, and 17 wires.">

- **Build from what you own.** Toss in your orders, receipts, spreadsheets and photos, and it knows what is in your drawers.
- **No board needed.** Virtual Arduino, Pico and ESP32 boards run the same firmware image as the real ones, with displays, knobs, sensors and sound. Three kinds of ESP32
  have Wi-Fi, too: inside the page, without a radio and without the Internet.
- **Measure before you build.** While a virtual board runs, the 3D view shows the volts at a wire and the milliamps through an LED, and warns you if that is too much. A logic
  analyzer reads I2C, SPI, serial and PWM from its pins.
- **All the way to the thing.** A build guide to print, a schematic for KiCad, a shopping list for what is missing, and a case that fits itself around the parts and opens in your
  slicer.
- **Take over any time.** You see every step, and the buttons on the page do the same things by hand.

**Hardwire is an alpha.** The [status table](docs/ARCHITECTURE.md#status) says what has been tried so far. Other things may break, and feedback is welcome so we
can fix all the broken shit: [open an issue](https://github.com/Keven-Crick/hardwire/issues), or @ me on X, [@keven_ink](https://x.com/keven_ink), best with a
screenshot.

[Install](#install) · [What you need](#what-you-need) · [Boards](#boards) · [Examples](examples/README.md) · [How it works](docs/ARCHITECTURE.md)

## Build from what you own

![The chat with two photos and three files, and what the user wrote: "Here's everything I have lying around: an order, the list of my boxes, a mail, a receipt and a photo of my boards." Beside it, the Hardware Explorer with the 33 entries that came out of them, and pictures of these.](docs/parts.png)

Toss everything you have about your parts into the chat, all at once: an order as a PDF, the spreadsheet of your drawers, a mail from the shop, a photo of a
receipt, a photo of the boards on your desk, and what you remember. The agent sorts it into the **Hardware Explorer**: what it is, how many there are,
which box it's in, and what is broken.

From then on, every new agent knows that you own parts, and where to look. Say "make me something fun for the kitchen", and it plans with what is in your
drawers. The build guide marks the parts that you have, and what is missing becomes a shopping list.

It reads PDF, Excel, Numbers, Word, CSV, web pages, mails and text, also without an agent: drop a file on the Explorer and tick what is right. Photos and scans
need an agent that can see. You can search your parts (`oled i2c`, `box 3`), print them, or save them as CSV, Markdown or a web page.

Try it with the pile of files in [examples/what-i-own](examples/what-i-own).

## One sentence, four agents

> I keep forgetting to water my plant. Make me something cute that tells me when it's thirsty.

That was all they got. This is what they built, in Hardwire's 3D view:

<img src="docs/hardwire.gif" width="100%" alt="Four small plant monitors in clear cases on a dark table, built by Codex, Claude, Antigravity and Grok Build from one sentence each. Their faces are happy, then all of them get thirsty.">

Each agent chose its parts, planned the wires, wrote the program and tried it on a virtual XIAO ESP32-S3, all within minutes.

![Four displays side by side, each with a plant that needs water. GPT-6.2 Sol in Codex: a small potted sprout with drooping leaves, "I'm thirsty!" Claude Opus 5.6 in Claude: a flower pot with a sad face, a tear and brown leaves, "Water me!" Gemini 4 Neon in Antigravity: a round face in tears with a sprout on its head, "WATER ME!" Grok 4.7 in Grok Build: a flower pot with a sad face and drooping leaves under an amber sky, "thirsty!"](docs/four-plants.png)

| | It built | When the soil gets dry |
|---|---|---|
| **GPT-6.2 Sol,** in Codex | Sprout Scout, a potted sprout on a small colour display | Its leaves droop, and it says "I'm thirsty!" |
| **Claude Opus 5.6,** in Claude | Plant buddy, a sprout on a round display. A button shows how much water is left | Its leaves turn brown, it sheds a tear, and it plays a sad little tune every two hours |
| **Gemini 4 Neon,** in Antigravity | Sprout, a round face with a plant on its head. A button pets it | It cries "WATER ME!" and chirps every 15 seconds, until you pet it |
| **Grok 4.7,** in Grok Build | Thirsty plant buddy, a flower pot with a face on a round display | Its leaves droop, the sky turns amber, and it chirps every seven seconds |

They look at what they make, too. Opus took a screenshot of its thirsty sprout and wrote: "The sad face works, but the wilted leaves look like a walnut. I'll make
them hang properly." Grok saw that its frown "reads as a tiny smile", and redrew it.

<img src="docs/walnut.png" width="500" alt="Two round displays with the same sad flower pot. On the left, its leaves are a brown lump that looks like a walnut. On the right, two brown leaves hang from a stem.">

All four programs and their wiring plans are in [examples/thirsty-plant](examples/thirsty-plant).

## Install

macOS and Linux:

```sh
curl -LsSf https://raw.githubusercontent.com/Keven-Crick/hardwire/main/install.sh | sh
```

If there is no `curl`, as on a new Ubuntu: `wget -qO- https://raw.githubusercontent.com/Keven-Crick/hardwire/main/install.sh | sh`

Windows, in PowerShell:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://raw.githubusercontent.com/Keven-Crick/hardwire/main/install.ps1 | iex"
```

Open a new terminal and start it. It opens in your browser.

```sh
hardwire
```

Everything goes into your home folder, without `sudo`. When there is a newer version, a button in the page installs it, and so does `hardwire update` in a
terminal. `uv tool uninstall hardwire` removes it, and your chats and settings stay in `~/.hardwire`.

With Python 3.11 or later you can also run it from a copy of this repository, without installing anything: `python3 -m hardwire`. On Windows, USB ports then
need `python -m pip install pyserial`.

### Or from the tray, on Linux

If you'd rather click, get the `.AppImage` from the [latest release](https://github.com/Keven-Crick/hardwire/releases/latest): `amd64` for a PC, `aarch64` for ARM.
Allow it to run with `chmod +x`, and open it. Its icon in the tray installs Hardwire, starts it, opens it in your browser and keeps it up to date.

This app is for Linux only. On macOS and Windows, use the command above. Its source is in [tray/](tray).

### Or let an agent do it

Paste this into any agent that can use a terminal on your computer. It installs Hardwire, looks at your boards, and gets the programs they need.

```text
Install and set up Hardwire on this computer for me.
Read https://raw.githubusercontent.com/Keven-Crick/hardwire/main/SETUP_WITH_AGENT.md and follow it.
```

### On a Pi, or another computer without a screen

Log in from your own computer with `ssh -L 8765:127.0.0.1:8765 user@pi`, start `hardwire --no-open` there, and open the link that it prints in the browser on your own
computer. The port has to be the same on both sides, because Hardwire checks the `Host` header and answers only to its own address. If 8765 is taken, choose another
one for both: `ssh -L 8770:127.0.0.1:8770 user@pi` and `hardwire --no-open --port 8770`.

### What to ask for

A sentence is enough, as you can see [above](#one-sentence-four-agents). For a start without any hardware there are [six small projects](examples/README.md), each with
its sentence, its wiring plan and its program: a snake game, a Morse trainer, a drawing toy and more.

For something bigger, look at [examples/pocket-synth](examples/pocket-synth). Codex made it from one request: a synthesizer on a virtual Pico 2, with a
knob, a button, the wave on a small display, and a case. You can hear it in the page.

## What you need

**An agent.** One of these:

| | |
|---|---|
| A program you already use | Codex, Claude, Antigravity or Grok Build, with its own sign-in |
| An API key | OpenAI, Anthropic, Google, xAI or OpenRouter |
| A model on your computer | Ollama, LM Studio, or any server that speaks the OpenAI format. Give it a context of 32,000 tokens or more: without a graphics card, Ollama starts with 4,096 |

Codex and Claude also need a small adapter from npm, with [Node.js](https://nodejs.org) 22 or later. The sign-in that you have in your terminal works there, too.

```sh
npm install -g @agentclientprotocol/codex-acp          # for Codex
npm install -g @agentclientprotocol/claude-agent-acp   # for Claude
```

**To try it for free,** take one of these. You enter a key under *Settings*, in the list of agents.

- **Google Gemini:** make a key at [aistudio.google.com/apikey](https://aistudio.google.com/apikey), and choose a model that is free in the
  [price list](https://ai.google.dev/gemini-api/docs/pricing).
- **OpenRouter:** make a key at [openrouter.ai/keys](https://openrouter.ai/keys). The models with `(free)` in their name are at the top of the list. They answer 20
  requests a minute and 50 a day, or 1,000 a day once you have bought credits for 10 dollars. Every step of an agent is a request.
- **A model on your computer,** in Ollama or LM Studio: no key, no limit, and nothing you write leaves your computer. It has to be one that can use tools.

**A build program** for your boards. For most of them that is [arduino-cli](https://arduino.github.io/arduino-cli/latest/installation/) with the core of the
board. PlatformIO, ESP-IDF and the Pico SDK work too. If something is missing, an agent with a terminal, such as Codex or Claude, installs it when it needs it: for
your user only, without `sudo`. On Windows the installer asks for an administrator. The core for the ESP32 is large: about 2 GB to download, and 9 GB on the disk. On
a Mac with Apple silicon, the compiler for the Uno, Nano and Mega also needs Apple's Rosetta.

**A current browser:** Chrome, Edge, Firefox or Safari.

**If you like:**

- **A slicer,** to print the case. A button opens it in OrcaSlicer, Bambu Studio, PrusaSlicer, Cura or SuperSlicer, made for the printer, nozzle and filament that you
  enter under *My Bench*. No case has been printed yet, so measure your parts first.
- **[REA](https://github.com/morluto/rea),** to take firmware apart: partitions, registers, symbols, and with a decompiler such as Ghidra also readable code. Install it
  with `npm i -g rea-agents`. Its tools can read any file that you can read, and you can turn it off in Settings.
- **For a stand, a wall mount or a custom case**, try [Sculta](https://github.com/wrong-nebula/sculta). It's a small download and `sculta-mcp` works even without a terminal.
  With a terminal your agent can also use [build123d](https://github.com/gumyr/build123d) through uv or [OpenSCAD](https://openscad.org). For a fitted box, just open Enclosure in the 3D view. No install needed.

`hardwire --check` shows what is there and how to get what is missing.

Hardwire runs locally and connects to whatever CLI tools, API keys, or local models you configure on your own machine; using a provider's CLI vs
API key is your choice under that provider's terms.

## Boards

| | Real | Virtual |
|---|---|---|
| Arduino Uno, Nano, Mega | yes | in the page, with screens, buttons, LEDs and sensors |
| Raspberry Pi Pico, Pico 2, Pico W, Pico 2 W; XIAO RP2040 and RP2350, Waveshare RP2040-Zero, Adafruit Feather RP2040 | yes | in the page, with screens, buttons, LEDs, sensors, loudspeaker and microphone; no Wi-Fi and no Bluetooth |
| ESP32-S3, C3 | yes | in the page, with screens, buttons, LEDs, sensors, loudspeaker, microphone and [Wi-Fi inside the page](#wi-fi-a-logic-analyzer-and-kicad); no Bluetooth |
| ESP32 | yes | in the page, with screens, buttons, LEDs, sensors and Wi-Fi inside the page; no sound and no Bluetooth |
| XIAO CH32X035 | yes | in the page, with screens, buttons, LEDs and sensors; no USB, so its serial port is the one on D6 and D7 |
| ESP32-C5, C6, C61, H2, P4 | yes | processor and serial output, with [QEMU](https://github.com/espressif/qemu/releases) |
| STM32F4 Discovery | yes | processor and serial output, with [Renode](https://renode.io) |
| ESP32-S2, S31, C2, H4, ESP8266, Leonardo, Nano Every, SAMD21, Uno R4, STM32F1, F4, G4, L4, H7 and WB07, micro:bit V2, nRF52840, nRF5340, nRF54L15, Teensy 3 and 4, CH32V | yes | no |
| ATtiny85 (Digispark) | to build for; it is flashed from a terminal | no |

More than 80 boards have entries of their own, with their pins and their traps: the Nano, XIAO, Feather and Nucleo families, NodeMCU and D1 mini, and
boards with a built-in screen such as M5Stack CoreS3, StickS3 and Cardputer, LilyGO T-Display-S3, Heltec LoRa 32, the Cheap Yellow Display and four from
Waveshare. Six of them have a virtual one that shows its own screen: CoreS3, AtomS3, Cardputer (without its keyboard), T-Display-S3, Heltec, and
Waveshare's S3 with the 1.8 inch AMOLED.

**Real hardware:** one board has been tried so far, Waveshare's ESP32-S3-Touch-AMOLED-1.8. [Tell me](https://github.com/Keven-Crick/hardwire/issues) how yours does.

**A finished program?** Drop its file on *Virtual Screen*, and it runs there: a `.hex`, `.uf2` or `.bin`, or the `.elf` of an Arduino or Pico project.

**Another chip or board?** Add a JSON file: see [Boards](docs/ARCHITECTURE.md#boards).

## Wi-Fi, a logic analyzer and KiCad

**Wi-Fi without a radio.** Open *Virtual Wi-Fi / Web Page* at the bottom right of the Virtual Screen, on an ESP32, S3 or C3. Type the name and the password of the network that are in your
program, and press *Apply*. The board starts again and joins a network that exists only in the page, with an address, DNS and the time. *GET :80* shows the web page that your
program serves. For a network that your program opens itself, choose *SoftAP*. ESP-NOW works, too, with a partner that sends back what it gets. There is no Internet in there, so
make up a name and a password for the test.

**A logic analyzer.** *Logic*, above a virtual board, records up to eight pins for up to two seconds, and reads I2C, SPI, serial or PWM from them. Zoom in, measure the time between two
clicks, and save it all as a `.vcd` file for a waveform viewer. Your agent can use it, too, for example to find out whether a sensor answers.

**KiCad.** *Export KiCad* in the Build Guide saves your wiring as a schematic for KiCad 8 or 9, or as a netlist. It is a start for a circuit board of your own, not a finished one:
[docs/KICAD.md](docs/KICAD.md) says what to check first.

## Local-first & safety

- **Only your own computer can reach it.** Hardwire listens on 127.0.0.1, so no other computer and no other web page can use it. Your API keys are in a file that only
  you can read, and your sign-ins stay in the programs they belong to.
- **What can't be undone asks first.** Hardwire's own commands for erasing a board and burning its fuses ask you every time. An agent with a terminal can still
  run a flash tool directly under its own permission mode, and ordinary building, flashing and resetting don't ask, so unplug the boards you care about.
- **Your agent keeps its own permissions.** It starts in the folder you choose, but that folder isn't a fence: what it may do without asking is up to its own
  permission mode, which the page shows. Grok Build, for example, asks before each step until you press *always allow*. A build runs the scripts of the project with your
  rights.
- **What you put into the chat goes to your agent's provider,** receipts and photos too, and free tiers may train on it. With a model on your own computer it stays
  there. A file that you drop on the Hardware Explorer is read on your own computer, too.
- **You control the look-ups.** The names of your parts go to a few shops and to Wikipedia for pictures and datasheets, and once a day Hardwire asks GitHub for its latest
  version. You can turn off both in Settings. It installs nothing until you press the button.
- **The microphone** of your computer is on only while you have switched it on.

More about that: [Protections](docs/ARCHITECTURE.md#protections).

## Credits

- **Code from others:** [THIRD_PARTY.md](hardwire/static/THIRD_PARTY.md), such as avr8js by Uri Shaked, rp2350js by Uri Shaked and c1570, and three.js.
- **Photos in the picture of the Hardware Explorer,** scaled down: the boards by [Kleinesfilmröllchen](https://commons.wikimedia.org/wiki/File:Microcontroller_collection.jpg),
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), the cable by [Fructibus](https://commons.wikimedia.org/wiki/File:USB-C_cable_2017_A.jpg),
  [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
- **The launch film and its photos:** [docs/FILM.md](docs/FILM.md).

## Licence

[MIT](LICENSE), Copyright (c) 2026 [Keven Crick](https://kevencrick.com).

Hardwire is my own project. It isn't a product of my employer or of any other company named here. The names and marks belong to their owners.
