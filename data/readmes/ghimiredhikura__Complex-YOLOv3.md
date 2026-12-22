# Complex-YOLOv3

Unofficial PyTorch implementation of [Complex-YOLO: Real-time 3D Object Detection on Point Clouds](https://arxiv.org/abs/1803.06199), using YOLOv3 and bird's-eye-view LiDAR representations.

<p align="center"><a href="https://youtu.be/JzywsbuXFOg"><img src="assets/complex-yolov3.gif" alt="Complex-YOLOv3 LiDAR detection demo" width="800"></a></p>

### Reported detection performance

AP (%) on the repository's 1,481-image KITTI validation split, using the original custom evaluator at IoU 0.5.

| Model | Car | Pedestrian | Cyclist | Mean AP |
| --- | ---: | ---: | ---: | ---: |
| Complex-YOLOv3 | 97.89 | 82.71 | 90.12 | **90.24** |
| Complex-Tiny-YOLOv3 | 95.91 | 49.29 | 78.75 | 74.65 |

## 🎬 Run the demo

Prepare the environment and model checkpoints using [SETUP.md](SETUP.md), then run from the repository root. A small KITTI sample is already included.

```bash
python test_detection.py --split=sample --folder=sampledata
python test_both_side_detection.py --split=sample --folder=sampledata
```

## Training and evaluation

Prepare the KITTI dataset according to [SETUP.md](SETUP.md).

```bash
python check_dataset.py
python train.py --help
python train.py
python eval_mAP.py
```

| Model configuration | Pretrained checkpoint |
| --- | --- |
| `config/complex_yolov3.cfg` | `checkpoints/yolov3_ckpt_epoch-298.pth` |
| `config/complex_tiny_yolov3.cfg` | `checkpoints/tiny-yolov3_ckpt_epoch-220.pth` |

Use `--model_def` and `--weights_path` with the detection or evaluation scripts to select the matching configuration and checkpoint.

## Visualization examples

| LiDAR / camera visualization | Detection result |
| :---: | :---: |
| <img src="assets/result1.jpg" alt="Complex-YOLOv3 result" width="440"> | <img src="assets/result2.jpg" alt="Complex-YOLOv3 result" width="440"> |

[Additional example](assets/result3.jpg) · [Demo video](https://www.youtube.com/watch?v=JzywsbuXFOg)

## Credits

- [Complex-YOLO paper](https://arxiv.org/abs/1803.06199) by Simon et al.
- YOLOv3 implementation adapted from [PyTorch-YOLOv3](https://github.com/eriklindernoren/PyTorch-YOLOv3).
- Point-cloud preprocessing based on [VoxelNet-pytorch](https://github.com/skyhehe123/VoxelNet-pytorch) and [MV3D-Pytorch](https://github.com/dongwoohhh/MV3D-Pytorch).
