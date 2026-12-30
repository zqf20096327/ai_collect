<div align="center">
<h1 align="center">🔄I3PE🔄</h1>

<h3>Exchange Means Change: An Unsupervised Single-Temporal Change Detection Framework<br>Based on Intra- and Inter-Image Patch Exchange</h3>

[Hongruixuan Chen](https://chrx97.com/), [Jian Song](https://github.com/JTRNEO), [Chen Wu](https://scholar.google.com/citations?user=DbTt_CcAAAAJ&hl=zh-CN), [Bo Du](https://cs.whu.edu.cn/info/1019/2892.htm), [Naoto Yokoya](https://naotoyokoya.com/)

[![ISPRS JPRS paper](https://img.shields.io/badge/ISPRS_JPRS_2023-I3PE-cyan)](https://doi.org/10.1016/j.isprsjprs.2023.11.004) [![arXiv paper](https://img.shields.io/badge/arXiv-2310.00689-b31b1b.svg)](https://arxiv.org/abs/2310.00689) [![HuggingFace Model](https://img.shields.io/badge/HuggingFace-Model-green)](https://huggingface.co/Kullervo/I3PE) [![License](https://img.shields.io/badge/License-Apache_2.0-yellow)](LICENSE)

[**Overview**](#overview) | [**Methods**](#methods) | [**Datasets**](data/README.md) | [**Get Started**](#get-started) | [**Benchmark**](#benchmark) | [**Common Issues**](#common-issues)

</div>

## 🛎️Updates
* **` Dec 29th, 2026`**: The Python package of I3PE is online, with trained detectors and six comparison methods. You are warmly welcome to use it!!

<a name="overview"></a>
## 🔭Overview

* **Learns from single images**: I3PE exchanges patches within an image and between images. This gives image pairs with change labels, so a deep change detector can be trained without any real image pairs and without any manual labels.
* **Uses real image pairs if you have them**: self-supervised learning with unlabelled pairs, and semi-supervised learning with a few labelled ones.
* **Ready to use**: [trained detectors](#weights) for aerial and satellite images, which you can apply to your own images with one command.
* **Fast**: the training takes a few minutes on one GPU.
* **[Six comparison methods](#methods), one interface**: from change vector analysis to deep features.

<p align="center">
  <img src="./docs/framework.png" alt="framework of I3PE" width="90%">
</p>
<p align="center">The framework of I3PE. <a href="docs/methods.md">This page</a> explains it step by step.</p>

<p align="center">
  <img src="./docs/overview.png" alt="change maps" width="97%">
</p>
<p align="center">Change maps of I3PE for image pairs of the test sets. White: changed. More change maps are <a href="docs/benchmark.md">here</a>.</p>

<a name="methods"></a>
## 🧩Supported Methods

| Method | Name in commands | Training | Paper |
| :--- | :--- | :--- | :--- |
| **I3PE** | [a trained detector](#weights) | single images | [Exchange means change: An unsupervised single-temporal change detection framework based on intra- and inter-image patch exchange](https://doi.org/10.1016/j.isprsjprs.2023.11.004), ISPRS JPRS 2023 |
| CVA | `cva` | none | [Automatic analysis of the difference image for unsupervised change detection](https://doi.org/10.1109/36.843009), IEEE TGRS 2000 |
| IR‑MAD | `irmad` | none | [The Regularized Iteratively Reweighted MAD Method for Change Detection in Multi- and Hyperspectral Data](https://doi.org/10.1109/TIP.2006.888195), IEEE TIP 2007 |
| ISFA | `isfa` | none | [Slow Feature Analysis for Change Detection in Multispectral Imagery](https://doi.org/10.1109/TGRS.2013.2266673), IEEE TGRS 2014 |
| OBCD | `obcd` | none | [Forest change detection by statistical object-based method](https://doi.org/10.1016/j.rse.2006.01.013), RSE 2006 |
| KPCA‑MNet | `kpcamnet` | none | [Unsupervised Change Detection in Multitemporal VHR Images Based on Deep Kernel PCA Convolutional Mapping Network](https://doi.org/10.1109/TCYB.2021.3086884), IEEE TCYB 2022 |
| DCVA | `dcva` | none | [Unsupervised Deep Change Vector Analysis for Multiple-Change Detection in VHR Images](https://doi.org/10.1109/TGRS.2018.2886643), IEEE TGRS 2019 |

<a name="get-started"></a>
## 🗝️Let's Get Started!
### `A. Installation`

```bash
git clone https://github.com/ChenHongruixuan/I3PE.git
cd I3PE
conda create -n i3pe python=3.12
conda activate i3pe
pip install -e .
```

Tested on Linux with Python 3.12 and PyTorch 2.13 and 2.16. A GPU is recommended for the training: it takes a few minutes there, and an hour or more on a CPU. Change maps can also be made on a CPU. All comparison methods except DCVA need one more package:

```bash
pip install git+https://github.com/ChenHongruixuan/KPCAMNet.git
```

<a name="weights"></a>
### `B. Detect Changes in Your Own Images`

```bash
python -m i3pe run <detector> <before> <after>

# for example, with a trained detector and with a comparison method
python -m i3pe run general data/samples/T1/05052.png data/samples/T2/05052.png
python -m i3pe run dcva data/samples/T1/05052.png data/samples/T2/05052.png
```

`<detector>` is the name of a trained detector, a file with your own detector, or the name of a [comparison method](#methods). The trained detectors are on [Hugging Face](https://huggingface.co/Kullervo/I3PE) and are downloaded when they are used for the first time. For your own images, start with `general`:

| Name | Trained on | Encoder |
| :--- | :--- | :--- |
| `general` | SYSU-CD and SECOND | EfficientNet-B3 |
| `sysu` | SYSU-CD | ResNet-50 |
| `second` | SECOND | ResNet-50 |

The two images must be co-registered RGB images of the same size, with 8 bits per band and a resolution of about 0.5 to 3 m. PNG, JPEG, BMP and GeoTIFF files work. The results are in a folder with the name of the detector, for example `results/general/`:

| File | Content |
| :--- | :--- |
| `05052_change.png` | change map: white = changed, black = unchanged |
| `05052_overview.png` | the images and the change map in one picture |
| `05052_change.tif` | the change map with the georeference, if the images are GeoTIFF files |

### `C. Train on Your Own Images`

All you need is a folder with images of at least 256 x 256 pixels. They can show any places at any dates.

```bash
python -m i3pe samples my_images                            # a picture of generated image pairs
python -m i3pe train my_images --out weights/mine.pt        # training without labels
python -m i3pe run weights/mine.pt before.png after.png     # your own detector
```

Change a [parameter](docs/methods.md#main-parameters) with `--set name=value`, for example another encoder with `--set encoder=resnet18.tv_in1k`.

### `D. Use Real Image Pairs in the Training`

```bash
# pairs without labels: self-supervised learning
python -m i3pe adapt weights/mine.pt my_pairs --out weights/adapted.pt

# pairs with labels: semi-supervised learning
python -m i3pe finetune weights/mine.pt my_pairs --out weights/finetuned.pt
```

Both can also start from a [trained detector](#weights), for example `python -m i3pe adapt general my_pairs`. If you have changed parameters in `train`, use the same `--set` options here, only without the encoder: it is part of the detector. The two images and the change map of a pair have the same file name:

```
my_pairs
├── T1      # images before (or: A, time1, im1)
├── T2      # images after (or: B, time2, im2)
└── GT      # change maps, black = unchanged (or: label, GT_CD, OUT); not needed for adapt
```

### `E. Reproduce the Benchmark`

[Download](data/README.md) SYSU-CD and SECOND into the folder `data`.

```bash
python -m i3pe train data/SYSU-CD/train --out weights/first.pt
python -m i3pe adapt weights/first.pt data/SYSU-CD/train --out weights/final.pt
python -m i3pe test weights/final.pt data/SYSU-CD/test      # OA, F1, precision, recall
python -m i3pe test irmad data/SYSU-CD/test                 # a comparison method
```

`train` uses the images of both dates as single images: which ones belong together is not used.

### `F. Use It in Python`

```python
import i3pe

model = i3pe.load_detector('general')                       # or a file with your own detector
before = i3pe.read_image('data/samples/T1/05052.png')
after = i3pe.read_image('data/samples/T2/05052.png')
change_map = i3pe.change_map(model, before, after)          # (H, W), True: changed

model = i3pe.train(i3pe.find_images('my_images'))           # single images
model = i3pe.adapt(model, i3pe.find_pairs('my_pairs'))      # image pairs without labels
model = i3pe.finetune(model, i3pe.find_pairs('my_pairs', labels=True))
i3pe.save_detector(model, 'weights/mine.pt')
```

`i3pe.change_probability(model, before, after)` returns the probability of change of every pixel. The patch exchange can also be used on its own, to train other networks: `i3pe.GeneratedPairs(i3pe.find_images('my_images'), count=1000)` is a PyTorch dataset of `(before, after, label)`.

<a name="benchmark"></a>
## 📊Benchmark

Overall accuracy (OA, %) and F1 score on the test sets of [SYSU-CD and SECOND](data/README.md). No method uses labels. The scores of I3PE are averages of five runs. Bold: the best of all methods. Precision, recall, more change maps, other encoders and semi-supervised learning are [here](docs/benchmark.md).

| Method | SYSU‑CD<br>OA | SYSU‑CD<br>F1 | SECOND<br>OA | SECOND<br>F1 | Average<br>OA | Average<br>F1 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **I3PE** (`train` + `adapt`) | 80.99 | **0.630** | 77.97 | **0.541** | 79.48 | **0.586** |
| **I3PE** (`train`) | **82.11** | 0.589 | **80.54** | 0.522 | **81.32** | 0.556 |
| CVA | 70.68 | 0.373 | 69.20 | 0.332 | 69.94 | 0.352 |
| IR‑MAD | 69.18 | 0.371 | 72.91 | 0.357 | 71.05 | 0.364 |
| ISFA | 69.01 | 0.382 | 72.50 | 0.367 | 70.75 | 0.375 |
| OBCD | 74.48 | 0.411 | 70.69 | 0.356 | 72.59 | 0.383 |
| KPCA‑MNet | 71.62 | 0.426 | 68.38 | 0.357 | 70.00 | 0.392 |
| DCVA | 65.99 | 0.487 | 55.01 | 0.364 | 60.50 | 0.426 |

<a name="common-issues"></a>
## 🤔Common Issues

| Issue | Solution |
| :---: | :---: |
| My images have 16 bits per band | Convert them to 8 bits, for example `gdal_translate -ot Byte -scale 0 3000 image.tif new.tif`, where 0 and 3000 are the darkest and the brightest values. Use the same values for both images. |
| My images have other bands than red, green and blue | Choose three of them, for example `gdal_translate -b 4 -b 3 -b 2 image.tif new.tif`. |
| My images are very large | With I3PE, `run` divides them into tiles by itself. The comparison methods need the whole images in memory. For the training, cut them into images of about 1000 x 1000 pixels. |
| My images are smaller than 256 x 256 pixels | `--set size=128 patches=16,32,64` |
| Not enough GPU memory | `--set batch=4`, or a smaller encoder: `--set encoder=resnet18.tv_in1k` |
| My Python script stops with `An attempt has been made to start a new process …` | Put its code below `if __name__ == '__main__':`, or train with `i3pe.Config(workers=0)`. |
| No internet access | The weights are downloaded from Hugging Face. Run your command once on a computer with internet access and copy the folder `~/.cache/huggingface`. |

## 📜Reference

If this code contributes to your research, please kindly consider citing our paper and give this repo ⭐️ :)

```
@article{Chen2023Exchange,
  title = {Exchange means change: An unsupervised single-temporal change detection framework based on intra- and inter-image patch exchange},
  author = {Hongruixuan Chen and Jian Song and Chen Wu and Bo Du and Naoto Yokoya},
  journal = {ISPRS Journal of Photogrammetry and Remote Sensing},
  volume = {206},
  pages = {87-105},
  year = {2023},
  issn = {0924-2716},
  doi = {https://doi.org/10.1016/j.isprsjprs.2023.11.004}
}
```

Please also cite the papers of the [comparison methods](#methods) and [datasets](data/README.md) that you use.

## 🤝Acknowledgments

The encoders and their weights are from [timm](https://github.com/huggingface/pytorch-image-models). We thank the authors of [SYSU-CD](https://github.com/liumency/SYSU-CD) and [SECOND](https://captain-whu.github.io/SCD/) for their datasets.

## 🙋Q & A
***For any questions, please feel free to open an [issue](https://github.com/ChenHongruixuan/I3PE/issues) or [contact us](mailto:Qschrx@gmail.com).***
