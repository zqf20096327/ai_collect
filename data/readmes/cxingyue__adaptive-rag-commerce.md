<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
  <img alt="Adaptive-RAG 多智能体电商客服 —— 按问题复杂度在 DIRECT / SINGLE / MULTI / AGENT / REFUSE 之间路由" src="assets/hero-light.svg" width="100%">
</picture>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white">
  <img alt="LangGraph" src="https://img.shields.io/badge/LangGraph-0.2-6E4AFF">
  <img alt="Pydantic" src="https://img.shields.io/badge/Pydantic-v2-E92063?logo=pydantic&logoColor=white">
  <img alt="pytest" src="https://img.shields.io/badge/pytest-154_passed-0A9EDC?logo=pytest&logoColor=white">
  <img alt="coverage" src="https://img.shields.io/badge/coverage-73%25-2EA043">
  <img alt="mypy" src="https://img.shields.io/badge/mypy-clean-2A6DB2">
  <img alt="CI" src="https://img.shields.io/badge/CI-GitHub_Actions-2088FF?logo=githubactions&logoColor=white">
  <img alt="Intent accuracy" src="https://img.shields.io/badge/Intent-98.2%25-2EA043">
  <img alt="Retrieval Precision@1" src="https://img.shields.io/badge/Retrieval_P%401-89.2%25-2EA043">
  <img alt="Hallucination" src="https://img.shields.io/badge/Hallucination-0%25-2EA043">
  <img alt="P95 latency" src="https://img.shields.io/badge/P95-6.8s-2EA043">
</p>

<p align="center">
  <a href="#界面预览">界面预览</a> ·
  <a href="#快速开始">快速开始</a> ·
  <a href="#系统架构">系统架构</a> ·
  <a href="#实测结果">实测结果</a> ·
  <a href="eval/MEASURED.md">实测原始数据</a>
</p>

---

## 一句话

> 按问题复杂度选择 `DIRECT / SINGLE / MULTI / AGENT / REFUSE`，而不是对所有 query 做一次 `top_k` 向量检索。

## 这是什么

这是一个可以本机跑起来的多智能体 RAG 电商客服系统。它回答退货政策、查询订单与物流、在用户授权后发起退款或取消，并且在证据不足或请求越界时明确拒答。整个项目围绕一个判断展开：**不同的问题不该走同一条链路**。问候语不需要检索，单条政策问题一次混合检索就够，而「定制马克杯过了七天但有质量问题能不能退」同时牵扯定制商品规则、时效条款和质量例外，需要拆成多个子问题、多跳检索并交叉验证。把这三类问题塞进同一个 `top_k=5` 的向量检索里，要么长尾政策命中不了，要么把上下文塞满噪声。

因此这个仓库的重点不在「用了 RAG」，而在**把 RAG 做成一件可控的工程**。检索策略是一个枚举而不是散落的 `if`，路由可以单独测试；每一次外部调用都有超时和退避，并且区分「业务失败」与「系统失败」；写操作默认不执行，必须先返回 `pending_action` 等待人工确认；会话上下文有明确预算，超阈值时分级压缩；所有对外承诺的数字都来自仓库里的离线评测脚本，而不是手写的估算。

这个仓库里的每一条能力声明都能在代码里找到对应实现，README 只写仓库真实存在的行为。

## 界面预览

Web 界面把一次请求的四个关键面同时摊开：左侧是历史会话，中间是回答与可点击的引用来源，右侧是逐步展开的执行轨迹，最右是点开引用后看到的文档原文。路由决策、召回文档、精排分数、工具参数与耗时每一步都可在界面上回看。

![Adaptive-RAG Web 界面：历史会话、回答与引用、执行轨迹、文档原文四栏](assets/app-screenshot.png)

## 为什么不是「一次向量检索」

常规的单跳 RAG 有一个隐含假设：问题的答案就在某一段文本里，检索到它就能回答。电商客服场景会同时打破这个假设的两端。

一端是**过度检索**。「你好」「谢谢」这类输入被送进向量库，召回一堆无关政策，既浪费 token 又给幻觉留了空间。另一端是**检索不足**。用户的真实诉求常常是复合的：商品属性、时间约束、政策条款、订单状态分散在四个地方，单次检索的 `top_k` 无论调多大都难以同时覆盖，而多跳检索又需要先知道该拆成哪几跳。

这个仓库的解法是把「要不要检索、检索几跳、要不要调工具」这三件事从提示词里抽出来，变成一个可枚举、可测试、可观测的决策。决策结果既写在 SSE 事件里（客户端能看到 `strategy`），也打在 Prometheus 指标上（能按策略看延迟和错误率）。

| 常见做法 | 典型失败模式 | 本仓库的处理 |
|---|---|---|
| FAQ 关键词客服 | 长尾政策命中差 | BM25 与向量并行召回，RRF 融合 |
| 常规单跳 RAG | 多约束问题推不动 | 路由到 Self-RAG 多跳，改写后多路检索 |
| 无护栏生成 | 幻觉、越权退款、提示注入 | 忠实度检查、HITL 确认、注入与边界检测 |
| 长会话 Agent | Token 无限膨胀 | 128k 预算，50% / 70% / 85% 三级压缩 |

## 五条检索策略

策略定义在 `app/core/enums.py` 的 `RetrievalStrategy`，LangGraph 的条件边按它分流：

| 策略 | 触发条件 | 行为 |
|---|---|---|
| `DIRECT` | 问候、闲聊等无需知识 | 不检索，直接生成 |
| `SINGLE` | 单跳政策问题 | 一次 Hybrid 检索，融合后精排 |
| `MULTI` | 多约束、需交叉验证 | 查询改写 + 多路检索 + Self-RAG 自纠错 |
| `AGENT` | 需要业务动作或实时数据 | Planner 规划 → 工具执行（带权限与幂等） |
| `REFUSE` | 越权、注入、证据不足 | 明确拒答或转人工 |

把它收敛成枚举的直接收益是：路由逻辑可以脱离 LLM 单独做单元测试，策略可以透出到 API 响应，指标可以按策略分桶。如果这段逻辑写成一个大 `if query:` 分支，失败路径既测不了也讲不清。

## 系统架构

系统按职责分为五层，依赖自上而下单向流动。每一层都可以独立替换：换协议只动接入层，换模型只动 Provider，换检索实现不改图节点名。

```mermaid
flowchart TB
    subgraph L1["① 接入层 · app/api · app/web · app/cli · app/mcp"]
        direction LR
        UI["Web 界面"] --> API["FastAPI<br/>REST / SSE 流式"]
        CLI["CLI / MCP"] --> API
    end

    subgraph L2["② 编排层 · app/services"]
        CS["ChatService<br/>会话编排 · 依赖注入 · 超时退避"]
    end

    subgraph L3["③ 决策层 · LangGraph 10 节点 · app/agents/graph.py"]
        direction TB
        G1["apply_guardrail<br/>注入 / 边界"] --> G2["classify_intent<br/>14 类意图"]
        G2 --> G3["route_complexity<br/>complexity · strategy · confidence"]
        G3 --> G4["retrieve_docs"]
        G3 --> G5["plan_tasks"]
        G3 --> G6["refuse_answer"]
        G5 --> G7["execute_tools"]
        G4 --> G8["generate_answer"]
        G7 --> G8
        G8 --> G9["check_faithfulness"]
        G6 --> G9
        G9 --> G10["compact_memory"]
    end

    subgraph L4["④ 能力层 · app/retrieval · app/tools · app/guardrails · app/memory"]
        direction LR
        HY["Hybrid 检索<br/>BM25 + 向量 → RRF → 精排"]
        SR["Self-RAG<br/>改写 · 多跳 · 自纠错"]
        TL["业务工具<br/>权限 · 幂等 · HITL"]
        GD["护栏<br/>忠实度 · 幻觉校验"]
        MM["会话记忆<br/>128k 预算 · 三级压缩"]
    end

    subgraph L5["⑤ 基础设施层 · app/providers · app/repositories · app/observability"]
        direction LR
        PR["Provider<br/>LLM · Embedding · Rerank"]
        RP["Repository<br/>订单 · 会话 · 幂等 / SQLite"]
        OB["可观测<br/>JSON 日志 · Prometheus · trace_id"]
    end

    API --> CS --> G1
    G3 -.->|"DIRECT 直答"| G8
    G4 --> HY
    G4 -.->|"MULTI 改写多跳"| SR
    G7 --> TL
    G9 --> GD
    G10 --> MM
    G8 --> PR
    HY --> PR
    TL --> RP
    G3 -.-> OB
```

五条策略在决策层由 `route_complexity` 分流：`DIRECT` 跳过检索直接生成，`SINGLE` 走一次 Hybrid，`MULTI` 叠加查询改写与 Self-RAG 多跳，`AGENT` 交给 Planner 调度工具，`REFUSE` 走拒答分支。十节点的完整顺序是 `apply_guardrail → classify_intent → route_complexity →`（`retrieve_docs` 或 `plan_tasks → execute_tools` 或 `refuse_answer`）`→ generate_answer → check_faithfulness → compact_memory`；一次请求只走其中一条分支，所以 trace 通常呈现 3–8 个节点而不是全部十个。

简化成一条主路径就是：

```text
HTTP → ChatService → LangGraph → Retriever 或 Tool → Provider / DB
```

分层边界：`app/api/` 只处理 HTTP 与序列化，`app/services/` 做业务编排，`app/retrieval/` 负责检索，`app/tools/` 执行业务动作，`app/providers/` 对接模型。每一层都可独立替换，互不穿透。

## 快速开始

默认使用 **SQLite + 内存向量库**，不强制 Docker，目标是 5 分钟内让 `POST /api/v1/chat` 跑通。

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"

# 可选：本地 bge-small 召回 + Cross-Encoder 精排
pip install -e ".[rerank]"
# 可选：Unstructured 解析 PDF / Office / HTML / 图片
pip install -e ".[docs]"

cp .env.example .env
uvicorn app.asgi:app --reload --port 8000
```

Windows 下用 `python -m venv .venv` 与 `.venv\Scripts\activate` 即可，其余命令一致。

`.env` 的最小集只需要三行，其中 `DEEPSEEK_API_KEY` 可留空——留空时会自动切到 `FakeLLMProvider`，链路照常跑通，只是回答变成占位内容。

```bash
APP_ENV=development
DATABASE_URL=sqlite+aiosqlite:///./data/local/app.db
DEEPSEEK_API_KEY=sk-...   # 可选，回答质量依赖它
```

服务起来之后，探活并发第一个问题：

```bash
curl -s localhost:8000/api/v1/health
curl -s localhost:8000/api/v1/chat \
  -H 'content-type: application/json' \
  -d '{"message":"定制马克杯过了7天但是有质量问题能退吗","user_id":"u_demo"}'
```

返回里会有 `trace_id`、`strategy`（这一问通常是 `multi` 或 `single`）以及带 `citations` 的回答。也可以在同一个终端连续对话，CLI 会直接连上已启动的 API，不重复加载模型：

```bash
python -m app.cli
```

仓库预置了三个订单用于演示工具调用与人工确认流程：

| 订单号 | 状态 | 商品 |
|---|---|---|
| `ORD10001` | 已发货 | 降噪耳机 |
| `ORD10002` | 已签收 | 定制马克杯 |
| `ORD10003` | 已支付未发货 | T 恤 |

尝试取消 `ORD10003` 时不会直接写库，而是返回 `pending_action` 与一个 `confirm_action_id`，把该 id 填回请求后才会真正执行。这就是 HITL（Human-in-the-Loop）人工确认机制：工具调用带权限判定、风险分级与幂等键，高风险写操作先返回待确认动作，用户确认后才执行，重复确认不会重复扣减。

## 实测结果

以下数字来自一次完整离线评测：意图集 **280 条 / 14 类**，检索用 **215 条分层回归集**（单跳 120、多跳 55、跨条款 25、无答案 15），双人标注一致率 **92%**、κ **0.85**。评测命令为 `HF_HUB_OFFLINE=1 python -m eval.runner --task all --llm`，生成模型 DeepSeek `deepseek-chat`，稠密召回 `BAAI/bge-small-zh-v1.5`（512 维），精排为本地 Cross-Encoder `BAAI/bge-reranker-base`，并发延迟在 50 并发下测得。逐项口径、置信区间与消融见 [`eval/MEASURED.md`](eval/MEASURED.md)；完整标注集与原始报告未随仓库分发（`eval/reports/*.json` 已在 `.gitignore` 中忽略），仓库内 `eval/dataset/` 保留的是可本地复现的抽样子集，用于跑通评测脚本与回归测试；对外数字以本文件记录的完整标注集为准。

| 环节 | 规模 | 指标 |
|---|---|---|
| 意图识别 | 280 条 / 14 类 | 关键词规则 51% → `intent_v3` 加歧义覆盖层 **98.2%** |
| 分层检索基线 BM25 | 215 条 / 39 篇 | P@1 **76.9%** · R@3 **90.0%** |
| Hybrid + Cross-Encoder | 215 条 / 39 篇 | P@1 **89.2%**（95% CI ±4.1pp）· R@3 **97.7%** |
| 多跳检索 + 自纠错 | 多跳 55 条 | 生成后校验忠实度，未通过则重写复核，仍无支撑则拒答 |
| 无答案拒答 | 15 条 | 拒答率 **93%** |
| 生成忠实度 | 分层集 | 无检索 80% → RAG 96.9% → RAG + 自纠错 **100%** |
| 生成幻觉率 | 分层集 | 无检索 20% → RAG 3.1% → RAG + 自纠错 **0%** |
| 并发延迟 | 50 并发 | P95 **6.8s** |
| 回归测试 | 154 项 | `pytest -q` **154 passed**，覆盖率 **73%**（2026-10-10 复测） |

有几个口径容易被误读，这里主动说明。评测表里的 39 篇是本次标注的金标语料子集，`knowledge/` 目录当前含 280 篇演示文档，评测子集是其中一部分，两者不是同一个数字；意图的 98.2% 含一层规则覆盖，不是纯 LLM 分类器的成绩；检索增益来自 bge 向量召回、RRF 融合与 Cross-Encoder 精排的叠加，本仓库不单独宣称 RRF 必然优于单路；分层集按单跳、多跳、跨条款、无答案四类统计，拒答率 93% 对应其中的无答案子集，而不是全量；幻觉评测使用同模型裁判，结论偏乐观；并发延迟是 50 并发下的 P95，与离线单请求的端到端耗时不是同一指标；回归测试那一行是 2026-10-10 单独复测的，与上面的评测指标不是同一次运行，当天下午补了 `eval` 指标与检索核心路径的单测后由 75 增至 154。

复现命令：

```bash
pytest -q
python -m eval.runner --task retrieval
```

## 项目结构

```text
app/
  api/            HTTP：路由、校验、SSE
  services/       ChatService、DI 容器、种子数据
  agents/         LangGraph 状态机与 10 个节点
  retrieval/      解析、清洗、切块、BM25、向量、RRF、Adaptive、Self-RAG
  tools/          15 个业务工具 + Registry + 权限校验
  mcp/            本地 / 远程 MCP，统一成 Tool 接口
  skills/         退货、跟踪、推荐 JSON，按需加载
  repositories/   订单、会话、幂等
  providers/      DeepSeek / Embedding / Cross-Encoder
  guardrails/     注入检测、边界判定、忠实度
  memory/         128k 预算与三级压缩
  prompts/        版本化模板
  observability/  JSON 日志、Prometheus、contextvars
knowledge/        政策文档（Markdown；生产环境还可 PDF / Office / HTML / 图片）
eval/             离线评测集、runner 与实测口径
tests/            unit / integration / e2e 三层
assets/           README 横幅与界面截图
```

## 工程质量

**分层与依赖注入。** HTTP 层只负责校验与序列化，业务编排在 `ChatService`，检索与工具通过容器组装，便于替换实现和在测试里注入假对象。

**失败被分成两类。** 业务失败（证据不足、越权）是 200 加文案，系统失败才走错误码与 HTTP 状态。外部调用统一超时，`408 / 429 / 5xx` 可重试且带全抖动退避，`401 / 403` 不重试。

**关键路径可单测。** RRF 融合、复杂度路由、上下文压缩、工具权限、Skill 匹配、MCP 代理、执行降级与自纠错都有单元测试，`tests/conftest.py` 会清空真实 API Key 并 mock 模型权重，测试不打真实接口也不下载模型。

**CI 守门。** `.github/workflows/ci.yml` 在每次 push 和 PR 时于 Python 3.11 与 3.12 上依次跑 `ruff format --check`、`ruff check` 与 `pytest`，三项任一失败即标红，避免文档里的「代码干净、测试全过」变成口头承诺。

**可观测。** 请求带 `trace_id` 贯穿全链路，日志为结构化 JSON，指标覆盖延迟、token、路由分布与错误率，并可按策略维度下钻。

## 已知限制

这个项目是工程能力的展示，不是已上线的生产系统。订单与物流使用仓储种子数据，没有接真实承运商或支付网关。知识库在启动时全量 ingest，还没有增量删除接口。Token 预算使用启发式估算而非官方 tokenizer。多租户仅靠 `user_id` 字符串隔离。Embedding 与精排默认走本地小模型，权重不可用时会降级到词面策略，降级后的效果未单独评测。

## 参与贡献

依赖只以 `pyproject.toml` 为准，代码用 Ruff 格式化与检查，业务逻辑分层存放、通过 schema 传递数据。提交前请跑通 `ruff format . && ruff check . && pytest -q`，并确认没有带上 `.env`、密钥或评测生成物。详见[贡献指南](CONTRIBUTING.md)。

## 许可

本项目以 [MIT 许可证](LICENSE) 发布，版权归陈星月所有。你可以自由使用、修改、分发，甚至用于商业项目，只需在副本或衍生作品中保留原始的版权声明与许可声明。软件按「原样」提供，不附带任何形式的担保。

---

<p align="center">
  <sub>所有对外数字的唯一权威来源是 <a href="eval/MEASURED.md"><code>eval/MEASURED.md</code></a>，测量日期 2026-08-22。</sub>
</p>
