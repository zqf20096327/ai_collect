# Awesome AI Quant

> The bridge from AI engineering to quantitative finance: trading agents, factor mining with LLMs, decision models in markets, tabular foundation models for finance — each entry annotated with the AI-native perspective, not just a link dump.
>
> **AI 工程师进量化金融的桥梁**：交易 Agent、LLM 因子挖掘、市场中的决策模型、金融表格基础模型——每条标注 AI 原生视角，不只是链接搬运。

[![License: CC0](https://img.shields.io/badge/license-CC0-007ec6)](#license)

**中文版在[这里](README.zh-CN.md)（含全部中文注释）。**

Different from existing lists:

- [awesome-quant](https://github.com/wilsonfreitas/awesome-quant) (30k★) — general quant resources, organized by traditional categories (data, backtesting, ML)
- [awesome-ai-in-finance](https://github.com/georgezouq/awesome-ai-in-finance) (6.7k★) — ML/DL models applied to financial data
- [awesome-trading-agents](https://github.com/LLMQuant/awesome-trading-agents) (948★) — specifically about trading agents

**This list is organized by the tasks an AI engineer encounters when entering quant finance** — and each section answers "what does my AI knowledge map to in this domain?"

> Sister repo: [dsh-plugin-atlas](https://github.com/vicfei/dsh-plugin-atlas) — the live map of the DeepSeek Harness plugin ecosystem (13k+ entries, daily-refreshed stars/staleness, with a Finance & Markets vertical). This list is the cross-harness learning path; the atlas is where you find installable plugins today.

---

## Leaderboard

<!-- BEGIN: leaderboard -->
_Auto-updated weekly by CI · last run 2026-12-08 · weekly Δ compares against the previous snapshot._

**Top 10 by total stars**

| # | Project | ★ | Weekly Δ |
|---|---|---:|---:|
| 1 | [TradingAgents](https://github.com/TauricResearch/TradingAgents) | 125.8k | +159 |
| 2 | [daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | 76.9k | +381 |
| 3 | [OpenBB](https://github.com/OpenBB-finance/OpenBB) | 76.2k | +48 |
| 4 | [ai-hedge-fund](https://github.com/virattt/ai-hedge-fund) | 65.1k | +25 |
| 5 | [freqtrade](https://github.com/freqtrade/freqtrade) | 57.7k | +55 |
| 6 | [qlib](https://github.com/microsoft/qlib) | 50.9k | +29 |
| 7 | [Kronos](https://github.com/shiyu-coder/Kronos) | 48.6k | +99 |
| 8 | [vnpy](https://github.com/vnpy/vnpy) | 46.7k | +25 |
| 9 | [ccxt](https://github.com/ccxt/ccxt) | 45.1k | +21 |
| 10 | [Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 39.8k | +67 |

**Top 10 by weekly gain**

| # | Project | Weekly Δ | ★ |
|---|---|---:|---:|
| 1 | [daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | +381 | 76.9k |
| 2 | [TradingAgents](https://github.com/TauricResearch/TradingAgents) | +159 | 125.8k |
| 3 | [Kronos](https://github.com/shiyu-coder/Kronos) | +99 | 48.6k |
| 4 | [Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | +67 | 39.8k |
| 5 | [freqtrade](https://github.com/freqtrade/freqtrade) | +55 | 57.7k |
| 6 | [OpenBB](https://github.com/OpenBB-finance/OpenBB) | +48 | 76.2k |
| 7 | [nautilus_trader](https://github.com/nautechsystems/nautilus_trader) | +47 | 32.1k |
| 8 | [qlib](https://github.com/microsoft/qlib) | +29 | 50.9k |
| 9 | [akshare](https://github.com/akfamily/akshare) | +29 | 23.6k |
| 10 | [ai-hedge-fund](https://github.com/virattt/ai-hedge-fund) | +25 | 65.1k |
<!-- END: leaderboard -->

## Contents

- [Leaderboard](#leaderboard) — weekly CI-updated star rankings
- [Trading Agents](#trading-agents) — multi-agent frameworks that trade
- [Factor Discovery with AI](#factor-discovery-with-ai) — LLM-driven alpha mining
- [Decision Models × Finance](#decision-models--finance) — typed questions in markets
- [Foundation Models × Finance](#foundation-models--finance) — ICL for tabular data + generation for K-line sequences
- [AI Finance Foundations](#ai-finance-foundations) — open LLM / RL / agent stacks for finance
- [Quant Platforms](#quant-platforms) — the infrastructure layer
- [Agent Compute Layers](#agent-compute-layers) — deterministic, verifiable math for agents (the niche map)
- [Data & Access](#data--access) — curated datasets and the access layer that feeds them
- [Risk & Portfolio](#risk--portfolio) — optimization, risk models, position sizing
- [Pricing & Derivatives](#pricing--derivatives) — the institutional pricing layer
- [Papers](#papers) — key papers at the AI × finance intersection
- [Insurance Asset Management](#insurance-asset-management) — 保险资管: the buy-side domain where quant constraints come from
- [Chinese Ecosystem](#chinese-ecosystem) — 中文资源

---




## Trading Agents

Multi-agent LLM frameworks that analyze markets, debate, and make trading decisions.

| Project | ★ | What it does | Why AI engineers care |
|---|---:|---|---|
| [TradingAgents](https://github.com/TauricResearch/TradingAgents) | 117k | Multi-agent: analysts → researchers (bull/bear debate) → traders → risk managers. arXiv:2412.20138 | The most complete agent-architecture for financial decisions; uses Jev for social-post screening |
| [daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) (DSA) | 76k | Daily LLM research for 6 markets (CN/HK/US/JP/KR/TW): multi-source quotes + news → decision dashboard (score, entry/exit levels, risk alerts) pushed to WeCom/Feishu/TG/email; runs free on forked GitHub Actions. arXiv:2608.26990 | Evidence-aware orchestration with a real outcome loop: every signal scored hit/miss/neutral against forward 1/3/5/10d closes, skills auto-promoted ≥60% / demoted ≤40% hit rate, calibration gated at n≥30 — generator/judge separation, rare discipline in retail tools |
| [ai-hedge-fund](https://github.com/virattt/ai-hedge-fund) | 64k | AI hedge fund team: Graham/Buffett/Munger investor agents → fund manager synthesis | Each "investor" is a system-prompt agent — cleanest example of persona-as-strategy; lists TypeSafe (Jev) as a first-class provider |
| [Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 37k | Personal trading agent; FastAPI + React; Shadow Account (paper trading first) | The "safe onboarding" design (shadow before real) is the trust pattern every AI-finance product needs |

**The pattern across all four**: LLM agents propose (analysis, debate, thesis), decision models judge (is this signal? what conviction level?), code composes the trade. This maps directly to the [decision-model contract](https://github.com/vicfei/awesome-jev-prompts) (model proposes, Jev answers, code decides). DSA closes the loop the others leave open — forward outcome scoring grades yesterday's calls, so opinions accumulate a track record instead of evaporating.

## Factor Discovery with AI

LLM agents that mine, evolve, and validate alpha factors.

| Project | ★ | What it does | Why AI engineers care |
|---|---:|---|---|
| [RD-Agent](https://github.com/microsoft/RD-Agent) (Microsoft) | 15k | General R&D automation; quant scenario (RD-Agent-Q) does factor-model co-optimization. $10 cost, 2× ARR vs benchmark factor libraries | The "agent that does research" paradigm — factor hypothesis → code → evaluate → iterate, all autonomous |
| [QuantaAlpha](https://github.com/QuantaAlpha/QuantaAlpha) | 1.6k | LLM-driven self-evolving factor mining via trajectory evolution. arXiv:2602.07085 | Evolutionary strategies + LLM hypothesis generation = automated alpha discovery without human factor intuition |
| [AlphaAgent](https://github.com/RndmVariableQ/AlphaAgent) | 426 | A-share multi-factor framework: DSL factor expressions + FactorZoo evaluation + optional LLM mining | Clean engineering: factors as DSL (not Python), evaluation pipeline with IC/turnover/quantile reports |

**The shared insight**: factor mining is a search problem (huge expression space) × evaluation problem (overfitting risk). LLM agents narrow the search; disciplined evaluation (walk-forward, out-of-sample) prevents self-deception. Same as hyperparameter search in ML, but the search space is financial logic.

## Decision Models × Finance

Typed questions (Choice/Score/Noul) applied to financial judgments — the question-design layer that trading agents need but haven't systematized.

| Resource | What it provides |
|---|---|
| [awesome-jev-prompts](https://github.com/vicfei/awesome-jev-prompts) (60 entries) | Question patterns including 3 financial entries: signal-vs-noise screening (Noul gate), research conviction scoring (4-level rubric), market regime routing (Choice with escape option) |
| [Jev API](https://docs.typesafe.ai/) | The reference decision-model API; per-Mtok input pricing with free output |
| [StartLux](https://github.com/StartLuxLabs/Startlux-Decision) (1.6k★) | Open-weight alternative, Jev-compatible wire format, free 27B AutoThink hosting |
| [Clef](https://huggingface.co/Cloudflare/clef) (Cloudflare) | Apache-2.0 open weights; vision + 64k context; Jev-compatible |

**Why this matters for quant**: financial decisions are high-frequency small judgments ("is this signal?", "how strong is the evidence?", "what regime?") — exactly the shape decision models optimize for. Calibration (0.7 = 7 out of 10 correct) maps directly to position sizing.


**Practice note** — [Decision signal gating](notes/decision-signal-gating.md): the two-stage cascade (Noul gate → conviction Score) that filters a trading agent's input stream before it reaches reasoning — threshold directions (bias toward false-pass: a dropped signal is unrecoverable alpha, a passed meme costs one analysis cycle), four finance-specific failure modes (the gate is near-sighted, filters noise not manipulation, regime drift, Chinese forum dialects), and the compliance boundary (the gate ranks what analysts see; it never decides what the account buys).

## Foundation Models × Finance

Foundation models pre-trained on financial data: tabular FMs predict in-context from a table; sequence FMs generate future K-line paths.

| Model | ★ / org | What it does | Financial tasks |
|---|---|---|---|
| [Kronos](https://github.com/shiyu-coder/Kronos) | 44k, Tsinghua (AAAI 2026) | First open-source K-line foundation model: OHLCV quantized into hierarchical tokens + autoregressive Transformer, pre-trained across 45 exchanges; 4M–102M open weights | Probabilistic candle-path forecasting (multi-path sampling); official finetune + backtest pipeline runs on qlib |
| [TabPFN](https://github.com/PriorLabs/TabPFN) | 8.3k, Prior Labs | Original tabular FM; v3.5 with row-wise + cross-row attention; CPU ≤5k samples | Credit scoring, churn, any small-tabular classification |
| [LimiX-2](https://github.com/limix-ldm-ai/LimiX) | 4.4k, StableAI | Joint modeling p(x,y\|context); causal awareness (feature attention recovers causal skeleton) | Credit scoring (BCCO benchmark #1), imputation, feature causal analysis |
| [TabFM](https://github.com/google-research/tabfm) | 2.8k, Google Research | scikit-learn compatible; zero-shot cls/reg on mixed column types | Similar range; dual JAX/PyTorch backend |

**The bridge**: financial feature matrices (factors × dates × tickers) are tabular data. Tabular FMs do in-context prediction without training — an alternative to LightGBM for small-sample factor synthesis. But they assume iid rows, so time-series dependence violates the core assumption (see [structured-state patterns](https://github.com/vicfei/awesome-jev-prompts/blob/main/categories/structured-state-patterns.md) for when to route to which paradigm). Kronos answers from the opposite side: instead of flattening time into rows, it generates future K-line paths — the generative route, with an official finetune pipeline built on qlib data.

## AI Finance Foundations

Open stacks the field is built on: financial LLMs, reinforcement-learning frameworks, and agent platforms from the AI4Finance ecosystem.

| Project | ★ | What it provides |
|---|---:|---|
| [FinGPT](https://github.com/AI4Finance-Foundation/FinGPT) | 22k | Open financial LLMs and data pipelines — the reference open-source fin-LLM stack |
| [FinRL](https://github.com/AI4Finance-Foundation/FinRL) | 17k | Financial reinforcement learning framework: market environments, agents and backtests in one place |
| [FinRobot](https://github.com/AI4Finance-Foundation/FinRobot) | 8.4k | AI agent platform for financial analysis: equity research, valuation, report generation |

**Why these first**: if trading agents are the application layer, this is the training/framework layer underneath — FinRL for RL-based allocation, FinGPT for domain LLMs, FinRobot for agentic research workflows. All three are actively maintained under one foundation, which makes them the lowest-friction entry point for engineers coming from ML.

## Quant Platforms

The infrastructure layer every AI-quant project builds on.

| Platform | ★ | Role |
|---|---:|---|
| [freqtrade](https://github.com/freqtrade/freqtrade) | 57k | Crypto trading bot: backtesting, hyperopt, dry-run, and the largest open strategy community |
| [qlib](https://github.com/microsoft/qlib) (Microsoft) | 50k | The dominant AI-quant platform: data pipeline, model training, backtesting, RL support |
| [vnpy](https://github.com/vnpy/vnpy) | 46k | China's de-facto quant trading framework: CTP gateway, event-driven engine, domestic futures/options connectivity |
| [nautilus_trader](https://github.com/nautechsystems/nautilus_trader) | 32k | High-performance event-driven trading engine with a Rust core |
| [backtrader](https://github.com/mementum/backtrader) | 24k* | Python backtesting library |
| [zipline-reloaded](https://github.com/stefan-jansen/zipline-reloaded) | 2k* | Event-driven backtesting, Quantopian heritage |

*Star counts approximate; check links for current.

## Agent Compute Layers

The niche under the frameworks: deterministic, verifiable math that agents call instead of guessing. Sparsely populated — the map as of 2026-11:

| Project | ★ | Model | Verification story |
|---|---:|---|---|
| [TrustQuant](https://github.com/vicfei/trustquant) + [dsh-trustquant](https://github.com/vicfei/dsh-trustquant) | 0 (new) | local-first CLI/MCP/library, Apache-2.0 | QuantLib-1.33 golden fixtures + independent in-house second oracle in CI; per-calculation manifest + same-environment replay; machine-readable units per metric (maintainer's own project — listed for the verification-first pattern, not the stars) |
| [quantoracle](https://github.com/QuantOracledev/quantoracle) | 14 | hosted API + MCP + CLI; free tier then pay-per-call (x402) | 63 deterministic calculators + 10 composite workflows, citation-verified against textbook values (Hull, Wilmott), 120 benchmarks |
| [tradingcalc-mcp](https://github.com/SKalinin909/tradingcalc-mcp) | 4 | remote streamable-HTTP MCP, free | 100 tools across options/forex/risk/prediction-markets; every response ECDSA-signed (offline-checkable) + public test-vector page |
| [rateslib](https://github.com/attack68/rateslib) | 370 | Python library (not agent-facing) | the credibility benchmark for fixed-income numerics — a library to build compute layers on |

Read of the niche (2026-11): the demand is real — two hosted services already monetize it — but nobody else is local-first with oracle lineage; meanwhile the agent frameworks above ([Trading Agents](#trading-agents): TradingAgents ★121k, ai-hedge-fund ★64k, Vibe-Trading ★38k) ship self-implemented or LLM-guessed numbers. For measured evidence of that gap, see TrustQuant's [raw-LLM vs oracle experiment](https://github.com/vicfei/trustquant/tree/main/essays/llm-numbers-vs-oracle) (80 questions: all answered prices within 1%, but 32.5% of answers never arrived — the entire token budget burned hand-computing the normal CDF).

## Data & Access

**Datasets**

| Dataset | Platform | Coverage | Format |
|---|---|---|---|
| [qlib_csi300](https://huggingface.co/datasets/QuantaAlpha/qlib_csi300) | HF | CSI 300 daily bars | qlib format |
| [LightGBM_Alpha300](https://www.modelscope.cn/datasets/qusong0627/LightGBM_Alpha300) | ModelScope | Full A-share (~5,500 tickers), 2016–now, 3 adjustment modes + fundamentals | Parquet by date |
| [ths-quant-factor-dictionary](https://huggingface.co/datasets/obaydata/ths-quant-factor-dictionary) | HF | THS (同花顺) factor dictionaries: Barra-style + sell-side forecasts | xlsx |

**Access tools**

| Tool | ★ | What it gives you |
|---|---:|---|
| [OpenBB](https://github.com/OpenBB-finance/OpenBB) | 75k | Open-source investment research terminal: unified data APIs across assets, plus a platform UI |
| [ccxt](https://github.com/ccxt/ccxt) | 45k | One API for 100+ crypto exchanges — the de-facto connectivity layer for crypto strategies |
| [yfinance](https://github.com/ranaroussi/yfinance) | 26k | Yahoo Finance downloader — the fastest way to global daily bars for prototypes |
| [akshare](https://github.com/akfamily/akshare) | 23k | Free Chinese market data (A-shares, macro, futures, funds) — the most-used CN source in open-source projects |
| [tushare](https://github.com/waditu/tushare) | 15k | Chinese financial data API with point-in-time fundamentals (token-based; some tiers paid) |

**The gap nobody bridges for you**: access is solved (five tools above cover anything you'd prototype with), but point-in-time correctness is not — only tushare exposes announcement timing explicitly; everything else hands you today's snapshot of yesterday. Pair these with a custody/snapshot discipline before anything goes near a backtest (see [Pricing & Derivatives](#pricing--derivatives) for the same problem one layer down).

## Risk & Portfolio

| Resource | What it covers |
|---|---|
| [QOBLIB](https://github.com/ZIB-AOPT/QOBLIB) (59★) | Quantum optimization benchmark suite — portfolio optimization is one of ten problem classes (note: quantum computing, not quant finance) |
| [PyPortfolioOpt](https://github.com/robertmartin8/PyPortfolioOpt) | Classical portfolio optimization (mean-variance, Black-Litterman, risk parity) |
| [riskfolio-lib](https://github.com/dcajasn/Riskfolio-Lib) | Portfolio risk analysis and optimization |

## Pricing & Derivatives

The layer where star counts stop predicting importance: every institution prices through these, few engineers have read them.

| Library | ★ | What it covers |
|---|---:|---|
| [QuantLib](https://github.com/lballabio/QuantLib) | 7.8k | The C++ reference library for pricing and risk (26 years, BSD-3, Zenodo DOI); Python and other language bindings |
| [tf-quant-finance](https://github.com/google/tf-quant-finance) | 5.6k | Google's TensorFlow library for pricing, risk and calibration on GPU |
| [FinancePy](https://github.com/domokane/FinancePy) | 3.2k | Pure-Python derivatives pricing by a textbook author (O'Kane) — implementations you can read and learn from |

**Why this section exists**: everything upstream in this list predicts signals; this layer prices *obligations*. For engineers moving into buy-side work (see [Insurance Asset Management](#insurance-asset-management)), bond math, curve construction and derivative pricing are the daily tools — and unlike agent frameworks, the hard part is correctness, not architecture.

## Papers

| Paper | Date | Key contribution |
|---|---|---|
| [TradingAgents: Multi-Agents LLM Financial Trading Framework](https://arxiv.org/abs/2412.20138) | 2024-12 | Multi-agent architecture for trading (analysts/researchers/traders/risk) |
| [QuantaAlpha: LLM-driven self-evolving factor mining](https://arxiv.org/abs/2602.07085) | 2026-02 | Trajectory-based self-evolution for alpha discovery |
| [RD-Agent(Q): Automated factor-model co-optimization](https://arxiv.org/abs/2505.15155) | 2025-05 | First data-centric multi-agent framework for quant; $10 cost 2× ARR |
| [LimiX-2: Structured-data foundation model with causal awareness](https://arxiv.org/abs/2609.17488) | 2026-09 | Joint modeling p(x,y\|context); BCCO credit-scoring #1 |
| [TabPFN: Accurate predictions on small data](https://arxiv.org/abs/2504.05341) | 2025-04 (Nature) | Tabular foundation model, in-context learning |

## Insurance Asset Management

保险资管 — the largest institutional pool in China's fixed-income market (38T+ CNY) and the natural employer domain for quant engineers on the buy side. Its allocation is constraint-driven, not forecast-driven: account structure sets the liability, ALM/SAA/TAA set the playbook. The [study map](notes/insurance-asset-management.md) distills the full series below (source: WeChat account 漫绘资管; links may require WeChat client).

**Reading path** — six articles, in dependency order:

| Article | Core idea |
|---|---|
| [保险资管到底是什么？管的是谁的钱](https://mp.weixin.qq.com/s/fWXBEu5hbrk9_0LRWCBZCA) | Three money sources: ~70% intra-group insurance funds, ~18% third-party (banks, pensions), plus insurance AM products — institutions only, no retail |
| [头部三家到底谁强](https://mp.weixin.qq.com/s/XEell8r8rZXMppLU0PLPBw) | China Life AM wins by parent, Ping An AM by platform, Taikang AM by market capability (2.8T third-party, ~40% of all industry-external funds) |
| [怎么赚钱？和公募不是一个生意](https://mp.weixin.qq.com/s/WTdzFTqT1EpoXLFCIcNR5A) | 38T managed at 9.68bp average fee, ~45% net margin, top-3 take 58% of industry profit — a scale business, not a fee-rate business |
| [账户内部构成：传统、分红、万能](https://mp.weixin.qq.com/s/wQ4PPc1CKcO3RHBflSUGig) | Guaranteed rates 2.0%/1.75%/1.0% set liability rigidity; rigidity ranks traditional > participating > universal, and decides what each pool may buy (e.g. high-dividend stocks into OCI) |
| [SAA 和 TAA](https://mp.weixin.qq.com/s/usYoK_EUT7MCPe-HfdniMw) | Allocation starts from the liability, not the market; SAA sets the anchor under solvency/duration-coverage constraints, TAA moves inside the band |
| [为什么险资天然爱买长债（ALM）](https://mp.weixin.qq.com/s/RaDsV095pRIxPlGWUqEEfw) | Liability duration 13–16y vs asset ~5.6y; the new ±5y duration-gap rule makes ultra-long bonds a structural need, not a view |

**Products, ops & AI**:

| Article | Core idea |
|---|---|
| [一文看懂什么是保险资管产品](https://mp.weixin.qq.com/s/PmWvrb9W8dRTURl8Qp9Nlg) | Debt/equity investment plans and portfolio products: private-placement trust structure, full lifecycle with the systems behind each stage |
| [漫绘资管业务-保险资管产品](https://mp.weixin.qq.com/s/nF-mQgLaD17mDpASECNUrw) | Illustrated companion to the article above (comic-form walkthrough) |
| [一文看懂资产管理公司业务体系](https://mp.weixin.qq.com/s/5FPwtSgTlkzG_F6bK-D68g) | Generic AM value chain: fundraising → investing → post-investment → exit, with front/middle/back office mapping |
| [一文看懂资产管理公司技术体系](https://mp.weixin.qq.com/s/GPWIvh_gxPEEplsPdAYcRQ) | The systems stack (research/trading/risk/valuation) and vendor landscape an engineer joining an AM firm meets on day one |
| [大资管运营智能化转型之路](https://mp.weixin.qq.com/s/0bgCTKQbNhUXNs78nwIdMw) | From process automation to cognitive automation: SOPs decomposed into atomic skills, agents as the new orchestration layer |
| [当资管运营遇见 Claude Code](https://mp.weixin.qq.com/s/tkkYtntrVa28P1vkb97D-w) | Six hands-on agent scenarios (report reconciliation 2 days → 10s, browser automation for ops forms, PPT/scraping/skill factories) — the AI-engineer angle on this industry |

## Chinese Ecosystem

| Resource | ★ | Description |
|---|---|---|
| [thuquant/awesome-quant](https://github.com/thuquant/awesome-quant) | 5.7k | 中国的 Quant 相关资源索引（中文） |
| [QuantaAlpha](https://github.com/QuantaAlpha/QuantaAlpha) | 1.6k | 中文优先的 LLM 因子挖掘框架 |
| Vibe-Trading 飞书/微信群 | — | 见 [Vibe-Trading repo](https://github.com/HKUDS/Vibe-Trading) |

---

## Contributing

PRs welcome. Each entry needs: what it does (one line) + why AI engineers should care (one line). Links must be verified (CI runs a link check). See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[CC0 1.0](LICENSE) — dedicated to the public domain.

**Disclaimer:** educational resource; not investment advice. Past performance does not indicate future results.
