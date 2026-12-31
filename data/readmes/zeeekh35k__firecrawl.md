<p align="center">
  <a href="https://zeeekh35k.github.io/firecrawl/"><img src="docs/assets/banner.svg" alt="firecrawl" width="100%"></a>
</p>

<p align="center"><a href="https://zeeekh35k.github.io/firecrawl/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# firecrawl · 给 AI Agent 用的网页数据基础设施

**Knowledge infrastructure for AI agents** — 把任意网页变成 LLM 能吃的内容：`scrape` / `crawl` / `map` / `search` / `extract` / `batch`，自托管 Docker 一键起，带 JS SDK / Python SDK / CLI。

[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue.svg)](LICENSE)
[![Self-host](https://img.shields.io/badge/self--host-docker-2496ED)](SELF_HOST.md)
[![keyword](https://img.shields.io/badge/keyword-firecrawl-7c3aed?style=flat-square)](https://github.com/zeeekh35k/firecrawl)

</div>

---

## 它是什么

Firecrawl 是**给 AI Agent 用的网页数据基础设施**：把任何 URL / 站点抓成干净 Markdown / JSON，供 LLM 与 RAG 使用。

- **scrape**：单页 → Markdown / HTML / JSON
- **crawl**：整站按规则爬（深度、路径、限流）
- **map**：快速拿到一个站点的 URL 列表
- **search**：搜索 + 抓取结果
- **extract**：按 schema 结构化抽取
- **batch**：批量任务
- **多 SDK**：Python / JS / CLI
- **自托管**：`docker compose` 起 Postgres + Redis + Playwright service + API

## 快速开始

```bash
git clone https://github.com/zeeekh35k/firecrawl
cd firecrawl

cp .env.example .env 2>/dev/null || true
docker compose up -d --build
```

或看 [SELF_HOST.md](SELF_HOST.md)（自托管详解）。SDK 在 `apps/` 下（js / python）。

```bash
# Python SDK 示例
pip install firecrawl-py
from firecrawl import Firecrawl
fc = Firecrawl(api_key="...")
res = fc.scrape("https://example.com")
```

## 目录

| 路径 | 作用 |
|---|---|
| `apps/` | 核心服务：api / api-python / js-sdk / playwright-service / nuq-postgres |
| `examples/` | 使用示例 |
| `skills/` | agent skills |
| `firecrawl-cli/` · `firecrawl-cli-skills/` | CLI 与 skills |
| `img/` | 图片 |

## 常见问题

**firecrawl 是什么？** — 把网页变成 LLM 可用数据的基础设施（scrape / crawl / map / search / extract）。

**能自托管吗？** — 能，`docker compose up` 或见 `SELF_HOST.md`。

**支持哪些语言 SDK？** — Python、JS/TS、CLI。

## 许可

AGPL-3.0，见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
