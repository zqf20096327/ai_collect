# DeepEquity

**基于 LangChain 1.3 与 Investment Master 研究规范的可审计投资研究 Agent。**

[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](pyproject.toml)
[![LangChain 1.3](https://img.shields.io/badge/LangChain-1.3-1C3C3C)](pyproject.toml)
[![OpenAI Compatible](https://img.shields.io/badge/Gateway-OpenAI%20Compatible-412991)](.env.example)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

输入研究问题与显式标的代码，DeepEquity 会按固定投资研究方法论检索并精读一手公开资料、执行确定性财务/估值/净值计算、持久化全部原始窗口与工作笔记，生成九章中文 Markdown 投资研究报告（`report.md`），并支持运行独立的结构化评审（`deepequity-review`）输出 `review.json` 与 `review.md`。

当前支持 **美股上市公司（US Stock）** 与 **中国场外公募基金（CN OTC Fund，覆盖 5 类子类型）**。

---

## 为什么做这个项目（核心工程特性）

- **可追溯的证据边界**：搜索结果仅作为发现线索，不能直接引用；所有引用 URL 必须来自实际读取并持久化到 `sources.jsonl` 的正文窗口；全链路按截止日（`--as-of`）过滤未来信息，HTTP 抓取具备 SSRF 公网校验与响应体上限控制。
- **确定性财务与估值计算，拒绝模型心算**：
  - **美股**：自动拉取 SEC EDGAR 披露列表与 XBRL `CompanyFacts` 结构化财报（支持 `us-gaap` / `ifrs-full` 跨标签聚合与主币种锁定），提供 Pydantic 严格校验的 `calculate_dcf`（含 3×3 WACC/永续增速敏感性矩阵）、`calculate_valuation_multiples` 与 `calculate_financial_ratios`，统一落盘 `stock_data.json`。
  - **中国场外基金**：Python 独立计算净值收益、最大回撤、恢复天数、年化波动与官方同期间基准核对，自动插入第六章规范绩效表与 A/C 费用情景表；支持内存文字 PDF 分页/关键词阅读，并可选接入同花顺金融 API 富化结构化持仓、分红、多期配置、持有人与指数历史数据。
- **LangChain 1.3 原生编排与硬预算控制**：研究阶段采用 `create_agent` + 自定义 `AgentMiddleware` 栈（预算与收尾期动态切换工具集、超长工具上下文自动裁剪、工具异常脱敏、空回复防早停）+ `BaseCallbackHandler` 观测统计；合成阶段支持流式落盘、上下文体量守门、截断检测与一次自动修复；外层由独立进程监督器强制执行墙钟总时限。
- **独立结构化评审（`deepequity-review`）**：基于 `with_structured_output(StructuredReview, method="function_calling")` 单次无工具调用审阅已保存的运行产物，同时输出机读 `review.json` 与确定性渲染的三章节 `review.md`；审阅基金报告前由 Python 对 `nav-<code>.json` 独立复算并核对 `fund_data.json` 一致性。

---

## 快速开始

### 1. 环境准备

需要 **Python 3.11+**（仓库锁定 3.12）与 **[uv](https://docs.astral.sh/uv/)**。在项目根目录同步锁定依赖：

```powershell
uv sync --locked
```

### 2. 配置 `.env`

将 [.env.example](.env.example) 复制为本地 `.env` 并填写对应凭据（程序不会自动隐式加载 `.env`，运行时需显式传 `--env-file .env` 或使用系统环境变量）：

```dotenv
# 以 DeepSeek 官方 OpenAI 兼容网关为例
DEEP_EQUITY_MODEL=openai:deepseek-flash
OPENAI_API_KEY=你的_API_Key
OPENAI_BASE_URL=https://api.deepseek.com/v1
TAVILY_API_KEY=你的_Tavily_Key
SEC_USER_AGENT=DeepEquity your_email@example.com

# 可选：若想在最终写报告和评审阶段关闭思考链以提速或防低配额模型截断，可设为 disabled
# DEEP_EQUITY_STRUCTURED_THINKING=disabled

# 可选：同花顺金融数据 API Key（用于中国基金结构化富化；未配置自动降级回免费公开源）
# HITHINK_FINANCE_API_KEY=
```

| 环境变量 | 必填 | 说明 |
| --- | --- | --- |
| `DEEP_EQUITY_MODEL` | 推荐 | OpenAI 兼容模型标识，须带 `openai:` 前缀（默认 `openai:deepseek-flash`） |
| `OPENAI_API_KEY` | **必填** | OpenAI 或兼容网关 API Key |
| `OPENAI_BASE_URL` | 可选 | 第三方 OpenAI 兼容网关地址（如 `https://api.deepseek.com/v1`）；留空走 OpenAI 官方地址 |
| `TAVILY_API_KEY` | **必填** | 网页检索凭据 |
| `SEC_USER_AGENT` | 美股必填 | SEC EDGAR 访问标识，格式须同时包含应用名和联系邮箱 |
| `HITHINK_FINANCE_API_KEY` | 可选 | 同花顺金融 REST API Key，用于基金档案/分红/持仓/多期配置/持有人与追踪指数历史数据 |
| `DEEP_EQUITY_STRUCTURED_THINKING` | 可选 | 默认 `provider_default`；设为 `disabled` 时在第三方兼容网关的合成与评审阶段附带 `extra_body={"thinking": {"type": "disabled"}}` |

### 3. 运行第一份研究报告与独立评审

**研究美股公司（以 Apple 为例）：**

```powershell
uv run --locked deepequity "完整研究 Apple 的基本面与投资情况" --ticker AAPL --env-file .env
```

**研究中国场外基金（以易方达沪深 300 ETF 联接 A 为例）：**

```powershell
uv run --locked deepequity "完整研究易方达沪深300ETF联接A，未知资料明确保留为缺口" --target-type fund --fund-code 110020 --fund-type etf_feeder --share-class A --env-file .env
```

**对已完成的运行目录执行独立结构化评审：**

```powershell
uv run --locked deepequity-review "data/runs/stock/2026-12-29-AAPL" --env-file .env
```

---

## 使用指南

### 美股公司研究（`--target-type stock`）

必须显式传入 `--ticker`（不会仅凭问题中的公司名猜测代码），默认市场为 `US`、范围为 `full`：

```powershell
uv run --locked deepequity "完整研究 NVIDIA 的基本面与投资情况" --ticker NVDA --env-file .env
```

运行启动阶段会自动调用 SEC EDGAR 披露发现与 XBRL `CompanyFacts` 接口作为结构化财务基线，研究阶段结合 10-K/10-Q/8-K 正文、日期化行情与行业资料，并通过 `calculate_dcf`、`calculate_valuation_multiples`、`calculate_financial_ratios` 完成估值计算，最终在输出目录同时生成 `report.md` 与 `stock_data.json`。

### 中国场外基金研究（`--target-type fund`）

必须显式指定 `--fund-code`（6 位数字，保留前导零）、`--fund-type` 与 `--share-class`（须与代码对应，不能用 A 类代码查 C 类）。程序会在调用模型前先核验基金代码、子类型、份额与净值身份，冲突时直接停止。

支持 5 类基金子类型：`passive_index`（被动指数）、`etf_feeder`（ETF 联接）、`enhanced_index`（增强指数）、`mixed`（混合）、`bond`（债券）。

<details>
<summary>展开查看 5 类基金子类型的完整命令模板</summary>

```powershell
# 1. 被动指数基金（passive_index）
uv run --locked deepequity "完整研究华夏沪深300ETF联接A或被动指数基金，未知资料保留缺口" --target-type fund --fund-code 000051 --fund-type passive_index --share-class A --env-file .env

# 2. ETF 联接基金（etf_feeder）
uv run --locked deepequity "完整研究易方达沪深300ETF联接A，未知资料明确保留为缺口" --target-type fund --fund-code 110020 --fund-type etf_feeder --share-class A --env-file .env

# 3. 增强指数基金（enhanced_index）
uv run --locked deepequity "完整研究易方达沪深300指数精选增强A，核对增强效果、跟踪风险和重要缺口" --target-type fund --fund-code 010736 --fund-type enhanced_index --share-class A --env-file .env

# 4. 混合基金（mixed）
uv run --locked deepequity "完整研究财通成长优选混合C，核对实际资产配置、经理、份额历史和重要缺口" --target-type fund --fund-code 021528 --fund-type mixed --share-class C --env-file .env

# 5. 债券基金（bond）
uv run --locked deepequity "完整研究中信保诚稳达债券C，核对利率、信用、杠杆、分红和重要缺口" --target-type fund --fund-code 006178 --fund-type bond --share-class C --env-file .env
```

</details>

### 独立结构化评审（`deepequity-review`）

生成报告不会自动触发评审；需要时对任意历史运行目录单独运行（也可使用 `uv run --locked python -m research_agent.review "<run_dir>"`）：

```powershell
uv run --locked deepequity-review "data/runs/fund/<run_id>" --env-file .env
```

- **单次、无工具、无联网**：只读取原运行目录的 `inputs.json`、最终 `report.md`（或 `--report` 指定文件）、去重后的 `sources.jsonl`、`notes.md`、股票的 `stock_data.json` 或基金的 `fund_data.json` + `nav-<code>.json`，不读凭据、日志或旧审阅意见，也不修改原报告与原 `result.json`。
- **基金净值 Python 独立审计**：对 `nav-<code>.json` 由 Python 独立重算各区间收益、年化、回撤、波动与分红事件日，与 `fund_data.json` 交叉比对后生成紧凑的 `nav_audit` 摘要传入评审（不再向模型倾倒数千条原始净值行）。
- **结构化产物**：通过 `with_structured_output(StructuredReview, method="function_calling")`（单次最多输出 `16384` token）同时写出 `reviews/<review_id>/review.json`（含 `verdict`、最多 5 条分级问题 `blocking / major / minor`、`nav_audit`）与确定性渲染的 `review.md`。
- **常用参数**：`--model openai:<模型名>` 临时覆盖本次评审模型；`--report <文件名.md>` 消除多份报告歧义；`--max-input-chars <整数>` 显式调整输入字符上限（默认 `400000`，最高 `2000000`，超限在调用模型前拒绝且绝不静默截断）。

### 常见问题排查

- **抓取全部报 `unsafe_url`、`source_reads: 0`**：如果你本机代理开启了 **TUN + Fake-IP 模式**（如 Clash / Mihomo 默认把公网域名解析成 `198.18.0.0/15`），SSRF 公网校验会将其拦截为非公网 IP。请将代理 DNS 切换为 `redir-host` 或关闭 TUN 模式后重试。
- **合成或评审输出空正文 / 触发 `output_truncated` / 接口报 `max_tokens` 超限**：思考过程与最终正文共用单次 `max_tokens` 上限。若使用默认开启思考链的兼容模型仍触发截断或希望提速，可在 `.env` 中设置 `DEEP_EQUITY_STRUCTURED_THINKING=disabled`；若切换到单次输出上限较小的其他模型（如仅支持 8K/16K 输出的网关模型），请在 `.env` 中将 `DEEP_EQUITY_MAX_OUTPUT_TOKENS` 下调至目标模型允许范围内。

---

## 系统架构与代码分层

```mermaid
flowchart TD
    User["CLI 输入: 问题 + 标的代码 + 截止日期"] --> CLI["cli.py / config.py"]
    CLI --> Sup["进程监督器 runtime/supervisor.py"]
    Sup --> Session["会话协调 session.py"]
    Session --> Skill["Skill 校验加载 runtime/skill_loader.py"]
    Session --> Adapter["领域适配器 domains/ (USStockAdapter / CNFundAdapter)"]
    Session --> Model["OpenAI 兼容模型工厂 agent/model.py"]

    Adapter --> Research["研究阶段 agent/research.py (LangChain 1.3 create_agent)"]
    Model --> Research
    Skill --> Research
    Research <--> MW["AgentMiddleware 栈 agent/middleware.py + 回调 callbacks.py"]
    Research <--> Tools["领域工具集: SEC/XBRL/DCF 或 东财/PDF/同花顺/净值"]

    Tools --> Artifacts["持久化中间产物: sources.jsonl / notes.md / stock_data.json / fund_data.json"]
    Artifacts --> Synth["流式合成与修复 agent/synthesis.py"]
    Model --> Synth
    Synth --> Post["领域后处理 + 结构/引用校验 runtime/reporting.py"]
    Post --> Report["最终产物 report.md + result.json"]

    Report -. "按需独立触发" .-> Review["独立结构化评审 review/reviewer.py"]
    Artifacts -. "含 Python NAV 独立复算" .-> Review
    Review --> RevOut["reviews/<id>/review.md + review.json"]
```

| 模块 / 文件 | 职责与依赖边界 |
| --- | --- |
| [cli.py](research_agent/cli.py) / [config.py](research_agent/config.py) | CLI 参数校验与路由 / `Settings`、`SecretStr` 凭据隔离、`ResearchBudget` 原子配额与异常类型 |
| [session.py](research_agent/session.py) | 协调单次研究会话：通过 `TargetAdapter` 加载 Skill、初始化模型与工具、编排研究与合成并原子落盘 |
| [agent/](research_agent/agent/) | LangChain 1.3 核心编排：OpenAI 兼容模型工厂 [model.py](research_agent/agent/model.py)、`create_agent` 研究入口 [research.py](research_agent/agent/research.py)、中间件栈 [middleware.py](research_agent/agent/middleware.py)、回调统计 [callbacks.py](research_agent/agent/callbacks.py)、流式合成与体量守门 [synthesis.py](research_agent/agent/synthesis.py)、连接异常分类 [errors.py](research_agent/agent/errors.py) |
| [runtime/](research_agent/runtime/) | **零 LLM/SDK 依赖**的纯 Python 运行底座：进程树超时监督 [supervisor.py](research_agent/runtime/supervisor.py)、九章结构与已读 URL 校验 [reporting.py](research_agent/runtime/reporting.py)、Skill 快照 SHA-256 校验 [skill_loader.py](research_agent/runtime/skill_loader.py)、原子 JSON 写入 [storage.py](research_agent/runtime/storage.py) |
| [sources/](research_agent/sources/) | 通用取材基础设施：SSRF 防护与 IPv4 优先故障转移 [http.py](research_agent/sources/http.py)、同花顺 REST 客户端 [hithink.py](research_agent/sources/hithink.py)、Tavily 搜索 [web_search.py](research_agent/sources/web_search.py)、内存文字 PDF 提取 [pdf.py](research_agent/sources/pdf.py)、日期解析 [dates.py](research_agent/sources/dates.py)、共享工作区 [workspace.py](research_agent/sources/workspace.py) |
| [domains/us_stock/](research_agent/domains/us_stock/) | 美股适配器 [adapter.py](research_agent/domains/us_stock/adapter.py)、SEC EDGAR 披露发现与 XBRL `CompanyFacts` [sec.py](research_agent/domains/us_stock/sec.py)、确定性 DCF/估值倍数/财务比率计算器 [valuation.py](research_agent/domains/us_stock/valuation.py)、工具集 [tools.py](research_agent/domains/us_stock/tools.py) 与提示词 |
| [domains/cn_fund/](research_agent/domains/cn_fund/) | 中国场外基金适配器 [adapter.py](research_agent/domains/cn_fund/adapter.py)、五类子类型配置 [types.py](research_agent/domains/cn_fund/types.py)、安全解析 [parser.py](research_agent/domains/cn_fund/parser.py)、净值与基准核对计算 [metrics.py](research_agent/domains/cn_fund/metrics.py)、确定性绩效/费用插表 [reporting.py](research_agent/domains/cn_fund/reporting.py)、工具集与提示词 |
| [review/](research_agent/review/) | 独立单次结构化评审 CLI [reviewer.py](research_agent/review/reviewer.py)、Pydantic 评审模型与渲染器 [schema.py](research_agent/review/schema.py) 及股票/基金规则 [rules/](research_agent/review/rules/) |

---

## 产物目录与参考文档

每次运行默认在 `data/runs/<stock|fund>/<YYYY-MM-DD-代码>/` 创建独立目录（同日对同一标的多次运行会自动递增后缀 `-2`、`-3`，不会覆盖历史记录）：

```text
data/runs/<stock|fund>/<YYYY-MM-DD-代码>/
├── report.md            # 通过结构与已读引用检查后的最终九章报告（末尾附 UTC+8 读取来源清单）
├── report.draft.md      # 首次流式合成草稿
├── report.repair.md     # 需要修复时生成（最多一次）
├── sources.jsonl        # 实际返回给模型的原文读取窗口、URL 与日期元数据
├── notes.md             # 研究笔记与工具计算记录
├── stock_data.json      # 仅股票（有结构化数据时）：SEC XBRL CompanyFacts 与 DCF/倍数/比率计算结果
├── fund_data.json       # 仅基金：身份档案、净值指标、基准核对、同花顺富化、费用情景与缺口
├── nav-<code>.json      # 仅基金：截止日前原始净值观测序列，供离线与评审 Python 独立复算
├── inputs.json          # 本次输入、Skill 哈希与不含密钥的公开配置
├── result.json          # 状态、调用次数、token 统计、错误与检查结果
├── events.jsonl         # 全流程结构化诊断事件流
├── worker.log           # Worker 进程日志
└── reviews/             # 独立评审产物（每次评审另建独立子目录，不改写原产物）
    └── <review_id>/
        ├── review.md    # 结构化审阅确定性渲染的三章节 Markdown
        ├── review.json  # 结构化 verdict / issues / blocking 计数 / nav_audit
        └── result.json  # 评审状态、token、材料哈希与规则哈希
```

| 状态 | 含义（研究运行 / 独立评审） |
| --- | --- |
| `generated` / `completed` | 已通过基本结构与引用检查并写出最终文件；**不代表人工质量验收通过**，`quality_accepted` 默认保留为 `null` |
| `partial` | 交付未完整完成（例如触发截断或二次检查仍有错误），已保留 `sources.jsonl`、`notes.md` 与草稿 |
| `failed` | 运行失败，查看 `result.json` 中的 `errors` 与已保留材料 |

<details>
<summary>展开查看完整 CLI 参数与全部环境变量参考</summary>

#### `deepequity` CLI 参数

| 参数 | 股票研究 | 基金研究 | 说明与默认行为 |
| --- | --- | --- | --- |
| `"研究问题"` | **必填** | **必填** | 位置参数，描述本次研究任务 |
| `--ticker` | **必填** | 不可填 | 显式美股代码（如 `AAPL`、`NVDA`） |
| `--target-type` | 可选（默认 `stock`） | **必填**（`fund`） | `stock` 或 `fund`，不会自动猜测 |
| `--fund-code` | 不可填 | **必填** | 6 位基金代码，保留前导零（如 `006178`） |
| `--fund-type` | 不可填 | **必填** | `passive_index` / `etf_feeder` / `enhanced_index` / `mixed` / `bond` |
| `--share-class` | 不可填 | **必填** | 单字母份额类别（如 `A`、`C`），须与代码一致 |
| `--market` | 可选（仅 `US`） | 可选（仅 `CN`） | 省略时按标的默认市场 |
| `--scope` | 可选（仅 `full`） | 可选（仅 `full`） | 当前仅支持完整研究 `full` |
| `--as-of` | 可选（默认今天） | 可选（默认今天） | 信息截止日 `YYYY-MM-DD`，不允许未来日期 |
| `--output-dir` | 可选（默认 `data/runs`） | 可选（默认 `data/runs`） | 运行产物根目录 |
| `--env-file` | 可选 | 可选 | 显式加载指定 `.env` 文件；已有进程环境变量优先 |

#### 预算与高级环境变量（详见 [.env.example](.env.example)）

以下调优项在 [.env.example](.env.example) 中均展示与 [config.py](research_agent/config.py) 一致的出厂默认值；在 `.env` 中修改即可覆盖，删除或留空则自动回退到内置默认值。

| 变量 | 默认值 | 允许范围 | 作用 |
| --- | --- | --- | --- |
| `DEEP_EQUITY_DEADLINE_SECONDS` | `520` | `(0, 1800]` | 单次运行硬总时限（秒；其中最多预留 `180` 秒给最终报告合成） |
| `DEEP_EQUITY_MODEL_TIMEOUT_SECONDS` | `120` | `(0, 600]` | 单次模型调用超时（秒），独立于 20 秒网页抓取超时 |
| `DEEP_EQUITY_MAX_MODEL_CALLS` | `35` | `[1, 100]` | 模型调用上限（最后 2 次预留给报告合成） |
| `DEEP_EQUITY_MAX_REQUESTS` | `45` | `[1, 100]` | 外部 HTTP / 搜索请求上限 |
| `DEEP_EQUITY_MAX_TOOL_CALLS` | `70` | `[1, 150]` | 工具调用上限 |
| `DEEP_EQUITY_MAX_OUTPUT_TOKENS` | `65536` | `[1024, 131072]` | 单次模型最大输出 token 上限（思考过程 + 最终正文共用；评审额外封顶 `16384`） |
| `DEEP_EQUITY_MAX_RESPONSE_BYTES` | `5000000` | `[1024, 50000000]` | 普通网页响应体字节上限（SEC `CompanyFacts` 内部放宽至至少 30 MB） |
| `LANGSMITH_TRACING` / `LANGSMITH_API_KEY` | `false` | `true` / `false` | 可选外部链路追踪，离线默认关闭 |

</details>

---

## 样例参考与当前限制

仓库 [examples/](examples/) 目录保留了历史生成的样例报告与参考模板（均作风格与格式参考，非自动质量验收证明）：

- **参考质量基线**：[Apple Investment Master 示例](examples/2026-10-09-Apple-AAPL.md)
- **历史基金自动输出样例**：[110020 ETF 联接](examples/2026-10-15-110020-fund.md)、[010736 增强指数](examples/2026-10-17-010736-fund.md)、[021528 混合 C](examples/2026-10-17-021528-fund.md)、[006178 债券 C](examples/2026-10-19-006178-fund.md)

**当前边界与已知限制：**

- 仅支持显式代码的 `stock + US + full` 与 `fund + CN + full`（上述 5 类基金）；A 股、主动股票型基金、FOF 与 `focused` 问答尚未接入。
- PDF 仅支持带文字层的文件（当前接入基金分支）；扫描件、加密 PDF、需通用 JS 渲染或受反爬封锁的来源会保留为缺口。
- URL 检查只证明引用来自已读窗口，不证明正文每一句判断均无逻辑偏差；基金净值指标与评审 `nav_audit` 可由程序独立复算，但投资推理、估值假设与执行阈值仍需人工复核。
- 本项目仅作公开信息研究辅助，不执行交易，不构成个人化投资建议。

---

## 开发与离线测试

测试套件默认隔离全部外部网络（阻断真实 socket）并清理环境凭据前缀，可在完全离线环境下验证执行边界、中间件、SEC/基金解析、DCF 计算与评审逻辑：

```powershell
uv sync --locked --extra dev
uv run --locked --extra dev pytest -q
uv run --locked --extra dev ruff check .
uv run --locked --extra dev ruff format --check .
uv run --locked --extra dev mypy research_agent
```

---

## 来源与许可

- 本项目最初源自 DeepAgents Deep Research scaffold，来源与演进说明见 [UPSTREAM.md](UPSTREAM.md)。
- 内置固定快照的 Investment Master 方法论与许可位于 [research_agent/skills/investment-master/](research_agent/skills/investment-master/)。
- 仓库采用 [MIT License](LICENSE)。
