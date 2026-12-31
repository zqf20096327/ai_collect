---
license: cc-by-nc-4.0
base_model: k2-fsa/OmniVoice
datasets:
  - MauriAI-lab/hassaniya-read-speech-v1
language:
  - ar
  - mey
library_name: peft
pipeline_tag: text-to-speech
tags:
  - omnivoice
  - hassaniya
  - arabic
  - mauritania
  - lora
  - peft
  - voice-cloning
  - tts
---

# OmniVoice Hassaniya Arabic TTS (LoRA Fine-Tune)

A **LoRA parameter-efficient fine-tune** of [`k2-fsa/OmniVoice`](https://huggingface.co/k2-fsa/OmniVoice) adapted for **Hassaniya Arabic (`mey`)** and Mauritanian oratorical speech using [`MauriAI-lab/hassaniya-read-speech-v1`](https://huggingface.co/datasets/MauriAI-lab/hassaniya-read-speech-v1), designed to run end-to-end on a single **Google Colab T4 GPU (16GB VRAM)**.

The repository includes an end-to-end pipeline for:
1. Automated Hassaniya audio cleaning, silence trimming, and 24 kHz resampling.
2. T4-safe `fp16` + `sdpa` LoRA fine-tuning with Google Drive checkpointing every 300 steps.
3. Gemini-powered Hassaniya phonetic & full-Tashkeel preprocessing (`phonetic_optimizer.py`).
4. Studio mastering (`postprocess_audio.py`) to `-16.0 LUFS` with 80 Hz high-pass filtering, gentle denoising, and soft-knee compression.
5. Generating a full-length historical address in the calm, authoritative voice of **President Mokhtar Ould Daddah**.

---

## Model Architecture

- **Base Model:** `k2-fsa/OmniVoice` (discrete non-autoregressive diffusion language model initialized from `Qwen/Qwen3-0.6B`, 8 acoustic codebooks).
- **Audio Codec / Tokenizer:** `eustlb/higgs-audio-v2-tokenizer` (24,000 Hz native sample rate).
- **Language Adaptation Strategy:** Initializes from OmniVoice's `arb` Arabic phonetic prior (`language_id="arb"`) and adapts Hassaniya prosody, vowelization, and acoustic token mappings via LoRA + trainable audio I/O layers.

---

## Dataset & Automated Cleaning Pipeline

Trained on [`MauriAI-lab/hassaniya-read-speech-v1`](https://huggingface.co/datasets/MauriAI-lab/hassaniya-read-speech-v1) (~900 read-speech FLAC clips, ~4.36 hours, 16 kHz mono across 5 speakers).

Before audio tokenization, `train_omnivoice_hassaniya.ipynb` executes an automated quality filter:
- **Integrity Check:** Safe per-sample byte decoding (`Audio(decode=False)`) to discard corrupted or non-finite audio without crashing.
- **Transcript Filtering:** Drops empty/whitespace transcripts, normalizes Unicode (`NFC`), and strips zero-width control characters.
- **Silence Trimming:** Strips leading and trailing silence using `librosa.effects.trim(..., top_db=28)`.
- **Duration Window:** Retains clips strictly within **`1.5s – 15.0s`** to ensure clean prosodic alignment and prevent T4 OOM spikes.
- **Resampling & Headroom:** Resamples to OmniVoice's native **24,000 Hz** (`soxr_hq`) with `-1.0 dBFS` peak headroom.
- **Split:** 95% train / 5% dev WebDataset shards.

---

## LoRA & Training Configuration

| Parameter | Value |
| :--- | :--- |
| **Hardware Target** | Google Colab T4 (16GB VRAM, `sm_75`) |
| **Precision** | `fp16` (`mixed_precision: "fp16"`) |
| **Attention Backend** | `sdpa` (T4-safe fallback from `flex_attention`) |
| **LoRA Rank (`lora_r`)** | `16` |
| **LoRA Alpha (`lora_alpha`)** | `32` |
| **LoRA Dropout** | `0.05` |
| **Target Modules** | `q_proj`, `k_proj`, `v_proj`, `o_proj`, `gate_proj`, `up_proj`, `down_proj` |
| **Modules to Save** | `audio_embeddings`, `audio_heads` |
| **Training Steps** | `1,800` |
| **Batch Size** | `batch_tokens=4096`, `gradient_accumulation_steps=8` (32,768 tokens/step) |
| **Optimizer & LR** | `learning_rate=1e-4`, `weight_decay=0.01`, `max_grad_norm=1.0` |
| **LR Scheduler** | `cosine` with `5%` warmup (`warmup_ratio=0.05`) |
| **Checkpointing** | Saved to Google Drive every `300` steps |

---

## Repository Structure

```text
naib-hassaniya-tts/
├── train_omnivoice_hassaniya.ipynb   # End-to-end T4 Colab training, inference & HF publish notebook
├── phonetic_optimizer.py             # google-genai (gemini-2.5-flash) Tashkeel & pause optimizer
├── postprocess_audio.py              # 80Hz HPF, denoise, compression & -16 LUFS mastering
└── README.md                         # Model card & technical documentation
```

---

## Quickstart Inference

### 1. Install Dependencies
```bash
pip install "omnivoice[lora]" peft soundfile librosa google-genai noisereduce pydub pyloudnorm scipy
```

### 2. Optimize Text with Full Tashkeel & Pause Markers
```bash
export GEMINI_API_KEY="your-gemini-api-key"
python phonetic_optimizer.py --output optimized_speech.txt --print-chunks
```

### 3. Generate Speech with the LoRA Adapter
```python
import torch
import soundfile as sf
from omnivoice import OmniVoice, OmniVoiceGenerationConfig
from peft import PeftModel

model = OmniVoice.from_pretrained(
    "k2-fsa/OmniVoice",
    device_map="cuda:0",
    dtype=torch.float16,
    attn_implementation="sdpa",
)
model = PeftModel.from_pretrained(model, "lebatt1212/omnivoice-hassaniya-lora")
model = model.merge_and_unload()

config = OmniVoiceGenerationConfig(
    num_step=32,
    guidance_scale=2.2,
    position_temperature=2.5,
    class_temperature=0.35,
    speed=0.92,
    denoise=True,
)

audio = model.generate(
    text="بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ، أَيُّهَا الْمُوَاطِنُونَ...",
    language="arb",
    ref_audio="reference_speaker_24k.wav",
    generation_config=config,
)

wav = audio[0].detach().cpu().float().numpy()
sf.write("raw_speech.wav", wav, 24000, subtype="PCM_16")
```

### 4. Studio Mastering to `-16 LUFS`
```bash
python postprocess_audio.py \
  --input raw_speech.wav \
  --output mokhtar_ould_daddah_mastered.wav \
  --mp3 mokhtar_ould_daddah_mastered.mp3
```

---

## License & Responsible Use

- The dataset `MauriAI-lab/hassaniya-read-speech-v1` is licensed under **CC BY-NC 4.0** (non-commercial research and educational use).
- Historical voice synthesis of public figures (such as President Mokhtar Ould Daddah) is intended strictly for historical, cultural, educational, and challenge evaluation purposes, and should always be clearly disclosed as AI-generated audio.
