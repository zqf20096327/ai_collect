<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/tidesvc_logo_dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/tidesvc_logo_light.svg">
  <img src="docs/tidesvc_logo_light.svg" width="360" alt="TideSVC Logo">
</picture>

# TideSVC

*Single-checkpoint 44.1 kHz bilingual (Mandarin & English) zero-shot singing voice conversion for offline synthesis and low-latency streaming.*

[![arXiv](https://img.shields.io/badge/📄%20arXiv-2612.45736-b31b1b)](https://arxiv.org/abs/2612.45736)
[![Hugging Face](https://img.shields.io/badge/🤗%20Hugging%20Face-ABLingss%2FTideSvc-yellow)](https://huggingface.co/ABLingss/TideSvc)
[![ModelScope](https://img.shields.io/badge/🔮%20ModelScope-ABLingsss%2FTideSvc-purple)](https://www.modelscope.cn/models/ABLingsss/TideSvc)
[![Demo Page](https://img.shields.io/badge/🎧%20Audio%20Demo-Live-brightgreen)](https://ablingss.github.io/TideSvc-Demo/)
[![HF Space](https://img.shields.io/badge/🚀%20HF%20Space-Gradio%20Demo-blue)](https://huggingface.co/spaces/ABLingss/TideSvc)
[![License](https://img.shields.io/badge/⚖️%20Code%20License-MIT-green)](LICENSE)

<br><br>
<img src="docs/tidesvc_pixel_banner.gif" width="680" alt="TideSVC Pixel Banner">

</div>

---

## Overview

**TideSVC** is a compact **60M-parameter** zero-shot bilingual (Mandarin & English) singing voice conversion framework running at 44.1 kHz from a single checkpoint (`TideSVC-1226.pth`).

- **Single Checkpoint, Unified Modes**: Powers both offline synthesis (**0.073 RTF**) and bounded-context real-time streaming from one checkpoint—reaching **0.035 RTF / 0.68 GiB VRAM** (32f default, 371.5 ms buffering) and **185.8 ms buffering / 194.3 ms warm latency / 0.66 GiB VRAM** (12f overlap-smoothed) on RTX 4090.
- **Disentangled Content & Pitch Stability**: Drops speaker-bearing codec residuals and pairs content-only FACodec tokens (`C0+C1`) with Relative Pitch-Aware Neighborhood Interaction, cutting 2 s local timbre leakage by **>21 pp** vs. HQ-SVC while leading speaker similarity, F0 accuracy, and human naturalness (**3.793 NMOS**).
- **Bilingual Zero-Shot SVC**: Supports unseen Mandarin and English singers with semitone pitch shifting and deterministic seed control.

---

## Getting Started

### 1. Installation

Tested with **Python 3.12** and a **CUDA GPU**:

```bash
git clone https://github.com/ABLingss/TideSvc.git
cd TideSvc
python -m pip install --extra-index-url https://download.pytorch.org/whl/cu128 -r requirements.txt
```

### 2. Download Pretrained Weights

```bash
# Option A: Hugging Face
python -m pip install huggingface_hub
python scripts/download_assets.py --repo-id ABLingss/TideSvc --dest .

# Option B: ModelScope Mirror
# python -m pip install modelscope && modelscope download --model ABLingsss/TideSvc --local_dir .
```

### 3. CLI Inference & Presets

| Preset | Engine Class | Recommended Use Case | RTX 4090 Profile |
| :--- | :--- | :--- | :--- |
| `--preset quality` *(default)* | `FastPCMStreamingEngineV2` | Offline file conversion & highest-fidelity reference | 44.1 kHz, 176-frame window (`144` history + `32` paired emit, `8` lookahead) |
| `--preset speed` | `AccelPCMStreamingEngineV2` | Highest-throughput real-time streaming (32f default) | **0.035 RTF**, **371.5 ms** $T_{\mathrm{model}}$, **10.1 ms** $T_{\mathrm{compute}}$, **0.68 GiB VRAM** |
| `--preset low-latency` | `OverlapStreamingEngine` | Lowest-latency interactive streaming (12f overlap-smoothed) | **0.070 RTF**, **185.8 ms** $T_{\mathrm{model}}$, **8.5 ms** $T_{\mathrm{compute}}$ (**194.3 ms** warm), **0.66 GiB VRAM** |

```bash
python infer.py \
  --source examples/zh/source.wav \
  --prompt examples/zh/prompt.wav \
  --output output.wav \
  --checkpoint checkpoint/TideSVC-1226.pth \
  --assets-dir assets/hqsvc \
  --preset low-latency \
  --seed 2026121500 \
  --f0-shift-semitones 0
```

- Switch `examples/zh/` to `examples/en/` to run the bundled English example.
- Choose `--preset quality` (standard PyTorch), `--preset speed` (32f CUDA-graph/FP16/Triton streaming with first-chunk gating), or `--preset low-latency` (12f overlap-smoothed streaming with right-context vocoder re-rendering and linear cross-fading).
- Set `--f0-shift-semitones` (e.g., `+3`, `-6`, `-12`) for semitone pitch shifting.

### 4. Streaming Python API (Recommended for Real-Time Deployment)

For real-time streaming, initialize the engine once, pre-compute the target singer session via `start_session()`, and feed 44.1 kHz mono `float32` PCM chunks incrementally:

```python
from pathlib import Path
from tidesvc.engine.accel import AccelPCMStreamingEngineV2
from tidesvc.engine.overlap_stream_engine import OverlapStreamingEngine

# Option A: Low-latency 12-frame overlap-smoothed streaming (185.8 ms T_model, 194.3 ms warm, 0.66 GiB VRAM)
engine = OverlapStreamingEngine(
    root=Path("assets/hqsvc"),
    recipe_path=Path("config.json"),
    checkpoint=Path("checkpoint/TideSVC-1226.pth"),
    device_name="cuda",
    base_seed=2026121500,
    emit_frames=12,           # 12-frame emit step
    history_frames=164,       # 164 + 12 = 176-frame denoiser window
    window_frames=176,
    lookahead_frames=4,       # 4-frame frontend lookahead
    overlap_frames=8,         # 8-frame left overlap with unity-sum linear cross-fade
    fade="linear",
    seam_mode="blend",
    rms_match=False,
    optimistic_gate=False,
    voc_left=32,
    pair_emit=False,
    ola_frames=0,
    f0_tail_mode="reflect",
    f0_slice_frames=260,      # 2.6 s history-sliced RMVPE window
    f0_left_ctx=128,
    content_tail_mode="reflect",
    denoise_dtype="fp16",
    steps=10,                 # 10-step DPM-Solver++
    accel=True,
    low_latency=True,
)

# Option B: Highest-throughput 32-frame streaming (0.035 RTF, 371.5 ms T_model, 0.68 GiB VRAM)
# engine = AccelPCMStreamingEngineV2(
#     root=Path("assets/hqsvc"), recipe_path=Path("config.json"),
#     checkpoint=Path("checkpoint/TideSVC-1226.pth"), device_name="cuda",
#     base_seed=2026121500, emit_frames=16, history_frames=144, window_frames=160,
#     ola_frames=0, lookahead_frames=8, f0_tail_mode="reflect", f0_slice_frames=260,
#     f0_left_ctx=128, content_stretch=0.0, content_tail_mode="reflect",
#     denoise_dtype="fp16", steps=10, pair_emit=True, accel=True, low_latency=True,
# )

# Pre-compute target speaker embedding once per session
session = engine.start_session(Path("examples/zh/prompt.wav"), 2026121500)
factor = 2.0 ** (0.0 / 12.0)  # semitone pitch-shift ratio

for chunk in source_chunks:   # float32 mono, 44.1 kHz
    for out_block in session.push_pcm(chunk, f0_factor=factor):
        consume(out_block)

for out_block in session.flush(f0_factor=factor):
    consume(out_block)
engine.close()
```

### 5. Batch Benchmark Evaluation (Mandarin / English)

To run batch conversion and per-language objective evaluation on a manifest of Mandarin/English singing pairs (matching the 96 Mandarin + 32 English benchmark protocol in Table 1):

```bash
python scripts/eval_bilingual128.py \
  --manifest examples/manifest_template.csv \
  --output-dir outputs/bilingual_eval \
  --checkpoint checkpoint/TideSVC-1226.pth \
  --assets-dir assets/hqsvc \
  --preset quality
```

Replace `examples/manifest_template.csv` with a CSV pointing to your local copies of the public evaluation corpora (OpenSinger, M4Singer, PopBuTFy). Copyrighted source recordings are not redistributed in this repository.

---

## Citation

```bibtex
@article{ma2026tidesvc,
  title   = {TideSVC: Disentangled Bilingual Singing Voice Conversion with Pitch-Aware Interaction and Unified Streaming},
  author  = {Ma, Yingzhe and Liang, Yuzhe and Zheng, Qixi and Zhu, Haina and Zhou, Kangwen and Yu, Jianwei and Chen, Xie},
  journal = {arXiv preprint arXiv:2612.45736},
  year    = {2026}
}
```

---

## Acknowledgements & License

- Built upon [HQ-SVC](https://github.com/ShawnPi233/HQ-SVC), [FACodec / Amphion](https://github.com/open-mmlab/Amphion), [RMVPE](https://github.com/Dream-High/RMVPE), and [NSF-HiFiGAN](https://github.com/openvpi/DiffSinger). See [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
- Code is released under the [MIT License](LICENSE). Model weights (`TideSVC-1226.pth`) are restricted to **non-commercial academic research use**. Users must obtain lawful authorization and performer consent for source and target voices.
