# V-Mem: Modality-Routed Retrieval for Long-Term Multimodal Agentic Memory

V-Mem is a **graph-free, training-free multimodal memory** for long conversational histories between users and LLM agents. It answers questions over weeks of mixed text-and-image conversation without summarizing, extracting, or building a knowledge graph, and its memory **builds in seconds with zero LLM tokens**.

> **Paper:** [V-Mem: Modality-Routed Retrieval for Long-Term Multimodal Agentic Memory](https://arxiv.org/abs/2608.01543)
> Dingyi Kang, Dongming Jiang, Yi Li, Guanpeng Li, Bingzhe Li &nbsp;·&nbsp; arXiv:2608.01543

![V-Mem pipeline](assets/pipeline.png)

## Why V-Mem

Prior agent memories retrieve by similarity search, which assumes a query lies close to the evidence that answers it. In multimodal long-term memory two gaps break that assumption:

- **Modality gap**: a query lies closer to memory content of its own modality than to evidence in another, even in a trained joint embedding space.
- **Similarity-relevance gap**: the content most similar to a query is often not the evidence that answers it, most acutely when a query carries both text and image and its evidence resembles neither part alone.

V-Mem addresses both, routing by the modality of the query and that of the target evidence, each recognized from the query alone:

1. **Matching through shared rounds.** Match within the query's own modality, then return the target-modality content bound in the same conversational round, together with its time-ordered neighbors. Cross-modal retrieval with no cross-modal comparison.
2. **Searching with a generated anchor.** Where the raw query cannot resemble the evidence, an LLM generates an anchor that sits closer to it: a **hypothetical caption** when a text-only query seeks an image, and an **enriched search anchor**, the query text plus relevant keywords extracted from the query image, when the evidence is reachable only by combining the two.

Because the conversation is kept rather than extracted, memory construction runs only local encoders: **0 LLM tokens, seconds of wall-clock**, against hours and millions of tokens for extraction-based memories.

## Results

LLM-judge scores (`gpt-4o-mini`, each benchmark's official judge prompt):

| System | Mem-Gallery (n=1,711) | LoCoMo (n=1,540) |
|---|---|---|
| Omni-SimpleMem | 0.561 | 0.583 |
| M2A | 0.314 | 0.422 |
| A-Mem | 0.460 | 0.512 |
| **V-Mem (ours)** | **0.825** | **0.690** |

The margin is widest where modality-matched evidence matters: on provided-image questions V-Mem reaches **0.872** where no baseline exceeds 0.472.

## Installation

```bash
pip install -r requirements.txt
```

Two external services are used at different stages:

1. **SigLIP image encoder** (build time for image units; query time for attached-image queries), served locally via vLLM:
   ```bash
   pip install vllm
   bash serve/serve_siglip.sh          # serves on :8050
   ```
   Override with `VMEM_SIGLIP_BASE_URL` / `VMEM_SIGLIP_MODEL` if you serve it elsewhere. Text embeddings (MiniLM) run in-process; no server needed.

2. **An OpenAI-compatible LLM** (answer time only: anchor generation and answer generation):
   ```bash
   export OPENAI_API_KEY=...
   export OPENAI_BASE_URL=...          # optional; any OpenAI-compatible endpoint
   ```
   The paper uses `gpt-4o-mini`, and also reports locally served Qwen2.5-VL backbones.

## Data

Two public benchmarks, not redistributed here:

- **Mem-Gallery** (multimodal, 20 dialogues / 1,711 questions): download from the [Mem-Gallery Hugging Face dataset](https://huggingface.co/datasets/Ethan-Bei/Mem-Gallery) into `~/Mem-Gallery/benchmark/data/` so that `data/dialog/*.json` and `data/image/...` exist.
- **LoCoMo** (text-only, 10 conversations / 1,986 questions, of which the 1,540 non-adversarial ones are evaluated): place `locomo10.json` at `~/data/locomo10.json`, or point `LOCOMO_JSON` at it.

## Usage

### 1. Build memory (no LLM calls)

```bash
python build.py --datasets <MEM_GALLERY_DATASET_NAME>
```

One cache directory per dataset: round-level units, MiniLM + BM25 text indexes, SigLIP image vectors. Captions are folded into the round text (`--no-fold` disables it, used in an ablation). `--cache-dir` sets the location.

### 2. Answer questions

Mem-Gallery, all 20 datasets, writing predictions in the unified scorer format:

```bash
python run_memgallery_final.py
```

This is the full shipped system: 2x2 modality routing, the hypothetical-caption and enriched-anchor paths, and round-level return with merged +-1 neighbor spans. `DATASETS="Name1 Name2"` limits datasets; `MAX=25` caps questions for a smoke test.

LoCoMo:

```bash
python run_locomo.py --sample 0 --out cmp_vmem_locomo0.json
```

`--retrieve-only` exercises retrieval and routing without spending any tokens.

### 3. Evaluate

Scoring uses each benchmark's own evaluation stack and official judge prompt. Copy `eval/score_memgallery.py` into the Mem-Gallery checkout at `benchmark/run/` and run from `benchmark/`:

```bash
python run/score_memgallery.py --no-defaults --pred vmem=cmp_vmem_final.json --out report.json
```

### 4. Ablations

`ablations/run_ladder.py` reproduces the paper's incremental ladder:

```bash
MODE=r0 UNIT_K=12 python ablations/run_ladder.py   # vanilla: all lanes, unit-level
MODE=r1 UNIT_K=12 python ablations/run_ladder.py   # + routing
MODE=r2           python ablations/run_ladder.py   # + matching through shared rounds
python run_memgallery_final.py                     # + searching with a generated anchor
```

`UNIT_K=12` gives the budget-matched unit-level rungs of the main table; the default, 36, is the budget-generous variant reported in the appendix.

## Repository structure

```
model.py                  Data model: Session > Round > Unit
load_memgallery.py        Mem-Gallery loader (rounds + QAs; caption fold)
load_locomo.py            LoCoMo loader
build.py                  Memory construction (local encoders only; 0 LLM tokens)
memory.py, indexes.py     Cache loading; dense/sparse/visual indexes + rank fusion
embeddings.py             MiniLM text encoder (local)
visual_embeddings.py      SigLIP client (vLLM server; see serve/)
visual_embeddings_dino.py DINOv2 variant (encoder ablation only)
retrieve.py               Routed retrieval: lanes, fusion, round collapse, neighbor spans
hyde.py                   Generated anchors: hypothetical caption, enriched search anchor
answer.py                 Answer prompts (incl. conflict variant and attached-image note)
run_memgallery_final.py   The shipped system on Mem-Gallery
run_locomo.py             The system on LoCoMo (text lanes)
ablations/                The paper's incremental-ablation ladder
eval/                     Judge wrapper (runs inside the Mem-Gallery benchmark checkout)
serve/                    SigLIP serving script + chat template
```

## License

MIT. The Mem-Gallery and LoCoMo benchmarks are governed by their own licenses and are not redistributed here.

## Citation

```bibtex
@article{kang2026vmem,
  title   = {V-Mem: Modality-Routed Retrieval for Long-Term Multimodal Agentic Memory},
  author  = {Kang, Dingyi and Jiang, Dongming and Li, Yi and Li, Guanpeng and Li, Bingzhe},
  journal = {arXiv preprint arXiv:2608.01543},
  year    = {2026}
}
```
