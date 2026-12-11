<img src="./hippoformer-fig6.png" width="400px"></img>

## Hippoformer (wip)

Unofficial implementation of [Hippoformer](https://openreview.net/forum?id=hxwV5EubAw), Integrating Hippocampus-inspired Spatial Memory with Transformers

## 2D Grid World

```bash
$ uv run train_2d.py train # trains hippoformer on 2d grid world
$ uv run train_2d.py evaluate # evaluates ood generalization and plots emergent spatial cells
```

## Citations

```bibtex
@inproceedings{anonymous2025hippoformer,
    title   = {Hippoformer: Integrating Hippocampus-inspired Spatial Memory with Transformers},
    author  = {Anonymous},
    booktitle = {Submitted to The Fourteenth International Conference on Learning Representations},
    year    = {2025},
    url     = {https://openreview.net/forum?id=hxwV5EubAw},
    note    = {under review}
}
```

```bibtex
@article{Li2020GridCA,
    title     = {Grid Cells Are Ubiquitous in Neural Networks},
    author    = {Songlin Li and Yangdong Deng and Zhihua Wang},
    journal   = {ArXiv},
    year      = {2020},
    volume    = {abs/2003.03482},
    url       = {https://api.semanticscholar.org/CorpusID:212634300}
}
```
