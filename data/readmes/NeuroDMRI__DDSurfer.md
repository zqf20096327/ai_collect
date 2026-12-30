<div align="center">

# DDSurfer (DDSurfer++ Preview)

**Lifespan cortical surface reconstruction from diffusion MRI**

[![Python](https://img.shields.io/badge/Language-Python-3776AB?logo=python&logoColor=white)](#key-dependencies)
[![PyTorch](https://img.shields.io/badge/Framework-PyTorch-EE4C2C?logo=pytorch&logoColor=white)](#key-dependencies)
[![NumPy](https://img.shields.io/badge/Numerics-NumPy-013243?logo=numpy&logoColor=white)](#key-dependencies)
[![FSL](https://img.shields.io/badge/Pose-FSL_FLIRT-4D7EB3)](#key-dependencies)
[![Postprocessing](https://img.shields.io/badge/Postprocessing-Native_C%2B%2B-6A737D)](#optional-postprocessing)

[Preview Notice](#ddsurfer-preview) | [Publication](#publication) | [Installation](#installation) | [Run DDSurfer++](#run-ddsurfer) | [Postprocessing](#optional-postprocessing) | [Dependencies](#key-dependencies) | [中文](README.zh-CN.md)

</div>

> [!IMPORTANT]
> **DDSurfer++ (Preview) is now the default branch of this repository.**
>
> Compared with the original adult-only DDSurfer (*Advanced Science*, 2026), **DDSurfer++** extends cortical surface reconstruction across the **entire human lifespan** (from neonates to older adults) with a unified 6-channel diffusion architecture, native Python WLLS tensor fitting + FSL FLIRT pose estimation (removing the 3D Slicer / SlicerDMRI preprocessing dependency), and substantially improved reconstruction accuracy, cross-protocol generalization, and scan-rescan stability.
>
> - **Original DDSurfer (v1.0, *Advanced Science* 2026):** The exact original adult-only codebase and bundled model weights are archived at **[ChengjinLii/DDSurfer-Orig](https://github.com/ChengjinLii/DDSurfer-Orig)** (and preserved in this repository under tag `v1.0-advanced-science` and branch `legacy-ddsurfer-v1`).
> - **Citation:** The DDSurfer++ manuscript is currently **in preparation**. If you use this repository in academic research, please continue to cite our original ***Advanced Science* (2026)** paper below until the DDSurfer++ paper is published.

DDSurfer++ reconstructs white and pial cortical surfaces directly in native
scanner-RAS millimetre space from diffusion MRI across the lifespan.
Diffusion preprocessing, unified bilateral surface inference, and optional
FreeSurfer-compatible surface postprocessing are provided in one workflow.

**Diffusion MRI in. White and pial surfaces for both hemispheres out.**

---

<a id="ddsurfer-preview"></a>

## What Changed in DDSurfer++ (Preview)

| Aspect | Original DDSurfer v1.0 ([DDSurfer-Orig](https://github.com/ChengjinLii/DDSurfer-Orig)) | DDSurfer++ (Preview, current `main`) |
| --- | --- | --- |
| **Age coverage** | Adult brains (HCP-style) | **Full lifespan** (neonates through older adults) |
| **Model architecture** | 4 separate hemisphere/surface TANet models (`lh`/`rh` x `wm`/`pial`) | **Single unified model** (`ResEnc-L` 3D UNet + developmental/protocol conditioner + 3-stage physical-mm direct ribbon decoder) |
| **dMRI preprocessing** | 3D Slicer + SlicerDMRI (`BRAINSFit`, NHDR conversion) | **Pure-Python 2-step WLLS DTI + FSL `flirt`** (no 3D Slicer required) |
| **Input channels** | 5 registered scalar maps | **6 native-crop channels** (`FA`, `s_mid`, `L2`, `L3`, `L1`, `MD`) + acquisition protocol vector |
| **Raw DWI support** | Pre-corrected inputs only | Pre-corrected inputs + optional `--raw` (`topup` + `eddy` or fast `--motion b0` + SynthStrip) |
| **Outputs & postprocessing** | Native scanner-RAS `.obj` (`SPACE=RAS`) + optional native C++/FreeSurfer `postprocessing/` | **Same output layout** (`outputs/<subID>/ddsurfer/{lh,rh}.{white,pial}.obj`, `dti/`, and unchanged `postprocessing/`) |

---

## Publication

The **DDSurfer++** manuscript is currently **in preparation**. In the meantime,
if you use DDSurfer or DDSurfer++ in academic research, please cite the original
**Advanced Science** publication:

> Chengjin Li, Wei Zhang, Xi Zhu, Yuqian Chen, Nir A. Sochen, Jarrett Rushmore,
> Carl-Fredrik Westin, Yogesh Rathi, Lauren J. O'Donnell, Ofer Pasternak, and
> Fan Zhang. ["DDSurfer: A Weakly-Supervised Dual-Stream Deep Learning Framework
> for Cortical Surface Reconstruction From Diffusion MRI."](https://doi.org/10.1002/advs.76596)
> *Advanced Science* **13**(56), e76596 (2026).

Machine-readable citation information is available in [CITATION.cff](CITATION.cff).

### Citation (BibTeX)

```bibtex
@article{Li2026DDSurfer,
  author  = {Li, Chengjin and Zhang, Wei and Zhu, Xi and Chen, Yuqian and
             Sochen, Nir A. and Rushmore, Jarrett and Westin, Carl-Fredrik and
             Rathi, Yogesh and O'Donnell, Lauren J. and Pasternak, Ofer and
             Zhang, Fan},
  title   = {DDSurfer: A Weakly-Supervised Dual-Stream Deep Learning Framework
             for Cortical Surface Reconstruction From Diffusion MRI},
  journal = {Advanced Science},
  year    = {2026},
  volume  = {13},
  number  = {56},
  pages   = {e76596},
  doi     = {10.1002/advs.76596},
  url     = {https://doi.org/10.1002/advs.76596}
}
```

---

## Overview

![DDSurfer framework overview.](assets/ddsurfer-overview.png)

*Figure above illustrates the original DDSurfer workflow (*Advanced Science*, 2026). An updated DDSurfer++ lifespan architecture overview will be added alongside the upcoming manuscript.*

---

## Installation

> **Interactive 3D Slicer Extension:** For interactive visualization and the
> original DDSurfer workflow in 3D Slicer, see **SlicerDSpace** —
> [Official Website](https://neurodmri.github.io/SlicerDSpace/)
> ([GitHub](https://github.com/NeuroDMRI/SlicerDSpace)).

For command-line use, clone the repository and enter the project directory:

```bash
git clone https://github.com/NeuroDMRI/DDSurfer.git
cd DDSurfer
```

Lifespan templates (`template/`) are bundled in the repository. On first run,
the unified DDSurfer++ preview checkpoint (`ddsurfer_plus.pt`, ~404 MiB, FP32)
is **automatically downloaded** from GitHub Releases (`v2.0-preview`) into
`weights/ddsurfer_plus.pt` and SHA-256 verified. For offline servers, download it
manually or point to an existing file via `--checkpoint` / `$DDSURFER_CHECKPOINT`
(see [`weights/README.md`](weights/README.md)).

Set up the [Python environment](#python-environment) and ensure FSL (`flirt`) is
configured in [external dependencies](#key-dependencies) before running.

---

## Inputs

Provide distortion- and motion-corrected 4D DWI, FSL `bval` and `bvec`, and a
3D brain mask on the same native voxel grid. No precomputed DTI or structural
MRI is required.

```text
inputs/<subID>/
  dwi.nii.gz
  dwi.bval
  dwi.bvec
  mask.nii.gz
```

- If a brain mask is unavailable, enable [optional brain masking](#optional-brain-masking) (`--auto-mask`).
- If your scan is **uncorrected raw DWI** with an opposite phase-encoding `b0`
  volume, you can run optional `--raw` preprocessing (`topup` + `eddy` or fast
  `--motion b0` + SynthStrip); see [`docs/raw_input.md`](docs/raw_input.md).

---

<a id="run-ddsurfer"></a>

## Run DDSurfer++

### Quick Start

From the repository root (the preview checkpoint downloads automatically to `weights/ddsurfer_plus.pt` on first run):

```bash
python3 run_ddsurfer_pipeline.py --subject <subID>
# Equivalent shell entry point:
bash run_ddsurfer_pipeline.sh --subject <subID>
```

For files stored elsewhere:

```bash
python3 run_ddsurfer_pipeline.py --subject <subID> \
  --dwi ./data/dwi.nii.gz --bval ./data/dwi.bval \
  --bvec ./data/dwi.bvec --mask ./data/mask.nii.gz
```

### Workflow

`DWI -> 2-step WLLS DTI + FSL FLIRT pose -> unified 6-ch lifespan inference -> native scanner-RAS surfaces`

Default paths:

- Inputs: `inputs/<subID>/`
- Outputs: `outputs/<subID>/`

### Common Options

| Option | Usage |
| --- | --- |
| `--checkpoint <path>` | Override checkpoint path (default: `$DDSURFER_CHECKPOINT` or auto-downloaded `weights/ddsurfer_plus.pt`). |
| `--no-download` | Disable automatic download of `weights/ddsurfer_plus.pt` (for offline environments). |
| `--raw-input-root <path>` | Change the input directory. |
| `--output-root <path>` | Change the output directory. |
| `--device cuda:0` or `--device cpu` | Select GPU or CPU inference. |
| `--precision auto` | Default: `bf16` on BF16-capable CUDA GPUs, `fp32` on CPU. |
| `--precision fp32` / `--precision bf16` | Explicitly force FP32 or CUDA BF16 precision (no silent downgrade). |
| `--cpu-threads 4` | CPU thread budget for inference; default: 4. |
| `--max-gpu-gib 24` | GPU allocation budget for inference in GiB; default: 24. |
| `--flirt <path>` | Explicit path to FSL `flirt` (default: `$FSLDIR/bin/flirt` or `PATH`). |
| `--pose <file>` | Provide a 4x4 scanner-RAS to template-RAS matrix text file and skip FLIRT. |
| `--dilate-mask` | Grow the brain mask by 1 voxel for DTI fitting (helpful for tight BET masks). |
| `--auto-mask` | Generate a missing brain mask from mean b0 with FreeSurfer SynthStrip; default: off. |
| `--raw --opposite-b0 <file>` | Run FSL `topup` + `eddy` (or `--motion b0`) + SynthStrip on raw DWI; see [`docs/raw_input.md`](docs/raw_input.md). |
| `--corrected` | Confirm inputs are already corrected (suppresses interactive prompt when no file signs are present). |
| `--post-process` | Run locally compiled or FreeSurfer surface postprocessing; default: off. |
| `--postprocess-backend` | Select `auto` (default), `native`, or `freesurfer`. |
| `--keep-cache` | Retain intermediate cache files and detailed stage logs. |
| `--resume` | Reuse completed, checksum-verified results even after cache cleanup. |

Before image processing starts, preflight validates inputs, template checksums,
checkpoint availability, device/precision support, and FSL `flirt` (or `--pose`).
A subject-wide lock prevents concurrent runs from modifying the same output folder.

### Cache and Reuse

Native DTI maps and surfaces are saved automatically. Intermediate cache is
removed after success; failed runs retain it for diagnosis. Source inputs are
never modified or removed.

To reuse verified completed outputs:

```bash
python3 run_ddsurfer_pipeline.py --subject <subID> --resume
```

---

## Optional Brain Masking

If no mask is available for corrected DWI, add `--auto-mask`:

```bash
python3 run_ddsurfer_pipeline.py --subject <subID> --auto-mask
# Or supply the three diffusion files explicitly:
python3 run_ddsurfer_pipeline.py --subject <subID> --auto-mask \
  --dwi ./data/dwi.nii.gz --bval ./data/dwi.bval --bvec ./data/dwi.bvec
```

- **Default: off.** Without `--auto-mask` (or `--raw`), a mask is required.
- **Method:** FreeSurfer `mri_synthstrip` on the mean b0 image (`b <= 50`).
- **Setup:** configure `FREESURFER_HOME`, or pass `--freesurfer-home <path>`.
- **Output:** `dti/<subID>-brainmask.nii.gz`, retained after cache cleanup.

See [mask generation and validation](preprocessing/README.md#optional-brain-masking).

---

## Outputs

Native DTI maps, reconstructed surfaces, and concise logs are retained for every
run. The FreeSurfer-style analysis directories are added **only with `--post-process`**:

```text
outputs/<subID>/
  dti/
    <subID>-b0.nii.gz
    <subID>-FA.nii.gz
    <subID>-MD.nii.gz
    <subID>-MaxEigenvalue.nii.gz
    <subID>-MidEigenvalue.nii.gz
    <subID>-MinEigenvalue.nii.gz
    <subID>-Trace.nii.gz
    <subID>-s_mid.nii.gz
    <subID>-brainmask.nii.gz   if generated with --auto-mask
  ddsurfer/
    lh.white.obj
    lh.pial.obj
    rh.white.obj
    rh.pial.obj
  dwi/                         only when --raw is used
    data.nii.gz, bvals, bvecs, mask.nii.gz, correction.json
  surf/                        optional postprocessing (--post-process)
    lh.white, lh.pial, rh.white, rh.pial
    lh.curv, lh.sulc, lh.thickness, lh.area
    lh.inflated, lh.sphere, lh.sphere.reg
  label/                       optional cortex labels and parcellations
    lh.cortex.label, rh.cortex.label
    lh.aparc.annot, rh.aparc.annot
    lh.aparc.a2009s.annot, rh.aparc.a2009s.annot
  stats/                       optional regional surface statistics
    lh.aparc.stats, rh.aparc.stats
    lh.aparc.a2009s.stats, rh.aparc.a2009s.stats
  fsaverage/                   optional standard-surface overlays
    lh.thickness.mgh, rh.thickness.mgh, ...
  mri/                         optional reference volumes
    brain.mgz, orig.mgz
  logs/                        run summary, DTI/prediction metadata, pose matrix, logs
```

---

## Optional Postprocessing

**Plug-and-play surface analysis, disabled by default.** Choose locally compiled
C++ components or an existing FreeSurfer installation.

For the local-source route, [prepare the build tools](postprocessing/core/README.md#build-once),
compile once, then run:

```bash
python -m postprocessing.core.build --jobs 4
export FS_LICENSE=/path/to/license.txt
python3 run_ddsurfer_pipeline.py --subject <subID> --post-process \
  --postprocess-backend native
```

If FreeSurfer is already installed, use it directly instead:

```bash
python3 run_ddsurfer_pipeline.py --subject <subID> --post-process \
  --postprocess-backend freesurfer --freesurfer-home /path/to/freesurfer
```

See the **[postprocessing guide](postprocessing/README.md)** for workflow details,
standalone surface usage, and optimizations.

---

## Key Dependencies

| Component | Purpose | Requirement |
| --- | --- | --- |
| Python 3.9+ | Pipeline and utilities | Required |
| PyTorch >= 2.1 | Unified lifespan surface inference | Required; CUDA GPU recommended (BF16/FP32) |
| NumPy, SciPy, nibabel, trimesh, SimpleITK | DTI fitting, mesh I/O, motion check, postprocessing | Required |
| FSL (`flirt`) | Pose estimation to lifespan template | Required unless `--pose` is supplied (`FSLDIR` or `PATH`) |
| FSL (`topup`, `eddy`) & FreeSurfer SynthStrip | Optional `--raw` correction or `--auto-mask` | Required only when using `--raw` or `--auto-mask` |
| Native surface tools or FreeSurfer | Optional `--post-process` | Local build or existing FreeSurfer installation + valid license |

### Python Environment

Install dependencies using [`environment.yml`](environment.yml) or [`requirements.txt`](requirements.txt):

```bash
conda env create -f environment.yml
conda activate ddsurfer
```

Or into an existing Python 3.9+ environment:

```bash
python -m pip install -r requirements.txt
```

### Environment Check

Verify your Python environment, templates, FSL, GPU, and optional tools before running:

```bash
python tests/check_environment.py
# Include CUDA GPU and optional tools:
python tests/check_environment.py --device cuda:0 --post-process --auto-mask
```

---

## Slicer Extension & Surface Coordinates

Surface `.obj` files declare `SPACE=RAS` in their header for automatic coordinate
handling in 3D Slicer and **SlicerDSpace**
([Official Website](https://neurodmri.github.io/SlicerDSpace/) |
[GitHub](https://github.com/NeuroDMRI/SlicerDSpace)).

---

## License

DDSurfer is released under the [MIT License](LICENSE). Third-party components
and external tools remain subject to their respective licenses. The reused
native source and atlas data retain the [FreeSurfer license](postprocessing/assets/LICENSE.txt)
and their third-party notices.

---

## Support

For questions, bug reports or feature requests, please open a
[GitHub issue](https://github.com/NeuroDMRI/DDSurfer/issues).

---

## Acknowledgments

This work is supported in part by the National Key R&D Program of China
(No. 2023YFE0118600) and the National Natural Science Foundation of China
(No. 62371107).
