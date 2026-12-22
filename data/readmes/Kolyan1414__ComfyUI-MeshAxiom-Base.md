<div align="center">

# MeshAxiom: An Agent-Native 3D Foundation Stack for Programmable Worlds

**[AlayaLab](https://github.com/AlayaLab)**

[![arXiv](https://img.shields.io/badge/arXiv-2611.36484-b31b1b)](https://arxiv.org/abs/2611.36484)
[![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97-Hugging%20Face-FFD21E)](https://huggingface.co/AlayaLab/MeshAxiom-Base)
[![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97-Converted%20ComfyUI%20weights-FFD21E)](https://huggingface.co/Nikolaowo/MeshAxiom-Base-Comfy)
[![Project Page](https://img.shields.io/badge/Project-Page-1683D8)](https://alaya-lab.github.io/MeshAxiom/)
[![3D Asset Library](https://img.shields.io/badge/3D-Asset%20Library-5B6EE1)](https://alaya-lab.github.io/MeshAxiom/space-kit.html)

<img src="https://raw.githubusercontent.com/AlayaLab/MeshAxiom/main/assets/teaser.jpg" alt="MeshAxiom teaser: generated meshes with explicit topology and example programmable scenes" width="100%">

</div>

## Overview

**MeshAxiom-Base** generates a triangle mesh from one image and a target face count. It places vertices on a sparse octree, then predicts which vertices form each triangle. MeshAxiom links each mesh to its reference image and generation settings. Agents can inspect and edit the mesh, and scene programs can place and animate multiple instances of it.

Paper: https://arxiv.org/abs/2611.36484

Code: https://github.com/AlayaLab/MeshAxiom

Upstream weights: https://huggingface.co/AlayaLab/MeshAxiom-Base

Converted ComfyUI weights (this pack's files): https://huggingface.co/Nikolaowo/MeshAxiom-Base-Comfy

## What this pack adds

ComfyUI nodes that run MeshAxiom on a **stock ComfyUI install**: no extra Python packages, no
venv surgery, no version pins. The MeshAxiom source (Apache-2.0) ships inside this folder
under `vendor/` as a pinned snapshot, and ready-made weight files live in the Hugging Face
repository. Each generation stage runs in a short-lived worker subprocess, so the GPU is
handed over only while a job runs and is released the moment it ends.

## Install

1. Install the pack:
   ```bash
   git clone https://github.com/Kolyan1414/ComfyUI-MeshAxiom-Base /path/to/ComfyUI/custom_nodes/ComfyUI-MeshAxiom-Base
   ```
   or copy this folder into `/path/to/ComfyUI/custom_nodes/` by hand. Nothing else to fetch — the
   MeshAxiom code and the DINOv3 encoder config ship inside.
2. Download the weights (three files at minimum — one vertex, one topology, the VAE):
   ```bash
   hf download Nikolaowo/MeshAxiom-Base-Comfy \
     diffusion_models/meshaxiom_vertex_bf16.safetensors \
     diffusion_models/meshaxiom_topology_bf16.safetensors \
     vae/meshaxiom_vae.safetensors \
     --local-dir /path/to/ComfyUI/models
   ```
   16 GB cards and bigger meshes: swap the two `bf16` filenames for their `_int8_convrot`
   counterparts (or download both sets).
3. Restart ComfyUI. That is the whole install.

| Model type | File | Folder |
|---|---|---|
| Vertex (stage 1) | `meshaxiom_vertex_bf16.safetensors` (7.15 GB) | `models/diffusion_models/` |
| Vertex (stage 1), int8 | `meshaxiom_vertex_int8_convrot.safetensors` (5.11 GB) | `models/diffusion_models/` |
| Topology (stage 2) | `meshaxiom_topology_bf16.safetensors` (4.72 GB) | `models/diffusion_models/` |
| Topology (stage 2), int8 | `meshaxiom_topology_int8_convrot.safetensors` (2.37 GB) | `models/diffusion_models/` |
| VAE (shared decoder) | `meshaxiom_vae.safetensors` (0.45 GB) | `models/vae/` |

*Maintainers only*: regenerating the weights from the upstream `.pt` checkpoints is
`tools/convert_weights.py` (+ `tools/convert_int8.py` for the int8 variants); `vendor/` is a
pinned Apache-2.0 snapshot of the upstream `src/` (commit recorded in `vendor/PINNED.md`) —
refresh it by re-copying and re-pinning. The `MESHAXIOM_SRC` / `MESHAXIOM_DINOV3` env vars
override the bundled paths for development.

## Use

Open `example_workflows/meshaxiom_image_to_mesh.json` for the one-click path (model dropdowns
live on the Generate node), or `example_workflows/meshaxiom_split_stages.json` to run the two
stages as separate nodes:

`LoadImage` → `MeshAxiom Generate` → `MeshToFile3D` → `Preview3DAdvanced` (and/or `SaveGLB` straight
from `Generate`); the split version is `LoadImage` → `MeshAxiom Vertex` → `MeshAxiom Topology`
→ the same outputs

The examples include an optional BiRefNet background-removal chain (a standard ComfyUI node)
feeding the mask input. MeshAxiom expects the subject on a **black background**: if your photo
already has that, skip the chain and leave the mask unconnected — background removal is
optional. Any resolution works; the nodes fit it aspect-preserving onto a black 512×512 canvas.
Keeping that chain requires `birefnet.safetensors` (~444 MB) in
`/path/to/ComfyUI/models/background_removal/` — stock ComfyUI does not ship it; download it
from https://huggingface.co/Comfy-Org/BiRefNet (guide: https://docs.comfy.org/tutorials/utility/remove-background-birefnet).

| Node | What it does |
|---|---|
| **MeshAxiom Generate** | Image (plus an optional mask) → mesh, with everything on one node: model dropdowns (vertex/topology/vae, straight from the model folders), `face_budget`, `seed`, `steps`, and generation overrides — `vertex_threshold` (occupancy acceptance; authors' 0.4), `vertex_cfg` and `topology_cfg` (guidance; 0 = the authors' recipe: vertex 3×4/5×5 per level, topology 3). Any input resolution works: the node fits it aspect-preserving onto a black 512×512 canvas. Outputs the mesh plus a JSON run report. |
| **MeshAxiom Vertex** | Runs only the vertex stage and returns the intermediate D9 scaffold — the coarse 512³ grid-cell coordinates the topology stage decodes. Useful to inspect the scaffold or to re-run topology alone with different steps. Inline `vertex_model` dropdown + `vertex_threshold`/`vertex_cfg` overrides. |
| **MeshAxiom Topology** | Runs only the topology stage on a scaffold: VAE-decodes the scaffold into the final triangle mesh. It deliberately has no image input — it reuses the scaffold's conditioning image, so the sha-checked handoff between the two stages always matches, masks included. Inline `topology_model`/`vae_model` dropdowns + `topology_cfg` override + `topology_seed` (default −1 = derived from the vertex seed; any other value re-noises only this stage). |
| **MeshAxiom Scaffold to Mesh** | Turns a `SCAFFOLD` into a preview mesh — one cube per occupied D9 cell, only the faces not shared with a neighbouring cell — so you can eyeball the vertex stage in `Preview3DAdvanced` before (or instead of) running topology. The raw cell set is mostly face-disconnected (measured 263/2402), so `cube_scale` (default 1.8) grows the cubes about their centres and the preview reads as a solid surface instead of a point cloud. Outputs the mesh plus a JSON info line (cells / triangles / cube_scale / budget / seed). See the scaffold branch of `example_workflows/meshaxiom_split_stages.json`. |

Mesh output is ComfyUI's native `MESH` type: `SaveGLB`, `MergeMeshes` and `GetMeshInfo` take it
directly. The preview nodes (`Preview3D`, `Preview3DAdvanced`) accept File3D objects, so the
workflow bridges with the core `MeshToFile3D` node ("Create 3D File (from Mesh)"). Mesh vertices
leave the nodes in glTF **y-up** orientation (the vendor scene transform); the scaffold coords
in reports stay z-up D9, as in every MeshAxiom artifact.

Long runs report progress: the worker streams phase and sampling-step ticks which the nodes
forward to the ComfyUI progress bar (per-node) and echo to the server console.

## Steps, face budget and VRAM

**Steps (default 20).** The authors' exact inference recipe (their `docs/EXACT.md`): 20 DPM++2M
steps per stage, vertex CFG 3×4/5×5 per level, topology CFG 3, MBR8 at select level 3. The node
defaults to that, and the JSON report carries the vendor's own `production_recipe: true` flag
only at steps == 20. Steps are how many refinement passes the sampler takes. Below 20 (4–19)
finishes roughly 3× faster and still produces valid meshes, but the geometry is coarser — thin
parts and sharp corners survive only with enough passes, and lower step counts more often leave
holes in the mesh; above 20 the authors endorse nothing and the extra passes are diminishing
returns.

**face_budget (default 4000, the authors' example value).** A conditioning target for stage 1,
not a hard cap: the vendor report itself says "vertex condition request; actual faces are
predicted, not forcibly decimated". Pick it by your card, not by taste — estimates, since VRAM
grows with the budget roughly linearly; on OOM halve the budget and retry:

| Card VRAM | Model set (on-disk size) | face_budget estimate |
|---:|---|---|
| 8 GB | int8_convrot (~7.9 GB incl. VAE) | ≤ 4000–6000 |
| 12 GB | bf16 (~12.3 GB) or int8 | bf16 ≤ 4000; int8 ≤ 10000–12000 |
| 16 GB | int8_convrot preferred | bf16 ≤ 4000–5000; int8 ≤ 16000 |
| 24 GB+ | either | bf16 ≤ ~10000; int8 up to 26000 |

Basis for the 16 GB column (measured): bf16 OOMs above ~4000–5000; int8_convrot completes 16000
(8931 vertices / 17715 faces) and OOMs at 20000. The widget allows up to 26000 (the D9
contract ceiling).

**Guidance knobs.** `vertex_cfg` / `topology_cfg` at 0 keep the authors' recipe values; any
other number deviates from anything they validated. `vertex_threshold` (default 0.4, the
authors' value) is how eagerly stage 1 accepts occupied cells: lower accepts more cells, giving
a denser but slower scaffold.

## Tips

- **Trial run**: leave `example.png` in `LoadImage` and press Run to see the whole pipeline end
  to end before feeding your own material.
- **Your own photo**: subject-centred works best; resolution does not matter (the nodes fit it
  aspect-preserving onto a black 512×512 canvas). A mask from any masking node (BiRefNet in the
  examples) cleans up busy backgrounds.
- **Check stage 1 before paying for stage 2**: the split workflow's `MeshAxiom Scaffold to Mesh`
  previews what the vertex stage understood; `cube_scale` controls how solid the preview reads.
- **Variations**: change `seed` for a different mesh of the same object; `topology_seed = -1`
  follows the vertex seed, any other value re-noises only the topology stage.
- **Outputs**: the mesh shows in `Preview3DAdvanced`; `SaveGLB` writes a `.glb` you can open in
  any viewer. The Generate and Topology nodes also emit a JSON run report (counts, shas,
  recipe flag); Vertex hands off a scaffold, and Scaffold-to-Mesh a short info line.
- **GPU etiquette**: a stage holds the card until it exits (30-minute cap); close other VRAM
  consumers (games, another ComfyUI) before queueing.
- **int8_convrot vs bf16**: same contract and same knobs, ~1.8× faster stages; A/B-verified at
  the same seed (2389 vertices / 4758 faces vs bf16's 2295 / 4520 at budget 4000, 20 steps —
  the spread is the MBR8 consensus noise, not a quality loss).

## Under the hood

- Each stage runs as a subprocess of ComfyUI's own python: MeshAxiom's vendor code keeps two
  mutually exclusive module namespaces and forbids importing both in one process, and a
  subprocess frees the whole GPU on exit.
- The int8_convrot files load through ComfyUI's own quantized-module path (post-build site
  swap; unquantized parts keep their fp32/bf16 dtype).
- Vendor code: `vendor/src` (pinned snapshot) + `vendor/dinov3` (encoder config only; the
  encoder weights are embedded in the checkpoints, so nothing else downloads).

## License and attribution

- Pack code and the bundled vendor snapshot: Apache-2.0 (upstream license in `vendor/LICENSE.md`,
  pinned commit in `vendor/PINNED.md`).
- The weights are derivative conversions of MeshAxiom-Base. The authors publish **no license
  for their parameters** — read the License chapter of
  https://huggingface.co/Nikolaowo/MeshAxiom-Base-Comfy before using or redistributing them
  (upstream terms + DINOv3; the DINOv3 agreement copy ships in `vendor/dinov3/LICENSE.md`).
- Measurements, compatibility analysis, review findings and design decisions: see the project's
  `docs/3d/2026-12-18-meshaxiom-comfy-extension.md` (comfy_assistant repository,
  maintainer-only — not public).