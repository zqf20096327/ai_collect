# SRCNN

Upscale images by 2×, 3× or 4× with SRCNN in PyTorch. The 9-5-5 network from [Dong et al.][paper] uses
64 and 32 feature channels. After bicubic upsampling, it reconstructs BT.601 luminance and retains
the upsampled chroma.

[Model weights](#model-weights) · [Datasets](#datasets) · [Benchmarks](#benchmark-results) ·
[Experiments](docs/experiments.md) · [Development](CONTRIBUTING.md)

## Quick start

Use Python 3.13.x and PyTorch 2.16.0 or later.
Download the 2× generator and upscale the sample butterfly.

```bash
git clone https://github.com/Lornatang/srcnn.git
cd srcnn
python -m pip install -e .
srcnn download srcnn-x2
srcnn predict --input assets/butterfly_lr.png --output results/butterfly-x2.png
```

<table>
<tr><th>Input (252 × 252)</th><th>SRCNN 2× (504 × 504)</th></tr>
<tr>
<td><img src="assets/butterfly_lr.png" width="180" alt="Low-resolution butterfly"></td>
<td><img src="assets/butterfly_sr.png" width="180" alt="Butterfly upscaled by SRCNN at 2×"></td>
</tr>
</table>

Prediction defaults to the 2× generator. Pass `--weights` to select a different scale or a training export.
For large images, `--tile-size 128` adds 8 input pixels of context per side.

Prediction uses FP16 on CUDA and FP32 on CPU. Select a device with `--device cpu` or `--device cuda:1`.
Use `--batch-size` to process same-sized images in a folder together.

## Model weights

[Release v1.0.0][release] provides one standalone generator per scale.
`srcnn download all` saves them in `results/pretrained_models/` and checks each file against the
[SHA-256 manifest](srcnn/SHA256SUMS). It reuses verified files and stops on a mismatch without overwriting local weights.

| Scale | Recipe and download name | Weight file |
| --- | --- | --- |
| 2× | `srcnn-x2` | [srcnn-x2.pt](https://github.com/Lornatang/srcnn/releases/download/v1.0.0/srcnn-x2.pt) |
| 3× | `srcnn-x3` | [srcnn-x3.pt](https://github.com/Lornatang/srcnn/releases/download/v1.0.0/srcnn-x3.pt) |
| 4× | `srcnn-x4` | [srcnn-x4.pt](https://github.com/Lornatang/srcnn/releases/download/v1.0.0/srcnn-x4.pt) |

The [loader](srcnn/utils/checkpoint.py) reads `kind="generator"`, `architecture` and `parameters`.
Training exports `best.pt` and `generator.pt` in the same format.

## Datasets

The first training or evaluation run downloads the required Hugging Face Parquet shards.
You can also use [local snapshots](docs/experiments.md#local-snapshots).

| Dataset | Split | Use |
| --- | --- | --- |
| [ChangyuLiu/T91](https://huggingface.co/datasets/ChangyuLiu/T91) | `train` | 91 training images |
| [ChangyuLiu/Set5](https://huggingface.co/datasets/ChangyuLiu/Set5) | `test` | 5 stored bicubic pairs per scale |
| [ChangyuLiu/Set14](https://huggingface.co/datasets/ChangyuLiu/Set14) | `test` | 14 stored bicubic pairs per scale |
| [ChangyuLiu/BSD200](https://huggingface.co/datasets/ChangyuLiu/BSD200) | `test` | 200 stored bicubic pairs per scale |

## Evaluate

To reproduce the table below, download all three generators and evaluate each with its matching
[recipe](srcnn/configs/).

```bash
python -m pip install -e ".[data]"
srcnn download all
for model in srcnn-x2 srcnn-x3 srcnn-x4; do
  srcnn evaluate --config "$model" --device cpu
done
```

Use `--weights` to score a training export, `--datasets` to select benchmarks and `--output` to save predictions.
The evaluator uses FP32 and crops `scale` pixels from each edge before scoring BT.601 luminance.
The overall mean gives each benchmark equal weight.

### Benchmark results

**Measured results.** Each [v1.0.0 generator][release] processed 219 image pairs from Set5 (5), Set14 (14)
and BSD200 (200) at its own scale. Evaluation used full-image FP32 inference on CPU.

Each cell shows **PSNR (dB) / SSIM**. Higher is better for both metrics.
See the [evaluation protocol](docs/experiments.md#evaluation-protocol) for details.

| Model | Scale | Set5 | Set14 | BSD200 |
| --- | ---: | ---: | ---: | ---: |
| SRCNN | 2× | 36.12 / 0.9520 | 32.16 / 0.9056 | 31.78 / 0.9014 |
| SRCNN | 3× | 32.44 / 0.9065 | 29.11 / 0.8206 | 28.73 / 0.8083 |
| SRCNN | 4× | 29.98 / 0.8553 | 27.28 / 0.7486 | 27.15 / 0.7357 |

## Train

The 2×, 3× and 4× recipes train on 33 × 33 patches from T91 with stride 14 and a batch size of 16.
They minimize MSE on the central 17 × 17 luminance patch using SGD with momentum 0.9.
The [36,232-epoch schedule](docs/experiments.md#epoch-budget) uses a learning rate of 1e-4 for the first
two layers and 1e-5 for the reconstruction layer.

```bash
python -m pip install -e ".[train]"
srcnn train --config srcnn-x2
```

Use `srcnn-x3` or `srcnn-x4` to train at another scale. To fine-tune, supply a matching generator
with `--initial-weights`. The CLI prints the run directory when training finishes.

Each epoch validates the live generator on all three benchmarks. The highest mean PSNR selects `best.pt`.
Pass that file to `--weights` for prediction or evaluation.

### Distributed training

Launch one process per GPU. With the default batch size of 16, two GPUs process eight patches each.

```bash
torchrun --standalone --nproc-per-node=2 --module srcnn train --config srcnn-x2 --device cuda
```

### Resume training

Each run saves its files in `results/train/<recipe>/<timestamp>/`.
The final `generator.pt` contains the live weights by default, or the moving average if enabled.
To [resume](docs/experiments.md#resume) from the last completed epoch, pass the run's `config.yaml` to
`--config` and `last.pt` to `--resume`. Keep the same device type and process count.

## Python API

### Prediction

```python
from srcnn import Predictor

predictor = Predictor("results/pretrained_models/srcnn-x2.pt")
predictor.predict("assets/butterfly_lr.png", "results/butterfly-x2.png")
```

Pass a file or directory to `predictor.predict()`. For OpenCV arrays, `predictor(image)` accepts and
returns a `uint8` NumPy array in HWC layout with BGR channels.

### Evaluation

```python
from srcnn import evaluate

scores = evaluate("srcnn-x2", datasets=["Set5", "Set14"])
print(scores["mean"]["psnr"])
```

### Training

```python
from srcnn import train

if __name__ == "__main__":
    run_dir = train("srcnn-x2")
```

## Citation

```bibtex
@misc{dong2014image,
    title={Image Super-Resolution Using Deep Convolutional Networks},
    author={Chao Dong and Chen Change Loy and Kaiming He and Xiaoou Tang},
    year={2014},
    eprint={1501.00092},
    archivePrefix={arXiv},
    primaryClass={cs.CV}
}
```

The project is distributed under the [Apache License 2.0](LICENSE).

[paper]: https://arxiv.org/abs/1501.00092
[release]: https://github.com/Lornatang/srcnn/releases/tag/v1.0.0
