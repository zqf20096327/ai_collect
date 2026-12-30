# V100 Megaspeed Honeypot V-4: DeepSeek-V4.1-Flash-1214 on four V100-SXM2 32 GB cards, every expert at DeepSeek's own 4 bits (TP4, experts in RAM)

![V100 Megaspeed Honeypot V-4, DeepSeek V4.1 Flash on four V100s: it reads a 128K prompt at 6,804 tokens a second, writes 133 on code after a short prompt, holds three chats of 523K tokens and begins to answer a short question after 0.33 seconds](docs/img/banner.png)

Built by **Nick Mermiges, Esq.**, founder of [PLI Labs](https://proprietarylegal.ai/labs.html) · [proprietarylegal.ai](https://proprietarylegal.ai)

The number is the number of cards: V-4, [V-8](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4), [V-8 FP](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-FP-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-8x32GB-PP2xTP4) (eight cards and memory, every expert in full), [V-12](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-DeepSeek-V4.1-Flash-1214-NVFP4-12x32GB-PP3xTP4). Until December 28, 2026 this build was called **Volta 4X AmPLIfy**. Old links lead here, on Hugging Face too.

DeepSeek-V4.1-Flash-1214 served from one board of four Tesla V100 cards, with no expert left out and none quantized further. The model's 15,360 routed
experts take 260 GiB at the 4 bits DeepSeek published; the four cards have 128 GiB. So all of them lie in the host's memory, two fifths lie on the cards as
well, and that part follows the chat. What the cards do not hold, the processor computes where it lies. Three chats at once of up to 524,288 tokens each, the
model's own drafter (DSpark), vLLM's OpenAI and Anthropic APIs. The engine is PLI Labs' copy of [1Cat-vLLM](https://github.com/1CatAI/1CatRT/tree/release/v1.6), the SM70
fork of vLLM; its whole source with every change of this build is in [`engine/src`](engine/src).

On our four cards, at 200 W each, one chat writes 114 to 133 tokens a second, depending on the text, a prompt of 128K tokens is read in 19 seconds, and with thinking off a short
question in a chat of that length gets its first word after a third of a second: [every figure](#speed).

## Run it

**December 30, 2026 update.** A long prompt could stop the server with Xid 43 when the drive was slow to read the n-gram tables.
Run `git pull`, `scripts/stop.sh`, then `scripts/install.sh`.

```sh
sudo apt-get update && sudo apt-get install -y git      # Ubuntu 24.04
git clone https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-4x32GB-TP4 honeypot-v-4
cd honeypot-v-4
sudo apt-get install -y $(cat config/apt-packages.txt)
scripts/install.sh      # check, compiler, engine, model, start, smoke test
```

You need four V100-SXM2 32 GB on one NVLink board, 308 GiB of memory (411 is better), eight processor cores with AVX2 (twelve were measured), an NVIDIA driver
from 550 to 580 and about 455 GB on an SSD, best an NVMe ([what it needs](#what-it-needs)). The scripts fetch the rest from its publishers, with fixed versions and checksums:
NVIDIA's compiler, the Python packages and the converted model (421 GB, from [our page](https://huggingface.co/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-4x32GB-TP4)).
They build the engine, its kernel libraries and the program that computes experts on the processor. `scripts/install.sh --convert` makes the same files, byte for byte, from the
original checkpoint instead; that takes 429 GB more. Each step alone, the settings and what to do when something fails: [RUNNING.md](RUNNING.md).

If a kernel fails to build, gives wrong answers or runs slowly, see [LLM-README.md](LLM-README.md).

<!-- tested:begin -->
**What was tested,** on 2026-12-26, with this repository. Its scripts fetched the compiler and built the engine, the kernel libraries and the processor's program from a fresh clone, on our machine and in an empty Ubuntu 24.04 on
another one. On our four cards `scripts/start.sh` had the server ready after three minutes, with the experts already in memory; it passed `scripts/smoke.sh` and gave the figures below. The same server then answered 300 greetings with random
seeds, chats that go on, JSON forms, tools, stop words and cut answers as it should, and named the lines hidden in prompts of 5,000 to 40,000 tokens and in three chats of 523,000 tokens at once. In the same empty Ubuntu on the other
machine `scripts/weights.sh` then fetched all 429 GB and `scripts/convert.sh` ran from end to end, in three hours and two: every file of the model has the sha256 that `config/` lists, and a second start of each script found nothing left to do.
On 2026-12-29 `scripts/install.sh` ran on our machine with the model downloaded ready: all 421 GB came from our page, every file with the size and sha256 that `config/model.txt` lists. With the experts in memory the server was ready after 160 seconds and
passed `scripts/smoke.sh`, with a prompt of 97,864 tokens. The engine was the one built on December 26 from the same source. It passed with the Engram tables in memory, 25 seconds for the six questions, and again with them read from an NVMe, as with less than 411 GiB of memory, 26 seconds; read from a hard drive, the server ended at that prompt.
Not run: the server on any other machine, processor, memory or driver than ours; hours of use by several people.
<!-- tested:end -->

Weights: [LibertAIDAI/DeepSeek-V4.1-Flash-1214-NVFP4](https://huggingface.co/LibertAIDAI/DeepSeek-V4.1-Flash-1214-NVFP4) @ `cfb4d6fa`, made from
[deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) @ `8108c1f4` (MIT). Every routed expert has DeepSeek's own MXFP4 values: the pack writes
their scales another way and changes none ([its maker's check](https://huggingface.co/LibertAIDAI/DeepSeek-V4.1-Flash-1214-NVFP4#verification)), and our converter stops at the first block that has no exact form. The six
large dense matrices of every layer are DeepSeek's own FP8 bytes. Not DeepSeek's own: the Engram tables, 4 bits in the pack where DeepSeek has 8; the embedding table, the output head and the two
projections of the Engram part, 5 bits; two smaller matrices of the attention, 8 bits by ggml's quantizer: [the format of every weight](docs/design.md#the-weights-that-are-not-experts).
This build's [page on Hugging Face](https://huggingface.co/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-4-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-4x32GB-TP4) holds the converted files.

## Speed

Measured on our four cards with [`scripts/bench.sh`](scripts/bench.sh), which anybody can run on their own cards; the tables and pictures are written from its file.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/speed-dark.svg">
  <img alt="Tokens a second of one chat: writing by kind of text, writing and reading by length of the prompt" src="docs/img/speed-light.svg" width="880">
</picture>

<!-- speed:begin -->
Conditions: 4 x Tesla V100-SXM2-32GB at 200 W, memory clock 1053 MHz; AMD Ryzen Threadripper PRO 3945WX 12-Cores, 12 cores; 6,011 to 6,312 of the 15,360 experts on the cards (39 to 41 %), fewer the longer the chats; temperature 0, thinking off but for reasoning, up to 1,024 tokens written, prompts read cold, one run a cell, 2026-12-26.

**Writing, by kind of text** (short prompts; a round is one pass through the model, which keeps one token and as many of the drafter's five guesses as hold):

| Text | Prompts | Writing, tok/s (median) | lowest to highest | at temperature 1 | Tokens a round | One round, ms | Experts a round not on the cards |
|---|---:|---:|---:|---:|---:|---:|---:|
| Code | 6 | 132.6 | 125.9 to 153.0 | 135.8 | 3.88 | 28.5 | 79 of 728 |
| Prose | 24 | 114.0 | 95.0 to 124.2 | 118.2 | 1.72 | 15.1 | 18 of 405 |
| Reasoning | 12 | 132.7 | 119.1 to 164.2 | 131.3 | 2.62 | 19.5 | 37 of 553 |
| Legal | 17 | 118.3 | 92.2 to 161.6 | 112.1 | 2.19 | 18.0 | 32 of 482 |

**By length of the prompt**, one chat:

| Prompt | Reading, tok/s | First token after | Writing code, tok/s | Writing prose, tok/s | Writing legal, tok/s |
|---|---:|---:|---:|---:|---:|
| 1K | 581 | 1.59 to 1.76 s | 122.7 | 112.8 | 109.9 |
| 8K | 2,931 | 2.7 to 2.9 s | 130.3 | 109.7 | 107.6 |
| 32K | 6,378 | 5.0 to 5.2 s | 126.9 | 101.4 | 106.2 |
| 64K | 5,850 | 10.3 to 12.8 s | 134.7 | 101.1 | 115.8 |
| 128K | 6,804 | 19.1 to 19.5 s | 107.8 | 106.7 | 101.3 |
| 256K | 6,920 | 37.5 to 38.1 s | 125.0 | 102.3 | 109.0 |

**A chat that goes on** (thinking off): the server reads what is new and the chat's last 17 to 37 tokens again. With thinking on, and no tools in use, it reads its last answer again too.

| Chat so far | First token after a turn of 20 tokens | First token after a turn of 900 tokens | First token after a turn of 4,000 tokens | Writing, tok/s |
|---|---:|---:|---:|---:|
| 8K | 0.33 s | 1.26 s | 1.83 s | 113.4 |
| 32K | 0.33 s | 1.17 s | 1.78 s | 133.5 |
| 128K | 0.33 s | 1.24 s | 1.83 s | 116.7 |

**Chats at once**, 32K tokens each, sent in the same moment. They share the speed of one. *All* is every token of the answers over the time from the first answer's first words to the last one's end; the prompts that are read in that time slow it down. The chats write in turns of up to 400 rounds (`RAM_BURST` in config/engine.env), so an answer can pause for seconds:

| Chats | Code: each, tok/s | all | Prose: each, tok/s | all | First tokens after | Longest pause in an answer |
|---|---:|---:|---:|---:|---:|---:|
| 1 | 125.3 | 125 | 100.6 | 101 | 4.9 to 5.0 s | 0.1 s |
| 2 | 60.3 to 76.8 | 80 | 46.5 to 61.8 | 80 | 4.9 to 17.2 s | 6.0 s |
| 3 | 39.5 to 72.3 | 63 | 33.0 to 48.1 | 69 | 4.9 to 39.4 s | 10.1 s |

**Full chats**, sent in the same moment; each has three lines hidden in its text and is asked for them:

| Chats at once | Tokens each | All read after | Reading in sum, tok/s | Hidden lines named, in each |
|---|---:|---:|---:|---:|
| 3 | 522,900 | 279.4 s | 5,614 | 3 of 3 |
<!-- speed:end -->

More tables (writing beside a long read, memory, misses at every length): [docs/speed.md](docs/speed.md).

## How far from the original

<!-- quality:begin -->
Measured on 38 texts that the model had written itself (24 legal, 8 reasoning, 6 prose; 22,098 places). This build read each of them, and so did a slow run of ours on processors with DeepSeek's exact experts and dense matrices. *KL* says how far the two sets of probabilities for the next token lie apart, 0 is the same; *same first choice* how often both put the same token first. Five starts on one day gave 0.0153 to 0.0161 for all three; Prose, the fewest places, moved most: 0.0222 to 0.0246. Two things are not in the figures: the Engram tables are the same 4-bit ones in both runs; and in service the layers behind the 20th read only the last 512 tokens of a prompt, as DeepSeek serves the model too ([Reading a prompt](docs/design.md#reading-a-prompt)), while for this test they read every token.

| Text | KL | Same first choice |
|---|---:|---:|
| Legal | 0.0183 | 96.5 % |
| Reasoning | 0.0058 | 96.8 % |
| Prose | 0.0239 | 95.6 % |
| **All three** | 0.0160 | 96.3 % |
<!-- quality:end -->

## How it works

- **Writing.** The model writes in rounds of up to six rows: one sure token and five guesses of the drafter. A round asks for 400 to 730 of the 15,360 experts, depending on the text.
  The cards compute those they hold; the rows for the others go to the host, the processor computes them from memory, and the cards add its sum to theirs.
  Cards that would only wait for it compute the first parts of a missing expert themselves, over PCIe.
- **The set on the cards follows the chat.** An expert that was missed is brought over PCIe behind the scenes and takes the place of the least useful one. The next rounds
  find it there. Nothing waits for it.
- **Reading a prompt.** Every layer needs hundreds of experts at once then, each for many rows. They stream over PCIe while the cards compute; a long read takes up to eight chunks
  through a layer at a time, so an expert crosses once for all of them. For the few rows of a follow-up the processor computes what the cards do not hold. When no more than 60 tokens are
  left to read, the chat's last 17 to 37 among them, they run through the recorded round, six rows at a time.
- **The cards** add up their quarters over NVLink with kernels of our own; each layer of a round is a handful of launches.

One page with the numbers behind each choice: [docs/design.md](docs/design.md). What was tried and did not make it: [docs/tried.md](docs/tried.md). Every switch: [docs/switches.md](docs/switches.md).

## What it needs

- **Four Tesla V100-SXM2 with 32 GB on one NVLink board.** PCIe cards, 16 GB cards and boards with missing links do not work; `scripts/check.sh` says which. Cooling that holds every card under load.
- **Memory: 260 GiB for the experts**, about 48 free for the server (ours took some 20 of them), and 103 more if the Engram tables (a part of the model that is read a few rows at a time) shall lie in memory too instead of on the drive.
  The experts lie in `/dev/shm`, which Linux limits to half of the memory: with less than 520 GiB raise the limit first ([one command](RUNNING.md#what-you-need)).
- **A processor with AVX2, FMA and F16C, and fast memory.** An expert that is not on the cards is 18.2 MB to read. How fast the memory gives them to the cores sets the speed of writing more than anything else in the host:
  [other machines](docs/other-machines.md).
- **An NVIDIA driver from 550 to 580.** 580 is the last series for the V100. Compiler and Python packages come with the scripts.
- **Drive**: an SSD, best an NVMe, with 30 GB for the build and 421 GB for the converted model; with `--convert` 429 GB more for the checkpoint until it is converted, on any drive.

## What is in this repository

| Folder | What it is |
|---|---|
| [`engine/src`](engine/src) | the engine, whole: 1Cat-vLLM with every change of this build ([engine/README.md](engine/README.md)). The processor's program is [`csrc/v41ram`](engine/src/csrc/v41ram) |
| [`kernels/`](kernels) | the sources of the kernel libraries that do not lie in the engine, the table of all their build flags and one program that builds them |
| [`convert/`](convert) | from the public checkpoint to the files the server reads |
| [`scripts/`](scripts), [`config/`](config) | install, start, stop, smoke test, bench; settings, switches, checksums |
| [`docs/`](docs), [`tools/`](tools), [`tests/`](tests) | one page a subject; the bench and what writes its tables; tests that need no card (`make test`) |

## Limits

- Three chats at once. A fourth waits for a free slot.
- Speed depends on the text: code drafts well, prose less. A new subject writes more slowly at first, until its experts are on the cards.
- The first start reads 289 GB of experts into memory. They stay there when the server stops, so the next start is quick; `scripts/stop.sh --all` frees the memory.
- A bare "Hi" or "Hello" without a system prompt is now and then answered in Chinese (5 of 300 with random seeds). That is the model, not the installation.
- The answers of two runs are not the same word for word: which expert the processor computes and which the cards depends on what was on the cards, and the two round differently.
- If a worker dies or a step takes longer than the server allows (15 minutes by default), the server stops with an error and sends no answer from that step.
- A long prompt lets three newcomers go first; after that one piece of it, up to 16,368 tokens, is read before each further newcomer. So clients that never pause slow it down, but it is read to its end: seen on the cards with 70,000 words beside two such clients.
- The speed of writing above 256K tokens, and hours of use by several people, were not measured.

## Related builds and research

The same model on [eight cards](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4), on [eight cards and memory](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-FP-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-8x32GB-PP2xTP4) with every expert in full and on [twelve](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-DeepSeek-V4.1-Flash-1214-NVFP4-12x32GB-PP3xTP4).
Earlier builds on eight cards, for DeepSeek's October model (1017) and superseded:
[Volta Max uPLIft](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-FP-DeepSeek-V4.1-Flash-1214-NVFP4-RAM-8x32GB-PP2xTP4/tree/7ccbffd782da9239582e56ce165b01593d6fe71e) ·
[Volta sPLIt](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4/tree/volta-split-1017).
Research: [volta-v100-research](https://github.com/ProprietaryLegal/volta-v100-research) ·
[v100-memory-clock](https://github.com/ProprietaryLegal/v100-memory-clock)

## Work with PLI Labs

[PLI Labs](https://proprietarylegal.ai/labs.html) is the open research arm of Proprietary Legal Intelligence, which builds
AI around an organization's own work product and runs it privately on hardware it owns. For private, on-prem LLM
serving of your own, from the hardware to the measured stack: [proprietarylegal.ai](https://proprietarylegal.ai).

## Licence and credits

Original documentation and code are Apache-2.0 ([LICENSE](LICENSE), [NOTICE](NOTICE)); the engine is 1Cat-vLLM and vLLM with our changes and
keeps their licence, and parts of it have their own ([LICENSES](LICENSES), [engine/NOTICE](engine/NOTICE)). Thanks to DeepSeek (the model, the drafter, the Engram design, the 1214
encoder), LibertAIDAI (the 1214 NVFP4 pack), 1CatAI and the authors of 1Cat-vLLM's SM70 work, Dennis Vertzyas
([v100-skinny](https://github.com/dnv2003/v100-skinny)), ISTA-DASLab, ggml, OpenMMLab and the vLLM project. Every source: [CREDITS.md](CREDITS.md).
