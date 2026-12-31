<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/OraLLMCompress/ora-vllm/main/docs/assets/logo-dark.svg">
    <img alt="ora-vllm" src="https://raw.githubusercontent.com/OraLLMCompress/ora-vllm/main/docs/assets/logo-light.svg" width="480">
  </picture>
</h1>

> **Coding agents:** Read [AGENTS.md](https://github.com/OraLLMCompress/ora-vllm/blob/main/AGENTS.md) and [.agents/skills/ora-vllm/SKILL.md](https://github.com/OraLLMCompress/ora-vllm/blob/main/.agents/skills/ora-vllm/SKILL.md) before serving, tuning, or modifying this repository.

`ora-vllm` is a third-party exact-wire GGUF and EXL3 CUDA kernel plugin for vLLM by Ora Computing, running on top of unmodified `vllm` and `humming-kernels`.

## What it does

- **Single resident weight copy:** Keeps exact-wire GGUF superblocks and EXL3 trellis weights in one lossless packed wire layout in VRAM. No permanent decoded weight copy lives alongside the quantized weight (large dense prefill optionally uses bounded temporary scratch of at most 64 MiB weight panel + 96 MiB activation/output; see `ORA_PREFILL_SCRATCH` in [docs/environment-variables.md](https://github.com/OraLLMCompress/ora-vllm/blob/main/docs/environment-variables.md)).
- **Direct `.gguf` streaming:** Streams raw `.gguf` files directly into `exact_wire` kernels without writing intermediate safetensors files to disk.
- **Stock vLLM and PyPI `humming-kernels`:** Installs as a standard `vllm.general_plugins` entry point (`ora = "ora_vllm:register"`). Requires no vLLM fork and no `humming-kernels` fork.
- **Clean kernel boundary:** `ora_vllm.kernels` imports no `vllm` modules and runs standalone for kernel benchmarking and autotuning.

## Install

Requires a CUDA GPU, a C++20 host compiler (`g++` or `clang++`), and CUDA headers (`cuda.h`) on first launch to JIT-build the standalone C++ launcher library.

```bash
pip install "vllm>=0.36.0" "humming-kernels>=0.1.19"
pip install ora-vllm
```

## Quickstart

Serve a packed ModelOpt GGUF, Ora/Humming EXL3 (`quant_method="ora"` or `"humming"`), or native ExLlamaV3 (`quant_method="exl3"`) checkpoint with stock `vllm serve` or `ora-vllm serve`:

```bash
vllm serve /path/to/checkpoint
ora-vllm serve /path/to/checkpoint --tuning-file tuning.json --port 8000
```

Serve a raw `.gguf` file directly with zero intermediate disk copy (optionally budgeting MoE VRAM with THP UVA host-RAM overflow and pinning untied embeddings in host RAM):

```bash
ora-vllm serve /path/to/model.gguf --base-model /path/to/hf-base-config
ora-vllm serve /path/to/model.gguf --base-model /path/to/hf-base-config --moe-vram-gb auto --host-embedding
ora-vllm serve /path/to/model.gguf --base-model /path/to/hf-base-config --offload-experts --host-embedding
```

Print the resolved `ORA_*` switch environment and stock `vllm` command (with credential flags redacted) without launching a server:

```bash
ora-vllm serve /path/to/model.gguf --base-model /path/to/hf-base-config --moe-vram-gb auto --print-command
```

Pack a `.gguf` file and HF base config into a ModelOpt `block_quant` directory:

```bash
ora-vllm pack /path/to/model.gguf --base-model /path/to/hf-base-config -o /path/to/out
```

Run CUDA-graphed ABBA autotuning for the local GPU (writes to the per-GPU user cache by default, or to `-o`):

```bash
ora-vllm tune /path/to/checkpoint --quick -o tuning.json
ora-vllm serve /path/to/checkpoint --tuning-file tuning.json
```

See [examples/muse-glimmer-30b/README.md](https://github.com/OraLLMCompress/ora-vllm/blob/main/examples/muse-glimmer-30b/README.md) for a complete walkthrough and script to serve `Muse-Glimmer-1.5-30B` (`IQ2_XS`) with a DFlash-2 drafter.

## Supported Formats and Scope

- **GGUF exact-wire (16 formats):** `IQ1_M`, `IQ1_S`, `IQ2_S`, `IQ2_XS`, `IQ2_XXS`, `IQ3_S`, `IQ3_XXS`, `IQ4_NL`, `IQ4_XS`, `MXFP4`, `Q1_0`, `Q2_K`, `Q3_K`, `Q4_K`, `Q5_K`, `Q6_K`.
- **GGUF auxiliary dense formats:** `Q8_0` (shared wire with upstream `humming-kernels` plus wire-native `M <= 8` decode GEMV when static SMEM fits) and `Q2_0` (unpacked into upstream `humming-kernels`).
- **GGUF embeddings and LM heads:** Pure-GPU CUDA-graph-safe row-gather decoding for `Q1_0`, `Q2_K`..`Q6_K`, `Q8_0`, `Q2_0`, `IQ2_XXS`, `IQ2_XS`, `IQ2_S`, `IQ3_XXS`, `IQ3_S`, `IQ4_NL`, `IQ4_XS`, and `MXFP4` `VocabParallelEmbedding` tables (including `HAD128_<FMT>` Hadamard-rotated embeddings; `IQ1_S`/`IQ1_M` embeddings require eager mode), plus exact-wire GGUF and padded EXL3 (`lm_head_trellis`) `ParallelLMHead`.
- **EXL3 procedural trellis:** 11 kernel and schema rates / 27 specs (`K1`..`K8` with `mul1`/`mcg`/`3inst`, plus fractional `K1.5`, `K2.5`, `K3.5` with `mul1`). Loads `quant_method="ora"`, `quant_method="humming"` (including ModelOpt configs carrying Humming EXL3 metadata alongside recognized GGUF layers), and native ExLlamaV3 safetensors checkpoints (`quant_method="exl3"` with `.trellis`/`.suh`/`.svh` and `.mul1`/`.mcg` markers using HF/vLLM-mapped tensor names) for dense linears, untied `ParallelLMHead` (including 128-row-padded `lm_head_trellis` across TP ranks), and MoE experts. Exact-wire EXL3 requires local `K % 256 == 0` and local `N % 128 == 0` after tensor-parallel partitioning (quantized EXL3 token embeddings, quantized MLA `kv_b_proj`, Mistral 5 consolidated sublayer-indexed expert names, and legacy packed `.su`/`.sv` sign vectors fail closed).
- **MoE:** Uniform and mixed-`(w13, w2)` GGUF and EXL3 experts supporting gated `SiLU` (with optional SwiGLU clamp) and non-gated `CLAMPED_RELU2_NO_MUL` (`TP >= 1`, `EP=DP=PCP=1`, bare stacked 3D ModelOpt tensors supported; serving `CLAMPED_RELU2_NO_MUL` requires a vLLM build exposing `MoEActivation.CLAMPED_RELU2_NO_MUL` and positive `activation_clamped_relu2_limit`), heterogeneous per-expert format buckets (`moe_expert_formats` and gated native EXL3 MoE at `TP >= 1`, `EP=DP=PCP=1`, with single-launch multi-rate EXL3 kernels), and full or budgeted partial host RAM offloading via UVA (`--moe-vram-gb auto|<GiB>` or `--offload-experts`).
- **Direct `.gguf` architectures:** `llama`, `qwen2`, `qwen3`, `qwen3moe`, `muse-glimmer`, `nemochonk` (Mistral 5, including native `params.json` config directories and standalone or embedded MTP `.gguf` drafts; requires a vLLM build exposing `Mistral5ForCausalLM` on SM89/SM90/SM120/SM121 GPUs, using the SM89 Triton DSA MQA-logits compatibility shim in `ora_vllm/plugin/compat/sm89_dsa.py` on Ada Lovelace — base serving verified on a 24 GB RTX 4090 with `--moe-vram-gb 13 --host-embedding` up to 8,192 context; SM80/SM86 and SM10x/SM11x are unsupported), and `deepseek41` (DeepSeek-V4.1, including chunked GPU streaming conversion of `per_layer_token_embd.weight` Engram GGUF tables into host `fp8`/`mxfp4` + `ue8m0` storage; pass `--no-enable-extensible-kv-cache` on vLLM 0.36+, added automatically by `ora-vllm serve`).
- **Speculative decoding (MTP and drafters):** Supports quantized MTP/drafter checkpoints across stock vLLM architectures whose draft construction propagates Ora's quantization config — including embedded quantized MTP, standalone raw `.gguf` or packed MTP drafts (all four raw/packed target+draft combinations via `ora-vllm serve` with `--speculative-config`), standalone quantized safetensors MTP on stock vLLM architectures calling `get_draft_quant_config()` (`Mistral5MTP`, `Qwen4ExpMTP`, `NemotronH`, `NemotronShortcut`, `BailingV3`, `Step3p5`, `Gemma4`), and separate non-GGUF drafters such as DFlash-2. When `--moe-vram-gb` is set, target and draft share one combined per-GPU MoE cap with draft-first reservation so sequential MTP layers stay GPU-resident while target overflow spills to THP UVA.
- **GPU architectures:** SM80, SM86, SM89, SM90, SM120, and SM121 (SM10x/SM11x and `VLLM_BATCH_INVARIANT=1` are not yet supported on dense or MoE exact-wire routes).
- **Vendor ModelOpt passthrough:** Pure NVIDIA ModelOpt `FP8`, `NVFP4`, and `MIXED_PRECISION` checkpoints pass through unchanged to stock vLLM.

## Configuration

Prefer `ora-vllm serve` CLI flags over environment variables. Explicit CLI flags override inherited `ORA_*` environment variables, which override defaults. Switches marked **Graph key** automatically key vLLM's `torch.compile` cache (`additional_config["ora_param_set"]`, together with `ora_vllm.__version__`), except when `compilation_config.cache_dir` is manually pinned or `compile_mm_encoder=True` is set while all graph-key switches stay at defaults.

| Switch | `ora-vllm serve` flag | Default | Graph key | Description |
| :--- | :--- | :--- | :--- | :--- |
| `ORA_PREFILL_MODE` | `--gguf-prefill-mode` | `bf16` | Yes | Dense GGUF large-M prefill numerics (`bf16`, `int8`, or `auto`). |
| `ORA_EXL3_PREFILL_MODE` | `--exl3-prefill-mode` | `fp32_accum` | Yes | Dense EXL3 prefill accumulator (`fp32_accum`, `fp16_accum`, or `auto`). |
| `ORA_HOST_EMBEDDING` | `--host-embedding` / `--no-host-embedding` | `0` | Yes | Pin untied `embed_tokens` in host RAM via UVA (0 B weight VRAM when direct UVA succeeds; falls back to GPU otherwise). |
| `ORA_MOE_VRAM_GB` | `--moe-vram-gb` | unset | No | Per-rank combined VRAM budget (`auto` or GiB float) for routed MoE experts (reserves speculative draft MoE first) with THP UVA overflow. |
| `ORA_MOE_OFFLOAD` | `--offload-experts` | `0` | No | Pin all routed MoE expert wires in host RAM via UVA (keeps explicit hot experts on GPU; overridden by `ORA_MOE_VRAM_GB`). |
| `ORA_MOE_HOT_EXPERTS` | `--moe-hot-experts` | unset | No | Path to a JSON hot-expert profile prioritizing GPU-resident experts. |
| `ORA_TUNING_FILE` | `--tuning-file` | unset | No | Path to an `ora-vllm tune` JSON artifact (raises if missing). |
| `ORA_TUNING_USER_CACHE` | — | `1` | No | Auto-load and write per-GPU tuning cache under `~/.cache/ora-vllm/tuning/`. |
| `ORA_CACHE_DIR` | — | unset | No | Override root cache directory for compiled launcher, tuning, and packed GGUF artifacts. |
| `ORA_GGUF_ENGRAM_PATH` | `--engram-path` | unset | No | Standalone GGUF Engram table path (auto-discovered next to shards when unset). |
| `ORA_ENGRAM_QUANT` | `--engram-quant` | `auto` | Yes | Host Engram table quantization (`auto`, `fp8`, or `mxfp4`). |

See [docs/environment-variables.md](https://github.com/OraLLMCompress/ora-vllm/blob/main/docs/environment-variables.md) for direct-GGUF transport variables, packing overrides, and internal diagnostic switches.

## License

Apache-2.0. See [LICENSE](https://github.com/OraLLMCompress/ora-vllm/blob/main/LICENSE) and [NOTICE](https://github.com/OraLLMCompress/ora-vllm/blob/main/NOTICE) for third-party attributions (`vllm-project/humming`, `vllm-project/vllm`, `ggml-org/llama.cpp`, `gguf-py`, and `turboderp-org/exllamav3`).
