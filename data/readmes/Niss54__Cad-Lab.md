<div align="center">

# Cad-Lab 2026

**Offline Windows Desktop CAD Workstation + AI CAD Studio**

Blank-canvas 2D/3D drafting with AutoCAD-style workflow, Dynamic Input HUD, live 2D + 3D split viewports, Hatch & Gradient, Dimension Style Manager, DXF R2000 import/export, and AI-assisted parametric design — by **Nissh Maurya (`Niss54`)**.

[![Version](https://img.shields.io/badge/version-7.4.0-2563eb)](https://github.com/Niss54/Cad-Lab/releases/latest)
[![npm](https://img.shields.io/npm/v/cad-lab?color=cb3837&label=npx%20cad-lab)](https://www.npmjs.com/package/cad-lab)
[![npm core](https://img.shields.io/npm/v/cad-lab-core?color=cb3837&label=npm%20cad-lab-core)](https://www.npmjs.com/package/cad-lab-core)
[![UI CI](https://github.com/Niss54/Cad-Lab/actions/workflows/ui-ci.yml/badge.svg)](https://github.com/Niss54/Cad-Lab/actions/workflows/ui-ci.yml)
[![Live Web App](https://img.shields.io/badge/web-cad--lab--gamma.vercel.app-0ea5e9)](https://cad-lab-gamma.vercel.app)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64%20%7C%20Web-1f2937)](#install)
[![License](https://img.shields.io/badge/license-MIT-4ade80)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-22c55e)](CONTRIBUTING.md)

[Live Web App](https://cad-lab-gamma.vercel.app) · [Download Windows `.exe` (v7.4.0)](https://github.com/Niss54/Cad-Lab/releases/latest) · [`npm i cad-lab-core`](https://www.npmjs.com/package/cad-lab-core) · [Contributing](CONTRIBUTING.md) · [Roadmap](ROADMAP.md) · [Install](#install) · [Features](#features) · [Honest Limits](#honest-limits)

</div>

---

## Screenshots

### Blank Default Canvas (`Drawing1`) — Ready to Draft From Scratch
Red **X** / green **Y** origin axes, dark architectural grid, live units selector (`ft | m | mm`), searchable Tool Palettes (`Model | AEC | Elec | Mech`), Properties, 10 Layers (incl. `Defpoints`), and QuickCalc (`√` + `→ Cmd`).

![Cad-Lab 2026 Blank Canvas](docs/screenshots/v6-blank-canvas.png)

### Custom Drafting + Brick Hatch + Marquee Crossing Selection
Chained `LINE` with direct-distance entry (`6` + Enter = exact `6.00 ft`), `RECT` filled with real `BRICK` hatch, `CIRCLE`, and live green dashed right-to-left **CROSSING** selection box.

![Custom Drafting with Brick Hatch and Crossing Select](docs/screenshots/v6-crossing-select.png)

### Live `2V` Split Viewports — Synchronized 2D Top + 3D Iso
Every edit and selection updates **simultaneously** in 2D SVG drafting (left) and 3D WebGL extrusion (right).

![Live 2V Split Viewports with Custom Diagram](docs/screenshots/v6-live-2v-split.png)

### Built-in Example Templates (`Design Ctr → Templates`)
| `30'-0" × 20'-0"` 2BHK (8 Red Columns, Exact Math) | `30'-0" × 20'-0"` 3D Extruded View |
| :---: | :---: |
| ![30x20 2D Floor Plan](docs/screenshots/v4-plan-30x20-2d.png) | ![30x20 3D Columns View](docs/screenshots/v4-plan-30x20-3d.png) |

| `36'-0" × 24'-0"` 3BHK + Stairs + Balcony (`2V` Split) | `Plot - Model` White A4 Blueprint Preview |
| :---: | :---: |
| ![36x24 Plan in 2V Split](docs/screenshots/v5-plan-36x24-2v.png) | ![Plot Preview A4 Sheet](docs/screenshots/v4-plot-preview.png) |

### Interactive CAD Dialogs & Web Studio
| Hatch & Gradient Manager (9 Distinct Patterns + Gradient) | Dimension Style Manager (Live Vector Preview) |
| :---: | :---: |
| ![Hatch and Gradient Manager](docs/screenshots/v5-hatch-gradient.png) | ![Dimension Style Manager](docs/screenshots/v5-dimstyle-manager.png) |

![Cad-Lab Web AI Studio Landing](docs/screenshots/web-3d-studio.png)

---

## Install

### Option 1: One-Command Terminal Install (`npx cad-lab`) — Fastest
Run this in **PowerShell**, **CMD**, or **Git Bash** (Node.js 18+):

```bash
npx cad-lab
```
Downloads the latest Windows `.exe` from GitHub Releases, verifies **SHA-256**, and launches the installer automatically. (`--silent`, `--no-launch`, `--dry-run`, `--info` supported.)

### Option 2: PowerShell Installer (No Node Required — Fast IPv4)
Downloads the latest Windows installer directly using `curl.exe -4` (avoids PowerShell IPv6 hangs & slow progress bars), verifies SHA-256, and launches the setup wizard:

```powershell
curl.exe -4 -fsSL https://raw.githubusercontent.com/Niss54/Cad-Lab/main/install.ps1 -o "$env:TEMP\cadlab.ps1"; & "$env:TEMP\cadlab.ps1"
```

### Option 3: Windows CMD (Fast IPv4, Live Progress Bar)
```bat
curl.exe -4 -fSL https://raw.githubusercontent.com/Niss54/Cad-Lab/main/install.cmd -o install.cmd && install.cmd
```

### Option 4: Run From Source (Web + Desktop)
```bash
git clone https://github.com/Niss54/Cad-Lab.git
cd Cad-Lab

# Run Web UI locally (http://127.0.0.1:5173)
cd ui
npm install
npm run dev

# Build Offline Windows Desktop App (.exe installer -> desktop/release/)
npx vite build --base=./
cd ../desktop
npm install
npm run dist:win
```

### Option 5: Run Optional Python API Locally
```bash
pip install -r requirements-cloud.txt
uvicorn api.app:app --host 127.0.0.1 --port 8080
```

### Option 6: Use the Core Engine as an npm Package (`cad-lab-core`)
```bash
npm install cad-lab-core
```
Zero-dependency TypeScript package shipping the 2D R-Tree, Delta Undo/Redo, 10-mode OSNAP, PowerTrim, DXF R2000 bulge/BLOCK/HATCH IO, `.pat` island hatch + Green's moments/MOI, 2D Parametric Constraint Solver + MUC core, Image Tracer, and Visual DXF Diff.

> **Live Web App:** Try Cad-Lab directly in your browser at **https://cad-lab-gamma.vercel.app** (API: `https://cad-lab-api.onrender.com`).

---

## Features

### Real-AutoCAD Blank-Canvas Drafting Engine
- **Blank Default Canvas (`Drawing1`):** Opens clean with red `X` / green `Y` UCS origin axes, snap grid, and quick-start pills (`Line`, `Rect`, `Circle`, `Examples`).
- **Dynamic Input HUD:** Live floating cursor readout (`L 7.40 ft  ∠ 0.0°`, `W × H`, `R ... ft`) while drawing.
- **Direct Distance Entry & Chained `LINE`:** Keep clicking to chain continuous lines; type a number (e.g. `12`) + `Enter` to draw exact length along the cursor angle; `C` closes loops; `Space` finishes or repeats the last command; right-click or `Esc` ends.
- **Window & Crossing Marquee Selection:** Drag left-to-right for **blue Window** selection (fully inside) or right-to-left for **green dashed Crossing** selection (touching).
- **OSNAP Markers:** Live `ENDPOINT` (square), `MIDPOINT` (triangle), `CENTER` (circle), and `QUADRANT` snapping (`F3`), plus **Ortho** (`F8`) and **Polar** tracking.
- **Live Rubber-Band Previews:** `Line`, `Polyline`, `Spline`, `Rect`, `RevCloud`, `Circle`, `Ellipse`, `Polygon`, `Arc`, `DimLinear`, `DimAligned`, `DimAngular` (3-point angle in degrees), `Leader`, `Measure Distance`, and `Measure Area`.

### Panels, Dialogs & Tools
- **Searchable Tool Palettes:** `Model | AEC | Elec | Mech` tabs, collapsible `Blocks` (19 architectural/furniture/symbol vector blocks incl. `Stairs`, `NorthArrow`, `Level`, `Section`, `Detail`), `Hatches`, `Dimensions`, `Draw`, `Modify`, `Others`.
- **Hatch & Gradient Manager:** `SOLID`, `ANGLE`, `ANSI31`, `ANSI32`, `ANSI33`, `ANSI34`, `CONCRETE`, `BRICK`, `STEEL` + **2-color Linear Gradient**, live color, angle, and scale preview.
- **Dimension Style Manager:** `Standard`, `Architectural`, `Engineering`, `ISO-25`, `Metric (mm)` with live vector preview, `Set Current`, `New...`, color/precision/height/suffix editing.
- **Insert Block Dialog:** Live block preview, on-screen click placement or exact `X / Y / Scale / Rotation°`.
- **Design Center:** Switch between **Example Templates** (`30'×20' 2BHK`, `36'×24' 3BHK + Stairs + Balcony`, `15×10m Metric 3BHK`), `Blocks`, and `Open Drawings`.
- **Right Dock:** `Properties` (Color, Layer, Linetype, Lineweight, Thickness, Visual Style, live View bounds), searchable **10-Layer Manager** (`0`, `Defpoints`, `Walls`, `Doors`, `Windows`, `Furniture`, `Dimensions`, `Hatch`, `Text`, `Centerline`), and **`QuickCalc`** (`MC/MR/M+/M-/MS`, `√`, `ft ↔ m / mm / in`, `→ Cmd` inject).
- **Live Multi-Viewport Split:** Single (`1`), Vertical Split (`2V`), Horizontal Split (`2H`) — synchronized 2D Top + 3D Iso WebGL views with `Realistic`, `Conceptual`, `Shaded`, `Shaded with Edges`, and `Wireframe` styles.
- **File I/O & Plot:** Native Electron Open/Save/Save As (`.cadlab.json` + **DXF R2000 `AC1015`**), PDF plotting, Vector SVG export, and live A4/A3/A2/A1 `Plot - Model` preview.
- **Precision Core (P0–P3 — v7.0.0):**
  - **2D R-Tree Spatial Index & Delta Undo/Redo (`500` depth):** Instant hit-test/snap/marquee queries (`DIAG` stats) and compact `Hist` transaction log covering geometry, layers, dimStyles, grip drags, and macros.
  - **10-Mode OSNAP & PowerTrim:** `Endpoint`, N-division `Midpoint`, `Center`, `Quadrant`, `Intersection`, `Perpendicular`, `Tangent`, `Nearest`, `Extension`, `Grid` (`OS▾`); drag-sweep **PowerTrim** (`Shift` = Extend), 2-entity **Fillet/Chamfer**, safeguarded **Offset**, and **Rect/Polar Array**.
  - **Full DXF R2000 Round-Trip & Pick-Point Hatch Engine:** `bulge` (group `42`), real `BLOCK`/`INSERT`/`ATTRIB`, `HATCH`, `ELLIPSE`, `SPLINE`, `ARC`, `DIMENSION`; `.pat` compiler (`IMPORTPAT`) + closed-loop island hatching with exact **Area, Centroid, `Ixx`/`Iyy`**.
  - **AI Drafting UX & Printing:** **`BLOCKIFY`**, **`CopyGuided`** (auto-align & break walls), **`Quad Cursor` (`Q`)**, right-drag **`Mouse Gestures` (`MG`)**, editable **`CTB/STB` pen plot styles**, **`Layout1`/`Layout2` Paper Space `MVIEW`**, **Annotative Scale**, and multi-sheet **`Publish All`**.
  - **Parametric Studio, Dynamic Blocks, Macros & XREF:** Live 2D **Constraint Solver + Minimal Unsatisfiable Core (MUC)** conflict isolation; Design Table presets, Visibility States (`Open`/`Closed`/`Double Swing`), inline `ATTRIB` tags & **BOM CSV/Table**; **sandboxed JS Macro & zero-`eval` AutoLISP-lite console**; and live faded **XREF** underlays.
  - **Image Tracer & Visual DXF Diff (v7.1.0):** Client-side PNG/JPG/WebP floor-plan vectorization (`TRACE`: Otsu plateau-midpoint threshold + Zhang-Suen thinning + ortho-snap merging + faded raster underlay on `TRACED` layer) and **Activity Insights Visual Diff** (`DIFF` / `COMPARE`: 20-snapshot ring buffer, cross-DXF geometry matching, green=added / red dashed=removed / amber=moved arrow overlay, 1-click Restore).
- **Clipboard & Audit:** `Ctrl+C` / `Ctrl+V` entity cloning, `Match Properties` (`MA`), `Group`, `Check` (zero-length/duplicate/lock audit), `List`, `ID Point`, `Area`, `Dist`, and `AI 3BHK 36x24` prompt generator.

### Native Performance & Cad-Lab Platform Modules
Bundled inside the desktop app (when built locally) and exposed in the Web Workspace tabs:
- **Rust (`native/cad_fast_rs`):** High-speed binary STL/mesh parsing & duplicate geometry hashing (`cad_fast_rs.exe`).
- **C++ (`native/cad_sidecar_cpp`):** Native geometry sidecar service (`cad_sidecar.exe`).
- **Python Platform (`api/`, `perf/`, `collab/`, `interop/`, `verify/`, `grammar/`):** FastAPI backend, Salsa-style incremental DAG cache (`perf/dag.py`), collaboration, multi-CAD interoperability routing, formal checks, and parametric `CadQuery` compilation.
- **AI Web Studio (`ui/src/stitch/`):** Prompt-driven 2D/3D floor-plan generator with Google OAuth 2.0, inline double-click editing, and legal pages (`/terms`, `/privacy`, `/acceptable-use`).

---

## Commands & Shortcuts

| Command / Key | Action | Command / Key | Action |
| :--- | :--- | :--- | :--- |
| `L` | Chained `LINE` | `M` / `CO` / `RO` / `SC` | Move / Copy / Rotate / Scale |
| `PL` / `SPL` | Polyline / Spline | `TR` / `EX` / `F` / `CHA` | Trim / Extend / Fillet / Chamfer |
| `REC` / `C` / `A` / `EL` / `POL` | Rect / Circle / Arc / Ellipse / Polygon | `MA` / `GRP` / `O` / `AR` | MatchProp / Group / Offset / Array |
| `DLI` / `DAL` / `DAN` | Linear / Aligned / Angular Dim | `H` / `HG` / `DST` / `DC` | Hatch / Hatch Dialog / DimStyle / Design Center |
| `RC` / `LE` / `TB` / `T` | RevCloud / Leader / Table / Text | `I` / `PLOT` / `DXF` / `3D` | Insert Block / Plot / DXF Export / Toggle 3D |
| `CHECK` / `LIST` / `ID` / `DIST` / `AREA` | Drawing audit & measurement | `AI 3BHK 36x24` | Generate parametric floor plan |
| `12` + `Enter` | Direct-distance length along cursor | `10,5` / `@5,0` / `@5<45` | Absolute / relative / polar coordinates |
| `BLOCKIFY` / `CG` | Auto-block / CopyGuided | `QUAD` / `MG` (`GESTURES`) | Quad Cursor / Radial wheel |
| `CONS` / `CSOLVE` / `MUC` | Parametric Solver & MUC | `MACRO` / `LISP` | Sandboxed JS / LISP-lite |
| `XREF` / `BOM` / `ATTRIB` | Underlays / BOM Schedule | `MVIEW` / `CTB` / `PUBLISH` | Layouts / Plot styles / Sheet Set |
| `TRACE` / `RASTER` | Image Tracer → vector walls | `DIFF` / `COMPARE` / `INSIGHTS` | Visual DXF diff overlay |
| `OS` / `HIST` / `DIAG` | OSNAP / Delta History / R-Tree | `IMPORTPAT` (`PAT`) | Custom `.pat` hatch loader |
| `F3` / `F8` | Toggle OSNAP / Ortho | `Ctrl+Z` / `Ctrl+Y` / `Ctrl+S` | Undo / Redo / Save |
| `Ctrl+C` / `Ctrl+V` / `Del` | Copy / Paste / Erase | `Space` / `Esc` / Right-click | Finish or repeat / Cancel / End chain |

---

## Repository Structure

```text
Cad-Lab/
├── ui/src/autocad/         # AutoCAD-style workstation (v7.4.0, P0–P3 + 3D/IR + Scripting v2/Plugins)
│   ├── AutoCadWorkbench.tsx
│   ├── LeftToolPalettes.tsx
│   ├── RightDockPanels.tsx
│   ├── CadDialogs.tsx      # Hatch & Gradient, DimStyle, Insert, Design Center
│   ├── P0Overlays.tsx      # OSNAP popover, Delta History, Modify toolbar
│   ├── P3Panels.tsx        # Constraints/MUC, Macro/LISP, XREF, BOM Schedule
│   ├── PaperSpaceView.tsx  # MVIEW layouts, title block, annotative scale
│   ├── PlotStyleEditor.tsx # CTB/STB pen table editor
│   ├── QuadCursor.tsx      # Context hover menu
│   ├── MouseGestures.tsx   # 8-sector right-drag radial wheel
│   ├── spatialIndex.ts     # 2D R-Tree multi-box index
│   ├── transactions.ts     # Delta Undo/Redo (500 depth)
│   ├── snapEngine.ts       # 10-mode OSNAP + AutoTrack guides
│   ├── modifyTools.ts      # PowerTrim, 2-entity Fillet/Chamfer, Offset, Array
│   ├── patParser.ts        # .pat hatch compiler & island clipper
│   ├── hatchEngine.ts      # Pick-point closed loop + Green moments/MOI
│   ├── blockify.ts         # Signature-based auto-block detection
│   ├── copyGuided.ts       # Wall-aligned copy with auto-break
│   ├── ctb.ts / paperSpace.ts / dynamicBlocks.ts / xrefEngine.ts
│   ├── constraintSolver.ts # Damped LM 2D solver + MUC conflict core
│   ├── cadScript.ts        # Sandboxed JS Macro & AutoLISP-lite runner
│   ├── CadViewport3D.tsx   # Live Three.js WebGL 3D extrusion
│   ├── QuickCalc.tsx       # Safe recursive calculator + unit converter
│   ├── blocks.ts           # Architectural/furniture/symbol vector blocks
│   ├── geometry.ts         # Exact math, templates, hit-testing
│   ├── dxfIO.ts            # Full DXF R2000 (AC1015) bulge/BLOCK/HATCH/SVG IO
│   └── commands.ts         # Command aliases & coordinate parser
├── ui/src/stitch/          # AI CAD Studio, 3D Hero, Google OAuth, Legal pages
├── desktop/                # Electron 35 + electron-builder Windows installer
├── native/                 # Rust (cad_fast_rs) & C++ (cad_sidecar_cpp) engines
├── api/ perf/ collab/ interop/ verify/  # Python FastAPI backend & engineering gates
├── docs/screenshots/       # Verified app screenshots
├── install.ps1             # One-line PowerShell installer
└── install.cmd             # Windows CMD launcher
```

---

## Honest Limits

- **No native `.dwg`:** `.dwg` is proprietary to Autodesk. Cad-Lab reads/writes **AutoCAD DXF R2000 (`AC1015`)** and **`.cadlab.json`**.
- **Unsigned Windows installer:** Built without a paid code-signing certificate; Windows SmartScreen may show *"More info → Run anyway"* on first launch.
- **No desktop ACIS/Parasolid booleans yet:** The 2D Parametric Constraint Solver + MUC core is live in the desktop canvas, while 3D view extrudes 2D geometry for visualization; full commercial solid booleans are handled in the Python/OpenCascade pipeline rather than the desktop JS core.
- **Web vs Desktop:** Google OAuth & cloud replay run on the hosted web app; the desktop `.exe` launches straight into the offline CAD workstation with zero login required.

---

## Contributing & Community

Contributions of all sizes are welcome! Start here:

- Read [CONTRIBUTING.md](CONTRIBUTING.md) for local setup, coding rules, and PR checks.
- Browse [`good first issue`](https://github.com/Niss54/Cad-Lab/labels/good%20first%20issue) and [`help wanted`](https://github.com/Niss54/Cad-Lab/labels/help%20wanted) tickets.
- Check the [ROADMAP.md](ROADMAP.md), [CHANGELOG.md](CHANGELOG.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), and [SECURITY.md](SECURITY.md).
- Star or fork the repo if Cad-Lab helps your drafting or engineering workflow!

---

## Author

Built & maintained by **Nissh Maurya ([`Niss54`](https://github.com/Niss54))** — [Cad-Lab Repository](https://github.com/Niss54/Cad-Lab) · [MIT License](LICENSE).
