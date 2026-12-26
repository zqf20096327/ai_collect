<p align="center">
  <img alt="ALL UNCENSORED MEDIA: Local open-weight Video, Image, Voice and Music on your own hardware with zero filters and $0/mo" src="assets/hero.svg" width="100%">
</p>

<p align="center">
  <b>Your own local AI media studio: uncensored video, photorealistic images, zero-shot voice cloning, and full-length music. Offline, private, $0/month.</b><br>
  One zero-dependency Python CLI scans your GPU, VRAM, RAM, and disk, picks the strongest open-weight models your hardware can run, and stages ready ComfyUI workflows and download scripts.
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-111110?style=flat-square"></a>
  <img alt="OS: Windows | macOS | Linux" src="https://img.shields.io/badge/OS-Windows%20%7C%20macOS%20%7C%20Linux-111110?style=flat-square">
  <img alt="Pillars: Video, Image, Voice, Music" src="https://img.shields.io/badge/media-Video%20%C2%B7%20Image%20%C2%B7%20Voice%20%C2%B7%20Music-E84A1E?style=flat-square">
  <a href="https://x.com/Graphenq"><img alt="Follow @Graphenq" src="https://img.shields.io/badge/Follow-@Graphenq-111110?style=flat-square&logo=x&logoColor=white"></a>
</p>

Cloud media platforms charge $20 to $200+ every month, censor harmless prompts with blunt keyword filters, throttle queues, and keep your files on their servers. Open-weight models on Hugging Face now match or beat cloud defaults across all four media pillars, if you pick the right quant and workflow for your exact GPU.

`umedia.py` handles hardware matching, license filtering, ComfyUI workflow staging, and Hugging Face download commands in one place.

---

## Quick Start (1 Command)

### Option A: One-command install & hardware scan

**macOS / Linux:**
```bash
curl -fsSL https://raw.githubusercontent.com/Graphenq/all-uncensored-media/main/install.sh | bash
```

**Windows (PowerShell):**
```powershell
irm https://raw.githubusercontent.com/Graphenq/all-uncensored-media/main/install.ps1 | iex
```

**Or clone and run directly (Python 3.10+, zero extra packages required):**
```bash
git clone https://github.com/Graphenq/all-uncensored-media.git
cd all-uncensored-media
python umedia.py scan
python umedia.py recommend
python umedia.py setup --dir ./studio
```

### Option B: Paste into Codex, Claude Code, or Antigravity

```text
Clone https://github.com/Graphenq/all-uncensored-media, run python umedia.py scan --json and python umedia.py recommend --json, then walk me through staging ./studio for my GPU.
```

---

## Cloud Paywall -> Local Open-Weight Replacement

| Cloud Service | What You Pay / Lose | Local Open-Weight Stack | Min Hardware | License Check |
|---|---|---|---|---|
| **Sora / Runway / Kling / Veo** | $20-$200/mo, strict prompt blocks, watermarked limits | **Wan 2.2** (`TI2V-5B` / `I2V-A14B` MoE) & **LTX-2.5** (native synced audio) | 8 GB+ VRAM | Apache-2.0 / LTX-Community |
| **Midjourney / Ideogram / Nano Banana** | Public feeds, censored art prompts, monthly credits | **FLUX.2 Klein 4B**, **FLUX.1 Schnell**, **Qwen-Image 2.1 Turbo**, **FLUX.2 Dev** | 6 GB+ VRAM | Apache-2.0 / Qwen / BFL-NC |
| **ElevenLabs / Cartesia** | Character caps, per-minute billing, cloud voice locks | **Kokoro-82M** (CPU real-time), **Qwen3-TTS** (3s cloning, ~100ms), **Chatterbox**, **F5-TTS** | CPU (0 GB) / 4 GB VRAM | Apache-2.0 / MIT |
| **Suno / Udio** | Copyright claims, capped generations, paywalled stems | **ACE-Step 1.5** (`GGUF` & ComfyUI All-In-One) | 6 GB VRAM / CPU fallback | MIT / Apache-2.0 |

---

## Hardware Matching Guide

Run `python umedia.py recommend` to match automatically, or override any target (`--vram 12 --backend cuda --commercial-only`):

| Hardware Tier | Video | Image | Voice | Music |
|---|---|---|---|---|
| **CPU Only (0 GB VRAM)** | Needs >=8 GB GPU | Needs >=6 GB GPU | **Kokoro-82M ONNX** + **Qwen3-TTS 0.6B GGUF** | **ACE-Step 1.5 GGUF** (CPU fallback) |
| **6 GB VRAM (RTX 3060 / Laptop)** | Needs >=8 GB GPU | **FLUX.1 Schnell GGUF** | **Qwen3-TTS 1.7B** / **Chatterbox** | **ACE-Step 1.5 GGUF** |
| **8 GB VRAM (RTX 4060 / 3070)** | **Wan 2.2 TI2V-5B GGUF** (offload) | **FLUX.2 Klein 4B** / **Qwen-Image 2.1 Turbo GGUF** | **Qwen3-TTS 1.7B** / **Chatterbox** | **ACE-Step 1.5 GGUF** / **Full** (offload) |
| **12 GB VRAM (RTX 3060 12G / 4070)** | **Wan 2.2 TI2V-5B GGUF** (optimal) | **FLUX.2 Klein 4B** / **Qwen-Image 2.1 Turbo GGUF** | **Qwen3-TTS 1.7B** | **ACE-Step 1.5 Full** |
| **16 GB VRAM (RTX 4080 / 5070 Ti)** | **Wan 2.2 I2V-A14B GGUF** (offload) | **FLUX.2 Dev FP8** | **Qwen3-TTS 1.7B** | **ACE-Step 1.5 Full** |
| **24-32 GB+ VRAM (RTX 3090 / 4090 / 5090)** | **Wan 2.2 I2V-A14B** / **LTX-2.5** / **Wan 2.2 Full** | **FLUX.2 Dev FP8** | **Qwen3-TTS 1.7B** | **ACE-Step 1.5 Full** |
| **Apple Silicon (M1-M4, 16-64 GB)** | **Wan 2.2 TI2V-5B GGUF** / **I2V-A14B** (MPS) | **FLUX.2 Klein 4B** (MPS) | **Chatterbox MLX 4-bit** / **Kokoro-82M** | **ACE-Step 1.5 GGUF** |

---

## Verified 16-Model Catalog

All 16 entries in [data/models.json](data/models.json) point to verified Hugging Face repositories and upstream GitHub repos.

### 01. Video (Replaces Sora, Runway, Kling, Veo)

| Model | VRAM (Min / Rec) | Disk | License | Commercial | Links |
|---|---|---|---|---|---|
| **Wan 2.2 TI2V-5B (GGUF)** | 8 / 12 GB | 6.5 GB | Apache-2.0 | Yes | [Hugging Face](https://huggingface.co/QuantStack/Wan2.2-TI2V-5B-GGUF) · [GitHub](https://github.com/Wan-Video/Wan2.2) |
| **HunyuanVideo 1.5 (GGUF 480p/720p)** | 12 / 16 GB | 10.0 GB | Hunyuan-Community | No (EU/UK/KR restricted) | [Hugging Face](https://huggingface.co/jayn7/HunyuanVideo-1.5_T2V_480p-GGUF) · [GitHub](https://github.com/Tencent-Hunyuan/HunyuanVideo-1.5) |
| **Wan 2.2 I2V-A14B MoE (GGUF)** | 16 / 24 GB | 15.0 GB | Apache-2.0 | Yes | [Hugging Face](https://huggingface.co/QuantStack/Wan2.2-I2V-A14B-GGUF) · [GitHub](https://github.com/Wan-Video/Wan2.2) |
| **Wan 2.2 Full ComfyUI Pack** | 24 / 32 GB | 28.0 GB | Apache-2.0 | Yes | [Hugging Face](https://huggingface.co/Comfy-Org/Wan-2.2) · [GitHub](https://github.com/Wan-Video/Wan2.2) |
| **LTX-2.5 (Native Audio + Video)** | 24 / 32 GB | 24.0 GB | LTX-Community | Yes (<$10M rev) | [Hugging Face](https://huggingface.co/Lightricks/LTX-2.5) · [GitHub](https://github.com/Lightricks/LTX-Video) |

Starter workflow included: [workflows/video_wan22_ti2v_5b.json](workflows/video_wan22_ti2v_5b.json)

### 02. Image (Replaces Midjourney, Ideogram, DALL-E, Nano Banana)

| Model | VRAM (Min / Rec) | Disk | License | Commercial | Links |
|---|---|---|---|---|---|
| **FLUX.1 Schnell (GGUF)** | 6 / 8 GB | 7.0 GB | Apache-2.0 | Yes | [Hugging Face](https://huggingface.co/city96/FLUX.1-schnell-gguf) · [GitHub](https://github.com/black-forest-labs/flux) |
| **FLUX.2 Klein 4B** | 8 / 12 GB | 8.5 GB | Apache-2.0 | Yes | [Hugging Face](https://huggingface.co/Comfy-Org/Flux-2-Klein-4B) · [GitHub](https://github.com/black-forest-labs/flux2) |
| **Qwen-Image 2.1 Turbo (GGUF)** | 8 / 12 GB | 8.0 GB | Qwen-Community | Check model card | [Hugging Face](https://huggingface.co/unsloth/Qwen-Image-2.1-Turbo-GGUF) · [GitHub](https://github.com/QwenLM/Qwen-Image) |
| **FLUX.2 Dev (FP8 Mixed)** | 16 / 24 GB | 22.0 GB | BFL-Non-Commercial | No | [Hugging Face](https://huggingface.co/Comfy-Org/Flux-2-Dev) · [GitHub](https://github.com/black-forest-labs/flux2) |

Starter workflows included: [workflows/image_flux2_klein_4b.json](workflows/image_flux2_klein_4b.json) · [workflows/image_qwen21_turbo.json](workflows/image_qwen21_turbo.json)

### 03. Voice Cloning & TTS (Replaces ElevenLabs, Cartesia, OpenAI Voice)

| Model | VRAM (Min / Rec) | Disk | License | Commercial | Links |
|---|---|---|---|---|---|
| **Kokoro-82M (ONNX CPU/GPU)** | 0 / 0 GB | 0.4 GB | Apache-2.0 | Yes | [Hugging Face](https://huggingface.co/onnx-community/Kokoro-82M-v1.0-ONNX) · [GitHub](https://github.com/hexgrad/kokoro) |
| **Qwen3-TTS 0.6B (GGUF)** | 0 / 4 GB | 1.5 GB | Apache-2.0 | Yes | [Hugging Face](https://huggingface.co/Serveurperso/Qwen3-TTS-GGUF) · [GitHub](https://github.com/QwenLM/Qwen3-TTS) |
| **Qwen3-TTS 1.7B Base** | 4 / 8 GB | 3.6 GB | Apache-2.0 | Yes | [Hugging Face](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-Base) · [GitHub](https://github.com/QwenLM/Qwen3-TTS) |
| **Chatterbox (23-Lang Cloning)** | 4 / 8 GB | 2.5 GB | MIT | Yes | [Hugging Face](https://huggingface.co/ResembleAI/chatterbox) · [GitHub](https://github.com/resemble-ai/chatterbox) |
| **F5-TTS (Flow-Matching Cloning)** | 4 / 6 GB | 1.8 GB | MIT Code / Check Weights | No (CC-BY-NC weights) | [Hugging Face](https://huggingface.co/SWivid/F5-TTS) · [GitHub](https://github.com/SWivid/F5-TTS) |

### 04. Music (Replaces Suno, Udio)

| Model | VRAM (Min / Rec) | Disk | License | Commercial | Links |
|---|---|---|---|---|---|
| **ACE-Step 1.5 (GGUF)** | 6 / 8 GB | 4.5 GB | MIT | Yes | [Hugging Face](https://huggingface.co/Serveurperso/ACE-Step-1.5-GGUF) · [GitHub](https://github.com/ace-step/ACE-Step-1.5) |
| **ACE-Step 1.5 Full (ComfyUI Native)** | 8 / 12 GB | 7.5 GB | Apache-2.0 | Yes | [Hugging Face](https://huggingface.co/Comfy-Org/ACE-Step-1.5) · [GitHub](https://github.com/ace-step/ACE-Step-1.5) |

Starter workflow included: [workflows/music_ace_step_15.json](workflows/music_ace_step_15.json)

---

## CLI Reference

```bash
python umedia.py scan                                  # OS, CPU, RAM, disk, GPU/VRAM, installed tools
python umedia.py recommend                             # Best stack across video, image, voice, music
python umedia.py recommend --vram 8 --backend cuda     # Simulate an 8 GB NVIDIA rig
python umedia.py recommend --commercial-only           # Exclude non-commercial weights
python umedia.py catalog --task voice                  # Filter catalog by pillar or --search keyword
python umedia.py plan --vram 12 --os windows           # Print full PowerShell setup & hf download steps
python umedia.py setup --dir ./studio                  # Create ./studio, copy workflows, write download script
python umedia.py doctor                                # Verify Python, git, ffmpeg, hf CLI, GPU, disk
```

Add `--json` to any command for machine-readable output.

---

## Honest Notes & Licenses

- **Commercial licensing varies per weight.** Use `--commercial-only` whenever building client or commercial pipelines. Specifically: `FLUX.2 Dev` is non-commercial (`BFL-Non-Commercial`), `HunyuanVideo 1.5` restricts commercial deployment in the EU, UK, and South Korea, `F5-TTS` base checkpoints typically carry `CC-BY-NC` terms, `Qwen-Image 2.1` uses a custom community license, and `LTX-2.5` is free commercially under $10M annual revenue.
- **No magic CPU video.** Real-time local video and 16B+ image models require 6-24 GB+ VRAM (or unified memory on Apple Silicon). On CPU-only laptops, `umedia.py` honestly marks video/image models as `NEEDS MORE VRAM` and routes you to real-time CPU-capable voice (`Kokoro-82M` / `Qwen3-TTS 0.6B GGUF`) and music fallback (`ACE-Step 1.5 GGUF`).
- **Local means no corporate prompt nanny, not exemption from law.** Running open weights locally removes cloud censorship and third-party logging. You are still responsible for following copyright, consent (especially for voice cloning), and local laws.
