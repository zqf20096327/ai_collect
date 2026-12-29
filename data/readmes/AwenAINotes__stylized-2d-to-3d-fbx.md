<div align="right">
  <strong>English</strong> | <a href="./README_CN.md">简体中文</a>
</div>

<div align="center">

# Stylized 2D-to-3D FBX Pipeline (Agent Skill)

**100% local, zero cloud GPU cost AI Agent Skill & Blender/Python toolkit for turning 2D game concept art into production-ready stylized 3D FBX game assets.**

[![License: MIT](https://img.shields.io/badge/License-MIT-2563EB?style=flat-square)](./LICENSE)
[![Blender](https://img.shields.io/badge/Blender-4.2%20LTS-E87D0D?style=flat-square&logo=blender&logoColor=white)](https://www.blender.org/)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Engine](https://img.shields.io/badge/Engines-RPG%20Developer%20Bakin%20%7C%20UE5%20%7C%20Unity%20%7C%20Godot-7C3AED?style=flat-square)](#supported-engines)
[![Author](https://img.shields.io/badge/X-@AwenAINotes-111111?style=flat-square&logo=x&logoColor=white)](https://x.com/AwenAINotes)

</div>

---

## Showcase (2D Concept Art vs. 3D Re-Imported FBX)

All 3D results below were generated **100% locally** via procedural hard-surface modeling in Blender + shared 2K [FreeStylized](https://freestylized.com/) external PBR textures, then verified by **blank-scene FBX re-import and Cycles studio rendering** (`missing_textures == 0`).

### Architecture & Fences
![Buildings and Fences 2D vs 3D](./assets/showcase_buildings.jpg)

### Outdoor Props
![Outdoor Props 2D vs 3D](./assets/showcase_props.jpg)

<details>
<summary><strong>Interior Furniture & Props (14 Assets — Click to Expand)</strong></summary>

![Interior Furniture and Props 2D vs 3D](./assets/showcase_interior_furniture.jpg)

</details>

---

## Coverage

- **[Gogashare](https://gogashare.com/en/news/stylized-2d-to-3d-fbx-local-skill-20261226/)** tested texture generation, FBX export, and re-import: a wooden crate exported at `22,764 bytes` with `0` missing textures.
- **[GameSlash](https://gameslash.app/en/item/build-a-3d-house-from-2d-art-in-blender-and-check-the-fbx-for-missing-textures-5bf6cdf1)** verified the missing-texture check in Blender 4.3.2 (`0` missing with textures in place, `1` after moving one away).

---

## Why This Pipeline Exists

Common open-source image-to-3D models (e.g., Hunyuan3D / TripoSR) struggle with hard-surface game architecture and structured props: they produce melted topology, noisy baked atlases, and consume cloud GPU credits.

This Agent Skill codifies a deterministic, production-tested local workflow:

```mermaid
flowchart LR
    A["1. 2D Concept Art<br/>Visual Inspection"] --> B["2. FreeStylized 2K<br/>Shared PBR Texture Pack"]
    B --> C["3. Blender 4.2 CLI<br/>Procedural Hard-Surface +<br/>World-Metric Box UV"]
    C --> D["4. Lightweight FBX Export<br/>External Relative Textures<br/>(+ Bakin .def & Shader)"]
    D --> E["5. Blank-Scene Re-Import<br/>Cycles Render & 2D-vs-3D QC"]
    E -- "Defect Found" --> C
    E -- "QC Passed (missing=0)" --> F["Engine-Ready Game Asset"]
```

### Core Engineering Principles
- **Zero Melted Meshes**: Procedural hard-surface primitives (`add_box` with bevels, `add_pole`, `add_tube_along_curve`, `add_lathe_pot`, `add_stepped_tile_row`) produce crisp silhouettes and clean topology.
- **Sharp Texel Density at Minimal Size**: Uses **world-metric tri-planar box UV (`tile_m ≈ 0.8–1.5m`)** paired with shared 2K seamless stylized textures instead of blurry single-atlas bakes.
- **Engine-Portable External FBX**: Pure standard `Principled BSDF`, `embed_textures=False`, `path_mode="RELATIVE"`, shared `textures/` directory across an entire scene.
- **First-Class RPG Developer Bakin Support**:
  - Automatically generates lossless PNG sets (`_albedo.png`, `_normal.png`, 4-channel RGBA `_mask.png`: `R=Emissive, G=Roughness, B=Metallic, A=Specular`) with real-time sRGB albedo lift calibration so dark stylized wood never turns pitch black in daylight.
  - Exports triangulated FBX with tangent space (`use_tspace=True`) and Unix-LF `.def` companion files.
  - Includes a custom stylized PBR surface shader ([`Awen_stylized_pbr.cg`](./resources/bakin_shader/Awen_stylized_pbr.cg)) featuring wrapped soft diffuse, cool/warm shadow tint, hemisphere sky/ground fill, and subtle Fresnel rim light.
- **Closed-Loop Automated QC**: Every exported `.fbx` is re-imported into a completely blank Blender scene to verify `missing_textures == 0`, rendered in a calibrated studio setup, and stitched into 2D-vs-3D side-by-side sheets.

---

## v0.2 Architecture Evolution: 4-Agent Workflow & Grok Integration

`v0.1.0` shipped the local single-agent Skill and Blender/Python execution kit above. In `v0.2` (active development), the pipeline is evolving into a **4-agent workflow** anchored on a single immutable [`asset_spec.json`](./examples/asset_spec.example.json) ([JSON Schema](./schemas/asset_spec.schema.json)) as the source of truth:

```mermaid
flowchart LR
    C["2D Concept Art"] --> A1["1. Breakdown Agent"]
    A1 -- "Writes once" --> S[("Immutable asset_spec.json")]
    S -- "Read-only" --> A2["2. Texture Agent<br/>prepare_freestylized_textures.py"]
    S -- "Read-only" --> A3["3. Script Agent<br/>blender_pbr_fbx_kit.py"]
    A2 --> A3
    A3 --> A4["4. Executor / QC Agent<br/>verify_fbx_qc.py"]
    S -- "Read-only" --> A4
    A4 -- "QC Fail (retry ≤ max_retries)" --> A3
    A4 -- "QC Pass (missing_textures=0)" --> OUT["Game-Ready FBX Asset"]
```

| Agent | Responsibility | `asset_spec.json` Access | Repo Modules & Artifacts |
| :--- | :--- | :--- | :--- |
| **1. Breakdown Agent** | Inspects 2D concept art, establishes metric proportions, modular parts, material keys, and QC targets. | **Write (once)** | [`examples/asset_spec.example.json`](./examples/asset_spec.example.json), [`schemas/asset_spec.schema.json`](./schemas/asset_spec.schema.json) |
| **2. Texture Agent** | Builds shared external 2K PBR or Bakin 4-channel RGBA mask texture sets from the palette. | **Read-only** | [`scripts/prepare_freestylized_textures.py`](./scripts/prepare_freestylized_textures.py), [`examples/sample_palette.json`](./examples/sample_palette.json) |
| **3. Script Agent** | Generates procedural hard-surface `bpy` build scripts, world-metric box UVs, FBX exports, and Bakin `.def` files. | **Read-only** | [`scripts/blender_pbr_fbx_kit.py`](./scripts/blender_pbr_fbx_kit.py), [`resources/bakin_shader/`](./resources/bakin_shader/) |
| **4. Executor / QC Agent** | Runs Blender headless export, verifies `missing_textures == 0` in a blank scene, renders studio QC shots, and routes defects back to the Script Agent. | **Read-only** | [`scripts/verify_fbx_qc.py`](./scripts/verify_fbx_qc.py) |

### How Grok Powers v0.2

- **Grok Bot**: Orchestrates the 4-agent workflow, managing stage handoffs and retry loops around the immutable `asset_spec.json` contract.
- **Grok Build**: Accelerates rapid iteration on `bpy` procedural modeling primitives, engine export helpers, and automated QC verification rules.
- **Grok API**: Drives vision-assisted 2D concept breakdown into schema-validated `asset_spec.json` files, automated 2D-vs-3D QC critiques, and reproducible batch asset generation.

All architecture notes, iteration logs, and reproducible workflows are documented publicly at [@AwenAINotes](https://x.com/AwenAINotes) for fellow indie game developers.

### Roadmap

- [x] **v0.1.0** — Local 100% offline hard-surface pipeline (`prepare_freestylized_textures.py`, `blender_pbr_fbx_kit.py`, `verify_fbx_qc.py`, Bakin `.def` & custom `.cg` shader, 2D-vs-3D showcase verification)
- [x] **v0.2-alpha** — 4-agent workflow architecture, immutable [`asset_spec.example.json`](./examples/asset_spec.example.json), and [`asset_spec.schema.json`](./schemas/asset_spec.schema.json) contract
- [ ] **v0.2** — Schema-validated runners for Breakdown, Texture, Script, and Executor/QC agents
- [ ] **v0.2** — Grok Bot orchestration & Grok API integration for automated breakdown and closed-loop QC feedback
- [ ] **v0.2** — End-to-end reproducible sample asset walkthrough & open workflow notes for indie game devs

---

## Supported Engines

| Target Mode | Engines | Texture Format | Extras |
| :--- | :--- | :--- | :--- |
| `--target standard` | Blender, Unreal Engine 5, Unity, Godot | `T_<Key>_BaseColor.jpg`, `_Normal.jpg`, `_Roughness.jpg` | Clean `Principled BSDF`, relative paths |
| `--target bakin` | **RPG Developer Bakin** | `T_<Key>_albedo.png`, `_normal.png`, RGBA `_mask.png` | Auto-triangulation, `use_tspace=True`, `.def` generator, custom `.cg` shader |

---

## Repository Structure

```text
stylized-2d-to-3d-fbx/
├── SKILL.md                                  # Agent Skill specification & workflow instructions
├── README.md                                 # English documentation
├── README_CN.md                              # Simplified Chinese documentation
├── requirements.txt                          # System Python dependencies (Pillow, NumPy)
├── examples/
│   ├── sample_palette.json                   # Production-tested stylized village color palette
│   └── asset_spec.example.json               # Immutable 4-agent asset_spec.json example
├── schemas/
│   └── asset_spec.schema.json                # JSON Schema contract for asset_spec.json
├── scripts/
│   ├── prepare_freestylized_textures.py      # Shared PBR / Bakin 4-ch Mask texture generator
│   ├── blender_pbr_fbx_kit.py                # Blender 4.2 modeling, UV, FBX & Bakin .def kit
│   └── verify_fbx_qc.py                      # Blank-scene FBX re-import render & 2D/3D stitcher
├── references/
│   ├── freestylized_catalog.md               # FreeStylized 2K material slots & palette guide
│   └── modeling_and_qc_pitfalls.md           # Hard-won modeling, UV, Bakin .def & QC pitfalls
├── resources/
│   └── bakin_shader/
│       ├── Awen_stylized_pbr.cg              # Custom RPG Developer Bakin stylized PBR shader
│       └── Awen_stylized_pbr.txt             # Multilingual shader parameter labels (EN/JA/ZH)
└── assets/                                   # Showcase comparison renders
```

---

## Quick Start

### 1. Install as an AI Agent Skill (Antigravity / Claude Code / Cursor / Codex)

Clone or copy this repository directly into your Agent's skills directory:

```bash
# Example for Antigravity
git clone https://github.com/AwenAINotes/stylized-2d-to-3d-fbx.git ~/.gemini/config/skills/stylized-2d-to-3d-fbx
```

Once installed, simply provide a 2D game concept image and ask your AI coding agent to build a stylized 3D FBX asset using `stylized-2d-to-3d-fbx`.

### 2. Prerequisites

- **Blender 4.2 LTS** (or newer 4.x CLI)
- **System Python 3.10+** with Pillow & NumPy (kept separate from Blender's bundled Python):
  ```bash
  pip install -r requirements.txt
  ```
- **FreeStylized 2K PBR Packs**: Download the free commercial-use stylized packs you need from [freestylized.com](https://freestylized.com/) and extract them into `./freestylized_packs/<slot>/` (see [`references/freestylized_catalog.md`](./references/freestylized_catalog.md) for the 9 recommended starter slots).

### 3. Standalone CLI Usage

**Step A — Generate shared external PBR textures (System Python):**

```bash
# Generic engines (Blender / UE5 / Unity / Godot)
python scripts/prepare_freestylized_textures.py \
  --packs-dir ./freestylized_packs \
  --palette-json examples/sample_palette.json \
  --out-dir ./output/textures \
  --target standard

# RPG Developer Bakin (lossless PNG + 4-channel RGBA Mask + daylight sRGB lift)
python scripts/prepare_freestylized_textures.py \
  --packs-dir ./freestylized_packs \
  --palette-json examples/sample_palette.json \
  --out-dir ./output/textures \
  --target bakin --bakin-res 1024
```

**Step B — Build & export FBX in Blender CLI:**

Import `scripts/blender_pbr_fbx_kit.py` inside your procedural asset script and run:

```bash
blender --background --python your_asset_build_script.py --python-exit-code 1
```

**Step C — Automated blank-scene re-import & 2D-vs-3D QC:**

```bash
# 1. Re-import every FBX into a blank Blender scene and render studio QC shots
blender --background --python scripts/verify_fbx_qc.py --python-exit-code 1 -- \
  --fbx-dir ./output --out-dir ./qc_renders

# 2. Stitch overview grid & side-by-side 2D-vs-3D comparison sheet (System Python)
python scripts/verify_fbx_qc.py --stitch-only \
  --out-dir ./qc_renders --ref-map ./ref_map.json --title "Scene Asset QC"
```

---

## RPG Developer Bakin Custom Shader

Copy both files in [`resources/bakin_shader/`](./resources/bakin_shader/) (`Awen_stylized_pbr.cg` and `Awen_stylized_pbr.txt`) into your RPG Developer Bakin shader directory. Assets exported with `target="bakin"` and `write_bakin_def()` automatically bind the shader GUID (`a8f4e29c71b34d659e20c4f81b73d5a1`) along with `AMap`, `NMap`, and `RMMap` upon FBX import.

---

## Credits & License

- Stylized PBR base textures sourced from [freestylized.com](https://freestylized.com/) (not bundled in this repo — please download directly from their site).
- Released under the [MIT License](./LICENSE). Created by **Awen** ([@AwenAINotes](https://x.com/AwenAINotes)).
