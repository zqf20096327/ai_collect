# HateMirage @ ICON 2026: QLoRA fine-tuning for Faux Hate Target, Intent and Implication

Team **Tensor_Titan** · Ganesh Nadkarni · Models on Hugging Face: [Ganesh-Nadkarni](https://huggingface.co/Ganesh-Nadkarni)

Code for our system in the **HateMirage** shared task at ICON 2026. Given a Faux Hate comment (hateful, and driven by a fake or debunked narrative; English and Hindi-English code-mixed), the system produces

- **Task A**: the **Target** of the comment, a short span;
- **Task B**: the **Intent** (the motive) and the **Implication** (the likely social consequence), one sentence each.

We fine-tune instruction-tuned 7B language models with **QLoRA** (4-bit NF4 frozen base model plus LoRA adapters), with one prompt per field and a single epoch on the released training split. We trained two models with the same recipe, **Mistral-7B-Instruct-v0.3** and **Qwen2.5-7B-Instruct**.

> **Best model: the Mistral-7B adapter.** It scored higher than the Qwen adapter on every field of our held-out split, and it is the one we submitted. Hub: [`Ganesh-Nadkarni/hatemirage-mistral-7b-qlora`](https://huggingface.co/Ganesh-Nadkarni/hatemirage-mistral-7b-qlora).

## The two models

| | **Mistral-7B-Instruct-v0.3** (best, final) | Qwen2.5-7B-Instruct (comparison) |
|---|---|---|
| Role | Submitted for the test set | Comparison run, not submitted |
| Adapter on Hugging Face | [`hatemirage-mistral-7b-qlora`](https://huggingface.co/Ganesh-Nadkarni/hatemirage-mistral-7b-qlora) | [`hatemirage-Qwen2.5-7B`](https://huggingface.co/Ganesh-Nadkarni/hatemirage-Qwen2.5-7B) |
| Base model | `mistralai/Mistral-7B-Instruct-v0.3` | `Qwen/Qwen2.5-7B-Instruct` |
| Held-out Task A (Target) | **0.7740** | 0.7616 |
| Held-out Intent | **0.6174** | 0.5978 |
| Held-out Implication | **0.4909** | 0.4859 |
| Held-out Task B | **0.5542** | 0.5419 |
| Official test, Task A / Task B (overall) | **0.7859 / 0.5801** | not submitted |
| Trainable parameters | 41.9M (0.58%) | 40.4M (0.53%) |
| Training time, 1 epoch (Colab GPU) | about 1 h 42 min | about 2 h 02 min |
| Adapter size | about 173 MB | about 173 MB |

Held-out scores are the mean of SBERT similarity and ROUGE-L F1 on 316 comments that were never used for training. Mistral is ahead on every field, and it was also ahead before fine-tuning (zero-shot). The margin after fine-tuning is small (about 0.01 to 0.02) and comes from single runs, so treat it as consistent but not conclusive. Each Hub page has a model card with the loading code, prompt format, training details, scores and limitations.

An adapter must be loaded on the base model it was trained on. Loading it on a different one raises no error but produces garbled text.

Load either adapter from the Hub (the prompt format is on the model cards and in `format_prompt` in `code/zero_shot.py`):

```python
import torch
from peft import PeftModel
from transformers import AutoModelForCausalLM, AutoTokenizer, BitsAndBytesConfig

BASE, ADAPTER = "mistralai/Mistral-7B-Instruct-v0.3", "Ganesh-Nadkarni/hatemirage-mistral-7b-qlora"   # best model
# BASE, ADAPTER = "Qwen/Qwen2.5-7B-Instruct", "Ganesh-Nadkarni/hatemirage-Qwen2.5-7B"                  # comparison

bnb = BitsAndBytesConfig(load_in_4bit=True, bnb_4bit_quant_type="nf4",
                         bnb_4bit_use_double_quant=True, bnb_4bit_compute_dtype=torch.float16)
tok = AutoTokenizer.from_pretrained(ADAPTER)
model = AutoModelForCausalLM.from_pretrained(BASE, quantization_config=bnb, device_map="auto")
model = PeftModel.from_pretrained(model, ADAPTER).eval()
```

## Results

Official test scores of our primary run (the Mistral adapter), as the mean of Sentence-BERT similarity and ROUGE-L F1:

| Task | SBERT | ROUGE-L F1 | Overall |
|---|---|---|---|
| A (Target) | 0.8257 | 0.7460 | 0.7859 |
| B (Intent + Implication) | 0.7485 | 0.4118 | 0.5801 |

What we tried, scored locally on the 316-comment held-out split (single runs, so differences below about 0.01 are noise):

| Approach | Task A | Task B |
|---|---|---|
| Qwen2.5-7B zero-shot | 0.4589 | 0.3549 |
| Mistral-7B zero-shot | 0.5194 | 0.3807 |
| Qwen2.5-7B fine-tuned (1 epoch) | 0.7616 | 0.5419 |
| Qwen2.5-7B fine-tuned (2 epochs) | 0.7597 | 0.5437 |
| Qwen2.5-7B + RAG | 0.7213 | 0.4746 |
| Qwen2.5-7B + few-shot (inference only) | 0.7616 | 0.5195 |
| Qwen2.5-7B, rank 32 + few-shot (in training) | 0.7644 | 0.5087 |
| Qwen + Mistral combination | 0.7681 | 0.5482 |
| **Mistral-7B fine-tuned (1 epoch), final** | **0.7740** | **0.5542** |
| Mistral-7B + best-of-4 sampling | 0.7740 | 0.5561 |

Fine-tuning is by far the largest gain. Among the variants, only switching the base model helped consistently; retrieval and few-shot prompting lowered scores. The Qwen + Mistral combination is not a fair test of ensembling: with two candidates the centroid rule cannot tell them apart.

## Repository layout

```
.
├── README.md
├── .gitignore
├── eda/                    exploratory analysis of the data (optional)
└── code/
    ├── config.py           paths, model ids, generation settings
    ├── utils.py            model loading, generation, cleaning, scoring helpers
    ├── finetune.py         QLoRA fine-tuning
    ├── zero_shot.py        inference and scoring (base model or with an adapter)
    ├── rag.py              retrieval-augmented variant
    ├── ensemble_merge.py   combine two models' predictions
    └── requirements.txt
```

Not in git (see `.gitignore`): the shared-task data (`DevelopmentPhase/`), model outputs and adapters (`code/outputs/`), submission files and zips, and `venv/`. The adapters are on the Hub.

## Setup

```bash
python -m venv venv
source venv/bin/activate          # Windows Git Bash: source venv/Scripts/activate
pip install -r code/requirements.txt
```

A CUDA GPU is needed for 4-bit training and inference. Install a CUDA build of PyTorch from <https://pytorch.org> if `torch.cuda.is_available()` prints `False`. The `bitsandbytes` package must be recent enough for 4-bit loading (`pip install -U bitsandbytes`).

**Data.** The data is not included. Download it from the shared-task repository, <https://github.com/Sai-Kartheek-Reddy/HateMirage-ICON2026> (Development Phase, Evaluation Phase and `Starter-Kit/source_docs/RAG_Reference_Data.jsonl`), and put the files in one folder:

```
Train.xlsx   Val-for-dev.xlsx   Val-Data-with-labels.xlsx   test-data-for-eval.xlsx   RAG_Reference_Data.jsonl
```

Point the code at it (run all commands below from the `code/` folder):

```bash
cd code
export HATEMIRAGE_DATA_DIR="/path/to/data/folder"
export HATEMIRAGE_OUTPUT_DIR="./outputs"      # optional, this is the default
```

The environment variable is per terminal session, so set it again in a new terminal.

**Choosing the model.** Set `GENERATION_MODEL_ID` in `config.py` to the base model of the adapter you train or run, and keep it matching:

| Model | `GENERATION_MODEL_ID` | Adapter folder used below |
|---|---|---|
| Mistral (best) | `mistralai/Mistral-7B-Instruct-v0.3` | `./outputs/lora_adapter_mistral` |
| Qwen (comparison) | `Qwen/Qwen2.5-7B-Instruct` | `./outputs/lora_adapter_epoch1` |

## Usage

**1. Fine-tune.** This holds out 10% of `Train.xlsx` (seed 42) and writes it to `outputs/finetune_heldout.xlsx`. Same flags for both models; only `GENERATION_MODEL_ID` and `--out` change.

```bash
python finetune.py --epochs 1 --batch_size 2 --grad_accum_steps 8 --out ./outputs/lora_adapter_mistral   # Mistral
python finetune.py --epochs 1 --batch_size 2 --grad_accum_steps 8 --out ./outputs/lora_adapter_epoch1    # Qwen
```

One epoch is 534 steps: about 1 h 42 min for Mistral and 2 h 02 min for Qwen on a Colab GPU. On a laptop GPU it is several times slower, so train on Colab and run inference locally. On a T4 (no native bf16) use fp16, which is what `finetune.py` does.

**2. Evaluate on the held-out split.** Use `heldout`, never `train`, for a model you fine-tuned.

```bash
python zero_shot.py --split heldout --adapter ./outputs/lora_adapter_mistral
python zero_shot.py --split heldout --adapter ./outputs/lora_adapter_epoch1     # with the Qwen config
```

This prints SBERT, ROUGE-L and the combined score per field, plus Task A and Task B.

**3. Score on the labeled validation set, or predict the test set** (shown for the best model).

```bash
python zero_shot.py --split val_labeled --adapter ./outputs/lora_adapter_mistral
python zero_shot.py --split test --task both --adapter ./outputs/lora_adapter_mistral
```

`--split` accepts `train`, `heldout`, `val` (unlabeled), `val_labeled` and `test`. Useful flags: `--task A|B|both`, `--limit N` for a quick check, `--no_target_normalize`, `--fewshot`, `--best_of_n N`.

Predictions are written to `outputs/predictions_taskA_<tag>.csv` and `outputs/predictions_taskB_<tag>.csv`. The tag is `zeroshot`, `finetuned`, `finetuned_fewshot` or `finetuned_bonN`. The `--out` flag only takes effect with `--task A` or `--task B`, and a later run with the same tag overwrites the file, so rename the files you want to keep, especially when you run both models.

**4. Other experiments.**

```bash
python rag.py --split heldout --task both --adapter ./outputs/lora_adapter_epoch1   # retrieval-augmented (Qwen)
```

`rag.py` needs `RAG_Reference_Data.jsonl` and builds a FAISS index with `intfloat/multilingual-e5-base` on the first run.

To combine the two models, produce the four prediction files that `ensemble_merge.py` reads, switching `GENERATION_MODEL_ID` between the two groups, then merge:

```bash
# GENERATION_MODEL_ID = Qwen/Qwen2.5-7B-Instruct
python zero_shot.py --split heldout --task A --adapter ./outputs/lora_adapter_epoch1 --out ./outputs/heldout_qwen_taskA.csv
python zero_shot.py --split heldout --task B --adapter ./outputs/lora_adapter_epoch1 --out ./outputs/heldout_qwen_taskB.csv
# GENERATION_MODEL_ID = mistralai/Mistral-7B-Instruct-v0.3
python zero_shot.py --split heldout --task A --adapter ./outputs/lora_adapter_mistral --out ./outputs/heldout_mistral_taskA.csv
python zero_shot.py --split heldout --task B --adapter ./outputs/lora_adapter_mistral --out ./outputs/heldout_mistral_taskB.csv

python ensemble_merge.py
```

**5. Submission file.** The final phase wants `Index, Comments, Target, Intent, Implication`. Use the predictions of the best (Mistral) model:

```python
import pandas as pd
test = pd.read_excel("test-data-for-eval.xlsx")[["Index", "Comments"]]
a = pd.read_csv("outputs/predictions_taskA_finetuned.csv")
b = pd.read_csv("outputs/predictions_taskB_finetuned.csv")
out = test.merge(a, left_on="Index", right_on="id").merge(b, on="id")
out = out[["Index", "Comments", "target", "intent", "implication"]]
out.columns = ["Index", "Comments", "Target", "Intent", "Implication"]
out.to_csv("predictions.csv", index=False)
```

## Method in brief

- **Prompts:** one instruction per field (Target, Intent, Implication) followed by the comment, truncated to 200 words. Each training row gives up to three examples (8,538 in total), and the loss covers the answer tokens only.
- **Model:** frozen 4-bit NF4 base model with LoRA (r = 16, alpha = 32, dropout 0.05) on the `q, k, v, o, gate, up, down` projections, about 42M trainable parameters.
- **Training:** batch size 2 with 8 accumulation steps, learning rate 2e-4, paged 8-bit AdamW, gradient checkpointing, 1 epoch.
- **Inference:** greedy decoding, at most 128 new tokens. Intent and Implication are cut to two sentences, and each Target token is snapped to the closest of the 712 Target strings in the training data (similarity cutoff 0.72).

## Things that went wrong, so they don't go wrong for you

- **Wrong base model.** An adapter loaded on a model it was not trained on raises no error, but its output is garbage and the scores collapse. `adapter_config.json` records the base model (`base_model_name_or_path`); check it matches `GENERATION_MODEL_ID` before running. This applies to both adapters: the Mistral adapter needs the Mistral config and the Qwen adapter needs the Qwen config.
- **`FileNotFoundError: ./data\Train.xlsx`.** `HATEMIRAGE_DATA_DIR` is not set in this terminal.
- **Fine-tuned models scored on `train`.** The model has seen those rows. Use `heldout`.

## Citation

If you use this code, please cite the HateMirage dataset, and the shared-task overview paper once its details are available:

```bibtex
@article{kasu2026hatemirage,
  title={HateMirage: An Explainable Multi-Dimensional Dataset for Decoding Faux Hate and Subtle Online Abuse},
  author={Kasu, Sai Kartheek Reddy and Biradar, Shankar and Saumya, Sunil and Akhtar, Md Shad},
  journal={arXiv preprint arXiv:2603.02684},
  year={2026}
}
```