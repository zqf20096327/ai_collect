# MiniMax H3 本地部署方案（RTX 5060 / 8GB 显存量化版）

在 RTX 5060 Laptop（8 GB 显存、16 GB 内存）上用 ComfyUI 运行量化版 MiniMax H3。仓库保留了 Windows 实验记录、5 个权重文件的固定版本和校验值、启动脚本及两种工作流。模型需另行下载。

**English** — Windows setup notes for running quantized MiniMax H3 in ComfyUI on an 8 GB laptop GPU. The download script resumes partial transfers and checks each file against a pinned SHA-256 digest. Timing figures describe one hardware configuration.

## 快速开始

1. 按[部署方案](docs/部署方案.md)第 1 至 5 节准备 Python 3.12、ComfyUI 和 GPU 环境。示例根目录是 `F:\ComfyUI`，其中应有 `app/main.py` 和 `venv/Scripts/python.exe`。
2. 先阅读[模型许可](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE)，至少为 5 个权重文件预留 40.3 GB，另留出依赖和输出空间。在仓库根目录打开 Git Bash，按实际安装路径运行下列命令。

```bash
bash scripts/download_weights.sh "/f/ComfyUI/app/models"
# 以后可单独检查已有文件，无需访问网络
bash scripts/verify_weights.sh "/f/ComfyUI/app/models"
```

3. 从命令提示符运行 `scripts\启动_H3.bat "F:\ComfyUI"`。看到服务地址后打开 <http://127.0.0.1:8188>。
4. 在仓库根目录运行 `python scripts/submit_test.py` 提交一次本机生成任务。默认 API 示例为 864 × 480、4 步、73 帧、24 fps，约 3 秒。图形界面模板需调整两个模型文件名，详见[第 8 节](docs/部署方案.md#8-出片验证api-自动化)。

**校验和恢复**　下载脚本先写入 `.part`，校验通过才改名。短文件可以续传，已有成品会先校验。发现内容不符时保留现场，请先移走问题文件再重试。[清单](scripts/weights.txt)记录上游版本、文件长度和 SHA-256，来源为对应版本的 Hugging Face LFS 元数据。

## 为什么不用整合包

社区 150GB 整合包最低要求 **12GB 显存**，8GB 卡不可用。本方案走官方 ComfyUI（v0.30+ 内置 H3 支持）+ 社区量化权重，记录的是本机跑通的组合。

## 本机选型记录

| 版本 | 磁盘 | 显存需求 | 8GB 卡 |
|---|---|---|---|
| 官方 BF16 完整版 | 123GB | 80GB / 多卡 | 不可行 |
| 剪枝 INT8 | 21GB | ~20GB | 不可行 |
| **剪枝 INT4 ConvRot（本方案）** | 16.8GB | 8GB + 内存 offload | ✅ |
| 文本编码器 NVFP4 AWQ | 15.7GB | 同载 | ✅ |

## 文件与测试

| 入口 | 用途 |
| --- | --- |
| [部署方案](docs/部署方案.md) | 硬件、安装、工作流与故障排查 |
| [下载](scripts/download_weights.sh) · [离线校验](scripts/verify_weights.sh) | 共享 [Bash 函数](scripts/weights.sh) 和 [文件清单](scripts/weights.txt) |
| [Windows 启动器](scripts/启动_H3.bat) | 从指定安装目录启动 ComfyUI |
| [API 示例](workflows/h3_t2v_8g_api.json) · [提交脚本](scripts/submit_test.py) | 提交本机任务并轮询状态 |
| [图形界面模板](workflows/) | 文生视频与参考视频模板 |

在 Python 3.10+、Bash、curl、GNU stat 和 sha256sum 可用的环境运行 `python tests/test_weights.py`。测试使用本机临时 HTTP 服务和小文件，不下载模型，不需要 GPU。在 Windows 中，可用 `BASH_EXE` 指向 Git Bash 的 `bash.exe`。

## 原机实测数据（2026-08-30）

以下为 Windows 11、i7-13645HX、ComfyUI 0.34.0 和 torch 2.9.1+cu128 上的历史记录。5 秒样例与当前 API 默认参数不同。

- 服务启动：~105 秒（冷）/ ~10 秒（温）
- 模型加载：1-2 分钟（33B 参数 + 内存 offload）
- 采样：~60 秒/步（864×480 / 4 步 = 约 4 分钟）
- 全程：5 秒片约 6 分钟；640×352 约减半；15 秒/768p 会爆显存，勿试
- 输出：MP4 带原生音频（H3 是音视频联合生成）

## 致谢与版权

- 模型：MiniMax（[MiniMax-AI/MiniMax-H3](https://github.com/MiniMax-AI/MiniMax-H3)），[MiniMax H3 Community License](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE)（使用前请核对地域、用途与商业授权条款）
- 量化权重：[rockerBOO/minimax-h3-nvfp4-convrot](https://hf-mirror.com/rockerBOO/minimax-h3-nvfp4-convrot)、[Comfy-Org/MiniMax-H3](https://hf-mirror.com/Comfy-Org/MiniMax-H3)
- 官方工作流模板：[Comfy-Org/workflow_templates](https://github.com/Comfy-Org/workflow_templates)
- 本仓库代码与文档：MIT License（含脚本、修正版工作流、部署方案文档）
