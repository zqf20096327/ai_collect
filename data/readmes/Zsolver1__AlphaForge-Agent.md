<div align="center">

# AlphaForge-Agent

**一个能让研究因子真正参与选股的 A 股量化 Agent。**

回测新因子，预览它对个股评分和 Top-K 排名的影响，再决定是否上线，随时一键回滚。

<p>
  <a href="https://github.com/Zsolver1/AlphaForge-Agent/actions/workflows/ci.yml"><img src="https://github.com/Zsolver1/AlphaForge-Agent/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://www.python.org/downloads/"><img src="https://img.shields.io/badge/Python-3.9%2B-2563EB?style=flat" alt="Python 3.9+"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-059669?style=flat" alt="MIT License"></a>
  <a href="src/alphaforge/harness/mcp_server.py"><img src="https://img.shields.io/badge/MCP-FastMCP-6366F1?style=flat" alt="FastMCP"></a>
</p>

<p>
  <a href="#快速开始">快速开始</a> ·
  <a href="#因子研究闭环">因子研究闭环</a> ·
  <a href="#定位对比">定位对比</a> ·
  <a href="#cli-与-mcp">CLI &amp; MCP</a> ·
  <a href="#实测与工程验证">实测验证</a> ·
  <a href="#文档导航">文档导航</a>
</p>

<img src="docs/assets/hero.gif" alt="AlphaForge-Agent 产品演示：三栏工作台、反事实诊断与因子入池影响预览" width="100%" />

</div>

---

## 为什么选择 AlphaForge

- **研究因子真正驱动线上选股**：新因子经过无 `eval` AST 防前视校验、A 股实盘约束回测（T+1 / 分板块涨跌停 / 手续费）与 0.70 相关性墙去重后，先输出精确的 **Before / After 排名影响预览**，确认后再版本化上线，并支持任意历史版本一键回滚。
- **有据可查，支持现场反事实重算**：全链路按 `<= as_of_date` 因果截断行情；提供 6 项量化交易纪律检查、CGIR 同类短板替代与反事实问答（为什么第 1 名领跑 / 为何某股未入选 / 改选低波会换谁），数字由确定性引擎算出并通过 `{{E#}}` 回填。
- **零 API 锁定，5 秒离线试跑**：无需配置大模型密钥即可完整体验诊股、选股、因子回测、入池回滚与盘后日报；需要对话追问时，可接本地 Qwen/Ollama 或任意 OpenAI 兼容接口（兼容 `/v1/responses` 安全回退）及 FastMCP。

---

## 快速开始

仅需 `ui` 依赖即可在 5 秒内用内置合成行情跑通完整工作台（无需 API Key、无需下载外部数据）：

```bash
git clone https://github.com/Zsolver1/AlphaForge-Agent.git
cd AlphaForge-Agent
pip install -e ".[ui]"

# 生成固定种子合成演示包并启动现代 Web 工作台（默认 http://127.0.0.1:8000）
alphaforge demo --launch-ui --port 8000
```

如需本地拉取真实 A 股日线（`baostock` / `akshare`）、接入大模型追问、配置飞书/企微日报 Webhook 或远程鉴权，请参阅 [安装与配置指南](docs/CONFIGURATION.md)。

---

## 因子研究闭环

普通回测脚本止步于一张净值图，而普通 AI 诊股工具无法验证和沉淀新策略。AlphaForge-Agent 通过版本化 **`FactorRegistry`** 把研究与选股统一到同一份活跃池快照上：

<img src="docs/assets/factor-loop.svg" alt="因子研究到实盘选股闭环" width="100%" />

1. **预览即上线结果**：`POST /api/v1/factors/preview-impact` 与正式选股引擎共用同一套评分与权重逻辑，入池前就能看到选中个股得分变化、Top-K 新进/移出名单与组合相关性变化。
2. **统一门控防绕过**：无论是新因子准入还是历史因子重新激活（`PATCH`），均强制重跑 AST 安全检查、覆盖率门槛（≥ 75%）与 0.70 相关性墙，并发提交通过乐观锁（HTTP `409`）防覆盖。
3. **随时安全回滚**：每次变更写入不可变快照 `pool_revisions`，发现风格漂移时一键回滚即可恢复上线前排名。

<img src="docs/assets/impact-preview.png" alt="入池前影响预览（Before vs After）与活跃策略池版本回滚" width="100%" />

---

## 定位对比

| 项目 / 方案 | 数据与前视控制 | 因子回测与去冗余 | 入池前排名预览 | 版本化上线与回滚 | 交互 Web UI | MCP 协议 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **AlphaForge-Agent** | 因果截断 + AST 校验 | T+1/涨跌停 + 0.70 墙 | **支持（同源一致）** | **支持（一键回滚）** | 三栏工作台 | FastMCP |
| `daily_stock_analysis` | 实时行情与资讯 | — | — | — | 日报 / Web | — |
| `Qlib` | 专业量化数据管线 | 完整因子与模型框架 | — | — | — | — |
| `RD-Agent` | 自动化研发管线 | 因子/模型自动迭代 | — | — | 实验面板 | — |
| 通用大模型诊股助手 | 依赖外部检索/提示词 | — | — | — | 对话框 | 部分支持 |

<sub>注：上表基于各项目公开定位整理，未内置或超出其设计目标的项标为 <code>—</code>；各项目侧重点不同，AlphaForge 聚焦「轻量可复现的 A 股因子验证 → 选股联动闭环」。</sub>

---

## CLI 与 MCP

除 Web 界面外，所有确定性工具均可通过命令行或 FastMCP 直接调用：

```bash
# 1) 个股量化体检（严格截断至指定交易日）
alphaforge score 600519.SH --as-of latest

# 2) 同类短板升级推荐 & 盘后 Markdown 日报
alphaforge recommend --style defensive_value --anchor 000001.SZ --improve-dim volatility
alphaforge digest --style defensive_value --as-of latest

# 3) 启动标准 FastMCP Server 暴露全部确定性金融工具
pip install -e ".[mcp]" && python -m alphaforge.harness.mcp_server
```

<details>
<summary>查看 <code>alphaforge score 600519.SH --as-of latest</code> 真实输出节选</summary>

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

## 实测与工程验证

在两年真实 A 股行情（500 活跃标的，严格时间切分 OOS 窗口）上与 `Direct-RAG` / `ReAct` / `Reflexion` / `AlphaAgent` / `RD-Agent(Q)` 同底座盲测的摘要如下（完整 5 张明细表、图表、数据局限与复现命令见 [评测基准文档](docs/BENCHMARKS.md)）：

| 评测维度 | 核心结果 | 参照对比 |
| :--- | :---: | :--- |
| 拥挤 6 因子池挖掘 (`CrowdedPool-OOS-10`) | 扣费净夏普 **`2.39`** · 过墙率 **`100%`** | 最大回撤 `2.8%`（vs `Offline-SFT` 过墙 `0%` / 回撤 `7.5%`） |
| 多跳诊股与合规防守 (`HardAgent-OOS-18`) | `FActScore-F1` **`91.2%`** · 违约 **`0.0%`** | `pass@1` `88.9%`（vs `ReAct 0%` / `Reflexion 16.7%`） |
| 6 路 CGIR + MMR 组合去雷同（32 截面） | 两两相关性 **`-58.7%`** (`0.356 → 0.147`) | 全市场 `NDCG@5 +18.6%`，目标短板平均抬升 `+30.8%` |
| 20% 错误记忆注入抗毒自愈 | 毒丸复用 **`0.0%`** · 未见风格 **`90.0%`** | `3/3` 准入前拦截（vs `Reflexion` 29 步未恢复） |

- **自动化回归测试**：CI 默认运行 `ruff` 与 `pytest`（当前 **28 项测试通过**），覆盖未来扰动不变性、Preview → Admit → Rollback 一致性、乐观锁 `409`、SSRF/CORS/Bearer 鉴权、密钥防外泄与 `/v1/responses` 回退计数。

---

## 文档导航

| 文档 | 内容说明 |
| :--- | :--- |
| [系统架构与目录结构](docs/ARCHITECTURE.md) | 总体四层架构图、FactorRegistry 单一事实源设计与完整代码目录 |
| [样本外实测基准](docs/BENCHMARKS.md) | 5 张完整 OOS 评测表、归因审计图、复现命令与数据口径/局限披露 |
| [安装与配置指南](docs/CONFIGURATION.md) | 按需依赖安装、本地真实 A 股拉取、LLM / `/v1/responses` 接入与安全环境变量 |
| [演进路线图](ROADMAP.md) | 已完成里程碑（含 Phase 1 安全加固与 Phase 2 因子池闭环）及后续规划 |
| [安全策略](SECURITY.md) | 漏洞私密上报方式、内置安全边界（SSRF / 鉴权 / 密钥）与公网部署说明 |

---

## 免责声明与开源许可

- 本项目全部评分、交易纪律检查、榜单排序与历史回测仅用于量化研究、复盘与工程学习，**不构成任何投资建议**；防前视校验与回归测试通过不等同于消除所有实盘偏差或生产级安全认证。
- 代码基于 [MIT License](LICENSE) 开源；仓库仅内置纯合成演示数据，不分发任何第三方真实行情。
