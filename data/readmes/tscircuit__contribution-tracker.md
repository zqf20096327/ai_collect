# contribution tracker

[contributions.tscircuit.com](https://contributions.tscircuit.com) ・ [tscircuit.com](https://tscircuit.com) ・ [Contribution Overviews](./contribution-overviews/) ・ [Changelogs](./changelogs/)

Generates weekly contribution overviews for tscircuit contributors. Check out all
the [contribution overviews here](./contribution-overviews/)
You can find AI-generated monthly changelogs in the [changelogs directory](./changelogs/)

- All PRs in the tscircuit org are scanned/summarized via an LLM
- The LLM classifies each Diff/PR as into a set of attributes for scoring
- All the PRs, summaries, and classifications are organized into charts and tables for [the website](https://contributions.tscircuit.com)

> Want to run locally? See the [Development Section](#development)

## Current Week

<!-- START_CURRENT_WEEK -->

# Contribution Overview 2026-11-24

The current week is shown below. There are 3 major sections:

- [Contributor Overview](#contributor-overview)
- [PRs by Repository](#prs-by-repository)
- [PRs by Contributor](#changes-by-contributor)
- [Scoring & Sponsorship Details](/docs/sponsorship-calculation-explanation.md)

## PRs by Repository

```mermaid
pie
    "tscircuit/circuit-to-svg" : 14
    "tscircuit/jlcsearch" : 1
    "tscircuit/tscircuit-desktop" : 7
    "tscircuit/circuit-json" : 6
    "tscircuit/circuit-json-util" : 2
    "tscircuit/motorcontrol" : 5
    "tscircuit/probe-robot-arm" : 1
    "tscircuit/devices.tscircuit.com" : 1
    "tscircuit/schematic-viewer" : 2
    "tscircuit/tscircuit" : 29
    "tscircuit/jscad-electronics" : 1
    "tscircuit/tscircuit.com" : 54
    "tscircuit/runframe" : 57
    "tscircuit/docs" : 2
    "tscircuit/kicad-to-circuit-json" : 11
    "tscircuit/tscircuit.com-landing" : 2
    "tscircuit/core" : 31
    "tscircuit/circuit-json-to-connectivity-map" : 4
    "tscircuit/tscircuit-autorouter" : 18
    "tscircuit/EEcircuit-engine" : 8
    "tscircuit/ngspice-spice-engine" : 6
    "tscircuit/bus-lanes-solver" : 10
    "tscircuit/circuit-json-to-spice" : 2
    "tscircuit/eval" : 40
    "tscircuit/cli" : 7
    "tscircuit/svg.tscircuit.com" : 16
    "tscircuit/signal-integrity-pipeline" : 25
    "tscircuit/compute-differential-pair-phase-skew" : 10
    "tscircuit/pcb-viewer" : 15
    "tscircuit/circuit-to-canvas" : 12
    "tscircuit/circuit-json-webgpu" : 12
    "tscircuit/tscircuit-pullrequest-deterministic-checks" : 7
    "tscircuit/schematic-trace-solver" : 9
    "tscircuit/test-github-automerge" : 2
    "tscircuit/circuit-json-to-kicad" : 3
    "tscircuit/circuit-json-to-footprinter" : 2
    "tscircuit/altiumts" : 6
    "tscircuit/easyeda-converter" : 1
    "tscircuit/circuit-json-to-gerber" : 2
    "tscircuit/high-density-b01" : 2
    "tscircuit/3d-viewer-placement-editor" : 5
    "tscircuit/3d-viewer" : 1
    "tscircuit/kicadts" : 2
    "tscircuit/altium-to-circuit-json" : 4
    "tscircuit/circuit-json-to-altium" : 12
    "tscircuit/high-density-repair03" : 1
    "tscircuit/contribution-tracker" : 1
```

## Contributor Overview

| Contributor | 🐳 Major | 🐙 Minor | 🐌 Tiny | Score | ⭐ |
|-------------|---------|---------|---------|-------|-----|
| [0hmX](#0hmX) | 19 | 32 | 48 | 153 | 👑👑 |
| [ShiboSoftwareDev](#ShiboSoftwareDev) | 10 | 12 | 31 | 77 | ⭐⭐⭐ |
| [imrishabh18](#imrishabh18) | 10 | 3 | 7 | 54 | ⭐⭐⭐ |
| [seveibar](#seveibar) | 4 | 6 | 15 | 41 | ⭐⭐ |
| [AnasSarkiz](#AnasSarkiz) | 6 | 2 | 4 | 33 | ⭐⭐ |
| [rushabhcodes](#rushabhcodes) | 0 | 5 | 25 | 23 | ⭐⭐ |
| [MustafaMulla29](#MustafaMulla29) | 1 | 3 | 10 | 21 | ⭐⭐ |
| [tscircuitbot](#tscircuitbot) | 0 | 0 | 207 | 12.5 | ⭐⭐ |
| [Abse2001](#Abse2001) | 2 | 0 | 1 | 10 | ⭐ |
| [mohan-bee](#mohan-bee) | 1 | 1 | 1 | 7 | ⭐ |
| [GokulPandi-M](#GokulPandi-M) | 0 | 1 | 1 | 3 |  |
| [tranhoangtu-it](#tranhoangtu-it) | 0 | 1 | 0 | 2 |  |
| [camdi2002](#camdi2002) | 0 | 1 | 0 | 2 |  |
| [hrithik18k](#hrithik18k) | 0 | 0 | 1 | 1 |  |

## Staff Pass Ratio (SPR)

| Contributor | Reviewed PRs | Rejections | Approvals | SPR |
|-------------|--------------|------------|-----------|-----|
| [0hmX](#0hmX) | 5 | 2 | 5 | 60.0% |
| [imrishabh18](#imrishabh18) | 5 | 1 | 6 | 80.0% |
| [ShiboSoftwareDev](#ShiboSoftwareDev) | 3 | 0 | 3 | 100.0% |
| [Abse2001](#Abse2001) | 2 | 0 | 2 | 100.0% |
| [mohan-bee](#mohan-bee) | 1 | 0 | 1 | 100.0% |
| [MustafaMulla29](#MustafaMulla29) | 1 | 1 | 0 | 0.0% |
| [tranhoangtu-it](#tranhoangtu-it) | 1 | 0 | 1 | 100.0% |

<details>
<summary>0hmX SPR PRs (5)</summary>

- [#1234](https://github.com/tscircuit/pcb-viewer/pull/1234) Add a differential pair phase skew toggle to PCBViewer
- [#1244](https://github.com/tscircuit/pcb-viewer/pull/1244) Regenerate phase skew fixtures with core 0.0.2483
- [#1051](https://github.com/tscircuit/circuit-json/pull/1051) Add pcb_differential_pair_phase_skew element
- [#5969](https://github.com/tscircuit/core/pull/5969) Save existing copper crossings as through-pad points
- [#5886](https://github.com/tscircuit/core/pull/5886) Wait for placement and footprints before rendering teardrops

</details>

<details>
<summary>imrishabh18 SPR PRs (5)</summary>

- [#4196](https://github.com/tscircuit/tscircuit-autorouter/pull/4196) Optimize autorouting DRC endpoint lookups and board-edge checks
- [#4192](https://github.com/tscircuit/tscircuit-autorouter/pull/4192) Respect board edges during Pipeline 9 B01 routing
- [#4191](https://github.com/tscircuit/tscircuit-autorouter/pull/4191) Complete Pipeline 9 regional repair before selecting validated routes
- [#4184](https://github.com/tscircuit/tscircuit-autorouter/pull/4184) Keep explicit-width trace pairs when routing a shared net
- [#31](https://github.com/tscircuit/high-density-b01/pull/31) Constrain B01 routing to physical board geometry

</details>

<details>
<summary>ShiboSoftwareDev SPR PRs (3)</summary>

- [#5844](https://github.com/tscircuit/core/pull/5844) Use source-owned connectivity to detect the NEMA8 TVS short
- [#5867](https://github.com/tscircuit/core/pull/5867) fix: warn when voltage overrides peakToPeakVoltage
- [#70](https://github.com/tscircuit/circuit-json-to-connectivity-map/pull/70) Preserve intended source nets when attaching PCB references

</details>

<details>
<summary>Abse2001 SPR PRs (2)</summary>

- [#5929](https://github.com/tscircuit/cli/pull/5929) Sign in to CircuitHub with OAuth and renew tokens automatically
- [#31](https://github.com/tscircuit/tscircuit-desktop/pull/31) Add CircuitHub OAuth sign-in and quotes to desktop and web

</details>

<details>
<summary>mohan-bee SPR PRs (1)</summary>

- [#5939](https://github.com/tscircuit/core/pull/5939) Correct internal via directions when reversing PCB routes

</details>

<details>
<summary>MustafaMulla29 SPR PRs (1)</summary>

- [#42](https://github.com/tscircuit/tscircuit-desktop/pull/42) Ship KiCad symbol text placement and unit letters in Desktop

</details>

<details>
<summary>tranhoangtu-it SPR PRs (1)</summary>

- [#5944](https://github.com/tscircuit/cli/pull/5944) fix(build): preserve board design rules in generated .kicad_pro (#4716)

</details>

> Note: AI evaluates PRs and assigns 1-3 star ratings automatically. 4 and 5 star ratings require manual staff review.

## Review Table

[reviews-received-hover]: ## "Number of reviews received for PRs for this contributor"
[approvals-received-hover]: ## "Number of approvals received for PRs this contributor authored"
[rejections-received-hover]: ## "Number of rejections received for PRs this contributor authored"
[prs-opened-hover]: ## "Number of PRs opened by this contributor"
[issues-created-hover]: ## "Number of issues created by this contributor"

| Contributor | Reviews Received | Approvals Received | Rejections Received | Approvals | Rejections Given | PRs Opened | PRs Merged | Issues Created |
|---|---|---|---|---|---|---|---|---|
| [0hmX](#0hmX) | 43 | 13 | 0 | 22 | 0 | 156 | 102 | 0 |
| [5ym](#5ym) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| [Abse2001](#Abse2001) | 3 | 3 | 0 | 4 | 0 | 22 | 3 | 0 |
| [AJ0070](#AJ0070) | 1 | 0 | 1 | 0 | 0 | 8 | 0 | 0 |
| [AnasSarkiz](#AnasSarkiz) | 9 | 9 | 0 | 2 | 0 | 19 | 12 | 0 |
| [ashtygn](#ashtygn) | 0 | 0 | 0 | 0 | 0 | 4 | 0 | 0 |
| [bhatipoglu](#bhatipoglu) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| [Burapa-J](#Burapa-J) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| [camdi2002](#camdi2002) | 0 | 0 | 0 | 0 | 0 | 835 | 1 | 0 |
| [danielneuron](#danielneuron) | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| [devbox-zero-ops](#devbox-zero-ops) | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| [draarivpatel-ui](#draarivpatel-ui) | 147 | 0 | 0 | 0 | 0 | 147 | 0 | 0 |
| [Dynamite2003](#Dynamite2003) | 4 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| [frds3445](#frds3445) | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| [GokulPandi-M](#GokulPandi-M) | 5 | 3 | 2 | 0 | 0 | 4 | 2 | 0 |
| [Harshit-149](#Harshit-149) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| [houzhongyu](#houzhongyu) | 1 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| [hrithik18k](#hrithik18k) | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 |
| [huyvv533](#huyvv533) | 0 | 0 | 0 | 0 | 0 | 8 | 0 | 0 |
| [iisswwhh](#iisswwhh) | 0 | 0 | 0 | 0 | 0 | 5 | 0 | 0 |
| [imrishabh18](#imrishabh18) | 8 | 7 | 0 | 18 | 3 | 29 | 20 | 0 |
| [kheproct43-ui](#kheproct43-ui) | 0 | 0 | 0 | 0 | 0 | 15 | 0 | 0 |
| [KrishnaX12](#KrishnaX12) | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| [lazarusneonlab-tech](#lazarusneonlab-tech) | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| [LeVietXuanKG](#LeVietXuanKG) | 0 | 0 | 0 | 0 | 0 | 7 | 0 | 0 |
| [LFC1Poker](#LFC1Poker) | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| [mikihirokami-maker](#mikihirokami-maker) | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| [MoAccelerator](#MoAccelerator) | 0 | 0 | 0 | 0 | 0 | 27 | 0 | 0 |
| [mohan-bee](#mohan-bee) | 3 | 2 | 0 | 0 | 0 | 10 | 3 | 0 |
| [MustafaMulla29](#MustafaMulla29) | 14 | 4 | 1 | 9 | 1 | 24 | 14 | 0 |
| [nanemones](#nanemones) | 0 | 0 | 0 | 0 | 0 | 9 | 0 | 0 |
| [NavaneethKSD](#NavaneethKSD) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| [ngocsontran208-cyber](#ngocsontran208-cyber) | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| [RainyMarks](#RainyMarks) | 0 | 0 | 0 | 0 | 0 | 5 | 0 | 0 |
| [rushabhcodes](#rushabhcodes) | 32 | 18 | 1 | 3 | 0 | 59 | 30 | 0 |
| [seveibar](#seveibar) | 2 | 0 | 0 | 19 | 1 | 41 | 25 | 0 |
| [ShiboSoftwareDev](#ShiboSoftwareDev) | 28 | 27 | 0 | 10 | 0 | 193 | 53 | 0 |
| [siribi007-del](#siribi007-del) | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| [sqa2022](#sqa2022) | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| [tranhoangtu-it](#tranhoangtu-it) | 4 | 1 | 0 | 0 | 0 | 12 | 1 | 0 |
| [tscircuitbot](#tscircuitbot) | 0 | 0 | 0 | 0 | 0 | 246 | 207 | 0 |
| [Uri3lArchangel](#Uri3lArchangel) | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| [wcy-wcy1](#wcy-wcy1) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| [wenayy](#wenayy) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| [yaoyanweb](#yaoyanweb) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| [z99wE](#z99wE) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| [zhitongblog](#zhitongblog) | 0 | 0 | 0 | 0 | 0 | 4 | 0 | 0 |
| [zk16k123-svg](#zk16k123-svg) | 0 | 0 | 0 | 0 | 0 | 8 | 0 | 0 |

## Changes by Repository

### [tscircuit/circuit-to-svg](https://github.com/tscircuit/circuit-to-svg)

| PR # | Impact | Rating | Contributor | Description |
|------|--------|--------|-------------|-------------|
| [#1008](https://github.com/tscircuit/circuit-to-svg/pull/1008) | 🐳 Major | ⭐⭐⭐ | seveibar | The Arduino Uno USB interface has seven global labels on adjacent ATmega16U2 pins. Their wire anchors are correct, but the default label frame overlaps the next row. The schematic also marks the oscillator resistor R1 do not populate. These two details are from the full Arduino Uno root sheet. Each row compares KiCads native SVG plot, the released tscircuit rendering, and the combined importer and renderer changes. !KiCad, previous tscircuit render, and fixed tscircuit render of R1 and the seven labels on U3(https:github.comuser-attachmentsassets80102232-da79-47f9-a824-16d22f29f254) Use each labels explicit font size for its text, outline, stroke and bounds, including rotated labels. Labels with no size keep the existing dimensions. Draw a red X over unpopulated schematic components and dim the symbol underneath. Schematic-only designs use their own DNP flag. When that flag is absent, a linked PCB component can supply the placement status. The snapshot uses the resistor, crystal and microcontroller from the Uno importer fixture(https:github.comtscircuitkicad-to-circuit-jsonpull335). The regression measures the gap between all seven outlines, including their strokes, and checks that only R1 receives the cross. It also exercises physical units, all four label orientations, PCB fallback and a symbol with an offset origin.  Before  After   ---  ---   !U3 labels and R1 before(https:raw.githubusercontent.comtscircuitcircuit-to-svgc8fd2cce74dbeb0f86096c1ed68d7fbcc16bc959testssch__snapshots__arduino-uno-label-size-and-dnp.snap.svg)  !U3 labels and R1 after(https:raw.githubusercontent.comtscircuitcircuit-to-svg0b053a111e4b2b6e9e3b3ad553af4f368fb59460testssch__snapshots__arduino-uno-label-size-and-dnp.snap.svg)  Verified locally with all 127 schematic tests, TypeScript and the package build. The linked schema(https:github.comtscircuitcircuit-jsonpull1065) and unit conversion(https:github.comtscircuitcircuit-json-utilpull333) previews are pinned by commit for cross-repository testing. |
| [#987](https://github.com/tscircuit/circuit-to-svg/pull/987) | 🐙 Minor | ⭐⭐ | ShiboSoftwareDev | Fixes argument overflow when rendering large simulation graphs by calculating min and max values in a loop instead of using spread syntax with Math.min and Math.max. |
| [#1001](https://github.com/tscircuit/circuit-to-svg/pull/1001) | 🐙 Minor | ⭐⭐ | 0hmX | Scale phase-skew colors from white to blue or red using the pairs source_bus.max_length_skew. Use 2 mm when the bus or limit is missing. Split segments at the limit so the color stays saturated beyond it. A zero limit gives every nonzero skew full color. |
| [#984](https://github.com/tscircuit/circuit-to-svg/pull/984) | 🐙 Minor | ⭐⭐ | 0hmX | Fixes rendering issues with phase skew fades in SVG by adjusting stroke widths and gradient handling for differential pairs. |
| [#983](https://github.com/tscircuit/circuit-to-svg/pull/983) | 🐙 Minor | ⭐⭐ | 0hmX | Reproduces the phase skew fade seams in SVG rendering to match the KiCad reference, ensuring accurate visual representation of circuit elements. |

<details>
<summary>🐌 Tiny Contributions (9)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#986](https://github.com/tscircuit/circuit-to-svg/pull/986) | 🐌 Tiny | ShiboSoftwareDev | Reproduces the NodeV8 failure when rendering a saved waveform with 200,001 samples, asserting the current failure without changing production code. |
| [#990](https://github.com/tscircuit/circuit-to-svg/pull/990) | 🐌 Tiny | 0hmX | Bump tscircuit to 0.0.3295, which depends on core 0.0.2483 with the phase skew continuity fix |
| [#989](https://github.com/tscircuit/circuit-to-svg/pull/989) | 🐌 Tiny | 0hmX | Bumps tscircuitcore to version 0.0.2483 to fix phase skew continuity issues in circuit rendering, eliminating skew jumps at touching segments. |
| [#975](https://github.com/tscircuit/circuit-to-svg/pull/975) | 🐌 Tiny | 0hmX | Adds functionality to visualize differential pair phase skew in PCB SVGs by coloring skew segments based on their phase relationship, enhancing the representation of signal integrity in PCB designs. |
| [#972](https://github.com/tscircuit/circuit-to-svg/pull/972) | 🐌 Tiny | 0hmX | Update the development dependency to 0.0.562 so the renderer can use the published phase skew element types. |
| [#969](https://github.com/tscircuit/circuit-to-svg/pull/969) | 🐌 Tiny | 0hmX | Removes the differential pair phase skew overlay (showDifferentialPairPhaseSkew, phaseSkewColors) along with its dependency on circuit-json-to-differential-pair-phase-skew. |
| [#973](https://github.com/tscircuit/circuit-to-svg/pull/973) | 🐌 Tiny | 0hmX | Updates the fixture toolchain to tscircuit 0.0.3293, allowing for proper rendering of routed vias with specified dimensions and revised clearance messages. |
| [#970](https://github.com/tscircuit/circuit-to-svg/pull/970) | 🐌 Tiny | 0hmX | Removes the tscircuit-phase-skew-fixtures dev dependency, which was only used for phase skew tests that are being deleted in a separate PR. |
| [#974](https://github.com/tscircuit/circuit-to-svg/pull/974) | 🐌 Tiny | 0hmX | Adds core 0.0.2478 as a development dependency to enable the TSX fixtures to produce stored phase skew segments. |

</details>

### [tscircuit/jlcsearch](https://github.com/tscircuit/jlcsearch)

| PR # | Impact | Rating | Contributor | Description |
|------|--------|--------|-------------|-------------|
| [#667](https://github.com/tscircuit/jlcsearch/pull/667) | 🐳 Major | ⭐⭐⭐ | seveibar | Adds manufacturer filtering to the microcontroller list, allowing users to filter results based on manufacturer names from the catalog. |

### [tscircuit/tscircuit-desktop](https://github.com/tscircuit/tscircuit-desktop)

| PR # | Impact | Rating | Contributor | Description |
|------|--------|--------|-------------|-------------|
| [#39](https://github.com/tscircuit/tscircuit-desktop/pull/39) | 🐳 Major | ⭐⭐⭐ | seveibar | Desktop can now open Altium boards, schematic sheets, and projects from the File menu, command palette, or Files panel. Open a .PcbDoc or .SchDoc to preview it as Circuit JSON. The PCB and Schematic tabs follow the projects document references across names and folders. If several sheets match, the tab opens the project list. Same-named companions also work without a project file. Open a .PrjPcb to choose from the projects boards and sheets, including documents in subfolders. Chat targets the selected native file. ASCII files keep their original source and refresh after edits. Compound-binary files open for viewing. Editing one requires an ASCII copy. |
| [#38](https://github.com/tscircuit/tscircuit-desktop/pull/38) | 🐳 Major | ⭐⭐⭐ | seveibar | Desktop can now open a native KiCad design from its File menu, command palette, or workspace file tree. The file opens beside a chat that can edit the original design in its folder. The viewer converts boards, schematics, footprints, symbol libraries, and paired project files to Circuit JSON in a local worker. Source shows the original KiCad text. The preview refreshes after agent changes or when the app regains focus. The Schematic tab opens the associated native schematic from a KiCad board or project. Desktop first checks for a same-named schematic in the folder, then for the root sheet identified by the boards footprint paths. The PCB tab returns to the board, and the active filename follows the selection in both Source and chat. I opened the Arduino Uno PCB through the macOS file picker and verified its traces, pads, and silkscreen in the PCB viewer. Tests cover each native format, switching chat targets, refresh after an edit, and error recovery. A signed-in Codex turn changed the boards revision text from RevC to RevD. The native file differed by exactly one byte, KiCad 10.0.3 exported it successfully, and conversion retained the updated label on bottom copper.  Native KiCad source  PCB preview   ---  ---   !KiCad board source(https:github.comuser-attachmentsassets9a232865-f21e-4c43-80e7-339b9c9a7966)  !Rendered Arduino Uno PCB(https:github.comuser-attachmentsassets67cfab51-c1ce-4274-9bd0-e6a94ed59f42)   PCB with its Schematic tab  Opened native schematic   ---  ---   !PCB with linked schematic(https:github.comuser-attachmentsassets427e65c4-fd3b-4de0-b5c2-72703ace0e88)  !Native Arduino Uno schematic(https:github.comuser-attachmentsassetsb7b9da9c-9728-41d4-ab3f-f15fb2cec09a)  Implemented with GPT-6 in Codex. |
| [#35](https://github.com/tscircuit/tscircuit-desktop/pull/35) | 🐳 Major | ⭐⭐⭐ | ShiboSoftwareDev | Fixes the issue where saved Circuit JSON files opened as text instead of displaying the schematic and simulation view in the circuit viewer. |
| [#31](https://github.com/tscircuit/tscircuit-desktop/pull/31) | 🐳 Major | ⭐⭐⭐ | Abse2001 | Add CircuitHub OAuth sign-in and manufacturing quotes for completed boards in desktop and browser previews. CircuitHub opens in its own app tab with account settings, named projects, a comparison table and project-local quote history. |

<details>
<summary>🐌 Tiny Contributions (3)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#41](https://github.com/tscircuit/tscircuit-desktop/pull/41) | 🐌 Tiny | seveibar | Updates the native KiCad worker to kicad-to-circuit-json 0.0.155 with circuit-json 0.0.564 and circuit-json-util 0.0.137, ensuring proper rendering of global-label font size and do-not-populate flags in standalone schematics. |
| [#36](https://github.com/tscircuit/tscircuit-desktop/pull/36) | 🐌 Tiny | ShiboSoftwareDev | Moves Desktop-owned tests into a dedicated directory, separating them from production source code, while updating imports and CI commands accordingly. |
| [#34](https://github.com/tscircuit/tscircuit-desktop/pull/34) | 🐌 Tiny | ShiboSoftwareDev | Reproduces the issue where completed simulation results cannot be opened after a report edit invalidates the source reuse. |

</details>

### [tscircuit/circuit-json](https://github.com/tscircuit/circuit-json)

| PR # | Impact | Rating | Contributor | Description |
|------|--------|--------|-------------|-------------|
| [#1051](https://github.com/tscircuit/circuit-json/pull/1051) | 🐳 Major | ⭐⭐⭐ | 0hmX | Adds pcb_differential_pair_phase_skew element to store phase skew along routed differential pairs for accurate rendering in KiCad. |
| [#1065](https://github.com/tscircuit/circuit-json/pull/1065) | 🐙 Minor | ⭐⭐ | seveibar | Adds optional font size to schematic net labels and a do-not-place flag for schematic components, preserving important KiCad data when importing. |

<details>
<summary>🐌 Tiny Contributions (4)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#1069](https://github.com/tscircuit/circuit-json/pull/1069) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#1066](https://github.com/tscircuit/circuit-json/pull/1066) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#1053](https://github.com/tscircuit/circuit-json/pull/1053) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#1068](https://github.com/tscircuit/circuit-json/pull/1068) | 🐌 Tiny | Abse2001 | Adds an optional corner_radius to pcb_solder_paste with shape: rect and shape: rotated_rect. |

</details>

### [tscircuit/circuit-json-util](https://github.com/tscircuit/circuit-json-util)

| PR # | Impact | Rating | Contributor | Description |
|------|--------|--------|-------------|-------------|
| [#333](https://github.com/tscircuit/circuit-json-util/pull/333) | 🐙 Minor | ⭐⭐ | seveibar | Adds functionality to scale net label font sizes with schematic units and bounds, improving the rendering of net labels in KiCad imports. |
| [#326](https://github.com/tscircuit/circuit-json-util/pull/326) | 🐙 Minor | ⭐⭐ | seveibar | Indexes differential-pair measurements and samples phase skew on picked copper, allowing renderers to iterate this index and enabling interactive viewers to query signed differences in millimeters at the nearest picked trace on the active copper layer. |

### [tscircuit/motorcontrol](https://github.com/tscircuit/motorcontrol)

| PR # | Impact | Rating | Contributor | Description |
|------|--------|--------|-------------|-------------|
| [#59](https://github.com/tscircuit/motorcontrol/pull/59) | 🐙 Minor | ⭐⭐ | seveibar | Removes the quarter-turn prompt from the landing page, guided setup, and both downloadable NEMA17 manuals, replacing it with a short 20-step move at existing speed. |

<details>
<summary>🐌 Tiny Contributions (4)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#64](https://github.com/tscircuit/motorcontrol/pull/64) | 🐌 Tiny | seveibar | Remove the v4 enclosure for PCB v1.0.57 from the Assets page and the published catalog. This retires the STEP and STL downloads for the plain cover, sticker-pocket cover, and bottom housing. The mechanical README links to the archived exports alongside the original CadQuery source and fit notes. The v1.0.58 flat-top enclosure keeps its cover and spacer downloads. Its listing now also links to the single-label and 60-up PDFs. A redirect preserves existing links to the shared label artwork. Verified the TypeScript checks, a reproducible build of the static assets and dashboard CSS, all 52 Python tests, the native host tests, and the JavaScript dashboard tests. On the Assets preview, all six retired CAD URLs and their catalog return 404. The current flat-top cover and tray both open in the 3D viewer. The shared label files download correctly from their new URLs and the old label links redirect there. |
| [#58](https://github.com/tscircuit/motorcontrol/pull/58) | 🐌 Tiny | seveibar | Follow-up to 57. The LEDs sit about 5.4 mm below the roof, so the top holes only show them from nearly straight above. This adds a notch in the side wall beside each LED so they are visible from the side too. Not printed or test-fitted yet. |
| [#57](https://github.com/tscircuit/motorcontrol/pull/57) | 🐌 Tiny | seveibar | Adds a printable spacer tray and cover for the RP2040 motor-controller PCB v1.0.58 to the Assets page. Nothing has been printed or test-fitted yet. |
| [#61](https://github.com/tscircuit/motorcontrol/pull/61) | 🐌 Tiny | seveibar | Adds a two-piece rear enclosure for the NEMA23 controller marked REV N  PROTOTYPE, v1.4.27. The 56 mm scalloped PCB uses four 4 mm holes on a 50  32 mm rear pattern. The spring clamp and both USB-C ports are accessible with the cover installed. PCB design(https:tscircuit.comimrishabh18nema-23-stepper-controller?version1.4.27pcb) The R2 cover has a continuous 1.8 mm roof over the driver and buzzer and pairs with the R1 tray. The Motorcontrol Assets page includes a print-oriented 3MF with both parts, plus individual STEP and STL downloads and rotatable previews. The CAD source includes the release-specific component envelopes, fastener stack and assembly notes. Mounting and print guide(https:github.comtscircuitmotorcontroltree6ee5f9df746d5c56fac4f6b3d0d1657d905501a8mechanicalnema23-enclosure) !Assembled and exploded views of the enclosure on the NEMA23 motor(https:raw.githubusercontent.comtscircuitmotorcontrol6ee5f9df746d5c56fac4f6b3d0d1657d905501a8docsnema23-enclosureassembly.webp)  Verification Checked the PCB outline, 135 component envelopes, solder tails, screw bores, terminal service access and both USB plug paths. Minimum nominal gap is 0.70 mm at the terminal. The bulk capacitor has 3.0 mm of roof clearance. Reimported both STEP solids and checked that each STL is a single watertight body. The two 3MF objects match the oriented STL meshes vertex for vertex. Bambu Studio sliced the published 3MF with supports off at 0.20 mm on the X1 Carbon PETG HF profile. Estimate for both parts is 40 minutes and 22 g. Ran the asset type checks, static build and Python tests, and opened both WebGL previews at desktop and mobile widths. This is an R2 fit-test assembly. The motors screw engagement, printed fit and temperatures under load need a bench check. |

</details>

### [tscircuit/probe-robot-arm](https://github.com/tscircuit/probe-robot-arm)

| PR # | Impact | Rating | Contributor | Description |
|------|--------|--------|-------------|-------------|
| [#1](https://github.com/tscircuit/probe-robot-arm/pull/1) | 🐙 Minor | ⭐⭐ | seveibar | Rigid Base 3 Adds a compact version of the cylindrical flying-probe arm. Its internal ring and deck are each single-piece, 244 mm diameter prints. The centered parts leave 6 mm on each side of a P2S bed. The 216T ring works with the module-1 12T pinion at 102 mm center distance for an 18:1 reduction. The fixed base relocates the motor and four rollers. The 244 mm square stand, reduced cage footprint and ten mounting positions match the deck. The one-piece cage is 324 mm tall and needs a taller printer.  Checks Sliced both plates of the editable Bambu Studio project with the P2S 0.4 mm preset, a 0.20 mm layer height, Generic PETG and a 3 mm outer brim. Verified solid, bed-oriented STL meshes, the six ring bolt interfaces, ten cage feet and full linear travel. Checked 65 gear phases, nine linear poses, 24 base angles and ten service explosion stages. Loaded all five site views and checked the compact assembly, gearing, navigation and mobile layout in Chromium. Rigid Base 2s rebuilt cage volume also matches its published CAD. Physical printing and testing are pending. |

### [tscircuit/devices.tscircuit.com](https://github.com/tscircuit/devices.tscircuit.com)

| PR # | Impact | Rating | Contributor | Description |
|------|--------|--------|-------------|-------------|
| [#4](https://github.com/tscircuit/devices.tscircuit.com/pull/4) | 🐙 Minor | ⭐⭐ | seveibar | Updates the limit-switch mounting drawing to use released CAD geometry, correcting the model height and ensuring consistent rendering across sheets. |

### [tscircuit/schematic-viewer](https://github.com/tscircuit/schematic-viewer)


<details>
<summary>🐌 Tiny Contributions (2)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#332](https://github.com/tscircuit/schematic-viewer/pull/332) | 🐌 Tiny | seveibar | Updates the schematic viewer to use the KiCad label size and DNP renderer, marking unpopulated components with a red cross and updating dependencies for schema and unit conversion. |
| [#328](https://github.com/tscircuit/schematic-viewer/pull/328) | 🐌 Tiny | ShiboSoftwareDev | Update schematic-viewers exact circuit-to-svg dependency from 0.0.445 to the published 0.0.469 release containing the large-waveform fix. Also align circuit-json to 0.0.562 and tscircuitcircuit-json-util to 0.0.135. |

</details>

### [tscircuit/tscircuit](https://github.com/tscircuit/tscircuit)


<details>
<summary>🐌 Tiny Contributions (29)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#6655](https://github.com/tscircuit/tscircuit/pull/6655) | 🐌 Tiny | seveibar | A native KiCad schematic opened with tscircuit now keeps its label sizes and shows a cross on do-not-populate symbols. |
| [#6637](https://github.com/tscircuit/tscircuit/pull/6637) | 🐌 Tiny | ShiboSoftwareDev | Updates core and eval dependencies to newer versions and excludes a specific helper from synchronization to resolve dependency issues. |
| [#6653](https://github.com/tscircuit/tscircuit/pull/6653) | 🐌 Tiny | 0hmX | Updates the circuit-to-svg dependency from version 0.0.463 to 0.0.472 to expose the PCB renderer that draws stored differential pair phase skew. |
| [#6663](https://github.com/tscircuit/tscircuit/pull/6663) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6661](https://github.com/tscircuit/tscircuit/pull/6661) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6660](https://github.com/tscircuit/tscircuit/pull/6660) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcli package from version 0.1.2491 to 0.1.2492 |
| [#6659](https://github.com/tscircuit/tscircuit/pull/6659) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6658](https://github.com/tscircuit/tscircuit/pull/6658) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6656](https://github.com/tscircuit/tscircuit/pull/6656) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6649](https://github.com/tscircuit/tscircuit/pull/6649) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcli package to version 0.1.2490 in package.json |
| [#6647](https://github.com/tscircuit/tscircuit/pull/6647) | 🐌 Tiny | tscircuitbot | Updates the versions of several dependencies in the package.json file. |
| [#6639](https://github.com/tscircuit/tscircuit/pull/6639) | 🐌 Tiny | tscircuitbot | Updates the versions of tscircuitcore from 0.0.2480 to 0.0.2483, tscircuitrunframe from 0.0.3338 to 0.0.3344, and circuit-json-to-spice from 0.0.50 to 0.0.51, ensuring compatibility with the schematic-viewer and other dependencies. |
| [#6654](https://github.com/tscircuit/tscircuit/pull/6654) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6652](https://github.com/tscircuit/tscircuit/pull/6652) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6651](https://github.com/tscircuit/tscircuit/pull/6651) | 🐌 Tiny | tscircuitbot | Updates various package dependencies to their latest versions in package.json |
| [#6648](https://github.com/tscircuit/tscircuit/pull/6648) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6646](https://github.com/tscircuit/tscircuit/pull/6646) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6645](https://github.com/tscircuit/tscircuit/pull/6645) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6644](https://github.com/tscircuit/tscircuit/pull/6644) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6643](https://github.com/tscircuit/tscircuit/pull/6643) | 🐌 Tiny | tscircuitbot | Updates the version of the tscircuiteval and tscircuitrunframe packages in package.json |
| [#6642](https://github.com/tscircuit/tscircuit/pull/6642) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6641](https://github.com/tscircuit/tscircuit/pull/6641) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6640](https://github.com/tscircuit/tscircuit/pull/6640) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.3294 to 0.0.3295 in package.json |
| [#6638](https://github.com/tscircuit/tscircuit/pull/6638) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6631](https://github.com/tscircuit/tscircuit/pull/6631) | 🐌 Tiny | tscircuitbot | Bumps tscircuitcore from 0.0.2473 to 0.0.2475 and updates tscircuitrunframe from 0.0.3333 to 0.0.3334, ensuring all package versions are verified and CI gates are met. |
| [#6636](https://github.com/tscircuit/tscircuit/pull/6636) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6635](https://github.com/tscircuit/tscircuit/pull/6635) | 🐌 Tiny | tscircuitbot | Updates the versions of tscircuitcore and tscircuiteval packages, and synchronizes the ngspice-spice-engine version. |
| [#6632](https://github.com/tscircuit/tscircuit/pull/6632) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6662](https://github.com/tscircuit/tscircuit/pull/6662) | 🐌 Tiny | MustafaMulla29 | Updates KiCad symbol text placement and unit letters in tscircuit to align with KiCads rendering, specifically for multi-unit parts. |

</details>

### [tscircuit/jscad-electronics](https://github.com/tscircuit/jscad-electronics)


<details>
<summary>🐌 Tiny Contributions (1)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#519](https://github.com/tscircuit/jscad-electronics/pull/519) | 🐌 Tiny | seveibar | Implements five vendor-neutral mechanical dimensions for USB-C connectors, enhancing the rendering of the shell, cavity, and tongue based on specified measurements. |

</details>

### [tscircuit/tscircuit.com](https://github.com/tscircuit/tscircuit.com)

| PR # | Impact | Rating | Contributor | Description |
|------|--------|--------|-------------|-------------|
| [#6142](https://github.com/tscircuit/tscircuit.com/pull/6142) | 🐳 Major | ⭐⭐⭐ | 0hmX | Adds a section to the server-rendered package page that provides usage instructions for the tscircuit CLI, including commands for cloning and adding packages. |

<details>
<summary>🐌 Tiny Contributions (53)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#6151](https://github.com/tscircuit/tscircuit.com/pull/6151) | 🐌 Tiny | seveibar | Add Shop beside Docs in the shared desktop and mobile navigation and in the Explore footer. Both links open the tscircuit storefront at https:shop.tscircuit.com. |
| [#6144](https://github.com/tscircuit/tscircuit.com/pull/6144) | 🐌 Tiny | 0hmX | Bumps circuit-json to version 0.0.563 to resolve build failures in Vercel caused by an export issue with the previous version. |
| [#6164](https://github.com/tscircuit/tscircuit.com/pull/6164) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe package version from 0.0.3361 to 0.0.3362 |
| [#6162](https://github.com/tscircuit/tscircuit.com/pull/6162) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe package version from 0.0.3359 to 0.0.3360 in package.json |
| [#6161](https://github.com/tscircuit/tscircuit.com/pull/6161) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package version from 0.0.1870 to 0.0.1871 in package.json |
| [#6159](https://github.com/tscircuit/tscircuit.com/pull/6159) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1869 to 0.0.1870 |
| [#6163](https://github.com/tscircuit/tscircuit.com/pull/6163) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe package from version 0.0.3360 to 0.0.3361 |
| [#6160](https://github.com/tscircuit/tscircuit.com/pull/6160) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe package from version 0.0.3358 to 0.0.3359 |
| [#6158](https://github.com/tscircuit/tscircuit.com/pull/6158) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6157](https://github.com/tscircuit/tscircuit.com/pull/6157) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1868 to 0.0.1869 |
| [#6155](https://github.com/tscircuit/tscircuit.com/pull/6155) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6147](https://github.com/tscircuit/tscircuit.com/pull/6147) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1865 to 0.0.1866 |
| [#6153](https://github.com/tscircuit/tscircuit.com/pull/6153) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1867 to 0.0.1868 |
| [#6148](https://github.com/tscircuit/tscircuit.com/pull/6148) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe package from version 0.0.3352 to 0.0.3353 |
| [#6146](https://github.com/tscircuit/tscircuit.com/pull/6146) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe package from version 0.0.3351 to 0.0.3352 |
| [#6145](https://github.com/tscircuit/tscircuit.com/pull/6145) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1864 to 0.0.1865 in the package.json file. |
| [#6140](https://github.com/tscircuit/tscircuit.com/pull/6140) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe package version from 0.0.3350 to 0.0.3351 |
| [#6135](https://github.com/tscircuit/tscircuit.com/pull/6135) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe package to version 0.0.3348 in package.json |
| [#6132](https://github.com/tscircuit/tscircuit.com/pull/6132) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe package version from 0.0.3345 to 0.0.3346 in package.json |
| [#6122](https://github.com/tscircuit/tscircuit.com/pull/6122) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6154](https://github.com/tscircuit/tscircuit.com/pull/6154) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6152](https://github.com/tscircuit/tscircuit.com/pull/6152) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe package to version 0.0.3355 |
| [#6150](https://github.com/tscircuit/tscircuit.com/pull/6150) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe package from version 0.0.3353 to 0.0.3354 |
| [#6149](https://github.com/tscircuit/tscircuit.com/pull/6149) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1866 to 0.0.1867 in the package.json file. |
| [#6139](https://github.com/tscircuit/tscircuit.com/pull/6139) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe package version from 0.0.3349 to 0.0.3350 in package.json |
| [#6138](https://github.com/tscircuit/tscircuit.com/pull/6138) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package version from 0.0.1863 to 0.0.1864 in package.json |
| [#6137](https://github.com/tscircuit/tscircuit.com/pull/6137) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6136](https://github.com/tscircuit/tscircuit.com/pull/6136) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1862 to 0.0.1863 in the package.json file. |
| [#6134](https://github.com/tscircuit/tscircuit.com/pull/6134) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe package version from 0.0.3346 to 0.0.3347 in package.json |
| [#6131](https://github.com/tscircuit/tscircuit.com/pull/6131) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package version from 0.0.1860 to 0.0.1861 in package.json |
| [#6130](https://github.com/tscircuit/tscircuit.com/pull/6130) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe package from version 0.0.3344 to 0.0.3345 |
| [#6128](https://github.com/tscircuit/tscircuit.com/pull/6128) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package version from 0.0.1859 to 0.0.1860 |
| [#6127](https://github.com/tscircuit/tscircuit.com/pull/6127) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe package from version 0.0.3342 to 0.0.3343 |
| [#6126](https://github.com/tscircuit/tscircuit.com/pull/6126) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe package to version 0.0.3342 |
| [#6125](https://github.com/tscircuit/tscircuit.com/pull/6125) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6124](https://github.com/tscircuit/tscircuit.com/pull/6124) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe package to version 0.0.3341 in the package.json file. |
| [#6121](https://github.com/tscircuit/tscircuit.com/pull/6121) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6120](https://github.com/tscircuit/tscircuit.com/pull/6120) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6119](https://github.com/tscircuit/tscircuit.com/pull/6119) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package version from 0.0.1855 to 0.0.1856 in package.json |
| [#6118](https://github.com/tscircuit/tscircuit.com/pull/6118) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe package from version 0.0.3337 to 0.0.3338 |
| [#6117](https://github.com/tscircuit/tscircuit.com/pull/6117) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1854 to 0.0.1855 |
| [#6133](https://github.com/tscircuit/tscircuit.com/pull/6133) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1861 to 0.0.1862 |
| [#6129](https://github.com/tscircuit/tscircuit.com/pull/6129) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6123](https://github.com/tscircuit/tscircuit.com/pull/6123) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1857 to 0.0.1858 |
| [#6110](https://github.com/tscircuit/tscircuit.com/pull/6110) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6116](https://github.com/tscircuit/tscircuit.com/pull/6116) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe package from version 0.0.3336 to 0.0.3337 |
| [#6115](https://github.com/tscircuit/tscircuit.com/pull/6115) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1853 to 0.0.1854 |
| [#6114](https://github.com/tscircuit/tscircuit.com/pull/6114) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe package from version 0.0.3335 to 0.0.3336 |
| [#6113](https://github.com/tscircuit/tscircuit.com/pull/6113) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe package version from 0.0.3334 to 0.0.3335 in package.json |
| [#6112](https://github.com/tscircuit/tscircuit.com/pull/6112) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1852 to 0.0.1853 |
| [#6111](https://github.com/tscircuit/tscircuit.com/pull/6111) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe package version from 0.0.3333 to 0.0.3334 in package.json |
| [#6165](https://github.com/tscircuit/tscircuit.com/pull/6165) | 🐌 Tiny | imrishabh18 | Raises the site headers stacking layer to 115 while a navigation dropdown is open to ensure the dropdown is clickable above the 3D viewer. |
| [#6109](https://github.com/tscircuit/tscircuit.com/pull/6109) | 🐌 Tiny | imrishabh18 | Applies the package tab palette to the System page picker bar, native dropdown, and surrounding viewer panel for consistent theming. |

</details>

### [tscircuit/runframe](https://github.com/tscircuit/runframe)


<details>
<summary>🐌 Tiny Contributions (57)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#6570](https://github.com/tscircuit/runframe/pull/6570) | 🐌 Tiny | seveibar | Aligns the root Circuit JSON override and unit conversion package with the viewer to preserve explicit net label sizes and do-not-populate flags in the standalone bundle. |
| [#6542](https://github.com/tscircuit/runframe/pull/6542) | 🐌 Tiny | ShiboSoftwareDev | Updates the SPICE netlist exporter to circuit-json-to-spice 0.0.52, retaining current sources without a wave shape. |
| [#6538](https://github.com/tscircuit/runframe/pull/6538) | 🐌 Tiny | ShiboSoftwareDev | Updates the schematic viewer from version 2.0.111 to 2.0.112 and circuit-json from version 0.0.556 to 0.0.562 to ensure compatibility with the viewers dependencies. |
| [#6582](https://github.com/tscircuit/runframe/pull/6582) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6581](https://github.com/tscircuit/runframe/pull/6581) | 🐌 Tiny | tscircuitbot | Updates the tscircuit3d-viewer package to version 0.0.654 |
| [#6580](https://github.com/tscircuit/runframe/pull/6580) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6579](https://github.com/tscircuit/runframe/pull/6579) | 🐌 Tiny | tscircuitbot | Updates the circuit-json-to-kicad package version from 0.0.281 to 0.0.282 in package.json |
| [#6577](https://github.com/tscircuit/runframe/pull/6577) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6576](https://github.com/tscircuit/runframe/pull/6576) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1870 to 0.0.1871 in the package.json file. |
| [#6574](https://github.com/tscircuit/runframe/pull/6574) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1869 to 0.0.1870 |
| [#6573](https://github.com/tscircuit/runframe/pull/6573) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6572](https://github.com/tscircuit/runframe/pull/6572) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1868 to 0.0.1869 |
| [#6575](https://github.com/tscircuit/runframe/pull/6575) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6571](https://github.com/tscircuit/runframe/pull/6571) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6561](https://github.com/tscircuit/runframe/pull/6561) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1866 to 0.0.1867 |
| [#6548](https://github.com/tscircuit/runframe/pull/6548) | 🐌 Tiny | tscircuitbot | Updates the tscircuitpcb-viewer package to version 1.11.453 in package.json |
| [#6541](https://github.com/tscircuit/runframe/pull/6541) | 🐌 Tiny | tscircuitbot | Updates the package version from v0.0.3344 to v0.0.3345 in package.json |
| [#6534](https://github.com/tscircuit/runframe/pull/6534) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1858 to 0.0.1859 in the package.json file. |
| [#6569](https://github.com/tscircuit/runframe/pull/6569) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6568](https://github.com/tscircuit/runframe/pull/6568) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1867 to 0.0.1868 |
| [#6566](https://github.com/tscircuit/runframe/pull/6566) | 🐌 Tiny | tscircuitbot | Updates the tscircuitpcb-viewer package from version 1.11.454 to 1.11.455 |
| [#6564](https://github.com/tscircuit/runframe/pull/6564) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6563](https://github.com/tscircuit/runframe/pull/6563) | 🐌 Tiny | tscircuitbot | Updates the tscircuitpcb-viewer package to version 1.11.454 in package.json |
| [#6562](https://github.com/tscircuit/runframe/pull/6562) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6560](https://github.com/tscircuit/runframe/pull/6560) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6559](https://github.com/tscircuit/runframe/pull/6559) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1865 to 0.0.1866 |
| [#6558](https://github.com/tscircuit/runframe/pull/6558) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6557](https://github.com/tscircuit/runframe/pull/6557) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1864 to 0.0.1865 in the project dependencies. |
| [#6556](https://github.com/tscircuit/runframe/pull/6556) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6555](https://github.com/tscircuit/runframe/pull/6555) | 🐌 Tiny | tscircuitbot | Updates the version of the circuit-json-to-gerber package from 0.0.124 to 0.0.125 in package.json |
| [#6554](https://github.com/tscircuit/runframe/pull/6554) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6553](https://github.com/tscircuit/runframe/pull/6553) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1863 to 0.0.1864 |
| [#6551](https://github.com/tscircuit/runframe/pull/6551) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6550](https://github.com/tscircuit/runframe/pull/6550) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1862 to 0.0.1863 |
| [#6549](https://github.com/tscircuit/runframe/pull/6549) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6547](https://github.com/tscircuit/runframe/pull/6547) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6546](https://github.com/tscircuit/runframe/pull/6546) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1861 to 0.0.1862 in the package.json file. |
| [#6544](https://github.com/tscircuit/runframe/pull/6544) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1860 to 0.0.1861 in the package.json file. |
| [#6543](https://github.com/tscircuit/runframe/pull/6543) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6540](https://github.com/tscircuit/runframe/pull/6540) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1859 to 0.0.1860 |
| [#6536](https://github.com/tscircuit/runframe/pull/6536) | 🐌 Tiny | tscircuitbot | Updates the tscircuitschematic-viewer package from version 2.0.110 to 2.0.111 |
| [#6532](https://github.com/tscircuit/runframe/pull/6532) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1857 to 0.0.1858 |
| [#6531](https://github.com/tscircuit/runframe/pull/6531) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6530](https://github.com/tscircuit/runframe/pull/6530) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1856 to 0.0.1857 |
| [#6529](https://github.com/tscircuit/runframe/pull/6529) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6528](https://github.com/tscircuit/runframe/pull/6528) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1855 to 0.0.1856 |
| [#6527](https://github.com/tscircuit/runframe/pull/6527) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6526](https://github.com/tscircuit/runframe/pull/6526) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1854 to 0.0.1855 |
| [#6533](https://github.com/tscircuit/runframe/pull/6533) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6539](https://github.com/tscircuit/runframe/pull/6539) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6522](https://github.com/tscircuit/runframe/pull/6522) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6525](https://github.com/tscircuit/runframe/pull/6525) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6524](https://github.com/tscircuit/runframe/pull/6524) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1853 to 0.0.1854 in the package.json file. |
| [#6523](https://github.com/tscircuit/runframe/pull/6523) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6521](https://github.com/tscircuit/runframe/pull/6521) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1852 to 0.0.1853 |
| [#6520](https://github.com/tscircuit/runframe/pull/6520) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6519](https://github.com/tscircuit/runframe/pull/6519) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval package from version 0.0.1851 to 0.0.1852 |

</details>

### [tscircuit/docs](https://github.com/tscircuit/docs)


<details>
<summary>🐌 Tiny Contributions (2)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#1058](https://github.com/tscircuit/docs/pull/1058) | 🐌 Tiny | seveibar | Documents the wire harness drawing API that landed in tscircuitcore5792, providing a guide with ten examples and reference pages for four new elements. |
| [#1061](https://github.com/tscircuit/docs/pull/1061) | 🐌 Tiny | seveibar | Adds a Shop link to the documentation navbar and footer, directing users to the shop website. |

</details>

### [tscircuit/kicad-to-circuit-json](https://github.com/tscircuit/kicad-to-circuit-json)


<details>
<summary>🐌 Tiny Contributions (11)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#335](https://github.com/tscircuit/kicad-to-circuit-json/pull/335) | 🐌 Tiny | seveibar | Fixes KiCad global label size retention and ensures do-not-populate flag is preserved during import. |
| [#358](https://github.com/tscircuit/kicad-to-circuit-json/pull/358) | 🐌 Tiny | MustafaMulla29 | Updates the drawing libraries used for rendering tests, ensuring that the visual output matches the current capabilities of the tscircuit library without altering the underlying Circuit JSON output. |
| [#341](https://github.com/tscircuit/kicad-to-circuit-json/pull/341) | 🐌 Tiny | MustafaMulla29 | Fixes the representation of multi-unit symbols in KiCad by appending the unit suffix to the Reference text, ensuring it aligns with KiCads drawing standards. |
| [#342](https://github.com/tscircuit/kicad-to-circuit-json/pull/342) | 🐌 Tiny | MustafaMulla29 | Fixes the placement of KiCad pin names and numbers to align with KiCads own positioning rules, ensuring accurate representation in the schematic export. |
| [#340](https://github.com/tscircuit/kicad-to-circuit-json/pull/340) | 🐌 Tiny | MustafaMulla29 | Fixes incorrect placement of KiCad pin names when the pin name offset is set to 0, ensuring they are rendered beside the pin as intended. |
| [#339](https://github.com/tscircuit/kicad-to-circuit-json/pull/339) | 🐌 Tiny | MustafaMulla29 | Fixes the issue where multi-unit symbols in KiCad are imported with the same reference label, preventing differentiation between units. |
| [#337](https://github.com/tscircuit/kicad-to-circuit-json/pull/337) | 🐌 Tiny | MustafaMulla29 | Fixes KiCad symbol export to correctly write field text for rotated and mirrored symbols according to KiCads specifications. |
| [#336](https://github.com/tscircuit/kicad-to-circuit-json/pull/336) | 🐌 Tiny | MustafaMulla29 | Fixes incorrect rendering of KiCad symbol field text for rotated and mirrored symbols, ensuring text is displayed correctly according to its justification and rotation. |
| [#347](https://github.com/tscircuit/kicad-to-circuit-json/pull/347) | 🐌 Tiny | rushabhcodes | Preserves KiCad buses and bus entries as schematic drawing paths, ensuring accurate representation of bus segments and entries during import. |
| [#346](https://github.com/tscircuit/kicad-to-circuit-json/pull/346) | 🐌 Tiny | rushabhcodes | Reproduces the issue of lost bus segments and entries in the Olimex ESP32-PoE schematic during conversion, ensuring all 50 bus segments and 44 bus entries are retained in the output. |
| [#345](https://github.com/tscircuit/kicad-to-circuit-json/pull/345) | 🐌 Tiny | rushabhcodes | Updates kicadts from 0.0.64 to 0.0.66 to pick up the merged Olimex bus and bus-entry parser fixes. |

</details>

### [tscircuit/tscircuit.com-landing](https://github.com/tscircuit/tscircuit.com-landing)


<details>
<summary>🐌 Tiny Contributions (2)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#81](https://github.com/tscircuit/tscircuit.com-landing/pull/81) | 🐌 Tiny | seveibar | Moves the Explore more boards link beside the physically verified hardware heading, removes the separate Featured boards gallery, and updates the gallery with new images and links for specific boards. |
| [#80](https://github.com/tscircuit/tscircuit.com-landing/pull/80) | 🐌 Tiny | seveibar | Adds a Shop link beside Docs in the desktop navigation and mobile menu and in the Product footer, linking to the tscircuit storefront. |

</details>

### [tscircuit/core](https://github.com/tscircuit/core)

| PR # | Impact | Rating | Contributor | Description |
|------|--------|--------|-------------|-------------|
| [#5897](https://github.com/tscircuit/core/pull/5897) | 🐳 Major | ⭐⭐⭐ | ShiboSoftwareDev | Fixes routing failures by ensuring bus length references are honored and timing references are kept separate from bus membership in the H616 TSX circuit. |
| [#5844](https://github.com/tscircuit/core/pull/5844) | 🐳 Major | ⭐⭐⭐ | ShiboSoftwareDev | Fixes autorouting failure by ensuring that source-owned connectivity is preserved during routing, preventing accidental copper contact with the TVS ground pad. |
| [#5886](https://github.com/tscircuit/core/pull/5886) | 🐳 Major | ⭐⭐⭐ | 0hmX | Waits for placement checks and both footprint-loading phases before rendering teardrops, ensuring traces receive their requested teardrops after deferred routing completes. |
| [#5879](https://github.com/tscircuit/core/pull/5879) | 🐳 Major | ⭐⭐⭐ | 0hmX | Stores phase skew records for differential pairs after routing and trace teardrops are complete, ensuring accurate rendering of phase skew in PCB designs. |
| [#5899](https://github.com/tscircuit/core/pull/5899) | 🐳 Major | ⭐⭐⭐ | imrishabh18 | Exports permanent terminal pairs for traces with an explicit width, allowing for better autorouting behavior and trace management. |
| [#5948](https://github.com/tscircuit/core/pull/5948) | 🐳 Major | ⭐⭐⭐ | AnasSarkiz | Bus-lanes now matches DDR bus lengths without taking away the escape via of any pad that a later routing phase still has to reach. |
| [#5757](https://github.com/tscircuit/core/pull/5757) | 🐙 Minor | ⭐⭐ | ShiboSoftwareDev | Reproduces a bug where a saved VM route incorrectly connects to the TVS ground pad instead of the intended VM net, leading to missed short diagnostics. |
| [#5867](https://github.com/tscircuit/core/pull/5867) | 🐙 Minor | ⭐⭐ | ShiboSoftwareDev | Emit a warning when both voltage and peakToPeakVoltage are set, indicating that voltage takes precedence and peakToPeakVoltage is ignored. |
| [#5949](https://github.com/tscircuit/core/pull/5949) | 🐙 Minor | ⭐⭐ | 0hmX | Updates the phase-skew calculator to store samples at most 0.1 mm apart in the PCB differential pair phase skew calculations. |
| [#5937](https://github.com/tscircuit/core/pull/5937) | 🐙 Minor | ⭐⭐ | 0hmX | Pins compute-differential-pair-phase-skew to ba2c1bd, the head of library PR 20, for review and moves the pin to the library merge commit once 18, 19 and 20 land. |
| [#5906](https://github.com/tscircuit/core/pull/5906) | 🐙 Minor | ⭐⭐ | 0hmX | Pins the compute-differential-pair-phase-skew library to a specific commit to ensure continuity in differential pair phase skew across all joints. |
| [#5898](https://github.com/tscircuit/core/pull/5898) | 🐙 Minor | ⭐⭐ | imrishabh18 | Reproduces a bug where autorouting incorrectly applies the widest trace width to a shared net instead of respecting individual trace width requests. |
| [#5972](https://github.com/tscircuit/core/pull/5972) | 🐙 Minor | ⭐⭐ | rushabhcodes | Fixes incorrect naming of ports in error messages when a port is missing in an explicit child selector, ensuring accurate identification of components and their available ports. |
| [#5973](https://github.com/tscircuit/core/pull/5973) | 🐙 Minor | ⭐⭐ | rushabhcodes | Fixes error reporting for missing ports by accurately identifying the intended component instead of the parent selector, improving diagnostic messages for users. |
| [#5868](https://github.com/tscircuit/core/pull/5868) | 🐙 Minor | ⭐⭐ | AnasSarkiz | Fixes the default center of standalone boards without an explicit pcbX, pcbY, or boardAnchorPosition, correcting the emitted center and offsets for L-shaped outlines. |
| [#5939](https://github.com/tscircuit/core/pull/5939) | 🐙 Minor | ⭐⭐ | mohan-bee | Fixes incorrect via directions when reversing PCB routes, ensuring proper layer alignment for routed vias. |

<details>
<summary>🐌 Tiny Contributions (15)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#5896](https://github.com/tscircuit/core/pull/5896) | 🐌 Tiny | ShiboSoftwareDev | Add the complete H616 DDR circuit as ordinary TSX using the existing bus and trace APIs. The repro preserves all 53 native nets and 384 pads, starts with no saved copper and uses one built-in bus-lanes phase.  Check on Core main  Result   ---  ---   Full H616 routing  Fails before routing   Focused clockdata matching  5.059 mm spread; declared limit 0.5 mm   Custom callbacks or solver-input edits  None  The tests use test.failing to record the current behavior. The stacked fix 5897(https:github.comtscircuitcorepull5897) enables the same tests and replaces these generated Core snapshots. Validation: both repros fail for the expected routingmatching errors on Core main with its pinned solver. No dependency, API or schema changes. |
| [#5921](https://github.com/tscircuit/core/pull/5921) | 🐌 Tiny | ShiboSoftwareDev | Bump tscircuitngspice-spice-engine to 0.0.30 (engine runtime 1.7.13) and circuit-json-to-spice to 0.0.52, including merged engine residualcomparator recovery fixes and preserving current sources without a wave shape. |
| [#5911](https://github.com/tscircuit/core/pull/5911) | 🐌 Tiny | ShiboSoftwareDev | Reproduces the issue of ignored DC offset in a square current source simulation by adding a comprehensive test case without changing production code. |
| [#5904](https://github.com/tscircuit/core/pull/5904) | 🐌 Tiny | ShiboSoftwareDev | Updates the development dependency of the ngspice engine to version 0.0.29, ensuring compatibility with the selected EEcircuit version 1.7.9 and its performance fix. |
| [#5912](https://github.com/tscircuit/core/pull/5912) | 🐌 Tiny | ShiboSoftwareDev | Fixes the DC offset issue in square current sources by updating the dependency to circuit-json-to-spice version 0.0.51, ensuring correct voltage levels in simulations. |
| [#5891](https://github.com/tscircuit/core/pull/5891) | 🐌 Tiny | ShiboSoftwareDev | Update tscircuitngspice-spice-engine from 0.0.26 to published 0.0.28, which includes the fixes for transient resampling and TI VALUE XOR handling. This keeps cores simulation tests and the shared dependency pin on the corrected adapter. |
| [#5971](https://github.com/tscircuit/core/pull/5971) | 🐌 Tiny | 0hmX | Regenerates snapshots for the pcbPack collision contrast and ngspice half-bridge tests due to layout changes, while all numeric assertions pass. |
| [#5876](https://github.com/tscircuit/core/pull/5876) | 🐌 Tiny | 0hmX | Adds the phase skew library as compute-differential-pair-phase-skew, the repos new name, pinned to the librarys main at 440d441, which includes the Circuit JSON output and the package rename. Add it to noExternal so published core bundles the library. |
| [#5884](https://github.com/tscircuit/core/pull/5884) | 🐌 Tiny | 0hmX | Adds a two-pad TSX reproduction that includes a known-failing regression test and PCB snapshot for autorouted traces with teardrops after placement checks. |
| [#5881](https://github.com/tscircuit/core/pull/5881) | 🐌 Tiny | 0hmX | Removes the circuit-json entry from overrides in package.json, allowing dependencies to manage their own circuit-json versions without forcing a single version across all dependencies. |
| [#5875](https://github.com/tscircuit/core/pull/5875) | 🐌 Tiny | 0hmX | Updates the circuit-json dependency to version 0.0.562 to enable core to write the released PCB phase skew element and bumps the dev pin. |
| [#5924](https://github.com/tscircuit/core/pull/5924) | 🐌 Tiny | imrishabh18 | Updates the pinned tscircuitcapacity-autorouter dependency from version 0.0.1156 to 0.0.1165, which includes a fix for explicitly sized trace pairs on a shared net. |
| [#5979](https://github.com/tscircuit/core/pull/5979) | 🐌 Tiny | AnasSarkiz | Fixes snapshot test failures by adjusting the dependency version of flatten-jscore to ensure compatibility with regenerated snapshots. |
| [#5928](https://github.com/tscircuit/core/pull/5928) | 🐌 Tiny | AnasSarkiz | Updates the dependency for tscircuitbus-lanes-solver to version 0.0.68, which modifies the behavior of multi-terminal net terminations to join an escaped through via on the branch terminals layer. |
| [#5869](https://github.com/tscircuit/core/pull/5869) | 🐌 Tiny | AnasSarkiz | Reproduces a bug where the board outline emits incorrect center coordinates, asserting known-bad behavior for testing purposes. |

</details>

### [tscircuit/circuit-json-to-connectivity-map](https://github.com/tscircuit/circuit-json-to-connectivity-map)

| PR # | Impact | Rating | Contributor | Description |
|------|--------|--------|-------------|-------------|
| [#73](https://github.com/tscircuit/circuit-json-to-connectivity-map/pull/73) | 🐳 Major | ⭐⭐⭐ | ShiboSoftwareDev | Attaches copper to declared internal connections for jumpers and vias, ensuring proper ownership and compatibility without altering the Circuit JSON specification. |
| [#74](https://github.com/tscircuit/circuit-json-to-connectivity-map/pull/74) | 🐙 Minor | ⭐⭐ | ShiboSoftwareDev | Fixes the issue where a closed jumpers copper bridge is left unassigned, causing false short reports in the connectivity map. |
| [#70](https://github.com/tscircuit/circuit-json-to-connectivity-map/pull/70) | 🐙 Minor | ⭐⭐ | ShiboSoftwareDev | Fixes the issue where VM and GND nets were incorrectly merged through PCB endpoints, ensuring they remain separate for accurate physical copper checks. |

<details>
<summary>🐌 Tiny Contributions (1)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#69](https://github.com/tscircuit/circuit-json-to-connectivity-map/pull/69) | 🐌 Tiny | ShiboSoftwareDev | Reproduces a bug where VM and GND nets are incorrectly merged in the connectivity map, using a simplified two-component circuit sample to demonstrate the issue. |

</details>

### [tscircuit/tscircuit-autorouter](https://github.com/tscircuit/tscircuit-autorouter)

| PR # | Impact | Rating | Contributor | Description |
|------|--------|--------|-------------|-------------|
| [#4177](https://github.com/tscircuit/tscircuit-autorouter/pull/4177) | 🐳 Major | ⭐⭐⭐ | ShiboSoftwareDev | Fixes autorouting failure for i.MX6 DDR signals by adjusting high-density routing iterations and improving connection success rates. |
| [#4171](https://github.com/tscircuit/tscircuit-autorouter/pull/4171) | 🐳 Major | ⭐⭐⭐ | ShiboSoftwareDev | Selects the prepared BGA routing at the start of the existing high-density solver to improve routing efficiency and connection rates for BGA packages. |
| [#4196](https://github.com/tscircuit/tscircuit-autorouter/pull/4196) | 🐳 Major | ⭐⭐⭐ | imrishabh18 | Optimizes autorouting by reducing repeated searches and geometry calculations during trace continuity and board-edge clearance checks. |
| [#4192](https://github.com/tscircuit/tscircuit-autorouter/pull/4192) | 🐳 Major | ⭐⭐⭐ | imrishabh18 | Enforces board outline and copper-to-edge clearance during routing in Pipeline 9 B01. |
| [#4191](https://github.com/tscircuit/tscircuit-autorouter/pull/4191) | 🐳 Major | ⭐⭐⭐ | imrishabh18 | This PR implements a new repair selection process in Pipeline 9 that evaluates and selects the best routing results after regional repairs, ensuring that the final output has minimal DRC errors. |
| [#4184](https://github.com/tscircuit/tscircuit-autorouter/pull/4184) | 🐳 Major | ⭐⭐⭐ | imrishabh18 | Allows traces with explicit widths to maintain their requested widths on shared nets, ensuring proper routing behavior in complex connections. |
| [#4173](https://github.com/tscircuit/tscircuit-autorouter/pull/4173) | 🐳 Major | ⭐⭐⭐ | AnasSarkiz | Fixes the A13 contact repair by allowing the via to move clear of both RAM pads, reducing DRC errors and improving clearance. |
| [#4172](https://github.com/tscircuit/tscircuit-autorouter/pull/4172) | 🐳 Major | ⭐⭐⭐ | AnasSarkiz | Fixes via-to-pad clearance violations caused by joint repair on the A13 circuit, ensuring compliance with clearance requirements. |
| [#4193](https://github.com/tscircuit/tscircuit-autorouter/pull/4193) | 🐙 Minor | ⭐⭐ | imrishabh18 | Add the standard relaxed DRC SVG snapshot to the existing SRJ33 sample 3 regression. |
| [#4189](https://github.com/tscircuit/tscircuit-autorouter/pull/4189) | 🐙 Minor | ⭐⭐ | imrishabh18 | Adds tests for DDR3 routing for Allwinner H3 and Zynq boards, including new test cases and a handoff file for routing verification. |

<details>
<summary>🐌 Tiny Contributions (8)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#4198](https://github.com/tscircuit/tscircuit-autorouter/pull/4198) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#4197](https://github.com/tscircuit/tscircuit-autorouter/pull/4197) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#4190](https://github.com/tscircuit/tscircuit-autorouter/pull/4190) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#4188](https://github.com/tscircuit/tscircuit-autorouter/pull/4188) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#4194](https://github.com/tscircuit/tscircuit-autorouter/pull/4194) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#4182](https://github.com/tscircuit/tscircuit-autorouter/pull/4182) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#4181](https://github.com/tscircuit/tscircuit-autorouter/pull/4181) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#4183](https://github.com/tscircuit/tscircuit-autorouter/pull/4183) | 🐌 Tiny | imrishabh18 | Reproduces the behavior of width spreading from an ordered path to its net in the autorouting system, ensuring that multiple connections can be routed with specified trace widths. |

</details>

### [tscircuit/EEcircuit-engine](https://github.com/tscircuit/EEcircuit-engine)

| PR # | Impact | Rating | Contributor | Description |
|------|--------|--------|-------------|-------------|
| [#18](https://github.com/tscircuit/EEcircuit-engine/pull/18) | 🐳 Major | ⭐⭐⭐ | ShiboSoftwareDev | Preserves product rounding residuals in the TPS54320 switching model by replacing software FMA with Dekkers TwoProduct transform for normal range operands, improving performance without altering tolerances or public APIs. |
| [#14](https://github.com/tscircuit/EEcircuit-engine/pull/14) | 🐳 Major | ⭐⭐⭐ | ShiboSoftwareDev | Reduces asynchronous overhead in SPICE simulations by modifying input handling to improve performance without changing the public Simulation API or numerical solver. |
| [#19](https://github.com/tscircuit/EEcircuit-engine/pull/19) | 🐙 Minor | ⭐⭐ | ShiboSoftwareDev | Fixes a failure in the cascaded TI startup simulation by recovering comparator branches after a minimum-timestep Newton iteration failure, allowing for successful completion of simulations that previously aborted. |

<details>
<summary>🐌 Tiny Contributions (5)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#16](https://github.com/tscircuit/EEcircuit-engine/pull/16) | 🐌 Tiny | ShiboSoftwareDev | The Desktop power-tree startup aborts near 100 ns. A three-stage reduction still reproduces it: 24 V  LMZM33602  TPS82130  TPS82084, with an explicit 44.2 k timing resistor and no external load. The requested window is 100 s; ngspice stops at 0.100264 s with Timestep too small. The snapshot shows the input circuit and the actual completed portion of the requested window. The voltage labels are design targets, not measured outputs. This isolates early convergence; it does not validate final regulation. The regression passes by snapshotting current behavior, without asserting that simulation must fail. Stacked fix 19 updates the same snapshot naturally. The standalone fixture retains the compatibility-normalized TI model definitions; those account for most added lines. No solver or API changes are proposed here. Validation: snapshot generation and repeat comparison passed; existing transient numerical regressions passed; the complete behavioral regression helper passed against published 1.7.9 and the baseline build; TypeScript, focused ESLint, and Vite build passed. A 30-second test guard prevents an unresolved promise from exiting successfully without assertions. The validated fix is stacked in 19. It preserves successful trapGear buck traces bit-for-bit and also completes the three- and four-stage chains through 1 ms. Beforeafter images and verification details are in the fix PR. The repository does not currently trigger build workflows on pull requests. |
| [#23](https://github.com/tscircuit/EEcircuit-engine/pull/23) | 🐌 Tiny | ShiboSoftwareDev | Updates the GitHub Packages release workflow to ensure the main version is correctly updated after a successful publish, preventing versioning issues with pver. |
| [#22](https://github.com/tscircuit/EEcircuit-engine/pull/22) | 🐌 Tiny | ShiboSoftwareDev | Sets the manifest and root package-lock version to 1.7.11 to allow for fresh version selection during publication, without changing dependencies or runtime code. |
| [#17](https://github.com/tscircuit/EEcircuit-engine/pull/17) | 🐌 Tiny | ShiboSoftwareDev | Adds a test to snapshot the TPS54320 startup waveform using both trapezoidal and Gear integration methods, ensuring accurate waveform representation and validation of simulation results. |
| [#13](https://github.com/tscircuit/EEcircuit-engine/pull/13) | 🐌 Tiny | ShiboSoftwareDev | Reproduces the TPS54320 buck converter startup waveform and isolates input pauses during command execution in simulation tests. |

</details>

### [tscircuit/ngspice-spice-engine](https://github.com/tscircuit/ngspice-spice-engine)

| PR # | Impact | Rating | Contributor | Description |
|------|--------|--------|-------------|-------------|
| [#52](https://github.com/tscircuit/ngspice-spice-engine/pull/52) | 🐳 Major | ⭐⭐⭐ | ShiboSoftwareDev | Fixes the resampling cost in dense transient interpolation by implementing a binary search for timestamp interpolation, reducing the number of source timestamp reads significantly. |
| [#54](https://github.com/tscircuit/ngspice-spice-engine/pull/54) | 🐙 Minor | ⭐⭐ | ShiboSoftwareDev | Fixes incorrect output behavior in ngspice for boolean expressions using VALUE syntax, aligning with TIs XOR rule for the TPS8208485 models. |
| [#53](https://github.com/tscircuit/ngspice-spice-engine/pull/53) | 🐙 Minor | ⭐⭐ | ShiboSoftwareDev | Fixes incorrect handling of XOR logic in PSpice VALUE expressions by reproducing the issue with a comprehensive test and providing a truth table simulation. |

<details>
<summary>🐌 Tiny Contributions (3)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#58](https://github.com/tscircuit/ngspice-spice-engine/pull/58) | 🐌 Tiny | ShiboSoftwareDev | Updates the simulation runtime URL to tscircuiteecircuit-engine 1.7.13, including merged WASM product residual and comparator recovery fixes. |
| [#57](https://github.com/tscircuit/ngspice-spice-engine/pull/57) | 🐌 Tiny | ShiboSoftwareDev | Pins the EEcircuit engine runtime URL to version 1.7.9, incorporating performance fixes from the command-loop and solver callback. |
| [#51](https://github.com/tscircuit/ngspice-spice-engine/pull/51) | 🐌 Tiny | ShiboSoftwareDev | Adds a deterministic RC-response reproduction that records roughly two million timestamp reads for 2,001 output samples and captures the waveform and read count in a visual snapshot, asserting existing inefficient behavior without changing production code. |

</details>

### [tscircuit/bus-lanes-solver](https://github.com/tscircuit/bus-lanes-solver)

| PR # | Impact | Rating | Contributor | Description |
|------|--------|--------|-------------|-------------|
| [#252](https://github.com/tscircuit/bus-lanes-solver/pull/252) | 🐳 Major | ⭐⭐⭐ | ShiboSoftwareDev | Routes local terminations before the main package links, joins their escapes into the exported paths, and recovers ordinary range matching with bends that fit the available clearance. |
| [#270](https://github.com/tscircuit/bus-lanes-solver/pull/270) | 🐳 Major | ⭐⭐⭐ | AnasSarkiz | Fixes routing issue by allowing a termination branch to join a primary terminals escaped through via on the branch terminals layer, eliminating the need for an additional via. |
| [#278](https://github.com/tscircuit/bus-lanes-solver/pull/278) | 🐳 Major | ⭐⭐⭐ | AnasSarkiz | Fixes autorouting failure by addressing the issue where the U11 addresscommand bus places net 26s length tuning in the empty middle band of RAM0s ball grid, causing two RAM0 pads to lose their via sites. |
| [#297](https://github.com/tscircuit/bus-lanes-solver/pull/297) | 🐙 Minor | ⭐⭐ | ShiboSoftwareDev | Fixes the issue where length-only differential pairs were blocking the existing clearance-bend tuning retry by checking their coupling constraints before disabling that retry. |
| [#249](https://github.com/tscircuit/bus-lanes-solver/pull/249) | 🐙 Minor | ⭐⭐ | ShiboSoftwareDev | The router could connect H616 but could not satisfy its length-matching rules. This fix uses the lengths of clocks routed earlier when tuning the other signals, and handles rules that compare signals with their groups average length. If the tuning cannot fit on one crowded trace, it tries another route or spreads the added length across traces. Clock termination branches stay connected, and the original board constraints and routing budget are preserved. |
| [#279](https://github.com/tscircuit/bus-lanes-solver/pull/279) | 🐙 Minor | ⭐⭐ | AnasSarkiz | Fixes the issue where pending pads lose their via sites during length tuning, ensuring that at least one via site is retained for each pending pad. |

<details>
<summary>🐌 Tiny Contributions (4)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#296](https://github.com/tscircuit/bus-lanes-solver/pull/296) | 🐌 Tiny | ShiboSoftwareDev | Reproduces DDR length tuning blocked by length-only differential pairs, using the real 50-lane capture and native pads. The passing regression test records the failure on main; no solver code changes. The PCB export preserves the captured 0.28 mm via copper and 0.15 mm drill diameters. |
| [#255](https://github.com/tscircuit/bus-lanes-solver/pull/255) | 🐌 Tiny | ShiboSoftwareDev | Add the unchanged 53-net H616 input with all 384 native pads, no supplied copper and default solver options. Main exhausts routing without a completed board. |
| [#248](https://github.com/tscircuit/bus-lanes-solver/pull/248) | 🐌 Tiny | ShiboSoftwareDev | Reproduces the real H616 control phase emitted by Core, ensuring that 28 requested control signals match clock paths already routed with 22 data signals, while maintaining unchanged geometry, timing limits, and supplied copper. |
| [#269](https://github.com/tscircuit/bus-lanes-solver/pull/269) | 🐌 Tiny | AnasSarkiz | Adds a test and fixture to reproduce the failure of the i.MX6 DRAM_DATA8 routing due to a missing via beside its escape via. |

</details>

### [tscircuit/circuit-json-to-spice](https://github.com/tscircuit/circuit-json-to-spice)

| PR # | Impact | Rating | Contributor | Description |
|------|--------|--------|-------------|-------------|
| [#107](https://github.com/tscircuit/circuit-json-to-spice/pull/107) | 🐙 Minor | ⭐⭐ | ShiboSoftwareDev | Fixes the omission of current sources with a DC bias when wave shape is unset, ensuring they are exported correctly in SPICE format. |
| [#106](https://github.com/tscircuit/circuit-json-to-spice/pull/106) | 🐙 Minor | ⭐⭐ | ShiboSoftwareDev | Fixes the omission of current sources without a wave shape in the simulation output, ensuring correct DC current retention in SPICE exports. |

### [tscircuit/eval](https://github.com/tscircuit/eval)


<details>
<summary>🐌 Tiny Contributions (40)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#6150](https://github.com/tscircuit/eval/pull/6150) | 🐌 Tiny | ShiboSoftwareDev | Bump tscircuitngspice-spice-engine to 0.0.30 and circuit-json-to-spice to 0.0.52, including engine residualcomparator recovery fixes and preserving current sources without a wave shape. |
| [#6133](https://github.com/tscircuit/eval/pull/6133) | 🐌 Tiny | ShiboSoftwareDev | Pins the ngspice adapter used by eval to version 0.0.29, ensuring compatibility with EEcircuit 1.7.9 and its performance fix. |
| [#6121](https://github.com/tscircuit/eval/pull/6121) | 🐌 Tiny | ShiboSoftwareDev | Pins the tscircuitngspice-spice-engine dependency to version 0.0.28 for local simulation imports and integration tests, ensuring compatibility with recent fixes for transient resampling and TI VALUE XOR handling. |
| [#6185](https://github.com/tscircuit/eval/pull/6185) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6184](https://github.com/tscircuit/eval/pull/6184) | 🐌 Tiny | tscircuitbot | Updates the version of the tscircuitcore package from 0.0.2492 to 0.0.2493 in package.json |
| [#6181](https://github.com/tscircuit/eval/pull/6181) | 🐌 Tiny | tscircuitbot | Updates the version of tscircuitcore from 0.0.2491 to 0.0.2492 and tscircuitbus-lanes-solver from 0.0.68 to 0.0.69 in package.json |
| [#6188](https://github.com/tscircuit/eval/pull/6188) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6187](https://github.com/tscircuit/eval/pull/6187) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6182](https://github.com/tscircuit/eval/pull/6182) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6178](https://github.com/tscircuit/eval/pull/6178) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6177](https://github.com/tscircuit/eval/pull/6177) | 🐌 Tiny | tscircuitbot | Updates the version of tscircuitcore and compute-differential-pair-phase-skew in package.json |
| [#6172](https://github.com/tscircuit/eval/pull/6172) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6171](https://github.com/tscircuit/eval/pull/6171) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6169](https://github.com/tscircuit/eval/pull/6169) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6168](https://github.com/tscircuit/eval/pull/6168) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6166](https://github.com/tscircuit/eval/pull/6166) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6157](https://github.com/tscircuit/eval/pull/6157) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6156](https://github.com/tscircuit/eval/pull/6156) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6154](https://github.com/tscircuit/eval/pull/6154) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6153](https://github.com/tscircuit/eval/pull/6153) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6151](https://github.com/tscircuit/eval/pull/6151) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6149](https://github.com/tscircuit/eval/pull/6149) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6148](https://github.com/tscircuit/eval/pull/6148) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6146](https://github.com/tscircuit/eval/pull/6146) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6140](https://github.com/tscircuit/eval/pull/6140) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6139](https://github.com/tscircuit/eval/pull/6139) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6136](https://github.com/tscircuit/eval/pull/6136) | 🐌 Tiny | tscircuitbot | Updates the version of tscircuitcore to 0.0.2479 and downgrades tscircuitngspice-spice-engine to 0.0.28 in package.json |
| [#6165](https://github.com/tscircuit/eval/pull/6165) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6161](https://github.com/tscircuit/eval/pull/6161) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6143](https://github.com/tscircuit/eval/pull/6143) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6145](https://github.com/tscircuit/eval/pull/6145) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6142](https://github.com/tscircuit/eval/pull/6142) | 🐌 Tiny | tscircuitbot | Updates package dependencies to their latest versions |
| [#6134](https://github.com/tscircuit/eval/pull/6134) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6160](https://github.com/tscircuit/eval/pull/6160) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6137](https://github.com/tscircuit/eval/pull/6137) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6132](https://github.com/tscircuit/eval/pull/6132) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6131](https://github.com/tscircuit/eval/pull/6131) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6129](https://github.com/tscircuit/eval/pull/6129) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6128](https://github.com/tscircuit/eval/pull/6128) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#6122](https://github.com/tscircuit/eval/pull/6122) | 🐌 Tiny | tscircuitbot | Automated package update |

</details>

### [tscircuit/cli](https://github.com/tscircuit/cli)

| PR # | Impact | Rating | Contributor | Description |
|------|--------|--------|-------------|-------------|
| [#5929](https://github.com/tscircuit/cli/pull/5929) | 🐳 Major | ⭐⭐⭐ | Abse2001 | CircuitHub replaced the 24-hour CLI session token with OAuth 2.1 sign-in and long-lived refresh tokens (their guide(https:api.circuithub.comdocsgetting-startedyour-own-program)). This moves tsci auth add-provider circuithub and the CircuitHub quote commands over to it, so users sign in once instead of every day. |
| [#5944](https://github.com/tscircuit/cli/pull/5944) | 🐙 Minor | ⭐⭐ | tranhoangtu-it | Fixes the issue where board design rules such as min_track_width and min_copper_edge_clearance were not preserved in the generated .kicad_pro file by replacing a hardcoded JSON scaffold with a converter that retains these settings. |

<details>
<summary>🐌 Tiny Contributions (5)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#5924](https://github.com/tscircuit/cli/pull/5924) | 🐌 Tiny | ShiboSoftwareDev | Updates the engine module URL and versioned temporary-cache filename to tscircuiteecircuit-engine 1.7.13, including merged WASM product residual and comparator recovery fixes. |
| [#5949](https://github.com/tscircuit/cli/pull/5949) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#5930](https://github.com/tscircuit/cli/pull/5930) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#5927](https://github.com/tscircuit/cli/pull/5927) | 🐌 Tiny | tscircuitbot | Automated package update |
| [#5926](https://github.com/tscircuit/cli/pull/5926) | 🐌 Tiny | tscircuitbot | Updates the easyeda package version from 0.0.391 to 0.0.392 in package.json |

</details>

### [tscircuit/svg.tscircuit.com](https://github.com/tscircuit/svg.tscircuit.com)


<details>
<summary>🐌 Tiny Contributions (16)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#3022](https://github.com/tscircuit/svg.tscircuit.com/pull/3022) | 🐌 Tiny | ShiboSoftwareDev | Pins the SPICE runtime dependencies to specific versions for improved stability and performance. |
| [#3031](https://github.com/tscircuit/svg.tscircuit.com/pull/3031) | 🐌 Tiny | ShiboSoftwareDev | Updates the SPICE simulation dependencies to their latest versions for improved functionality and compatibility. |
| [#3041](https://github.com/tscircuit/svg.tscircuit.com/pull/3041) | 🐌 Tiny | tscircuitbot | Updates the tscircuit package version from 0.0.3304 to 0.0.3305 in package.json |
| [#3040](https://github.com/tscircuit/svg.tscircuit.com/pull/3040) | 🐌 Tiny | tscircuitbot | Updates the tscircuit package version from 0.0.3303 to 0.0.3304 in package.json |
| [#3039](https://github.com/tscircuit/svg.tscircuit.com/pull/3039) | 🐌 Tiny | tscircuitbot | Updates the tscircuit package version from 0.0.3302 to 0.0.3303 in package.json |
| [#3038](https://github.com/tscircuit/svg.tscircuit.com/pull/3038) | 🐌 Tiny | tscircuitbot | Updates the tscircuit package version from 0.0.3301 to 0.0.3302 in package.json |
| [#3037](https://github.com/tscircuit/svg.tscircuit.com/pull/3037) | 🐌 Tiny | tscircuitbot | Updates the tscircuit package version from 0.0.3300 to 0.0.3301 in package.json |
| [#3035](https://github.com/tscircuit/svg.tscircuit.com/pull/3035) | 🐌 Tiny | tscircuitbot | Updates the tscircuit package version from 0.0.3298 to 0.0.3300 in package.json |
| [#3034](https://github.com/tscircuit/svg.tscircuit.com/pull/3034) | 🐌 Tiny | tscircuitbot | Updates the tscircuit package version from 0.0.3297 to 0.0.3298 in package.json |
| [#3033](https://github.com/tscircuit/svg.tscircuit.com/pull/3033) | 🐌 Tiny | tscircuitbot | Updates the tscircuit package version from 0.0.3296 to 0.0.3297 in package.json |
| [#3032](https://github.com/tscircuit/svg.tscircuit.com/pull/3032) | 🐌 Tiny | tscircuitbot | Updates the tscircuit package version from 0.0.3295 to 0.0.3296 in package.json |
| [#3030](https://github.com/tscircuit/svg.tscircuit.com/pull/3030) | 🐌 Tiny | tscircuitbot | Updates the tscircuit package version from 0.0.3294 to 0.0.3295 in package.json |
| [#3029](https://github.com/tscircuit/svg.tscircuit.com/pull/3029) | 🐌 Tiny | tscircuitbot | Updates the tscircuit package version from 0.0.3293 to 0.0.3294 in package.json |
| [#3028](https://github.com/tscircuit/svg.tscircuit.com/pull/3028) | 🐌 Tiny | tscircuitbot | Updates the tscircuit package version from 0.0.3292 to 0.0.3293 in package.json |
| [#3027](https://github.com/tscircuit/svg.tscircuit.com/pull/3027) | 🐌 Tiny | tscircuitbot | Updates the tscircuit package version from 0.0.3291 to 0.0.3292 in package.json |
| [#3025](https://github.com/tscircuit/svg.tscircuit.com/pull/3025) | 🐌 Tiny | tscircuitbot | Updates the tscircuit package version from 0.0.3290 to 0.0.3291 in package.json |

</details>

### [tscircuit/signal-integrity-pipeline](https://github.com/tscircuit/signal-integrity-pipeline)

| PR # | Impact | Rating | Contributor | Description |
|------|--------|--------|-------------|-------------|
| [#162](https://github.com/tscircuit/signal-integrity-pipeline/pull/162) | 🐳 Major | ⭐⭐⭐ | 0hmX | Adds SI Workbench to Cosmos and replaces the lite Channel Inspector. The SIWorkbench group opens on Home, where you can open Circuit JSON, reopen recent files, or choose a sample. Default loads the built-in parallel bus. DDR loads the included AM3352 DDR3 sample board and shows download progress. Run bun install --frozen-lockfile and bun run dev. With ngspice on PATH, press F5 to run the selected channel simulation. Built on 154 (splitall16-topology-snapshots).  New concepts The Board Viewer and Project Explorer share copper selection and simulation roles. The stackup, IBIS and stimulus editors update the loaded design in memory. The 2D Board Viewer uses tscircuits retained WebGPU renderer for pads, vias, pours, and silkscreen. A light copper overlay shows scope roles without changing layer colors. The layer selector controls which enabled layer is on top. Workbench reports why it switches to pcb-viewers Canvas engine if WebGPU encounters a problem. The Workbench runs the six routed stages with the Cosmos renderers loopback solver API. Completed captures supply driver and receiver probes to the Oscilloscope. The Vite dev server streams the sample board or the SI_DDR3_BOARD override through a fixed loopback route. Vendor IBIS files are loaded from the local model directory.  Verification Typecheck, formatting, changed-file lint, module and vocabulary checks, and 22 focused tests passed. Headless Chrome verified the Cosmos page order, both Home sample cards, automatic loading on Default and DDR, download progress for the 83 MB local board, and the setup dialog for a missing board. The synthetic sample was also verified through a completed ngspice run earlier in the PR. For the 2D change, typecheck, formatting, changed-file lint, module and vocabulary checks, 13 focused tests, the Vite build, and the Node and Bun package smoke tests passed. Headless Chrome verified WebGPU on Classic, Luna, Dark, and the local DDR sample. It also verified Canvas rendering with WebGPU disabled, layer visibility, linked copper picking, pan, zoom, Fit, Hide far, and PNG export.  Known gaps External IBIS loading and board-wide design rule checks are future work. The receiver-as-aggressor pipeline rule is pending. Both copper-scope editors accept any finite positive radius supported by the routed pipeline. |
| [#100](https://github.com/tscircuit/signal-integrity-pipeline/pull/100) | 🐳 Major | ⭐⭐⭐ | 0hmX | Add TransientChannelSimulationPlanSolver to prepare frozen inputs for route sectioning and IBIS binding, along with the transient-channel-simulation-plan.json manifest. Pins tscircuitsolver-utils and its graphics-debug peer. Follows the merged 99 and includes the lower-layer commits from 163.  New concepts Ideal source groups. Unrouted traces, named nets, and internal pin ties connect source contacts. Each group gets one SPICE node. The reference group gets node 0. A named net can span several physical traces and ideal junctions. Trace contacts. Each extracted trace keeps both physical source port IDs for sectioning and binding. Binding checks for an alternate path around each trace and series passive, reports the ports and traces involved, and distinguishes physical loops from ideal bypasses. It also validates contacts inferred from receiver paths. Receiver paths. Channel planning and binding share a graph of traces, ideal connections, and series passives. Rail shunts and differential terminations stay outside receiver paths. Stage snapshots. Sectioning and binding share a frozen board. The manifest records simulation IDs and hashes of captured IBIS assets. The plan drawing shows scoped copper, numbered traces, receiver paths and topology diagnostics. It preserves pour clearances and displays incomplete and branched paths. Core-rendered TSX regressions cover these cases and separate channels whose display labels coincide. Planning rejects a PRBS capture when its literal bit string exceeds the supported string size. |
| [#104](https://github.com/tscircuit/signal-integrity-pipeline/pull/104) | 🐳 Major | ⭐⭐⭐ | 0hmX | compileBuffers passes validated IBIS bytes, board pin bindings, and the run definition directly to convertIbisModelToSpice. The pipeline records source hashes, publishes assembly evidence, and checks that merged package rail pins share a board net during planning. Stacked on 103. The dependency is pinned to ibis-to-spice 10. This PR waits for that draft to merge and release so the commit pin can be replaced with the release.  New concepts Coupled package model. The converter stamps local lumped RLC matrices in the vendor package. Merged rail pins share a package branch. Planning checks their board net and records capacitance sign conversion with the source hash. Switching schedule. The converter schedules measured coefficients at each transition and records any settled waveform tails it truncates. The pipeline writes this evidence with the compiled SPICE source hash.  Test snapshots !Coupled package with mutual capacitance at the board and die ends(https:raw.githubusercontent.comtscircuitsignal-integrity-pipeline401fcf56e9f05efa73fffde72b1c360cec3d3d46testsbuffers__snapshots__coupled-package.snap.svg) !Measured waveform cutoff and scheduled pullup and pulldown coefficients(https:raw.githubusercontent.comtscircuitsignal-integrity-pipeline401fcf56e9f05efa73fffde72b1c360cec3d3d46testsbuffers__snapshots__switching-waveform.snap.svg) Pipeline tests cover source validation, vendor package assembly from TSX, and lossless merged rails in ngspice. |
| [#110](https://github.com/tscircuit/signal-integrity-pipeline/pull/110) | 🐳 Major | ⭐⭐⭐ | 0hmX | Add runnable TSX examples for single-ended, differential, coupled and DDR3 write simulations. The examples give reviewers progressively larger routed problems to inspect. Stacked on 109. The stage renderer can also draw the address and command channel simulation when given a local DDR3 board.  New concepts Routed examples cover one channel, physical differential termination, and traffic and crosstalk on shared copper. DDR3 declarations attach TSX channels and IBIS references to the supplied boards existing components and ports. Headless runners export numbered stage drawings and record DDR3 compilation and capture evidence or failure details. Rebased onto the Bun and Biome tooling PRs at the bottom of the stack. The headless render and DDR3 runners pass no simulation deadline. |
| [#109](https://github.com/tscircuit/signal-integrity-pipeline/pull/109) | 🐳 Major | ⭐⭐⭐ | 0hmX | Draw routed sections, field extraction, buffer bindings, network cells and waveforms so reviewers can inspect the board as the pipeline advances. Stacked on 108(https:github.comtscircuitsignal-integrity-pipelinepull108). The debugger can draw the initial board, preview an upcoming stage and revisit a retained stage.  New concepts Route camera and pane keep the same board region and net colors across stages. Unrolled strips show where sections, cells and coupling sit along each net. Board picture aligns the physical PCB SVG and transparent solver overlay at any output size. Field overlay pairs the selected copper cut with its impedance-colored cross-section. Waveform pane links board probes to transient curves, eye traces, threshold bands and a far-end envelope. Rebased onto the Bun and Biome tooling PRs at the bottom of the stack. The shared route camera and unrolled length pane build on 100s plan drawing. The rejected plan SVG reflects the new scope-radius diagnostic.  Generated with Claude Code(https:claude.comclaude-code) |
| [#163](https://github.com/tscircuit/signal-integrity-pipeline/pull/163) | 🐳 Major | ⭐⭐⭐ | 0hmX | Rejects unit strings and other schema conversions where the pipeline reads canonical Circuit JSON, while removing inherited run caps to allow native ngspice runs to finish without restrictions. |
| [#112](https://github.com/tscircuit/signal-integrity-pipeline/pull/112) | 🐳 Major | ⭐⭐⭐ | 0hmX | Adds a local Cosmos site for stepping through the routed pipeline on TSX fixtures and uploaded or pasted Circuit JSON. Stacked on 111. |
| [#103](https://github.com/tscircuit/signal-integrity-pipeline/pull/103) | 🐳 Major | ⭐⭐⭐ | 0hmX | Calculate per-unit-length resistance, inductance, conductance and capacitance (RLGC) from the sections produced by CopperGeometryExtractionSolver. The solver publishes the matrices, pair coupling decisions and material provenance. |
| [#101](https://github.com/tscircuit/signal-integrity-pipeline/pull/101) | 🐳 Major | ⭐⭐⭐ | 0hmX | CopperGeometryExtractionSolver reads one PCB trace per step and publishes CopperGeometry for field extraction. It models scoped traces, vias, reference pours, and pad contacts. Stacked on 100. |
| [#108](https://github.com/tscircuit/signal-integrity-pipeline/pull/108) | 🐳 Major | ⭐⭐⭐ | 0hmX | Connect the six routed solvers through RoutedPipelineSolver so callers can inspect each stage and collect the compiled decks, captures and artifacts. |
| [#105](https://github.com/tscircuit/signal-integrity-pipeline/pull/105) | 🐳 Major | ⭐⭐⭐ | 0hmX | Add ChannelNetlistSolver. It builds the SPICE netlist for one routed channel: it allocates electrical nodes for the channels ports, sources and probes, compiles one IBIS buffer per step, and binds each buffers SPICE pins to source ports. The output is a frozen ChannelNetlist plus its artifacts (native-ibis-assembly.json, electrical-node-map.json). |
| [#102](https://github.com/tscircuit/signal-integrity-pipeline/pull/102) | 🐳 Major | ⭐⭐⭐ | 0hmX | Adds functions that calculate per-unit-length resistance, inductance, conductance and capacitance (RLGC) matrices from a cross-section. Analytic references cover microstrip and stripline, including layered dielectrics and conductor loss. |
| [#176](https://github.com/tscircuit/signal-integrity-pipeline/pull/176) | 🐙 Minor | ⭐⭐ | 0hmX | Fixes the modeling of selected zero-ohm resistors to ensure they are treated as ideal connections, preventing failures in SPICE generation and maintaining proper connectivity in simulations. |
| [#171](https://github.com/tscircuit/signal-integrity-pipeline/pull/171) | 🐙 Minor | ⭐⭐ | 0hmX | Fixes the DDR3 support test to validate copper search gaps by ensuring they are finite and positive, removing invalid inputs from the test. |
| [#107](https://github.com/tscircuit/signal-integrity-pipeline/pull/107) | 🐙 Minor | ⭐⭐ | 0hmX | Add RouteTransientSolver to run the routed deck through the injected ngspice adapter, enabling the capture of raw voltage vectors after validation. |
| [#154](https://github.com/tscircuit/signal-integrity-pipeline/pull/154) | 🐙 Minor | ⭐⭐ | 0hmX | Adds PCB SVG snapshots for routed copper checks, displaying verdicts for various topology fixture boards. |
| [#106](https://github.com/tscircuit/signal-integrity-pipeline/pull/106) | 🐙 Minor | ⭐⭐ | 0hmX | Add RouteNetworkSolver to assemble route