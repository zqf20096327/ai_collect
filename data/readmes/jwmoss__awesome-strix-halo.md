# Awesome AMD Strix Halo [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English](README.md) | [简体中文](README.zh-CN.md)

> A curated list of awesome LLM inference engines, tools, guides, and resources for AMD Strix Halo and its unified-memory Ryzen AI machines.

**Searchable site:** [jwmoss.github.io/awesome-strix-halo](https://jwmoss.github.io/awesome-strix-halo/)

Strix Halo is AMD's desktop APU family (`gfx1151`): Ryzen AI Max 385, Max+ 390, and Max+ 395, with a Radeon 8050S (32 CU) or 8060S (40 CU) RDNA 3.5 iGPU and up to 128 GB of LPDDR5X-8000 unified memory that the GPU addresses through GTT, beside an XDNA 2 NPU. Configurations differ by memory (32, 64, or 128 GB), CPU cores (8, 12, or 16), iGPU (32 or 40 CU), and firmware UMA/GTT settings, so a number in this list belongs to the configuration its author names. Machines include the Framework Desktop, AMD Ryzen AI Halo dev box, GMKtec EVO-X2, Bosgame M5, Minisforum MS-S1 MAX, ASUS ROG Flow Z13, and GEEKOM A9 Mega. The community shipped an unusual number of from-scratch engines for this one chip; this list collects them with the evidence each author published.

**Platform essentials:** `x86_64` · `gfx1151` · `RDNA 3.5, 32–40 CU` · `~250 GB/s LPDDR5X-8000` · `32 / 64 / 128 GB unified RAM` · `XDNA 2 NPU` · `USB4 / Thunderbolt`

Entries must name Strix Halo, Ryzen AI Max, Radeon 8050S/8060S, or `gfx1151` in their own README, or publish results measured on this hardware. Generic ROCm or LLM tooling that merely runs here is out. Note: the maintainer (jwmoss) lists his own projects (owl, strixhalo-doctor) below; they follow the same bar as everything else.

## Contents

- [Official & Platform](#official--platform)
- [Setup & Configuration](#setup--configuration)
- [Inference Engines](#inference-engines)
  - [Strix Halo Engines](#strix-halo-engines)
  - [llama.cpp Forks & Builds](#llamacpp-forks--builds)
  - [vLLM & SGLang](#vllm--sglang)
  - [Cross-Platform Engines on Strix Halo](#cross-platform-engines-on-strix-halo)
- [Multi-Machine & Hybrid Setups](#multi-machine--hybrid-setups)
- [Fine-tuning](#fine-tuning)
- [Quants, Models & Extensions](#quants-models--extensions)
- [Benchmarks](#benchmarks)
- [Serving Stacks & Control Planes](#serving-stacks--control-planes)
- [Image & Media Generation](#image--media-generation)
- [Audio & Speech](#audio--speech)
- [Tools & Monitoring](#tools--monitoring)
- [Operating Systems & Containers](#operating-systems--containers)
- [Community & Resources](#community--resources)
- [Contributors](#contributors)

## Official & Platform

- [lemonade-sdk/lemonade](https://github.com/lemonade-sdk/lemonade) - AMD-backed local AI server pairing Radeon GPU and XDNA 2 NPU backends behind one model catalog and OpenAI-compatible API.
- [ROCm/hrx-system](https://github.com/ROCm/hrx-system) - AMD's Loom compiler and loom-serve engine for CPUs, GPUs and NPUs, with microsecond JIT and Strix Halo kernels shipped as source inside model packages.
- [ROCm/TheRock](https://github.com/ROCm/TheRock) - AMD's from-source ROCm build system, the gfx1151 path to HIP, PyTorch and Triton components on new consumer silicon.

## Setup & Configuration

- [AUR: halo-ai-core](https://aur.archlinux.org/packages/halo-ai-core) - Arch package that installs ROCm, llama.cpp, the Lemonade SDK, the Gaia SDK and Caddy on a gfx1151 machine.
- [burrellka/MyStrixHaloSetup](https://github.com/burrellka/MyStrixHaloSetup) - Two-day Linux Mint and Ubuntu 24.04 guide to a working 128 GB setup: ~120 GB usable memory, NPU beside the GPU, both engines behind one API.
- [Graphene-Lab/Ryzen-AI-Max-395-SUPERFAST](https://github.com/Graphene-Lab/Ryzen-AI-Max-395-SUPERFAST) - Unattended Fedora 44 installer with four tuned profiles, headed by a 122B MoE decoding at 25 to 28 tok/s on one machine.
- [hellas-ai/nix-strix-halo](https://github.com/hellas-ai/nix-strix-halo) - Nix flake workspace packaging ML libraries for gfx1151 against ROCm 10.2.0 and TheRock Python wheels.
- [hogeheer499-commits/strix-halo-guide](https://github.com/hogeheer499-commits/strix-halo-guide) - Evidence-backed guide with raw logs: Qwen4 on the Radeon and the NPU, MTP draft depth, Ollama and llama.cpp recipes, and cross-OEM numbers.
- [huppiflupp/strix-halo-npu-linux](https://github.com/huppiflupp/strix-halo-npu-linux) - Notes and a reproducible setup script for the XDNA NPU on Nobara and Fedora, built from AMD's xdna-driver.
- [mritzco/strixhalo-recipes](https://github.com/mritzco/strixhalo-recipes) - Reproducible llama.cpp serving recipe registry with scripts, raw measurements and a contribution flow for Strix Halo class Linux boxes.
- [paolino/dwarfstar-nix](https://github.com/paolino/dwarfstar-nix) - Nix flake building DwarfStar's ROCm backend for gfx1151 so a NixOS host skips the manual ROCm install.
- [sypherin/strix-halo-setup](https://github.com/sypherin/strix-halo-setup) - Fleet-swap setup notes with per-model numbers: Arete-27B at 45.2 tok/s on ROCmFPX, Qwen3.8-Flash-Next at 72.0 tok/s on halogen.
- [valentijnvenus/localAIonStrixHalo](https://github.com/valentijnvenus/localAIonStrixHalo) - Five-part, 45-chapter guidebook for local AI on a Minisforum MS-S1 Max with Ryzen AI Max+ 395, covering ROCm and 128 GB unified memory.

## Inference Engines

llama.cpp, Ollama, vLLM and SGLang all landed `gfx1151` paths upstream. The entries below are the Strix-specific forks, engines, images and plugins that went beyond them.

### Strix Halo Engines

- [1bit-MONSTER/engine](https://github.com/1bit-MONSTER/engine) - Model-agnostic engine serving the GPU through AMD's HRX runtime and the XDNA 2 NPU through its own runtime, shipped as a bootable image and a Lemonade backend.
- [basecompute/baseRT](https://github.com/basecompute/baseRT) - LLM runtime with a CLI and Node bindings, adding AMD Strix Halo gfx1151 and Strix Point targets on Linux and Windows beside Apple Silicon.
- [BlackRiver-AI/DeepRiver-Flash-Server](https://github.com/BlackRiver-AI/DeepRiver-Flash-Server) - Gufo patch series serving the complete DeepSeek V4.1 Flash 1214 checkpoint on 128 GB: all 384 experts, 1M context, a 103 GiB SSD-resident Engram table.
- [Cheblan/faf](https://github.com/Cheblan/faf) - HIP engine built for concurrent coding agents, serving Qwen4-35B-A3B, Qwen3.8-Flash-Next and Mistral 5 Nano with 1M-token slots and a Responses API.
- [DravenRayne/Deepspire-strix-halo](https://github.com/DravenRayne/Deepspire-strix-halo) - Standalone DeepSeek V4.1 Flash 1214 server on 128 GB: MiaAI EXL3 1.55 bpw routed experts, 103 GiB SSD Engram, DSpark drafting, 1,048,576-token context.
- [gufo-org/gufo](https://github.com/gufo-org/gufo) - Open engine for unified-memory Ryzen AI machines, serving text, vision, speech and image models from one binary on gfx1151, with extensions and USB4 two-machine mode.
- [haloforge-labs/bubo](https://github.com/haloforge-labs/bubo) - Native Windows fork of Gufo using AMD HIP, tuned for Strix Halo laptops with 96 to 128 GB and 200k-token context.
- [HawgAuto/DeepStrix](https://github.com/HawgAuto/DeepStrix) - Unquantized DeepSeek-V4.1-Flash 763B streaming experts from NVMe through libiree on the GPU and NPU, with no HIP, HSA or XRT linked.
- [Heretek-AI/chlorine-server](https://github.com/Heretek-AI/chlorine-server) - AGPL clean-room rebuild of the closed halogen 0.1.3 engine from behavioral notes, matching greedy token streams on identical weights.
- [hon6/hon6-qwen4-inference](https://github.com/hon6/hon6-qwen4-inference) - Fork of llama.cpp plus a hand-written HIP decoder for Qwen4-35B-A3B, reporting prefill on par with Gufo and decode above halogen.
- [hyukudan/strix-halo-engine-lab](https://github.com/hyukudan/strix-halo-engine-lab) - C++ engine lab with routes for Qwen, DeepSeek, GLM, MiniMax and Nemotron models on one node or a USB4 pair.
- [IIIIIllllIIIIIlllll/Qwenox](https://github.com/IIIIIllllIIIIIlllll/Qwenox) - Inference framework for Ryzen AI Max 395 on Linux and Windows, limited to Qwen3.8-Flash-Next and kept as a learning reference.
- [jaedync/crucible-strix-halo](https://github.com/jaedync/crucible-strix-halo) - C++/HIP and Rust engine: Qwen4 at 126 tok/s single stream, GLM-5.3-Flash and DSpark-drafted DeepSeek at 1M context, with an Anthropic API.
- [julianmb/halofpx](https://github.com/julianmb/halofpx) - Lemonade-style multi-model server with RDNA 3.5 Wave64 and ROCmFPX kernels, hot-swapping Nemotron, Ornith and DeepSeek V4 builds.
- [kingjones30/superroc](https://github.com/kingjones30/superroc) - GGUF engine serving 4-bit ROCmFP4 builds with MTP and DSpark drafting and vision, behind OpenAI- and Anthropic-compatible APIs.
- [liangshen68/FreeTokenHalo](https://github.com/liangshen68/FreeTokenHalo) - FreeToken MoE serving engine fork adding Strix Halo gfx1151 ROCm support and platform-specific kernel tuning.
- [mavizao/napkin](https://github.com/mavizao/napkin) - Native engine for Windows 11 and Linux using the GPU, NPU and shared memory of one chip behind OpenAI and Anthropic endpoints.
- [mikealanni/strix-halo-pipeline](https://github.com/mikealanni/strix-halo-pipeline) - Python pipeline running a model across both the XDNA 2 NPU and RDNA 3.5 iGPU, exposing one OpenAI-compatible endpoint.
- [mrsirg97-rgb/libosmos](https://github.com/mrsirg97-rgb/libosmos) - C and HIP engine streaming routed experts from SSD at up to 1M context, with 0-ULP bit-exact output whether one chat or sixteen agents run.
- [otheru-ai/ember](https://github.com/otheru-ai/ember) - Engine built only for gfx1151 and DeepSeek-V4-Flash, tuning CPU, GPU, unified memory and an optional XDNA 2 NPU path together.
- [peonist-ai/halogen-flash-server](https://github.com/peonist-ai/halogen-flash-server) - Engine written for one GPU and model family: Qwen3.8-Flash-Next at 100 tok/s code decode and a 1.2 s agent first token, closed source in an EULA-gated image.
- [shawnshekari/strixite](https://github.com/shawnshekari/strixite) - From-scratch HIP engine holding about 70 tok/s decode from 32k to 480k context with Qwen4-35B-A3B in 8-bit, two 512k slots per machine.
- [shisa-ai/hipEngine](https://github.com/shisa-ai/hipEngine) - HIP-first server with no PyTorch, tuned for RDNA 3 and RDNA 3.5, with continuous batching, a shared KV pool and prefix caching.
- [spule-dev/spule](https://github.com/spule-dev/spule) - Standalone EXL3 engine running a 95B model on one machine or a 422B model on a USB4 TP=2 pair, with no Python, PyTorch or hipBLAS.
- [strigid-ai/strigid](https://github.com/strigid-ai/strigid) - Clean-room Gufo fork for Mistral 5 Nano 95B: 119 to 158 tok/s greedy decode, 214 tok/s across 8 users, native vision and a co-resident image model.
- [tsaipifong/whirl-llm](https://github.com/tsaipifong/whirl-llm) - Windows C++/HIP engine needing only the AMD driver, measured ahead of llama.cpp b11960 at every prompt length on the Radeon 8060S.
- [uncrayon/zs-abyss-engine](https://github.com/uncrayon/zs-abyss-engine) - Zero-dependency Rust and HIP engine for gfx1151 with a CLI, OpenAI server and quantizer, and four model-specific backends.
- [VincentBailly/taranis](https://github.com/VincentBailly/taranis) - Fully open engine and tuned HIP/ROCr runtime for Qwen3.8-Flash-Next, decoding 89% faster than stock llama.cpp on Strix Halo.

### llama.cpp Forks & Builds

- [Aristo94/GSQHalo.cpp](https://github.com/Aristo94/GSQHalo.cpp) - Fork of llama.cpp running GSQ-RCO quantizations of Qwen3.8-Flash-Next with faster ROCm prefill and MTP drafting.
- [ciru-ai/Qwen3.8-Flash-CIRU-STRIX-IU4](https://github.com/ciru-ai/Qwen3.8-Flash-CIRU-STRIX-IU4) - CIRU llama.cpp runtime and quant pack for Qwen3.8-Flash-Next on Strix Halo.
- [daimonionnn/amd-rocmfpx-for-win](https://github.com/daimonionnn/amd-rocmfpx-for-win) - Only Windows build of the ROCmFPX llama.cpp fork, a PowerShell stack with a measured production config and rejected tuning ideas.
- [hec-ovi/llama-vulkan-strix](https://github.com/hec-ovi/llama-vulkan-strix) - Docker Compose serving quantized and abliterated Qwen, Gemma and Laguna GGUFs over Vulkan on gfx1151.
- [Lychee-Technology/llama-cpp-for-strix-halo](https://github.com/Lychee-Technology/llama-cpp-for-strix-halo) - CI-built upstream llama.cpp binaries for gfx1151 with ROCm HIP, Zen 5 targeting and the GGML_HIP_UMA unified-memory flag.
- [Nathanw1014/strix-halo-llamacpp](https://github.com/Nathanw1014/strix-halo-llamacpp) - Build of llama.cpp with Flash-Attention and MoE-prefill fixes plus current Mesa, with an evidence pack tracing every speedup to raw runs.
- [pwilkin/strix-halo](https://github.com/pwilkin/strix-halo) - Pinned Qwen3.8-27B stack: custom ROCr and HIP, a llama.cpp branch with a UMA scheduler ring, IQ4_XS weights and a DFlash2 sidecar.
- [rulith-dev/rulith-inference](https://github.com/rulith-dev/rulith-inference) - Windows installer and llama.cpp with 217 changed files, serving four models up to 69 tok/s with drafting on a desktop app or OpenAI API.

### vLLM & SGLang

- [asf0/libstrix](https://github.com/asf0/libstrix) - vLLM plugin swapping in gfx1151 HIP kernels and an optional XDNA 2 prefill path with no source edits: 11 to 31x faster prefill at 64k.
- [charlie12345/vLLM-AMD](https://github.com/charlie12345/vLLM-AMD) - Out-of-tree vLLM plugin adding RDNA 3.5 WMMA kernels and a dual-USB4 TP=2 transport for 400B to 600B MoE models on one or two boxes.
- [hec-ovi/vllm-awq4-qwen](https://github.com/hec-ovi/vllm-awq4-qwen) - Docker recipe for AWQ-INT4 Qwen 3.6-27B with DFlash drafting: 24.8 tok/s single-stream peak with vision and tools at 256K context.
- [JeremiahM37/strix-halo-sglang](https://github.com/JeremiahM37/strix-halo-sglang) - SGLang Docker image for gfx1151 since AMD's `rocm/sgl-dev` targets data centers only, reaching 4.76x Ollama at eight streams.
- [kyuz0/amd-strix-halo-vllm-toolboxes](https://github.com/kyuz0/amd-strix-halo-vllm-toolboxes) - vLLM container tracking stable ROCm and current vLLM releases, toolbx-compatible, installed through AI Toolbox Cockpit.

### Cross-Platform Engines on Strix Halo

Engines built for several architectures that document Strix Halo support with measured numbers.

- [antirez/ds4](https://github.com/antirez/ds4) - DwarfStar's compact C engine for DeepSeek V4, GLM 5.3 and Qwen4, building for Metal, CUDA and ROCm on gfx1151.
- [Atlas-Inf/atlas](https://github.com/Atlas-Inf/atlas) - Dependency-free pure-Rust engine with verified GB10 and gfx1151 targets behind a one-command OpenAI endpoint.
- [defilantech/dluth](https://github.com/defilantech/dluth) - From-scratch Rust engine targeting GB10 CUDA and AOT gfx1151 HIP, measured on NemoChonk-Nano-95B at 1M context on 128 GB: 2,006 tok/s 4K prefill, 34 to 46 tok/s decode.
- [mw00/project-maya](https://github.com/mw00/project-maya) - MoE runtime streaming across VRAM, RAM and NVMe on NVIDIA, AMD and Intel Arc: 36.5 tok/s at 1M context on a USB4 pair.
- [Niko1221/Strata](https://github.com/Niko1221/Strata) - One-click engine and desktop app for Windows, Linux and Mac, with DFlash2 drafting and native compact quants on this GPU.
- [vcruz305/exllamav3-amd](https://github.com/vcruz305/exllamav3-amd) - ExLlamaV3 port to RDNA 3.5: WMMA GEMV kernels, grouped MoE, int8 mixers and MTP, at 41 tok/s on Strix Halo.
- [warpfront/hipfire](https://github.com/warpfront/hipfire) - RDNA-native Rust engine whose contributor-measured Strix Halo runs put Qwen3.8-27B at 135.3 tok/s decode.
- [Yamz-Labs/kyojin](https://github.com/Yamz-Labs/kyojin) - ExLlamaV3-based engine and packs running 100 GB-class models: 53 tok/s on Qwen3.8-Flash-Next, with parallel RTX and MLX lanes.

## Multi-Machine & Hybrid Setups

Two Strix Halo boxes join over USB4 or Thunderbolt, or a Radeon dGPU augments the iGPU through PCIe, OCuLink or a dock.

- [asf0/radiance-strix-egpu](https://github.com/asf0/radiance-strix-egpu) - Radiance fork adding an aux R9700 beside the iGPU: Qwen3.8-Flash-Next split across both cards, 113 GiB fully resident at about 117 tok/s decode.
- [ayysasha/Strix-halo-dual-optimized](https://github.com/ayysasha/Strix-halo-dual-optimized) - TP=2 vLLM recipe over a USB4 pair with a tuned fused-MoE Triton config and a single-in-flight policy cutting interconnect latency about 8x.
- [BeebroxAI/loom-ds41](https://github.com/BeebroxAI/loom-ds41) - Loom TP2 recipe serving DeepSeek-V4.1-Flash-1214 EXL3 2.92 bpw across two gfx1151 boxes over RoCE v2, with 189 GiB NVMe Engram tables and 1M-token slots.
- [BeebroxAI/nemochonk-engine](https://github.com/BeebroxAI/nemochonk-engine) - HIP engine running NemoChonk Flash 422B EXL3 3.0 bpw across two R9700 cards and a Strix Halo iGPU, with an OpenAI API and 1,048,576-token context.
- [DasDigitaleMomentum/strix-halo-cuda-combined-toolbox](https://github.com/DasDigitaleMomentum/strix-halo-cuda-combined-toolbox) - Distrobox container running llama.cpp with ROCm and CUDA backends in one build for dual-GPU tensor split with an NVIDIA card.
- [hyukudan/strix-halo-usb4-driver](https://github.com/hyukudan/strix-halo-usb4-driver) - Linux 7.3 patch series turning the native AMD USB4 controllers of two machines into a DMA interconnect for distributed inference.
- [jyatesdotdev/strix-rdma](https://github.com/jyatesdotdev/strix-rdma) - General RDMA transport between two hosts over the Thunderbolt NHI DMA rings, workload-agnostic and CI-tested.
- [pepuscz/strix-halo-llm](https://github.com/pepuscz/strix-halo-llm) - Measured recipes for six models on a BOSGAME M5, three lifted by two OCuLink RX 7900 XTX cards to 39 to 61 tok/s on real code prompts.
- [Shoestring-dev/StrixFold](https://github.com/Shoestring-dev/StrixFold) - TensorFold HIP backend and Strix kernels splitting DeepSeek-V4.1-Flash across two boxes over USB4 or RDMA: 77.1 tok/s code on a pair.
- [sixvolts/llama-halo-hybrid](https://github.com/sixvolts/llama-halo-hybrid) - Fork of llama.cpp splitting 120B+ MoE models between the APU and an added Radeon over PCIe, OCuLink or USB4, with per-card launch recipes.
- [sybil-solutions/framework-research](https://github.com/sybil-solutions/framework-research) - Multi-month research log running llama.cpp RPC across a Framework Desktop and an RTX 3090, in 34 numbered missions.
- [wkljohn/ds4-strix-halo-tp-odinlink](https://github.com/wkljohn/ds4-strix-halo-tp-odinlink) - ds4 fork running a 153 GiB Q4_K DeepSeek V4 Flash at TP=2 over OdinLink USB4/TB5 RDMA, RoCE v2, or native InfiniBand.

## Fine-tuning

- [1ordo/strix-halo-unsloth](https://github.com/1ordo/strix-halo-unsloth) - PyTorch and Unsloth install recipe pinned to kernel 6.17.8 plus ROCm 7.1 for gfx1151.
- [h34v3nzc0dex/strix-halo-llm-finetune-guide](https://github.com/h34v3nzc0dex/strix-halo-llm-finetune-guide) - Patch and tuning guide making multi-day 27B+ fine-tuning runs survivable on one 128 GB machine, with an out-of-process evaluation orchestrator.
- [kyuz0/amd-strix-halo-llm-finetuning](https://github.com/kyuz0/amd-strix-halo-llm-finetuning) - Toolbox container images for LLM fine-tuning on the Ryzen AI 395+, part of the Strix Halo AI Toolboxes set.
- [t-sinclair2500/unsloth_studio_rocm_Halo_Strix](https://github.com/t-sinclair2500/unsloth_studio_rocm_Halo_Strix) - Unsloth Studio bring-up documentation for LoRA and QLoRA training on Linux with ROCm.

## Quants, Models & Extensions

- [accemlcc/ling32-gufo-extension](https://github.com/accemlcc/ling32-gufo-extension) - Gufo source extension for Ling-3.2-air on gfx1151: hybrid KDA and Gated MLA MoE with embedded MTP.
- [boomskats/gufochonk](https://github.com/boomskats/gufochonk) - Gufo extension for Mistral 5 Nano keeping MXFP4 experts and Q8_0 dense weights, with MTP depth-3 and Pixtral vision: 41.4 tok/s decode.
- [ciru-ai/Inkling-2-Mini-CIRU-Halo-Agent-gfx1151](https://github.com/ciru-ai/Inkling-2-Mini-CIRU-Halo-Agent-gfx1151) - Inkling 2 Mini repack with fitted experts for a tuned ROCm vLLM runtime and DSpark drafting.
- [franzmoca/ds41-gufo-extension](https://github.com/franzmoca/ds41-gufo-extension) - Gufo extension adding DeepSeek V4.1 Flash with DSpark drafting, vision, tool calls and SSD expert streaming.
- [franzmoca/hy4-gufo-extension](https://github.com/franzmoca/hy4-gufo-extension) - Gufo extension for Tencent Hy4.1 and Hy4 Flash: GGUF and EXL3 packs with DFly2 drafting, vision and tool calls.
- [headbouyJB/inkling2-gufo](https://github.com/headbouyJB/inkling2-gufo) - Gufo extension running Inkling 2 Mini on gfx1151 through HIP kernels.
- [julianmb/ds4fa](https://github.com/julianmb/ds4fa) - DeepSeek V4 Flash 284B on gfx1151 via ROCmFPX and DSpark: up to 32 tok/s decode and about 250 tok/s prefill.
- [julianmb/haloq38flash](https://github.com/julianmb/haloq38flash) - Qwen3.8-Flash-Next 91 GiB quant with a 4-bit n-gram table, SSD streaming to 262k context and 56 tok/s MTP decode.
- [julianmb/q38rocm](https://github.com/julianmb/q38rocm) - Qwen 3.8 27B published as 4.26 bpw ROCmFP4_FAST GGUF: 36 tok/s with MTP on Mesa RADV Wave64.
- [kingjones30/strix-halo-quant-lab](https://github.com/kingjones30/strix-halo-quant-lab) - ROCmFP4 4-bit quantization lab publishing measured benchmark tables for large-model quants.
- [KyaniteLabs/qwen38-27b-strix-halo](https://github.com/KyaniteLabs/qwen38-27b-strix-halo) - Frozen optimal Qwen3.8-27B configuration on a $1,400 machine, with 262k needle-exact retrieval and a fixed vision tower.
- [mminggmmingg/cohere-transcribe-gufo-extension](https://github.com/mminggmmingg/cohere-transcribe-gufo-extension) - Gufo extension running Cohere Transcribe 2 speech recognition in 14 languages on the XDNA 2 NPU, keeping the GPU free.
- [zacharydenton/hrxdb](https://github.com/zacharydenton/hrxdb) - Embedded GPU vector index for gfx1151 and Radeon VII, built in Rust on HRX and Loom with measured Strix Halo numbers.

## Benchmarks

- [aic0d3r/local-ai-harness](https://github.com/aic0d3r/local-ai-harness) - Installs engines, measures them on your box, and switches in one command: halogen, gufo, osmos, CIRU, Strata, Maya and Kyojin routes, each with recorded numbers.
- [botAGI/agmind-bench](https://github.com/botAGI/agmind-bench) - Reproducible llama.cpp benchmark harness comparing this APU against an NVIDIA DGX Spark.
- [botAGI/strix-halo-llm-benchmarks](https://github.com/botAGI/strix-halo-llm-benchmarks) - Measured llama.cpp Vulkan and ROCm numbers for the Radeon 8060S with 128 GB unified memory.
- [GEEKOMOfficial/geekom-a9-mega-local-llm-benchmarks](https://github.com/GEEKOMOfficial/geekom-a9-mega-local-llm-benchmarks) - Vendor records of 100 reproducible llama.cpp benchmark runs on the A9 Mega with Ryzen AI Max+ 395 and 388.
- [huppiflupp/strix-halo-llm-speeds](https://github.com/huppiflupp/strix-halo-llm-speeds) - Consolidated speed sheet of every LLM its author measured on a 128 GB Max+ 395, generation and prompt tokens per second.
- [Keith-CY/amd-ai-bench](https://github.com/Keith-CY/amd-ai-bench) - Single binary comparing ROCm, Vulkan, CPU and NPU paths on AMD Radeon and Ryzen AI machines with identical weights and requests.
- [sudoingX/qwen4-35b-mtp](https://github.com/sudoingX/qwen4-35b-mtp) - Paired A/B runs of the MTP head shipped inside the Qwen4-35B-A3B GGUF: 1.45 to 1.71x decode on three hardware classes including the full 1M window here.
- [tomasreminek/strix-halo](https://github.com/tomasreminek/strix-halo) - Measured recipes with frozen CSVs, logs and patches: DeepSeek V4.1 Flash 1214 at 29.4 to 34.8 tok/s decode and 1M-token context.

## Serving Stacks & Control Planes

- [apellegr/Strix-Halo-Models](https://github.com/apellegr/Strix-Halo-Models) - Server toolkit with 38 pre-tuned model configs and benchmarks: 70 tok/s on Qwen3 Coder 30B MoE and 51 tok/s on GPT-OSS 120B.
- [botAGI/AGmind64](https://github.com/botAGI/AGmind64) - Finished one-command self-hosted stack for Strix Halo: local OpenAI-compatible LLM, embeddings, RAG, observability and SSO.
- [botAGI/strix-halo-multislot](https://github.com/botAGI/strix-halo-multislot) - Multi-slot serving recipes with honest benchmarks, led by 236 tok/s aggregate at 32 streams on llama.cpp Vulkan.
- [d3vmeh/strix-halo-dsh](https://github.com/d3vmeh/strix-halo-dsh) - One-command DeepSeek Harness install on a 128 GB Max+ 395, with a local models page, downloads, and a monitor for GPU load, memory and temperature.
- [Hal0ai/hal0](https://github.com/Hal0ai/hal0) - Self-hosted platform turning a 128 GB box into a private OpenAI-compatible appliance: backend slots, a gateway, and a Vue UI on FastAPI and systemd.
- [jaedync/crucible-kiln](https://github.com/jaedync/crucible-kiln) - Live dashboard and OpenAI gateway over a Crucible machine, reading engine progress from the systemd journal.
- [jwmoss/owl](https://github.com/jwmoss/owl) - NixOS module running halogen, Gufo and Maya as systemd services with one model at a time, GPU memory preflight, and SHA-verified weights.
- [kyuz0/ai-toolbox-cockpit](https://github.com/kyuz0/ai-toolbox-cockpit) - Textual terminal app installing, updating and entering Toolbx and Distrobox containers, and managing GGUF, EXL3 and HGN model packs.
- [ztobs/strix-halo-llm-stack](https://github.com/ztobs/strix-halo-llm-stack) - Front end built on llama-swap placing Lemonade's llama.cpp builds and Gufo behind one endpoint and catalog, with a TUI for models and keys.

## Image & Media Generation

- [bkpaine1/AMD-Strix-Halo-AI-Guide](https://github.com/bkpaine1/AMD-Strix-Halo-AI-Guide) - LTX-2 audio-video generation guide over ComfyUI and TheRock: 10-second talking videos in about 10 minutes on 128 GB.
- [BlackRiver-AI/RiverFlash](https://github.com/BlackRiver-AI/RiverFlash) - Native C++20/HIP engine for MiniMax-H3 video with synchronized audio on gfx1151, with Ref2VA conditioning and sparse attention, no PyTorch or ComfyUI.
- [ciru-ai/ComfyUI-CiruImageAccelerator](https://github.com/ciru-ai/ComfyUI-CiruImageAccelerator) - ComfyUI node predicting Qwen Image 2.1 Turbo denoiser outputs with a packed attention path for gfx1151, cutting sampling steps.
- [hec-ovi/comfyui-strix-docker](https://github.com/hec-ovi/comfyui-strix-docker) - ComfyUI container on Ubuntu 26.04 with uv-managed Python and a pinned TheRock stack.
- [hec-ovi/text-to-3D-skill](https://github.com/hec-ovi/text-to-3D-skill) - Text-to-GLB pipeline pairing FLUX.2 klein with a Vulkan-only TRELLIS.2 engine on the integrated GPU.
- [IgnatBeresnev/comfyui-gfx1151](https://github.com/IgnatBeresnev/comfyui-gfx1151) - Dockered ComfyUI with PyTorch and flash-attention on gfx1151, built on AMD's preview wheels.
- [kyuz0/amd-strix-halo-comfyui-toolboxes](https://github.com/kyuz0/amd-strix-halo-comfyui-toolboxes) - ComfyUI container with full ROCm and validated Flux, Wan and Hunyuan image and video workflows on 64 to 128 GB machines.
- [kyuz0/amd-strix-halo-image-video-toolboxes](https://github.com/kyuz0/amd-strix-halo-image-video-toolboxes) - Toolbox container set for image and video generation on gfx1151, part of the Strix Halo AI Toolboxes project.
- [Legendofzaday/halodiffuse](https://github.com/Legendofzaday/halodiffuse) - Rust and Vulkan diffusion runner with benchmark tables for SD 3.5 Large Turbo and Z-Image-Turbo.
- [pccr10001/comfyui-gfx1151-fa](https://github.com/pccr10001/comfyui-gfx1151-fa) - Docker Compose ComfyUI build with Flash Attention for Ryzen AI Max+ 395 on gfx1151.
- [zacharydenton/h3-hrx](https://github.com/zacharydenton/h3-hrx) - MiniMax H3 image, video and audio generation in Rust on Loom kernels: a 5-second 1344x768 clip with audio in about 32 minutes.

## Audio & Speech

- [julianmb/npuhalo-speech](https://github.com/julianmb/npuhalo-speech) - Whisper-v3-turbo running on the 50 TOPS XDNA 2 NPU with pyannote diarization, an OpenAI-compatible server and a browser studio.
- [oresk/lemonade-npu-toolbox](https://github.com/oresk/lemonade-npu-toolbox) - Container image running Lemonade Server and FastFlowLM on the XDNA 2 NPU, using `/dev/accel` instead of the GPU devices.
- [shawnshekari/navi-tts](https://github.com/shawnshekari/navi-tts) - Pure-HIP Qwen3-TTS engine measured at 98 ms time-to-first-audio on this APU, with OpenAI and XTTS-dialect APIs.

## Tools & Monitoring

- [boxwrench/xdna-top](https://github.com/boxwrench/xdna-top) - Linux terminal monitor that records GPU memory use alongside per-process NPU submissions and completions.
- [craiu/strixDash](https://github.com/craiu/strixDash) - Lightweight read-only dashboard for a single Strix Halo box running halogen or llama.cpp, showing throughput, KV cache and host counters.
- [DAE51D/strix-halo-power](https://github.com/DAE51D/strix-halo-power) - Power-mode switcher for Strix Halo with a Plasma 6 applet, D-Bus service and CLI, plus a cost tracker.
- [hyukudan/strix-halo-power-tuning](https://github.com/hyukudan/strix-halo-power-tuning) - Runtime lower-only clock and power caps with transactional rollback, plus measured LLM inference results.
- [ianbarber/strix-halo-skills](https://github.com/ianbarber/strix-halo-skills) - Claude Code skill that installs PyTorch on gfx1151 where the official wheels do not work.
- [jwmoss/strixhalo-doctor](https://github.com/jwmoss/strixhalo-doctor) - Read-only diagnostic CLI turning system, GPU and container signals into likely causes with evidence.
- [LaurentZuijdwijk/bosgame-m5-gnome-extension](https://github.com/LaurentZuijdwijk/bosgame-m5-gnome-extension) - GNOME top-bar power-level indicator for the Bosgame M5.
- [lhl/amdtop](https://github.com/lhl/amdtop) - TUI frontend built on amdgpu_top that adds XDNA 2 NPU telemetry, in nvitop style.
- [loom-fun/loom-skills](https://github.com/loom-fun/loom-skills) - Agent skills letting Claude, Codex or Pi author and serve Loom model programs on gfx1151.
- [mattkeenan/zenpower5](https://github.com/mattkeenan/zenpower5) - Kernel driver exposing Zen 5 temperature, voltage, current and power through sysfs via SVI2 and RAPL.
- [mikeroysoft/gpuflo](https://github.com/mikeroysoft/gpuflo) - Read-only AMD GPU telemetry TUI that recognizes gfx1151 and reports GTT memory occupancy.
- [nathanmarlor/strix-halo-fan-control](https://github.com/nathanmarlor/strix-halo-fan-control) - Direct EC fan control for mini-PCs, validated on the Bosgame M5, fixing sustained-load throttling.
- [netpub/strix-halo-dashboard](https://github.com/netpub/strix-halo-dashboard) - Self-hosted dashboard for llama-server on Fedora and Podman quadlet hosts.
- [raimondomartire/ms-s1-max-fans-control](https://github.com/raimondomartire/ms-s1-max-fans-control) - Linux fan control for the Minisforum MS-S1 MAX.
- [simmessa/Strixfans](https://github.com/simmessa/Strixfans) - Fan controller configuration and monitoring GUI made in Rust, using the ec-su_axb35-linux driver.
- [woct0rdho/rdna35-isa-markdown](https://github.com/woct0rdho/rdna35-isa-markdown) - RDNA 3.5 instruction-set manual converted to Markdown for AI retrieval.
- [zacharydenton/hrx-rs](https://github.com/zacharydenton/hrx-rs) - Rust bindings for HRX and Loom giving owned GPU and NPU execution on gfx1151 and its XDNA NPU.

## Operating Systems & Containers

- [AUR: llama.cpp-gfx1151](https://aur.archlinux.org/packages/llama.cpp-gfx1151) - Arch package building llama.cpp with ROCm and Vulkan for gfx1151.
- [AUR: rocm-gfx1151-bin](https://aur.archlinux.org/packages/rocm-gfx1151-bin) - Arch package of the ROCm Core SDK for Ryzen AI Max 300 and 400 Strix Halo systems.
- [gufo-org/toolboxes](https://github.com/gufo-org/toolboxes) - Reproducible Docker and Podman images built from pinned Nix flake derivations for gfx1151 and XDNA 2, running as a dedicated non-root user.
- [jonah-malone/strix-halo-proxmox](https://github.com/jonah-malone/strix-halo-proxmox) - Ansible and Terraform pipeline building Proxmox VMs with GPU passthrough on this platform.
- [kyuz0/amd-strix-halo-gfx1151-toolboxes](https://github.com/kyuz0/amd-strix-halo-gfx1151-toolboxes) - Index of the Strix Halo AI Toolboxes container families and their central host-setup guide.
- [kyuz0/amd-strix-halo-toolboxes](https://github.com/kyuz0/amd-strix-halo-toolboxes) - Prebuilt Vulkan and ROCm llama.cpp containers for gfx1151, installed and updated through AI Toolbox Cockpit.
- [kyuz0/strix-halo-ds4-toolbox](https://github.com/kyuz0/strix-halo-ds4-toolbox) - Prebuilt container for antirez's ds4 DeepSeek V4 Flash engine on gfx1151, installed through AI Toolbox Cockpit.

## Community & Resources

- [1337hero/awesome-rdna](https://github.com/1337hero/awesome-rdna) - Sister curated list of AI and LLM tooling for AMD RDNA graphics, from RX 7000 cards through this APU.
- [r/StrixHalo](https://www.reddit.com/r/StrixHalo/) - Community subreddit where most engines in this list were first announced, with benchmarks and troubleshooting.
- [Strix Halo HomeLab wiki](https://github.com/kyuz0/strixhalo-homelab) - Community wiki covering hardware, OSes and AI setup for Ryzen AI MAX systems.
- [Strix Halo Stars](https://strix-halo-stars.com/) - Interview series with people building software for this platform, including AMD's Lemonade team.

## Contributors

Thanks to everyone who has contributed entries, fixes, and reviews. See the [contributors graph](https://github.com/jwmoss/awesome-strix-halo/graphs/contributors).

## Contributing

Contributions are welcome. Read the [contribution guidelines](contributing.md) before opening a pull request. This project follows the [Code of Conduct](code-of-conduct.md).
