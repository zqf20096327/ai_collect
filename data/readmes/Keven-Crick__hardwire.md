# Hardwire

English | [简体中文](README_CN.md)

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

**Hardwire is an alpha.** The [status table](docs/ARCHITECTURE.md#status) separates tests on real boards from runs in the simulator. Other things may break, and feedback is welcome so we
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
| An API key | OpenAI, Anthropic, Google, xAI, OpenRouter, DeepSeek or Qwen (Alibaba Cloud Bailian) |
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

**DeepSeek and Qwen (Alibaba Cloud Bailian):** enter an API key from [platform.deepseek.com/api_keys](https://platform.deepseek.com/api_keys) or
[bailian.console.aliyun.com](https://bailian.console.aliyun.com/) under *Settings*. Qwen defaults to the mainland China endpoint
(`https://dashscope.aliyuncs.com/compatible-mode/v1`); outside mainland China, press *Address* on the Qwen row to switch to
`https://dashscope-intl.aliyuncs.com/compatible-mode/v1`. Both presets are verified against scripted local OpenAI-compatible mock servers, not live paid API keys.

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
- **Have a model of your part?** Drop a binary or ASCII STL in the project folder and add `"model": "part.stl"` to the part in `wiring.json`. Use millimetres with Z up.
  The 3D view shows it at actual size and Enclosure leaves room for it. Try open CAD from Adafruit (MIT), M5Stack (MIT), Waveshare (Apache-2.0) or community STEP/STL
  libraries. Check the licence of the file you choose and verify critical dimensions with calipers before printing.
- **Simulating an I2C sensor that isn't built in, or sizing a battery?** Add `address` and `"sim": "sim/my-sensor.js"` on a `module` in `wiring.json` to run a
  project-local ES module (multi-byte commands, CRC/framed replies and live sliders) on any virtual board; add optional `avg_ma`, `sleep_ma`, `duty` and top-level
  `"battery": {"mah": 2000}` for average current and estimated battery runtime. (A DIY carbon monoxide sensor does NOT replace a certified carbon monoxide alarm.)

`hardwire --check` shows what is there and how to get what is missing.

Hardwire runs locally and connects to whatever CLI tools, API keys, or local models you configure on your own machine; using a provider's CLI vs
API key is your choice under that provider's terms.

## Boards

### Your first board

You don't need to buy anything to start: try any of the virtual boards right in Hardwire's browser screen first. When you do want hardware on your desk (approximate prices, no affiliate links; prices vary by seller and region):

- **Play around with zero wiring (~$28 plus shipping):** **Waveshare ESP32-S3-Touch-AMOLED-1.8**. Built-in 1.8 inch touch AMOLED, battery connector, speaker, microphone and motion sensor; runs both in the browser (`sim:waveshare-s3-amoled-1-8`) and physically end-to-end with Hardwire (`probe`, `dump`, `flash`, `monitor`, `restore`).
- **On a budget (~$5 to $16):** about $16 for Espressif's official **ESP32-S3-DevKitC-1** (pick 8 MB flash + 8 MB PSRAM if you want room for screens or audio), or $5 to $10 for third-party ESP32-S3 or classic **ESP32-WROOM-32** devkits (such as the AITRIP ESP32-WROOM-32, physically verified end-to-end with Hardwire). Both also run in Hardwire's virtual screen.
- **Pocket board with screen and keyboard (~$21 to $30):** **M5Stack Cardputer-Adv** (the current ~$29.90 model with a `TCA8418` I2C keyboard; `sim:m5stack-cardputer-adv`) or the original **M5Stack Cardputer (M5StampS3)** (often marked EOL in shops; `74HC138` matrix, `sim:m5stack-cardputer`). Both run in Hardwire's browser virtual screen with their 240x135 display and 56-key keyboard (virtual only so far, not tested on physical Cardputer or Cardputer-Adv hardware here; on Cardputer-Adv, the `ES8311` audio codec and `BMI270` IMU are not simulated).
- **To hear satellites (~$5 to $6):** **Seeed Studio XIAO ESP32-C6**. Runs in Hardwire's virtual screen (`sim:xiao-esp32-c6`, radio not simulated) and is the recommended board in [ESP32 Space Observatory](https://github.com/Keven-Crick/esp32-space-observatory#what-you-need). Satellite reception only works where a mobile carrier offers Direct to Cell: [check your country first](https://github.com/Keven-Crick/esp32-space-observatory#can-i-hear-satellites-where-i-live).

You also need a USB cable that carries data (not a charge-only cable). For a plain devkit, add a breadboard, jumper wires and something to connect, such as a BME280 sensor or a small SSD1306 OLED (both have virtual versions in Hardwire, too).


| | Real | Virtual |
|---|---|---|
| Arduino Uno, Nano, Mega | yes | in the page, with screens, buttons, LEDs and sensors |
| Raspberry Pi Pico, Pico 2, Pico W, Pico 2 W; XIAO RP2040 and RP2350, Waveshare RP2040-Zero, Adafruit Feather RP2040 | yes | in the page, with screens, buttons, LEDs, sensors, loudspeaker and microphone; no Wi-Fi and no Bluetooth |
| ESP32-S3, C3 (including ESP32-C3 SuperMini) | yes | in the page, with screens, buttons, LEDs, sensors, VL53L0X laser distance sensor, DRV8833 motor driver, N20 DC motors, loudspeaker, microphone and [Wi-Fi inside the page](#wi-fi-a-logic-analyzer-and-kicad); no Bluetooth |
| ESP32-C6 (DevKitC-1, XIAO ESP32-C6, Waveshare C6 LCD 1.47) | yes | in the page, with screens, buttons, LEDs, sensors, native USB serial, MNA analog circuits and logic analyzer; no Wi-Fi, Bluetooth, Thread, Zigbee, I2S or MCPWM |
| ESP32 | yes | in the page, with screens, buttons, LEDs, sensors and Wi-Fi inside the page; no sound and no Bluetooth |
| XIAO CH32X035 | yes | in the page, with screens, buttons, LEDs and sensors; no USB, so its serial port is the one on D6 and D7 |
| ESP32-C5, C61, H2, P4 | yes | processor and serial output, with [QEMU](https://github.com/espressif/qemu/releases) |
| STM32F4 Discovery | yes | processor and serial output, with [Renode](https://renode.io) |
| ESP32-S2, S31, C2, H4, ESP8266, Leonardo, Nano Every, SAMD21, Uno R4, STM32F1, F4, G4, L4, H7 and WB07, micro:bit V2, nRF52840, nRF5340, nRF54L15, Teensy 3 and 4, CH32V | yes | no |
| ATtiny85 (Digispark) | to build for; it is flashed from a terminal | no |

More than 80 boards have entries of their own, with their pins and their traps: the Nano, XIAO, Feather and Nucleo families, NodeMCU and D1 mini, and
boards with a built-in screen such as M5Stack CoreS3, StickS3, Cardputer and Cardputer-Adv, LilyGO T-Display-S3, Heltec LoRa 32, the Cheap Yellow Display and six from
Waveshare.

### Virtual boards with built-in screens

Twelve of those boards run right in the browser page with their built-in display and onboard controls wired up out of the box (no `wiring.json` needed):

| Board | Virtual device | Built-in display | Onboard interactive parts |
|---|---|---|---|
| **M5Stack Cardputer-Adv** | `sim:m5stack-cardputer-adv` | ST7789 240x135 (SPI) | **56-key TCA8418 I2C keyboard** (0x34 on GPIO8/9, INT GPIO11; click, type, or `simulate`), WS2812 RGB LED, G0 button (ES8311 audio and BMI270 IMU not simulated) |
| **M5Stack Cardputer (M5StampS3)** | `sim:m5stack-cardputer` | ST7789 240x135 (SPI) | **56-key 74HC138 keyboard** (click, type, or `simulate`), WS2812 RGB LED, G0 button |
| **M5Stack CoreS3** | `sim:m5stack-cores3` | ILI9342C 320x240 (SPI) | FT6336U touch panel, AXP2101 / AW9523B display power & reset |
| **M5Stack AtomS3** | `sim:m5stack-atoms3` | GC9107 128x128 (SPI) | Screen button (GPIO41) |
| **LilyGO T-Display-S3** | `sim:lilygo-t-display-s3` | ST7789 320x170 (8-bit parallel) | CST816S touch panel, Left & Right buttons (GPIO0, GPIO14) |
| **Heltec WiFi LoRa 32 V3** | `sim:heltec-lora32-v3` | SSD1306 128x64 (I2C OLED) | White LED (GPIO35), PRG button (GPIO0) |
| **Waveshare ESP32-S3-Touch-AMOLED-1.75C** | `sim:waveshare-s3-amoled-1-75c` | CO5300 466x466 round (QSPI) | CST9217 touch panel (0x5A on GPIO15/14, INT GPIO11, RST GPIO2), AXP2101 (0x34), 32 MB flash, BOOT button (ES8311, ES7210 and QMI8658 not simulated) |
| **Waveshare ESP32-S3-Touch-AMOLED-1.75** | `sim:waveshare-s3-amoled-1-75` | CO5300 466x466 round (QSPI) | CST9217 touch panel (0x5A on GPIO15/14, INT GPIO11, RST GPIO40), AXP2101 (0x34), TCA9554 (0x20), BOOT button (ES8311, ES7210, QMI8658, PCF85063 and SD not simulated) |
| **Waveshare ESP32-S3-Touch-AMOLED-1.8** | `sim:waveshare-s3-amoled-1-8` | CO5300 368x448 (QSPI) | CST820 touch panel, TCA9554 / AXP2101 display control, BOOT button |
| **Waveshare ESP32-S3-Touch-AMOLED-1.43** | `sim:waveshare-s3-amoled-1-43` | CO5300 466x466 round (QSPI) | FT3168 touch panel, BOOT button |
| **Waveshare ESP32-S3-Touch-AMOLED-2.41** | `sim:waveshare-s3-amoled-2-41` | RM690B0 450x600 (QSPI) | FT6336 touch panel, TCA9554 display power, BOOT button |
| **Waveshare ESP32-C6-LCD-1.47** | `sim:waveshare-c6-lcd-1-47` | ST7789 172x320 (SPI) | WS2812 RGB LED, BOOT button |

**Real hardware:** “yes” above means Hardwire has a way to work with the board. Here's what has actually run:

| Evidence | Boards | What we tried |
|---|---|---|
| Physically verified with Hardwire | Waveshare ESP32-S3-Touch-AMOLED-1.8 and AITRIP ESP32-WROOM-32 | Full flash dump, flash, serial monitor, reset, crash backtrace diagnosis and repair, closed-loop virtual I2C NACK diagnosis to physical flash (Waveshare), and full byte-identical restore. |
| Physically verified with a separate uploader | Seeed Studio XIAO ESP32-S3 and an ESP32-C3 development board | Hardwire built the sketch. We flashed it with esptool, read a heartbeat every second over USB and put the original programs back. |
| Physically verified separately | Hosyond ES3C35P | A display program reported transfers to the screen and replies from the touch controller. No visual check or finger tap. |
| Virtual | For example, the Uno and Pico demos | They ran in the simulator. That doesn't test the USB cable or a real sensor. |

See [the test details](docs/ARCHITECTURE.md#status) for settings and limits. [Tell me](https://github.com/Keven-Crick/hardwire/issues) how yours does.

**A finished program?** Drop its file on *Virtual Screen*, and it runs there: a `.hex`, `.uf2` or `.bin`, or the `.elf` of an Arduino or Pico project. Your flashed or uploaded firmware (including files dropped on Virtual Screen) stays loaded across browser reloads while its saved image remains available (and shows an error instead of silently falling back to a demo if a saved image is gone). Use *Empty board* above the board to hide the default bench demo parts and keep breakout pins free without writing a `wiring.json`.

**Another chip or board?** Add a JSON file: see [Boards](docs/ARCHITECTURE.md#boards).

## Wi-Fi, a logic analyzer and KiCad

**Wi-Fi without a radio.** Open *Virtual Wi-Fi / Web Page* at the bottom right of the Virtual Screen, on an ESP32, S3 or C3. Type the name and the password of the network that are in your
program, and press *Apply*. The board starts again and joins a network that exists only in the page, with an address, DNS and the time. *GET :80* shows the web page that your
program serves. For a network that your program opens itself, choose *SoftAP*. ESP-NOW works, too, with a partner that sends back what it gets. There is no Internet in there, so
make up a name and a password for the test.

**A logic analyzer.** *Logic*, above a virtual board, records up to eight pins for up to two seconds, and reads I2C, SPI, serial or PWM from them (including steady multi-channel 20 kHz LEDC PWM across ESP32, C3, S3 and C6, plus ESP32-S3 MCPWM, auto-discovering DRV8833 PWM pins). Zoom in, measure the time between two
clicks, and save it all as a `.vcd` file for a waveform viewer. When the program was built with its `.elf` file, bus events and NACKs on AVR, ESP32/C3/S3/C6 and Pico/Pico 2 (and CPU-driven GPIO transitions on CH32X035, which has no reconstructed hardware I2C/SPI/UART lanes yet) also point to the firmware function and source line that triggered them (the idea of jumping from an I2C NACK to the source line came from [jumperwire.dev](https://jumperwire.dev) by [@ullnorse](https://x.com/ullnorse), thanks!). Your agent can use it, too, for example to find out whether a sensor answers and which line wrote to it, or pass `vcd: true` (or a relative `.vcd` path) to save raw timestamped edges straight into your project folder.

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
- **Community feedback and rover testing:** thanks to [@r_davidjones](https://x.com/r_davidjones) for catching the multi-channel 20 kHz virtual ESP32-C3 PWM drift in the logic analyzer, prompting the ESP32-C3 SuperMini, DRV8833, N20 DC motor and TP4056 rover parts (virtual motor models track H-bridge logic, fast/slow-decay PWM speed, direction, brake, coast and nSLEEP, without back-EMF, stall current, inertia or thermal shutdown), and suggesting firmware reload persistence, agent `.vcd` raw-edge export in `logic`, and the *Empty board* toggle.
- **The launch film and its photos:** [docs/FILM.md](docs/FILM.md).

## Licence

[MIT](LICENSE), Copyright (c) 2026 [Keven Crick](https://kevencrick.com).

Hardwire is my own project. It isn't a product of my employer or of any other company named here. The names and marks belong to their owners.
