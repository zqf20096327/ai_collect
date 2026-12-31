<p align="center">
  <a href="https://yyexee.github.io/zidonghua-shentou/"><img src="docs/assets/banner.svg" alt="自动化渗透" width="100%"></a>
</p>

<p align="center"><a href="https://yyexee.github.io/zidonghua-shentou/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# zidonghua-shentou — 开源 AI 自动化渗透测试 Agent

**每个发现都可复现：agents · engine · playbooks · mcp_server · cli · benchmarks**

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![keyword](https://img.shields.io/badge/keyword-zidonghua--shentou-7c3aed?style=flat-square)](https://github.com/yyexee/zidonghua-shentou)

</div>

---

> 关键词：自动化渗透 · zidonghua-shentou

## 简介

zidonghua-shentou 是**开源的 AI 自动化渗透测试工具**：一支由自主 Agent 组成的渗透小队——侦察、验证、利用、报告，每个发现都带可复现证据。仓库含 `agents/`、`engine/`、`playbooks/`、`mcp_server/`、`cli/`、`api/`、`benchmarks/` 与 Docker 一键部署。

## 亮点

- agents/ 多 Agent 协作
- engine/ 执行引擎 + playbooks/ 攻击剧本
- mcp_server + cli + api
- Docker 一键部署 · benchmarks 基准

## 快速开始

```bash
git clone https://github.com/yyexee/zidonghua-shentou
cd zidonghua-shentou
pipx install ptai
docker compose up -d
```

## 目录

| 路径 | 作用 |
|---|---|
| `agents/` | Agent 定义 |
| `engine/` | 执行引擎 |
| `playbooks/` | 攻击剧本 |
| `mcp_server/ · api/ · cli/` | 接口与服务 |
| `benchmarks/ · docs/` | 基准与文档 |

## 常见问题

**自动化渗透 是什么？**

开源的 AI 自动化渗透测试 Agent：侦察 → 验证 → 利用 → 报告，发现可复现。

**怎么起步？**

`pipx install ptai`，或 `docker compose up -d`。


## 许可

MIT，见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
