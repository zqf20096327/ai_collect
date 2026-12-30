![STRATA-RELIC](assets/banner_strata_relic.png)

# strata-relic: Qwen4-35B-A3B on a 12 GB RTX 3060

A custom CUDA fork of [Strata](https://github.com/Niko1221/Strata) built to run Qwen4-35B-A3B at high throughput across GPU VRAM, system RAM, and a regular SATA SSD (Windows prebuilt ZIP + Linux source build). Includes the source patch, auto-adaptive and reference launch configs, and verified benchmark receipts.

## Quick Start

### Windows Portable ZIP (WebUI + OpenAI / Anthropic Server)

1. Extract `strata-relic-v0.2.0-windows-x64-cuda13.zip` from [GitHub Releases v0.2.0](https://github.com/KyokoTanaami/strata-relic/releases/tag/v0.2.0) to a writable folder. Requires an AVX2 CPU and a current NVIDIA driver with CUDA 13 support (RTX 20, 30, 40, and 50 series, SM 75 through 120 + PTX). Python 3.12, cuBLAS, and Strata's WebUI/API server are all bundled in the ZIP (no Python, VS, or CUDA Toolkit needed).
2. Run `launch.cmd`. Pick **1** for a local Qwen4-35B-A3B GGUF + Engram (+ optional DFlash2 pack), **2** to auto-download ISTA-DASLab IQ3_XXS + Unsloth Q5_1 + Universal DFlash2 Stage 1 with SHA-256 verification (needs 48 GB free), or **3** for Qwen3.6-35B-A3B / other Strata v0.2.37 GGUFs (only Qwen4-35B-A3B was benchmarked; other quants/models are best-effort).
3. Press Enter for defaults (32K context, `q4_0` KV, port `8080`, or choose 128K-512K context / `int8` KV for 16 GB+ cards). Your browser opens automatically when the model is ready (keep the console open; press Ctrl+C to stop). Tokenizer and chat template load directly from the local GGUF.

| Client | Default local address |
|---|---|
| Browser WebUI (with ARIA / screen-reader support) | `http://127.0.0.1:8080/` |
| OpenAI-compatible API (Open WebUI, Hermes Agent, SillyTavern, Cline, etc.) | `http://127.0.0.1:8080/v1` |
| Anthropic Messages API (Claude Code, etc.) | `http://127.0.0.1:8080/v1/messages` |

Binds locally to `127.0.0.1` (`GET /v1/models` returns the model ID). For raw stdin/stdout token-ID benchmarking use `launch.cmd --raw`, or add `--check` to dry-run menu paths offline.

`strata-relic-v0.2.0-windows-x64-cuda13.zip` SHA-256: `2256deec79650d6e69ea16623f128e2d0490c65ba9beee8ec235e3c2baf8283f`

### Linux (Build from Source)

The patch compiles and runs on Linux as well using the 1-line GCC template fix contributed by [muazkadan](https://github.com/muazkadan). See [patches/LINUX.md](patches/LINUX.md), [patches/linux-gcc-build-fix.patch](patches/linux-gcc-build-fix.patch), and independent Linux RTX 3060 (16 GB RAM) results vs Strata `v0.2.44` in [benchmarks/linux_rtx3060/SUMMARY.md](benchmarks/linux_rtx3060/SUMMARY.md).

**Exact math.** Built with MSVC `/fp:precise`, zero `/fp:fast` flags, and **0** CUDA `--use_fast_math` flags (0/96 CUDA commands in the multi-arch Windows release build; 0/68 in the RTX 3060 benchmark build, vs 18 in stock `v0.2.37`). The test profiles set `STRATA_EXACT=1`, `STRATA_Q8_TC_EXACT_V2=2`, and `STRATA_RTX30_Q4_EXACT=1`, and the AVX2 `IQ3_S` kernel preserves exact block accumulation order (**32,768/32,768** randomized dot products matched upstream bit for bit).

## Results

The [current patch on `v0.2.37`](patches/PATCH_NOTES.md#verification) (engine `0.1.89`, 37 files, 0/68 `--use_fast_math` CUDA units) measured **160.83 tok/s pooled**, **134.55 tok/s excluding copy**, and **388.44 tok/s on copy** (56.26 ms/step) across 7,168 scored tokens on the RTX 3060 using Dari BF16 at 0.45. That is **+57.2%** over stock `v0.2.37` + RadixArk (`102.34`), **+40.4%** over matched-config stock `v0.2.37` + Dari (`114.59`), and **+1.82%** faster than the earlier `0.1.83` development build (`157.96 tok/s`).

The Custom Engine vs Stock Strata row and chart below use the `160.83 tok/s` `v0.2.37` patch; the public `llm-bench.io` entry, HumanEval suite, 512K recall ladder, and 100% SATA SSD comparison were measured on the earlier `157.96 tok/s` development build.

| Benchmark | Measured Result |
|---|---|
| [llm-bench.io (#1 on RTX 3060)](https://llm-bench.io/benchmarks/cmy4hgxmu024l01mmwze6p1f9) | [137.1 tok/s overall, 154.9 coding](benchmarks/llm_bench_wr.txt) (xhigh thinking, 992.7 prefill, 0.59s TTFT, 86.6/100 quality) |
| [Custom Engine vs Stock Strata](benchmarks/stock_vs_custom/SUMMARY.md) | **+57.2%** pooled vs default stock + RadixArk (160.8 vs 102.3), **+40.4%** vs matched-config stock + Dari (160.8 vs 114.6), **+13.5%** no-draft on code/prose/research |
| [Non-thinking HumanEval & Prose](benchmarks/showdown_humaneval/showdown-vs-qwen4fast-betelgeuse.md) | **336.9 tok/s** mean (466.4 peak, 2,378 prefill, 146/164 = 89.0% pass@1), **353.5 tok/s** Prose 1024, **357.3 tok/s** at 8K |
| [Filled Long-Context Recall](benchmarks/long_context_512k/SUMMARY.md) | **78.4 tok/s** at 511,995 real tokens (1,404 prefill), **6/6** exact passcodes across 128K, 256K, and 512K |
| [100% SATA SSD Engram](#near-lossless-throughput-with-100-sata-ssd-engram) | **96.0%** overall speed (151.6 vs 158.0) and **97.6%** on code/prose/research with **0 GiB** Engram in RAM (5.37 GiB freed) |
| [Universal DFlash2 Drafter](https://huggingface.co/KyokoTanaami/Universal-Qwen4-35B-A3B-DFlash2) | Trained in 43 min (**$2.89**) on 1x H100. Stage 1 beats Dari AI across **6/6 domains** on live FP8 acceptance (+10.4% T=1, +12.4% T=0) |

![Throughput for five engine and drafter combinations](assets/02_stock_vs_custom.png)

## Three-way RTX 3060 comparison

I ran 16 prompts per configuration in one Windows session with a 32K context, the same SC117 GSQ-RCO IQ3_XXS trunk, direct SATA Q5_1 Engram, Dari BF16 at 0.45 and zero prompt reuse. The first three rows keep all Engram heads on the SSD. The last row shows the separate six-head profile. Rates are tokens per second.

| Engine | RAM heads | Scored tokens | Pooled | Excluding copy | Code | Prose | Research | Copy | Prefill |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Strata v0.2.44 (0.1.94) | 0 | 7,168 | 117.29 | 107.71 | 110.89 | 98.11 | 115.72 | 159.98 | 1152.44 |
| Tundra v0.1.0 | 0 | 7,044 | 119.79 | 109.30 | 125.75 | 97.18 | 107.70 | 166.71 | 1055.03 |
| strata-relic (0.1.89), SSD only | 0 | 7,164 | 158.01 | 130.76 | 150.54 | 119.15 | 126.44 | 420.93 | 1171.51 |
| strata-relic (0.1.89), tuned | 6 | 7,098 | 163.37 | 135.35 | 158.68 | 121.70 | 130.22 | 422.23 | 1226.27 |

With zero RAM heads (100% SATA SSD Engram), `strata-relic` measured **+31.9%** pooled over Tundra `v0.1.0` and **+34.7%** over Strata `v0.2.44` (**+36.4%** and **+39.3%** with auto RAM heads). Tundra's fastest alternate profile reached `123.07 tok/s` at a 4K context with INT8 KV, and both Tundra (`65.78 tok/s`) and Relic (`78.4 tok/s`) passed the 512K real filled context check (`2/2` passcodes). On the fixed-length 15/16 cross-check (`6,656` identical tokens per engine), the ranking stays identical: `168.73` (Relic auto) / `163.15` (Relic SSD-only) vs `121.79` (Tundra) vs `119.25` (Strata `v0.2.44`).

![RTX 3060 throughput, alternate drafter and long-context results](assets/06_3way_showdown_3060.png)

[Method and fixed-length comparison](benchmarks/tundra_vs_strata0244_vs_relic/SUMMARY.md) | [All attempts](benchmarks/tundra_vs_strata0244_vs_relic/metrics.csv) | [Per-request receipts](benchmarks/tundra_vs_strata0244_vs_relic/comparison.json)

## How it works

Each generated token needs a small part of a much larger model. Strata already places experts according to available VRAM. The patch reduces the work needed when an expert, an Engram row, or a speculative token is missing. The tables below highlight the core files under `engine/`; see the [full 37-file patch and 56-file source comparison](patches/PATCH_NOTES.md#source-coverage) for every modified file.

### Moving data between SSD, RAM and VRAM

| File | What changes |
| --- | --- |
| `include/strata/ngram/ple_reader.hpp` | Defines when a caller can reuse a read buffer. A ticket can finish normally or be retired if the verifier took another path. |
| `src/ngram/ple_reader.cpp` | Serves resident rows from an immutable range that can wrap around the table. Unsubmitted reads can be dropped. In-flight reads keep their own aligned storage until completion, with the old destination detached. |
| `include/strata/kernels/ngram.hpp` | Exposes whole-head loading and reports how many heads actually fit. |
| `src/kernels/ngram.cpp` | Loads trigram heads first, reuses matching prefetches and submits all missing rows before waiting. A failed automatic preload leaves the direct reader available. |
| `src/prefill/prefill.cpp` | Fused routing can bypass the CPU router. When a prompt callback needs expert IDs, each layer copies them asynchronously into its own slice of pinned memory. The callback reads the IDs after the stream catches up. |
| `src/program/generate.cpp` | Connects the RAM budget, verifier read-ahead, expert mirror and copy policy to the serving loop. |

**Expert transfers.** The server can keep RAM copies of experts that are likely to leave VRAM. A completed copy saves a synchronous PCIe transfer when the expert moves back to the CPU. The Windows test profiles budget up to 1 GiB for exchange and shadow buffers, subject to available RAM and commit. A smaller cache is available if rolling transfers are disabled.

### Drafting and verification

DFlash2 proposes tokens in blocks. Two BF16 tables score candidate transitions. Indexing the smaller draft vocabulary lets common lookups stay on the GPU while preserving the complete tables for other token IDs. On eligible GPUs the drafter reads its Q6_K weights from the target head. A separate index adds up to 1,024 recent tokens to the fixed draft vocabulary. In the test profile, greedy requests use linear draft proposals. Eligible sampled requests compare prefixes up to eight rows and choose a width using measured step times.

| File | What changes |
| --- | --- |
| `include/strata/core/dflash2.hpp` | Gives the loaded drafter ownership of both tables. Per-request clones borrow the same descriptors. |
| `src/core/dflash2.cpp` | Builds the token index and compact device tables, keeping the full BF16 rows in mapped host memory. It retains the standard loader for other formats or unavailable mapping. |
| `include/strata/kernels/dflash2.hpp` | Defines `Df2Book` and a shared row lookup that falls back to the original token index for a miss. |
| `src/kernels/cuda/dflash2.cu` | Uses that lookup for predecessor and successor scores during candidate selection. |
| `include/strata/kernels/tree_verify_kernels.hpp` | Passes the same table descriptions into the tree verification interface. |
| `src/kernels/cuda/tree_verify_kernels.cu` | Resolves tree candidates through the same row lookup as ordinary drafting. |

**Copying a passage.** A suffix match finds a continuation already present in the text. On the first eligible match, DFlash2 must agree on one or two leading tokens. The verifier reads the suffix buffer immediately, starting with at most 16 positions. Full acceptance allows subsequent windows of up to 64 positions without another draft pass. The target model still verifies each window. Partial acceptance or a lost match brings the drafter back. The wide verifier writes resident expert results directly to their destination while the CPU handles misses. It waits for the missing rows before combining the results.

### CPU and GPU arithmetic

| File | What changes |
| --- | --- |
| `src/quant/x86/iq3_s_avx2.inl` | Reconstructs the high bits, signs and scales of IQ3_S weights in AVX2 lanes. It keeps the original per-block fused multiply-add order. |
| `src/quant/x86/x86_dots.inc` | Sends the standalone IQ3_S dot product through that shared implementation. |
| `src/kernels/cpu/iq_avx2.cpp` | Uses the same unpacker when several CPU expert rows share an activation. |
| `src/kernels/cpu/iq_avx2_rows.inl` | Specializes the IQ3_S single-row path and retains the existing final horizontal sum. |
| `src/kernels/cuda/fused_gr.cu` | For eligible hyper-connection down projections, a warp processes two rows and shares staged FP32 activations across two or three tokens. Paired Q8 reads preserve the reduction order. |
| `src/kernels/cuda/native_mmvq.cu` | Uses aligned eight-byte loads for eligible two- and three-column Q8_0 matrix-vector products, retaining the signed integer dot products and scale order. |

The new Ampere paths check compute capability, tensor shape and alignment before dispatch. Other devices retain upstream alternatives. The [source comparison](patches/PATCH_NOTES.md#source-coverage) covers all 56 development files and identifies the pieces already present in the target engine.

## Windows on the primary display GPU

On my Windows 11 PC, Desktop Window Manager, the browser and the model share one card. A headless Linux worker can avoid that display load. Under WDDM the [local memory budget](https://learn.microsoft.com/en-us/windows/win32/api/dxgi1_4/ns-dxgi1_4-dxgi_query_video_memory_info) can change while a process runs. When allocations leave VRAM, fetching data across PCIe can slow decoding even when CUDA reports no allocation error. I check the budget during graph preparation as well as generation and record demotions and evictions.

**Host memory has two limits.** Free physical pages show what can stay resident. Available commit shows how much more backed memory the process can request. Windows reports both through [MEMORYSTATUSEX](https://learn.microsoft.com/en-us/windows/win32/api/sysinfoapi/ns-sysinfoapi-memorystatusex). `ullAvailPageFile` measures commit headroom, despite its name. After graph capture, `--ple-ram-heads auto` uses `min(ullAvailPhys, ullAvailPageFile)`, sets aside 3.5 GiB for growth and rounds down to complete heads.

[VirtualLock](https://learn.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-virtuallock) also depends on the process working set. The loader checks the locked byte count before exposing the resident rows. CUDA-pinned transfer buffers need their own allocation. Linux has separate [memory locking limits](https://man7.org/linux/man-pages/man2/mlock.2.html) and [overcommit policies](https://docs.kernel.org/mm/overcommit-accounting.html).

**Disk reads can overlap.** Strata's Windows backend combines [`FILE_FLAG_NO_BUFFERING`](https://learn.microsoft.com/en-us/windows/win32/fileio/file-buffering) with `FILE_FLAG_OVERLAPPED`. It issues aligned reads and collects batches of completions with [`GetQueuedCompletionStatusEx`](https://learn.microsoft.com/en-us/windows/win32/api/ioapiset/nf-ioapiset-getqueuedcompletionstatusex). The patch uses this backend to overlap independent requests and reuse rows already in flight.

## Verified fixes and edge cases

- **Buffer reuse after a discarded read.** The direct SSD reader detaches discarded destinations under the completion lock. Verified across 48,000 rows with sentinel overwrites with the I/O thread both on and off.
- **Free RAM vs usable commit on Windows.** `--ple-ram-heads auto` checks both `ullAvailPhys` and `ullAvailPageFile` and verifies the full `VirtualLock` byte count before exposing resident heads.
- **Zero redundant drafts during copy streaks.** Once DFlash2 confirms a suffix match, the server checks the verifier verdict before deferring the next draft pass, allowing full copy windows up to 64 tokens without redundant draft calls while falling back cleanly on partial acceptance, lost matches, graph limits, or context boundaries.

## RTX 3060 test settings

The [32K profile](configs/rtx3060-12gb-best.json) uses a **480 MiB** VRAM reserve, 16K resident Q4_0 KV, 2,048-token prefill chunks, and automatic expert and RAM-head counts (allocating **6,749 GPU expert slots** and **7 RAM heads** on my RTX 3060 12 GB + Ryzen 5 3600 + 24 GB DDR4 + SATA SSD). For other NVIDIA GPUs, start with the [automatic profile](configs/auto-any-gpu.json).

## Near-lossless throughput with 100% SATA SSD Engram

Running all 16 heads of the 15.36 GB Q5_1 Engram lookup table straight off a regular **SATA SSD** (`0 GiB` of Engram pinned in RAM) retains **96.0% overall speed** (`151.60` vs `157.96 tok/s`) and **97.6% on code, prose, and research** (`122.56` vs `125.53 tok/s`) while freeing **5.37 GiB** (`5,760,142,464` bytes) of system RAM. The same async direct I/O path works on NVMe SSDs too.

![GPU, RAM and SATA placement with and without resident table heads](assets/03_memory_tiers_sata.png)

## Quantization choice

I chose the trunk and lookup table separately using two published evaluations.
- **Model weights (`GSQ-RCO IQ3_XXS`, 14.03 GB).** In [ISTA-DASLab's](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) 5-task xhigh evaluation (with BF16 Engram), `IQ3_XXS` averages **76.08** vs **75.91** for full 69 GB BF16 (**100.2%** within noise, 4.9x smaller). Local runs used the [SC117 abliterated variant](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-Strata), which modifies only 78 tensors.
- **Engram table (`Q5_1`, 15.36 GB).** In [Unsloth's](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/blob/main/engram/README.md) 11-dataset evaluation, `Q5_1` cuts the 40.96 GB BF16 table by **62.5%** for only **+0.0006** mean KLD (`0.0352 -> 0.0358`), whereas dropping to 4-bit (`IQ4_NL`) doubles relative RMSE. Together, my setup scored **86.6/100** on `llm-bench.io`.

![Published trunk and Engram quantization comparisons](assets/01_quantization_choice.png)

## Real filled 512K context

Each tier (`128K`, `256K`, `512K`) ran in a fresh process with zero cached prompt tokens, zero suffix-copy hits, unique technical text, and two random 12-character passcodes hidden at 25% and 75% depth. All 6 passcodes were recovered verbatim, decoding at **78.4 tok/s** (`1,404 tok/s` prefill) at `511,995` real tokens (`11.52 GiB` VRAM, `20.75 GiB` RAM). Beyond `512K`, `768K` and `1M` exceeded the 24 GB system RAM limit of this test PC.

![Fresh input lengths, retrieval results and decode rates](assets/04_context_512k_ladder.png)

## Universal DFlash2 drafter & hybrid CPU offload

In the [6-seed local shootout](benchmarks/drafter_screen/SUMMARY.md) on the RTX 3060 + Ryzen 5 3600, Stage 2 accepted **+12.4% more drafts/step** and won 4/6 seeds, but offering 20.3% more candidates added **+1.43 ms/step** (`17.60 -> 19.03 ms/step`) on this hybrid CPU-offload system (`125.00` vs `126.51 tok/s`). On full-VRAM GPUs (3090/4090/5090/H100) where checking costs under 1%, the projected gain is **~7% to 12%** (untested locally as I only own a 12 GB RTX 3060). Both Stage 1 and Stage 2 weights are open-source under Apache-2.0 on [Hugging Face](https://huggingface.co/KyokoTanaami/Universal-Qwen4-35B-A3B-DFlash2).

![FP8 acceptance by domain, training cost and local CPU-offload measurements](assets/05_dflash2_289_eval.png)

## Reproducing the build and runs

See [patches/PATCH_NOTES.md](patches/PATCH_NOTES.md) for full build and launch commands. [muazkadan](https://github.com/muazkadan) contributed the [Linux build instructions](patches/LINUX.md), [GCC fix](patches/linux-gcc-build-fix.patch) and [Linux RTX 3060 results](benchmarks/linux_rtx3060/SUMMARY.md). All file hashes are listed in [SHA256SUMS.txt](SHA256SUMS.txt).

## References and research papers

- **GSQ** (ISTA-DASLab). Alireza Dadgarnia, Soroush Tabesh, Mahdi Nikdan, Michael Helcig, Eldar Kurtic, Maximilian Kleinegger and Dan Alistarh. [GSQ: Highly-Accurate Low-Precision Scalar Quantization for LLMs via Gumbel-Softmax Sampling](https://arxiv.org/abs/2604.18556).
- **RCO**. Michael Helcig and Dan Alistarh. [Model Compression with Exact Budget Constraints via Riemannian Manifolds](https://arxiv.org/abs/2605.00649).
- **TVP**. Aaryam Sharma. [TVP: TV is Almost All You Need for Speculative Decoding](https://arxiv.org/abs/2611.00588).
- **D-PAL**. Tianyu Wu, Zhuohan Wang, Jonathan Geuter, Yu Yao, Weifan Jiang, Chengxi Zhang, Ju Li and Minlan Yu. [Beyond the Point Mass: Acceptance-Derived Weights and Distributional Losses for Speculative Decoding](https://arxiv.org/abs/2610.28355).
- **D-REAL**. Meng Wei, Yefei Chen, Antong Li, Yanan Gao, Xingliang Shi, Xin Gao, Zhiling Ye, Yun Yue, Chunxiao Guo and Peng Wei. [D-REAL: Acceptance-Length Optimization with Unbiased Gradients for Speculative Decoding](https://arxiv.org/abs/2611.10432).
- **Selector policy**. Shubhra Pandit. [Add strict DFlash2 selector miss policy, vllm-project/speculators#1217](https://github.com/vllm-project/speculators/pull/1217).

## Support, Hardware & Opportunities

I built `strata-relic` and the `$2.89` Universal DFlash2 drafter solo on a single shared 12 GB RTX 3060 after graduating high school in May. I am actively open to:

- **Hardware / Compute:** Loaned or donated GPUs (16 GB+ VRAM / multi-GPU), RAM, NVMe drives, or cloud GPU credits / research grants to expand cross-GPU testing and run my next project, **CAPRI** (surgical MoE expert transplantation).
- **Opportunities:** ML systems / inference engineering roles, internships, or research collaborations.

Reach out via X DMs at [@KyokoTanaami](https://x.com/KyokoTanaami) or open a GitHub issue.

## Credits & License

Full attribution is listed in [NOTICE.md](NOTICE.md). Released under the [MIT License](LICENSE).
