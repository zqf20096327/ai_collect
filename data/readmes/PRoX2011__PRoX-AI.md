<div align="center">

<img src="assets/banners/banner.png" width=100%>

</div>

# PRoX-AI

Minimal PyTorch training and inference codebase for small LLMs trained from scratch on a single consumer GPU (8 GB+ VRAM).

There are 4 models in two sizes:

| Model | Params | Context | Notes | Guide |
|---|---:|---:|---|---|
| Fluorite | 151M | 1,024 | Base chat model (very dumb) | [docs/FLUORITE.md](docs/FLUORITE.md) |
| Fluorite Wiki | 151M | 1,024 | Chat + wiki search | [docs/FLUORITE.md](docs/FLUORITE.md) |
| Quartz | 304M | 8,192 | Long-context chat/QA | [docs/QUARTZ.md](docs/QUARTZ.md) |
| Quartz Wiki | 304M | 8,192 | Long-context chat/QA + wiki search | [docs/QUARTZ.md](docs/QUARTZ.md) |

## Setup

Requires Python 3.10+. Training needs an 8 GB+ CUDA GPU; inference runs on GPU or CPU.

```bash
git clone https://github.com/PRoX2011/PRoX-AI.git
cd PRoX-AI
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Dependencies:

- [pytorch](https://pytorch.org)
- [numpy](https://numpy.org/install/)
- `tokenizers` for Hugging Face fast BPE tokenizer
- `pyarrow` for reading parquet datasets
- `huggingface_hub` for downloading datasets from Hugging Face
- `wikipedia` for Wikipedia search in chat (optional, for Wiki models)

## Running

Weights and `tokenizer.json` are NOT stored in the repository. Download checkpoint and `tokenizer.json` (or train them yourself), then run:

```bash
python3 src/chat.py --ckpt path/to/final.pt --tokenizer path/to/tokenizer.json
```

If you put them in the default paths (`data/tokenizer.json` and `checkpoints/<model>/<stage>/final.pt`), you can omit `--tokenizer`:

```bash
python3 src/chat.py
python3 src/chat.py --ckpt checkpoints/quartz/wiki_sft/final.pt
```

Useful flags:
- `--prompt "..."` - single-turn prompt, then exit
- `--cpu` - force CPU inference
- `--temperature 0.3` - sampling temperature (defaults: `0.3` chat, `0.15` wiki)
- `--wiki` / `--no-wiki` - toggle Wikipedia search (auto-detected from checkpoint)
- `--complete` - raw completion mode (auto-enabled for pretrain checkpoints)

Inside interactive chat: `/wiki QUERY`, `/reset`, `/exit`.

## Training from scratch

Run all commands from the repo root. You'll need +-21 GB of disk for raw datasets (+-38 GB total after tokenization).

```bash
python3 scripts/download_data.py --dry-run
python3 scripts/download_data.py
```

Then follow the step-by-step commands in [docs/FLUORITE.md](docs/FLUORITE.md) or [docs/QUARTZ.md](docs/QUARTZ.md).

## Custom datasets

Dataset paths, Hugging Face shards, and pretrain epoch weights live in [datasets.json](datasets.json) (pass `--datasets path/to/file.json` to override). Any entry can be turned off with `"enabled": false`. Supported formats are `.parquet`, `.jsonl`, `.jsonl.gz`, and `.txt`.

## License

MIT

---

<div align="center">

**Made with ❤️ by PRoX**

</div>
