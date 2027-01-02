# LLM Fine-Tuning with Hugging Face

Code for the Udemy course "LLM Fine-Tuning with Hugging Face". Each section has its own folder, and each folder holds
the notebooks of that section and a cheat sheet (PDF) to revise from.

Looking for the code of the old version of this course? It is in the `legacy` branch of this repo.

## Setup

1. Install uv: https://docs.astral.sh/uv/
2. Open this folder in a terminal and run `uv sync`. It makes the `.venv` folder with Python 3.14 and every library
   the course uses.
3. Open the folder in VS Code and pick the `.venv` kernel for each notebook.
4. Sections 19 and 20 (Qwen3-TTS) have their own environment: open a terminal in `19 Voice Cloning with Qwen3-TTS`,
   run `uv sync` there, and pick that `.venv` as the kernel for both sections.
5. Once before section 20, in that same terminal, run `uv run python ../data/voice/raw/make_wav.py`. It makes the long
   recording as a WAV file, which is too big for GitHub.

## Sections

| Folder | What you build |
|---|---|
| `00 Welcome and Setup` | Check your GPU, library versions and Hugging Face token |
| `01 Hello Hugging Face` | Ready-made models for ten tasks with `pipeline()` |
| `02 Transformers from Zero` | Theory: how a transformer works, with the Attention Is All You Need paper |
| `03 The Modern LLM` | Theory: how the 2017 transformer became today's LLM |
| `04 BERT and the Encoders` | Theory: BERT and the encoders after it, with the BERT paper |
| `05 BERT Tweet Emotions` | Fine-tune BERT on tweet emotions, push it to the Hugging Face Hub, run it in a Streamlit app |
| `06 Distillation Then and Now` | Theory: knowledge distillation, with the DistilBERT, MobileBERT and TinyBERT papers |
| `07 News Text Classification` | News text classification: train five encoder models and compare them |
| `08 Named Entity Recognition` | Find people, places and organizations in Wikipedia text with DistilBERT, then build a resume parser |
| `09 T5 Dialogue Summarization` | Summarize chat dialogues with T5 |
| `10 Pet Image Classification` | Image classification: name 37 cat and dog breeds with a Vision Transformer |
| `11 Full Fine-Tuning vs LoRA` | Compare full fine-tuning and LoRA on a small LLM |
| `12 Data for LLM Fine-Tuning` | Build and check the data for LLM fine-tuning |
| `13 LoRA on Customer Support Data` | Fine-tune a base LLM on customer support answers with LoRA |
| `14 Base Model to Chat Model` | Turn a base model into a chat model with QLoRA |
| `15 Preference Tuning with DPO` | Preference tuning with DPO |
| `16 Reasoning with GRPO` | Reinforcement fine-tuning with GRPO |
| `17 Evaluate Your Model` | Evaluate your fine-tuned model |
| `18 Run Your Model Locally` | Pull your model from the Hub, convert to GGUF, run in Ollama and LM Studio |
| `19 Voice Cloning with Qwen3-TTS` | Clone a voice with Qwen3-TTS |
| `20 Qwen3-TTS on Your Voice` | Fine-tune Qwen3-TTS on your own voice data |
| `21 Benchmark and Choose a Model` | Benchmark models on your own task and pick one |

`data` holds the small sample files the notebooks use (see `data/README.md`). The notebooks write their results to
`outputs`, which git ignores.
