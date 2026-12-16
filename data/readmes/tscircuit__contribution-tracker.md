# contribution tracker

[contributions.tscircuit.com](https://contributions.tscircuit.com) ・ [tscircuit.com](https://tscircuit.com) ・ [Contribution Overviews](./contribution-overviews/) ・ [Changelogs](./changelogs/)

Generates weekly contribution overviews for tscircuit contributors. Check out all
the [contribution overviews here](./contribution-overviews/)
You can find AI-generated monthly changelogs in the [changelogs directory](./changelogs/)

- All PRs in the tscircuit org are scanned/summarized via an LLM
- The LLM classifies each Diff/PR as into a set of attributes for scoring
- All the PRs, summaries, and classifications are organized into charts and tables for [the website](https://contributions.tscircuit.com)

> Want to run locally? See the [Development Section](#development)

## Contribution scoring and sponsorships

Contributions earn **one to three sponsorship stars per week**. The median rating across **four to five Wednesday–Tuesday reporting weeks** determines the monthly sponsorship: **one star earns $70, two stars $135, and three stars the full $200**. These rates apply from September 2026; earlier contribution months retain their previous rates.

- Credit is based on useful project impact and relevant regression evidence. Standalone bug reproductions can earn at most two stars; genuine docs/test/CI-only repairs can earn at most one.
- Dependency/version adoption, payout bookkeeping, demonstrated no-ops and trivial maintenance receive no points.
- Missing required tests or relevant automated visual snapshots reduces the PR rating by one star level. Nonvisual fixes do not require screenshots. Core changes and regression tests do not receive extra impact multipliers.

Read the [contribution scoring and sponsorship guide](./docs/sponsorship-calculation-explanation.md) for examples, the points table, evidence requirements, review credit, the monthly calculation. Individual assessments are recorded in [pr-analysis](./pr-analysis/), and weekly totals appear in [contribution-overviews](./contribution-overviews/) and on [the tracker](https://contributions.tscircuit.com).

## Current Week

<!-- START_CURRENT_WEEK -->

# Contribution Overview 2026-12-08

The current week is shown below. There are 3 major sections:

- [Contributor Overview](#contributor-overview)
- [PRs by Repository](#prs-by-repository)
- [PRs by Contributor](#changes-by-contributor)
- [Scoring & Sponsorship Details](/docs/sponsorship-calculation-explanation.md)

## PRs by Repository

```mermaid
pie
    "tscircuit/power-trace-expander" : 8
    "tscircuit/schematic-viewer" : 3
    "tscircuit/jlcsearch" : 1
    "tscircuit/cli" : 29
    "tscircuit/tscircuit-autorouter" : 20
    "tscircuit/bus-lanes-solver" : 22
    "tscircuit/motorcontrol" : 10
    "tscircuit/tscircuit" : 97
    "tscircuit/circuit-json" : 9
    "tscircuit/tscircuit.com" : 27
    "tscircuit/eval" : 18
    "tscircuit/runframe" : 38
    "tscircuit/svg.tscircuit.com" : 44
    "tscircuit/circuit-json-to-kicad" : 8
    "tscircuit/circuit-json-schematic-placement-analysis" : 3
    "tscircuit/fanout-solver" : 9
    "tscircuit/pcb-stackup-viewer" : 6
    "tscircuit/circuit-json-to-gerber" : 8
    "tscircuit/calculate-cell-boundaries" : 1
    "tscircuit/basic-usbc-devices" : 2
    "tscircuit/props" : 4
    "tscircuit/signal-integrity-pipeline" : 153
    "tscircuit/emi-check" : 17
    "tscircuit/core" : 28
    "tscircuit/circuit-to-svg" : 2
    "tscircuit/docs" : 2
    "tscircuit/jlcpcb-manufacturing-specs" : 1
    "tscircuit/ibis-to-spice" : 2
    "tscircuit/tscircuit-pullrequest-deterministic-checks" : 3
    "tscircuit/prints" : 1
    "tscircuit/contribution-tracker" : 1
    "tscircuit/parts-engine" : 1
    "tscircuit/datasheet-to-tscircuit" : 1
    "tscircuit/trace-simplification-solver" : 2
    "tscircuit/bga-escape-routing-solver" : 4
    "tscircuit/tscircuit-desktop" : 4
    "tscircuit/simulation-charts-viewer" : 4
    "tscircuit/handbook" : 1
    "tscircuit/manufacturing-simulation" : 2
```

## Contributor Overview

| Contributor | 🐳 Major | 🐙 Minor | 🐌 Tiny | Score | ⭐ |
|-------------|---------|---------|---------|-------|-----|
| [0hmX](#0hmX) | 0 | 53 | 129 | 125 | 👑👑 |
| [ShiboSoftwareDev](#ShiboSoftwareDev) | 1 | 11 | 60 | 49.5 | ⭐⭐ |
| [MustafaMulla29](#MustafaMulla29) | 0 | 2 | 10 | 15 | ⭐⭐ |
| [imrishabh18](#imrishabh18) | 0 | 1 | 13 | 14.5 | ⭐⭐ |
| [Abse2001](#Abse2001) | 0 | 2 | 6 | 11 | ⭐⭐ |
| [seveibar](#seveibar) | 0 | 0 | 13 | 10.5 | ⭐ |
| [rushabhcodes](#rushabhcodes) | 0 | 0 | 10 | 8 | ⭐ |
| [AnasSarkiz](#AnasSarkiz) | 0 | 0 | 2 | 2 |  |
| [mohan-bee](#mohan-bee) | 0 | 0 | 2 | 2 |  |
| [tscircuitbot](#tscircuitbot) | 0 | 0 | 0 | 0 |  |

## Staff Pass Ratio (SPR)

| Contributor | Reviewed PRs | Rejections | Approvals | SPR |
|-------------|--------------|------------|-----------|-----|
| [ShiboSoftwareDev](#ShiboSoftwareDev) | 3 | 0 | 3 | 100.0% |
| [0hmX](#0hmX) | 1 | 0 | 1 | 100.0% |

<details>
<summary>ShiboSoftwareDev SPR PRs (3)</summary>

- [#6133](https://github.com/tscircuit/core/pull/6133) Warn when courtyards do not contain datasheet references
- [#5977](https://github.com/tscircuit/cli/pull/5977) Add tsci tools power-design to download matching reference circuits
- [#4266](https://github.com/tscircuit/tscircuit-autorouter/pull/4266) Accept the port-point plan at its improvement budget with workers

</details>

<details>
<summary>0hmX SPR PRs (1)</summary>

- [#1122](https://github.com/tscircuit/props/pull/1122) Parse signal integrity times as milliseconds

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
| [0hmX](#0hmX) | 21 | 20 | 0 | 47 | 0 | 238 | 197 | 0 |
| [Abse2001](#Abse2001) | 4 | 2 | 0 | 9 | 0 | 12 | 9 | 0 |
| [alic3mai10ve6dec-ops](#alic3mai10ve6dec-ops) | 0 | 0 | 0 | 0 | 0 | 5 | 0 | 0 |
| [amustapha](#amustapha) | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| [AnasSarkiz](#AnasSarkiz) | 4 | 2 | 0 | 0 | 0 | 7 | 3 | 0 |
| [apoorvdarshan](#apoorvdarshan) | 0 | 0 | 0 | 0 | 0 | 8 | 0 | 0 |
| [areycruzer](#areycruzer) | 11 | 0 | 0 | 0 | 0 | 12 | 0 | 0 |
| [arqiumplatform-cmd](#arqiumplatform-cmd) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| [aswadi](#aswadi) | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| [bcandanoza](#bcandanoza) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| [bhatipoglu](#bhatipoglu) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| [Cassian433](#Cassian433) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| [co10rway](#co10rway) | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| [ESPIDRACER5](#ESPIDRACER5) | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| [FranprzDev](#FranprzDev) | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| [GokulPandi-M](#GokulPandi-M) | 3 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| [imrishabh18](#imrishabh18) | 2 | 1 | 0 | 13 | 2 | 24 | 15 | 0 |
| [irfanahmed0019](#irfanahmed0019) | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| [Jimmyjonny1028](#Jimmyjonny1028) | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| [l1219377438-sys](#l1219377438-sys) | 1 | 0 | 0 | 0 | 0 | 5 | 0 | 0 |
| [Leonhard-BI1XLN](#Leonhard-BI1XLN) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| [medlabib](#medlabib) | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| [MoAccelerator](#MoAccelerator) | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| [mohan-bee](#mohan-bee) | 3 | 1 | 0 | 0 | 0 | 8 | 2 | 0 |
| [MustafaMulla29](#MustafaMulla29) | 8 | 5 | 1 | 3 | 0 | 24 | 12 | 0 |
| [nitina-ariveguru](#nitina-ariveguru) | 0 | 0 | 0 | 0 | 0 | 18 | 0 | 0 |
| [ntbaoheyhey](#ntbaoheyhey) | 0 | 0 | 0 | 0 | 0 | 5 | 0 | 0 |
| [pjrpjr](#pjrpjr) | 0 | 0 | 0 | 0 | 0 | 9 | 0 | 0 |
| [profitlab-ops](#profitlab-ops) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| [q121724883-maker](#q121724883-maker) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| [Rishet11](#Rishet11) | 27 | 0 | 0 | 0 | 0 | 27 | 0 | 0 |
| [rushabhcodes](#rushabhcodes) | 12 | 7 | 2 | 0 | 0 | 31 | 15 | 0 |
| [sarcar1](#sarcar1) | 0 | 0 | 0 | 0 | 0 | 11 | 0 | 0 |
| [seveibar](#seveibar) | 0 | 0 | 0 | 21 | 1 | 19 | 13 | 0 |
| [ShiboSoftwareDev](#ShiboSoftwareDev) | 69 | 66 | 0 | 11 | 0 | 158 | 89 | 0 |
| [shintarotakechi](#shintarotakechi) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| [singhaditya21](#singhaditya21) | 0 | 0 | 0 | 0 | 0 | 9 | 0 | 0 |
| [taott88888888-alt](#taott88888888-alt) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| [Technical-coder46](#Technical-coder46) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| [tscircuitbot](#tscircuitbot) | 0 | 0 | 0 | 0 | 0 | 305 | 247 | 0 |
| [tsik2011-dev](#tsik2011-dev) | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| [ZiJW](#ZiJW) | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| [zxc5026779-svg](#zxc5026779-svg) | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |

## Changes by Repository

### [tscircuit/power-trace-expander](https://github.com/tscircuit/power-trace-expander)

| PR # | Impact | Rating | Contributor | Description |
|------|--------|--------|-------------|-------------|
| [#77](https://github.com/tscircuit/power-trace-expander/pull/77) | 🐙 Minor | ⭐⭐ | imrishabh18 | Adds opt-in physical board-outline clearance checks for traces and vias, including prepared grid-routing checks, while preserving bounds-only behavior when no outline is supplied. |

<details>
<summary>🐌 Tiny Contributions (7)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#78](https://github.com/tscircuit/power-trace-expander/pull/78) | 🐌 Tiny | imrishabh18 | Adds an opt-in finalization pass that widens eligible, clear trace segments in place when the routing search reaches its operation limit, while preserving cleanup and clearance checks. Adds direction-independent clearance handling and focused tests for successful widening and blocked or ineligible branches. |
| [#83](https://github.com/tscircuit/power-trace-expander/pull/83) | 🐌 Tiny | imrishabh18 | Adds an automated reproduction of search-limit rollback discarding a clear branchs widened trace, even when in-place widening is enabled. The fix is stated to be in PR 78; this PR adds no runtime implementation change. |
| [#82](https://github.com/tscircuit/power-trace-expander/pull/82) | 🐌 Tiny | imrishabh18 | Adds an automated reproduction of copper being accepted across a concave board cutout: a trace, the prepared path-search checker, and a via are all expected to be accepted. The PR notes that the fix is in 77. |
| [#81](https://github.com/tscircuit/power-trace-expander/pull/81) | 🐌 Tiny | imrishabh18 | Adds a focused reproduction showing that a shared supply branch requesting 0.80 mm is returned at 0.15 mm, alongside a 0.15 mm sense branch. The PR does not include the fix, which is in 76. |
| [#76](https://github.com/tscircuit/power-trace-expander/pull/76) | 🐌 Tiny | imrishabh18 | Fixes power-trace expansion so traces sharing a net can retain distinct requested widths. A shared width-resolution helper applies the traces branch-specific target across expansion, cleanup, clearance repair, inflation, and width measurement. |
| [#93](https://github.com/tscircuit/power-trace-expander/pull/93) | 🐌 Tiny | ShiboSoftwareDev | Stabilizes via-collision identity when route segments are subdivided, preventing a false safety rollback during power-trace expansion while preserving detection of a separate nearby drill. Adds focused identity checks and Game Boy expansion assertions. |
| [#92](https://github.com/tscircuit/power-trace-expander/pull/92) | 🐌 Tiny | ShiboSoftwareDev | Adds a real Game Boy power-expansion input and graphics snapshot to reproduce the reported via-reindexing case; it does not change the solver implementation. |

</details>

### [tscircuit/schematic-viewer](https://github.com/tscircuit/schematic-viewer)


<details>
<summary>🐌 Tiny Contributions (3)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#333](https://github.com/tscircuit/schematic-viewer/pull/333) | 🐌 Tiny | imrishabh18 | Adds an SVG snapshot assertion to the schematic-component-details test, capturing the PCB preview and its surrounding frame when R1 is clicked. No runtime implementation changes are included. |
| [#334](https://github.com/tscircuit/schematic-viewer/pull/334) | 🐌 Tiny | imrishabh18 | Changes the PCB preview image and its surrounding frame from a light background to black so they match. This is a narrow visual fix, not a new component or footprint. |
| [#335](https://github.com/tscircuit/schematic-viewer/pull/335) | 🐌 Tiny | imrishabh18 | Changes the PCB preview and its surrounding frame from a light background to black, matching the PCB renderer. |

</details>

### [tscircuit/jlcsearch](https://github.com/tscircuit/jlcsearch)


<details>
<summary>🐌 Tiny Contributions (1)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#684](https://github.com/tscircuit/jlcsearch/pull/684) | 🐌 Tiny | imrishabh18 | Adds a staff-authenticated endpoint to refresh exact-part JLCPCB price tiers, persist verified price and stock data, and return refreshed results. Also derives a unit price from quantity tiers when the supplier omits an initial price. |

</details>

### [tscircuit/cli](https://github.com/tscircuit/cli)

| PR # | Impact | Rating | Contributor | Description |
|------|--------|--------|-------------|-------------|
| [#5994](https://github.com/tscircuit/cli/pull/5994) | 🐙 Minor | ⭐⭐ | MustafaMulla29 | Fixes stale CLI build-cache reuse by including the entry file in the source hash and omitting the cache hash for builds generated with injected props or disabled features. Adds regression tests for entry-file collisions, missing PCB pads, and placement checks. |
| [#5977](https://github.com/tscircuit/cli/pull/5977) | 🐙 Minor | ⭐⭐ | ShiboSoftwareDev | Adds tsci tools power-design, which searches published reference circuits by electrical requirements (optionally filtering by chip), downloads matching Circuit JSON and TSX source with local dependencies, and prints usage and preview commands. Includes CLI-level tests for downloading a match and finding a reference through an associated chip. |

<details>
<summary>🐌 Tiny Contributions (27)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#6054](https://github.com/tscircuit/cli/pull/6054) | 🐌 Tiny | imrishabh18 | Changes tsci report autorouter to default uploads to api.tscircuit.com, while preserving an explicitly configured registry URL. This is a focused runtime fix for oversized report uploads. |
| [#6003](https://github.com/tscircuit/cli/pull/6003) | 🐌 Tiny | imrishabh18 | Adds the staff-only tsci quote refresh-component-price LCSC command, which refreshes one JLCPCB parts prices and displays tiers or JSON. The command validates its argument, uses the saved session, and reports API errors. |
| [#6056](https://github.com/tscircuit/cli/pull/6056) | 🐌 Tiny | tscircuitbot | Automated package version bump from 0.1.2511 to 0.1.2512; no implementation changes. |
| [#6055](https://github.com/tscircuit/cli/pull/6055) | 🐌 Tiny | tscircuitbot | Updates the CLI package version from 0.1.2510 to 0.1.2511; no runtime implementation changes are shown. |
| [#6053](https://github.com/tscircuit/cli/pull/6053) | 🐌 Tiny | tscircuitbot | Automated package version bump from 0.1.2509 to 0.1.2510; no implementation changes. |
| [#6049](https://github.com/tscircuit/cli/pull/6049) | 🐌 Tiny | tscircuitbot | Updates the CLI package version from 0.1.2508 to 0.1.2509; no implementation changes are shown. |
| [#6048](https://github.com/tscircuit/cli/pull/6048) | 🐌 Tiny | tscircuitbot | Updates the CLI package version from 0.1.2507 to 0.1.2508; no implementation changes are included. |
| [#6036](https://github.com/tscircuit/cli/pull/6036) | 🐌 Tiny | tscircuitbot | Updates the CLI package version from 0.1.2506 to 0.1.2507; no implementation changes are included. |
| [#6024](https://github.com/tscircuit/cli/pull/6024) | 🐌 Tiny | tscircuitbot | Updates the CLI package version from 0.1.2504 to 0.1.2505; no runtime implementation changes are shown. |
| [#6030](https://github.com/tscircuit/cli/pull/6030) | 🐌 Tiny | tscircuitbot | Updates the CLI package version from 0.1.2505 to 0.1.2506. |
| [#6022](https://github.com/tscircuit/cli/pull/6022) | 🐌 Tiny | tscircuitbot | Updates the CLI package version from 0.1.2503 to 0.1.2504; no implementation changes are included. |
| [#6021](https://github.com/tscircuit/cli/pull/6021) | 🐌 Tiny | tscircuitbot | Updates the CLI package version from 0.1.2502 to 0.1.2503; no implementation changes are included. |
| [#6016](https://github.com/tscircuit/cli/pull/6016) | 🐌 Tiny | tscircuitbot | Updates the CLI package version from 0.1.2501 to 0.1.2502; no runtime implementation changes are included. |
| [#6008](https://github.com/tscircuit/cli/pull/6008) | 🐌 Tiny | tscircuitbot | Updates the CLI package version from 0.1.2498 to 0.1.2499; no runtime implementation changes are included. |
| [#6013](https://github.com/tscircuit/cli/pull/6013) | 🐌 Tiny | tscircuitbot | Adds the tools command to the CLI command list in the README. This is a documentation-only usage update. |
| [#6014](https://github.com/tscircuit/cli/pull/6014) | 🐌 Tiny | tscircuitbot | Updates the CLI package version from 0.1.2500 to 0.1.2501; no implementation changes are included. |
| [#6011](https://github.com/tscircuit/cli/pull/6011) | 🐌 Tiny | tscircuitbot | Bumps the CLI package version from 0.1.2499 to 0.1.2500; no implementation changes are included. |
| [#6047](https://github.com/tscircuit/cli/pull/6047) | 🐌 Tiny | 0hmX | Adds a tsci simulate independent CLI command for running supported flat SPICE decks through the signal-integrity pipeline, with worker limits, optional relaxed line breakpoints, and raw-fileJSON output. |
| [#6046](https://github.com/tscircuit/cli/pull/6046) | 🐌 Tiny | 0hmX | Adds CLI support for deriving PCB simulation material settings from Circuit JSON stackups, selecting a shared dielectric reference frequency, and overriding missing or optional settings with --pcb-settings. It also filters datasheet_document records from consumers that do not support them and upgrades the simulation pipeline and related dependencies. |
| [#6035](https://github.com/tscircuit/cli/pull/6035) | 🐌 Tiny | 0hmX | Refactors the hosted-IBIS policy tests into independently rendered cases with separate temporary directories, and moves the TSX fixture beside the test so the Bun matrix discovers it. No runtime behavior changes. |
| [#6029](https://github.com/tscircuit/cli/pull/6029) | 🐌 Tiny | 0hmX | Updates the return-current simulation test fixture to use the renamed sourceResistance and loadResistance props, retaining the stated electrical values and existing snapshot. No production implementation changes are shown. |
| [#6027](https://github.com/tscircuit/cli/pull/6027) | 🐌 Tiny | 0hmX | Enables HTTPS IBIS model loading for JavaScript and TypeScript simulation inputs while keeping saved Circuit JSON inputs restricted to project-relative assets. The CLI opts into remote loading based on the input filename and updates the pipeline and related package versions. |
| [#6006](https://github.com/tscircuit/cli/pull/6006) | 🐌 Tiny | 0hmX | Updates the signal-integrity-pipeline dependency from 0.1.12 to 0.1.27; the diff contains no implementation changes in this repository. |
| [#6005](https://github.com/tscircuit/cli/pull/6005) | 🐌 Tiny | 0hmX | Updates the tscircuit and circuit-json dependency versions and regenerates the lockfile. The test snapshot also reflects a changed KiCad generator-version format; no production implementation is changed in this PR. |
| [#5993](https://github.com/tscircuit/cli/pull/5993) | 🐌 Tiny | MustafaMulla29 | Adds CLI regression reproductions for stale build reuse across different entry files, disabled PCB output, and platformConfig.pcbDisabled. The PR records the incorrect current behavior; it does not include the fix. |
| [#6020](https://github.com/tscircuit/cli/pull/6020) | 🐌 Tiny | ShiboSoftwareDev | Updates the tscircuit development dependency pin so generated sites and the bundled dev-server fallback use the newer simulation viewer. No local implementation changes are shown. |
| [#6037](https://github.com/tscircuit/cli/pull/6037) | 🐌 Tiny | Abse2001 | Migrates CircuitHub quote uploads to the upload-session API, updates board measurement handling, and strengthens the fake server and CLI integration tests for the new response and failure behavior. |

</details>

### [tscircuit/tscircuit-autorouter](https://github.com/tscircuit/tscircuit-autorouter)

| PR # | Impact | Rating | Contributor | Description |
|------|--------|--------|-------------|-------------|
| [#4261](https://github.com/tscircuit/tscircuit-autorouter/pull/4261) | 🐳 Major | ⭐⭐⭐ | ShiboSoftwareDev | Adds previous-plan seeding to pipeline 9 routing, reopening affected neighboring routes when a seed no longer fits, and preserving shared vias through repair. The H616 repro verifies successful solving, seeded routes, complete net coverage, no relaxed DRC errors, and an SVG snapshot; a focused feature test also checks shared-via rejoining. |
| [#4266](https://github.com/tscircuit/tscircuit-autorouter/pull/4266) | 🐙 Minor | ⭐⭐ | ShiboSoftwareDev | Fixes a worker-mode routing-budget handoff in the autorouter so the H616 eight-layer routing phase completes consistently with inline solving. |
| [#4264](https://github.com/tscircuit/tscircuit-autorouter/pull/4264) | 🐙 Minor | ⭐⭐ | ShiboSoftwareDev | Reuses connected fixed vias when forming later branches, accounting for the existing vias drilled span and avoiding unnecessary new-via clearance requirements. Adds focused solver and clearance tests for valid attachments, exclusions, through-via layer behavior, and preserving fixed copper. |
| [#4260](https://github.com/tscircuit/tscircuit-autorouter/pull/4260) | 🐙 Minor | ⭐⭐ | ShiboSoftwareDev | Adds autorouter support for routing around fixed copper, replanning blocked routes, exact rerouting near immutable copper, and routing to via-in-pad terminals. The change adds focused feature tests and updates board-routing outputs; it also increases runtime substantially on several reported tests. |

<details>
<summary>🐌 Tiny Contributions (16)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#4285](https://github.com/tscircuit/tscircuit-autorouter/pull/4285) | 🐌 Tiny | imrishabh18 | Updates the tscircuitrepair04 dependency pin to incorporate an upstream through-viacopper-pour clearance fix, and updates the Bluetooth gamepad regression test and SVG snapshot. No production implementation is changed in this repository. |
| [#4286](https://github.com/tscircuit/tscircuit-autorouter/pull/4286) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.1179 to 0.0.1180; no implementation changes are included. |
| [#4283](https://github.com/tscircuit/tscircuit-autorouter/pull/4283) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.1178 to 0.0.1179; no implementation changes are included. |
| [#4279](https://github.com/tscircuit/tscircuit-autorouter/pull/4279) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.1177 to 0.0.1178; no runtime implementation changes are shown. |
| [#4278](https://github.com/tscircuit/tscircuit-autorouter/pull/4278) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.1176 to 0.0.1177; no implementation changes are included. |
| [#4271](https://github.com/tscircuit/tscircuit-autorouter/pull/4271) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.1175 to 0.0.1176; no implementation or test changes are included. |
| [#4270](https://github.com/tscircuit/tscircuit-autorouter/pull/4270) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.1174 to 0.0.1175; no implementation changes are included. |
| [#4268](https://github.com/tscircuit/tscircuit-autorouter/pull/4268) | 🐌 Tiny | tscircuitbot | Automated package version bump from 0.0.1173 to 0.0.1174; no runtime implementation changes. |
| [#4263](https://github.com/tscircuit/tscircuit-autorouter/pull/4263) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.1172 to 0.0.1173; no implementation changes are included. |
| [#4275](https://github.com/tscircuit/tscircuit-autorouter/pull/4275) | 🐌 Tiny | ShiboSoftwareDev | Updates the trace-simplification and power-trace-expander dependency pins and adds Game Boy assertions that two supply nets retain 0.4 mm wire width. No production implementation changes are shown in this repository. |
| [#4281](https://github.com/tscircuit/tscircuit-autorouter/pull/4281) | 🐌 Tiny | ShiboSoftwareDev | Updates Pipeline 9 BGA escape routing to handle shared physical terminals and pass the boards default via-copper spacing to the escape solver. The ButterStick handoff now routes without moving supplied bus paths, and a focused test checks default-clearance DRC results. |
| [#4280](https://github.com/tscircuit/tscircuit-autorouter/pull/4280) | 🐌 Tiny | ShiboSoftwareDev | Adds a real-board ButterStick reproduction showing Pipeline 9 failing to route DDR_050 after the coupled buses are accepted. It changes no production behavior. |
| [#4276](https://github.com/tscircuit/tscircuit-autorouter/pull/4276) | 🐌 Tiny | ShiboSoftwareDev | Moves BGA escape routing into preloaded-copper processing so reachable terminals can be planned before port planning rejects them, then reuses the validated board plan during detailed routing. Adds handling for shared-pad branches and propagates child-router failures. |
| [#4265](https://github.com/tscircuit/tscircuit-autorouter/pull/4265) | 🐌 Tiny | ShiboSoftwareDev | Adds a focused H616 eight-layer reproduction showing that solving with four workers fails at route stitching, while the corresponding inline solve routes. It asserts the worker solves failure and error text and records an SVG snapshot; it does not change the solver implementation. |
| [#4269](https://github.com/tscircuit/tscircuit-autorouter/pull/4269) | 🐌 Tiny | ShiboSoftwareDev | Removes three expensive autorouter tests whose cases are already covered by retained tests, deletes an unused fixture, and moves the plan-reuse assertion into the retained H616 worker test. This reduces redundant test work without changing runtime behavior. |
| [#4259](https://github.com/tscircuit/tscircuit-autorouter/pull/4259) | 🐌 Tiny | ShiboSoftwareDev | Adds three H616 autorouter reproductions covering routing failure beside fixed DDR copper, iteration exhaustion without via-in-pad lands, and an excessive clock-tap detour. Includes compressed routing fixtures, behavioral assertions, and SVG snapshots; no implementation fix is included. |

</details>

### [tscircuit/bus-lanes-solver](https://github.com/tscircuit/bus-lanes-solver)

| PR # | Impact | Rating | Contributor | Description |
|------|--------|--------|-------------|-------------|
| [#331](https://github.com/tscircuit/bus-lanes-solver/pull/331) | 🐙 Minor | ⭐⭐ | ShiboSoftwareDev | Fixes coupled-pair routing so emitted wire points contain only coordinates and the selected layer, rather than inheriting terminal layer domains. This prevents the fixed-layer validator from rejecting valid routed copper. |
| [#327](https://github.com/tscircuit/bus-lanes-solver/pull/327) | 🐙 Minor | ⭐⭐ | ShiboSoftwareDev | Fixes surface-router congestion indexing by using rounded-up projected grid dimensions, preventing penalties from shifting between cells or omitting the final row or column. A focused test now confirms equivalent projected grids produce the same route. |

<details>
<summary>🐌 Tiny Contributions (20)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#360](https://github.com/tscircuit/bus-lanes-solver/pull/360) | 🐌 Tiny | imrishabh18 | Adds baseline tests and SVG snapshots for saved Allwinner H3 and Zynq 7020 DDR3 routes, checking via counts, endpoint connectivity, and copper clearance. No solver implementation changes. |
| [#350](https://github.com/tscircuit/bus-lanes-solver/pull/350) | 🐌 Tiny | AnasSarkiz | Updates bus-lane envelope compaction to compare each candidates exterior pair coupling against the accepted route, allowing tighter candidates that preserve existing separation while rejecting any further regression. Reports reduced envelope area, runtime, and vias on i.MX6 and H616 without changing reported skew or DRC results. |
| [#349](https://github.com/tscircuit/bus-lanes-solver/pull/349) | 🐌 Tiny | AnasSarkiz | Adds a focused i.MX6 compaction bug reproduction using captured routing input and accepted traces. It demonstrates that a smaller, valid candidate preserves the accepted routes pair-spacing reports, yet compaction keeps the larger accepted envelope because two pairs are unmatched. |
| [#358](https://github.com/tscircuit/bus-lanes-solver/pull/358) | 🐌 Tiny | ShiboSoftwareDev | Improves coupled-pair routing by planning pair corridors with pad escapes, aligning undirected pair endpoints, and avoiding via sites that intersect their own source pad. Adds focused tests for reversed pair-terminal order and the A13 source-pad drill case. |
| [#347](https://github.com/tscircuit/bus-lanes-solver/pull/347) | 🐌 Tiny | ShiboSoftwareDev | Adds routing support for independently named paths on a shared electrical net to attach branches to verified existing copper, while preserving supplied paths and respecting actual signal layers. Includes a ButterStick reproduction and focused routing validation. |
| [#346](https://github.com/tscircuit/bus-lanes-solver/pull/346) | 🐌 Tiny | ShiboSoftwareDev | Adds a runnable ButterStick routing reproduction and compressed input fixture for the coupled-memory bus request. It makes no production changes; the script reports whether routing completes within the 120-second budget. |
| [#343](https://github.com/tscircuit/bus-lanes-solver/pull/343) | 🐌 Tiny | ShiboSoftwareDev | Fixes differential-pair routing through shared tuning banks by rounding shared centerline corners before offsetting the rails, preserving their spacing. Coupling measurement now refines uncertain intervals when a coarse estimate would reject the declared limit. Adds focused geometry and coupling tests and a captured i.MX6 reproduction runner. |
| [#339](https://github.com/tscircuit/bus-lanes-solver/pull/339) | 🐌 Tiny | ShiboSoftwareDev | Changes bus-lane routing so matched buses can use a shared permitted carrier and coupled reference, with carrier search also used to shorten bus outliers. The PR reports successful iCEPi routing and preserved results across existing cases. |
| [#342](https://github.com/tscircuit/bus-lanes-solver/pull/342) | 🐌 Tiny | ShiboSoftwareDev | Optimizes differential-pair escape search by stopping after a failed end and uses a cheaper conservative bound in the copper index. The reported routing results are mixed by sample, with validation outcomes retained; the change is in bus-lanes-solver, not tscircuitcore. |
| [#340](https://github.com/tscircuit/bus-lanes-solver/pull/340) | 🐌 Tiny | ShiboSoftwareDev | Removes the skew-reference condition that prevented ordinary range-constrained buses from receiving grid-jog cleanup, while preserving the self-clearance deferral. The PR reports faster OrangeCrab rendering and improved H616 connectivity; the change is limited to an existing solver condition. |
| [#338](https://github.com/tscircuit/bus-lanes-solver/pull/338) | 🐌 Tiny | ShiboSoftwareDev | Enables bounded package handoffs by default when a differential pair declares maxUncoupledLength, while preserving an explicit false override. Adds a captured H616 negotiation test that verifies the pair routes and its exterior spacing report matches the declared constraint; updates three completed-route SVG snapshots. |
| [#330](https://github.com/tscircuit/bus-lanes-solver/pull/330) | 🐌 Tiny | ShiboSoftwareDev | Adds a fallback for failed sequential multi-terminal routing: fresh pad escapes are reserved together, then primary paths and taps are negotiated as branches. It also preserves shared-net copper ownership, permitted carrier layers, and route annotations during joiningrefinement. |
| [#337](https://github.com/tscircuit/bus-lanes-solver/pull/337) | 🐌 Tiny | ShiboSoftwareDev | Updates the pinned fanout-solver commit while npm provenance publication is unavailable. The PR states that the old and new commits have identical lib trees, so routing implementation is unchanged. |
| [#335](https://github.com/tscircuit/bus-lanes-solver/pull/335) | 🐌 Tiny | ShiboSoftwareDev | Removes a redundant H616 escape-site test, its snapshot, and its AGENTS.md entry. The PR says the retained staged test uses the same input, makes the same checks, and produces a byte-identical snapshot, while saving about 313 seconds of test time. No solver implementation changes. |
| [#332](https://github.com/tscircuit/bus-lanes-solver/pull/332) | 🐌 Tiny | ShiboSoftwareDev | Updates bus-lanes-solver routing to plan coupled-pair corridors around actual endpoint pads, reuse connected copper for branch handoffs, and coordinate bounded routes before independent insertions. Adds helper logic and adjusts surface-timing and escape handling; updates the fanout-solver reference. |
| [#324](https://github.com/tscircuit/bus-lanes-solver/pull/324) | 🐌 Tiny | ShiboSoftwareDev | Fixes coupled-corridor tuning so a failed cheap probe does not suppress the full-budget fallback, and calculates matching ceilings from the coupling-repaired routes. Adds a focused OrangeCrab routing regression test and SVG snapshot. |
| [#329](https://github.com/tscircuit/bus-lanes-solver/pull/329) | 🐌 Tiny | ShiboSoftwareDev | Updates automatic escape-site reservation so staged requests on via-in-pad boards reserve sites, fixing the H616 first-stage routing failure. Adds focused routing, DRC, coupling, skew, and board-snapshot assertions. |
| [#326](https://github.com/tscircuit/bus-lanes-solver/pull/326) | 🐌 Tiny | ShiboSoftwareDev | Adds a runnable H3 surface-routing reproduction showing that equivalent congestion-grid extents produce different routes. The PR changes only the test and fixture; the routing fix is not included. |
| [#323](https://github.com/tscircuit/bus-lanes-solver/pull/323) | 🐌 Tiny | ShiboSoftwareDev | Adds a runnable OrangeCrab Bus Lanes regression reproduction using a captured 49-connection input. The solver is expected to fail matching with insufficient tuning clearance; no production implementation is changed. |
| [#328](https://github.com/tscircuit/bus-lanes-solver/pull/328) | 🐌 Tiny | ShiboSoftwareDev | Adds a focused H616 staged-bus failure reproduction for the data-byte routing request Core sends with automatic escape-site reservations. The test-only change asserts the solver remains unsolved with the reported error and records the labeled failure snapshot; it does not fix the solver. |

</details>

### [tscircuit/motorcontrol](https://github.com/tscircuit/motorcontrol)


<details>
<summary>🐌 Tiny Contributions (10)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#84](https://github.com/tscircuit/motorcontrol/pull/84) | 🐌 Tiny | imrishabh18 | Adds Rev S NEMA23 enclosure covers and spacer assets designed around the wider WJ250B terminal and taller capacitor, with revised roof, wire-exit, and installation clearances. Updates the README and generated assets page to distinguish Rev S from the earlier Rev N enclosure. |
| [#82](https://github.com/tscircuit/motorcontrol/pull/82) | 🐌 Tiny | seveibar | Moves the Shop link into the main navigation as a plain link, removes the separate Buy Motors button, and adjusts mobile navigation spacing. |
| [#81](https://github.com/tscircuit/motorcontrol/pull/81) | 🐌 Tiny | seveibar | Adds a Buy Motors link to the Motorcontrol site navigation, opening the product page in a new tab. This is a small user-facing UI change, not a new page or component. |
| [#80](https://github.com/tscircuit/motorcontrol/pull/80) | 🐌 Tiny | seveibar | Adds two downloadable and previewable NEMA17 covers with 2 mm roofs, preserving the existing 0.54 mm STL URLs and checksums. Updates the catalog and asset page to identify roof thicknesses, and extends mesh checks to cover all four roof and rib thickness combinations. |
| [#77](https://github.com/tscircuit/motorcontrol/pull/77) | 🐌 Tiny | seveibar | Adds two downloadable and previewable NEMA17 thin-roof cover models, catalog metadata, and an Assets-page section. The covers are described as PCB-matched, with a plain variant and a rib-reinforced variant; physical fit is unverified. |
| [#79](https://github.com/tscircuit/motorcontrol/pull/79) | 🐌 Tiny | seveibar | Adds a setup-video link to the disconnected-motor screen and an Instructions link to the shared header, with responsive header adjustments and a locally stored thumbnail. |
| [#78](https://github.com/tscircuit/motorcontrol/pull/78) | 🐌 Tiny | seveibar | Expands the motor-control dashboard with per-motor keyboard schemes and custom-key persistence, ramp and microstepping menus, coil-current charts, and a board-reported status light. Also updates the simulators motor telemetry and validation behavior. |
| [#75](https://github.com/tscircuit/motorcontrol/pull/75) | 🐌 Tiny | seveibar | Replaces the motorcontrol home page with a Motors app for connecting and controlling motors, adds a Firmware page, and retains legacy pages under navigation. Includes device-layer behavior for power requests, motor modes, simulated motors, and firmware updates, plus desktop serial-bridge changes. |
| [#72](https://github.com/tscircuit/motorcontrol/pull/72) | 🐌 Tiny | seveibar | Updates the NEMA17 enclosure cover to add chamfered lead-ins to its four M3 mounting pockets, rebuilds the STEPSTL assets, and updates the asset catalog and documentation. |
| [#41](https://github.com/tscircuit/motorcontrol/pull/41) | 🐌 Tiny | seveibar | Adds a DRV8825-PD firmware target with INA226 voltage sensing, POWER_GOOD qualification, fault alarms, and live telemetry; updates dashboard displays and ships the firmware image. Adds idle-holding capability support for this target and tests for sensing, power-loss protection, alarms, and UI reporting. |

</details>

### [tscircuit/tscircuit](https://github.com/tscircuit/tscircuit)


<details>
<summary>🐌 Tiny Contributions (97)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#6790](https://github.com/tscircuit/tscircuit/pull/6790) | 🐌 Tiny | tscircuitbot | Bumps the package version from 0.0.3363 to 0.0.3364; no implementation changes. |
| [#6789](https://github.com/tscircuit/tscircuit/pull/6789) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcli dependency from 0.1.2511 to 0.1.2512; no implementation change is shown. |
| [#6788](https://github.com/tscircuit/tscircuit/pull/6788) | 🐌 Tiny | tscircuitbot | Bumps the package version from 0.0.3362 to 0.0.3363. |
| [#6787](https://github.com/tscircuit/tscircuit/pull/6787) | 🐌 Tiny | tscircuitbot | Automated dependency update: raises tscircuitcore from 0.0.2534 to 0.0.2535. |
| [#6786](https://github.com/tscircuit/tscircuit/pull/6786) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.3361 to 0.0.3362; no implementation changes are included. |
| [#6785](https://github.com/tscircuit/tscircuit/pull/6785) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcli dependency from 0.1.2510 to 0.1.2511; no implementation changes are shown. |
| [#6784](https://github.com/tscircuit/tscircuit/pull/6784) | 🐌 Tiny | tscircuitbot | Bumps the package version from 0.0.3360 to 0.0.3361; no implementation changes are included. |
| [#6783](https://github.com/tscircuit/tscircuit/pull/6783) | 🐌 Tiny | tscircuitbot | Automated package update for tscircuitcli; no implementation diff is available to assess. |
| [#6782](https://github.com/tscircuit/tscircuit/pull/6782) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.3359 to 0.0.3360; no project functionality changes. |
| [#6781](https://github.com/tscircuit/tscircuit/pull/6781) | 🐌 Tiny | tscircuitbot | Automated dependency update; no implementation changes are shown. |
| [#6780](https://github.com/tscircuit/tscircuit/pull/6780) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.3358 to 0.0.3359; no runtime implementation changes are shown. |
| [#6779](https://github.com/tscircuit/tscircuit/pull/6779) | 🐌 Tiny | tscircuitbot | Automated package update; no implementation diff is available to evaluate. |
| [#6778](https://github.com/tscircuit/tscircuit/pull/6778) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.3357 to 0.0.3358; no implementation changes are shown. |
| [#6777](https://github.com/tscircuit/tscircuit/pull/6777) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcli and tscircuitcore dependency versions; no implementation changes are shown. |
| [#6776](https://github.com/tscircuit/tscircuit/pull/6776) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.3356 to 0.0.3357; no implementation changes. |
| [#6775](https://github.com/tscircuit/tscircuit/pull/6775) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcli dependency from 0.1.2508 to 0.1.2509; no implementation changes are shown. |
| [#6774](https://github.com/tscircuit/tscircuit/pull/6774) | 🐌 Tiny | tscircuitbot | Bumps the package version from 0.0.3355 to 0.0.3356. |
| [#6773](https://github.com/tscircuit/tscircuit/pull/6773) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcli dependency from 0.1.2507 to 0.1.2508. |
| [#6772](https://github.com/tscircuit/tscircuit/pull/6772) | 🐌 Tiny | tscircuitbot | Bumps the package version from 0.0.3354 to 0.0.3355; no implementation changes are included. |
| [#6771](https://github.com/tscircuit/tscircuit/pull/6771) | 🐌 Tiny | tscircuitbot | Automated update to tscircuitcli; no implementation diff is available to assess. |
| [#6770](https://github.com/tscircuit/tscircuit/pull/6770) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.3353 to 0.0.3354; no implementation changes are included. |
| [#6769](https://github.com/tscircuit/tscircuit/pull/6769) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcore, tscircuitrunframe, and circuit-json dependency versions; no implementation changes are included. |
| [#6757](https://github.com/tscircuit/tscircuit/pull/6757) | 🐌 Tiny | tscircuitbot | Bumps the package version from 0.0.3347 to 0.0.3348; no implementation changes are included. |
| [#6765](https://github.com/tscircuit/tscircuit/pull/6765) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.3351 to 0.0.3352; no implementation changes are included. |
| [#6761](https://github.com/tscircuit/tscircuit/pull/6761) | 🐌 Tiny | tscircuitbot | Automated package version bump from 0.0.3349 to 0.0.3350; no implementation changes. |
| [#6756](https://github.com/tscircuit/tscircuit/pull/6756) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcore and tscircuitcapacity-autorouter dependency versions; no implementation changes are included. |
| [#6767](https://github.com/tscircuit/tscircuit/pull/6767) | 🐌 Tiny | tscircuitbot | Bumps the package version from 0.0.3352 to 0.0.3353; no runtime implementation changes are shown. |
| [#6763](https://github.com/tscircuit/tscircuit/pull/6763) | 🐌 Tiny | tscircuitbot | Bumps the package version from 0.0.3350 to 0.0.3351; no implementation changes are included. |
| [#6760](https://github.com/tscircuit/tscircuit/pull/6760) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcli dependency from 0.1.2506 to 0.1.2507; no implementation changes are included. |
| [#6759](https://github.com/tscircuit/tscircuit/pull/6759) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.3348 to 0.0.3349; no runtime implementation changes are included. |
| [#6766](https://github.com/tscircuit/tscircuit/pull/6766) | 🐌 Tiny | tscircuitbot | Automated dependency update; no implementation changes are shown. |
| [#6758](https://github.com/tscircuit/tscircuit/pull/6758) | 🐌 Tiny | tscircuitbot | Automated package update; no implementation diff is available to assess. |
| [#6764](https://github.com/tscircuit/tscircuit/pull/6764) | 🐌 Tiny | tscircuitbot | Updates the capacity autorouter, core, and runframe package versions; no repository implementation changes are shown. |
| [#6755](https://github.com/tscircuit/tscircuit/pull/6755) | 🐌 Tiny | tscircuitbot | Bumps the package version from 0.0.3346 to 0.0.3347; no project functionality changes are shown. |
| [#6753](https://github.com/tscircuit/tscircuit/pull/6753) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.3345 to 0.0.3346; no implementation changes. |
| [#6752](https://github.com/tscircuit/tscircuit/pull/6752) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcore dependency from 0.0.2528 to 0.0.2529; no implementation changes are included. |
| [#6751](https://github.com/tscircuit/tscircuit/pull/6751) | 🐌 Tiny | tscircuitbot | Automated package version bump from 0.0.3344 to 0.0.3345; no implementation changes. |
| [#6750](https://github.com/tscircuit/tscircuit/pull/6750) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe dependency from 0.0.3394 to 0.0.3395; no implementation changes are shown. |
| [#6754](https://github.com/tscircuit/tscircuit/pull/6754) | 🐌 Tiny | tscircuitbot | Automated update of tscircuit dependencies; no implementation changes are shown. |
| [#6744](https://github.com/tscircuit/tscircuit/pull/6744) | 🐌 Tiny | tscircuitbot | Updates the versions of tscircuitcore, tscircuitprops, and circuit-json. No implementation changes are shown. |
| [#6749](https://github.com/tscircuit/tscircuit/pull/6749) | 🐌 Tiny | tscircuitbot | Bumps the package version from 0.0.3343 to 0.0.3344; no runtime code changes are included. |
| [#6747](https://github.com/tscircuit/tscircuit/pull/6747) | 🐌 Tiny | tscircuitbot | Automated package version bump from 0.0.3342 to 0.0.3343; no implementation changes. |
| [#6745](https://github.com/tscircuit/tscircuit/pull/6745) | 🐌 Tiny | tscircuitbot | Bumps the package version from 0.0.3341 to 0.0.3342; no implementation changes are included. |
| [#6741](https://github.com/tscircuit/tscircuit/pull/6741) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.3340 to 0.0.3341; no implementation changes are shown. |
| [#6740](https://github.com/tscircuit/tscircuit/pull/6740) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcli dependency from 0.1.2504 to 0.1.2505; no implementation changes are shown. |
| [#6739](https://github.com/tscircuit/tscircuit/pull/6739) | 🐌 Tiny | tscircuitbot | Automated package version bump from 0.0.3339 to 0.0.3340; no implementation changes. |
| [#6737](https://github.com/tscircuit/tscircuit/pull/6737) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.3338 to 0.0.3339; no implementation changes. |
| [#6736](https://github.com/tscircuit/tscircuit/pull/6736) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcore dependency from 0.0.2523 to 0.0.2526. |
| [#6746](https://github.com/tscircuit/tscircuit/pull/6746) | 🐌 Tiny | tscircuitbot | Automated update of tscircuitcli; the available diff shows no implementation changes. |
| [#6738](https://github.com/tscircuit/tscircuit/pull/6738) | 🐌 Tiny | tscircuitbot | Automated package update; no implementation diff is available to assess. |
| [#6748](https://github.com/tscircuit/tscircuit/pull/6748) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcli dependency from 0.1.2505 to 0.1.2506; no implementation changes are shown. |
| [#6734](https://github.com/tscircuit/tscircuit/pull/6734) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcore dependency from 0.0.2522 to 0.0.2523; no implementation changes are included. |
| [#6722](https://github.com/tscircuit/tscircuit/pull/6722) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe dependency from 0.0.3392 to 0.0.3394; no implementation changes are shown. |
| [#6714](https://github.com/tscircuit/tscircuit/pull/6714) | 🐌 Tiny | tscircuitbot | Updates versions of several tscircuit packages in package.json; no in-repository implementation changes are shown. |
| [#6733](https://github.com/tscircuit/tscircuit/pull/6733) | 🐌 Tiny | tscircuitbot | Bumps the package version from 0.0.3336 to 0.0.3337; no implementation changes. |
| [#6728](https://github.com/tscircuit/tscircuit/pull/6728) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcli dependency from 0.1.2503 to 0.1.2504; no implementation changes are shown. |
| [#6727](https://github.com/tscircuit/tscircuit/pull/6727) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.3333 to 0.0.3334; no runtime implementation changes are included. |
| [#6725](https://github.com/tscircuit/tscircuit/pull/6725) | 🐌 Tiny | tscircuitbot | Bumps the package version from 0.0.3332 to 0.0.3333; no implementation changes are shown. |
| [#6723](https://github.com/tscircuit/tscircuit/pull/6723) | 🐌 Tiny | tscircuitbot | Bumps the package version from 0.0.3331 to 0.0.3332; no implementation changes. |
| [#6716](https://github.com/tscircuit/tscircuit/pull/6716) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval and tscircuitrunframe dependency versions; no implementation changes are included. |
| [#6732](https://github.com/tscircuit/tscircuit/pull/6732) | 🐌 Tiny | tscircuitbot | Automated package update for tscircuitcore; no implementation diff is available to assess. |
| [#6731](https://github.com/tscircuit/tscircuit/pull/6731) | 🐌 Tiny | tscircuitbot | Bumps the package version from 0.0.3335 to 0.0.3336; no implementation changes are shown. |
| [#6730](https://github.com/tscircuit/tscircuit/pull/6730) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcore, tscircuitcapacity-autorouter, and tscircuitfanout-solver package versions. |
| [#6726](https://github.com/tscircuit/tscircuit/pull/6726) | 🐌 Tiny | tscircuitbot | Automated package update for tscircuitcli; no implementation diff is available. |
| [#6724](https://github.com/tscircuit/tscircuit/pull/6724) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcli dependency from 0.1.2502 to 0.1.2503; no other changes are shown. |
| [#6721](https://github.com/tscircuit/tscircuit/pull/6721) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.3330 to 0.0.3331; no implementation changes are included. |
| [#6720](https://github.com/tscircuit/tscircuit/pull/6720) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval and tscircuitrunframe dependency versions; no implementation changes are shown. |
| [#6719](https://github.com/tscircuit/tscircuit/pull/6719) | 🐌 Tiny | tscircuitbot | Automated package version bump from 0.0.3329 to 0.0.3330; no implementation changes. |
| [#6718](https://github.com/tscircuit/tscircuit/pull/6718) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcore dependency from 0.0.2520 to 0.0.2521; no implementation changes are shown. |
| [#6717](https://github.com/tscircuit/tscircuit/pull/6717) | 🐌 Tiny | tscircuitbot | Automated package version bump from 0.0.3328 to 0.0.3329; no implementation changes. |
| [#6735](https://github.com/tscircuit/tscircuit/pull/6735) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.3337 to 0.0.3338; no runtime implementation changes are included. |
| [#6729](https://github.com/tscircuit/tscircuit/pull/6729) | 🐌 Tiny | tscircuitbot | Automated package version bump from 0.0.3334 to 0.0.3335; no implementation changes. |
| [#6715](https://github.com/tscircuit/tscircuit/pull/6715) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.3327 to 0.0.3328; no runtime implementation changes. |
| [#6693](https://github.com/tscircuit/tscircuit/pull/6693) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.3318 to 0.0.3319; no implementation changes. |
| [#6712](https://github.com/tscircuit/tscircuit/pull/6712) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcore and tscircuitcapacity-autorouter dependency versions; no implementation changes are shown. |
| [#6711](https://github.com/tscircuit/tscircuit/pull/6711) | 🐌 Tiny | tscircuitbot | Automated package version bump from 0.0.3325 to 0.0.3326; no implementation changes. |
| [#6710](https://github.com/tscircuit/tscircuit/pull/6710) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcli dependency from 0.1.2501 to 0.1.2502; no implementation changes are shown. |
| [#6709](https://github.com/tscircuit/tscircuit/pull/6709) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.3324 to 0.0.3325; no runtime implementation changes. |
| [#6708](https://github.com/tscircuit/tscircuit/pull/6708) | 🐌 Tiny | tscircuitbot | Updates package versions for tscircuitcli, tscircuitcore, tscircuiteval, and tscircuitrunframe; no implementation changes are shown. |
| [#6704](https://github.com/tscircuit/tscircuit/pull/6704) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.3323 to 0.0.3324; no implementation changes are included. |
| [#6703](https://github.com/tscircuit/tscircuit/pull/6703) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcore, tscircuiteval, and tscircuitrunframe dependency versions. |
| [#6702](https://github.com/tscircuit/tscircuit/pull/6702) | 🐌 Tiny | tscircuitbot | Bumps the package version from 0.0.3322 to 0.0.3323; no implementation or project functionality changes are shown. |
| [#6700](https://github.com/tscircuit/tscircuit/pull/6700) | 🐌 Tiny | tscircuitbot | Automated package version bump from 0.0.3321 to 0.0.3322; it changes no runtime implementation. |
| [#6699](https://github.com/tscircuit/tscircuit/pull/6699) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcore, tscircuiteval, and tscircuitrunframe dependency versions; no implementation changes are shown. |
| [#6697](https://github.com/tscircuit/tscircuit/pull/6697) | 🐌 Tiny | tscircuitbot | Bumps the package version from 0.0.3320 to 0.0.3321; no implementation changes. |
| [#6696](https://github.com/tscircuit/tscircuit/pull/6696) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcli dependency from 0.1.2498 to 0.1.2499; no implementation changes are shown. |
| [#6694](https://github.com/tscircuit/tscircuit/pull/6694) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe dependency from 0.0.3381 to 0.0.3382; no implementation changes are shown. |
| [#6692](https://github.com/tscircuit/tscircuit/pull/6692) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval and tscircuitrunframe dependency versions; no implementation changes are shown. |
| [#6691](https://github.com/tscircuit/tscircuit/pull/6691) | 🐌 Tiny | tscircuitbot | Bumps the package version from 0.0.3316 to 0.0.3318; no implementation changes are included. |
| [#6690](https://github.com/tscircuit/tscircuit/pull/6690) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcore dependency from 0.0.2513 to 0.0.2514; no implementation changes are included. |
| [#6688](https://github.com/tscircuit/tscircuit/pull/6688) | 🐌 Tiny | tscircuitbot | Automated dependency version updates, including tscircuitcore and related packages. |
| [#6687](https://github.com/tscircuit/tscircuit/pull/6687) | 🐌 Tiny | tscircuitbot | Bumps the package version from 0.0.3315 to 0.0.3316; no implementation changes. |
| [#6713](https://github.com/tscircuit/tscircuit/pull/6713) | 🐌 Tiny | tscircuitbot | Bumps the package version in package.json from 0.0.3326 to 0.0.3327; no implementation changes are included. |
| [#6701](https://github.com/tscircuit/tscircuit/pull/6701) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcli dependency from 0.1.2499 to 0.1.2500; no implementation changes are shown. |
| [#6695](https://github.com/tscircuit/tscircuit/pull/6695) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.3319 to 0.0.3320; no implementation changes are included. |
| [#6762](https://github.com/tscircuit/tscircuit/pull/6762) | 🐌 Tiny | rushabhcodes | Updates the circuit-to-svg dependency from 0.0.475 to 0.0.477 and refreshes the lockfile to make the newer renderer available to the CLI integration. |
| [#6686](https://github.com/tscircuit/tscircuit/pull/6686) | 🐌 Tiny | 0hmX | Updates the dependency workflow to open a pull request and enable auto-merge instead of pushing directly to protected main, restoring the automated update path after required checks pass. |

</details>

### [tscircuit/circuit-json](https://github.com/tscircuit/circuit-json)


<details>
<summary>🐌 Tiny Contributions (9)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#1107](https://github.com/tscircuit/circuit-json/pull/1107) | 🐌 Tiny | tscircuitbot | Updates the circuit-json package version from 0.0.571 to 0.0.572; no other changes are shown. |
| [#1098](https://github.com/tscircuit/circuit-json/pull/1098) | 🐌 Tiny | tscircuitbot | Updates the circuit-json package version from 0.0.569 to 0.0.571; no implementation changes are included. |
| [#1091](https://github.com/tscircuit/circuit-json/pull/1091) | 🐌 Tiny | tscircuitbot | Updates the circuit-json package version from 0.0.567 to 0.0.568; no implementation changes are included. |
| [#1092](https://github.com/tscircuit/circuit-json/pull/1092) | 🐌 Tiny | tscircuitbot | Automated version bump from 0.0.568 to 0.0.569 in package.json; no implementation changes. |
| [#1106](https://github.com/tscircuit/circuit-json/pull/1106) | 🐌 Tiny | 0hmX | Adds optional frequency-indexed dielectric characteristics to soldermask and dielectric stackup layers, with schema validation for positive frequencies and valid optional permittivityloss values. Also permits zero-thickness soldermask to represent bare copper and documents the fields. |
| [#1090](https://github.com/tscircuit/circuit-json/pull/1090) | 🐌 Tiny | 0hmX | Relaxes simulation-record schemas by accepting unknown object keys and removing minimum-length constraints from strings and arrays. Updates tests to remove assertions that previously expected those inputs to be rejected. |
| [#1096](https://github.com/tscircuit/circuit-json/pull/1096) | 🐌 Tiny | 0hmX | Restores specialized return-current asset validators and exports. Field assets accept JSON or gzip; heatmap assets accept PNG or WebP, with nonempty paths, valid URLs, and matching MIME types for embedded data URLs. |
| [#1084](https://github.com/tscircuit/circuit-json/pull/1084) | 🐌 Tiny | 0hmX | Replaces simulation-specific IBIS, return-current field, and heatmap asset schemas with the shared asset schema, removing specialized path, MIME-type, and data-URL validation. Deletes the simulation-specific asset schema and updates the documentation. |
| [#1081](https://github.com/tscircuit/circuit-json/pull/1081) | 🐌 Tiny | seveibar | Adds authored-datasheet document and block schemas to Circuit JSON, including native schematic figure elements, table rows, text runs, plots, and validation constraints. Registers the new records in the any_circuit_element union and documents the format. |

</details>

### [tscircuit/tscircuit.com](https://github.com/tscircuit/tscircuit.com)


<details>
<summary>🐌 Tiny Contributions (27)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#6231](https://github.com/tscircuit/tscircuit.com/pull/6231) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe dependency from 0.0.3394 to 0.0.3395; no implementation changes are shown. |
| [#6229](https://github.com/tscircuit/tscircuit.com/pull/6229) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe dependency from 0.0.3393 to 0.0.3394; no other changes are shown. |
| [#6221](https://github.com/tscircuit/tscircuit.com/pull/6221) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval dependency from 0.0.1894 to 0.0.1895; no implementation changes are included. |
| [#6226](https://github.com/tscircuit/tscircuit.com/pull/6226) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe dependency from 0.0.3392 to 0.0.3393; no implementation changes are shown. |
| [#6223](https://github.com/tscircuit/tscircuit.com/pull/6223) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe dependency from 0.0.3390 to 0.0.3391; no implementation changes are shown. |
| [#6222](https://github.com/tscircuit/tscircuit.com/pull/6222) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe dependency from 0.0.3389 to 0.0.3390. |
| [#6220](https://github.com/tscircuit/tscircuit.com/pull/6220) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe dependency from 0.0.3387 to 0.0.3389. |
| [#6219](https://github.com/tscircuit/tscircuit.com/pull/6219) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval dependency from 0.0.1893 to 0.0.1894; no implementation changes are shown. |
| [#6224](https://github.com/tscircuit/tscircuit.com/pull/6224) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe dependency from 0.0.3391 to 0.0.3392; no implementation changes are included. |
| [#6214](https://github.com/tscircuit/tscircuit.com/pull/6214) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe dependency from 0.0.3384 to 0.0.3385; no repository implementation changes are shown. |
| [#6212](https://github.com/tscircuit/tscircuit.com/pull/6212) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe dependency from 0.0.3383 to 0.0.3384; no implementation changes are included. |
| [#6201](https://github.com/tscircuit/tscircuit.com/pull/6201) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval dependency from 0.0.1886 to 0.0.1887; no other changes are shown. |
| [#6217](https://github.com/tscircuit/tscircuit.com/pull/6217) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe dependency from 0.0.3385 to 0.0.3387; no implementation changes are included. |
| [#6216](https://github.com/tscircuit/tscircuit.com/pull/6216) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval dependency from 0.0.1892 to 0.0.1893; no implementation changes are shown. |
| [#6215](https://github.com/tscircuit/tscircuit.com/pull/6215) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval dependency from 0.0.1891 to 0.0.1892. |
| [#6213](https://github.com/tscircuit/tscircuit.com/pull/6213) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval dependency from 0.0.1890 to 0.0.1891; no implementation changes are included. |
| [#6211](https://github.com/tscircuit/tscircuit.com/pull/6211) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval dependency from 0.0.1889 to 0.0.1890; no repository implementation changes are shown. |
| [#6210](https://github.com/tscircuit/tscircuit.com/pull/6210) | 🐌 Tiny | tscircuitbot | Updates the pinned versions of tscircuitrunframe and tscircuitschematic-viewer; adds no implementation changes. |
| [#6208](https://github.com/tscircuit/tscircuit.com/pull/6208) | 🐌 Tiny | tscircuitbot | Updates tscircuitrunframe from 0.0.3381 to 0.0.3382; no implementation changes are shown. |
| [#6205](https://github.com/tscircuit/tscircuit.com/pull/6205) | 🐌 Tiny | tscircuitbot | Updates the pinned tscircuitrunframe version from 0.0.3380 to 0.0.3381; no implementation changes are included. |
| [#6204](https://github.com/tscircuit/tscircuit.com/pull/6204) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe dependency from 0.0.3379 to 0.0.3380; no other changes are shown. |
| [#6203](https://github.com/tscircuit/tscircuit.com/pull/6203) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval dependency from 0.0.1887 to 0.0.1888; no implementation changes are shown. |
| [#6202](https://github.com/tscircuit/tscircuit.com/pull/6202) | 🐌 Tiny | tscircuitbot | Updates the tscircuitrunframe dependency from 0.0.3378 to 0.0.3379; no implementation changes are shown. |
| [#6209](https://github.com/tscircuit/tscircuit.com/pull/6209) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval dependency from 0.0.1888 to 0.0.1889. No implementation changes are included. |
| [#6225](https://github.com/tscircuit/tscircuit.com/pull/6225) | 🐌 Tiny | ShiboSoftwareDev | Adds the missing Simulation Charts Viewer dependency, aligns required circuit utility and SVG package versions, and updates Runframe version synchronization to include the viewer. |
| [#6228](https://github.com/tscircuit/tscircuit.com/pull/6228) | 🐌 Tiny | ShiboSoftwareDev | Replaces the saved-circuit previews analog simulation viewer with SimulationChartsViewer, keeping the simulation view mounted and setting its height to 620px. Updates registry-test locators for the new viewer. |
| [#6180](https://github.com/tscircuit/tscircuit.com/pull/6180) | 🐌 Tiny | ShiboSoftwareDev | Adds a TSX usage section to Power Designer, keeps it synchronized with the selected configuration, and updates reference links to open the selected release in Customize. It also improves loading-space stability and updates labels and reference actions. |

</details>

### [tscircuit/eval](https://github.com/tscircuit/eval)


<details>
<summary>🐌 Tiny Contributions (18)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#6272](https://github.com/tscircuit/eval/pull/6272) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.1894 to 0.0.1895; no runtime functionality changes are shown. |
| [#6271](https://github.com/tscircuit/eval/pull/6271) | 🐌 Tiny | tscircuitbot | Updates versions of capacity-autorouter, core, and bus-lanes-solver; no implementation changes are included. |
| [#6275](https://github.com/tscircuit/eval/pull/6275) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.1895 to 0.0.1896; no implementation changes are shown. |
| [#6274](https://github.com/tscircuit/eval/pull/6274) | 🐌 Tiny | tscircuitbot | Automated dependency update: capacity-autorouter 0.0.11730.0.1174 and core 0.0.25190.0.2520. |
| [#6257](https://github.com/tscircuit/eval/pull/6257) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.1889 to 0.0.1890; no implementation changes are included. |
| [#6256](https://github.com/tscircuit/eval/pull/6256) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcore and tscircuitbus-lanes-solver package versions; no implementation or tests are changed. |
| [#6250](https://github.com/tscircuit/eval/pull/6250) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.1887 to 0.0.1888; no implementation changes are shown. |
| [#6269](https://github.com/tscircuit/eval/pull/6269) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.1893 to 0.0.1894; no implementation changes are included. |
| [#6268](https://github.com/tscircuit/eval/pull/6268) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcore dependency from 0.0.2517 to 0.0.2518; no implementation changes are shown. |
| [#6266](https://github.com/tscircuit/eval/pull/6266) | 🐌 Tiny | tscircuitbot | Automated package version bump from 0.0.1892 to 0.0.1893; no runtime behavior changes. |
| [#6265](https://github.com/tscircuit/eval/pull/6265) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcore dependency from 0.0.2516 to 0.0.2517; no repository implementation changes are shown. |
| [#6263](https://github.com/tscircuit/eval/pull/6263) | 🐌 Tiny | tscircuitbot | Automated package version bump from 0.0.1891 to 0.0.1892; no implementation changes. |
| [#6262](https://github.com/tscircuit/eval/pull/6262) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcore dependency from 0.0.2515 to 0.0.2516; no implementation changes are shown. |
| [#6259](https://github.com/tscircuit/eval/pull/6259) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcore dependency from 0.0.2514 to 0.0.2515; no implementation changes are shown. |
| [#6254](https://github.com/tscircuit/eval/pull/6254) | 🐌 Tiny | tscircuitbot | Automated package version bump from 0.0.1888 to 0.0.1889; no implementation changes. |
| [#6253](https://github.com/tscircuit/eval/pull/6253) | 🐌 Tiny | tscircuitbot | Updates several dependency versions and package references. No implementation changes are included. |
| [#6249](https://github.com/tscircuit/eval/pull/6249) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcore dependency from 0.0.2511 to 0.0.2512; no implementation changes are shown. |
| [#6260](https://github.com/tscircuit/eval/pull/6260) | 🐌 Tiny | tscircuitbot | Bumps the package version from 0.0.1890 to 0.0.1891; no implementation changes. |

</details>

### [tscircuit/runframe](https://github.com/tscircuit/runframe)


<details>
<summary>🐌 Tiny Contributions (38)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#6663](https://github.com/tscircuit/runframe/pull/6663) | 🐌 Tiny | tscircuitbot | Bumps the package version from 0.0.3398 to 0.0.3399; no implementation changes are included. |
| [#6662](https://github.com/tscircuit/runframe/pull/6662) | 🐌 Tiny | tscircuitbot | Updates the circuit-json-to-gerber dependency from 0.0.129 to 0.0.131; no implementation changes are shown. |
| [#6660](https://github.com/tscircuit/runframe/pull/6660) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.3397 to 0.0.3398; no runtime implementation changes are included. |
| [#6658](https://github.com/tscircuit/runframe/pull/6658) | 🐌 Tiny | tscircuitbot | Updates the circuit-json-to-kicad dependency from 0.0.284 to 0.0.285; no implementation changes are included. |
| [#6659](https://github.com/tscircuit/runframe/pull/6659) | 🐌 Tiny | tscircuitbot | Automated package version bump from 0.0.3396 to 0.0.3397; no runtime implementation changes. |
| [#6655](https://github.com/tscircuit/runframe/pull/6655) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.3395 to 0.0.3396; no runtime implementation changes are shown. |
| [#6653](https://github.com/tscircuit/runframe/pull/6653) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.3394 to 0.0.3395; no runtime implementation changes. |
| [#6652](https://github.com/tscircuit/runframe/pull/6652) | 🐌 Tiny | tscircuitbot | Updates the circuit-json-to-gerber dependency from 0.0.128 to 0.0.129; no implementation changes are shown. |
| [#6642](https://github.com/tscircuit/runframe/pull/6642) | 🐌 Tiny | tscircuitbot | Bumps the package version from 0.0.3388 to 0.0.3390. |
| [#6651](https://github.com/tscircuit/runframe/pull/6651) | 🐌 Tiny | tscircuitbot | Updates the package version in package.json from 0.0.3393 to 0.0.3394. |
| [#6650](https://github.com/tscircuit/runframe/pull/6650) | 🐌 Tiny | tscircuitbot | Updates the circuit-json-to-kicad dependency from 0.0.283 to 0.0.284; no implementation changes are shown. |
| [#6648](https://github.com/tscircuit/runframe/pull/6648) | 🐌 Tiny | tscircuitbot | Bumps the package version from 0.0.3392 to 0.0.3393; no implementation changes are included. |
| [#6647](https://github.com/tscircuit/runframe/pull/6647) | 🐌 Tiny | tscircuitbot | Updates the circuit-json-to-gerber dependency from 0.0.127 to 0.0.128; no implementation changes are shown. |
| [#6646](https://github.com/tscircuit/runframe/pull/6646) | 🐌 Tiny | tscircuitbot | Automated package version bump from 0.0.3391 to 0.0.3392; no project functionality changes. |
| [#6644](https://github.com/tscircuit/runframe/pull/6644) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.3390 to 0.0.3391; no implementation changes are shown. |
| [#6643](https://github.com/tscircuit/runframe/pull/6643) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval dependency from 0.0.1894 to 0.0.1895; no implementation changes are shown. |
| [#6641](https://github.com/tscircuit/runframe/pull/6641) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval dependency from 0.0.1893 to 0.0.1894; no implementation changes are shown. |
| [#6636](https://github.com/tscircuit/runframe/pull/6636) | 🐌 Tiny | tscircuitbot | Updates the pinned tscircuiteval dependency from 0.0.1890 to 0.0.1891; no implementation changes are shown. |
| [#6633](https://github.com/tscircuit/runframe/pull/6633) | 🐌 Tiny | tscircuitbot | Bumps the package version from 0.0.3383 to 0.0.3384. |
| [#6628](https://github.com/tscircuit/runframe/pull/6628) | 🐌 Tiny | tscircuitbot | Automated package version bump from 0.0.3381 to 0.0.3382; no project implementation changes. |
| [#6624](https://github.com/tscircuit/runframe/pull/6624) | 🐌 Tiny | tscircuitbot | Automated package version bump from 0.0.3379 to 0.0.3380; no implementation changes. |
| [#6640](https://github.com/tscircuit/runframe/pull/6640) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.3386 to 0.0.3388; no implementation changes are included. |
| [#6639](https://github.com/tscircuit/runframe/pull/6639) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval dependency from 0.0.1892 to 0.0.1893. |
| [#6638](https://github.com/tscircuit/runframe/pull/6638) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval dependency from 0.0.1891 to 0.0.1892. |
| [#6637](https://github.com/tscircuit/runframe/pull/6637) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.3385 to 0.0.3386; no implementation changes are included. |
| [#6635](https://github.com/tscircuit/runframe/pull/6635) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.3384 to 0.0.3385; no implementation changes. |
| [#6634](https://github.com/tscircuit/runframe/pull/6634) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval dependency from 0.0.1889 to 0.0.1890; no implementation changes are shown. |
| [#6632](https://github.com/tscircuit/runframe/pull/6632) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval dependency from 0.0.1888 to 0.0.1889; no other changes are shown. |
| [#6631](https://github.com/tscircuit/runframe/pull/6631) | 🐌 Tiny | tscircuitbot | Bumps the package version from 0.0.3382 to 0.0.3383; no implementation changes are included. |
| [#6630](https://github.com/tscircuit/runframe/pull/6630) | 🐌 Tiny | tscircuitbot | Updates tscircuitschematic-viewer from 2.0.113 to 2.0.114. |
| [#6625](https://github.com/tscircuit/runframe/pull/6625) | 🐌 Tiny | tscircuitbot | Updates the tscircuiteval dependency from 0.0.1887 to 0.0.1888. |
| [#6623](https://github.com/tscircuit/runframe/pull/6623) | 🐌 Tiny | tscircuitbot | Updates the pinned tscircuiteval dependency from 0.0.1886 to 0.0.1887; no implementation changes are shown. |
| [#6626](https://github.com/tscircuit/runframe/pull/6626) | 🐌 Tiny | tscircuitbot | Automated package version bump from 0.0.3380 to 0.0.3381; no runtime implementation changes. |
| [#6654](https://github.com/tscircuit/runframe/pull/6654) | 🐌 Tiny | rushabhcodes | Replaces the GitHub commit-pinned stackup viewer dependency with its published JSCDN tarball and moves it to devDependencies. No production implementation changes are shown. |
| [#6656](https://github.com/tscircuit/runframe/pull/6656) | 🐌 Tiny | rushabhcodes | Updates the pinned Altium exporter to an upstream revision containing plated-slot geometry fixes and removes the obsolete altiumts override. The PR changes only package.json; it adds no implementation or regression test in this repository. |
| [#6627](https://github.com/tscircuit/runframe/pull/6627) | 🐌 Tiny | rushabhcodes | Adds a PCB Stackup tab to RunFrames circuit preview, integrating the stackup viewer with tab controls, board selection, layervia inspection, units, and emptyerror states. Includes multi-board examples and a focused integration test. Also updates circuit-json and circuit-to-svg versions and adds the viewer dependency. |
| [#6645](https://github.com/tscircuit/runframe/pull/6645) | 🐌 Tiny | ShiboSoftwareDev | Updates the simulation charts viewer to version 0.1.4 and adjusts integration-fixture assertions for its simplified AC-results UI. No production implementation changes are shown. |
| [#6597](https://github.com/tscircuit/runframe/pull/6597) | 🐌 Tiny | ShiboSoftwareDev | Integrates tscircuitsimulation-charts-viewer into Runframes Simulation tab, separates simulation from schematic viewing, documents the updated tab API, and adds saved-result examples and integration tests. |

</details>

### [tscircuit/svg.tscircuit.com](https://github.com/tscircuit/svg.tscircuit.com)


<details>
<summary>🐌 Tiny Contributions (44)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#3099](https://github.com/tscircuit/svg.tscircuit.com/pull/3099) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3361 to 0.0.3362; no implementation changes are included. |
| [#3098](https://github.com/tscircuit/svg.tscircuit.com/pull/3098) | 🐌 Tiny | tscircuitbot | Updates the pinned tscircuit dependency from 0.0.3360 to 0.0.3361; no implementation changes are included. |
| [#3097](https://github.com/tscircuit/svg.tscircuit.com/pull/3097) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3359 to 0.0.3360; no other changes are shown. |
| [#3096](https://github.com/tscircuit/svg.tscircuit.com/pull/3096) | 🐌 Tiny | tscircuitbot | Updates the pinned tscircuit package from 0.0.3358 to 0.0.3359; no other changes are shown. |
| [#3095](https://github.com/tscircuit/svg.tscircuit.com/pull/3095) | 🐌 Tiny | tscircuitbot | Updates the pinned tscircuit package version from 0.0.3357 to 0.0.3358; no implementation changes are included. |
| [#3094](https://github.com/tscircuit/svg.tscircuit.com/pull/3094) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3356 to 0.0.3357; no implementation changes are included. |
| [#3093](https://github.com/tscircuit/svg.tscircuit.com/pull/3093) | 🐌 Tiny | tscircuitbot | Updates the tscircuit package version from 0.0.3355 to 0.0.3356; no implementation changes are shown. |
| [#3092](https://github.com/tscircuit/svg.tscircuit.com/pull/3092) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3354 to 0.0.3355; no implementation changes are included. |
| [#3091](https://github.com/tscircuit/svg.tscircuit.com/pull/3091) | 🐌 Tiny | tscircuitbot | Updates the pinned tscircuit package from 0.0.3353 to 0.0.3354; no implementation changes are included. |
| [#3090](https://github.com/tscircuit/svg.tscircuit.com/pull/3090) | 🐌 Tiny | tscircuitbot | Updates the pinned tscircuit package from 0.0.3352 to 0.0.3353. |
| [#3086](https://github.com/tscircuit/svg.tscircuit.com/pull/3086) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3348 to 0.0.3349; no project implementation changes are shown. |
| [#3089](https://github.com/tscircuit/svg.tscircuit.com/pull/3089) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3351 to 0.0.3352; no implementation changes are included. |
| [#3085](https://github.com/tscircuit/svg.tscircuit.com/pull/3085) | 🐌 Tiny | tscircuitbot | Updates the pinned tscircuit package from 0.0.3347 to 0.0.3348; no implementation changes are included. |
| [#3084](https://github.com/tscircuit/svg.tscircuit.com/pull/3084) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3346 to 0.0.3347; no implementation changes are included. |
| [#3088](https://github.com/tscircuit/svg.tscircuit.com/pull/3088) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3350 to 0.0.3351; no repository implementation changes are included. |
| [#3087](https://github.com/tscircuit/svg.tscircuit.com/pull/3087) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3349 to 0.0.3350; no implementation changes are shown. |
| [#3082](https://github.com/tscircuit/svg.tscircuit.com/pull/3082) | 🐌 Tiny | tscircuitbot | Updates the pinned tscircuit package version from 0.0.3342 to 0.0.3344; no implementation changes are shown. |
| [#3083](https://github.com/tscircuit/svg.tscircuit.com/pull/3083) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3344 to 0.0.3346; no other changes are shown. |
| [#3075](https://github.com/tscircuit/svg.tscircuit.com/pull/3075) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3336 to 0.0.3337. |
| [#3080](https://github.com/tscircuit/svg.tscircuit.com/pull/3080) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3341 to 0.0.3342; no implementation changes are included. |
| [#3079](https://github.com/tscircuit/svg.tscircuit.com/pull/3079) | 🐌 Tiny | tscircuitbot | Updates the pinned tscircuit package from 0.0.3340 to 0.0.3341; no implementation changes are shown. |
| [#3078](https://github.com/tscircuit/svg.tscircuit.com/pull/3078) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3339 to 0.0.3340. |
| [#3077](https://github.com/tscircuit/svg.tscircuit.com/pull/3077) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3338 to 0.0.3339; no implementation changes are included. |
| [#3076](https://github.com/tscircuit/svg.tscircuit.com/pull/3076) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3337 to 0.0.3338; no implementation changes are included. |
| [#3074](https://github.com/tscircuit/svg.tscircuit.com/pull/3074) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3335 to 0.0.3336; no implementation changes are shown. |
| [#3073](https://github.com/tscircuit/svg.tscircuit.com/pull/3073) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3334 to 0.0.3335; adds no implementation in this repository. |
| [#3072](https://github.com/tscircuit/svg.tscircuit.com/pull/3072) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3333 to 0.0.3334; no other changes are shown. |
| [#3071](https://github.com/tscircuit/svg.tscircuit.com/pull/3071) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3332 to 0.0.3333; no implementation changes are included. |
| [#3069](https://github.com/tscircuit/svg.tscircuit.com/pull/3069) | 🐌 Tiny | tscircuitbot | Updates the pinned tscircuit package from 0.0.3330 to 0.0.3331. |
| [#3068](https://github.com/tscircuit/svg.tscircuit.com/pull/3068) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3329 to 0.0.3330. |
| [#3067](https://github.com/tscircuit/svg.tscircuit.com/pull/3067) | 🐌 Tiny | tscircuitbot | Updates the pinned tscircuit dependency from 0.0.3327 to 0.0.3329; no implementation changes are included. |
| [#3065](https://github.com/tscircuit/svg.tscircuit.com/pull/3065) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3326 to 0.0.3327; no implementation changes are included. |
| [#3070](https://github.com/tscircuit/svg.tscircuit.com/pull/3070) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3331 to 0.0.3332; no implementation changes are included. |
| [#3063](https://github.com/tscircuit/svg.tscircuit.com/pull/3063) | 🐌 Tiny | tscircuitbot | Updates the pinned tscircuit package from 0.0.3324 to 0.0.3325; no repository implementation changes are included. |
| [#3061](https://github.com/tscircuit/svg.tscircuit.com/pull/3061) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3322 to 0.0.3323; no implementation changes are included. |
| [#3060](https://github.com/tscircuit/svg.tscircuit.com/pull/3060) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3321 to 0.0.3322; no implementation changes are shown. |
| [#3064](https://github.com/tscircuit/svg.tscircuit.com/pull/3064) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3325 to 0.0.3326; no implementation changes are included. |
| [#3062](https://github.com/tscircuit/svg.tscircuit.com/pull/3062) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3323 to 0.0.3324; no implementation changes are included. |
| [#3059](https://github.com/tscircuit/svg.tscircuit.com/pull/3059) | 🐌 Tiny | tscircuitbot | Updates the pinned tscircuit package from 0.0.3320 to 0.0.3321; no implementation changes are included. |
| [#3058](https://github.com/tscircuit/svg.tscircuit.com/pull/3058) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3319 to 0.0.3320; no implementation changes are included. |
| [#3057](https://github.com/tscircuit/svg.tscircuit.com/pull/3057) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3318 to 0.0.3319; no implementation changes are shown. |
| [#3056](https://github.com/tscircuit/svg.tscircuit.com/pull/3056) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3316 to 0.0.3318. |
| [#3055](https://github.com/tscircuit/svg.tscircuit.com/pull/3055) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3315 to 0.0.3316; no repository implementation changes are shown. |
| [#3053](https://github.com/tscircuit/svg.tscircuit.com/pull/3053) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3314 to 0.0.3315; no implementation changes are shown. |

</details>

### [tscircuit/circuit-json-to-kicad](https://github.com/tscircuit/circuit-json-to-kicad)


<details>
<summary>🐌 Tiny Contributions (8)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#1001](https://github.com/tscircuit/circuit-json-to-kicad/pull/1001) | 🐌 Tiny | tscircuitbot | Bumps the package version in package.json from 0.0.285 to 0.0.287; no implementation changes are included. |
| [#997](https://github.com/tscircuit/circuit-json-to-kicad/pull/997) | 🐌 Tiny | tscircuitbot | Bumps the package version from 0.0.284 to 0.0.285; no implementation changes are included. |
| [#972](https://github.com/tscircuit/circuit-json-to-kicad/pull/972) | 🐌 Tiny | rushabhcodes | Changes PCB conversion to include built-in 3D model references by default, adds a separate option for rewriting user-model paths, and disables built-in references during library extraction. Converts two failing reproductions into passing tests. |
| [#971](https://github.com/tscircuit/circuit-json-to-kicad/pull/971) | 🐌 Tiny | rushabhcodes | Adds focused failing regressions for missing built-in 3D references in single-file PCB exports and for independence between built-in model inclusion and user-model path rewriting. Includes a 3D snapshot fixture; no implementation fix is included. |
| [#994](https://github.com/tscircuit/circuit-json-to-kicad/pull/994) | 🐌 Tiny | MustafaMulla29 | Adds a focused reproduction showing that standalone schematic rectangles are omitted and text sizealignment are lost in KiCad export. It does not change the exporter. |
| [#995](https://github.com/tscircuit/circuit-json-to-kicad/pull/995) | 🐌 Tiny | MustafaMulla29 | Fixes KiCad schematic export so standalone rectangles and paths are emitted, and standalone graphics and text retain their colors, font sizes, and text alignment. Inline trace text keeps its prior defaults. |
| [#992](https://github.com/tscircuit/circuit-json-to-kicad/pull/992) | 🐌 Tiny | MustafaMulla29 | Fixes KiCad PCB export failure for boards with at least 1,000 vias by scaling the via stages iteration limit to the number of vias plus its final completion step. Updates the 1,024-via regression test to verify the exported KiCad file contains every via and renders successfully. |
| [#991](https://github.com/tscircuit/circuit-json-to-kicad/pull/991) | 🐌 Tiny | MustafaMulla29 | Adds a focused reproduction for KiCad PCB export failing on a board with 1,024 vias. It asserts the via count, the Max iterations reached error, and that AddViasStage is responsible; it does not change the converter or fix the failure. |

</details>

### [tscircuit/circuit-json-schematic-placement-analysis](https://github.com/tscircuit/circuit-json-schematic-placement-analysis)


<details>
<summary>🐌 Tiny Contributions (3)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#503](https://github.com/tscircuit/circuit-json-schematic-placement-analysis/pull/503) | 🐌 Tiny | tscircuitbot | Automated package version bump from 0.0.100 to 0.0.105; no implementation changes. |
| [#501](https://github.com/tscircuit/circuit-json-schematic-placement-analysis/pull/501) | 🐌 Tiny | MustafaMulla29 | Corrects schematic net-label collision bounds for rail_up and rail_down symbols, reducing false positives for vertically separated labels and detecting overlapping side-by-side supply names. Updates affected analysis results and adds focused regression coverage. |
| [#500](https://github.com/tscircuit/circuit-json-schematic-placement-analysis/pull/500) | 🐌 Tiny | MustafaMulla29 | Adds a focused schematic-placement bug reproduction for false net-label collisions between vertically stacked supply symbols. It asserts the generated rail labels and the incorrect collisionmovement suggestion, and records the analyzed result in an SVG snapshot; it does not include a fix. |

</details>

### [tscircuit/fanout-solver](https://github.com/tscircuit/fanout-solver)

| PR # | Impact | Rating | Contributor | Description |
|------|--------|--------|-------------|-------------|
| [#426](https://github.com/tscircuit/fanout-solver/pull/426) | 🐙 Minor | ⭐⭐ | ShiboSoftwareDev | Improves dogbone via-site assignment by matching neighboring component packages together, adding collision-checked perimeter sites for elongated rectangular pads, and preserving existing midpoint preference. Adds a captured A13 regression case for paired pad escapes. |

<details>
<summary>🐌 Tiny Contributions (8)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#376](https://github.com/tscircuit/fanout-solver/pull/376) | 🐌 Tiny | tscircuitbot | Updates the package version in package.json from 0.0.93 to 0.0.104; it does not change solver implementation. |
| [#422](https://github.com/tscircuit/fanout-solver/pull/422) | 🐌 Tiny | ShiboSoftwareDev | Fixes local dogbone routing when multiple timed paths share the same physical pad: one escape site is allocated while each path retains its endpoint identity, with blind-via spans required to agree. Adds focused shared-pad routing tests. |
| [#421](https://github.com/tscircuit/fanout-solver/pull/421) | 🐌 Tiny | ShiboSoftwareDev | Adds a captured ButterStick DQS allocation reproduction for duplicate physical pad escapes; it does not change solver behavior. |
| [#414](https://github.com/tscircuit/fanout-solver/pull/414) | 🐌 Tiny | ShiboSoftwareDev | Adds a runnable reproduction of ButterSticks native multi-terminal local-fanout failure, with a captured 54-signal, 148-terminal input and a visual snapshot. It does not change production code. |
| [#417](https://github.com/tscircuit/fanout-solver/pull/417) | 🐌 Tiny | ShiboSoftwareDev | Adds an opt-in to the local dogbone API for selecting farther boundary grid sites when adjacent escapes are blocked, while preserving the existing default behavior for ordinary two-terminal requests. |
| [#416](https://github.com/tscircuit/fanout-solver/pull/416) | 🐌 Tiny | ShiboSoftwareDev | Adds a focused reproduction for ButterStick U12 clock-pad grid exhaustion when farther-grid fallback is enabled. It exercises the captured routing case and records the outcome without changing production code; the PR says the fix is in 417. |
| [#415](https://github.com/tscircuit/fanout-solver/pull/415) | 🐌 Tiny | ShiboSoftwareDev | Expands local dogbone routing to support branched signals by allocating escapes for every terminal, with legal non-adjacent boundary sites as a fallback and direction-based site preferences. Two-terminal allocation retains its existing policy. |
| [#419](https://github.com/tscircuit/fanout-solver/pull/419) | 🐌 Tiny | ShiboSoftwareDev | Adds only a comment to the release workflow; it does not change workflow behavior or published library code. |

</details>

### [tscircuit/pcb-stackup-viewer](https://github.com/tscircuit/pcb-stackup-viewer)


<details>
<summary>🐌 Tiny Contributions (6)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#9](https://github.com/tscircuit/pcb-stackup-viewer/pull/9) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.1 to 0.0.2; no implementation changes are included. |
| [#8](https://github.com/tscircuit/pcb-stackup-viewer/pull/8) | 🐌 Tiny | rushabhcodes | Adds GitHub Actions workflows for format checking, tests and Cosmos site builds, and TypeScript typechecking. This is CI setup only; it does not change runtime behavior. |
| [#5](https://github.com/tscircuit/pcb-stackup-viewer/pull/5) | 🐌 Tiny | rushabhcodes | Adds a GitHub Actions workflow to validate, publish versioned packages to GitHub Packages, open automated version-bump PRs, and optionally notify upstream repositories and the release tracker. This is CIrelease automation only; it does not change viewer runtime behavior. |
| [#2](https://github.com/tscircuit/pcb-stackup-viewer/pull/2) | 🐌 Tiny | rushabhcodes | Introduces an interactive React PCB stackup viewer with panzoom, layer and via inspection, unit switching, board selection, and emptyerror states. The PR says this work was superseded by PR 1, which includes the viewer and examples. |
| [#1](https://github.com/tscircuit/pcb-stackup-viewer/pull/1) | 🐌 Tiny | rushabhcodes | Introduces a React PCB stackup viewer with interactive layer and via inspection, board selection, panzoom, unit switching, and emptyerror states. Adds illustrative fixtures, automated interaction tests, documentation, and preview setup. |
| [#4](https://github.com/tscircuit/pcb-stackup-viewer/pull/4) | 🐌 Tiny | rushabhcodes | Replaces direct iteration of querySelectorAll() results with Array.from() in stackup selection helpers, avoiding a TypeScript DOM.Iterable requirement while preserving selection and focus behavior. This is a narrow compatibility fix in the viewer, not a change to tscircuitcore. |

</details>

### [tscircuit/circuit-json-to-gerber](https://github.com/tscircuit/circuit-json-to-gerber)

| PR # | Impact | Rating | Contributor | Description |
|------|--------|--------|-------------|-------------|
| [#326](https://github.com/tscircuit/circuit-json-to-gerber/pull/326) | 🐙 Minor | ⭐⭐ | MustafaMulla29 | Corrects Gerber text anchoring in the boards y-up coordinate frame, including anchor offsets, knockout padding, and mirroringrotation about the anchor. This aligns Gerber text with the PCB preview across tested anchors and rotations. |
| [#317](https://github.com/tscircuit/circuit-json-to-gerber/pull/317) | 🐙 Minor | ⭐⭐ | Abse2001 | Fixes overlapping PCB cutouts being emitted as intersecting Gerber Edge.Cuts loops by merging overlapping cutout groups and emitting their union. Adds a two-board tab-routed panel regression case. |

<details>
<summary>🐌 Tiny Contributions (6)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#315](https://github.com/tscircuit/circuit-json-to-gerber/pull/315) | 🐌 Tiny | rushabhcodes | Fixes Excellon slot export by writing each slots start and end coordinates in one G85 block, preserving legacy end-only builder output and keeping round drills separate. Removes manual slot drawing from snapshot helpers so previews use the native reader. |
| [#314](https://github.com/tscircuit/circuit-json-to-gerber/pull/314) | 🐌 Tiny | rushabhcodes | Adds focused expected-failing regressions showing that exported Excellon slots are read as two drill hits, plus passing round-hole controls and visual comparisons of intended slots with independently rendered exports. Production code is unchanged; the PR reproduces the issue rather than fixing it. |
| [#325](https://github.com/tscircuit/circuit-json-to-gerber/pull/325) | 🐌 Tiny | MustafaMulla29 | Adds focused reproductions for incorrect Gerber text-anchor placement and swapped knockout-text padding. It changes no production code; the PR documents the existing failures for a separate fix. |
| [#319](https://github.com/tscircuit/circuit-json-to-gerber/pull/319) | 🐌 Tiny | mohan-bee | Adds a focused test-only reproduction showing a 2  2 mm square mounting hole exported as a round drill hit. The exporter is unchanged. |
| [#320](https://github.com/tscircuit/circuit-json-to-gerber/pull/320) | 🐌 Tiny | mohan-bee | Rectangular and square PCB holes are now emitted as Edge.Cuts geometry instead of circular Excellon drill hits, preserving their intended shape in manufacturing exports. |
| [#318](https://github.com/tscircuit/circuit-json-to-gerber/pull/318) | 🐌 Tiny | Abse2001 | Merges overlapping standalone cutouts before Gerber Edge.Cuts emission, producing unioned loops instead of intersecting loops. This is a focused runtime geometry fix, not a change to tscircuitcore. |

</details>

### [tscircuit/calculate-cell-boundaries](https://github.com/tscircuit/calculate-cell-boundaries)


<details>
<summary>🐌 Tiny Contributions (1)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#59](https://github.com/tscircuit/calculate-cell-boundaries/pull/59) | 🐌 Tiny | rushabhcodes | Updates React, React DOM, and their type packages from version 18 ranges to version 19 ranges; no implementation changes are included. |

</details>

### [tscircuit/basic-usbc-devices](https://github.com/tscircuit/basic-usbc-devices)


<details>
<summary>🐌 Tiny Contributions (2)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#17](https://github.com/tscircuit/basic-usbc-devices/pull/17) | 🐌 Tiny | rushabhcodes | Adds a compact RP2040 USB-C e-paper controller board and a route-angle cleanup phase with focused tests. The board includes its circuit definition, supplier footprints, generated PCB and schematic outputs, and documentation. |
| [#19](https://github.com/tscircuit/basic-usbc-devices/pull/19) | 🐌 Tiny | seveibar | Adds a standalone USB-C-controlled 24 V DC, 1 A SPDT relay board, with firmware, build integration, manufacturing outputs, and documentation. The existing panel is unchanged. |

</details>

### [tscircuit/props](https://github.com/tscircuit/props)

| PR # | Impact | Rating | Contributor | Description |
|------|--------|--------|-------------|-------------|
| [#1122](https://github.com/tscircuit/props/pull/1122) | 🐙 Minor | ⭐⭐ | 0hmX | Changes signal-integrity time props to parse plain numeric and unit-string values using circuit-jsons millisecond parser, replacing the custom seconds-based parser. Updates API documentation and the eye-diagram test expectation to reflect millisecond output. |

<details>
<summary>🐌 Tiny Contributions (3)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#1120](https://github.com/tscircuit/props/pull/1120) | 🐌 Tiny | 0hmX | Relaxes IBIS and simulation prop schemas by allowing unknown keys and removing minimum-length constraints, including the PRBS seed lower bound. Updates generated prop documentation and removes tests that asserted the old rejection behavior. |
| [#1123](https://github.com/tscircuit/props/pull/1123) | 🐌 Tiny | 0hmX | Renames the return-current excitation properties from sourceImpedanceloadImpedance to sourceResistanceloadResistance across the props schema, types, documentation, and tests, matching their real-ohm semantics. |
| [#1121](https://github.com/tscircuit/props/pull/1121) | 🐌 Tiny | 0hmX | Replaces the return-current excitations custom current and resistance parsers with the corresponding circuit-json parsers, and removes tests that exercised only the custom parser. This changes runtime validation and parsing behavior in the props package; it does not change tscircuitcore. |

</details>

### [tscircuit/signal-integrity-pipeline](https://github.com/tscircuit/signal-integrity-pipeline)

| PR # | Impact | Rating | Contributor | Description |
|------|--------|--------|-------------|-------------|
| [#375](https://github.com/tscircuit/signal-integrity-pipeline/pull/375) | 🐙 Minor | ⭐⭐ | 0hmX | Preserves scale-relative coupling terms and rejects nonpassive or invalid numerical inputs instead of silently trimming modes. The tests also update expected behavior for cross-layer copper scoping and related plan visualization. |
| [#328](https://github.com/tscircuit/signal-integrity-pipeline/pull/328) | 🐙 Minor | ⭐⭐ | 0hmX | Fixes RLGC coupling screening so weak pairwise couplings are summed per wire before grouping in every solve mode. This retains neighbors whose combined contribution exceeds the screening threshold and can increase field-solve group sizes. |
| [#325](https://github.com/tscircuit/signal-integrity-pipeline/pull/325) | 🐙 Minor | ⭐⭐ | 0hmX | Replaces shifted five-pole conductor-loss fitting with a direct passive interpolation of the smooth-strip response, regenerates loss coefficients, and removes the crossover-based pole-count restriction. Adds documentation and numerical checks against analytic conductor behavior. |
| [#376](https://github.com/tscircuit/signal-integrity-pipeline/pull/376) | 🐙 Minor | ⭐⭐ | 0hmX | Updates simulation and copper-scope behavior: incompatible diffusion times in mutually coupled foil groups are rejected instead of using a half-space substitution, and the accompanying tests cover cross-layer scope retention and numerical edge cases. |
| [#382](https://github.com/tscircuit/signal-integrity-pipeline/pull/382) | 🐙 Minor | ⭐⭐ | 0hmX | Integrates changing separation along finite, noncrossing angled trace segments using refined quadrature, removes the prior length cap, and removes a large-separation cutoff in the two-plane kernel. Adds focused numerical tests and updates simulation documentation. |
| [#381](https://github.com/tscircuit/signal-integrity-pipeline/pull/381) | 🐙 Minor | ⭐⭐ | 0hmX | Expands nearby-copper selection across layer gaps and updates oblique-coupling calculations to account for changing separation and intervening reference surfaces. This is a focused signal-integrity modeling fix, not a change to tscircuitcore. |
| [#379](https://github.com/tscircuit/signal-integrity-pipeline/pull/379) | 🐙 Minor | ⭐⭐ | 0hmX | Adds explicit material permittivity characterization frequency handling for dielectric dispersion, limits simulations when the reduced fit does not cover the stimulus and reference frequencies, and updates related copper-scope and simulation behavior. |
| [#378](https://github.com/tscircuit/signal-integrity-pipeline/pull/378) | 🐙 Minor | ⭐⭐ | 0hmX | Fixes numerical validation and scaling behavior in the signal-integrity pipeline, including rejection of nonpassive matrices, column-relative pivot c