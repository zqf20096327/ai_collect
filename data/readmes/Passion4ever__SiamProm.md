<div align="center">

# 🧬 SiamProm

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Passion4ever/SiamProm/blob/main/notebooks/SiamProm_Colab.ipynb) [![Paper](https://img.shields.io/badge/Paper-Briefings%20in%20Bioinformatics-2a7f62)](https://doi.org/10.1093/bib/bbae193) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

<img src="./figs/hero.webp" width="90%" alt="SiamProm reading an 81 bp sequence: 3-mers, embedding, three parallel encoders, one representation, promoter call">

<sub>One real forward pass of the released checkpoint on a <i>Nostoc</i> sp. PCC 7120 promoter. Everything plotted is computed from the model's activations on this sequence.</sub>

</div>

## Highlights

- **Non-promoter generation.** Negative samples are built by phantom sampling, the paper's default. Random generation, CDS sampling and partial substitution are included for comparison.
- **Siamese contrastive learning.** Two sequences pass through one shared-weight network. A contrastive loss pulls same-class pairs together and pushes promoter/non-promoter pairs apart, while a cross-entropy loss trains the classifier on each sequence.
- **Three views of one sequence.** Each 81 bp sequence is split into 3-mers and read in parallel for pairwise relations, upstream and downstream context and local neighbourhoods, then compressed into a single representation.

## Architecture

<div align="center">
<img src="./figs/architecture.webp" width="90%" alt="SiamProm architecture">
</div>

## Quick start

### Google Colab

Predict promoters from pasted or uploaded 81 bp sequences on a free Colab GPU, no installation needed: [open the notebook](https://colab.research.google.com/github/Passion4ever/SiamProm/blob/main/notebooks/SiamProm_Colab.ipynb).

### Local

```bash
conda env create -f env_SiamProm.yaml
conda activate SiamProm
```

```bash
python predict.py --checkpoint weights/siamprom_phantom.pth --fasta data/example.fasta --output results.csv
```

`data/example.fasta` holds 10 promoters and 10 generated non-promoters. It is a quick check that the installation works, not a benchmark. `results.csv` has one row per sequence:

| name | sequence | prediction | confidence |
| --- | --- | --- | --- |
| seq01\|promoter | `TGATGATTTTGGATTTAGGG…` | promoter | 0.945 |
| seq11\|non_promoter | `TGACGCCCCAGACCCAAGGA…` | non_promoter | 0.946 |

Input sequences must be 81 bp long and contain only A, T, C and G.

<details>
<summary>Arguments</summary>

| Argument | Description | Default |
| --- | --- | --- |
| `--checkpoint` | Model checkpoint path | required |
| `--fasta` | Input FASTA file (81 bp sequences) | required |
| `--output` | Output CSV path | required |
| `--device` | `cpu` or GPU index | `0` |
| `--batch-size` | Batch size | `256` |
| `--threshold` | Classification threshold | `0.5` |

</details>

## Training

```bash
python train.py sampling=phantom device=0
```

`sampling` selects how the non-promoters of the training set were generated:

| `sampling` | Dataset | Non-promoters |
| --- | --- | --- |
| `phantom` (default) | `data/full_phantom_data.fasta` | phantom sampling |
| `random` | `data/full_random_data.fasta` | random generation |
| `cds` | `data/full_cds_data.fasta` | CDS sampling |
| `partial` | `data/full_partial_data.fasta` | partial substitution |

Each dataset pairs the 12,566 *Nostoc* sp. PCC 7120 promoters with as many non-promoters; see [data/README.md](data/README.md) for every file. The released checkpoint `weights/siamprom_phantom.pth` was trained with phantom sampling.

`device` is the index of the GPU to train on. Any other value in `conf/` can be overridden on the command line in the same way; see the [Hydra](https://hydra.cc/docs/1.3/intro/) documentation.

## Citation

```bibtex
@article{yang2024recognition,
  title   = {Recognition of cyanobacteria promoters via Siamese network-based contrastive learning under novel non-promoter generation},
  author  = {Yang, Guang and Li, Jianing and Hu, Jinlu and Shi, Jian-Yu},
  journal = {Briefings in Bioinformatics},
  volume  = {25},
  number  = {3},
  pages   = {bbae193},
  year    = {2024},
  doi     = {10.1093/bib/bbae193},
}
```
