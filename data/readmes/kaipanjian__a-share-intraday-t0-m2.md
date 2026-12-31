<div align="center">

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kaipanjian/.github/main/assets/logo-horizontal-white.png">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/kaipanjian/.github/main/assets/logo-horizontal-black.png">
  <img alt="开盘见 · KaiPanJian" src="https://raw.githubusercontent.com/kaipanjian/.github/main/assets/logo-horizontal-black.png" width="240">
</picture>

# a-share-intraday-t0-m2

**A 股 1 分钟双引擎融合日内做 T（T+0）量化信号模型 · 严格因果零未来函数（TypeScript + Python）**

*Open-source China A-Share 1-Minute Intraday T+0 Quantitative Trading Signal Engine (`m2_dual_vwap_exhaustion_v7` LightGBM + `Classic Rule V2` Dual-Engine Fusion). Zero-Lookahead, Zero-IO Pure Inference, 4/4 SHA-256 Verified Artifacts & 28/28 Cross-Language Golden Parity.*

<br/>

[![在线交互回放终端](https://img.shields.io/badge/%E5%9C%A8%E7%BA%BF%E5%9B%9E%E6%94%BE%E7%BB%88%E7%AB%AF-6%E5%8F%AA%E7%9C%9F%E5%AE%9EA%E8%82%A1%E9%BE%99%E5%A4%B4%E8%AF%95%E7%8E%A9-2563EB?style=for-the-badge)](https://kaipanjian.github.io/a-share-intraday-t0-m2/)
[![License: MIT](https://img.shields.io/badge/License-MIT-059669?style=for-the-badge)](./LICENSE)
[![TypeScript + Python](https://img.shields.io/badge/Runtime-TypeScript%20%2B%20Python-3178C6?style=for-the-badge)](#5-分钟快速开始)
[![28/28 Golden Parity](https://img.shields.io/badge/Parity-28%2F28%20Zero--Lookahead-7C3AED?style=for-the-badge)](#核心特性)
[![开盘见官网](https://img.shields.io/badge/%E5%BC%80%E7%9B%98%E8%A7%81%E5%AE%98%E7%BD%91-kaipanjian.cn-F59E0B?style=for-the-badge)](https://kaipanjian.cn)

<br/>

👉 **[点击直接打开在线逐分钟因果回放终端（免登录 · 内置天孚通信 / 国盾量子 / 中国中免 / 统联精密 / 紫光国微 / 拓维信息 真实 1m 分时试玩）↗](https://kaipanjian.github.io/a-share-intraday-t0-m2/)**

<sub>English guide: [README.en.md](./README.en.md) · 关键词覆盖：A股日内做T / T+0 量化策略 / 分时买卖点预测 / LightGBM 量化交易 / 无未来函数回测 / VWAP 均价线 / MACD 顶底背离</sub>

</div>

---

> [!TIP]
> **版本定位与进阶体验**：本仓库是一套**完整、零依赖、严格因果的日内 T+0 开源基础框架**（MIT 协议，完整公开 208 维特征体系、双引擎融合代码与 TS/Python 28/28 对齐测试），非常**适合量化开发者作为基础框架**直接用于学习、回测、叠加自定义因子或二次开发。
> 如果你不想自己折腾全市场行情采集与特征工程，想直接体验**更好用、模型更强、持续迭代的新一代版本**，欢迎直接访问 **[开盘见官网 / APP（kaipanjian.cn）](https://kaipanjian.cn)** —— 软件内已上线新一代增强引擎，融合了全市场实时板块联动、高频盘口微观过滤与多维可视化看盘工作台，开箱即用。

## 真实 A 股行情演示 · Live Showcase

下图全部由本仓库内置冻结模型（**M2 v7 三层 GBDT 主信号 + Classic Rule V2 纯规则波段辅信号**）直接对 **A 股真实历史 1 分钟分时 K 线**（含 `2025-11 ~ 2026-01` 样本外盲测期 OOS 龙头股）做零未来函数因果推理生成（A 股红买绿卖，金线为全天累计 VWAP，阴影区为波段实盘捕获窗）：

<div align="center">

<a href="https://kaipanjian.github.io/a-share-intraday-t0-m2/">
  <img src="./docs/images/real-market-showcase.png" alt="A股真实1分钟行情双引擎融合日内做T演示" width="960" />
</a>

*点击图片直接打开在线逐分钟回放终端 · 拖动 `09:31 → 15:00` 时间轴亲自验证零未来函数、绝不重绘*

</div>

| 股票 / 交易日 | 板块与样本属性 | 模型触发信号（严格因果） | 模型概率 | 30m 历史涨跌幅 / 波段极值 | 核心触发因子 |
| --- | --- | --- | :---: | :---: | --- |
| **天孚通信** (`sz300394` · 2025-12-05) | 创业板 20% · 样本外 OOS | `⚡ BUY共振 @ 10:25 (¥189.60)` | `51.4%` | `+4.69%` / **波段最高 `+8.12%`**（30m 最大浮亏 `-0.38%`） | W 底 MACD 绿柱缩脚 · 全天均价下方偏离 |
| **国盾量子** (`sh688027` · 2025-10-31) | 科创板 20% · 黄金回归集 | `★ BUY主买 @ 09:41 (¥580.00)` | `51.1%` | `+2.63%` / **波段最高 `+5.00%`** | W 底 MACD 绿柱缩脚 |
| **中国中免** (`sh601888` · 2025-11-11) | 沪市主板 10% · 样本外 OOS | `⚡ SELL共振 @ 13:39 (¥92.07)` | `73.9%` | `-1.93%` / **卖后回落 `-2.93%`** | 双 VWAP 冲高衰竭 · 前高压力拒绝 |
| **统联精密** (`sh688210` · 2025-10-29) | 科创板 20% · 黄金回归集 | `★ SELL主卖 @ 13:11 (¥61.90)` | `65.1%` | `-5.85%` / **1h 回落 `-7.00%`**（距全天最高仅 `0.10` 元） | 双 VWAP 冲高衰竭 · MACD 顶背离 · 前高拒绝 |
| **紫光国微** (`sz002049` · 2026-01-16) | 深市主板 10% · 样本外 OOS | `⚡ SELL共振 @ 13:37 (¥88.56)` | `68.5%` | `-1.08%` / **卖后回落 `-3.43%`** | 双 VWAP 冲高衰竭 · MACD 顶背离 |
| **拓维信息** (`sz002261` · 2026-01-07) | 深市主板 10% · 样本外 OOS | `⚡ SELL共振 @ 13:22 (¥34.36)` | `69.1%` | `-1.48%` / **卖后回落 `-1.86%`**（30m **零踏空 `0.00%`**） | 双 VWAP 冲高衰竭 · 前高压力拒绝 |

- **在线 / 离线交互式双引擎回放终端**：在线访问 [https://kaipanjian.github.io/a-share-intraday-t0-m2/](https://kaipanjian.github.io/a-share-intraday-t0-m2/) 或本地双击打开 [`docs/demo.html`](./docs/demo.html)，默认以**双引擎融合视图**同屏叠加主/辅信号，支持切换 6 只龙头股、拖动 `09:31 → 15:00` 时间滑块直观验证**零未来函数不重绘**。
- **终端实时复现上述 6 组真实行情**：运行 `npm run example:replay`（对应 [`examples/real-market-replay.ts`](./examples/real-market-replay.ts)），直接调用 `computeUnifiedIntradayT0` 输出融合主/辅/共振信号，并在每个主/辅信号点截断未来 K 线校验 100% 全前缀深等因果一致性。

---

## 核心特性

- **严格因果（Zero-Lookahead / 不重绘）**：第 `t` 分钟（`slot 0..239`）的所有特征、波动率、VWAP、波形转折、市场宽度与买卖点，严格只读取 `[0..t]` 已闭合 1 分钟 K 线与 `<= T-1` 历史上下文。截断或篡改第 `t` 分钟之后的未来 K 线，已输出信号、时间戳、共振标记与概率 100% 不漂移、不回改。
- **三层因果特征架构 + 早午盘解耦双头**：
  - **Layer-1（日线与前 4 日盘中 DNA）**：活跃弹性股票池门禁、多周期均线/回撤位置及 `T-4..T-1` 分时振幅与换手 DNA（39 维）。
  - **Layer-2（盘中市场宽度共振）**：全市场等权涨幅、上涨家数占比、15m/30m 斜率、涨跌停比、板块相对 Alpha 与恐慌急跌门禁（15 维）。
  - **Layer-3（盘中 1 分钟微观波形 + 双头决策）**：208 维特征（128 维 V6 盘中特征 + 39 维 L1 + 15 维 L2 + 26 维因果 ZigZag/N 字/W 底/收敛突破/反 T 形态），配合 **AM / PM 解耦 GBDT 买点双头（`prob_times_payoff`）** 与 **30 维 L2 逻辑回归卖点门（双 VWAP 衰竭）**，经单调分段概率校准输出 `probability`、`score`、`conviction` 与可读触发原因。
- **双引擎同屏融合 + 严格因果共振识别（`computeUnifiedIntradayT0`）**：一次调用即可融合输出 **M2 v7 三层 GBDT 狙击主信号（`tier: 'primary'`）** 与 **Classic Rule V2 纯规则波段辅信号（`tier: 'auxiliary'`）**；当纯规则辅信号在 `0..3` 分钟内先行或同分钟确认同向主信号时，自动标记为 **`resonance: true`（双引擎共振）**，同时绝不回溯擦除历史已发点位。
- **Fail-Closed 资产强校验**：加载 `assets/m2_v7/` 时强制校验 4 份 JSON 资产的 SHA-256 并重跑 28 组黄金样例，防缺失、防损坏、防篡改。
- **开箱即用的 TS + Python 双运行时**：
  - TypeScript ESM 运行时零第三方依赖，可无缝接入任意通达信 / 同花顺 / 东方财富 / 券商 QMT / PTrade / 自建 1 分钟 K 线行情流；
  - Python 参考包（NumPy + Numba + Polars）内置 Layer-1 DNA 计算、Layer-2 JSON/CSV 市场宽度加载器与严格因果 / 跨语言一致测试。

---

## 核心架构图

```mermaid
flowchart TD
    subgraph Inputs["输入数据（全部严格 <= t 或 <= T-1）"]
        M1["1 分钟 K 线流\n09:31..15:00 (slot 0..239)"]
        W48["可选: T-1 48 根 5m 收盘价\n(波动率冷启动预热)"]
        L1In["可选: Layer-1 上下文\n(<= T-1 日线 + T-4..T-1 DNA)"]
        L2In["可选: Layer-2 市场宽度\n(slot 0..t 全市场/板块情绪)"]
    end

    subgraph Guard["因果前置与异常保护"]
        G1["闭合前沿判定 completedFrontier\n除权缺口检测 exDateJump\n午休保护槽 & 涨跌停边距保护"]
        G2["因果动态波动率 sigma_30m\n会话/滚动30m VWAP · MACD · 因果ZigZag"]
    end

    subgraph BuyHead["买点主头 (AM / PM 解耦 GBDT)"]
        B1["Layer-1 弹性池门禁\n+ Layer-2 恐慌急跌/强弱动态阈值"]
        B2["208 维特征向量\n(128 V6 + 39 L1 + 15 L2 + 26 L3 形态)"]
        B3["LightGBM 紧凑树集成\nscore = P(win) * min(payoff, cap)"]
    end

    subgraph SellHead["卖点主头 (双 VWAP 衰竭 + 30 维逻辑回归)"]
        S1["会话 VWAP + 滚动 30m VWAP 偏离\n+ 1bar/2bar 冲高回落确认"]
        S2["30 维微观衰竭特征 + L2 Logistic Gate"]
    end

    subgraph AuxHead["Classic Rule V2 纯规则波段辅引擎"]
        R1["3 类买点原型 + 2 类卖点原型\n按板块 10%/20% 自适应缩放"]
    end

    subgraph Output["严格因果双引擎融合输出"]
        Cal["概率校准 + 向后因果共振标记\n主信号(primary) · 辅信号(auxiliary) · ⚡双引擎共振"]
    end

    M1 --> G1
    W48 --> G1
    G1 --> G2
    G2 --> B1
    L1In --> B1
    L2In --> B1
    B1 --> B2 --> B3 --> Cal
    G2 --> S1 --> S2 --> Cal
    M1 --> R1 --> Cal
```

---

## 仓库结构

```text
a-share-intraday-t0-m2/
├── src/                        # TypeScript (ESM) 零依赖纯推理引擎
│   ├── index.ts                # 统一导出入口
│   ├── types.ts                # 独立公开输入/输出数据结构
│   ├── m2-model.ts             # M2 v7 纯因果特征工程、树推理与概率校准（无 IO）
│   ├── m2-runtime.ts           # Fail-closed 资产加载器与 SHA-256 强校验
│   ├── classic-rule-v2.ts      # 同期纯规则波段辅引擎（Classic Rule V2 / M3_buy75_vturn）
│   └── fusion.ts               # 双引擎因果融合与共振识别入口（computeUnifiedIntradayT0）
├── assets/m2_v7/               # 原字节冻结的模型资产（4 项 SHA-256 强校验）
│   ├── m2_frozen_params.json   # 冻结模型参数与 GBDT 树权重 (~785 KB)
│   ├── m2_calibration.json     # 买卖点概率校准节点 (~3.8 KB)
│   ├── m2_manifest.json        # 资产清单与 SHA-256 摘要 (~1.4 KB)
│   ├── m2_golden_parity.json   # 28 组黄金回归样例 (~2.5 MB)
│   └── README.md               # 资产说明与校验摘要
├── docs/                       # 真实行情可视化演示与 GitHub Pages 回放终端
│   ├── images/real-market-showcase.png  # 4 板块真实 A 股龙头双引擎信号高清总览图
│   ├── index.html              # GitHub Pages 在线演示入口（双引擎融合默认开启）
│   └── demo.html               # 离线可双击打开的同款逐分钟因果回放终端
├── examples/                   # 开箱即用运行示例
│   ├── data/real-showcase-sessions.json # 6 组精选真实 A 股 1m 分时回放数据（含样本外 OOS）
│   ├── real-market-replay.ts   # 真实 A 股行情逐分钟因果回放与双引擎融合示例
│   ├── run-golden-sample.ts    # 加载模型并运行内置黄金样例
│   └── custom-1m-bars.ts       # 自定义 1 分钟 K 线 + Layer-1/2 数据源接入模板
├── tests/                      # TypeScript 自动化测试套件 (node:test)
│   ├── asset-integrity.test.ts # 4/4 SHA-256 与篡改/缺失 Fail-Closed 测试
│   ├── golden-parity.test.ts   # 28/28 Golden Parity 逐点精度回归
│   ├── causality.test.ts       # 截断与未来扰动零漂移因果性测试
│   ├── classic-rule-v2.test.ts # Classic Rule V2 规则与因果性测试
│   └── fusion.test.ts          # 双引擎融合严格全前缀深等因果性测试
├── python/                     # Python 参考推理与验证包
│   ├── intraday_t0_m2/         # 引擎、指标 v4..v7、Layer-1 DNA、Layer-2 加载器
│   ├── tests/                  # 因果性测试 + 28/28 Python/TS 跨语言一致性测试
│   ├── pyproject.toml
│   └── requirements.txt
├── README.md                   # 中文主文档
├── README.en.md                # 英文文档
├── CONTRIBUTING.md
├── SECURITY.md
└── LICENSE                     # MIT
```

---

## 5 分钟快速开始

### 1. TypeScript / Node.js（推荐 Node.js >= 20）

```bash
git clone https://github.com/kaipanjian/a-share-intraday-t0-m2.git
cd a-share-intraday-t0-m2

# 安装开发依赖（仅 typescript 与 @types/node，运行时零外部依赖）
npm ci

# 编译产出 dist/
npm run build

# 运行全套测试（4/4 SHA-256 + 28/28 Golden Parity + 严格因果 + 双引擎融合）
npm test

# 运行示例 1：真实 A 股行情双引擎融合逐分钟因果回放
npm run example:replay

# 运行示例 2：跑通内置 28 组黄金样例
npm run example:golden

# 运行示例 3：自定义 1 分钟 K 线接入模板（含 Layer-1/2 与无上下文降级对比）
npm run example:custom
```

### 单独复现一场回放

无需行情账号。安装依赖后，下面两条命令只读取仓库自带的历史样本和公开模型。

```bash
npm run example:replay -- --list
npm run example:replay -- --symbol sz300394
```

以 2025-12-05 为例，应看到 **1 个主信号、5 个辅信号**。10:25 的共振属于主信号，计数时只算一次。末行应为 `Verified signal slots: 6`。其他代码请从 `--list` 选择，省略参数会回放全部六场。

- **校验范围**：每个出现信号的分钟只回放一次，截断之后的分钟线和市场宽度数据，逐字段比对截至该时刻的全部主辅信号。出现差异时命令以非零状态退出。
- **读数**：模型概率是模型输出。30m 表示信号价到第 30 个后续交易分钟收盘价的涨跌幅，卖出信号也不反转符号。窗口不足时显示 `N/A`。样本经过挑选，不能据此推算策略收益或胜率。

### 2. Python 参考包（Python >= 3.10）

```bash
cd python
pip install -r requirements.txt

# 运行 Python 严格因果性与 28/28 Python <-> TypeScript 实时跨语言一致性测试
# （建议先在根目录执行 npm run build，自动触发与 dist/index.js 的跨语言比对）
python -m pytest -v
```

### 3. 最小调用代码（TypeScript 双引擎融合）

```ts
import {
  computeUnifiedIntradayT0,
  loadAiTM2Model,
  type TimesharePoint,
} from 'a-share-intraday-t0-m2';

const state = await loadAiTM2Model();
if (!state.ok) {
  throw new Error(`Model asset load failed: ${state.code}`);
}

const todayBars: TimesharePoint[] = [
  {
    symbol: 'sh600519',
    sourceSymbol: 'sh600519',
    tradeDate: '2026-01-15',
    tradeTime: '2026-01-15T09:31:00+08:00',
    open: 1500.0,
    high: 1503.2,
    low: 1499.0,
    close: 1502.5,
    volumeShares: 42000,
    turnoverCny: 63084000,
  },
  // ... 更多按时间升序排列的 1 分钟 K 线（09:31..11:30, 13:01..15:00）
];

// 双引擎融合调用：一次返回 M2 v7 主信号（tier='primary'）、Classic Rule V2 辅信号（tier='auxiliary'）及双引擎共振标记
const fused = computeUnifiedIntradayT0(
  {
    symbol: 'sh600519',
    tradeDate: '2026-01-15',
    today: todayBars,
    nowMs: Date.parse('2026-01-15T15:05:00+08:00'),
    observedAt: '2026-01-15T15:05:00+08:00',
    historical: true,
  },
  state.model,
  {
    prevClose: 1498.0,
    // layer1Context: 可选，见下方降级说明
    // layer2BreadthSlots: 可选，见下方降级说明
  },
);

console.log(fused.points);
// 如需单独调用某一引擎，也可分别导入 computeAiTM2Points / computeAiTClassicRuleV2
```

---

## 输入输出数据协议与降级说明

### 输入字段（`AiTIndicatorInput` + `UnifiedT0Options`）

| 参数 | 必填 | 说明 |
| --- | :---: | --- |
| `input.symbol` | 是 | 股票代码，支持 `sh600519`、`sz000001`、`sh688981`、`300750.SZ` 等格式，自动识别主板 10% / 创业板与科创板 20% 涨跌停板宽。 |
| `input.tradeDate` | 是 | 交易日 `YYYY-MM-DD`（北京时间 `UTC+8`）。 |
| `input.today` | 是 | 当日 1 分钟 K 线数组（`TimesharePoint[]`），包含 `tradeTime`（如 `2026-01-15T09:31:00+08:00`）、`open/high/low/close`、`volumeShares`（**股数**，非手数）、`turnoverCny`（成交额，人民币元）。 |
| `input.warmClosed5mCloses` | 否 | `T-1` 交易日 48 根 5 分钟收盘价，用于开盘初期因果波动率 `sigma_30m` 先验预热；缺失时自动切换为当日 1 分钟冷启动波动率估计。 |
| `input.nowMs` / `historical` | 否 | 实时推理前沿控制：`historical: false` 时自动仅纳入已闭合分钟（`barEndMs + 60_000 <= nowMs`），防止读取未走完的当前分钟。 |
| `options.prevClose` | 建议 | 前收盘价，用于涨跌幅、除权缺口检测（`exDateJump`）和相对大盘 Alpha 计算。 |
| `options.layer1Context` | 否（见下） | `T-1` 及之前构造的 Layer-1 活跃弹性池与前 4 日 DNA 上下文（可使用 `extractLayer1StockFeatures` + `computeSingleDayDna` 生成）。 |
| `options.layer2BreadthSlots` | 否（见下） | 当日 `[0..t]` 全市场与分板块宽度序列（`mkt_valid_cnt`、`mkt_ret_eq`、`mkt_up_ratio`、`mkt_slope_15m` 等）。 |

### Layer-1 / Layer-2 缺失时的安全降级行为

- **未提供 `layer1Context` 或 `in_layer1_pool === false`**：M2 v7 买点主头安全跳过（`requireLayer1Pool: true`），**卖点主头与 Classic Rule V2 辅引擎完全正常运作**。
- **未提供 `layer2BreadthSlots`**：15 维 Layer-2 特征中性填充 `0.0`（绝不产生 `NaN`），午盘买点自动启用保守阈值抬升（`pmUnavailableThrBump`）。
- **除权除息跳空（`exDateJumpDetected === true`）**：自动屏蔽跨日 `T-1` 参考价与跨日 Alpha，回退当日首根有效开盘价。

---

## 开盘见软件更强版本 & 开源矩阵

本开源库定位为**透明可复现、零黑盒的日内做 T 基础框架**（MIT 协议、零运行时依赖，适合作为二次开发与策略研究的工程底座，你可以基于它自由接入任意 1 分钟行情源、替换特征或重新训练自己的模型）。

在 **[开盘见软件（网页端 & APP · kaipanjian.cn）](https://kaipanjian.cn)** 中，我们在此框架之上持续演进并内置了**更好用、能力更强的新一代在线版本**，无需自己搭建行情采集与特征管线即可开箱体验：

| 对比维度 | 本开源仓库 (`a-share-intraday-t0-m2`) | 开盘见软件内置新一代版本 ([kaipanjian.cn](https://kaipanjian.cn)) |
| --- | --- | --- |
| **适用人群** | 量化开发者、研究者（**适合作为基础框架**二次开发、回测、扩展因子） | 希望免部署、直接上手看盘辅助的实盘观察与复盘用户 |
| **模型与信号引擎** | 完整开源双引擎（M2 v7 208 维 GBDT + Classic Rule V2 纯规则共振） | **持续迭代的更强新一代模型**，更低滑点过滤与更稳健的极端行情风控 |
| **数据与特征维度** | 1 分钟 OHLCV + 可选日线 / 市场宽度（需自行接入数据源） | 全 A 股 5,000+ 股票开箱即看，融合**高频秒级盘口微观信号与全市场板块实时联动** |
| **交互与配套工具** | 代码库 + 6 组历史样例离线/网页回放终端 | 完整网页端 & 移动端 APP 工作台（实时分时信号、订单流、筹码分布一站式联看） |

*(注：无论开源框架还是开盘见软件内的增强版本，所有买卖点与指标均仅作为盘面参考辅助与量化研究工具，不构成投资建议。)*

也欢迎关注我们的开源矩阵：

- **[`a-share-intraday-t0-m2`](https://github.com/kaipanjian/a-share-intraday-t0-m2)**：A 股 1 分钟双引擎融合日内做 T 基础框架（M2 v7 GBDT + Classic Rule V2）· [在线回放终端 ↗](https://kaipanjian.github.io/a-share-intraday-t0-m2/)
- **[`orderflow-a-share-js`](https://github.com/kaipanjian/orderflow-a-share-js)**：A 股订单流足迹图、分时 3 秒大单球 & 20 日除权前复权筹码峰引擎 · [在线演练场 ↗](https://kaipanjian.github.io/orderflow-a-share-js/)
- **[`wyckoff-chip-js`](https://github.com/kaipanjian/wyckoff-chip-js)**：无未来函数威科夫量价结构 + 150 档 CYQ 筹码分布引擎 · [在线演练场 ↗](https://kaipanjian.github.io/wyckoff-chip-js/)
- **[`pine-script-js`](https://github.com/kaipanjian/pine-script-js)**：免费开源浏览器端 Pine Script v6 量化策略回测引擎 · [在线演练场 ↗](https://kaipanjian.github.io/pine-script-js/)

---

## 交流群与赞助支持

欢迎加入 **开盘见量化交流群** 一起交流 A 股日内 T+0 算法、订单流微观结构、威科夫量价与量化工程实践；如果这个开源项目帮到了你，欢迎点个 **Star ⭐** 或请作者喝杯咖啡 ☕！

<div align="center">

| 💬 微信交流群 · 开盘见量化交流群 | 💚 微信赞赏支持 | 💙 支付宝赞赏支持 |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/kaipanjian/.github/main/assets/wechat-group.png" alt="开盘见量化交流群二维码" width="210" /> | <img src="https://raw.githubusercontent.com/kaipanjian/.github/main/assets/sponsor-wechat.jpg" alt="微信赞赏支持" width="210" /> | <img src="https://raw.githubusercontent.com/kaipanjian/.github/main/assets/sponsor-alipay.jpg" alt="支付宝赞赏支持" width="210" /> |
| 扫码进群交流技术与策略<br/><sub>若群码过期，请提 Issue 或访问 [kaipanjian.cn](https://kaipanjian.cn)</sub> | 微信扫码请作者喝杯咖啡 ☕<br/><sub>感谢支持开源社区持续维护</sub> | 支付宝扫码请作者喝杯咖啡 ☕<br/><sub>感谢支持开源社区持续维护</sub> |

</div>

---

## 局限性说明与合规免责声明

1. **输入口径限制**：本模型仅使用 1 分钟 OHLCV + 可选日线/市场宽度输入，不包含 L2 逐笔委托、撤单队列或真实撮合盘口深度。
2. **滑点与交易成本**：模型输出的是基于 1 分钟闭合收盘价的信号点位，未内建实盘冲击成本、印花税、过户费、券商佣金与涨跌停排队成交失败模拟。
3. **市场结构漂移与 T+1 制度**：历史冻结权重基于 2020–2025 年样本训练与样本外验证；日内 T+0 仅适用于已有底仓的日内高抛低吸研究场景，不改变 A 股现货市场 T+1 交收制度。

> **免责声明**：本项目（包含全部源代码、冻结模型参数、校准表、示例与在线演示）仅供量化研究、特征工程学习、因果检验方法示范与学术/工程教学用途，不构成任何形式的证券投资建议、投资咨询、收益承诺或实盘交易指令。历史样本或样本外演示案例不代表未来实际收益，用户应自行评估风险并承担全部责任。

## 许可证

本项目基于 [MIT License](./LICENSE) 开源。
