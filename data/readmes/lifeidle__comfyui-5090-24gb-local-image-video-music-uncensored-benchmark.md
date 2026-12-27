# ComfyUI on RTX 5090 Laptop (24 GB) — Best Local Models, Measured

> English (default) · [中文首页](README.zh-CN.md) · 📖 [Full playbook (110 KB)](README_EN.md) · 🌐 [Interactive site](index.html)

Everything on this page was **run on one Windows laptop** — RTX 5090 Laptop
(24 GB), ComfyUI **v0.50.0**, `http://127.0.0.1:8188`. Timings come from the
machine's own `comfyui*.log` (`Prompt executed in …`). Rows marked
**● LOCAL** were measured here; **◐ 3RD-PARTY** rows are vendor/community
figures recorded during research, not re-measured.

## 🎯 Pick from three charts

### 1. Best quality

![Best quality](assets/en/pick-quality.svg)

### 2. Best speed

![Best speed](assets/en/pick-speed.svg)

### 3. Best uncensored (research)

![Best uncensored](assets/en/pick-uncensored.svg)

> ⚠ Uncensored merges inherit the base model's licence — not unconditionally
> commercial. ComfyUI-Manager's built-in list contains **0** uncensored
> entries; download manually from Hugging Face / Civitai into `models/`.

## 📸 Real outputs from this machine

| Image | What it proves |
|---|---|
| ![Qwen-Image 2512 vs 2.1, same prompt](assets/shots/cmp_qwen2512_vs_21.jpg) | Chinese text rendering, same prompt, same 1328² |
| ![Qwen-Image 2512 poster](assets/shots/qwen2512_poster.jpg) | Qwen-Image 2512 FP8, 50 steps |
| ![FLUX.2 Klein 9B edit](assets/shots/flux2klein9b_edit.jpg) | FLUX.2 Klein 9B edit |
| ![Video: one prompt, three lines](assets/shots/cmp_video_3way.jpg) | H3 / LTX / Wan side by side |
| ![SeedVR2 4× upscale](assets/shots/cmp_seedvr2_4x.jpg) | SeedVR2 3B INT8, 768² → 3072² |

## 🆕 Latest verified models (Dec 2026)

| Model | Local file | Verified run |
|---|---|---|
| Qwen-Image 2.1 Omni v0.2 INT8 ConvRot | `diffusion_models/qwen-image-2.1-omni-v0.2-INT8-ConvRot-comfy.safetensors` (7.26 GB) | 1024², 35 steps, er_sde, CFG 5 — **54.2 s** |
| MiniMax H3 · 10Eros INT8 ConvRot HQ | `diffusion_models/10Eros_Max_H3_FL2VA-INT8-ConvRot-HQ.safetensors` (23.52 GB) | T2V 480×272 **24.1 s** / I2V 864×480 **56.2 s** |
| LTX-2.5 Uncensored v1.1 INT8 | `diffusion_models/ltx25_uncensored_v1.1-int8.safetensors` (21.47 GB) | 768×512, 97 frames — **119.3 s** |
| Qwen-Image 2512 FP8 + Lightning | `qwen_image_2512_fp8_e4m3fn.safetensors` + Lightning LoRA | 1328², 4 steps — **12.2 s** (vs 206.7 s at 50 steps) |
| Hunyuan3D v2.1 | `checkpoints/hunyuan_3d_v2.1.safetensors` | Image → GLB, **11.4–24.1 s** |
| Stable Audio 3 Medium | `checkpoints/stable_audio_3_medium.safetensors` | Ambience prompts — **~1.6 s** each |

Full inventory (532 GB, 92 weight files): [`docs/models.md`](docs/models.md).

## ⚡ The three rules

1. **INT8 ConvRot is the quality-first default on 24 GB.** NVFP4 mainly buys
   VRAM headroom, not speed (and needs CUDA 13 + current torch/comfy-kitchen).
   See [`docs/comparisons.md`](docs/comparisons.md).
2. **Distilled / Turbo variants change the game** — Qwen-Image 2512 + Lightning
   is 17× faster; LTX-2.5 at 12 steps × 121 frames (260 s) matches 20 steps ×
   169 frames (681 s).
3. **Dynamic VRAM loading makes 20 GB+ models usable** — MiniMax H3 stages
   ~22 GB of weights and still runs on this 24 GB laptop card.

## 📂 In this repo

| Path | Contents |
|---|---|
| `workflows/` | 40+ API-format workflow JSONs (submit via `/prompt` or `scripts/run_workflow.py`) |
| `data/` | Benchmark tables, coverage audits, download manifests, licence notes |
| `docs/` | Environment, model inventory, test results, comparisons, changelog, A/B methodology |
| `scripts/` / `tools/` | Downloaders, workflow builders, chart generators, A/B metrics |
| `assets/` | Pick charts (`en/` + `zh/`) and real output screenshots |
| `samples/` | Output index + machine-generated model inventory snapshot |

## 🚀 Quick start

```bat
:: ComfyUI is already installed at D:/ComfyUI (v0.50.0)
D:/ComfyUI/start_comfyui.bat
:: then submit a workflow JSON via the API, e.g.
D:/aigc/venv/Scripts/python.exe scripts\run_workflow.py workflows\qwen_image_2512_lightning_4steps.json
```

Workflows are API-format payloads
(`{"1": {"class_type": ..., "inputs": {...}}}`), not UI-format graphs.
Model file names inside them match [`docs/models.md`](docs/models.md).

## 📜 History

ComfyUI **0.43.0 → 0.49.0 → 0.50.0**; ~180 GB of superseded models were
retired in Dec 2026. See [`docs/changelog.md`](docs/changelog.md) and the
full playbook in [`README_EN.md`](README_EN.md).

## License

Documentation and workflow JSONs are provided as-is for reference. Model
weights keep their own licences (see `data/licences-and-video-comparison.md`
and `docs/models.md`); nothing here redistributes weights.
