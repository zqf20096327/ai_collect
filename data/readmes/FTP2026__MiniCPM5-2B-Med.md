[![MiniCPM5-2B-Med · Medical reasoning in English and Chinese](assets/banner.png)](https://huggingface.co/freedomking/MiniCPM5-2B-Med)

**English** · [简体中文](README_zh.md) · [Hugging Face](https://huggingface.co/freedomking/MiniCPM5-2B-Med) · [Evaluation](#evaluation) · [Quick start](#quick-start)

## MiniCPM5-2B-Med

**MiniCPM5-2B-Med** is a compact language model for medical question answering in English and Chinese. [FTP2026](https://github.com/FTP2026) adapted [OpenBMB’s MiniCPM5-2B](https://github.com/OpenBMB/MiniCPM) through full-parameter supervised fine-tuning and reinforcement learning.

We study how small models handle two kinds of medical questions. For multiple-choice questions, we check the selected option against an answer key. For open-ended questions, we use a rubric to assess the explanation, including whether it covers important details and gives appropriate guidance.

## Highlights

- **Medical reasoning** — The model supports research on medical knowledge, clinical cases, and patient education in single-turn and multi-turn conversations.
- **Compact model** — The full BF16 weights for approximately 2.5 billion parameters occupy 4.69 GiB.
- **Direct loading** — Transformers can load the complete checkpoint and native chat template directly from Hugging Face.

## News

**December 27, 2026** · We released [MiniCPM5-2B-Med](https://huggingface.co/freedomking/MiniCPM5-2B-Med), our first medical model based on MiniCPM5.

## Evaluation

We compared MiniCPM5-2B-Med with the original MiniCPM5-2B on the full [HealthBench](https://openai.com/index/healthbench/) Hard and Professional sets.

![Mean rubric scores improved by 24.38 points on HealthBench-Hard and 22.71 points on HealthBench-Professional.](assets/evaluation.png)

| Benchmark | Questions | MiniCPM5-2B | MiniCPM5-2B-Med | Gain |
| --- | ---: | ---: | ---: | ---: |
| HealthBench-Hard | 1,000 | 18.21 | **42.59** | +24.38 |
| HealthBench-Professional | 525 | 32.89 | **55.60** | +22.71 |

Scores are reported on a 0–100 scale using DeepSeek V4.1 Flash as the evaluator.

## Training methodology

### Stage 1 · Medical supervised fine-tuning

We trained all parameters with [LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory) on 21,836 medical examples for three epochs. We used a peak learning rate of 1e-5 and a context length of 10,240 tokens.

### Stage 2 · Reinforcement learning

Starting from the third-epoch checkpoint, we applied [DAPO](https://arxiv.org/abs/2503.14476) to a pool of 6,058 questions. The model generated eight responses per question. We used answer keys for multiple-choice questions and [HuatuoGPT-3-Grader-8B](https://huggingface.co/FreedomIntelligence/HuatuoGPT-3-Grader-8B) for rubric-based scoring of open-ended responses. We used dynamic sampling, a learning rate of 1e-6, and a response limit of 8,192 tokens.

## Quick start

Install PyTorch and Transformers.

```bash
pip install -U torch "transformers>=4.57.6"
```

Load the tokenizer and model from Hugging Face.

```python
from transformers import AutoModelForCausalLM, AutoTokenizer

model_id = "freedomking/MiniCPM5-2B-Med"
tokenizer = AutoTokenizer.from_pretrained(model_id)
model = AutoModelForCausalLM.from_pretrained(model_id, dtype="auto").eval()
```

See the [model card](https://huggingface.co/freedomking/MiniCPM5-2B-Med#quickstart) for an inference example and checks for incomplete answers.

## Research directions

We are studying when small models should stop reasoning to leave enough room for a complete answer. Other areas of interest include medical alignment, local inference, and reliable evaluation of medical responses.

## Acknowledgements

We thank the teams behind [MiniCPM](https://github.com/OpenBMB/MiniCPM), [LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory), [HuatuoGPT-3](https://github.com/FreedomIntelligence/HuatuoGPT-3), [SGLang](https://github.com/sgl-project/sglang), and [HealthBench](https://openai.com/index/healthbench/).

## Medical safety

This model is for research and education. It can give inaccurate or incomplete answers. Do not use its output for diagnosis, prescribing, or emergency triage without review by a qualified healthcare professional.
