# unet-me

> 面向 Vaihingen 六类语义分割的 PyTorch U-Net 训练与评估代码。

[简体中文](README.md) | [English](README.en.md)

[![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C?style=flat-square&labelColor=555)](model.py)
[![Python](https://img.shields.io/badge/Python-Script-3776AB?style=flat-square&labelColor=555)](main.py)
[![U-Net](https://img.shields.io/badge/U--Net-Semantic%20Segmentation-2563EB?style=flat-square&labelColor=555)](model.py)

**快速入口**：[核心功能](#核心功能) · [快速开始](#快速开始) · [命令行参数](#命令行参数) · [项目结构](#项目结构) · [实现说明](#实现说明)

## 项目简介

unet-me 是一个经典 U-Net 的 PyTorch 实现，包含编码器、解码器和跳跃连接。仓库附带 Vaihingen 数据集加载、训练、验证和 mIoU 计算代码。

当前实现面向 6 类遥感语义分割，输入图像为 RGB 三通道。`main.py` 提供 `train` 和 `eval` 两种模式；仓库没有独立的 `predict.py`，`eval` 模式目前只加载模型权重。

## 核心功能

| 能力 | 说明 |
|---|---|
| U-Net 模型 | 四级下采样、四级上采样和对应层级的跳跃连接 |
| Vaihingen 数据集 | 将 RGB 标签映射为 0 到 5 的整数类别，并统一缩放至 256 × 256 |
| 数据增强 | 训练集支持随机水平翻转、垂直翻转和 90/180/270 度旋转 |
| 训练流程 | 使用 CrossEntropyLoss 和 Adam，按验证集 mIoU 保存最优模型 |
| 评估指标 | 提供逐类 IoU 和平均 IoU 计算 |
| 命令行入口 | 自动选择 CUDA 或 CPU，支持训练与权重加载模式 |

## 快速开始

### 环境要求

- Python 3。
- PyTorch 与 TorchVision。
- NumPy、Pillow、tqdm。

仓库没有 `requirements.txt`，可先安装核心依赖：

```bash
python -m pip install torch torchvision numpy pillow tqdm
```

### 准备数据

默认数据目录为 `./dates/vaihingen`，结构如下：

```text
dates/vaihingen/
├── image/          # RGB 图像
│   ├── area1_0_0.jpg
│   └── ...
└── label/          # RGB 标签图
    ├── area1_0_0.png
    └── ...
```

图像和标签会分别按文件名排序后配对，请确保排序后仍一一对应。标签颜色与类别映射如下：

| 类别 | 颜色 | 含义 |
|---|---|---|
| 0 | 白色 | ImSurf |
| 1 | 蓝色 | Building |
| 2 | 青色 | LowVeg |
| 3 | 绿色 | Tree |
| 4 | 黄色 | Car |
| 5 | 红色 | Clutter |

### 训练

```bash
python main.py --mode train --data_dir ./dates/vaihingen --epochs 20 --batch_size 4 --lr 0.001
```

训练开始后，验证集 mIoU 更高的模型会保存为当前目录下的 `best_model.pth`。

### 加载模型

```bash
python main.py --mode eval --data_dir ./dates/vaihingen --model_path best_model.pth
```

当前 `eval` 模式只创建数据集、初始化模型并加载权重，随后输出提示信息；它不会生成分割图，也不会计算测试集指标。

## 命令行参数

| 参数 | 说明 | 默认值 |
|---|---|---|
| `--mode` | 运行模式，可选 `train` 或 `eval` | `train` |
| `--data_dir` | 数据集根目录，下面需包含 `image/` 和 `label/` | `./dates/vaihingen` |
| `--model_path` | `eval` 模式加载的权重路径 | `best_model.pth` |
| `--epochs` | 训练轮数 | `20` |
| `--lr` | Adam 学习率 | `0.001` |
| `--batch_size` | 训练批次大小 | `4` |

设备由程序自动选择：有可用 CUDA 时使用 GPU，否则使用 CPU。当前没有 `--device`、`--weights` 或 `--num-classes` 参数。

## 项目结构

```text
unet-me/
├── main.py          # 命令行入口
├── model.py         # U-Net 模型
├── dataset.py       # Vaihingen 数据集与标签映射
├── train.py         # 训练循环
├── evaluate.py      # mIoU 计算
├── utils.py         # 模型保存与加载
└── README.md
```

## 实现说明

- `UNet` 接收 3 通道输入，输出类别数由构造参数 `n_classes` 决定。
- `main.py` 当前固定使用 `n_classes=6`，`train.py` 计算验证 mIoU 时也固定为 6 类。更改类别数时需要同步修改这些位置和标签映射。
- 训练集和验证集当前都从同一个 `data_dir` 加载，没有自动划分训练集与验证集。
- 图像和标签统一缩放至 256 × 256；标签使用最近邻插值，避免引入新的类别值。
- 标签先由 RGB 颜色映射为整数矩阵，再转换为 PyTorch 的 `long` 类型。

## 许可证

仓库未附带 LICENSE 文件，再分发前请确认授权。
