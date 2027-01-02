<p align="center">
  <a href="https://yyexee.github.io/zidonghua-shentou/"><img src="docs/assets/banner.svg" alt="自动化渗透" width="100%"></a>
</p>

<p align="center"><a href="https://yyexee.github.io/zidonghua-shentou/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# zidonghua-shentou — 开源 AI 自动化渗透测试 Agent

**每个发现都可复现：agents · engine · playbooks · mcp_server · cli · benchmarks**

[![version-1.7.0](https://img.shields.io/badge/version-1.7.0-2ea44f?style=flat-square)](https://github.com/yyexee/zidonghua-shentou/releases) [![license-MIT](https://img.shields.io/badge/license-MIT-orange?style=flat-square)](LICENSE)
[![Telegram-DHSpojia](https://img.shields.io/badge/Telegram-DHSpojia-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/DHSpojia) [![Discord-yyexee](https://img.shields.io/badge/Discord-yyexee-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.com) [![docs-online](https://img.shields.io/badge/docs-online-0969da?style=flat-square)](https://yyexee.github.io/zidonghua-shentou/) [![%E2%AC%87%20%E4%B8%8B%E8%BD%BD-Releases](https://img.shields.io/badge/%E2%AC%87%20%E4%B8%8B%E8%BD%BD-Releases-22c55e?style=flat-square)](https://github.com/yyexee/zidonghua-shentou/releases/latest) [![keyword-zidonghua--shentou](https://img.shields.io/badge/keyword-zidonghua--shentou-7c3aed?style=flat-square)](https://github.com/yyexee/zidonghua-shentou)

</div>

---

> 关键词：自动化渗透 · zidonghua-shentou

## 简介

开源 AI 渗透测试框架与 MCP Server：AI 负责找可疑点，但一个发现只有在「模型之外的代码」验证通过后，才被标为 VERIFIED——产出是能复现的证据而不是猜测。框架提供 agents/（分工）、engine/（执行引擎）、playbooks/（剧本）、mcp_server/、api/、cli/ 三种入口，带 benchmarks/ 基准、Dockerfile / docker-compose.yml 与 CI 集成 action.yml。

## 核心能力

- 发现分级：只有被代码验证过的才算 VERIFIED
- 多 Agent 分工 + playbook 驱动
- 三入口：MCP Server / REST API / CLI
- Docker / docker-compose 一键起
- CI/CD 集成：action.yml
- benchmarks/ 基准可量化

## 文件介绍

| 文件 / 目录 | 说明 |
|---|---|
| `AGENTS.md` | 协作说明 |
| `CHANGELOG.md` | 更新日志 |
| `Dockerfile` | 镜像构建 |
| `SECURITY.md` | 安全说明 |
| `action.yml` | GitHub Action 定义 |
| `agents` | Agent 定义 |
| `api` | REST API |
| `assets` | 素材 |
| `benchmarks` | 基准 |
| `cli` | 命令行入口 |
| `config` | 配置 |
| `docker-compose.yml` | 容器编排 |
| `docs` | 文档 |
| `engine` | 执行引擎 |
| `mcp_server` | MCP Server |
| `playbooks` | 剧本 |
| `ptai-demo-capsule.json` | 演示用 capsule |
| `pyproject.toml` | Python 项目配置 |
| `scripts` | 脚本 |
| `tests` | 测试 |
| `tools` | 工具 |
| `uv.lock` | 依赖锁 |

## 快速开始

```bash
git clone https://github.com/yyexee/zidonghua-shentou
cd zidonghua-shentou
pipx install ptai
docker compose up -d
```

## 常见问题

**自动化渗透 是什么？**

开源的 AI 自动化渗透测试 Agent：侦察 → 验证 → 利用 → 报告，发现可复现。

**怎么起步？**

`pipx install ptai`，或 `docker compose up -d`。

## 许可

MIT（见 LICENSE），详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
