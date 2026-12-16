# Loupe

Open any language model on Hugging Face as an isometric map of its parts, run small ones on your own GPU, and switch parts off to see what changes. Everything happens in the browser: there is no server.

**[Try it at d3xvn.com/loupe](https://d3xvn.com/loupe)**

![SmolLM2 after a run: each block's plate shows its logit lens, and " Paris" appears in the last block](docs/run.png)

## What it does

- **Opens any model.** Give it a Hugging Face model ID, or drop in safetensors files with their `config.json`. Loupe reads only the config and the short index at the start of each safetensors file, a few kilobytes per file, so even a 30B-parameter model opens in a second or two. Mixture-of-experts, encoder-decoder and vision-language models each get their own layout.
- **Runs small models on your GPU.** Pressing Run downloads the weights straight from Hugging Face and runs the model on a WebGPU engine written for Loupe, with no ML library. Llama-style models (Llama, Mistral, Qwen2, Qwen3, SmolLM2) and GPT-2 run, up to about 2.5 GB of weights and 128 tokens of prompt. The weights stay cached in the browser after the first download.
- **Shows what each part does.** Each block's plate shows its logit lens, the model's best guess for the next token if it stopped after that block. Bar heights show how strongly each attention head and MLP responded, every head shows where the last token looks, and the MLP panel lists its most active neurons.
- **Switches parts off.** Any attention head, attention layer or MLP can be switched off, which zeroes its output. Loupe compares the new prediction with the original and continues the text from both, side by side. Edits are saved in the URL, so an experiment can be shared as a link.

| Where a head looks | Switching an MLP off |
| --- | --- |
| ![Head 4 of block 23 puts 93% of its attention on " France"](docs/head.png) | ![With block 29's MLP off, " Paris" drops from 47% to 16%](docs/ablate.png) |

![Qwen3-30B-A3B, a mixture-of-experts model, opened for exploring](docs/moe.png)

## The engine

The engine in `src/lib/loupe/engine` is about 1,500 lines of TypeScript and WGSL.

- **Weights stay as stored.** bfloat16 and float16 weights are uploaded to the GPU as they are, two to a 32-bit word, and unpacked inside the matmul shader. Activations are float32. GPT-2's Conv1D weights are transposed on upload.
- **Hand-written kernels.** Embedding lookup, matmul, RMSNorm and LayerNorm, QK-norm, RoPE (including Llama 3 and linear scaling), causal attention with grouped KV heads, SiLU and GELU MLPs, and the residual adds. Constants are baked into each shader, and a whole forward pass is recorded once and replayed.
- **Instrumented for inspection.** One pass also produces the logit lens for every block, each head's output size, the attention pattern and the MLP activations at the last token. A per-block edits buffer scales each head, the attention output and the MLP output by 0 or 1, which is how parts are switched off.
- **Streaming loader.** Each safetensors file is fetched with one request and streamed to the GPU in 8 MB pieces, and the download is kept in the Cache API.
- **Tokenizer.** A byte-level BPE tokenizer that reads `tokenizer.json`, including the GPT-2, Llama 3 and Qwen pre-tokenizer patterns and special tokens.

### Verified against transformers

`/verify` runs SmolLM2-135M-Instruct, GPT-2 and Qwen3-0.6B on "The capital of France is", unedited, with head 3 of block 5 off and with block 2's MLP off, and compares the result with Hugging Face transformers in float32. The reference files in `public/reference` come from [`scripts/reference/ref.py`](scripts/reference/ref.py).

| Model | Tokens | Top-5 probabilities | Logit lens argmax | Head and MLP output sizes |
| --- | --- | --- | --- | --- |
| SmolLM2-135M-Instruct | identical | within 1.6e-5 | 31 of 31 | within 4.9e-6, relative |
| GPT-2 | identical | within 3.8e-6 | 13 of 13 | within 2.2e-6, relative |
| Qwen3-0.6B | identical | within 8.9e-5 | 29 of 29 | within 9.9e-6, relative |

The numbers are the worst case across the three runs.

## The map

`src/lib/loupe/source.ts` reads the Hugging Face API and the safetensors headers, `anatomy.ts` groups the tensors into parts (embeddings, attention, MLP or experts, norms, output head, vision tower) by name, and `scene.ts` lays them out as isometric boxes on a snaking board, one plate per block. The editor in `src/components` draws the scene as SVG, with heads and experts merging into one box when they would be too small to see.

## Running it locally

```bash
npm install
npm run dev
```

Then open [localhost:3000](http://localhost:3000). Running models needs a browser with WebGPU, such as recent Chrome, Edge or Safari.

## Limits

- Only Llama-style decoders and GPT-2 run. Everything else, including mixture-of-experts and encoder-decoder models, can be explored but not run.
- Models up to about 2.5 GB, and prompts up to 128 tokens. There is no KV cache, so continuing the text reruns the whole prompt for each token.
- Quantized weights are not supported.

## License

[MIT](LICENSE)
