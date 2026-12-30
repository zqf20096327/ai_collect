<div align="center">

<img src="./docs/assets/cover.jpg" alt="Antigravity Music Mashup Studio Cover" width="340" />

# Music Mashup Studio — AI Agent Skill

**Deterministic, studio-grade music mashup & DJ Extended Mix production workflow for AI coding agents.**

[![License: MIT](https://img.shields.io/badge/License-MIT-22d3ee.svg)](./LICENSE)
[![Release](https://img.shields.io/badge/Release-v1.4.0-38bdf8.svg)](./CHANGELOG.md)
[![Skill Version](https://img.shields.io/badge/Skill-v1.5%20Portable-818cf8.svg)](./skills/music-mashup-studio/SKILL.md)
[![NetEase Cloud Music Podcast](https://img.shields.io/badge/NetEase%20Podcast-Full%207%2F7%20Live-e60026.svg)](https://music.163.com/djradio?id=1606729994)
[![SoundCloud Showcase](https://img.shields.io/badge/SoundCloud-Evolution%20EP%20(4%2F7%20Live)-ff5500.svg)](https://soundcloud.com/uceyl1n/sets/antigravity-mashup-evolution)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%20--%203.12-34d399.svg)](#2-local-audio-toolchain-setup)

**English** | [简体中文](./README.zh-CN.md)

</div>

---

## Why This Skill Exists

Most AI music tools either generate opaque black-box audio (where you cannot fix a single off-beat vocal syllable) or leave general-purpose coding agents guessing blindly with raw `ffmpeg` scripts—producing vocal bleed, chipmunk formants, abrupt DJ-medley cuts, clipped True Peaks, and jarring Intro/Outro seams.

**`music-mashup-studio`** turns an AI agent (Antigravity, Claude Code, Cursor, Codex, etc.) into a disciplined, ear-audited **EDM / Pop Mashup & DJ Extended Mix Producer** running **100% locally** on your own GPU or CPU:

- **Zero black-box generative audio** — Every stem, bar anchor, formant-preserved pitch shift, Mid/Side vocal pocket, and True Peak ceiling is written as deterministic, inspectable Python + DSP code.
- **Forged through 6 progressive levels + 19-track Extended Mix dissection + 7-track Positive-vs-Negative Aesthetic Study** — Every rule in [`SKILL.md`](./skills/music-mashup-studio/SKILL.md), [`extended-mix-architecture.md`](./skills/music-mashup-studio/references/extended-mix-architecture.md), and [`aesthetic-chemistry-and-donts.md`](./skills/music-mashup-studio/references/aesthetic-chemistry-and-donts.md) was earned from real human-ear critiques—covering not only *how to avoid engineering mistakes*, but also *why technically flawless tracks can still fall flat aesthetically*.
- **Ready-to-run cross-platform toolkit** — Ships with 5 standalone Python scripts (`scripts/`) for environment checks, FP32 stem separation with least-squares gain calibration, wide-range BPM/key/chord & 12-semitone harmonic shift scanning, phase-pure studio DSP & real-motif Extended Mix utilities, and 3-layer EBU R128 + quarter-bar seam QA gates.

---

## Best Use Cases

`music-mashup-studio` shines whenever you want **surgical, repeatable, DJ-grade control** over real recorded tracks rather than unpredictable generative audio:

- **Club-Ready Original Mashups & Cross-Genre Blends** — Fuse vocals and instrumentals across EDM, Pop, Rock, or cross-language anthems (e.g., festival Progressive House × Mandopop Rock) into one cohesive song complete with progressive 16-bar DJ Extended Intros & Outros.
- **High-Fidelity Remakes of Live-Set & Year-End Mix Mashups** — Reconstruct iconic unreleased mashups heard in festival sets or noisy club recordings using clean `20 kHz` studio masters while preserving authentic vocal pickups and transitions.
- **Extracting Unreleased DJ-Set IDs Into Mixable Extended Mixes** — Pull unreleased IDs out of continuous DJ mixes, un-ramp live tempo slopes (`--timemap`), discard next-track Outro bleed using same-source Drop 2 real drums, and render seamless mix-ready Extended versions.
- **Dual-Vocal Duets & Orchestral-Bridge Arrangements** — Pair two vocal tracks via 12-semitone symmetric pitch-shift scanning (`-2 / +2 st`), formant-preserved warping (`-3 -F --pitch-hq`), Breakdown midrange headroom carving, and natural 1–2 word lyrical completions.
- **Forensic Mix Diagnosis & Surgical Audio Polishing** — Audit an existing mashup or DJ edit to pinpoint subtle vocal bleed, half-bar phrasing drift, looped Drop-end crash booms, formant harshness, or LAME MP3 True-Peak overshoots—and fix each defect deterministically in code.
- **Harmonic Discovery & Automated Creative Pipelines** — Batch-analyze tracks across formats (`.wav/.mp3/.m4a/.aac/.webm`, `65–180 BPM`, bass-weighted relative major/minor keys, per-section chords, tempo-drift detection) to discover high-chemistry pairings or power scheduled daily mashup workflows.

---

## Listen: 6-Stage Evolution Showcase

Hear how the agent evolved from basic local splicing (Level 1) to extracting two unreleased DJ-set IDs and orchestrating a full harmonic male/female duet mashup (Level 6):

> - **NetEase Cloud Music Podcast (Complete 7/7 Tracks Live)**: [**Antigravity Music Mashup Studio — Levels 1–6 Full Podcast**](https://music.163.com/djradio?id=1606729994) — *All 7 tracks (`Level 1` through `Level 6`) are uploaded and playable in full.*
> - **SoundCloud EP (4/7 Tracks Live)**: [**Antigravity Music Mashup Studio — Evolution (Levels 1–6)**](https://soundcloud.com/uceyl1n/sets/antigravity-mashup-evolution) — *`Level 2B`, `Level 4`, `Level 5`, and `Level 6` are publicly streamable. Three early exact remakes (`Level 1`, `Level 2A`, `Level 3`) were restricted by major-label Content ID on SoundCloud (Atlantic, Spinnin' Records, RBMG/Def Jam) and can be heard in full on the NetEase Cloud Music podcast above.*

<div align="center">
  <img src="./docs/assets/evolution_metrics.png" alt="Verified Acoustic Engineering Metrics" width="100%" />
</div>

### Evolution at a Glance

| Stage | Challenge Type | Key Engineering & Aesthetic Breakthrough | Listen |
|---|---|---|---|
| **Level 1** | Local Stem Remake | Built local FP32 `BS-Roformer-1297` GPU pipeline & exact inverse-gain calibration | [NetEase](https://music.163.com/djradio?id=1606729994) |
| **Level 2A** | Self-Sourced Remake (Low Shift) | Established **Zero Unintentional Vocal Overlap** & **DJ Extended Intro/Outro** rules | [NetEase](https://music.163.com/djradio?id=1606729994) |
| **Level 2B** | Large Tempo & Pitch Shift Remake | Eliminated Rubber Band `-q` hollow blur via **`-3 -F --pitch-hq --centre-focus`** | [NetEase](https://music.163.com/djradio?id=1606729994) · [SoundCloud](https://soundcloud.com/uceyl1n/sets/antigravity-mashup-evolution) |
| **Level 3** | Noisy Live-Set Bootleg Remake | Rescued live club recording, preserved expressive vocal pickups, banned late-Outro jump-scares | [NetEase](https://music.163.com/djradio?id=1606729994) |
| **Level 4** | Zero-Reference Cross-Genre Mashup | Solved **One-Song Cohesion**, **Pure Single-Foundation Drops**, and per-section **FFmpeg WSOLA `atempo`** for drifting live-band vocals (no over-`deverb` collapse!) | [NetEase](https://music.163.com/djradio?id=1606729994) · [SoundCloud](https://soundcloud.com/uceyl1n/sets/antigravity-mashup-evolution) |
| **Level 5** | Open-Ended Unreleased DJ-Set ID Mashup | Uncovered **Drop-end crash-boom looping bug**, enforced `< 5 ms` True Beat 1 lock & progressive DJ Extended Intros | [NetEase](https://music.163.com/djradio?id=1606729994) · [SoundCloud](https://soundcloud.com/uceyl1n/sets/antigravity-mashup-evolution) |
| **Level 6** | Dual-ID Male/Female Duet Mashup | Extracted two unreleased DJ-set IDs with **12-semitone chroma scan (`d=+4 → -2/+2 st`)**, Breakdown Midrange headroom carving, bit-exact 4-band stitching, same-source Drop 2 real-drum Outro & beat-locked atmospheric echo fade-out | [NetEase](https://music.163.com/djradio?id=1606729994) · [SoundCloud](https://soundcloud.com/uceyl1n/sets/antigravity-mashup-evolution) |

Read the complete story, human-ear critique logs, and before/after forensic metrics in **[docs/evolution-showcase.md](./docs/evolution-showcase.md)**.

---

## How This Skill Evolved

`music-mashup-studio` was not drafted on a whiteboard from theory—it grew one stubborn ear-critique at a time, version by version, every time a real pair of headphones caught something our code had overlooked:

- **`v1.0.0` — From Fragile Cuts to One Cohesive Track**: Born out of six escalating live challenges—from basic local stem splicing all the way to extracting two unreleased DJ-set IDs and arranging a harmonic male/female duet. Along the way, we got burned by watery Rubber Band `-q` pitch shifts, over-`deverb` vocal collapse in bare piano breakdowns, looped Drop-end crash booms, and accidental vocal overlap. By locking down full-FP32 `BS-Roformer-1297` separation, formant-preserved warping, Mid/Side vocal pocket carving, and strict `-0.50 dBTP` mastering ceilings, `v1.0.0` turned AI-assisted mashups from hit-or-miss slicing into a repeatable, studio-grade workflow.
- **`v1.1.0` — Teaching the Analyzer to Hear Beyond 4/4 Club Tracks**: Our earliest beat/key analyzer worked cleanly on straightforward EDM, but stumbled the moment we threw kickless acoustic pianos, drifting live rock bands, half-time Trap/DnB, or `.m4a` / `.webm` rips at it. `v1.1.0` gave `analyze_mashup_pair.py` universal FFmpeg decoding, a `65–180 BPM` dual-mode kick/spectral-flux tempo engine, a 16-bar sliding-window tempo-drift alarm, and bass-root-weighted relative major/minor key + per-section chord mapping—so the agent can read a song's real musical skeleton across genres before touching a single stem.
- **`v1.2.0` — Studying 19 Pro Extended Mixes to Cure Awkward Seams**: Intro and Outro handoffs used to be our clearest weak spot. Handcrafted generic saw pads sounded alien right before Verse 1; overly aggressive turnaround dropouts carved jarring `-20 dB` vacuum holes; chopping a piano phrase half a bar early felt abrupt; and even a lingering half-second DJ-set transition swoosh hiding behind a DJ's voice at `0:31` could break the illusion. So we dissected 19 professional club Extended Mixes stem by stem. From that study came the **Real-Motif Mirror Architecture** (borrowing the song's own vocal-stripped piano/guitar for Bars 8–15 and Outro Bars 1–8), sub-kick-only zero-vacuum turnarounds, full Bar-8 phrase resolution with reverb tails, 7 new `dsp_utils.py` primitives, and a **3-layer post-render QA gate** (`qa_audit.py` beat-aware vacuum/click scan + quarter-bar `--seams` checks + full-bar DJ-set boundary purge + 6-second zoomed ear-audits).
- **`v1.3.0` — Learning "Don'ts" Alongside "Do's": Why Tech-Clean Can Still Feel Wrong**: Passing every engineering meter does not automatically give anyone goosebumps. In Round 2, we placed **technically spotless yet emotionally flat/awkward mashups** under the exact same 4-stem microscope as **goosebump-inducing favorites**—and uncovered three subtle aesthetic traps that standard QA never flags: (1) hard-cutting across incompatible sonic worlds padded by `50–75%` bare loops, (2) forcing a tender slow ballad up to `130 BPM` into breathless recitation while cramming full lyrics straight into a busy Drop synth lead, and (3) parachuting a belted chorus cold into a full-blast Drop wall after 70% untouched Track A (triggering hidden bar-level harmonic rubs even when global keys match). Rather than boxing creativity in with rigid rules, `v1.3.0` distills these lessons into [`aesthetic-chemistry-and-donts.md`](./skills/music-mashup-studio/references/aesthetic-chemistry-and-donts.md)—bringing physiological phrasing, the *"Lyrics Launch, Wordless Flies"* Drop contract, and a 5-point early-audition aesthetic compass straight into the agent's musical instinct.
- **`v1.4.0` — Locking Bar-1 Polarity, Multiband Clarity & Micro-Attack Feel (`SKILL.md` v1.5)**: Real-world blind tests and DJ-peer feedback caught four subtle failure modes that even `v1.3.0` could slip past: (1) pickup/swell openings fooled 1-beat kick grids into shifting whole vocals `±1` beat early/late—now blocked by `true_bar0_sec` (`mod 4 beats`) polarity detection in `analyze_mashup_pair.py` and the hard `--ghost-inst` cross-sync gate in `qa_audit.py`; (2) mislabelled online key tags hid Chorus `m2` rubs—solved by Section Bar-1 tonic forensics and keeping piano/Rhodes centerpieces at `0 st`; (3) dense festival supersaw Builds drowned lead vocals—cured via 5-band zero-phase M/S multiband sidechain ducking + parallel vocal compression (`CoreMid SNR >= +1 dB`); and (4) a 5-iteration `36 s` piano-to-vocal listening shootout proved that slicing Beat 1 at `0 ms` chops off real `-25 ms` chord pre-attacks while fractional half-beat buffer delays drag vocal phrasing—locking in peak-aligned pre-attack restoration and unbroken integer `4/4` continuity (`SHIFT = 0.000`).

---

## Core Design Principles

### The 4 Permanent Standing Rules
1. **Complete, Rich, Real-Motif Mirror DJ Extended Intro & Outro** — Never leave clipped radio/set edges or generic alien synth pads. Build 16-bar Mirror Intros/Outros using same-source real Drop drums (`D_SM = -12..-16.5 dB`) + the song's own vocal-stripped Verse motif (`B08–15` / `Outro B1–8`, Chroma `>= 0.90`), sub-kick-only zero-vacuum turnarounds, full Bar-8 phrase resolution + `wash_out_tail`, flat 8-bar Outro DJ runways ending on a crisp Beat 1 hit, full-bar DJ-set transition purge, and zero late-Outro jump-scares.
2. **Zero Unintentional Vocal Overlap (With Lyrical-Integrity Exception)** — Enforce `0.0 ms` accidental dual-vocal clash (`>-28 dB`), while allowing intentional male/female call-and-response duets and natural 1–2 word phrase completions (`~0.5–0.9s`) rather than awkwardly chopping a singer mid-sentence.
3. **One-Song Aesthetic Cohesion, Emotional Flow & Physiological Pacing** — A mashup must breathe as *one unified track* (`meanWorldJump <= 0.035`), never a hard-cut world-whiplash medley or a melancholic ballad trapped inside party shouts. Respect natural vocal phrasing (never force slow ballads into breathless `130 BPM` recitation), earn every climax rather than parachuting a chorus cold after 70% untouched Track A, and keep expressive breaths and pickups intact.
4. **Pure Single-Foundation Drops & Drop Foreground/Background Contract** — Give Drops **one** clean Instrumental foundation; when a Drop already carries a busy melodic synth/guitar lead (`1.0–4.5 kHz`), let narrative lyrics launch across the Build-Up and step aside at Drop Beat 1 for airy wordless hooks (`"Ooooh~"`, `"Ah-ah"` chops) so vocals and leads amplify each other instead of fighting. Reserve full nonstop Drop lyrics strictly for spacious chord/bass Drop foundations with clean Mid pocket carving.

### The 7-Phase Production Pipeline
```text
Phase 1: Source & Bandwidth Audit (-55 dB cutoff, stereo S/M, raw ear listen)
   │
Phase 2: Forensic Timing & 12-Semitone Chroma Scan (linear BPM regression + symmetric ±st lock)
   │
Phase 3: Micro-Placement A/B Audition + 5-Point Aesthetic Chemistry Compass (20s shootouts)
   │
Phase 4: GPU Separation & Engine-Matched Warping (FP32 BS-Roformer + WSOLA / R3 -F / --window-long)
   │
Phase 5: Restrained Mixing, Breakdown Headroom & Mid/Side Vocal Pocket Carving
   │
Phase 6: Sub-Mono + Soft-Clip + 4x True-Peak Mastering (WAV & MP3 <= -0.50 dBTP)
   │
Phase 7: 3-Layer Quantitative QA Gate (EBU R128 + MicroQA + --seams) & Dual-Zoom Ear Audit
```

---

## Quick Start

### 1. Install the Skill for Your AI Agent

Clone this repository and copy `skills/music-mashup-studio/` into your agent's skill directory:

```bash
git clone https://github.com/UceyL1n/music-mashup-studio.git
```

| Agent / IDE | Global Install Path | Project-Local Path |
|---|---|---|
| **Antigravity** | `~/.gemini/config/skills/music-mashup-studio/` | `.agents/skills/music-mashup-studio/` |
| **Claude Code** | `~/.claude/skills/music-mashup-studio/` | `.claude/skills/music-mashup-studio/` |
| **Cursor / Codex / Open Skills** | `~/.agents/skills/music-mashup-studio/` | `.agents/skills/music-mashup-studio/` |

*(On Windows PowerShell, copy `skills\music-mashup-studio` into `%USERPROFILE%\.gemini\config\skills\music-mashup-studio` for Antigravity.)*

### 2. Local Audio Toolchain Setup

Create an isolated Python 3.10–3.12 virtual environment and install dependencies:

```bash
python -m venv .venv-audio
# Activate on Windows PowerShell: .\.venv-audio\Scripts\Activate.ps1
# Activate on macOS / Linux:      source .venv-audio/bin/activate

# 1) Install PyTorch matching your hardware (CUDA / Apple MPS / CPU)
#    See https://pytorch.org/get-started/locally/ for your exact CUDA wheel
pip install torch torchaudio

# 2) Install core DSP & stem-separation packages
pip install -r requirements.txt
# (NVIDIA CUDA GPU users: optionally run `pip install "audio-separator[gpu]"` for ONNX GPU acceleration)
```

Install the required CLI binaries (`ffmpeg` for WSOLA `atempo` / EBU R128 / MP3 export, `rubberband-r3` for v4 R3 Finer HQ time/pitch warping, and optional `yt-dlp`):

| OS | Install Command / Official Download |
|---|---|
| **macOS (Homebrew)** | `brew install ffmpeg rubberband` *(optional: `brew install yt-dlp`)* |
| **Ubuntu / Debian** | `sudo apt update && sudo apt install -y ffmpeg rubberband-cli` *(optional: `pip install yt-dlp`)* |
| **Windows** | `winget install Gyan.FFmpeg` *(optional: `winget install yt-dlp.yt-dlp`)* <br> **`rubberband-r3`**: Download the official Windows pre-built zip from [Breakfast Quay Rubber Band](https://breakfastquay.com/rubberband/), extract `rubberband-r3.exe` (and bundled DLLs) into `.venv-audio\Scripts\` or your `PATH` (or set `$env:RUBBERBAND_BIN`). *(If you already use UVR5, you can also reuse its bundled `rubberband` binary.)* |

> **AI Stem-Separation Models Auto-Download**: No model weights are stored in Git. On the first run of `separate_stems.py` (with internet access to GitHub Releases / Hugging Face), `audio-separator` automatically downloads and caches `model_bs_roformer_ep_317_sdr_12.9755.ckpt` and `htdemucs_ft.yaml` (~2–4 GB) into `~/.audio-separator-models` (or `MASHUP_MODELS_DIR`) for permanent offline reuse.

Optional environment variable overrides:
```bash
# macOS / Linux (bash / zsh)
export MASHUP_MODELS_DIR="/path/to/audio-models"   # Defaults to ~/.audio-separator-models
export FFMPEG_BIN="/path/to/ffmpeg"                # Auto-detected from PATH if unset
export RUBBERBAND_BIN="/path/to/rubberband-r3"     # Auto-detected from PATH if unset
```
```powershell
# Windows PowerShell
$env:MASHUP_MODELS_DIR = "D:\audio-models"
$env:FFMPEG_BIN        = "C:\path\to\ffmpeg.exe"
$env:RUBBERBAND_BIN    = "C:\path\to\rubberband-r3.exe"
```

Verify everything is ready:
```bash
python skills/music-mashup-studio/scripts/check_env.py
```

---

## Bundled Scripts Reference

All scripts live in [`skills/music-mashup-studio/scripts/`](./skills/music-mashup-studio/scripts/) and can be invoked directly by your AI agent or manually from the terminal:

| Script | Purpose | Example Usage (from repo root) |
|---|---|---|
| [`check_env.py`](./skills/music-mashup-studio/scripts/check_env.py) | Verifies Python, PyTorch device (CUDA/MPS/CPU), packages, `ffmpeg`, `rubberband-r3`, and cached AI models (`--json` supported) | `python skills/music-mashup-studio/scripts/check_env.py --models-dir ./models` |
| [`separate_stems.py`](./skills/music-mashup-studio/scripts/separate_stems.py) | Runs full FP32 `BS-Roformer-1297` (`overlap=8`) with exact least-squares gain calibration (`residual <= -28 dB`), plus optional `--four-stem` (`HTDemucs-FT`, `shifts=2`) strictly on vocal-stripped instrumentals | `python skills/music-mashup-studio/scripts/separate_stems.py raw.wav --out-dir ./stems --tag track_a --four-stem` |
| [`analyze_mashup_pair.py`](./skills/music-mashup-studio/scripts/analyze_mashup_pair.py) | **v1.5**: Universal `.wav/.mp3/.m4a/.aac/.webm` loader (FFmpeg pipe fallback), `65–180 BPM` drumless-intro-proof kick/spectral-flux BPM + 16-bar tempo-drift detector, **True Bar 1 Beat 1 (`true_bar0_sec`, `mod 4 beats`) + Backbeat Phase detector**, bass-weighted relative major/minor key + per-section chord mapping, and 12-semitone symmetric `±st` shift scan | `python skills/music-mashup-studio/scripts/analyze_mashup_pair.py track_a.wav track_b.wav` |
| [`dsp_utils.py`](./skills/music-mashup-studio/scripts/dsp_utils.py) | **v1.2.0**: Importable 48 kHz studio DSP & Extended Mix library: `synth_club_drums_v2`, `extract_clean_drum_loop` (zero-vacuum sub-only dropouts), `build_motif_teaser`, `place_turnaround_event`, `apply_clean_beat1_ending`, `place_seg`, `split_4band`, `morph_lpf_sweep`, `wash_out_tail`, `carve_mid_side_pocket`, `apply_ducked_plate_reverb`, `add_atmospheric_echo_loop`, `mono_sub`, `soft_clip`, `true_peak_limiter`, `export_mp3_with_headroom` | `PYTHONPATH=skills/music-mashup-studio/scripts python -c "import dsp_utils"` *(or `sys.path.insert(0, "skills/music-mashup-studio/scripts")`)* |
| [`qa_audit.py`](./skills/music-mashup-studio/scripts/qa_audit.py) | **v1.5**: 3-Layer hard delivery QA gate: EBU R128 LUFS / LRA / overlap-padded 4x True Peak (`<= -0.50 dBTP`), `0` clipped samples, DC offset, beat-aware full-track vacuum-hole & 50 ms splice-click scan (`MicroQA`), quarter-bar `--seams` handoff audit, `--vox-a`/`--vox-b` overlap gate, `--bpm` Beat 2 & 4 clap check, and **Sister-Instrumental Ghost-Sync cross-audit (`--ghost-inst`, `--ghost-bar0`, `--ghost-map`)** | `python skills/music-mashup-studio/scripts/qa_audit.py final_master.wav --max-tp -0.50 --bpm 128 --seams 7.5,15.5,16.0,96.0,103.5 --ghost-inst b_inst.wav --ghost-bar0 0.05 --ghost-map 4:16:32` |

### Optional Companion Skills
`music-mashup-studio` works **100% standalone**, and automatically unlocks enhanced ecosystem helpers if installed alongside:
- `camelot-wheel` — Instant Camelot / Open Key lookup & harmonic set ordering
- `sound-design` — Key-tuned procedural risers, reverse swooshes, and transition FX
- `audio-mixing-mastering` — Deep broadcast/streaming loudness & platform QA specifications

---

## Repository Structure

```text
music-mashup-studio/
├── README.md                                        # English documentation (this file)
├── README.zh-CN.md                                  # 简体中文完整文档
├── CHANGELOG.md                                     # Release history (v1.0.0 → v1.4.0)
├── LICENSE                                          # MIT License
├── requirements.txt                                 # Core Python DSP & stem-separation dependencies
├── .gitignore                                       # Blocks all audio & model weight binaries
├── docs/
│   ├── evolution-showcase.md                        # Deep-dive chronicle of Levels 1 → 6 (EN)
│   ├── evolution-showcase.zh-CN.md                  # Deep-dive chronicle of Levels 1 → 6 (ZH)
│   └── assets/
│       ├── cover.jpg                                # Showcase EP cover art
│       └── evolution_metrics.png                    # Verified Level 6 acoustic engineering proof
└── skills/
    └── music-mashup-studio/
        ├── SKILL.md                                 # Core Agent Skill specification (v1.5 Portable)
        ├── references/
        │   ├── dsp-and-troubleshooting.md           # Deep DSP math, CLI flags & forensic pitfall guide
        │   ├── extended-mix-architecture.md         # 4-Phase Mirror Extended Mix & zero-vacuum seam blueprint
        │   └── aesthetic-chemistry-and-donts.md     # Emotional flow, Drop hierarchy & tech-clean anti-patterns
        └── scripts/
            ├── check_env.py
            ├── separate_stems.py
            ├── analyze_mashup_pair.py
            ├── dsp_utils.py
            └── qa_audit.py
```

---

## Limitations & Known Trade-offs

While `music-mashup-studio` eliminates most mechanical failure modes of AI-assisted audio editing, it has clear artistic, technical, and operational boundaries:

- **Limited Spontaneous Resonance with Lyrical Imagery & Emotional Arcs**: Frontier multimodal models can increasingly parse beats, harmonic compatibility, vocal timbre, and mix balance—yet their spontaneous emotional resonance with the poetic imagery of Chinese/English lyrics, cultural nostalgia, and subtle narrative arcs remains fundamentally limited. Deciding *why* two songs' lyrics speak to each other across genres, or when a moment of restraint hits harder than a full synth swell, still originates primarily from human musical intuition.
- **Human-in-the-Loop Taste Remains Essential**: Quantitative QA gates (`qa_audit.py`, chroma shift scans, `< 5 ms` beat-grid checks) catch engineering errors, not artistic nuance. High-level calls—whether a mashup feels like *one unified track* rather than a jarring medley, whether a Breakdown crowds the Drop, or whether a 1-word vocal overlap enhances a duet—still rely on human listening and iterative feedback. In addition, Phase 7's direct ear-audit requires an AI runtime with native audio input; text-only agent runtimes must hand off the ~55s review slices to human ears.
- **4/4 Electronic & Pop Arrangement Bias**: While `analyze_mashup_pair.py` v1.1.0 detects `65–180 BPM` across kickless/rock/Trap/DnB tracks and flags local tempo drift, the 16-bar DJ Intro/Outro templates, Beat 2 & 4 clap checks, and handcrafted club drum synthesizer are still tailored to **4/4 EDM / Pop / House** arrangements. Odd time signatures (`3/4`, `5/4`, `7/8`), heavily rubato acoustic/classical recordings, swing-heavy jazz, or mid-song meter shifts require manual sectioning rather than one-click alignment.
- **Physical Ceilings of Neural Separation & Warping**: Even FP32 `BS-Roformer-1297` and `HTDemucs-FT` cannot cleanly isolate heavily brickwalled mixes, dense distorted guitars colliding with lead vocals, or noisy live room recordings without leaving residual bleed or phase artifacts. Likewise, extreme pitch shifts beyond **`±3–4 semitones`** or tempo stretches beyond **`±12–15%`** inevitably soften transients and alter vocal timbre, even with Rubber Band R3 Finer (`-F --pitch-hq`) or FFmpeg WSOLA.
- **Offline Script Pipeline (Not a Real-Time DAW / DJ Deck)**: `dsp_utils.py` operates strictly as an offline **`48 kHz` stereo `float32`** Python rendering pipeline. It does not host VST/AU plugins, provide an interactive DAW timeline GUI, or support real-time live DJ performance.
- **Local Compute & Source-Quality Dependency**: Full FP32 GPU stem separation runs in seconds to a minute on CUDA GPUs or Apple Silicon MPS, but can take 10–30+ minutes per track on CPU-only machines and requires ~2–4 GB of disk space for model weights plus external CLI tools (`ffmpeg`, `rubberband-r3`). Final fidelity is also bounded by source quality—bandwidth-capped (`~15–16 kHz`) rips or heavily blended DJ-set transitions cannot be magically restored to lossless studio stems.

---

## Legal Notice & Non-Goals

- **No Copyrighted Media or Model Weights**: This repository contains **only** skill specifications, documentation, royalty-free visualization assets, and open-source DSP helper scripts. No commercial recordings, stems, or pre-trained neural network checkpoints are distributed here.
- **Intended Use**: Personal DJ practice edits, academic audio-engineering research, and remix workflows using audio files you own or have permission to process. Users are solely responsible for respecting copyright and platform policies when sharing derivative mixes.

## License

Released under the [MIT License](./LICENSE) — Copyright (c) 2026 UceyL1n.

---

## Acknowledgements

- Special thanks to **Yanzhe Wang** (**SJTU-SAI**) for offering pivotal, deeply insightful **Aesthetic Appreciation** throughout the iterative refinement of this project, directly sharpening the model's musical sensibility and arrangement standards.
- Special thanks to music producer **Falling_Starr**, whose *2026 End of The Year Mix (EOYM)* sparked the inspiration to explore how frontier multimodal models can process—and genuinely *appreciate*—music, and whose taste-driven, benchmark-grade mashups provided invaluable creative references ([NetEase Cloud Music Artist Profile](https://music.163.com/#/user/home?id=3390550483)).
