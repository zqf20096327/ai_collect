# mometal

[![CI](https://github.com/tinjakr/mometal/actions/workflows/ci.yml/badge.svg)](https://github.com/tinjakr/mometal/actions/workflows/ci.yml)
![Platform](https://img.shields.io/badge/macOS-Apple%20Silicon%20(M4%20Max%20verified)-black)
![Language](https://img.shields.io/badge/C%2B%2B20%20%2F%20Metal%20%2F%20ANE-blue)
![License](https://img.shields.io/badge/license-MIT-green)

A zero-dependency C++20, Objective-C++, Metal, and Apple Neural Engine (ANE) inference engine for Apple Silicon.

`mometal` pairs a universal multi-quant block execution engine (`BlockGraphModel`) with offline-compiled Metal GPU shaders, SIP-safe CoreML Neural Engine prefill and parallel `GPU || ANE` ViT, built-in Metal speech-to-text (`CohereAsrV2`), universal speculative decoding (DFlash 2 + Wide-DAG + M=8 Adaptive BTV Tree), paged Radix KV prefix caching, and an OpenAI + Anthropic HTTP server in one native binary.

---

## Highlights

- **Universal Block Engine (`BlockGraphModel`):** Declarative execution across dense, MoE, hybrid Gated DeltaNet / full-attention, and multimodal vision architectures (Llama, Mistral, Mixtral, Qwen2/2.5/3/3.5/3.8 dense & MoE, Gemma 2/3, LFM3) over 20 native quantization formats (MLX Q4/Q6/Q8, FP8 E4M3, BF16/FP16/FP32, OCP MXFP4, and 12 GGUF formats: `Q4_0`, `Q4_1`, `Q5_0`, `Q5_1`, `Q8_0`, `Q2_K`, `Q3_K`, `Q4_K`, `Q5_K`, `Q6_K`, `IQ4_NL`, `IQ4_XS`). GGUF covers standard transformer architectures (`llama`, `mistral`, `mixtral`, `qwen2`, `qwen2_moe`, `qwen3`, `qwen3_moe`, `gemma2`, `gemma3`); hybrid architectures (`qwen38`, `qwen3_5_moe`, `lfm3`, `qwen4`, `inkling2`) are safetensors-only.
- **Native Metal Speech-to-Text (`CohereAsrV2`):** Zero-dependency Metal + Accelerate ASR (`cohere-transcribe-2.0-nano` & `2.0`, MLX Q8/Q4 and HF BF16/F16/F32) via `mometal transcribe`, `serve --stt`, and `POST /v1/audio/transcriptions` — **`~23 ms`** warm for 3.31 s speech (**`~145×`** real-time; `12.1 ms` idle 1.5 s HTTP median on M4 Max). No Python or external `speech-server` required.
- **Offline-compiled Metal shaders:** Precompiled Metal 3.0 / 3.1 / 4.0 `.metallib` libraries embedded directly into the binary, alongside **8** companion precompiled `.metallib` archives for universal multi-quant, ANE-Split, `FastLmHead`, QTIP, SMC, and `cohere_asr` kernels. `CMakeLists.txt` requires the Xcode Metal offline toolchain.
- **Heterogeneous ANE + GPU execution:**
  - **Universal ANE-Split v2 (`--ane-split auto`):** Dynamic FWHT-W8A8 horizontal ANE-Split across all 20 native quants for dense SwiGLU, GeGLU (incl. 2-half `SANDWICH_NORM`), and MoE shared experts via SIP-safe CoreML (`IOSurface ↔ MTLBuffer`, `MTLSharedEvent`) with `<0.5s` roofline auto-calibration.
  - **Qwen4-35B-A3B:** CoreML ANE linear-pack prefill (`w8a8` on M4+, `f16` on M1–M3 with `w8a8` fallback; `80` packs on Q4 / `120` on QTIP) with `--ane-unaligned` (**`2,755 tok/s`** cold prewarm on Q4), Metal-GPU Shrunk-LDLQ QTIP-256st MoE (`--qtip-moe fisher_c|fisher_hq`), and standalone **Q8-spine + LDLQ QTIP-MoE** (`14.24 GB`, **`-5.03 GB`** vs Q4, **`8.11` WikiText-2 PPL / `86.1%` BF16 Top-1** vs Q4's `10.09` / `74.4%`, **`2,216 tok/s`** ANE prefill, **`215 tok/s`** DFlash 2 coding decode / **`284 tok/s`** `B=4` batched decode on M4 Max).
  - **Parallel `GPU || ANE` ViT (`AneVitEngine`):** Two weight-free dynamic-INT8 CoreML bundles running concurrently with GPU BF16 attention (`MOMETAL_VIT_ANE`, default `1` on calibrated Apple M4 Max with `>= 22 GiB` working set; `0` elsewhere), cutting `1024×672` `MIVF` ViT to **`196.1 ms`** on Q4 (**`194.3 ms`** on `Q8Spine-QTIP`) and `1600×1024` to **`683.0 ms`** (**`680.0 ms`** on `Q8Spine-QTIP`).
- **Universal Speculative Decoding:** Block-8 DFlash 2 drafter with CB1/CB2 overlapped M=8 Adaptive BTV Tree verification, GPU sampled candidate compaction, two-stage zero-calibration `FastLmHead`, SuffixCache / Wide-DAG prompt lookup, optional Feynman-Kac Twisted SMC (`--smc-particles`), plus Qwen4 `DynHorizon` and 1-bit `BitScreen` draft head.
- **Zero runtime dependencies:** Pure C++20 / Objective-C++ against public Apple system frameworks (`Metal`, `Foundation`, `CoreFoundation`, `CoreGraphics`, `CoreVideo`, `CoreML`, `IOSurface`, `ImageIO`, `Accelerate`). No Python, no MLX, no external JSON/HTTP libraries, and zero private framework references.
- **OpenAI & Anthropic HTTP server:** `/v1/chat/completions`, `/v1/completions`, `/v1/responses`, `/v1/audio/transcriptions` (`/transcribe`), `/v1/models`, `/v1/messages`, `/v1/messages/count_tokens`, `/v1/messages/prewarm`, `/v1/prewarm`, `/health`, `/v1/status`, streaming `reasoning_content`, tool calls, zero-copy `MIVF` Unix-socket vision (`--vision-sock`), persistent AF_UNIX NDJSON Live Mode streaming (`--live-sock`), `"cache_prompt": "prefix"` + `"priority": "background"` KV-isolated slots, continuous batching, RAM COW snapshots, checksummed `MICACHE3` disk prefix caching, and multi-model `mometal router`.
- **Native macOS Assistant — [Lasta v3 (`tools/lasta_v3/`)](tools/lasta_v3/README.md):** 100% native Swift macOS app (`LastaV3.app`) linked **in-process** against `libmometal_c.dylib` (`src/capi/`) with zero HTTP/IPC overhead, stateful delta KV sessions, native multi-stream execution, `ScreenCaptureKit` live screen streaming, Accessibility grounding, built-in `CohereAsrV2` voice (`Right ⌘` / `2× Right ⌘`), and optional WebRTC AEC3 echo cancellation.

---

## Quickstart

Requires **macOS 15.0+** on Apple Silicon, Xcode / Metal offline toolchain, and CMake `>= 3.24`.

### 1. Build & Test

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j"$(sysctl -n hw.ncpu)"
ctest --test-dir build -L host --output-on-failure
python3 scripts/check_lint.py
```

Optional system install (`mometal` + precompiled shaders into `/usr/local`):

```bash
make install
```

### 2. Download a Checkpoint (Zero Python Required)

`mometal` includes a built-in resumable HuggingFace downloader (`mometal pull`, backed by macOS `NSURLSession`) and also resolves any local safetensors/GGUF directory, single `.gguf` file, cached `org/repo`, or built-in alias (`qwen4`, `qwen4-dflash`, `qwen3.8`, `qwen3.5-9b`, `qwen3.5-4b`, `cohere-transcribe-2-nano`, `cohere-transcribe-2`; see [`docs/configuration.md`](docs/configuration.md) for `-bf16` and shorthand aliases):

| Mac Unified RAM | Recommended Model | Pull Command | Notes |
|---|---|---|---|
| **8 GB** (`< 12 GiB`) | `qwen3.5-4b` (~2.8 GB) | `./build/mometal pull qwen3.5-4b` | Compact vision + tools via `BlockGraphModel` |
| **16 GB** (`12–19 GiB`) | `qwen3.5-9b` (~5.6 GB) | `./build/mometal pull qwen3.5-9b` | Mid-size vision + tools via `BlockGraphModel` |
| **24 GB** (`20–28 GiB`) | `qwen4` + `--qtip-moe fisher_c` (~14.4 GB) or standalone `Q8Spine-QTIP` (~14.2 GB) | `./build/mometal pull qwen4` | Recommended QTIP-compressed MoE tier for 24 GB Macs |
| **32+ GB** (`> 28 GiB`) | `qwen4` (~19.3 GB) + optional `qwen4-dflash` | `./build/mometal pull qwen4 && ./build/mometal pull qwen4-dflash` | Full Q4 + DFlash 2 (3-slot ANE on calibrated M4 Max) |

Add built-in native Metal STT (`~487 MiB`) or pull any HuggingFace repo directly:

```bash
# Built-in speech-to-text (optional; ~487 MiB)
./build/mometal pull cohere-transcribe-2-nano

# Or any HuggingFace safetensors / GGUF repo directly:
./build/mometal pull <org/repo> [--file <model.gguf>]
```

### 3. Run, Transcribe, Benchmark, or Serve

```bash
# Start the OpenAI + Anthropic HTTP server on 127.0.0.1:8089 (auto-loads cached STT)
./build/mometal serve qwen4 \
  --cache-dir ~/.cache/mometal-prefix \
  --stt auto \
  --port 8089

# Interactive terminal chat, one-shot prompt, transcription, or benchmark
./build/mometal chat       qwen4 --temp 0.7 --top-p 0.95
./build/mometal run        qwen4 -p "Write a C++20 SPSC ring buffer." --temp 0.7
./build/mometal transcribe sample.wav --model cohere-transcribe-2-nano
./build/mometal bench      qwen3.8 --prompt-tokens 512 --gen-tokens 64

# Diagnostics and model shape inspection
./build/mometal doctor
./build/mometal triage /path/to/model_dir
```

Note: on `mometal serve`, `--temp`, `--top-k`, `--top-p`, and `--seed` act as server fallbacks when omitted from the request JSON (`temperature: 0` resolves to pure argmax with zero default penalties), while penalties are rejected on the `serve` CLI and only apply when passed per request.

---

## Using with API Clients

```bash
# OpenAI chat completions
curl http://127.0.0.1:8089/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"Qwen4-35B-A3B-4bit","temperature":0,"messages":[{"role":"user","content":"Explain Radix KV caching."}]}'

# Anthropic Messages API
curl http://127.0.0.1:8089/v1/messages \
  -H "Content-Type: application/json" \
  -d '{"model":"Qwen4-35B-A3B-4bit","max_tokens":256,"temperature":0,"messages":[{"role":"user","content":"Hello!"}]}'

# OpenAI-compatible Audio Transcriptions (requires --stt)
curl http://127.0.0.1:8089/v1/audio/transcriptions \
  -F "file=@sample.wav"
```

When binding a non-loopback address (`--host 0.0.0.0`), always configure `--api-key <key>`. See [`SECURITY.md`](SECURITY.md).

---

## Lasta v3 (`LastaV3.app`) — Native In-Process macOS Vision & Voice Assistant

`tools/lasta_v3/` ships a native Swift macOS assistant (`build/LastaV3.app`) linked **in-process** directly against `build/libmometal_c.dylib` (`src/capi/`):

```bash
# Optional: build WebRTC AEC3 static bridge for echo-cancelled always-listening
brew install meson ninja abseil pkg-config
bash tools/lasta_v3/build_aec3.sh

# Build LastaV3.app (builds libmometal_c.dylib automatically if needed)
bash tools/lasta_v3/build_v3.sh

# Run self-test, check macOS permissions, and launch
./build/LastaV3.app/Contents/MacOS/LastaV3 --self-test
./build/LastaV3.app/Contents/MacOS/LastaV3 --doctor
./build/LastaV3.app/Contents/MacOS/LastaV3 --gui --full-access
```

- **Hotkeys:** Hold `Right ⌘` (Push-to-Talk / interrupt), `2× Right ⌘` (Always-Listening), `⌥Space` (ask via text), `Esc` (stop active turn).
- Full setup, controls, and eval suite: [`tools/lasta_v3/README.md`](tools/lasta_v3/README.md).

---

## Supported Models

| Family | Engine | Default Acceleration | KV Options |
|---|---|---|---|
| **Dense / MoE / Hybrid Transformers** (Llama, Mistral, Mixtral, Qwen2/2.5/3/3.5/3.8 dense & MoE, Gemma 2/3, LFM3) | Universal `BlockGraphModel` | 20 native quants (GGUF for standard transformers; safetensors for all incl. hybrids) + Universal ANE-Split v2 (`--ane-split auto`, FWHT-W8A8 across SwiGLU, GeGLU, 2-half `SANDWICH_NORM`, and MoE shared experts) + DFlash 2 + M=8 Adaptive BTV Tree + `FastLmHead` + Quest | 16-bit / 8-bit / 4-bit Radix KV |
| **Qwen4-35B-A3B** (`qwen4`) | Specialized `Qwen4Model` | 3-slot CoreML ANE (`w8a8`/`f16`, Q4 & Q8 spine) + DFlash 2 + `DynHorizon` + `BitScreen` + `FastLmHead` + optional `--loop` / `--edit` / `--dyn-prec` / `--qtip-moe` (incl. standalone Q8-spine + LDLQ QTIP checkpoints) | 16-bit / 8-bit / 4-bit Radix KV |
| **Inkling 2 Mini** | `Inkling2Model` | Metal 3.0 + NVFP4 / MXFP8 + MTP-3 | 16-bit KV |
| **Cohere Transcribe 2.0** (`cohere-transcribe-2-nano`, `cohere-transcribe-2`) | `CohereAsrV2` | Native Metal + Accelerate (`cohere_asr_m30.metallib`; MLX Q8/Q4, HF BF16/F16/F32) | Encoder-decoder ASR |

---

## Project Layout & Documentation

```text
mometal/
├── src/
│   ├── capi/       # C ABI shared library (`libmometal_c.dylib`) for in-process callers
│   ├── cli/        # CLI entry point, HF cache/alias resolution, doctor/triage/router/eval subcommands
│   ├── server/     # OpenAI & Anthropic HTTP server, continuous batch scheduler, SSE, prewarm
│   ├── core/       # Metal runtime, safetensors/GGUF loaders, hf_pull, sampler, Radix KV, MICACHE3, FastLmHead, SMC, vision, cohere_asr, stt
│   ├── blocks/     # Universal BlockGraphModel, declarative arch_specs, LinearExec, GdnExec, AttnExec, MoeExec
│   ├── ane/        # SIP-safe CoreML ANE runtime, Universal ANE-Split v2 (FWHT-W8A8), Qwen4 linear pack builder, ane_vit
│   ├── spec/       # BitScreen draft head (Qwen4), GPU sampled logit compaction
│   ├── exec/       # StepRunner, shape-only checkpoint triage (`ShapeOnlyCheckpoint`)
│   ├── hal/        # Checked Metal proxy layer for debug/test hazard verification
│   ├── text/       # Pure-C++20 UTF-8 / NFC tokenizer and chat template renderers
│   └── models/     # model_registry.mm, dflash.mm, qwen4/, inkling2/
├── shaders/        # Offline-compiled Metal 3.0 / 3.1 / 4.0 shaders
├── tests/          # CTest pure-C++20 host suites and Metal GPU suites
├── scripts/        # Lint, CI GPU probe, reference parity, release packaging, golden text helpers
├── tools/
│   └── lasta_v3/   # Native Swift macOS vision & voice assistant linked in-process via libmometal_c.dylib (LastaV3.app)
├── benchmarks/     # Head-to-head and quality/reliability harnesses
└── docs/           # Architecture, Qwen4 guide, benchmarks, guarantees, configuration
```

- [Lasta v3 Native macOS Assistant](tools/lasta_v3/README.md)
- [Architecture Overview](docs/architecture.md)
- [Qwen4-35B-A3B Guide](docs/qwen4.md)
- [Benchmarks & Methodology](docs/benchmarks.md)
- [Runtime Guarantees](docs/GUARANTEES.md)
- [CLI, HTTP API & Environment Reference](docs/configuration.md)
- [Security Policy](SECURITY.md)
- [Changelog](CHANGELOG.md)
- [Contributing](CONTRIBUTING.md)

## License

Released under the [MIT License](LICENSE). `mometal` itself has zero third-party dependencies; `LastaV3.app` optionally links Abseil (Apache-2.0) and WebRTC AEC3 (`webrtc-audio-processing`, BSD-3-Clause plus permissive transitive components) — see [Third-Party Notices](THIRD_PARTY_NOTICES.md).
