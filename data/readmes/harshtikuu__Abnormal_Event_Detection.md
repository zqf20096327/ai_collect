# Abnormal Event Detection (Keras 3)

Abnormal event detection in surveillance videos using a **Spatiotemporal Convolutional Autoencoder**, implementing the architecture from:

> **Abnormal Event Detection in Videos using Spatiotemporal Autoencoder**
> Yong Shean Chong & Yong Haur Tay ([arXiv:1701.01546](https://arxiv.org/abs/1701.01546))

## Architecture

Written with **multi-backend Keras 3** (`keras >= 3.0`, compatible with TensorFlow, JAX, and PyTorch backends) using the Functional API on `(batch, T, H, W, C)` video volumes (default `(batch, 10, 227, 227, 1)`):

1. **Spatial Encoder**: Two `TimeDistributed(Conv2D)` layers (`128 × 11×11` stride 4 -> `64 × 5×5` stride 2, `tanh`) compressing each `227×227` frame to `26×26×64`.
2. **Temporal Encoder–Decoder**: Three stacked `ConvLSTM2D` layers (`64 -> 32 -> 64`, `3×3` `same`, `return_sequences=True`) modeling temporal motion across the `T = 10` frame axis.
3. **Spatial Decoder**: Two `TimeDistributed(Conv2DTranspose)` layers (`128 × 5×5` stride 2 -> `1 × 11×11` stride 4, `tanh`) reconstructing the `10 × 227 × 227 × 1` volume.

Anomalous frames produce higher reconstruction error (`e(t) = ||x(t) - x̂(t)||_2`) and lower regularity score (`s_r(t) = 1 - s_a(t)`).

## Installation

Python 3.10+ is required.

```bash
pip install -r requirements.txt
```

Or install with your preferred Keras 3 backend (`tensorflow`, `jax`, or `torch`):

```bash
pip install -e ".[tensorflow,dev]"
# Optionally switch backend at runtime:
export KERAS_BACKEND=tensorflow  # or jax / torch
```

No external `ffmpeg` binary is required; frames are read directly via OpenCV.

## Usage

### 1. Preprocess Videos

Extract grayscale frames, compute global per-pixel mean/std normalization (scaled to `[-1, 1]`), and save a `.npz` dataset:

```bash
# Preprocess training videos (sample 5 fps)
python3 processor.py ./train --output training.npz --sample-fps 5

# Preprocess test videos using training normalization stats
python3 processor.py ./test_videos --output test.npz --sample-fps 5 --stats-from training.npz
```

### 2. Train the Autoencoder

Train with lazy `keras.utils.PyDataset` batching, multi-stride temporal augmentation (`strides = 1, 2, 3`), chronological train/validation splitting (preventing overlapping-window leakage), and native `.keras` checkpointing:

```bash
python3 train.py --data training.npz --output anomaly_detector.keras --epochs 50 --batch-size 8
```

### 3. Evaluate on Test Data or a Video

Compute per-volume MSE, per-frame Euclidean reconstruction errors, and Chong & Tay regularity scores:

```bash
# Evaluate a preprocessed .npz dataset
python3 test.py --model anomaly_detector.keras --data test.npz --threshold 0.05

# Or evaluate a raw video directly and export scores
python3 test.py --model anomaly_detector.keras --video ./train/1.mp4 \
    --stats-from training.npz --threshold 0.05 --save-scores scores.npz
```

Adjust `--threshold` lower for higher anomaly sensitivity or higher to reduce false alarms.

### 4. Live Webcam or Video Stream Inference

```bash
# Webcam (device 0)
python3 start_live_feed.py anomaly_detector.keras --stats-from training.npz --threshold 0.05

# Video file in headless mode (no GUI window)
python3 start_live_feed.py anomaly_detector.keras --source ./train/1.mp4 \
    --stats-from training.npz --headless
```

Press `q` to quit the preview window.

## Running Tests

```bash
pytest
```

## Datasets

Recommended benchmark datasets:
- **CUHK Avenue Dataset**
- **UCSD Pedestrian Dataset (Ped1 & Ped2)**
- **Subway Entrance & Exit Datasets**

## Notes on Legacy Artifacts

Legacy Keras 2.1 `.h5` checkpoints (`model.h5`) and `(227, 227, N)` `.npy` files from earlier versions of this repository used an incompatible `(H, W, T, C)` layout and are not directly loadable by the Keras 3 rewrite. Regenerate datasets with `processor.py` and save new checkpoints in the native `.keras` format with `train.py`.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=harshtikuu/Abnormal_Event_Detection&type=Date)](https://star-history.com/#harshtikuu/Abnormal_Event_Detection&Date)
