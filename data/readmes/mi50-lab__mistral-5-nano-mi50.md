# Mistral 5 Nano on two AMD MI50: 211 tokens per second at 150 W per card

**A project by Felix (GitHub [mi50-lab](https://github.com/mi50-lab)) and Oktay (GitHub [Oki92](https://github.com/Oki92), Reddit [u/bulli92](https://www.reddit.com/user/bulli92)).**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/title-dark.svg">
  <img src="docs/images/title-light.svg" width="880" alt="Title picture: 211 tokens per second on two AMD MI50, five times llama.cpp on the same cards, 2,411 tokens per second while reading, 0.64 Wh for 1,000 written tokens. A curve shows one short question going from 50 to 205 tokens per second between 18 and 27 December.">
</picture>

**2× MI50 32 GB · PCIe 3.0 x8 · experts in MXFP4 (4 bit), nearly everything else in Q8_0 (8 bit) · model file 59.9 GB · 150 W limit per card**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/race-dark.gif">
  <img src="docs/images/race-light.gif" width="880" alt="Animation in real time: the same question in llama.cpp, in the first two-card quartz and in mi50-lab. llama.cpp finishes after 9.5 seconds with 39 tokens per second on average, the first two-card quartz after 6.9 seconds with 49, mi50-lab after 1.6 seconds with 218.">
</picture>

*Recorded on Felix's two cards on 24 December 2026 and played back in real time. The question asks for a polite but firm email to a craftsman. Gray is the model thinking, then comes the answer. The large number is the average since the first token, the time also includes reading the question. All three write nearly the same text, with 351, 333 and 313 tokens. "First quartz" is this project's first two-card version of quartz, not the original. All three used the same model file with MXFP4 experts. llama.cpp kept the rest in BF16 and guessed no token ahead, this build has nearly all of the rest in Q8_0 and guesses one. Without guessing it is about four times as fast as llama.cpp, with it about five times.*

We asked 30 everyday questions through the chat server, one after the other. It wrote 47,473 tokens in 225 seconds, reading the questions included: **211 tokens per second** without randomness. With randomness, which is how the server answers unless you change it, the same questions run at **205 tokens per second**. In our [public tests](#public-benchmark) it wrote 181 tokens per second with short thinking and 174 with long thinking. That was before [a faster search](docs/MEASUREMENTS.md#with-randomness). After a text of 180,000 tokens it still writes 152 tokens per second. The script and the questions are in [`tools`](tools), start with [`everyday.py`](tools/everyday.py), so you can repeat it.

**This repository shows how to rebuild it, step by step:** cooling, power limit, engine, first answer. **You flash nothing, and your kernel stays as it is.** Ours already had other firmware and another kernel, so we could not test that ourselves ([details](docs/GUIDE.md)). [Somebody else did](https://github.com/mi50-lab/mistral-5-nano-mi50/issues/1), and it worked. On such cards we expect writing to be about 3 % slower ([why](docs/MEASUREMENTS.md#two-ways-between-the-cards)). There is an engine for [four cards](#four-cards) in it too, so far as a program for measuring, without a chat server.

| | Felix's machine | Oktay's machine |
|---|---|---|
| Cards, 150 W each | 2× MI50 32 GB | 4× MI50 32 GB |
| Board | ASUS PRIME Z270-A, i7-7700 | Supermicro X10DRL-i, two Xeon E5-2699 v4 |
| Link of each card | PCIe 3.0 x8 | PCIe 3.0 x8 |
| Reading, 6,099 tokens | 2,411 tokens/s | 3,058 tokens/s ¹ |
| Writing after that text, one token guessed ahead | 230 tokens/s | 268 tokens/s ¹ |
| Used for | chat server | measuring so far |

¹ Preliminary, see [four cards](#four-cards). This page, the guide and all pages for two cards were written on Felix's machine. "Our machine" and "our cards" mean that one.

Two teams of AI agents, one on each side, wrote, compared and checked most of the code, and every idea had to prove itself on the cards: [how it was made](docs/HOW-IT-WAS-MADE.md).

The engine is [quartz](https://github.com/iacopPBK/gfx906-quartz). Its [pull request 48](https://github.com/iacopPBK/gfx906-quartz/pull/48) brought Mistral 5 Nano to four MI50s. We adapted it for two, wrote new kernels, and later took ideas from both sides back to four. quartz itself now has its own, newer code for this model on two cards: [how the two compare](docs/OTHER-PROJECTS.md#two-cards).

> **⚠️ Do not start the version we began with, pull request 48, on two cards.** Its two-card path copies from card to card, and we could not rule out that one card reads from the other. On our machine such a read hung a card, and only the power button helped. In this build the two cards exchange their results through system RAM, and no card gets an address in the other one. A second mode for direct writes is in it too, but two cards do not need it: [how we checked its kernels](docs/SETUP.md#how-we-check-that-no-card-reads-from-the-other).

## Public benchmark

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/quality-dark.svg">
  <img src="docs/images/quality-light.svg" width="760" alt="Bar charts. GPQA Diamond: this build 91.0, original Mistral 5 Nano 90.4, DeepSeek V4.1 Flash 91.9 percent. HumanEval+: this build 93.5, original Mistral 5 Nano 93.9, DeepSeek V4.1 Flash 92.7 percent. IFBench: this build 74.2, between Grok 4.3 with 83.3 and Qwen3.5 35B with 72.5 percent.">
</picture>

722 public tasks, three or four passes each, with the randomness Mistral recommends. **91.0 % on GPQA Diamond** with high thinking, where [ModelDNA](https://modeldna.ai/blog/nemochonk-nano-pound-for-pound) measured 90.4 % for the original, also with high thinking. **93.5 % on HumanEval+** with low thinking (original: 93.9 % with high thinking), and **74.2 % on IFBench**, for which we found no other score of this model. The scores come from different test runs, so small gaps say nothing. [Settings, all numbers and limits](docs/BENCHMARK.md). The scripts and the answers (for GPQA only the results) are in [`tools/benchmark`](tools/benchmark/README.md), so you can check the other scores without any MI50.

## The way through

**[The guide](docs/GUIDE.md)** leads from the bare cards to the first answer. Every step says what it brings, what can go wrong, which command to type, how to check it and how to go back.

We built its engine once more word for word in an empty Ubuntu 24.04 on another computer. It took six minutes and gave the same kernels as ours.

**You need:**

- two AMD Instinct **MI50 with 32 GB** each. This setup fills them, 16 GB cards are too small.
- **strong cooling:** these cards have no fans. Ours climbed from 51 to 77 °C in 13 minutes, doing nothing.
- a power supply with two 8-pin **GPU** plugs per card. Never use a CPU cable. [The guide](docs/GUIDE.md#1-what-you-need) explains it.
- 64 GB of system RAM, like ours, and at least 150 GB of free disk space
- a machine that already runs Linux. We use Proxmox, with the engine in a container with Ubuntu 24.04. The guide shows how to create it.

**Everything is ready already?** Then this is enough:

```bash
scripts/get-rocm.sh                                    # AMD's ROCm build that still supports the MI50, into this folder
scripts/build.sh                                       # fixed versions of quartz and llama.cpp plus our patch, touches no card
MODELS=/path/to/models scripts/start.sh                # checks the build and the cards, then starts the server
```

To look things up: [SETUP](docs/SETUP.md) (settings, checks), [TUNING](docs/TUNING.md) (every change and what it brought, also what did not work), [MEASUREMENTS](docs/MEASUREMENTS.md), [BENCHMARK](docs/BENCHMARK.md) (quality tests), [TROUBLESHOOTING](docs/TROUBLESHOOTING.md), [HARDWARE-NOTES](docs/HARDWARE-NOTES.md).

## Result

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/steps-dark.svg">
  <img src="docs/images/steps-light.svg" width="640" alt="Bar chart: writing speed for short prompts, from 38 tokens per second with llama.cpp and 50 with the first two-card quartz to 205 with this build.">
</picture>

*The bars from 56 to 188 were measured with the cards writing directly into each other. The first quartz bar and the last three go through system RAM, like the guide. Every quartz bar is the first of the four short prompts, llama.cpp was measured with other short questions. The table shows the average of all four.*

Tokens per second in the check program, without randomness:

| Prompt | Reading | Writing | Writing, one token guessed ahead |
|---|---:|---:|---:|
| four short prompts, 36 to 47 tokens | – | 172 | **211** (194 to 235) |
| 6,099 tokens | 2,411 | 164 | 230 |
| 14,023 tokens | 2,403 | 160 | 223 |
| 180,000 tokens, through the server | 1,791 | – | 152 |

- **The text matters.** The engine guesses one token ahead and checks it together with the next one. How often the guess is right depends on the text.
- **With randomness it is a little slower,** because the words have to be drawn. Since 26 December the difference is small: [garanews](https://github.com/mi50-lab/mistral-5-nano-mi50/pull/2) found a faster way to pick the candidates. Our 30 everyday questions went from 176 to 200 tokens per second with it, with the same answers. With the build of 27 December it is **205**. The [benchmark](docs/BENCHMARK.md) is from before: 181 tokens per second with short thinking, 174 with long thinking.
- **Power:** about 150 W per card and 450 W at the wall for the whole computer, while writing and while reading. That is **0.64 Wh for 1,000 written tokens** and 0.05 Wh for 1,000 read ones: [MEASUREMENTS](docs/MEASUREMENTS.md#energy).
- **Several people at once:** two chats together get **250 tokens per second**. In our test a short question got its first word after 0.10 seconds, even while the server wrote a long answer for somebody else. More than two take turns: [MEASUREMENTS](docs/MEASUREMENTS.md#several-chats-at-once).
- **A second question about the same 14,000-token text** starts after 0.9 instead of 6.2 seconds.
- **There is a first independent rebuild,** by [garanews](https://github.com/mi50-lab/mistral-5-nano-mi50/issues/1), on two unmodified MI50 with a stock kernel: 193 tokens per second on the 30 everyday questions at 130 W per card, without randomness. If you try it, please open an issue and say how it went, also if it failed.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/chats-dark.svg">
  <img src="docs/images/chats-light.svg" width="640" alt="Bar chart, 30 everyday questions through the server: 211 tokens per second one chat after the other, 250 with two chats at once, about 125 for each.">
</picture>

## Four cards

**Preliminary**, measured on Oktay's machine with four MI50 at 150 W:

| Prompt | Cards write directly to each other (`full`) | Through system RAM (`safe`) |
|---|---:|---:|
| short, 40 tokens: writing | 210 | 203 |
| the same, one token guessed ahead | 236 | 228 |
| 6,099 tokens: reading | 3,058 | 2,464 |
| writing after that | 201 | 196 |
| the same, one token guessed ahead | 268 | 261 |

The numbers are [preliminary](docs/MEASUREMENTS.md#four-cards). Nice to know: one of the four cards gives a wrong number now and then. We repeated 18 long answers with the cards in other roles and got the same words every time, but we cannot rule out a rare single error ([card test](docs/CARD-TEST.md)). To measure your own cards: `MODELS=/path/to/models tools/measure-four.sh`.

**Do four cards need new firmware and another kernel? For mode `safe` they should not.** There the cards exchange their results through system RAM, as with two cards. That costs 3 % while writing and 19 % while reading. Oktay's machine already had the other firmware and kernel, so nobody has tried it on unchanged cards yet. If you want the direct way, two pages describe how we opened it on Felix's machine: **[all 32 GB over PCIe](docs/FULL-BAR.md)** (firmware, BIOS, boot options) and **[the kernel](docs/KERNEL-P2P.md)**. **A failed flash can destroy a card.** For mode `safe` you do not need either page.

Most kernels are shared by both engines. Where there were two solutions we measured both, and the better one usually went into both. A few help only on one side ([list](docs/TUNING.md)).

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/cards-dark.svg">
  <img src="docs/images/cards-light.svg" width="640" alt="Diagram: each card computes half of every expert. Each card writes its partial sums into a mailbox in system RAM, and the other card fetches them there.">
</picture>

Both cards compute the same layer at the same time, each with half of every expert. In one pass through the model they add up their halves 100 times. With guessing, one pass checks two tokens.

**What helped most.** Each value compares with the version right before it, so do not add them up:

| Change | Writing |
|---|---:|
| Nearly everything but the experts in 8 instead of 16 bit | +26 % |
| Guess one token ahead | +18 % |
| Compute while the cards exchange | +17 % |
| Merge small kernels | +13 % |
| Fetch everything else before waiting for the other card, and let its numbers show by themselves that they have arrived | +6 to 7 % |
| Spread the search for the most likely token over 64 workgroups | +4 to 6 % |

[TUNING](docs/TUNING.md) lists every change, also the ones that made it slower.

## Limits

- MI50 with 32 GB, nothing else. The chat server uses two of them.
- It reads pictures too, with a second model file. We have measured only text here.
- The model has [its own licence](THIRD-PARTY.md), which is not MIT. Read it before you use it for work.
- The chat server computes two chats at the same time. More of them take turns.
- 192K context nearly fills the cards: about 590 MiB stay free on each.
- The smaller guessing vocabulary is made for German, English and code. We have not measured other languages.

## Open to collaboration

We only have MI50 cards. If you run an MI60, MI100, MI210 or MI300X and want to try which of these ideas carry over, open an issue. We are happy to help with porting and to publish the results together, including what did not work.

## Thanks

- **[quartz](https://github.com/iacopPBK/gfx906-quartz) and the author of pull request 48:** the engine and the Mistral port everything here is built on, and the ideas marked in [TUNING](docs/TUNING.md).
- **[GCNStrata](https://github.com/0FL01/GCNStrata):** the idea to read the router weights in BF16.
- **[llama.cpp](https://github.com/ggml-org/llama.cpp):** the picture reader and the model file.
- **evilJazz** for the [MI50 VBIOS notes](https://gist.github.com/evilJazz/14a4c82a67f2c52a6bb5f9cea02f5e13).
- **Mistral AI:** the model.

Other projects and their numbers: [OTHER-PROJECTS](docs/OTHER-PROJECTS.md). Licence: [MIT](LICENSE), the kernel patch is GPL-2.0, parts by others are listed in [THIRD-PARTY](THIRD-PARTY.md).
