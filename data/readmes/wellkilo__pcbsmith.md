<div align="center">

# pcbsmith

**Describe a circuit. Get a routed, DRC-clean, JLCPCB-ready PCB.**

The open-source text-to-PCB engine for AI agents — Claude Code, Codex, Cursor or any MCP client
writes a short YAML spec, pcbsmith does placement, autorouting, KiCad DRC and fab outputs.

[![CI](https://github.com/wellkilo/pcbsmith/actions/workflows/ci.yml/badge.svg)](https://github.com/wellkilo/pcbsmith/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/github/v/release/wellkilo/pcbsmith?label=PyPI&color=3ddc97)](https://pypi.org/project/pcbsmith/)
[![License: MIT](https://img.shields.io/badge/license-MIT-3ddc97.svg)](https://github.com/wellkilo/pcbsmith/blob/main/LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-3ddc97.svg)](https://github.com/wellkilo/pcbsmith/blob/main/pyproject.toml)
[![KiCad 10](https://img.shields.io/badge/KiCad-9%20%7C%2010-f2b366.svg)](https://www.kicad.org/)
[![Website](https://img.shields.io/badge/website-wellkilo.github.io%2Fpcbsmith-3ddc97.svg)](https://wellkilo.github.io/pcbsmith/)

**[Website](https://wellkilo.github.io/pcbsmith/)** · **[Try it in your browser](https://wellkilo.github.io/pcbsmith/playground/)** · [English](https://github.com/wellkilo/pcbsmith/blob/main/README.md) · [中文](https://github.com/wellkilo/pcbsmith/blob/main/README.zh-CN.md)

<img src="https://raw.githubusercontent.com/wellkilo/pcbsmith/main/docs/images/demo.gif" width="800" alt="pcbsmith demo: a YAML spec becomes a placed, routed, DRC-clean ESP32-C3 board">

*A real run: the 45-line spec of an ESP32-C3 weather station (USB-C, LDO, BME280, buttons, LED) becomes a
placed, autorouted, DRC- and ERC-clean board with Gerbers, BOM and CPL in about a minute.*

</div>

---

## Why

LLMs can now reason about circuits, but turning that into a board you can order still means hours
in an EDA tool. Existing AI+KiCad tools either stop at the schematic or drive the KiCad GUI one click
at a time. pcbsmith is a **headless, deterministic pipeline** with a tiny input format that agents
write reliably:

```
spec.yaml ─► validate ─► auto-place ─► autoroute ─► schematic + ERC ─► GND pour + DRC ─► Gerbers / BOM / CPL / PDF / 3D
   ▲                                                                                        │
   └──────────────────────────── report.json (errors + concrete fixes) ◄────────────────────┘
```

* **Made for review**: every board comes with a checklist made for it (power tree, pull resistors, decoupling
  distances, current capacity, protection, I2C addresses, how the firmware gets in, polarity, footprints,
  rotations), a scope check that says when a board needs an engineer, a bring-up plan, `pcbsmith signoff` and a
  `pcbsmith preflight` before ordering — plus test pads and the pogo-pin fixture's spec, and a **3D-printable case**
  measured from the parts' 3D models — see [From draft to production](#from-draft-to-production).
* **Agent-first**: every error says exactly what to change; a design review flags what ERC cannot see
  (USB-C CC resistors, decoupling, I2C pull-ups, crystal load caps, a rail nothing feeds); `--json`
  everywhere; an MCP server
  whose build tool returns the rendered board as an image the model can look at.
* **Real parts**: a curated library whose LCSC numbers were verified against LCSC and JLCPCB
  (with *basic*/*extended* status), **all ~23k KiCad symbols and footprints** with pin names
  (`U1.TXD`, `U2.VDDIO`, ...), and **any LCSC part by number** — `U1: {lcsc: C2040}` imports the
  footprint, pin names and 3D model automatically.
* **2, 4 or 6 layers, both sides, any shape**: `layers: 4|6` adds solid ground planes (JLCPCB's
  stackups), `side: bottom` puts parts on the back, `shape: round`, `outline: [[x, y], ...]` or **a
  drawing** (`outline: badge.svg`, or SVG path data) shapes the board, `cutouts:` puts holes in it
  (`ring:` lays out LED rings), `rules: {hdi: true}` allows laser microvias and buried vias,
  USB pairs become **coupled, length-matched differential pairs** (90 Ω width/gap solved for the
  stackup, routed side by side) and `length_groups: {LCD: {nets: "LCD_*", max_skew: 5}}` matches a
  parallel bus (RGB LCD, SDRAM) with serpentines — every skew is re-checked by KiCad's own DRC. BGAs
  are **fanned out** automatically (a dog-bone via per inner ball, sized to the pitch and the fab).
* **Keyboards too**: `matrix: {rows: 4, cols: 12, ...}` lays out Cherry MX switches on a 19.05 mm
  grid with a diode per key and the row/column nets; add rotary encoders and a QMK-ready ATmega32U4 —
  the [macropad example](https://github.com/wellkilo/pcbsmith/blob/main/examples/macropad-32u4.yaml)
  is 74 lines of YAML.
* **Try it in the browser**: the [playground](https://wellkilo.github.io/pcbsmith/playground/) runs
  pcbsmith itself (Python in WebAssembly) — describe a board in plain English and an AI writes the
  spec: **bring a key from any provider** (Anthropic, OpenAI, Gemini, DeepSeek, OpenRouter, Qwen, Kimi,
  Doubao, Groq, Mistral, ... or a local Ollama / LM Studio) or **no key at all** (copy the prompt into
  any chatbot, paste its answer back); or paste a spec. See every part placed, **route it right there**
  (a grid router in the page — a preview; the CLI routes with Freerouting and checks with KiCad DRC) and
  download the KiCad board. Your key goes only to the provider you pick: no server, page memory unless
  you tick "remember", only this site's scripts in the page (Python runs in a worker that never sees the
  key) and a Content-Security-Policy that allows no other connections.
* **Manufacturable by default**: JLCPCB design rules — or **PCBWay, OSH Park or AISLER** with
  `board: {fab: oshpark}` (their limits drive the router, the KiCad DRC, mask colour, finish, BOM/CPL
  format and ordering steps) — edge connectors facing outwards, antenna keep-outs respected, fine-pitch
  (QFN 0.4 mm) nets auto-narrowed, tiny library drills fixed, readable silkscreen with every header pin
  labelled, BOM and pick-and-place files, JLCPCB's order number printed where you want it
  (`board: {order_number: true}`), live JLCPCB stock check and parts cost before you order.
* **Standard outputs**: a normal KiCad 10 project — schematic (with ERC and a PDF), linked PCB
  (DRC with schematic parity), Gerbers — that you can open, tweak and own. And the other way round:
  `pcbsmith import board.kicad_sch` turns a schematic you drew in KiCad into a spec to place and route.

## Quick start

**Without installing anything**: open the [playground](https://wellkilo.github.io/pcbsmith/playground/), pick
an example (or describe a board and let Claude write the spec), press *Place it*, then *Route it*:

<a href="https://wellkilo.github.io/pcbsmith/playground/"><img src="https://raw.githubusercontent.com/wellkilo/pcbsmith/main/docs/images/playground-routed.png" width="800" alt="The pcbsmith playground: the ESP32-C3 example placed and routed in the browser"></a>

**On your machine:**

```bash
pip install pcbsmith          # Python ≥ 3.10
pcbsmith setup                # downloads Freerouting; fetches KiCad libraries via Docker if KiCad isn't installed
pcbsmith init --example usb-c-led      # copies an example spec here (`--example` alone lists all 18)
pcbsmith build usb-c-led.yaml
```

Or with nothing but Docker (KiCad 10, Freerouting and pcbsmith in one image):

```bash
docker run --rm -v "$PWD:/work" --user "$(id -u):$(id -g)" ghcr.io/wellkilo/pcbsmith build my-board.yaml
```

Requirements: **KiCad 9/10** *or* **Docker** (pcbsmith then uses the official `kicad/kicad` image —
nothing else to install). Freerouting is downloaded automatically (no Java needed).

Or in CI — hardware as code, a fresh DRC-checked board on every push:

```yaml
# .github/workflows/pcb.yml
on: push
jobs:
  board:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: wellkilo/pcbsmith@v0.7.0        # KiCad 10 + Freerouting + pcbsmith 0.7.0 (Docker image)
        with: {spec: hardware/board.yaml}     # args: "--layers 4" etc.; outputs kept as an artifact
```

```text
$ pcbsmith build examples/esp32c3-weather.yaml
  • placing parts
  • routing with Freerouting
  • matching differential pair lengths
  • drawing the schematic and running ERC
  • running KiCad DRC (and filling zones)
  • exporting Gerbers, drill, BOM and CPL
  • rendering previews
  • writing the production review checklist
✅ esp32c3-weather: 49×36 mm, 21 parts, DRC 0 errors / 0 unconnected, ERC 0 errors, 407.3 mm track, 22 vias
   ✓ pair USB: 36.826/36.826 mm, skew 0 mm (max 0.5)
   kicad_pcb      build/esp32c3-weather/esp32c3-weather.kicad_pcb
   kicad_sch      build/esp32c3-weather/esp32c3-weather.kicad_sch
   schematic_pdf  build/esp32c3-weather/esp32c3-weather-schematic.pdf
   gerbers_zip    build/esp32c3-weather/esp32c3-weather-gerbers.zip
   bom            build/esp32c3-weather/esp32c3-weather-bom.csv
   cpl            build/esp32c3-weather/esp32c3-weather-cpl.csv
   step           build/esp32c3-weather/esp32c3-weather.step
   testpoints     build/esp32c3-weather/esp32c3-weather-testpoints.csv
   render_iso     build/esp32c3-weather/esp32c3-weather-iso.png
   review_html    build/esp32c3-weather/esp32c3-weather-review.html
   bringup        build/esp32c3-weather/esp32c3-weather-bringup.md
   scope          standard MCU board (ESP32-C3-WROOM-02-N4): the kind of board pcbsmith is made for
   review         21 items, 0 need attention -- not signed off: open build/esp32c3-weather/esp32c3-weather-review.html
```

<details><summary><b>Ordering at JLCPCB, step by step</b></summary>

1. `pcbsmith stock board.yaml -q 5` — every part in stock? (also prints the parts cost, and for a part that is
   short, in-stock stand-ins of the same value and package)
2. On jlcpcb.com → *Order now* → upload `build/<name>/<name>-gerbers.zip`. Size and layer count are
   read from it; pick the colour you set with `board.color` (green is the default and the cheapest).
3. For assembly: turn on *PCB Assembly*, upload `<name>-bom.csv` and `<name>-cpl.csv`. Parts with
   `dnp: true` (headers, switches, ...) are left out on purpose — you solder those.
4. Check the parts preview: rotations are corrected for JLCPCB's library, but a quick look before
   paying is good practice (the build report reminds you).

</details>

<details><summary><b>Ordering somewhere else: PCBWay, OSH Park, AISLER</b></summary>

Set `board: {fab: pcbway}` (or `oshpark`, `aisler`) — or `pcbsmith build board.yaml --fab oshpark` — and
the build follows that house's standard service: its narrowest track and spacing for the router, its
minimum via and annular ring (AISLER: 0.7/0.3 mm vias, 0.5 mm plated holes with a 0.3 mm ring), its
copper-to-edge clearance, KiCad's DRC checked against its limits, its solder mask and finish in the
renders (OSH Park: purple, ENIG), a BOM in PCBWay's template (parts without LCSC numbers included) and
the placement file only where the fab assembles. `report.md` ends with that fab's ordering steps.
The limits are taken from each fab's published capabilities (links in `src/pcbsmith/fabs.py`).

</details>

## From draft to production

pcbsmith's output is a draft that passed DRC and ERC — most of the drawing and wiring done, not a
reviewed design. Each build helps the person who signs it off:

<img src="https://raw.githubusercontent.com/wellkilo/pcbsmith/main/docs/images/review.png" width="800" alt="The production review pcbsmith writes for every board: scope check, polarity map and a checklist made for that board">

* **Is it a board for pcbsmith?** It is made for low-risk, standard boards: test jigs, adapter and sensor
  boards, MCU carriers (ESP32, RP2040, STM32, CH32), LED boards, keyboards. Every build checks
  (`scope` in the report) and says when a board needs an engineer's layout instead: mains or anything
  above 60 V (30–60 V: clearances), switching regulators above ~2 A and other power stages, high-speed buses
  (DDR, PCIe, MIPI, HDMI, USB 3, Ethernet), precision analog front ends, chip-down RF.
* **A checklist made for the board** — `build/<name>/<name>-review.html` (and `.md`): what to check in KiCad,
  with what pcbsmith found and measured — the power tree (source → regulator → rail, loads and capacitors),
  every pull-up/down and its value, the reset/enable/boot circuits, the distance from each power pin to
  its capacitor, each LED's current, each LDO's heat, the crystal's load capacitors, ESD and reverse-polarity
  protection at the connectors, the I2C addresses, how the firmware gets in (USB, UART, SWD, JTAG, ISP),
  the current the power copper carries, crystal and antenna areas, every polarised part,
  holes and connector positions, pin maps of parts that did not come from pcbsmith's checked library,
  LCSC-imported footprints and the parts to compare in the fab's SMT preview. Tick each item, then:

  ```bash
  pcbsmith signoff build/my-board --by "Ada Lovelace"   # all ticked + board unchanged → my-board-signoff.json
  pcbsmith signoff build/my-board --verify              # e.g. in CI, before ordering
  pcbsmith preflight build/my-board -q 5                # the last look: signed off, unchanged, DRC/ERC, fab files,
                                                        # parts in stock with matching packages, version pinned
  ```

  `pcbsmith check board.yaml --review` shows what needs attention from the placement alone, in a second.

  The sign-off belongs to one board: a fingerprint of its KiCad board and schematic. Rebuilding an unchanged
  spec keeps it; moving a part, a track or a value starts a fresh checklist — and `pcbsmith diff build/rev-a
  build/rev-b` lists exactly what changed (parts, values, positions, connections net by net, size, routing),
  so the second review can start there.
* **Fixed it in KiCad?** Reviews often end with a few edits in KiCad — a part nudged, a track widened. Rebuilding
  from the spec would place and route from scratch and lose them, so instead:

  ```bash
  pcbsmith fab build/my-board     # DRC/ERC, Gerbers, BOM/CPL, STEP and the review from the board as edited
  ```

  Nothing is placed or routed again and the board file is not touched. The new checklist starts with what was
  changed in KiCad (moved parts, new values, added parts, rerouted copper) — including the classic slip of a
  new value whose LCSC number still orders the old part.
* **Locked builds**: pin the version the board was reviewed with — in the spec (`pcbsmith: "0.7"`, another
  version refuses to build it), with pip (`pcbsmith==0.7.0`) or the whole toolchain by image digest — so an
  upgrade can never re-route a signed-off board. Keep the spec in git and let CI build it:

  ```yaml
  - uses: wellkilo/pcbsmith@v0.7.0          # the 0.7.0 image; `version: sha256:…` pins it bit for bit
    with: {spec: hardware/board.yaml, require-signoff: true}
  ```

  Every output (Gerbers, BOM, CPL, STEP, renders, review) is kept as a workflow artifact, and `report.json`
  records the toolchain: pcbsmith, the KiCad image digest, Freerouting's hash and the spec's hash.
* **Copper for the current, space for the voltage**: `currents: {VM: 2.4, MOTA1: 1.2}` sizes those tracks
  (IPC-2221, +10 °C: 1 A → 0.35 mm, 3 A → 1.4 mm), keeps them on the outer layers and narrows them only right at
  fine-pitch pads; where such a net changes layer, more vias go side by side (one 0.3 mm via carries ~0.9 A), and
  the review checks each path's width and vias. Nets above
  30 V — named like `VIN_48V`, or `voltages: {HV: 48}` — keep the IPC-2221B clearance around their copper (0.6 mm
  up to 150 V), enforced by KiCad's DRC.
* **Test pads for the fixture**: `test_points: {nets: [3V3, VBUS, GND, SDA], side: bottom}` puts a bare pad on each
  net (nothing to assemble, the silkscreen names the net) and writes `<name>-testpoints.csv` — positions for a
  pogo-pin / bed-of-nails test fixture; the review checks the 2.54 mm pogo spacing, the bring-up plan probes there.
  Then `pcbsmith jig build/my-board` writes the fixture's own spec — same outline, a spring probe under every test
  pad, alignment holes at the board's mounting holes, a header to the tester — ready to extend and build.
* **First boards**: order 5 and have 2 assembled, then bring them up with `<name>-bringup.md` — what to
  inspect, rail-to-GND resistance before power, a current-limited first power-up, the rail voltages and
  where to probe them, how to program it. `<name>-polarity.svg` marks every pin 1, cathode and +, and
  `<name>.step` goes to whoever designs the enclosure.
* **A case to print**: `pcbsmith case build/my-board --stl` measures every part from its KiCad 3D model and writes
  a parametric OpenSCAD enclosure — openings in the wall for the connectors at the edge (closed above them by tabs
  on the lid), screw standoffs at the mounting holes or posts where nothing is under the board, a lid that drops
  into a rebate in the walls with holes over the buttons and LEDs and slots over pin headers, and posts that hold
  the board down. Wall, clearances and holes are variables at the top of the file; `--stl` exports base and lid
  with OpenSCAD (local, or its Docker image).

  <img src="https://raw.githubusercontent.com/wellkilo/pcbsmith/main/docs/images/case.png" width="480" alt="The ESP32-C3 weather board in the case pcbsmith case wrote for it: the base with an opening for the USB-C connector, the lid lifted above it with holes over the buttons and the LED">

## Gallery

Every board below was generated from the spec in [`examples/`](https://github.com/wellkilo/pcbsmith/blob/main/examples) with `pcbsmith build`, no manual edits.
On the [website](https://wellkilo.github.io/pcbsmith/#examples) you can read each spec next to its board and
**spin the board in 3D**.

| | |
|---|---|
| <img src="https://raw.githubusercontent.com/wellkilo/pcbsmith/main/docs/images/macropad-32u4-iso.png" width="400"><br>**QMK macropad** — 9 Cherry MX keys with a diode each, EC11 knob, ATmega32U4 + USB-C | <img src="https://raw.githubusercontent.com/wellkilo/pcbsmith/main/docs/images/ortho-4x12-iso.png" width="400"><br>**48-key ortholinear keyboard** — 117 parts, 234×105 mm; the key matrix is a 6-line `matrix:` block |
| <img src="https://raw.githubusercontent.com/wellkilo/pcbsmith/main/docs/images/esp32s3-4layer-iso.png" width="400"><br>**ESP32-S3 on 4 layers** — solid GND plane, coupled 90 Ω USB pair, 58×38 mm | <img src="https://raw.githubusercontent.com/wellkilo/pcbsmith/main/docs/images/esp32s3-4layer-bottom.png" width="400"><br>**…and its back side** — module decoupling, EN pull-up and CC resistors on the bottom |
| <img src="https://raw.githubusercontent.com/wellkilo/pcbsmith/main/docs/images/ch340c-usb-uart-iso.png" width="400"><br>**CH340C USB-C to UART** — 32×21 mm, 13 parts, labelled header | <img src="https://raw.githubusercontent.com/wellkilo/pcbsmith/main/docs/images/heart-badge-iso.png" width="400"><br>**Heart badge** — the outline is SVG path data; 12 LEDs, CR2032 on the back |
| <img src="https://raw.githubusercontent.com/wellkilo/pcbsmith/main/docs/images/rp2040-minimal-iso.png" width="400"><br>**RP2040 minimal board** — QFN-56 + QSPI flash + crystal, 33 parts | <img src="https://raw.githubusercontent.com/wellkilo/pcbsmith/main/docs/images/ws2812-ring-iso.png" width="400"><br>**Round LED ring** — `shape: round` + a `cutouts:` hole, 12 WS2812B |
| <img src="https://raw.githubusercontent.com/wellkilo/pcbsmith/main/docs/images/max2-cpld-iso.png" width="400"><br>**MAX II CPLD** — a BGA-100 fanned out on 4 layers, an 8-bit bus matched in length | <img src="https://raw.githubusercontent.com/wellkilo/pcbsmith/main/docs/images/max2-cpld-bottom.png" width="400"><br>**…its back** — the dog-bone vias under the BGA, decoupling capacitors around them |
| <img src="https://raw.githubusercontent.com/wellkilo/pcbsmith/main/docs/images/esp32c3-weather-schematic.png" width="400"><br>**Generated schematic** (ESP32-C3 weather station), ERC clean | <img src="https://raw.githubusercontent.com/wellkilo/pcbsmith/main/docs/images/esp32c3-weather-top.png" width="400"><br>**Top view** — GND pour kept out from under the antenna, USB-C on the edge |

### Example builds

All examples are rebuilt in CI. Times are end-to-end (KiCad via Docker) on a busy shared machine,
including schematic, DRC, Gerbers and three high-quality renders.

| example | parts | board | vias | DRC / ERC | time | |
|---|---|---|---|---|---|---|
| [`ne555-blinker`](https://github.com/wellkilo/pcbsmith/blob/main/examples/ne555-blinker.yaml) | 9 | 22×14 mm | 4 | 0 / 0 errors | 42 s | classic 555 astable |
| [`ch32v003-blinky`](https://github.com/wellkilo/pcbsmith/blob/main/examples/ch32v003-blinky.yaml) | 7 | 20×20 mm | 3 | 0 / 0 errors | 35 s | RISC-V MCU, SOP-8 |
| [`usb-c-led`](https://github.com/wellkilo/pcbsmith/blob/main/examples/usb-c-led.yaml) | 9 | 40×26 mm | 4 | 0 / 0 errors | 43 s | USB-C sink, LDO, mounting holes |
| [`lipo-charger`](https://github.com/wellkilo/pcbsmith/blob/main/examples/lipo-charger.yaml) | 11 | 26×35 mm | 8 | 0 / 0 errors | 34 s | MCP73831 + JST-PH |
| [`ch340c-usb-uart`](https://github.com/wellkilo/pcbsmith/blob/main/examples/ch340c-usb-uart.yaml) | 13 | 32×21 mm | 8 | 0 / 0 errors | 59 s | USB pair length-matched |
| [`lcsc-import-demo`](https://github.com/wellkilo/pcbsmith/blob/main/examples/lcsc-import-demo.yaml) | 8 | 32×19 mm | 9 | 0 / 0 errors | 70 s | parts imported by LCSC number |
| [`ws2812-bar`](https://github.com/wellkilo/pcbsmith/blob/main/examples/ws2812-bar.yaml) | 19 | 76×16 mm | 17 | 0 / 0 errors | 46 s | 8 LEDs at fixed positions |
| [`ws2812-ring`](https://github.com/wellkilo/pcbsmith/blob/main/examples/ws2812-ring.yaml) | 26 | 50×50 mm | 26 | 0 / 0 errors | 45 s | **round board** with a centre hole, 12 LEDs |
| [`hex-led-tile`](https://github.com/wellkilo/pcbsmith/blob/main/examples/hex-led-tile.yaml) | 17 | 36.1×44 mm | 10 | 0 / 0 errors | 41 s | **hexagonal** `outline:`, tileable |
| [`heart-badge`](https://github.com/wellkilo/pcbsmith/blob/main/examples/heart-badge.yaml) | 26 | 56×50.3 mm | 6 | 0 / 0 errors | 66 s | **heart** drawn as SVG path data, CR2032 on the back |
| [`motor-driver`](https://github.com/wellkilo/pcbsmith/blob/main/examples/motor-driver.yaml) | 8 | 47×51 mm | 14 | 0 / 0 errors | 38 s | TB6612FNG, screw terminals, tracks and vias sized for 2.4 A / 1.2 A (`currents:`) |
| [`esp32c3-weather`](https://github.com/wellkilo/pcbsmith/blob/main/examples/esp32c3-weather.yaml) | 21 | 49×36 mm | 22 | 0 / 0 errors | 49 s | module + antenna keep-out, USB ESD protection, test pads on the back |
| [`stm32f103-usb`](https://github.com/wellkilo/pcbsmith/blob/main/examples/stm32f103-usb.yaml) | 24 | 35×30 mm | 16 | 0 / 0 errors | 69 s | LQFP-48, crystal, SWD |
| [`esp32s3-4layer`](https://github.com/wellkilo/pcbsmith/blob/main/examples/esp32s3-4layer.yaml) | 18 | 58×38 mm | 29 | 0 / 0 errors | 60 s | **4 layers**, parts on **both sides**, coupled 90 Ω USB pair |
| [`macropad-32u4`](https://github.com/wellkilo/pcbsmith/blob/main/examples/macropad-32u4.yaml) | 40 | 68×92 mm | 18 | 0 / 0 errors | 79 s | **QMK macropad**: 9 MX switches, EC11 knob, ATmega32U4 |
| [`ortho-4x12`](https://github.com/wellkilo/pcbsmith/blob/main/examples/ortho-4x12.yaml) | 117 | 234×105 mm | 38 | 0 / 0 errors | 4.6 min | **48-key ortholinear keyboard**: the matrix is 6 lines of `matrix:` |
| [`rp2040-minimal`](https://github.com/wellkilo/pcbsmith/blob/main/examples/rp2040-minimal.yaml) | 33 | 50×38 mm | 52 | 0 / 0 errors | 4.8 min | QFN-56, QSPI flash, two USB pairs |
| [`max2-cpld`](https://github.com/wellkilo/pcbsmith/blob/main/examples/max2-cpld.yaml) | 22 | 43×36 mm | 38 | 0 / 0 errors | 53 s | **BGA-100 fanned out** automatically, an 8-bit bus matched in length |

## Use it from your AI agent

**Claude Code plugin** — the skill and the MCP server in one step (the server runs with
[uv](https://docs.astral.sh/uv/): `uvx pcbsmith mcp`):

```text
/plugin install pcbsmith --marketplace wellkilo/pcbsmith
```

On Claude Code older than 2.1.275: `/plugin marketplace add wellkilo/pcbsmith`, then
`/plugin install pcbsmith@pcbsmith`. Then just ask: *"design me a USB-C powered ESP32-C3 board with a
BME280 sensor and two buttons"*.

**Claude Code skill only** — copy the skill (it drives the `pcbsmith` CLI):

```bash
mkdir -p ~/.claude/skills && cp -r skills/pcbsmith ~/.claude/skills/
```

**MCP server** (Claude Code, Claude Desktop, Cursor, Codex, ...):

```bash
claude mcp add pcbsmith -- pcbsmith mcp
```

Tools: `pcbsmith_spec_reference`, `pcbsmith_example`, `pcbsmith_import_schematic`, `pcbsmith_search_parts`, `pcbsmith_part_info`,
`pcbsmith_lcsc_lookup`, `pcbsmith_check`, `pcbsmith_build` (returns the report + a render),
`pcbsmith_stock` (live JLCPCB availability of the BOM), `pcbsmith_fab` (fab files and the review from a board
edited in KiCad), `pcbsmith_jig` (the spec of a board's pogo-pin test fixture), `pcbsmith_diff` (what changed
between two revisions), `pcbsmith_case` (a 3D-printable enclosure), `pcbsmith_preflight` (the last look before ordering).

**Any agent with a shell** — the CLI is the API: `pcbsmith schema`, `pcbsmith check spec.yaml --json`,
`pcbsmith build spec.yaml --json`.

**Docs for agents** — [`llms-full.txt`](https://wellkilo.github.io/pcbsmith/llms-full.txt) has the spec
format, every curated part with its pin names and a complete example in one file.

## The spec

```yaml
name: usb-c-led
board: {mounting_holes: m3}            # size optional: auto-sized, grows if routing fails

parts:
  J1: {part: usb-c-16p, edge: left}    # curated part, faces the board edge
  R1: {part: resistor, value: 5.1k, near: J1}
  R2: {part: resistor, value: 5.1k, near: J1}
  U1: {part: ams1117-3.3}
  C1: {part: capacitor, value: 10uF, near: U1.VIN}
  C2: {part: capacitor, value: 22uF, near: U1.VOUT}
  R3: {part: resistor, value: 1k}
  D1: {part: led, color: green}
  U2: {symbol: "Sensor:BME280", lcsc: C92489}   # or any KiCad symbol

nets:
  VBUS: [J1.VBUS, U1.VIN, C1.1]
  GND:  [J1.GND, J1.SHIELD, R1.2, R2.2, U1.GND, C1.2, C2.2, D1.K, U2.GND]
  CC1:  [J1.CC1, R1.1]
  CC2:  [J1.CC2, R2.1]
  3V3:  [U1.VOUT, C2.1, R3.1, U2.VDD, U2.VDDIO]
  LED:  [R3.2, D1.A]
```

Four layers, parts on the back and differential pairs are a few more keys
([`examples/esp32s3-4layer.yaml`](https://github.com/wellkilo/pcbsmith/blob/main/examples/esp32s3-4layer.yaml)):

```yaml
board: {layers: 4}                    # In1 = solid GND plane, In2 = signals + 3V3 pour (JLC04161H-7628)
parts:
  C3: {part: capacitor, value: 22uF, near: U1.3V3, side: bottom}   # on the back, under the module
diff_pairs:
  USB: {nets: [USB_DP, USB_DN], impedance: 90, max_skew: 0.15}    # sized for 90 Ω, length-matched
```

Keyboards, shapes and looks are a few lines too
([`examples/ortho-4x12.yaml`](https://github.com/wellkilo/pcbsmith/blob/main/examples/ortho-4x12.yaml),
[`examples/ws2812-ring.yaml`](https://github.com/wellkilo/pcbsmith/blob/main/examples/ws2812-ring.yaml)):

```yaml
board: {size: [234, 105], color: black, text: ORTHO 4x12 rev1}   # or shape: round, outline: [[x, y], ...] / badge.svg, cutouts: [...]
matrix:                               # 48 Cherry MX switches + 48 diodes + row/column nets
  rows: 4
  cols: 12
  at: [12.2, 36]                      # centre of the top-left key; 19.05 mm pitch
  row_pins: [U1.PF4, U1.PF5, U1.PF6, U1.PF7]
  col_pins: [U1.PB0, U1.PB1, U1.PB2, U1.PB3, U1.PB4, U1.PB5, U1.PB6, U1.PB7, U1.PD0, U1.PD1, U1.PD2, U1.PD3]
```

`pcbsmith schema` prints the full reference. In an editor, keys complete and mistakes are underlined as
you type: specs written by `pcbsmith init` start with
`# yaml-language-server: $schema=https://wellkilo.github.io/pcbsmith/schema.json` (VS Code with Red Hat's
YAML extension, JetBrains IDEs, Neovim). Mistakes come back as fixes, all at once — and a review
catches what ERC cannot:

```text
✗ unknown part 'ams1117'; did you mean: ams1117-5.0, ams1117-3.3
✗ nets.FB[0]: U2.+ is ambiguous on LM358 (several units share it); use one of: U2.+A, U2.+B
✗ R4 pad 1 (R4.1) is in two nets: 'SDA' and 'SCL' -- merge them into one net if they really are the same signal
! U1 (AMS1117-3.3): pin VIN is not connected to anything
! review: J1 USB-C: CC2 (net CC2) has no resistor to GND -- a power sink needs 5.1k from each CC pin to GND
! review: SDA has no pull-up resistor -- I2C needs one per line (4.7k to the I/O supply) unless a breakout on the bus already has them
! review: supply 3V3 feeds U2 but nothing supplies it -- connect a regulator output, a connector pin or a battery to 3V3
```

## Commands

| command | what it does |
|---|---|
| `pcbsmith build SPEC` | full pipeline → KiCad schematic + PCB, schematic PDF, Gerbers zip, BOM, CPL, STEP, renders, the review checklist and bring-up plan, `report.json`/`report.md` (`--layers 4` tries the same spec on four layers, `--effort fast` while iterating, `--case` adds the enclosure) |
| `pcbsmith fab BUILD_DIR` | after editing the board in KiCad: DRC/ERC, Gerbers, BOM, CPL, STEP, renders and the review from the board as it is — nothing placed or routed again; lists what changed in KiCad |
| `pcbsmith case BUILD_DIR` | a 3D-printable enclosure (OpenSCAD; `--stl` for base and lid) from the parts' KiCad 3D models: openings for edge connectors, standoffs, a lid with holes for buttons and LEDs |
| `pcbsmith jig BUILD_DIR` | the spec of a pogo-pin test fixture for a board with `test_points:` (probes under its pads, alignment holes, a header to the tester) |
| `pcbsmith preflight BUILD_DIR` | the last look before ordering, go / check / stop: signed off and unchanged, DRC/ERC, fab files, parts in stock with packages matching the footprints (live), version pinned, two-sided assembly |
| `pcbsmith diff OLD NEW` | what changed between two revisions (build folders or `.kicad_pcb`): parts added/removed/changed, moves, connections net by net, size, routing, DRC and review counts |
| `pcbsmith signoff BUILD_DIR --by NAME` | accept a reviewed board: every checklist item ticked and the board unchanged → `<name>-signoff.json` (`--verify` checks it, e.g. in CI) |
| `pcbsmith check SPEC` | validate + trial placement in < 1 s, no KiCad needed (`--svg preview.svg` draws it; `--watch` redraws it on every save, with a self-reloading preview page) |
| `pcbsmith import board.kicad_sch` | turn a schematic you drew in KiCad into a spec (parts, footprints, LCSC numbers, nets, `near:` hints for decoupling caps) — then let pcbsmith place and route it |
| `pcbsmith parts list / show / search` | curated parts, pin names, design notes, KiCad symbol search (`parts show Lib:Name` for any KiCad symbol) |
| `pcbsmith parts lcsc C2040` | live LCSC/JLCPCB lookup: model, package, basic/extended, stock |
| `pcbsmith parts import C2040` | import any LCSC part (footprint, pin names, 3D model); use it as `{lcsc: C2040}` |
| `pcbsmith stock SPEC -q 10` | live JLCPCB stock + basic/extended check of the whole BOM, the parts cost for 10 boards at today's prices and the extended-part fees; in-stock stand-ins for parts that are short, basic equivalents of extended resistors/capacitors, and a check that each part number's package matches its footprint |
| `pcbsmith footprints QUERY` | search KiCad footprints |
| `pcbsmith init` / `schema` / `doctor` / `setup` / `mcp` | starter spec (`init --example NAME` copies an example), format reference, environment check, setup, MCP server |

## How it works

* **Placement** — greedy constructive placement (edge parts → most-connected first) on a coarse-to-fine
  spiral search minimising weighted half-perimeter wire length, then improvement passes. `near:` hints
  pull decoupling capacitors to the right pin; edge connectors keep room for their pin labels. Auto-sized
  boards are shrunk to fit (both sides, then one side at a time, stopping at a wiring density the router
  can handle), then given routing slack.
* **Routing** — a Specctra DSN is generated straight from the placement (no KiCad scripting API), routed
  by [Freerouting](https://github.com/freerouting/freerouting), and the session is imported back and
  checked for copper clearance (a rare too-close track/via means the board is routed again). If an
  auto-sized board does not route completely — or makes no progress for minutes — it grows and retries.
* **Schematic** — parts are grouped into functional blocks (each IC with its decoupling caps, pull-ups,
  crystal and LEDs; or your own `block:` names) drawn with real KiCad symbols, power and ground symbols,
  net labels and no-connect flags; `kicad-cli` runs ERC and exports a PDF. Footprints are linked to their
  symbols, so DRC also checks schematic/PCB parity.
* **Layers & sides** — back-side parts are mirrored exactly the way KiCad flips a footprint, and placement
  keeps one occupancy map per side (through-hole parts block both). On 4 layers, In1 is a solid GND plane
  (every ground pin gets its own via), In2 carries signals plus a pour of the main supply; on 6 layers
  In1 and In4 are GND planes, so both outer layers have the same impedance. With `hdi`, Freerouting may
  use 0.1 mm laser microvias (outer layer to its plane) and buried vias, written as KiCad micro/buried vias
  with JLCPCB HDI rules.
* **Differential pairs** — before autorouting, each pair is routed as one "fat" trace on a 0.1 mm grid
  (A*, 45° moves), split into two parallel tracks with fan-ins to the pins, checked against all copper
  and handed to Freerouting as protected wiring. Placement leaves room in front of pair pins and turns
  parts so the pair can run straight (polarity included); ESD arrays are crossed flow-through. After
  routing, the shorter net gets serpentine bumps on the side away from its partner, and a `.kicad_dru`
  skew rule lets KiCad DRC verify the result.
* **Checking & outputs** — `kicad-cli` fills the copper pours, runs DRC with JLCPCB rules, plots Gerbers and
  drill files and renders 3D previews. BOM/CPL are written in JLCPCB's format with rotation corrections.

## How it compares

| | input | placement | routing | DRC'd fab files | headless |
|---|---|---|---|---|---|
| **pcbsmith** | YAML spec (agent-written) | ✅ auto, both sides | ✅ auto (Freerouting), 2/4/6 layers, coupled pairs | ✅ schematic + Gerbers + BOM + CPL | ✅ CLI / MCP / Docker |
| KiCad MCP servers | chat → GUI actions | manual / agent-driven | partial | via KiCad | needs KiCad running |
| atopile / tscircuit / SKiDL | code (own language) | manual in KiCad / own editor | manual / experimental | via KiCad | partial |
| text-to-schematic tools | prompt | — | — | schematic only | ✅ |

pcbsmith happily coexists with these: its output is a plain KiCad project.

## Limitations

Up to 6 layers. Coupled pair routing works joint by joint and falls back to length matching where the
pair cannot run side by side (no room, or the polarity flips between the ends); impedance numbers are
closed-form estimates — fine for USB 2.0, CAN, RS-485, LVDS at modest speeds, not for DDR, PCIe or RF
matching networks (order JLCPCB impedance control for guaranteed values). Outlines are rectangles,
circles or polygons with round, rectangular or polygonal cut-outs (no routed slots for
THT tabs). BGAs are fanned out down to the pitch the fab's smallest standard via fits between the balls
(1.0 mm; 0.8 mm on 4+ layers at JLCPCB) — finer BGAs need via-in-pad, which pcbsmith does not do. Autorouted boards
are a strong start, not a finished product: pcbsmith does not do safety (creepage, isolation), power-stage,
signal-integrity, precision-analog or RF layout — the scope check flags those boards, and every board should be
reviewed and signed off before it is ordered (see [From draft to production](#from-draft-to-production)).

## Roadmap

- [x] KiCad schematic generation from the spec (ERC + PDF + PCB parity)
- [x] nicer schematic layout (functional blocks, power symbols)
- [x] import any LCSC part (footprint + pin names + 3D model) by part number
- [x] 4-layer boards (solid GND plane, JLC04161H-7628 stackup) and bottom-side placement
- [x] differential pairs: impedance-sized width/gap, length matching, KiCad skew check
- [x] more curated parts and reference circuits (RP2040, STM32, CH32V, chargers, motor drivers)
- [x] coupled differential-pair routing (both nets side by side, not just length-matched)
- [x] 6-layer stackups, blind/buried (HDI) vias
- [x] web playground: paste a spec, get it placed in the browser
- [x] "describe it": Claude writes the spec in the playground and fixes what pcbsmith reports
- [x] every example board in interactive 3D on the website
- [x] keyboards: key switches on a 19.05 mm grid, rotary encoders, a QMK macropad example
- [x] parts cost at today's JLCPCB prices (`pcbsmith stock`)
- [x] any board shape: round, polygon, an SVG drawing, with cut-outs
- [x] design review for the mistakes ERC cannot see (CC resistors, decoupling, pull-ups, unfed rails...)
- [x] routing in the playground: a grid router that runs in the page (a preview next to Freerouting)
- [x] rules for more fabs: PCBWay, OSH Park and AISLER next to JLCPCB (`board.fab`)
- [x] BGA fan-out and length groups for parallel buses (SDRAM, RGB LCD)
- [x] production review: per-board checklist, scope check, `pcbsmith signoff`, bring-up plan, STEP, locked builds
- [x] fab files, checks and the review from a KiCad board you edited after the review (`pcbsmith fab`)
- [x] net currents in the spec (`currents: {VMOT: 3}`) sizing the copper, and high-voltage clearances (IPC-2221B)
- [x] test pads and a pogo-pin test fixture (`test_points:`, `pcbsmith jig`)
- [x] the review checks protection, LED currents, LDO heat, crystal load caps, I2C addresses and programming access
- [x] what changed between two revisions (`pcbsmith diff`), stand-ins for parts that are out of stock
- [x] a 3D-printable case from the parts' 3D models (`pcbsmith case`)

Contributions welcome — especially curated parts with verified LCSC numbers (see `src/pcbsmith/data/parts.yaml`).

## License

MIT. pcbsmith calls KiCad (GPL) and Freerouting (GPL) as separate programs; generated boards are yours.
