<p align="center">
  <img src="brand/napkin-logo.png" alt="NAPKIN" width="260">
</p>

<h1 align="center">NAPKIN</h1>

<p align="center">
  <strong>Run large language models on AMD Ryzen AI RDNA 3.5 + XDNA 2 APUs, on Windows 11 or Linux.</strong><br>
  A native GPU + NPU inference engine for Strix Halo (<code>gfx1151</code>, 128 GB) and Strix Point / Krackan Point (<code>gfx1150</code> / <code>gfx1152</code>, 48–64 GB).
</p>

<p align="center">
  <a href="https://github.com/mavizao/napkin/releases/latest"><img src="https://img.shields.io/github/v/release/mavizao/napkin?label=release&color=f59e0b" alt="Latest release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-475569" alt="Apache-2.0 license"></a>
  <img src="https://img.shields.io/badge/Windows%2011%20%C2%B7%20Linux-475569" alt="Windows 11 and Linux">
</p>

<p align="center">
  <a href="#speed">Speed</a> ·
  <a href="#install">Install</a> ·
  <a href="#models">Models</a> ·
  <a href="#use-it">Use it</a> ·
  <a href="docs/GUIDE.md">Guide</a> ·
  <a href="BENCHMARKS.md">Benchmarks</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

---

NAPKIN downloads a model, loads it into GPU memory and serves it on your machine, with an **OpenAI and Anthropic compatible
API**, a web chat and a live dashboard. It does not wrap llama.cpp, vLLM or PyTorch: the GPU kernels, the weight loader and the
scheduler are its own.

- **GPU and NPU on the same prompt.** All three models require the XDNA 2 NPU. It handles dense and MoE projections across layers (in both Normal and `--fast` modes on Qwen4-35B-A3B, and in `--fast` on Qwen3.8-Flash-Next and Mistral 5 Nano) while the GPU runs the rest.
- **Eco mode (`--eco-mode`).** Pushes more prefill onto the ~0.5 W NPU (available in both Normal and `--fast` on Qwen4-35B-A3B) and, on Windows 11 with G-Helper, caps the APU at 36 W: up to **2,429 tok/s** on Qwen4-35B-A3B and **27–30 °C cooler** (56–58 °C GPU vs 83–89 °C at 93 W) with quieter fans. On native Linux or without G-Helper it runs the extra NPU offload gracefully without failing ([details](docs/GUIDE.md#eco-mode---eco-mode)).
- **Fast in long conversations, up to 1M context.** Native `1,048,576`-token (`1M`) context on Qwen4-35B-A3B and Mistral 5 Nano (and `1M` via `--yarn` on Qwen3.8-Flash-Next). Each turn reads only what is new (109–275 ms time to first token for a +100-token follow-up after 32k tokens), with automatic RAM-aware background Engram warmup on systems with spare RAM.
- **Multi-model co-residency on 128 GB.** Serve two models at the same time (`napkin serve qwen4-35b-a3b mistral-5-nano` or `--auto-load-lru`) with zero reload latency and cross-process GPU/NPU arbitration.
- **Up to four requests at the same time**, in one engine that shares the work between them.
- **Text and images**, scanned PDFs, tool calls and thinking, across all three models.
- **Your own fine-tunes.** `napkin import` converts a fine-tune, a merge or a LoRA of these models to the format of the engine.
- **Works with Claude Code** and with any client of the two APIs.

## Speed

<p align="center">
  <img src="assets/charts/00_tok_s.png" alt="Three panels in tokens per second: reading the prompt by its size, writing with one request, and writing with four requests at the same time, by kind of answer" width="100%">
</p>

<!-- speed:readme -->
| Tokens per second | Qwen3.8-Flash-Next | Qwen4-35B-A3B | Mistral 5 Nano |
| :--- | ---: | ---: | ---: |
| **Reading the prompt** | | | |
| 4k-token prompt | 2,004 | 4,505 | 3,107 |
| 8k-token prompt | 2,168 | 4,596 | 3,043 |
| 32k-token prompt | 2,094 | 4,333 | 2,934 |
| 256k-token prompt | 1,777 | 3,392 | 2,218 |
| **Writing, one request** | | | |
| JSON answer | 111 | 189 | 137 |
| Code answer | 78 | 183 | 106 |
| Prose answer | 52 | 93 | 87 |
| Prose answer, after a 32k-token prompt | 47 | 109 | 90 |
| **Writing, four requests at the same time, the four added** | | | |
| Four requests (JSON, code, math, prose) | 103 | 222 | 152 |
<!-- /speed -->

<sub>NAPKIN v2.9.0 on a Ryzen AI Max+ 395 at 93 W, native Linux (Ubuntu 24.04.5, kernel 7.4, ROCm 10.3, <code>amdxdna</code>), <code>--fast</code>, <code>temperature 0</code>, thinking off, warm Engram cache, measured by the client through the HTTP server. Median of three; one prompt from 64k up. Four requests: the tokens of the four answers divided by the time of the group, so divide by four for the speed of each one. <a href="BENCHMARKS.md">BENCHMARKS.md</a> has every size, Windows 11 Cold/Hot/Follow-up numbers, <code>--eco-mode</code> (&lt; 40 W) speeds and temperatures, and what changed from v2.8.0.</sub>

## Install

You need an **AMD Ryzen AI APU with RDNA 3.5 GPU + XDNA 2 NPU** — **Ryzen AI Max+ 395 / 390 / 385 (`gfx1151`, 128 GB RAM / 64 GB UMA for all three models)**, or **Ryzen AI 9 / 7 / 5 Strix Point (`gfx1150`) and Krackan Point (`gfx1152`) with 48 GB or 64 GB RAM** (for `Qwen4-35B-A3B`) — plus **Python 3.12** and Git. Every model requires an accessible XDNA 2 NPU
and its [driver](docs/GUIDE.md#requirements). On native Linux, **keep the IOMMU enabled** and
**use the current NPU firmware**, `1.1.2.64` or later: the one in Ubuntu 24.04 (`1.0.0.166`) is too old and [requests fail](docs/GUIDE.md#npu-firmware-on-linux).

**Windows 11** (PowerShell)

```powershell
git clone https://github.com/mavizao/napkin.git C:\NAPKIN
cd C:\NAPKIN
.\napkin doctor                # checks the machine; fix every FAIL line
.\installer\install.ps1        # Python packages and ROCm
.\napkin pull                  # choose a model and download it
.\napkin serve                 # choose the mode and the slots, and start
```

**Native Linux**

```bash
git clone https://github.com/mavizao/napkin.git ~/napkin && cd ~/napkin
./installer/install.sh --install-rocm-wheel    # Python packages and ROCm; without the option, it uses the one in /opt/rocm
./napkin.sh doctor                             # checks the machine; fix every FAIL line
./napkin.sh pull                               # choose a model and download it
./napkin.sh serve                              # choose the mode and the slots, and start
```

Then open the chat at **<http://127.0.0.1:8080/chat>** or the dashboard at **<http://127.0.0.1:8080>**.

If PowerShell says that running scripts is disabled, run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once.

**To update**, stop the model, get the new version and run the installer again:

```powershell
.\napkin resident --stop
git pull
.\installer\install.ps1
.\napkin pull all              # downloads only what changed in the engines and the weights
```

On Linux, use `./napkin.sh` and `./installer/install.sh`. If you only use imported models, `napkin pull <variant id>` updates the engine and
downloads no weights. The [changelog](CHANGELOG.md) says what changes in each version.

## Models

| | Qwen3.8-Flash-Next | Qwen4-35B-A3B | Mistral 5 Nano |
| :--- | :---: | :---: | :---: |
| **Id in the commands** | `qwen3.8-flash-next` | `qwen4-35b-a3b` | `mistral-5-nano` |
| **APU targets (`RAM`)** | `gfx1151` (`128 GB`) | `gfx1150/1151/1152` (`48–128 GB`) | `gfx1151` (`128 GB`) |
| **Download** | 123 GB | 42 GB | 65 GB |
| **Weights in GPU memory** | ~63.2–64.5 GiB | **18.6 GiB** (`--fast`) / **19.1 GiB** (Normal) | ~49.2–51.0 GiB |
| **Longest context (`1` slot)** | 1,048,576 (`--yarn`) / 262,144 native | **1,048,576 tokens** | **1,048,576 tokens** |
| **Images and scanned PDF files** | yes | yes | yes |
| **Thinking levels** | low, medium, xhigh | low, high, xhigh | low, high, max |
| **Requires the NPU** | yes | yes | yes |

Qwen4-35B-A3B compiles as a tri-arch fatbin (`gfx1150`, `gfx1151`, `gfx1152`) and fits on 48 GB and 64 GB unified-memory laptops and mini-PCs (automatically adapting slot count `4 → 2 → 1`, FP8 KV cache, and XRT NPU ring budgets).

- **Two modes & verified HumanEval accuracy.** On `Qwen4-35B-A3B v2`, the 40-layer `shared_expert` is preserved in BF16 on disk and runs in exact per-channel INT8 (`0 ULP` `Int8-6b-Patch` on GPU and lossless `bfp16ebs8` on NPU) in **both** modes, alongside a direct `FP32 → FP8` Engram LUT:
  - **Normal mode** keeps all dense trunk layers in INT8 with **100% full-layer zero-drain XDNA 2 NPU prefill** (`3,618–4,039 tok/s` Cold / **`4,577 tok/s`** Hot at 93 W; **`58.68 tok/s`** `M=1/logprobs`) and scores **`156 / 164` (`95.12%`)** on official HumanEval (`294.5 tok/s` across 4 slots).
  - **`--fast` mode** moves selected dense layers to MSE-optimal 4-bit MXFP4 (`18.63 GiB` VRAM, **`4,550 tok/s`** Hot prefill, **`61.10 tok/s`** `M=1/logprobs`) and scores **`153 / 164` (`93.29%`)** on HumanEval (`308.3 tok/s` across 4 slots).
- **1M context & multi-model co-residency.** See [Slots, context and memory](docs/GUIDE.md#slots-context-and-memory) for `--kv-cache fp8`, `--kv-pool` up to `1,048,576` tokens, and serving multiple models simultaneously on 128 GB (`napkin serve qwen4-35b-a3b mistral-5-nano`).

## Use it

**From any OpenAI client**

```bash
curl http://127.0.0.1:8080/v1/chat/completions -H "Content-Type: application/json" \
  -d '{"model": "Qwen4-35B-A3B", "messages": [{"role": "user", "content": "Hello!"}]}'
```

| Address | What it is |
| :--- | :--- |
| `/v1/chat/completions`, `/v1/responses`, `/v1/completions`, `/v1/models` | OpenAI API |
| `/v1/messages`, `/v1/messages/count_tokens` | Anthropic API |
| `/chat` | Web chat, where you can also switch the model |
| `/` | Dashboard with live speed, memory and history |

**From Claude Code**, on the local model:

```powershell
.\claude-wrapper.ps1 -Model Qwen4-35B-A3B -ContextTokens 131072      # Linux: ./claude-wrapper.sh --model ...
```

**Load a model without the questions**

```powershell
.\napkin resident --fast --model mistral-5-nano                       # the weights stay loaded in the background
.\napkin serve --model mistral-5-nano --slots 4 --context 131072      # Ctrl+C stops the server, not the weights
.\napkin resident --stop                                              # frees the memory and restores power limits
```

In [eco mode](docs/GUIDE.md#eco-mode---eco-mode), the resident takes the option and `serve` follows it:

```powershell
.\napkin resident --fast --eco-mode --model qwen4-35b-a3b             # more work on the NPU; 36 W cap on Windows with G-Helper
.\napkin serve --model qwen4-35b-a3b
```

**Import a fine-tune, a merge or a LoRA** of Qwen3.8-Flash-Next, Qwen4-35B-A3B or Mistral 5 Nano. The official model does not have to be downloaded:

```powershell
.\napkin import <owner>/<model> --dry-run                             # shows the plan and writes nothing
.\napkin import <owner>/<model>                                       # converts it; then choose it in napkin serve
```

It reads safetensors, GGUF, NVFP4, AWQ and MLX, from Hugging Face, ModelScope, Ollama or a folder. See
[Importing other versions](docs/GUIDE.md#importing-other-versions-of-the-models).

The API, the chat and the dashboard come from [`llm-http-server`](https://github.com/mavizao/llm-http-server), our HTTP server for
local engines. It listens on this machine only; [the guide](docs/GUIDE.md#network-access) shows how to open it to your network.

## How it works

| Part | What it does |
| :--- | :--- |
| **Resident** | A small process loads the weights once and keeps them in GPU memory. The engine can restart or change its slots without reading them from disk again. |
| **GPU** | Hand-tuned Wave32 RDNA 3.5 kernels (`gfx1150`, `gfx1151`, `gfx1152`) compiled ahead of time, in two native binaries per model with `0 B/lane` scratch spill. |
| **NPU** | Runs zero-drain layer pipelines across the whole prompt (in both Normal and `--fast` on Qwen4-35B-A3B, and in `--fast` on Qwen3.8-Flash-Next and Mistral 5 Nano). In `--eco-mode`, offloads even more work onto the ~0.5 W NPU. |
| **Speculative decoding** | Prompt lookup, the model's own MTP layers and `DFlash2` block-diffusion drafters (`T = 8` with `Tree Verify M = 8` on the Qwen models) propose tokens. The target model checks each one, so the distribution of the output does not change. |
| **Prefix cache** | The state of earlier prompts stays in memory, and slots share it. A new turn, or a second request with the same start, continues from there. |
| **Memory** | The scales of the experts are compressed without loss, which frees 2.9 GiB on Qwen3.8-Flash-Next. |

## Documentation

| | |
| :--- | :--- |
| [Guide](docs/GUIDE.md) | Requirements, Linux, importing models, slots and memory, network, API details, Claude Code |
| [Benchmarks](BENCHMARKS.md) | Every speed, how it was measured, and the [history](benchmarks/HISTORY.md) of the earlier versions |
| [Changelog](CHANGELOG.md) | What changed in each version |
| [Architecture](ARCHITECTURE.md) | The parts of the engine and the precision of each layer |
| [Building](docs/BUILDING.md) | Compile the engine yourself and run the tests |
| [Contributing](CONTRIBUTING.md) | Bug reports, ideas and pull requests |

## License

[Apache-2.0](LICENSE). The model weights have the licenses of their authors. The DFlash2 drafters in the engine packages are the work of
other authors, also under Apache-2.0: [their sources](tools/README.md#3-auxiliary-trained-weights-dflash2).
