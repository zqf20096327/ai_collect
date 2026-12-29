<p align="center">
  <img src="assets/mimbo/banner.svg" width="100%" alt="memesis — a robot trying to be funny.">
</p>

<div align="center">

[Website](https://qwestive-dev.github.io/Memesis/) · [Website source](site/README.md) · [Run it](#run-it) · [Experiments](#experiments) · [Mimbo](docs/MIMBO.md) · [Judging](docs/JUDGES.md)

</div>

Mimbo is a tiny ASCII robot in an experiment about machine humor. Memesis keeps a
population of Mimbos, scores them, selects a champion and uses the result to
produce the next generation. No human votes. No claim that a perfect meme has
actually been found.

## Inside the experiment

<p align="center">
  <img src="assets/mimbo/evolution.gif" width="640" alt="Frames from Mimbo's recorded 100-generation local search">
</p>

The original seed-99 run created **701 candidates across 100 generations** with
202 distinct visual phenotypes. The little robot is the same character, but
its expression, pose and captions are heritable. An expanded gene pool also
lets it inherit a personality.

[See six actual champions, including their captions](examples/mimbo/README.md) · [Character reference](assets/mimbo/character-sheet.svg)

## Run it

Python 3.10 or newer. The local search has no third-party runtime dependencies.

```sh
git clone https://github.com/qwestive-dev/Memesis.git
cd Memesis
python -m memesis mimbo --config examples/configs/adaptive.json
```

Inspect an experiment without running it again:

```sh
python -m memesis mimbo-dashboard --state runs/adaptive.json
python -m memesis mimbo-stats --state runs/adaptive.json
python -m memesis mimbo-diversity --state runs/adaptive.json
python -m memesis mimbo-gallery --state runs/adaptive.json --out runs/gallery.svg
python -m memesis mimbo-render --state runs/adaptive.json --out runs/mimbo.svg
```

The checkpoint contains every candidate, score, parent and selection decision.
Re-run the same configuration to resume. The original classic strategy remains
available for reproducing older experiments.

Verify a standalone local run from scratch:

```sh
python -m memesis mimbo-replay --state runs/adaptive.json
```

This checks every candidate, evaluation and selection against a fresh run
using the recorded seed and settings. It does not contact a model provider.
Migrated populations and model-backed checkpoints are not supported.

## Mimbo Multiverse

Three worlds evolve in parallel, passing champions between lineages. [See their recorded champions](examples/multiverse/README.md) or start your own:

```sh
python -m memesis mimbo-multiverse
```

## Mimbo DNA

Mimbo now has a genome fingerprint, a lineage-aware birth identity and a visual
barcode. Identical genomes share a fingerprint; distinct births remain traceable.
[Explore the recorded DNA cards](examples/dna/README.md).

<img src="examples/dna/world-1.svg" width="100%" alt="Recorded Mimbo genome identity card for Multiverse World 1">

## Experiments

<img src="assets/mimbo/strategy-comparison.svg" width="100%" alt="Recorded fixed-reference fitness comparison across four local search strategies">

| Record | What it contains |
|---|---|
| [Original archive](examples/mimbo/README.md) | 100 generations, full champion timeline and calculated fitness |
| [Five-seed sweep](examples/sweep/README.md) | 500 local generations |
| [Strategy comparison](examples/experiments/README.md) | 1,200 generations across four strategies and matched seeds |
| [Island migration](examples/experiments/README.md#island-migration) | Three competing populations, 300 generations, 27 recorded migrations |
| [Matched migration study](examples/experiments/README.md#matched-migration-study) | 1,440 generations, four paired ring seeds, migration vs isolation |
| [Direct AI pilot](examples/mimbo/pilot/README.md) | Four assistant-orchestrated rounds, 16 model judgments |
| [Archive review](examples/mimbo/review/README.md) | 16 direct model ratings of early and late champions |
| [Pairwise review](examples/experiments/pairwise/README.md) | 15 direct model comparisons of island champions |

The fresh-challenger control won the local strategy benchmark on the
fixed-reference fitness measure. A simple non-inheriting challenger strategy
can outperform more complicated evolution on this particular proxy. We keep
that result, rather than treating every experiment as a success.

In the subsequent paired migration study, exchanging champions raised final
fixed-reference fitness by an average of 3.19 points across four seed groups.
Three groups improved and one declined; the average was strongly influenced
by one seed. Caption diversity was essentially unchanged.

The local experiments optimize measured text properties, not human laughter.
The direct AI assessments are separate subjective reviews recorded in
development conversations, not external API trials.

## Let a model judge

Point Memesis at an available chat-completions endpoint. The creator receives
parent genomes and feedback; judges receive shuffled ASCII and captions without
generation numbers, previous scores or ancestry.

```sh
export MEMESIS_MODEL="your-creator-model"
export MEMESIS_ENDPOINT="http://localhost:11434/v1/chat/completions"
export MEMESIS_JUDGE_MODEL="your-judge-model"

python -m memesis mimbo --backend model --strategy adaptive \
  --gene-pool expanded --generations 10 --max-model-calls 20 \
  --state runs/model.json
```

Optional multi-model panels vote on their favorite. Individual ballots and
aggregate scores are preserved. A separate head-to-head mode calculates Elo
from pairwise decisions. See [model configuration](docs/JUDGES.md).

The model adapters are implemented and tested; a compatible live external
endpoint still needs validation. No paid service or key is required for the
local search.

## Other tools

| Command | Purpose |
|---|---|
| `mimbo-show` / `mimbo-population` | Inspect historical champions or all ranked competitors |
| `mimbo-history` / `mimbo-lineage` | Export a CSV timeline or Mermaid family tree |
| `mimbo-mutations` | Count mutations, origins and wins at birth |
| `mimbo-dna` / `mimbo-dna-index` | Inspect fingerprints, inherited genes and export genome cards |
| `mimbo-diversity` / `mimbo-gallery` | Measure gene diversity or export recorded champion captions |
| `mimbo-benchmark` | Compare search strategies using matched seeds |
| `mimbo-islands` | Evolve several populations and trace migrations |
| `mimbo-migration-study` | Compare migrating and isolated rings under matched conditions |
| `mimbo-duel` | Run model-judged head-to-head comparisons |
| `mimbo-audit` | Check recorded fitness arithmetic and ancestry |
| `mimbo-replay` | Regenerate a standalone local run and compare every generation |

[Architecture](docs/ARCHITECTURE.md) · [Protocol](docs/PROTOCOL.md) ·
[Score provenance](docs/SCORES.md) · [Limitations](docs/LIMITATIONS.md) ·
[Artwork](assets/mimbo/README.md) · [Contributing](CONTRIBUTING.md)

```sh
python -m unittest discover -s tests -v
python -m scripts.verify_experiments
```

Memesis searches over meme artifacts; it does not retrain a language model.
