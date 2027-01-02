<p align="center"><img src="docs/banner.svg" alt="Demiurge: an engine that runs, debugs and rewires a language model straight from the disk" width="100%"></p>

<p align="center">
<img alt="status: experimental" src="https://img.shields.io/badge/status-experimental-ffa64d">
<img alt="C++20, no dependencies" src="https://img.shields.io/badge/C%2B%2B20-no%20dependencies-3a7bd5">
<img alt="same bits as the reference" src="https://img.shields.io/badge/answers-same%20bits%20as%20the%20reference-5fe08a">
<img alt="AMD and Intel, Linux" src="https://img.shields.io/badge/AMD%20and%20Intel-Linux-8a8f98">
<a href="https://www.paypal.com/donate?hosted_button_id=W2V4UD4SEXW6J"><img alt="donate with PayPal" src="https://img.shields.io/badge/donate-PayPal-0070ba?logo=paypal&logoColor=white"></a>
<a href="https://discord.gg/Xqzf6Md7jb"><img alt="chat on Discord" src="https://img.shields.io/badge/chat-Discord-5865f2?logo=discord&logoColor=white"></a>
</p>

<a id="about-the-method"></a>

## About the method: exploratory experimentation

The studies and tests in this repository are done by *exploratory experimentation*: they start from an initial concept, not from ready-made theory, and follow what the experiments show. You cannot reach a completely new place with a manual that already tells you what the road is like and how it works.

So you will find fanciful names and analogies inside scientific parts, sometimes for things that already have a technical name. Here, for example, a *memory circuit* is a set of weight changes that stands in for the text of a conversation, and *sleep* is the step that works it out. The name shows how the idea was explored. What supports each result is the measurements, controls and limits written next to it.

## What happens when you give an AI a laboratory inside another AI?

Tell your agent: *"Find out why Qwen4 chose that word. Then try to prove yourself wrong."*

<p align="center"><img src="docs/agent-debugs-qwen4.gif" alt="An AI agent asks why Qwen4 answered Ankara. It traces 52,441 pieces, suspects three experts, takes each out and clears one of them. Without the other two, the lead of Ankara over Istanbul falls from 14.8 to 6.3; five random pairs leave it at 15.3 to 16.2. Without 16 pieces the lead is 0.3 and the model still says Ankara." width="100%"></p>
<p align="center"><sub>A real session, drawn from <a href="docs/agent-session.jsonl">its log</a>. One question, picked from 12 for its large drop; only the next word was tested. The answer got weaker, it did not change.</sub></p>

<p align="center"><img src="docs/architecture.svg" alt="Architecture of Demiurge: a question enters by the panel, MCP, a program or a tool; the engine goes on from a kept reading, guesses words ahead and checks them in one pass through 40 layers; each layer mixes 4 streams, runs a linear memory or full attention, and 8 of 256 experts read from the SSD; sockets on every head and expert are where the tools look inside and where changes go in and out" width="100%"></p>

**Demiurge** gives it the tools to do that, over MCP, on a real 35B model:

1. **It listens.** The agent gives Qwen4 a text and sees the next words it is considering.
2. **It finds the suspects.** Every attention head and every expert has an address. The agent asks which of them pushed for one word against another.
3. **It pulls them out.** The suspects are switched off and everything after them reacts: the model decides again without them.
4. **It doubts itself.** The same is done to pieces drawn at random. If those weigh as much, the suspect was innocent.

Nothing is written to the model: its file is only read. [Connect your agent](#connect-your-agent).

You can go in by hand too. Switch a piece off in the middle of a conversation, change its strength, put in a circuit written in [Pulse Core](https://github.com/Aero-by-AI/pulse-core), a language made for this, and take it out again: the weights come back bit for bit.

Underneath is an inference engine in C++, written from zero for the Qwen4 35B, whose sums give **the same bits** as gufo's CPU reference code on the same file, when both are compiled in the same way ([what was compared](#at-a-glance)). It needs no graphics card, no llama.cpp and no gufo; if there is a card, it [uses it too](#with-a-graphics-card). And since it reads the model straight from the SSD, the computer you already have may be enough: it has run with 1 GB of memory.

> Qwen4 engine by Peasant Smith / Project Maya - https://github.com/mw00/project-maya
> (for the parts in `direct_query/src/maya` and what `direct_query/ORIGEM-MAYA.md` lists)

[Connect your agent](#connect-your-agent) · [At a glance](#at-a-glance) · [Update by update](#update-by-update) · [Circuits](#circuits-memory-in-the-weights) · [What it is for](#what-it-is-for) · [Beside gufo and llama.cpp](#beside-gufo-and-llamacpp) · [Four agents at once](#four-agents-at-once-with-gufo-inside) · [Against llama.cpp](#against-llamacpp) · [How to use](#how-to-use) · [What it does](#what-it-does) · [Numbers](#numbers) · [How it works](#how-it-works) · [The chat commands](#the-chat-commands) · [The tools](#the-tools) · [Where it stands](#where-it-stands) · [What was tried and did not pass](#what-was-tried-and-did-not-pass) · [Folders](#folders)

## Connect your agent

Any agent that speaks MCP can use it. The server runs on the Linux machine that has the model. Compile the engine of the trace, here for AMD with AVX-512:

```sh
cd answer_trace
g++ -std=c++20 -O3 -ffp-contract=off -DDQ_FAST_MATVEC -fopenmp -mavx2 -mfma -mf16c \
    -mavx512f -mavx512bw -mavx512dq -mavx512vl -mavx512vnni tools/dq_serve.cpp -o dq_serve
```

On Intel, change the options as in [The tools](#3-the-tools). Then give your agent this server, with full paths (in Claude Code: `claude mcp add answer-trace -- ` and the same line):

```sh
python3 /path/demiurge/answer_trace/mcp/server.py /path/demiurge/answer_trace/dq_serve /path/MODEL.gguf
```

| Tool | What the agent gets |
|---|---|
| `trace_read` | Reads a text and gives the 10 likeliest next words. |
| `trace_word` | Which pieces made one word beat another. These are suspects, not proof. |
| `trace_test` | Takes pieces out: together, one by one, and 5 draws of pieces of the same kind to compare. |
| `trace_status` | Whether the engine is open, the free memory and the load of the machine. |

**Where it stands.** The server has answered on the real Qwen4. One whole investigation by an agent is recorded, the one [at the top](docs/agent-session.jsonl): a single question, picked from 12. `trace_test` takes pieces out of the last word only, and a reading takes the whole processor for seconds to minutes.

## At a glance

**Model.** `Qwen4-35B-A3B` in GGUF, a mixture of experts: 30 of its 40 layers are Gated DeltaNet, a linear attention, and every 4th one is full attention. It is quantised: `Q8_0` weights, some tensors in `BF16` and `F32`, the embedding and n-gram tables in `IQ4_NL`. About 48 GB on disk.

**Speed.** Tokens per second, on the same Ryzen AI Max+ 395:

| | Prefill (reading) | Decode (writing) |
|---|---|---|
| Demiurge, processor and SSD, 16 threads | 130 (3,017 tokens), 76 (1,018 tokens) | with all the weights already in memory: about 24; 28 to 29 with the model's own next-token guesser (MTP) |
| Demiurge, the panel, no card, 10 GB of cache, its first two answers after opening | not measured with a long text | 7.4 to 10.0 |
| Demiurge, with the experts stored on the card | 150; 194 when compiled for this processor | 17 to 22 |
| llama.cpp b13304, whole model on the card (Vulkan) | 1,085 | 41 to 61 |
| gufo 0.42, whole model on the card | 3,157 | 64 to 97 |

The last three rows are of 01/01/2027: a text of 1,910 tokens for the reading, and for the writing four tasks with the program already warm; llama.cpp and gufo used the guesser. On an Intel notebook with 16 GB of memory, running inside WSL, which gives it 7.6 GB: 7.5 in the chat; with 10 GB for WSL, 8.2 to 8.4, and the same tasks finish 1.7 to 2.0 times sooner than in llama.cpp on that notebook ([the comparison](#against-llamacpp)). If the model fits on your graphics card, gufo and llama.cpp are faster; Demiurge is for when it does not fit, and for looking inside.

**Fidelity.** "The reference" in this page is the CPU reference code of gufo 0.42, reading the same GGUF.

| Compared with | What was measured | Result |
|---|---|---|
| gufo's CPU reference code | 24 real tokens, 63,326,236 values | 0 different |
| Our own slower path, for the faster ones | 19,759,872 values and 130 generated words | 0 different |
| gufo on the graphics card | one prompt | not the same bits: same top 5 in the same order, gaps between the scores off by up to 0.21 |
| llama.cpp, processor only | 9,180 positions in windows of 512 tokens, and 4,094 in windows of 4,096 | the same first word in 93.1% and 95.3%; mean KL 0.030 and 0.017 |
| The unquantised model | top-1 agreement and KL | **not measured yet** |

**Same bits holds for the same build.** In that comparison the engine and the reference were compiled by the same compiler on the same system. The engines that come compiled in `demiurge_kit/engine` were made elsewhere (g++ 13 on Ubuntu 24.04) and were not compared with the reference: on 3 of 4 tiny test models their state differs in some bits from the one of the same code compiled with gcc 16. We suspect the math library of the system, and did not prove it. How much it moves the scores of the Qwen4 was not measured. For exact work, compile it yourself and use one build for everything you compare.

Zero different values means KL 0 and 100% top-1 agreement on what was compared. It says the engine follows that reference; it says nothing about what `Q8_0` loses against the unquantised model. The 24 tokens are too few to reach the attention indexer (it starts at 2,052 positions), which was compared with the reference on small models only.

The llama.cpp numbers need a scale. Flipping one last bit after layer 0 in Demiurge itself already changes the first word in 7.25% of the positions, with a mean KL of 0.026 (510 positions, windows of 512). Against llama.cpp it is 6.9% and 0.030. By the limits written before the run, the first word passes and the KL is inconclusive: a little above its limit of 0.026. Where the first word leads by more than 2, the two engines differ in 0.11% of the positions. This does not say which engine is closer to the original model: that needs the unquantised one.

## Update by update

<p align="center"><img src="docs/updates.svg" alt="The updates of Demiurge from December 28 to January 1, one row each, with the time or the speed before and after. Writing: only the needed columns are multiplied 10x, guess and check (mtp) 1.1 to 1.4x, several answers in one pass 1.6 and 2.2x, its own cache of experts, and a guess of the route 1.7x, the cache forgets sooner what is no longer used 1.8x, cache of 6 gb in the place of 3.4 1.1 to 1.2x, output matrix on the nvidia card 1.06x, linear layers on the nvidia card 1.1x, the cache gives memory back when another program needs it 1.2x, amd card for the output and linear layers, larger cache 2.2x, cache of 10 gb in the place of 6 1.5 and 1.6x, experts stored on the card 2.6x. Reading or coming back: the reading is kept on the ssd 85x, attention in blocks of 64 3x, it learns from use 9.7x, the question also takes its experts from the card 4.2x, compiled for its processor, one thread on each core 1.4x." width="100%"></p>

What each change of the engine gave, measured when it was made, on the Qwen4 35B (`Q8_0`, or the 4-bit file where it says so). The rows are of different computers, lengths of answer and places of the weights, so **they do not multiply and the numbers of one row are not to be compared with those of another**: on the AMD desktop the weights were all in memory on December 28, and from the 29th most tests have the experts coming from the SSD.

<details><summary>The same in a table, with the start and this version</summary>

| Day | What changed | Where and how | Before | After | Gain |
|---|---|---|---|---|---|
| Dec 27 | The first words | AMD desktop, processor, one thread | | 3.2 to 3.7 s a token | |
| Dec 28 | Only the needed columns are multiplied | AMD desktop, processor, weights in memory | 423 to 515 ms a word | 41 to 77 ms | 10x |
| Dec 28 | Guess and check (MTP) | AMD desktop, processor, weights in memory | 41 to 77 ms a word | 34 to 61 ms | 1.1 to 1.4x |
| Dec 28 | The reading is kept on the SSD | AMD desktop, the same 3,017 tokens asked again | 23.9 s | 0.28 s | 85x |
| Dec 28 | Several answers in one pass | AMD desktop, processor, 2 and 4 answers together | 41.4 ms a word | 26.6 and 19.1 ms | 1.6 and 2.2x |
| Dec 28 | Its own cache of experts, and a guess of the route | Intel notebook, processor, 300 tokens | 4.43 tok/s | 7.46 tok/s | 1.7x |
| Dec 29 | The cache forgets sooner what is no longer used | AMD desktop, experts from the SSD, 1,066 tokens | 2.9 tok/s | 5.1 tok/s | 1.8x |
| Dec 29 | Cache of 6 GB in the place of 3.4 | Intel notebook, with more memory for WSL | 7.14 tok/s | 8.16 to 8.41 tok/s | 1.1 to 1.2x |
| Dec 30 | Output matrix on the NVIDIA card | Intel notebook, clock of the card locked | 8.43 to 8.50 tok/s | 9.00 tok/s | 1.06x |
| Dec 30 | Attention in blocks of 64 | Intel notebook, 4-bit file, that step alone, 1,910 tokens | 10.2 s | 3.4 s | 3x |
| Dec 30 | Linear layers on the NVIDIA card | Intel notebook, 4-bit file, three tasks | 12.0, 11.5, 10.1 tok/s | 13.4, 12.7, 11.2 tok/s | 1.1x |
| Dec 31 | The cache gives memory back when another program needs it | Intel notebook, 4-bit file, during the squeeze | 6.95 tok/s | 8.59 tok/s | 1.2x |
| Dec 31 | AMD card for the output and linear layers, larger cache | AMD desktop, one question, 16 tokens | 1.34 tok/s | 2.99 tok/s | 2.2x |
| Dec 31 | Cache of 10 GB in the place of 6 | AMD desktop, two answers of 200 tokens | 3.87 and 2.09 tok/s | 5.65 and 3.31 tok/s | 1.5 and 1.6x |
| Dec 31 | It learns from use | AMD desktop, a conversation of 1,691 tokens opened again | 22.2 s | 2.3 s | 9.7x |
| Jan 1 | Experts stored on the card | AMD desktop, second answer of a conversation | 5.55 tok/s | 14.24 tok/s | 2.6x |
| Jan 1 | The question also takes its experts from the card | AMD desktop, second question of a conversation | 6.04 s | 1.43 s | 4.2x |
| Jan 1 | Compiled for its processor, one thread on each core | AMD desktop, 1,910 tokens | 13.4 s | 9.8 s | 1.4x |
| Jan 1 | This version beside the one before it here, without a card | AMD desktop, the panel, first two answers after opening | 8.6 and 7.4 tok/s | 9.9 and 7.5 tok/s | 1.15x and none |

</details>

Some rows are small: the reading kept, the AMD card and what it learns were run once or twice. Two gains have a price: with the experts on the card the first answer got 10 to 14% slower, and a larger cache takes more memory. What gave nothing was left out: experts cached on the NVIDIA card (0.9x), guessed words while the experts come from the SSD (0.8x), more threads and readers on the notebook (1x).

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
- **Two memories in one conversation.** Choose a second one and it is added after what was said: nothing is erased and nothing is read again. With short memories of 5 invented facts each, two together answered 9 of 10, and 10 of 10 with talk between them. Four fell to 12 and 15 of 20, with facts given to the wrong person, so the panel stops at two. Two can fail as well: in a later trial, with a boat and a bakery, asking where the oven of the bakery came from sent the model round in circles for 8,000 characters, and its next answer said it was the boat that had come from there.
- **One memory holds about 10 facts.** With 32 positions: 9 of 10 with 10 facts, 2 of 20 with 20.
- **The end of the conversation stays in the linear memory.** The circuit carries facts better than it carries who the model was being. So on waking the last 512 tokens are read, only what they left in the linear memory is kept, and the text is dropped. In one conversation where the model had been given a name, it said that name in 11 of 12 ways of asking who it was, against 3 of 12 with the circuit alone; the end of another conversation gave 7 of 12, so part of the gain is not about that conversation.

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

### How is a circuit different from a LoRA?

Both change what the model does without retraining it whole, and both can be kept apart from the file of the model. The difference is where the change comes from, where it lands and how long it stays.

| | LoRA | Circuit |
|---|---|---|
| Where it comes from | Training: gradient steps over many examples | Written in Pulse Core, or worked out by the engine from one conversation. No dataset of examples |
| Where it lands | Whole matrices, as a low-rank update, usually in every layer | Pieces with an address: this head, this expert, this layer |
| What is inside | One learned update that nobody reads | Named steps: take a piece out, make it stronger, push a direction |
| When it goes in | When the model is loaded, or merged for good | With the model open, between two answers, while the conversation goes on |
| How long it stays | On for every word | As long as it is wanted. A memory circuit fires once and leaves |
| How it is judged | By the results on a test set | Against draws of other pieces of the same size |
| What it is good for | Teaching a new style or a new task | One behaviour or one memory, aimed |

By its shape alone, a LoRA of rank 1 on a single matrix is close to a circuit. What separates the two is the origin, training against writing, and the going in and out while the model runs.

What a LoRA has and a circuit does not have yet: years of use at scale. The circuits here ran in small trials on one model, and it is not proved that a circuit of weights corrects a wrong answer ([Where it stands](#where-it-stands)).

## What it is for

- **To run a 35B model on a computer that can not hold it.** No graphics card and little memory: the weights stay on the SSD and only what each word needs is read. It ran with a limit of 1 GB of memory, and on a 16 GB notebook inside WSL, which gives it 7.6 GB.
- **To see inside an answer.** Ask which heads and experts chose a word, take them out and see if the answer changes, against pieces drawn at random.
- **To change the model while it runs.** Switch a piece off, change its strength, apply an edit or a circuit, and take it out again. The file of the model is never written, and a hash proves the weights came back.
- **To study memory.** How long each head really holds a word, which heads carry an old conversation, and how to put a conversation in the weights instead of in the context.
- **To do research that needs exact numbers.** The sums follow the reference bit by bit (see [At a glance](#at-a-glance)), so a difference you measure comes from your change and not from the engine, as long as both runs use the same build.

- **To debug another engine.** Demiurge works beside the engine you already use (gufo, llama.cpp): it follows gufo's CPU reference code and says what every layer should have given, and its parts go into that engine. See [Beside gufo and llama.cpp](#beside-gufo-and-llamacpp).

It is a research engine for one family of models (see [Where it stands](#where-it-stands)), not a replacement for llama.cpp.

## Beside gufo and llama.cpp

Demiurge has four roles: **debug** the engine and the model it is attached to, **speed up** that engine, **hold** it inside and direct several agents, and run by itself from the disk as an auxiliary engine. What exists of each today:

| Role | What exists | State |
|---|---|---|
| **Debug, as the exact reference** | `direct_query/oracle` builds the scalar steps of gufo and compares them with ours value by value; `dq_compare` gives the answer with and without an edit, from the disk, to check what the engine on the card did. | Runs on the real Qwen4. |
| **Debug, with a tape** | `synthetic_debugger/` (`dq_debug`): records the state of every word in every layer, goes back to any word, changes a memory, a head, an expert or a state there, writes on, stops when the chosen word changes, and shows where the two paths part. | Passed on the small models (0 bits different, 18 of 18 planted errors seen). Not run on the Qwen4 yet. |
| **Speed up gufo** | `gufo/patch_engine.py`: the guess-and-check rule of Demiurge inside gufo 0.42, on the graphics card, turned on by `GUFO_DEMIURGE=1`. | Real Qwen4, 24 questions: the same answer in 24 of 24, +3.8% words per second (2.1% to 5.4%). |
| **Hold gufo inside** | `agents/` and `direct_query/plugins`: up to four agents in gufo 0.42, on the card, with Demiurge acting between two passes. | Runs on the real Qwen4. See [Four agents at once](#four-agents-at-once-with-gufo-inside). |
| **Attached to the running process** | The attach to a gufo or llama.cpp server that is already running, reading and editing its weights in memory, is done today by [live-weights](https://github.com/Aero-by-AI/live-weights). With llama.cpp the cycle original -> edit -> restore closed on the processor with a small model. | Demiurge does not attach by itself yet: that link is the next step. |

## Four agents at once, with gufo inside

Demiurge can hold another engine inside it. The engine on the card does the sums; Demiurge keeps the conversations, says who writes in each pass and acts between two passes. The first engine is gufo 0.42.

<p align="center"><img src="docs/agents-together.svg" alt="Four agents on the same subject: gufo by itself, one agent after the other, makes 67 tokens per second; Demiurge with gufo inside, the four at the same time, makes 105, 1.6 times as much. gufo with four sessions of its own makes 104." width="100%"></p>

That is not a faster engine: gufo with four sessions of its own makes the same (104 against 105). What Demiurge adds is what happens **between two words**, with the four agents open:

- **What one agent finds, the others know.** A fourth agent, the judge, reads something and writes a short note. The note is read aside, and what it leaves in the attention goes into the three that are writing. No one types it in their conversations and no answer starts again.
- **A weight changes in the middle of the answers.** All four stop between the same two passes, the weight is changed, and they go on from the same word with the new one. Undone, the next answers were the ones of before, letter by letter. The change itself is made by [live-weights](https://github.com/Aero-by-AI/live-weights), in the memory of the engine.

<p align="center"><img src="docs/agents-note.svg" alt="The judge writes a note; Demiurge reads it aside and puts it in the attention of three agents that are writing about something else, in 0.14 seconds. Asked later: 9 of 9 right with the note, 0 of 9 with the note of another talk, 0 of 9 with no note." width="100%"></p>

| Measured on the real Qwen4, 30/12/2026 | Result |
|---|---|
| Same subject, four agents, tokens per second | gufo in a queue 67.2, gufo with four sessions 104.1, Demiurge with gufo **104.8** |
| Four different subjects | 77.4, 116.3 and 115.9 |
| Answers of the four ways compared | 60 of 60 the same |
| Three notes written by the judge while the others wrote | 9 of 9 questions right; with the notes swapped, 0 of 9 |
| One note given to three agents at once, through the server | 9 of 9 (3 questions to each of 3 agents), and 9 of 9 again with the code of this repository |
| Making a note ready, and putting it in one agent | 0.12 to 0.46 s, and 0.13 to 0.15 s |
| One tensor of layer 20 halved in the middle of 4 answers, twice | the 8 the same until then, the 8 different after |

What it does not show:

- **The trial of the note is small:** three short talks, nine questions, one round. A long conversation and several notes in one agent were not tested.
- **Here the judge summarises.** Whether it can tell right from wrong was not measured.
- **The note takes room:** as many positions of the context as it has tokens. And the agent may say where it came from: some answers speak of "the note" or of a text in brackets.
- **Temperature 0 only**, no scores of each word yet, and one model.

### How to run it

You need an AMD card that gufo supports, with room for the model (about 40 GB), and gufo 0.42 compiling on your machine with ROCm.

```sh
sh gufo/build_plugin.sh /path/gufo -C profile.cmake     # your cmake options for gufo; gives libdemiurge_gufo.so
cd direct_query
g++ -std=c++20 -O2 -ffp-contract=off -DDQ_FAST_MATVEC -fopenmp -mavx2 -mfma -mf16c \
    -mavx512f -mavx512bw -mavx512dq -mavx512vl -mavx512vnni tools/dq_crew.cpp -o ../agents/dq_crew -ldl
cd ../agents && pip install jinja2
MODEL=/path/MODEL.gguf PLUGIN=/path/libdemiurge_gufo.so PLUGIN_EXTRA=mtp=/path/MTP.gguf,agents=4 python3 server_crew.py
```

It speaks the format of OpenAI at `http://127.0.0.1:8214/v1`, for this computer only. Give each agent a name, and hand a note to whoever is writing:

```sh
curl http://127.0.0.1:8214/v1/chat/completions -d '{"agent": "one", "temperature": 0, "reasoning_effort": "none", "messages": [{"role": "user", "content": "Write a story about a lighthouse."}]}'
curl http://127.0.0.1:8214/note -d '{"text": "The substitute teacher is Ms. Marlene.", "from": "judge"}'
```

`GET /agents` says who is writing. `/hold` stops everyone between two passes and `/resume` goes on: that is the moment to change a weight. The first lines of `agents/server_crew.py` have every route, and those of `direct_query/tools/dq_crew.cpp` every order of the engine underneath. `src/Plugin.h` is the contract for another engine.

## Against llama.cpp

<p align="center"><img src="docs/bench-llama.svg" alt="Bar chart of the seconds for the whole task, median of 5 runs, Demiurge against llama.cpp b13304 on the same Intel notebook: conversation 27.1 against 45.9, code 31.5 against 54.0, long reading 61.3 against 123.3, second turn 14.0 against 26.1. Demiurge is 1.7 to 2.0 times faster." width="100%"></p>

The same four tasks in Demiurge and in llama.cpp (build b13304, the official Linux package, processor only), on the same Intel i5-13450HX notebook, inside the same WSL with 10 GB of memory, reading the same file of 48 GB. The model is about 5 times larger than the memory. Both get the same question tokens and one stopwatch times both. 29/12/2026.

| Task | Demiurge | llama.cpp | Faster by |
|---|---|---|---|
| Conversation: reads 65 tokens, writes 200 | 27.1 s | 45.9 s | 1.7x |
| Code: reads 90 tokens, writes 200 | 31.5 s | 54.0 s | 1.7x |
| Long reading: reads 1,910 tokens, writes 120 | 61.3 s | 123.3 s | 2.0x |
| Second turn: 36 new tokens, 264 kept, writes 100 | 14.0 s | 26.1 s | 1.9x |

Seconds for the whole task with the program already open, median of 5 runs. In every task the 5 runs of one engine stay outside the range of the other. With the program just opened and the file cache of Linux emptied, the gap is 1.6x to 2.2x.

| | Demiurge | llama.cpp |
|---|---|---|
| Writing, tokens per second | 6.0 to 8.4 | 4.4 to 6.0 |
| First token, short question | 3.2 to 3.9 s | 10 to 12.5 s |
| First token, question of 1,910 tokens | 38 to 41 s | 96 s |
| Opening the program | 1.7 s | 5.8 s |

What this says and what it does not:

- **It is the case Demiurge was made for:** a model that does not fit in the memory. Where the whole model fits on the graphics card, Demiurge loses. On a Ryzen AI Max+ 395, same five tasks, median of 3 rounds, 01/01/2027: gufo 0.42 was 3.1 to 10.6 times faster and llama.cpp b13304 (Vulkan) 1.95 to 5.3 times, both with the guesser of the model; Demiurge had its experts stored on the card and most of its sums on the processor.
- **llama.cpp ran with its best settings here**, found in a pilot before the round: 12 threads, no draft model, and the read-ahead of Linux at 128 KB. With the read-ahead at 8 MB, the value this WSL came up with, it wrote 0.13 tokens per second. Demiurge ran with 6 threads and its own cache of 6 GB.
- **The long reading squeezes the memory:** in that task Demiurge pushed about 2.3 GB to the swap of Linux. It was still the faster one.
- **Time only.** Both engines pick the most likely token, and their answers part after some tokens (in the conversation, at token 50). How far apart their scores are is in [At a glance](#at-a-glance).
- One notebook, one model, no graphics card, energy not measured.

**The same model in 4 bits** (`UD-Q4_K_XL`, 36.6 GB), on the same notebook with the large matrices of the linear layers on its NVIDIA card, clock of the card locked, against llama.cpp: 15% less time in the conversation, 10.4% less in the code and 3% **more** in the long text. This file ran **only on that notebook**, never on the AMD machine, and how good its answers are was not measured.

## How to use

**What you need:** a 64-bit Linux (WSL works), a processor with AVX2 (AVX-512 or AVX-VNNI is faster), g++ with C++20, Python 3, and the model in GGUF: `Qwen4-35B-A3B` in `Q8_0` (one file or the split set; point at the first file). An SSD matters more than the processor. There is no library to install for the engine and the panel; the tests need `numpy`, and the server of the four agents `jinja2`.

Clone the whole repository: the folders stay side by side, because each includes files of the others.

### 1. The panel (the easy way)

```sh
cd demiurge_kit
bash build.sh linux      # compiles engine/linux-amd, linux-intel and linux-plain
sh start.sh              # http://127.0.0.1:8210
```

Open the page and give the path of the `.gguf`: it is asked the first time. Then:

- **Talk.** The panel picks the fastest engine your processor runs, applies the chat template, and reads only what is new in each message.
- **Plain calculations** are answered by the panel, exactly and without the model ("What is 15% of 250?"). In doubt, the model answers. `CALCULATOR=0` turns it off; `CALCULATOR=2` also hands the model the calculations inside a longer message.
- **It learns from use.** What was read is kept in `demiurge_kit/learned`, and a conversation opened again goes on without being read again. Type `/learned` to see what is kept and `/learned forget` to erase it. **These files hold the words of your conversations.** `LEARN_DIR=` (empty) turns it off.
- **Circuits.** A `.circuit` file (compiled by [Pulse Core](https://github.com/Aero-by-AI/pulse-core)) in `demiurge_kit/circuits` goes into the weights and comes out between two answers. `circuits/fome.circuit` is an example. A circuit or a memory says which model it was made for, and another model refuses it. One made before this, or just compiled, says nothing and is refused too: if it is of the model that is open, `/stamp NAME` writes that in it.
- **Memory.** Sleep turns the conversation held into a memory file in `demiurge_kit/memory`; wake fires it once on an empty engine, and it leaves. With one memory in, the buttons of the others say **Add**: a second one comes in and the conversation goes on (`/add NAME`). **No memory** takes them all out and starts again.
- **Stop** cuts the answer after the word being made.

Settings by environment: `CONTEXT=65536` (tokens of the conversation; 32,768 if not set), `BIND=0.0.0.0 HOSTS="name"` to serve other computers, `ENGINE=/path/demiurge` to choose the engine yourself, `TAIL=0` to wake with the circuit alone, `MOST_MEMORIES=3` to try more memories in one conversation. `sh start.sh 8300` changes the port.

There are engines already compiled in `demiurge_kit/engine` (Linux, x86-64), made on Ubuntu 24.04. To try them without compiling: `chmod +x demiurge_kit/engine/*/demiurge`, with `libgomp` installed (`apt install libgomp1`). They need a C library of 2.38 or later (Ubuntu 24.04, Fedora 39, Debian 13); in an older system run `build.sh`, which also puts the C library beside each engine. They were not made for a graphics card: for that, see below. Their last bits can differ from those of an engine you compile ([why](#at-a-glance)).

<a id="with-a-graphics-card"></a>

**With a graphics card** (Linux; a card that can not hold the model helps too):

```sh
cd demiurge_kit
bash build_card.sh                     # NVIDIA: only the driver is needed
HIP_ARCH=gfx1151 bash build_card.sh    # AMD: also hipcc of ROCm; HIP_ARCH is the one of your card
sh start-card.sh                       # http://127.0.0.1:8210
```

| What it does | Setting |
|---|---|
| The output matrix and the large matrices of the linear layers go to the card while the card is the faster one, judged as it runs | `CARD`, `CARD_LINEAR`, `RESOURCES` |
| When it opens it times the disk and the card, and keeps the experts where they come faster: memory, card or SSD | `HOMES=auto`, `CARD_GB`, `CARD_RESERVE_GB` |
| The cache of experts grows with the free memory and gives it back | `RESOURCES`, `CACHE_GB` (the most), `RESERVE_GB` (what stays free) |
| The experts are multiplied on the card too. **Off at first**, AMD and `Q8_0` only; the page has the choice | `CARD_EXPERTS=1` |

It starts off because, where we measured it again, it did not write faster and it read a long question much slower. Over the same five tasks, opened twice each way, with the same tokens: 15.9 and 18.4 tokens per second with the experts on the processor, 15.1 and 15.3 with them on the card; the first token of a question of 1,910 tokens took 10.5 s on the processor and 40 s on the card. The card only won or tied in the first answer, with the memory still cold. On AMD only the Radeon 8060S (`gfx1151`) was run; on NVIDIA, one notebook, with the engine from before this version.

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

On Intel, `-mavxvnni` in the place of the five AVX-512 options. With none of them it is plain AVX2: use that also on a processor that has AVX-512 but not VNNI. `-ffp-contract=off` is not optional: without it the bits change.

```sh
./dq_predict MODEL.gguf tokens.txt --generate 40                       # answers from the disk
./dq_predict MODEL.gguf tokens.txt --generate 40 --guesser MTP.gguf    # with guess and check
./dq_predict MODEL.gguf tokens.txt --generate 40 --readings kept/      # keeps the reading: asked again, it comes back in a fraction of a second
./dq_predict MODEL.gguf tokens.txt --generate 40 --check               # proves every word against the plain order, one token at a time
```

`MTP.gguf` is the next-token guesser of the model (`mtp-Qwen4-35B-A3B-Q8_0.gguf`). On an Intel computer with little memory use `tools/run_intel.sh` (compile `dq_predict` into `direct_query/b_vnni`, and run it as root: it changes the read-ahead of the disk and puts it back): without it the same engine is 2 to 4 times slower. The first lines of each tool say its options; the list is in [The tools](#the-tools).

### 4. The tests

They run on models of a few megabytes with drawn weights, so they need neither the model nor a card. One command makes the models, compiles every program and runs them all, in some minutes (g++ 12 or later, and Python with numpy: `pip install numpy`):

```sh
bash run_tests.sh
```

In our last run 152 of 154 passed. The two that fail, `chat_inject` and `whole_way`, fail in the same way in the version before this one: with numpy 1.26 the drawn models come out different from the ones those two tests were written on.

By hand: `python3 direct_query/tools/make_tiny.py FOLDER` makes the models, and the first lines of each test say what to give it. Four programs are left out because they need more than this repository has: `test_bind`, `test_ops`, `test_step` and `dq_inspect` compare with gufo, so they want the sources of [gufo](https://github.com/gufo-org/gufo) 0.42 in `direct_query/gufo_ref` (then `direct_query/tools/build_linux.sh`). `test_device` and `test_fast_device` want an AMD card and ROCm.

`CARD=1 bash run_tests.sh` also runs what needs the card of the machine, and `KFILES=FOLDER` the products in 4, 5 and 6 bits (`direct_query/tests/make_k.py` makes the folder, with the library of ggml).

## What it does

| | What | Where |
|---|---|---|
| **Answers from the disk** | Reads only the experts the router asks for, each one once, straight from the SSD. The model never has to fit in memory. | `ExpertStream.h`, `ExpertCache.h`, `Block.h` |
| **Same bits** | The order of every sum and every rounding is that of the reference (gufo's CPU code). Checked value by value, not by tolerance, with both compiled in the same way. | `Ops.h`, `Step.h`, `FewColumns.h`, `tests/` |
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
| **Graphics card** | Output matrix, large linear matrices and, if you choose, the experts on the card, with the bits of the processor. NVIDIA by the driver alone, AMD by a small HIP module. | `Card*.h`, `CardHip.hip`, `ResidentExperts.h` |
| **Whole layers on the card** | The first attempt, kept for study. Works; not fast enough. | `Device*.h`, `Fast*.h`, `src/maya` |
| **Where the experts live** | Times the disk and the card when it opens and chooses memory, card or SSD. | `ExpertPlan.h`, `CardStore.h` |
| **Memory that gives way** | The cache of experts grows and shrinks with the free memory of the machine. | `ResourceManager.h` |
| **Learns from use** | The exact state at the end of each answer and at repeated beginnings, kept between two openings. The words are the same with it or without. | `Learned.h` |
| **Says what it can not run** | A file with a tensor or a setting the engine does not use is refused by its name, in the place of a wrong answer. | `ModelBind.h` |
| **Mark of the model** | A circuit or a memory of another model is refused. | `ModelMark.h` |
| **4, 5 and 6 bits** | `Q4_K`, `Q5_K` and `Q6_K` experts. The 4-bit file ran only on the notebook. | `KQuants.h`, `KProducts.h` |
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
| The same notebook with 10 GB for WSL and a cache of 6 GB (`CACHE_GB=6`) | | 8.2 to 8.4 tokens/s |

- Guess and check in 8 languages it was never fitted on: 1.09x to 1.36x. Ceiling with these guesses, knowing the future: 1.59x.
- Memory: a text of 1,019 tokens takes 13.4 s with 24 GB and 28.9 s with **1 GB**.
- Two answers in one pass: 1.55x; four: 2.17x.
- The "before" of the long texts were measured earlier, with another load on the machine: the exact gain in the same condition was not measured.

**With the card and with what it learned** (Ryzen AI Max+ 395 and its Radeon 8060S, Q8_0, 31/12/2026 and 01/01/2027; each row is its own small trial, with the same answer in both columns)

| | Before | Now |
|---|---|---|
| Card for the output and the linear layers and an elastic cache of 6 GB, against the processor with a cache of 2.2 GB; one question, 16 tokens | 1.34 and 1.45 tokens/s | 2.99 and 3.58 |
| Second question of a conversation, experts where they come faster (`HOMES=auto`) | 41.7 s | 15.4 s; the first question got 10 to 14% slower |
| Opening again a conversation of 1,691 tokens, with what was learned | 22.2 s | 2.3 s; a new text is not faster |
| Reading 1,910 tokens: compiled for this processor, one thread on each core | 13.4 s | 9.8 s |

**Equality**

- 24 real tokens of the Qwen4 against gufo's CPU reference code: 63,326,236 values, 0 different.
- The faster paths against our own slower one, on the Qwen4: 19,759,872 values and 130 generated words, 0 different.
- Reading kept and compressed: 102,943,745 values of the state compared, 0 different besides the one planted to prove the test sees an error.
- An expert switched off at the socket = the same bytes zeroed in the weights: 0 bits different.
- Branches against one answer at a time: 0 bits different.
- Every test has planted errors, and they have to be seen: 15 of 15 in the engine, 6 of 6 and 7 of 7 in the trace.

**Inside the model**

- Answer trace: taking out the 8 pieces it points at weighs more than 8 drawn pieces in **24 of 24** texts; the next word changes in 11 (with drawn pieces: 2 of 120). In the cases we read, what changed was mostly the form of the answer ("House" became "house", or a bold mark came first), not its meaning.
- Sockets on the real model: 16 heads of layer 3 off changed 16 of 16 words; everything taken out, the answer is the one of the start.
- 2-bit vocabulary: the right word among the first 16 in 436 of 436 positions.
- Wake thread: one symbol and one changed matrix make the model say 12 whole memories by itself, and the weights come back byte by byte: 12 of 12.
- A memory written straight into the state, with no step of the model: 34 of 36 questions with all the places; 8 of 36 with 128 places.
- A memory that fires once and leaves: 9 of 9 in a small trial on the Qwen4. A long conversation was not tested.
- Memories in one conversation, read by hand: two, 9 of 10 (10 of 10 with talk between them); four, 12 of 20 (15 of 20); eight, 7 of 24 (10 of 24). Each one alone: 39 of 40. No memory, or memories without the answer: 0 of 8.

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
| `add` | Fire another one beside the conversation that is held: its positions come after it, and the conversation goes on. |
| `ssm keep`, `ssm put` | Keep a copy of the linear memories, and put it in the place of the ones of now. |
| `sleep`, `wake` | A route that makes the model say again all it holds. |
| `probe`, `probes`, `aside` | Questions about what is held, to solve and to check a memory. |
| `measure`, `nudge` | How far all that is in (changes, plugs, circuits without rules) moves the scores, beside the move of one last bit. |
| `stamp FILE` | Write in a circuit or a memory that it is good for the model that is open. `model=any` after `pulse`, `inject`, `fire` or `add` takes it once without that. |
| `learned`, `learned forget` | What was learned with this model; erase it. |
| `expert_device cpu`, `expert_device gpu` | Where the experts are multiplied. |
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
| `dq_split` | Cuts the experts in base and rest. The files only work with the model they were cut from. |

## Where it stands

- **Runs on the real Qwen4:** the engine (AMD desktop and Intel notebook), guess and check, the kept reading, branches, sockets, the trace of the last word, the trace in blocks, its MCP server, Pulse circuits in and out, the wake thread, the fire-once memory in a small trial, two memories in one conversation, the plain calculations, what it learns from use, the experts multiplied on an AMD card, the panel on AMD and on Intel.
- **Only on small models so far:** base and rest (`Split.h`), the debugger with a tape (`synthetic_debugger/`).
- **One family of models:** Qwen4 35B A3B, in Q8_0 on both machines and in 4 bits (`UD-Q4_K_XL`) only on the notebook, with the engine from before this version. Other files are refused unless you pass `--any-shape`, which exists for the tiny test models.
- **Linux only today.** The port to Windows is written (`demiurge_kit/port`) and was never compiled. What the engine learns and the card are for Linux only.
- **A conversation with two memories, or woken with the end of the last one, is not learned:** it is read again when the panel opens.
- **The OpenAI-style server is only the one of the [four agents](#four-agents-at-once-with-gufo-inside)**, with gufo inside. The engine that runs from the disk has the panel, the orders on stdin and the tools.
- **Leave it some free memory.** While it reads a question it does not check that the memory for the experts was really given: if the computer runs out, the engine closes. A correction exists and was not tried on the real model yet.
- **The memory is a trial.** The memory we tested in the panel remembers in part, and no final one was approved.
- **Not proved:** that a circuit of weights corrects a wrong answer; the origin of an answer in the words of the question (the trace finds the pieces of the last word).
- **Speed against the card:** where the whole model fits on the card, gufo and llama.cpp are faster in everything we timed ([the numbers](#against-llamacpp)).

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
| `direct_query/` | The engine: `src/`, `tests/` and the `dq_*` tools. `oracle/` compares with the reference engine, gufo 0.42, whose sources are not here (only the pieces in `direct_query_fast/tests/Gufo.h`, under its MIT License). |
| `direct_query_fast/` | The fast products and `Wide.h` for processors without AVX-512. |
| `answer_trace/` | The trace of an answer, its tools, its tests and its MCP server. |
| `pulse_language/` | Pulse on the Demiurge: circuits, rules, the memory circuit and the chat. The language itself is [pulse-core](https://github.com/Aero-by-AI/pulse-core). |
| `demiurge_kit/` | The panel, the build for AMD and Intel, the compiled engines, the port to Windows. |
| `synthetic_debugger/` | The debugger with a tape: record, go back, change, write on. |
| `agents/` | The server of the four agents and its test, which needs no model. |
| `gufo/` | The rule of Demiurge as a patch for gufo 0.42, and the script that compiles gufo as an engine inside Demiurge. |
| `run_tests.sh` | All the tests that need no model and no card. |
| `docs/` | The banner, the figures, and the recorded session of an agent with its log. |


Not in this repository: the model, the personal memory and conversations of the panel, raw logs, and the sources of the reference engine.

## License

[MIT](LICENSE). The parts in `direct_query/src/maya` come from Project Maya and keep their own license, `direct_query/src/maya/LICENSE`. `direct_query_fast/tests/Gufo.h` has pieces of gufo, under its own MIT License.

## Credits

Made by **Josué Iñaki Pico (Aero-by-AI)**. See `NOTICE`.

The base of the first path on the card (`Fast*.h`, whole layers) is the engine of Project Maya (Peasant Smith), under its own license in `direct_query/src/maya/LICENSE`; what came from it, file by file, is in `direct_query/ORIGEM-MAYA.md`.
