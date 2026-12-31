<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/header-dark.svg">
    <img src="assets/readme/header-light.svg" alt="Fine-tuning LLMs. A customer writes: My fridge is leaking. The model returns a ticket: product fridge, issue leak, not urgent, an engineer will visit within 24 hours." width="840">
  </picture>
</p>

<p align="center">
  Complete LLM fine-tuning notebooks and Python files, from the first training loop to a served model.<br>
  LoRA, DPO, multi-GPU, RAG, quantization and deployment, all runnable on a laptop.
</p>

<p align="center">
  <a href="#quick-start"><b>Quick start</b></a> ·
  <a href="#the-map"><b>Map</b></a> ·
  <a href="#projects"><b>Projects</b></a> ·
  <a href="#reading-the-numbers"><b>Reading the numbers</b></a> ·
  <a href="Fine-Tuning-LLMs-Notes-Ramakrushna-Mohapatra.pdf"><b>The notes (PDF)</b></a>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-1a1a1a?style=flat-square&labelColor=fafaf5" alt="MIT License"></a>
  <a href="#projects"><img src="https://img.shields.io/badge/projects-14-D63F29?style=flat-square&labelColor=fafaf5" alt="14 projects"></a>
  <a href="setup.sh"><img src="https://img.shields.io/badge/python-3.12-D63F29?style=flat-square&labelColor=fafaf5" alt="Python 3.12"></a>
</p>

---

## One job, start to finish

Nimbu Appliances is a made-up shop with a busy help desk. A customer writes in, and the model must answer with one JSON ticket:

```text
My fridge is leaking.
```
```json
{"product": "fridge", "issue": "leak", "urgent": false, "reply": "An engineer will visit within 24 hours."}
```

The model is SmolLM2-135M, small enough to train on a laptop CPU in minutes. Before training it gets 0% of the tickets right. Most projects work on this same help desk, so you can see what each technique adds.

The core ideas are written by hand before a library takes over:

| You write | Then you use |
|-----------|--------------|
| A training loop | TRL's `SFTTrainer` |
| A LoRA layer in 12 lines | PEFT, and a 4-bit base with bitsandbytes |
| The PPO clip on a three-reply toy | TRL's `DPOTrainer` and `GRPOTrainer` |
| GPTQ in 20 lines | llama.cpp and GGUF files |
| A layer and a model cut in two | Accelerate's automatic placement |
| An OpenAI-style server | The OpenAI client and LangChain |

## Quick start

You need git, [uv](https://docs.astral.sh/uv/) and, on a Mac, the Xcode command line tools. No GPU and no API key.

```bash
git clone https://github.com/Ramakm/llm-finetuning.git
cd llm-finetuning

./setup.sh              # one environment for all projects
./run_all.sh 00 01      # make the data, train your first model
```

Prefer to read and run cell by cell? Open the notebooks with `.venv/bin/jupyter lab`. They are saved with their results, so you can also read them on GitHub without running anything.

After projects 01 and 02 you can serve your own model:

```bash
cd 05-openai-serving
API_KEY=dev-key MODEL_PATH=../02-lora-qlora/runs/merged \
  ../.venv/bin/uvicorn serve.app:app --port 8000
```

```bash
curl localhost:8000/v1/chat/completions \
  -H "Authorization: Bearer dev-key" -H "Content-Type: application/json" \
  -d '{"model": "nimbu-desk", "messages": [{"role": "user", "content": "My fridge is leaking."}]}'
```

## The map

Trained models are not in the repo. Follow the arrows: each project uses the model trained by the one before it.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/map-dark.svg">
    <img src="assets/readme/map-light.svg" alt="Project 01 feeds 02, 03 and 12. Project 02 feeds 05, 07, 11 and 12. Projects 00, 04, 06, 08, 09, 10 and 13 need no trained model." width="840">
  </picture>
</p>

| If you want to… | Take |
|-----------------|------|
| Fine-tune a model for the first time | 00 → 01 → 02 |
| Change how a model behaves | 01 → 03 |
| Put a model behind an API | 01 → 02 → 05 → 11 → 12 |
| Make a model smaller | 01 → 02 → 07 |
| Understand training on many GPUs | 04 → 09 → 10 |
| See everything in one notebook | 13 |

## Projects

Each folder has a notebook and a README with its files and results. "Right" means that product, issue and urgency are all correct.

### Train

| # | Project | What came out |
|---|---------|---------------|
| 00 | [Setup and data](00-setup-and-data/) | 640 training and 60 test messages, none in both |
| 01 | [General fine-tuning](01-general-sft/) | From 0% to 60% of tickets right |
| 02 | [LoRA, QLoRA and 4-bit](02-lora-qlora/) | 68% right with a 19.6 MB adapter; the full model is 538 MB |
| 03 | [DPO, GRPO and PPO](03-dpo-grpo-ppo/) | DPO: kind replies from 0 to 40 of 40. GRPO: tickets got worse, 20% to 12% |

### Scale

| # | Project | What came out |
|---|---------|---------------|
| 04 | [Multi-GPU training](04-multi-gpu/) | DDP and FSDP checked with CPU processes as workers |
| 08 | [Low-RAM tuning](08-low-vram/) | Checkpointing cuts saved activations from 868 to 153 MB |
| 09 | [Large models](09-large-models/) | A checkpoint from 4 workers resumes on 2, and the other way round |
| 10 | [Auto parallelism](10-auto-parallel/) | A small planner that says which models fit on 8 GPUs |

### Serve

| # | Project | What came out |
|---|---------|---------------|
| 05 | [OpenAI-style serving](05-openai-serving/) | 20 of 20 answers identical through HTTP and in-process |
| 06 | [RAG](06-rag/) | The right page is in the top 3 for 12 of 12 questions |
| 07 | [Quantization and GGUF](07-quantize-gguf/) | 271 MB down to 145 MB with the same score |
| 11 | [Token streaming](11-streaming/) | First words in 0.1 to 0.2 s; the KV cache makes 200 tokens 2.8 times faster |
| 12 | [Kubernetes and cloud](12-deploy/) | Load test, canary router and a release gate that says no |

### Put it together

| # | Project | What came out |
|---|---------|---------------|
| 13 | [The full project](13-full-project/) | Fails its own gate, repairs the data, and goes from 75% to 92% on a closed test |

Projects 01, 02 and 03 also have an `exercises.ipynb` with the "try it yourself" experiments from the notes.

## Reading the numbers

All results come from an M5 Mac with 16 GB of memory, on the CPU.

- **They differ from the notes.** The PDF shows only part of the data, so the messages were written again. Project 01 gets 60% where the notes get 90%.
- **They are a little optimistic.** More training phrasings were added after seeing which test messages failed. No test message was copied.
- **The test sets are small**, 20 to 60 messages in most projects. A gap of a few points can be luck.
- **Failures stay in.** GRPO made its model worse, and the final model still calls "the geyser smells burnt" not urgent.

<details>
<summary><b>What has not been run</b></summary>

<br>

These files need hardware or accounts we did not have. Treat them as starting points.

| Needs | Files |
|-------|-------|
| An NVIDIA GPU | [`08b_colab_unsloth.ipynb`](08-low-vram/08b_colab_unsloth.ipynb), [`gptq_example.py`](07-quantize-gguf/gptq_example.py), the [Axolotl and LLaMA Factory configs](01-general-sft/configs/) |
| Several NVIDIA GPUs | [`colossal_example.py`](10-auto-parallel/colossal_example.py), the DeepSpeed and FSDP configs in [04](04-multi-gpu/configs/) and [09](09-large-models/configs/) |
| Docker, a cluster, a cloud account or Ollama | The files in [`12-deploy/deploy/`](12-deploy/deploy/) and the [`Modelfile`](07-quantize-gguf/Modelfile) |

</details>

## Repository layout

| Path | What's there |
|------|--------------|
| `00-…` to `13-…` | One folder per project: notebook, scripts, configs, README |
| [`common/nimbu.py`](common/nimbu.py) | The data, the score and the helpers every project shares |
| [`setup.sh`](setup.sh) | Builds the environment in `.venv` |
| [`run_all.sh`](run_all.sh) | Runs every notebook in order, or only the ones you name |
| [The notes](Fine-Tuning-LLMs-Notes-Ramakrushna-Mohapatra.pdf) | The PDF these projects follow. Each project README gives its pages |

Everything runs on the CPU, or on an NVIDIA GPU if you have one. To try an Apple GPU, set `NIMBU_DEVICE=mps`; long runs made ours hang.

## Maintainer

<table>
  <tr>
    <td width="96"><img src="https://github.com/Ramakm.png?size=192" width="88" alt="Ramakrushna Mohapatra"></td>
    <td>
      <b>Ramakrushna Mohapatra</b><br>
      Sr. Data Scientist · GenAI &amp; LLM engineer · Tech trainer · Founder of GrowTechie<br>
      <a href="https://www.linkedin.com/in/ramakrushnamohapatra"><img src="assets/readme/icons/linkedin.svg" width="16" height="16" alt="LinkedIn"> ramakrushnamohapatra</a> &nbsp;·&nbsp;
      <a href="https://www.instagram.com/techwith.ram/"><img src="assets/readme/icons/instagram.svg" width="16" height="16" alt="Instagram"> techwith.ram</a> &nbsp;·&nbsp;
      <a href="https://x.com/techwith_ram"><img src="assets/readme/icons/x.svg" width="16" height="16" alt="X (Twitter)"> techwith_ram</a>
    </td>
  </tr>
</table>

New to agents too? See the companion course, [Agentic AI from Scratch](https://github.com/Ramakm/agentic-ai-from-scratch).

## License

[MIT](LICENSE) © 2026 Ramakrushna Mohapatra.
