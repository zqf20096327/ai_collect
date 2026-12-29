# amazon-ad-optimizer-v2

**亚马逊广告优化 Agent Skill · 第二版（达标率驱动）**

> 以「转化率是否达标」为唯一核心判据的亚马逊广告优化流程：先定目标、立参考线，判清是不是广告的问题，最后才动钱。
>
> 覆盖 **SP / SB / SD**；自动与手动活动同一套处置规则；所有调整落到运营提供的**总批量报表**上。

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Skill Format](https://img.shields.io/badge/format-SKILL.md-111111)](#)

---

## 它解决什么

绝大多数广告优化卡在「看到 ACOS 高就调价」——但 ACOS 高不高，取决于目标；一个波动是噪音还是病灶，取决于样本；一个词能不能否，取决于它是不是核心词。

这个 skill 把这些判断拆成一条可走完的流程，并且立了几条硬规矩：

- **目标先问**：运营下达，不答默认「控亏」
- **唯一判据**：转化率是否达标（参考 CVR 有来源，拿不到写「待补基线」，不许估）
- **样本闸**：`最少点击数 = ceil(1 ÷ 参考CVR)`（10% → 10 次，20% → 5 次）——没过闸只能写「样本不足」，不许说「不转化」
- **核心词永不否**：竞品流量词交集 ∩ ABA 排序前 3 → 报告单列，不否
- **否词人拍板**：机器给「具体原因 + 具体方案」，不给一句「不达标」了事
- **缺数据就留空**：写「待补」，不模拟、不编造
- **一切对比量化**：前 50 主图分布、前 10 价格带、关联度三项占比

## 流程（合并后 12 步）

```
0  定目标（运营下达；不答默认控亏）
1  立参考线 + 过样本闸（ceil(1/参考CVR)）
2  判真假（BSR 最小类目 + 3/7/14 天 + 自然位 / 竞品位次）
3  【旧版】全量四维评分排序 + 三路径分诊（只排序，不直连动作）
4  选词（品类一致率 / 核心词 / 关联度）
5  看承接（前 50 主图 / 前 10 价格带）
6  调价（连 2 轮 100% 花完 → 降 10% → 之后 20%；跑不完回档 → +10%）
7  加量（预算 5/10/20/50/100 档；位置溢价 +20%、先首页）
8  回溯（≤3 轮；掉 50% 进观察；连 3 轮不达标升级给人）
9  否词（人拍板；按活动匹配方式定否定类型；核心词不否）
10 拓词（好词根 → AB/AC；建议 CPC × 75%）
11 【旧版】Bulk 落地 + 归档（官方模板 / 快照双通道、FR1~FR12）
```

## 目录

```
amazon-ad-optimizer-v2/
├── SKILL.md                         主文档：流程 + 铁律 + 规则速查 + 输出规范
├── config/
│   ├── ad-optimizer.config.json     主配置：阈值 / 档位 / 优先级 / 开关
│   ├── CONFIG.md                    配置字段字典（含义、来源、能不能改）
│   └── round-input.template.json    单轮输入模板
├── references/
│   ├── 01-objective-and-baseline.md 目标、参考线、样本闸
│   ├── 02-problem-judgment.md       BSR / 3-7-14 / 自然位
│   ├── 03-keyword-and-expansion.md  选词、核心词、关联度、拓词
│   ├── 04-landing-competition.md    承接力七要素
│   ├── 05-bid-budget-premium.md     调价、预算、位置溢价
│   ├── 06-retro-escalation.md       回溯、观察期、升级单模板
│   ├── 07-negation.md               否定规则、词根链防误杀
│   ├── 08-action-library.md         建议动作库 A01~A17
│   ├── 09-data-and-reports.md       最小报表集与口径
│   ├── 10-combined-model.md         两版合并运行手册（双轨标签矩阵）
│   ├── legacy-scoring-rules.md      旧版四维 100 分评分（只排序）
│   ├── legacy-analysis-logic.md     旧版三路径分诊 + 竞品七维度
│   └── legacy-bulk-ops.md           旧版 Bulk 闭环（执行层）
└── scripts/
    ├── rule_engine.py               规则引擎（纯标准库）
    └── generate_excel_report.py     旧版评分 Excel 报告（需 pandas / openpyxl）
```

## 规则速查

| 项目 | 规则 |
|---|---|
| 样本闸 | `ceil(1 ÷ 参考CVR)`：10% → 10 次点击；20% → 5 次 |
| 达标 | CVR ≥ 参考线；较自身基线掉 **50%** 进观察期；连续 **3 轮**不达标 → 升级给人 |
| 真假问题 | 最小类目节点的 BSR；3 / 7 / 14 天全维度铺开；排名没动但广告差 → 多半不是广告问题 |
| 核心词 | 竞品流量词交集 ∩ ABA 排序前 3 → 永不否，只在报告里单列 |
| 竞品定义 | 5 个卖点中 ≥3 个功能一致 + 图里卖点 ≥3 点一致 |
| 品类一致率 | 前 10（可放前 40，剔除广告位）同品占比；**实测，不是硬线** |
| 调价 | 100% 花完日预算连续 2 轮 → 下轮 CPC −10%（之后每轮 −20%）→ 降到「跑不完」停手；跑不完 → 回档一档；还跑不动 → 当前价 +10% 反复到跑完；临界点固化为恒定出价 |
| 一轮 | 1 天 / 3 天 / 7 天（运营设定，最长 7 天）；「花完预算」= 100% |
| 加预算 | 转化率达标 + 预算跑不完 → 5 / 10 / 20 / 50 / 100 美元档；低确定性从 5 起，高确定性 10~20 |
| 位置溢价 | 每次 +20%；先测首页；前提是连续 3 轮关键词达标 |
| 拓词出价 | 建议 CPC × 75%；无参考 → 账户平均 CPC 起测 |
| 回溯窗口 | 1 天轮 → 近 14 天；3 天轮 → 近 14 天；7 天轮 → 近 21 天（天数封顶优先） |

## 快速开始

1. 把 `amazon-ad-optimizer-v2/` 放进你的 skills 目录（WorkBuddy：`~/.workbuddy/skills/`；Claude Code / Codex 按其技能目录放）。
2. 打开会话时先读 `config/ad-optimizer.config.json`，并问一句本轮目标（不答默认 `cost_control`）。
3. 每轮开新单时复制 `config/round-input.template.json`，填入目标、轮长、参考 CVR、五张报表路径。
4. 用 `scripts/rule_engine.py` 做基础判定：

```bash
python scripts/rule_engine.py gate --cvr 0.10
python scripts/rule_engine.py classify --clicks 6 --orders 0 --ref 0.10
python scripts/rule_engine.py bid --full-rounds 2 --drop-count 0
python scripts/rule_engine.py budget --confidence high
python scripts/rule_engine.py selftest
```

## 最小报表集（5 张）

| 报表 | 用途 |
|---|---|
| 搜索词 | 找词、过样本闸、定判定 |
| 投放 | 看匹配方式 → 定否定类型 |
| 位置 | 首页 / 商品页 / 其余位置效率 → 位置溢价 |
| 预算 | 活动×日预算与消耗率 → 是否 100% 花完 |
| 总批量报表 | **所有修改的落点** |

外部数据：西柚 / 第三方 / 运营给数（参考 CVR、竞品均值）。**拿不到写「待补」，不许估。**

## 配置与待补

改参数只改 `config/ad-optimizer.config.json`，字段说明见 `config/CONFIG.md`。
值是 `null` 的字段表示「尚未定死，遇到写待补」——目前有：

- 位置溢价的**回收规则 / 封顶 / 换下一个位置的条件**
- 回溯「3 轮」与「1 天轮看 14 天」的冲突 → 默认天数封顶优先
- ASIN / 商品投放的否定细则、SB / SD 的后台列名与匹配方式差异

## 与旧版的关系

本包已并入旧版 `amazon-ad-optimizer` 的三个能力层：

| 层 | 谁干 | 说明 |
|---|---|---|
| 排序 / 分诊 | 旧版四维评分 + 三路径 | S/A/B/C/D 与路径 A/B/C，**只排序**，不直连动作 |
| 决策 / 动作 | v2 规则 | 达标判定、调价 / 加预算 / 位置 / 否词 / 拓词 / 升级单 |
| 执行 / 归档 | 旧版 Bulk 闭环 | 官方模板 / 快照双通道、FR1~FR12、逐格校验、归档底账 |

旧版「等级 → 处置」直连（如 D 级 → 暂停/否定）**已停用**：一个 D 级如果是核心词，不否；是否否还要过样本闸、关联度和人拍板。详见 `references/10-combined-model.md`。

## 它明确不做

- 不按 ACOS 单一数字打等级当动作依据，不做「评分好看」的优化
- 不自动否词、不自动砍核心词
- 不模拟或补写缺失的转化率、销量、搜索量
- 不在缺目标的情况下下「高了 / 低了」的结论

## 依赖

- 主体流程：纯 Markdown，任意支持 `SKILL.md` 的 Agent 可读
- `scripts/rule_engine.py`：Python 3.9+，标准库
- `scripts/generate_excel_report.py`：`pandas`、`openpyxl`

## License

MIT © 2026 swh0309
