# NemoChonk on two 12 GB graphics cards

[![Sponsor](docs/assets/sponsor.svg)](https://github.com/sponsors/aryan0078?frequency=recurring) [![Buy me a coffee](docs/assets/coffee.svg)](https://github.com/sponsors/aryan0078?frequency=one-time)

Run a 95-billion-parameter model (Mistral 5 Nano 95B-A7B, "NemoChonk", 4-bit) on two RTX 3060 cards and 64 GB of RAM, with four chats at the same time. It can read pictures.

This is a patch for the [Strata](https://github.com/Niko1221/Strata) engine, with scripts to build it, run it and report your own speeds.

## Speed

### New on 28 December: faster long chats

The same computer, the same prompts, the version of 27 December against this one:

| | 27 December | This version | Change |
|---|---:|---:|---:|
| Writing after 156,255 tokens | 70.4 | **79.4** | **+13%** |
| Reading 156,255 tokens | 1,837 | **2,021** | **+10%** |
| Writing after 102,660 tokens | 76.5 | **78.5** | **+3%** |
| Reading 102,660 tokens | 2,122 | **2,156** | +2% |
| Writing, short chat | 91.0 | 90.4 | -1% |
| Writing, each of 4 short chats | 35.8 | 35.3 | -1.5% |

All numbers are tokens per second. Short chats did not get faster: the differences of 1 to 1.5% there are about as large as the differences between two runs of the same version. The gain grows with the length of the chat.

<details>
<summary>Each round, and how we measured</summary>

| Tokens per second | 27 December, round 1 | round 2 | This version, round 1 | round 2 |
|---|---:|---:|---:|---:|
| Writing after 156,255 tokens | 70.8 | 70.0 | 78.3 | 80.6 |
| Reading 156,255 tokens | 1,856 | 1,819 | 2,031 | 2,012 |
| Writing after 102,660 tokens | 76.3 | 76.6 | 78.2 | 78.8 |
| Reading 102,660 tokens | 2,142 | 2,103 | 2,137 | 2,174 |
| Writing, short chat | 90.4 | 91.6 | 91.4 | 89.5 |
| Writing, 4 short chats, all together | 143.1 | 143.6 | 139.8 | 142.5 |

- Measured on our live server, with the same warm-up before every round. A measurement was done again if somebody else used the server during it. One round of this version came before the two older ones and one after, and its 156,255-token measurements both came after.
- **Long chats:** C++ source code with a question, temperature 0. Every prompt was new to the server, so nothing came from a cache. Each round has one reading and three answers of 250 tokens.
- **Short chat:** two everyday questions, three times each per round, answers of 400 tokens, temperature 1.0. That is the model's normal setting. The tables below use temperature 0, so do not compare them with these rows.
- **4 short chats:** four questions at the same moment, three times per round, answers of up to 400 tokens, temperature 1.0. This includes the wait for the first word, so it is lower than in the tables below.
- About 55% of the words that were guessed ahead in the short chats were right, in both versions.
- At temperature 0, the two short test answers were word for word the same in both versions. In a separate check on the card, the old and the new search chose the same places in all 56 cases, from 17,000 to 262,000 tokens.
</details>

### All sizes, 27 December

The tables below were measured on our computer on 27 December 2026 with the version before this one. **Reading** (prefill) is how fast the model takes in your prompt. **Writing** (decode) is how fast it answers, counted from the first word to the last. Writing is always the speed of **each chat**, never the total of all chats.

### Short chats

Prompts of about 35 tokens:

| Chats at once | Writing, each chat (tokens per second) | First word after | Rating |
|---:|---:|---:|---|
| 1 | **97.2** | 0.6 s | Fast |
| 2 | **70.9** | 0.7 s | Good |
| 3 | **52.9** | 0.9 s | Good |
| 4 | **41.8** | 1.1 s | Good |

A prompt this short is read almost at once, so the time to the first word says more than a reading speed.

### Long chats: one chat

| Prompt (tokens) | Reading (tokens per second) | Writing (tokens per second) | First word after |
|---:|---:|---:|---:|
| 922 | 615 | **99.2** | 1.5 s |
| 3,419 | 1,567 | **90.9** | 2.2 s |
| 7,213 | 2,059 | **90.0** | 3.5 s |
| 28,901 | 2,184 | **83.6** | 13.2 s |
| 59,979 | 2,199 | **74.7** | 27.3 s |
| 117,979 | 2,068 | **70.6** | 57.1 s |

At 118,000 tokens it still writes at 73% of its short-chat speed.

### Long chats: several at once

Writing, while all of these chats write at the same time:

| Chats at once | Tokens in each chat | Writing, each chat (tokens per second) | Rating |
|---:|---:|---:|---|
| 2 | 7,135 | **66.7** | Good |
| 3 | 7,607 | **50.5** | Good |
| 4 | 6,889 | **41.7** | Good |
| 2 | 27,904 | **57.0** | Good |
| 3 | 26,921 | **46.9** | Good |
| 4 | 28,540 | **37.3** | Usable |

Reading, when all prompts arrive at the same moment:

| Prompts at once | Tokens in each | Reading, all together (tokens per second) | Last chat gets its first word after |
|---:|---:|---:|---:|
| 2 | 7,546 | 2,152 | 7.0 s |
| 3 | 7,613 | 1,755 | 13.0 s |
| 4 | 7,399 | 1,631 | 18.2 s |
| 2 | 29,132 | 2,080 | 28.0 s |
| 4 | 28,015 | 1,932 | 58.0 s |

### Going on with an old chat

With [saved chats](#save-idle-chats-to-the-disk) switched on, a chat that has left RAM is loaded from the SSD instead of being read again. This also works after a restart:

| Chat (tokens) | Reading it the first time | Next question, from the SSD |
|---:|---:|---:|
| 3,911 | 2.0 s | **0.4 s** |
| 2,350, with a picture | 3.2 s | **0.5 s** |
| 26,381 | 11.9 s | **0.9 s** |

The answers were the same as from the chat that had stayed loaded.

### Prompts and pictures that arrive together

Measured on 26 December with the version before this one:

| Arriving at the same moment | Older version | 26 December |
|---|---:|---:|
| 4 prompts of about 270 tokens | 2.9 s | **1.9 s** |
| 2 prompts of about 1,200 tokens | 3.4 s | **2.0 s** |
| 4 prompts of about 1,200 tokens | 6.9 s | **2.5 s** |
| 4 prompts of about 2,900 tokens | 8.3 s | **5.3 s** |
| 1 picture, 1920 x 1080 | 8.3 s | **4.7 s** |
| 4 pictures, 1288 x 812 | 29.5 s | **8.9 s** |

The times are seconds until the last chat gets its first word.

<details>
<summary>How we measured</summary>

- Everything ran on our live server, which uses the same engine source as this version and the settings in [settings.sh](settings.sh), with saved chats switched on. If somebody else used the server during a row, that row was measured again.
- We always took the likeliest word (temperature 0). Long prompts are pieces of C++ source code with a question; short ones are four everyday questions. No prompt was in the cache before it was read.
- One chat: answers of 200 tokens. The short chat is the average of 3 runs, prompts up to 7,213 tokens of 2 runs, and longer ones are a single run.
- Several chats writing: answers of 400 tokens. Only the time when **all** chats were writing counts. Short chats are the average of 3 runs, long ones a single run. For long chats, the prompts were loaded first and then each chat got a second question.
- Reading speed is the number of prompt tokens divided by the time until the last chat got its first word. With several prompts, the chats that are ready first already write during that time.
- Speeds from single runs can easily differ by a few percent, and with several chats by more, because it depends on which experts the chats need.
- Do not compare the writing speeds with versions of this page before 27 December: the 4-chat number there included the time to read the prompt.
</details>

**What limits the speed:** the model has thousands of parts called experts, and each word uses only a few of them. Most experts do not fit on two 12 GB cards. They are copied from RAM or worked out by the processor, so copying and RAM speed set the limit.

### What the ratings mean

These are our own labels, in tokens per second:

| | Fast | Good | Usable | Slow |
|---|---|---|---|---|
| Writing, each chat | 80 or more | 40-80 | 20-40 | under 20 |
| Reading a prompt | 2,000 or more | 1,000-2,000 | 500-1,000 | under 500 |

## Reported hardware

| Cards | Processor and RAM | Writing, 1 chat | Writing, each of 4 chats | Reading a long prompt |
|---|---|---|---|---|
| 2 × RTX 3060 12 GB (PCIe 4.0 x16 and PCIe 3.0 x4), memory overclocked | Intel Core i7-12700, 64 GB DDR4-3200 | 97, Fast | 36.6, Usable | 2,184, Fast |

The 4-chat number here also includes the wait for the first word, as `report.py` counts it. That is why it is lower than in the tables above.

To add yours, see [Report your hardware](#report-your-hardware).

### Our computer in detail

All the numbers on this page come from this computer.

| Part | What we use |
|---|---|
| Motherboard | ASUS PRIME B660M-A D4 (Intel B660, DDR4) |
| Processor | Intel Core i7-12700, 12 cores (8 fast and 4 slow), 20 threads |
| RAM | 64 GB: 4 × 16 GB Corsair Vengeance LPX DDR4 (CMK16GX4M1E3200C16), running at 3,200 MT/s |
| RAM channels | 2, with two sticks on each. In theory 51.2 GB/s |
| Cards | 2 × NVIDIA RTX 3060 12 GB |
| Card power limit | 170 W each, the standard limit |
| Card power draw at rest | 18 to 20 W each, with the model loaded and nobody chatting |
| Card power draw while working | First card: 131 W on average, 170 W at most. Second card: 98 W on average, 126 W at most |
| Both cards together while working | 217 W on average, 268 W at most. This is the cards only, not the whole computer |
| Card clocks | Overclocked: memory offset +1500, core offset +100 |
| Software | Linux, NVIDIA driver 595.112, CUDA 13.1 |

How the cards are plugged in:

| | First card | Second card |
|---|---|---|
| Slot name on the board | `PCIEX16(G4)` | `PCIEX16(G3)_3` |
| Lanes and speed in use | **PCIe 4.0 x16** | **PCIe 3.0 x4** |
| Connected to | The processor directly | The B660 chipset |
| Speed in theory, each way | 31.5 GB/s | 3.9 GB/s |
| Work | Main part of the model, chat memory, the busiest experts | More experts, and part of the work for reading and writing |

- The second slot is as long as an x16 slot but has only 4 lanes. The card itself could use PCIe 4.0 x16.
- There is no direct link between the cards. What they send each other goes through RAM.
- The engine measured 24.7 GB/s from RAM to the first card.
- The working power figures were read once a second with `nvidia-smi` on 28 December, during about 100 minutes of speed tests with one chat, four chats and long chats. A card's average counts only the seconds when it was more than 50% busy. The average for both counts the seconds when the first card was.

## What you need

- Linux on a 64-bit Intel or AMD processor
- Two NVIDIA RTX 30 cards with 12 GB each. Other cards are untested.
- 64 GB of RAM, with about 50 GB free
- About 58 GB of disk space, on an SSD if you can
- The [CUDA Toolkit](https://developer.nvidia.com/cuda-downloads) 13.1 and these packages:

```bash
sudo apt install build-essential cmake ninja-build python3-venv curl patch
```

## The model files (quant)

We use the **MXFP4_MOE** quant of Mistral 5 Nano 95B-A7B Unbound, made by nokeepai: **[download it from Hugging Face](https://huggingface.co/nokeepai/Mistral-5-Nano-95B-A7B-Unbound-GGUF/tree/main/MXFP4_MOE)**.

`./download.sh` gets everything below and checks each file, so you do not need the links. They are here if you want to download by hand:

| File | Size | What it is |
|---|---:|---|
| [Mistral-5-Nano-95B-A7B-Unbound-MXFP4_MOE-00001-of-00002.gguf](https://huggingface.co/nokeepai/Mistral-5-Nano-95B-A7B-Unbound-GGUF/resolve/main/MXFP4_MOE/Mistral-5-Nano-95B-A7B-Unbound-MXFP4_MOE-00001-of-00002.gguf) | 44.93 GB | the model, part 1 |
| [Mistral-5-Nano-95B-A7B-Unbound-MXFP4_MOE-00002-of-00002.gguf](https://huggingface.co/nokeepai/Mistral-5-Nano-95B-A7B-Unbound-GGUF/resolve/main/MXFP4_MOE/Mistral-5-Nano-95B-A7B-Unbound-MXFP4_MOE-00002-of-00002.gguf) | 8.45 GB | the model, part 2 |
| [NemoChonk-Nano-95B-A7B-DMTP5.strata](https://huggingface.co/strata-engine/NemoChonk-Nano-95B-A7B-Preview-Strata/resolve/main/NemoChonk-Nano-95B-A7B-DMTP5.strata) | 1.08 GB | guesses words ahead, which makes writing faster |
| [mmproj-Q8_0.gguf](https://huggingface.co/nokeepai/Mistral-5-Nano-95B-A7B-Unbound-GGUF/resolve/main/mmproj-Q8_0.gguf) | 1.83 GB | reads pictures (optional) |

- **What is in the quant:** by nokeepai's description, the experts keep the 4-bit MXFP4 numbers Mistral released, bit for bit, so they are not rounded a second time. The other layers are 8-bit (Q8_0), and a few small, sensitive ones are 16-bit (BF16).
- **Other quants on that page** (Q3_K_M, Q2_K, IQ2_M, IQ2_XXS) are smaller, but we have not tested them. `NCX_HALF`, which our speeds use, needs the MXFP4 experts.
- **If you download by hand,** put the files in the `model` folder and then run `./download.sh`. It checks them and gets only what is missing, such as the tokenizer.
- **Checked on 28 December 2026:** the files on Hugging Face are still the ones `download.sh` expects.

## Run it

```bash
git clone https://github.com/aryan0078/nemochonk-dual-gpu.git && cd nemochonk-dual-gpu
```

1. Build the engine. This takes 5 to 15 minutes:

   ```bash
   ./setup.sh
   ```

2. Download the model, about 56.3 GB. You can stop and continue. `PICTURES=0 ./download.sh` leaves out the picture file (1.8 GB). To use another drive, add a folder: `./download.sh /mnt/ssd/nemochonk`.

   ```bash
   ./download.sh
   ```

3. Start it. Loading takes about 40 seconds from our internal SSD, and minutes from a slower drive.

   ```bash
   ./run.sh
   ```

4. Open <http://127.0.0.1:8080> to chat, or use the OpenAI-style address `http://127.0.0.1:8080/v1` with the model name `nemochonk`.

The server has no password and only answers your own computer. Think before you change `HOST`.

All settings are in [settings.sh](settings.sh). You can change one for a single start, for example `CHATS=2 ./run.sh`.

## Save idle chats to the disk

```bash
SAVE_CHATS_GB=8 ./run.sh
```

A chat that nobody has used for 2 minutes is then written to the disk as an exact copy and leaves RAM. When it goes on, it is loaded instead of being read again, also after a restart. RAM for idle chats is capped at 1 GiB instead of 4.

- **The files are not encrypted.** Only your own user can open them. They hold the words of your chats, so this is off unless you switch it on.
- They are in `build/chats`, or in the folder in `SAVE_CHATS_DIR`. Use an internal SSD. To delete them, stop the server and remove the folder.
- It never uses more than the size you give, and stops saving when less than 30 GB would stay free (`SAVE_KEEP_FREE_GB`).
- Files that were not used for 7 days are deleted at the next start. Chats under 1,024 tokens are not saved.

## Many requests at once: the Batch API

For work that can wait, send one file with up to 50,000 requests. It works like the OpenAI Batch API:

```bash
curl -s http://127.0.0.1:8080/v1/files -F purpose=batch -F file=@requests.jsonl
```

```bash
curl -s http://127.0.0.1:8080/v1/batches -H "Content-Type: application/json" -d '{"input_file_id": "FILE_ID", "endpoint": "/v1/chat/completions", "completion_window": "24h"}'
```

Each line of the file is one request: `{"custom_id": "a", "method": "POST", "url": "/v1/chat/completions", "body": {"model": "nemochonk", "messages": [...]}}`.

Live chats go first: a batch leaves one place free, or two while others are chatting. A restart goes on where it stopped. Requests and answers are kept in `build/batches` and deleted 7 days after the batch ends.

## Report your hardware

With the server running and nothing else using the cards:

```bash
python3 report.py
```

It takes 2 to 5 minutes, shows your ratings and writes a file in `reports/`. The file holds speeds, short fingerprints of the test answers, the main settings, your cards, processor and RAM, and software versions. It does not hold your name, computer name, address, serial numbers, folders or chats. Open it and look before you share it.

To add your computer to the table, open a [hardware report](../../issues/new?template=hardware-report.yml) and paste the file. Slow results and failures are just as useful.

## What we changed

- **Chats run together.** Up to four chats share each step of the engine, so they no longer take turns. The model's weights are read once for all of them.
- **Longer chats.** Each chat can hold up to 262,144 tokens. To make room, the memory of a chat is stored in 4 bits.
- **The second card follows your chats.** Experts that your chats use often move to the second card, and the least used ones go back to RAM.
- **Both cards read prompts.** They work at the same time, and copies for the next part run while the current part is worked out.
- **Prompts that arrive together are read together.** The engine waits about 0.02 seconds for more prompts, then reads up to four in one pass.
- **Idle chats on the disk** (off by default). Exact copies, written in the background by the slow processor cores, with a checksum that finds damaged files. The idea is from Strata pull request 10580; the code is new, for several chats at once and for chats with pictures.
- **Faster search in long chats.** For each new word, the model picks 2,048 earlier places to look at. That search now runs in parallel on the card, and gives the same places. It starts to matter above about 40,000 tokens.
- **Less RAM.** The word table (0.8 GiB) is read from the model file instead of being kept in RAM.
- **Better use of the processor.** Each helper thread gets a fast core of its own, reads further ahead, and the experts' RAM uses 2 MB pages.
- **Pictures.** Up to four pictures are worked out at once on the first card, with half-precision numbers.
- **Stored system prompts.** The state after a system prompt stays in RAM, so the next chat with the same one does not read it again.
- **Half of each expert on the first card.** Each expert is two matrices. On average only 12% of the second one was used in our count, so the first card keeps the first matrix and reads just the needed columns of the second from RAM. The 200 busiest experts stay whole.
- **Help from the processor.** Eight threads work out part of the experts that are not on a card, while the others are copied. Eight threads also work out the second halves that are in RAM. The engine checks the first results against the card and turns this off if a single bit differs.
- **The exact word matrix is in RAM,** which leaves more room for experts on the first card.
- **Two-step word scoring.** A rough 2-bit scan finds the possible words, and only those get exact scores. If too many are possible, all of them are scored exactly.
- **Tools that arrive during a chat.** Some programs give the model a tool list only when it asks for one with `find_tool`. The model can now call those tools.

The model's weights and their 4-bit format are not changed. Changing `KV` or `TMAX` can change some words, because the sums are rounded differently.

## Fixes

If you installed an earlier copy, run `git pull`, then `./setup.sh` and `./download.sh` again. Only the missing files are downloaded.

Fixed on 26 December 2026:

- **Wrong words in a single chat.** When one chat was running alone at a normal temperature, the engine could pick a word from the wrong row of scores. Several chats at once, and temperature 0, were not affected.
- **Engine restart on long chats.** When a chat needed more card memory than was free, the engine stopped and all chats were lost. It now takes the memory back from idle chats first. If that is not enough, only that one chat gets an error or ends early.

## Limits

- Four busy chats are each much slower than one chat alone. A fifth chat waits for a free place.
- We tested prompts of up to about 156,000 tokens, not the full 262,144. Long chats take card memory away from the experts, so they are slower. If several very long chats do not fit on the card together, one waits.
- Pictures need at least two places for chats (`CHATS=2` or more). The faster picture maths is slightly less exact: in a full-screen screenshot, 9 of 1,705 parts changed noticeably. `NCX_EYES_F32=1` uses the exact, slower maths.
- Prompts that are read together can get slightly different wording than when they are read alone, because the sums are rounded differently. `NCX_GATHER_MS=0` turns off the waiting, but prompts can still share a pass.
- `NCX_HALF` works only with this kind of 4-bit file (MXFP4 experts) and two cards.
- These are speed results only.
- We built this version with `setup.sh` from a clean Strata download, but have not run that build on the cards. The speeds come from our live server, which was built from the same source files.

The patch also contains experiments that are off by default:

- `FAVOUR=1` slightly prefers experts already on a card. It can change answers, and we have not measured it with this version.
- `NCX_DRAW=1` draws the guessed words by chance instead of always taking the likeliest one, also with several chats at once. It does not change which answers are likely. It gave no clear gain for us.
- `NCX_PREFETCH` copies experts early. It was slower for us in an older version.
- `NCX_DFLASH2` guesses words ahead with a separate model file. None of its guesses were right in our test, so do not use it yet.
- `NCX_READ_SUPER=24576` reads long prompts in bigger pieces. Reading was 2 to 10% faster for us, but writing looked 3 to 5% slower in one run.
- `NCX_HEAT_OUT` and `NCX_HEAT_IN` count which experts are used and place them by that count.
- `NEMO_TIME_SLOTS` is the older way, where chats take turns. It needs `CHATS=1`.

## Credits

[Strata](https://github.com/Niko1221/Strata) is by Niko1221 and contributors (MIT). We start from commit `64056e7d`, and nearly all of the engine is their work.

The patch also includes work from these Strata pull requests:

| Pull request | By | What it does |
|---|---|---|
| [11455](https://github.com/Niko1221/Strata/pull/11455) | ppkrol | loads split 4-bit files |
| [10604](https://github.com/Niko1221/Strata/pull/10604) | SvenMeyer | faster processor code |
| [11440](https://github.com/Niko1221/Strata/pull/11440) | SvenMeyer | fixes a hang in the expert pool |
| [11351](https://github.com/Niko1221/Strata/pull/11351) | dankfir | faster exchange between the two cards |
| [11343](https://github.com/Niko1221/Strata/pull/11343) | sankerXD | guessing words ahead with two cards |
| [11597](https://github.com/Niko1221/Strata/pull/11597) and [11598](https://github.com/Niko1221/Strata/pull/11598) | ShualYearot | faster prompt reading |
| [11038](https://github.com/Niko1221/Strata/pull/11038), changed for 4-bit chats | brandostrong | faster attention while reading |
| [11444](https://github.com/Niko1221/Strata/pull/11444) | MEsfits | faster search while reading long prompts |
| [11838](https://github.com/Niko1221/Strata/pull/11838), extended to several chats | abenzerps | drawing the guessed words (off by default) |
| [10580](https://github.com/Niko1221/Strata/pull/10580) | brandostrong | the idea and file layout for chats on the disk |
| [11523](https://github.com/Niko1221/Strata/pull/11523) | alcantaraw | favouring (off by default) |
| [10662](https://github.com/Niko1221/Strata/pull/10662) | oberdfr | the DFlash-2 guesser (off by default) |

The parallel search while writing (`ncx_topk_par.cuh`) comes from a newer version of Strata itself. We connected it to the mode with several chats.

The model is by [Mistral](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview). The [Unbound version](https://huggingface.co/nokeepai/Mistral-5-Nano-95B-A7B-Unbound-GGUF), changed to refuse less, is by nokeepai. It has its own licence, which `download.sh` saves beside it. No model files are in this repository.

This project is not connected to Strata, Mistral, NVIDIA or nokeepai. The code here is under the [MIT licence](LICENSE). Most of it was written with Claude Code.
