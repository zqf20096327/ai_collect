# ⚠️ THIS PROJECT IS FULLY AI-DEVELOPED ⚠️

> [!CAUTION]
> ## Written by AI from start to finish, directed by a human. Parts are adapted from other projects, see [Credits](#credits).
>
> ## It has been checked thoroughly for speed and numerical correctness.
>
> The checks: the main GPU kernels against plain sums on the CPU, the different ways of reading prompts and writing replies against each other, and the whole model against llama.cpp. [Checks](#checks) has the results and how to repeat them.
>
> It has only ever run on **one** computer. Nobody has audited it for security. Use it at your own risk.

# Tephra

![Tephra](docs/images/tephra-banner.svg)

An inference engine for one model on one kind of PC: **NemoChonk Nano 95B A7B** (`mistral-5-nano`) on a **Radeon RX 7900 XTX** and a **Zen 4 CPU with 64 GB of RAM**.

The model is 53 GB and the card has 24 GB. The engine writes 178 to 203 tokens per second, reads long prompts at about 6,000 tokens per second, and offers the full context of 1,048,576 tokens. It comes with an OpenAI-compatible server and a chat page. Images, tool calls and reasoning are supported.

### The model

| | |
| --- | --- |
| Model | [NemoChonk Nano 95B A7B Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) by Mistral AI |
| Version used here | [Derisked](https://huggingface.co/Blackfrost-Research/NemoChonk-Nano-95B-A7B-Preview-Derisked) by Blackfrost Research: 68 matrices edited so that the model refuses less. The experts and the draft layer are those of the original |
| Files | [`MXFP4_MOE`](https://huggingface.co/Zapdev-Labs/NemoChonk-Nano-95B-A7B-Preview-Derisked-GGUF/tree/main/MXFP4_MOE) by Zapdev Labs, 53.4 GB in two parts, and their [draft layer](https://huggingface.co/Zapdev-Labs/NemoChonk-Nano-95B-A7B-Preview-Derisked-GGUF/tree/main/MTP), 3.5 GB |
| Format | Experts in MXFP4 as in the original, most other matrices in Q8_0 |
| Images | [`mmproj-BF16.gguf`](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF/blob/main/mmproj-BF16.gguf) from Unsloth, 3.4 GB |

These files of the **original model**, without the edits, are in the same format:

| Files | Difference in format |
| --- | --- |
| [AtomicChat, `MXFP4_MOE`](https://huggingface.co/AtomicChat/NemoChonk-Nano-95B-A7B-GGUF/tree/main/NemoChonk-Nano-95B-A7B-Preview-MXFP4_MOE) | None |
| [LM Studio, `MXFP4_MOE`](https://huggingface.co/lmstudio-community/NemoChonk-Nano-95B-A7B-Preview-GGUF) | Has the draft layer inside as well, which is skipped |
| [Unsloth, `UD-Q4_K_XL`](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF/tree/main/UD-Q4_K_XL) | 80 small matrices in FP32, converted while loading where needed |
| [ggml-org, `MXFP4`](https://huggingface.co/ggml-org/NemoChonk-Nano-95B-A7B-Preview-GGUF) | The same 80 in BF16, slightly less exact |

> [!NOTE]
> These four have not been run with Tephra. Their tensor lists and samples of their contents were compared with the files above, and the conversions were tested on those. All speeds and checks on this page are for the Derisked version.

To use one, put its files in `weights/` and set `model` in `config.json` to the first one. Keep the draft layer and the image encoder from above. Other formats, such as Q4_K_M or Q3_K, do not work.

### Chat page

![The chat page with a short conversation about merging intervals in Python](docs/images/chat-dark.png)

<details>
<summary>Light theme and phone</summary>

![The same conversation in the light theme](docs/images/chat-light.png)

<img src="docs/images/chat-phone.png" width="300" alt="The same conversation on a narrow screen">

</details>

## Requirements

| | Needed | Tested with |
| --- | --- | --- |
| GPU | Radeon with 24 GB and the `gfx1100` chip | RX 7900 XTX, PCIe 4.0 x16 |
| BIOS | Resizable BAR on, which AMD also calls Smart Access Memory | On |
| CPU | AVX-512 as in Zen 4, 16 cores (lower `threads` for fewer) | Ryzen 9 7950X3D |
| RAM | 64 GB. 45 GB of it are locked while the engine runs | 64 GB |
| Disk | 60 GB, a fast SSD if possible | NVMe |
| System | Linux | CachyOS, kernel 7.4, ROCm 10.2, GCC 16 |

### Other systems and models

The engine was made for one specific PC. It runs only this model in [this format](#the-model), on this GPU chip, on Linux.

The code is about 10,000 lines, so any capable coding agent should be able to port it to Windows or to similar hardware, such as another recent Radeon or another CPU with AVX-512. This README and `tests/` are the place to start: the tests show when a kernel or a whole path gives wrong results. Expect to adjust the matrix kernels to the chip and the values in `native/knobs.hpp` to the speed of the parts. Nobody has tried this yet.

For other models, or for something ready-made, use [llama.cpp](https://github.com/ggml-org/llama.cpp) or [Strata](https://github.com/Niko1221/Strata).

## Speed

Measured with `tests/bench.py` on the PC above at the default power limit, one request at a time, temperature 1. Average of two runs, each with eight replies per topic with drafts and one without.

| Replies | With drafts | Without |
| --- | ---: | ---: |
| Story | 178 tokens/s | 139 tokens/s |
| Code | 203 tokens/s | 139 tokens/s |
| Explanation | 184 tokens/s | 139 tokens/s |

| Prompt | Time to read | |
| ---: | ---: | ---: |
| 40 tokens | 0.07 s | 617 tokens/s |
| 200 | 0.12 s | 1,707 tokens/s |
| 700 | 0.25 s | 2,812 tokens/s |
| 3,000 | 0.59 s | 5,103 tokens/s |
| 8,000 | 1.37 s | 5,830 tokens/s |
| 16,384 | 2.73 s | 5,999 tokens/s |
| 65,536 | 11.3 s | 5,799 tokens/s |

Runs differ by a few percent. Two monitors at 165 and 480 Hz were connected, which raises some of the card's clocks and leaves less power for the rest: with the first one at 90 Hz, long prompts were read about 2.5% faster, and without monitors about 3.5%. Reading slows down gradually beyond that, because eight layers search all earlier tokens and the context takes VRAM from the experts. Measured with v0.1.0, 148,000 tokens took 27 s (5,410 tokens/s), and 978,000 tokens took 233 s (4,200 tokens/s on average, 3,400 near the end). Replies after those 978,000 tokens ran at 103 to 117 tokens/s. Starting takes about 20 seconds from a fast SSD.

### Compared with Pyroclast

[Pyroclast](https://github.com/AlienTekOrigin/Pyroclast) 0.6.25 runs the same model on the same card. Both were measured with [BetterBench](https://github.com/GGZ14/BetterBench) on this PC and with the same model file, at temperature 1, top-p 1, no top-k and high reasoning effort. Pyroclast ran with `--reserve 2.25`, so that both leave about as much VRAM free. The numbers are medians of 20 replies per kind of text and 5 prompts per length. Both columns come from one run each, directly after one another. Pyroclast has run five times on this PC with these settings: its weighted mean was always between 184 and 187, but single rows varied more, and one run read prompts of 8,000 tokens 20% slower than the others.

| Replies, tokens/s | Tephra | Pyroclast |
| --- | ---: | ---: |
| Chat | 194 | 161 |
| Code | 216 | 192 |
| File edits | 232 | 201 |
| JSON | 240 | 213 |
| Math | 229 | 202 |
| Prose | 185 | 158 |
| Reasoning | 199 | 166 |
| Summaries | 230 | 198 |
| **BetterBench's weighted mean** | 214 | 186 |
| Time to first token | 134 ms | 143 ms |

| Prompts, tokens/s | Tephra | Pyroclast |
| --- | ---: | ---: |
| 2,000 tokens | 4,542 | 3,970 |
| 8,000 | 5,493 | 4,602 |
| 16,000 | 5,888 | 4,792 |
| 32,000 | 5,877 | 4,694 |
| 64,000 | 5,796 | 4,722 |
| 128,000 | 5,605 | 4,411 |

This is one PC and one version of each, measured by the maker of Tephra. Pyroclast also runs on other hardware, which this says nothing about.

## Setup

You need `git`, `g++`, `curl`, [uv](https://docs.astral.sh/uv/) and a working `amdgpu` driver. Your user needs access to the GPU, on many systems through the groups `render` and `video`.

Run everything in the folder of the project.

1. Python packages:

   ```bash
   uv venv --python 3.12 .native-env
   uv pip install --python .native-env/bin/python -r requirements.txt
   ```

2. ROCm with its compiler, inside the same folder. If you have ROCm 10.2 elsewhere, set `ROCM_PATH`, or make a link to it named `rocm` instead.

   ```bash
   uv pip install --python .native-env/bin/python --index-url https://stable.repo.amd.com/rocm/whl-next/ "rocm[devel,device-gfx1100]==10.2.0"
   .native-env/bin/rocm-sdk init
   ```

3. The [model](#the-model), 60 GB from Hugging Face. The script checks every file at the end. The model has its own [licence](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/blob/main/LICENSE.md).

   ```bash
   ./fetch.sh
   ```

4. Build, which takes less than a minute:

   ```bash
   ./build.sh
   ```

5. Start. Stop it with Ctrl+C.

   ```bash
   ./run-nano.sh
   ```

Then open <http://127.0.0.1:8080>, point an OpenAI client at `http://127.0.0.1:8080/v1`, or ask from a second terminal:

```bash
./run.sh "What is 17 times 23?"
```

The chat page keeps chats and settings in the browser. It works offline and is available in ten languages. About three quarters of the translated texts come from the project it is based on, see [Credits](#credits), and AI wrote the rest. No native speaker has checked them for this project, so expect some mistakes. Corrections are welcome, the texts are in `web/locales/`. Its Monitor shows speed, memory and recent requests. SVG files are sent to the model as text, other pictures as images. While a long prompt is read, the page and the console show how far it is.

The server answers this computer only, because it has no passwords. It handles one request at a time. Others wait for their turn, in the order they came. Closing the connection stops a request, also while its prompt is still being read.

If your model files are on several disks, make links to them in `weights/` and list the folders in `weights/folders.txt`, the fastest first. Each start uses the first folder that has all the files.

### Settings

They are in `config.json`. The server takes over changes to the ones marked with * while it runs.

| Setting | Meaning |
| --- | --- |
| `temperature`*, `top_p`*, `top_k`*, `min_p`* | Defaults for requests that do not set them. The values are those of the model card. `top_k` 0 is off |
| `reasoning_effort`* | `low`, `high` (default) or `max` |
| `max_tokens`* | Longest reply. Without it, a reply may fill the context |
| `context`* | Longest conversation, up to 1,048,576 tokens |
| `mtp`* | Drafts, see below |
| `threads`* | CPU threads for experts |
| `vram_reserve_mib` | VRAM that stays free for the desktop, at least 512. Raise it if the desktop stutters |
| `prefix_cache` | Continue conversations instead of reading them again |
| `expert_profile` | File that remembers the most used experts for the next start |
| `mmproj` | The image encoder. Remove it to turn images off |
| `knobs`* | Fine tuning, listed in `native/knobs.hpp` |

## How it works

Shapes, file format and GPU chip are fixed, which allows shortcuts that a general engine cannot take.

**The model in brief.** Each token passes 28 layers with 512 experts each, and each of those layers picks 10. All experts together take 45 GB. They stay in RAM, and about 4,700 of the 14,336 fit into VRAM at a time.

- **Experts run on both processors.** Experts in VRAM run on the GPU, missing ones on the CPU at the same time. While the CPU waits for the next layer's choice, it already reads the experts that will probably be missing into its caches. In the background, experts that are used often move into VRAM. Recent use counts most, but use over a long time counts too, because prompts need many experts that replies rarely do.
- **Unused VRAM holds experts.** The memory for a million tokens of context is reserved, but mostly empty. Until the conversation grows into it, it is used for experts. So is the working memory of prompts. With a full context, about 2,600 experts fit instead of 4,700.
- **Long contexts are searched exactly.** In eight layers, each token looks at the 2,048 earlier tokens that score highest. The engine scores all earlier tokens, but stores only those above a cutoff that it estimates from a sample. If the cutoff turns out wrong, the search is repeated without one, so the choice is always exact. The work grows with the length of the conversation, also for short new messages.
- **Prompts are split by cost.** For each layer, cached experts start at once, those needed by many tokens are sent over PCIe, and those needed by few run on the CPU, so that both finish together. The most likely experts of the next layer are already on their way. From 12,000 tokens per batch, whole layers are streamed. Fewer than 16 new tokens are read like a reply, five at a time.
- **Zeros are skipped.** About 84% of the values between an expert's two matrices are exactly zero. The second matrix is reordered in memory by column, so the zeros' columns are never read during replies. The numbers and the files stay the same.
- **Few, large GPU programs.** A step of a reply does the work of many small operations in one launch, because the GPU idles about 4 µs between two launches. Prompts use the matrix units of the chip directly.
- **Drafts of varying length.** The model's own draft layer proposes up to four tokens, and one step checks them all. How many depends on how sure the draft is. Repeated text, such as code that is being edited, is proposed from the conversation itself. Drafts change the speed, not the distribution of the text.
- **Drafts from the whole vocabulary.** A small approximation scans all 262,144 tokens and the best candidates are scored exactly.
- **Only tokens with a chance are scored in full.** With min-p, tokens far below the likeliest one are never chosen. The upper half of each 8-bit weight gives a guaranteed limit for every token's score. Tokens whose limit is too low are skipped, the others get their exact score, so the choice stays the same. Without min-p, or with top-p, every token is scored in full.
- **Edits reuse earlier work.** The state before each message is kept, so editing one or asking again does not read the conversation from the start.
- **Images need no VRAM of their own.** The encoder borrows working memory for as long as it takes, about 0.2 seconds for a small image.

One drawback: experts round slightly differently on the CPU and the GPU, and which one is used depends on the cache. So the same prompt can give slightly different scores, and with a fixed seed or temperature 0 a reply can still differ now and then.

## Checks

| Check | Result |
| --- | --- |
| This version against llama.cpp, 56 predictions after prompts of 6, 148 and 3,099 tokens | Same first choice in 55. In the other one, llama.cpp gives the two best tokens 48.4% and 48.0%, and Tephra prefers the second. Mean KL divergence about 0.0015 |
| This version against v0.1.0, 18,000 predictions in code, documentation and licence texts | The actual next token is as likely as before: the mean loss fell by 0.0003, with an uncertainty of 0.0003. Same first choice in 99.4%, about as often as when v0.1.0 is compared with itself while other experts are in VRAM |
| Several tokens in one step against one by one, 718 predictions | No other first choice. Mean KL per case at most 0.0008 |
| Prompts at once, in parts, or in batches of 1,024, from 12 to 18,434 tokens | No other first choice. KL at most 0.002 |
| Continuing after an edit against reading everything again | After about 1,000 tokens, no other first choice and KL up to 0.012. After 50,000 tokens, usually below 0.003, but now and then about 0.1, and near-ties can get another first choice, see below |
| GPU kernels against sums, sorts and draws on the CPU | Matrix products within rounding. Selections and draws identical |

KL divergence says how far two predictions are apart. 0 means identical.

The rare larger differences come from the choice of experts. When two experts score almost the same, the rounding decides which one is used, and the following layers then see different numbers. With the same experts forced on both sides, the KL after 50,000 tokens fell from 0.13 to 0.00002. The largest jump in the 18,000 predictions was 1.04, and v0.1.0 against itself jumps as far at the same place.

Close to the full context there has been one run with real text: the model found a word hidden near the start of 978,000 tokens. The tests above do not cover that length, except for the search and the stored context in `tests/kernels.sh`.

The comparison with llama.cpp used saved scores and needs its own build, so it is not included. The others can be repeated. Stop the server first for these:

```bash
tests/kernels.sh
```

```bash
python3 launch.py config.json tests/chain.py
```

```bash
python3 launch.py config.json tests/prompts.py
```

```bash
python3 launch.py config.json tests/stop.py
```

```bash
python3 launch.py config.json tests/bench.py
```

And these two need it running:

```bash
python3 tests/server.py
```

```bash
.native-env/bin/python tests/image_server.py
```

`tests/template.py` compares the chat format with the template in the model file and needs `jinja2`. `tests/image_prep.py` (run with `.native-env/bin/python`) and `tests/web.js` (run with `node`) need no GPU. `NANO_CHECK_EXPERTS=1` makes the engine recompute every expert of every prompt on the CPU and report differences.

## Files

| | |
| --- | --- |
| `launch.py` | Checks the settings and starts the server or a test |
| `native/model.hip` | The model: loading, prompts, replies. The `.inc` files are parts of it |
| `native/tier.hpp`, `hybrid.inc`, `stream.inc` | Which experts are in VRAM, and how prompts use them |
| `native/decode.hpp`, `decode.inc`, `mtp.inc` | Replies and drafts |
| `native/cpu.cpp` | Experts on the CPU |
| `native/runtime.py`, `service.py` | Tokenizer, chat format and server |
| `web/` | Chat page |

## Credits

- [Strata](https://github.com/Niko1221/Strata) by Niko1221 and contributors, and its fork for the RX 7900 XTX, [Carnelian](https://github.com/android-imdad/Carnelian). Tephra started from Carnelian at commit `5c573dd`. The chat page in `web/` has a new design and is based on theirs. In the engine, the matrix kernels for prompts (`dense.hpp`, `gemm.hpp`, `grouped.hpp`) are adapted from theirs, and several designs follow them, such as the recurrent layers, the draft layer and the expert cache. The rest has been rewritten: about 15% of the engine's code still matches theirs.
- [Pyroclast](https://github.com/AlienTekOrigin/Pyroclast) by AlienTekOrigin and contributors. Studying how it runs replies on the same card showed why Tephra's were slower. The idea that several GPU waves share one row of a matrix comes from there. It was one of several changes that made replies faster in v0.2.0. The implementation is Tephra's own, no code was copied.
- [KaTeX](https://katex.org) (MIT) draws formulas in the chat page.
- The model is by Mistral AI, this version by Blackfrost Research, quantized by Zapdev Labs. The image encoder file is from Unsloth. This project is not connected to any of them, nor to AMD.

MIT licence, see [LICENSE](LICENSE).
