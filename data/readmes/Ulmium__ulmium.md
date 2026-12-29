# Ulmium

[![PyPI](https://img.shields.io/pypi/v/ulmium)](https://pypi.org/project/ulmium/)
[![Tests](https://github.com/Ulmium/ulmium/actions/workflows/test.yml/badge.svg)](https://github.com/Ulmium/ulmium/actions/workflows/test.yml)

**A fast inference engine for Apple silicon, with its own Metal kernels.**

Ulmium runs language models on your Mac and serves many requests at once, as vLLM and SGLang
do on servers. It has an OpenAI-compatible server with tool calls and
[answers that follow a JSON schema](#structured-output), and a Python API. It also makes images and
videos. Everything from the matrix kernels to the scheduler is written for Apple GPUs, without
MLX, PyTorch or llama.cpp.

<img alt="A terminal in which ulmium generate runs Gemma 4 26B. The model writes a Python function that checks brackets, and explains it." src="https://raw.githubusercontent.com/Ulmium/ulmium/main/docs/charts/terminal.svg">

This is Gemma 4 26B on a Mac with an M6 and 32 GB of memory, at the speed it ran. The model was
already downloaded and had run just before. The wait after the command is the model loading.

## Install

You need a Mac with Apple silicon, macOS 14 or later, and Python 3.11 or later.

```sh
python3 -m venv .venv && source .venv/bin/activate
pip install ulmium
```

Then ask a small model something. The first run downloads it, about 340 MB:

```sh
ulmium generate mlx-community/Qwen3-0.6B-4bit "Why is the sky blue?"
```

Or start a server for any OpenAI client:

```sh
ulmium serve mlx-community/Qwen3-0.6B-4bit --port 8000
```

The package has the engine ready to run, so you need no compiler. The fastest kernels use the
neural accelerators in the GPU, which came with the M5, and need macOS 26.4 or later. Other Macs
use a second set of kernels, which we have tested only on an M6 with the accelerators switched
off. Images and videos need the accelerators.

## Speed

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Ulmium/ulmium/main/docs/charts/sixteen-requests-dark.svg">
  <img alt="Seconds to finish 16 requests of 1,024 prompt tokens, Ulmium and mlx-lm. Qwen3-4B: 8.7 and 12.4. Qwen3-30B-A3B: 12.0 and 19.9. Qwen2.5-Coder-7B: 12.7 and 16.9. Qwen3.6-35B-A3B: 13.2 and 17.7. Gemma 4 26B-A4B: 14.0 and 20.6. gpt-oss-20b: 15.6 and 22.9. Qwen3.8-27B: 47.3 and 69.2." src="https://raw.githubusercontent.com/Ulmium/ulmium/main/docs/charts/sixteen-requests-light.svg">
</picture>

- **Many requests.** With 16 requests as in the chart, Ulmium took 20 to 40% less time than mlx-lm
  on all 12 models that we ran with both.
- **One request.** The lead is smaller, 4 to 17% less time with the same prompts, and comes
  mostly from reading the prompt faster. Generation is often a tie, as every engine waits for
  memory. [A second model that guesses](#faster-single-answers) made single answers of three large
  Qwen models 2.2 to 2.9 times as fast.
- **Every total.** Without such guesses, Ulmium had the lowest total time in all 72 tests against
  mlx-lm, in the 36 of them that llama.cpp ran too, and in all 18 server tests against vLLM with
  its Metal plugin.
- **Images and videos.** A picture of 1024 x 1024 with FLUX.2 klein 4B took 6.6 seconds against
  10.7 with MLX, and 4 seconds of video with sound with LTX-2.3 took 51 against 83. That is MLX in
  the fastest mode we found.

All numbers come from one Mac with an Apple M6 (12 GPU cores) and 32 GB of memory. mlx-lm is shown
in the faster of its two modes, with or without 8-bit prompts, and needed smaller prompt steps
for Qwen3.8-27B to fit in memory. With some models it ran only once or twice per row, so
small gaps mean little there. Other Macs can give a different order.

Ulmium is not ahead everywhere. For example, mlx-lm reads prompts to gpt-oss-20b faster, and is
faster with a draft model for maths.
[The full list](https://github.com/Ulmium/ulmium/blob/main/docs/benchmarks.md#where-ulmium-is-not-ahead)
is in docs/benchmarks.md, with every table, version, setting and command.

### Tell us how fast your Mac is

We have only an M6, so we don't know how Ulmium does on an M1 to M5, or on a Pro, Max or Ultra. If
you have one, run this and [send us what it prints](https://github.com/Ulmium/ulmium/issues/new?template=speed-report.yml).
It downloads about 340 MB and should take a few minutes at most. Slow results and errors help as much as fast ones.

```sh
ulmium bench mlx-community/Qwen3-0.6B-4bit
```

## Use

The server speaks the OpenAI API at `/v1/chat/completions`, `/v1/completions` and
`/v1/embeddings`, with streaming:

```sh
curl http://localhost:8000/v1/chat/completions -H "Content-Type: application/json" -d '{
  "messages": [{"role": "user", "content": "Why is the sky blue?"}]
}'
```

From Python:

```python
from ulmium import LLM

llm = LLM("mlx-community/Qwen3-0.6B-4bit")
print(llm.generate(["The capital of France is"], max_tokens=16))
```

### Faster single answers

A large model can answer one person faster with the help of a small one:

```sh
ulmium serve mlx-community/Qwen3-14B-4bit --draft mlx-community/Qwen3-0.6B-4bit
```

The small model guesses the next tokens, and the large one checks several of them in the time it
takes to make one. Words that repeat an earlier part of the text are guessed from there. On our
Mac, this made Qwen3-14B and Qwen3-32B 2.2 times as fast, from 1.5 times for stories to 3.7 times
for changing given code. The large model still decides every token, and checking a few at
once rounds exactly like making them one by one, so the answers stay the same.

Qwen3.8-27B can use a guesser that was trained for it, which reads along inside the large model:

```sh
ulmium serve mlx-community/Qwen3.8-27B-4bit --draft incoai/Qwen3.8-27B-DFlash2
```

This made it 2.9 times as fast on our Mac, from twice for stories and lists to 5.7 times for
changing given code, and needs about 0.7 GB more memory. It guesses 7 tokens at a time, and all 13
answers in our test were still the same as without it.

`--guesses 7` lets a small model go on past 4 guesses where it is sure of itself. Changing given
code was then about 1.4 times as fast again with Qwen3-14B, maths 1.2 times and other texts up to
1.1 times, but explanations and lists were slightly slower. Models such as Qwen3-14B round
differently in these longer steps, so answers can differ. Most of ours were worded differently.

A small model needs the same tokens as the large one, as those of the Qwen3 family have. Guessing
pauses while several requests run. For Qwen3.6, Ulmium has no guesser yet.

### Structured output

With a JSON schema, an answer always has the shape you ask for, unless `max_tokens` cuts it off:

```sh
curl http://localhost:8000/v1/chat/completions -H "Content-Type: application/json" -d '{
  "messages": [{"role": "user", "content": "Who painted the Mona Lisa? Answer as JSON with name and year."}],
  "response_format": {"type": "json_schema", "json_schema": {"name": "painter", "schema": {
    "type": "object",
    "properties": {"name": {"type": "string"}, "year": {"type": "integer"}},
    "required": ["name", "year"],
    "additionalProperties": false
  }}}
}'
```

`{"type": "json_object"}` asks for any JSON object. In Python, use
`llm.generate(prompts, schema={...})`. This works with every language model and with draft models.

- The shape is right, but the values can still be wrong.
- Describe the format in the prompt too. The schema only blocks what does not fit, and the model does
  not see it.
- Models that think first still do. The server returns their thoughts in `reasoning_content`, so
  that `content` is only the JSON.
- Schemas with parts that [llguidance](https://github.com/guidance-ai/llguidance) does not know,
  such as `not` and `uniqueItems`, are refused with an error.

### Tool calls

The server takes `tools` in `/v1/chat/completions` and returns `tool_calls`, as OpenAI clients
expect, also while streaming. A call is sent once it is complete.

This works with the Qwen models, Gemma 4, gpt-oss, and Llama 3 and Mistral models whose chat
template knows tools. The template of Gemma 3 does not, so a request with tools gets an error there.
We have not tried tools with a real Mistral model yet, only the format of its calls.

- `tool_choice` can be `auto`, `none`, `required` or the name of one function.
- With `"strict": true` in a function, its arguments always follow its schema. With `required` or a
  name, they do that anyway, if the schema has no parts that Ulmium does not support.
- `parallel_tool_calls: false` allows one call per answer. gpt-oss makes only one anyway.
- With `tools` or `response_format`, thinking is returned in `reasoning_content`.
- In Llama 3, nothing marks where a call begins. So `strict` and `parallel_tool_calls: false` only
  work there if `tool_choice` asks for a call. Without that, `strict` gets an error.

### Embeddings

Embedding models that use the last token of a text, such as Qwen3-Embedding, work
through `/v1/embeddings` or from Python:

```python
llm = LLM("mlx-community/Qwen3-Embedding-0.6B-4bit-DWQ")
vectors = llm.embed(["What is the capital of China?", "Beijing is the capital of China."])
```

Vectors have unit length. `dimensions` shortens them, which only keeps its quality in
models trained for it, as Qwen3-Embedding is. Ulmium adds no instructions to your
texts. For search, the Qwen3-Embedding authors recommend writing queries as
`Instruct: <task>\nQuery:<query>` and leaving documents as they are.

### Hidden states

Models such as LTX-2 use a language model to read their prompts, and want what each of its
layers made of them. `llm.hidden_states(text)` returns that as an array
`[layers + 1][tokens][dim]`, from the embeddings to the output of the last layer, before the
final norm.

### Images

```sh
ulmium image mflux-community/flux2-klein-4b-mflux-q8 "a red fox in fresh snow" -o fox.png
```

```python
from ulmium.images import ImageModel, write_png

model = ImageModel("Tongyi-MAI/Z-Image-Turbo")
write_png("fox.png", model.generate("a red fox in fresh snow", height=1024, width=1024, seed=1))
```

Z-Image-Turbo is published with 32-bit weights, a download of 33 GB. Ulmium rounds them to 8
bits while it loads them, so it needs about 13 GB of memory.

### Videos with sound

```sh
ulmium video dgrauet/ltx-2.3-mlx-q8 "waves break on a beach at sunset" --size 768x512 --frames 97
```

This writes an MP4 file with the video encoder of macOS. The prompt is read by Gemma 3 12B
(`mlx-community/gemma-3-12b-it-4bit`), which is downloaded too. The parts of the model take
turns in memory, as they don't fit in 32 GB together.

## Models

Ulmium loads 4-bit and 8-bit MLX checkpoints of these families of language models.

| Family | Run on our Mac |
|---|---|
| Qwen3 | 0.6B, 4B, 14B, 32B |
| Qwen3 mixture of experts | 30B-A3B |
| Qwen3.5, 3.6 and 3.8 | Qwen3.8-27B, Qwen3.6-35B-A3B |
| Qwen4 mixture of experts | Qwen4-35B-A3B |
| Gemma 3 | 12B |
| Gemma 4 | 26B-A4B |
| gpt-oss, with experts in MXFP4 | gpt-oss-20b |
| Qwen2 and 2.5 | Qwen2.5-0.5B, Qwen2.5-Coder-7B |
| Mistral | Mistral-7B-Instruct-v0.3 |
| Mistral Small 3 | tested with small random models only |
| Llama | Llama-3.2-1B |
| Qwen3-Embedding | 0.6B |

And these models for images and videos:

| Model | Checkpoint | Makes |
|---|---|---|
| FLUX.2 klein 4B | `mflux-community/flux2-klein-4b-mflux-q8` | images |
| Z-Image-Turbo | `Tongyi-MAI/Z-Image-Turbo` | images |
| LTX-2.3, distilled | `dgrauet/ltx-2.3-mlx-q8` | videos with sound |

Read the licenses of the models before you use them: that of LTX-2.3 has conditions for companies.

## How it works

- **Kernels fitted to the model.** The Metal source is compiled when a model
  loads, with the model's sizes and types fixed as constants.
- **Packed steps.** A step is a flat list of tokens from any mix of requests.
  Prompt and decode tokens run together without padding.
- **Paged KV cache.** KV memory is split into 32-token blocks. Requests that start
  with the same text share blocks, so a repeated system prompt is computed once. The cache
  starts small and grows when requests need it. `--kv-gb` gives it a fixed size instead.
  Linear attention, as in Qwen3.5, has a state per request. Copies of it are kept at the
  end of prompts and after common starts, if there is memory for them.
- **8-bit prompt math.** On chips with neural accelerators, prompts to 4-bit models are
  read with activations rounded to 8 bits. The weights stay exact. In our tests this made
  perplexity 0.1 to 0.2% worse. `--no-int8` turns it off.
- **No waiting between steps.** The GPU passes each sampled token straight to the
  next step, which is already queued.
- **Schemas without waiting.** The GPU samples freely, and the CPU checks each token against the
  schema while the next step runs. Only when a token does not fit is that step repeated for this
  request, with the best token that does.
- **Mapped weights.** The GPU reads a safetensors file from mapped memory if its data
  starts at a multiple of 4 bytes. MLX does not align its files, so many have to be copied
  into memory instead.
- **Lookup tables on the SSD.** Qwen4 looks up the last few tokens in large tables, 11.5 GB in
  the 4-bit Qwen4-35B-A3B. They stay in the file, and every step reads only the rows it needs.

## Not done yet

Ulmium is young and changes quickly. These are missing:

- GGUF files. For those, use llama.cpp.
- Prompts with images or sound
- Changing images, starting videos from an image, and LoRAs
- Images and videos through the server
- Reranking models, and embedding models that average their tokens
- The smallest Gemma 4 models (E2B and E4B)

## Develop

This needs the Xcode Command Line Tools, but not full Xcode.

```sh
git clone https://github.com/Ulmium/ulmium && cd ulmium
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
pytest                                          # Metal tests run only on a Mac
ulmium bench mlx-community/Qwen3-0.6B-4bit      # speed at batch 1, 8 and 16
```

`csrc/` holds the kernels and the Objective-C++ core. `python/ulmium/` holds the scheduler, the
block pool, the tokenizer and the server. Run the install again after changing anything in
`csrc/`. The Metal tests compare logits with a plain NumPy version of the model.
`python docs/charts.py` draws the charts again, and `python docs/recording.py` records the
terminal.

To install the newest code from GitHub without a clone, run
`pip install git+https://github.com/Ulmium/ulmium`.

The name stands for Unified-memory Language Model Inference Using Metal.

## License

[Apache 2.0](https://github.com/Ulmium/ulmium/blob/main/LICENSE)
