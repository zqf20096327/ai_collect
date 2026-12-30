<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/nest-logo-dark.png">
    <img src="assets/nest-logo-light.png" alt="Nest-LLM" width="320">
  </picture>
</p>

<p align="center">
  <strong>Ouroboros's customized NVIDIA Blackwell (<code>sm_120</code>) local LLM inference engine &amp; hardware-matched 16 GB GPU recipe hub.</strong>
</p>

> **Built on upstream [Basalt](https://github.com/jesdga95/basalt)** (`v0.12.0`, MIT License, Copyright © 2026 Jesús Gulfo — including live multi-adapter LoRA & control vectors, Hy4.1-flash, fused Qwen4 drafter/verify, Mistral 5 TC GDP scan & long-prompt IMA fix, Muse Glimmer `-232 MiB` STQ VRAM savings, and `2.4×` faster Windows RAM expert loading) with **Nest-LLM's custom Blackwell CUDA/C++ engine stack** (load-time **NVFP-Dual** & **NVFP4 `4.5 bpw`** int8 Tensor Core quantizers, gateless `relu²` EXL3 `v6/v8` + `EXL3_K8/10/12` dense trunk, SMEM candidate-selector caching, wave-exact STQ prefill, 32 GB ZERO-SSD GPU-homed tiering, and built-in runtime self-awareness). Splitting into **Nest-LLM** keeps our engine modifications clearly distinct from upstream Basalt and puts every supported model + hardware recipe into one clean branch flowchart.

---

## Hardware Flowchart — Pick Your System, Jump to Your Branch

**Build `main` once** — the single `Nest-LLM` binary runs **every** recipe below. Follow your hardware down to your branch:

```mermaid
flowchart TD
    START["Your Rig: Single 16 GB NVIDIA Blackwell GPU<br/>(RTX 5080 / RTX 5070 Ti / RTX 5060 Ti 16 GB)"] --> RAM{"How much System RAM do you have?"}

    RAM -->|"16 GB - 24 GB RAM"| M_ONLY["recipe/muse-glimmer-30b-16gb<br/>Muse Glimmer 1.5 30B Dense<br/>~1-2 GiB RAM | 262K ctx | Vision + Video<br/>194 - 1,032 tok/s"]

    RAM -->|"32 GB RAM"| GOAL32{"What matters most?"}
    GOAL32 -->|"Max Dense 30B Intelligence<br/>+ Low RAM Footprint"| M32["recipe/muse-glimmer-30b-16gb<br/>Muse Glimmer 1.5 30B (STQ-NVFP-Dual)<br/>194 - 1,032 tok/s | 262K | Vision + Video"]
    GOAL32 -->|"Fastest Speed + 8 Parallel Agents<br/>+ Up to 1M Context"| Q32["recipe/qwen4-35b-16gb<br/>Qwen4-35B-A3B (GPTQ-NVFP4 + DFlash2)<br/>406 - 1,622 tok/s | 262K-1M | Vision + Video"]
    GOAL32 -->|"95B MoE Frontier Tier<br/>ZERO SSD on 32 GB RAM"| N32["recipe/mistral5-nano-95b-32gb<br/>Mistral-5-Nano 95B Zipf3-EXL3 v2<br/>19.3 GiB RAM (0% SSD) | 262K | Vision<br/>214 - 662 tok/s | P3/P4 10/10"]

    RAM -->|"48 GB - 64 GB+ RAM"| GOAL64{"What matters most?"}
    GOAL64 -->|"220B MoE Flagship (STQ-2.25)<br/>0% SSD Expert Spill + Gen4 Engram"| H64["recipe/hy4.1-flash-220b-64gb<br/>Hy4.1-Flash 220B (All-41 Hessian STQ-2.25)<br/>39.3 GiB RAM (0% spill) | 1M | Vision + DFly2.1<br/>83.4-110.2 tok/s | 2,082 pp16k | 80.4% BF16 Top-1"]
    GOAL64 -->|"95B MoE Max Fidelity (3.12 bpw EXL3)<br/>+ 512K Lossless FP8 Context"| N64["recipe/mistral5-nano-95b-64gb<br/>Mistral-5-Nano 95B V4 (EXL3 + NVFP4 Trunk)<br/>219 - 282 tok/s | 512K | Vision"]
    GOAL64 -->|"Max Dense 30B Intelligence<br/>(194 - 1,032 tok/s)"| M64["recipe/muse-glimmer-30b-16gb"]
    GOAL64 -->|"Max Speed & 8-Agent Throughput<br/>(406 - 1,622 tok/s)"| Q64["recipe/qwen4-35b-16gb"]
```

---

## Supported Recipes & Verified 16 GB RTX 5080 Matrix

Click any **Recipe Branch** below to go straight to its dedicated landing page, configs, download commands, and launch scripts:

| Recipe Branch | Model & Architecture | Min VRAM | Min System RAM | Pack Size | Context | Modalities | Measured Decode (RTX 5080) | Measured Prefill | Quality vs BF16 | Hugging Face Pack |
|---|---|---:|---:|---:|---:|---|---:|---:|---|---|
| **[`recipe/muse-glimmer-30b-16gb`](https://github.com/ouroborosofficial/Nest-LLM/tree/recipe/muse-glimmer-30b-16gb)** | **Muse Glimmer 1.5 30B** *(Dense, STQ-NVFP-Dual)* | **16 GB** | **16 GB** *(~1–2 GiB live)* | `15.32 GiB` | **152K+ pure VRAM / 262K hybrid** | Text + Image + **Video** | **198–1,032 tok/s** *(429.6 weighted)* | **4,512–4,538 tok/s** *(pp16k)* | **TB2.1 `84.9%`** *(83.0% strict /88)* · KLD `0.03635` ([audit](https://github.com/ouroborosofficial/Nest-LLM/tree/tests/muse-glimmer-30b-tb21)) | [`ouroborosofficial/Muse-Glimmer-1.5-30B-STQ-NVFP-Dual-16GB`](https://huggingface.co/ouroborosofficial/Muse-Glimmer-1.5-30B-STQ-NVFP-Dual-16GB) |
| **[`recipe/qwen4-35b-16gb`](https://github.com/ouroborosofficial/Nest-LLM/tree/recipe/qwen4-35b-16gb)** | **Qwen4-35B-A3B** *(MoE, GPTQ-NVFP4 + DFlash2)* | **16 GB** | **32 GB** *(48 GB+ rec for 8×64K)* | `32.0 GiB` | **262K prod / 1M tested** | Text + Image + **Video** | **409–1,622 tok/s** *(876 @ 8 agents)* | **15.8K–24.2K tok/s** *(pp16k)* | **KLD `0.0467`** *(93% Top-1, 0/5 ref)* | [`sandpies/Qwen4-35B-A3B-Heretic-Calib-NVFP4-Basalt`](https://huggingface.co/sandpies/Qwen4-35B-A3B-Heretic-Calib-NVFP4-Basalt) |
| **[`recipe/mistral5-nano-95b-64gb`](https://github.com/ouroborosofficial/Nest-LLM/tree/recipe/mistral5-nano-95b-64gb)** | **Mistral-5-Nano 95B-A7B** *(MoE V4, 3.12 bpw EXL3 + NVFP4 trunk)* | **16 GB** | **48–64 GB** *(~35 GiB RAM comp.)* | `41.84 GiB` | **512K FP8** *(lossless)* | Text + Image | **215–282 tok/s** *(60–66% MTP acc)* | **3,980 tok/s** *(pp16k)* | **KLD `0.0442`** *(`0.0383` w/ MXFP8 attn)* | [`ouroborosofficial/nemochonk-nano-95b`](https://huggingface.co/ouroborosofficial/nemochonk-nano-95b) |
| **[`recipe/mistral5-nano-95b-32gb`](https://github.com/ouroborosofficial/Nest-LLM/tree/recipe/mistral5-nano-95b-32gb)** | **Mistral-5-Nano 95B-A7B** *(32 GB ZERO-SSD `Zipf3-EXL3 v2`)* | **16 GB** | **32 GB** *(`19.34 GiB` RAM, **`0.0%` SSD**)* | `32.66 GiB` *(25.25G)* / `34.91 GiB` *(27.50G)* | **262K FP8** | Text + Image | **209–692 tok/s** *(32 GB)* · **206–694 tok/s** *(48–64 GB)* | **3,450–3,990 tok/s** *(pp16k)* | **P3 `10/10` · P4 `10/10`** · Asst KLD **`0.0466`** *(27.5G)* / **`0.0642`** *(25.25G)* | [`ouroborosofficial/NemoChonk-95B-Zipf3-EXL3-32GB`](https://huggingface.co/ouroborosofficial/NemoChonk-95B-Zipf3-EXL3-32GB) |
| **[`recipe/hy4.1-flash-220b-64gb`](https://github.com/ouroborosofficial/Nest-LLM/tree/recipe/hy4.1-flash-220b-64gb)** | **Hy4.1-Flash 220B-A12B** *(MoE, All-41 Hessian `STQ-2.25` + Split-Drive Gen4 Engram)* | **16 GB** | **64 GB** *(`39.28 GiB` RAM, **`0.0%` expert spill**)* | `50.29 GiB` *(+ `59.01 GiB` Engram on Gen4 SSD)* | **Up to 1M** *(16K–128K tested)* | Text + Image | **53.7–110.2 tok/s** *(`83.4` agg / `86.8` warmed — **`1.8×` DGX Spark**)* | **2,082 tok/s** *(pp16k — **`2.5×` DGX Spark**)* | **GPQA-D `90%` · AIME26 `90%` · LCBv6 `80%`** · BF16 KLD **`0.403`** (`80.40%` Top-1) | [`ouroborosofficial/Hy4.1-flash-220B-STQ-2.25-64GB`](https://huggingface.co/ouroborosofficial/Hy4.1-flash-220B-STQ-2.25-64GB) |

> **Hardware tip (Max iGPU / Headless Bonus):** Plugging your monitor into your motherboard's CPU iGPU (e.g. Ryzen 9000/7000 iGPU or Intel iGPU) drops desktop GPU VRAM from `~1.4 GiB` to **`0 MiB`** — unlocking **152K 100% pure-VRAM** on Muse Glimmer 1.5 and extra GPU-resident experts on MoE models with zero hardware modifications.

---

## Build Once, Run Any Recipe

Every recipe branch shares the exact same unified **Nest-LLM** engine on `main` (requires NVIDIA Blackwell `sm_120`, CUDA 13.0+, NVIDIA R580+ driver, CMake 3.30+, Ninja, and [uv](https://docs.astral.sh/uv/getting-started/installation/)).

```bash
git clone https://github.com/ouroborosofficial/Nest-LLM.git
cd Nest-LLM
```

**Windows (MSVC 2022 BuildTools + CUDA 13.0+ + Ninja):**
```bat
call "C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\Auxiliary\Build\vcvars64.bat"
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_CUDA_ARCHITECTURES=120
cmake --build build --target basalt basalt-bench basalt-vision -j 16
uv sync
```

**Linux / WSL2 (GCC 13+ + CUDA 13.0+ + Ninja):**
```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_CUDA_ARCHITECTURES=120
cmake --build build --target basalt basalt-bench basalt-vision -j $(nproc)
uv sync
```

**Verify your machine & video stack:**
```bash
./bin/basalt doctor
```
*(For **native video input** on Windows, copy the 7 shared FFmpeg 9.x DLLs — `avcodec-63.dll`, `avdevice-63.dll`, `avfilter-12.dll`, `avformat-63.dll`, `avutil-61.dll`, `swresample-7.dll`, `swscale-10.dll` from an `ffmpeg-release-full-shared` archive — next to `basalt.exe` and `basalt-vision.exe`.)*

Then switch to (or copy the config from) your chosen recipe branch above and run:
```bash
./bin/basalt serve --config recipe/basalt_config.json
```

---

## What Nest-LLM Adds Over Upstream Basalt

| Innovation | Where It Applies | Impact |
|---|---|---|
| **Load-Time `NVFP-Dual` (`nvfp25_mix`, 2.50 / 3.50 bpw)** | Muse Glimmer 1.5 DFlash-2 & Qwen4 DFlash-2 | Frees **`830–909 MiB` VRAM** (`100%` target-lossless, `0.000000` KLD delta, bitwise greedy parity) — makes 30B Dense + DFlash-2 + 262K fit on 16 GB! Full spec: [`docs/nvfp-dual-quantization.md`](docs/nvfp-dual-quantization.md) |
| **SMEM Candidate-Selector Cache (`BASALT_CAND_SMEM=1`)** | Muse Glimmer 1.5 pinned host selector | Cuts pinned PCIe selector fetch from **`442.8 us → 45.5 us` (`9.74×` faster)** with bit-identical drafts |
| **Wave-Exact STQ Prefill & Named-Barrier Fused Norm** | Muse Glimmer 1.5 (`stq_prompt_mxfp8`) | Lifts 16K/65K prefill to **`4,430 / 3,719 tok/s`** on a single RTX 5080 |
| **Load-Time Blackwell `NVFP4` (`4.5 bpw`) Dense Trunk** | Mistral-5-Nano 95B (`BASALT_MISTRAL5_NVFP3=nvfp4`) | 4-op branchless E2M1 + 1-op IEEE `UE4M3` int8 TC MMVQ; frees **`1.42 GiB` VRAM (+638 GPU EXL3 experts)** at **`0.0442` KLD** (`0.0383` w/ `nvfp4+gdp`) |
| **Gateless `relu²` EXL3 (`v6` & `v8`) + `EXL3_K8/10/12` Dense Trunk** | Mistral-5-Nano 95B (`type 166` + mixed-width `v8`) | Single binary runs uniform `v6` (`3,783 tok/s` pp16k) AND mixed-width `v8` + `EXL3_K8/10/12` dense + 5-draft MTP + 15-thread AVX-512 parallel CPU EXL3 (`90.5 GB/s`) |
| **32 GB ZERO-SSD GPU-Homed Engine Fix (`NEST_MISTRAL5_HOME_CHUNK`)** | Mistral-5-Nano 95B `Zipf3-EXL3 v2` (32 GB RAM PCs) | Fixes 4 upstream GPU-homed starvation bugs (`main_homes_in`, `home_chunk=2048`, `beside_homes` shrink, `fit_ext_slots` regrow): cuts RAM **`-2.12 GiB` (`file=0.0%`)**, lifts GPU slots `89→148`, **`117→214 conv / 134→662 struct / 2,357→3,386 pp16k`** |
| **`Zipf3-EXL3 v2` VRAM-Aligned Mixed-Width Builder** | Mistral-5-Nano 95B 32 GB RAM Edition | [`tools/build_ouroboros_32gb_zipf.py`](tools/build_ouroboros_32gb_zipf.py) splices `3,838–7,483` full `3.12 bpw` experts (`100%` MTP + GSQ-RCO + `mistral5-72x512.prof` VRAM-hot Zipf head) into `v8` GSQ-RCO (`Asst KLD 0.0466–0.0642`, P3/P4 `10/10`) |
| **Built-In Runtime Self-Awareness Prompt (`serve/self_aware.py`)** | OpenAI & Anthropic API server (`serve/`) | Automatically gives every locally served model a compact, KV-cache-safe identity & hardware brief (served model/pack, OS, GPU + VRAM, host RAM, context/modalities) plus exact HTTP GPU yield/auto-reload controls (`/v1/unload`, `/v1/load`, `/v1/vram`, Linux `/sleep`/`/wake`). On by default; disable for strict evals with `NEST_SELF_AWARE=0` |
| **Built-In Nest Monitor Dashboard (`/monitor`)** | Web UI alongside Terminal TUI & Console (`serve/web/nest-monitor.*`) | Live SSE hardware & inference monitor (`http://127.0.0.1:8080/monitor`) that **auto-opens in your browser once weights finish loading** (opt out for TUI-only via `--no-open`, `"server": {"open": false}`, or `NEST_OPEN=0`; auto-skipped on headless/CI/`--mock-engine`): real-time Decode/Prefill sparklines, 4×2 hardware grid (GPU load, VRAM + experts cached, temp, power, PCIe, CPU, NVMe disk read, System RAM), Context Fill donut, Recent Requests table, built-in streaming Chat tab, 1-click GPU yield/cache controls, Light/Dark themes, and PNG `Share snapshot` export |
| **Hy4.1-Flash 220B VRAM Arena, STQ Warm-Route Tiering & Split-Drive Engram** | Hy4.1-Flash 220B (`models/hy4flash`, `tools/convert/hy4flash_stq_pack.py`) | Contiguous Dense+DFly VRAM Arena (`+562 MiB`), unlocked per-expert `warm_routes_` + warm-only VRAM reclaim (**`3,526` GPU slots**, `66–75%` cache hit rate), split-drive `NEST_ENGRAM_FILE` Gen4 NVMe E4M3 Engram (`--ple-io direct`), native `Q1_0` CUDA/AVX-512 kernels, and lossless Sushi `STQ-2.25` router-bijected packer — **`+65–70%` faster decode & `2.24×` faster prefill** than stock Basalt on RTX 5080 16 GB + 64 GB RAM |

---

## Repository & Branch Map

- **`main`** — Unified Nest-LLM engine source + this Hardware Flowchart Hub
- **[`recipe/muse-glimmer-30b-16gb`](https://github.com/ouroborosofficial/Nest-LLM/tree/recipe/muse-glimmer-30b-16gb)** — Muse Glimmer 1.5 30B (16 GB VRAM, 16 GB+ RAM, 152K pure / 262K hybrid, Vision + Video)
- **[`recipe/qwen4-35b-16gb`](https://github.com/ouroborosofficial/Nest-LLM/tree/recipe/qwen4-35b-16gb)** — Qwen4-35B-A3B (16 GB VRAM, 32–48 GB+ RAM, 262K–1M, 8-agent concurrency, Vision + Video)
- **[`recipe/mistral5-nano-95b-64gb`](https://github.com/ouroborosofficial/Nest-LLM/tree/recipe/mistral5-nano-95b-64gb)** — Mistral-5-Nano 95B V4 (16 GB VRAM, 48–64 GB+ RAM, 512K FP8, 3.12 bpw EXL3 + NVFP4 trunk, Vision)
- **[`recipe/mistral5-nano-95b-32gb`](https://github.com/ouroborosofficial/Nest-LLM/tree/recipe/mistral5-nano-95b-32gb)** — Mistral-5-Nano 95B 32 GB RAM Edition (`Zipf3-EXL3`, 16 GB VRAM, 32 GB RAM, 262K FP8, Vision + s125 5-tok MTP)
- **[`recipe/hy4.1-flash-220b-64gb`](https://github.com/ouroborosofficial/Nest-LLM/tree/recipe/hy4.1-flash-220b-64gb)** — Hy4.1-Flash 220B-A12B (All-41 Hessian `STQ-2.25`, 16 GB VRAM, 64 GB RAM `0%` expert spill, Split-Drive Gen4 NVMe Engram, Vision + DFly2.1)

- **[`tests/muse-glimmer-30b-tb21`](https://github.com/ouroborosofficial/Nest-LLM/tree/tests/muse-glimmer-30b-tb21)** — Full 89-task Terminal-Bench 2.1 audit & raw Harbor evidence for Muse Glimmer 1.5 30B (`84.9%` OE-88 / `83.0%` strict `/88`)

**Companion Research Repo (Training / Loopification):**
- **[`ouroborosofficial/muse-glimmer-loop`](https://github.com/ouroborosofficial/muse-glimmer-loop)** — **Ouroboros Viper-1** (mid-block gated looped Muse Glimmer 1.5 30B, `52L → 64L → 76L` at zero extra weight VRAM) & **Looped DFlash-2** (`K=2` iterative block-diffusion drafter for Qwen4 & Muse).

---

## Credits & License

- **Upstream Engine:** Built on [**Basalt**](https://github.com/jesdga95/basalt) by **Jesús Gulfo** (MIT License — preserved verbatim in [`LICENSE`](LICENSE); original upstream README archived at [`docs/UPSTREAM_BASALT_README.md`](docs/UPSTREAM_BASALT_README.md)).
- **Base Models & Quant Contributors:** Tencent (`Hy4.1-flash`), Meta (`Muse-Glimmer-1.5-30B`), Mistral AI (`Mistral-5-Nano`), Qwen (`Qwen4-35B-A3B`), [`beamster`](https://huggingface.co/beamster) & [`beamivalice`](https://github.com/beamivalice/sushi) (Sushi `STQ-2.25bpw` Hessian-LDLQ + E2E-QAT Hy4.1 experts & `PAIR1` format), [`florian862-art`](https://huggingface.co/florian862-art) (base STQ packs & Hy4 STQ v8 support), [`abliter8-ai`](https://huggingface.co/abliter8-ai) (GSQ-RCO `v8` EXL3 + `s125` 5-token MTP), [`turboderp`](https://huggingface.co/turboderp) (`exllamav3` 3.12 bpw EXL3), [`sandpies`](https://huggingface.co/sandpies) (GPTQ-NVFP4 Qwen4), [`synthetic0x`](https://huggingface.co/synthetic0x) & [`L3Digital`](https://huggingface.co/L3Digital) (Heretic abliteration), [`incoai`](https://huggingface.co/incoai) & [`z-lab`](https://github.com/z-lab/dflash) (DFlash-2).
