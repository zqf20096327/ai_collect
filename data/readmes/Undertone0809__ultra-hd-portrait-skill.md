<div align="center">

# Ultra-HD Portrait Skill

**Scale any portrait as sharp as you want: 720p to 4K, 8K, or 16K (`10 MB` → `30 MB` → `100 MB+`) with real skin, lash, and fabric detail.**

An agent skill for Claude Code, OpenAI Codex, Cursor, Gemini CLI, and web image models that breaks past single-pass 4K limits via semantic regional oversampling (`q >= 1.0`) and automated 1:1 native-pixel QA.

[![License: MIT](https://img.shields.io/badge/License-MIT-111827?style=flat-square)](LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent_Skill-npx_skills_add-0f766e?style=flat-square)](#quick-start)
[![Technical Report](https://img.shields.io/badge/Technical_Report-EN_%7C_%E4%B8%AD%E6%96%87-1d4ed8?style=flat-square)](#technical-report)
[![Zero Python Deps](https://img.shields.io/badge/QA_Script-Python_Stdlib_%2B_FFmpeg-334155?style=flat-square)](#local-100-pixel-qa-helper)

**English** | [简体中文](README.zh-CN.md)

[Quick Start](#quick-start) · [How It Scales Past 4K](#how-it-breaks-the-4k-ceiling) · [Prompts](#copy-paste-prompts) · [Visual Proof](#visual-proof) · [Technical Report](#technical-report) · [QA Script](#local-100-pixel-qa-helper)

</div>

<br>

![Full portrait on the left with 3-tier facial skin and eyelash progression on the right: 1.84 MB original, 10.85 MB single-pass native 4K, and 28.11 MB semantic regional oversampling master](docs/assets/en/fig0_tier_progression.png)

<p align="center"><em>Same source photo (<code>1189 × 2077</code>, <code>1.84 MB</code> JPEG) scaled across three real detail tiers: <strong>1.84 MB Original</strong> → <strong>10.85 MB Single-Pass Native 4K</strong> (<code>2176 × 3808</code>) → <strong>28.11 MB Multi-Tile Regional Oversampling</strong> (<code>3680 × 6432</code>, face <code>q = 1.16</code>, shown at 1:1 native pixels). Every tier adds genuine optical structure (individual lashes, radial iris fibers, fine matte-makeup microtexture, and sunlit hair strands) with zero bicubic stretching or synthetic noise.</em></p>

---

## Quick Start

Install once, then tell your agent **how sharp you want the photo** by target resolution (`4K` / `8K` / `16K`) or target lossless PNG size (`10 MB` / `30 MB` / `100 MB+`).

```bash
npx skills add Undertone0809/ultra-hd-portrait-skill
```

Try right away in **Claude Code**, **OpenAI Codex**, **Cursor**, or **Gemini CLI**:

```text
# Fast daily master (~10 MB native 4K)
Use ultra-hd-portrait to restore photo.jpg to a ~10 MB native 4K lossless PNG.

# High-density micro-detail (~30 MB 8K class via semantic regional oversampling)
Use ultra-hd-portrait to scale photo.jpg to a ~30 MB lossless PNG with real skin, lash, and hair detail.

# Archival / heavy-crop master (~100 MB+ 16K class)
Use ultra-hd-portrait to push photo.jpg to 16K (~100 MB lossless PNG): partition semantically, keep q >= 1.0 on every tile, blend seamlessly, and verify 100% native-pixel crops before returning.
```

<details>
<summary><strong>Manual clone (Claude Code / Codex / .agents) & Web Chat setup</strong></summary>

### Manual Install

```bash
# Claude Code
git clone https://github.com/Undertone0809/ultra-hd-portrait-skill.git ~/.claude/skills/ultra-hd-portrait

# OpenAI Codex
git clone https://github.com/Undertone0809/ultra-hd-portrait-skill.git ~/.codex/skills/ultra-hd-portrait

# Shared .agents directory
git clone https://github.com/Undertone0809/ultra-hd-portrait-skill.git ~/.agents/skills/ultra-hd-portrait
```

### Web Chat (ChatGPT / Gemini / Claude Web)

Download [`SKILL.md`](SKILL.md), [`references/prompt-modules.md`](references/prompt-modules.md), and [`references/regional-hd-and-qa.md`](references/regional-hd-and-qa.md), then attach them to your conversation or Project knowledge base.

</details>

---

## How It Breaks the 4K Ceiling

Every image model hits a hard single-pass ceiling around 2K to 4K. On a full-body or half-body portrait, that leaves only a few hundred pixels across the face, so lashes clump, skin turns waxy, and knit or lace weave melts into blur. Traditional upscalers (Bicubic / ESRGAN) multiply pixel count without knowing real anatomy or fabric structure, producing either enlarged softness or gritty artificial pores.

**`ultra-hd-portrait-skill` turns resolution into an on-demand dial instead of a model cap:**

```text
720p / 2 MB Source
   │
   ├─► 1. Semantic Partitioning    Split by Head / Eyes / Jewelry / Hands / Garments (15%–25% overlap, never cutting across faces, chains, or fingers)
   ├─► 2. Oversampled Rebuild      Give EACH tile a full native 4K budget while enforcing coverage q = min(W_gen/W_crop, H_gen/H_crop) / S >= 1.0
   ├─► 3. Seamless Registration    Align geometry, match local exposure/color, and Smoothstep-blend onto a 4K / 8K / 16K lossless PNG canvas
   └─► 4. 100% Pixel Self-Review   Slice 1:1 native-pixel PNG crops locally via scripts/inspect_hd.py and auto-rework any soft or drifted zone
```

### Resolution-on-Demand Scaling Ladder

Specify either a resolution tier or a target lossless PNG size in plain language. The skill maps your target to the exact execution path needed to keep `q >= 1.0` real detail density:

| Your Target | Typical Canvas | Execution Path | Best For |
| --- | --- | --- | --- |
| **`~10 MB` · Native 4K** | `2160×3840` / `2480×3312` | Single-pass native 4K (when face width `>= 350 px`) | Fast daily portrait restoration, lookbooks, 9:16 video keyframes, zero compositing seams |
| **`~30 MB` · 8K Class** | `~3680×6432` | Multi-tile semantic regional oversampling (`q >= 1.0`) + local alignment & Smoothstep blend | Low-res/720p rescues, crisp microscopic skin & eyelash inspection, high-impact hero visuals |
| **`~100 MB+` · 16K Class** | `~7200×12800+` | Finer recursive semantic tiling (`q >= 1.0` per tile) on a higher target canvas | Large-format print masters, extreme close-up crops, archival commercial retouching |

> **Strict Anti-Fake-HD Rule:** File size is a shorthand for **real structural detail density**, never a byte-padding quota. This skill forbids bicubic inflation, synthetic grain injection, and 16-bit padding. Every tile must pass `q >= 1.0` and a blind 1:1 pixel check against plain bicubic zoom.

---

## Copy-Paste Prompts

Works with **Claude Code**, **OpenAI Codex**, **Cursor**, **Gemini CLI**, **ChatGPT / GPT Image**, **Gemini Image**, and local high-res pipelines.

**1. Scale Any Photo to Your Target Sharpness (`10 MB` 4K / `30 MB` 8K / `16K`)**

```text
Use ultra-hd-portrait to restore photo.png into a true ~30 MB 8K-class lossless PNG
(or ~10 MB single-pass native 4K if fast turnaround is preferred). Split semantically
with q >= 1.0 so the face, lashes, matte-makeup skin texture, hair strands, and fabric
weave all have real 1:1 micro-detail. Lock the exact identity and expression, never pad
bytes with interpolation or noise, and verify 100% native-pixel crops before delivery.
```

**2. Identity-Locked Wardrobe Transfer (Two-Stage Safe)**

```text
Use ultra-hd-portrait to put the silk blouse from outfit.png onto the subject in
subject.png (9:16, ~10 MB native 4K PNG). Keep subject.png's exact face, hands,
body proportions, and lighting, and verify 100% native-pixel crops of the face,
collar, hands, and cuffs.
```

**3. Editorial Portrait or Headless 3-View Character Sheet**

```text
Use ultra-hd-portrait to generate a 2:3 window-light editorial portrait (~10 MB native
4K PNG) with natural bare skin texture and visible woven linen fibers, or build a single
HD headshot plus headless 3-view turnaround sheet for multi-shot consistency, then run
the 8-zone 100% QA check.
```

**4. Identity-Locked Pose / Scene Redraw**

```text
Use ultra-hd-portrait to redraw subject.png in a sunlit cafe at native 4K while strictly
preserving her facial landmarks, beauty mark, hair part side, and pearl accessories.
```

**5. Audit Any Existing AI Portrait at 100% Native Pixels**

```text
Use ultra-hd-portrait to inspect output.png locally with scripts/inspect_hd.py (build a
2x2 1:1 contact sheet) and report whether it passes the 8-zone QA red lines or needs
targeted regional rework.
```

---

## Architecture (4 Model-Agnostic Modules)

| Module | File | What It Enforces |
| --- | --- | --- |
| **Core Workflow & Scaling Rules** | [`SKILL.md`](SKILL.md) | 2K draft vs. 4K/8K/16K target matrix, single-pass (`>= 350 px` face width) vs. regional (`< 220 px`) decision tree, lossless PNG delivery, and headless turnaround sheet hygiene |
| **8-Module Prompt System** | [`references/prompt-modules.md`](references/prompt-modules.md) | Composable task spines (`Restore`, `Wardrobe`, `Portrait`, `Redraw`, `Region`), facial landmark locks, separate face/body skin layers, and 11 garment/material texture anchors |
| **Regional Rebuild & QA Gate** | [`references/regional-hd-and-qa.md`](references/regional-hd-and-qa.md) | Semantic tiling with `15%–25%` overlap, coverage check `q = min(W_gen/W_crop, H_gen/H_crop) / S >= 1.0`, local alignment rules, and 8-zone 100% pixel red lines |
| **Local 1:1 Pixel Inspector** | [`scripts/inspect_hd.py`](scripts/inspect_hd.py) | Zero-dependency `ffprobe` / `ffmpeg` CLI for real decoded metadata, lossless `512–1024 px` native-pixel crops, one-command `2×2` QA contact sheets, and `q` calculation |

---

## Visual Proof

### 1. Why Native Structural Rebuild Beats 4× Upscaling

Same `640 × 640` eye and beauty-mark crop: standard 4× Bicubic multiplies pixel count by 16 with zero new detail, whereas native high-resolution / regional reconstruction resolves individual lashes, iris fibers, and fine makeup microtexture:

![100% native-pixel three-way comparison on the same 640x640 eye region: downsampled source, 4x Bicubic interpolation, and native high-resolution detail](docs/assets/en/fig1_strategy_compare.png)

### 2. Layered Skin Control vs. Common Prompt Failures

Facial foundation finish and natural body skin require separate prompt layers. Below is a 100% native-pixel test on the same `2176 × 3808` portrait comparing layered control (top) against over-sharpening and over-smoothing prompts (bottom):

![Four-quadrant 100% native-pixel skin texture comparison: set facial makeup and natural neck skin vs. coarse granular noise and plastic glare](docs/assets/en/fig6_skin_quadrant.png)

### 3. Full-Body Pixel Budget & Headless 3-View Reference Sheets

In 9:16 full-body framing, faces span only ~12% of image height, so dropping from 4K to 2K cuts facial pixel area by 4×. For multi-shot consistency, removing tiny heads from the 3-view turnaround keeps the model focused on the single high-res headshot:

![Side-by-side production rules: 720P vs 2K vs 4K full-body facial pixel density and single HD headshot plus headless 3-view turnaround sheet](docs/assets/en/fig_2k_vs_4k_and_sheet.png)

### 4. Local 100% Native-Pixel QA Slices (`scripts/inspect_hd.py`)

Chat UIs downscale previews to `<= 1024 px`, hiding facial drift and fabric softness. Extract lossless 1:1 native-pixel slices locally and inspect every critical zone before delivery:

![Local scripts/inspect_hd.py 100% native-pixel QA slices on a 2160x3840 lossless PNG](docs/assets/en/fig_qa_slices.png)

---

## Technical Report

Read the full engineering report behind this repository, including empirical restoration coordinates, the sampling coverage ratio `q`, multi-scale optical-flow and Smoothstep blending parameters, complete prompt blocks, 12-item QA checklist, 7 auto-reject red lines, and effective delivery cost analysis:

| Language | Document | Included Figures |
| --- | --- | --- |
| **English** | **[`docs/technical-report.md`](docs/technical-report.md)** | 10 English figures (`docs/assets/en/`) |
| **简体中文** | **[`docs/technical-report.zh-CN.md`](docs/technical-report.zh-CN.md)** | 10 Chinese figures (`docs/assets/zh/`) |

---

## Local 100% Pixel QA Helper

[`scripts/inspect_hd.py`](scripts/inspect_hd.py) requires **Python 3.9+** and **`ffmpeg` / `ffprobe`** in `PATH`, with zero third-party Python packages.

```bash
# 1. Inspect real decoded resolution, pixel format, and file size
python3 scripts/inspect_hd.py --file ./output.png

# 2. Extract lossless 1:1 PNG crops (768x768 default) and stitch a 2x2 QA contact sheet
python3 scripts/inspect_hd.py --file ./output.png --out-dir ./qa_crops \
  --presets face,upper,lower,center --contact-sheet ./qa_crops/contact_sheet.png

# 3. Extract custom coordinates (WxH+X+Y) or output a standalone contact sheet
python3 scripts/inspect_hd.py --file ./output.png --window 1024 \
  --presets face,upper --rois 560x420+840+330 --contact-sheet ./qa_contact_sheet.png

# 4. Verify regional oversampling coverage q = min(W_gen/W_crop, H_gen/H_crop) / S
python3 scripts/inspect_hd.py --coverage 900 1200 1536 2048 1.5
```

<details>
<summary><strong>Example JSON output</strong></summary>

```json
{
  "coverage": {
    "w_crop": 900.0,
    "h_crop": 1200.0,
    "w_gen": 1536.0,
    "h_gen": 2048.0,
    "scale": 1.5,
    "q": 1.138,
    "meets_target_q_ge_1": true
  }
}
```

</details>

---

## Repository Structure

```text
ultra-hd-portrait-skill/
├── SKILL.md                         # Core workflow, Quick Intake & scaling rules
├── references/
│   ├── prompt-modules.md            # 8-module prompt library & 11 material texture anchors
│   └── regional-hd-and-qa.md        # Oversampling budget (q >= 1.0), blending & 8-zone QA rubric
├── scripts/
│   └── inspect_hd.py                # Zero-dependency ffprobe/ffmpeg 1:1 pixel QA helper
├── docs/
│   ├── technical-report.md          # Full English technical report
│   ├── technical-report.zh-CN.md    # Full Simplified Chinese technical report
│   └── assets/
│       ├── en/                      # English high-res figures
│       └── zh/                      # Chinese high-res figures
├── README.md                        # English repository homepage
├── README.zh-CN.md                  # Simplified Chinese repository homepage
└── LICENSE                          # MIT
```

---

## Contributing

Focused pull requests and issue reports are welcome, especially:

- Tested positive and negative prompt anchors for additional fabrics, jewelry, lighting setups, or skin finishes
- Reproducible failure counterexamples with 100% native-pixel crops
- Provider-specific parameter notes for new native high-resolution image models
- Improvements to `scripts/inspect_hd.py` while keeping zero third-party Python dependencies

## License, Attribution & Community

The code, prompts, and documentation in this repository are released under the **MIT License**. See [LICENSE](LICENSE).

### Demo Image Attribution & Copyright Notice

The portrait character shown in the three-tier demonstration figures belongs to Douyin creator **@曼赤肯** (Douyin ID: `85342900717`, original work *《我的发小不好惹》*, [Creator Profile](https://www.douyin.com/user/MS4wLjABAAAAzEwmAzHt7uZ8p9WyMlID6RhQSiWfm5BxhR-mfn8RxTY)). All character and image rights remain solely with the original creator. The sample is used strictly for non-commercial technical demonstration and open-source documentation, and is **not** covered by this repository's MIT License. If the rights holder requests removal or replacement, please open an issue and we will remove it immediately.

[![LINUX DO](https://img.shields.io/badge/LINUX_DO-Community-111827?style=flat-square)](https://linux.do) · [LINUX DO](https://linux.do)
