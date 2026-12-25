# Lohnaz Trainer — 多引擎双轨 LoRA 训练控制台

[![Latest Release](https://img.shields.io/github/v/release/abysschaos/lohnaz-trainer?color=blueviolet)](https://github.com/abysschaos/lohnaz-trainer/releases/latest)
[![License: Apache 2.0](https://img.shields.io/github/license/abysschaos/lohnaz-trainer?color=blue)](./LICENSE)
[![Models](https://img.shields.io/badge/Models-MOSS--Image%20%7C%20Anima%202B%20%7C%20Krea%202-green.svg)](#支持生态矩阵)
[![Engines](https://img.shields.io/badge/Engines-KohakuMossTrainer%20%7C%20Fizgig-orange.svg)](#架构概览)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20%7C%20Kaggle%20T4%20x2-lightgrey.svg)](#快速开始-5-分钟上手)

> 面向 **OpenMOSS MOSS-Image (5B)**、**CircleStone Labs Anima (2B)** 与 **Krea 2 (12.9B MMDiT)** 的多引擎、双轨（Windows 本地消费级显卡 + Kaggle 云端单卡/双卡 T4）工业级 LoRA / LoKr 训练控制台。基于 [KohakuBlueleaf/KohakuMossTrainer](https://github.com/KohakuBlueleaf/KohakuMossTrainer) 与 [shootthesound/Fizgig](https://github.com/shootthesound/Fizgig) 构建，提供物理隔离独立环境、可视化断点续传下载、分引擎体检诊断、零黑框原生桌面界面与云端一键遥控。

---

## 目录

- [核心特性与设计理念](#核心特性与设计理念)
- [支持生态矩阵](#支持生态矩阵)
- [架构概览](#架构概览)
- [快速开始 (5 分钟上手)](#快速开始-5-分钟上手)
- [CLI 入口一览](#cli-入口一览)
- [项目目录结构](#项目目录结构)
- [里程碑路线图 (M0–M4)](#里程碑路线图-m0m4)
- [常见问题排查](#常见问题排查)
- [开发、测试与贡献](#开发测试与贡献)
- [致谢与开源许可证](#致谢与开源许可证)

---

## 核心特性与设计理念

- **二维插件化引擎注册表**：以 `(model_family, engine_id)` 解耦管理模型家族与训练引擎，支持在总工作台一键切换 `MOSS-Image / Kohaku`、`Anima / Fizgig`、`Krea 2 / Fizgig`，任务档案与模型槽位自动绑定并防跨模型误覆盖；`Qwen-Image 2.1` 已预留规划槽位。
- **完全物理隔离的独立环境**：每个引擎拥有独立的 `runtime/engines/<engine>/venv` 隔离环境，绝不污染用户原有的 ComfyUI 或秋叶整合包；支持在界面一键部署、自动按 `nvidia-smi` 匹配 CUDA wheel（`cu130` / `cu128` / `cu126` / `xpu`）并支持可选一键补装系统级 MSVC / Windows 11 SDK / CUDA Toolkit。
- **全链路可视化进度条与 HTTP Range `.part` 断点续传**：Python wheel、底层引擎归档、底模权重、Anima 分词器辅助文件及 Kaggle 成品拉回均接入非模态外部进度条与 `.part` 断点续传，支持取消、后台隐藏与失败镜像回退。
- **分引擎显存护盾与防呆体检**：
  - **MOSS-Image (Kohaku)**：支持 `auto / 6g / 8g / 12g / 16g / 24g` 显存档位、Token Packing、`train.jsonl + mix`、`EDM2 Power EMA` 与双卡 T4 DDP。
  - **Anima 2B (Fizgig)**：内置幂等 `anima/driver.py` 分词器兜底补丁、自动断点拉取 5 个 Diffusers 分词器辅助文件、双卡 Training Share 协同训练与空格分词 tag 体检。
  - **Krea 2 12.9B (Fizgig)**：强制拦截不兼容的 `int8_convrot` 文本编码器，按显存自动下发护盾（8GB 档禁用无法 block-swap 的 NF4，改为 `int8 + blocks_to_swap=-1 + compile_mode=off + adamw8bit`），并提供自然语言长句、否定词与标签堆砌体检。
- **四模云端遥控与双通道抗断链**：本地 GUI 直接对接 Kaggle 私有集、Hugging Face 私有仓库、Cloudflare R2 预签名直链与 5 站临时外链（已过滤 `x0.at`），支持 `--no-run` 交互式 Notebook 直推、`/tmp` 冷热存储分离（Krea 2 紧缺磁盘自动释放 TE/VAE 后再拉取 25.9 GB DiT）、超时自动存盘保护与按需过滤拉回纯净 `-comfy.safetensors`。
- **全链路脱敏日志与排障导出**：内置 UTF-8 自动轮转日志（`logs/app.log`、`logs/errors.log`、`logs/crash_reports/`）、全局异常捕获、脱敏隐私清洗与一键导出排障日志包（`.zip`）。
- **深浅双色护眼 UI 原地瞬时切换**：顶栏分段开关支持一键零销毁原地切换 **🌙 暗色（Catppuccin Mocha）** 与 **☀️ 浅色（低眩光护眼纸感主题）**，同步联动 Windows 10/11 原生 DWM 标题栏亮暗色并自动记忆至 `local_config.json`，切换过程零闪卡、完整保留当前页签、滚动位置、Loss 曲线、控制台日志与训练态。

---

## 支持生态矩阵

| 模型家族 | 训练引擎 | 支持算法 | 多卡机制 | 推荐本地显存 | 云端 Kaggle |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MOSS-Image (5B)** | KohakuMossTrainer | LoRA / DoRA / LoHa / LoKr / OFT / T-LoRA | `torchrun` DDP | 6GB ~ 24GB+ | 单卡 / 双卡 T4 DDP |
| **Anima (2B)** | Fizgig | LoRA / LoKr | Training Share | 8GB ~ 24GB+ | 单卡 / 双卡 T4 Share |
| **Krea 2 (12.9B)** | Fizgig | LoRA / LoKr | Training Share | 8GB (INT8+Swap) ~ 24GB+ | 单卡 / 双卡 T4 Share |
| **Qwen-Image 2.1** | 规划中 | 规划中 | 规划中 | — | — |

---

## 架构概览

```mermaid
flowchart TB
    GUI["Lohnaz_Trainer.exe / gui_local.py<br/>(6-Tab 桌面控制台 + 总工作台)"] --> REG["core/engines<br/>二维引擎注册表 (family, engine)"]
    CLI["CLI 入口<br/>(train_local.py / train_fizgig_local.py)"] --> REG

    REG --> K["KohakuMossAdapter<br/>(MOSS-Image 5B)"]
    REG --> FA["FizgigAnimaAdapter<br/>(Anima 2B)"]
    REG --> FK["FizgigKrea2Adapter<br/>(Krea 2 12.9B)"]

    K --> KL["train_local.py<br/>(本地 DDP / 单卡)"]
    K --> KC["train_moss.py<br/>(Kaggle 单文件云端)"]
    FA --> FL["train_fizgig_local.py<br/>(本地单卡 / Training Share)"]
    FK --> FL
    FA --> FC["train_fizgig_cloud.py<br/>(Kaggle 单文件云端)"]
    FK --> FC

    KL --> RT1["runtime/engines/kohaku/venv"]
    FL --> RT2["runtime/engines/fizgig/venv"]
    KC --> KB["core/kaggle_bridge.py<br/>(4 源图集 + 成品按需拉回)"]
    FC --> KB
    GUI --> WC["core/wheel_cache.py<br/>(HTTP Range .part 断点续传)"]
```

---

## 快速开始 (5 分钟上手)

> **路径要求**：Windows 下请将项目放置在纯英文且无空格的目录（例如 `D:\lohnaz_trainer\`），避免 Triton / PyTorch C++ 算子路径编码报错。

### 1. 环境准备与启动

1. 从 [GitHub Releases](https://github.com/abysschaos/lohnaz-trainer/releases/latest) 下载 `Lohnaz_Trainer_v2.0.0_Windows.zip` 并解压，对照 `SHA256SUMS.txt` 核验完整性。
2. 双击 **`Lohnaz_Trainer.exe`**（或兼容副本 `MOSS_LoRA_Trainer.exe` / `launch_ui.vbs`）无黑框启动图形控制台。
3. 在 **Tab 1（总工作台）**：
   - 选择目标模型与引擎（`moss / kohaku`、`anima / fizgig` 或 `krea2 / fizgig`）；
   - 点击 **【⬇️ 从仓库安装/同步引擎】** 拉取对应源码并自动注入兼容补丁；
   - 点击 **【⚡ 一键安装独立环境】** 构建物理隔离 venv（可选勾选补装 MSVC / Windows SDK / CUDA Toolkit）；
   - 扫描本地 ComfyUI 模型目录或点击 **【⬇️ 拉取缺失底模】** 断点下载所需权重；
   - 放置图集并点 **【🩺 一键体检图集】**，选择推荐预设后即可启动本地训练或前往 **Tab 5（云端遥控）** 推送 Kaggle。

### 2. 自行编译启动器与打包

```powershell
# 仅编译原生启动器（生成 Lohnaz_Trainer.exe 与兼容副本 MOSS_LoRA_Trainer.exe）
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\build_exe.ps1 -EmitChecksum

# 一键构建纯净便携发行包 Lohnaz_Trainer_v<VER>_Windows.zip
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\package_release.ps1
```

---

## CLI 入口一览

| 脚本 | 职责 | 常用预检命令 |
| :--- | :--- | :--- |
| `train_local.py` | Kohaku (MOSS-Image) 本地单卡 / DDP 编排器 | `python train_local.py --version` |
| `train_moss.py` | Kohaku (MOSS-Image) Kaggle 单文件云端脚本 | `python train_moss.py --dry_config_check` |
| `train_fizgig_local.py` | Fizgig (Anima / Krea 2) 本地单卡 / 双卡 Training Share 编排器 | `python train_fizgig_local.py --version` / `--dry_config_check --simulate_vram_gb 8 --family krea2` |
| `train_fizgig_cloud.py` | Fizgig (Anima / Krea 2) Kaggle 单文件云端脚本（纯标准库顶层导入） | `python train_fizgig_cloud.py --version` / `--dry_config_check --family anima` |

---

## 项目目录结构

```text
kaggle_moss_lora_pipeline/
├── gui_local.py                # 桌面控制台启动入口
├── train_local.py              # Kohaku 本地训练编排器
├── train_moss.py               # Kohaku Kaggle 单文件云端脚本
├── train_fizgig_local.py       # Fizgig 本地单卡 / Training Share 编排器
├── train_fizgig_cloud.py       # Fizgig Kaggle 单文件云端脚本
├── core/                       # 核心业务层（无 GUI 依赖）
│   ├── engines/                # 二维 (family, engine) 注册表与适配器
│   ├── config_store.py         # 配置读写、版本单一信源、路径探测
│   ├── env_manager.py          # 独立隔离 venv 部署、GPU 与系统工具链探测
│   ├── wheel_cache.py          # PEP 503 / PyPI 解析与 HTTP Range .part 续传
│   ├── model_downloader.py     # HF / 镜像底模断点续传下载器
│   ├── updater.py              # 应用与引擎无损更新、本地补丁触发
│   ├── kaggle_bridge.py        # 双引擎云端载荷注入、四源图集与按需拉回
│   └── diagnostics_logger.py   # 轮转日志、脱敏清洗与排障包导出
├── ui/                         # Tkinter 深色 6-Tab 控制台与控制器
│   ├── app.py                  # 主窗口编排
│   ├── controllers/            # engine / profile / update 控制器
│   └── tab_*.py                # 总工作台 / 训练 / 数据 / 底模 / 云端 / 档案
├── launcher/                   # 原生 C# 零黑框启动器源码
├── scripts/                    # build_exe.ps1 / package_release.ps1 等工具脚本
├── tests/                      # 全量回归单元测试（含 UI 符号与版本门禁）
├── models/                     # 本地底模与 Anima 分词器辅助目录（已 gitignore）
├── runtime/                    # 各引擎物理隔离 Python 环境（已 gitignore）
├── logs/                       # 脱敏运行与崩溃日志（已 gitignore）
└── VERSION                     # 全局单一版本信源
```

---

## 里程碑路线图 (M0–M4)

- **M0（已完成）**：重命名为 **Lohnaz Trainer**，搭建 `(model_family, engine_id)` 二维插件注册表与 6-Tab 总工作台骨架，预留 `qwen21` 规划槽位。
- **M1（已完成）**：落地 `runtime/engines/<engine>/venv` 物理隔离环境、一键仓库拉取、全下载链路 `.part` 断点续传与外部可视化进度条、脱敏日志与诊断导出。
- **M2（已完成）**：打通 Fizgig `Anima (2B)` 本地单卡与双卡 Training Share 闭环，修复上游 `FIZGIG_ANIMA_HELPER_DIR` `KeyError` 并支持分词器自动续传。
- **M3（已完成）**：打通 Fizgig `Krea 2 (12.9B)` 本地闭环（`int8_convrot` 拦截、8G/12G/16G 分档显存护盾、自然语言图集体检与 8G/LoKr 预设）。
- **M4（已完成）**：新增单文件自包含 `train_fizgig_cloud.py` 与 `core/kaggle_bridge.py` 双引擎路由，打通 Kaggle 双卡 T4 / 单卡云端闭环。

---

## 常见问题排查

- **Anima 训练报 `KeyError: 'FIZGIG_ANIMA_HELPER_DIR'`**：在【底模与框架】点击手动补丁或重新拉取 Fizgig 引擎，系统会自动注入幂等补丁并在开炼前自动续传 5 个分词器文件至 `models/helpers/anima_diffusers/`。
- **8GB 显卡运行 Krea 2 提示 OOM**：请选用 **Krea 2 8G 极限换出 (INT8+Swap)** 预设（`nf4` 无法 block-swap，编排器会在 <=10.5 GB 下自动切换为 `int8 + blocks_to_swap=-1 + compile_mode=off + adamw8bit`）。
- **Hardware Doctor 提示缺失 MSVC / Windows SDK / CUDA Toolkit**：仅跑 Kaggle 云端或本地基础 Eager 模式可忽略；如需本地开启 Triton / `torch.compile` / TileLang 加速，可在诊断弹窗或安装独立环境弹窗勾选一键提权补装。
- **界面报错或下载失败需要反馈**：在总工作台点击 **【📦 导出排障日志包 (.zip)】**，压缩包已自动脱敏剔除 HF Token、API Key 与预签名签名参数。

---

## 开发、测试与贡献

```powershell
# 运行全量单元测试
python -m unittest discover -s tests -v

# 验证全部 CLI 入口与预检契约
python train_local.py --version
python train_fizgig_local.py --version
python train_fizgig_cloud.py --version
python train_moss.py --dry_config_check
python train_fizgig_cloud.py --dry_config_check --family anima
python train_fizgig_cloud.py --dry_config_check --family krea2
```

欢迎提交 Issue 或 Pull Request，变更请遵循 [Conventional Commits](https://www.conventionalcommits.org/) 并同步维护 [CHANGELOG.md](./CHANGELOG.md)。

---

## 致谢与开源许可证

本项目基于 [Apache License 2.0](./LICENSE) 开源。核心训练与模型生态致谢以下上游项目：

- [KohakuBlueleaf/KohakuMossTrainer](https://github.com/KohakuBlueleaf/KohakuMossTrainer) — MOSS-Image 训练引擎
- [shootthesound/Fizgig](https://github.com/shootthesound/Fizgig) — Anima 与 Krea 2 多家族训练引擎
- [OpenMOSS MOSS-Image](https://huggingface.co/KBlueLeaf/MOSS-Image-heal) / [CircleStone Labs Anima](https://huggingface.co/circlestone-labs/Anima) / [Comfy-Org Krea 2](https://huggingface.co/Comfy-Org/Krea-2)
