<p align="center">
  <a href="https://casoukmilert.github.io/strata/"><img src="docs/assets/banner.svg" alt="strata" width="100%"></a>
</p>

<p align="center"><a href="https://casoukmilert.github.io/strata/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# strata · 在自己电脑上跑大模型

**Run powerful AI on your own computer.** — 本地推理引擎 + 桌面端：聊天、写代码、图像，全部跑在自己的机器上；Windows / Linux / Mac 一键安装。

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![keyword](https://img.shields.io/badge/keyword-strata-7c3aed?style=flat-square)](https://github.com/casoukmilert/strata)

</div>

---

## 它是什么

Strata 是**本地 AI 推理引擎 + 桌面应用**：把大模型跑在你的电脑上——聊天、写代码、处理图片，不用云端。

- **本地推理**：GPU / CPU 多后端（`engine/`）
- **一键安装**：Windows / Linux / Mac
- **桌面端 + 终端**：`app/` 与 `terminal/`
- **模型多**：支持多种开源模型与量化
- **工具**：`tools/`（模型、基准、校验）

## 快速开始

```bash
git clone https://github.com/casoukmilert/strata
cd strata

./setup.sh        # 安装（Windows 用 START-HERE.bat）
```

详见仓库内各目录 README 与 `UPDATE.bat` / `setup.sh`。

## 目录

| 路径 | 作用 |
|---|---|
| `engine/` | 推理引擎（C/C++：src / include / metal / sycl / tests） |
| `app/` | 桌面端（host 等） |
| `terminal/` | 终端 UI 与服务 |
| `tools/` | 模型与基准工具 |
| `notices/` | 第三方声明 |

## 常见问题

**strata 是什么？** — 本地 AI 推理引擎 + 桌面端，在自己电脑上跑大模型。

**需要联网吗？** — 推理在本地；下载模型时需要。

**支持哪些系统？** — Windows、Linux、macOS。

## 许可

MIT，见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
