# Qwen3.8-Flash-Next on 4× RTX 5090 with vLLM

Serving Qwen3.8-Flash-Next (NVFP4 checkpoint) on four consumer RTX 5090s over plain PCIe, at the full 524K context, with vision, tool calling and MTP speculative decoding. This setup has served one long-context agent every day since late October 2026.

| Same probe script | Nov 21 | Dec 23 (published build) |
|---|---|---|
| Single stream | 379 tok/s | **590 tok/s** |
| 8 concurrent | 1,375 tok/s | **2,254 tok/s** |
| Cold 60K-token prompt, time to first token | 4.65 s | **3.79 s** |
| Decode step, 24 agent-shaped calls | 6.05 ms (Dec 4) | **4.47 ms** |

Quality gate on the published build: GSM8K 96.8, BFCL 94.0 / 96.0, IFEval 85.77, needle 9/9 at 32K, 128K and 460K. Rebuilt from this repo on Dec 24 with fresh caches: 591 tok/s. Every number with its method and raw rows: [`llm-inference-bench/pc2/prod-2026-12-24`](https://github.com/Harry-2546/llm-inference-bench/tree/master/pc2/prod-2026-12-24).

## Run it

```bash
git clone https://github.com/Harry-2546/qwen3.8-flash-next-rtx5090-vllm
cd qwen3.8-flash-next-rtx5090-vllm
./build_patches.sh ~/qwen-patches patches/2026-12-23     # 73 files from the unmodified image, no GPU needed
PATCH_DIR=~/qwen-patches MODEL=<model dir> ./serve.sh
```

Needs docker, about 125 GiB of host RAM (pinned n-gram embedding plus a 56 GB CPU KV tier) and the NVFP4 checkpoint with the BF16 vision tower swapped in.

## How it works

- **Engine:** upstream vLLM nightly `c389fd6fa` as an unmodified image, with 73 patched or added files mounted read-only. Every change is a file you can diff, and upgrading is a three-way merge.
- **Layout:** pure TP4, FlashInfer b12x MoE kernels, FlashInfer PCIe-IPC all-reduce, a CPU KV tier, MTP with 3 drafts, YaRN ×2.
- **Patches:** [`patches/2026-12-23`](patches/2026-12-23): five diffs against the image (other people's open PRs we backported, our fixes, collectives, kernels, model and speculative decoding), our new modules, and `SHA256SUMS` to check the build.
- **Flags:** [`RECIPE.md`](RECIPE.md) gives the reason for every vLLM flag, with the measurement where we made one.

## Upstream work from this setup

| PR | What | Result |
|---|---|---|
| [flashinfer#10148](https://github.com/flashinfer-ai/flashinfer/pull/10148) | Run the W4A16 NVFP4 MoE unpadded (intermediate 160, not 192) | Decode +5.1% single, +8.1% 8-way, 4 GB more free per GPU |
| [flashinfer#10147](https://github.com/flashinfer-ai/flashinfer/pull/10147) | Keep the activation smem swizzle inside one row for tile_k = 32 | Fixes silent prefill corruption (NLL 1.53 → 1.42) |
| [llama.cpp#35147](https://github.com/ggml-org/llama.cpp/pull/35147) | Avoid Vulkan device loss on RTX 5090 with BF16 models. The cause is an NVIDIA driver bug we [reported](https://forums.developer.nvidia.com/t/vulkan-621-47-device-lost-local-memory-backing-size-wraps-at-32-bits-above-16448-bytes-thread/393078) | 15 of 16 runs crashed, now 0 |
| [vllm#70698](https://github.com/vllm-project/vllm/pull/70698) | Allow `expandable_segments` with `SimpleCPUOffloadConnector` | Fixes a prefill OOM caused by allocator fragmentation |
| [vllm#70703](https://github.com/vllm-project/vllm/pull/70703) | Keep FlashInfer's context-parallel prefill route for GDN | Concurrent cold prefills 3.8% faster |
| [vllm#74668](https://github.com/vllm-project/vllm/pull/74668) | Per-layer `--linear-backend` patterns (replaces our #70709) | Fixes the FP8 draft `lm_head` failure, issue #70671 |
| [vllm#70616](https://github.com/vllm-project/vllm/pull/70616) | Per-layer fallback when a forced `--linear-backend` cannot run an NVFP4 shape | The vision tower no longer stops startup |
| [vllm#70617](https://github.com/vllm-project/vllm/pull/70617) | Warn when a top-level `hf_overrides` key only exists in `text_config` | Catches a silently ignored YaRN override |
| [vllm#70613](https://github.com/vllm-project/vllm/pull/70613) | Name the layer in the NVFP4 alignment error, issue #70607 | |
| [vllm#72364](https://github.com/vllm-project/vllm/pull/72364) (co-author, merged) | DFlash/DSpark speculative decoding: feed the drafter the hyper-connection mean it was trained on | Acceptance length 2.76 → 3.45 |
| [vllm#75337](https://github.com/vllm-project/vllm/pull/75337) (closed) | Workaround for wrong tokens under MTP | The cause was one defective SM on one card, not SM120. Card replaced |

## Read more

- [`RECIPE.md`](RECIPE.md): every flag and patch, and why.
- [`JOURNEY.md`](JOURNEY.md): dated timeline from a community image to upstream vLLM, with what we tried and dropped.
- [`LESSONS.md`](LESSONS.md): the problems that cost us the most time, each with symptom, cause, fix and how to check for it.
- [`CLOCKS.md`](CLOCKS.md): keeping four GPUs at matched clocks, since every TP step waits for the slowest card.
- [`DETAILS.md`](DETAILS.md): the full previous page (12-08 config speeds, what changed since 12-08, how we measured).
- [`llm-inference-bench`](https://github.com/Harry-2546/llm-inference-bench): raw measurements and benchmark scripts.

## License

MIT for the text and scripts in this repository.
