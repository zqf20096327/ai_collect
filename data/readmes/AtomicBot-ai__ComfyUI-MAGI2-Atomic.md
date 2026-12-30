<img src="docs/logo.png" width="72" alt="Atomic Chat">
<a name="atomic-magi-2-for-comfyui"></a>

# Run MAGI-2 482B locally in ComfyUI on a single NVIDIA GPU

**ComfyUI-MAGI2-Atomic** streams quantized weights from RAM and NVMe. We ran the same Linux CUDA build on each GPU separately with **Q3 W3A8**, 640 × 352, 16 steps and no LoRA. Each clip lasts 5.2 seconds at 12.5 fps with 44.1 kHz stereo audio.

[**Install the node**](#install) · [Q3 files and checksums](https://huggingface.co/AtomicChat/MAGI-2-W3A8#how-to-run) · [12 GB workflow](benchmarks/rtx-5070-q3/workflow.json) · [Watch the 5070 result](https://raw.githubusercontent.com/AtomicBot-ai/ComfyUI-MAGI2-Atomic/main/benchmarks/rtx-5070-q3/red-panda.mp4)

| GPU | Output | Time to MP4 | Peak GPU memory | Host RAM |
|---|---|---:|---:|---|
| [RTX 5070 12 GB](benchmarks/rtx-5070-q3/) | One clip | **11m 23s** | 7.80 GiB | 27.12 GB peak during the graph |
| [RTX 5090 32 GB](https://huggingface.co/AtomicChat/MAGI-2-W3A8#same-q3-weights-same-rtx-5090) | Four clips in one batch | **6m 44s total** | 26.72 GiB | 178.8 GiB available |

Both times include MP4 export and exclude downloads, compilation and ComfyUI startup.

**RTX 5070 memory and storage.** Host RAM peaked at 46.63 GB during setup under a 91.67 GB limit. Both RAM peaks include file cache. Allow about 234 GB for the full Q3 file set, including companion models, plus working space on a fast NVMe drive. The denoiser read 3.11 TB over the 16 steps.

**RTX 5090 batch.** The **4.83× speedup** applies only to the sampler, including initialization. [MAGI-2-ComfyUI](https://github.com/alisson-anjos/MAGI-2-ComfyUI/tree/1c3e9d2c3246bc332a4f85fb1e9d73ad475780c8) took **31m 12s** with its 3-bit fallback. Atomic took **6m 27s**. We ran each implementation once with the same four prompts, Q3 weights and RTX 5090. [Benchmark protocol](benchmarks/rtx-5090-q3/).

[**Watch the four pairs**](https://github.com/AtomicBot-ai/ComfyUI-MAGI2-Atomic/releases/download/v0.1.0/Atomic-MAGI-2-Q3-comparison.mp4) · [Interactive viewer ZIP](https://github.com/AtomicBot-ai/ComfyUI-MAGI2-Atomic/releases/download/v0.1.0/Atomic-MAGI-2-viewer.zip) · [RTX 5090 benchmarks](benchmarks/) · [Checkpoint access](#weights)

[![The same dragon prompt on MAGI-2-ComfyUI and Atomic. Q3 sampler times for four videos on one RTX 5090.](docs/benchmark.jpg)](https://github.com/AtomicBot-ai/ComfyUI-MAGI2-Atomic/releases/download/v0.1.0/Atomic-MAGI-2-Q3-comparison.mp4)

Upstream used up to 18.93 GiB of GPU memory. We added its separate timings for encoding, sampling, decoding and export to get 31m 26s. We timed the Atomic graph continuously.

> **Non-commercial use only under the [MAGI Model Community License](LICENSE).** Use by a for-profit entity including internal evaluation requires prior written authorization from Sand AI. Sections III–V and Annex 1 apply, including restrictions on redistribution, training other models and acceptable use. [Notice](NOTICE) · [Modifications](CHANGES.md)

## Install

The same Linux x86-64 build ran on the RTX 5070 (12 GB) and RTX 5090 (32 GB), both SM 120, with Python 3.12 and PyTorch 2.11.0+cu128. The archive filename refers to the first test machine. For another GPU, build for its CUDA architecture and verify kernel compatibility. Use the [prebuilt archive](https://github.com/AtomicBot-ai/ComfyUI-MAGI2-Atomic/releases) with the matching environment or build from source. For the archive, verify `SHA256SUMS`, extract the node under `custom_nodes/` and install its `requirements.txt` in the ComfyUI environment.

For a source build, start in the **ComfyUI root** with its virtual environment active and CUDA Toolkit 12.8 installed. The build needs nvcc, cuBLAS, CMake 3.24+, a C++20 compiler and development headers for OpenSSL and nlohmann-json.

```bash
git clone https://github.com/AtomicBot-ai/ComfyUI-MAGI2-Atomic.git custom_nodes/ComfyUI-MAGI2-Atomic
NODE=custom_nodes/ComfyUI-MAGI2-Atomic
python -m pip install -r "$NODE/requirements.txt"
sudo apt-get install build-essential cmake libssl-dev nlohmann-json3-dev
PYTHON="$(command -v python)" CUDA_HOME=/usr/local/cuda-12.8 ATOMIC_ARCH=120 bash "$NODE/build.sh"
python -B "$NODE/tests/check_nodes.py"
```

## Weights

Download **[Q2 E8P](https://huggingface.co/AtomicChat/MAGI-2-E8P-2bit#how-to-run)**, **[Q3 W3A8](https://huggingface.co/AtomicChat/MAGI-2-W3A8#how-to-run)** or **[Q4 W4A8](https://huggingface.co/AtomicChat/MAGI-2-W4A8#how-to-run)** from Hugging Face without signing in. The GitHub release includes the engine and workflows.

| Weight format | Transformer on disk | Engine path | One MP4 on RTX 5090 |
|---|---:|---|---|
| [Q3 · W3A8](https://huggingface.co/AtomicChat/MAGI-2-W3A8) | 214.73 GB | Native INT8 MoE | [2m 49s](benchmarks/rtx-5090-single/) |
| [Q4 · W4A8](https://huggingface.co/AtomicChat/MAGI-2-W4A8) | 274.98 GB | Native INT8 MoE or Triton | [3m 58s](benchmarks/rtx-5090-single/) |
| [Q2 · QuIP# E8P](https://huggingface.co/AtomicChat/MAGI-2-E8P-2bit) | 137.27 GB | Native MMA or patched Triton | [2m 43s](benchmarks/rtx-5090-single/) |

**Single-clip test.** We ran each checkpoint once on the same RTX 5090 with identical text embeddings and initial noise. Q2 used E8P with BF16 MMA. Q3 and Q4 used INT8 MoE. [Video comparison](https://github.com/AtomicBot-ai/ComfyUI-MAGI2-Atomic/releases/download/v0.1.0/MAGI-2-RTX-5090-Q2-Q3-Q4.mp4) · [Interactive ZIP](https://github.com/AtomicBot-ai/ComfyUI-MAGI2-Atomic/releases/download/v0.1.0/MAGI-2-RTX-5090-Q2-Q3-Q4-viewer.zip) · [Protocol and metrics](benchmarks/rtx-5090-single/).

**[Quality across all 195 frames](benchmarks/rtx-5090-quality/)** · At native size, mean MUSIQ was **56.41 for Q2, 63.36 for Q3 and 63.60 for Q4**. At a 512 px long edge, the Q3–Q4 gap grew from 0.24 to 2.07 points. One prompt cannot establish equal quality. [Download the interactive charts with all three videos](https://github.com/AtomicBot-ai/ComfyUI-MAGI2-Atomic/releases/download/v0.1.0/MAGI-2-RTX-5090-quality.html).

[Earlier measurements](benchmarks/previous-runs/) used different systems and software. Only the [four-prompt Q3 comparison](benchmarks/rtx-5090-q3/) holds the checkpoint and machine fixed across the two engines. [Q4 graph](examples/Q4_16step_INT8_MoE.json) · [Q2 E8P graph](examples/Q2_16step_E8P_fused.json). E8P and QTIP have different layouts. The native Q2 path reads E8P.

Use the download and checksum instructions for your checkpoint. Keep the 672-byte `audio_latent_stats.safetensors` file directly under `models/diffusion_models/`. Reserve additional space for the companion models, temporary files and outputs.

- [Q2](https://huggingface.co/AtomicChat/MAGI-2-E8P-2bit#how-to-run) uses a single `models/diffusion_models/magi2_e8p_2bit.safetensors` file and the [E8P graph](benchmarks/rtx-5090-single/q2/workflow.json). The native path includes E8P decoding.
- [Q3](https://huggingface.co/AtomicChat/MAGI-2-W3A8#how-to-run) and [Q4](https://huggingface.co/AtomicChat/MAGI-2-W4A8#how-to-run) each have 41 shards. Keep the index, config and shards together under `models/diffusion_models/magi2_w3a8/` or `models/diffusion_models/magi2_w4a8/`. Use the [Q3 graph](benchmarks/rtx-5090-single/q3/workflow.json) or [Q4 graph](benchmarks/rtx-5090-single/q4/workflow.json).

## Companion models

Use the [Hugging Face CLI](https://huggingface.co/docs/huggingface_hub/guides/cli) from the ComfyUI root. The measured graph uses [Alissonerdx’s text encoder](https://huggingface.co/Alissonerdx/MAGI-2-ComfyUI), the [Qwen tokenizer](https://huggingface.co/Qwen/Qwen3.5-27B), [TurboVAED](https://huggingface.co/sand-ai/MAGI-2-TurboVAED) and [EAR VAE](https://huggingface.co/earlab/EAR_VAE).

```bash
hf download Alissonerdx/MAGI-2-ComfyUI qwen3.5_27b_w4a8_int.safetensors \
  --local-dir models/text_encoders
hf download Qwen/Qwen3.5-27B --include '*.json' \
  --local-dir models/text_encoders/Qwen3.5-27B
hf download sand-ai/MAGI-2-TurboVAED config.json model.safetensors \
  --local-dir models/vae/turbo_vae
hf download earlab/EAR_VAE pretrained_weight/ear_vae_44k.pyt \
  --local-dir models/vae/ear_vae
```

## Run the batch

Restart ComfyUI. For a 12 GB RTX 5070 use the [one-clip preset](benchmarks/rtx-5070-q3/workflow.json). The nodes appear under `Atomic/MAGI-2`. The [four-prompt example](examples/Q3_16step_INT8_MoE.json) is an API graph. Queue it on the local server from the ComfyUI root.

```bash
GRAPH=custom_nodes/ComfyUI-MAGI2-Atomic/examples/Q3_16step_INT8_MoE.json
python - "$GRAPH" <<'PY'
import json, sys, urllib.request
from pathlib import Path
graph = json.loads(Path(sys.argv[1]).read_text())
payload = json.dumps({"prompt": graph}).encode()
request = urllib.request.Request("http://127.0.0.1:8188/prompt", payload,
                                 {"Content-Type": "application/json"})
with urllib.request.urlopen(request, timeout=30) as reply:
    print(reply.read().decode())
PY
```

For the 5070 use `GRAPH=custom_nodes/ComfyUI-MAGI2-Atomic/benchmarks/rtx-5070-q3/workflow.json` in the first line. The one-clip graph writes to the main output folder.

The server returns a prompt ID. Find the videos in `output/video/Atomic/` when the job finishes. In node `1`, separate new prompts with a line containing only `---`. The example uses seeds 42–45, one per prompt. For fewer than 178.8 GiB of available RAM, lower `ram_cache_gib` and start with `pinned_cache_gib=0`. The pinned cache is part of the RAM cache. Lower cache limits increase disk traffic.

## Inside the sampler

- The CUDA sampler [groups tokens by expert](native/batched.cuh) across clips to process them together on INT8 Tensor Cores. Attention stays separate for each clip.
- [Expert kernels](native/experts.cu) unpack W3A8 to INT8. [Tensor Core operations](native/mma.cuh) use per-row activation scales.
- [Weight transfers](native/transfers.hpp) overlap reads from NVMe and host memory with computation.
- [The denoiser](native/denoise.cpp) runs as a native process. The ComfyUI nodes handle text encoding, orchestration, decoding and export.

Use the [two-step probe](examples/Q3_probe_INT8_MoE.json) for kernel work. Keep the schedule at 16 steps. This probe stops early and produces timing data. We measured the sampler speedup over all 16 steps of the four-prompt Q3 batch. Other formats in [examples](examples/) are experimental.

## Credits

[Sand AI](https://github.com/SandAI-org/MAGI-2) created MAGI-2. This independent fork is based on [alisson-anjos/MAGI-2-ComfyUI at 7ffebb5](https://github.com/alisson-anjos/MAGI-2-ComfyUI/tree/7ffebb578eb8de1669a228dcb903f0e00fa1f81a). The benchmark used a later [unmodified upstream commit](https://github.com/alisson-anjos/MAGI-2-ComfyUI/tree/1c3e9d2c3246bc332a4f85fb1e9d73ad475780c8). [Atomic Chat](https://github.com/AtomicBot-ai/Atomic-Chat) built the Q3 checkpoint and native sampling path.

Copyright © 2026 SANDAI PTE. LIMITED. All rights reserved.
