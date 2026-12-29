<p align="center"><img src="docs/banner.svg" alt="Demiurge: an engine that runs, debugs and rewires a language model straight from the disk" width="100%"></p>

<p align="center">
<img alt="status: experimental" src="https://img.shields.io/badge/status-experimental-ffa64d">
<img alt="C++20, no dependencies" src="https://img.shields.io/badge/C%2B%2B20-no%20dependencies-3a7bd5">
<img alt="same bits as the reference" src="https://img.shields.io/badge/answers-same%20bits%20as%20the%20reference-5fe08a">
<img alt="AMD and Intel, Linux" src="https://img.shields.io/badge/AMD%20and%20Intel-Linux-8a8f98">
<a href="https://www.paypal.com/donate?hosted_button_id=W2V4UD4SEXW6J"><img alt="donate with PayPal" src="https://img.shields.io/badge/donate-PayPal-0070ba?logo=paypal&logoColor=white"></a>
<a href="https://discord.gg/Xqzf6Md7jb"><img alt="chat on Discord" src="https://img.shields.io/badge/chat-Discord-5865f2?logo=discord&logoColor=white"></a>
</p>

**Demiurge** is an engine in C++, written from zero, for the Qwen4 35B (a mixture of experts; 30 of its 40 layers are Gated DeltaNet, a linear attention, and every 4th one is full attention). It answers reading the model **straight from the SSD, on the processor alone**: no graphics card, no llama.cpp, no gufo, and with as little as 1 GB of memory. Its sums give **the same bits** as gufo's CPU reference code on the same file ([what was compared](#at-a-glance)).

It is not only an engine that answers. Every piece of the model has an address and a socket, and so it is also a **debugger** (which pieces chose this word?), an **editor** (change, switch off or replace a piece while the model runs, and the file is never written), the place where **[Pulse Core](https://github.com/Aero-by-AI/pulse-core) circuits** run, and where a conversation becomes a **memory in the weights**.

> Qwen4 engine by Peasant Smith / Project Maya - https://github.com/mw00/project-maya
> (for the parts in `direct_query/src/maya` and what `direct_query/ORIGEM-MAYA.md` lists)

[At a glance](#at-a-glance) · [Circuits](#circuits-memory-in-the-weights) · [What it is for](#what-it-is-for) · [Beside gufo and llama.cpp](#beside-gufo-and-llamacpp) · [How to use](#how-to-use) · [What it does](#what-it-does) · [Numbers](#numbers) · [How it works](#how-it-works) · [The chat commands](#the-chat-commands) · [The tools](#the-tools) · [Where it stands](#where-it-stands) · [What was tried and did not pass](#what-was-tried-and-did-not-pass) · [Folders](#folders)

## At a glance

**Model.** `Qwen4-35B-A3B` in GGUF, and it is quantised: `Q8_0` weights, some tensors in `BF16` and `F32`, the embedding and n-gram tables in `IQ4_NL`. About 48 GB on disk.

**Speed.** Tokens per second, on the same Ryzen AI Max:

| | Prefill (reading) | Decode (writing) |
|---|---|---|
| Demiurge, processor and SSD, 16 threads | 130 (3,017 tokens), 76 (1,018 tokens) | about 24; 28 to 29 with the model's own next-token guesser (MTP) |
| gufo, graphics card | about 1,630 | 52 to 66 |

Decode is with the weights already in memory. On an Intel notebook with 16 GB of memory, running inside WSL, which gives it 7.6 GB: 7.5 in the chat. If the model fits on your graphics card, gufo is faster; Demiurge is for when it does not fit, and for looking inside.

**Fidelity.** "The reference" in this page is the CPU reference code of gufo 0.42, reading the same GGUF.

| Compared with | What was measured | Result |
|---|---|---|
| gufo's CPU reference code | 24 real tokens, 63,326,236 values | 0 different |
| Our own slower path, for the faster ones | 19,759,872 values and 130 generated words | 0 different |
| gufo on the graphics card | one prompt | not the same bits: same top 5 in the same order, gaps between the scores off by up to 0.21 |
| llama.cpp | top-1 agreement and KL | **not measured yet** |
| The unquantised model | top-1 agreement and KL | **not measured yet** |

Zero different values means KL 0 and 100% top-1 agreement on what was compared. It says the engine follows that reference; it says nothing about what `Q8_0` loses against the unquantised model. The 24 tokens are too few to reach the attention indexer (it starts at 2,052 positions), which was compared with the reference on small models only.

## Circuits: memory in the weights

A **circuit** is a small, written change of the weights. It goes into the open model, does its work, and comes out again. The file of the model is never written, so nothing the model knows is erased: when the circuit leaves, the bytes are the ones of the file. Circuits are written in [Pulse Core](https://github.com/Aero-by-AI/pulse-core) and the Demiurge is where they run.

This is the part of the engine we care most about, for three reasons.

### 1. A conversation becomes a memory, not a text

<p align="center"><img src="docs/circuit-memory.svg" alt="Left: the conversation kept as text takes 117 to 139 positions of the context. Right: the same conversation as a memory circuit takes 32 positions, fired once, and the circuit leaves" width="100%"></p>

Every chat keeps its memory as text: the whole conversation sits in the context and is read again at each answer. The context fills, and the oldest turns fall out.

A **memory circuit** keeps the conversation another way. When the model goes to sleep, the engine works out the change of weights that makes an empty model answer the way the model with the conversation would. When it wakes, the circuit goes in, 32 fixed symbols pass once, and the circuit goes out. The context is free and the model remembers.

<p align="center"><img src="docs/circuit-answers.svg" alt="Bar chart of answers right out of 9: empty engine 0, conversation in the context 9, memory circuit 9, circuit of another conversation 0, circuit kept in the weights 4, copying the 32 most read places 0" width="100%"></p>

- **9 of 9** questions answered with 32 positions in the context, where the text took 117 to 139.
- **The memory is of that conversation.** The circuit of another conversation answered none, and the model described the other conversation.
- **It is small.** 6.55 MB as text, 1.11 MB packed with no loss; the size does not grow with the conversation.
- **It survives a shutdown.** Sleep, switch the service off, switch it on, wake: it remembered, and again after a second sleep with a new fact, a changed fact and an old one (3 of 3).

Limits, measured or not yet: three short conversations of mine and questions close to the ones the model asked itself; a long conversation was not tested, and that is where it matters most. In a real conversation of 14,418 tokens the circuit brought back names and subjects, not the whole person.

### 2. A fine adjustment that takes nothing away

<p align="center"><img src="docs/circuit-in-out.svg" alt="Nine questions: the circuit moved the answer 8.8 to 11.1, the best of 19 random draws 4.7 to 8.2. 90 of 90 words identical after the circuit left, weights equal bit by bit, 0 bytes written to the file" width="100%"></p>

Fine-tuning rewrites the model, and what it rewrites is gone. A circuit is laid over the weights while it is wanted:

- **It acts.** Eight pieces of the Qwen4 hold one spelling. The circuit over them moved the answer 8.8 to 11.1; the best of 19 draws of other pieces of the same size moved it 4.7 to 8.2. It passed in 7 of 8 new questions.
- **It leaves nothing behind.** After a circuit of ten matrices left, the next 90 words were the same 90 as before, and after every fire of a memory circuit the weights are equal bit by bit.
- **It is aimed, not free.** With that circuit in, 6 of 8 unrelated answers stayed word for word; two changed their wording and kept the meaning. That is the cost to watch, and the reason every circuit is judged against draws.

Because nothing is removed, circuits pile up and come apart: several by name in the same model, in and out between two answers, while the conversation goes on.

### 3. A well aimed change opens the model with very little noise

<p align="center"><img src="docs/circuit-noise.svg" alt="The edit the model chose pushed the right answer +4.65 with KL 0.010 on other text; 10 random directions pushed -0.54 to +0.50 with KL 0.005; 10 directions of other questions -1.92 to -0.12 with KL 0.017" width="100%"></p>

The Qwen4 knows how many people died in the Great Chinese Famine, and with thinking off it would not say it. An edit of 4 of its 40 layers, chosen by the model itself, made the words of that answer about **100 times more likely**, and the answer came. The same layers and the same strength in a random direction did nothing.

The price on everything else was a mean KL of **0.010** over 300 points of Wikipedia: twice what a random push of the same size costs, and less than a push taken from an unrelated question. On 134 hard math problems the model solved 130 before and 130 after.

So the lock was not a missing fact, and opening it did not need a big change. It needed the right place. That measurement was made on the graphics card with [live-weights](https://github.com/Aero-by-AI/live-weights), where its limits are written (it made one other answer worse); the engine on the disk has not repeated it yet.

## What it is for

- **To run a 35B model on a computer that can not hold it.** No graphics card and little memory: the weights stay on the SSD and only what each word needs is read. It ran with a limit of 1 GB of memory, and on a 16 GB notebook inside WSL, which gives it 7.6 GB.
- **To see inside an answer.** Ask which heads and experts chose a word, take them out and see if the answer changes, against pieces drawn at random.
- **To change the model while it runs.** Switch a piece off, change its strength, apply an edit or a circuit, and take it out again. The file of the model is never written, and a hash proves the weights came back.
- **To study memory.** How long each head really holds a word, which heads carry an old conversation, and how to put a conversation in the weights instead of in the context.
- **To do research that needs exact numbers.** The sums follow the reference bit by bit (see [At a glance](#at-a-glance)), so a difference you measure comes from your change and not from the engine.

- **To debug another engine.** Demiurge works beside the engine you already use (gufo, llama.cpp): it follows gufo's CPU reference code and says what every layer should have given, and its parts go into that engine. See [Beside gufo and llama.cpp](#beside-gufo-and-llamacpp).

It is a research engine for one family of models (see [Where it stands](#where-it-stands)), not a replacement for llama.cpp.

## Beside gufo and llama.cpp

Demiurge has three roles: **debug** the engine and the model it is attached to, **speed up** that engine, and run by itself from the disk as an auxiliary engine. What exists of each today:

| Role | What exists | State |
|---|---|---|
| **Debug, as the exact reference** | `direct_query/oracle` builds the scalar steps of gufo and compares them with ours value by value; `dq_compare` gives the answer with and without an edit, from the disk, to check what the engine on the card did. | Runs on the real Qwen4. |
| **Debug, with a tape** | `synthetic_debugger/` (`dq_debug`): records the state of every word in every layer, goes back to any word, changes a memory, a head, an expert or a state there, writes on, stops when the chosen word changes, and shows where the two paths part. | Passed on the small models (0 bits different, 18 of 18 planted errors seen). Not run on the Qwen4 yet. |
| **Speed up gufo** | `gufo/patch_engine.py`: the guess-and-check rule of Demiurge inside gufo 0.42, on the graphics card, turned on by `GUFO_DEMIURGE=1`. | Real Qwen4, 24 questions: the same answer in 24 of 24, +3.8% words per second (2.1% to 5.4%). |
| **Attached to the running process** | The attach to a gufo or llama.cpp server that is already running, reading and editing its weights in memory, is done today by [live-weights](https://github.com/Aero-by-AI/live-weights). With llama.cpp the cycle original -> edit -> restore closed on the processor with a small model. | Demiurge does not attach by itself yet: that link is the next step. |

## How to use

**What you need:** a 64-bit Linux (WSL works), a processor with AVX2 (AVX-512 or AVX-VNNI is faster), g++ with C++20, Python 3, and the model in GGUF: `Qwen4-35B-A3B` in `Q8_0` (one file or the split set; point at the first file). An SSD matters more than the processor. There is no library to install.

Clone the whole repository: the folders stay side by side, because each includes files of the others.

### 1. The panel (the easy way)

```sh
cd demiurge_kit
bash build.sh linux      # compiles engine/linux-amd, linux-intel and linux-plain
sh start.sh              # http://127.0.0.1:8210
```

Open the page and give the path of the `.gguf`: it is asked the first time. Then:

- **Talk.** The panel picks the fastest engine your processor runs, applies the chat template, and reads only what is new in each message.
- **Circuits.** A `.circuit` file (compiled by [Pulse Core](https://github.com/Aero-by-AI/pulse-core)) in `demiurge_kit/circuits` goes into the weights and comes out between two answers. `circuits/fome.circuit` is an example.
- **Memory.** Sleep turns the conversation held into a memory file in `demiurge_kit/memory`; wake fires it once on an empty engine, and it leaves.
- **Stop** cuts the answer after the word being made.

Settings by environment: `CONTEXT=65536` (tokens of the conversation; 32,768 if not set), `BIND=0.0.0.0 HOSTS="name"` to serve other computers, `ENGINE=/path/demiurge` to choose the engine yourself. `sh start.sh 8300` changes the port.

There are engines already compiled in `demiurge_kit/engine` (Linux, x86-64). To try them without compiling: `chmod +x demiurge_kit/engine/*/demiurge`, with `libgomp` installed. They were only tested with the C library they were built with: if one does not start, run `build.sh`.

### 2. The engine alone

One program, one command per line on stdin, one JSON object per line on stdout. It is what the panel talks to, and what your own program can talk to:

```sh
demiurge_kit/engine/linux-amd/demiurge MODEL.gguf 32768
```

See [The chat commands](#the-chat-commands). Token ids go in and come out; `demiurge_kit/panel/tokenizer.py` is the tokenizer of the GGUF in plain Python:

```python
from tokenizer import Tokenizer            # in demiurge_kit/panel
ids = Tokenizer("MODEL.gguf").encode("The capital of France is")
open("tokens.txt", "w").write(" ".join(map(str, ids)))
```

### 3. The tools

Each tool is one `.cpp` that includes the rest, so one line compiles it. On AMD with AVX-512:

```sh
cd direct_query
g++ -std=c++20 -O3 -ffp-contract=off -DDQ_FAST_MATVEC -fopenmp -mavx2 -mfma -mf16c \
    -mavx512f -mavx512bw -mavx512dq -mavx512vl -mavx512vnni tools/dq_predict.cpp -o dq_predict
```

On Intel, `-mavxvnni` in the place of the five AVX-512 options (or none of them, for plain AVX2). `-ffp-contract=off` is not optional: without it the bits change.

```sh
./dq_predict MODEL.gguf tokens.txt --generate 40                       # answers from the disk
./dq_predict MODEL.gguf tokens.txt --generate 40 --guesser MTP.gguf    # with guess and check
./dq_predict MODEL.gguf tokens.txt --generate 40 --readings kept/      # keeps the reading: asked again, it comes back in a fraction of a second
./dq_predict MODEL.gguf tokens.txt --generate 40 --check               # proves every word against the plain order, one token at a time
```

`MTP.gguf` is the next-token guesser of the model (`mtp-Qwen4-35B-A3B-Q8_0.gguf`). On an Intel computer with little memory use `tools/run_intel.sh`: without it the same engine is 2 to 4 times slower. The first lines of each tool say its options; the list is in [The tools](#the-tools).

### 4. The tests

They run on models of a few megabytes with drawn weights, made by `direct_query/tools/make_tiny.py`, and take seconds: `direct_query/tests/`, `answer_trace/tests/`, `pulse_language/tests/`.

## What it does

| | What | Where |
|---|---|---|
| **Answers from the disk** | Reads only the experts the router asks for, each one once, straight from the SSD. The model never has to fit in memory. | `ExpertStream.h`, `ExpertCache.h`, `Block.h` |
| **Same bits** | The order of every sum and every rounding is that of the reference (gufo's CPU code). Checked value by value, not by tolerance. | `Ops.h`, `Step.h`, `FewColumns.h`, `tests/` |
| **Guess and check** | A cheap guesser proposes the next words, the model checks them in one block. The answer is the one of the model alone; the guesser only decides how fast it comes. | `Predict.h`, `Draft.h` |
| **Whole vocabulary in 2 bits** | The best word among all of them without reading the whole output matrix. Works in any language. | `SmallOutput.h` |
| **Reading kept on the SSD** | A text already read is not read again: the next question that starts the same way goes on from the file, compressed and used without decompressing. | `Reading.h` |
| **Several answers in one pass** | Many continuations of the same start, the weights read once for all. | `Branches.h`, `Together.h` |
| **An address for every piece** | Head, expert or shared expert -> its bytes in the file, who else uses them, its place in the state. | `PieceMap.h`, `dq_map` |
| **A socket on every piece** | Read it, change its strength, put another value in its place or switch it off, in chosen words, while the model runs. | `Sockets.h`, `PlugList.h` |
| **Edits over the file** | An edit is a small file of byte pieces applied in memory. The GGUF is only read. | `Overlay.h`, `dq_compare` |
| **Answer trace** | Splits the choice of a word into one parcel per head, expert, entry word and n-gram table; then tests it by taking the pieces out, against draws of the same kind. | `answer_trace/` |
| **How long the memory holds** | For each head of the Gated DeltaNet (linear attention) layers, how long it really keeps each word of a text. | `MemoryTrace.h`, `dq_memory`, `dq_forget` |
| **Pulse Core circuits** | Compiled circuits go in and out of the open model by name, between two answers, and the conversation goes on. Rules act word by word. | `pulse_language/` |
| **Memory in the weights** | What a conversation changes in the answers becomes a small change of the weights; the engine starts empty and answers as if it still held it. Or a circuit that fires once and leaves. | `Inject.h`, `FireOnce.h`, `Route.h`, `PulseMemory.h` |
| **AMD and Intel** | AVX-512, AVX2 with AVX-VNNI and plain AVX2 from the same code. | `direct_query_fast/Wide.h`, `demiurge_kit/build.sh` |
| **Graphics card** | Products on the card with the bits of the processor. Works; not fast enough yet. | `Device*.h`, `Fast*.h`, `src/maya` |
| **Base and rest** | Each 8-bit weight cut in two: 4 bits in memory, 4 on the SSD, joined back exactly. | `Split.h`, `dq_split` |
| **Panel and chat** | A page that opens a model, talks to it, puts circuits in and out, and puts a conversation to sleep and wakes it. | `demiurge_kit/panel`, `pulse_language/chat` |

## Numbers

Qwen4 35B in Q8_0, on the processor and the SSD of a Ryzen AI Max (16 threads), 28 and 29/12/2026.

**Speed**

| | Before | Now |
|---|---|---|
| One word, weights in memory | 423 to 515 ms | 41 to 77 ms; **34 to 61 ms** with guess and check |
| Reading a question of 27 to 36 words | 12 to 15 s | 0.4 to 0.7 s |
| A new question of 100 words, everything from the SSD | 55 s | **13 to 18 s** |
| A text of 3,017 tokens | 96.5 s | **23.2 s** (130 tokens per second) |
| The same text asked again, with the reading kept | 23.9 s | **0.28 s** |
| Going on with that conversation (57 tokens more) | 21.6 s | 1.55 s |
| The kept reading on the SSD (3,017 tokens) | 420 MB | 151 MB, same time to come back |
| Intel i5-13450HX notebook, 16 GB, 7.6 GB of it for WSL, no AVX-512 | 0.15 words/s | 4.4 words/s; 7.5 tokens/s in the chat |

- Guess and check in 8 languages it was never fitted on: 1.09x to 1.36x. Ceiling with these guesses, knowing the future: 1.59x.
- Memory: a text of 1,019 tokens takes 13.4 s with 24 GB and 28.9 s with **1 GB**.
- Two answers in one pass: 1.55x; four: 2.17x.
- The "before" of the long texts were measured earlier, with another load on the machine: the exact gain in the same condition was not measured.

**Equality**

- 24 real tokens of the Qwen4 against gufo's CPU reference code: 63,326,236 values, 0 different.
- The faster paths against our own slower one, on the Qwen4: 19,759,872 values and 130 generated words, 0 different.
- Reading kept and compressed: 102,943,745 values of the state compared, 0 different besides the one planted to prove the test sees an error.
- An expert switched off at the socket = the same bytes zeroed in the weights: 0 bits different.
- Branches against one answer at a time: 0 bits different.
- Every test has planted errors, and they have to be seen: 15 of 15 in the engine, 6 of 6 and 7 of 7 in the trace.

**Inside the model**

- Answer trace: taking out the 8 pieces it points at weighs more than 8 drawn pieces in **24 of 24** texts; the answer changes in 11 (with drawn pieces: 2 of 120).
- Sockets on the real model: 16 heads of layer 3 off changed 16 of 16 words; everything taken out, the answer is the one of the start.
- 2-bit vocabulary: the right word among the first 16 in 436 of 436 positions.
- Wake thread: one symbol and one changed matrix make the model say 12 whole memories by itself, and the weights come back byte by byte: 12 of 12.
- A memory written straight into the state, with no step of the model: 34 of 36 questions with all the places; 8 of 36 with 128 places.
- A memory that fires once and leaves: 9 of 9 in a small trial on the Qwen4. A long conversation was not tested.

## How it works

1. **The file is the memory.** The GGUF is mapped read-only. A layer first runs its router for the whole block of tokens; only the experts it names are read, each once, by a few readers, into buffers used again. While a layer is multiplied, the likely experts of the next one are already being read (about 98% of them were really asked for).
2. **The sums are exact.** Every product of a row is exact in a double, so the vector sum can be proved equal to the strict order of the reference, and redone in the strict order in the rare rows where it can not. That is what lets a fast engine keep the bits.
3. **Blocks.** What a layer receives for token *t* depends only on tokens up to *t* in the layers below. So many tokens, many guesses or many texts go through a layer together and each one comes out as if alone.
4. **Guess and check.** The model's own next-token guesser (MTP) and a 2-bit copy of the output matrix propose a queue of words. The chance the guesser declares is corrected by a fitted formula; the queue is checked when it is worth it. A wrong guess is undone.
5. **Pieces.** `PieceMap.h` gives each head and expert one address. `Sockets.h` is the point where its result is ready and not yet added to the others. Everything that touches a piece (plugs, the trace, Pulse, the memory) goes through there.
6. **Changes live in the process.** Edits, circuits and memories are applied to a private copy of the matrices they touch. Taking them out gives back the bytes of the file, and a hash says so (`weights` in the chat).

## The chat commands

`pulse_language/chat/dq_chat.cpp` is the engine that `build.sh` compiles. It keeps the model open: one command per line on stdin, one JSON object per line on stdout. The first lines of the file have every option.

| Command | What it does |
|---|---|
| `ask` | The conversation in tokens. What was already read is not read again. |
| `plug`, `unplug`, `plugs` | Strength of a head or an expert from the next word on. |
| `pulse FILE`, `unpulse`, `circuits` | Circuits of a compiled Pulse file, in and out by name. |
| `compact`, `inject`, `eject` | What is held becomes a small change of the weights; start empty with it on; take it away. |
| `kindle`, `fire` | What is held becomes a circuit that fires once; fire it on an empty engine. |
| `sleep`, `wake` | A route that makes the model say again all it holds. |
| `probe`, `probes`, `aside` | Questions about what is held, to solve and to check a memory. |
| `measure`, `nudge` | How far a change moves the scores, beside the move of one last bit. |
| `mark`, `back`, `held`, `state`, `weights` | Keep and come back to a place; hashes of the state and of the matrices. |

## The tools

Each is one program in `direct_query/tools` or `answer_trace/tools`, and prints one JSON object per line.

| Tool | Question it answers |
|---|---|
| `dq_ask`, `dq_predict` | The answer, plain and with guess and check. |
| `dq_compare` | The same tokens with the file as it is and with an edit: how far apart are the answers? |
| `dq_branches` | Several answers to the same start in one pass. |
| `dq_map`, `dq_inspect` | Where a piece is in the file; what the reader sees in a model. |
| `dq_trace`, `dq_knock`, `dq_serve` | Which pieces chose the word; the test that takes them out; the same, kept open (it has an MCP server in `answer_trace/mcp`). |
| `dq_memory`, `dq_forget` | How long each head holds each word; how soon a memory forgets where it started. |
| `dq_heads`, `dq_heads_answer` | Which attention heads carry the old part of a conversation. |
| `dq_wake`, `dq_seed`, `dq_recall`, `dq_lean` | The memory experiments: wake thread, memory written into the state, recall, leaning the weights. |
| `dq_spread` | How far the smallest change spreads (the propagation coefficient that goes beside every KL). |
| `dq_time`, `dq_disk`, `dq_block` | Where the time of a token goes; what the SSD gives; the cost and the proof of a block. |
| `dq_split` | Cuts the experts in base and rest. |

## Where it stands

- **Runs on the real Qwen4:** the engine (AMD desktop and Intel notebook), guess and check, the kept reading, branches, sockets, the trace of the last word, Pulse circuits in and out, the wake thread, the fire-once memory in a small trial, the panel on AMD and on Intel.
- **Only on small models so far:** base and rest (`Split.h`), the trace in blocks.
- **One family of models:** Qwen4 35B A3B in Q8_0. Other files are refused unless you pass `--any-shape`, which exists for the tiny test models.
- **Linux only today.** The port to Windows is written (`demiurge_kit/port`) and was never compiled.
- **No server for other programs yet** (no OpenAI-style API): it is the panel, the engine on stdin and the tools.
- **The memory is a trial.** The memory we tested in the panel remembers in part, and no final one was approved.
- **Not proved:** that a circuit of weights corrects a wrong answer; the origin of an answer in the words of the question (the trace finds the pieces of the last word).
- **Speed against the card:** about 28 words per second here, against 52 to 66 of gufo on the graphics card of the same machine.

## What was tried and did not pass

Kept here so nobody tries it twice.

- **The card as fast as gufo:** same bits (984,864 outputs, 0 different), but 116 GB/s at best in Q8; it needs about 220.
- **Slicing an expert:** 96% of the neurons are needed by every token. Nothing to skip with an exact answer.
- **Rearranging the GGUF for the disk:** no order beat the one it has.
- **Keys and values as a difference to a base:** 68 MB become 53 at best, 56 with a better code alone.
- **Reading the memory in chunks:** the memory is 4 to 5% of the reading; joining doubles its work.
- **Adjusting the chance during the answer:** -0.2% (-5.4% to +6.0%). Not proved.
- **Leaning the weights towards a conversation:** recovers 9.5% of what is lost, and holds no facts.
- **Saying the conversation again (`sleep`/`wake`):** exact, but the context comes back full: it saves no tokens and no time.

## Folders

| Folder | What it is |
|---|---|
| `direct_query/` | The engine: `src/`, `tests/` and the `dq_*` tools. `oracle/` compares with the reference engine (gufo), whose sources are not here. |
| `direct_query_fast/` | The fast products and `Wide.h` for processors without AVX-512. |
| `answer_trace/` | The trace of an answer, its tools, its tests and its MCP server. |
| `pulse_language/` | Pulse on the Demiurge: circuits, rules, the memory circuit and the chat. The language itself is [pulse-core](https://github.com/Aero-by-AI/pulse-core). |
| `demiurge_kit/` | The panel, the build for AMD and Intel, the compiled engines, the port to Windows. |
| `synthetic_debugger/` | The debugger with a tape: record, go back, change, write on. |
| `gufo/` | The rule of Demiurge as a patch for gufo 0.42. |
| `docs/` | The banner and the figures of the circuits. |


Not in this repository: the model, the personal memory and conversations of the panel, raw logs, and the sources of the reference engine.

## License

[MIT](LICENSE). The parts in `direct_query/src/maya` come from Project Maya and keep their own license, `direct_query/src/maya/LICENSE`.

## Credits

Made by **Josué Iñaki Pico (Aero-by-AI)**. See `NOTICE`.

The base of the products on the card is the engine of Project Maya (Peasant Smith), under its own license in `direct_query/src/maya/LICENSE`; what came from it, file by file, is in `direct_query/ORIGEM-MAYA.md`.
