# selvadi

selvadi is a Metal inference server for Apple Silicon that serves
Qwen3.8-Flash-Next, Qwen4-35B-A3B and, new and not tuned yet, Mistral 5
Nano over an OpenAI-compatible API. Its name is Romansh for "wild", as in
growing by itself: open weights, run on your own machine. It is a fork of
Perplexity's [lily](https://github.com/perplexityai/pplx-garden/tree/main/lily),
a compact Metal engine for Qwen3.6-35B-A3B that decoded about 30 % faster
than mlx-lm ([their write-up](https://www.perplexity.ai/hub/blog/optimizing-on-device-inference-for-apple-silicon)).

Until 0.2.0 this fork was called lily-qwen3.8-flash-next, and its binary
`lily`. 0.2.x still accepted the old names; since 0.3.0 the environment
variables (`LILY_*`), API routes (`/v1/lily/...`), default data paths and
service script of that time are gone (see the release notes).

This fork ports that engine to Qwen3.8-Flash-Next and tunes it for this
model: hand-written Metal kernels, pipelined decode steps, speculative
decoding with the model's own draft head, and conversations cached across
requests and restarts. The same engine also runs Qwen4-35B-A3B, the
architecture's smaller release ([below](#qwen4-35b-a3b)).

Against llama.cpp v1.1.1 on the same machine and prompts, both with
speculative decoding, the recommended checkpoints prefill 2.3 to 3.1 times
and decode 1.4 to 1.6 times as fast ([Performance](#performance)).

There are two checkpoints, both mostly 4-bit: **q4-xl**, recommended,
keeps the dense tensors every token passes through at 8 bits and is
noticeably more reliable on long agent turns; **q4** decodes
faster, by 4 to 12 % for a request alone and about 15 % for batched ones.
[The model](#the-model) has the details.

On machines with less memory, selvadi switches to a small-machine mode that
keeps the most used experts in GPU memory and streams the rest from disk.
This makes it possible to run Qwen3.8-Flash-Next on a 64 GB machine with
the same checkpoint, without falling back to a smaller quantization or
pruning experts ([Smaller machines](#smaller-machines)).

## Running it

You need an M5 or newer (Apple GPU family 10), macOS 26, the Rust toolchain
pinned by `rust-toolchain.toml`, and 128 GB of unified memory, or 64 GB with
the expert cache (see [Smaller machines](#smaller-machines)).

```sh
hf download fabiogreter/Qwen3.8-Flash-Next-selvadi-q4-xl \
  --local-dir ~/models/Qwen3.8-Flash-Next-selvadi-q4-xl

cargo build --release --locked

./target/release/selvadi --model ~/models/Qwen3.8-Flash-Next-selvadi-q4-xl \
  --bind 127.0.0.1:8000 --max-seq 131072
```

The server answers `/health` with `503 loading` while the model loads and
serves after about 25 seconds, while the n-gram table keeps loading in the
background. `--help` lists every flag. The server can also be run as a
launchd service, see here: [tools/service/README.md](tools/service/README.md).

The API is OpenAI-compatible (`/v1/chat/completions`, `/v1/completions`,
`/v1/models`, with tools and `reasoning_content`) and developed against
opencode. Up to `--max-batch` requests (4 by default) decode together.
Thinking is on by default, with thinking controls that keep the model from
reasoning without end: a thinking budget (8 000 tokens at `low` and `medium`
effort, 16 000 at `xhigh`) with nudges before it, and a tool call drawn
inside the reasoning ends it. Every response carries a `timings` object with
prefill and decode rates, cached tokens and draft acceptance;
`tools/opencode-plugin-timings/` shows them in opencode. The API's details,
batching and the thinking controls: [docs/server.md](docs/server.md).

## Performance

M5 Max, 40-core GPU, 128 GB, over HTTP with real-text prompts (this
repository's documentation and code), 256 greedy tokens of new text,
medians of three repeats. All engines were measured by us on the same
machine and the same prompts on 2026-12-07; selvadi's Qwen4 rows with one
draft are from 2026-12-28. Each engine runs the checkpoint made for it
(oMLX 0.8.5 its author's oQ4e conversions, llama.cpp v1.1.1 Unsloth's
UD-Q4_K_XL), so this compares what each ships, not kernels on equal
weights. oMLX and llama.cpp draft with the model's own head too.

**Qwen3.8-Flash-Next**

| tokens per second | 4K context | 16K | 32K | 64K |
|---|---:|---:|---:|---:|
| **prefill** q4-xl | 1 851 | 2 371 | 2 441 | 2 368 |
| prefill q4 | 1 910 | 2 399 | 2 454 | 2 420 |
| prefill oMLX | 2 280 | 2 372 | 2 319 | 2 169 |
| prefill llama.cpp | 810 | 811 | 800 | 756 |
| **decode** q4-xl, 2 drafts | 102 | 99 | 97 | 93 |
| decode q4, 2 drafts | 109 | 105 | 102 | 104 |
| decode q4-xl, no drafts | 81 | 79 | 79 | 77 |
| decode q4, no drafts | 91 | 90 | 88 | 86 |
| decode oMLX, drafts | 84 | 81 | 78 | 73 |
| decode llama.cpp, 2 drafts | 65 | 66 | 66 | 65 |

**Qwen4-35B-A3B**

| tokens per second | 4K context | 16K | 32K | 64K |
|---|---:|---:|---:|---:|
| **prefill** q4-xl | 4 174 | 4 828 | 4 951 | 4 834 |
| prefill q4 | 4 188 | 4 859 | 4 936 | 4 853 |
| prefill oMLX | 4 572 | 4 603 | 4 704 | 4 282 |
| prefill llama.cpp | 1 804 | 1 743 | 1 687 | 1 573 |
| **decode** q4-xl, 1 draft | 154 | 151 | 150 | 148 |
| decode q4, 1 draft | 168 | 166 | 159 | 154 |
| decode q4-xl, no drafts | 145 | 142 | 138 | 135 |
| decode q4, no drafts | 164 | 161 | 156 | 151 |
| decode oMLX, drafts | 155 | 125 | 141 | 131 |
| decode llama.cpp, 2 drafts | 103 | 100 | 99 | 94 |

Prefill rows are from the servers with drafts. At 4K oMLX prefills faster
than selvadi, by about 23 % and 10 % against q4-xl.

A request decoding alone drafts from the model's own draft head, two tokens
per step on Qwen3.8-Flash-Next and one on Qwen4-35B-A3B. Two requests that
decode together draft as well, three or four do not. Decode loses little from 4K to 64K because the
sparse-attention kernels keep the cost of context to a small part of a step.

In actual use with opencode, prefill is often slower than this, because most
turns are short and fixed per-request costs dominate. Decode is typically
faster: agent output (tool calls, paths, code repeated from the context) is
easy for the draft head to predict, so more drafts are accepted than on
these prompts, and decode has stayed above 100 tok/s beyond 200K tokens
of context, because a step grows only slowly with context.
Method, noise and the full record: [docs/performance.md](docs/performance.md).

## The model

[Qwen3.8-Flash-Next](https://huggingface.co/Qwen/Qwen3.8-Flash-Next) is
Qwen's `qwen4_exp` preview architecture: 48 layers, 36 of them Gated
DeltaNet with a fixed-size recurrent state and 12 sparse attention with an
indexer that picks 512 blocks per query, a 512-expert MoE with 10 active, a
four-stream gated residual, a 32 GB hashed n-gram embedding, a
multi-token-prediction head and a vision tower.

The server runs either of two conversions of it, made by
`tools/convert/convert_qwen38_flash_next.py` from the BF16 weights with the
vision tower kept in bf16. Both keep the routed experts and the n-gram
tables, about 95 % of the bytes, at 4 bits:

- **[q4-xl](https://huggingface.co/fabiogreter/Qwen3.8-Flash-Next-selvadi-q4-xl)**
  (recommended, 106.9 GB) keeps attention, the shared expert, the LM head
  and the embedding at 8 bits. On long agent turns the 4-bit model more
  often announces its next step and ends the turn without making the tool
  call; on a captured opencode turn, sampled 30 times each with the thinking
  controls on, 23 of 30 samples went on to a tool call on q4-xl against 18
  on q4. Of the 8-bit sets tried, the attention tensors carried the
  difference. The draft head keeps a 4-bit path, so drafting costs what it
  does on q4 while the trunk, which verifies every draft, decides the output.
- **[q4](https://huggingface.co/fabiogreter/Qwen3.8-Flash-Next-selvadi-q4)**
  (105.5 GB) is 4-bit apart from a small set of routing and mixing
  tensors, and is faster when requests decode without drafts, for example
  several at once (see [Performance](#performance)).

This is one prompt, not a task-level evaluation. The layout and the 8-bit
groups are documented in
[docs/qwen38-flash-next-checkpoint-format.md](docs/qwen38-flash-next-checkpoint-format.md).

### Qwen4-35B-A3B

[Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) (`model_type`
`qwen4_moe`) is the same computation at a smaller shape: 40 layers (30
Gated DeltaNet, 10 sparse attention), 256 experts with 8 active, hidden
size 2048, a 12.8 GB n-gram table, and a native context of 1M positions
(selvadi's kernels take up to 262 144, `--max-seq`).
The same converter makes it (`--q4-xl` gives a 35.1 GB checkpoint, 22.3 GB
resident with the rest of the n-gram table paged), and the server picks
the shape from `config.json`. Its chat template differs: the prompt ends
in `<think>` without a newline, tool results have their own role, and its
reasoning efforts are `low`, `high` (its default) and `xhigh`, so selvadi's
`medium` renders as `high` there. The thinking controls, a fix for
Qwen3.8-Flash-Next's long reasoning, do not act on Qwen4 prompts; whether
it needs them is open. Its speed is under [Performance](#performance).
Beyond the draft depth, nothing is tuned for this shape yet.

### Mistral 5 Nano

Mistral 5 Nano (NemoChonk, `model_type` `mistral_large5`) is a second
architecture with an engine of its own: 40 layers, 32 of them with a
recurrent state and 8 with sparse attention, 512 experts with 10 active, a
draft head and a vision tower. The server reads a conversion in the MLX
layout, renders Mistral's chat format and parses its reasoning and tool
calls. It needs the whole model in memory and has no 8-bit K/V cache. The
options and defaults that differ:
[docs/server.md](docs/server.md#mistral-5).

## Exactness

The fork is not logit-identical to other engines, and for this model no two
bf16 engines are: small rounding differences flip near-tie choices in its
expert router and sparse attention. On the same 4-bit weights as the MLX
port, the fork's output differs from MLX's by a mean KL of about 2e-3 from
1K to 32K of context, as much as MLX differs from itself when only its
prefill chunk size changes. Method and numbers:
[tools/README.md](tools/README.md#referencemlx_paritysh).

## Caching

Prompt state is cached in three tiers; clients see them only as
`cached_tokens` in the usage block.

1. **Resident sessions.** Each conversation's state stays in GPU memory
   within a budget, so continuing it costs only the new tokens. A re-sent
   last turn (a regenerated or re-tokenized answer) rewinds the session in
   place; edits further back and other conversations fork a copy instead
   of overwriting it. Long answers carry checkpoints of their own, so a
   prompt that diverges inside one resumes near the divergence.
2. **Disk.** Sessions evicted from GPU memory move to disk and come back in
   about a second per few gigabytes. They survive restarts.
3. **Durable prefixes.** Runs of the same agent share a preamble (system
   prompt, tool schemas, repository instructions) and diverge at the user's
   message, so no run can resume another's checkpoint. When the shared part
   runs at least 1 024 tokens past where a run could resume, the server
   stores it separately and every later
   run starts from there.

Images are identified by their content, so two different screenshots never
share cached state. The rules: [docs/architecture.md](docs/architecture.md),
"The session cache".

## How the speed was achieved

A decode step reads about 4.4 GB of weights and state per token, so decode
is bandwidth-bound. Prefill reads the weights once per 4 096-token chunk and
is compute-bound.

**From Perplexity:** the Metal kernel foundations (4-bit weight streaming
adapted from MLX, tensor-op GEMMs, the MoE, Gated DeltaNet and attention
kernels), the runtime shader compiler, and a small server with a
token-prefix cache.

**Added in this fork:**

- The Qwen3.8-Flash-Next graph and its converter: sparse attention with the
  indexer, hyper-connections, the paged n-gram table, the draft head, the
  vision tower.
- A Metal 4 transport: one command buffer per step, level barriers, decode
  steps parked on GPU events so the host is off the critical path, and
  control flow such as the accepted draft count decided on the GPU.
- Speculative decoding with the model's own head, exact when the request
  samples.
- Decode kernels tuned until a step runs within 10 to 15 % of what its
  chain of reads can stream (the bandwidth limit, accounting for ramp times).
- Prefill on the tensor ops: sparse attention over the union of neighbouring
  queries' selections, a chunked Gated DeltaNet scan, and better tiling for
  the expert GEMM.
- The expert cache for half-memory machines.
- An activity assertion per request, so a server with no window keeps its
  GPU performance under sustained load.
- The session cache and the full OpenAI request surface.

The transport, parking, speculative decoding, caching and expert cache
apply to any model and framework, MLX included; the sparse-attention and
recurrent-state work is specific to this architecture family. The detailed
account is [docs/architecture.md](docs/architecture.md); what was tried,
dropped and why is in [docs/performance.md](docs/performance.md).

## Smaller machines

On smaller machines, selvadi automatically employs an expert cache that
keeps only the most used experts in GPU memory and streams the rest from
disk. Expert usage is tracked during runtime, with recent work weighing
most, so the cache adapts to what you are doing. The cached configuration
then gets saved to disk and reused on the next run.

Moving experts around between RAM and disk does of course cost time. On a
simulated 64 GB machine with the checkpoint's pages cold, an 8K prompt was
measured at about 950 tok/s prefill and decode at about 54 tok/s plain and
68 tok/s with speculative decoding, which runs in this mode as everywhere
(against about 2 700 tok/s prefill and 87 plain / 110 drafted decode with
everything resident, in the same benchmark, 2026-10-12). That assumes the
shipped usage ranking: copy `tools/bench/expert-usage-qwen38-flash-next.json`
next to the checkpoint as `expert-usage.json`. Without it a first run
places experts uniformly; measured that way (with the n-gram table also
preloaded) it decoded at about 37 and 42 tok/s, until the server has saved
the usage it measured. Note that in practice, performance may be worse,
as there is additional RAM required to hold the session KV cache. If anyone wants to test with a real 64 GB machine, your feedback is
welcome. Less than 64 GB is probably impractical.

The cache sizes itself from physical memory, keeping 12 GB free for the
system, other apps and the page cache. If you run more next to selvadi (an
IDE, containers, a browser), `--memory-limit-gb 44` keeps selvadi's own
footprint at about 44 GB instead; a limit can only lower what selvadi takes,
never give it the reserve. To try the mode on a bigger machine,
`SELVADI_MEMORY_GB=64` plans as if the machine had 64 GB. Details:
[docs/low-ram-experts.md](docs/low-ram-experts.md).

## Converting a checkpoint

The converter needs a Python environment with `mlx`, `safetensors`, `numpy`,
`torch`, `torchvision`, `pillow` and `transformers`, and a Metal device.

```sh
uv venv --python 3.13 .venv
uv pip install --python .venv/bin/python mlx safetensors numpy torch torchvision pillow \
    "transformers @ git+https://github.com/huggingface/transformers"

.venv/bin/python tools/convert/convert_qwen38_flash_next.py \
    --src ~/models/Qwen3.8-Flash-Next --dst ~/models/Qwen3.8-Flash-Next-selvadi-q4
```

Add `--q4-xl` for the q4-xl checkpoint (`--dst
~/models/Qwen3.8-Flash-Next-selvadi-q4-xl`). It takes about a minute on an M5
Max. `--layers 4` writes the small checkpoint the tests use. [tools/README.md](tools/README.md) has the other
flags and the reference harnesses.

## Tests

```sh
cargo test --locked
```

runs the kernel tests against CPU references, the shader compilation test and
the API tests; they need a Metal device but no checkpoint. Tests that need a
checkpoint are ignored by default and take `SELVADI_MODEL_DIR_FLASH`; the
four-layer conversion is enough for all of them. [CONTRIBUTING.md](CONTRIBUTING.md)
has the gates and the two things to know before trusting a green run.

## License

Apache-2.0. `NOTICE` records the upstream copyright and the MLX and MLX-LM
code the kernels were adapted from. The model and its conversion are under
Qwen's licence, stated on the checkpoint's card.
