<p align="center">
  <a href="https://binkljinokef.github.io/strix/"><img src="docs/assets/banner.svg" alt="strix" width="100%"></a>
</p>

<p align="center"><a href="https://binkljinokef.github.io/strix/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# strix · AI 渗透测试工具（自主 AI 黑客）

**Open-source AI pentesting tool** — 自主 AI Agent 团队替你的应用找漏洞并给出修复；支持本地代码、GitHub 仓库、线上站点、OpenAPI/Postman 集合。

[![License: Apache 2.0](https://img.shields.io/badge/license-Apache_2.0-blue.svg)](LICENSE)
[![PyPI: strix-agent](https://img.shields.io/badge/pypi-strix--agent-orange)](pyproject.toml)
[![keyword](https://img.shields.io/badge/keyword-strix-7c3aed?style=flat-square)](https://github.com/binkljinokef/strix)

</div>

---

## 它是什么

Strix 是**自主 AI 渗透测试**：一个规划 Agent 带着一群 worker Agent 真正跑工具（扫描、探测、验证），
每条发现都要有 PoC 证据；带 `strix view` 实时面板，看发现、Agent 地图与历史运行。

- **自主 AI 黑客**：规划 + 执行 + 验证，多 Agent 协作
- **多目标**：本地目录 / GitHub 仓库 / URL / OpenAPI·Swagger / Postman 集合
- **验证到 PoC**：每个漏洞附可复现的 PoC 与修复建议
- **实时面板**：`strix view` 看 findings、Agent 地图、历史 run
- **本地运行**：Docker 沙箱 + 你自己的 LLM key

## 快速开始

前置：Docker（运行中）+ 任一 LLM provider 的 API key。

```bash
git clone https://github.com/binkljinokef/strix
cd strix

# 安装（任选其一）
uv sync
# 或 python -m pip install -e .

# 配置模型
export STRIX_LLM="openrouter/z-ai/glm-5.3"
export LLM_API_KEY="your-api-key"

# 开始评估
strix --target ./app-directory
strix --target https://your-app.com
strix --target https://github.com/org/repo
```

扫描结果保存在 `strix_runs/<run-name>`；`strix view` 打开面板。

## 目录

| 路径 | 作用 |
|---|---|
| `strix/` | 核心 Agent 框架（规划 / worker / 工具） |
| `skills/` | 内置技能（pentest / fix / CI 扫描） |
| `containers/` | Docker 沙箱镜像 |
| `benchmarks/` | 基准评测 |
| `docs/` · `scripts/` | 文档与脚本 |

## 常见问题

**strix 是什么？** — 开源 AI 渗透测试工具：自主 AI Agent 帮你找并修应用漏洞。

**需要什么？** — 运行中的 Docker，以及任意支持的 LLM API key。

**能扫什么？** — 本地代码、GitHub 仓库、URL、OpenAPI 文件、Postman 集合。

## 许可

Apache-2.0，见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
