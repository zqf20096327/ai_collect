# 🦓 OpenZebra

<p align="center">
  <b>Pure-Rust Construction Engineering Schedule, JGJ/T 121 Dual-Code Time-Scaled Network & AutoCAD DXF Engine</b><br>
  <b>English</b> · <a href="./README_ZH.md">简体中文</a> · <a href="https://yqy666.online/zebra/"><b>🚀 CN Cloud .mpp/Excel → CAD/PDF Converter</b></a> · <a href="https://yqy624.github.io/open-zebra/"><b>🌐 Live Interactive Workbench</b></a> · <a href="https://github.com/yqy624/open-zebra/releases"><b>📦 Prebuilt Binaries</b></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Core-100%25%20Rust-b7410e?style=flat-square&logo=rust" alt="100% Rust">
  <img src="https://img.shields.io/badge/Runtime%20Deps-Zero%20(No%20Python%20%2F%20No%20Java%20%2F%20No%20Chrome)-0f766e?style=flat-square" alt="Zero Runtime Deps">
  <img src="https://img.shields.io/badge/Formats-.mpp%20%7C%20.xer%20%7C%20.xlsx%20%7C%20.xml%20%7C%20.dxf%20%7C%20.svg%20%7C%20.png-1d4ed8?style=flat-square" alt="Formats">
  <img src="https://img.shields.io/badge/MCP-Stdio%20%26%20Skill%20Ready-7c3aed?style=flat-square" alt="MCP Ready">
  <img src="https://img.shields.io/badge/License-AGPL--3.0--only-111827?style=flat-square" alt="AGPL-3.0">
  <a href="https://glama.ai/mcp/servers/yqy624/open-zebra"><img src="https://glama.ai/mcp/servers/yqy624/open-zebra/badges/score.svg" alt="OpenZebra MCP server"></a>
</p>

**No commercial Zebra Progress (¥3,000/yr + cloud login), no MS Project / Primavera P6, and no Python/Java/Chrome runtime required.** Drop in a native binary Microsoft Project `.mpp` file, an Oracle Primavera P6 `.xer` file (auto-detecting `GB18030` / `UTF-8`), or an Excel formula schedule `.xlsx`—or ask any AI Agent in one sentence—to deterministically compute Critical Path Method (CPM) schedules in milliseconds and export **1:1 Field-Authentic WBS Gantt Charts + Chinese National-Standard Dual-Code Time-Scaled Network Diagrams (`双代号时标网络图`, `JGJ/T 121`) + Co-axial Labor Dynamic Curves + Native 300-DPI PNGs + Multi-Layer AutoCAD `.dxf` Drawings**.

![OpenZebra 1:1 Field-Authentic Engineering Schedule Output](./docs/showcase_combo.png)

---

## ✨ Key Capabilities

1. **Single-Binary Pure-Rust Core (`open-zebra`)**:
   - Compiles into one self-contained native binary (~8.6 MB) embedding the full CPM/ADM solver, `.mpp`/`.xlsx` parsers, `resvg` + `tiny-skia` in-memory 300-DPI PNG rasterizer, AutoCAD `.dxf` writer, MCP JSON-RPC server, and the standalone offline HTML5 workbench (`open-zebra bundle-html`).
   - Replays 28 real-world multi-hundred-task engineering `.mpp`/`.xlsx` schedules in **~45 ms per project** (excluding rasterization) with zero external runtime dependencies.
2. **Direct Binary `.mpp` & Excel Formula (`.xlsx`) Ingestion**:
   - Native OLE2 Compound File Binary (`.mpp`, Project 2003–2024) stream parser supporting WBS outline hierarchy, deleted-slot filtering, custom `Text1..Text5` engineering quantities/units, and `FS` / `SS` / `FF` / `SF` + positive/negative `Lag` links;
   - Smart Excel `.xlsx` reader that skips `<col hidden="1"/>` scratch columns and extracts live `FS` / `SS+Lag` dependencies directly from cell formulas (`=F4+1`, `=E3+3`, `=F6+3`).
3. **1:1 Field-Authentic Engineering Blueprints**:
   - **9-Column MS Project / Zebra Gantt Chart**: `标识号 | 大纲数字 | 任务名称 | 单位 | 工程量 | 工期 | 开始时间 | 完成时间 | 前置任务`, natural 2-tier `年/季/月/日` rulers, sharp `#FF0000` critical & `#0000FF` normal bars, `#000000` downward-hooked summary beams (`┏━━━━┓`), and orthogonal right-angle dependency step-arrows (`┐▼` / `┌►`);
   - **National-Standard `JGJ/T 121` Red/Black Dual-Code Time-Scaled Network (`双代号时标网络图`)**: strictly topological circle event nodes (`①→②`, `i < j`), red critical spine, horizontal black wavy free-float lines (`(FF)` annotated above wave), dashed dummy arrows (`虚工作`), mirrored top/bottom calendar rulers, and standard `图例 + 说明` block;
   - **Native Layered AutoCAD `.dxf`** (`SOLID`-filled red/blue bars, layered `3_CRITICAL_PATH`, `4_GANTT_BLUE`, `5_ADM_NORMAL_WORK`, `6_DUMMY_WORK`, `7_EVENT_NODES`, `8_LABOR_CURVE`) ready for AutoCAD / ZWCAD / GstarCAD;
   - **Construction Plan Chapter 3 Bridge**: locked 7-column `表3.1-1 施工计划工期表` Markdown + `resource_bus.json` distinguishing single-shift concurrent peak crew from two-shift registered crew totals.
4. **Zero-Install Offline HTML5 Workbench (`web/open-zebra.html`)**:
   - Double-click in any browser on an offline meeting-room PC (even parses `.mpp` & `.xlsx` and exports `.dxf` pure client-side!), featuring inline `1SS+5` spreadsheet editing and **Single-Path Spotlight (`单线聚光灯`)**.

| JGJ/T 121 Red/Black Dual-Code Time-Scaled Network | Native AutoCAD `.dxf` Verified in CAD Engine |
| --- | --- |
| ![Dual-Code Network](./docs/showcase_network.png) | ![AutoCAD DXF](./docs/showcase_cad_dxf.png) |

![OpenZebra Interactive Workbench](./docs/showcase_workbench.png)

---

## 🚀 One-Sentence Install for Any AI Agent

Paste into **Claude Code, Cursor, Codex, Antigravity, QuickAgent, Windsurf, or Cline**:

```text
Clone https://github.com/yqy624/open-zebra , run ./install.sh to build and install the native Rust `open-zebra` binary, register `open-zebra mcp` as an MCP server, generate a sample 600m tunnel construction schedule with Gantt + JGJ/T 121 Dual-Code Time-Scaled Network + AutoCAD DXF to verify, and show me the outputs.
```

### CLI & MCP Quickstart

```bash
git clone https://github.com/yqy624/open-zebra.git
cd open-zebra
./install.sh

# 1. Generate full 12-file deliverable suite from an engineering craft template (tunnel | pit | building | steel | road)
open-zebra template --type tunnel --name "交通洞施工总进度计划" --length 600 --start 2027-03-01 --out-dir ./out

# 2. Convert any MS Project (.mpp/.xml), Excel (.xlsx/.xls/.csv), or schedule PDF -> 300-DPI PNG + SVG + AutoCAD .dxf + Table 3.1-1
open-zebra import ./schedule.mpp --out-dir ./out

# 3. Extract the embedded zero-install single-file offline HTML workbench for USB / meeting room projection
open-zebra bundle-html -o ./OpenZebra-Workbench.html

# 4. Export any schedule SVG into a single-page landscape vector PDF (A0-A4, default A3)
open-zebra pdf ./out/交通洞施工总进度计划_施工进度横道图.svg --paper A3 -o ./out/schedule_A3.pdf

# 5. Run as an MCP stdio server or local Studio HTTP service
open-zebra mcp
open-zebra serve --port 18945

# 6. Run full Rust integration test suite, Clippy, and Playwright workbench E2E suite
cargo test
cargo clippy --all-targets -- -D warnings
node tests/workbench.cjs
```

### Interactive Workbench Editing & Print / PDF Layout

Open [web/open-zebra.html](./web/open-zebra.html) (or try the [Live GitHub Pages Workbench](https://yqy624.github.io/open-zebra/)) directly in any browser:
- **Auto-Draft & 100-Step Undo/Redo**: Drafts persist automatically in `localStorage`; press `Ctrl+Z` / `Ctrl+Y` to undo/redo up to 100 edits, and paste multi-row ranges directly from Excel into the grid.
- **Direct Canvas Bar & Dependency Dragging**: Drag any Gantt bar horizontally to adjust earliest start dates, drag left/right handles to resize duration, or toggle **Connect Tasks (`连接工序`)** to visually drag `FS / SS / FF / SF` links between bars.
- **Project Calendars, Productivity Sizing & Baseline Tracking**: Configure custom non-working intervals (`2027-03-03~2027-03-04`) and makeup workdays (`+2027-03-06`), compute durations from equipment productivity, and snapshot **Baselines** (gray baseline bars vs. green actual bars with status-date variance and per-shift labor ceiling checks).
- **Zebra-Grade Field Control Suite (v2.5)**:
  - **Dual-Code Network Frontline & 1-Click Straighten (`前锋线纠偏`)**: Renders jagged progress frontlines across Gantt, `JGJ/T 121` Dual-Code Time-Scaled Network, and AutoCAD `.dxf` (`10_FRONTLINE`), plus 1-click frontline straightening to forecast downstream finish shifts;
  - **WBS Partition Swimlanes & Parent-Child Folded Network (`分区泳道 & 父子折叠`)**: Isolates top-level WBS sections into clean horizontal network swimlanes and syncs table section folding to collapse sub-networks into executive parent arrows;
  - **Weekly / Monthly Period Slicer (`周/月计划截取`)**: Slices any date window into a zoomed-in Period Gantt SVG and structured crew/quantity dispatch Markdown sheet;
  - **`JGJ/T 121` Network Logic Doctor (`逻辑体检医生`)**: Detects dangling open-end sinks, unanchored open starts, excessive negative lags, and redundant transitive links with 1-click auto-closing;
  - **Deadline Back-Scheduling (`按完工日倒排开工`)**: Computes the exact latest must-start date backward from any target completion deadline respecting project workweeks and holiday breaks.
- **A0–A4 Engineering Sheet & Multi-Page PDF Printing**: Configure `A0`–`A4` landscape/portrait sheets with engineering title blocks and automatic multi-page Gantt row pagination with repeated table headers.

---

## 🔍 Glama MCP Directory & Online Inspector

You can inspect OpenZebra's MCP tool schemas (`zebra_generate_from_template`, `zebra_import_and_convert`, `zebra_build_custom_schedule`) on the [Glama MCP Server Directory](https://glama.ai/mcp/servers/yqy624/open-zebra):
- Browse the server's tools, input schemas, and check its quality score at [glama.ai/mcp/servers/yqy624/open-zebra](https://glama.ai/mcp/servers/yqy624/open-zebra);
- Test MCP JSON-RPC calls interactively using [Glama MCP Inspector](https://glama.ai/mcp/inspector).

---

## 📄 License & Commercial / Custom Engineering Support

Licensed under **`AGPL-3.0-only`** (see [LICENSE](./LICENSE)). Free for engineers, construction teams, researchers, and open-source use.

For **closed-source commercial embedding (dual-licensing)**, **private enterprise deployment**, or **custom construction schedule / CAD drawing / AI Agent workflow customization**, feel free to open an issue on [GitHub Issues](https://github.com/yqy624/open-zebra/issues) or contact **`861909924@qq.com`**.
