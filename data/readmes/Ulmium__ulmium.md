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

### Questions about images and sound

Gemma 3, Gemma 4, Mistral Small 3.1 and 3.2, and Qwen3.5 and later can see. Gemma 4 E2B, E4B and 12B
can also hear. In the server, images are part of a message, as in the OpenAI API:

```sh
echo '{"messages": [{"role": "user", "content": [
  {"type": "image_url", "image_url": {"url": "data:image/jpeg;base64,'"$(base64 -i photo.jpg)"'"}},
  {"type": "text", "text": "What is in this picture?"}
]}]}' | curl http://localhost:8000/v1/chat/completions -H "Content-Type: application/json" -d @-
```

In Python, an image can also be a path, bytes or a PIL image:

```python
llm = LLM("mlx-community/gemma-4-26b-a4b-it-4bit")
print(
    llm.chat(
        [
            {
                "role": "user",
                "content": [
                    {"type": "image", "image": "photo.jpg"},
                    {"type": "text", "text": "What is in this picture?"},
                ],
            }
        ],
        max_tokens=200,
    )
)
```

Sound works the same way, with `{"type": "input_audio", "input_audio": {"data": "...", "format":
"wav"}}` in the server and `{"type": "audio", "audio": "voice.wav"}` in Python.

- JPEG, PNG, WebP and GIF work, up to 32 MB and 64 megapixels. Of animations, the model sees the
  first picture.
- The server does not fetch addresses or open files that a request names.
- Sound must be a WAV file of up to 30 seconds. Its channels are mixed into one.
- Google recommends to put images before the text, and sound after it. Its [model
  card](https://ai.google.dev/gemma/docs/core/model_card_4) also has a prompt for transcripts.
- With Gemma, an image takes up to 280 tokens, and a second of sound takes 25. Another question
  about the same image does not read it again.
- With Qwen, an image has a token for every 32 by 32 pixels, and at most 1,024. Larger ones are
  scaled down. `--image-tokens` allows up to 16,384, for finer details. But looking at an image
  takes about 1 second with 1,024 tokens, 4 with 2,048 and 19 with 4,096 on an M6.
- With Mistral, it is one for every 28 by 28 pixels, with the same limit, and larger images than
  1,540 pixels are always scaled down.
- With Mistral Small, we ran only the vision part on its own yet, not whole answers. Some MLX files
  have no vision part, such as those of Mistral Small 3.2 from mlx-community, and then only text
  works.
- What a model needs for images is loaded with the first one: 1.1 GB for Gemma 3 and Qwen,
  1.2 GB for Mistral Small, and 1.3 GB for Gemma 4 26B-A4B. Gemma 4 E2B and E4B need 0.4 GB for images and 0.9 GB for sound, and
  12B only 0.2 GB. If there is no room for it, a smaller `--max-context` helps.
- That memory is kept free from the start, so large models have less for the text of all requests
  together. `--image-tokens 0` turns images and sound off and gives it back. On a Mac with 32 GB,
  Qwen3.6-35B-A3B then has room for 107,808 tokens and not 80,544, and Qwen3.8-27B for 56,992 and
  not 49,728.
- Requests with images or sound do not use `--draft`.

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

Embedding models work through `/v1/embeddings` or from Python. They can be language models
such as Qwen3-Embedding, or BERT and RoBERTa models such as all-MiniLM, BGE and multilingual E5:

```python
llm = LLM("mlx-community/Qwen3-Embedding-0.6B-4bit-DWQ")
vectors = llm.embed(["What is the capital of China?", "Beijing is the capital of China."])
```

Vectors have unit length, unless the files of a model ask for something else. `dimensions`
shortens them, which only keeps its quality in models trained for it, as Qwen3-Embedding and
EmbeddingGemma are. A text that is longer than the model allows gives an error.

Ulmium adds no instructions to your texts, but many models were trained with some. Their model
cards say which. For search, for example:

| Model | Query | Document |
|---|---|---|
| Qwen3-Embedding | `Instruct: <task>\nQuery:<query>` | the text alone |
| EmbeddingGemma | `task: search result \| query: <query>` | `title: none \| text: <text>` |
| multilingual E5 | `query: <query>` | `passage: <text>` |

### Hidden states

Models such as LTX-2 use a language model to read their prompts, and want what each of its
layers made of them. `llm.hidden_states(text)` returns that as an array
`[layers + 1][tokens][dim]`, from the embeddings to the output of the last layer, before the
final norm.

### Reranking

Rerankers say how well each of your documents answers a query. Ulmium runs Qwen3-Reranker, and
BERT and RoBERTa models with one score, such as bge-reranker-v2-m3 and ms-marco-MiniLM:

```sh
ulmium serve mlx-community/Qwen3-Reranker-0.6B-4bit
curl http://localhost:8000/v1/rerank -H "Content-Type: application/json" -d '{
  "query": "What is the capital of China?",
  "documents": ["Gravity attracts bodies.", "The capital of China is Beijing."],
  "top_n": 1
}'
```

The results are sorted, best first, in the format that Jina and vLLM use.
`"return_documents": false` leaves the texts out, and `instruction` tells Qwen3-Reranker what to look
for. Scores go from 0 to 1, but some models, such as ms-marco-MiniLM, ask for scores without
limits. In Python:

```python
llm = LLM("mlx-community/Qwen3-Reranker-0.6B-4bit")
scores = llm.rerank("What is the capital of China?", ["Gravity attracts bodies.", "Beijing"])
```

Nothing in the config of Qwen3-Reranker tells it from a chat model, so Ulmium looks at its other
files and its name. If that fails, use `ulmium serve --rerank` or `LLM(model, rerank=True)`.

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

### Changing images

FLUX.2 klein looks at one or more images and follows what the prompt says about them:

```sh
ulmium image mflux-community/flux2-klein-4b-mflux-q8 "make the fox blue" --image fox.png -o blue.png
ulmium image mflux-community/flux2-klein-4b-mflux-q8 "put the fox of image 1 on the boat of image 2" \
  --image fox.png --image boat.jpg
```

Z-Image-Turbo cannot do that, as it was made for text only. It can start from one image instead of
pure noise. `--strength` says how much may change, from just above 0 to 1. The prompt then describes
the whole result. The default of 0.6 keeps the scene and changes details, and another style needs
about 0.9:

```sh
ulmium image Tongyi-MAI/Z-Image-Turbo "an oil painting of a fox in the snow" --image fox.png --strength 0.9
```

In Python, pass `images=["fox.png"]` to `generate`, as files, bytes or arrays. PNG, JPEG and WebP
work. Without a size, the result has the shape of the first image, with at most a megapixel.

### Videos with sound

```sh
ulmium video dgrauet/ltx-2.3-mlx-q8 "waves break on a beach at sunset" --size 768x512 --frames 97
```

This writes an MP4 file with the video encoder of macOS. The prompt is read by Gemma 3 12B
(`mlx-community/gemma-3-12b-it-4bit`), which is downloaded too. The parts of the model take
turns in memory, as they don't fit in 32 GB together.

A video can also start from an image, which becomes its first frame. The prompt says what happens
then:

```sh
ulmium video dgrauet/ltx-2.3-mlx-q8 "the fox turns its head and runs off" --image fox.png -o fox.mp4
```

In Python, pass `image="fox.png"` to `generate`. If the image has another shape than the video, its
middle is used. The model learned from compressed videos, so the image is compressed a little
first, and small details of it can get lost.

### Images and videos through the server

`ulmium serve` also takes the models for images and videos, one model per server. Images have the
shape of OpenAI's API:

```sh
ulmium serve mflux-community/flux2-klein-4b-mflux-q8 --port 8000

curl http://localhost:8000/v1/images/generations -H "Content-Type: application/json" \
  -d '{"prompt": "a fox in the snow", "size": "1024x1024"}' | jq -r '.data[0].b64_json' | base64 -d > fox.png
curl http://localhost:8000/v1/images/edits -F "image[]=@fox.png" -F "prompt=make the fox blue" \
  | jq -r '.data[0].b64_json' | base64 -d > blue.png
```

Videos take minutes, so a request starts a job. You then ask for its state, and fetch the video when
it is `completed`:

```sh
ulmium serve dgrauet/ltx-2.3-mlx-q8 --port 8000

curl http://localhost:8000/v1/videos -F "prompt=the fox runs off" -F "seconds=4" -F "size=768x512" \
  -F "input_reference=@fox.png"
curl http://localhost:8000/v1/videos/video_123
curl http://localhost:8000/v1/videos/video_123/content -o fox.mp4
```

This is the shape of OpenAI's Videos API, which OpenAI itself shut down in September 2026.
`GET /v1/videos` lists the jobs and `DELETE` removes one.

- `n`, `output_format` (`png`, `jpeg`, `webp`) and `output_compression` work for images. Ulmium also
  takes `seed`, `steps` and `strength` for images, and `seed` and `frame_rate` for videos.
- `quality` and `moderation` change nothing. Masks, transparent backgrounds and streaming are
  errors.
- Images to change are uploaded or sent as base64 data URLs, up to 4 per request. The server never
  opens a path or fetches an address that a request names.
- LoRAs are chosen when the server starts, with `--lora`.
- Images and videos are made one after the other. The newest 20 videos are kept until the server
  stops.

### LoRAs

A LoRA is a small file that changes a model, for example to draw in one style. `--lora` adds one to
an image or video model. Give it again for more of them, and add a strength after a colon if 1 is
too much or too little:

```sh
ulmium image Tongyi-MAI/Z-Image-Turbo "a red fox" --lora style.safetensors:0.8 --lora detail.safetensors
```

In Python, that is `ImageModel(model, loras=[("style.safetensors", 0.8), "detail.safetensors"])`,
and the same for `VideoModel`. A file on Hugging Face is written `owner/repository/file.safetensors`.

The file must be a LoRA for that very model. Names as diffusers, PEFT, ComfyUI and kohya write them
work. If any part of a file does not fit the model, loading stops with an error. LoKr, LoHa and DoRA
files don't work. Ulmium adds the LoRAs to the weights while it loads them and rounds the result to
8 bits, so a step does the same work as without them.

## Models

Ulmium loads 4-bit and 8-bit MLX checkpoints of these families of language models, and
[GGUF files](#gguf-files) of most of them.

| Family | Run on our Mac |
|---|---|
| Qwen3 | 0.6B, 4B, 14B, 32B |
| Qwen3 mixture of experts | 30B-A3B |
| Qwen3.5, 3.6 and 3.8 | Qwen3.8-27B, Qwen3.6-35B-A3B |
| Qwen4 mixture of experts | Qwen4-35B-A3B |
| Gemma 3 | 12B |
| Gemma 4 | E2B, E4B, 12B, 26B-A4B |
| gpt-oss, with experts in MXFP4 | gpt-oss-20b |
| Qwen2 and 2.5 | Qwen2.5-0.5B, Qwen2.5-Coder-7B |
| Mistral | Mistral-7B-Instruct-v0.3 |
| Mistral Small 3 | tested with small random models only |
| Llama | Llama-3.2-1B |
| Qwen3-Embedding | 0.6B |
| Qwen3-Reranker | 0.6B |

These embedding models and rerankers run from their original files with 16-bit or 32-bit weights, but
for EmbeddingGemma, which we ran in 4 bits:

| Family | Run on our Mac |
|---|---|
| BERT and RoBERTa embeddings | all-MiniLM-L6-v2, bge-small-en-v1.5, multilingual-e5-small |
| BERT and RoBERTa rerankers | ms-marco-MiniLM-L6-v2, bge-reranker-v2-m3 |
| EmbeddingGemma | `mlx-community/embeddinggemma-300m-4bit` |

And these models for images and videos:

| Model | Checkpoint | Makes |
|---|---|---|
| FLUX.2 klein 4B | `mflux-community/flux2-klein-4b-mflux-q8` | images |
| Z-Image-Turbo | `Tongyi-MAI/Z-Image-Turbo` | images |
| LTX-2.3, distilled | `dgrauet/ltx-2.3-mlx-q8` | videos with sound |

Read the licenses of the models before you use them: that of LTX-2.3 has conditions for companies.

### GGUF files

Give the path of a file, or a repository on Hugging Face with the file you want after a colon:

```sh
ulmium serve unsloth/Qwen3-14B-GGUF:Q4_0
ulmium generate ~/models/Qwen3-14B-Q4_K_M.gguf "Why is the sky blue?"
```

Without the colon, Ulmium takes Q4_K_M, or else Q4_0. The settings, the tokenizer and the chat
template come from the file. If a model is split into several files, give any of them.

- **Models:** Llama, Mistral 7B and Small 3, Qwen2 and 2.5, Qwen3, Qwen3.5 to 3.8, Qwen4, Gemma 3,
  Gemma 4 and gpt-oss, with their mixtures of experts.
- **Images and sound:** these need a second file, whose name starts with mmproj, see below.
- **Weights:** Q2_K, Q3_K, Q4_0, Q4_1, Q4_K, Q5_0, Q5_1, Q5_K, Q6_K, Q8_0, IQ2, IQ3, IQ4, F16, BF16
  and F32, in any mix. IQ1 and the ternary types are refused. The experts of gpt-oss must be in
  MXFP4, as they are in the files of ggml-org and unsloth.
- **Memory:** weights are converted while they load. In Q4_0 files they take 4.5 bits each with
  their scales, and in Q8_0 files 8.5. Q4_1 and Q4_K take 5 bits. Q5_1 and Q5_K take 9, and
  Q5_0 8.5. Q6_K, IQ4 and the types without quantization become 8 bits, and take 8.5.
- **2 and 3 bits:** these weights become 4 bits, so they take 5 bits each in memory, as much as
  Q4_K. If there is a 4-bit file of the same model, use that: it is better and no larger in memory.
  Q3_K, IQ2_XS and IQ2_S lose some precision on the way. With Qwen3-4B, perplexity was 2% higher
  than in llama.cpp for Q3_K_M, 5% for IQ2_M and 7% for IQ2_S and IQ2_XS. It was 1% higher for Q2_K,
  2% for IQ3_XXS, 3% for IQ2_XXS, and 0.2% for IQ3_M and IQ4_XS. Larger models lose less: Qwen3-14B
  in Q2_K, Q3_K_M and UD-IQ2_M and Qwen4-35B-A3B in UD-IQ2_XXS were all within 1%.
- **Speed:** Q4_0 is the fastest. Qwen3-14B in Q4_0 reads a prompt of 1024 tokens 1.9 times as
  fast as in llama.cpp, and generates about as fast (17.4 and 17.2 tokens per second). The 4-bit
  MLX checkpoint is a bit faster still: 6% for prompts, 5% for one answer, and 17% for 8 at once.

What a model sees and hears with is in a file of its own, of about 1 GB. Ulmium uses it if it is in
the same folder as the model. `--mmproj` names a file somewhere else, or a repository to download it
from:

```sh
ulmium serve unsloth/Qwen3.8-27B-GGUF:Q4_0 --mmproj unsloth/Qwen3.8-27B-GGUF
```

It takes the one in BF16, or else F16, unless a part of another name stands after a colon. Without
`--mmproj`, nothing is downloaded for this, and a question about an image gets an error that says
so. In Python, that is `LLM(model, mmproj=...)`. This works for the same models as
with MLX checkpoints: Gemma 3, Gemma 4, Mistral Small 3.1 and 3.2, and Qwen3.5 to Qwen4. The files
can be in BF16, F16, F32 or Q8_0. They hold the same weights as those of MLX, except that some MLX
files round the last matrix to 4 bits.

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
  the 4-bit Qwen4-35B-A3B. They stay in the file, which can also be a GGUF file, and every step
  reads only the rows it needs.

## Not done yet

Ulmium is young and changes quickly. These are missing:

- Prompts with sound for models other than Gemma 4 E2B, E4B and 12B
- Prompts with videos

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
block pool, the tokenizer, the server and the parts that read images. Run the install again after
changing anything in `csrc/`. The Metal tests compare logits with a plain NumPy version of the model.
`python docs/charts.py` draws the charts again, and `python docs/recording.py` records the
terminal.

To install the newest code from GitHub without a clone, run
`pip install git+https://github.com/Ulmium/ulmium`.

The name stands for Unified-memory Language Model Inference Using Metal.

## License

[Apache 2.0](https://github.com/Ulmium/ulmium/blob/main/LICENSE)
