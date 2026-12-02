# GB-FS: Graph-Based Feature Selection for Multi-Class Classification

<p>
  <a href="https://doi.org/10.1186/s40537-024-00934-5"><img src="https://img.shields.io/badge/GB--AFS-Journal%20of%20Big%20Data%202024-0a7bbc.svg" alt="GB-AFS: Journal of Big Data, 2024"></a>
  <a href="https://doi.org/10.1287/ijds.2024.0050"><img src="https://img.shields.io/badge/GB--BC--FS-INFORMS%20J.%20Data%20Science%202025-3e63dd.svg" alt="GB-BC-FS: INFORMS Journal on Data Science, 2025"></a>
  <a href="https://github.com/davidlevinwork/gbfs/actions/workflows/tests.yml"><img src="https://github.com/davidlevinwork/gbfs/actions/workflows/tests.yml/badge.svg" alt="Tests"></a>
  <img src="https://img.shields.io/badge/python-3.10%E2%80%933.13-3776ab.svg" alt="Python 3.10-3.13">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-lightgrey.svg" alt="License: MIT"></a>
</p>

Official implementation of two graph-based filter methods for feature selection in multi-class classification:

- **GB-AFS** (Graph-Based Automatic Feature Selection) finds the smallest set of features with complementary class-separation abilities, without being told how many features to select. *Journal of Big Data*, 2024. [Paper](https://doi.org/10.1186/s40537-024-00934-5)
- **GB-BC-FS** (Graph-Based Feature Selection under Budget Constraint) does the same when every feature has a cost and the selected features must fit a budget. *INFORMS Journal on Data Science*, 2025. [Paper](https://doi.org/10.1287/ijds.2024.0050)

GB-AFS has also been applied to sensor selection in industrial multi-sensor systems: *Optimizing multi-sensor systems: A case study of graph-based automatic feature selection*, AIP Conference Proceedings 3381, 080003, 2026. [Paper](https://doi.org/10.1063/5.0308540)


## Contents

- [Overview](#overview)
- [Installation](#installation)
- [Quick start](#quick-start)
- [Data format](#data-format)
- [API](#api)
- [Project structure](#project-structure)
- [Citation](#citation)
- [License](#license)

## Installation

gbfs is installed from this repository, not from PyPI. It needs Python 3.10 or later.

```bash
git clone https://github.com/davidlevinwork/gbfs.git
cd gbfs
pip install -e .                    # the gbfs package and its dependencies
# or, to use the code in place without installing the package:
pip install -r requirements.txt
```

## Quick start

GB-AFS on scikit-learn's wine data (13 chemical measurements of wines from three cultivars):

```python
from sklearn.datasets import load_wine
from sklearn.manifold import TSNE

from gbfs import GBAFS

data = load_wine(as_frame=True).frame.rename(columns={'target': 'class'})

gbafs = GBAFS(
    dataset_path=data,  # a DataFrame, or the path of a CSV file
    separability_metric='jm',  # Jeffries-Matusita, as in the paper
    dim_reducer_model=TSNE(n_components=2, perplexity=4, random_state=0),
    label_column='class',
    random_state=0,  # seeds k-medoids; seed the reducer too
)
selected = gbafs.select_features()  # column indices; the number is chosen automatically

print(f'{gbafs.knee} of {gbafs.number_of_features} features:', gbafs.selected_feature_names)
gbafs.plot_mss_curve()  # the MSS curve and its knee
gbafs.plot_feature_space()  # the feature space, with the selected features
```

GB-BC-FS with a cost for every feature and a budget of 6:

```python
from gbfs import GBBCFS

features = data.columns.drop('class')
costs = dict(zip(features, [3, 2, 2, 1, 1, 1, 1, 1, 1, 3, 2, 3, 2]))  # feature name -> cost

gbbcfs = GBBCFS(
    dataset_path=data,
    separability_metric='jm',
    dim_reducer_model=TSNE(n_components=2, perplexity=4, random_state=0),
    budget=6,
    costs=costs,
    random_state=0,
)
selected = gbbcfs.select_features()

print(f'GB-AFS:   {gbbcfs.knee} features, cost {gbbcfs.cost:g}')
print(f'GB-BC-FS: {gbbcfs.new_knee} features, cost {gbbcfs.new_cost:g}:', gbbcfs.new_selected_feature_names)
gbbcfs.plot_feature_space()  # the GB-AFS selection (left) and the GB-BC-FS selection (right)
```

## Data format

**Samples.** A CSV file with a header row, or a pandas DataFrame: one row per sample, one column per feature, and a label column (`class` by default). Features must be numeric and complete (impute or drop missing values first); labels can be numbers or strings, with at least two classes. Features are min-max normalized internally, as in the papers.

**Costs (GB-BC-FS).** Either pass `costs`, a mapping (or pandas Series) from feature name to cost, or a sequence with one cost per feature in column order; or, without `costs`, put the costs in the first row below the header (the *cost row*), leaving the label cell empty:

```text
age,weight,glucose,cholesterol,class
2,4,9,9,
54,81.2,5.4,190,diabetes
37,66.0,4.9,172,normal
...
```

Costs must be finite and non-negative. To run GB-AFS on a file with a cost row, pass `cost_row=True` so that the row is skipped.

## API

Both classes are imported from `gbfs`. Arguments before `*` can be passed by position or by name, as in earlier versions; those after it, by name only.

### `GBAFS(dataset_path, separability_metric, dim_reducer_model, label_column='class', *, cost_row=False, random_state=None)`

| Argument | Description |
|---|---|
| `dataset_path` | Path of a CSV file, or a DataFrame. |
| `separability_metric` | `'jm'` (Jeffries–Matusita, the papers' choice), `'bhattacharyya'`, `'hellinger'` or `'wasserstein'`. |
| `dim_reducer_model` | Any object with `fit_transform`, such as `sklearn.manifold.TSNE`, UMAP or `SpectralEmbedding`. |
| `label_column` | Name of the label column. |
| `cost_row` | Whether the first row below the header holds feature costs (skipped). |
| `random_state` | Integer, `numpy.random.Generator` or `None`: seeds the k-medoids initializations. |

### `GBBCFS(dataset_path, separability_metric, dim_reducer_model, budget, epochs=100, alpha=0.5, label_column='class', *, costs=None, epsilon=0.01, random_state=None)`

As `GBAFS`, plus:

| Argument | Description |
|---|---|
| `budget` | The largest allowed total cost of the selected features (> 0). |
| `epochs` | The largest number of clusterings the heuristic tries for every subset size (paper: 100). |
| `alpha` | Weight of the cost in the heuristic's score, in [0, 1]; `1 - alpha` weighs the closeness to the original representative (paper: 0.5). |
| `costs` | Feature costs (see [Data format](#data-format)); if `None`, they are read from the cost row. |
| `epsilon` | A repaired selection of `i` features is accepted at once when its MSS is within `epsilon` × S[i] of the GB-AFS MSS S[i] for `i` features (paper: 1%). |

Invalid arguments raise `ValueError` or `TypeError` before the data is read.


## Project structure

```text
gbfs/
├── __init__.py          GBAFS, GBBCFS
├── gbafs.py             GB-AFS
├── gbbcfs.py            GB-BC-FS: the budget check and the search over subset sizes
├── base.py              The GB-AFS pipeline shared by both methods
├── data.py              Loading a CSV file or DataFrame, normalization, feature costs
├── plotting.py          Feature-space and MSS-curve figures
└── graph/
    ├── separability.py  Stage A: the separability matrix (JM, Bhattacharyya, Hellinger, Wasserstein)
    ├── clustering.py    Stage B: k-medoids (FasterPAM, k-medoids++) and the MSS sweep
    ├── mss.py           The Mean Simplified Silhouette
    ├── knee.py          Stage C: the knee of the MSS curve
    └── budget.py        GB-BC-FS Algorithm 1: the heuristic method and its score
tests/                   pytest suite
site/                    Source of the project page
```

## Citation

If you use this code, please cite the paper of the method you use:

```bibtex
@article{levin2024gbafs,
  title     = {{GB-AFS}: graph-based automatic feature selection for multi-class classification via Mean Simplified Silhouette},
  author    = {Levin, David and Singer, Gonen},
  journal   = {Journal of Big Data},
  volume    = {11},
  number    = {1},
  pages     = {79},
  year      = {2024},
  publisher = {Springer},
  doi       = {10.1186/s40537-024-00934-5}
}

@article{levin2025gbbcfs,
  title     = {Graph-Based Feature Selection Method Under Budget Constraint for Multiclass Classification Problems},
  author    = {Levin, David and Singer, Gonen},
  journal   = {INFORMS Journal on Data Science},
  volume    = {4},
  number    = {3},
  pages     = {265--282},
  year      = {2025},
  publisher = {INFORMS},
  doi       = {10.1287/ijds.2024.0050}
}
```

GitHub's "Cite this repository" button gives the GB-AFS reference, from [CITATION.cff](CITATION.cff).

## License

[MIT](LICENSE)
