# Project Unrasterize — neural view synthesis of 3D assets

Train small neural networks that render a 3D object **from any camera direction without a mesh, a texture or a rasterizer**,
and run them live on a GPU with a Rust + TensorRT + CUDA engine.

Everything the networks learn from is a set of multi-view renders of an asset (RGB, world normals, z-depth, mask, camera
pose). Everything they produce is a **G-buffer** for a new camera: `rgb`, world-space `normal`, `alpha` and `depth`.

> **Primary research direction: the asset-signature model** (`train_neural_texture_geometry_signature.py`, section 6).
> The other two architectures are warp-based models that sit on the same data pipeline. They are the baselines and stepping
> stones that tell us how much the signature model has to learn on its own.
>
> **Work in progress:** the signature model's **training is still in development** and its inference side is only partly done: a decode-only Rust/TensorRT path now exists (6.6), without scene mode. Checkpoints exist but validate poorly so far (best `psnr_fg` 14.19 dB for `s_s70k_a60_r1`, against 26.49 dB for Model 1; 12.2).
> Its architecture, losses and PyTorch scripts are documented as they exist today (sections 5.3, 6). Only its parameter count, benchmark timings
> and that one stored validation figure are reported (12.2, 12.5).
>
> **Engineering direction: refinement stages M4 and M5** (section 6b), planned next to the signature model. Where Model 3 asks *whether a 512-number code can replace the source views*, M4 and M5 ask *how to make the proven warp-based Model 1 look sharp and detailed at screen sizes above its 256 px cap*, as cheaply as the scene renderer allows. **Design only: nothing in 6b is implemented, trained or measured yet.**


## Project status

| Area | Status (every component is still being improved) |
|---|---|
| Data generation, calibration, `.gzc` cache, the three loading modes | Functional; under continued refinement |
| Model 1 (Impostor): training, validation, ONNX/TensorRT export, Rust runtime | Functional (checkpoint `s50k_a60_r2`); evaluation and tuning ongoing |
| Model 2 (Texture + Geometry): training, export, Rust runtime | Trained and exported (checkpoint `u_s50k_a60_r1`); evaluation, runtime benchmark and parity check **work in progress** |
| **Model 3 (Signature, primary research direction)** | **Work in progress**: architecture and scripts implemented; training, evaluation and diagnostics are in development; decode-only Rust/TensorRT runtime implemented (orbit viewer; no scene mode, parity and timings WIP) |
| Dedicated benchmark section (multi-seed, three-model comparison, generalisation gap) | **Work in progress** (12.8) |
| Scene mode: render-on-demand, sprite cache, pass budget, per-object LOD (9.3.1) | Implemented; not yet benchmarked (12.6) |
| Scene mode: DLSS Super Resolution (`sr_plan.rs`, `dlss/`) | **Work in progress**: planning logic and Streamline backend exist, not wired into scene mode, disabled by default (9.3.1) |
| **M4: edge refiner (engineering direction)** | **Planned, design only** (6b.4): nothing implemented. Edges up to 256 px need no new data; edges above 256 px need 1024 px mask and depth renders |
| **M5: RGB detail refiner (engineering direction)** | **Planned, design only** (6b.5): nothing implemented. Needs 1024 px re-renders of the assets and a detail-band cache |
| Figures | **Work in progress** |

Section 12 holds the results available today: the two current checkpoints and the benchmark timings of all three architectures. This is an active research project: **no component is considered final**, and work to improve the data pipeline, all three models, the inference engine and the GUI is ongoing. Everything not yet measured is marked **WIP**. The full list is in 13.

---

## Positioning: how this differs from NeRF and 3D Gaussian Splatting

This section states what the three models here are, what they are not, and where they stand against NeRF and 3D Gaussian Splatting (3DGS). It is deliberately conservative: **nothing in this repository has been benchmarked against NeRF or 3DGS**, so every statement about those methods below comes from the public literature and general knowledge, not from our own runs. Statements about our models come from sections 5, 6 and 12 and are marked WIP where not measured.

### The one-paragraph version

NeRF and 3DGS **fit one scene at a time**: given posed photos, they optimise a representation (an MLP / feature grid, or millions of Gaussians) that reproduces that scene, and the result is a scene-specific model. This project trains **one network that is shared by all assets**, then renders a *new* asset without any per-asset optimisation. Models 1 and 2 do this by warping nearby source views using their depth and having a small network blend them (view interpolation with explicit geometry). Model 3 tries to go further and replace the sources with a 512-number code. That makes our problem **different, and in one respect easier, than what NeRF/3DGS solve**: Models 1 and 2 are given ground-truth depth and normals for their source views, which NeRF/3DGS must recover from RGB alone.

### What each approach takes in, stores and produces

| | NeRF (vanilla and fast variants) | 3D Gaussian Splatting | Model 1 / 2 (warp-based) | Model 3 (signature, WIP) |
|---|---|---|---|---|
| What is learned | one scene per optimisation run | one scene per optimisation run | one network for all assets | one network for all assets |
| Training input | posed RGB images of the scene (geometry is recovered) | posed RGB images, usually plus an SfM point cloud | multi-view renders **with** depth, normals, mask and pose (from Blender) | the same data |
| Input at render time | the trained scene model | the trained Gaussians | K source views (rgb, normals, depth) of the asset + target camera | a 512-d asset code + a 16-d viewpoint |
| Per-asset storage | network / grid weights (from about a megabyte to tens of MB) | typically tens to hundreds of MB per scene | the source views: about 88 MiB uncompressed for a 118-view asset at 256 px (4.8); compressed size in the `.gzc` cache is WIP | 512 numbers (2 KiB in fp32), **if it works** |
| Cost to add a new asset | minutes to hours of optimisation | minutes of optimisation | **no training**; needs a Blender render pass + calibration (3.4) | **no training**; needs one encoder pass (`--mode bake`) |
| Output | RGB (and depth), appearance baked with the capture lighting | RGB (and depth), appearance baked with the capture lighting | **G-buffer**: rgb, world normal, alpha, depth | the same G-buffer |
| Scene scope | whole scenes, including unbounded real captures | whole scenes, including unbounded real captures | **single objects**, camera at about 2.5 R (runtime range 1.6 to 4 R) | single objects, fixed 2.5 R |
| Rendering primitive | volume rendering (ray marching) | depth-sorted rasterisation of Gaussians | CUDA warp + a small U-Net (TensorRT) producing a 2D sprite | a decoder producing a 2D sprite |

### Where our approach differs in kind

1. **Amortised versus per-scene.** The defining difference. NeRF/3DGS pay an optimisation cost for every scene and get very high fidelity on that scene. We pay one training cost (about 42.5 minutes for the Model 1 run, 12.5) and then pay nothing per asset. The price is that quality on an unseen asset is bounded by what a small shared network can do.
2. **We are given geometry.** The data pipeline produces exact depth, normals and masks (4.1). Models 1 and 2 use them at runtime. This is a real advantage in difficulty and the reason they can be so small (0.42 M and 0.92 M parameters). NeRF/3DGS need only RGB and poses. A fair statement is *"image-based rendering with learned blending on synthetic data with perfect geometry"*, not *"a mesh-free NeRF replacement"*. The opening description ("without a mesh, a texture or a rasterizer") is accurate in that no mesh or texture is stored or rasterised, but Models 1 and 2 still depend on depth maps, which are geometry.
3. **G-buffer output instead of baked radiance.** We output normals, alpha and depth, so the engine can light the object itself (scene mode shades with the predicted normals, 9.3). Our renders use bright, shadow-free lighting (4.1), so there is no baked-in shadow to fight. Vanilla NeRF/3DGS bake the capture lighting into view-dependent colour; relightable variants exist but are separate research lines and are not what is being compared here.
4. **Object sprites, not scene reconstruction.** Our output is a 2D sprite per object, composited by depth. This is cheap and fits a conventional scene (and LOD, 10.7), but it is a billboard approximation for far objects, has no shadows, and cannot reproduce parallax inside a sprite that the cached view does not contain (9.3). NeRF/3DGS render a true 3D representation from any camera inside their capture region.
5. **Both families are static.** None of the three models, nor vanilla NeRF/3DGS, handles animation or deformation.

### Speed and quality: what can and cannot be said

* **Speed (measured, Model 1 only).** The TensorRT engine runs the Impostor model at **2.25 ms GPU / 404 fps wall at 256 px** on an RTX 5070 Laptop GPU (12.6), with the network being 95% of the frame. 3DGS is known for real-time rendering of full scenes at high resolution on desktop GPUs, so the two are in the same general territory, but **the workloads differ** (a 256 px object sprite versus a full-frame scene), so we do not claim to be faster or slower. Vanilla NeRF is far slower to render; fast variants (hash grids and similar) close much of that gap.
* **Quality (not comparable).** Our headline number is **26.03 dB foreground PSNR on three held-out assets at 256 px** for Model 1 (12.2), against a 21.95 dB non-learned warp-blend baseline. NeRF/3DGS papers report PSNR on their own benchmark scenes (on the order of 30+ dB for synthetic object scenes and the high 20s for real unbounded scenes, per the original papers, not re-measured here). Those numbers are **per-scene fits evaluated on held-out views of the same scene**, at different resolutions and with different masking. Ours measure **generalisation to assets never seen in training**, foreground only. The two kinds of number must not be compared directly, and we make no claim of matching NeRF/3DGS fidelity.
* **Closest relatives.** Models 1 and 2 are in the spirit of learned image-based rendering (IBRNet-style blending of warped neighbours) rather than NeRF/3DGS. Model 3 is in the spirit of feed-forward / amortised 3D approaches that map a few images to a representation in one pass, at a much smaller scale than the published ones. A proper literature comparison against those methods is not done.

### The three models side by side

Parameter counts, speeds and PSNR values are the ones reported in sections 5 and 12. "WIP" means not measured yet.

| | Model 1: Impostor | Model 2: Texture + Geometry | Model 3: Signature (WIP) |
|---|---|---|---|
| Idea | warp neighbouring views with their depth, learn the blend and the hole fill | same warp, plus an asset code and separate texture / geometry decoders | encode the asset into one 512-d code, decode any view from code + camera |
| Parameters | 0.42 M | 0.92 M | 49.77 M |
| Needs source views at runtime | yes | yes | no (code only) |
| Needs ground-truth depth at runtime | yes (warp) | yes (warp) | no |
| Held-out `psnr_fg` | 26.03 dB at step 50,000 (best seen 26.49) | 25.56 dB best seen; step-50,000 value WIP | 14.19 dB best seen (`s_s70k_a60_r1`, step 70,000) |
| GPU time at 256 px (TensorRT) | 2.25 ms | WIP | WIP (engine built) |
| Training step (bench) | 54 ms | 74 ms | 63 ms |
| Runtime / multires / LOD | yes / yes / yes | exportable (`texgeo`) / yes / yes | decode-only engine, no scene mode / no / no |

### Advantages and disadvantages of each approach

**Model 1: Impostor (the strongest measured result today)**

| Advantages | Disadvantages |
|---|---|
| Smallest and fastest: 0.42 M parameters, 2.25 ms GPU per 256 px frame in TensorRT, which makes many-object scenes plausible | Quality is capped by the warp: depth errors, occlusions and holes in the source views flow straight into the output (the hole slot only paints what no source sees) |
| Beats the non-learned warp blend by +4.09 dB `psnr_fg` on held-out assets, so the learning adds measurable value over plain reprojection | Needs the source views, depth and normals of every asset in VRAM at run time (about 88 MiB uncompressed per 118-view asset at 256 px, 4.8), so per-asset storage is large |
| No per-asset training; new assets only need renders and calibration | Needs dense, calibrated multi-view data with ground-truth depth (Blender), which real photographs do not provide |
| Multires and dynamic-resolution engine give per-object LOD (10.7) | Fixed camera distance in training (2.5 R); no learned asset prior to fall back on when sources are poor |
| Cheapest to train (about 42.5 minutes for 50,000 steps in the real run) | Evidence is one seed and three held-out assets, so the 26 dB figure is noisy (6.4) |

**Model 2: Texture + Geometry**

| Advantages | Disadvantages |
|---|---|
| Splits appearance (texture decoder: rgb, alpha) from shape (geometry decoder: normal, depth), which is cleaner for relighting and for diagnosing which part fails | Not shown to beat Model 1 so far: its best validation `psnr_fg` (25.56 dB) is below Model 1's best (26.49 dB), with a single seed and three assets, so this is weak evidence either way |
| Asset-level and view-level conditioning (signature + Fourier view embedding, FiLM at every stage) is a stepping stone towards Model 3 | About 2.2x the parameters and a slower training step (74 ms vs 54 ms) for no demonstrated quality gain yet |
| Same runtime path as Model 1 (exportable as `texgeo`) | Its "signature" is only a conditioning vector on top of the full warp, so it carries none of Model 3's storage or generalisation benefits |
| | Final-step validation, runtime benchmark and parity check are all WIP (12.2, 12.6) |

**Model 3: Signature (primary research direction, work in progress)**

| Advantages (by design, **not yet demonstrated**) | Disadvantages and open risks |
|---|---|
| Asset storage would be about 2 KiB (512 numbers) instead of tens of MB of source views | Checkpoints exist but validate far below Model 1 and below the warp-blend baseline (best `psnr_fg` 14.19 dB vs 26.49 dB and 21.95 dB), with no diagnostics yet (12.2, 12.4); the runtime is decode-only with no scene mode (6.6) |
| Decode cost would not depend on geometric complexity, and no depth or source images are needed at run time | 49.77 M parameters trained on only 57 assets: whether a 512-d code generalises to unseen assets rather than memorising training ones is **the open question** (6.4); the first stored validation figure (12.2) is poor, which fits a generalisation problem but has not been diagnosed |
| Encode once, decode per view (`encode` / `decode` split, `--mode bake`) | A fixed-size code will probably lose fine texture and thin geometry compared with the warp models, which copy detail directly from the source pixels (a hypothesis, not a measurement) |
| Closest in spirit to amortised / feed-forward 3D methods, so it is the route to a compact neural asset format | Fixed output resolution (64 px decoders + upscaler, no multires), low-resolution normals and alpha, no distance in the viewpoint vector (6.4) |
| | Train / bake mismatch: the signature averages 3 bracketing views in training but all views when baked |

### What we do not claim

* We do not claim to match or beat NeRF or 3DGS in visual quality, in speed, or in generality. Those methods reconstruct real, unbounded scenes from photographs; ours render single synthetic objects from a calibrated Blender dataset.
* We do not claim Model 2 improves on Model 1, or that Model 3 works. The first is unmeasured beyond one seed, the second validates far below Model 1 so far (12.2).
* We do not claim the Model 1 PSNR is comparable with published NeRF/3DGS numbers (different task, resolution, masking and evaluation).
* A direct comparison would need a shared protocol: the same objects and held-out views, NeRF and 3DGS fitted per asset on the same RGB renders, and PSNR / SSIM / LPIPS plus render time and per-asset storage reported for all of them. That is part of the planned benchmark section (12.8) and is not done.

---

## Table of contents

1. [What is in the box](#1-what-is-in-the-box)
2. [Repository map](#2-repository-map)
3. [Core concepts and conventions](#3-core-concepts-and-conventions)
4. [The data pipeline](#4-the-data-pipeline)
5. [The three model architectures](#5-the-three-model-architectures)
6. [Primary research direction: the asset signature](#6-primary-research-direction-the-asset-signature)
6b. [Engineering direction: refinement stages M4 and M5](#6b-engineering-direction-refinement-stages-m4-and-m5)
7. [Setup](#7-setup)
8. [Training workflows (end to end)](#8-training-workflows-end-to-end)
9. [The Rust GUI](#9-the-rust-gui)
10. [The Rust + TensorRT + CUDA + ONNX inference engine](#10-the-rust--tensorrt--cuda--onnx-inference-engine)
11. [Verification, benchmarking and troubleshooting](#11-verification-benchmarking-and-troubleshooting)
12. [Results](#12-results)
13. [Status, limitations and repository hygiene](#13-status-limitations-and-repository-hygiene)
14. [Glossary](#14-glossary)
15. [Authorship and AI assistance](#15-authorship-and-ai-assistance)

**Where to start, by role**

| You want to... | Read |
|---|---|
| Understand the idea and the three models | sections 1, 3, 5, 6 |
| See how Model 1 is meant to reach sharp, high-resolution objects in scene mode (planned) | section 6b |
| See how this differs from NeRF / 3D Gaussian Splatting, with pros and cons of each model | [Positioning](#positioning-how-this-differs-from-nerf-and-3d-gaussian-splatting) |
| Train a model | sections 7, 8, 4.5, 5.6 |
| Add new assets / understand the data | sections 3, 4 |
| Run a trained model live (GUI) | sections 7.4, 9 |
| Work on the inference engine (CUDA / TensorRT / ONNX) | section 10, then 11 |
| Fill in the results | section 12 |

---

## 1. What is in the box

```
 Blender renders ──► validate / calibrate ──► .gzc GPU cache ──► train (PyTorch) ──► checkpoint (.pt)
 (assets2/assetN)    (calib_cache/*.json)     (gpu_cache/*.gzc)    3 architectures       model + EMA + opt
                                                                                              │
                              ┌───────────────────────────────────────────────────────────────┘
                              ▼
              export_onnx.py ──► ONNX ──► TensorRT engine ──► Rust viewer / GUI / scene mode
              (warp-based models only)     (strongly typed fp16)   (CUDA warp kernels + CUDA graph)
```

| Component | Files | Purpose |
|---|---|---|
| Data generation | `objaverse_curator.py`, `blender_render_asset.py`, `repair_renders.py` | Pick GLBs, render 60-ish views per asset (rgb / normal / depth / mask / pose) |
| Calibration + loading | `train_neural_impostor.py` (`Asset`, `ChunkStreamer`), `convert_gpu_cache.py`, `gzc_format.py`, `gpu_zstd_data.py` | Per-asset scale `R`, normal space, tight crop; three data-loading modes |
| Model 1 | `train_neural_impostor.py` | `ImpostorNet`: one U-Net that blends warped source views |
| Model 2 | `train_neural_texture_geometry.py` | `TextureGeometryNet`: encoder, asset signature, texture decoder + geometry decoder (still warp-fed) |
| **Model 3 (primary)** | `train_neural_texture_geometry_signature.py` | `Compositor`: **signature-only** encoder / decoders / upscaler, no warp |
| Training speed-ups | `cuda_graph_step.py` | The whole training step captured as two CUDA graphs |
| Inspection | `test_neural_impostor.py`, `view_impostor_3d.py`, `view_montage.py`, `view_normal_montage.py` | Python viewers and metric reports |
| Runtime | `impostor_trt/` | Rust GUI + viewer + scene mode, CUDA kernels, TensorRT shim, ONNX export tools |

---

## 2. Repository map

```
D:\project
├── README.md                                   this file
├── requirements.txt                            Python dependencies (see 7.2)
├── train_neural_impostor.py                    MODEL 1 + shared library (data, warp, losses, metrics, training helpers)
├── train_neural_texture_geometry.py            MODEL 2 (imports everything shared from the impostor script)
├── train_neural_texture_geometry_signature.py  MODEL 3, primary (imports the shared pieces too)
├── train_neural_texture_geometry_legacy.py     the original "Project Unrasterize" script (history; see 5.9)
├── cuda_graph_step.py                          optional CUDA-graph training step (--cuda_graph)
├── gpu_zstd_data.py  gzc_format.py             --data_mode gpuzstd: GPU-resident zstd store + .gzc container format
├── convert_gpu_cache.py                        renders -> .gzc cache converter (self-checking, low priority workers)
├── impostor_cache.py                           byte-plane packing shared by the cache code (+ an older Blosc2 layout)
├── bench_cache.py  bench_gpu_decode.py         the benchmarks that led to the .gzc design (4.10)
├── objaverse_curator.py                        GUI: review Objaverse GLBs, send approved ones to Blender
├── blender_render_asset.py                     headless Blender renderer (run with Blender's Python)
├── repair_renders.py                           fix renders made by the old renderer (flipped rows, bad background depth)
├── test_neural_impostor.py                     tk viewer + headless metric reports for checkpoints
├── view_impostor_3d.py                         original browser-based live viewer (reference for the Rust viewer)
├── view_montage.py  view_normal_montage.py     tiny tk viewers for rgb / normal renders
├── render_rotation.py  diagnose_render.py      LEGACY inference demo / debug script for the old pipeline (stale, see 5.9)
├── trig_calculator.py                          unrelated utility
├── assets2/                                    the training renders: assetN/view_XX_{rgb,normal,mask}.png, _depth.npy, _pose.json
├── renders/  renders.zip  renders (2).zip      an older render folder + archives (the scripts' default --data_root, see 7.3)
├── gpu_cache/                                  <asset>.gzc files written by convert_gpu_cache.py
├── runs/impostor/                              output of train_neural_impostor.py (calib_cache/, checkpoints, samples/)
├── runs/poc/                                   legacy checkpoints of the old script
├── models/                                     exported checkpoints: s10k_a60_r1, s19k_a60_r1, s50k_a60_r1, s50k_a60_r2, u_s50k_a60_r1
├── poc_signature.pt                            a baked per-asset signature file from the legacy script
├── rotation_frames/ rotation_frames2/          output of render_rotation.py
├── glbs/                                       source meshes (git-ignored)
└── impostor_trt/                               Rust + TensorRT + CUDA runtime (section 10)
    ├── Cargo.toml  build.rs  csrc/trt_shim.cpp
    ├── src/{main,gui,prep,settings,session,viewer,scene,sr_plan,pipeline,asset,geom,trt,tools}.rs  src/kernels.cu
    ├── src/gui/scene_ui.rs  src/pipeline/scene_gpu.rs      scene mode: world + planning (scene.rs) and its GPU side (9.3.1)
    ├── src/dlss/                               optional DLSS Super Resolution backend (`--features dlss`, Windows + RTX; **WIP**, 9.3.1)
    ├── tools/{export_onnx,archs,inspect_ckpt,dump_reference,bisect_trt}.py
    ├── engines/                                ONNX files, TensorRT engines, <name>.meta.json (cache, regenerable)
    ├── refs/frame0/                            a frozen PyTorch frame for `check`
    ├── impostor_gui.json                       GUI settings
    ├── README.md  DYNAMIC_RESOLUTION.md        the runtime's own notes (this README summarises and extends them)
```

`history/`, `.VSCodeCounter/` and the `venv` / `.venv` folders are tooling or working data. The two venvs are **Linux (WSL)** virtual
environments, not Windows ones.

**Current checkpoints** (read from the checkpoints' stored `step`, `best` and `args`). Other `.pt` files in `models/` are older experiments and are not covered by this document.

| File | Architecture | Multires | Steps | Best validation `psnr_fg` seen in training |
|---|---|---|---|---|
| `models/s50k_a60_r2.pt` | Model 1, `ImpostorNet` | yes (`64,96,128,192,256`, `p_loose 0.3`) | 50,000 | 26.49 dB |
| `models/u_s50k_a60_r1.pt` | Model 2, `TextureGeometryNet` (`signature_dim 512`, `cond_dim 128`, `view_freqs 4`) | yes (same set) | 50,000 | 25.56 dB |
| `models/s_s70k_a60_r1.pt` | Model 3, `Compositor` (`signature_dim 512`, `low_res 64`, 256 px output) | no | 70,000 | 14.19 dB (from the engine metadata) |

Both were trained with the same data and settings (seed 0, K = 3, 256 px, batch 8, `--data_mode gpuzstd`, `--compile`, no CUDA graph; full list in 12.1) and **both wrote to the same `--out_dir`, `runs/t1_s50k_a60`**.
That folder therefore holds the shared calibration cache, and the second run's `samples/` montages overwrote the first run's (see 12.7).
**Checkpoint naming convention:** `[prefix_]s<steps>k_a<assets>_r<revision>`.

| Part | Meaning |
|---|---|
| prefix | none = Model 1 (Impostor), `u_` = Model 2 (Texture + Geometry), `s_` = Model 3 (Signature) |
| `s50k` | step count: 50 thousand steps (unrelated to the `s_` prefix) |
| `a60` | total asset count, train + validation (62 folders minus the 2 flagged ones = 60 usable) |
| `r1`, `r2` | revision: the first, second, ... iteration of that configuration |

**The signature model (Model 3) now has checkpoints**; the one with a built engine is `models/s_s70k_a60_r1.pt` (70,000 steps, best validation `psnr_fg` 14.19 dB, the weakest of the three). Its runtime path is decode-only (6.6).

---

## 3. Core concepts and conventions

These conventions are shared by all three models, the data tools and the Rust runtime. Most "mysterious" bugs in this
project have been convention mismatches, so this section is worth reading once.

### 3.1 The dataset on disk

One folder per asset (`assets2/asset1`, `asset2`, ...). Per view `XX` (two digits, zero padded):

| File | Content |
|---|---|
| `view_XX_rgb.png` | beauty render, bright shadow-free lighting on a white background |
| `view_XX_normal.png` | normals encoded `(n + 1) / 2`. World space, **or camera space**: the validator detects which (3.4) |
| `view_XX_depth.npy` | float32 `[H, W]` **z-depth** in world units. Background is exactly `1e10`. Origin top-left |
| `view_XX_mask.png` | 8-bit foreground mask (0 / 255) |
| `view_XX_pose.json` | `{"vec": [16 floats], "seven_points_px": [...]}` |

`pose["vec"]` (written by `blender_render_asset.py`): `[0:4]` sin/cos of azimuth and elevation, **`[4:7]` camera forward direction
(world)**, **`[7:10]` camera position divided by the scene radius**, `[10:16]` zero padding. Only `[4:10]` is used by training.
The renderer also writes `seven_points_px` (an older keypoint feature from the legacy script) which the current code ignores.

The Blender script normalises every asset to a fixed unit bounding radius and centres it at the origin before placing the camera,
so tiny props and building-scale assets share the same framing. The view directions follow a **Fibonacci sphere** distribution
(the script docstring describes 60 views per mesh, but the count is the `--n_views` flag; the current assets have on the order of 120 views, e.g. `asset17` has 118 kept views after pole views are dropped).

### 3.2 Camera model and units

| Convention | Value |
|---|---|
| Camera frame | Blender: looks down **-Z**, **+Y up**, **+X right**. Roll comes from world +Z as up |
| World up | +Z. Cameras exactly on a pole have an undefined roll and are dropped (`keep = False`) |
| Camera distance | always **2.5 R** from the origin for every training render |
| Field of view | `2 * asin(1.15 / 2.5)` = **54.8 deg** (0.95599 rad), square frame. Override with `--fov_deg` |
| `R` | per-asset scale, **not stored by the renderer**. Recovered by cross-view reprojection (3.4). All depths are divided by `R`, so everything downstream is in "R units" |
| Depth | z-depth (not ray length), stored as fp16 `depth / R`; **mask = (depth > 0)** |
| Rotation matrix | columns = camera x, y, z axes in world, so `world = rot * cam + pos` |
| Default resolution | 256 px (`--resolution`, must be divisible by 8). The renders are produced at the resolution you choose in the curator/renderer; the loader resizes if they differ |

The Python camera maths is `camera_axes`, `focal_px`, `Geom`/`Cam` in `train_neural_impostor.py`. The Rust runtime re-implements it in
`geom.rs` and `kernels.cu`; a parity test (`impostor_trt check`, section 11.1) keeps them honest.

### 3.3 Views and the leave-one-out task

For every training sample the dataset picks a **target view** `t` (a real render, which is the ground truth) and removes it from the pool.
From the remaining views it selects the **K source views that bracket the target direction**:

1. `ConvexHull` of the unit camera directions = a **spherical Delaunay triangulation** (`select_views`).
2. Solve `q = w @ A` for each triangle (rows of `A` = vertex directions), take the triangle that maximises `min(w)` (the one that contains `q`),
   clip and normalise the barycentric weights.
3. `K = 3`: the triangle's vertices. `K = 6` (`--k_max 6`): plus the three vertices opposite across each edge, with barycentric weight 0 (and `valid = False` if no
   distinct vertex exists). `--p_extra` is the probability that a batch uses all 6.

So the task is *"render the held-out direction `t` from the nearby views"*. At validation the same task is applied to **held-out assets** the
network never trained on. The Rust viewer reproduces both modes (free orbit, and "hold-out" which removes the snapped view from the pool).

### 3.4 Calibration and validation (`Asset`)

`Asset.calibrate` runs once per asset and is cached in `<out_dir>/calib_cache/<asset>.json` (`R`, `normal_space`, `half_ext`, `report`):

1. **Look-at point**: least-squares intersection of all camera rays; the residual flags assets whose cameras do not converge (`--pose_resid_max 0.05`).
2. **Scale `R`**: start from the median foreground depth over the distance to the look-at point, then grid-search `R` (49 log-spaced values, then a +-8% refinement
   with 17 values) minimising the **cross-view reprojection depth error** (mean over view pairs of the 40th percentile error).
   Flag if above `--reproj_err_max 0.05`.
3. **Normal space**: compare the median angle between matched surface points' normals under the "world space" and "camera space" hypotheses. The better one wins; both above 25 deg flags the asset.
4. **Sanity**: foreground fraction in (0.005, 0.8), depth/mask disagreement below 2% of pixels, at least `--min_views 20` views.
5. **Tight crop** `half_ext`: the largest foreground distance from the image centre over all kept views (+0.5 px, 3% margin), in tangent units. Used by `--multires`.

`python train_neural_impostor.py --mode validate` runs this for every asset and writes `validation_report.json`. **Flagged assets are skipped in
training** unless `--no_filter` is given. In the current engine metadata `asset44` and `eevee_test` are flagged.

### 3.5 The non-learned warp (shared by models 1 and 2)

Before any network runs, `warp_sources_cam` (PyTorch, under `no_grad`; re-implemented as CUDA kernels in the runtime) turns the K source views into
per-pixel inputs in the **target camera**:

1. **Forward splat**: unproject each source depth map, transform to the target camera, z-buffered scatter (`scatter_reduce amin`) into the target grid.
2. **Close small holes**: `max_pool` on `-depth` (3x3), `hole_iters` passes (default 2; more for tight crops of small objects).
3. **Fuse**: `min` over the K views gives a target depth map `d0` (`valid_t` = not a hole).
4. **Backward sample**: unproject `d0` to world points, project them into every source, bilinearly sample `rgb` (the *padded* colour, see 4.5), normals and mask; nearest-sample the source depth.
5. **Visibility** `vis = |z_source - depth_source| < vis_tol (0.04 R)`.

The network input is exactly these tensors:

| Tensor | Shape | Channels |
|---|---|---|
| `feats` | `[B, K, 13, H, W]` | 0-2 `rgb`, 3-5 world `nrm`, 6 `vis`, 7 `mask`, 8 `dz` (clamped depth difference / vis_tol), 9 `bary`, 10 `ang` (angle between source and target directions / 0.5), 11 `cos_t`, 12 `cos_s` (normal vs. target / source view direction) |
| `glob` | `[B, 5, H, W]` | 0 `d0 / 3`, 1 `valid_t`, 2-4 world-space unit ray of the target pixel |
| `vv` | `[B, K]` | source valid flags |
| `wrgb`, `wnrm` | `[B, K, 3, H, W]` | un-masked warped colours / normals (used for blending) |
| `vis`, `d0`, `valid_t` | derived | slices of the above |

`N_VIEW_CH = 13` and `N_GLOB_CH = 5` are constants in `train_neural_impostor.py`. The **signature model does not use the warp** at all (except to compute
the non-learned validation baselines).

**Target camera `(res, h)`** (`Cam`, `retarget`, `crop_resize`): a `res x res` grid whose frame spans `+-h` in tangent space. `h = tan(fov/2)` is the full frame,
smaller `h` is a tight crop. Source views are always the full frame at `--resolution`. `--multires` trains the target at random `res` from `--res_set`
with the per-asset tight crop, so the model can later render small objects cheaply (the runtime's LOD, section 10.7).

### 3.6 The output contract (all three models)

```
forward(inputs) -> dict(rgb [B,3,H,W],  nrm [B,3,H,W] (unit, world space),  alpha_logit [B,1,H,W],  depth [B,1,H,W] (R units),  ...extras)
```

The composited image is `comp = sigmoid(alpha_logit) * rgb + (1 - sigmoid(alpha_logit)) * bg` (white background). Because all three models return
this dict, `compute_losses`, `evaluate`, `baselines`, the CUDA-graph step, the checkpoints and the dashboard code are shared.

---

## 4. The data pipeline

### 4.1 Generating assets

```powershell
python objaverse_curator.py                      # GUI; defaults: --dataset xl, output assets2\assetN
python objaverse_curator.py --blender D:\3D\blender.exe --n-views 120 --resolution 256
```

* A prefetcher streams GLBs from Objaverse-XL (GitHub and Smithsonian hosted ones) or Objaverse++ (`--dataset pp`, quality filtered) **into RAM**. Nothing is stored except the Blender outputs.
* You approve (`A` / Right) or reject (`R` / Left) one model at a time in an orbitable viewport; `U` undoes the last approval before it was rendered. Approved GLBs are handed to `blender_render_asset.py`
  one decision late (so undo works) via a temporary file that is deleted right after rendering.
* Duplicates are rejected by URL and SHA-256 (`assets2/_manifest.json`, hashes only). Models whose surface is mostly white / grey / black are skipped (`--min-color 0.30`).
* Extra packages: `pip install objaverse trimesh pyqtgraph PyQt6 PyOpenGL numpy pandas pyarrow requests pillow`.

`blender_render_asset.py` can also be called directly with Blender's Python:

```powershell
blender --background --python blender_render_asset.py -- --mesh asset.glb --out_dir .\assets2\my_asset --n_views 60 --resolution 256
blender --background --python blender_render_asset.py -- --input_dir .\glbs --out_dir .\assets2        # asset1, asset2, ... in sorted order
```

Details that matter downstream: the foreground **mask** comes from Cycles' object-index pass (with EEVEE it is derived from depth); every background depth pixel is written as exactly `1e10`;
the row order of the EXR passes is verified against the real camera on the first view of each asset (`detect_row_flip`); lighting is shadow-free (all-direction sun rig plus a bright emissive world).

### 4.2 Repairing old renders

Renders from an earlier version of the renderer had every pass **flipped vertically** and an EEVEE background depth of about 1000 (so the mask was all-foreground). `repair_renders.py` fixes them in place
without Blender and writes `_render_format.json` so an asset is never flipped twice:

```powershell
python repair_renders.py --dry_run
python repair_renders.py                       # then re-run convert_gpu_cache.py
```

### 4.3 Validation and calibration

See 3.4. Run it once and look at the report before training:

```powershell
python train_neural_impostor.py --mode validate --data_root D:\project\assets2 --out_dir D:\project\runs\impostor
```

The two other scripts accept `--calib_dir` so that **all three models and the GPU cache share one calibration** (they otherwise write their own `<out_dir>/calib_cache`):

```powershell
--calib_dir D:\project\runs\impostor\calib_cache
```

This matters: the `.gzc` cache bakes `depth / R`. If a script recalibrates and gets a different `R`, the cache is reported stale (4.7).

### 4.4 Train / validation split

Deterministic from `--seed`: usable assets (not flagged, unless `--no_filter`) are permuted with `np.random.default_rng(seed)`; the first
`nval = min(--val_assets (3), max(1, n_usable // 5))` are the held-out validation assets, the rest train. The Rust tools recompute the same split
(`export_onnx.split_labels`) so the GUI can tag assets `VAL` / `train` / `flagged`. In the current metadata the held-out assets are `asset17`, `asset21` and `asset28`.
Validation uses every `--val_stride`-th (default 5th) view of the validation assets, always with K = 3.

### 4.5 The three data-loading modes (`--data_mode`)

All three produce the **same batch dict** (so models and loops do not care which one is active):

```
src_rgb [B,K,3,H,W] uint8 (padded colour)   src_nrm [B,K,3,H,W] uint8   src_depth [B,K,H,W] fp16 (R units)   src_mask [B,K,H,W] uint8
src_pos [B,K,3]  src_rot [B,K,3,3]  src_bary [B,K]  src_valid [B,K]
tgt_rgb  tgt_nrm  tgt_depth  tgt_mask  tgt_pos [B,3]  tgt_rot [B,3,3]
nrm_cam [B] (normals are camera space)   tgt_h [B] (tight-crop half-extent)
```

`prepare_batch` then moves everything to float32 on the GPU, normalises normals and converts camera-space normals to world space with `n_w = R n_c`.

**The padded colour.** The source colour that is bilinearly sampled during the warp is not the raw render: the white background is replaced by the nearest
foreground colour (exact Euclidean distance transform), so sampling at silhouettes does not bleed white into the object. The signature model re-composites this
padded colour onto the background with the mask to recover the plain render it needs.

#### `gpu` (default): chunk streaming

```
disk (PNG/npy) --decode procs--> RAM cache (LRU) --copy stream--> VRAM chunk --index gather--> batch
```

* `AssetPlan` precomputes, once per asset, the leave-one-out source table for every target view (`src`, `bary`, `valid` as `[n, K]` arrays), so no ConvexHull is computed during training.
* `RamTier`: a `ProcessPoolExecutor` (spawn context, `--decode_workers 2`, **below-normal priority and single-threaded**) decodes whole assets ahead of time into uint8 / fp16 arrays; LRU bounded by `--ram_budget_gb 8`.
* `ChunkStreamer`: whole assets are the unit, so a target and its sources are always in the same chunk. If the training set fits `--gpu_budget_gb` (3.0) it is uploaded once and stays **resident**.
  Otherwise there are **two VRAM slots of budget / 2**: the trainer uses one while a background thread decodes (RAM) and uploads (separate CUDA stream) the next group of assets, with a fresh random grouping each pass.
  The trainer swaps after `--chunk_steps` steps (0 = one pass over the chunk) and prints `[data] chunk swap ... waited Xs` (flagging stalls over 1 s).
* `Chunk` keeps `rgb`, `pad`, `nrm` (uint8), `depth` (fp16), `mask` (uint8) per view: **12 bytes per pixel per view**, i.e. 0.75 MiB at 256 px. `gather` is pure index arithmetic on the GPU.
* Cost: batches only mix the assets of the active chunk when the data does not fit.

#### `gpuzstd`: the whole set compressed in VRAM, decoded per step with nvCOMP

```
.gzc (zstd frames) --one sequential read--> VRAM buffer --per step: CPU picks ids, nvCOMP batch-decodes only the needed planes--> batch
```

* Every `(view, channel plane)` is an **independent zstd frame**. A step decodes only what it needs: sources get the padded rgb, normals and the two depth bytes (planes `6,7,8,3,4,5,9,10`),
  targets get rgb, normals and depth (`0,1,2,3,4,5,9,10`); the mask is derived as `depth > 0`. With B = 8 and K = 3 that is 256 frames per step in one nvCOMP batch call.
* Batches are drawn **uniformly from all assets**, not just from one chunk.
* Start-up checks: header vs. current calibration (resolution, `R`, kept view ids; otherwise *"GPU cache is missing or stale, run convert_gpu_cache.py"*), compressed size vs. `--gpu_budget_gb`,
  and a **bit-exactness self-test** of the first view against the CPU `zstandard` decoder.
* `gpu_zstd_data.py` probes four ways of building nvCOMP batches because the Python API differs between nvCOMP 5.x and 6.x. Requirements: `zstandard`, `nvidia-nvcomp-cu12==6.0.0.12`.
* Validation assets still come from the PNGs.

#### `loader`: the old per-step DataLoader path

`ImpostorDataset` + `torch.utils.data.DataLoader` (`--num_workers 2`, each worker caching decoded views in RAM, about 1.4 GB per 30 assets at 256 px). Kept as a reference and for debugging; it recomputes the
`ConvexHull` view selection inside `__getitem__`, so it is the slowest path.

### 4.6 The `.gzc` container (`gzc_format.py`)

```
bytes 0-3    b"GZC1"
bytes 4-7    header length H (uint32 little endian)
bytes 8..    UTF-8 JSON header, zero-padded to a multiple of 64
data region  independent zstd frames, one per (view, plane), each starting at a multiple of 64 bytes
header       version, asset, res, R, n, ch (=11), align (=64), level, view_ids, offsets[view][plane], sizes[view][plane], data_len, fingerprint
```

Planes (uint8, `H x W` each): `0-2` rgb, `3-5` normals, `6-8` padded rgb, `9` depth low byte, `10` depth high byte (fp16 of `depth / R`, little endian; the high byte is smooth and compresses well).
Every frame stores its content size so nvCOMP can decode it as a raw zstd stream. `fingerprint` = `[file count, total bytes, newest mtime_ns]` of the asset folder (cheap staleness check).
The `.gzc` holds **no poses**: the loaders read `view_XX_pose.json` from `--data_root` and the calibration JSON from `calib_cache`.

### 4.7 Building and refreshing the cache

```powershell
python convert_gpu_cache.py --data_root D:\project\assets2 --out_dir D:\project\runs\impostor --cache_dir D:\project\gpu_cache
python convert_gpu_cache.py ... --only_missing          # redo only new / changed assets
```

* Runs on **Windows or WSL**, needs no GPU and no nvCOMP (only `zstandard`). Workers are spawned at low priority (`--workers 4`, `--nice 10`).
* Reuses `Asset` and `decode_view`, so the cache is exactly what the PNG path produces. Each asset is **self-checked**: pack / unpack round trip against `decode_view` for every plane, then the written file is re-opened and two random views are decompressed from their file offsets and compared.
* `R` comes from `<out_dir>/calib_cache`, so pass the same `--out_dir` as training (or copy that folder). **Re-run after any recalibration or re-render.**
* WSL can read the cache straight from the Windows drive: `--cache_dir /mnt/d/project/gpu_cache`.

### 4.8 Memory arithmetic

| Quantity | Formula | At 256 px |
|---|---|---|
| Uncompressed per view in a `gpu` chunk | `12 * res^2` bytes | 0.75 MiB |
| Per ~118-view asset (`asset17` has 118 kept views) | `118 * 0.75 MiB` | about 88 MiB |
| 57 training assets at ~118 views each (an estimate; per-asset counts vary) | | about 4.9 GiB, above `--gpu_budget_gb 3.0`: `--data_mode gpu` would stream chunks, `gpuzstd` keeps the compressed set resident |
| `gpuzstd` | compressed size of the `.gzc` files (printed by the converter: size, ratio, per-asset average, extrapolation to 500 assets) | |

The actual number of kept views per asset is whatever the calibration keeps (pole views are dropped), so use the `[data] ... GiB` line printed at start-up.

### 4.9 How the Rust runtime reads the same data

`impostor_trt/src/asset.rs` reads the `.gzc`, decodes **all zstd frames in parallel on the CPU** (one thread per slice of views, `zstd` crate) into a host buffer `u8 [n][11][H][W]`, uploads it once, and a GPU kernel
(`k_prep_views`) derives world-space normals and fp16 depth. Poses come from `--data-root`, normal space and `half_ext` from `--calib-dir`. It also measures the object's extent (`Bounds`: z range, horizontal radius, bounding-sphere radius,
robust quantiles) for scene mode. Loading `asset17` (118 views) took 446 ms in the benchmark in 12.6 (synchronous decode).

### 4.10 History: the Blosc2 cache and the benchmarks

`impostor_cache.py` still holds the byte-plane packing (`pack_views`, `unpack_numpy`, `unpack_torch`) that the `.gzc` converter uses. Its Blosc2 `.b2nd` writer/reader and `bench_cache.py` come from the earlier
design round; `bench_gpu_decode.py` is the feasibility test of "keep the compressed set on the GPU and decode with nvCOMP" that led to `gpuzstd`. They are not needed for training. `blosc2==4.14.1` (Python >= 3.11) is still listed in `requirements.txt`.

---

## 5. The three model architectures

### 5.0 How to read them

| | Model 1: Impostor | Model 2: Texture + Geometry | Model 3: **Signature** (primary) |
|---|---|---|---|
| Script | `train_neural_impostor.py` | `train_neural_texture_geometry.py` | `train_neural_texture_geometry_signature.py` |
| Class | `ImpostorNet` | `TextureGeometryNet` | `Compositor` |
| Input | warp tensors (3.5) | the same warp tensors | **only** the K source images (+ mask) and a 16-d target viewpoint |
| Geometry knowledge | explicit (depth reprojection) | explicit | **learned** (through the signature) |
| Information path from sources to output | per-pixel warped colours, normals, depth | warped features + skip connections + a conditioning signature | **only** the 512-d signature |
| Output depth | warp depth + small residual | warp depth + small residual | decoded |
| Parameters (default flags; printed by `--mode bench`) | 0.42 M | 0.92 M | 49.77 M |
| Multires / tight crop | yes | yes | no (fixed output resolution) |
| Exportable to the Rust/TensorRT runtime | yes (`impostor`) | yes (`texgeo`) | yes (`signature`, decode half only; no scene mode) |
| Role | strong geometry-guided baseline | warp baseline plus a signature-conditioned decoder split | **the research direction (work in progress)** |

The repository is organised as an ablation ladder: *non-learned warp blend* (reported as a baseline in every validation) -> **Model 1** (learned blending) -> **Model 2** (adds an asset code and separate
texture / geometry decoders) -> **Model 3** (removes the warp: the asset code is all there is). The parameter counts above are the ones the scripts print (`--mode bench`): Model 1 0.42 M; Model 2 0.92 M (encoder 0.35 M, view + conditioning 0.15 M, texture 0.21 M, geometry 0.21 M);
Model 3 49.77 M (encoder 9.23 M, texture 19.97 M, geometry 20.12 M, upscaler 0.45 M). They match the hand-derived figures in 5.1 to 5.3.

All three share `Block = Conv3x3 -> GroupNorm -> SiLU` (models 1 and 2, `_gn(c) = max(1, min(8, c // 4))` groups) or InstanceNorm blocks (model 3), AdamW, bf16 autocast, EMA weights and the same loss.

### 5.1 Model 1: `ImpostorNet`

*"Warp the neighbours into the target camera, then let a small network decide how to blend them and what to paint where the warp has holes."*

```
feats [B,K,13,H,W] ──shared per-view encoder (Block 13->16, Block 16->16)──► f [B,K,16,H,W]
                                                     masked mean + masked max over K  (32 ch)  ──┐
glob  [B,5,H,W] ─────────────────────────────────────────────────────────────────────  concat ───┴─► in0 Block(37->32)   x0 (H)
x0 ► d1 [Block(32->48, stride 2), Block(48->48)]  x1 (H/2)
   ► d2 [Block(48->64, stride 2), Block(64->64)]  x2 (H/4)
   ► d3 [Block(64->96, stride 2), Block(96->96)]  x3 (H/8)
u2 = Block(cat(up(x3), x2) 160->64)   u1 = Block(cat(up(y2), x1) 112->48)   u0 = Block(cat(up(y1), x0) 80->32)  = g (H)
   (up = bilinear interpolation to the size of the skip tensor, so any H, W works)
```

Heads (all 1x1 convolutions on `g`, the first four zero-initialised so **step 0 equals the warp blend**):

| Head | Output | Used as |
|---|---|---|
| `h_view` on `cat(f_k, g)` | per-view blend logit | `lk + 4.0 * (vis - 1)`, invalid views set to `-1e4`, **softmax over K views + 1 hole slot (fp32)** |
| `h_hole`, `h_hole_rgb`, `h_hole_nrm` | hole-slot weight, hole colour, hole normal | the learned fill where no source sees the surface |
| `h_rgb`, `h_nrm` | residuals | `0.2 * tanh(...)` on colour, `0.3 * tanh(...)` on normal |
| `h_alpha` | alpha logit residual | `alpha_logit = h_alpha(g) + 3 * (mask_cue - 0.5)`; `mask_cue` = masked mean of the warped masks |
| `h_depth` | depth residual | `depth = d_base + 0.3 * tanh(...)`; `d_base = d0` where valid, else 2.5 |

`rgb = sum_k w_k * wrgb_k + w_hole * hole_rgb + 0.2 tanh(h_rgb)`, same for normals (then L2-normalised). `base_ch = 32` is the only size knob (`--base_ch`).
The exporter fixes the TensorRT-hostile last decoder conv (10.5).

### 5.2 Model 2: `TextureGeometryNet`

*"Same warp inputs, but split the decoder in two (texture, geometry) and condition both on a learned asset code and the target view direction."*

```
encoder (AssetEncoder, same trunk as Model 1)  ──►  per-view features f, skips (x0,x1,x2,x3), and the SIGNATURE:
      signature = LayerNorm(Linear(2*96 -> 512)(cat(avgpool(x3), maxpool(x3))))
view embedding = MLP(27 -> 64 -> 64) of Fourier features of the target view direction  [d, sin(d*f), cos(d*f)], f = 2^i * pi, i < --view_freqs (4)
      direction = normalised MEAN of the world-ray channels of `glob` (= the camera forward vector, so no extra input is needed)
z = cat(signature 512, view embedding 64)
cond_tex = SiLU(Linear(576 -> 128)(z))          cond_geo = SiLU(Linear(576 -> 128)(z))        (one conditioning vector per decoder)

Module A  TextureDecoder   : UpDecoder(skips, cond_tex) -> g -> blend heads -> rgb, alpha_logit
Module B  GeometryEngine   : UpDecoder(skips, cond_geo) -> g -> blend heads -> nrm,  depth
UpDecoder: three FiLMBlocks (nearest upsample -> Conv3x3 -> GroupNorm -> FiLM -> SiLU) with skip connections, FiLM at EVERY stage
FiLM(cond): MLP(cond_dim -> 64 -> 2*C) giving (scale, shift): out = x * (1 + scale) + shift, zero-initialised, so it starts as the identity
```

Blend formulation, zero-initialised residual heads, mask cue and depth base are exactly Model 1's, split across the two decoders (the texture decoder owns rgb + alpha, the geometry decoder owns normal + depth).
Defaults: `--signature_dim 512 --cond_dim 128 --view_freqs 4 --base_ch 32`. Approximate size: encoder 0.35 M, view embedding + conditioning 0.15 M, texture 0.21 M, geometry 0.21 M.

**Important distinction.** The "signature" of this model is a *conditioning vector*, not a bottleneck: the decoders still see the full-resolution warp features and the skip pyramid. It adds a global, asset-level and view-level
modulation on top of the warp. That is why it is a warp model, and why the **signature-only** model (5.3) is a different experiment even though both use the word "signature".

### 5.3 Model 3 (primary): the signature `Compositor`

> **Work in progress.** The architecture and scripts below are implemented and pass their selftest design, but the model is still being trained and evaluated. Its decode-only runtime path (baked signatures, ONNX/TensorRT export) exists (6.6); scene mode and the parity and timing checks are not done.

*"Compress the asset into a fixed-size code with an encoder, then decode any view from the code and the target camera alone."*

This is the architecture of the original "Project Unrasterize" script (`..._legacy.py`) running on the shared data pipeline. Module and layer shapes and the **state-dict key names are identical to the legacy `Compositor`**.

```
 K source views, each composited on the background (rgb * mask + bg * (1 - mask))   [B,K,3,H,W]
        │  AssetEncoder, applied to every view independently
        │    stem  Conv7x7 s2 (3->64) + InstanceNorm + LeakyReLU(0.2)
        │    down  [Conv4x4 s2 (64->128)  + IN + LReLU + ResidualBlock(128)]
        │          [Conv4x4 s2 (128->256) + IN + LReLU + ResidualBlock(256)]
        │          [Conv4x4 s2 (256->512) + IN + LReLU + ResidualBlock(512)]     (16x total downsampling, so --resolution >= 32)
        │    global average pool -> Linear(512 -> signature_dim)                  per-view signature  [B,K,512]
        ▼
   masked MEAN over the valid views  ───►  ONE per-asset SIGNATURE [B,512]       (this is what bake_signature stores)
        │
        │       target viewpoint [B,16]  =  view_vector(tgt_pos, tgt_rot)
        │           [direction(3), camera x(3), camera y(3), camera z(3), sin/cos elevation(2), sin/cos azimuth(2)]
        ▼
   ┌─ Module A  TextureDecoder      : Linear(512 -> 512*8*8) -> 8x8 seed -> 3 x FiLMUpBlock -> Conv3x3 -> rgb (sigmoid) + alpha logit
   ├─ Module B  UNetGeometryEngine  : same seed + up-path -> 2 x ResidualBlock -> depth (Conv3x3) + normal (Conv3x3 -> tanh -> normalise)
   └─ Module C  EdgeAwarePixelShuffleUpscaler : cat(rgb_lo, depth_lo) + Sobel edge map -> residual stem -> PixelShuffle stages (x2 each, each followed by a fixed 3x3 box blur)
                                                -> rgb (sigmoid) + depth        (alpha and normals are bilinearly upsampled instead)
FiLMUpBlock = nearest upsample x2 -> Conv3x3 -> InstanceNorm -> FiLM(viewpoint) -> LeakyReLU -> ResidualBlock
```

Key design facts:

* **No warp feature and no skip connection from the source images reaches the decoders.** The only carrier of asset information is the signature (`[B,512]`); the only other input is the 16-d target viewpoint (FiLM at every up-block).
* **Resolution plan**: the decoders generate at `--low_res` (default `resolution // 4` = 64 px at 256 px) and Module C upscales by `resolution / low_res` (a power of two). `--low_res 256` makes Module C a refinement stage with no upsampling (sharper silhouettes, more compute).
  `low_res` must be `8 * 2^n`.
* **Initialisation**: `to_depth.bias = 2.5` (the camera distance in R units) and the upscaler's depth bias starts at 2.5, so depth begins at the camera distance.
* **Geometry conditioning**: the legacy geometry engine was FiLM-conditioned on a 32-d lighting vector. The shared data carries no lighting (and depth / normals depend on the camera, not the light), so the geometry engine uses the same 16-d viewpoint (`lighting_dim = 16`).
* **Anti-memorisation by design**: a fixed-size asset code. Whether this is *enough* to generalise is the open question of section 6.
* **Cheap runtime path by design**: `Compositor.encode(img, vv)` returns the pooled signature and the per-view ones; `Compositor.decode(signature, view)` produces the G-buffer from a signature alone. Encode once per asset, decode per view. `--mode bake` stores one signature per asset.
* **Approximate size**: encoder 9.2 M, texture decoder 20.0 M, geometry engine 20.1 M, upscaler 0.45 M. The two `Linear(512 -> 32768)` seed layers dominate the decoders.

### 5.4 Side by side

| Aspect | Impostor | Texture + Geometry | Signature |
|---|---|---|---|
| Encoder | shared per-view conv encoder, mean/max pooled over views, U-Net trunk | same trunk plus pooled signature | ResNet-style down-stack, **per-view** signatures pooled by masked mean |
| Decoder | one U-Net decoder, bilinear upsampling | two U-Net decoders, nearest upsampling, FiLM at every stage | two **seed-and-upsample** decoders (8x8 -> low_res), FiLM at every stage |
| Normalisation | GroupNorm | GroupNorm (+ LayerNorm on the signature) | InstanceNorm |
| Conditioning | none beyond warp features (`ang`, `cos_t`, ray channels) | signature + Fourier view embedding | 16-d viewpoint vector |
| Alpha | `h_alpha + 3 * (mask_cue - 0.5)` | same (texture decoder) | decoded at low-res, bilinearly upsampled |
| Normals | blend of warped normals + residual | same (geometry decoder) | decoded at low-res, bilinearly upsampled, normalised |
| Depth | warp `d0` + residual | same (geometry decoder) | decoded and refined by the upscaler |
| Extra loss terms | none | none | `w_material` x cross-view signature consistency; monitor `sig_div` |
| Multires | yes | yes | no |
| `--cuda_graph` | yes | yes | yes (the graph is just encoder + decoders + loss, no warp) |

### 5.5 Losses and metrics (shared, `compute_losses`)

```
comp   = alpha * rgb + (1 - alpha) * bg
L_comp   = mean |comp - gt|                                 (w_comp   0.5)
L_fg     = masked mean |rgb - gt| over the foreground       (w_fg     1.0)
L_alpha  = BCE(alpha_logit, mask; weight 1 + edge_w * edge) + Dice     (w_alpha  1.0; edge = 5x5 band around the silhouette, edge_w 4.0)
L_depth  = masked L1 on depth (R units)                     (w_depth  0.2)
L_normal = masked (1 - cos) + 0.5 * masked L1               (w_normal 0.2)
L_grad   = L1 of the image gradients of comp vs gt          (w_grad   0.1)
L_lpips  = LPIPS(alex)(comp, gt)  (optional; silently disabled if `lpips` is missing)   (w_lpips 0.05)
Model 3 only:  L_material = variance of the K per-view signatures across the valid views, mean over batch and dims   (w_material 1.0)
```

**Validation** (EMA weights, every `--val_every` steps, `--val_batches` batches) reports: `psnr` (full composited image), `psnr_fg` (foreground only, the **selection metric** for `ckpt_best`), `iou` (alpha > 0.5 vs mask),
`depth_l1` (R units), `normal_deg` (mean angular error), and two **non-learned baselines** computed from the warp: `base_nearest_*` (the nearest source image, un-warped) and `base_blend_*` (barycentric
visibility-weighted warp blend, plus its coverage `base_blend_iou`). A learned model that does not beat these is not learning anything useful. A montage (`samples/stepNNNNNN.png`: ground truth, prediction, nearest, blend,
predicted normals, ground-truth normals) is written at each validation. `--multires` runs also report a tight-crop validation at the resolution closest to 128 px.

### 5.6 The training loop (identical in all three scripts)

| Item | Behaviour |
|---|---|
| Optimiser | AdamW, betas (0.9, 0.99), `--wd 1e-4`, `--lr 2e-4`, fused on CUDA |
| Schedule | linear warm-up over `--warmup 500` steps, then cosine to 2% of the base rate over `--steps` (default 40,000) |
| Precision | bf16 autocast; the network returns fp32 outputs (blend weights are softmaxed in fp32) |
| Batch | `--batch_size 8`, `--accum 1` |
| EMA | `--ema 0.999`, one fused `torch._foreach_lerp_` per step. **Validation, export and the viewers use the EMA weights** |
| Gradient safety | clip to `--clip 1.0`; a non-finite norm **skips the optimiser step** and prints `[error]` (read through a blocking CUDA event, so the trainer thread sleeps instead of spinning at 100%) |
| Checkpoint | `dict(model, ema, opt, step, best, args)`; stored every `--save_every`, at every new best validation `psnr_fg`, and on exit/pause |
| Pause / resume | `/pause` (controller) or `kill -USR1 <pid>` (standalone) finishes the step, stores a checkpoint and exits 0; `--resume` continues from the newest checkpoint, `--resume_from X.pt` from a file |
| Thermal control (laptop) | `--step_sleep_ms` (clamped to `--max_sleep_frac` = 30% of the median step), low-priority decode workers, `--cpu_threads 2`, `--cuda_graph` |
| `--cuda_graph` | captures the step as **two graphs** (forward + backward + clip + finite flag; then AdamW + EMA) with one host sync between them. Needs `--accum 1 --k_max 3 --view_dropout 0`, no `--compile`, no `--multires`, `--data_mode gpu/gpuzstd`. Falls back to the eager loop if capture fails. Compare the first 200 steps' loss with and without it before trusting a long run |
| `--compile` | `torch.compile` the network (needs Triton) |

**Controller integration.** Training reports to the companion `training_controller` (a REPL with dashboards, SQLite log and checkpoint management) when it can be imported; otherwise `StandaloneTC` writes `metrics.jsonl` and
`ckpt_last.pt` / `ckpt_best.pt` to `--out_dir` (normal under WSL2). Log columns: `train_step, loss, comp, fg, alpha, depth, normal, grad, lpips, lr, img_per_s, vram_gb, val_psnr_fg, val_psnr, val_iou, val_depth_l1, val_normal_deg, val_blend_psnr_fg`
(Model 3 appends `material, sig_div`). Dashboard widgets: loss, val_psnr_fg, val_normal_deg (curves), val_iou (graph), lr, img_per_s, vram_gb (boxes).

```
/add_scripts sig D:\project\train_neural_texture_geometry_signature.py
/open_script sig
/add_config quick --steps 2000 --val_every 500 --save_every 500
/run_script quick          /dashboard training      /panel train      /panel val      /pause      /resume
/export_checkpoint best D:\project\runs\texture_geometry_signature
```

### 5.7 Command-line reference

The flags below are common to all three scripts unless a column says otherwise.

| Group | Flags (defaults) |
|---|---|
| Mode | `--mode train / validate / bench / selftest` (Model 3 also `bake`) |
| Paths | `--data_root` (`D:\project\renders`, **override with `D:\project\assets2`**), `--out_dir`, `--calib_dir` (models 2, 3), `--cache_dir` (for `gpuzstd`) |
| Camera | `--resolution 256`, `--fov_deg` (54.8 deg) |
| Sampling | `--k_max 3 / 6`, `--p_extra 0.5`, `--view_dropout 0.0`, `--vis_tol 0.04` |
| Optimisation | `--batch_size 8 --accum 1 --steps 40000 --lr 2e-4 --warmup 500 --wd 1e-4 --ema 0.999 --clip 1.0 --seed 0` |
| Data | `--data_mode gpu / loader / gpuzstd`, `--gpu_budget_gb 3.0`, `--ram_budget_gb 8.0`, `--decode_workers 2`, `--chunk_steps 0`, `--num_workers 2` |
| Speed / thermal | `--cuda_graph`, `--compile`, `--no_amp`, `--step_sleep_ms 0`, `--max_sleep_frac 0.30`, `--cpu_threads 2` |
| Multires (1, 2) | `--multires --res_set 64,96,128,192,256 --p_loose 0.3` |
| Loss weights | `--w_comp 0.5 --w_fg 1.0 --w_alpha 1.0 --w_depth 0.2 --w_normal 0.2 --w_grad 0.1 --w_lpips 0.05 --edge_w 4.0 --bg 1 1 1`; Model 3: `--w_material 1.0` |
| Validation | `--val_assets 3 --val_stride 5 --val_every 1000 --val_batches 40 --save_every 1000 --log_every 50` |
| Asset filtering | `--no_filter --recalibrate --pose_resid_max 0.05 --reproj_err_max 0.05 --min_views 20` |
| Model 1 | `--base_ch 32` |
| Model 2 | `--base_ch 32 --signature_dim 512 --cond_dim 128 --view_freqs 4` |
| Model 3 | `--signature_dim 512 --low_res 0 (= resolution // 4) --decoder_ch 512`; bake: `--checkpoint X.pt --bake_batch 16` |

### 5.8 Modes: selftest, validate, bench, bake

* **`--mode selftest`** needs no data. All three check that the synthetic-sphere warp is geometrically correct (PSNR of the covered foreground above 25 dB, splat depth L1 below 0.05 R, coverage above 0.8) and that the model overfits a fixed batch in 60 steps.
  Model 1 also verifies that the multires camera reproduces the legacy warp. Model 2 checks the output contract, that the view embedding reads the camera forward vector (cosine above 0.99) and a tight crop at half resolution.
  Model 3 checks that the **signature is a per-asset code** (invariant to view order, blind to invalid views, `decode(baked signature)` equals `forward`) and that the output actually **depends on the target viewpoint** (the FiLM layers are live).
  Run it after every change to a model or to the shared code.
* **`--mode validate`**: calibration audit (3.4).
* **`--mode bench`**: peak VRAM, train step time with a per-phase breakdown (warp / forward / loss / backward / optim), batch-1 inference latency. Model 3 reports encode-once and decode-per-view latency separately.
* **`--mode bake --checkpoint X.pt`** (Model 3): loads the EMA weights, rebuilds the architecture from the checkpoint's stored `signature_dim, low_res, decoder_ch, resolution`, encodes **all kept views** of every usable asset and writes
  `<out_dir>/asset_signatures.pt` with `signatures[name] -> [512]`, `n_views`, `step`, `args`.

### 5.9 The legacy script and its leftovers

`train_neural_texture_geometry_legacy.py` is the original single-file "Experiment-Zero" implementation (TPU/XLA code, epochs, CSV logs, seven-point and lighting losses, contrastive loss, a 1024 px upscaler). Its FIX LOG documents why
FiLM at every stage, nearest-upsample + conv (no `ConvTranspose2d`) and a fixed anti-alias blur after PixelShuffle exist: the earlier version produced ghosted, averaged objects, a dotted texture and position-correlated background blobs.
Model 3 keeps those fixes. `runs/poc/` and `poc_signature.pt` come from it.

`render_rotation.py` (rotating-object demo from a baked signature) and `diagnose_render.py` (stage-by-stage value statistics) were written for that script and expect its `Compositor`, `TrainConfig`, `forward_from_signature`, `load_base_views`.
`diagnose_render.py` imports `TrainConfig` from `train_neural_texture_geometry`, which now holds the Model 2 code, so **both tools no longer run as-is**. Pointing their imports at the legacy file, or porting them to `Compositor.decode`, would revive them.

---

## 6. Primary research direction: the asset signature

> **Work in progress.** Training is under development and the runtime path is decode-only (6.6). This section describes the design and the plan, not results.

### 6.1 The idea

Instead of keeping a mesh, textures and a renderer, keep **one fixed-size vector per asset** (the signature, 512 numbers) and a shared decoder that turns *(signature, camera)* into a G-buffer.
The runtime path described in the code docstrings is *"encode once at first visibility, cache the signature, then decode per view at near-zero cost"*: the encoder is never called again after baking.
If it works, the asset-specific storage is a few KB instead of a mesh plus textures, and decode cost is independent of the asset's geometric complexity.

The warp-based models (1, 2) solve a different, easier problem: **view interpolation with explicit geometry**. They need the source images and depth at run time. They are the yardstick: how much of the quality is "free" from the warp,
and how much must the signature model learn on its own?

### 6.2 What is implemented

* The architecture (5.3), trained on the same data, losses, split and metrics as models 1 and 2, so numbers are directly comparable.
* A **material-consistency loss**: the K per-view signatures of one asset must agree, so the signature describes the asset and not the view it was computed from.
* A **collapse monitor**, `sig_div`: the standard deviation of the pooled signature across the batch. It logging near zero (the script prints an `[error]` below `1e-3`) means the signature carries no asset information.
* `encode` / `decode` split and `--mode bake`, mirroring the intended runtime path.
* Validation against the non-learned baselines on **held-out assets** (the encoder never saw them).
* `selftest` properties that guard the design (permutation invariance, invalid-view blindness, signature-only decoding, viewpoint dependence).

### 6.3 Evaluation protocol (what to compare)

For the same split and seed, report for each model: `val_psnr_fg`, `val_psnr`, `val_iou`, `val_depth_l1`, `val_normal_deg`, and the two baselines. The most informative questions, from cheapest to most expensive:

1. Does Model 3 beat `base_nearest` and `base_blend` on the **held-out** assets, or only on training assets? (The train / val gap is the generalisation test.)
2. How far is Model 3 from Model 1 / 2, per metric? Normals and depth are likely harder for a signature-only model than colour.
3. Does `sig_div` stay healthy while `material` decreases?
4. Qualitative: orbit a held-out asset (`test_neural_impostor.py`-style montage), look for ghosting, texture averaging, silhouette softness.

### 6.4 Things to know before drawing conclusions (observations from the code, not results)

* **Few validation assets.** The current split holds out three assets (`asset17`, `asset21`, `asset28`); generalisation estimates will be noisy. Consider cross-validation over several seeds / splits.
* **Capacity versus data.** The two decoders hold about 40 M parameters; training uses 57 assets. A bottleneck of 512 numbers does not by itself rule out memorisation: the decoder weights can learn asset identity from the signature's few
  informative directions. The held-out gap, not the bottleneck width, is the evidence.
* **Train / inference signature mismatch.** In training the pooled signature averages the **3 (or 6) views that bracket the target**. `--mode bake` averages **all** kept views of the asset. These are different distributions of the same quantity; bake-then-decode results should be checked against encode-then-decode on neighbouring views.
* **Distance is not in the viewpoint vector.** `view_vector` normalises the camera position, so the dolly distance is invisible to the model (training always uses 2.5 R). A runtime would need to zoom the sprite instead of moving the camera.
* **Normals are low-resolution.** Alpha and normals come out of the low-res decoders (64 px by default) and are only bilinearly upsampled; only colour and depth pass through Module C.
* **No multires and no tight crop.** The decoder generates one fixed resolution, so the runtime's per-object level of detail (10.7) does not apply to this model.
* **Material loss can over-smooth.** In the legacy FIX LOG, a consistency loss combined with weak view conditioning produced one "average object" instead of angle-specific detail. FiLM at every stage was the fix; `--w_material` is the knob if `sig_div` falls.

### 6.5 Experiments worth running (suggestions, not done yet)

* Ablate `--w_material` (0, 0.1, 1, 10) and `--signature_dim` (64 ... 1024); watch `sig_div`, the val gap and baked-versus-encoded consistency.
* `--low_res 256` (no upsampling) versus the default 64 px decoders + Module C.
* K = 6 sources at training time (`--k_max 6`) or `--view_dropout` to make the signature robust to fewer views.
* Signature swap and interpolation test: decode asset A's signature with asset B's cameras, and blend two signatures. A meaningful code should degrade gracefully.
* Per-asset overfit as an upper bound: train Model 3 on one asset (or a few) and see what the architecture can reach when memorisation is allowed.
* Multi-seed runs of all three models on the same splits so differences are larger than seed noise.

### 6.6 Runtime path for the signature model (implemented, decode only; no scene mode)

The Rust runtime has a third architecture, `signature`, that runs only the **decode** half of `Compositor`. The encoder stays in PyTorch and runs once per asset (`--mode bake`). The engine's I/O contract is much simpler than the warp models': `signature [1,D]` + `view [1,16]` -> `rgb, nrm, alpha_logit, depth`, with no warp stage. Details: `impostor_trt/SIGNATURE_MODEL.md`. What exists:
* `tools/archs.py` recognises the checkpoint from its weights alone (`detect_arch` returns `signature`) and `tools/export_onnx.py` exports the decoder to ONNX. The export also writes `<n>.meta.json` and `<n>.signatures.json` (one baked signature per asset). Signatures are looked up in `--signatures`, then `<ckpt>.signatures.json`, then `asset_signatures.pt`; a file baked at a different training step than the checkpoint is rejected, and if none fits the export bakes them itself (needs the renders; slow once). Raw weights are refused because signatures are baked from the EMA weights.
* `kernels.cu` has `k_view_vec`, which computes the 16-d viewpoint vector on the GPU. Per frame the pipeline runs only that kernel and the network; compose, the CUDA graph and the viewer are shared with the warp models.
* The GUI detects the checkpoint as "Asset Signature" and builds and runs it like the others. A fp16 TensorRT engine (256 px, 78.5 MB, 29 s build) has been built from `models/s_s70k_a60_r1.pt`.

**Limits** (from `SIGNATURE_MODEL.md`): scene mode is not available (refused in the UI; it would need a per-object signature binding and a sprite camera pinned to the model's fixed 2.5 R, which was not validated). The view vector uses the camera direction only, so dolly distance has no effect. Fixed resolution, no multires or dynamic shapes, and K is meaningless. Only baked assets are reachable, and "hold out" cannot apply because the baked signature averages all views of the asset, including the one shown. **Not yet done:** a `check` parity run against PyTorch for this model and runtime timings (12.6).

---

## 6b. Engineering direction: refinement stages (M4 and M5)

> **Design only.** Nothing in this section is implemented, trained or measured. Every cost figure is an estimate from numbers elsewhere in this README and is marked as such. The names M4 and M5 continue the numbering of the models but these are **not** view-synthesis models: they refine the output of Model 1 and cannot render an object by themselves.

### 6b.1 Why this exists

Model 1 renders a sprite at up to 256 px, the resolution of its source views. When an object needs more screen pixels than that, scene mode magnifies the sprite with plain bilinear filtering (9.3.1), and nearby objects look soft. The DLSS path (`sr_plan.rs`) was started to cover this case but only upscales what Model 1 drew and is not wired in. M4 and M5 are the project-native answer: **keep Model 1 as the renderer and add cheap, deferrable passes that sharpen it.**

| | Research direction: Model 3 (signature) | Engineering direction: M4 + M5 (refinement) |
|---|---|---|
| Question | can one 512-number code replace the source views? | how does the working warp model reach crisp, detailed objects at screen sizes above 256 px? |
| Builds on | the shared data pipeline, no warp | Model 1 and the scene renderer (sprite cache, pass budget, LOD) |
| Status | training in progress, validates below the baselines (12.2) | design only |
| Risk | the idea may not generalise (6.4) | cost and temporal stability (6b.7), not whether the idea works |
| Model 1 changes | none | none (Model 1 stays the first pass, unchanged) |

The two directions are independent. M4 only needs an output G-buffer, so it could also follow Model 3 later; M5 needs source views and therefore only applies to warp-based models (1 and 2).

### 6b.2 The pipeline and its priority order

```
Model 1  (always first)   render the sprite at the LOD resolution, up to the 256 px cap           [exists]
M4       (after all M1)   crisp edges: refine alpha and depth at the sprite's resolution           [planned]
M5       (after M4)       add real RGB detail in stages: 256 -> 512, then 512 -> 1024              [planned]
```

* Priority is strict by class: every Model 1 pass the frame needs is issued before any M4 pass, and every M4 pass before any M5 pass. **Within a class, objects are ordered by distance and screen size**, using the ranking and the pass budget that scene mode already has (9.3.1).
* An object only goes as far down the chain as it needs. An object that fits in 256 px or less gets Model 1 (plus M4). An object that needs 400 px gets M5 stage 1 (to 512) and stops. Only objects that need more than 512 px get stage 2.
* Under load, Model 1 keeps drawing every object and detail arrives late, which is how scene mode already degrades.
* M5 takes **Model 1's output** as its input, not M4's, so the two can be trained independently. M4's result is the fallback for objects that receive no M5 budget.

### 6b.3 What stays untouched

The warp, the network, the export path and the orbit viewer's CUDA graph are unchanged. M4 and M5 are new passes in scene mode only. The sprite slot already stores rgb 3 + normal 3 + alpha 1 + depth 1 (fp16, 9.3.1), which is the layout the refiners need.

### 6b.4 M4: the edge refiner

*"Make silhouettes and depth discontinuities crisp, cheaply, at the resolution Model 1 drew."*

* **Input:** Model 1's alpha, depth and normals at the object's LOD resolution. **Output:** refined alpha and depth (rgb and normals are left alone).
* **Resolution-agnostic:** fully convolutional, trained on crops from 64 to 256 px so it works at any LOD step. Far objects are the main users, which is why its priority follows distance.
* **Targets:** alpha and depth ground truth only. For edges at or below 256 px the existing 256 px data is enough: Blender's alpha is already anti-aliased at 256 and box-downsampling it covers the lower LODs. For **edges above 256 px** (a sprite magnified beyond the cap) the 1024 px renders are needed, box-downsampled to the working resolution (mask as 8-bit coverage, depth as fp16 without averaging across the `1e10` background, about 3 MiB raw per view). The views must share poses and calibrated `R` with the 256 px sources Model 1 runs on. M4 is local and patch-based, so a few tens of views per asset should be enough (estimate).
* **Start without learning.** A non-learned baseline (a steeper alpha sigmoid plus a depth- and normal-guided filter at composite time) may already be enough and costs almost nothing. The learned M4 has to beat it.
* **Kept separate from Model 1 on purpose.** Fusing M4 into Model 1's ONNX graph is possible without retraining Model 1, but then it runs on every Model 1 pass and cannot be deferred, which breaks the priority rule above.

### 6b.5 M5: the RGB detail refiner

*"Add the detail Model 1 cannot see, using real high-resolution sources, without redrawing the object."*

M5 is deliberately **not a high-resolution Model 1**. It never re-renders geometry or colour from scratch; it adds a detail layer on top of what Model 1 already drew.

* **RGB only.** Alpha, normals and depth stay with Model 1 and M4. The result is `up(M1 rgb) + detail`.
* **Detail comes from real sources.** The 1024 px source views are stored as a Laplacian pyramid. Stage 1 adds the 256-to-512 band and stage 2 the 512-to-1024 band. An output pixel is found by backward sampling the bands of the 3 bracketing source views through Model 1's depth, i.e. only the backward-sample half of the existing warp (no forward splat, no hole closing).
* **The network predicts gates, not pixels:** which source's band to trust (visibility, the angle between normal and view, depth discontinuities), how much detail to apply, and optionally a small sub-pixel offset that corrects depth misalignment. The sampling and blending run in a CUDA kernel, so the network can run at the stage's working resolution while the output is larger.
* **Hard consistency.** The detail is projected to have no low frequencies, `d' = d - up(down(d))`, so downsampling the output reproduces Model 1's rgb exactly. M5 cannot recolour the object, and a finished stage cannot visibly change what Model 1 drew.
* **Zero-initialised heads**, like Model 1: at step 0 the output is the plain detail transfer. M5 can only improve on it.
* **Skip flat regions.** Per-tile band energy is precomputed per source; tiles with no detail get no work.

**Depth precision is the limiting factor** (back-of-envelope, not measured). One pixel at 1024 px spans about 0.0025 R (the full frame covers about 2.6 R at the 2.5 R camera distance). Model 1's held-out depth error is 0.0087 R (12.2). Detail will therefore mostly land in the right place, but not always, and it is most at risk at silhouettes and depth discontinuities, where M4's crisp alpha and depth are needed and where M5 should mask itself out.

### 6b.6 Data

* **1024 px re-renders** of the assets, through `blender_render_asset.py --resolution 1024`. Today all 61 assets in `assets2/` are 256 px, and only 30 GLBs remain in `glbs/` (the curator discards meshes after rendering), so the first training set is limited to whatever meshes are available.
* **Mip chain** per view: 1024, 512, 256. Colour is box-filtered, normals are re-normalised, depth must not be averaged across the `1e10` background, and the mask comes from coverage.
* **Stored as bands**, not full views. M5 needs only a signed rgb detail band per view, about 3 MiB raw per 1024 view (instead of the 12 MiB a full 1024 view takes at the 12 bytes per pixel of 4.5), and bands are sparse, so zstd should shrink them well. Visibility uses the 256 px depth that Model 1 already holds.
* **Random access.** The `.gzc` container already stores every (view, plane) as an independent zstd frame with an offset table (4.6), so a near object can fetch only its 3 bracketing views asynchronously. A stage waits for its views instead of stalling the frame.
* **Calibration** has to be re-run on the new renders so that `R` matches (3.4, 4.7).
* **Training pairs:** Model 1's leave-one-out output (the same task as validation) as input, the high-pass of the 1024 ground truth as target. M5 is therefore trained on Model 1's real errors, not on idealised inputs.

### 6b.7 Scene-mode integration and risks

* **Where it plugs in:** the pass ranking and budget in `scene.rs::build_frame`, the pass cost (`pass_weight`) and the sprite slots in `pipeline/scene_gpu.rs`, and the planning logic in `sr_plan.rs` (replacing its DLSS runner). The README describes these; the code has not been changed.
* **Memory:** a 1024 px sprite slot is 16 MiB. Only the few nearest objects need one (the DLSS planner already caps this at 4), so a handful of refined slots is on the order of 100 MiB.
* **Compute (estimate, to be benchmarked):** Model 1 takes 2.25 ms at 256 px (12.6). A network of similar size run directly at 1024 px would cost roughly 16 times that. Running the network at the stage's working resolution, skipping flat tiles and spreading stages over frames are the mitigations.
* **Shimmer and popping.** When Model 1 re-renders a sprite (the camera moved beyond the 0.5 degree reuse tolerance), the refined detail is thrown away and recomputed, and a completed stage can pop in. Detail transferred from real sources is much more view-consistent than invented texture, so this is milder than for a generative upscaler, but it needs a looser reuse tolerance for refined sprites or a re-projection of the previous result, and probably a cross-fade.
* **What M4 and M5 cannot fix:** Model 1's holes, ghosting and depth errors. An artifact that is sharpened is still an artifact, and Model 1's quality is still evidenced by one seed and three held-out assets (12.2).
* **Lighting.** Normals stay at Model 1's resolution, so fine surface detail does not reach the lighting. A normal band could be added later in the same way.
* **Colour assumptions.** Detail transfer assumes colour is mostly view-independent, which fits the shadow-free renders (4.1) but not strong speculars.
* **Storage.** High-resolution bands add per-asset storage, which cuts against the compact-asset goal of the signature direction (6.1).

### 6b.8 Evaluation and order of work

Baselines every stage has to beat, measured on the held-out assets at the target resolution: **(a)** plain bilinear magnification (what scene mode does today), **(b)** Model 1 plus the non-learned edge filter, **(c)** non-learned detail transfer (average the sampled bands, no network), **(d)** for the "not just a high-resolution Model 1" claim, a Model 1 run natively at 1024 px from 1024 px sources, compared on quality and cost. Metrics: `psnr_fg` and LPIPS at 1024, alpha IoU and boundary accuracy, stability when orbiting, GPU ms per pass, VRAM. A selftest in the style of 5.8: with the target view's own bands and perfect depth the stages must reproduce the ground truth, and the downsampled output must equal Model 1's rgb.

1. Benchmark Model 1 scene mode as it is (12.6 is WIP), so the new passes are not tuned on unknown numbers.
2. Re-render a few assets at 1024 px and prototype the non-learned detail transfer: this measures how much of the gain misalignment costs before any training.
3. Add the non-learned M4 baseline and the three-class pass scheduler with stub passes.
4. Train and export M5 stage 1, then stage 2; then the learned M4 if the baseline is not enough. Add the new architectures to `tools/archs.py` and `tools/export_onnx.py` (dynamic shapes) and a runner in the Rust engine.
5. Benchmark each addition against baseline (a).

---

## 7. Setup

### 7.1 Hardware and OS

The project was developed on **Windows 11 with an RTX 5070 Laptop GPU (Blackwell, sm_120, 8 GB)**; training is usually run inside **WSL2** (nvCOMP, CUDA graphs, cooler CPU) and everything else on Windows.
Any NVIDIA GPU with enough VRAM works. **Blackwell (RTX 50-series) needs a PyTorch build with CUDA >= 12.8** and, for the Rust runtime, a CUDA Toolkit >= 12.8. Defaults are sized for 8 GB (`batch 8`, `--gpu_budget_gb 3`).

### 7.2 Python environment

```powershell
python -m venv .venv                      # use a NEW venv on Windows: the existing venv / .venv folders are WSL venvs
.\.venv\Scripts\Activate.ps1
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu128
pip install -r requirements.txt
```

`requirements.txt`: `Pillow, imageio, lpips, numpy, scipy, torch, torchvision, blosc2==4.14.1 (Python >= 3.11), zstandard==0.25.0, nvidia-nvcomp-cu12==6.0.0.12`.

**Environment the benchmarks in 12.5 were measured in:** WSL2, a Linux venv on Python 3.14, PyTorch 2.15.0 with CUDA 13.2 (`torch 2.15.0+cu132`), Triton 3.9, RTX 5070 Laptop GPU (sm_120, 8 GiB).

| Needed for | Packages |
|---|---|
| Any training / validation / viewers | `torch numpy scipy pillow` (the three training scripts import only these; `lpips` is optional, `zstandard` for the cache) |
| `--data_mode gpuzstd` | `zstandard`, `nvidia-nvcomp-cu12` (the version has **four** numbers; the converter does not need nvCOMP) |
| ONNX export for the runtime | torch with CUDA (fp16 export), optionally `onnxruntime` (verifies the ONNX; the **dynamic** export self-check only runs if it is installed) |
| `tools/bisect_trt.py` | `onnx` plus `trtexec` from the TensorRT package |
| `objaverse_curator.py` | see 4.1 |
| Blender | a Blender install; the curator takes `--blender <path>` (for example `D:\3D\blender.exe`) |

### 7.3 Where the data lives (a trap)

The scripts' default `--data_root` is `D:\project\renders`, but the curator writes to **`D:\project\assets2`**, and every document, the converter and the Rust runtime use `assets2`. **Always pass `--data_root D:\project\assets2`.**
Paths such as `D:\x\y` are converted to `/mnt/d/x/y` automatically when a script runs under Linux/WSL. Reading the renders through `/mnt/d` is slow (9p); with `--data_mode gpuzstd` only poses, calibration and validation assets
are read from it, which is why that mode is the recommended WSL path.

### 7.4 Rust runtime prerequisites (Windows)

| Prerequisite | Notes |
|---|---|
| Rust (stable, MSVC target) + Visual Studio Build Tools (C++) | the `cc` crate compiles the C++ TensorRT shim |
| NVIDIA driver | provides `nvcuda.dll`; `cudarc` loads it dynamically |
| CUDA Toolkit **12.8 or newer** (12.9 recommended) | needed for `cuda_runtime_api.h` at build time and `nvrtc64_*.dll` at run time (kernels are compiled at start-up with NVRTC). `CUDA_PATH` is set by the installer |
| TensorRT 10.x zip matching the CUDA major version | developed and tested with TensorRT 10.16.1 with the "CUDA 12.0 to 12.9" package. For CUDA 13.x take the 13.x zip and change the `cudarc` feature `cuda-12080` to `cuda-13000` in `Cargo.toml` |
| Python with torch + CUDA | **only** for the ONNX export, i.e. for the GUI's "prepare" job |

```powershell
cd D:\project\impostor_trt
$env:TENSORRT_DIR = "C:\TensorRT-10.16.1.x"                  # folder with include\ and lib\
$env:PATH += ";$env:TENSORRT_DIR\lib;$env:TENSORRT_DIR\bin"  # DLLs: in bin\ for TensorRT >= 10.16, in lib\ before
cargo run --release                                          # no arguments = the GUI
```

Build-time environment variables read by `build.rs`: `TENSORRT_DIR` (or `TRT_DIR`), `CUDA_PATH` (or `CUDA_HOME`), `TRT_LIB_SUFFIX` (default autodetected from `nvinfer_<N>.lib`, `_10` on Windows),
`IMPOSTOR_NO_TRT=1` (skip the shim; `cargo check` only, the binary will not link), `IMPOSTOR_NO_PROGRESS=1` (compile without TensorRT's `IProgressMonitor`: no build progress bar or cancel).

### 7.5 First-run checklist

```powershell
# 1. data
python train_neural_impostor.py --mode validate --data_root D:\project\assets2 --out_dir D:\project\runs\impostor
python convert_gpu_cache.py --data_root D:\project\assets2 --out_dir D:\project\runs\impostor --cache_dir D:\project\gpu_cache
# 2. code sanity (no data needed)
python train_neural_impostor.py --mode selftest
python train_neural_texture_geometry.py --mode selftest
python train_neural_texture_geometry_signature.py --mode selftest
# 3. speed / memory on your GPU
python train_neural_texture_geometry_signature.py --mode bench
```

---

## 8. Training workflows (end to end)

All commands from `D:\project`. Replace paths as needed; add `--cuda_graph --step_sleep_ms 25` on a laptop.

**Model 1: impostor**
```powershell
python train_neural_impostor.py --mode train --data_root D:\project\assets2 --out_dir D:\project\runs\impostor
python train_neural_impostor.py --mode train --data_root D:\project\assets2 --out_dir D:\project\runs\impostor --multires      # tight crops at random resolutions
```

**Model 2: texture + geometry** (share the calibration with the impostor)
```powershell
python train_neural_texture_geometry.py --mode train --data_root D:\project\assets2 `
    --out_dir D:\project\runs\texture_geometry --calib_dir D:\project\runs\impostor\calib_cache
```

**Model 3: signature (primary, work in progress)**
```powershell
python train_neural_texture_geometry_signature.py --mode train --data_root D:\project\assets2 `
    --out_dir D:\project\runs\texture_geometry_signature --calib_dir D:\project\runs\impostor\calib_cache
python train_neural_texture_geometry_signature.py --mode bake --checkpoint <ckpt_best.pt> --data_root D:\project\assets2 `
    --out_dir D:\project\runs\texture_geometry_signature --calib_dir D:\project\runs\impostor\calib_cache
```

**How the two current checkpoints were trained** (reconstructed from their stored `args`, defaults omitted; run from the project folder, so the relative paths resolve):
```bash
python3 train_neural_impostor.py --data_root assets2 --out_dir runs/t1_s50k_a60 --steps 50000 \
    --data_mode gpuzstd --cache_dir gpu_cache --compile --multires                      # -> models/s50k_a60_r2.pt
python3 train_neural_texture_geometry.py --data_root assets2 --out_dir runs/t1_s50k_a60 --steps 50000 \
    --data_mode gpuzstd --cache_dir gpu_cache --compile --multires                      # -> models/u_s50k_a60_r1.pt
```
The stored `args` do not record the exact command line, only the resulting values. Use a different `--out_dir` per run to avoid the overwrite described in 2.

**WSL fast path** (whole set compressed in VRAM, CUDA graphs, cool CPU):
```bash
python train_neural_impostor.py --data_root /mnt/d/project/assets2 --out_dir ~/runs/impostor --data_mode gpuzstd \
    --cache_dir /mnt/d/project/gpu_cache --step_sleep_ms 25 --cuda_graph
```
Copy `runs/impostor/calib_cache` into the WSL `--out_dir` (or pass `--calib_dir`) so the cache's baked `R` matches.

**Inspect a checkpoint (Python)**
```powershell
python test_neural_impostor.py --ckpt runs\impostor\ckpt_best.pt                  # tk viewer: every output next to ground truth, baselines, error maps, view-sphere minimap
python test_neural_impostor.py --mode export --assets val                         # headless: metrics.csv, summary.json/txt, PSNR maps, worst-view montages
python view_impostor_3d.py --ckpt runs\impostor\ckpt_best.pt                      # live browser viewer on http://localhost:8765
```
These Python tools target `ImpostorNet`; use the Rust viewer for Model 2 and the PyTorch scripts for Model 3.

**Take a model to the runtime**: copy the checkpoint into `models\` and follow section 9, or run `tools\export_onnx.py` yourself (10.5).

---

## 9. The Rust GUI

`cargo run --release` (no arguments) opens an egui window (`eframe 0.31`, OpenGL backend, 1360x860) for the whole workflow:

```
pick a checkpoint ─► it is inspected (architecture, standard/multires, resolutions, step) ─► big button
   ─► missing ONNX files / TensorRT engines are exported and built in the background (log, progress bar, Cancel)
   ─► the model renders live in the same window
```

### 9.1 The workflow

1. **Model panel.** Everything under `..\runs` and `..\models` is listed; *Browse* picks others. `tools\inspect_ckpt.py` reads the checkpoint (architecture, signature / conditioning dims, multires, `res_set`, resolution, `k_max`, base channels, step, best validation PSNR, parameter count, file size)
   without importing the training code.
2. **Build.** Missing ONNX files are exported (`tools\export_onnx.py`) and compiled to engines with progress and **Cancel**. Engines are **cached** in `engines\<run>__<checkpoint>\<weights>_k<K>_<precision>_r<res or dyn>.{onnx,engine,meta.json}`, stamped with the
   checkpoint size / mtime, the GPU name and the TensorRT version, and **rebuilt automatically** when any of them changes.
3. **View.** Orbit (drag), dolly (wheel), double-click resets. Settings are saved to `impostor_gui.json`.
4. **Python.** Point *Python* at a Windows interpreter with torch + CUDA, **or** tick *Advanced > Run Python inside WSL* and give the interpreter as seen from WSL (e.g. `/mnt/d/project/.venv/bin/python`). The WSL option shells out through `wsl.exe -d <distro> -e <python>` and converts `D:\x` to `/mnt/d/x`.
   *Test Python* (header bar) shows what was found.
5. **Multires models** add a *Target resolutions* list (each ticked resolution is its own cached engine; *Add resolution* accepts any multiple of 8 up to the source resolution), or **one dynamic-resolution engine** (tick *One dynamic-resolution engine*, set the smallest size, default 32)
   that renders any multiple of 8 chosen at run time. A *Multires target camera* panel offers resolution (`T`), crop **Tight / Fit to zoom / Full frame** (`X`) and *loosen crop* (`,` `.`). Ground truth, compare and error views are cropped identically.

### 9.2 Controls (GUI and `impostor_trt run`; same as the browser viewer)

| Input | Action |
|---|---|
| drag / wheel / double-click or `R` | orbit / dolly (1.6 to 4.0 R; the models train at 2.5 R) / reset |
| `1` `2` `3` `4` | RGB / normals / RGB + normals / RGB + normals + depth |
| `N`, `D` | toggle normals, toggle depth |
| `O`, `C` | cycle source (neural, original, compare, error) / toggle compare |
| `V`, `H` | snap to dataset views / hold-out (remove that view from the sources so the network is not given the answer) |
| arrows, `Space` | rotate 5 deg / auto-orbit |
| `P`, `+` `-` | smooth or pixelated scaling / tile size |
| `[` `]` | previous / next asset (assets tagged `VAL` were held out of training) |
| `T`, `X`, `,` `.` | multires: target resolution / crop mode / tighter, looser crop |
| `Esc` | quit |

The **error** views are heat-maps against the real render: colour error scale 0.25, normal error scale 30 deg, depth error scale 0.1 R. Elevation is clamped to +-88 deg (the roll convention is undefined on the poles).
The window title shows fps, GPU ms per frame and the source views in use.

### 9.3 Scene mode ("4 Scene")

Walk through a 3D world and place neural assets in it. **Every object is drawn by the network** (warp plus engine); the floor, sky and light blocks are ray-traced analytically in the same CUDA pass.
The network does not run for every object on every frame: a frame is only rendered when something changed, an object's network output is cached and re-used while it still looks right, and the passes that are needed are prioritised, budgeted and sized by how big the object is on screen. These optimisations are described in 9.3.1.

* **Player:** first-person capsule (eye 1.7 m, radius 0.3, height 1.8; walk 3.2 m/s, sprint 6.5 m/s, jump 6.5 m/s, gravity 20 m/s^2), WASD + mouse look, collision with placed assets (cylinders).
* **Placing:** pick an asset in the panel (or `1`-`9` / wheel; slot 1 is the light block), aim at the floor, left click to place, right click or `X` to remove. `Q`/`E` rotate, `R`/`F` scale, `G` snaps to a 0.5 m grid, `F5` / `F9` save / load `scene.json`. A translucent ghost shows the landing spot (red = blocked). Reach 12 m, pick reach 16 m, draw distance 120 m.
* **Light blocks** (up to 64 placed, 8 shading a frame): glowing cubes whose Lambert light uses **the network's predicted normals**; colour, intensity and range are adjustable; lower *ambient* for night.
* **How an object is drawn:** a "sprite camera" sits exactly at the player's eye, looks at the object and is expressed in the object's local frame as the target camera of the unchanged warp / network. Far objects use a virtual camera within 4 R and the sprite is zoomed back to size. The network's rgb / normal / alpha / depth are z-buffer composited (`k_sprite`),
  alpha-weighted so transparent texels do not bleed. Up to **8 different assets** stay resident in VRAM; the **256 nearest** visible objects are drawn (`MAX_OBJ`; nothing beyond 120 m); off-screen objects skip their network run.
* **Per-object LOD** (*Per-object resolution (LOD)*, default on for multires + dynamic engines): each object runs the network at a size matching its screen size (steps 32, 48, 64, 96, 128, 192, 256, 384, 512), with a *LOD quality* slider. See `DYNAMIC_RESOLUTION.md`.
* **Limitations:** no shadows, perspective of far objects is a billboard approximation, standing right next to an object is outside the 1.6-4 R range the models trained on. A cached sprite can lag the camera slightly (by at most the reuse tolerance), and under load a new object can appear a few frames after it comes into view (9.3.1).

#### 9.3.1 Scene workload optimisations

A scene frame has a fixed cost (sky, floor, light cubes, compositing, read-back) plus one network pass per object that needs one. The optimisations below cut the number and the size of those passes, and skip frames that would be identical. None of them changes the network, the warp maths or the orbit viewer (which keeps its CUDA graph); scene frames are issued eagerly because the object list changes every frame (`render_scene` in `pipeline/scene_gpu.rs`).

| Optimisation | What it does | Where |
|---|---|---|
| **Render only when needed** | `Session::render_scene_on_demand` hashes everything that decides the image (window size, K, resolution, LOD settings and ladder, and `SceneState::fingerprint()`: player pose, FOV, ambient, fog, every object and light, the placement ghost and its settings, the crosshair target and what it hits, the resident assets). If the hash equals the last submitted frame's and the `dirty` flag is not raised, **nothing is submitted**: the GPU idles and the last frame is only flushed to the window. The player pose and aim point are quantised (1 um / 1 urad) so float jitter from collision push-out never causes a redraw. egui is asked to repaint only after a submitted frame, while the benchmark checkbox (*continuous*) is on, or to hide the on-screen message; otherwise it wakes on input events by itself | `session.rs`, `scene.rs::fingerprint`, `gui/scene_ui.rs` |
| **Sprite cache** (re-use) | An object's network output (fp16 rgb, normal, alpha, depth) stays in a GPU **sprite slot**. The sprite camera sits at the player's eye, so turning the head, changing lights, fog, ambient or the crosshair highlight never changes what the network would produce: those frames only composite. A cached sprite is re-used while all of these hold: same asset and placement, the same K source views selected, the virtual sprite camera moved by less than the **sprite reuse** tolerance (default 0.5 deg, relative to its distance), and the cached resolution is between 1x and 2x of what is needed now (more than 2x would alias without mip-maps). A re-used sprite is composited with the *current* camera, framed by its own crop and virtual distance, so walking toward a far object just rescales it (far objects use a virtual camera clamped to 1.6-4 R, so only a change of bearing makes them stale). Any change of model, K, resolution list or LOD quality invalidates every sprite (`cache_cfg`). The placement ghost has one fixed cache entry of its own, because it moves every frame | `scene.rs::SpriteCache`, `SpriteEntry::reusable` |
| **Re-render priority and budget** | Walking moves many sprite cameras at once, and turning brings new objects into view; re-rendering them all in one frame is what makes movement stutter. Stale sprites are ranked: the placement ghost first, then objects with no sprite at all (largest on screen first), then stale ones by how far past the tolerance they are times their size on screen. Passes are taken from the top while they fit **both** the count limit (*re-render budget / frame*, default 8, 0 = no limit) and the cost limit (below); at least one pass always runs, so there is progress. The rest keep their slightly older sprite (composited with the current camera). A new object that gets no pass is not drawn until it does. While anything is deferred the frame is repeated even if the view stands still | `scene.rs::build_frame` (pass 2) |
| **Frame-time governor** | Each pass has a relative cost `pass_weight(res) = 1 + (res / 64)^2` (a fixed launch part plus a part that grows with the pixels). `frame_ms_target` (default 25 ms, 0 = off) is a **ceiling, not a target**: the measured frame time (CPU work plus the wait for the GPU, smoothed, not vsync or UI) steers an adaptive weight budget `pass_budget_w` (start 16, range 2 to 600). When a frame runs over the ceiling the budget is cut in proportion to the overshoot (at most halved per frame); it only grows back, by about 5% per frame, while frames are under 70% of the ceiling and sprites are waiting. Short frames are never padded, so the frame rate is not pinned at 1000 / ceiling. The fixed per-frame cost cannot be cut this way; that is what the render scale is for | `scene.rs::adapt_pass_budget`, `pass_weight` |
| **Visibility culling** | `object_view` skips an object that is beyond 120 m, entirely behind the eye, or whose screen rectangle is empty after clipping: **no warp and no network run**. The sprite window is clipped against the near plane before it is projected, so an object beside you whose window reaches behind the eye is culled instead of drawn full screen. An object tha