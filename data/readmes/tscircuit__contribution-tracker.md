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
    "tscircuit/cli" : 20
    "tscircuit/tscircuit" : 75
    "tscircuit/circuit-json" : 7
    "tscircuit/tscircuit.com" : 27
    "tscircuit/eval" : 18
    "tscircuit/runframe" : 36
    "tscircuit/svg.tscircuit.com" : 34
    "tscircuit/tscircuit-autorouter" : 18
    "tscircuit/circuit-json-to-kicad" : 8
    "tscircuit/circuit-json-schematic-placement-analysis" : 3
    "tscircuit/fanout-solver" : 8
    "tscircuit/pcb-stackup-viewer" : 6
    "tscircuit/circuit-json-to-gerber" : 6
    "tscircuit/calculate-cell-boundaries" : 1
    "tscircuit/basic-usbc-devices" : 2
    "tscircuit/props" : 4
    "tscircuit/signal-integrity-pipeline" : 149
    "tscircuit/emi-check" : 17
    "tscircuit/core" : 25
    "tscircuit/circuit-to-svg" : 2
    "tscircuit/docs" : 2
    "tscircuit/ibis-to-spice" : 2
    "tscircuit/tscircuit-pullrequest-deterministic-checks" : 3
    "tscircuit/motorcontrol" : 9
    "tscircuit/prints" : 1
    "tscircuit/bus-lanes-solver" : 18
    "tscircuit/contribution-tracker" : 1
    "tscircuit/parts-engine" : 1
    "tscircuit/datasheet-to-tscircuit" : 1
    "tscircuit/trace-simplification-solver" : 2
    "tscircuit/bga-escape-routing-solver" : 4
    "tscircuit/tscircuit-desktop" : 3
    "tscircuit/simulation-charts-viewer" : 4
    "tscircuit/handbook" : 1
    "tscircuit/manufacturing-simulation" : 2
```

## Contributor Overview

| Contributor | 🐳 Major | 🐙 Minor | 🐌 Tiny | Score | ⭐ |
|-------------|---------|---------|---------|-------|-----|
| [0hmX](#0hmX) | 0 | 53 | 123 | 125 | 👑👑 |
| [ShiboSoftwareDev](#ShiboSoftwareDev) | 1 | 10 | 56 | 47.5 | ⭐⭐ |
| [imrishabh18](#imrishabh18) | 0 | 1 | 10 | 12 | ⭐⭐ |
| [MustafaMulla29](#MustafaMulla29) | 0 | 1 | 9 | 12 | ⭐⭐ |
| [seveibar](#seveibar) | 0 | 0 | 13 | 10.5 | ⭐ |
| [rushabhcodes](#rushabhcodes) | 0 | 0 | 10 | 8 | ⭐ |
| [Abse2001](#Abse2001) | 0 | 1 | 5 | 8 | ⭐ |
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
| [0hmX](#0hmX) | 18 | 17 | 0 | 43 | 0 | 225 | 189 | 0 |
| [Abse2001](#Abse2001) | 3 | 1 | 0 | 9 | 0 | 10 | 7 | 0 |
| [alic3mai10ve6dec-ops](#alic3mai10ve6dec-ops) | 0 | 0 | 0 | 0 | 0 | 5 | 0 | 0 |
| [amustapha](#amustapha) | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| [AnasSarkiz](#AnasSarkiz) | 2 | 0 | 0 | 0 | 0 | 4 | 0 | 0 |
| [apoorvdarshan](#apoorvdarshan) | 0 | 0 | 0 | 0 | 0 | 8 | 0 | 0 |
| [areycruzer](#areycruzer) | 11 | 0 | 0 | 0 | 0 | 11 | 0 | 0 |
| [arqiumplatform-cmd](#arqiumplatform-cmd) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| [aswadi](#aswadi) | 0 | 0 | 0 | 0 | 0 | 6 | 0 | 0 |
| [bcandanoza](#bcandanoza) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| [bhatipoglu](#bhatipoglu) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| [Cassian433](#Cassian433) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| [co10rway](#co10rway) | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| [ESPIDRACER5](#ESPIDRACER5) | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| [FranprzDev](#FranprzDev) | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| [GokulPandi-M](#GokulPandi-M) | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 |
| [imrishabh18](#imrishabh18) | 1 | 0 | 0 | 10 | 1 | 18 | 11 | 0 |
| [Jimmyjonny1028](#Jimmyjonny1028) | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| [l1219377438-sys](#l1219377438-sys) | 1 | 0 | 0 | 0 | 0 | 5 | 0 | 0 |
| [Leonhard-BI1XLN](#Leonhard-BI1XLN) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| [medlabib](#medlabib) | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| [MoAccelerator](#MoAccelerator) | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 0 |
| [mohan-bee](#mohan-bee) | 3 | 1 | 0 | 0 | 0 | 8 | 2 | 0 |
| [MustafaMulla29](#MustafaMulla29) | 6 | 4 | 0 | 3 | 0 | 18 | 10 | 0 |
| [nitina-ariveguru](#nitina-ariveguru) | 0 | 0 | 0 | 0 | 0 | 18 | 0 | 0 |
| [pjrpjr](#pjrpjr) | 0 | 0 | 0 | 0 | 0 | 9 | 0 | 0 |
| [q121724883-maker](#q121724883-maker) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| [Rishet11](#Rishet11) | 27 | 0 | 0 | 0 | 0 | 27 | 0 | 0 |
| [rushabhcodes](#rushabhcodes) | 11 | 6 | 2 | 0 | 0 | 31 | 15 | 0 |
| [sarcar1](#sarcar1) | 0 | 0 | 0 | 0 | 0 | 11 | 0 | 0 |
| [seveibar](#seveibar) | 0 | 0 | 0 | 18 | 1 | 19 | 13 | 0 |
| [ShiboSoftwareDev](#ShiboSoftwareDev) | 65 | 62 | 0 | 8 | 0 | 135 | 84 | 0 |
| [shintarotakechi](#shintarotakechi) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| [singhaditya21](#singhaditya21) | 0 | 0 | 0 | 0 | 0 | 9 | 0 | 0 |
| [taott88888888-alt](#taott88888888-alt) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| [Technical-coder46](#Technical-coder46) | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| [tscircuitbot](#tscircuitbot) | 0 | 0 | 0 | 0 | 0 | 254 | 205 | 0 |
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
| [#76](https://github.com/tscircuit/power-trace-expander/pull/76) | 🐌 Tiny | imrishabh18 | Fixes power-trace expansion so traces sharing a net can retain distinct requested widths. A shared width-resolution helper applies the traces branch-specific target across expansion, cleanup, clearance repair, inflation, and width measurement. |
| [#81](https://github.com/tscircuit/power-trace-expander/pull/81) | 🐌 Tiny | imrishabh18 | Adds a focused reproduction showing that a shared supply branch requesting 0.80 mm is returned at 0.15 mm, alongside a 0.15 mm sense branch. The PR does not include the fix, which is in 76. |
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
| [#5977](https://github.com/tscircuit/cli/pull/5977) | 🐙 Minor | ⭐⭐ | ShiboSoftwareDev | Adds tsci tools power-design, which searches published reference circuits by electrical requirements (optionally filtering by chip), downloads matching Circuit JSON and TSX source with local dependencies, and prints usage and preview commands. Includes CLI-level tests for downloading a match and finding a reference through an associated chip. |
| [#5994](https://github.com/tscircuit/cli/pull/5994) | 🐙 Minor | ⭐⭐ | MustafaMulla29 | Fixes stale CLI build-cache reuse by including the entry file in the source hash and omitting the cache hash for builds generated with injected props or disabled features. Adds regression tests for entry-file collisions, missing PCB pads, and placement checks. |

<details>
<summary>🐌 Tiny Contributions (18)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#6003](https://github.com/tscircuit/cli/pull/6003) | 🐌 Tiny | imrishabh18 | Adds the staff-only tsci quote refresh-component-price LCSC command, which refreshes one JLCPCB parts prices and displays tiers or JSON. The command validates its argument, uses the saved session, and reports API errors. |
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
| [#6035](https://github.com/tscircuit/cli/pull/6035) | 🐌 Tiny | 0hmX | Refactors the hosted-IBIS policy tests into independently rendered cases with separate temporary directories, and moves the TSX fixture beside the test so the Bun matrix discovers it. No runtime behavior changes. |
| [#6029](https://github.com/tscircuit/cli/pull/6029) | 🐌 Tiny | 0hmX | Updates the return-current simulation test fixture to use the renamed sourceResistance and loadResistance props, retaining the stated electrical values and existing snapshot. No production implementation changes are shown. |
| [#6027](https://github.com/tscircuit/cli/pull/6027) | 🐌 Tiny | 0hmX | Enables HTTPS IBIS model loading for JavaScript and TypeScript simulation inputs while keeping saved Circuit JSON inputs restricted to project-relative assets. The CLI opts into remote loading based on the input filename and updates the pipeline and related package versions. |
| [#6006](https://github.com/tscircuit/cli/pull/6006) | 🐌 Tiny | 0hmX | Updates the signal-integrity-pipeline dependency from 0.1.12 to 0.1.27; the diff contains no implementation changes in this repository. |
| [#6005](https://github.com/tscircuit/cli/pull/6005) | 🐌 Tiny | 0hmX | Updates the tscircuit and circuit-json dependency versions and regenerates the lockfile. The test snapshot also reflects a changed KiCad generator-version format; no production implementation is changed in this PR. |
| [#6020](https://github.com/tscircuit/cli/pull/6020) | 🐌 Tiny | ShiboSoftwareDev | Updates the tscircuit development dependency pin so generated sites and the bundled dev-server fallback use the newer simulation viewer. No local implementation changes are shown. |
| [#5993](https://github.com/tscircuit/cli/pull/5993) | 🐌 Tiny | MustafaMulla29 | Adds CLI regression reproductions for stale build reuse across different entry files, disabled PCB output, and platformConfig.pcbDisabled. The PR records the incorrect current behavior; it does not include the fix. |

</details>

### [tscircuit/tscircuit](https://github.com/tscircuit/tscircuit)


<details>
<summary>🐌 Tiny Contributions (75)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#6767](https://github.com/tscircuit/tscircuit/pull/6767) | 🐌 Tiny | tscircuitbot | Bumps the package version from 0.0.3352 to 0.0.3353; no runtime implementation changes are shown. |
| [#6766](https://github.com/tscircuit/tscircuit/pull/6766) | 🐌 Tiny | tscircuitbot | Automated dependency update; no implementation changes are shown. |
| [#6765](https://github.com/tscircuit/tscircuit/pull/6765) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.3351 to 0.0.3352; no implementation changes are included. |
| [#6764](https://github.com/tscircuit/tscircuit/pull/6764) | 🐌 Tiny | tscircuitbot | Updates the capacity autorouter, core, and runframe package versions; no repository implementation changes are shown. |
| [#6763](https://github.com/tscircuit/tscircuit/pull/6763) | 🐌 Tiny | tscircuitbot | Bumps the package version from 0.0.3350 to 0.0.3351; no implementation changes are included. |
| [#6761](https://github.com/tscircuit/tscircuit/pull/6761) | 🐌 Tiny | tscircuitbot | Automated package version bump from 0.0.3349 to 0.0.3350; no implementation changes. |
| [#6760](https://github.com/tscircuit/tscircuit/pull/6760) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcli dependency from 0.1.2506 to 0.1.2507; no implementation changes are included. |
| [#6759](https://github.com/tscircuit/tscircuit/pull/6759) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.3348 to 0.0.3349; no runtime implementation changes are included. |
| [#6758](https://github.com/tscircuit/tscircuit/pull/6758) | 🐌 Tiny | tscircuitbot | Automated package update; no implementation diff is available to assess. |
| [#6757](https://github.com/tscircuit/tscircuit/pull/6757) | 🐌 Tiny | tscircuitbot | Bumps the package version from 0.0.3347 to 0.0.3348; no implementation changes are included. |
| [#6756](https://github.com/tscircuit/tscircuit/pull/6756) | 🐌 Tiny | tscircuitbot | Updates the tscircuitcore and tscircuitcapacity-autorouter dependency versions; no implementation changes are included. |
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
<summary>🐌 Tiny Contributions (7)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#1098](https://github.com/tscircuit/circuit-json/pull/1098) | 🐌 Tiny | tscircuitbot | Updates the circuit-json package version from 0.0.569 to 0.0.571; no implementation changes are included. |
| [#1091](https://github.com/tscircuit/circuit-json/pull/1091) | 🐌 Tiny | tscircuitbot | Updates the circuit-json package version from 0.0.567 to 0.0.568; no implementation changes are included. |
| [#1092](https://github.com/tscircuit/circuit-json/pull/1092) | 🐌 Tiny | tscircuitbot | Automated version bump from 0.0.568 to 0.0.569 in package.json; no implementation changes. |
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
<summary>🐌 Tiny Contributions (36)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#6660](https://github.com/tscircuit/runframe/pull/6660) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.3397 to 0.0.3398; no runtime implementation changes are included. |
| [#6659](https://github.com/tscircuit/runframe/pull/6659) | 🐌 Tiny | tscircuitbot | Automated package version bump from 0.0.3396 to 0.0.3397; no runtime implementation changes. |
| [#6658](https://github.com/tscircuit/runframe/pull/6658) | 🐌 Tiny | tscircuitbot | Updates the circuit-json-to-kicad dependency from 0.0.284 to 0.0.285; no implementation changes are included. |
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
| [#6656](https://github.com/tscircuit/runframe/pull/6656) | 🐌 Tiny | rushabhcodes | Updates the pinned Altium exporter to an upstream revision containing plated-slot geometry fixes and removes the obsolete altiumts override. The PR changes only package.json; it adds no implementation or regression test in this repository. |
| [#6654](https://github.com/tscircuit/runframe/pull/6654) | 🐌 Tiny | rushabhcodes | Replaces the GitHub commit-pinned stackup viewer dependency with its published JSCDN tarball and moves it to devDependencies. No production implementation changes are shown. |
| [#6627](https://github.com/tscircuit/runframe/pull/6627) | 🐌 Tiny | rushabhcodes | Adds a PCB Stackup tab to RunFrames circuit preview, integrating the stackup viewer with tab controls, board selection, layervia inspection, units, and emptyerror states. Includes multi-board examples and a focused integration test. Also updates circuit-json and circuit-to-svg versions and adds the viewer dependency. |
| [#6645](https://github.com/tscircuit/runframe/pull/6645) | 🐌 Tiny | ShiboSoftwareDev | Updates the simulation charts viewer to version 0.1.4 and adjusts integration-fixture assertions for its simplified AC-results UI. No production implementation changes are shown. |
| [#6597](https://github.com/tscircuit/runframe/pull/6597) | 🐌 Tiny | ShiboSoftwareDev | Integrates tscircuitsimulation-charts-viewer into Runframes Simulation tab, separates simulation from schematic viewing, documents the updated tab API, and adds saved-result examples and integration tests. |

</details>

### [tscircuit/svg.tscircuit.com](https://github.com/tscircuit/svg.tscircuit.com)


<details>
<summary>🐌 Tiny Contributions (34)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#3089](https://github.com/tscircuit/svg.tscircuit.com/pull/3089) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3351 to 0.0.3352; no implementation changes are included. |
| [#3088](https://github.com/tscircuit/svg.tscircuit.com/pull/3088) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3350 to 0.0.3351; no repository implementation changes are included. |
| [#3087](https://github.com/tscircuit/svg.tscircuit.com/pull/3087) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3349 to 0.0.3350; no implementation changes are shown. |
| [#3086](https://github.com/tscircuit/svg.tscircuit.com/pull/3086) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3348 to 0.0.3349; no project implementation changes are shown. |
| [#3085](https://github.com/tscircuit/svg.tscircuit.com/pull/3085) | 🐌 Tiny | tscircuitbot | Updates the pinned tscircuit package from 0.0.3347 to 0.0.3348; no implementation changes are included. |
| [#3084](https://github.com/tscircuit/svg.tscircuit.com/pull/3084) | 🐌 Tiny | tscircuitbot | Updates the tscircuit dependency from 0.0.3346 to 0.0.3347; no implementation changes are included. |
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

### [tscircuit/tscircuit-autorouter](https://github.com/tscircuit/tscircuit-autorouter)

| PR # | Impact | Rating | Contributor | Description |
|------|--------|--------|-------------|-------------|
| [#4261](https://github.com/tscircuit/tscircuit-autorouter/pull/4261) | 🐳 Major | ⭐⭐⭐ | ShiboSoftwareDev | Adds previous-plan seeding to pipeline 9 routing, reopening affected neighboring routes when a seed no longer fits, and preserving shared vias through repair. The H616 repro verifies successful solving, seeded routes, complete net coverage, no relaxed DRC errors, and an SVG snapshot; a focused feature test also checks shared-via rejoining. |
| [#4266](https://github.com/tscircuit/tscircuit-autorouter/pull/4266) | 🐙 Minor | ⭐⭐ | ShiboSoftwareDev | Fixes a worker-mode routing-budget handoff in the autorouter so the H616 eight-layer routing phase completes consistently with inline solving. |
| [#4264](https://github.com/tscircuit/tscircuit-autorouter/pull/4264) | 🐙 Minor | ⭐⭐ | ShiboSoftwareDev | Reuses connected fixed vias when forming later branches, accounting for the existing vias drilled span and avoiding unnecessary new-via clearance requirements. Adds focused solver and clearance tests for valid attachments, exclusions, through-via layer behavior, and preserving fixed copper. |
| [#4260](https://github.com/tscircuit/tscircuit-autorouter/pull/4260) | 🐙 Minor | ⭐⭐ | ShiboSoftwareDev | Adds autorouter support for routing around fixed copper, replanning blocked routes, exact rerouting near immutable copper, and routing to via-in-pad terminals. The change adds focused feature tests and updates board-routing outputs; it also increases runtime substantially on several reported tests. |

<details>
<summary>🐌 Tiny Contributions (14)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#4283](https://github.com/tscircuit/tscircuit-autorouter/pull/4283) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.1178 to 0.0.1179; no implementation changes are included. |
| [#4279](https://github.com/tscircuit/tscircuit-autorouter/pull/4279) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.1177 to 0.0.1178; no runtime implementation changes are shown. |
| [#4278](https://github.com/tscircuit/tscircuit-autorouter/pull/4278) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.1176 to 0.0.1177; no implementation changes are included. |
| [#4271](https://github.com/tscircuit/tscircuit-autorouter/pull/4271) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.1175 to 0.0.1176; no implementation or test changes are included. |
| [#4270](https://github.com/tscircuit/tscircuit-autorouter/pull/4270) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.1174 to 0.0.1175; no implementation changes are included. |
| [#4268](https://github.com/tscircuit/tscircuit-autorouter/pull/4268) | 🐌 Tiny | tscircuitbot | Automated package version bump from 0.0.1173 to 0.0.1174; no runtime implementation changes. |
| [#4263](https://github.com/tscircuit/tscircuit-autorouter/pull/4263) | 🐌 Tiny | tscircuitbot | Updates the package version from 0.0.1172 to 0.0.1173; no implementation changes are included. |
| [#4281](https://github.com/tscircuit/tscircuit-autorouter/pull/4281) | 🐌 Tiny | ShiboSoftwareDev | Updates Pipeline 9 BGA escape routing to handle shared physical terminals and pass the boards default via-copper spacing to the escape solver. The ButterStick handoff now routes without moving supplied bus paths, and a focused test checks default-clearance DRC results. |
| [#4280](https://github.com/tscircuit/tscircuit-autorouter/pull/4280) | 🐌 Tiny | ShiboSoftwareDev | Adds a real-board ButterStick reproduction showing Pipeline 9 failing to route DDR_050 after the coupled buses are accepted. It changes no production behavior. |
| [#4276](https://github.com/tscircuit/tscircuit-autorouter/pull/4276) | 🐌 Tiny | ShiboSoftwareDev | Moves BGA escape routing into preloaded-copper processing so reachable terminals can be planned before port planning rejects them, then reuses the validated board plan during detailed routing. Adds handling for shared-pad branches and propagates child-router failures. |
| [#4275](https://github.com/tscircuit/tscircuit-autorouter/pull/4275) | 🐌 Tiny | ShiboSoftwareDev | Updates the trace-simplification and power-trace-expander dependency pins and adds Game Boy assertions that two supply nets retain 0.4 mm wire width. No production implementation changes are shown in this repository. |
| [#4265](https://github.com/tscircuit/tscircuit-autorouter/pull/4265) | 🐌 Tiny | ShiboSoftwareDev | Adds a focused H616 eight-layer reproduction showing that solving with four workers fails at route stitching, while the corresponding inline solve routes. It asserts the worker solves failure and error text and records an SVG snapshot; it does not change the solver implementation. |
| [#4269](https://github.com/tscircuit/tscircuit-autorouter/pull/4269) | 🐌 Tiny | ShiboSoftwareDev | Removes three expensive autorouter tests whose cases are already covered by retained tests, deletes an unused fixture, and moves the plan-reuse assertion into the retained H616 worker test. This reduces redundant test work without changing runtime behavior. |
| [#4259](https://github.com/tscircuit/tscircuit-autorouter/pull/4259) | 🐌 Tiny | ShiboSoftwareDev | Adds three H616 autorouter reproductions covering routing failure beside fixed DDR copper, iteration exhaustion without via-in-pad lands, and an excessive clock-tap detour. Includes compressed routing fixtures, behavioral assertions, and SVG snapshots; no implementation fix is included. |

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
| [#5](https://github.com/tscircuit/pcb-stackup-viewer/pull/5) | 🐌 Tiny | rushabhcodes | Adds a GitHub Actions workflow to validate, publish versioned packages to GitHub Packages, open automated version-bump PRs, and optionally notify upstream repositories and the release tracker. This is CIrelease automation only; it does not change viewer runtime behavior. |
| [#8](https://github.com/tscircuit/pcb-stackup-viewer/pull/8) | 🐌 Tiny | rushabhcodes | Adds GitHub Actions workflows for format checking, tests and Cosmos site builds, and TypeScript typechecking. This is CI setup only; it does not change runtime behavior. |
| [#2](https://github.com/tscircuit/pcb-stackup-viewer/pull/2) | 🐌 Tiny | rushabhcodes | Introduces an interactive React PCB stackup viewer with panzoom, layer and via inspection, unit switching, board selection, and emptyerror states. The PR says this work was superseded by PR 1, which includes the viewer and examples. |
| [#1](https://github.com/tscircuit/pcb-stackup-viewer/pull/1) | 🐌 Tiny | rushabhcodes | Introduces a React PCB stackup viewer with interactive layer and via inspection, board selection, panzoom, unit switching, and emptyerror states. Adds illustrative fixtures, automated interaction tests, documentation, and preview setup. |
| [#4](https://github.com/tscircuit/pcb-stackup-viewer/pull/4) | 🐌 Tiny | rushabhcodes | Replaces direct iteration of querySelectorAll() results with Array.from() in stackup selection helpers, avoiding a TypeScript DOM.Iterable requirement while preserving selection and focus behavior. This is a narrow compatibility fix in the viewer, not a change to tscircuitcore. |

</details>

### [tscircuit/circuit-json-to-gerber](https://github.com/tscircuit/circuit-json-to-gerber)

| PR # | Impact | Rating | Contributor | Description |
|------|--------|--------|-------------|-------------|
| [#317](https://github.com/tscircuit/circuit-json-to-gerber/pull/317) | 🐙 Minor | ⭐⭐ | Abse2001 | Fixes overlapping PCB cutouts being emitted as intersecting Gerber Edge.Cuts loops by merging overlapping cutout groups and emitting their union. Adds a two-board tab-routed panel regression case. |

<details>
<summary>🐌 Tiny Contributions (5)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#315](https://github.com/tscircuit/circuit-json-to-gerber/pull/315) | 🐌 Tiny | rushabhcodes | Fixes Excellon slot export by writing each slots start and end coordinates in one G85 block, preserving legacy end-only builder output and keeping round drills separate. Removes manual slot drawing from snapshot helpers so previews use the native reader. |
| [#314](https://github.com/tscircuit/circuit-json-to-gerber/pull/314) | 🐌 Tiny | rushabhcodes | Adds focused expected-failing regressions showing that exported Excellon slots are read as two drill hits, plus passing round-hole controls and visual comparisons of intended slots with independently rendered exports. Production code is unchanged; the PR reproduces the issue rather than fixing it. |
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
| [#376](https://github.com/tscircuit/signal-integrity-pipeline/pull/376) | 🐙 Minor | ⭐⭐ | 0hmX | Updates simulation and copper-scope behavior: incompatible diffusion times in mutually coupled foil groups are rejected instead of using a half-space substitution, and the accompanying tests cover cross-layer scope retention and numerical edge cases. |
| [#378](https://github.com/tscircuit/signal-integrity-pipeline/pull/378) | 🐙 Minor | ⭐⭐ | 0hmX | Fixes numerical validation and scaling behavior in the signal-integrity pipeline, including rejection of nonpassive matrices, column-relative pivot checks, and related simulation and copper-scope behavior. Adds focused tests for matrix scaling, passivity, and pipeline outcomes. |
| [#379](https://github.com/tscircuit/signal-integrity-pipeline/pull/379) | 🐙 Minor | ⭐⭐ | 0hmX | Adds explicit material permittivity characterization frequency handling for dielectric dispersion, limits simulations when the reduced fit does not cover the stimulus and reference frequencies, and updates related copper-scope and simulation behavior. |
| [#380](https://github.com/tscircuit/signal-integrity-pipeline/pull/380) | 🐙 Minor | ⭐⭐ | 0hmX | Removes artificial shunt and contact resistances from generated SPICE decks, represents copper joins with a spanning forest of ideal zero-volt sources, and adjusts solver initialization. Also updates cross-layer copper-scope behavior and related tests. |
| [#381](https://github.com/tscircuit/signal-integrity-pipeline/pull/381) | 🐙 Minor | ⭐⭐ | 0hmX | Expands nearby-copper selection across layer gaps and updates oblique-coupling calculations to account for changing separation and intervening reference surfaces. This is a focused signal-integrity modeling fix, not a change to tscircuitcore. |
| [#382](https://github.com/tscircuit/signal-integrity-pipeline/pull/382) | 🐙 Minor | ⭐⭐ | 0hmX | Integrates changing separation along finite, noncrossing angled trace segments using refined quadrature, removes the prior length cap, and removes a large-separation cutoff in the two-plane kernel. Adds focused numerical tests and updates simulation documentation. |
| [#346](https://github.com/tscircuit/signal-integrity-pipeline/pull/346) | 🐙 Minor | ⭐⭐ | 0hmX | Adds a shared magnetic-field solve for signals crossing the same pair of reference pours, including signed mutual inductance and exterior-lead coupling. It also tightens return-path identification to use pour IDs and standardizes unresolved-reference diagnostics. The PR is explicitly a reproductionfix stack with no visual or circuit-board design change. |
| [#358](https://github.com/tscircuit/signal-integrity-pipeline/pull/358) | 🐙 Minor | ⭐⭐ | 0hmX | Updates oblique trace-coupling calculations to use unrounded closest spacing, allocate available wire length before field solves, omit zero-length contributions, and integrate capacitance across crossing traces. Adds focused regression tests for precise spacing, short-angle coupling, crossing capacitance, declaration-order independence, and solve counts. Documents the approximation and measured performance change. |
| [#347](https://github.com/tscircuit/signal-integrity-pipeline/pull/347) | 🐙 Minor | ⭐⭐ | 0hmX | Adds a shared magnetic-field solve for spanning signal vias that use the same pair of ground pours, emitting signed mutual-inductance terms and accounting for exterior lead coupling. Also tightens return-path identity checks and adds focused numerical, reciprocity, current-conservation, and error assertions. |
| [#367](https://github.com/tscircuit/signal-integrity-pipeline/pull/367) | 🐙 Minor | ⭐⭐ | 0hmX | Adds crossing-aware integration for adjacent-layer oblique capacitance and shares direction grouping with the parallel sweep. Also adds tests for declaration-order symmetry and near-parallel coupling; the PR is described as stacked on 358, so this diff includes runtime implementation despite the description saying test only. |
| [#352](https://github.com/tscircuit/signal-integrity-pipeline/pull/352) | 🐙 Minor | ⭐⭐ | 0hmX | Fixes asymmetric shared-via field reciprocity by projecting the computed current patterns onto a shared magnetic-energy matrix, and adds coupling between same-side exterior leads. Adds a focused four-signal, seven-stitch regression case and reference calculations. |
| [#363](https://github.com/tscircuit/signal-integrity-pipeline/pull/363) | 🐙 Minor | ⭐⭐ | 0hmX | Fixes strobe timing so a clock plateau at the differential midpoint makes overlapping timing results ambiguous instead of inventing setup or hold time. Adds focused tests and documents the behavior. |
| [#369](https://github.com/tscircuit/signal-integrity-pipeline/pull/369) | 🐙 Minor | ⭐⭐ | 0hmX | Fixes omitted electrostatic coupling for nearly parallel traces by using shared direction grouping in oblique routing, with a focused 4 nm-skew regression case. Also updates architecture and accuracy documentation. |
| [#350](https://github.com/tscircuit/signal-integrity-pipeline/pull/350) | 🐙 Minor | ⭐⭐ | 0hmX | Removes weak-coupling screening and isolated-pair grouping from standard RLGC field solves, retaining neighboring conductors in joint solves and deriving pair evidence from assembled cross-section matrices. Updates solver statistics and resolution-limit test inputs accordingly. |
| [#353](https://github.com/tscircuit/signal-integrity-pipeline/pull/353) | 🐙 Minor | ⭐⭐ | 0hmX | Corrects multi-signal shared-via inductance calculations by projecting excitation patterns onto a common magnetic energy matrix, preserving reciprocity and consistent return currents. Enables and strengthens the asymmetric four-signal regression test, with independent reference values across multiple mesh settings. |
| [#360](https://github.com/tscircuit/signal-integrity-pipeline/pull/360) | 🐙 Minor | ⭐⭐ | 0hmX | Replaces the fixed 32 mm default copper search distance with a distance derived from board outline bounds or dimensions, while preserving explicit-distance precedence. Boards without usable dimensions now require an explicit distance. Updates documentation and the channel-inspector input. |
| [#345](https://github.com/tscircuit/signal-integrity-pipeline/pull/345) | 🐙 Minor | ⭐⭐ | 0hmX | Fixes return-path validation so a ground stitch is accepted only when it lands on the specific copper pours referenced by the traces, rather than any pour with the same layer and net. Adds a focused disconnected-island regression case and reports unresolved transfers as structured supply_reference errors. |
| [#364](https://github.com/tscircuit/signal-integrity-pipeline/pull/364) | 🐙 Minor | ⭐⭐ | 0hmX | Prevents flat clock-midpoint plateaus from producing fabricated receiver timing or sampled-margin results, and adds risingfalling regression cases. |
| [#370](https://github.com/tscircuit/signal-integrity-pipeline/pull/370) | 🐙 Minor | ⭐⭐ | 0hmX | Fixes an angle-classification gap in oblique coupling extraction by using the same rounded direction key as the parallel sweep, restoring electrostatic coupling for nearly parallel traces that previously received none. |
| [#341](https://github.com/tscircuit/signal-integrity-pipeline/pull/341) | 🐙 Minor | ⭐⭐ | 0hmX | Uses solver exit status and waveform validation, rather than log keywords, to determine whether transient solves succeeded. Adds focused tests for a valid title containing error and for a nonzero exit code despite complete waveform data. |
| [#326](https://github.com/tscircuit/signal-integrity-pipeline/pull/326) | 🐙 Minor | ⭐⭐ | 0hmX | Removes assumed via geometry and return-path estimates. Missing or irregular via openings now require declared equivalent coax diameters; unresolved reference transfers are marked and prevent runnable deck assembly, withholding receiver margins and forwarded-clock timing. |
| [#325](https://github.com/tscircuit/signal-integrity-pipeline/pull/325) | 🐙 Minor | ⭐⭐ | 0hmX | Replaces shifted five-pole conductor-loss fitting with a direct passive interpolation of the smooth-strip response, regenerates loss coefficients, and removes the crossover-based pole-count restriction. Adds documentation and numerical checks against analytic conductor behavior. |
| [#324](https://github.com/tscircuit/signal-integrity-pipeline/pull/324) | 🐙 Minor | ⭐⭐ | 0hmX | Improves return-current modeling for closely spaced vias: surface-current solving replaces uniform post-current assumptions, a single-return gap is solved analytically, all eligible return stitches are included, and edge-time warnings expose when static modeling omits transit delay. Adds focused numerical and regression tests. |
| [#334](https://github.com/tscircuit/signal-integrity-pipeline/pull/334) | 🐙 Minor | ⭐⭐ | 0hmX | Removes the eight-stitch cutoff and solves return currents across all eligible stitches using a conjugate-gradient field solve; adds an analytic two-post case and vacuum-transit metadata and warnings. |
| [#330](https://github.com/tscircuit/signal-integrity-pipeline/pull/330) | 🐙 Minor | ⭐⭐ | 0hmX | Replaces shifted-table approximation of smooth trace and via-barrel skin impedance with a direct positive resistorinductor interpolation of the DC-to-skin-effect transition. Removes the crossover-based pole-count cutoff and adds conductor-resistance, branch-stamping, and pipeline assertions, plus derivation and accuracy documentation. The documented independent filament comparison remains an acknowledged limitation. |
| [#336](https://github.com/tscircuit/signal-integrity-pipeline/pull/336) | 🐙 Minor | ⭐⭐ | 0hmX | Requires caller-supplied equivalent coax diameters when via spans lack measurable round openings, and rejects unresolved return paths before deck assembly. Adds focused validation and transition tests and updates documentation. |
| [#332](https://github.com/tscircuit/signal-integrity-pipeline/pull/332) | 🐙 Minor | ⭐⭐ | 0hmX | Adds maximum pairwise voltage spread across all three checked simulation waveforms and tracks which receiver bit centers were missed. The sensitivity decision now detects between-trial disagreements and changes in the specific missed-bit indices. |
| [#323](https://github.com/tscircuit/signal-integrity-pipeline/pull/323) | 🐙 Minor | ⭐⭐ | 0hmX | Centers subsequent forwarded-clock timing windows on the first received rising crossing, fixing interval association when clock delay straddles a bit period. Adds focused timing and 75 mm routed-channel regression coverage and updates documentation. |
| [#320](https://github.com/tscircuit/signal-integrity-pipeline/pull/320) | 🐙 Minor | ⭐⭐ | 0hmX | Updates strobe timing analysis to allow one initial interval shift when a guided forwarded clock has no crossing in its first interval, while retaining polarity and swing-threshold checks. Adds a focused regression test and documents the alignment rule and a long-route example. |
| [#338](https://github.com/tscircuit/signal-integrity-pipeline/pull/338) | 🐙 Minor | ⭐⭐ | 0hmX | Adds a closed-form analytical solution for the gap between exactly two return posts, replacing the surface-mesh solve for the single-return case and improving inductance accuracy while avoiding a dense solve. Documents the derivation and limits. |
| [#337](https://github.com/tscircuit/signal-integrity-pipeline/pull/337) | 🐙 Minor | ⭐⭐ | 0hmX | Stops channel deck assembly when a via has an unresolved return path, and detects discontinuity between distinct reference-plane sets even when their mean heights match. Adds a via-specific diagnostic error and updates documentation to reflect that no waveform or receiver verdict is produced. |
| [#328](https://github.com/tscircuit/signal-integrity-pipeline/pull/328) | 🐙 Minor | ⭐⭐ | 0hmX | Fixes RLGC coupling screening so weak pairwise couplings are summed per wire before grouping in every solve mode. This retains neighbors whose combined contribution exceeds the screening threshold and can increase field-solve group sizes. |
| [#335](https://github.com/tscircuit/signal-integrity-pipeline/pull/335) | 🐙 Minor | ⭐⭐ | 0hmX | Tracks the zero-based indices of missed receiver bit centers and compares them across checked simulations. A focused regression test reproduces a miss shifting to another bit while miss count and voltage spread remain unchanged, and verifies the result is marked sensitive. |
| [#284](https://github.com/tscircuit/signal-integrity-pipeline/pull/284) | 🐙 Minor | ⭐⭐ | 0hmX | Preserves finite return-foil loss independently for uncoupled route groups with different copper thicknesses, while retaining the half-space approximation for coupled groups with conflicting return times. Adds numerical tests for transitive coupling and mixed-thickness routes, plus documentation updates. |
| [#280](https://github.com/tscircuit/signal-integrity-pipeline/pull/280) | 🐙 Minor | ⭐⭐ | 0hmX | Updates forwarded-clock timing to reject insufficient single-ended clock swings, identify affected bits, withhold after-edge timing when captures are truncated, and compare timing stability across trials. Adds focused regression tests and documentation. |
| [#267](https://github.com/tscircuit/signal-integrity-pipeline/pull/267) | 🐙 Minor | ⭐⭐ | 0hmX | Adds decision-sensitivity checks across resolution trials, including receiver margin changes and shared timing-window loss. Checked sweeps use the common timing window across trials when comparing corners. |
| [#257](https://github.com/tscircuit/signal-integrity-pipeline/pull/257) | 🐙 Minor | ⭐⭐ | 0hmX | Updates open-stub simulation to derive inductance and capacitance from consistent coaxial geometry, and changes the AC test to compare the first notch against an independent quarter-wave prediction. Documentation clarifies the models assumptions and limitations. |
| [#254](https://github.com/tscircuit/signal-integrity-pipeline/pull/254) | 🐙 Minor | ⭐⭐ | 0hmX | Preserves the roughness-related resistance increment across DC crossover shifts, fits rough-copper loss using foil conductivity, and merges partial material overrides without discarding stackup values. |
| [#252](https://github.com/tscircuit/signal-integrity-pipeline/pull/252) | 🐙 Minor | ⭐⭐ | 0hmX | Releases converter die-rail clamps when physical supplies are present, adds die-relative signal and rail probes for relevant runs, warns when explicit supply voltage differs from the IBIS reference, and rejects transient simulations with reversed die rails. Adds focused native-solver tests and accuracy documentation. |
| [#245](https://github.com/tscircuit/signal-integrity-pipeline/pull/245) | 🐙 Minor | ⭐⭐ | 0hmX | Fixes the stimulus-frequency screen so Standard uses the nine-pole loss fit when a short repeating bit pattern has a low-frequency period, while retaining the five-pole fast path for eligible short-period words. Adds documentation and repeated-word coverage. |
| [#295](https://github.com/tscircuit/signal-integrity-pipeline/pull/295) | 🐙 Minor | ⭐⭐ | 0hmX | Updates checked-sweep aggregation to use the lowest receiver center and constant-pattern margins across the three trials per vendor corner, and withholds combined margins and windows when a corner is sensitive, undersampled, mismatched, or outside the rail range. Adds focused regression coverage and documentation. |
| [#282](https://github.com/tscircuit/signal-integrity-pipeline/pull/282) | 🐙 Minor | ⭐⭐ | 0hmX | Prevents zero-crossing-only clocks from producing misleading timing or combined strobe results, and adds signed receiver-voltage margin measurements at qualified clock crossings. Resolution checks now include margin sensitivity. |
| [#264](https://github.com/tscircuit/signal-integrity-pipeline/pull/264) | 🐙 Minor | ⭐⭐ | 0hmX | Rejects differential die probes when the opposite die pad is missing, and prevents auxiliary global-ground probe copies from receiving receiver guides or margins for a different reference. Adds regression coverage and documents the measurement limits. |
| [#262](https://github.com/tscircuit/signal-integrity-pipeline/pull/262) | 🐙 Minor | ⭐⭐ | 0hmX | Preserves differential die-voltage references by pairing die pads through their source ports, and captures internal die and rail probes for explicitly selected typical IBIS runs. Adds focused tests and updates simulation documentation. |
| [#258](https://github.com/tscircuit/signal-integrity-pipeline/pull/258) | 🐙 Minor | ⭐⭐ | 0hmX | Adds a finite-reference-foil diffusion model to refined and checked channel simulations using a passive resistorinductor ladder, with a half-space fallback when reference diffusion times are nonuniform. The mixed-foil attenuation case is no longer expected to fail; the PR reports reducing its 10 MHz error from 10.66 to 0.87. |
| [#277](https://github.com/tscircuit/signal-integrity-pipeline/pull/277) | 🐙 Minor | ⭐⭐ | 0hmX | Updates return-loop inductance modeling to apply the parallel-plane spreading kernel over the shared signalreturn span while retaining filament contributions for unmatched lengths. Adds a focused boundary-continuity test and clarifies the models assumptions in documentation. |
| [#273](https://github.com/tscircuit/signal-integrity-pipeline/pull/273) | 🐙 Minor | ⭐⭐ | 0hmX | Adds an infinite-parallel-plane magnetic spreading estimate for signal transitions spanning the reference gap, preserves filament integration for partial spans, and exposes the model assumption in transition records and warnings. |
| [#276](https://github.com/tscircuit/signal-integrity-pipeline/pull/276) | 🐙 Minor | ⭐⭐ | 0hmX | Prevents ground-only vias from being treated as valid return stitches when a transition references a power plane. Such transitions now use the disclosed fallback distance estimate and emit a warning; a focused six-layer test checks the estimate is unaffected by ground-via distance. |
| [#266](https://github.com/tscircuit/signal-integrity-pipeline/pull/266) | 🐙 Minor | ⭐⭐ | 0hmX | Adds delay-aligned receiver opening measurements and intersects all valid openings across comparable simulation corners. Preserves the existing unshifted sampling-window result and documents the new measurements and their limits. |
| [#256](https://github.com/tscircuit/signal-integrity-pipeline/pull/256) | 🐙 Minor | ⭐⭐ | 0hmX | Restricts physical feed impedance and SUPPLY probes to identified positive-difference DC rails, preserving square-wave and other ineligible sources as ideal. Adds a duplicate-probe error and documents the eligibility rules. |
| [#234](https://github.com/tscircuit/signal-integrity-pipeline/pull/234) | 🐙 Minor | ⭐⭐ | ShiboSoftwareDev | Fixes oblique coupling over-counting by allotting each wire only its remaining faced length, after accounting for coupled sections and nearer encounters. The tuned-pair regression is enabled as a passing test, and the PCB snapshot is updated. |

<details>
<summary>🐌 Tiny Contributions (97)</summary>

| PR # | Impact | Contributor | Description |
|------|--------|-------------|-------------|
| [#387](https://github.com/tscircuit/signal-integrity-pipeline/pull/387) | 🐌 Tiny | 0hmX | Adds native binary ngspice waveform transport for independent jobs using base64-encoded doubles, with shared header validation and checks for exact row size and finite samples. Routed simulations and non-native runners retain ASCII handling. The reported benchmark shows lower local runtime and close numerical agreement, but this is a targeted performance improvement rather than a broad algorithmic change. |
| [#374](https://github.com/tscircuit/signal-integrity-pipeline/pull/374) | 🐌 Tiny | 0hmX | Adds an opt-in reference-edge distance limit for copper extraction. Without permission, uncovered traces produce a structured stackup error; permitted approximation is recorded and warned about, and via ends no longer provide missing reference heights. |
| [#385](https://github.com/tscircuit/signal-integrity-pipeline/pull/385) | 🐌 Tiny | 0hmX | Adds focused tests for strobe-budget outcomes and copper-connectivity-based return-path stitching. It changes tests only; production behavior is unchanged. |
| [#384](https://github.com/tscircuit/signal-integrity-pipeline/pull/384) | 🐌 Tiny | 0hmX | Refactors the check-modules script by moving its helpers, including the Tarjan traversal, out of the CLI entry point while preserving the entry point and reported behavior. No rule or scan-scope changes are described. |
| [#377](https://github.com/tscircuit/signal-integrity-pipeline/pull/377) | 🐌 Tiny | 0hmX | The visible diff updates and adds automated tests for copper-scope selection, simulation behavior, and numerical edge cases. It does not show production implementation changes; the PRs stated imported-board behavior is not demonstrated in the provided diff. |
| [#383](https://github.com/tscircuit/signal-integrity-pipeline/pull/383) | 🐌 Tiny | 0hmX | Removes the two-plane kernels fixed 200-spacing cutoff and scales the hyperbolic expression to avoid overflow, allowing representable field terms to be evaluated at larger separations. Adds a focused analytic decay and underflow test and documents the derivation and limits. |
| [#343](https://github.com/tscircuit/signal-integrity-pipeline/pull/343) | 🐌 Tiny | 0hmX | Adds focused simulation tests comparing rotated and shared-return-via results against independent numerical references, plus clearer structured error assertions and README guidance. No production implementation changes. |
| [#344](https://github.com/tscircuit/signal-integrity-pipeline/pull/344) | 🐌 Tiny | 0hmX | Adds angular sinecosine current modes to the multi-stitch return-via solve, improving modeled current fractions and inductance while leaving the single-return solution unchanged. Also adds shared-field and return-path tests and documents model assumptions and limitations. |
| [#349](https://github.com/tscircuit/signal-integrity-pipeline/pull/349) | 🐌 Tiny | 0hmX | Adds and exports strobeBudget, which computes setup and hold slack and a feasible shared clock-shift interval across selected probes and captures. It checks timing-input coverage, resolution and rail conditions, and reports limiting probes. Adds focused unit and simulation-backed tests plus usage documentation. |
| [#354](https://github.com/tscircuit/signal-integrity-pipeline/pull/354) | 🐌 Tiny | 0hmX | Adds a regression reproduction for combining DDR strobe budgets from PRBS runs with different seeds, alongside multi-lane budget support, timing-input compatibility checks, finite-value validation, and limiting-lane results. This is not a test-only PR: it changes production behavior. |
| [#355](https://github.com/tscircuit/signal-integrity-pipeline/pull/355) | 🐌 Tiny | 0hmX | Adds ordered timing-input hashes to channel results and requires matching hashes when combining strobe budgets. Supports evaluating multiple data probes together for a shared clock, reports the limiting proberun and minimum data margin, and rejects non-finite strobe measurements. Adds focused budget tests and documentation. |
| [#359](https://github.com/tscircuit/signal-integrity-pipeline/pull/359) | 🐌 Tiny | 0hmX | Changes the default copper-scope search distance from a fixed 32 mm to the board diagonal when no distance is specified, and documents the behavior. Adds a rendered-board test comparing implicit, explicit 32 mm, and diagonal search distances. |
| [#368](https://github.com/tscircuit/signal-integrity-pipeline/pull/368) | 🐌 Tiny | 0hmX | Adds an integrated electrostatic capacitance estimate for traces crossing on adjacent layers, sampling separation along the shorter crossing trace. It also aligns oblique direction grouping and adds coverage for crossing order independence and a near-parallel angle-gap case. The model remains an explicitly limited approximation; the PR reports that its numerical sensitivity check is not physical validation. |
| [#365](https://github.com/tscircuit/signal-integrity-pipeline/pull/365) | 🐌 Tiny | 0hmX | Updates arrival-window detection to reject midpoint plateaus, reversals, and captures that never reach the target logic band, while retaining valid aligned openings. Adds focused waveform tests and documents the behavior. |
| [#361](https://github.com/tscircuit/signal-integrity-pipeline/pull/361) | 🐌 Tiny | 0hmX | Fixes Workbench copper-distance handling by reading and writing the standard nearby_copper_inclusion_distance field and rejecting legacy workbench_scope_distance_mm declarations with a diagnostic. Adds focused regression tests; this is a narrow behavior fix, not a broad algorithmic change. |
| [#356](https://github.com/tscircuit/signal-integrity-pipeline/pull/356) | 🐌 Tiny | 0hmX | Extends strobeBudget to accept multiple data probes sharing a strobe, intersecting their timing limits and reporting the lim