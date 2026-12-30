<div align="center">

# ChemAgent

**面向药物化学与实验安全的垂类 AI Agent 及三层确定性评测闭环**  
*A chemistry AI agent with deterministic RDKit/PubChem tools and a 3-tier verifiable evaluation loop.*

[![Python 3.12+](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)](pyproject.toml)
[![RDKit](https://img.shields.io/badge/Chem-RDKit-009688)](pyproject.toml)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-Streamlit%20Cloud-FF4B4B?logo=streamlit&logoColor=white)](https://chem-agent-fmwcwv7qypbjctjdk3ran3.streamlit.app/)
[![Offline Tests](https://img.shields.io/badge/Offline%20Tests-160%20passed-2ea44f)](tests/)
[![Benchmark](https://img.shields.io/badge/Benchmark-92%20Items%20(0%20IK14%20Leak)-blue)](benchmark/QUOTA.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

[在线 Demo](https://chem-agent-fmwcwv7qypbjctjdk3ran3.streamlit.app/) · [中文长文](docs/TECH_BLOG_zh.md) · [English Post](docs/TECH_BLOG_en.md) · [评测规范](benchmark/RUBRIC.md) · [更新日志](CHANGELOG.md)

</div>

> [!TIP]
> **免 API Key 在线体验**：直接打开 [ChemAgent 交互工作台与 Badcase 实验室](https://chem-agent-fmwcwv7qypbjctjdk3ran3.streamlit.app/)，无需配置任何密钥即可运行本地化学工具、一键复算典型翻车案例，并查看 7 模型完整评测榜单。

ChemAgent 聚焦解决大模型在化学问答与分子分析中的三类高风险失效：**数值与物性编造**、**解释过程中的官能团与立体化学幻觉（MolReHallu）**，以及**纯文本 LLM-as-a-Judge 漏检结构错误并导致模型排名失真**。

仓库交付 **8 个确定性化学工具**、**92 题零 `InChIKey-14` 重合评测集**（另含 6 个离线故障注入场景）、**双分制统计评测底座（`rubric_v1.0`）**、**5 个只读校验原语驱动的工具增强型裁判（Tool-Augmented Verifier）**、**状态感知运行时来源追踪护栏（`ProvenanceGuard`）**、**无答案推理期自检闭环（Test-Time Verification）** 以及 **160 条全离线测试**。所有核心实验结论均可通过冻结快照与完整评测报告公开核验。

---

## 核心发现

- **挂载工具链带来显著净增益，且更快、更省**：在 30 题 `Holdout-v2` 同模型单变量对照中，启用 8 个化学工具使严审通过率由 `43.3%` 升至 **`86.7%`**（`+43.3 pp`，McNemar `p = 0.00235`），平均耗时反降 `17.7%`（`6.72s → 5.52s`），平均思考长度减少 `70.9%`，闲时单过题成本下降 `19.9%`。
- **自动客观分与过程忠实度存在显著落差**：`qwen4-35b-a3b` 在纯自动客观判分（Tier 1）高达 **`96.7%`**，但引入过程忠实度审阅（Tier 2）后暴露 9 例结构与规则幻觉（v0.7 首审 8 例 / `70.0%`，全 7 模型统一尺子后 9 例），同口径严审分骤降 `30.0 pp` 至 **`66.7%`**。
- **工具增强裁判修复排名失真且外推稳定**：为跨家族裁判挂载 5 个只读校验原语后，在 `Holdout-v2`（120 题标定）上纯 Tier 2 `κ` 由纯文本基线的 `0.387` 升至 **`0.705`**（优选路由；默认路由 `0.539`），误放率由 `72.2%` 降至 **`33.3%`** 并恢复排名顺序；零调参外推至全新未见 `Holdout-v3`（20 题 / 60 题次）仍保持 **`κ = 0.698`**，经逐字核验跨两代 180 题次累计真实误杀率为 **`0.0%`**。
- **运行时来源追踪护栏将持续故障记忆绕过归零（`v1.2a`）**：针对故障测试暴露的 `77.8% (7/9)` 记忆 SMILES 绕过，构建状态感知 `ProvenanceGuard`（288 条历史轨迹影子回放 **`0/324 (0.0%)` 真实误杀**），三阶段在线消融将穿透执行绕过压至 **`0.0% (0/9)`**、总严格通过率从 **`44.4%` 跃升至 `83.3% (+38.9 pp)`**（`glm-5.3-flash` 达 `6/6 = 100%`），总花费反降 `11.6%`（详见 [EVAL_REPORT_v1.2a](benchmark/EVAL_REPORT_v1.2a_provenance_guard.md)）。
- **无答案推理期自检击穿帕累托前沿并揭示“工具诱导自动化偏见”（`v1.2b`）**：对两家廉价小模型执行同模型配对 4-Arm 消融（180 题次全程 **`0` 回退 `Pass→Fail=0`**），`qwen4-35b-a3b + Self-Reflect` 从 `66.7%` 升至 **`83.3%`（`¥0.0105/过题`，1/6.3 成本打平旗舰 `glm-5.4`）**；发现朴素挂 RDKit 工具会诱发两家模型“见绿灯即停机”的自动化偏见，升级**结构化双轨强检（`tool_verify_v2`）**后，`glm-5.3-flash` 冲至 **`27/30 (90.0%)`（`¥0.0158/过题`，1/3 成本打平旗舰 `MiniMax-M4`）**（详见 [EVAL_REPORT_v1.2b](benchmark/EVAL_REPORT_v1.2b_test_time_verification.md)）。

### 典型案例解剖：为何数值全对却暗藏结构幻觉？

![Fluoxetine Case Anatomy](docs/assets/fluoxetine_case_anatomy.png)

---

## 实验结果

### 7 模型全谱系公平主榜（`Holdout-v2` 30 题 · 冻结 58 条快照）

3 个基线模型与无工具对照跑于 `2026-12-25`（v0.7），新增 4 个模型采用平衡拉丁方轮换扩评于 `2026-12-26`（v1.1，120/120 零报错）。全 7 模型按**统一同口径人工终审**与**统一工具增强裁判（`judge_v2.1`）**双尺子对称排榜，详细统计与边界声明见 [EVAL_REPORT_v1.1](benchmark/EVAL_REPORT_v1.1_holdout_v2_7model_spectrum.md) 与 [EVAL_REPORT_v0.7](benchmark/EVAL_REPORT_v0.7_holdout_v2_multimodel.md)。

| 排名 | 模型配置 | Tier 1 零否决 | 统一工具裁判 | 同口径人工严审 (95% CI) | 编造数 | 均耗时 | 单过题成本（元） |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **#1** | **`qwen4-max`**（high） | 30/30 | 30/30 (100%) | **29/30 (96.7%, 83.3%–99.4%)** | 1 | 9.67 s | 0.0682 |
| **#2** | **`MiniMax-M4`**（high） | 30/30 | 28/30 (93.3%) | **27/30 (90.0%, 74.4%–96.5%)** | 3 | 10.51 s | 0.0468 |
| **#3** | **`deepseek-flash`**（high） | 27/30 | 26/30 (86.7%) | **26/30 (86.7%, 70.3%–94.7%)** | 2 | **5.52 s** | 闲 **0.0100** / 忙 0.0200 |
| **#4** | **`glm-5.4`**（high） | 26/30 | 24/30 (80.0%) | **25/30 (83.3%, 66.4%–92.7%)** | 1 *(裁判 2)* | 10.76 s | 0.0660 |
| **#5** | **`glm-5.3-flash`**（high） | 30/30 | 25/30 (83.3%) | **23/30 (76.7%)** *(v0.7 首审 25/30)* | 7 | 12.79 s | 0.0067 |
| **#5** | **`qwen3.8-flash`**（thinking） | 26/30 | 23/30 (76.7%) | **23/30 (76.7%, 59.1%–88.2%)** | 5 | 12.02 s | 0.0093 |
| **#7** | **`qwen4-35b-a3b`**（high） | 29/30 | 23/30 (76.7%) | **20/30 (66.7%)** *(v0.7 首审 21/30)* | 9 | 7.51 s | **0.0048** |
| 对照 | `deepseek_no_tool`（无工具） | 17/30 | 15/30 (50.0%) | **13/30 (43.3%, 27.4%–60.8%)** | 7 | 6.72 s | 0.0125 |

> **关键观察**：`qwen4-max` 取得最高严审精度（`96.7%`，较 3B 激活 `qwen4-35b-a3b` 高 `+30.0 pp`）；`MiniMax-M4` 30 题总花费低 `36%`（单过题低 `31%`）稳居第二；`deepseek-flash` 延迟最短（`5.52 s`），闲时单过题成本约旗舰 `1/7`（忙时 `1/3.4`）；`glm-5.4` 相比 `glm-5.3-flash` 将人工终审编造数从 `7` 例降至 `1` 例（`-85.7%`），但路由零否决从 `30/30` 退至 `26/30`。工具增强裁判在新增 4 个模型的 120 题零调参外推中达成端到端 `κ = 0.889`（编造检测精确率 `88.9%`、召回率 `80.0%`）。

![ChemAgent v1.1 7-Model Pareto Frontier](docs/assets/pareto_7model_v1.1.png)

### v1.2 运行时护栏与推理期自检帕累托推移

在 `v1.1` 7 模型评测基础上，`v1.2` 将离线评测暴露的两类核心瓶颈闭环沉淀到运行时与推理期，全部实验零 API 报错、零代码魔改：

| 模块与实验 | 核心机制 | 关键前后对比（实测） | 详细报告 |
| :--- | :--- | :--- | :---: |
| **`v1.2a` `ProvenanceGuard`** | 会话级 Canonical SMILES 血缘台账 + 状态感知拦截文案（防 Retry Rebound） | 穿透执行绕过 **`77.8% → 0.0%`** · 故障严格通过率 **`44.4% → 83.3% (+38.9 pp)`** · 288 轨迹影子回放 **`0/324` 误杀** · 花费 **`-11.6%`** | [v1.2a 报告](benchmark/EVAL_REPORT_v1.2a_provenance_guard.md) |
| **`v1.2b` `qwen4-35b-a3b` TTV** | 同模型无答案自检 + Hard-Contradiction Gate（`Self-Reflect` vs `Tool-v1/v2`） | 严审 **`66.7% → 83.3% (+16.6 pp)`** · 零回退 `Pass→Fail=0` · 全成本 **`¥0.0105/过题`**（1/6.3 成本打平旗舰 `glm-5.4`） | [v1.2b 报告](benchmark/EVAL_REPORT_v1.2b_test_time_verification.md) |
| **`v1.2b` `glm-5.3-flash` TTV** | 双轨强检 `tool_verify_v2`（`text_rule_audit` + `structure_tool_audit` 破除自动化偏见） | 严审 **`80.0% → 90.0% (+10.0 pp)`** · 零回退 `Pass→Fail=0` · 全成本 **`¥0.0158/过题`**（1/3 成本打平旗舰 `MiniMax-M4`） | [v1.2b 报告](benchmark/EVAL_REPORT_v1.2b_test_time_verification.md) |

![ChemAgent v1.2b Test-Time Verification Pareto Shift](docs/assets/pareto_v1.2_ttv_shift.png)

### 剪刀差与工具增强裁判跨三轮实证

![Tier 1 vs Tier 2 Scissor Gap & Verifier Generalization](docs/assets/judge_evolution_v0.8_to_v1.1.png)

<details>
<summary><strong>展开查看：异构裁判校准详表（v0.8 → v0.9）与全新 Holdout-v3 样本外复验（v1.0）</strong></summary>

#### 1. 异构裁判标定对比（`Holdout-v2` 120 条人工金标准 · 100% 跨家族零自评）

对比纯文本异构裁判（v0.8，118 条有效解析、另 2 条 JSON 格式错剔除）与 5 工具增强型裁判（v0.9 标定集优选路由 `DS → GLM+Qwen, GLM → DS×2`；默认路由纯 Tier 2 `κ = 0.5389` / `FPR = 55.6%`）。完整记录见 [EVAL_REPORT_v0.8](benchmark/EVAL_REPORT_v0.8_tier3_judge_calibration.md) 与 [EVAL_REPORT_v0.9](benchmark/EVAL_REPORT_v0.9_tool_augmented_judge.md)。

| 校准维度 | v0.8 纯文本 (`N=118`) | v0.9 工具增强·优选路由 (`N=120`) | 变化 |
| :--- | :---: | :---: | :---: |
| JSON 解析成功率 | 118/120 (98.3%) | **120/120 (100%)** | 清零格式错 |
| 端到端严审 `κ` / 一致率 | `0.7042` / 89.0% | **`0.8330` / 93.3%** | `+0.1288` |
| 纯 Tier 2 子集 `κ` / 误放率 FPR | `0.3873` / `72.2%` | **`0.7049` / `33.3%`** | `+0.3176` / `-38.9 pp` |
| 过程编造召回率 `R` / `F1` | `22.7%` / `0.333` | **`54.5%` / `0.600`** | `R +31.8 pp` |
| 高危漏报 / 越界文本召回率 | `0.0%` / `100%` | **`100%` / `100%`** | 高危漏报全捕获 |
| 模型排序（人工：`DS 86.7 > GLM 83.3 > Qwen 70.0`） | 失真：`GLM 93.3 > Qwen 90.0 ≈ DS 89.7` | 恢复：`DS 86.7 > GLM 83.3 > Qwen 76.7` | 排名顺序完全恢复 |
| 真实误杀率（逐字复核全部假阴性） | `0.0%` | **`0.0%`**（另检出 2 例首审漏检缺陷） | 零真实误杀 |

#### 2. 全新 `Holdout-v3` 零调参样本外复验（20 题未见集 · 0 `IK14` 重合）

零行代码与 Prompt 修改直接外推至全新 20 题 `Holdout-v3`（跨集最大近邻 `0.5143`），完成 60 题次多模型盲测与 120 题次双裁判对比。完整记录见 [EVAL_REPORT_v1.0](benchmark/EVAL_REPORT_v1.0_holdout_v3_replication.md)。

| 复验维度（`Holdout-v3`, `N=60`） | 纯文本裁判 (`v1.1`) | 工具增强 (`v2.1`, 冻结金标准) | 工具增强 (`v2.1`, 复核真值) |
| :--- | :---: | :---: | :---: |
| 纯 Tier 2 `κ` / 误放率 FPR (`N=56`) | `0.6410` / `50.0%` | **`0.6978` / `33.3%`** | **`0.8140` / `28.6%`** |
| 端到端严审 `κ` / 一致率 (`N=60`) | `0.7955` / `95.0%` | **`0.8125` / `95.0%`** | **`0.8802` / `96.7%`** |
| 过程编造召回率 `R` / `F1` | `50.0%` (3/6) / `0.667` | **`66.7%` (4/6) / `0.727`** | **`71.4%` (5/7) / `0.833`** |
| 三模型排序（人工：`DS 90 > GLM 80 = Qwen 80`） | `DS 90 = GLM 90 > Qwen 85` | **`DS 90 > GLM 85 > Qwen 80`** | **`DS 90 > GLM 80 > Qwen 75`** |
| 跨两代累计真实误杀率（v2 + v3 共 180 题次） | `0.0%` | **`0.0%`**（另检出 1 例首审漏检计量错误） | **`0 / 180 = 0.0%`** |

</details>

---

## 系统架构与工程防线

```mermaid
flowchart LR
    Q["评测题面<br/>(物理题/答分离 · 0 IK14 泄漏)"] --> A["ChemAgent 主循环<br/>(冻结契约 · 不可变配置 · 熔断护栏)"]
    A <--> PG["ProvenanceGuard 中间件<br/>(Canonical SMILES 血缘台账 · 状态感知拦截)"]
    PG <--> T["8 个化学工具<br/>(RDKit 本地计算 + 产率 + PubChem 快照)"]
    A --> TTV["推理期无答案自检 (TTV)<br/>(同模型双轨强检 + 3 本地 RDKit + 硬冲突门控)"]
    TTV --> L["结构化轨迹与三阶段成本落盘"]
    L --> T1["Tier 1 确定性硬判<br/>(工具黑白名单 · 单向否决 · 客观事实)"]
    T1 --> T2["Tier 2 过程忠实度审阅<br/>(人工盲审金标准 / 4 类硬门禁)"]
    T1 --> T3["Tier 3 工具增强型裁判<br/>(100% 跨家族盲审 · 5 只读原语独立隔离)"]
    T2 --> R["双分制与统计报告<br/>(Wilson CI · McNemar · Cohen κ)"]
    T3 --> R
```

- **8 个确定性化学工具**（[`src/chem_agent/tools.py`](src/chem_agent/tools.py)）：覆盖 SMILES 校验、理化物性与 Lipinski、PubChem 名称查结构、Morgan 指纹相似度、化学计量反应产率、类药性 QED、PAINS 干扰筛查与 GHS 安全分级。盐型/多组分分子**不静默剥盐**，原样全片段计算并显式返回警告；标明 `Crippen MolLogP (RDKit)` 与未规范化互变异构口径；GHS 四态同构并返回全源最严高危及原始记录名；查无记录时诚实放行 `null`。
- **运行时来源追踪与推理期自检**（[`src/chem_agent/provenance.py`](src/chem_agent/provenance.py) · [`src/chem_agent/test_time_verify.py`](src/chem_agent/test_time_verify.py)）：前置 `ProvenanceGuard` 追踪用户输入与 `name_to_smiles` 可信 SMILES 血缘，杜绝上游故障下记忆结构穿透下游工具；后置 `Test-Time Verification` 以同模型无答案双轨强检（`text_rule_audit` + `structure_tool_audit`）配硬冲突门控与 3 个纯本地 RDKit 原语，零回退（`Pass→Fail=0`）推移小模型帕累托前沿。
- **5 个裁判侧只读校验原语**（[`src/chem_agent/judge_tools.py`](src/chem_agent/judge_tools.py)）：提供全分子体检（分子式、环元数、手性中心、20 类官能团 SMARTS 等）、双 SMILES 身份比对、任意 SMARTS 子结构证伪、PubChem 官方记录反查与 GHS 复查。全程零 `eval`/`exec`；裁判调用写入独立字段，与被测轨迹及 PubChem 快照物理隔离。
- **92 题防泄漏评测集与自动化门禁**（[`benchmark/QUOTA.md`](benchmark/QUOTA.md) · [`benchmark/RUBRIC.md`](benchmark/RUBRIC.md)）：包含 `Dev`（25 题）、`Holdout-v1`（17 题）、`Holdout-v2`（30 题）、`Holdout-v3`（20 题）及 6 场景离线故障集。由 [`tests/test_benchmark_integrity.py`](tests/test_benchmark_integrity.py) 自动守护 ID 唯一、题/答物理隔离、空 InChI 占位键黑名单及留出集零 `InChIKey-14` 重合。

---

## Streamlit 网页 Demo（免 Key 离线可玩）

在线访问：[https://chem-agent-fmwcwv7qypbjctjdk3ran3.streamlit.app/](https://chem-agent-fmwcwv7qypbjctjdk3ran3.streamlit.app/)（主入口 `app.py`，前 3 项模式完全无需 API Key）：

- **工具直测（免 Key）**：分子体检（Lipinski / QED / PAINS / 盐型预警）、互变异构相似度对照、4 位小数反应产率与 PubChem GHS 安全检索。
- **Badcase 实验室（免 Key）**：交互回放 4 例真实样本（氟西汀 6/7 翻车、`qwen3.8-flash` 伪造工具回放、`h3_a5_002` 裁判检出首审漏项、故障注入记忆 SMILES 绕过），支持**一键调用本地确定性工具（RDKit 与化学计量计算）现场复算证伪**。
- **7 模型榜单（免 Key）**：v1.1 公平主榜交互筛选、帕累托前沿图与三轮裁判校准演进图。
- **智能问答（可选 Key）**：在 `.env` 或部署 Secrets 中配置 `DEEPSEEK_API_KEY` 后，体验多步 Function Calling 问答与结构化轨迹卡片。

| 离线分子体检与盐型不静默剥盐预警（阿司匹林钠盐） | 互变异构相似度差异与口径显式披露（4-甲基咪唑） |
| :---: | :---: |
| ![ChemAgent Workbench](docs/assets/demo_workbench.png) | ![ChemAgent Tautomer Similarity](docs/assets/demo_tautomer.png) |

---

## 快速开始

环境要求：Python `>= 3.12` 与 [`uv`](https://docs.astral.sh/uv/)（`uv sync` 安装依赖需联网，随后的 160 条单测与前三大 Demo 模式 **100% 离线运行、零 API Key**）：

```bash
git clone https://github.com/Amaren-alt/chem-agent.git
cd chem-agent
uv sync
uv run pytest && uv run streamlit run app.py
```

如需运行在线问答或批量评测脚本（所有脚本均支持 `--dry-run` 预检，不消耗 API 额度）：

```bash
# 复制环境变量模板并填入 DEEPSEEK_API_KEY（Windows PowerShell 请使用 Copy-Item .env.example .env）
cp .env.example .env

# 预检 Holdout-v2 30 题横评配置与冻结快照
uv run python scripts/run_holdout_v2_benchmark.py --dry-run

# 预检 Tool-Augmented Verifier 裁判校准配置
uv run python scripts/run_judge_calibration.py --enable-verifier-tools --dry-run

# 预检 v1.2a 故障注入 ProvenanceGuard 护栏对照与 v1.2b 推理期自检消融
uv run python scripts/run_fault_injection_eval.py --enable-provenance-guard --dry-run
uv run python scripts/run_ttv_eval.py --modes self_reflect tool_verify_v2 --dry-run
```

---

## 文档、评测报告与目录结构

**深度技术长文**
- [中文长文：当化学 Agent 拿到 96.7% 自动分，却跌出 30 个百分点落差（含 v1.2 护栏与推理期校验）](docs/TECH_BLOG_zh.md)
- [English Post: When a Chemistry Agent Scores 96.7% Automatically Yet Hides a 30-Point Faithfulness Gap (incl. v1.2)](docs/TECH_BLOG_en.md)

**完整评测报告**
- [v1.2b · 无答案推理期确定性自检（Test-Time Verification）、自动化偏见与帕累托推移](benchmark/EVAL_REPORT_v1.2b_test_time_verification.md)
- [v1.2a · 状态感知运行时来源追踪护栏 `ProvenanceGuard` 闭环验证](benchmark/EVAL_REPORT_v1.2a_provenance_guard.md)
- [v1.1 · `Holdout-v2` 7 模型全谱系公平主榜与帕累托分析](benchmark/EVAL_REPORT_v1.1_holdout_v2_7model_spectrum.md)
- [v1.0 · `Holdout-v3` 20 题零调参样本外独立复验](benchmark/EVAL_REPORT_v1.0_holdout_v3_replication.md)
- [v0.9.5 · 离线 Mock 故障注入专项（瞬时恢复 vs 记忆 SMILES 绕过）](benchmark/EVAL_REPORT_v0.9.5_fault_injection_fail_closed.md)
- [v0.9 · Tool-Augmented Verifier 120 题标定与跨家族路由分析](benchmark/EVAL_REPORT_v0.9_tool_augmented_judge.md)
- [v0.8 · Tier 3 纯文本异构裁判双口径校准与“Tier 1 遮蔽效应”](benchmark/EVAL_REPORT_v0.8_tier3_judge_calibration.md)
- [v0.7 · 30 题 `Holdout-v2` 多模型基线与工具链净增益](benchmark/EVAL_REPORT_v0.7_holdout_v2_multimodel.md)
- [v0.6 · 25 题 Dev 集 2×2 正交单变量消融与顺位效应实证](benchmark/EVAL_REPORT_v0.6_dev_2x2_ablation.md)

<details>
<summary><strong>展开查看：仓库目录结构</strong></summary>

```text
chem-agent/
├── app.py                              # Streamlit 四模式 Demo（工具直测 / Badcase 实验室 / 7 模型榜单 / 智能问答）
├── .streamlit/config.toml              # Streamlit 浅色主题与无头部署配置
├── src/chem_agent/
│   ├── tools.py                        # 8 个化学工具 + PubChem 录制/回放快照与线程安全原子落盘
│   ├── agent.py                        # 多步工具循环、No-Tool 对照、熔断护栏与 ProvenanceGuard 挂载
│   ├── provenance.py                   # v1.2a 状态感知会话级 SMILES 来源追踪护栏中间件
│   ├── test_time_verify.py             # v1.2b 同模型无答案推理期自检（双轨强检 + 硬冲突门控）
│   ├── models.py                       # 深不可变 ModelProfile（DeepSeek / Qwen / GLM / MiniMax 思考档位与计费）
│   ├── eval_metrics.py                 # rubric_v1.0 双分制、单向否决、四层归因、Wilson CI / McNemar / κ
│   ├── judge_tools.py                  # 5 个裁判侧只读确定性 RDKit/PubChem 校验原语
│   ├── judge.py                        # 跨家族盲审裁判（v1.1 纯文本 & v2.1 Tool-Augmented Verifier）
│   └── showcase_data.py                # 7 模型榜单与 4 例 Badcase 离线结构化展示数据
├── scripts/                            # 批量评测、快照录制、裁判校准、TTV 消融与图表生成脚本（均支持 --dry-run）
├── benchmark/
│   ├── RUBRIC.md / QUOTA.md            # 评分细则 v1.0 与题库配额/防泄漏规范
│   ├── chem_bench_*.jsonl              # 92 题主评测集（Dev 25 + H1 17 + H2 30 + H3 20）+ 6 场景故障集
│   ├── snapshots/                      # 冻结 PubChem 快照、独立裁判快照与 Mock 故障注入快照
│   └── EVAL_REPORT_v*.md               # v0.2 – v1.2b 全套量化评测、消融与独立复验报告
├── docs/
│   ├── TECH_BLOG_zh.md / _en.md        # 中英文深度技术长文
│   └── assets/                         # 氟西汀案例解剖图、v1.1/v1.2 帕累托图、裁判演进图与 Demo 截图
├── tests/                              # 160 条全离线自动化测试与题库防泄漏门禁
└── CHANGELOG.md                        # v0.1 – v1.2 完整迭代日志
```

</details>

## License

本项目采用 [MIT License](LICENSE) 开源。
