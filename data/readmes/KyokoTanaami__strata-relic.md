![STRATA-RELIC](assets/banner_strata_relic.png)

# strata-relic: Qwen4-35B-A3B on a 12 GB RTX 3060

Rebased onto **[Strata v0.2.47](https://github.com/Niko1221/Strata/tree/03bfd7fa6b43cb5cde8f060b01ffb526eda0d7b3)** (engine `0.1.99`), `strata-relic` runs Qwen4-35B-A3B across GPU VRAM, system RAM, and an SSD with **zero `--use_fast_math`**, exact FP32 wide hyper-connections (`T=1..64`), and automatic Windows DXGI WDDM budget protection. Built and verified solo on one 12 GB RTX 3060, Ryzen 5 3600, 24 GB DDR4, and a regular SATA SSD.

## Windows quick start (`v0.3.0` portable ZIP)

Download `strata-relic-v0.3.0-windows-x64-cuda13.zip` from [Releases](https://github.com/KyokoTanaami/strata-relic/releases) (SHA-256: `f4be0761c9ee0c1e0958f44c117eb377a12330b10ca9114b836cabaa66009097`).

1. Extract the ZIP to a writable folder. It bundles `strata.exe` (CUDA 13, SM 75 through SM 120 + PTX), cuBLAS, embedded Python 3.12.10, and the updated Strata v0.2.47 WebUI and API server. Requires Windows 10/11 x64, an AVX2 CPU, and a current CUDA 13 NVIDIA driver.
2. Run `launch.cmd`. Pick **[1]** for local Qwen4 GGUF + Engram + optional DFlash2, **[2]** for pinned auto-download (verified SHA-256s, including Universal DFlash2 Stage 1), or **[3]** for best-effort Qwen3.6 / custom native arguments.
3. Press Enter for defaults (`32K` context, `q4_0` KV, port `8080`, `127.0.0.1`). The menu also supports `128K`, `256K`, `512K`, `768K`, and `1M` context (`768K` and `1M` require higher VRAM/RAM than this 24 GB test rig).
4. Open [http://127.0.0.1:8080/](http://127.0.0.1:8080/) for the chat WebUI, `/v1` for OpenAI-compatible clients, `/v1/messages` for Anthropic clients, and `/health` for readiness. Keep the console open and press `Ctrl+C` to stop cleanly.

Working launch settings are saved automatically to `run/last_launch.json` (keep `run/` private). Press **[R]** in the menu to relaunch, or use the CLI shortcuts for desktop shortcuts and Windows startup:

| Command | Behavior |
|---|---|
| `launch.cmd --last` | Relaunch the last saved preset with zero prompts |
| `launch.cmd --config "my preset.json"` | Launch directly from a [saved preset JSON](configs/README.md) |
| `launch.cmd --last --gpu 0,1` | Multi-GPU selection with automatic layer splitting (defaults to GPU 0) |
| `launch.cmd --last --lan` | Bind `0.0.0.0` for LAN access on this launch only |
| `launch.cmd --check` | Inspect the resolved plan offline without loading weights |
| `launch.cmd --raw --check` | Print the native console command without starting HTTP |

> **Security note:** LAN mode exposes an unauthenticated server. Only enable `--lan` or `lan: true` on a trusted local network; `127.0.0.1` remains the default.

## `v0.3.0` Results (RTX 3060 12 GB, 32K context)

Measured on the 16-prompt 32K suite (seed `73140`, SC117 GSQ-RCO `IQ3_XXS`, direct SATA `Q5_1` Engram, `16K` resident `Q4_0` KV, `2,048` prefill, Dari BF16 at `0.45`, zero prompt reuse, locked `6,749` expert slots):

| Build | RAM heads | Pooled | Ex-copy | Code | Prose | Research | Copy | Prefill | Load time |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Stock Strata v0.2.47 (`0.1.99`, 18 fast-math) | 0 | 125.46 | 112.21 | 121.67 | 104.08 | 112.15 | 193.84 | 507.27 | ~130s |
| **strata-relic v0.3.0 (`0.1.99`, 0 fast-math), SSD-only** | **0** | **163.76** | **136.63** | **158.17** | **124.04** | **131.38** | **395.18** | **1,230.73** | **115.2s** |
| strata-relic v0.2.0 (`0.1.89`, 0 fast-math), ABBA | 7 | 162.79 | 135.30 | 155.70 | 121.83 | 132.32 | 412.76 | 1,107.89 | 223.5s |
| **strata-relic v0.3.0 (`0.1.99`, 0 fast-math), ABBA** | **7** | **163.06** | **135.88** | **159.50** | **119.09** | **134.91** | **407.77** | **1,245.60** | **129.5s** |

- **vs Stock Strata `v0.2.47` (matched SSD-only):** **+30.5% pooled**, **+21.8% ex-copy**, **+103.9% Copy**, and **+142.6% prefill** (`2.43x`), with `0/73` `--use_fast_math` vs stock's `18/68`.
- **vs `v0.2.0` (locked ABBA):** **+12.4% faster prefill** (`1,245.6` vs `1,107.9 tok/s`, mean TTFT `300 ms` vs `335 ms`), **1.73x faster cold load** (`129.5s` vs `223.5s`), **3.5x larger WDDM headroom** (`746` vs `201 MiB` min margin), and slightly ahead on pooled (`+0.17%`), ex-copy (`+0.43%`), Code (`+2.44%`), and Research (`+1.96%`). In the live packaged OpenAI SSE streaming check, `v0.3.0` hit **235.1 tok/s** (up from `212.4` on `v0.2.0`).
- **Adaptive-cache repeatability note:** Both `v0.2.0` and `v0.3.0` reproduce `4/4` Mode 1 greedy prompts identically and `5/8` greedy prompts overall with adaptive expert swapping enabled (matching upstream Strata's behavior).

## What's new in `v0.3.0`

- **Strata `v0.2.47` (`0.1.99`) base:** Brings upstream Unsloth Dynamic v3.5 BF16 output-head support, 10x to 25x more accurate fused layer-0 prefill, cold-KV SSD spill, improved multi-GPU splits, updated WebUI/server, and zero background PowerShell spawns.
- **Exact 32-bit tiled wide hyper-connections (`T=1..64`):** Replaces the lossy `Q8_1` wide HC shortcut with a single-load FP32 tiled kernel (`145.8 us` vs `374.8 us` sliced at `T=64`, **-61.1%**), passing `384/384` exact checks across `T=1..64` with **0 startup HC warnings**.
- **Automatic Windows DXGI WDDM budget guard:** Matches the active CUDA GPU by LUID via `IDXGIAdapter3::QueryVideoMemoryInfo` (`min(CUDA free, Budget - CurrentUsage)`), applies desktop DWM headroom only when a display output is attached, falls back cleanly to `cudaMemGetInfo` on VMs/RDP, and compiles completely out on Linux (`0` WDDM demotions/evictions across `21,711` combined live samples).
- **Bit-exact narrow verification & streaming upgrades:** Adds guarded SM 86 paired `Q6_K` head reduction (`#12484`, `-19%` to `-32%` at `T=5..8`), `GDN AB` kburst (`#11831`, `-22%` to `-40%` at `T=4..8`), `Q8_0` few-row projection (`#12482` / `@sudoingX`), grouped prefill gather, and `TCP_NODELAY` SSE token-burst draining (`#10915`).
- **Strict arithmetic preserved:** `0/73` CUDA `--use_fast_math` units, MSVC `/fp:precise`, `32,768/32,768` bit-exact AVX2 `IQ3_S` checks, and `10/10` Linux GCC C++20 syntax checks on modified host units. Binary targets SM 75, 80, 86, 89, 90, 120 + compute_120 PTX + guarded SM 120a.

## Build from source

Apply the [38-file v0.2.47 patch](patches/custom-strata-vs-v0.2.47.patch) from the repository root in a Visual Studio x64 developer shell with CUDA 13, Ninja, CMake, and Git:

```powershell
git clone https://github.com/Niko1221/Strata.git upstream
git -C upstream checkout --detach 03bfd7fa6b43cb5cde8f060b01ffb526eda0d7b3
git -C upstream apply --check --whitespace=error ../patches/custom-strata-vs-v0.2.47.patch
git -C upstream apply --whitespace=error ../patches/custom-strata-vs-v0.2.47.patch
cmake -S upstream/engine -B build -G Ninja -DCMAKE_BUILD_TYPE=Release "-DCMAKE_CUDA_ARCHITECTURES=75-real;80-real;86-real;89-real;90-real;120-real;120-virtual" "-DCMAKE_CXX_FLAGS=/DWIN32 /DWINDOWS /EHsc /fp:precise /bigobj" "-DCMAKE_CUDA_FLAGS=--threads=2 -Xcompiler=/fp:precise -Xcompiler=/bigobj" -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DSTRATA_GEOMETRY=q4_lite -DSTRATA_WINDOW_MAX_T=64 -DSTRATA_ENABLE_CUDA=ON -DSTRATA_BUILD_TESTS=OFF -DSTRATA_PORTABLE=ON -DSTRATA_Q4S=ON -DSTRATA_Q6K_EXPERTS=ON -DSTRATA_NATIVE_EXPERTS=ON -DSTRATA_OWN_CPU_QUANT=ON -DSTRATA_WERROR=OFF
ninja -C build -j3 strata.exe
```

All 10 modified host C++ translation units passed Linux GCC 16.2 C++20 syntax checks (all Windows/DXGI code is guarded under `#ifdef _WIN32`), though a full Linux CUDA link has not been run yet on `v0.3.0`. Earlier Linux build notes and RTX 3060 benchmarks remain in [patches/LINUX.md](patches/LINUX.md) and [benchmarks/linux_rtx3060/SUMMARY.md](benchmarks/linux_rtx3060/SUMMARY.md).

## Earlier measurements

I measured the stock comparison on the [v0.2.37 patch](patches/PATCH_NOTES.md#verification). I used an earlier development engine for the public score, HumanEval, context and SATA results. These figures describe those specific runs.

| Benchmark | Measured Result |
|---|---|
| [llm-bench.io (RTX 3060)](https://llm-bench.io/benchmarks/cmy4hgxmu024l01mmwze6p1f9) | [137.1 tok/s overall, 154.9 coding](benchmarks/llm_bench_wr.txt) (xhigh thinking, 992.7 prefill, 0.59s TTFT, 86.6/100 quality) |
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

## Implementation notes for the earlier engine

I documented the [original source comparison](patches/PATCH_NOTES.md#source-coverage) against v0.2.37. The tables below refer to files under `engine/` in that version.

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

## Windows on the primary display GPU

On my Windows 11 PC, Desktop Window Manager, the browser and the model share one card. A headless Linux worker can avoid that display load. Under WDDM the [local memory budget](https://learn.microsoft.com/en-us/windows/win32/api/dxgi1_4/ns-dxgi1_4-dxgi_query_video_memory_info) can change while a process runs. When allocations leave VRAM, fetching data across PCIe can slow decoding even when CUDA reports no allocation error. I check the budget during graph preparation as well as generation and record demotions and evictions.

**Host memory has two limits.** Free physical pages show what can stay resident. Available commit shows how much more backed memory the process can request. Windows reports both through [MEMORYSTATUSEX](https://learn.microsoft.com/en-us/windows/win32/api/sysinfoapi/ns-sysinfoapi-memorystatusex). `ullAvailPageFile` measures commit headroom, despite its name. After graph capture, `--ple-ram-heads auto` uses `min(ullAvailPhys, ullAvailPageFile)`, sets aside 3.5 GiB for growth and rounds down to complete heads.

[VirtualLock](https://learn.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-virtuallock) also depends on the process working set. The loader checks the locked byte count before exposing the resident rows. CUDA-pinned transfer buffers need their own allocation. Linux has separate [memory locking limits](https://man7.org/linux/man-pages/man2/mlock.2.html) and [overcommit policies](https://docs.kernel.org/mm/overcommit-accounting.html).

**Disk reads can overlap.** Strata's Windows backend combines [`FILE_FLAG_NO_BUFFERING`](https://learn.microsoft.com/en-us/windows/win32/fileio/file-buffering) with `FILE_FLAG_OVERLAPPED`. It issues aligned reads and collects batches of completions with [`GetQueuedCompletionStatusEx`](https://learn.microsoft.com/en-us/windows/win32/api/ioapiset/nf-ioapiset-getqueuedcompletionstatusex). The patch uses this backend to overlap independent requests and reuse rows already in flight.

## Verified fixes and edge cases

- **Buffer reuse after a discarded read.** The direct SSD reader detaches discarded destinations under the completion lock. Verified across 48,000 rows with sentinel overwrites with the I/O thread both on and off.
- **Free RAM vs usable commit on Windows.** `--ple-ram-heads auto` checks both `ullAvailPhys` and `ullAvailPageFile` and verifies the full `VirtualLock` byte count before exposing resident heads.
- **Zero redundant drafts during copy streaks.** Once DFlash2 confirms a suffix match, the server checks the verifier verdict before deferring the next draft pass, allowing full copy windows up to 64 tokens without redundant draft calls while falling back cleanly on partial acceptance, lost matches, graph limits, or context boundaries.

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

In the [6-seed local shootout](benchmarks/drafter_screen/SUMMARY.md) on the RTX 3060 + Ryzen 5 3600, Stage 2 accepted **+12.4% more drafts/step** and won 4/6 seeds, but offering 20.3% more candidates added **+1.43 ms/step** (`17.60 -> 19.03 ms/step`) on this hybrid CPU-offload system (`125.00` vs `126.51 tok/s`). I have not verified the projected 7% to 12% gain on a GPU that holds the full model. Both Stage 1 and Stage 2 weights are open-source under Apache-2.0 on [Hugging Face](https://huggingface.co/KyokoTanaami/Universal-Qwen4-35B-A3B-DFlash2).

![FP8 acceptance by domain, training cost and local CPU-offload measurements](assets/05_dflash2_289_eval.png)

## References

- [GSQ: Highly-Accurate Low-Precision Scalar Quantization for LLMs via Gumbel-Softmax Sampling](https://arxiv.org/abs/2604.18556).
- [Model Compression with Exact Budget Constraints via Riemannian Manifolds](https://arxiv.org/abs/2605.00649).
- [TVP: TV is Almost All You Need for Speculative Decoding](https://arxiv.org/abs/2611.00588).
- [Beyond the Point Mass: Acceptance-Derived Weights and Distributional Losses for Speculative Decoding](https://arxiv.org/abs/2610.28355).
- [D-REAL: Acceptance-Length Optimization with Unbiased Gradients for Speculative Decoding](https://arxiv.org/abs/2611.10432).
- [Add strict DFlash2 selector miss policy, vllm-project/speculators#1217](https://github.com/vllm-project/speculators/pull/1217).

## Support, hardware & opportunities

I am building all of this solo on a single 12 GB RTX 3060 right after graduating high school, and I am actively looking for:
- **Hardware:** Loaned or donated GPUs, CPUs, RAM, or NVMe storage to expand cross-architecture testing (Turing, Ada, Blackwell, multi-GPU).
- **Compute:** GPU credits, sponsorships, or research grants to fund my next research project, **CAPRI** (surgical MoE expert transplantation).
- **Opportunities:** Inference engineering roles, internships, or research collaborations.

Reach out via [X DM (@KyokoTanaami)](https://x.com/KyokoTanaami) or open a GitHub issue.

## Credits and license

Full engineering credits (including upstream Strata and MIT-licensed community PRs) are listed in [ATTRIBUTION.md](ATTRIBUTION.md), with historical notices in [NOTICE.md](NOTICE.md). Released under the [MIT license](LICENSE); see [SHA256SUMS.txt](SHA256SUMS.txt) for repository checksums.
