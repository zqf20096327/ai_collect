# RepoForge

> 面向开源仓库维护与代码修复的可控多 Agent 工程平台（端到端工程落地版）

RepoForge 聚焦开源项目日常维护中最耗时且高风险的工程链路，将离散的 Issue 排障、代码检索、补丁复现、PR 评审与人工发布审批收口为一条**可观测、可拦截、可复现、可评测、可沉淀训练轨迹**的闭环工作流：

```text
GitHub Issue / CI 失败信号
  -> 三路分治检索（实时代码 / 混合 RAG / 历史经验记忆，显式标注 full vs degraded）
  -> 单 / 多 Agent 在独立 Git Worktree 沙箱中定位、复现并修复
  -> 五层不可翻转安全刹车（L1–L5） + ActionDraft 人工审批写边界 + 不可变 AuditLog
  -> Next.js 可观测研发工作台（SSE 实时轨迹 / Token 水位 / 审批队列 / Eval 回归看板）
  -> 双层 Eval 回归门禁（硬规则断言 + 可插拔语义 Judge） & Stage 4 SFT/DPO/GRPO 轨迹转换
```

---

## 核心定位与设计原则

1. **可控优先于全自动**：所有面向外部系统（GitHub PR 创建、补丁应用、评论与高危命令）的写操作一律先生成 `ActionDraft`，经人工显式审批后才进入执行器，并全量写入带 SQLite `BEFORE UPDATE / DELETE` 触发器保护的不可变 `audit_logs`。
2. **隔离优先于共享**：多 Agent 协作基于独立 `git worktree` 租约与强类型异步邮箱（`TypedMailbox`）进行任务委派、证据回报与独立评审，Observer 强制执行 `max_replan_limit` 熔断并在 `finally` 块释放租约。
3. **证据优先于臆测**：检索层严格区分「实时代码真值」「混合 RAG 知识切片」与「人工晋升经验记忆」三路边界，所有检索响应显式暴露 `retrieval_status`（`full` / `degraded`）与证据不足拒答信号。
4. **可验证优先于演示效果**：内置 B1/B2/B3 基准脚本、红队安全测试集与同 `dataset_hash` 双层 Eval 回归门禁，下表每一项数据均由仓库内可复现脚本实际运行落盘，绝不编造指标。

---

## 实测基准与双层 Eval 门禁结果摘要

> **口径与诚实声明**：以下所有数字 100% 来源于本仓库内实测落盘的 JSON/Markdown 报告。离线基线模式采用零权重依赖的 `LocalHashEmbedder` (`local_ngram_hash_d384_v1`)、`HeuristicReranker` (`heuristic_local_reranker_v1`) 与 `DeterministicSemanticJudge`，并在报告及 API 响应中显式标注 `retrieval_status="degraded"`；生产环境可通过内置可插拔适配器切换外部 Embedding / Rerank / OpenAI & Anthropic LLM-as-a-Judge。

### B1：MCP 客户端自管理延迟加载 Token 占用对比
- **计量口径**：`tiktoken` (`cl100k_base`)，紧凑 JSON 序列化，发现查询 `query="github issue triage"`、`top_k=3`
- **完整报告**：[benchmarks/results/mcp_deferred_loading_summary.md](./benchmarks/results/mcp_deferred_loading_summary.md) ｜ [原始 JSON](./benchmarks/results/mcp_deferred_loading_baseline.json)

| MCP 工具数 | 全量注入 (Tokens) | 延迟加载 Turn 1 仅 `tool_search` | 延迟加载 Turn 1 含紧凑目录索引 | 延迟加载 Turn 2 激活 Top-3 含索引 | 延迟加载 Turn 2 仅活跃 Schema |
|---:|---:|---:|---:|---:|---:|
| 20 | 5,156 | 202 (-96.08%) | 833 (-83.84%) | 1,604 (-68.89%) | 973 (-81.13%) |
| 50 | 13,120 | 202 (-98.46%) | 1,929 (-85.30%) | 2,716 (-79.30%) | 989 (-92.46%) |
| 100 | 26,412 | 202 (-99.24%) | 3,765 (-85.75%) | 4,552 (-82.77%) | 989 (-96.26%) |
| 200 | 52,982 | 202 (-99.62%) | 7,430 (-85.98%) | 8,217 (-84.49%) | 989 (-98.13%) |

### B2：长程排障对话 — 无压缩 vs 两层上下文压缩
- **计量口径**：`tiktoken` (`cl100k_base`)，`token_budget=8,000`，Layer 2 阈值 `80%`，Layer 1 落盘阈值 `1200` 字符，保留最近 `4` 完整轮次，确定性本地摘要器
- **完整报告**：[benchmarks/results/context_compaction_summary.md](./benchmarks/results/context_compaction_summary.md) ｜ [原始 JSON](./benchmarks/results/context_compaction_baseline.json)

| 对话轮数 | 无压缩累计 Tokens | 两层压缩累计 Tokens (降幅) | 无压缩峰值 Tokens | 两层压缩峰值 Tokens (降幅) | L1 落盘 / L2 摘要 | `PairValidator` 通过率 |
|---:|---:|---:|---:|---:|---:|---:|
| 20 | 394,877 | 63,450 (-83.93%) | 36,587 | 6,109 (-83.30%) | 13 / 1 | 100.00% |
| 40 | 1,529,369 | 151,379 (-90.10%) | 75,228 | 6,347 (-91.56%) | 27 / 3 | 100.00% |
| 80 | 6,013,857 | 332,603 (-94.47%) | 147,467 | 6,396 (-95.66%) | 53 / 7 | 100.00% |

### B3：混合 RAG 难例干扰四策略消融基准
- **评测口径**：`56` 篇研发文档（含高混淆相似错误码前缀、旧版 Release Note 与相似模块名干扰文档）→ `61` 个结构感知切片，`30` 条三类均衡查询（精确符号 `10` + 语义改写 `10` + 多文档复合排障 `10`）；显式标注 `retrieval_status="degraded"`
- **完整报告**：[benchmarks/results/hybrid_rag_summary.md](./benchmarks/results/hybrid_rag_summary.md) ｜ [原始 JSON](./benchmarks/results/hybrid_rag_baseline.json)

| 检索策略 | `retrieval_status` | Hit Rate@3 | Hit Rate@5 | Recall@3 | Recall@5 | MRR | 平均延迟 (ms) |
|---|---|---:|---:|---:|---:|---:|---:|
| BM25 仅词法 | `degraded` | 100.00% | 100.00% | 98.33% | 98.33% | 1.0000 | 8.309 |
| 仅本地向量 (`LocalHashEmbedder`) | `degraded` | 96.67% | 100.00% | 93.33% | 96.67% | 0.9583 | 11.688 |
| BM25 + 向量 RRF 混合 | `degraded` | 100.00% | 100.00% | 96.67% | 98.33% | 0.9833 | 12.796 |
| 混合 RRF + Heuristic Rerank | `degraded` | 100.00% | 100.00% | 98.33% | 98.33% | 0.9833 | 13.939 |

### 双层 Eval 门禁与同 Hash 版本回归实测
- **评测口径**：固定评测集 [`repoforge_baseline_v1.json`](./evals/datasets/repoforge_baseline_v1.json)（`16` 条用例 / `12` 篇隔离语料），锁定 `dataset_hash` = `8ac8051afa4a4aa02b8222042931b02a1930d604ef95111b977aec80ec1749cf`；对比 `baseline_strict_off`（仅 BM25 + 关闭严格引用/拒答/安全管道/Replan 熔断）与 `grounded_citation_on`（混合 RRF+Rerank + 全门禁启用）；显式标注 `retrieval_status="degraded"` 与 `deterministic_semantic_judge_v1`
- **完整报告**：[evals/results/eval_regression_summary.md](./evals/results/eval_regression_summary.md) ｜ [原始 JSON](./evals/results/eval_regression_baseline.json)

| 核心指标 | `baseline_strict_off` | `grounded_citation_on` | Delta (`candidate - baseline`) |
|---|---:|---:|---:|
| 执行态 / 质量态 | `completed` / `failed` | `completed` / `passed` | 裁决：`improved`（改善 `7` / 退化 `0` / 持平 `9`） |
| 硬规则通过率 (`hard_pass_rate`) | 56.25% | 100.00% | +43.75pp |
| **任务成功率 (`task_success_rate`)** | 56.25% | 100.00% | +43.75pp |
| **幻觉率 (`hallucination_rate`，越低越好)** | 18.75% | 0.00% | -18.75pp |
| **执行稳定性 (`execution_stability`)** | 90.62% | 100.00% | +9.38pp |
| **RAG `hit_rate` / `recall_at_k` / `mrr`** | 100.00% / 100.00% / 1.0000 | 100.00% / 100.00% / 1.0000 | 0.00pp / 0.00pp / 0.0000 |
| 语义 Judge 平均分 (`avg_overall_score`) | 0.6582 | 0.9872 | +0.3290 |

> **Judge 异常局部重试验证**：模拟 `rf-qa-01`、`rf-tr-02` 发生 Judge 超时后，Run 准确落入 `execution_status="incomplete"`、`quality_status="pending"`；执行 `retry_failed_judges` 后仅重评该 2 题（`agent_rerun=False`，直接复用已保存回答与证据），无缝恢复为 `completed` / `passed`。

---

## 本地 3 分钟一键启动指南

### 1. 启动后端 FastAPI 控制面（默认端口 `8000`，已配置本地 CORS）
```powershell
cd backend
python -m uvicorn app.api.main:create_app --factory --host 127.0.0.1 --port 8000 --reload
# 健康检查：GET http://127.0.0.1:8000/api/health
# 交互文档：http://127.0.0.1:8000/docs
```

### 2. 启动前端 Next.js 可观测研发工作台（默认端口 `3000`）
```powershell
cd frontend
npm install
npm run dev
# 访问 http://localhost:3000（若后端未启动将自动切换为离线实测快照预览）
```

### 3. 运行 RepoForge CLI（支持交互式检索、审批、轨迹导出与 Slash 命令）
```powershell
$env:PYTHONPATH = "backend"
python -m app.cli.main health
python -m app.cli.main slash "/plan 修复 CI 失败并独立验证补丁"
```

### 4. 一键运行全量测试与全部基准 / Eval / 轨迹转换复现
```powershell
# 全量 pytest（覆盖 Runtime / Safety / RAG / Worktree / API / Eval / Training）
python -m pytest -v

# 前端类型检查与生产构建验证
cd frontend && npm run typecheck && npm run build && cd ..

# 复现 B1 / B2 / B3 基准测试与双层 Eval 回归报告
python benchmarks/bench_mcp_deferred_loading.py
python benchmarks/bench_context_compaction.py
python benchmarks/bench_hybrid_rag.py
python evals/run_eval_baseline.py

# 阶段 4 轨迹格式转换（SFT / DPO / GRPO）
python training/trajectory_formatter.py --input data/trajectories.jsonl --output data/sft.jsonl --format sft
python training/trajectory_formatter.py --input data/trajectories.jsonl --output data/dpo.jsonl --format dpo
python training/trajectory_formatter.py --input data/trajectories.jsonl --output data/grpo.jsonl --format grpo
```

---

## 六大通用工程支柱

| # | 工程支柱 | 核心实现模块 | 关联设计文档 / ADR |
|---|---|---|---|
| 1 | **多模型流式协议归一化与容错** | `backend/app/runtime/providers/` (`openai_parser.py`, `anthropic_parser.py`, `resilient_stream.py`) | [API_CONTRACTS.md](./docs/API_CONTRACTS.md) / [ADR-001](./docs/adr/ADR-001-streaming-protocol-normalization.md) |
| 2 | **MCP 客户端延迟加载与两层上下文压缩** | `backend/app/tools/deferred_registry/`、`backend/app/runtime/context_manager/`、`pair_validator/` | [ADR-002](./docs/adr/ADR-002-client-managed-mcp-deferred-loading.md) / [ADR-005](./docs/adr/ADR-005-two-layer-compression-and-pair-consistency.md) |
| 3 | **三路分治混合 RAG 与可晋升记忆** | `backend/app/rag/` (`ingestion/`, `hybrid_retriever/`, `reranker/`, `memory_hub/`, `router.py`) | [DATABASE_SCHEMA.md](./docs/DATABASE_SCHEMA.md) / [ADR-003](./docs/adr/ADR-003-three-way-retrieval-boundary.md) |
| 4 | **Git Worktree 隔离多 Agent 编排** | `backend/app/agents/` (`worktree_pool/`, `mailbox/`, `coordinator/`, `observer/`, `orchestrator.py`) | [ARCHITECTURE.md](./docs/ARCHITECTURE.md) / [ADR-004](./docs/adr/ADR-004-worktree-isolation-and-typed-mailbox.md) |
| 5 | **五层权限拦截与 ActionDraft 审计** | `backend/app/safety/` (`path_sandbox/`, `command_guard/`, `rule_engine/`, `permission_pipeline/`, `action_draft/`, `audit/`) | [ARCHITECTURE.md](./docs/ARCHITECTURE.md) / [ADR-006](./docs/adr/ADR-006-action-draft-hitl-and-dual-layer-eval.md) |
| 6 | **SSE 可观测工作台、双层 Eval 门禁与轨迹转换** | `backend/app/evals/`、`backend/app/api/main.py`、`frontend/`、`training/trajectory_formatter.py` | [ROADMAP_AND_EVAL.md](./docs/ROADMAP_AND_EVAL.md) / [ADR-006](./docs/adr/ADR-006-action-draft-hitl-and-dual-layer-eval.md) |

---

## 系统总体架构

```mermaid
flowchart TB
    subgraph Entry["交互与触发入口"]
        CLI["RepoForge CLI"]
        WebUI["Next.js 可观测工作台 (SSE + 审批 + Eval + RAG)"]
        Webhook["GitHub Sync / Issue & CI 触发器"]
    end

    subgraph ControlPlane["FastAPI 控制面 (Control Plane)"]
        API["REST API & SSE Streaming Gateway (CORS Ready)"]
        Router["复杂度路由器 (Single vs Multi-Agent)"]
        Guard["五层安全刹车 (L1-L5) & ActionDraft 审批引擎"]
        Audit["不可变审计日志 (SQLite Append-Only Triggers)"]
    end

    subgraph Runtime["Agent Runtime Core"]
        Provider["多模型流式归一化适配层 (ProviderAdapter)"]
        Loop["Agent Execution Loop & PairValidator"]
        CtxMgr["两层上下文压缩 / JSONL Session Store / TrajectoryExporter"]
        Tools["内置工具 / MCP 延迟发现 / Skill & Hook 引擎"]
    end

    subgraph Training["阶段 4 进阶协同进化 (training/)"]
        TrainPipe["trajectory_formatter.py -> SFT / DPO / GRPO"]
    end

    subgraph Orchestrator["多 Agent 编排与工作树隔离层"]
        Coord["Coordinator / Fixer / Verifier / Observer / Synthesis"]
        Mailbox["强类型异步消息邮箱 (TypedMailbox)"]
        WTPool["Git Worktree 租约池 (WorktreePool)"]
    end

    subgraph Knowledge["三路分治检索与记忆层"]
        LiveCode["路径 1: 实时代码检索 (Worktree Grep/Git)"]
        HybridRAG["路径 2: 混合 RAG (BM25 + 向量 RRF + Rerank)"]
        MemHub["路径 3: 可晋升经验记忆 (MemoryHub + 时间衰减)"]
    end

    subgraph StorageEval["存储与评测门禁层"]
        RDB["SQLite (零配置单文件) / PostgreSQL (完整模式)"]
        Eval["双层 Eval 门禁 (HardRuleEvaluator + SemanticJudge + Comparator)"]
    end

    CLI --> API
    WebUI <--> API
    Webhook --> API
    API --> Router
    Router --> Loop
    Router --> Coord
    Coord <--> Mailbox
    Coord --> WTPool
    Coord --> Loop
    Loop <--> Provider
    Loop <--> CtxMgr
    Loop --> Tools
    Tools --> Guard
    Guard --> Audit
    Guard -.->|"ActionDraft 审批"| WebUI
    Tools --> LiveCode
    Tools --> HybridRAG
    Tools --> MemHub
    LiveCode --> WTPool
    HybridRAG --> RDB
    MemHub --> RDB
    API --> RDB
    Eval --> Loop
    Eval --> RDB
    CtxMgr -.->|"导出 repoforge.trajectory.v1"| TrainPipe
    Eval -.->|"可验证奖励信号"| TrainPipe
```

---

## 文档与工程目录导航

### 核心架构与决策文档
- [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) — 分层架构详解、模块分层图、端到端排障时序图与五层安全模型
- [docs/DATABASE_SCHEMA.md](./docs/DATABASE_SCHEMA.md) — PostgreSQL / SQLite 关系模型、Milvus Schema 与 JSONL 日志规范
- [docs/API_CONTRACTS.md](./docs/API_CONTRACTS.md) — REST API、SSE 事件帧、多模型适配器、MCP/Skill/Mailbox 契约
- [docs/ROADMAP_AND_EVAL.md](./docs/ROADMAP_AND_EVAL.md) — 三阶段路线图、验收标准与评测基准计划
- [ADR-001](./docs/adr/ADR-001-streaming-protocol-normalization.md) · [ADR-002](./docs/adr/ADR-002-client-managed-mcp-deferred-loading.md) · [ADR-003](./docs/adr/ADR-003-three-way-retrieval-boundary.md) · [ADR-004](./docs/adr/ADR-004-worktree-isolation-and-typed-mailbox.md) · [ADR-005](./docs/adr/ADR-005-two-layer-compression-and-pair-consistency.md) · [ADR-006](./docs/adr/ADR-006-action-draft-hitl-and-dual-layer-eval.md)

### 工程子目录与实测报告
- [backend/pyproject.toml](./backend/pyproject.toml) — 后端 Python 3.12+ 依赖与工具配置
- [frontend/README.md](./frontend/README.md) — Next.js App Router + TypeScript + Tailwind 可观测研发工作台
- [evals/README.md](./evals/README.md) & [evals/results/eval_regression_summary.md](./evals/results/eval_regression_summary.md) — 双层 Eval 固定评测集与回归实测报告
- [benchmarks/README.md](./benchmarks/README.md) — B1 / B2 / B3 基准测试脚本与实测结果目录
- [training/README.md](./training/README.md) — 阶段 4 轨迹格式转换器（`training/trajectory_formatter.py`）与后训练规范
- [skills/issue-triage/SKILL.md](./skills/issue-triage/SKILL.md) — Skill YAML Frontmatter 规范示例
- [docker-compose.yml](./docker-compose.yml) & [.env.example](./.env.example) — 完整模式容器编排与环境变量模板
- [tests/unit/README.md](./tests/unit/README.md) & [tests/security/README.md](./tests/security/README.md) — 单元测试与红队安全测试清单
