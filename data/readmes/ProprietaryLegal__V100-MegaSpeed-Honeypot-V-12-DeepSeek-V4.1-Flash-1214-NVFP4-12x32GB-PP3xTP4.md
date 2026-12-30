# V100 Megaspeed Honeypot V-12: DeepSeek-V4.1-Flash-1214 on twelve V100-SXM2 32 GB cards, all routed experts in 4 bits on the cards (PP3 x TP4)

![V100 Megaspeed Honeypot V-12, DeepSeek V4.1 Flash on twelve V100s: at 128K it reads 15,239 tokens a second, writes 360 on code in one chat and 916 in three, and begins to answer a next turn after 0.35 seconds](docs/img/banner.png)

Built by **Nick Mermiges, Esq.**, founder of [PLI Labs](https://proprietarylegal.ai/labs.html) · [proprietarylegal.ai](https://proprietarylegal.ai)

The number is the number of cards: [V-4](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-4x32GB-TP4), [V-8](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4), [V-8 FP](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-FP-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-8x32GB-PP2xTP4) (eight cards and memory, every expert in full), V-12. Until December 28, 2026 this build was called **Volta 12X AmPLIfy**. Old links lead here, on Hugging Face too.

**Since December 29, 2026 this build runs on our own engine**, the [V100 Megaspeed Honeypot engine](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-Engine): one program in Rust with CUDA kernels for the V100, and no Python while it serves. It runs DeepSeek-V4.1-Flash-1214 on three boards of four cards, with all 15,360 routed experts in card memory as DeepSeek published them, DeepSeek's own drafter, and the OpenAI and Anthropic APIs. Attention and the shared experts are rounded to 8 and 5 bits. The [earlier version](#the-package-on-1cat-vllm), on 1CatAI's engine, stays below with its own figures.

## Run it

Version 4 accepts text only for DeepSeek. We tested it on four, eight and twelve cards. `scripts/deepseek.sh` makes the twelve-card text pack from DeepSeek’s own checkpoint.

```bash
git clone https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-Engine.git honeypot
cd honeypot
read -r -a cards -p "Enter twelve space-separated nvidia-smi indices, four per NVLink board > "
scripts/deepseek.sh "${cards[@]}"
```

The script builds the engine, fetches DeepSeek's weights (510 GB), checks every file, packs them for the cards and starts the server on 127.0.0.1:8000. It needs twelve V100-SXM2 32 GB on three NVLink boards of four, the CUDA 12.8 toolkit, g++ 13, Rust with `rustup`, Python 3.9 or later for packing and 1.1 TB of drive space. Check the [driver and memory requirements](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-Engine#run-it) before starting. Port, number of chats and their length are [settings at the top of the script](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-Engine/blob/main/scripts/deepseek.sh).

**What was tried.** On December 29 we cloned the engine afresh, built it and started it with this script on our twelve cards. It answered over both APIs, held a Claude Code session, stopped cleanly, and no card reported an error. The 510 GB download and the full packing have not been tried with this script yet: the packed files were there already.

## Speed

We measured these speeds on December 29, before version 4.

A prompt of 128K tokens is read at **15,239 tokens/s**: the answer begins after 8.6 seconds. One chat of that length then writes **360 tokens/s of code or 213 of prose**; three together write 916 and 561. A next turn with 1,024 new tokens begins to answer after **0.35 seconds**. [Every figure](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-Engine/blob/main/docs/deepseek-bench.md).

Conditions: twelve V100-SXM2 32 GB, 29 December 2026, over HTTP. Eight cards at 185 W and four at 200 W. Memory at 1,053 MHz on eight and 877.5 MHz on four. Greedy, thinking off, prompts the server has never seen, 1,024 output tokens. Each figure is the middle of two runs, the next turn of eight.

**One chat:**

| Prompt | Reads, tok/s | Writes code, tok/s | Writes prose, tok/s | First word after |
|---|---:|---:|---:|---:|
| 1K | 3,704 | 428 | 198 | 0.28 s |
| 8K | 8,649 | 446 | 216 | 0.95 s |
| 32K | 12,963 | 405 | 217 | 2.53 s |
| 64K | 14,502 | 418 | 207 | 4.52 s |
| 128K | 15,239 | 360 | 213 | 8.60 s |
| 256K | 15,227 | 387 | 208 | 17.2 s |

**Several chats at once, 128K tokens each:**

| Chats | Code, together, tok/s | Prose, together, tok/s | Reads, tok/s | Last first word |
|---|---:|---:|---:|---:|
| 2 | 692 | 429 | 15,196 | 17.2 s |
| 3 | 916 | 561 | 15,214 | 25.8 s |
| 4 | 914 | 561 | 15,201 | 34.5 s |

## Quality

Public test sets on our own engine, December 29, 2026: the twelve cards, thinking on, temperature 0, eight questions at a time.

| HumanEval | HumanEval+ | MBPP | MBPP+ | GSM8K | MATH-500 |
|---:|---:|---:|---:|---:|---:|
| 98.2 % | 93.3 % | 97.6 % | 83.3 % | 96.2 % | 97.0 % |

GSM8K is all 1,319 questions, 8-shot, strict match. [How they were run](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-Engine/blob/main/docs/deepseek-bench.md#public-test-sets).

## Limits of the engine

- For the quality of its answers we have the test sets above and nothing more. On one short prompt we checked all forty layers against DeepSeek's own code.
- It keeps chats on the cards only. It has no store for finished DeepSeek chats in memory or on disk.
- The script starts with eight chats of up to 524,288 tokens each. We measured speed through 256K. In [one longer test](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-Engine/blob/main/docs/deepseek-bench.md#one-very-long-chat) the engine read 478,156 tokens in 33.3 seconds and found all five hidden lines. The next turn began after 0.13 seconds.
- Expect broken answers to a bare "Hi" without a system prompt. That is a fault of the 1214 weights ([below](#limits)).

## The package on 1Cat-vLLM

**December 30, 2026 update.** A long prompt could stop 1Cat-vLLM with Xid 43 when the drive was slow to read the n-gram tables.
Run `git pull`, `scripts/stop.sh`, then `scripts/install.sh`. *(its changed kernels tested on four cards, no twelve-card run)*

This is the build as we released it on December 28, 2026, on 1CatAI's engine. This section describes that package, its settings and its own measurements.

DeepSeek-V4.1-Flash-1214 served from twelve Tesla V100 cards: three pipeline stages of four tensor-parallel cards, all
15,360 routed experts in card memory (MXFP4 with the exact values of the NVFP4 source), eight slots for chats of up to 524,288 tokens, DSpark speculative decoding, and
vLLM's OpenAI and Anthropic APIs. The engine is PLI Labs' copy of [1Cat-vLLM](https://github.com/1CatAI/1CatRT/tree/release/v1.6), the
SM70 fork of vLLM; its whole source with every change of this build is in [`engine/src`](engine/src), the kernels are in [`kernels/`](kernels).

### Run the package

```sh
sudo apt-get update && sudo apt-get install -y git          # Ubuntu 24.04
git clone https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-DeepSeek-V4.1-Flash-1214-NVFP4-12x32GB-PP3xTP4 honeypot-v-12
cd honeypot-v-12
sudo apt-get install -y $(cat config/apt-packages.txt)
scripts/install.sh                                          # check, compiler, engine, model, start, smoke test
```

The [converted model](https://huggingface.co/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-DeepSeek-V4.1-Flash-1214-NVFP4-12x32GB-PP3xTP4) is ready to download.
`scripts/install.sh` builds the engine and 68 kernel libraries, then runs `scripts/model.sh` to download 415 GB and check each file against [its SHA-256](config/model.txt).
For the model alone, run `scripts/model.sh`. To convert the original checkpoint yourself, use `scripts/install.sh --convert`.

You need twelve V100-SXM2 32 GB on three NVLink boards of four, an NVIDIA driver from 550 to 580, twelve processor cores,
152 GiB of memory and about 450 GB on an SSD, best an NVMe, plus room for saved conversations ([what it needs](#what-it-needs)).
[RUNNING.md](RUNNING.md) covers each step, settings and troubleshooting.

If a kernel fails to build, gives wrong answers or runs slowly, see [LLM-README.md](LLM-README.md).

**What was tried.** The benchmark below ran on our installed engine of December 28. For this release we cloned the repository afresh on Ubuntu 24.04.4 and let its scripts fetch the compilers and Python packages and build everything. With those there, the build took 36 minutes on a 24-thread machine, at low priority beside other work. The engine and all 68 kernel libraries load. In the 65 kernel libraries with code for the cards, that code is the same as in the ones we benchmarked; the other three run on the processor.

`scripts/install.sh` then found everything built, started the server and got the right answers to its six test questions. One chat with a prompt of 128K tokens, twice each, read code at 14,493 and 14,554 tokens/s and wrote 342 and 341 (benchmark: 14,577 and 340), and read prose at 14,487 and 14,405 and wrote 192 both times (14,443 and 191). Both answers to each prompt were the same, the server stopped cleanly, and no card reported an error.

The model files were not downloaded for this test: they were already on the machine or made there again, and each has the SHA-256 in [`config/model.txt`](config/model.txt). Not tried again: the 415 GB download, the conversion of the original checkpoint, the optional five-stage layout, and the 48-case benchmark on the fresh copy.

Weights: [LibertAIDAI/DeepSeek-V4.1-Flash-1214-NVFP4](https://huggingface.co/LibertAIDAI/DeepSeek-V4.1-Flash-1214-NVFP4)
@ `cfb4d6fa`, made from [deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)
@ `8108c1f4` (MIT). The experts, dense weights, Engram table and drafter are converted from that pack by [`convert/`](convert).

### Speed of the package

A prompt of 128K tokens is read at **14,577 tokens/s**: the answer begins after 9.0 seconds. One chat of that length then writes **340 tokens/s of code or 191 of prose**; three together write 752 and 437. Four write less than three. A next turn with 1,024 new tokens begins to answer after **0.40 seconds**. [Every case](docs/speed-1214.md).

<!-- speed:begin -->
Conditions: DeepSeek-V4.1-Flash-1214 on twelve V100-SXM2 32 GB, 28 December 2026. Eight cards at 185 W and four at 200 W. Memory at 1,053 MHz on eight and 877.5 MHz on four. Greedy, thinking off, cold prompts, 1,024 output tokens. One to four chats up to 128K ran three times, the other eight cases twice; the figures are medians.

**One request** (writing is the request's own output rate after its first token; reading is the prompt over the time to the first token):

| Context | Code: writing, tok/s | Prose: writing, tok/s | Code: reading, tok/s | Prose: reading, tok/s | First token |
|---|---:|---:|---:|---:|---:|
| 1K | 326.1 | 178.3 | 3,449 | 3,515 | 0.3 s |
| 8K | 372.8 | 179.1 | 8,340 | 8,343 | 1.0 s |
| 32K | 341.2 | 173.4 | 12,032 | 11,570 | 2.7 to 2.8 s |
| 64K | 370.7 | 176.4 | 13,584 | 13,552 | 4.8 s |
| 128K | 340.2 | 191.4 | 14,577 | 14,443 | 9.0 to 9.1 s |
| 256K | 305.6 | 183.3 | 14,483 | 14,360 | 18.1 to 18.3 s |

**Several requests at once, 32K tokens each**, released together (each request's own writing rate, their sum, and the first tokens from the first to the last request):

| Requests | Code: each, tok/s | Code: sum, tok/s | Prose: each, tok/s | Prose: sum, tok/s | First tokens |
|---|---:|---:|---:|---:|---:|
| 1 | 341.2 | 341 | 173.4 | 173 | 2.7 to 2.8 s |
| 2 | 284.6 to 332.4 | 618 | 154.7 to 169.3 | 324 | 5.1 to 6.1 s |
| 3 | 209.6 to 294.2 | 770 | 120.3 to 145.9 | 404 | 6.8 to 9.3 s |
| 4 | 128.0 to 179.9 | 618 | 60.9 to 71.1 | 266 | 8.5 to 12.8 s |
| 8 | in turn | - | 34.7 to 44.1 | 300 | 13.9 to 29.2 s |
<!-- speed:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/speed-1214-dark.svg">
  <img alt="Writing and reading speed of one request by prompt length, code and prose" src="docs/img/speed-1214-light.svg" width="880">
</picture>

[All 48 cases and their ranges](docs/speed-1214.md) come from one start of the server on its serving port. One to four chats up to 128K ran three times, the other eight cases twice; the figures are medians. No case began with a card above 68 °C. We give a sum only where all chats wrote together for at least a second in every run. For charts alone, use `python3 docs/img/make_charts.py --1214 BENCH.jsonl --no-repo --svg-dir DIR`. See [the table generator](tools/speed_tables.py) for comparison and follow-up inputs. Without `--no-repo` it replaces the tables, including the file containing the ranges.

At eight chats of 1K tokens the server writes 457 tokens/s of code and 251 of prose, less than three chats do together. With eight chats of 8K or 32K code, some answers end before all eight have begun.

### Before and after this release

December 27 against December 28, with the same power limits and clocks on both days, so the difference is the software's alone.

Reading gained the most on long prompts: at 128K 36.8 % when one chat reads alone, and 5 % when several do. Writing gained 3 to 6 % in one chat, and at 128K 3 % with three chats and 1 to 3 % with four. Two of the 48 cases look slower by more than 1 %, both at 8K: two chats of code write 5 % less together, and four chats of code read 10 % slower. There the server happened to read the prompts one after another on one day and together on the other, and that moves these figures more than the software does.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/speed-1214-change-dark.svg">
  <img alt="Reading and writing speed of one chat by prompt length, before and after this release" src="docs/img/speed-1214-change-light.svg" width="880">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/speed-1214-chats-dark.svg">
  <img alt="What one to four chats write together at 128K tokens each, before and after this release" src="docs/img/speed-1214-chats-light.svg" width="880">
</picture>

<!-- change:begin -->
**One chat**, Dec 27 -> Dec 28:

| Context | Reading, tok/s | Writing code, tok/s | Writing prose, tok/s | First token, code prompt |
|---|---:|---:|---:|---:|
| 1K | 3,182 -> 3,449 (+8.4 %) | 312 -> 326 (+4.5 %) | 169 -> 178 (+5.4 %) | 0.32 -> 0.30 s |
| 8K | 7,713 -> 8,340 (+8.1 %) | 356 -> 373 (+4.8 %) | 169 -> 179 (+6.0 %) | 1.06 -> 0.98 s |
| 32K | 10,186 -> 12,032 (+18.1 %) | 326 -> 341 (+4.7 %) | 164 -> 173 (+5.7 %) | 3.22 -> 2.72 s |
| 64K | 10,537 -> 13,584 (+28.9 %) | 355 -> 371 (+4.3 %) | 166 -> 176 (+6.0 %) | 6.22 -> 4.83 s |
| 128K | 10,652 -> 14,577 (+36.8 %) | 330 -> 340 (+3.2 %) | 182 -> 191 (+5.2 %) | 12.30 -> 8.99 s |
| 256K | 10,300 -> 14,483 (+40.6 %) | 293 -> 306 (+4.4 %) | 174 -> 183 (+5.3 %) | 25.45 -> 18.10 s |

**Several chats at once, 128K tokens each**:

| Chats | Code: sum, tok/s | Prose: sum, tok/s | Last first token |
|---|---:|---:|---:|
| 1 | 330 -> 340 (+3.2 %) | 182 -> 191 (+5.2 %) | 12.3 -> 9.1 s |
| 2 | 586 -> 609 (+3.9 %) | 336 -> 354 (+5.4 %) | 24.8 -> 23.5 s |
| 3 | 727 -> 752 (+3.4 %) | 423 -> 437 (+3.4 %) | 37.3 -> 35.4 s |
| 4 | 594 -> 602 (+1.3 %) | 290 -> 297 (+2.5 %) | 50.0 -> 47.5 s |
<!-- change:end -->

**Follow-ups.** Two public chats began with 131,072 tokens each. Each then added two turns of 1,024 tokens and two of 4,096. The median time to the first token fell from 0.45 to 0.40 seconds for the short turns (0.388 to 0.413) and from 0.84 to 0.76 for the long ones (0.758 to 0.777). All ten answers were those of December 27, in all three runs. The twelve cards used 40.9 kJ for the ten requests, 43.8 the day before.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/speed-1214-followup-dark.svg">
  <img alt="Seconds to the first word of a follow-up in a long chat, and the energy of the whole test, before and after this release" src="docs/img/speed-1214-followup-light.svg" width="880">
</picture>

**What changed**, in plain words:

- **Two boards read a long prompt.** When one chat reads alone, the last board now does the attention of the first board's layers (`READ_HALF`). The first board had been the slow one.
- **Less work at the end of a prompt.** Only the rows that something still needs go through the last layers (`LAST_ROWS`).
- **Reading kernels.** NVIDIA's own CUTLASS programs where they beat the library's choice (`CUTLASS`), and new kernels for the experts, short pieces and the index search (`NATIVE_PROMPT`, `FEW_ROWS`, `INDEX_PLACE`).
- **Writing.** The drafter's whole round runs in one graph (`DRAFT5`, `TAIL6`), the first layers take fewer launches (`NEAR6`, `ENGRAM_BESIDE`), and weights that are read once a round leave the card's cache first (`EVICT6`, `DOWN_Q5`). Where an answer copies text from its chat, the next round starts before the last one has ended (`COPY_AHEAD`).
- **Between the boards.** What the next board needs first is sent first (`PP_INPUT_FIRST`), and the copies at a prompt's end no longer hold up the answer (`RINGS_BESIDE`).
- **The reader of tool calls was repaired twice.** A call with a misspelled, missing or doubled tag used to be lost or cut; now it arrives. And a call that was cut off, only quoted, or for a tool the request did not offer could have been taken for a real one; now it stays text.
- A chat with only a system message now gets the header that the model expects before its answer.

The [kernel guide](LLM-README.md) has an entry for each kernel, and [`config/engine.env`](config/engine.env) lists the switches.

#### Reading beside chats that write

One chat reads 128,000 tokens while one to three others write prose, code and legal text. Every answer was the same in all runs.

|Writers|Release|Runs|Read (s)|Writing, sum (tok/s)|Longest pause (ms)|
|---:|---|---:|---:|---:|---:|
|1|Dec 27|3|14.2 to 14.37|71.4 to 72.2|61 to 149|
|1|Dec 28|2|13.46 to 13.57|76.4 to 76.5|60 to 133|
|2|Dec 27|3|16.68 to 16.82|195.3 to 198|68 to 148|
|2|Dec 28|2|15.87 to 15.99|206.8 to 208.8|61 to 152|
|3|Dec 27|3|20.78 to 21|206.2 to 208.6|73 to 79|
|3|Dec 28|2|19.82 to 20.07|214.9 to 218.5|65 to 70|

Both the reading and the writing gained about 5 %. A writing chat usually pauses for 60 to 70 ms at most; once each with one and with two writers it was 130 to 150 ms, as the day before.

The [five-stage option](options/prefill-five-stages/README.md) keeps the switches it had on December 24 and was not run again with these changes. Its sampled answer quality remains unestablished. The December 24 RealMark and random-prompt tests were not repeated.

### What it needs

- Twelve V100-SXM2 32 GB cards as three NVLink boards of four. Tensor parallelism stays inside a board; the two pipeline
  hand-offs go over PCIe. Cooling that holds every card under load: a hot card throttles and slows the whole pipeline.
- Optional: a higher memory clock, on cards that pass its tests. How ours is set and checked at boot, and the card that failed: [v100-memory-clock](https://github.com/ProprietaryLegal/v100-memory-clock).
- PCIe ACS redirect cleared above the cards (with it set, card-to-card copies hang). On our host, direct copies between
  cards behind two different PCIe root ports lost about 1 % of the words with no error; `NCCL_P2P_LEVEL=PXB` keeps direct
  copies inside a switch and sends the other hand-off through host memory. `scripts/check.sh` compares full messages between the cards of your machine. The rank order inside a board is part of the arithmetic (large sums are added in FP16
  by rank): `scripts/cards.py` keeps it fixed.
- An NVIDIA driver from 550 to 580 (580 is the last series for the V100), twelve processor cores, 152 GiB of memory, and an SSD, best an NVMe: 30 GB for the build,
  415 GB for the model and up to 430 GB for saved conversations. Allow another 432 GB for the 429 GB checkpoint if you use `--convert`. The compiler (CUDA 12.8, 12.6 and 12.4) and Python packages come with the scripts.
- Volta has FP16 tensor cores only: every 4-bit format is decoded in software, including the MXFP4 layout used here.

### How it works

- Layers 0-13, 14-27 and 28-39 on the three boards, the cuts of PLI Labs' 1Cat-vLLM pull request
  [#1031](https://github.com/1CatAI/1CatRT/pull/1031). The first stage holds the embedding and the Engram of layers 1
  and 14; the last the drafter, the head and a mirror of KV source 20. 5,376 / 5,376 / 4,608 routed experts by stage, none
  in host memory.
- Eight slots keep eight conversations warm; a chat's next turn reads only what it added. Eight chats of 524,272 tokens each fit at once: the fullest card used 30,651 of the 31,998 MiB we allow it. A conversation store saves
  finished prompts to host memory and disk and restores them later.
- Custom SM70 kernels for the six-row decode step (the drafter's five rows plus one) and for 4,096-row prompt chunks:
  experts, router, attention, the sparse index and its top-512 selection, the mHC transition. The [default configuration](config/engine.env) selects the optimized paths ([kit README](kit/PP3KIT23-over-cut/README.md)).
- Data between cards goes by our own kernels where they beat NCCL, checked word for word on the cards; where two boards sit
  behind different PCIe root ports it goes through host memory, never directly.

### What is in this repository

| Folder | What it is |
|---|---|
| [`engine/src`](engine/src) | the engine that serves, whole: 1Cat-vLLM with every change of this build, the conversation store included ([engine/README.md](engine/README.md)) |
| [`kernels/`](kernels) | the source of the 68 kernel libraries, the table of their build flags and one program that builds them |
| [`convert/`](convert) | from the public checkpoint to the files the server reads |
| [`scripts/`](scripts), [`config/`](config) | install, start, stop, smoke test; settings, switches, checksums |
| [`docs/`](docs), [`tools/`](tools), [`tests/`](tests) | measurements, history, our judges and probes. `make test` runs their CPU tests |
| [`kit/`](kit) | history: each release's changes as a set of files. Nothing in it is needed to run the build; the [kit notes](kit/PP3KIT23-over-cut/README.md) describe the changes |
| [`options/prefill-five-stages`](options/prefill-five-stages/README.md) | the experimental option above |

### Quality, as tested on 1214

The previous 1214 checks reproduced seven long reference answers and verified the conversation store and prefix cache. On December 28 the seven long reference answers and all ten answers of the follow-up test came out as before, and so did 55 more answers together with the twenty likeliest words and their probabilities at 638 places. No benchmark set for answer quality has been run on this package with 1214. The scores of 1214 on our own engine are [above](#quality); the scores at the end of this page are of the 1017 build.

### Limits

The saved-chat store ignores `cache_salt`. Use separate server processes and store directories for callers who require isolation. An unusable longer match can hide a shorter usable one. Allow pending writes to complete before shutdown.

- **A bare "Hi" often gets a broken answer.** Without a system prompt, 17 of 36 short greetings in the December 24 test came back with stray line breaks or tags ("Hi" 9 of
  12, "Hello" 8 of 12, "Good morning" 0 of 12; 2026-12-24). This is a fault of the 1214 weights, not of the installation: others report it on other engines,
  [sglang #58929](https://github.com/sgl-project/sglang/pull/58929) and [vLLM #77409](https://github.com/vllm-project/vllm/pull/77409), both open on that day. Longer first
  messages are the way round it: with the same model on other cards of ours, our check marked none of 94 prompts of 20 tokens or more as broken and left two open.
  This build has no fix for it.
- **A long prompt is not always read at full speed.** For 60 seconds after several chats were open side by side, the two boards do not share the reading, so that a chat that comes back is answered quickly: 128K then takes 11.7 seconds instead of 9.0.
  A question that arrives while a long prompt is being shared waits about a third of a second longer for its first word.
- **Tool calls:** one rare fault is left, only with malformed calls: a correct call behind a broken one in the same block is lost.
- Prompts released together share one reading speed, so the last first token waits for all of them (see the tables).
- A cached or restored turn is not token-identical to a cold read of the same text: the new rows are read in another
  chunk, so the four-card sums round in another order.
- A burst of short requests can leave a queue of saved chats in host memory. Stop new traffic before running `scripts/stop.sh`. The script waits for the workers to finish saving and checks the shutdown receipt.
- Hours-long serving under load, and slot counts above eight, are not measured.
- Answer quality in use is not established beyond the checks above.

## Related builds and research

Earlier builds, for DeepSeek's October model (1017) and superseded:
[Volta Max uPLIft](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-FP-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-8x32GB-PP2xTP4/tree/7ccbffd782da9239582e56ce165b01593d6fe71e) ·
[Volta Full NVFP4](https://github.com/ProprietaryLegal/Volta-Full-NVFP4-DeepSeek-V4.1-Flash-8xV100) ·
[Volta sPLIt](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4/tree/volta-split-1017).
Research: [volta-v100-research](https://github.com/ProprietaryLegal/volta-v100-research)

## Work with PLI Labs

[PLI Labs](https://proprietarylegal.ai/labs.html) is the open research arm of Proprietary Legal Intelligence, which builds
AI around an organization's own work product and runs it privately on hardware it owns. For private, on-prem LLM
serving of your own, from the hardware to the measured stack: [proprietarylegal.ai](https://proprietarylegal.ai).

## Licence and credits

[Our own engine](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-Engine) is Apache-2.0; its [CREDITS](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-Engine/blob/main/CREDITS.md) name every file that comes from others, 1CatAI's among them. In this repository, original documentation and code are Apache-2.0 ([LICENSE](LICENSE), [NOTICE](NOTICE)); the package's engine is 1Cat-vLLM and vLLM with our changes and
keeps their licence, and parts of it have their own ([LICENSES](LICENSES)). Thanks to DeepSeek (the model, the drafter, the Engram design, the 1214
encoder), LibertAIDAI (the 1214 NVFP4 pack), NVIDIA (the 1017 NVFP4 pack), 1CatAI and the authors of 1Cat-vLLM's SM70
work, Dennis Vertzyas ([v100-skinny](https://github.com/dnv2003/v100-skinny)), ISTA-DASLab, ggml, OpenMMLab and the vLLM
project. Every source: [CREDITS.md](CREDITS.md).

## The 1017 build (legacy)

Until 2026-12-16 this build served DeepSeek-V4.1-Flash-1017 (NVIDIA's NVFP4 experts with the ISTA-DASLab GGUF, four
slots, 175 W; kit 11 at the end). Its full page, release history, measurements and
benchmarks are in [docs/legacy-1017.md](docs/legacy-1017.md).
