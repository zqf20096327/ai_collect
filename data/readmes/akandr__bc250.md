```
 ██████╗  ██████╗       ██████╗ ███████╗ ██████╗
 ██╔══██╗██╔════╝       ╚════██╗██╔════╝██╔═████╗
 ██████╔╝██║      █████╗ █████╔╝███████╗██║██╔██║
 ██╔══██╗██║      ╚════╝██╔═══╝ ╚════██║████╔╝██║
 ██████╔╝╚██████╗       ███████╗███████║╚██████╔╝
 ╚═════╝  ╚═════╝       ╚══════╝╚══════╝ ╚═════╝
```

<div align="center">

**Local LLMs on the AMD BC-250: setup, 40-CU unlock and Vulkan benchmarks**

`Zen 2 · GFX1013 ("RDNA 1.5") · 16 GB unified · Vulkan · 40 CU at 2 GHz · 107 tok/s 35B MoE · 163 tok/s hybrid-Mamba · 128K filled ctx`

[![Code: AGPL v3](https://img.shields.io/badge/Code-AGPL%20v3-blue.svg)](LICENSE)
[![Docs: CC BY-SA 4.0](https://img.shields.io/badge/Docs-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)

<img src="images/bc250-2026-12.jpg" width="600" alt="BC-250 board with a 120 mm fan on a 3D-printed duct and a CPU cooler standing on its heatsink">

*The BC-250 in its December 2026 setup: a Noctua NF-F12 iPPC 3000 PWM on a 3D-printed [shell case by onemorecap](https://www.printables.com/model/1228207-asrock-amd-bc-250-shell-case), sealed with electrical tape, plus an old stock AMD CPU cooler standing on the exposed part of the heatsink.*

</div>

> A guide to running large language models on the AMD BC-250, a crypto-mining board built around AMD's Cyan Skillfish APU (Zen 2 CPU, GFX1013 GPU, 16 GB of shared GDDR6). The board runs headless with a community-patched BIOS.
>
> Inference runs on Vulkan. AMD's ROCm does not ship support for this GPU; it works with patches, documented in [bc250-rocm](https://github.com/akandr/bc250-rocm). The factory firmware enables 24 of the 40 compute units, and a community kernel patch enables the rest (§3.9).

## ░░ Start here

| You want to | Go to |
|-------------|-------|
| Set up a board | [§1](#1-hardware-overview): BIOS; [§3.1–§3.7](#3-ollama--vulkan-setup): Ollama, memory limits, swap |
| Then set up today's configuration | [§3.9](#39-40-cu-unlock-community-patch--optional): 40 CUs; [§3.12](#312-gpu-clock-range): GPU clock; [§3.10](#310-llamacpp-server-december-2026-build): llama.cpp |
| Find the speed of a model | [Current results](#-current-results-december-2026) below; all 29 models in [§B15.3](#b153-speed-at-2000-mhz-and-40-cu); Ollama in [§B15.6](#b156-ollama-04026); models missing there: June 2026 speeds in [§4.1](#41-compatibility-table) and [§B3](#b3-generation-speed) |
| Find the context limit of a model | Models added in December: [§B15.4](#b154-context-limits-and-needle-recall-of-the-added-models); the others: sizes run in December in [§B15.3](#b153-speed-at-2000-mhz-and-40-cu), June 2026 limits in [§4.5](#45-extended-context-benchmark--filled-context-verification) and [§B9.2](#b92-filled-context-ladder-at-40-cu) |
| Upgrade Ollama | [§3.11](#311-upgrading-ollama-beyond-0200) |
| Fix a problem | [§10](#10-troubleshooting) |
| Look up the June 2026 measurements (the configuration of the paper) | [Part III](#part-iii--june-2026-record) |
| See the services that run on the board | [Part IV](#part-iv--services-ai-stack--monitoring) |

---

## ░░ Current results (December 2026)

2000 MHz GPU clock, 40 CU, `llama-server` from the llama.cpp build of §3.10, Q4_0 KV cache. Each cell is prefill / generation in tok/s; "(new)" marks models added in December:

| Model | Quant | Short prompt | 16K context | Longest context in §B15.3 |
|---|---|:---:|:---:|:---:|
| Granite 4.0-H Tiny | Q4\_K\_M | 1013 / **163** | 2176 / 153 | 1964 / 134 (64K) |
| MiniCPM5 15B-A2.5B (new) | Q4\_K\_M | 839 / **140** | 1021 / 116 | 322 / 53 (128K) |
| Qwen3.6 35B-A3B | IQ2\_M | 631 / **107** | 1005 / 97 | 649 / 81 (64K) |
| Ornith 1.5 35B-A3B (new) | IQ2\_M | 584 / **103** | 976 / 96 | 627 / 80 (64K) |
| Qwen4 35B-A3B (new) | UD-IQ2\_XXS | 529 / **77** | 840 / 73 | 742 / 65 (128K) |
| Qwen3.5 9B | Q4\_K\_M | 496 / **60** | 584 / 57 | 534 / 53 (32K) |
| Granite 4.2 8B (new) | Q4\_K\_M | 497 / **59** | 456 / 45 | 369 / 37 (32K) |
| Qwen3 14B | Q4\_K\_M | 316 / **37** | 281 / 30 | 243 / 26 (32K) |
| Muse Glimmer 1.5 30B (new) | IQ3\_XXS | 167 / **24** | 186 / 23 | 181 / 23 (32K) |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/charts/2ghz-generation-dark.svg">
  <img src="images/charts/2ghz-generation-light.svg" alt="Generation speed of all 29 models with a short prompt: mixture-of-experts models from 46 to 163 tokens per second, dense models from 21 to 60">
</picture>

- **Long context:** Qwen4 35B-A3B returned both codes planted in a prompt of 192,400 tokens (one run, unpatched llama.cpp, §B15.4).
- **Generation against June 2026** (40 CU at 1500 MHz): Qwen3.6 35B-A3B 78.0 → 107 tok/s, Granite 4.0-H Tiny 129.2 → 163 tok/s. The clock alone gives 1.11× generation and 1.25× prefill (medians, §B15.2); §B15.5 lists the effect of each software change.
- **Ollama 0.40.26 against 0.20.0** (23 models, §B15.6): prefill 1.40×, generation 1.04× in the median. Read [§3.11](#311-upgrading-ollama-beyond-0200) before upgrading.

All figures in this document were measured on one board. Other boards, drivers or firmware may give different results (§11).

<details><summary><b>Quick glossary: LLM inference terms used in this document</b></summary>

| Term | What it means |
|------|---------------|
| **LLM** | Large Language Model: a neural network trained on text that generates responses token by token. |
| **Token** | The basic unit LLMs operate on. Roughly ¾ of a word in English. "Hello world" ≈ 2 tokens. |
| **tok/s** | Tokens per second. For generation, the rate at which output tokens are produced. |
| **Parameters (3B, 14B, 35B)** | Number of trained weights. More parameters generally mean better quality, more memory and slower inference. |
| **Quantization (Q4_0, IQ2_M, Q4_K_M)** | Storing model weights in fewer bits. Q4 = 4 bits per weight (~4× smaller). IQ2_M ≈ 2.5 bits (~6× smaller). Trades precision for memory. |
| **GGUF** | File format for quantized models (from llama.cpp). Contains weights and metadata. |
| **Context window** | How many tokens the model can process at once (prompt + response). 64K context ≈ 48K words. |
| **Filled context** | A prompt that occupies most of the context window. A large window with a short prompt only shows that the memory can be allocated. |
| **KV cache** | Key-value cache: per-token working memory of the attention layers. Grows linearly with context length. |
| **Prefill** | Phase where the model processes the entire prompt before generating the first output token. |
| **Generation** | Phase where the model produces output tokens one at a time (also called decode). |
| **TTFT** | Time To First Token: wall-clock delay from sending a prompt to receiving the first output token. |
| **MoE (Mixture of Experts)** | Architecture where only a subset of parameters is active per token. A 35B/3B MoE has 35B parameters in total and 3B active per token. |
| **CU (Compute Unit)** | GPU processing block. The BC-250 die has 40 physical CUs; factory firmware masks 16 of them, leaving 24 active by default. |
| **UMA** | Unified Memory Architecture: CPU and GPU share the same physical RAM pool. |
| **Ollama** | Local LLM inference server. Wraps llama.cpp with an HTTP API. |
| **oberon governor** | Userspace daemon that sets GPU clock and voltage on Cyan Skillfish APUs (§3.12). |
| **Flash attention** | An attention implementation that does not materialize the full attention matrix and so needs far less memory. Enabled with `OLLAMA_FLASH_ATTENTION=1` (Ollama) or `-fa on` (llama.cpp). |
| **Physical batch (`-ub`)** | Number of prompt tokens llama.cpp sends through the GPU in one pass during prefill. |
| **Hybrid Mamba / SSM** | An architecture (for example Granite 4.0-H) that replaces most attention layers with state-space blocks, whose memory and per-token cost stay roughly constant as the context grows. Such models lose less speed at long context (§B6.4). |
| **Roofline / ridge point** | A performance model with two ceilings, compute (FLOP/s) and memory bandwidth (GB/s); the achievable speed is the lower of the two. The ridge point is where they cross: a workload left of it is memory-bound, right of it compute-bound. |
| **Arithmetic intensity (AI)** | Floating-point operations per byte read from memory (FLOP/byte). Token generation reads every active weight once per token, so its intensity is low and it falls in the memory-bound regime. |
| **Needle retrieval** | A long-context test: a unique fact (the needle) is placed inside a long filler prompt and the model is asked for it (also called needle recall). In the June 2026 tables "5/5" means that all five planted needles were returned; the fractions in §B15.4 count requests. |
| **MXFP4** | A 4-bit floating-point weight format with a shared per-block exponent, used by gpt-oss. Ollama 0.20.0 runs it slower than llama.cpp does (§B8.1). |

</details>

---

## ░░ Contents

| § | Section | Contents |
|:---:|---------|------------------|
| | **`PART I ─ HARDWARE & SETUP`** | |
| [1](#1-hardware-overview) | Hardware Overview | Specs, memory architecture, 40 physical CUs |
| [2](#2-driver--compute-stack) | Driver & Compute Stack | Vulkan, ROCm, OpenCL status |
| [3](#3-ollama--vulkan-setup) | Ollama + Vulkan Setup | Install, memory tuning, 40-CU unlock, llama.cpp build, Ollama upgrade, GPU clock |
| | **`PART II ─ BENCHMARKS, DECEMBER 2026`** | |
| [B15](#b15-december-2026-results-2-ghz-40-cu) | December 2026 Results | 2 GHz and 40 CU: method, all models, context limits, Ollama 0.40.26 |
| | **`PART III ─ JUNE 2026 RECORD`** | |
| [4](#4-models--benchmarks-stock-24-cu), [B1–B14](#part-iii--june-2026-record) | June 2026 measurements | Sections listed below the table |
| | **`PART IV ─ SERVICES`** | |
| [5](#5-signal-chat-bot) | Signal Chat Bot | Chat, vision, audio transcription, smart routing |
| [6](#6-image-generation) | Image Generation | FLUX.2-klein-9B, synchronous pipeline |
| [7](#7-netscan-ecosystem) | Netscan Ecosystem | 330 jobs, queue-runner v7, 130-page dashboard |
| [8](#8-career-intelligence) | Career Intelligence | Two-phase scanner, salary, patents |
| | **`PART V ─ REFERENCE`** | |
| [9](#9-repository-structure) | Repository Structure | File layout, deployment paths |
| [10](#10-troubleshooting) | Troubleshooting | Common issues and fixes |
| [11](#11-known-limitations) | Known Limitations | Scope and caveats of the measurements |
| [12](#12-software-versions) | Software Versions | Versions of all components |
| [13](#13-references) | References | Upstream projects and models |

<details><summary><b>Sections of the June 2026 record</b></summary>

| § | Section | Contents |
|:---:|---------|------------------|
| [4](#4-models--benchmarks-stock-24-cu) | Models & Benchmarks | Compatibility table, context scaling, Ollama vs llama.cpp, MoE vs dense |
| [B1](#b1-methodology) | Methodology | Phase protocol, passes A–H, working-set guard, cohort |
| [B2](#b2-statistical-validation) | Statistical Validation | CV ≤ 0.36%, n=3 basis |
| [B3](#b3-generation-speed) | Generation Speed | tok/s, prefill, TTFT, VRAM (24 CU) |
| [B4](#b4-quality-assessment) | Quality Assessment | 5 tasks × 3 runs, 32 models |
| [B5](#b5-context-scaling--filled-context) | Context Scaling | Context ceilings of the 31-model cohort |
| [B6](#b6-long-context-quality) | Long-Context Quality | Fact retrieval, multi-hop, synthesis, 5-needle |
| [B7](#b7-cold-start-timing) | Cold-Start Timing | Load speed, TTFT, latency by state |
| [B8](#b8-quantization-impact) | Quantization Impact | Q4_K_M vs Q8_0, KV cache types, MXFP4 |
| [B9](#b9-40-cu-unlock--detailed-results) | 40-CU Unlock Results | A/B table, filled-context ladder, power |
| [B10](#b10-roofline-analysis) | Roofline Analysis | 357 GB/s, 10.9 FLOP/byte ridge, decode placement |
| [B11](#b11-clock-thermal--power-telemetry) | Clock, Thermal & Power | oberon governor, clock range, power and temperature |
| [B11a](#b11a-vulkan-heap-placement-cliff) | Vulkan Heap Placement | `GGML_VK_PREFER_HOST_MEMORY` A/B |
| [B11b](#b11b-concurrent-inference-contention) | Concurrent Inference | Two llama.cpp processes on one board |
| [B12](#b12-image-generation-benchmarks) | Image Generation | 8 models, resolution scaling, video, upscaling |
| [B13](#b13-jucs-revision--configuration-dependency-validations) | J.UCS Revision Validations | KV quality, decode window, flash attention |
| [B14](#b14-model-recommendations) | Model Recommendations | Model per use case (June 2026 data) |

</details>

---

# `PART I` — Hardware & Setup

## 1. Hardware Overview

The AMD BC-250 is a crypto-mining board built by ASRock Rack around AMD's Cyan Skillfish APU: a Zen 2 CPU (6c/12t) and a GFX1013 GPU with 16 GB of unified GDDR6 memory. The silicon is widely associated with the hardware family of Sony's PS5 APU (Oberon). According to reseller listings and community discussion, the boards ran in multi-board rack mining systems and reached the second-hand market after the racks were decommissioned.

> **GFX1013 and RDNA 2:** the BC-250's Cyan Skillfish (`gfx1013`) has the GFX10.1 instruction set with ray-tracing extensions otherwise found in RDNA 2 (GFX10.3, `gfx1030` and later), which is where the community label "RDNA 1.5" comes from. The label is informal and AMD does not use it.

> **BIOS:** this setup uses a community-patched BIOS ([AMD BC-250 docs](https://elektricm.github.io/amd-bc250-docs/)), which unlocks dynamic VRAM allocation and the chipset configuration menus.

| Component | Details |
|-----------|---------|
| **CPU** | Zen 2: 6c/12t |
| **GPU** | Cyan Skillfish: "RDNA 1.5" (informal), `GFX1013` |
| **Physical CUs** | **40 total**: 24 active stock (factory harvest mask), **40 active after community unlock** (see §3.9) |
| **Shader Processors** | 1536 SPs stock · 2560 SPs after 40-CU unlock |
| **Memory** | **16 GB GDDR6 unified** (soldered to the board, 256-bit bus), shared CPU/GPU |
| **VRAM** | 512 MiB BIOS-carved framebuffer (same physical UMA pool) |
| **GTT** | 14.8 GiB with `ttm.pages_limit=4194304` (§3.3), ~7.4 GiB by default |
| **Vulkan total** | 15.3 GiB: GTT plus the 512 MiB carve-out. June 2026 sizes: [Memory layout](#memory-layout-after-tuning) |
| **Storage** | 475 GB NVMe |
| **OS** | Fedora 44, kernel 7.2.5, headless (Fedora 43, kernel 6.18.9 in the June 2026 measurements) |
| **Kernel command line** | `ttm.pages_limit=4194304` (§3.3) and `mitigations=off`; the December `amdgpu` options are in §B15.1 |
| **TDP** | 220 W board nameplate. SMU `power1_average` during inference in June 2026: 52 W mean, 119 W peak (uncalibrated sensor, §B11). |
| **CPU governor** | `performance` on kernel 6.18; fixed clock of about 3.5 GHz on kernel 7.2.5 (§3.8) |
| **GPU governor** | `oberon`, 1000–2000 MHz (§3.12). `force_performance_level` accepts only `auto`; manual tier pins return `EINVAL`. |

### Unified memory architecture

CPU and GPU share the same 16 GB physical pool. "100% GPU offload" means that the model weights and the KV cache are in GTT pages which the GPU reads directly, without a copy over PCIe. Larger models run only after one kernel parameter is raised, `ttm.pages_limit=4194304` (§3.3). It lifts two caps of about 7.4 GiB: the GTT size of the `amdgpu` driver and the limit of the kernel's TTM memory manager.

After tuning, Vulkan reports two heaps, device-local and host-visible, backed by the same memory (sizes in [Memory layout](#memory-layout-after-tuning)). The 35B-A3B MoE then runs at a filled 64K context.

---

## 2. Driver & Compute Stack

| Layer | Status | Notes |
|-------|:------:|-------|
| **amdgpu kernel driver** | ✅ | Auto-detected, firmware loaded |
| **Vulkan (RADV/Mesa)** | ✅ | Mesa 26.1.8, Vulkan 1.4.354 (Mesa 25.3.4, Vulkan 1.4.328 in June 2026) |
| **ROCm / HIP** | ⚠️ | Not usable as shipped; works on kernels 6.18.9 to 7.2.5 with patches and a specific configuration. Details in [bc250-rocm](https://github.com/akandr/bc250-rocm) |
| **OpenCL (rusticl)** | ⚠️ | Not usable in this configuration |

**Why stock ROCm fails:** LLVM lists GFX1013 as a `rocm-amdhsa` target, but AMD's ROCm userspace (rocBLAS/Tensile) ships no GFX1013 solution libraries. They can be built natively for GFX1013.

Since August 2026 ROCm works on this board with a corrected TLB flush, hardware scheduling, the 40-CU unlock and a flush-on-unmap workaround. GEMM, PyTorch matmul, FP64 and llama.cpp inference give verified results.

In llama.cpp (40 CU, 1500 MHz, empty context) ROCm prefills at 0.96–1.29× and generates at 0.82–0.99× the Vulkan rate. Vulkan also reaches a 1.17–2.27× longer context, needs no kernel patches and remains the default here.

<details>
<summary><b>▸ HSA_OVERRIDE_GFX_VERSION was not used</b></summary>

Setting `HSA_OVERRIDE_GFX_VERSION=10.3.0` makes ROCm treat the GPU as `gfx1030`. The BC-250 has the GFX10.1 instruction set and `gfx1030` is GFX10.3, so code compiled for that target may compute wrong results without an error. This path was not pursued.

</details>

<details>
<summary>▸ Verification commands</summary>

```bash
vulkaninfo --summary
# → GPU0: AMD BC-250 (RADV GFX1013), Vulkan 1.4.354, INTEGRATED_GPU

cat /sys/class/drm/card*/device/mem_info_gtt_total     # → 15935025152 on kernel 7.2.5 (14.8 GiB); 17179869184 on kernel 6.18.9 (16 GiB)
cat /sys/module/amdgpu/parameters/bc250_cc_write_mode  # → 3 with the 40-CU unlock, 0 without it; no such file with the stock module
journalctl -k -b 0 | grep active_cu_number            # → active_cu_number 24 (or 40)
```

The GPU is `card1` on kernel 6.18.9 and `card0` on kernel 7.2.5; scripts should not hard-code the card number.

</details>

---

## 3. Ollama + Vulkan Setup

### 3.1 Install and enable Vulkan

```bash
# Pins 0.20.0, the version of the June 2026 record; 0.40.26 prefills faster but needs one more setting (§3.11)
curl -fsSL https://ollama.com/install.sh | OLLAMA_VERSION=0.20.0 sh

sudo mkdir -p /etc/systemd/system/ollama.service.d
cat <<EOF | sudo tee /etc/systemd/system/ollama.service.d/override.conf
[Service]
Environment=OLLAMA_VULKAN=1
Environment=OLLAMA_KEEP_ALIVE=30m
Environment=OLLAMA_MAX_LOADED_MODELS=1
Environment=OLLAMA_FLASH_ATTENTION=1
Environment=OLLAMA_GPU_OVERHEAD=0
Environment=OLLAMA_CONTEXT_LENGTH=65536
Environment=OLLAMA_MAX_QUEUE=4
OOMScoreAdjust=-1000
Environment=OLLAMA_KV_CACHE_TYPE=q4_0
EOF
sudo systemctl daemon-reload && sudo systemctl restart ollama
```

> `OOMScoreAdjust=-1000` protects Ollama from the OOM killer.

### 3.2 Tune GTT size

> ✅ **Not needed.** The `ttm.pages_limit` setting of §3.3 raises the GTT size too. If the deprecated `amdgpu.gttsize` is still on your kernel command line, remove it:
>
> ```bash
> sudo grubby --update-kernel=ALL --remove-args="amdgpu.gttsize"
> ```

### 3.3 Tune TTM pages_limit ← *unlocks 14B models*

Without this, 14B models load but produce HTTP 500 during inference.

```bash
# Runtime: TTM limit only; the GTT size changes at the reboot below
echo 4194304 | sudo tee /sys/module/ttm/parameters/pages_limit
echo 4194304 | sudo tee /sys/module/ttm/parameters/page_pool_size

# Persistent
echo "options ttm pages_limit=4194304 page_pool_size=4194304" | \
  sudo tee /etc/modprobe.d/ttm-gpu-memory.conf
printf "w /sys/module/ttm/parameters/pages_limit - - - - 4194304\n\
w /sys/module/ttm/parameters/page_pool_size - - - - 4194304\n" | \
  sudo tee /etc/tmpfiles.d/gpu-ttm-memory.conf
sudo grubby --update-kernel=ALL --args="ttm.pages_limit=4194304"
sudo dracut -f && sudo reboot   # the GTT size is set when amdgpu loads
```

> ⚠️ **Check the live value after boot:**
>
> ```bash
> cat /sys/module/ttm/parameters/pages_limit   # must read 4194304 (16 GiB); 3145728 is 12 GiB
> ```
>
> If it reads 3145728 (12 GiB), a stale `tmpfiles.d` entry overrides the other two settings (§10). With that cap 13–13.5 GiB models (gemma4-26b-q3) hang the board, 14B models return HTTP 500 at large contexts and the 35B-A3B MoE times out at a filled 16K context. At 16 GiB the MoE runs to a filled 64K context, gemma4-26b-q3 to 32K and gpt-oss-20b to 64K (§B8.2).
>
> With `pages_limit` at 16 GiB the remaining limit is the 16 GB of physical RAM: models of about 13 GiB run, a 14 GiB model (Mistral-Small Q4) does not.

### 3.4 Context window & KV cache

During inference the KV cache grows linearly with context length, competing with model weights for the same 16 GB pool. Key settings:

- **`OLLAMA_CONTEXT_LENGTH=65536`** — caps default allocation at 64K. The verified ceiling where all models can process a full context within acceptable time.
- **`OLLAMA_KV_CACHE_TYPE=q4_0`** — quantizes KV cache to 4-bit, reducing KV memory by ~4× vs FP16, with negligible generation-speed penalty (≤0.9% vs Q8_0 at 16–32K filled context on qwen3.5:9b).

> **Correction (2026-09).** Earlier revisions of this document called Q4_0 KV a pure capacity trade-off. Graded measurement by perplexity shows that is wrong for part of the model space: Q4_0 costs up to 1.6% perplexity on most models, and **collapses models with few key/value heads** — every model measured with two KV heads (Qwen2.5 0.5b/1.5b/3b, Coder 1.5b/3b) and two of three with four heads, by factors of 3.45 to 607×; the four collapsing models measured at Q8_0 recover fully. No model with eight KV heads collapses, though two small ones pay 5–32%. Check `attention.head_count_kv` before deploying Q4_0; prefer `q8_0` where the cache fits. See the accompanying paper (§5.3.4) and `benchmarks/results-jucs-revision/`.

```bash
# In /etc/systemd/system/ollama.service.d/override.conf:
Environment=OLLAMA_KV_CACHE_TYPE=q4_0
Environment=OLLAMA_CONTEXT_LENGTH=65536
```

> **Why 64K:** FP16 KV deadlocked at 28K+ for 14B models (UMA memory fragmentation). Q4_0 KV unlocked 128K+ allocation for all models, but filling 128K takes 15–25 min TTFT for larger models. 64K is the safe universal default for interactive use.

### 3.5 Swap — NVMe-backed safety net

The largest models occupy more than 11 GiB of the 16 GB (§4.1), so the system needs swap on the NVMe drive to get through allocation peaks.

```bash
sudo truncate -s 0 /swapfile
sudo chattr +C /swapfile   # btrfs: no copy-on-write; set it while the file is empty
sudo dd if=/dev/zero of=/swapfile bs=1M count=16384 status=progress
sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon -p 10 /swapfile
echo '/swapfile none swap sw,pri=10 0 0' | sudo tee -a /etc/fstab
```

In steady state 400–850 MB of swap are in use (OS pages moved out to make room for the weights) and there is no ongoing paging. SMART after several months of continuous operation: 3% wear, 25.4 TB written.

**Disable zram swap.** zram keeps its compressed pages in physical RAM, which the model needs. Fedora sets up a zram swap device of up to 8 GB by default. On the measured board its unit is masked and the swap file is the only swap:

```bash
sudo systemctl mask systemd-zram-setup@zram0.service
sudo swapoff /dev/zram0
```

**Strict overcommit.** The measured board runs with the following settings. With them the kernel refuses an allocation beyond the commit limit (swap plus 90% of RAM) instead of overcommitting:

```bash
printf 'vm.overcommit_memory = 2\nvm.overcommit_ratio = 90\nvm.swappiness = 80\n' | sudo tee /etc/sysctl.d/99-bc250.conf
sudo sysctl --system
```

### 3.6 Verify

```bash
sudo journalctl -u ollama -b | grep 'inference compute' | tail -1   # total="…" should be about 15.3 GiB (16.5 GiB on kernel 6.18.9)
free -h
# → Swap: 15Gi total, ~0.8Gi used
cat /sys/module/ttm/parameters/pages_limit  # → 4194304
```

### 3.7 Disable GUI (saves ~1 GB)

```bash
sudo systemctl set-default multi-user.target && sudo reboot
```

### 3.8 CPU governor — lock to `performance`

Kernel 6.18.9 only. Kernel 7.2.5 loads no cpufreq driver on this board: the `scaling_governor` files do not exist and the cores run at about 3.5 GHz.

```bash
echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
echo 'w /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor - - - - performance' | \
  sudo tee /etc/tmpfiles.d/cpu-governor.conf
```

### 3.9 40-CU Unlock (community patch — optional)

The GFX1013 die has 40 compute units and the factory firmware exposes 24. S. Duggan published a kernel-module patch ([github.com/duggasco/bc250-40cu-unlock](https://github.com/duggasco/bc250-40cu-unlock)) that enables the other 16 by writing GFX10 configuration registers during driver initialization. The patch applies only to PCI ID `0x13fe` (the BC-250) and leaves no persistent state: without the module parameter the board boots with the stock 24 CUs.

> **Attribution:** the unlock patch is S. Duggan's work. This repository adds an FP32 check (100M multiply-adds without error across two boot cycles) and paired throughput measurements. On this board the factory-disabled CUs compute correctly.

**To apply the patch:**

```bash
# Build the patched AMDGPU module (follow instructions in the Duggan repo)
# Then set the module parameter:
echo "options amdgpu bc250_cc_write_mode=3" | sudo tee /etc/modprobe.d/bc250-40cu.conf
sudo dracut -f && sudo reboot

# Verify 40 CUs are active:
cat /sys/module/amdgpu/parameters/bc250_cc_write_mode    # → 3
journalctl -k -b 0 | grep active_cu_number               # → active_cu_number 40
# CU topology should show SE2×SH2×CU10 (2 shader engines × 2 shader arrays × 10 CUs = 40)
```

**To revert to stock 24-CU:**

```bash
sudo rm /etc/modprobe.d/bc250-40cu.conf && sudo dracut -f && sudo reboot
# The parameter is read-only at run time, so a reboot is required.
```

> **Effect at 2000 MHz:** generation 1.23×, prefill 1.34× (medians, §B15.2). At 1500 MHz: §B9. Power and temperature: §B9.3 and §B11.

### 3.10 llama.cpp server (December 2026 build)

The configuration behind the tables of §B15.3: llama.cpp commit `2342220a6` (b13801, 2026-12-29) with four patches.

Stop Ollama first (`sudo systemctl stop ollama`): both servers use the same 16 GB, and Ollama keeps its last model loaded for 30 minutes (§3.1).

```bash
sudo dnf install -y git cmake ninja-build gcc-c++ python3 vulkan-headers vulkan-loader-devel
git clone https://github.com/ggml-org/llama.cpp && cd llama.cpp && git checkout 2342220a6
git apply /path/to/bc250/benchmarks/results-2ghz-2026-12/patches/llama-best2-full.diff
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DGGML_VULKAN=ON -DLLAMA_CURL=OFF && ninja -C build llama-server

GGML_VK_SPIRV_OPT=0 GGML_VK_FA_AMD_STAGING=1 GGML_VK_MOE_VEC=0 \
./build/bin/llama-server -m model.gguf -ngl 99 -fa on -ctk q4_0 -ctv q4_0 -c 65536 -np 1 -ub 1024 --cache-ram 0
```

| Setting | Reason |
|---------|--------|
| `GGML_VK_SPIRV_OPT=0` | Skips the SPIR-V optimizer for shaders compiled at run time. A new process reaches its full rate sooner; the steady-state rate is unchanged. |
| `-c 65536` | Context size. Granite 4.2 30B needs 32768 or less and K2-Horizon MoVA 36B-A4B 49152 or less (§B15.4). QwQ 32B was not run above 32768. |
| `-ub 1024` | For MoE models; omit it for dense models (measured with the default, 512). |
| `-ctk q4_0 -ctv q4_0` | 4-bit KV cache. See §3.4 for its quality cost on some models. |
| `--cache-ram 0` | Disables the server's prompt cache, which took up to 2.5 GiB after a second long prompt. A conversation still continues from its slot; returning to an earlier one needs a full prefill. |
| `-lm mmap -lzm on` | For Qwen4 only. Without them its 11.5 GB n-gram table is read into RAM and the board swaps. |

The four patches, also available one by one beside the combined diff:

| Patch | What it does |
|-------|--------------|
| `pr36185.diff` | Upstream [PR #36185](https://github.com/ggml-org/llama.cpp/pull/36185): a tall 128×32 tile for the MoE matrix product (`mul_mat_id`) on RDNA 1 and RDNA 2 GPUs without cooperative matrices |
| `pr35994.diff` | Upstream [PR #35994](https://github.com/ggml-org/llama.cpp/pull/35994): the scalar `MUL_MAT_ID` shaders skip empty columns |
| `fa-amd-staging-env.diff` | `GGML_VK_FA_AMD_STAGING=1` enables K/V staging in the flash-attention shader on this GPU, as upstream PR #28507 proposes. Any value enables it; leave the variable unset to turn it off. |
| `moe-vec-env.diff` | `GGML_VK_MOE_VEC=0` turns the fused MoE expert kernels off (upstream default: on) |

Both pull requests were open on 2026-12-30. `test-backend-ops` reports no failure for the operations the patches change. Perplexity is unchanged by the two pull requests (Qwen3.6 35B-A3B IQ2\_M) and by K/V staging (Qwen3 8B Q8\_0).

Measured effect of each patch and setting: §B15.5. Numbers for the unpatched release v1.2.0 (2026-12-16): §B15.2 and §B15.5.

### 3.11 Upgrading Ollama beyond 0.20.0

Release 0.40.26 was measured beside the installed 0.20.0 (§B15.6). Before an upgrade:

- **Integrated GPUs are skipped unless `OLLAMA_IGPU_ENABLE=1` is set.** With the drop-in of §3.1 alone, 0.40.26 loads the model on the CPU and answers without an error (llama3.2:3b: 20 tok/s instead of 125). Add `Environment=OLLAMA_IGPU_ENABLE=1` and check with `ollama ps`; the server log otherwise contains "dropping integrated GPU".
- **Models pulled by 0.20.0 work unchanged.**
- **`num_batch` 1024** as a request option raises the prefill rate of the Qwen3.5 35B-A3B MoE (§B15.6).

### 3.12 GPU clock range

Install the [oberon governor](https://gitlab.com/mothenjoyer69/oberon-governor), the only clock control that works on this GPU, and set the December 2026 range (June 2026: 1000–1500 MHz):

```yaml
# /etc/oberon-config.yaml, then: sudo systemctl restart oberon-governor
opps:
  - frequency:
    - min: 1000
    - max: 2000
  - voltage:
    - min: 900
    - max: 1000
```

Repeated perplexity runs (Qwen3 8B Q8\_0, wikitext-2) checked the arithmetic at 2000 MHz: 23 of 23 runs gave the reference value with the maximum at 1000 mV, 22 of 22 at 975 mV and 1 of 2 at 950 mV.

### Memory layout after tuning

**16 GB Unified Memory**

| Region | Size | Notes |
|--------|------|-------|
| VRAM carve-out | 512 MiB | BIOS-reserved from UMA pool |
| GTT | 14.8 GiB (kernel 7.2.5), 16 GiB (kernel 6.18.9) | `ttm.pages_limit=4194304` |
| Vulkan heaps | 15.3 GiB (kernel 7.2.5, Mesa 26.1.8), 16.5 GiB (June 2026 stack) | Device-local 10.23 GiB + host-visible 5.11 GiB (June: 8.33 + 8.17 GiB), backed by the same physical memory |

Memory budget of a loaded model: §4.7.

---

# `PART II` — Benchmarks, December 2026

## B15. December 2026 Results (2 GHz, 40 CU)

Speed at 2000 MHz and 40 CU with current software, for models of the June 2026 record and 16 added ones. §B15.3 has the speed of each model, §B15.4 the context limits of the added models and §B15.7 their task results. Quality was not measured again for the earlier models.

### B15.1 Configuration and method

| | June 2026 (§4, §B1–§B14) | December 2026 (this section) |
|---|---|---|
| GPU clock range | 1000–1500 MHz | 1000–2000 MHz |
| Compute units | 24 (40 in §B9 and where stated) | 40 (24 in §B15.2) |
| OS, kernel | Fedora 43, 6.18.9 | Fedora 44, 7.2.5 |
| Mesa RADV | 25.3.4 | 26.1.8 |
| llama.cpp | b9265, `llama-completion`, one process per run | `2342220a6` with four patches (§3.10), `llama-server`; §B15.2, §B15.4, §B15.5 and §B15.7 also use b9265 or v1.2.0 |
| Ollama | 0.20.0 | 0.20.0 (installed) and 0.40.26 (§B15.6) |
| KV cache | Q4_0 | Q4_0 |
| Kernel command line | `ttm.pages_limit=4194304 mitigations=off` | the same, plus `amdgpu.bc250_cc_write_mode=3` (§3.9), `amdgpu.bc250_flush_pasid_kiq=0`, `amdgpu.bc250_flush_by_runlist=3` and `amdgpu.gpu_recovery=0`. Of these, §3 sets only `ttm.pages_limit` and `bc250_cc_write_mode` |

- **Short prompt:** 232–297 prompt tokens with llama.cpp and 233–324 through Ollama, and up to 100 generated tokens; the median of three requests. A warm-up request precedes them, except in the Ollama 0.20.0 runs and most b9265 runs.
- **Filled context:** the prompt is filler text with two codes planted in it, and the model is asked for both. Requests to llama.cpp are raw completions, without the chat template; requests to Ollama go through `/api/chat` with thinking off. A tier is named by its context size; by the server's token count the prompt occupies 68–83% of it (median 73%). Each tier runs twice, and after each run the same prompt is sent again and answered from the cached state.
- **Paced prefill:** prefill of long prompts is measured once, in slices of a few seconds with pauses in between, and the rate is taken over the slices that ran at 2000 MHz. This applies to the dense models and, from 64K up, to the MoE models except Qwen4 35B-A3B. The other prefill cells come from the second of the two runs, without pauses.
- **Generation at filled context:** the median of all samples of the tier.
- **End of text:** generation stops at the end-of-text token or the token limit. In the tables of §B15.3, Mellum 2.1, the added dense models except Muse Glimmer and Granite 4.2 30B, and the paced requests of MiniCPM5, LFM2.5, Laguna, Flint and Inkling ran with `ignore_eos`. On the short prompt it costs Mellum 2.1 and two dense models at most 2.1%. Six MoE models, measured without it, would be 3–9% slower with it.
- **Build:** the MoE rows use the four-patch build. Most dense cells use the same source without `moe-vec-env.diff`, which changes only the MoE kernels (Qwen3 14B: 36.7 tok/s with either build).
- **Heap placement:** `GGML_VK_PREFER_HOST_MEMORY` is set for the `llama-completion` runs, as in June 2026, and for the Ollama runs (it is not in the drop-in of §3.1). The `llama-server` runs leave it unset (§B11a).
- Raw results are in `benchmarks/results-2ghz-2026-12/`. The tables of §B15.2–§B15.4 and §B15.6 are produced from them by `benchmarks/readme-tables-2ghz.py`, the charts by `benchmarks/charts-2ghz.py`.

### B15.2 Clock and compute units

**GPU clock, 1500 against 2000 MHz.** 40 CU, llama.cpp b9265 and Ollama 0.20.0 as in June 2026, on the December kernel and Mesa, short prompt, n=3, the two clocks measured alternately for each model. Rates in tok/s:

| Model | Gen 1500 MHz | Gen 2000 MHz | Δ gen | Prefill 1500 MHz | Prefill 2000 MHz | Δ prefill |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| granite-4.0-h-tiny | 131.1 | 152.5 | 1.16× | 743 | 955 | 1.28× |
| gpt-oss-20b MXFP4 | 89.8 | 98.1 | 1.09× | 253 | 300 | 1.19× |
| qwen3-coder-30b IQ2_M | 77.2 | 95.2 | 1.23× | 266 | 332 | 1.25× |
| qwen3.5-35b-a3b IQ2_M | 79.7 | 92.5 | 1.16× | 227 | 272 | 1.20× |
| qwen3.6-35b-a3b IQ2_M | 79.4 | 94.4 | 1.19× | 237 | 288 | 1.21× |
| deepseek-r1-14b | 30.7 | 34.2 | 1.11× | 134 | 161 | 1.21× |
| qwq-32b IQ2_M | 15.3 | 19.0 | 1.24× | 72 | 93 | 1.30× |
| llama3.2:3b (Ollama) | 112.9 | 128.0 | 1.13× | 745 | 928 | 1.25× |
| qwen3.5:9b (Ollama) | 31.8 | 35.4 | 1.12× | 232 | 294 | 1.26× |
| gemma4-latest (Ollama) | 33.3 | 35.1 | 1.05× | 489 | 588 | 1.20× |
| qwen3:14b (Ollama) | 28.3 | 30.6 | 1.08× | 173 | 220 | 1.27× |
| **Median of 33 rows** | | | **1.11×** | | | **1.25×** |

Generation gains 4–24% and prefill 12–30%. The exceptions are granite3.3:8b and gemma4-26b-q3, whose prefill varies too much between runs for a ratio (303–433 and 45–58 tok/s at 2000 MHz). At 1500 MHz the nine models also in §B9.1 are within 3% of their June generation rate and within 8% of their June prefill rate. All 33 rows (29 models, four of them through both back ends) are in `40cu-1500/perf.json` and `40cu-2000/perf.json`.

**Compute units, 24 against 40 at 2000 MHz.** llama.cpp v1.2.0 (the table above: b9265; build effect in §B15.5), `llama-completion`, short prompt, n=3:

| Model | Gen 24 CU | Gen 40 CU | Δ gen | Prefill 24 CU | Prefill 40 CU | Δ prefill |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| granite-4.0-h-tiny | 128.5 | 146.5 | 1.14× | 427 | 487 | 1.14× |
| mellum2.1-12b-a2.5b | 98.8 | 117.7 | 1.19× | 391 | 483 | 1.24× |
| gpt-oss-20b MXFP4 | 88.1 | 107.0 | 1.21× | 318 | 427 | 1.34× |
| qwen3-coder-30b IQ2_M | 86.0 | 110.2 | 1.28× | 256 | 332 | 1.30× |
| qwen3.5-35b-a3b IQ2_M | 84.1 | 103.1 | 1.23× | 274 | 363 | 1.32× |
| qwen3.6-35b-a3b IQ2_M | 84.0 | 103.0 | 1.23× | 277 | 367 | 1.33× |
| qwen3-8b Q8_0 | 34.0 | 38.9 | 1.14× | 341 | 461 | 1.35× |
| deepseek-r1-14b | 29.3 | 36.7 | 1.25× | 182 | 273 | 1.50× |
| qwen3-14b | 29.1 | 36.2 | 1.24× | 185 | 274 | 1.48× |
| qwen3.8-27b IQ3_XXS | 15.2 | 22.1 | 1.45× | 112 | 168 | 1.51× |
| qwq-32b IQ2_M | 13.4 | 20.4 | 1.52× | 81 | 125 | 1.53× |
| **Median of 11 models** | | | **1.23×** | | | **1.34×** |

At filled context 40 CU give 1.5–1.6× the prefill and 1.2–1.35× the generation rate of 24 CU (`llama-server` of the §3.10 build without `moe-vec-env.diff`, `-ub 1024` for the MoE models; Qwen3.6 35B-A3B and Granite 4.0-H Tiny at 16K and 64K, Mellum 2.1 and Qwen3 14B at 16K). In a running server the short-prompt prefill of Granite 4.0-H Tiny gains 1.32× (775 → 1025 tok/s).

### B15.3 Speed at 2000 MHz and 40 CU

Each cell is prefill / generation in tok/s. "Short" is the short prompt, the other columns are context sizes filled to 68–83% (§B15.1). Models marked "(new)" were added for this round. A dash means that the tier was not measured or does not fit. These are speeds only; whether an added model still finds facts at a given size is in §B15.4 (LFM2.5 at 128K: 0 of 9 requests).

**MoE and hybrid models** (`-ub 1024`):

| Model | Quant | Short | 16K | 64K | 128K |
|---|---|:---:|:---:|:---:|:---:|
| Granite 4.0-H Tiny | Q4\_K\_M | 1013 / **163** | 2176 / 153 | 1964 / 134 | – |
| MiniCPM5 15B-A2.5B (new) | Q4\_K\_M | 839 / **140** | 1021 / 116 | 519 / 76 | 322 / 53 |
| Mellum 2.1 12B-A2.5B (new) | Q4\_K\_M | 966 / **117** | 1465 / 106 | 1068 / 87 | 785 / 72 |
| Qwen3-Coder 30B-A3B | IQ2\_M | 674 / **108** | 740 / 78 | 333 / 42 | – |
| Qwen3.5 35B-A3B | IQ2\_M | 614 / **107** | 1005 / 98 | 642 / 81 | – |
| Qwen3.6 35B-A3B | IQ2\_M | 631 / **107** | 1005 / 97 | 649 / 81 | – |
| Ornith 1.5 35B-A3B (new) | IQ2\_M | 584 / **103** | 976 / 96 | 627 / 80 | – |
| gpt-oss 20B | MXFP4 | 711 / **103** | 1110 / 90 | 751 / 67 | – |
| LFM2.5 24B-A2B (new) | Q3\_K\_M | 565 / **103** | 1158 / 94 | 945 / 73 | 759 / 57 |
| Laguna XS 2.1 (new) | IQ2\_M | 557 / **98** | 894 / 82 | 611 / 58 | – |
| Flint v1.1 (new) | UD-IQ2\_XXS | 535 / **98** | 1056 / 86 | 703 / 68 | – |
| Qwen4 35B-A3B (new) | UD-IQ2\_XXS | 529 / **77** | 840 / 73 | 777 / 70 | 742 / 65 |
| K2-Horizon MoVA 36B-A4B (new) | IQ2\_S | 470 / **72** | 523 / 51 | – | – |
| Inkling-2-Mini (new) | UD-Q2\_K\_XL | 325 / **46** | 482 / 42 | 380 / 37 | – |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/charts/2ghz-context-dark.svg">
  <img src="images/charts/2ghz-context-light.svg" alt="Generation speed of six mixture-of-experts and hybrid models from a short prompt to a filled 128K context">
</picture>

**Dense models** (default batch):

| Model | Quant | Short | 16K | 32K |
|---|---|:---:|:---:|:---:|
| Qwen3.5 9B | Q4\_K\_M | 496 / **60** | 584 / 57 | 534 / 53 |
| Granite 4.2 8B (new) | Q4\_K\_M | 497 / **59** | 456 / 45 | 369 / 37 |
| K2-Horizon 7B (new) | Q4\_K\_M | 521 / **58** | 519 / 46 | 423 / 39 |
| Ornith 1.5 9B (new) | Q4\_K\_M | 502 / **57** | 582 / 54 | 532 / 52 |
| Bielik 11B v3.2 (new) | Q4\_K\_M | 367 / **47** | 320 / 35 | 263 / 28 |
| Qwen3 8B | Q8\_0 | 580 / **39** | 551 / 33 | 438 / 29 |
| DeepSeek-R1 14B | Q4\_K\_M | 295 / **37** | 276 / 29 | 232 / 24 |
| Qwen2.5 14B | Q4\_K\_M | 301 / **37** | 276 / 29 | 232 / 24 |
| Qwen2.5-Coder 14B | Q4\_K\_M | 307 / **37** | 276 / 29 | 232 / 24 |
| Qwen3 14B | Q4\_K\_M | 316 / **37** | 281 / 30 | 243 / 26 |
| Ternary-Bonsai 2.5 27B (new) | Q2\_0 | 154 / **24** | 185 / 23 | 174 / 22 |
| Muse Glimmer 1.5 30B (new) | IQ3\_XXS | 167 / **24** | 186 / 23 | 181 / 23 |
| Granite 4.2 30B (new) | IQ3\_XXS | 162 / **24** | 154 / 20 | 138 / 17 |
| Qwen3.8 27B | IQ3\_XXS | 167 / **23** | 178 / 22 | 167 / 21 |
| QwQ 32B | IQ2\_M | 134 / **21** | 127 / 17 | 113 / 15 |

For the ten dense models with 4 or 8 bits per weight, file size times generation rate is 313–349 GB/s on the short prompt, so the file size gives the speed. The five with 2 or 3 bits stay below (187–278 GB/s). Mixture-of-experts models read only part of the file for each token and are faster than their size suggests.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/charts/2ghz-size-dark.svg">
  <img src="images/charts/2ghz-size-light.svg" alt="File size against generation speed: dense models with 4 or 8 bits per weight lie on one line, mixture-of-experts models lie above it">
</picture>

- K2-Horizon MoVA 36B-A4B generates 39 tok/s at 32K and 32 tok/s at 48K, its largest context.
- NVIDIA Dory 2.0 4B was not measured: llama.cpp `2342220a6` does not support its architecture (`dory2`).

Against the June 2026 numbers at 40 CU and 1500 MHz (§B9.1, generation in tok/s): Qwen3.6 35B-A3B 78.0 → 107, Qwen3.5 35B-A3B 78.7 → 107, Qwen3-Coder 30B-A3B 76.7 → 108, gpt-oss 20B 87.5 → 103, Granite 4.0-H Tiny 129.2 → 163, DeepSeek-R1 14B 30.4 → 37, QwQ 32B 14.9 → 21. The June figures come from one `llama-completion` process per run and the December figures from a running server.

<details>
<summary>▸ Files of the added models</summary>

| Model | Repository | File | Size |
|---|---|---|:---:|
| MiniCPM5 15B-A2.5B | `openbmb/MiniCPM5-15B-A2.5B-GGUF` | `MiniCPM5-15B-A2.5B-Q4_K_M.gguf` | 9.12 GB |
| Mellum 2.1 12B-A2.5B | `bartowski/Mellum2.1-12B-A2.5B-Instruct-GGUF` | `Mellum2.1-12B-A2.5B-Instruct-Q4_K_M.gguf` | 8.82 GB |
| Ornith 1.5 35B-A3B | `bartowski/Ornith-1.5-35B-A3B-GGUF` | `Ornith-1.5-35B-A3B-IQ2_M.gguf` | 12.54 GB |
| LFM2.5 24B-A2B | `bartowski/LFM2.5-24B-A2B-GGUF` | `LFM2.5-24B-A2B-Q3_K_M.gguf` | 11.55 GB |
| Laguna XS 2.1 | `bartowski/Laguna-XS-2.1-GGUF` | `Laguna-XS-2.1-IQ2_M.gguf` | 11.64 GB |
| Flint v1.1 | `unsloth/flint-v1.1-GGUF` | `flint-v1.1-UD-IQ2_XXS.gguf` | 11.90 GB |
| Qwen4 35B-A3B | `unsloth/Qwen4-35B-A3B-GGUF` | `UD-IQ2_XXS/` | 12.40 + 11.52 GB |
| K2-Horizon MoVA 36B-A4B | `bartowski/K2-Horizon-MoVA-36B-A4B-GGUF` | `K2-Horizon-MoVA-36B-A4B-IQ2_S.gguf` | 11.97 GB |
| Inkling-2-Mini | `unsloth/Inkling-2-Mini-GGUF` | `Inkling-2-Mini-UD-Q2_K_XL.gguf` | 9.14 GB |
| Granite 4.2 8B | `ibm-granite/granite-4.2-8b-GGUF` | `granite-4.2-8b-Q4_K_M.gguf` | 5.35 GB |
| K2-Horizon 7B | `bartowski/K2-Horizon-7B-GGUF` | `K2-Horizon-7B-Q4_K_M.gguf` | 5.78 GB |
| Ornith 1.5 9B | `ornith-ai/Ornith-1.5-9B-GGUF` | `Ornith-1.5-9B-Q4_K_M.gguf` | 5.78 GB |
| Bielik 11B v3.2 | `speakleash/Bielik-11B-v3.2-Instruct-GGUF` | `Bielik-11B-v3.2-Instruct.Q4_K_M.gguf` | 6.72 GB |
| Ternary-Bonsai 2.5 27B | `prism-ml/Ternary-Bonsai-2.5-27B-GGUF` | `Ternary-Bonsai-2.5-27B-Q2_0.gguf` | 7.67 GB |
| Muse Glimmer 1.5 30B | `bartowski/Muse-Glimmer-1.5-30B-GGUF` | `Muse-Glimmer-1.5-30B-IQ3_XXS.gguf` | 11.55 GB |
| Granite 4.2 30B | `bartowski/granite-4.2-30b-GGUF` | `granite-4.2-30b-IQ3_XXS.gguf` | 11.69 GB |

</details>

<details>
<summary>▸ Files of the earlier models</summary>

| Model | Source | File |
|---|---|---|
| Granite 4.0-H Tiny | `ibm-granite/granite-4.0-h-tiny-GGUF` | `granite-4.0-h-tiny-Q4_K_M.gguf` |
| Qwen3-Coder 30B-A3B | `unsloth/Qwen3-Coder-30B-A3B-Instruct-GGUF` | `Qwen3-Coder-30B-A3B-Instruct-UD-IQ2_M.gguf` |
| Qwen3.5 35B-A3B | `unsloth/Qwen3.5-35B-A3B-GGUF` | `Qwen3.5-35B-A3B-UD-IQ2_M.gguf` |
| Qwen3.6 35B-A3B | `unsloth/Qwen3.6-35B-A3B-GGUF` | `Qwen3.6-35B-A3B-UD-IQ2_M.gguf` |
| gpt-oss 20B | `ggml-org/gpt-oss-20b-GGUF` | `gpt-oss-20b-MXFP4.gguf` |
| Qwen3.5 9B | `unsloth/Qwen3.5-9B-GGUF` | `Qwen3.5-9B-Q4_K_M.gguf` |
| QwQ 32B | `bartowski/Qwen_QwQ-32B-GGUF` | `Qwen_QwQ-32B-IQ2_M.gguf` |
| Qwen3 8B, Qwen3 14B, DeepSeek-R1 14B, Qwen2.5 14B, Qwen2.5-Coder 14B | Ollama library | `qwen3:8b-q8_0`, `qwen3:14b`, `deepseek-r1:14b`, `qwen2.5:14b`, `qwen2.5-coder:14b` |

</details>

### B15.4 Context limits and needle recall of the added models

Sizes from 8K to 512K were tried, mostly in powers of two. "Largest context loaded" means that the model loaded and answered a short request. A dash under "First that failed" means that 512K loaded or no larger size was tried. The other columns count correct answers / requests per tier; a correct answer contains both codes and does not run into a repetition loop.

MiniCPM5, Ornith 1.5 35B-A3B, Laguna, Flint, Qwen4, K2-Horizon MoVA and Bielik had less than 0.5 GiB of memory left at their largest context.

| Model | Largest context loaded | First that failed | 16K | 32K | 64K | 128K | 256K |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| MiniCPM5 15B-A2.5B | 512K | – | 14/14 | 2/2 | 9/9 | 9/9 | 0/1 |
| Mellum 2.1 12B-A2.5B | 512K | – | 29/30 | 4/4 | 22/26 | 8/10 | 0/1 |
| Ornith 1.5 35B-A3B | 256K | 512K | 2/2 | – | 3/3 | – | – |
| LFM2.5 24B-A2B | 256K | 512K | 5/8 | 2/2 | 9/9 | 0/9 | 0/1 |
| Laguna XS 2.1 | 256K | 512K | 57/70 | 1/2 | 8/9 | 2/2 | – |
| Flint v1.1 | 256K | 512K | 48/70 | 2/2 | 7/9 | 2/2 | – |
| Qwen4 35B-A3B | 256K | 512K | 11/14 | 1/2 | 14/14 | 8/8 | 1/1 |
| K2-Horizon MoVA 36B-A4B | 48K | 64K | 2/2 | 0/2 | – | – | – |
| Inkling-2-Mini | 256K | 512K | – | – | – | – | – |
| Granite 4.2 8B | 128K | 256K | 6/6 | 6/6 | 2/2 | 2/2 | – |
| K2-Horizon 7B | 128K | 256K | 6/6 | 6/6 | 2/2 | – | – |
| Ornith 1.5 9B | 512K | – | 6/6 | 6/6 | 2/2 | 1/1 | 1/1 |
| Bielik 11B v3.2 | 128K | 256K | 6/6 | 6/6 | 0/2 | 0/1 | – |
| Ternary-Bonsai 2.5 27B | 256K | 512K | 5/6 | 5/5 | 2/2 | – | – |
| Muse Glimmer 1.5 30B | 128K | – | 3/3 | 3/3 | – | – | – |
| Granite 4.2 30B | 32K | 64K | 3/3 | 3/3 | – | – | – |

- The limits were measured with unpatched v1.2.0 and the default batch; those of Ornith 1.5 35B-A3B, K2-Horizon MoVA, Muse Glimmer and Granite 4.2 30B with the build and settings of §3.10.
- The counts pool all runs of the campaign, including runs with other builds and settings.
- Flint, Laguna and LFM2.5 also miss codes with the unpatched v1.2.0 (1 of 10, 2 of 10 and 4 of 11 requests). Typical misses of Flint and Laguna are copying errors ("COBOL" for "COBALT", "MOUNT" for "MOUNTAIN"). When LFM2.5 misses at 16K it gives only the second code; at 128K it blends the two into one.
- Mellum 2.1's four misses at 64K contain both codes; they were rejected for the repetition after them.
- Inkling-2-Mini is not scored: as a raw completion it often continues the document instead of answering.
- K2-Horizon MoVA returned both codes in 2 of 2 runs at 16K and at 48K. At 32K both answers ended in a repetition loop.
- Qwen4's three misses at 16K are answers that reached the 200-token limit before the codes: the model reasons in the text first.
- Qwen4 35B-A3B returned both codes from a prompt of 192,400 tokens (256K context, one run with v1.2.0 `llama-completion`, prefill 586 tok/s, 372 s from process start to the first token). Ornith 1.5 9B did the same with 192,396 tokens.
- At that size MiniCPM5 (181,814 tokens) and Mellum 2.1 (187,454 tokens) each returned one of the two codes, and LFM2.5 (193,009 tokens) returned neither: it continued the filler text. With 374,729 tokens in a 512K context Mellum 2.1 gave no usable answer.

### B15.5 What changed the speed

Ten models were measured at each step on the same board. The last step also changes from one process per run to a running server:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/charts/2ghz-gains-dark.svg">
  <img src="images/charts/2ghz-gains-light.svg" alt="Generation speed of ten models at 1500 MHz with llama.cpp b9265, the gain from 2000 MHz and the gain from the December 2026 build">
</picture>

| Change | Measured effect at 2000 MHz and 40 CU |
|--------|----------------------------------------|
| GPU clock 1500 → 2000 MHz | Generation 1.11×, prefill 1.25× (medians of 33 rows, §B15.2) |
| llama.cpp b9265 → v1.2.0 | Short prompt, one process per run. Dense: prefill 1.3–2.2×, generation +5–8%. Four MoE models: prefill 1.0–1.4×, generation +9–16%. Granite: generation −4%, prefill 0.51× in a new process (487 tok/s, against 917 in a running v1.2.0 server). |
| v1.2.0 → `2342220a6` | Qwen3 14B prefill at filled context +22% (16K) and +27% (32K) |
| K/V staging in flash attention (`GGML_VK_FA_AMD_STAGING=1`) | Qwen3 14B generation 26.3 → 30.1 tok/s at 16K and 20.6 → 25.5 at 32K. Qwen3.6 35B-A3B at 64K: prefill +15%, generation +21%. Granite unchanged. |
| PR #36185 and PR #35994 | MoE prefill at 16K +20–32% (Qwen3.6, Flint, Laguna) and +3–4% (Granite, Mellum). Generation unchanged. |
| `-ub 1024` | MoE prefill at 16K +16–36% for 0.08–0.15 GiB more GPU memory (GTT plus carve-out). Together with the two pull requests: +40–61% on Qwen3.6, Flint and Laguna, +18% on Granite and Mellum. `-ub 2048` adds 5–9% at 16K for another 0.16–0.29 GiB; the tables use 1024. |
| Fused MoE kernels off (`GGML_VK_MOE_VEC=0`) | Short-prompt generation +7% to +22% on six MoE models (Qwen3-Coder 30B 91.2 → 108.1 tok/s, Qwen3.6 35B 92.9 → 106.8, LFM2.5 84.3 → 102.6) and within 3% on the other six (Granite −2.5%) |
| `GGML_VK_SPIRV_OPT=0` | Steady-state generation within −1.1% to +2.4%. In a one-shot run of 100 tokens Granite generates 165 instead of 125 tok/s. |

"Granite" in this table is Granite 4.0-H Tiny. The fused MoE kernels come from upstream PR #33745, merged between v1.2.0 and `2342220a6`; a bisect on Qwen3-Coder 30B-A3B puts the loss at that commit.

### B15.6 Ollama 0.40.26

Both versions at 2000 MHz and 40 CU, same short prompt, Q4_0 KV cache, n=3. Rates in tok/s:

| Model | Gen 0.20.0 | Gen 0.40.26 | Δ gen | Prefill 0.20.0 | Prefill 0.40.26 | Δ prefill |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| llama3.2:3b | 128.0 | 125.0 | 0.98× | 928 | 1212 | 1.31× |
| phi4-mini | 107.6 | 101.9 | 0.95× | 680 | 939 | 1.38× |
| gemma3:4b | 64.2 | 93.4 | 1.46× | 766 | 876 | 1.14× |
| qwen3:8b | 47.3 | 58.5 | 1.24× | 391 | 571 | 1.46× |
| qwen3.5:9b | 35.4 | 50.4 | 1.42× | 294 | 454 | 1.55× |
| gemma4-latest | 35.1 | 76.4 | 2.18× | 588 | 1185 | 2.02× |
| mistral-nemo:12b | 44.6 | 43.3 | 0.97× | 331 | 393 | 1.19× |
| qwen3:14b | 30.6 | 35.9 | 1.17× | 220 | 315 | 1.43× |
| deepseek-r1:14b | 36.5 | 35.9 | 0.99× | 210 | 277 | 1.32× |
| qwen3.5-35b-a3b IQ2_M | 36.5 | 71.9 | 1.97× | 292 | 497 | 1.70× |
| gemma4-26b-q3 | 22.9 | 71.4 | 3.12× | 50 | 563 | 11.29× |
| **Median of 23 models** | | | **1.04×** | | | **1.40×** |

- Prefill is faster on all 23 models (1.11–2.02×, and 11× on gemma4-26b-q3, which prefilled at 50 tok/s on 0.20.0). Generation is lower on 10 models, by at most 6.2%, and higher on 13. All 23 rows are in `benchmarks/results-2ghz-2026-12/40cu-2000/perf.json` and `40cu-2000-ollama-0.40.26/perf.json`.
- 0.40.26 starts its bundled `llama-server` with `-b 512 -ub 512`. With the request option `num_batch` 1024 the Qwen3.5 35B-A3B MoE prefills at 907 instead of 703 tok/s at a filled 16K context and at 545 instead of 463 tok/s at 64K.
- gemma4-latest: `ollama ps` reports 2.98 of 9.65 GiB on the GPU under 0.20.0 and 3.10 of 3.10 GiB under 0.40.26. With 0.40.26 all layers are on the GPU; the 5.25 GiB per-layer embedding table stays in CPU memory and is not counted.
- On 0.40.26 gemma4-latest and qwen3.5:9b return both codes in 2 of 2 runs at every tier from 4K to 64K. In June 2026, on 0.20.0, gemma4-latest returned none at any tier (§B9.2).
- What to check before upgrading: §3.11.

### B15.7 Task battery of the added models

- Twelve of the 16 added models were run through the five tasks of §B4 (three runs each, llama.cpp v1.2.0, 4K context). Ten pass 15 of 15. Mellum 2.1 passes 12: its three summaries contain two of the four expected keywords. Inkling-2-Mini passes 15 when started without `--reasoning-budget 0` and 3 with it.
- Not run: Ornith 1.5 35B-A3B, K2-Horizon MoVA 36B-A4B, Muse Glimmer 1.5 30B and Granite 4.2 30B.
- Neither these tasks nor the needle test rank models; they detect broken configurations and contexts that were not read. §B14 makes no recommendation for the added models.

---

# `PART III` — June 2026 Record

> This part is the earlier record, kept as published. Its reference configuration is the one of the accompanying paper ([doi.org/10.5281/zenodo.19476016](https://doi.org/10.5281/zenodo.19476016)): Fedora 43, Mesa 25.3.4, Ollama 0.20.0, llama.cpp b9265, GPU clock up to 1500 MHz, 24 CU unless a section says 40. "Current", "default" and "production" refer to that setup. For today's configuration see §3.10 and §B15.
>
> The harnesses and raw results behind the paper are archived at [doi.org/10.5281/zenodo.22668983](https://doi.org/10.5281/zenodo.22668983) (tag `jucs-revision-7`).

## ░░ Update — June 2026 (40-CU unlock + Phase D benchmarks)

> **TL;DR:** The GFX1013 die physically has 40 Compute Units; the factory firmware masks 16 of them. A community kernel patch by S. Duggan re-enables the remaining CUs. After an independent FP32 sanity check (100M error-free multiply-adds), a controlled paired A/B re-run on 11 models followed. Key results at 4K context, llama.cpp b9265, verified-stock 24 CU → patched 40 CU:
>
> - **Median generation speed-up: 1.32×** (all 11 deltas positive, p < 0.01)
> - **Median prefill speed-up: 1.50×** (prefill gains more because it's more compute-bound)
> - **Granite 4.0-H Tiny (hybrid Mamba): 104 → 129 tok/s** (+24%)
> - **GPT-OSS 20B MXFP4: 66 → 87.5 tok/s** (+32%)
> - **Qwen3.5 35B-A3B MoE: 59.5 → 78.7 tok/s** (+32%)
> - **QwQ-32B IQ2_M (reasoning dense): 9.6 → 14.9 tok/s** (+55%)
>
> The speed-up is larger for prefill than generation, consistent with generation being memory-bandwidth-bound on this hardware (adding compute units helps less than reducing weight bytes per token). A roofline measurement confirms: peak streaming bandwidth 357 GB/s, peak FP32 3901 GFLOP/s, ridge point 10.9 FLOP/byte — all LLM decode quantizations sit left of the ridge (bandwidth-bound regime). The unlock is bounded by power/cooling: the 40-CU arm ran at 116 W median vs 101 W at 24 CU, holding the clock ~3–4% lower under the oberon self-throttling governor. A better-cooled unit would likely gain more.
>
> The long-context picture is strong. The Qwen3.5 35B-A3B MoE **runs to 64K filled** (16.6 tok/s, n=3) — provided `ttm.pages_limit` is genuinely at the full 16 GiB (§3.3). The dense qwen3.5:9b also runs to 64K (16.4 tok/s) and retrieves all 5 needles at 128K; its smaller footprint leaves more headroom alongside the always-on services, so it's the safer production default — but the MoE is now a genuine long-context option, not short-context-only. And the **40-CU unlock carries this into long context**: re-run under the 14.7 GiB working-set guard, all four heavy MoEs climb the full 4K→64K ladder at 40-CU with 2/2 needle retrieval at every tier — the flagship Qwen3.5-35B-A3B at 74→48 tok/s — so the active-parameter speed advantage survives the long-context regime under the unlock, not just at stock 24-CU (§B9.2).

### 40-CU unlock — short-prompt A/B (4K context, llama.cpp b9265, n=3)

| Model | Gen 24-CU | Gen 40-CU | Δ gen | Pfill 24-CU | Pfill 40-CU | Δ pfill |
|-------|:---------:|:---------:|:-----:|:-----------:|:-----------:|:-------:|
| qwen3.5:9b (Ollama) | 23.1 | 31.1 | **1.34×** | 143.1 | 225.3 | 1.57× |
| deepseek-r1-14b | 21.2 | 30.4 | **1.43×** | 98.0 | 140.5 | 1.43× |
| gpt-oss-20b MXFP4 | 66.1 | 87.5 | **1.32×** | 181.0 | 248.3 | 1.37× |
| gpt-oss-20b (Ollama) | 45.9 | 51.4 | **1.12×** | 253.6 | 390.4 | 1.54× |
| qwen3-coder-30b IQ2\_M | 57.7 | 76.7 | **1.33×** | 178.2 | 264.6 | 1.49× |
| qwen3.5-35b-a3b IQ2\_M | 59.5 | 78.7 | **1.32×** | 171.8 | 245.9 | 1.43× |
| qwen3.6-35b-a3b IQ2\_M | 59.6 | 78.0 | **1.31×** | 170.8 | 250.2 | 1.46× |
| granite-4.0-h-tiny (hybrid Mamba) | 104.2 | 129.2 | **1.24×** | 510.6 | 765.0 | 1.50× |
| gemma4-latest (Ollama) | 28.9 | 33.0 | **1.14×** | 304.0 | 463.5 | 1.52× |
| mistral-small-3.2 (Ollama) | 11.6 | 18.3 | **1.57×** | 51.5 | 83.7 | 1.62× |
| qwq-32b IQ2\_M | 9.6 | 14.9 | **1.55×** | 47.9 | 74.8 | 1.56× |
| **Median** | | | **1.32×** | | | **1.50×** |

All numbers tok/s, median of 3 runs, same prompt/KV/flash-attention/build between arms, full reboot between arms. Details in §B9.

### MoE on scalar hardware — controlled comparison

A key finding from the benchmarks: on a GPU without dedicated matrix accelerators (all compute through scalar ALUs), sparse MoE models decode at roughly their **active** parameter count rather than their total. Held to a single quantization (IQ2_M) and a single backend (llama.cpp), the three Qwen3.x A3B MoEs (30–35B total, 3B active) decode at 58–60 tok/s. The dense **QwQ-32B at the same IQ2_M** decodes at only **9.6 tok/s** — a ~6× gap that isolates the active-parameter effect.

Against a *deployable* 14B dense model the advantage is more modest: the MoE leads 14B dense by ~14–25% at short context, and the lead holds across the context range — the MoE runs to **64K filled** (16.6 tok/s, n=3).

> This comparison holds quantization and backend fixed but not every microarchitectural detail. The dense comparator is reasoning-tuned (QwQ-32B). The mechanism is plausible (on a bandwidth-bound path, decode cost scales with active weight bytes), but treat it as a measured observation rather than a confirmed explanation. Full analysis in §B10.

---

## 4. Models & Benchmarks (Stock 24-CU)

> **Configuration note:** All numbers in this section are from the verified-stock 24-CU configuration (Ollama 0.20.0 / llama.cpp b9265, oberon governor 1500 MHz cap, Q4_0 KV cache, n=3 medians). These are the canonical numbers from the accompanying paper. For 40-CU numbers, see §B9.
>
> The oberon governor caps the GPU core at 1500 MHz — this is the only working clock control on Cyan Skillfish APUs. Earlier benchmark sessions (before this governor was consistently applied) ran at up to 2000 MHz GPU clock and produced higher numbers. The canonical 1500 MHz numbers are reproducible and hardware-representative.

### 4.1 Compatibility table

> Ollama 0.20.0 · llama.cpp b9265 · Vulkan RADV 25.3.4 · Q4_0 KV cache · verified 24-CU · n=3 · oberon 1500 MHz

| Model | Params | Quant | Gen tok/s | Prefill tok/s | Alloc Ctx | Filled Ctx | VRAM @4K | Quality |
|-------|:------:|:-----:|:---------:|:-------------:|:---------:|:----------:|:--------:|:-------:|
| llama3.2:3b | 3.2B | Q4_K_M | **80.6** | 384.9 | 128K | 64K | 2.2 GiB | 93% |
| phi4-mini | 3.8B | Q4_K_M | **67.9** | 357.5 | 128K | 64K | 2.5 GiB | 93% |
| gemma3:4b | 4B | Q4_K_M | **47.8** | 328.7 | 128K | 64K | 3.8 GiB | 100% |
| Qwen3-30B-A3B Q2\_K | 30.5B/3B | Q2_K | **41.5** | 131.5 | 256K | 64K | 10.7 GiB | 27%⁶ |
| qwen3:8b | 8.2B | Q4_K_M | **31.6** | 161.4 | 128K | 64K | 5.1 GiB | 100% |
| **★ qwen3.5:9b** | **9.7B** | **Q4_K_M** | **23.1** | **143.1** | **128K** | **64K** | **7.9 GiB** | **100%** |
| mistral-nemo:12b | 12.2B | Q4_0 | **26.0** | 130.1 | 128K | 64K | 6.7 GiB | 80% |
| deepseek-r1:14b | 14B | Q4_K_M | **22.1** | 82.7 | 128K | 32K¹ | 8.5 GiB | 100% |
| qwen3:14b | 14.8B | Q4_K_M | **20.1** | 86.4 | 128K | 64K | 8.9 GiB | 100% |
| **★ qwen3.5-35b-a3b** | **35B/3B** | **IQ2\_M** | **25.1 (Ollama)** / **59.5 (llama.cpp)** | 147.3 | 64K | 64K² | 12.3 GiB | 93% |
| qwq-32b | 32B | IQ2\_M | **9.6** (llama.cpp) | 47.9 | — | ceil. @16K³ | 11.3 GiB | — |
| mistral-small-3.2 | 24B | Q3\_K\_M | **11.6** (Ollama) | 51.5 | — | timeout @32K | 11.5 GiB | — |
| granite-4.0-h-tiny | 3.4B hybrid | Q4_K_M | **104.2** (llama.cpp) | 510.6 | 128K+ | 64K | 2.2 GiB | — |
| gpt-oss-20b MXFP4 | 20B/3.6B | MXFP4 | **66.1** (llama.cpp) / **45.9** (Ollama) | 181.0 | — | — | — | — |
| gemma4-latest | 27B MoE | Q3 | **28.9** (Ollama) | 304.0 | — | 64K⁴ | ~4 GiB | — |
| phi4:14b | 14.7B | Q4_K_M | ~20 | ~90 | 128K | **16K max**⁵ | 8.5 GiB | 100% |
| gemma2:9b | 9.2B | Q4_0 | ~30 | ~195 | 128K | **8K max**⁵ | 6.9 GiB | 100% |

> ¹ deepseek-r1:14b drops to 2.3 tok/s generation at filled 64K (TTFT ~975s); 32K is the practical ceiling.
> ² Qwen3.5-35B-A3B MoE: runs to **64K filled** (16.6 tok/s, n=3); verify `pages_limit` is genuinely at 16 GiB (§3.3).
> ³ QwQ-32B: the 16K cell (projected 12.7 GiB working set) is reachable at the full 16 GiB pool (§3.3); not re-run here.
> ⁴ gemma4-latest: 100% needle retrieval defect — emits chain-of-thought instead of marker codes under literal scorer.
> ⁵ Silent truncation: Ollama silently caps these models to their native context limit without error. Only `prompt_eval_count` reveals the cap.
> ⁶ Qwen3-30B-A3B Q2_K: think tokens leak into response — scores reflect token budget exhaustion, not capability.

> **Alloc Ctx** = max context where KV allocation succeeds (short prompt, large num_ctx). **Filled Ctx** = max context verified with 80% real tokens and `prompt_eval_count` checked. These are very different: 128K allocates for almost every model, but filling 128K exceeds practical time budgets for larger models.

> **Runtime gap for MoE:** The Qwen3.5-35B-A3B MoE runs 59.5 tok/s via llama.cpp directly and only 25.1 tok/s via Ollama HTTP. Dense models show no such gap (deepseek-r1:14b: 22.1 vs 21.2). The MoE/MXFP4 penalty is specific to the Ollama expert-dispatch path in this build. At 40-CU the llama.cpp numbers reach 78.7 tok/s (see §B9).

### 4.2 Benchmark visualization

![Generation speed](images/charts/bench-generation-speed-all.png)

![Prefill speed](images/charts/bench-prefill-speed.png)

### 4.3 Context window tuning (historical)

> **Historical note:** The experiments below were conducted with FP16 KV cache before Q4_0 KV was deployed. With Q4_0 KV deployed (§3.4), these memory constraints no longer apply — qwen3:14b now reaches 128K context allocation without deadlocks. Preserved here to document the FP16 behavior and the fragmentation failure mode.

**Context window vs memory (qwen3:14b Q4_K_M, FP16 KV, 16 GB GTT):**

| Context | Speed | Status |
|--------:|------:|--------|
| 24576 | 26.7 tok/s | ✅ Max for FP16 |
| 26624 | 23.9 tok/s | ⚠️ 10% slower |
| 28672 | timeout | ❌ Deadlocks |
| 32768 | timeout | ❌ Deadlocks |

> **Why 40K fails isn't raw OOM.** The math: 9.3 GB weights + 2 GB KV + 1 GB OS ≈ 12.3 GB < 16 GB available. The failure is consistent with **TTM fragmentation** — the kernel can't allocate a contiguous block for the KV cache because physical pages are fragmented across GPU and CPU consumers. This is a UMA-specific problem.

### 4.4 KV cache quantization — breaking the context ceiling

| KV Type | Context Ceiling (14B) | KV Size @24K | Gen tok/s | Notes |
|---------|:---------------------:|:------------:|:---------:|-------|
| **FP16** (old default) | 24K (40K deadlocked) | ~3.8 GiB | 22.5 | Previous production |
| **Q8_0** | 64K+ | ~2.0 GiB | 21.2 | Conservative |
| **Q4_0** (current) | **128K** | **~1.1 GiB** | **21.1** | **← deployed** |

Q4_0 KV costs ≤0.9% generation speed vs Q8_0 (+0.3% at 16K, +0.9% at 32K), measured on qwen3.5:9b. It is **not** free in quality — see the correction in §3.4.

### 4.5 Extended context benchmark — filled context verification

> Previous context ceiling tests used tiny prompts with large `num_ctx` — this only tests KV allocation, not utilization. The extended benchmark fills context to 80% with real tokens and verifies `prompt_eval_count` against expected token count to detect silent truncation.

**Key findings:**

1. **Silent truncation:** Ollama silently caps some models to their native context limit. qwen2.5:3b → 32K, phi4:14b → 16K, gemma2:9b → 8K. No error — only `prompt_eval_count` reveals the cap.
2. **Qwen3.5-35B-A3B MoE runs to 64K filled** (16.6 tok/s, n=3) — the active-parameter speed advantage holds across context, it is *not* short-context-only. (Requires the full 16 GiB pool; §3.3.)
3. **Practical ceiling is 32K–64K for interactive use.** At 64K filled, TTFT is 5–12 minutes depending on model. Above 64K, only batch processing is practical.
4. **Speed degrades substantially with context fill.** qwen3.5:9b drops −27% from 4K to 64K. phi4-mini drops −76%. gemma3:4b is remarkably flat at only −13%.

**Generation speed (tok/s) at 80% filled context — canonical n=3 medians:**

| Model | 4K | 16K | 32K | 64K | Needle@max |
|-------|:--:|:---:|:---:|:---:|:----------:|
| **★ qwen3.5-35b-a3b**‡ | 25.7 | 23.3 | 20.7 | 16.6 | 3/3 @ 4K |
| **★ qwen3.5:9b** | 22.6 | 20.1 | 18.4 | 16.4 | 3/3 @ 64K |
| gemma3:4b | 46.5 | 45.1 | 43.4 | 40.3 | 0/3 @ 64K |
| phi4-mini | 55.0 | 34.1 | 22.6 | 13.4 | 3/3 @ 64K |
| qwen3:8b | 28.2 | 21.0 | 15.6 | timeout | 3/3 @ 32K |
| qwen3:14b | 18.7 | 14.9 | 11.7 | timeout | 3/3 @ 32K |
| mistral-nemo:12b | 23.4 | 17.7 | 13.3 | 8.9 | 0/3 @ 64K |
| phi4:14b† | 19.3 | 13.9 | n/a | n/a | 3/3 @ 16K |

> †phi4:14b native context window is 16K; tiers above 16K are not applicable.
> ‡ All rows are n=3 medians at the verified 16 GiB pool (§3.3), verified-stock 24-CU, Q4_0 KV — the canonical context-scaling table from the accompanying paper. qwen3:8b and qwen3:14b time out at 64K (near-envelope on the 16 GB pool); phi4:14b's native window is 16K.

> **gemma3:4b needle failure at 64K:** gemma3:4b maintains almost full throughput at 64K (−11% vs 4K) but drops needle retrieval to 0/3. Attention quality degradation can be independent of throughput collapse — a useful reminder that speed is not the only context-scaling concern.

> **gemma4-latest at long context:** 40-CU filled-context ladder shows 30.9→24.0 tok/s over 4K–64K with healthy throughput, but needle retrieval is 0/2 at every tier (chain-of-thought output format doesn't match the literal substring scorer). This is a model behavior, not a hardware problem.

![Context degradation](images/charts/bench-context-degradation.png)

### 4.5a Full filled-context sweep — 31 models

> Rounds R1–R3: initial, batch sweep (R2 had some VRAM contention between sequential model loads), isolated retest.

| Model | 4K | 16K | 32K | 64K | Ceiling |
|-------|:--:|:---:|:---:|:---:|:-------:|
| llama3.2:3b | 87.8 | 56.3 | 38.3 | 23.3 | **64K** |
| gemma3:4b | 74.8 | 72.3 | 70.0 | 65.1 | **64K** |
| phi4-mini | 74.3 | 48.7 | 33.2 | 20.3 | **64K** |
| qwen3:4b | 61.4 | 40.1 | 28.5 | 17.6 | **64K** |
| Qwen3-Coder-30B-A3B | 58.4 | 42.8 | 32.6 | 22.9 | **64K** |
| Qwen3-30B-A3B (Q2_K) | 53.6 | 40.1 | 30.0 | 20.4 | **64K** |
| llama3.1:8b | 47.0 | 35.6 | 26.5 | 17.6 | **64K** |
| seed-coder-abliterate:8b | 46.1 | 34.7 | 25.7 | 17.9 | **64K** |
| lexi-8b | 45.3 | 33.4 | 25.0 | 16.4 | **64K** |
| qwen3:8b | 39.4 | 30.3 | 22.5 | 15.4 | **64K** |
| deepseek-r1:8b | 39.5 | 29.7 | 22.3 | 14.8 | **64K** |
| gemma2:9b | 29.6 | — | — | — | **8K** ✂️ |
| qwen3:8b-q8_0 | 29.3 | 23.6 | 18.7 | 13.1 | **64K** |
| mistral-nemo:12b | 31.8 | 24.7 | 19.1 | 13.1 | **64K** |
| gemma3:12b | 28.4 | 27.5 | 26.3 | 24.2 | **64K** |
| deepseek-r1:14b | 26.5 | 19.7 | 14.8 | ⚠️ 2.3 | **32K** |
| qwen3:14b | 25.2 | 20.7 | 16.7 | 12.0 | **64K** |
| phi4:14b | 26.0 | 19.5 | — | — | **16K** ✂️ |
| ★ Qwen3.5 MoE 35B-A3B | 35.6 | timeout | — | — | **~4K**‖ |
| ★ qwen3.5:9b | 31.1 | 29.4 | 27.0 | 23.4 | **64K** |

> ✂️ = silently truncated to native context limit. ⚠️ = severe speed regression (deepseek-r1:14b drops to 2.3 tok/s at 64K filled, TTFT ~975s — limit is throughput, not retrieval). ‖ = this early single-run sweep recorded the MoE at one tier; at the full 16 GiB pool it reaches **64K** (canonical n=3: 25.7/23.3/20.7/16.6; §4.5, §B8.2). Data mix of R1–R3; R2 batch-sweep rows may have VRAM contention artifacts.

> **Near-envelope 64K cells (qwen3:8b 15.4, qwen3:14b 12.0):** these are *single-run* values from models sitting right at the 16 GB physical pool. Under the canonical n=3 filled-context protocol both **time out at 64K** — re-confirmed non-completing on 2026-06-15 even at the full 6046 s per-tier budget (prefill thrashes; free RAM ~1.0 / 0.4 GiB), so the article's canonical Table 5 reports them as timeout (deepest reliable tier 32K). The single runs above are envelope-instability outliers; artifacts in `benchmarks/results-64k-envelope-confirm/`.

> **Context ceiling distribution (31 models):** The original single-run campaign had 24/31 (77%) reaching 64K. The canonical n=3 figure is **22/31 (71%)**: the two near-envelope dense models qwen3:8b and qwen3:14b time out at 64K (note above), joining the 32K-limited group (qwen2.5:3b, qwen2.5:7b native limits; deepseek-r1:14b latency). Two are below 32K by native window (phi4:14b 16K, gemma2:9b 8K). The qwen3.5-35b-a3b MoE reaches 64K at the full 16 GiB pool (§3.3).

### 4.6 Prefill rate vs prompt size

**qwen3.5-35b-a3b IQ2_M (MoE 35B/3B active):**

| Prompt Size | Tokens | Prefill | Gen tok/s | TTFT (warm) |
|-------------|:------:|--------:|----------:|------------:|
| Tiny | 17 | 53 tok/s | ~25 | 0.3s |
| Short | 42 | 68 tok/s | ~25 | 0.6s |
| Medium | 384 | 231 tok/s | ~25 | 1.7s |
| Long | 1,179 | 228 tok/s | ~25 | 5.2s |

**qwen3.5:9b Q4_K_M:**

| Prompt Size | Tokens | Prefill | Gen tok/s | TTFT (warm) |
|-------------|:------:|--------:|----------:|------------:|
| Tiny | 17 | 61 tok/s | 23.1 | 0.3s |
| Short | 42 | 118 tok/s | 23.1 | 0.4s |
| Medium | 384 | 229 tok/s | 23.1 | 1.7s |
| Long | 1,179 | 225 tok/s | 23.1 | 5.2s |

> Both production models converge to ~230 tok/s prefill at medium-to-long prompts — an observed convergence pattern whose underlying cause is not fully understood. Generation rate is stable across prompt sizes.

### 4.7 Memory budget (qwen3.5-35b-a3b-iq2m, headless server)

| Consumer | @4K ctx | @16K ctx | Notes |
|----------|:-------:|:--------:|-------|
| Model weights (GPU) | 10.3 GiB | 10.3 GiB | 41/41 layers on Vulkan |
| Model weights (CPU) | 0.3 GiB | 0.3 GiB | Embeddings spill |
| KV cache (Q4_0) | ~0.4 GiB | ~1.8 GiB | ~0.1 GiB per 1K tokens |
| Compute graph | ~0.2 GiB | ~0.2 GiB | |
| signal-cli + queue-runner | ~1.0 GiB | ~1.0 GiB | System RAM |
| OS + services | ~0.9 GiB | ~0.9 GiB | Headless Fedora 43 |
| **Total** | **~13.1 GiB** | **~14.5 GiB** | |

### 4.8 Runtime comparison: Ollama vs llama.cpp

<details>
<summary><b>▸ Why use Ollama instead of building llama.cpp directly?</b></summary>

Ollama wraps llama.cpp with an HTTP API, manages model loading/unloading, KV cache lifecycle, and systemd integration. The performance gap between the two varies significantly by model:

| Configuration | qwen3.5:9b tok/s | qwen3.5-35b-a3b MoE tok/s | Notes |
|---------------|:----------------:|:------------------:|-------|
| **Ollama 0.20** (Vulkan, 64K ctx, q4_0 KV, FA) | **23.1** | **25.1** | Canonical Ollama-served |
| **llama-completion b9265** (same settings) | ~23 (similar) | **59.5** | Direct llama.cpp path |

The dense model paths are essentially equal. The MoE path is **2.4× faster** through llama.cpp directly — the Ollama expert-dispatch path for this architecture in b9265 is significantly less efficient. The same gap appears on MXFP4 models (~32–44% advantage for direct llama.cpp). For production use, Ollama's lifecycle management is worth the ~0% penalty on dense models; for MoE throughput the direct path is substantially better.

The 40-CU numbers in §B9 use llama.cpp directly (except for Ollama-served rows explicitly noted).

</details>

### 4.9 MoE on scalar hardware — observation

On a GPU without dedicated matrix accelerators (all compute through scalar ALUs), single-token decode cost scales with the weight bytes read per token. For MoE models this is the **active** parameter subset per token, not the total. The pattern is evident in the data:

| Configuration | Parameters | Gen tok/s (llama.cpp, 24-CU) |
|--------------|:----------:|:----------------------------:|
| Qwen3-30B-A3B IQ2_M | **30B total / 3B active** | **58.3** |
| Qwen3.5-35B-A3B IQ2_M | **35B total / 3B active** | **59.5** |
| Qwen3.6-35B-A3B IQ2_M | **35B total / 3B active** | **59.6** |
| gpt-oss-20b MXFP4 | **20B total / 3.6B active** | **66.1** |
| granite-4.0-h-tiny (hybrid Mamba) | **3.4B** | **104.2** |
| **QwQ-32B IQ2_M (dense)** | **32B total / 32B active** | **9.6** |
| deepseek-r1-14b Q4_K_M (dense) | **14B total / 14B active** | **21.2** |

The controlled comparison: Qwen3.x A3B MoEs vs QwQ-32B, **same IQ2_M quantization, same llama.cpp build** — a ~6× gap that isolates the active-parameter effect as much as this single-board setup allows. Against *deployable* 14B dense models the edge is the more modest 14–25%.

> This observation is consistent with a memory-bandwidth-bounded decode regime (see §B10 for roofline analysis). The mechanism is plausible but the comparison is not architecture-matched: QwQ-32B is reasoning-tuned, not a plain chat model. Treat it as a measured observation with a plausible mechanism, not a definitive proof.

> **Long context:** the MoE runs to 64K filled (16.6 tok/s, n=3), so the advantage is not short-context only. The 9B dense model is still the safer production default (smaller footprint → more headroom beside the services), but the MoE is a valid long-context choice.

---

## B1. Methodology

All benchmarks run on a single AMD BC-250 board (Fedora 43, kernel 6.18.9, Mesa 25.3.4 RADV, Ollama 0.20.0, llama.cpp b9265) with Q4_0 KV cache, flash attention enabled, and the oberon governor capping GPU core at 1500 MHz. All background services stopped during measurement. CU mode verified at the start of every pass from two independent sources (`bc250_cc_write_mode` sysfs parameter and `journalctl` `active_cu_number`).

**Measurement passes (A–H):**

| Pass | Config | Content |
|------|--------|---------|
| A | 24-CU stock, llama-completion | Core perf baseline (11 models, n=3) |
| B | 40-CU patched, llama-completion | 40-CU paired upper arm |
| C | 24-CU stock | Heap-placement A/B (supplementary) |
| D | 24-CU stock, Ollama | 17 Ollama-served models, n=3 |
| E | 24-CU stock | MXFP4 probe, multi-needle probe, filled-32K env-A/B |
| F, G | 24-CU stock | n=3 replicates for context-scaling canonical cells |
| H | 24-CU stock | phi4:14b filled-context re-measurement |

**Phase protocol:**
- **Phase 1:** All 31 models, standardized ~260-token RISC/CISC prompt, `num_predict=100`, 4K context, n=3
- **Phase 2:** 8 models, 3-run statistical validation at 4K context
- **Phase 3:** Filled-context scaling, 80% real-token fill, `prompt_eval_count` verified per request
- **Phase 4:** Quality battery, 5 tasks × 3 runs, scored by Python script
- **Phase 5:** Cold-start TTFT (model fully unloaded → first token, n=3)
- **Long-context quality:** 16K and 32K filled context, multi-hop reasoning and synthesis tasks
- **40-CU re-run:** 11-model subset, paired 24-CU vs 40-CU arms

**Working-set guard:** The harness skips any cell whose projected working set (model weights + Q4_0 KV footprint at target context) exceeds the VM ceiling (14.7 GiB for the canonical context sweep, 11 GiB for the 40-CU re-run, 15 GiB for the Granite extreme ladder). This prevents OOM-killing systemd rather than silently producing bad data. **Note:** verify `pages_limit` reads 4194304 before sweeping (§3.3) — a guard set against a silently capped pool will skip cells that are actually reachable at the full 16 GiB.

**Note on 31-model cohort vs additional reference builds:** The 31-model cohort carries Phases 1–5 and the basic-task quality battery. Six additional reference builds (Qwen3.6 35B-A3B, gemma4-latest, granite-4.0-h-tiny, gpt-oss-20b, QwQ-32B, Mistral-Small-3.2) are reported only where named and are not counted in the cohort statistics.

---

## B2. Statistical Validation

3 runs × 8 models at 4K context. CV (coefficient of variation) ≤ 0.36% across all models — low variance expected for a single-tenant UMA system with no PCIe jitter and all background services stopped.

| Model | Median (tok/s) | Range | CV% |
|-------|:--------------:|:-----:|:---:|
| qwen3:14b | 20.1 | 20.1–20.1 | 0.04 |
| mistral-nemo:12b | 26.0 | 26.0–26.0 | 0.01 |
| qwen3:8b | 31.6 | 31.6–31.7 | 0.14 |
| qwen3.5:9b | 23.1 | 23.1–23.1 | 0.15 |
| llama3.2:3b | 80.6 | 80.5–80.7 | 0.12 |
| phi4-mini | 67.9 | 67.8–68.0 | 0.10 |
| qwen3.5-35b-a3b | 25.1 | 24.9–25.1 | 0.36 |
| Qwen3-30B-A3B Q2_K | 41.5 | 41.4–41.7 | 0.35 |

The dense 12–14B models hold the tightest CV (≤0.04%); the two MoE variants have the loosest (0.35–0.36%), consistent with expert routing adding a small stochastic element.

The context-scaling cells (Table B5) were also collected at n=3; mean within-cell generation CV across those 23 canonical cells is 0.43%, maximum 2.3% (mistral-nemo:12b at filled 64K).

---

## B3. Generation Speed

> All via Ollama 0.20.0, verified-stock 24-CU, n=3, 4K context. Models available via direct llama.cpp path are noted separately (§4.8, §4.9).

| # | Model | Params | Quant | Gen tok/s | Prefill tok/s | TTFT | VRAM | Quality |
|:-:|-------|:------:|:-----:|:---------:|:-------------:|:----:|:----:|:-------:|
| 1 | llama3.2:3b | 3.2B | Q4_K_M | **80.6** | 384.9 | — | 2.2 GiB | 93% |
| 2 | phi4-mini | 3.8B | Q4_K_M | **67.9** | 357.5 | — | 2.5 GiB | 93% |
| 3 | gemma3:4b | 4B | Q4_K_M | **47.8** | 328.7 | — | 3.8 GiB | 100% |
| 4 | Qwen3-30B-A3B Q2_K | 30.5B/3B | Q2_K | **41.5** | 131.5 | — | 10.7 GiB | 27%⁶ |
| 5 | qwen3:8b | 8.2B | Q4_K_M | **31.6** | 161.4 | — | 5.1 GiB | 100% |
| 6 | ★ qwen3.5:9b | 9.7B | Q4_K_M | **23.1** | 143.1 | 12.0s | 7.9 GiB | 100% |
| 7 | mistral-nemo:12b | 12.2B | Q4_0 | **26.0** | 130.1 | — | 6.7 GiB | 80% |
| 8 | deepseek-r1:14b | 14B | Q4_K_M | **22.1** | 82.7 | 17.1s | 8.5 GiB | 100% |
| 9 | qwen3:14b | 14.8B | Q4_K_M | **20.1** | 86.4 | — | 8.9 GiB | 100% |
| 10 | ★ qwen3.5-35b-a3b | 35B/3B | IQ2_M | **25.1** | 147.3 | 21.0s | 12.3 GiB | 93% |

> ★ = production recommendation. ⁶ = think tokens leak into response; scores not meaningful.

**Key patterns:**
- Dense model throughput scales inversely with parameter count: 3B ≈ 68–81, 8B ≈ 26–40, 14B ≈ 20–22 tok/s
- The Qwen3.5-35B-A3B MoE (3B active) outpaces all tested 14B dense models at 4K context
- Via llama.cpp directly, MoE models run substantially faster (59.5 tok/s for 35B-A3B, 104 tok/s for granite-4.0-h-tiny)

**Extended model set (single-run or from other passes):**

| Model | Params | tok/s | VRAM | Quality |
|-------|:------:|:-----:|:----:|:-------:|
| qwen2.5:3b | 3.1B | ~100 | 2.1 GiB | 73% |
| qwen3:4b | 4B | ~74 | 2.9 GiB | 33%⁶ |
| qwen3-abl:8b | 8.2B | ~45 | 4.9 GiB | 100% |
| granite3.3:8b | 8B | ~46 | 4.9 GiB | 80% |
| glm4:9b | 9B | ~45 | 5.1 GiB | 93% |
| deepseek-r1:8b | 8B | ~43 | 5.1 GiB | 73% |
| gemma2:9b | 9.2B | ~39 | 6.9 GiB | 100% |
| gemma3:12b | 12B | ~29 | 8.7 GiB | 100% |
| Qwen3-Coder-30B-A3B | 30.5B/3.3B | ~58 (llama.cpp) | 11.0 GiB | 87% |
| qwen2.5:7b | 7.6B | 55† | 4.4 GiB | 20%† |

> † qwen2.5:7b has a severe intermittent loading bug — see §B3.1 below.

### B3.1 qwen2.5:7b intermittent loading bug

qwen2.5:7b exhibits a non-deterministic load failure with a 72% failure rate across 18 test cycles. Symptoms:
- `eval_count = 0`, `load_duration = 0` in the Ollama response despite HTTP 200
- Output is present but often gibberish (the model generates tokens but the performance counter resets)
- When it does load and run cleanly: 55 tok/s, 32K filled-context ceiling, mostly-gibberish output (3/15 quality: only fact-recall keyword pass)

Failure pattern was tested across cold load, warm sequential, model-switch, and rapid-fire invocation patterns. No trigger reliably causes or prevents the failure. The failure is Ollama-specific — no equivalent test was run with llama-completion.

The most likely cause is a model-loading race condition in Ollama for this specific GGUF format. The model is not recommended for production use without a retry wrapper and `eval_count > 0` validation. If you need a fast 7B model, `qwen3:8b` (31.6 tok/s, 100% quality, no loading issues) or `qwen2.5:3b` (~100 tok/s) are stable alternatives.

![Generation speed — all models](images/charts/bench-generation-speed-all.png)

![Speed vs quality](images/charts/bench-speed-vs-quality.png)

![VRAM usage](images/charts/bench-vram-usage.png)

---

## B4. Quality Assessment

> 5 tasks × 3 runs per model. Scored by Python script: keyword match, JSON parse, regex, exact number. Tasks: summarization, JSON extraction, fact recall, instruction following, arithmetic (17×23=391).

| # | Model | Sum | JSON | Fact | Instr | Arith | Total | % |
|:-:|-------|:---:|:----:|:----:|:-----:|:-----:|:-----:|:-:|
| 1 | gemma3:4b | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | **15/15** | **100** |
| 2 | lexi-8b | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | **15/15** | **100** |
| 3 | qwen3-abl-nothink:8b | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | **15/15** | **100** |
| 4 | qwen3-abliterated:8b | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | **15/15** | **100** |
| 5 | qwen3:8b | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | **15/15** | **100** |
| 6 | qwen3:8b-nothink | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | **15/15** | **100** |
| 7 | qwen3:8b-q8_0 | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | **15/15** | **100** |
| 8 | gemma2:9b | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | **15/15** | **100** |
| 9 | ★ qwen3.5:9b | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | **15/15** | **100** |
| 10 | gemma3:12b | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | **15/15** | **100** |
| 11 | phi4:14b | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | **15/15** | **100** |
| 12 | qwen3-abliterated:14b | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | **15/15** | **100** |
| 13 | qwen3:14b | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | **15/15** | **100** |
| 14 | deepseek-r1:14b | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | **15/15** | **100** |
| 15 | ★ Qwen3.5 MoE 35B-A3B | 3/3 | 3/3 | 3/3 | 2/3 | 3/3 | **14/15** | **93** |
| 16 | phi4-mini | 3/3 | 3/3 | 3/3 | 2/3 | 3/3 | **14/15** | **93** |
| 17 | llama3.2:3b | 3/3 | 3/3 | 3/3 | 2/3 | 3/3 | **14/15** | **93** |
| 18 | llama3.1:8b | 3/3 | 3/3 | 3/3 | 2/3 | 3/3 | **14/15** | **93** |
| 19 | glm4:9b | 2/3 | 3/3 | 3/3 | 3/3 | 3/3 | **14/15** | **93** |
| 20 | Qwen3-Coder-30B-A3B | 1/3 | 3/3 | 3/3 | 3/3 | 3/3 | **13/15** | **87** |
| 21 | seed-coder-abliterate:8b | 3/3 | 3/3 | 3/3 | 3/3 | 1/3 | **13/15** | **87** |
| 22 | granite3.3:8b | 3/3 | 3/3 | 3/3 | 3/3 | 0/3 | **12/15** | **80** |
| 23 | mistral-nemo:12b | 3/3 | 3/3 | 3/3 | 3/3 | 0/3 | **12/15** | **80** |
| 24 | qwen2.5:3b | 3/3 | 0/3 | 3/3 | 2/3 | 3/3 | **11/15** | **73** |
| 25 | deepseek-r1:8b | 3/3 | 3/3 | 3/3 | 2/3 | 0/3 | **11/15** | **73** |
| 26 | qwen2.5-coder:7b | 0/3 | 0/3 | 3/3 | 0/3 | 3/3 | **6/15** | **40** |
| 27 | qwen3:4b ⁶ | 1/3 | 0/3 | 3/3 | 0/3 | 1/3 | **5/15** | **33** |
| 28 | Qwen3-30B-A3B Q2_K ⁶ | 0/3 | 0/3 | 3/3 | 0/3 | 1/3 | **4/15** | **27** |
| 29 | qwen2.5:7b² | 0/3 | 0/3 | 3/3 | 0/3 | 0/3 | **3/15** | **20** |
| 30 | qwen3.5-27b-iq2m⁷ | — | — | — | — | — | **8/15** | **53%** |

> ⁶ Think tokens leak into visible response — scores reflect token budget exhaustion, not model capability.
> ² qwen2.5:7b: 72% intermittent load failure; gibberish output when loaded. Only fact recall passes.
> ⁷ qwen3.5-27b-iq2m (~13 GiB IQ2_M): re-measured at the full 16 GiB pool (§3.3) — loads and runs (n=3 speed 8.0/7.4/6.8 tok/s at 4K/16K/32K, slow but functional). Competence-battery score **53% (8/15)**: valid JSON and 5-item instruction-following degrade at IQ2_M. The earlier all-zero basic-task cells were a load failure under a silently capped pool and are superseded.

**Quality tier summary** (5 tasks × 3 runs; the two separately-listed models below are excluded from the main distribution, matching the accompanying paper's Table 8):
- **100%** (15/15) — 14 models: all 14B, the Qwen3 8B family, gemma3:4b/12b, gemma2:9b, lexi-8b, qwen3.5:9b
- **93%** (14/15) — 5 models: 35B-A3B MoE, phi4-mini, llama3.2:3b, llama3.1:8b, glm4:9b
- **87%** (13/15) — 2 models: Qwen3-Coder-30B-A3B, seed-coder-abliterate:8b
- **80%** (12/15) — 2 models: granite3.3:8b, mistral-nemo:12b (both fail arithmetic)
- **73%** (11/15) — 2 models: qwen2.5:3b, deepseek-r1:8b
- **≤40%** — 3 models: qwen2.5-coder:7b (40%), qwen3:4b (33%), Qwen3-30B-A3B Q2_K (27%) — think-token leakage or specialised/broken
- *Listed separately:* **qwen3.5-27b-iq2m — 53%** (functional; valid JSON and 5-item instruction-following degraded at IQ2_M) and **qwen2.5:7b — 20%** (intermittent loading bug)
- Every recommended (★) model scores ≥93%. Arithmetic (17×23=391) is the hardest task — four models here score 0/3; fact recall is easiest — every testable model passes.

> **Caveat:** These tasks are simple enough to detect broken configurations rather than measure reasoning depth. Even 3B models score 93%. They do not test nuance, chain-of-thought reasoning, or generation quality where larger models are expected to have real advantages.

![Quality scores](images/charts/bench-quality-all.png)

---

## B5. Context Scaling — Filled Context

See §4.5 for methodology. The canonical n=3 results are reproduced from §4.5 tables. This section adds the full 31-model sweep data.

![Context degradation — production models](images/charts/bench-context-degradation.png)

**Context ceiling distribution across 31 models:**
- 22/31 (71%) reach 64K filled context under the canonical n=3 protocol (the early single-run campaign showed 24/31; under n=3 the near-envelope dense models qwen3:8b and qwen3:14b time out at 64K — see §4.5a for the full reconciliation)
- the remainder are limited to 32K (native limits, latency, or near-envelope timeout) or to ≤16K by native window (phi4:14b 16K, gemma2:9b 8K)
- the Qwen3.5-35B-A3B MoE reaches 64K at the full 16 GiB pool (§3.3, §B8.2)

![Context ceiling heatmap](images/charts/bench-context-heatmap.png)

---

## B6. Long-Context Quality

### B6.1 Embedded fact retrieval (16K) — 100% pass

Three unique facts at 25%, 50%, 75% positions in 16K filled context (2 runs per cell, 18 trials total):

| Model | 25% depth | 50% depth | 75% depth | Total |
|-------|:---------:|:---------:|:---------:|:-----:|
| qwen3.5:9b | 2/2 ✅ | 2/2 ✅ | 2/2 ✅ | **6/6** |
| Qwen3.5 MoE 35B-A3B | 2/2 ✅ | 2/2 ✅ | 2/2 ✅ | **6/6** |
| phi4-mini | 2/2 ✅ | 2/2 ✅ | 2/2 ✅ | **6/6** |
| **Total** | | | | **18/18 (100%)** |

### B6.2 Multi-hop reasoning & synthesis (16K + 32K)

Four task types at 16K and 32K filled context — the haystack is filled to 80% with real text spanning five technical domains (semiconductor, networking, biology, climate, astronomy), with facts embedded at deterministic positions rather than repetitive filler. 48 trials (3 models × 4 task types × 2 contexts × 2 runs).

| Task type | Pass/Total | Rate | Pattern |
|-----------|:----------:|:----:|---------|
| Synthesis: timeline | 12/12 | 100% | Universal pass |
| Synthesis: contradictions | 11/12 | 92% | Reliable |
| Multi-hop: population | 4/12 | 33% | Budget-limited |
| Multi-hop: budget | 1/12 | 8% | Budget-limited |

> **Important — the 300-token battery is output-budget-limited, and a 1024-token re-run resolves it.** All three models were re-run on both multi-hop tasks at a 1024-token budget (n=3 per cell, 16K + 32K = 12 trials/model). The result splits cleanly by model scale:
>
> | Model | Multi-hop @ 1024-tok (12 trials) | Reading |
> |-------|:---:|---|
> | qwen3.5:9b | **12/12** | Truncation artefact — full recovery |
> | Qwen3.5 MoE 35B-A3B | **12/12** | Truncation artefact — full recovery |
> | phi4-mini | **2/12** | Genuine multi-hop limit at 3.8B scale |
>
> So the original low rates were a short output window truncating chain-of-thought before the answer — for the two stronger models. The 3.8B phi4-mini stays weak even with the larger budget, which is a real reasoning-capability limit at that scale, not a measurement artefact.

Under the budget-limited 300-token battery the three models scored similarly (qwen3.5:9b and Qwen3.5 MoE 10/16, phi4-mini 8/16); the 1024-token re-run resolves this into a clear capability split (two larger models 12/12, phi4-mini 2/12).

![Long-context quality heatmap](images/charts/bench-longctx-quality.png)

### B6.3 Five-needle recall at 32K–128K

Five distinct fixed-content codes planted at 10/30/50/70/90% of a filler document. Model asked to enumerate all codes. Scored by literal substring match (whitespace-normalized).

| Model | 32K | 64K | 128K | Notes |
|-------|:---:|:---:|:----:|-------|
| qwen3.5:9b | 5/5 | 5/5 | 5/5 | All tiers pass |
| deepseek-r1-14b | 5/5 | 5/5 | n/a | 128K over budget |
| granite-4.0-h-tiny | 5/5 | 5/5 | 5/5 | All tiers pass |
| gemma4-latest | 0/5 | 0/5 | 0/5 | Format mismatch† |

> †gemma4-latest emits chain-of-thought reasoning rather than echoing the planted codes under the literal substring scorer. This is a model output format issue — the model correctly processes the context but expresses answers differently. Not a hardware failure.

> qwen3.5:9b and granite-4.0-h-tiny both retrieve all 5 needles at 128K (TTFT ~929s ≈ 15.5 min and ~147s ≈ 2.4 min respectively). The 128K context allocates and retrieves correctly — it just takes a very long time to prefill for the 9B model.

### B6.4 Granite-4.0-h-tiny extreme context ladder

Granite-4.0-h-tiny (hybrid Mamba/Transformer architecture, ~3.4B total) at verified-stock 24-CU:

| Context | Gen tok/s | Prefill tok/s | Needle | TTFT |
|:-------:|:---------:|:-------------:|:------:|:----:|
| 4K | 104.2 | 510.6 | — | — |
| 64K | 86.4 | ~420 | 5/5 | ~2.4 min |
| 128K | 74.0 | 420 | 2/2 | ~2.4 min |
| 192K | 65.4 | 347 | 2/2 | — |
| 256K | VM ceiling | — | — | projected >15 GiB |

Granite has the best long-context stability of any model tested: **~83% throughput retention** from 4K→64K at stock 24-CU (86.4 / 104.2 tok/s), rising to **87%** at 40-CU (110.0 / 126.0 tok/s, §B9.2). For comparison, most dense models lose far more over the same 4K→64K span (qwen3.5:9b −29%, phi4-mini −77%; see §4.5). The hybrid-Mamba design (see glossary) is the reason — its state-space layers keep per-token cost almost flat as context grows, where standard attention cost climbs with every token in the window. The 64K figure here is the canonical n=2 ladder value from §B9.2.

---

## B7. Cold-Start Timing

Cold-start TTFT (model fully unloaded → first generated token, full `drop_caches`, n=3):

| Model | Run 1 | Run 2 | Run 3 | Median | Load time | NVMe rate |
|-------|:-----:|:-----:|:-----:|:------:|:---------:|:---------:|
| Qwen3.5-35B-A3B (11 GiB GGUF) | — | — | — | **21.0s** | 20.0s | ~0.55 GB/s |
| qwen3.5:9b (6.6 GiB GGUF) | 11.9s | 6.8s | 7.0s | **12.0s** | 11.7s | ~0.56 GB/s |
| deepseek-r1:14b (8.4 GiB GGUF) | — | — | — | **17.1s** | 16.6s | ~0.51 GB/s |

All three models load at essentially the same NVMe rate (~0.55 GB/s), consistent with a single NVMe-bound load path. The qwen3.5:9b Run 1 outlier (11.9s) reflects GGUF not yet in Linux page cache.

With `OLLAMA_KEEP_ALIVE=30m`, cold start occurs only after 30 minutes idle. Warm TTFT: 0.2–2.1s.

**Signal chat latency profile:**

| State | TTFT | Gen speed |
|-------|:----:|:---------:|
| Warm, short prompt (<1K) | 0.2–2.1s | ~25 tok/s |
| Warm, medium prompt (~3K) | ~15s | ~25 tok/s |
| Cold start (after 30 min) | ~21s (35B MoE) / ~12s (9B) | — |
| 16K filled context | ~170s TTFT | 21 tok/s |
| 32K filled context | ~300s TTFT | 18.6 tok/s |
| 64K filled context | ~600s TTFT | 16.3 tok/s |

---

## B8. Quantization Impact

**Model quantization (qwen3:8b):**

| Model Quant | Gen tok/s | Prefill tok/s | VRAM @4K | Quality |
|:-----------:|:---------:|:-------------:|:--------:|:-------:|
| Q4_K_M (deployed) | **31.6** | 161.4 | 5.1 GiB | 100% |
| Q8_0 | **26.1** | 196.3 | 8.5 GiB | 100% |

Q8_0 carries 67% more weight data but is only 17% slower during generation; it's actually 22% *faster* on prefill. The non-linear relationship is consistent with Q8_0 requiring simpler dequantization than the block-scaled Q4_K_M format on a memory-bandwidth-bounded path.

**KV cache quantization (qwen3.5:9b at long context):**

| KV Type | Gen @ 16K | Gen @ 32K | CV |
|:-------:|:---------:|:---------:|:--:|
| Q4_0 (deployed) | 21.4 | 18.6 | 0.69% / 0.29% |
| Q8_0 | 21.5 | 18.8 | 0.07% / 0.16% |
| FP16 | — | — | working set exceeds ceiling |

Delta Q8_0 vs Q4_0: −0.3% at 16K, −1.1% at 32K. Both deltas are within run-to-run CV.

Q4_0 doubles the context slots available before hitting the working-set ceiling, with no meaningful speed penalty. The quality cost is a separate matter and is not negligible for every model — see the correction in §3.4.

> **Why no speed penalty?** The most likely explanation is that Ollama's Vulkan/RADV backend does not implement a distinct Q8_0 KV kernel on GFX1013 — it accepts `OLLAMA_KV_CACHE_TYPE=q8_0` and reports it in the systemd environment, but internally falls back to Q4_0 compute paths. The delta (≤1.1%, within CV) is consistent with two runs of the same operation rather than genuinely different precision. This remains a hypothesis — no kernel-level profiling was performed to confirm it. What is confirmed: Q4_0 provides 2× capacity vs Q8_0 with identical measured throughput. Later graded measurement showed it is not the optimal setting for every model (§3.4).

### B8.1 MXFP4 path — gpt-oss-20b

The OpenAI gpt-oss-20b model ships with MXFP4 weights, a non-standard sub-byte format. Results at 4K context, n=3:

| Backend | Gen tok/s | CV% | Notes |
|---------|:---------:|:---:|-------|
| llama-completion b9265 | **66.1** | 0.85 | Native MXFP4 path |
| Ollama 0.20.0 | **45.9** | 0.11 | Internal dequantization fallback |

The ~32–44% gap between paths (larger than for dense models) indicates Ollama is taking a less direct kernel path for MXFP4 on the BC-250, likely on-the-fly dequantization to a wider intermediate type. The practical reading: MXFP4 models are better served through llama.cpp directly when throughput matters.

Earlier llama.cpp build (b8959) failed to load MXFP4 on BC-250 under llama-completion; b9265 added native support.

### B8.2 Large dense models at the practical UMA ceiling

A first attempt at QwQ-32B and Mistral-Small-3.2 used Q4_K_M / IQ3_M quantizations (~14 GiB weights). Both loaded but were non-functional: Mistral Q4_K_M took 5.3 min to read weights and prefilled at 0.55 tok/s; IQ3_M QwQ timed out before producing a token. Dropping to IQ2_M / Q3_K_M (~11 GiB weights) restored normal operation.

> **Practical UMA ceiling (16 GiB pool).** With `pages_limit` at the full 16 GiB (§3.3), models with a GTT footprint up to ~13 GiB run fine: **gemma4-26b-q3 → 32K, gpt-oss-20b → 64K, the 35B-A3B MoE → 64K** (all n=3). The ~14 GiB Mistral-Small Q4 still fails (4K timeout, 0.3 GiB free) — the binding limit is the **16 GB physical RAM** (weights + KV + compute + OS), which a 14 GiB-weight *dense* model exhausts, not a software cap. So the practical weight ceiling is ~13 GiB, set by physical RAM. The MoE clears the same range comfortably because only the 3B-active subset is hot per token.

---

## B9. 40-CU Unlock — Detailed Results

See §3.9 for unlock instructions and §Update for the summary. This section has the full tables.

### B9.1 Short-prompt A/B (4K context, n=3)

Same prompt, KV-cache type, flash-attention, and llama.cpp build (b9265) between arms. Full reboot between arms to reset AMDGPU governor and VRAM state. All 11 generation and prefill deltas are positive (p < 0.01, sign test, two-sided).

| Model | Gen 24-CU | Gen 40-CU | Δ gen | Pfill 24-CU | Pfill 40-CU | Δ pfill |
|-------|:---------:|:---------:|:-----:|:-----------:|:-----------:|:-------:|
| qwen3.5:9b (Ollama) | 23.1 | 31.1 | 1.34× | 143.1 | 225.3 | 1.57× |
| gemma4-latest (Ollama) | 28.9 | 33.0 | 1.14× | 304.0 | 463.5 | 1.52× |
| deepseek-r1-14b | 21.2 | 30.4 | 1.43× | 98.0 | 140.5 | 1.43× |
| gpt-oss-20b MXFP4 | 66.1 | 87.5 | 1.32× | 181.0 | 248.3 | 1.37× |
| gpt-oss-20b (Ollama) | 45.9 | 51.4 | 1.12× | 253.6 | 390.4 | 1.54× |
| qwen3-coder-30b IQ2_M | 57.7 | 76.7 | 1.33× | 178.2 | 264.6 | 1.49× |
| qwen3.5-35b-a3b IQ2_M | 59.5 | 78.7 | 1.32× | 171.8 | 245.9 | 1.43× |
| qwen3.6-35b-a3b IQ2_M | 59.6 | 78.0 | 1.31× | 170.8 | 250.2 | 1.46× |
| granite-4.0-h-tiny | 104.2 | 129.2 | 1.24× | 510.6 | 765.0 | 1.50× |
| mistral-small-3.2 (Ollama) | 11.6 | 18.3 | 1.57× | 51.5 | 83.7 | 1.62× |
| qwq-32b IQ2_M | 9.6 | 14.9 | 1.55× | 47.9 | 74.8 | 1.56× |
| **Median** | | | **1.32×** | | | **1.50×** |

**Two regularities:**
1. **Prefill gains more than generation** (1.50× vs 1.32× median): adding compute helps the compute-heavy parallel prefill phase more than single-token decode, which is dominated by sequential weight reads.
2. **Models already running fast at 24-CU gain least from unlock**: granite-4.0-h-tiny (1.24×) and gpt-oss-20b Ollama (1.12×) are already bandwidth-efficient; models with larger compute headroom gain more (deepseek-r1: 1.43×, mistral-small: 1.57×).

![40-CU unlock A/B chart](images/charts/bench-cu-unlock.png)

### B9.2 Filled-context ladder at 40-CU

Generation speed (tok/s) at 80% real-token fill. n=2 runs per cell, KV q4_0, llama.cpp b9265, oberon 1.5 GHz cap. Sources: `results-phase-d-stage2/` (40-CU light models) vs `results-phase-d-24cu-ladder/` (24-CU); the heavy MoEs are `results-moe-cu-ladder/` (both arms, 14.7 GiB working-set guard).

**Generation speed (tok/s):**

| Model | CU | 4K | 8K | 16K | 24K | 32K | 48K | 64K |
|-------|:--:|:--:|:--:|:---:|:---:|:---:|:---:|:---:|
| granite-4.0-h-tiny | 24 | 102.6 | 101.2 | 98.9 | 96.4 | 94.3 | 90.0 | 86.4 |
| granite-4.0-h-tiny | **40** | **126.0** | **121.8** | **122.6** | **116.6** | **115.5** | **113.5** | **110.0** |
| qwen3.5:9b (Ollama) | 24 | 23.1 | 22.5 | 21.4 | 19.4 | 18.6 | 17.7 | 16.3 |
| qwen3.5:9b (Ollama) | **40** | **31.3** | **30.5** | **29.2** | **26.4** | **25.6** | **25.1** | **23.4** |
| gemma4-latest | 24 | 26.7 | 27.4 | 25.5 | 24.3 | 22.6 | 21.2 | 18.8 |
| gemma4-latest | **40** | **30.9** | **31.1** | **30.1** | **28.8** | **27.2** | **26.1** | **24.0** |
| deepseek-r1-14b | 24 | 18.6 | 16.6 | 13.5 | 11.4 | — | — | — |
| deepseek-r1-14b | **40** | **27.4** | **24.5** | **20.2** | **17.6** | — | — | — |
| *Heavy MoEs (14.7 GiB guard):* | | | | | | | | |
| Qwen3.5-35B-A3B | 24 | 56.5 | 54.0 | 50.2 | 46.0 | 42.8 | 37.4 | 33.5 |
| Qwen3.5-35B-A3B | **40** | **74.1** | **71.2** | **67.7** | **62.4** | **59.7** | **53.0** | **47.8** |
| Qwen3.6-35B-A3B | 24 | 56.2 | 53.6 | 50.0 | 45.8 | 42.7 | 37.4 | 33.5 |
| Qwen3.6-35B-A3B | **40** | **73.6** | **71.4** | **67.2** | **62.0** | **59.2** | **52.9** | **47.9** |
| qwen3-coder-30b | 24 | 48.8 | 41.6 | 32.7 | 26.6 | 22.7 | 17.4 | 14.1 |
| qwen3-coder-30b | **40** | **65.5** | **57.5** | **46.6** | **39.0** | **33.9** | **26.6** | **21.8** |
| gpt-oss-20b (MXFP4) | 24 | 64.8 | 61.6 | 57.5 | 53.5 | 50.3 | 44.9 | 40.4 |
| gpt-oss-20b (MXFP4) | **40** | **86.0** | **82.6** | **78.2** | **74.0** | **69.8** | **63.0** | **57.7** |

> deepseek-r1-14b stops at 24K (ladder halted at VM-ceiling; same UMA budget at 24 or 40 CU). gemma4-latest: throughput healthy at both CU counts but 0/2 needle recall at every tier (chain-of-thought output format).
>
> **Heavy MoEs now characterized at long context.** Re-run under the 14.7 GiB working-set guard (the over-conservative 11 GiB projection had falsely excluded them — see note below), all four heavy MoEs climb the **full 4K→64K ladder at both CU counts with 2/2 needle retrieval at every tier**. The flagship Qwen3.5-35B-A3B holds 74.1→47.8 tok/s at 40-CU (56.5→33.5 at 24-CU); even qwen3-coder-30b, the heaviest decode, sustains 65.5→21.8. So the sparse-MoE throughput advantage survives long context **under the unlock**, not just at stock 24-CU. (The original 11 GiB guard projected MoE KV-cache ~16× too high; the Ollama GTT high-water tops out near 12.5 GiB at 64K, well under 14.7, so the cells run safely.)

**CU-unlock speed-up (40-CU / 24-CU) per tier:**

| Model | 4K | 8K | 16K | 24K | 32K | 48K | 64K |
|-------|:--:|:--:|:---:|:---:|:---:|:---:|:---:|
| granite-4.0-h-tiny | 1.23× | 1.20× | 1.24× | 1.21× | 1.22× | 1.26× | **1.27×** |
| qwen3.5:9b | 1.35× | 1.36× | 1.36× | 1.36× | 1.38× | 1.41× | **1.43×** |
| gemma4-latest | 1.16× | 1.14× | 1.18× | 1.19× | 1.20× | 1.23× | **1.28×** |
| deepseek-r1-14b | 1.48× | 1.48× | 1.49× | **1.55×** | — | — | — |
| **Light-model median** | 1.29× | 1.28× | 1.30× | 1.29× | 1.22× | 1.26× | 1.28× |
| Qwen3.5-35B-A3B | 1.31× | 1.32× | 1.35× | 1.36× | 1.39× | 1.42× | **1.43×** |
| Qwen3.6-35B-A3B | 1.31× | 1.33× | 1.34× | 1.35× | 1.39× | 1.41× | **1.43×** |
| qwen3-coder-30b | 1.34× | 1.38× | 1.43× | 1.47× | 1.49× | 1.53× | **1.55×** |
| gpt-oss-20b (MXFP4) | 1.33× | 1.34× | 1.36× | 1.38× | 1.39× | 1.40× | **1.43×** |
| **MoE median** | 1.32× | 1.33× | 1.36× | 1.37× | 1.39× | 1.42× | **1.43×** |

**Overall medians: light models 1.27× (25 cells); heavy MoEs 1.38× (28 cells).**

The speed-up grows with context depth for **every** model class (granite 1.23→1.27×, qwen3.5:9b 1.35→1.43×, the MoEs from ~1.32× at 4K to 1.43× at 64K, qwen3-coder-30b steepest at 1.34→1.55×), consistent with the rising share of KV-cache attention computation that benefits from more CUs. The MoEs gain more overall (1.38× vs 1.27×) because they leave more compute headroom at 24-CU than the bandwidth-bound granite/gemma hybrids. These numbers are conservative: the 40-CU arm runs ~3–4% lower mean sclk under the governor (more power → more thermal → lower clock). Normalizing by sclk raises the light-model median from 1.27× to ~1.31×.

### B9.3 Thermal and power at 40-CU

| Metric | 24-CU | 40-CU |
|--------|:-----:|:-----:|
| Median power per active cell | 101 W | 116 W |
| Peak edge temperature (full sweep) | 82°C | 87–95°C |
| Mean clock under inference | 1.46 GHz | 1.41 GHz |

> Power from uncalibrated AMDGPU SMU `power1_average` sensor. No accuracy specification from AMD for this sensor on Cyan Skillfish. No wall-meter cross-check performed. These are operating-regime telemetry readings, not calibrated efficiency numbers.

---

## B10. Roofline Analysis

> **In plain terms:** the *roofline* model answers one question — is this workload starved for compute, or starved for memory bandwidth? Two ceilings are measured: how fast the GPU can crunch numbers (FLOP/s) and how fast it can stream weights out of memory (GB/s). Where those two lines cross is the **ridge point**. A workload whose *arithmetic intensity* (math done per byte read) falls to the left of the ridge is **bandwidth-bound** — adding compute units barely helps; the only real lever is moving fewer bytes per token (smaller models, lower-bit quantization, or MoE sparsity). LLM token generation lives firmly on the left. This is the single fact that explains most of the benchmark behavior in this document.

Two Vulkan compute microbenchmarks executed on the verified-stock 24-CU board under the oberon 1500 MHz cap:

| Measurement | Value |
|-------------|:-----:|
| Peak streaming bandwidth (512 MiB copy) | **357 GB/s** |
| Peak FP32 throughput (8 independent FMA chains/thread) | **3901 GFLOP/s** |
| **Ridge point** | **10.9 FLOP/byte** |

Arithmetic intensity of single-token decode: `AI = 2 FLOP / bytes_per_weight` — each weight is read once and used in a single multiply-add, which is 2 floating-point operations, so the intensity is fixed entirely by how many bytes each weight occupies. For all quantizat