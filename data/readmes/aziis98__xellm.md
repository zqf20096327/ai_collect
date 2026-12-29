> [!NOTE]
> <img src="docs/logo.svg" alt="Xellm" width="360" align="right">
> I started this project as a personal experiment, I was inspired by [Xenolith](https://github.com/simoneiacomino/xenolith) and wanted to see if I could use it as a base for a custom inference engine specialized for LiquidAI's LFM3 on my Intel Core Ultra 7 255H laptop with an iGPU (Arc 140T). I wanted to see how far I could push this custom C and Intel Level Zero engine, and how far I could push it on my iGPU. This was a reasonable success as we now get from the ~33–40 tokens/sec of llama.cpp to ~80 tokens/sec on LFM3-1.7B, I also wanted to start from a decent small model to iterate faster.
>
> The project has diverged from _Xenolith_ very early on and has now grew beyond LFM3, recently I renamed it from `lfmolith` to `xellm`[^name]. By the way I've been working on this since late October 2026 (so this isn't a weekend hack) and I've continued to polish and improve it since then. Now this supports a variety of models, quantizations and has a nice small integrated harness to safely test out models.
>
> This will mostly be a personal project and testbed for various ideas I want to try, but I welcome contributions and feedback. If you want to contribute, please open an issue or discussion first so we can discuss the changes before you send a PR.

[^name]: This is just random lore, the old name of this project was `lfmolith`, inspired by `xenolith`. I recently changed it to `xellm` to accomodate for the support for more models. This was just the nicest short name I could come up with (as this project will target running models on intel chips). I also like this name as this sounds similar enough to [`xilem`](https://github.com/linebender/xilem), another random project I really liked from a while back (even if sadly _xellm_ isn't written in Rust but I wanted to keep this minimal and all intel libs are C anyway)

**xellm** is a standalone C inference engine for Intel Arc integrated GPUs and AVX2 x86-64 Linux laptops. It loads GGUF models directly using shared CPU + iGPU inference—token generation on the CPU, with prompt processing and vision encoding accelerated on the iGPU via Intel Level Zero.

Tuned for **Intel Core Ultra 7 255H (Arrow Lake-H) + Arc 140T iGPU** (`AVX-VNNI` + Level Zero XMX, with optional native `ngen` kernels on Arc 140T), with automatic fallback to any AVX2 x86-64 CPU (`make GPU=0` for CPU-only builds).

<details>
<summary>How is shared CPU + iGPU inference different from <code>llama.cpp</code> <code>-ngl 0</code> / <code>-ngl 99</code>?</summary>

Using Intel Level Zero USM (`zeMemAllocShared`), `xellm` allocates model weights once in shared memory at a single pointer visible to both CPU and iGPU—no copies or duplicated buffers—and dispatches dynamically per batch size:

| Mode | Weights in memory | Token generation (`n=1`) | Prompt processing (`n>=4`) |
| --- | --- | --- | --- |
| `llama.cpp -ngl 0` | Host CPU RAM | CPU | CPU (or copies weights to GPU via `op_offload` for `n>=32`) |
| `llama.cpp -ngl 99` | GPU device buffers | iGPU (driver/dispatch overhead on `n=1`) | iGPU (Vulkan / SYCL) |
| **`xellm`** | **Single zero-copy USM buffer** | **CPU (`AVX2`/`AVX-VNNI`)** | **iGPU (`Level Zero` XMX / `ngen`, from `n>=4`)** |

</details>

[Quick start](#quick-start) · [Terminal harness](#terminal-chat--harness) · [Benchmarks](#benchmarks) · [Usage & features](#usage--features) · [Supported models](#model-and-hardware-reference) · [CLI reference](docs/CLI.md)

## Quick start

Install build tools, Python 3 (build-time codegen), `readline`, `libpng`, and OpenSSL (for built-in Hugging Face downloads):

```sh
sudo apt install build-essential python3 libreadline-dev libpng-dev libssl-dev ca-certificates      # Debian / Ubuntu
sudo pacman -S --needed base-devel python readline libpng openssl ca-certificates                 # Arch Linux
sudo dnf install gcc make python3 readline-devel libpng-devel openssl-devel ca-certificates       # Fedora
```

Build and link `xellm` into `~/.local/bin`:

```sh
make -j"$(nproc)"
mkdir -p ~/.local/bin && ln -srf ./bin/xellm ~/.local/bin/

xellm doctor
xellm chat
```

Running `xellm chat` with no arguments opens an interactive model picker (downloaded models first; pass `--offline` for cache-only). You can also pass a local `.gguf` path, a Hugging Face repo (`OWNER/REPO[:QUANT]`), or pipe a prompt directly:

```sh
xellm download                                                      # Interactive Hub downloader (q pauses/resumes)
xellm chat LiquidAI/LFM3-1.7B-GGUF:QAD-Q4_0                         # Local path or Hub repo
xellm chat --spec unsloth/gemma-4-12B-it-qat-GGUF                   # Auto-selects matching drafter + n-gram
echo 'Write a haiku about offline AI.' | xellm chat <model> --no-think --temp 0
```

See the [CLI reference](docs/CLI.md#model--hub-resolution) and [download guide](docs/plan/HF_DOWNLOAD_PLAN.md) for Hub overrides (`--hf-draft`, `--hf-mmproj`, `HF_TOKEN`) and cache settings.

## Terminal chat & harness

Chat shows a RAM vs. disk-mmap weight breakdown on load, streams Markdown with collapsible reasoning (`Ctrl+O` cycles `compact` / `standard` / `full`), and reuses prompt prefixes across sessions. Use `/help`, `/undo`, and `/quit` in the REPL; full flags live in [docs/CLI.md](docs/CLI.md).

https://github.com/user-attachments/assets/9b16f610-57aa-4c9e-9d33-543187378d90

<p align="center"><em>Procedurally rendered from a real <code>1.0×</code> PTY session (<code>tools/record_tui.py</code> + <code>tools/render_cast.py</code>) for reproducibility, backed by real <code>Qwen4-35B-A3B</code> (<code>UD-IQ4_XS</code>) with vision, <code>--spec</code> (MTP + n-gram), and workspace tools.</em></p>

### Workspace tools & branching

```sh
xellm chat <model> --tools read,write     # Pending edits require /diff + /approve (or /discard)
xellm chat <model> --tools read,memtree   # Experimental conversation branching (/tree)
```

Read tools let the model search and inspect workspace files; write tools stage edits in a virtual overlay until you approve them, making it safe to test edits even with smaller models.

### Images and OCR

Pass `--with-vision` to download the matching vision projector (or place `mmproj` beside the model). In chat, press **Ctrl+V** or run `/image photo.jpg` to attach an image (`--image-max-size` defaults to `512` in chat, `2048` in OCR).

```sh
xellm chat <model> --with-vision
xellm ocr prithivMLmods/LightOnOCR-3-4B-GGUF --image page.png > page.md
```

An experimental post-processor [`tools/refine_ocr_layout.py`](tools/refine_ocr_layout.py) adjusts OCR bounding boxes without re-running the model[^ocr-spec]: `uv run tools/refine_ocr_layout.py page.png page.md --method layout --output-dir page-refined`.

[^ocr-spec]: A future direction is speculative OCR decoding guided by the `(x, y)` coordinates suggested by the OpenCV layout step.

## Benchmarks

Measured on an Intel Core Ultra 7 255H laptop with Arc 140T iGPU (`xellm` TG at `33f4b57`, `xellm` PP from the latest `ngen`/`q4-pp` sweep, vs `llama.cpp` `15dd330d` Vulkan and SYCL). Each number links to its recorded CSV.

| Model                                       | Output tokens |                                          PP1024 (tok/s) |                                                Standard TG (tok/s) |                                                   With speculation (tok/s) |
| ------------------------------------------- | ------------: | ------------------------------------------------------: | -----------------------------------------------------------------: | -------------------------------------------------------------------------: |
| unsloth/Qwen4-35B-A3B-GGUF:UD-IQ4_XS        |           256 |    [409.22](docs/bench/20261220_2112_pp_xellm_ngen.csv) |  [23.59](docs/bench/20261220_1502_tg256_summary_xellm_33f4b57.csv) |  [24.48 MTP](docs/bench/20261220_1502_tg256_summary_xellm-mtp_33f4b57.csv) |
| prism-ml/Ternary-Bonsai-2.5-27B-GGUF:PTQ1_0 |         1,024 | [242.11](docs/bench/20261225_1306_pp_xellm_bfe38ca.csv) | [12.43](docs/bench/20261220_1502_tg1024_summary_xellm_33f4b57.csv) | [22.89 MTP](docs/bench/20261220_1502_tg1024_summary_xellm-mtp_33f4b57.csv) |
| ggml-org/Inkling-2-Mini-GGUF:IQ4_NL         |           256 | [148.87](docs/bench/20261225_1306_pp_xellm_bfe38ca.csv) |  [19.84](docs/bench/20261225_1306_tg256_summary_xellm_bfe38ca.csv) |                                                                          — |
| LiquidAI/LFM3-1.7B-GGUF:QAD-Q4_0            |         1,024 |  [2,461.77](docs/bench/20261220_2112_pp_xellm_ngen.csv) | [80.40](docs/bench/20261220_1502_tg1024_summary_xellm_33f4b57.csv) |     [task-dependent](docs/bench/20261227_1849_spec_tasks_LFM3-1.7B_Q4_0_906d546.csv) |
| unsloth/gemma-4-12B-it-qat-GGUF:UD-Q4_K_XL  |         1,024 |    [336.08](docs/bench/20261220_2112_pp_xellm_ngen.csv) | [13.43](docs/bench/20261220_1502_tg1024_summary_xellm_33f4b57.csv) | [18.60 MTP](docs/bench/20261220_1502_tg1024_summary_xellm-mtp_33f4b57.csv) |
| unsloth/Qwen3.5-9B-MTP-GGUF:Q4_0            |         1,024 |    [511.28](docs/bench/20261220_2112_pp_xellm_ngen.csv) | [18.29](docs/bench/20261220_1502_tg1024_summary_xellm_33f4b57.csv) | [23.54 MTP](docs/bench/20261220_1502_tg1024_summary_xellm-mtp_33f4b57.csv) |

<details>
<summary><strong>Speed tables vs llama.cpp</strong> (Vulkan & SYCL)</summary>

**Prompt processing at 1,024 tokens** (tok/s, median of three reps[^bonsai]):

| Model          | Weights        |    xellm | llama.cpp Vulkan | llama.cpp SYCL |
| -------------- | -------------- | -------: | ---------------: | -------------: |
| Qwen4-35B-A3B  | UD-IQ4_XS      |   409.22 |            46.49 |         360.31 |
| Bonsai-2.5-27B | PTQ1_0         |   242.11 |            25.52 |         113.69 |
| Inkling-2 Mini | IQ4_NL         |   148.87 |            71.78 |          88.72 |
| LFM3-1.7B      | QAD-Q4_0       | 2,461.77 |         1,232.63 |       1,966.17 |
| Gemma-4-12B    | QAT UD-Q4_K_XL |   336.08 |           173.22 |         319.96 |
| Qwen3.5-9B     | Q4_0           |   511.28 |           320.21 |         484.65 |

**Standard token generation** (tok/s):

| Model          | xellm | llama.cpp Vulkan | llama.cpp SYCL |
| -------------- | ----: | ---------------: | -------------: |
| Qwen4-35B-A3B  | 23.59 |            10.90 |          12.53 |
| Bonsai-2.5-27B | 12.43 |                — |              — |
| Inkling-2 Mini | 19.84 |             9.30 |           6.18 |
| LFM3-1.7B      | 80.40 |            33.16 |          40.12 |
| Gemma-4-12B    | 13.43 |             7.13 |           6.36 |
| Qwen3.5-9B     | 18.29 |            10.37 |          11.22 |

**Speculative token generation** (tok/s):

| Model          |         xellm | llama.cpp Vulkan | llama.cpp SYCL | Method |
| -------------- | ------------: | ---------------: | -------------: | ------ |
| Qwen4-35B-A3B  |         24.48 |                — |              — | MTP    |
| Bonsai-2.5-27B | 22.89[^nextn] |                — |              — | NextN  |
| Inkling-2 Mini |         10.03 |             8.39 |           6.02 | DSpark |
| Gemma-4-12B    |         18.60 |            17.25 |          15.87 | MTP    |
| Qwen3.5-9B     |         23.54 |            17.92 |          19.15 | MTP    |

[^bonsai]: Bonsai-2.5-27B llama.cpp numbers were recorded on the Prism llama.cpp fork (`0d29824ee`).

[^nextn]: Bonsai-2.5-27B uses embedded NextN heads, exposed via `xellm`'s MTP path.

</details>

### Benchmark plots

<details open>
<summary><strong>Qwen4-35B-A3B</strong> · Standard decoding and MTP</summary>

![Qwen4 with and without MTP over 256 tokens](docs/bench/20261220_1502_tg256_compare_xellm-mtp-33f4b57_xellm-33f4b57_llama-vulkan-15dd330d_llama-sycl-15dd330d.png)

![Qwen4 prompt processing throughput across prompt sizes (log scale)](docs/bench/20261220_1502_pp_compare_Qwen4-35B-A3B-UD-IQ4_XS_xellm-33f4b57_llama-vulkan-15dd330d_llama-sycl-15dd330d.png)

</details>

<details>
<summary><strong>Bonsai-2.5-27B</strong> · Standard and embedded NextN</summary>

![Bonsai generation with and without NextN over 1,024 tokens](docs/bench/20261220_1502_tg1024_compare_Bonsai-2.5-27B_xellm-mtp-33f4b57_xellm-33f4b57.png)

![Bonsai prompt processing throughput across prompt sizes (log scale)](docs/bench/20261225_1306_pp_compare_Bonsai-2.5-27B_xellm-bfe38ca_llama-vulkan-15dd330d_llama-sycl-15dd330d.png)

</details>

<details>
<summary><strong>Inkling-2 Mini</strong> · Standard decoding (<code>IQ4_NL</code>)</summary>

![Inkling-2 Mini generation over 256 tokens](docs/bench/20261225_1306_tg256_compare_Inkling-2-Mini-IQ4_NL_xellm-bfe38ca_llama-vulkan-15dd330d_llama-sycl-15dd330d.png)

![Inkling-2 Mini prompt processing throughput across prompt sizes (log scale)](docs/bench/20261225_1306_pp_compare_Inkling-2-Mini-IQ4_NL_xellm-bfe38ca_llama-vulkan-15dd330d_llama-sycl-15dd330d.png)

</details>

<details open>
<summary><strong>LFM3-1.7B</strong> · Standard decoding against llama.cpp Vulkan and SYCL</summary>

![LFM3 generation rates over 1,024 tokens for xellm, Vulkan and SYCL](docs/bench/20261220_1502_tg1024_compare_xellm-33f4b57_llama-vulkan-15dd330d_llama-sycl-15dd330d.png)

![LFM3 prompt processing throughput across prompt sizes (log scale)](docs/bench/20261220_1502_pp_compare_LFM3-1.7B_Q4_0_xellm-33f4b57_llama-vulkan-15dd330d_llama-sycl-15dd330d.png)

<details>
<summary><strong>Speculative decoding by task</strong> (<code>Standard</code> vs <code>n-gram</code> vs <code>DSpark</code> vs <code>n-gram + DSpark</code>, 1,024 tokens)</summary>

DSpark's ~34 ms/round cost needs >2.8 accepted tokens/round to beat standard CPU decode: `n-gram` alone wins on open-ended prose (`89.2` vs `82.1–82.7 tok/s`), while `n-gram + DSpark` reaches `98.7` on code from scratch (+23%), `97.3` on code refactoring (+24%), and `92.6` on structured JSON (+13%) ([summary CSV](docs/bench/20261227_1849_spec_tasks_LFM3-1.7B_Q4_0_906d546.csv), [trace CSV](docs/bench/20261227_1849_spec_tasks_trace_LFM3-1.7B_Q4_0_906d546.csv), `tools/bench_spec_tasks.py`).

![LFM3 speculative decoding over context by task](docs/bench/20261227_1849_spec_tasks_LFM3-1.7B_Q4_0_906d546.png)

</details>

[Prompt processing across KV depths](docs/bench/20261220_1502_pp_compare_xellm-33f4b57_llama-vulkan-15dd330d_llama-sycl-15dd330d_depths.png)

</details>

<details>
<summary><strong>Gemma-4-12B</strong> · Standard and MTP across three backends</summary>

![Gemma-4 generation with and without MTP over 1,024 tokens](docs/bench/20261220_1502_tg1024_compare_gemma-4-12B_QAT_UD-Q4_K_XL_xellm-mtp-33f4b57_xellm-33f4b57_llama-vulkan-mtp-15dd330d_llama-vulkan-15dd330d_llama-sycl-mtp-15dd330d_llama-sycl-15dd330d.png)

![Gemma-4 prompt processing throughput across prompt sizes (log scale)](docs/bench/20261220_1502_pp_compare_gemma-4-12B_QAT_UD-Q4_K_XL_xellm-33f4b57_llama-vulkan-15dd330d_llama-sycl-15dd330d.png)

</details>

<details>
<summary><strong>Qwen3.5-9B</strong> · Standard and MTP across three backends</summary>

![Qwen3.5 generation with and without MTP over 1,024 tokens](docs/bench/20261220_1502_tg1024_compare_xellm-mtp-33f4b57_xellm-33f4b57_llama-vulkan-mtp-15dd330d_llama-vulkan-15dd330d_llama-sycl-mtp-15dd330d_llama-sycl-15dd330d.png)

![Qwen3.5 prompt processing throughput across prompt sizes (log scale)](docs/bench/20261220_1502_pp_compare_Qwen3.5-9B-Q4_0_xellm-33f4b57_llama-vulkan-15dd330d_llama-sycl-15dd330d.png)

</details>

<details>
<summary><strong>Verification, logit parity & benchmarking methodology</strong></summary>

All six models are verified over the same **128 teacher-forced token IDs (`temp=0`)** across `xellm` GPU PP, `xellm` CPU TG, `llama.cpp` SYCL PP, and `llama.cpp` CPU TG via [`tools/verify_logit_matrix.py`](tools/verify_logit_matrix.py) ([full CSV](docs/bench/logit_parity_128.csv), [`--fp16` CSV](docs/bench/logit_parity_128_fp16.csv) within `0–1/128` mismatches on non-Qwen4 models). Cells show **`mean_cos` (`X/128` argmax mismatches)**:

| Model                         | `xellm` GPU PP vs CPU TG | `llama.cpp` SYCL PP vs CPU TG | `xellm` CPU TG vs SYCL PP | `xellm` GPU PP vs SYCL PP |
| ----------------------------- | ------------------------ | ----------------------------- | ------------------------- | ------------------------- |
| Qwen4-35B-A3B (`UD-IQ4_XS`)   | `0.9970` (10/128)        | `0.9946` (11/128)             | `0.9969` (9/128)          | `0.9992` (5/128)          |
| Bonsai-2.5-27B (`PTQ1_0`)     | `1.0000` (2/128)         | `1.0000` (1/128)              | `1.0000` (3/128)          | `1.0000` (1/128)          |
| Inkling-2-Mini (`UD-Q4_K_XL`) | `0.9996` (2/128)         | `0.9995` (2/128)              | `0.9995` (2/128)          | `0.9997` (0/128)          |
| LFM3-1.7B (`QAD-Q4_0`)        | `0.9996` (5/128)         | `0.9996` (6/128)              | `0.9996` (4/128)          | `1.0000` (1/128)          |
| Gemma-4-12B (`UD-Q4_K_XL`)    | `0.9991` (7/128)         | `0.9992` (6/128)              | `0.9991` (6/128)          | `1.0000` (1/128)          |
| Qwen3.5-9B (`Q4_0`)           | `0.9998` (3/128)         | `0.9997` (3/128)              | `0.9998` (4/128)          | `1.0000` (1/128)          |

Benchmarks run sequentially with warm page caches via [`tools/bench_compare.py`](tools/bench_compare.py) (median of 3 reps for `pp`, continuous SSE-streamed throughput for `tg`). Dashed `xellm` PP curves show raw un-capped batch throughput when the solid line holds at the capped peak batch.

</details>

[All plots and CSVs](docs/bench/README.md)

## Usage & features

### Local server

```sh
xellm serve <model> --port 8080
```

Exposes OpenAI-compatible `/v1/models`, `/v1/completions`, and `/v1/chat/completions` with streaming, reasoning output, vision inputs, and prefix caching. Also supports `--unix-socket` and opt-in `X-Xellm-Events` / `/v1/xellm/*` session, telemetry, and mid-turn steering extensions (see [docs/CLI.md](docs/CLI.md#server-options--extensions)).

### Memory and caching

- **Persistent prompt cache:** Enabled by default in `chat` and `serve` (opt-in via `--kv-cache` in `run`) with a persisted **1 GiB** disk budget (`--kv-cache-max 2G`, `xellm cache list|clear`).
- **Residency-aware weight warmup:** Enabled by default on Linux (`--no-mem-watch` or `XELLM_MEM_WATCH=0` to disable). Monitors hot weights via `mincore()` and selectively re-warms only evicted pages when RAM headroom allows (showing a live piece bar in `chat` and `xellm.progress` warmup events in `serve`).
- **TurboQuant (`--kv-tq4`):** Optional lossy 4-bit attention KV compression (FWHT + Lloyd-Max, **~3.9× smaller** KV RAM) for long contexts.

<details>
<summary><strong>Qwen4-35B-A3B long-context decode & KV memory savings (0 → 128K)</strong></summary>

For a 256-dim head (`Qwen4-35B-A3B`, 10 QSA attention layers × 2 KV heads), `--kv-tq4` stores **130 bytes** instead of **512 bytes** (**3.94× smaller**, **74.6% KV RAM saved**) while staying slightly faster than FP16 KV across 0–128K context ([CSV](docs/bench/20261225_1358_qwen4_kv_tq4_depth.csv)):

| Context |   FP16 KV | TQ4 KV (`--kv-tq4`) |  Memory saved |   Decode (FP16 → TQ4) |
| ------: | --------: | ------------------: | ------------: | --------------------: |
|     32K |   640 MiB |           162.5 MiB | **477.5 MiB** | 23.6 → **24.1 tok/s** |
|     64K |  1.25 GiB |             325 MiB |   **955 MiB** | 23.2 → **23.7 tok/s** |
|    128K |  2.50 GiB |             650 MiB |  **1.87 GiB** | 21.7 → **22.9 tok/s** |
|      1M | 20.00 GiB |            5.08 GiB | **14.92 GiB** |                     — |

![Qwen4-35B-A3B long-context decode FP16 KV vs TQ4 KV](docs/bench/20261225_1358_qwen4_kv_tq4_depth.png)

</details>

### Speculative decoding

```sh
xellm chat <model> --ngram                 # Prompt-lookup only (works on any model)
xellm chat <model> --spec --display-spec   # Auto-discover drafter + n-gram, highlight accepted drafts
```

Drafting is opt-in. `--spec` pairs n-gram lookup with the model's drafter (`n-gram → MTP | DSpark`): n-gram runs first because lookup is near-zero cost and proposes longer draft windows on repeated passages (such as code edits or copied structure), falling back to MTP or DSpark whenever no history match exists. See [docs/CLI.md](docs/CLI.md#speculative-decoding) for adaptive window sizing and individual flags.

## Model and hardware reference

### Supported models

| Family                         | Image input                                   | Additional drafter (beyond n-gram)   |
| ------------------------------ | --------------------------------------------- | ------------------------------------ |
| Qwen4-35B-A3B                  | With matching `mmproj` (`--with-vision`)      | MTP (embedded NextN)                 |
| Ternary Bonsai 2.5 27B         | —                                             | MTP (embedded NextN)                 |
| Inkling-2 Mini                 | With matching `mmproj` (`--with-vision`)      | DSpark drafter (`dspark-*.gguf`)     |
| LiquidAI LFM2 / LFM3           | LFM3-VL and LFM3-Omni with matching projector | DSpark drafter (`LFM3-1.7B-DSpark-GGUF`) |
| LightOnOCR-3-4B                | Page images (`xellm ocr`)                     | —                                    |
| Gemma-4 dense                  | With matching `mmproj` (`--with-vision`)      | MTP (companion `mtp-*.gguf`)         |
| Qwen3.5 dense, up to 64 layers | With matching `mmproj` (`--with-vision`)      | MTP (embedded NextN, when available) |

<details>
<summary>Supported GGUF tensor types</summary>

`Q4_0`, `Q4_1`, `Q4_K`, `Q5_K`, `Q6_K`, `Q8_0`, `IQ4_NL`, `IQ4_XS`, `NVFP4`, `PTQ1_0`, and `BF16` for linear and MoE weights; `Q4_0`, `Q4_1`, `Q4_K`, `Q5_K`, `Q6_K`, `Q8_0`, `IQ4_NL`, `IQ4_XS`, and `PTQ1_0` for embeddings and output heads; `IQ4_NL`, `Q8_0`, `Q5_1`, `Q4_0`, and `Q4_1` for Qwen4 per-layer embeddings (`per_layer_token_embd`). Full `BF16`/`F16` GGUFs and `<4-bit` quants (`Q2_K`, `Q3_K`, `IQ1`, `IQ2`, `IQ3`) are not supported.

</details>

### CPU and Intel GPU builds

The build auto-detects Intel Level Zero + `ocloc` (for GPU acceleration, falling back to CPU when no compatible GPU is present) and OpenSSL (`HF=0` disables Hub downloads, `GPU=0` builds CPU-only). Run `xellm doctor` or `xellm --version` to check active build features, and `xellm info <model>` to inspect a GGUF.

## Documentation

- [CLI & runtime reference](docs/CLI.md) — full flag tables, Hub overrides, cache budgets, and speculative window rules.
- [Architecture](ARCHITECTURE.md) — execution model, module boundaries, and streaming pipeline.
- [Developer guides and measurements](docs/README.md) — inference walkthrough, adding a model, and raw benchmark archives.
- [Research log](RESEARCH.md) — hardware constraints, experiments, and decisions.
- [Roadmap](TODO.md) — open work.

## Contributing

This is mostly a personal project and testbed for ideas I want to try, so I welcome feedback and small, focused PRs. Please open an Issue or start a Discussion first so we can talk through the change before sending a PR — I prefer handling larger features and architectural changes myself.

Feel free to fork and experiment with it as well, just don't expect long-term stability.

## License

Licensed under the [GNU Affero General Public License v3.0 (AGPL-3.0)](LICENSE). Model weights remain subject to their respective licenses.
