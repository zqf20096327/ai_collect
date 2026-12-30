<div align="center">
<h1 align="center">🏙️KPCAMNet🏙️</h1>

<h3>Unsupervised Change Detection in Multitemporal VHR Images<br>Based on Deep Kernel PCA Convolutional Mapping Network</h3>

[Chen Wu](https://scholar.google.com/citations?user=DbTt_CcAAAAJ&hl=zh-CN), [Hongruixuan Chen](https://chrx97.com/), [Bo Du](https://scholar.google.com/citations?user=Shy1gnMAAAAJ&hl=zh-CN), [Liangpei Zhang](https://scholar.google.com/citations?user=vzj2hcYAAAAJ&hl=en)

[![IEEE TCYB paper](https://img.shields.io/badge/IEEE_TCYB_2022-KPCA--MNet-cyan)](https://doi.org/10.1109/TCYB.2021.3086884) [![arXiv paper](https://img.shields.io/badge/arXiv-1912.08628-b31b1b.svg)](https://arxiv.org/abs/1912.08628) [![License](https://img.shields.io/badge/License-Apache_2.0-yellow)](LICENSE)

[**Overview**](#overview) | [**Methods**](#methods) | [**Datasets**](data/README.md) | [**Get Started**](#get-started) | [**Benchmark**](#benchmark) | [**Common Issues**](#common-issues)

</div>

## 🛎️Updates
* **` Dec 28th, 2026`**: The Python package of KPCA-MNet is online, with 14 comparison methods and three datasets. You are warmly welcome to use it!!

<a name="overview"></a>
## 🔭Overview

* **Finds changes without any labels**: KPCA-MNet learns its convolution kernels from the two images themselves, with kernel principal component analysis (KPCA).
* **Binary and multi-class change detection**: it shows where something has changed, and tells different classes of change apart.
* **[15 methods](#methods), one interface**: KPCA-MNet and 14 comparison methods, from change vector analysis to stacked autoencoders.
* **[3 datasets](data/README.md) included** (about 19 MB): very-high-resolution (VHR) image pairs of Wuhan, China, with reference maps.
* **No training data, no GPU**: every method takes less than half a minute on a CPU for images of 1000 x 1000 pixels.

<p align="center">
  <img src="./docs/network.png" alt="architecture of KPCA-MNet" width="85%">
</p>
<p align="center">The architecture of KPCA-MNet. <a href="docs/methods.md">This page</a> explains it step by step.</p>

<p align="center">
  <img src="./docs/overview.png" alt="change maps" width="97%">
</p>
<p align="center">KPCA-MNet on two of the datasets. White: changed, grey: no reference. Classes of change in HY, named after the land cover before the change: yellow: soil, red: city, blue: water. All change maps are <a href="docs/benchmark.md">here</a>.</p>

<a name="methods"></a>
## 🧩Supported Methods

| Method | Name in commands | Change maps | Paper |
| :--- | :--- | :--- | :--- |
| **KPCA‑MNet** | [`kpcamnet`](kpcamnet/methods/kpcamnet.py) | binary, multi‑class | [Unsupervised Change Detection in Multitemporal VHR Images Based on Deep Kernel PCA Convolutional Mapping Network](https://doi.org/10.1109/TCYB.2021.3086884), IEEE TCYB 2022 |
| LinearPCA‑MNet | [`linearpcamnet`](kpcamnet/methods/linearpcamnet.py) | binary, multi‑class | same paper: linear PCA in place of kernel PCA |
| RandNet | [`randnet`](kpcamnet/methods/randnet.py) | binary, multi‑class | same paper: random convolution kernels |
| CVA / C²VA | [`cva`](kpcamnet/methods/cva.py) | binary, multi‑class | [Automatic analysis of the difference image for unsupervised change detection](https://doi.org/10.1109/36.843009), IEEE TGRS 2000<br>[A Framework for Automatic and Unsupervised Detection of Multiple Changes in Multitemporal Images](https://doi.org/10.1109/TGRS.2011.2171493), IEEE TGRS 2012 |
| 2D‑CVA | [`cva2d`](kpcamnet/methods/cva2d.py) | binary, multi‑class | [A Theoretical Framework for Unsupervised Change Detection Based on Change Vector Analysis in the Polar Domain](https://doi.org/10.1109/TGRS.2006.885408), IEEE TGRS 2007 |
| PCA | [`pca`](kpcamnet/methods/pca.py) | binary, multi‑class | [PCA-based land-use change detection and analysis using multitemporal and multisensor satellite data](https://doi.org/10.1080/01431160801950162), IJRS 2008 |
| MAD | [`mad`](kpcamnet/methods/mad.py) | binary, multi‑class | [Multivariate Alteration Detection (MAD) and MAF Postprocessing in Multispectral, Bitemporal Image Data: New Approaches to Change Detection Studies](https://doi.org/10.1016/S0034-4257(97)00162-4), RSE 1998 |
| IR‑MAD | [`irmad`](kpcamnet/methods/irmad.py) | binary, multi‑class | [The Regularized Iteratively Reweighted MAD Method for Change Detection in Multi- and Hyperspectral Data](https://doi.org/10.1109/TIP.2006.888195), IEEE TIP 2007 |
| SFA / ISFA | [`sfa`](kpcamnet/methods/sfa.py), [`isfa`](kpcamnet/methods/isfa.py) | binary | [Slow Feature Analysis for Change Detection in Multispectral Imagery](https://doi.org/10.1109/TGRS.2013.2266673), IEEE TGRS 2014 |
| PCA‑KMeans | [`pcakmeans`](kpcamnet/methods/pcakmeans.py) | binary | [Unsupervised Change Detection in Satellite Images Using Principal Component Analysis and k-Means Clustering](https://doi.org/10.1109/LGRS.2009.2025059), IEEE GRSL 2009 |
| OBCD | [`obcd`](kpcamnet/methods/obcd.py) | binary | [Forest change detection by statistical object-based method](https://doi.org/10.1016/j.rse.2006.01.013), RSE 2006 |
| SVM | [`svm`](kpcamnet/methods/svm.py) | binary | [Multiple support vector machines for land cover change detection: An application for mapping urban extensions](https://doi.org/10.1016/j.isprsjprs.2006.09.004), ISPRS JPRS 2006 |
| SAE | [`sae`](kpcamnet/methods/sae.py) | binary, multi‑class | [Greedy Layer-Wise Training of Deep Networks](https://proceedings.neurips.cc/paper_files/paper/2006/hash/5da713a690c067105aeb2fae32403405-Abstract.html), NeurIPS 2006 |
| PCC | [`pcc`](kpcamnet/methods/pcc.py) | binary, multi‑class | [Digital change detection techniques using remotely-sensed data](https://doi.org/10.1080/01431168908903939), IJRS 1989 |

[This page](docs/methods.md) explains how all of them work.

<a name="get-started"></a>
## 🗝️Let's Get Started!
### `A. Installation`

```bash
git clone https://github.com/ChenHongruixuan/KPCAMNet.git
cd KPCAMNet
conda create -n kpcamnet python=3.12
conda activate kpcamnet
pip install -e .
```

Tested on Linux with Python 3.12. GDAL and PyTorch are not needed.

### `B. Run a Method on a Dataset`

```bash
python -m kpcamnet run <method> <dataset>
python -m kpcamnet run kpcamnet hy      # for example
python -m kpcamnet run all hy           # all methods
```

| | Names |
| :--- | :--- |
| `<method>` | `kpcamnet`, `linearpcamnet`, `randnet`, `cva`, `cva2d`, `pca`, `mad`, `irmad`, `sfa`, `isfa`, `pcakmeans`, `obcd`, `svm`, `sae`, `pcc` |
| `<dataset>` | `wh`, `qu`, `hy` |

`python -m kpcamnet list` shows them with a short description. Each run prints OA, F1 and Kappa, and saves the change maps and an overview picture in `results/<dataset>/`.

The methods have [settings](kpcamnet/settings.json) for each of these datasets. Change a parameter with `--set name=value`, for example `--set window=9`, or use the default parameters with `--default`.

### `C. Run It on Your Own Images`

```bash
python -m kpcamnet run kpcamnet before.tif after.tif
python -m kpcamnet run kpcamnet before.tif after.tif --set window=9 classes=4   # other parameters
python -m kpcamnet run kpcamnet before.tif after.tif --gt reference.png         # with scores
```

The two images must be co-registered and have the same size and the same bands. GeoTIFF, PNG, JPEG and NPY files work. The results are in `results/before/`:

| File | Content |
| :--- | :--- |
| `kpcamnet.png` | binary change map: 255 = changed, 0 = unchanged |
| `kpcamnet_classes.png` | multi-class change map: 0 = unchanged, 1, 2, ... = classes of change |
| `kpcamnet_overview.png` | the images and all maps in one picture |
| `kpcamnet.tif`, `kpcamnet_classes.tif` | the change maps with the georeference, if the images are GeoTIFF files |

### `D. Use It in Python`

```python
import kpcamnet

pair = kpcamnet.load('hy')                                    # one of the datasets
result = kpcamnet.detect(pair)                                # KPCA-MNet
result = kpcamnet.detect(pair, window=9)                      # with another parameter
result = kpcamnet.detect(pair, 'cva')                         # another method

print(kpcamnet.evaluate(result['change_map'], pair))          # binary: OA, F1, KC, ...
print(kpcamnet.evaluate_classes(result['class_map'], pair))   # multi-class: OA, KC, ...
kpcamnet.overview(pair, result, 'overview.png')               # a picture of everything

pair = kpcamnet.read('before.tif', 'after.tif')               # your own images
```

The KPCA convolution is a layer of its own, `kpcamnet.KPCAConv`, which you can also use as a [feature extractor](docs/methods.md#kpca-mnet) for other tasks.

### `E. Tune and Compare`

```bash
python -m kpcamnet tune kpcamnet hy --grid window=5,7 depth=2,3     # try parameters
python -m kpcamnet benchmark --out scores.csv                       # all methods on all datasets
```

See the [main parameters](docs/methods.md#main-parameters) of all methods. The benchmark takes about 2 minutes.

### `F. Add Your Own Method or Dataset`

**A method** is one file in `kpcamnet/methods/`, for example `mymethod.py`. It is found automatically: `python -m kpcamnet run mymethod hy`.

```python
from dataclasses import dataclass
import numpy as np

INFO = dict(name='MyMethod', idea='difference of the brightness')

@dataclass
class Config:
    threshold: float = 2.0

def run(pair, cfg=Config()):
    a, b = (img.astype(float).mean(2) for img in (pair.t1, pair.t2))
    d = np.abs((a - a.mean()) / a.std() - (b - b.mean()) / b.std())
    return dict(change_map=d > cfg.threshold, difference=d)
```

For multi-class change detection, also return a `class_map` (0 = unchanged, 1, 2, ... = classes) and add `multiclass=True` to `INFO`.

**A dataset** is one folder in `data/` with `t1.tif`, `t2.tif`, `gt.png` (0 = unchanged) and `info.json`. [This page](data/README.md#format) describes the files.

<a name="benchmark"></a>
## 📊Benchmark

Kappa of all methods for binary change detection and, in the last three columns, for multi-class change detection. The settings are tuned for each dataset, and methods with random numbers are averages of five runs. Bold: the best of all methods. OA, F1, all change maps and the results with the [default settings](docs/benchmark.md#kappa-with-the-default-settings) are [here](docs/benchmark.md).

| Method | WH | QU | HY | Average | QU, classes | HY, classes | Average, classes |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **KPCA‑MNet** | **0.732** | **0.802** | **0.818** | **0.784** | 0.756 | **0.866** | **0.811** |
| LinearPCA‑MNet | 0.658 | 0.785 | 0.757 | 0.733 | **0.759** | 0.816 | 0.787 |
| RandNet | 0.446 | 0.614 | 0.692 | 0.584 | 0.516 | 0.722 | 0.619 |
| CVA / C²VA | 0.641 | 0.522 | 0.723 | 0.629 | 0.514 | 0.766 | 0.640 |
| 2D‑CVA | 0.729 | 0.508 | 0.688 | 0.642 | 0.434 | 0.730 | 0.582 |
| PCA | 0.641 | 0.523 | 0.722 | 0.628 | 0.529 | 0.770 | 0.650 |
| MAD | 0.270 | 0.564 | 0.621 | 0.485 | 0.410 | 0.551 | 0.480 |
| IR‑MAD | 0.393 | 0.601 | 0.634 | 0.542 | 0.464 | 0.589 | 0.527 |
| SFA | 0.298 | 0.562 | 0.658 | 0.506 |  |  |  |
| ISFA | 0.375 | 0.577 | 0.642 | 0.531 |  |  |  |
| PCA‑KMeans | 0.650 | 0.767 | 0.739 | 0.719 |  |  |  |
| OBCD | 0.684 | 0.686 | 0.747 | 0.706 |  |  |  |
| SVM | 0.640 | 0.541 | 0.720 | 0.634 |  |  |  |
| SAE | 0.716 | 0.764 | 0.778 | 0.753 | 0.620 | 0.767 | 0.693 |
| PCC | 0.253 | 0.389 | 0.426 | 0.356 | 0.399 | 0.345 | 0.372 |

<a name="common-issues"></a>
## 🤔Common Issues

| Issue | Solution |
| :---: | :---: |
| My images are in the ENVI format | Convert them first: `gdal_translate -of GTiff image image.tif` |
| How large should the window be? | 20 to 30 m on the ground, for example `--set window=5` at a resolution of 4 m. Downsample images finer than 2 m first, because large windows are slow. |
| My images have borders without data | Cut them off, because these pixels would count as data. |
| How large can the images be? | KPCA-MNet needs about 0.5 GB of memory for a million pixels. Cut very large images into parts. |
| How many classes of change are there? | The default is 3. Set another number with `--set classes=4` and look at the overview picture. |
| What do the classes mean? | They are numbered, without names. Compare them with the images to give them names. |

## 📜Reference

If this code or dataset contributes to your research, please kindly consider citing our paper and give this repo ⭐️ :)

```
@article{Wu2022Unsupervised,
  title = {Unsupervised Change Detection in Multitemporal VHR Images Based on Deep Kernel PCA Convolutional Mapping Network},
  author = {Wu, Chen and Chen, Hongruixuan and Du, Bo and Zhang, Liangpei},
  journal = {IEEE Transactions on Cybernetics},
  volume = {52},
  number = {11},
  pages = {12084--12098},
  year = {2022},
  doi = {10.1109/TCYB.2021.3086884}
}
```

Please also cite the [papers of the comparison methods](#methods) that you use.

## 🤝Acknowledgments

MAD and IR-MAD follow the papers of [Allan A. Nielsen](https://people.compute.dtu.dk/alan/software.html) and colleagues, who also provide MATLAB code. This repo is built on [NumPy](https://numpy.org), [SciPy](https://scipy.org), [scikit-learn](https://scikit-learn.org) and [scikit-image](https://scikit-image.org). Many thanks to them.

## 🙋Q & A
***For any questions, please feel free to open an [issue](https://github.com/ChenHongruixuan/KPCAMNet/issues) or [contact us](mailto:Qschrx@gmail.com).***
