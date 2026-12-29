<div align="center">

# AlphaForge-Agent

**An A-share quantitative research agent where validated factors directly drive live stock picks.**<br/>
**一个能让研究因子真正参与选股的 A 股量化 Agent。**

Backtest a factor, preview its exact before/after impact on stock scores & Top-K rankings, promote to the versioned active pool, and roll back in 1 click.<br/>
回测新因子，预览它对个股评分与 Top-K 排名的精确变化，确认后再版本化上线，随时一键回滚。

<p>
  <a href="https://github.com/Zsolver1/AlphaForge-Agent/actions/workflows/ci.yml"><img src="https://github.com/Zsolver1/AlphaForge-Agent/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://www.python.org/downloads/"><img src="https://img.shields.io/badge/Python-3.9%2B-2563EB?style=flat" alt="Python 3.9+"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-059669?style=flat" alt="MIT License"></a>
  <a href="src/alphaforge/harness/mcp_server.py"><img src="https://img.shields.io/badge/MCP-FastMCP-6366F1?style=flat" alt="FastMCP"></a>
</p>

<p>
  <b>Bilingual (EN / 中文)</b> · <a href="README_EN.md">English</a> · <a href="README_CN.md">简体中文</a>
  &nbsp;|&nbsp;
  <a href="#quickstart--5-秒快速开始">Quickstart</a> ·
  <a href="#factor-research-closed-loop--因子研究闭环">Closed Loop</a> ·
  <a href="#comparison--定位对比">Comparison</a> ·
  <a href="#cli--fastmcp">CLI &amp; MCP</a> ·
  <a href="#benchmarks--verification--实测与验证">Benchmarks</a> ·
  <a href="#documentation--文档导航">Docs</a>
</p>

<img src="docs/assets/hero.gif" alt="AlphaForge-Agent product tour: 3-column workspace, counterfactual diagnosis, and factor impact preview" width="100%" />

</div>

---

## Why AlphaForge-Agent · 核心差异

- **Closed-Loop Factor Governance · 研究因子真正驱动线上选股**<br/>
  Zero-`eval` anti-lookahead AST checks, realistic A-share backtesting (T+1, board-aware limit-up/down blocking, asymmetric fees), and a `0.70` correlation wall — followed by an exact **Before / After ranking impact preview**, versioned admission, and 1-click rollback.<br/>
  无 `eval` AST 防前视校验、A 股实盘约束回测（T+1 / 涨跌停拦截 / 双边手续费）与 `0.70` 相关性墙去重，先输出同源一致的入池前排名影响预览，确认后再版本化上线，随时一键回滚。
- **Grounded Evidence & Live Counterfactuals · 有据可查，支持现场反事实重算**<br/>
  Causally truncated to `<= as_of_date` end-to-end; 6-item quantitative discipline checklist, CGIR controllable upgrade picks, live counterfactuals (*Why #1? / Why not X? / What if low-vol?*), and deterministic `{{E#}}` number hydration.<br/>
  全链路按 `<= as_of_date` 因果截断；内置 6 项交易纪律、CGIR 同类补短板选股与反事实现场重算，数字均由确定性引擎算出并通过 `{{E#}}` 回填。
- **Zero API Lock-In & 5s Offline Demo · 零 API 锁定，5 秒离线试跑**<br/>
  Full stock audit, smart picks, backtesting, pool rollback, and daily digests work without any LLM key; optionally connect local Qwen/Ollama, OpenAI-compatible APIs (with safe `/v1/responses` fallback), or FastMCP.<br/>
  不配大模型密钥即可体验全部核心功能；需要对话追问时可接本地 Qwen/Ollama、OpenAI 兼容接口（兼容 `/v1/responses` 安全回退）及 FastMCP。

---

## Quickstart · 5 秒快速开始

Launch the complete 3-column Web App in 5 seconds with built-in calibrated synthetic data (no API key or external download needed) / 仅需 `ui` 依赖即可零配置 5 秒跑通完整工作台：

```bash
git clone https://github.com/Zsolver1/AlphaForge-Agent.git
cd AlphaForge-Agent
pip install -e ".[ui]"

# Generate the fixed-seed synthetic demo bundle & launch Web UI (http://127.0.0.1:8000)
alphaforge demo --launch-ui --port 8000
```

For real A-share fetching (`baostock` / `akshare`), LLM `/v1/responses` setup, SSRF-safe webhooks, and Bearer auth, see [Configuration Guide / 安装与配置指南](docs/CONFIGURATION.md).

---

## Factor Research Closed Loop · 因子研究闭环

AlphaForge-Agent unifies factor research and live stock selection through a versioned **`FactorRegistry`** / 通过版本化 **`FactorRegistry`** 将因子研究验证与线上选股统一到同一份活跃池快照：

<img src="docs/assets/factor-loop.svg" alt="Factor Research to Live Selection Closed Loop" width="100%" />

1. **Exact Preview-to-Admit Parity · 预览即上线结果**：`POST /api/v1/factors/preview-impact` shares the exact deterministic weights & recommender as production picks — previewed `After` Top-K matches live picks identically upon admission.
2. **Unified Gate & Optimistic Locking · 统一门控与乐观锁**：Both admission and `PATCH` re-activation enforce AST validation, coverage (≥ 75%), and `max(|corr|) < 0.70`, with `expected_revision` (`HTTP 409`) preventing stale overwrites.
3. **Immutable Snapshots & 1-Click Rollback · 随时安全回滚**：Every mutation writes an immutable `pool_revisions` snapshot so you can revert to any prior revision and restore previous rankings instantly.

<img src="docs/assets/impact-preview.png" alt="Before vs After Factor Impact Preview and Active Pool Rollback" width="100%" />

---

## Comparison · 定位对比

| Project / 项目 | Causal / Anti-Lookahead | Backtest & Dedup | Pre-Admission Ranking Preview | Versioned Pool & Rollback | Web UI | MCP |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **AlphaForge-Agent** | `<= as_of_date` + AST | T+1 / Limits + `0.70` wall | **Yes (exact parity)** | **Yes (1-click)** | 3-col SPA | FastMCP |
| `daily_stock_analysis` | Live quotes & news | — | — | — | Digest / Web | — |
| `Qlib` | Quant data pipeline | Full factor/ML framework | — | — | — | — |
| `RD-Agent` | Automated R&D pipeline | Automated factor/model loop | — | — | Experiment UI | — |
| Generic LLM Stock Bots | Prompt / external search | — | — | — | Chat UI | Partial |

<sub>Based on public project scope; capabilities outside a project's focus are marked <code>—</code>. / 基于公开定位整理，非项目聚焦项标为 <code>—</code>。</sub>

---

## CLI & FastMCP

```bash
# 1) Grounded stock audit truncated to a trading date / 个股量化体检
alphaforge score 600519.SH --as-of latest

# 2) Controllable CGIR upgrade picks & daily Markdown digest / 同类升级推荐与盘后日报
alphaforge recommend --style defensive_value --anchor 000001.SZ --improve-dim volatility
alphaforge digest --style defensive_value --as-of latest

# 3) Expose all deterministic quant tools via FastMCP / 启动 FastMCP 工具服务
pip install -e ".[mcp]" && python -m alphaforge.harness.mcp_server
```

<details>
<summary>Sample real output / 查看 <code>alphaforge score 600519.SH --as-of latest</code> 真实输出节选</summary>

```json
{
  "ts_code": "600519.SH",
  "name": "贵州茅台",
  "as_of_date": "20261225",
  "close_price": 1531.49,
  "score": 56.2,
  "score_band": [44.2, 68.2],
  "industry_rank": "1/4",
  "n_factors_active": 6,
  "top_positive": [
    {"name": "5日缩量短线反转", "percentile": 72.5, "signed_points": 4.17},
    {"name": "10日量价背离", "percentile": 67.7, "signed_points": 3.27}
  ],
  "top_negative": [
    {"name": "股息率防御", "percentile": 25.6, "signed_points": -3.16}
  ]
}
```

</details>

---

## Benchmarks & Verification · 实测与验证

Out-of-sample (OOS) evaluation on 2 years of active A-share equities (500 liquid stocks, strict temporal split) against `Direct-RAG`, `ReAct`, `Reflexion`, `AlphaAgent`, and `RD-Agent(Q)` (full 5 tables, charts, provenance & reproduction commands in [docs/BENCHMARKS.md](docs/BENCHMARKS.md)):

| Benchmark / 评测维度 | Headline Result / 核心结果 | Reference Comparison / 参照对比 |
| :--- | :---: | :--- |
| Crowded 6-Factor Mining (`CrowdedPool-OOS-10`) | Net Sharpe **`2.39`** · Pass **`100%`** | MDD `2.8%` (vs. `Offline-SFT` `0%` pass / `7.5%` MDD) |
| Multi-Hop Audit & Redlines (`HardAgent-OOS-18`) | `FActScore-F1` **`91.2%`** · Violations **`0.0%`** | `pass@1` `88.9%` (vs. `ReAct 0%` / `Reflexion 16.7%`) |
| 6-Ch CGIR + MMR Diversity (32 cuts) | Pairwise Corr **`-58.7%`** (`0.356 → 0.147`) | Full-market `NDCG@5 +18.6%`, target dim `+30.8%` |
| 20% Memory Poisoning Recovery | Poison Reuse **`0.0%`** · Unseen Style **`90.0%`** | `3/3` blocked pre-admission (vs. `Reflexion` unrecovered) |

- **Automated Regression Suite · 自动化回归测试**：CI runs `ruff` and `pytest` (**32 passing tests**) covering future-perturbation invariance, Preview → Admit → Rollback parity, `HTTP 409` optimistic locking, SSRF/CORS/Bearer auth, DeepSeek family quotas, compact `mmap` storage, and `/v1/responses` fallback counts.

---

## Documentation · 文档导航

| Document | Description / 内容说明 |
| :--- | :--- |
| [English README](README_EN.md) · [简体中文版](README_CN.md) | Dedicated single-language homepages / 纯英文与纯中文完整主页 |
| [Architecture / 系统架构](docs/ARCHITECTURE.md) | 4-tier architecture diagram, `FactorRegistry` dataflow & directory tree |
| [Benchmarks / 实测基准](docs/BENCHMARKS.md) | Full 5 OOS benchmark tables, audit dashboards, provenance & CLI reproduction |
| [Configuration / 安装与配置](docs/CONFIGURATION.md) · [Family Deploy / 父母手机版](docs/DEPLOY_FAMILY.md) | Optional extras, local A-share fetch, DeepSeek quota accounts, `/family` mobile UI & Docker deploy |
| [Roadmap](ROADMAP.md) · [Changelog](CHANGELOG.md) | Completed Phase 1/2 milestones, version history & upcoming work |
| [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) | Dev workflow, anti-lookahead PR invariants & private vulnerability reporting |

---

## Disclaimer & License · 免责声明与许可

- For quantitative research and educational review only — **not investment advice**. Passing anti-lookahead and security regression tests does not eliminate all real-world market bias or equate to a formal security audit.<br/>
  本项目仅供量化研究与复盘学习，**不构成任何投资建议**；防前视与安全回归测试通过不等同于消除所有实盘偏差或生产级安全认证。
- Code is licensed under the [MIT License](LICENSE); the repository bundles only calibrated synthetic demo fixtures and does not redistribute third-party real market data.
