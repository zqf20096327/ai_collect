<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="downstream/brand/assets/tundra-wordmark-dark.svg">
    <img src="downstream/brand/assets/tundra-wordmark-light.svg" width="420" alt="Tundra">
  </picture>
</p>
<h3 align="center">Ampere-first LLM inference engine.</h3>
<p align="center"><a href="#why-tundra">Why Tundra</a> · <a href="#install">Install</a> · <a href="#models">Models</a> · <a href="#hardware">Hardware</a> · <a href="docs/RESEARCH.md">Research</a> · <a href="downstream/docs/BENCHMARKS.md">Benchmarks</a> · <a href="downstream/docs/BUILDING.md">Build</a></p>
<p align="center">
  <img src="https://img.shields.io/badge/NVIDIA_Ampere-sm__86_%2F_sm__80-0369A1?labelColor=0F172A" alt="NVIDIA Ampere sm_86 / sm_80">
  <img src="https://img.shields.io/badge/CUDA-12.8-0284C7?labelColor=0F172A" alt="CUDA 12.8">
  <img src="https://img.shields.io/badge/Linux_%26_Windows-x86__64-0369A1?labelColor=0F172A" alt="Linux and Windows x86_64">
  <a href="https://github.com/alesha-pro/Tundra/releases/tag/v0.2.2"><img src="https://img.shields.io/badge/version-v0.2.2-0284C7?labelColor=0F172A" alt="v0.2.2"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-0369A1?labelColor=0F172A" alt="MIT License"></a>
</p>

**Run fast local models on the NVIDIA Ampere GPUs you already own, on Linux and Windows.** Load standard GGUF weights on GeForce RTX 30 series, RTX A6000 or A100, open the built-in web chat or connect any OpenAI-compatible app, and scale across one, two or four cards.

## Why Tundra

- **Tuned natively for Ampere.** CUDA 12.8 kernels target `sm_86` and `sm_80`, with zero spills across 353 profiled RTX 3090 kernels. One RTX 3090 reached **420–455 tok/s** on Muse-Glimmer 1.5 30B and **359 tok/s** on Qwen4-35B-A3B for code, and **151–158 tok/s** on Inkling 2 Mini for prose. With native tensor parallelism, Hy4.1-Flash reached **188 tok/s** on 4× RTX 3090. [See the runs](downstream/docs/BENCHMARKS.md).
- **Run models larger than your VRAM.** Keep frequently used experts on the GPU and stream the rest from system RAM (`--offload ram`) or NVMe (`--offload nvme`). Split layers across cards with `--tp 2` or `--tp 4`.
- **Chat or build an app.** Switch between Arctic Light and Polar Night in the WebUI, or connect through the OpenAI- and Anthropic-compatible `/v1` API. Vision, prompt caching, tool calling and thinking are on by default for supported models. Steer responses with `--cvec`.
- **Research you can run today.** Tundra keeps turning verified research ideas into real Ampere kernels: mixed-bitwidth Unsloth Dynamic packs, drift-free speculative checks, packed embeddings and reasoning vectors. **[See what is implemented and measured →](docs/RESEARCH.md)**
- **Prebuilt for Linux and Windows.** Prepare local profiles with the included tools. The Windows ZIP includes the CUDA 12.8 runtime. Both packages are MIT licensed.

## Install

Start with a current NVIDIA driver and Python 3.10+ on an `sm_86` card. For A100, [build for sm_80](downstream/docs/BUILDING.md).

### Linux x86_64

Ubuntu 22.04+ or equivalent, glibc 2.34+ and CUDA 12.8 runtime libraries.
```sh
curl -fLO https://github.com/alesha-pro/Tundra/releases/download/v0.2.2/tundra-0.2.2-linux-x86_64-cuda12.8.tar.gz
mkdir tundra && tar -xzf tundra-0.2.2-linux-x86_64-cuda12.8.tar.gz -C tundra && cd tundra
python3 -m venv .venv && . .venv/bin/activate && python -m pip install -r requirements.txt huggingface_hub && bin/tundra --version
```

### Windows 10/11 x64

Run in Command Prompt (`cmd.exe`) with Python on your PATH.

```bat
curl.exe -fLO https://github.com/alesha-pro/Tundra/releases/download/v0.2.2/tundra-0.2.2-windows-x86_64-cuda12.8.zip
mkdir tundra && tar.exe -xf tundra-0.2.2-windows-x86_64-cuda12.8.zip -C tundra && cd tundra
python -m venv .venv && call .venv\Scripts\activate.bat && python -m pip install -r requirements.txt huggingface_hub && bin\tundra.cmd --version
```

Choose a model below. Once it starts, open **http://127.0.0.1:8080/** or point your client at `http://127.0.0.1:8080/v1`.

## Models

Run the download and setup once. Choose **standard** (first serve line) or **abliteration / uncensored** (second line with `--cvec`, where available).

Restart without the vector to turn steering off. On Windows use `bin\tundra.cmd` in place of `bin/tundra`. [Setup and options](downstream/docs/BUILDING.md#model-profiles).

<details><summary><img src="docs/media/models/qwen.svg" width="22" alt="" align="middle"> &nbsp;<b>Qwen4-35B-A3B</b></summary>

**[Full model guide, benchmarks and presets →](docs/models/qwen4-35b-a3b.md)** · [alesha-pro/Qwen4-35B-A3B-GSQ-RCO-Uncensored-GGUF](https://huggingface.co/alesha-pro/Qwen4-35B-A3B-GSQ-RCO-Uncensored-GGUF) includes DFlash-2 and the n-gram table. For UD-IQ4_XS, UD-Q4_K_M or UD-Q4_K_XL, see [Unsloth Dynamic](https://huggingface.co/alesha-pro/Qwen4-35B-A3B-Uncensored-GGUF).

```sh
hf download alesha-pro/Qwen4-35B-A3B-GSQ-RCO-Uncensored-GGUF --include "Qwen4-35B-A3B-GSQ-RCO-IQ3_XXS-00001-of-00002.gguf" --include "ngram/Qwen4-35B-A3B-ngram-IQ4_NL.gguf" --include "mmproj-F16.gguf" --include "dflash2-q4_0-sel4.pack" --include "expert-profile-40x256.bin" --include "qwen4-35b-a3b-cvec-nht.gguf" --local-dir models/qwen4
python configs/prepare.py qwen4
bin/tundra serve --config qwen4.json
bin/tundra serve --config qwen4.json --cvec models/qwen4/qwen4-35b-a3b-cvec-nht.gguf:1.0 --cvec-layers 1:39
```
</details>
<details><summary><img src="docs/media/models/meta.svg" width="22" alt="" align="middle"> &nbsp;<b>Meta Muse-Glimmer 1.5 30B</b></summary>

**[Full model guide, benchmarks and presets →](docs/models/muse-glimmer-1.5-30b.md)** · [alesha-pro/Muse-Glimmer-1.5-30B-Uncensored-Strata](https://huggingface.co/alesha-pro/Muse-Glimmer-1.5-30B-Uncensored-Strata) · [Standalone vector](https://huggingface.co/alesha-pro/Muse-Glimmer-1.5-30B-refusal-direction) · [SM86 runner notes](engine/src/glimmer/sm86/README.md). On Linux, install `python -m pip install tokenizers torch torchvision safetensors pillow` for the SM86 chat API and images. On Windows run only the standard command. The ZIP has no SM86 Glimmer runner.

```sh
hf download alesha-pro/Muse-Glimmer-1.5-30B-Uncensored-Strata --include "gsq-rco-gguf/Muse-Glimmer-1.5-30B-GSQ-RCO-IQ3_XXS.gguf" --include "gsq-rco-gguf/mmproj-Muse-Glimmer-1.5-30B-Q8_0.gguf" --include "gsq-rco-gguf/dflash-Muse-Glimmer-1.5-30B-Q4_K.gguf" --include "packed-int4/*.json" --include "packed-int4/chat_template.jinja" --include "packed-int4/model-00004-of-00004.safetensors" --include "Muse-Glimmer-1.5-30B-refusal-direction.gguf" --local-dir models/glimmer
python configs/prepare.py glimmer
bin/tundra serve --config glimmer.json
bin/tundra serve --config glimmer.json --cvec models/glimmer/Muse-Glimmer-1.5-30B-refusal-direction.gguf:1.0
```
</details>
<details><summary><img src="docs/media/models/qwen.svg" width="22" alt="" align="middle"> &nbsp;<b>Qwen3.8-Flash-Next</b></summary>

**[Full model guide, benchmarks and presets →](docs/models/qwen3.8-flash-next.md)** · [alesha-pro/Qwen3.8-Flash-Next-abliterated-GSQ-RCO-Strata-GGUF](https://huggingface.co/alesha-pro/Qwen3.8-Flash-Next-abliterated-GSQ-RCO-Strata-GGUF) · [Pruned Coder](https://huggingface.co/alesha-pro/Qwen3.8-Flash-Next-abliterated-GSQ-RCO-Coder-Strata-GGUF) · [Looped adapter](https://huggingface.co/alesha-pro/Looped-Qwen3.8-Flash-Next). Use the [Linux flash_next archive](https://github.com/alesha-pro/Tundra/releases/download/v0.2.2/tundra-0.2.2-flash_next-linux-x86_64-cuda12.8.tar.gz) in its own folder. Use `--looped-adapter` with the [setup below](downstream/docs/BUILDING.md#model-profiles). On Windows [build flash_next](downstream/docs/BUILDING.md#model-profiles).

```sh
hf download alesha-pro/Qwen3.8-Flash-Next-abliterated-GSQ-RCO-Strata-GGUF --include "IQ3_S/*.gguf" --include "mmproj-Qwen3.8-Flash-Next-BF16.gguf" --include "Huihui-Qwen3.8-Flash-Next-refusal-direction-r.gguf" --local-dir models/flash
python configs/prepare.py flash
bin/tundra serve --config flash.json
bin/tundra serve --config flash.json --cvec models/flash/Huihui-Qwen3.8-Flash-Next-refusal-direction-r.gguf:1.0 --cvec-layers 1:47
```
</details>
<details><summary><img src="docs/media/models/hunyuan.svg" width="22" alt="" align="middle"> &nbsp;<b>Hy4.1-Flash</b></summary>

**[Full model guide, benchmarks and presets →](docs/models/hy4.1-flash.md)** · [alesha-pro/Hy4.1-Flash-Uncensored](https://huggingface.co/alesha-pro/Hy4.1-Flash-Uncensored) includes Maya-S, Engram, DFly and Vision. For **2× or 4× RTX 3090**, change `launch.py 1` to `launch.py 2` or `launch.py 4` and append `--tp 2` or `--tp 4` to either start command. With four cards, text prompts use tensor parallelism even when the image encoder is loaded.

```sh
hf download alesha-pro/Hy4.1-Flash-Uncensored --include "Maya-S/*" --include "Engram/*" --include "Hy4.1-flash-DFly2.1-Q8_0.gguf" --include "mmproj-Hy4.1-flash-bf16.gguf" --include "tokenizer/*" --include "refusal-directions/Hy4.1-Flash-refusal-direction.gguf" --local-dir models/hy41
python configs/launch.py 1 --weights models/hy41 --context 262144 --print-config > hy41.json
bin/tundra serve --config hy41.json
bin/tundra serve --config hy41.json --cvec models/hy41/refusal-directions/Hy4.1-Flash-refusal-direction.gguf:1.0
```
</details>
<details><summary><picture><source media="(prefers-color-scheme: dark)" srcset="docs/media/models/thinking-machines-white.png"><img src="docs/media/models/thinking-machines.png" width="22" alt="" align="middle"></picture> &nbsp;<b>Inkling 2 Mini</b></summary>

**[Full model guide, benchmarks and presets →](docs/models/inkling-2-mini.md)** · [alesha-pro/Inkling-2-Mini-GSQ-RCO-Uncensored-GGUF](https://huggingface.co/alesha-pro/Inkling-2-Mini-GSQ-RCO-Uncensored-GGUF) pairs each quant with its own refusal bank. Use one GPU for steering. [Other builds](downstream/docs/HARDWARE.md#inkling-2-mini-builds).

```sh
hf download alesha-pro/Inkling-2-Mini-GSQ-RCO-Uncensored-GGUF --include "Inkling-2-Mini-GSQ-RCO-IQ3_XXS.gguf" --include "mmproj-Inkling-2-Mini-BF16.gguf" --include "dspark-Inkling-2-Mini-Q8_0.gguf" --include "tokenizer/*" --include "refusal-directions/Inkling-2-Mini-GSQ-RCO-IQ3_XXS-refusal-direction.gguf" --local-dir models/inkling
python configs/prepare.py inkling
bin/tundra serve --config inkling.json
bin/tundra serve --config inkling.json --cvec models/inkling/refusal-directions/Inkling-2-Mini-GSQ-RCO-IQ3_XXS-refusal-direction.gguf:1.0
```
</details>
<details><summary><img src="docs/media/models/mistral.svg" width="22" alt="" align="middle"> &nbsp;<b>Mistral 5 NemoChonk Nano</b></summary>

**[Full model guide, benchmarks and presets →](docs/models/mistral-5-nano-95b.md)** · [alesha-pro/Mistral-5-Nano-95B-A7B-Uncensored-Strata](https://huggingface.co/alesha-pro/Mistral-5-Nano-95B-A7B-Uncensored-Strata) uses MXFP4, embedded Vision and MTP. Prefer GGUF? [Unsloth weights](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF) have a [separate setup](downstream/docs/BUILDING.md#model-profiles).

```sh
hf download alesha-pro/Mistral-5-Nano-95B-A7B-Uncensored-Strata --include "consolidated*" --include "params.json" --include "tekken.json" --include "mistral5-nano-cvec-uncensored.ncb" --local-dir models/nano
python configs/prepare.py nano
bin/tundra serve --config nano.json
bin/tundra serve --config nano.json --cvec models/nano/mistral5-nano-cvec-uncensored.ncb:0.7
```
</details>
<details><summary><img src="docs/media/models/deepseek.svg" width="22" alt="" align="middle"> &nbsp;<b>DeepSeek-V4.1-Flash</b></summary>

**[Full model guide, benchmarks and presets →](docs/models/deepseek-v4.1-flash.md)** · [ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF) streams experts from NVMe. Add `--tp 4` for four GPUs. The shipped DeepSeek runner rejects `--cvec`.

```sh
hf download ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF --include "DeepSeek-V4.1-Flash-1214-GSQ-RCO-IQ2_XXS-*.gguf" --include "DeepSeek-V4.1-Flash-1214-Engram-IQ4_NL.gguf" --include "mmproj-DeepSeek-V4.1-Flash-1214-Q8_0.gguf" --local-dir models/dsv41
python configs/prepare.py dsv41
bin/tundra serve --config dsv41.json --offload nvme
```
</details>

## Hardware

- **RTX 3060 12 GB, RTX 3080 / 3080 Ti** (`sm_86`) · Start with a compact quantization and RAM offload.
- **RTX 3090 / 3090 Ti, RTX A6000** (`sm_86`) · Use the prebuilt archives for one or more cards.
- **A100** (`sm_80`) · Build with the `ampere-80` preset. [Hardware & Profiles](downstream/docs/HARDWARE.md)

## Docs & License

[Benchmarks & Methodology](downstream/docs/BENCHMARKS.md) · [Hardware & Profiles](downstream/docs/HARDWARE.md) · [Building from source](downstream/docs/BUILDING.md) · [Third-Party Licenses](THIRD_PARTY_LICENSES.md)

[MIT License](LICENSE). Built on [Strata](https://github.com/Niko1221/Strata) by Niko1221 and the Strata contributors. [Upstream sync](downstream/sync/sync.sh) · [Credits](NOTICE)
