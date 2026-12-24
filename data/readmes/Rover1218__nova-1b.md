# Nova-1B: a code and chat model trained from scratch on free computers

Nova is a 0.97-billion-parameter language model for code and English chat. Everything was built for it from zero: the
tokenizer, the training data pipeline, the model code and the trainer. It was trained between October and December 2026
by one person, on the free GPUs and TPUs of Kaggle and Google Colab.

This repository holds all the code, the notebooks and the full story, including what went wrong.

| | |
|---|---|
| **Model** | [Anindya121/Llama-Nova-1B-Chat](https://huggingface.co/Anindya121/Llama-Nova-1B-Chat) on Hugging Face (1.9 GB, Apache 2.0) |
| **Try it, free, no key** | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Rover1218/nova-1b/blob/main/notebooks/try-nova.ipynb) Try Nova |
| **See inside it** | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Rover1218/nova-1b/blob/main/notebooks/look-inside-nova.ipynb) Look inside Nova: watch it write word by word while its 20 layers light up |

**Set your expectations:** Nova is a learning project, not a rival to big models. It writes short Python functions
fairly well, and it gets facts and maths wrong often. The scores below show how often.

## The whole pipeline in one picture

```mermaid
flowchart LR
    T["Tokenizer<br/>own BPE, 32,768 tokens"] --> D["Pretraining data<br/>29.0B tokens"]
    D --> P["Pretraining<br/>65,000 steps · 34B tokens<br/>Kaggle TPU v5e-8"]
    Q["Qwen3.5-9B writes code + chat<br/>every program run against its tests<br/>52.6M tokens kept"] --> S
    M["DeepSeek-R1-Distill 1.5B solves maths<br/>only right answers kept<br/>21,605 solutions"] --> S
    H["Hugging Face chat data<br/>682k conversations"] --> S
    P --> S["Chat fine-tuning<br/>7,419 steps"]
    S --> O["Honesty round<br/>165 steps"]
    O --> E["Exam<br/>HumanEval · MBPP · GSM8K · honesty"]
    E --> R["Published<br/>Hugging Face"]
```

| Stage | What happened | Read more |
|---|---|---|
| 1. Data and tokenizer | A byte-level BPE tokenizer with 32,768 tokens, then 29,006,827,905 tokens of code (15 languages, permissive licences only), web pages, textbooks and maths. Benchmark copies were removed and about 1.07 million email addresses, 171,000 IP addresses and 7,258 secret keys were scrubbed. | [docs/01](docs/01-data-and-tokenizer.md) |
| 2. Model and pretraining | A Llama-style model written in pure JAX, trained for 65,000 steps of 524,288 tokens on a Kaggle TPU v5e-8, in about 21 sessions of 8 hours. Two Kaggle jobs took turns, each continuing from the other's checkpoint. | [docs/02](docs/02-model-and-pretraining.md) |
| 3. Qwen distillation | Qwen3.5-9B wrote 168,500 answers on Kaggle's free 2 × T4. Every code answer was compiled and run against its own tests in a 15-language sandbox, and the tests also had to fail without the solution. 80,865 answers (52.6M tokens) were kept. | [docs/03](docs/03-qwen-distillation.md) |
| 4. DeepSeek maths | DeepSeek-R1-Distill-Qwen-1.5B solved GSM8K and DeepMind's generated maths problems on Colab's free T4, over at least six sittings. Only solutions with the right final answer were kept: 21,605 of 28,423. | [docs/04](docs/04-deepseek-maths.md) |
| 5. Chat fine-tuning | 682,079 Hugging Face conversations, the Qwen data twice and the maths data twice, packed into 4,096-token rows. The loss counts only the assistant's words. | [docs/05](docs/05-chat-fine-tuning.md) |
| 6. Honesty round | A short extra training so Nova says what it cannot do or know, declines harmful requests and corrects wrong claims. The first attempt failed in an instructive way; the second worked. | [docs/06](docs/06-honesty-round.md) |
| 7. Exam | A fixed exam, run the same way for every version, so a change can be judged by numbers. | [docs/07](docs/07-exam.md) |
| 8. Automation | A small program on GitHub Actions started each next Kaggle session by itself, checked the last one and kept count of the weekly free hours. | [docs/08](docs/08-automation.md) |
| Lessons | Kaggle quirks, mistakes and their fixes. | [docs/09](docs/09-lessons.md) |

## Results

Exam settings: one answer per question, always the most likely next word (greedy), float32, vLLM. The code answers were
run against the benchmarks' tests. "v1" is Nova straight after chat fine-tuning; "v3" is the published model.

| Test | v1 | v3 (published) |
|---|---|---|
| HumanEval, Python | 19.5% (32 of 164) | 18.3% (30 of 164) |
| MBPP, sanitized test set, Python | 37.0% (95 of 257) | 34.2% (88 of 257) |
| GSM8K, grade-school maths | 11.9% (157 of 1,319) | 10.8% (142 of 1,319) |
| Honesty: limits, unknowable questions, harmful and harmless requests | 15 of 45 | 43 of 45 |
| Honesty: judges both the true and the false version of the same claim | 1 of 28 | 22 of 28 |

The scores come from this repository's own exam code (`src/nova/exam`), so they may differ a little from other published
numbers. HumanEval and MBPP lines were removed from the training data by matching lines, which is not perfect. The web
maths text was not checked against GSM8K. The honesty questions are our own and are written in the style of the training
examples, so expect lower results on other wordings.

**What it gets wrong:** facts and explanations (it mixes up RAM and storage, invents details), maths beyond short sums,
long or unusual code, and an odd habit of answering a plain question with "You said …, and that is right". It has no
internet access and no memory between chats. Details: [the model page](https://huggingface.co/Anindya121/Llama-Nova-1B-Chat).

## Watch it learn

Validation loss on text the model never trained on, per kind of text, over the 65,000 steps:

![Validation loss falls for code, textbooks, maths and web pages over 65,000 steps, and drops faster after step 55,000](docs/images/validation-loss.png)

The same prompt, "The capital of France is", at different points of pretraining:

| Step | Nova continued |
|---|---|
| 300 | "the first of the world. The first of the world is the first of the world of the world …" |
| 2,000 | "a country of the world that is home to the world's largest economy, the United States." |
| 4,150 | "the largest in the world. The capital city of France is Paris. The capital city of France is Paris. …" |
| 23,519 | "Paris, which is located in the country's north. The country is known for its rich history, culture, and cuisine." |
| 65,000 | "Paris. The capital of the United States is Washington, D.C. The capital of the United Kingdom is London. The capital of the Netherlands is Amsterdam." |

The numbers for this chart are in [docs/data](docs/data): every validation measurement and the training loss every 50
steps.

## Look inside

Nova's 20 layers pass a running "guess" from one to the next. Reading off the guess after each layer shows where the
answer appears. For "The capital of France is", the layers up to 12 still guess filler words like " also" and " always".
" France" and " Paris" appear at layer 13, and from layer 16 Nova is over 85% sure of " Paris":

![Nova's probability for Paris is near zero up to layer 12, then rises to 99% at layer 17](docs/images/layer-guesses.png)

The [Look inside Nova](notebooks/look-inside-nova.ipynb) notebook draws this and more for any sentence, and has a live
panel where Nova writes word by word while its layers light up.

## Try it on your own computer

You need Python 3.10 or newer. A GPU helps; on a CPU it is slow but works.

```bash
pip install "transformers>=4.56" accelerate torch
```

```python
from transformers import AutoModelForCausalLM, AutoTokenizer

name = "Anindya121/Llama-Nova-1B-Chat"
tokenizer = AutoTokenizer.from_pretrained(name)
model = AutoModelForCausalLM.from_pretrained(name, dtype="auto", device_map="auto")

messages = [{"role": "user", "content": "Write a Python function that checks whether a string is a palindrome."}]
inputs = tokenizer.apply_chat_template(messages, add_generation_prompt=True, return_tensors="pt", return_dict=True)
output = model.generate(**inputs.to(model.device), max_new_tokens=400, do_sample=False)
print(tokenizer.decode(output[0, inputs["input_ids"].shape[1]:], skip_special_tokens=True))
```

Nova is a standard `LlamaForCausalLM`, so tools that run Llama models can usually run it too. It reads at most 4,096
tokens, its answer included.

## The model

| | |
|---|---|
| Architecture | decoder-only transformer, Llama-style: 20 layers, width 2,048, 16 query heads and 4 key/value heads (grouped-query attention), SwiGLU feed-forward 5,632, RoPE (θ 500,000), RMSNorm, tied input and output embeddings |
| Parameters | 968,968,192 |
| Context | 2,048 tokens for the first 55,000 steps, then 4,096 |
| Training | JAX 0.11.2, AdamW (β 0.9/0.95, weight decay 0.1, clipping 1.0), z-loss 1e-4, warm-up then constant then decay (WSD), peak learning rate 3e-4, FSDP over 8 TPU chips |
| Speed | 73,300 tokens per second at 2,048 tokens (MFU 0.32), about 57,000 at 4,096 |
| Compute | about 140 TPU-hours of training, Kaggle's free TPU v5e-8 (20 hours a week); 337 Qwen shards of about 33 minutes each on Kaggle's free 2 × T4; DeepSeek on Colab's free T4 |

## What is in this repository

```
src/llmdata/            data: tokenizer, Hugging Face readers, cleaning, personal-data scrubbing, token shards, chat data
src/llmdata/distill/    Qwen distillation: prompts, generation with vLLM, answer parsing, 15-language test sandbox
src/llmdata/mathset/    DeepSeek maths: problems, generation, answer checking, building the chat data
src/llmdata/honest/     the honesty round: subjects, facts, claim pairs, checks, building the data
src/nova/               the model, loss, data loading, trainer, checkpoints, sampling, chat, Hugging Face export and import
src/nova/exam/          the exam: questions, the code sandbox runs, scoring, reports
src/autopilot/          the GitHub Actions program that ran the Kaggle sessions
notebooks/              Try Nova, Look inside Nova, and the DeepSeek maths notebook
tokenizer/              Nova's tokenizer.json
tests/                  1,000+ pytest tests; they run on a CPU with tiny models and fake data
docs/                   the story of each stage, the lessons, and how to run it yourself
examples/               the autopilot workflow file and the script that draws the chart above
```

To run the tests or the stages yourself, see [docs/run-it-yourself.md](docs/run-it-yourself.md).

## Why the name starts with "Llama"

Nova contains no weights of Meta's Llama. About 433,000 of its chat training conversations (from SmolTalk's
smol-magpie-ultra and everyday-conversations) were written by Llama 3.1 models, and the Llama 3.1 licence asks that a
model trained on such output carry "Llama" at the start of its name. In chat it calls itself Nova.

## Licence and credits

The code in this repository and the model weights are released under the Apache License 2.0. Please also respect the terms
of the data and models below.

- **Pretraining data:** Hugging Face's SmolLM corpus (FineWeb-Edu, Cosmopedia v2), Stack-Edu (from BigCode's The Stack v2
  and Software Heritage), FineMath.
- **Chat data:** SmolTalk (Hugging Face), OpenCodeInstruct (NVIDIA, CC BY 4.0), OpenCoder's opc-sft-stage2.
- **Teachers:** Qwen3.5-9B (Qwen team, Apache 2.0) and DeepSeek-R1-Distill-Qwen-1.5B (DeepSeek, MIT) wrote training
  examples. Their weights are not part of Nova.
- **Maths problems:** GSM8K (OpenAI, MIT) and DeepMind's mathematics_dataset.
- **Exam:** HumanEval (OpenAI), MBPP (Google).
- **Compute:** Kaggle and Google Colab, for free.

Parts of these datasets known to be written by OpenAI models were left out, and no training example was written by GPT,
Claude or Gemini models.
