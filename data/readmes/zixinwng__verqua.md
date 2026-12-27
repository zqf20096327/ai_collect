<p align="center">
  <img src="./docs/assets/verqua-logo.svg" alt="Verqua" width="367" height="80" />
</p>

<p align="center">
  <strong>端到端搜索质量与相关性运营平台</strong><br />
  覆盖离线评测、Badcase 治理、规则与 Open LTR、A/B 实验、AI 回答与 Fail-Open 网关。
</p>

<p align="center">
  <strong>简体中文</strong> | <a href="./README.en.md">English</a>
</p>

<p align="center">
  <a href="https://github.com/zixinwng/verqua/actions/workflows/ci.yml"><img src="https://github.com/zixinwng/verqua/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0-blue.svg" alt="License: AGPL-3.0" /></a>
  <a href="./packages/sdk/LICENSE"><img src="https://img.shields.io/badge/sdk%20license-Apache--2.0-green.svg" alt="SDK License: Apache-2.0" /></a>
  <a href="https://nodejs.org/"><img src="https://img.shields.io/badge/node-%3E%3D22.12-brightgreen.svg" alt="Node >= 22.12" /></a>
  <a href="./docker-compose.yml"><img src="https://img.shields.io/badge/docker-compose%20ready-2496ED.svg" alt="Docker Compose" /></a>
</p>

---

## 在线演示与界面预览

- **在线 Demo**：[Verqua 在线演示控制台](https://verqua.zixinwng.workers.dev/) *(公共演示环境，请勿录入真实密钥或敏感数据)*
- **演示账号**：租户 `demo` · 邮箱 `admin@verqua.dev` · 密码 `verqua123`（登录后默认进入 AI 助手 `/assistant`）
  - 其余预置账号（密码同为 `verqua123`）：`reviewer@verqua.dev`（`editor`）、`annotator@verqua.dev`（租户 `viewer` / 主搜标注员 `annotator`，登录后进入标注台 `/eval/tasks`）、`ops@verqua.dev`（`admin`）——用于 [双人审批与多角色演示](./docs/guides/demo-walkthrough.md)。

### 界面预览

以下截图均来自预置 `demo` 租户的中文界面（`zh-CN`）与浅色模式，采用 2× Retina 高清分辨率（宽 `3840px`）。点击任意图片可查看原图。英文界面截图见 [English README](./README.en.md#visual-preview)。

**AI 助手（登录后默认首页）** —— 自然语言跨模块诊断：只读工具调用过程溯源、P0 护栏 critical 与 P95 延迟劣化分析、影响面与处置优先级建议（`/assistant`）：

[![AI 助手](./docs/assets/zh-CN/ai-assistant.png)](./docs/assets/zh-CN/ai-assistant.png)

**健康度总览（指挥中心）** —— 线上搜索健康度指标、优先行动中心、搜索治理闭环五阶段漏斗与进行中的线上实验（`/overview`）：

[![健康度总览](./docs/assets/zh-CN/hero-overview.png)](./docs/assets/zh-CN/hero-overview.png)

**离线评测与回归门禁** —— 基线/候选 NDCG@10 对比、放行红线阈值校验与回退查询处置（`/eval/gates/:id`）：

[![离线评测与回归门禁](./docs/assets/zh-CN/eval-workbench.png)](./docs/assets/zh-CN/eval-workbench.png)

**规则沙箱 SERP 对比** —— `iphone16pro` 回放展示 QU 拆词与同义词扩展、配件降权、规则前后排名升降与命中规则标签（`/rules/sandbox`）：

[![规则沙箱 SERP 对比](./docs/assets/zh-CN/rules-sandbox.png)](./docs/assets/zh-CN/rules-sandbox.png)

**线上实验报告与护栏** —— 95% 置信区间、p 值显著性、零结果率硬护栏触发与「回滚」建议（`/experiments/:id`）：

[![线上实验报告与护栏](./docs/assets/zh-CN/experiments-ai-answer.png)](./docs/assets/zh-CN/experiments-ai-answer.png)

---

## 系统架构与定位

- **引擎中立的质量治理层**：架在 **Elasticsearch**、**OpenSearch** 或任意 **REST JSON** 搜索引擎之上，无需重写底层引擎或锁定厂商。
- **完整五步搜索质量闭环**：打通「离线评估 → Badcase 诊断治理 → 规则/管线/LTR/AI 回答迭代 → 线上 A/B 实验 → 在线接管」，全链路可追溯。
- **零侵入与人工审批门禁**：在线请求经 Node 22 / Cloudflare Workers Fail-Open 网关转发，涉及生产影响的变更与版本发布必须经人工确认后执行。

```mermaid
flowchart LR
  subgraph Online["在线数据面 (Fail-Open)"]
    Client["业务应用 / 浏览器 / @verqua/sdk"] --> GW["@verqua/gateway\n(Node 22 / Cloudflare Workers)"]
    GW --> Engine["上游搜索引擎\n(Elasticsearch / OpenSearch / REST / Demo)"]
    GW --> Extras["QU / 规则 / Open LTR /\n补全 (/v1/suggest) / AI 回答 SSE"]
    Extras --> GW
  end

  subgraph Loop["质量控制面 (五步闭环)"]
    Tel["遥测与指标汇总\n(tel_*, known 溯源)"] --> Eval["1. 离线评测与门禁\n(eval)"]
    Eval --> Cases["2. Badcase 治理\n(cases)"]
    Cases --> Strategy["3. 规则、管线、LTR、\n补全与 AI 回答 (rules)"]
    Strategy --> Exp["4. 线上 A/B 实验\n与护栏告警 (experiments)"]
    Exp --> Approve["人工审批与审计\n(dual_review / change_requests)"]
  end

  Client -. "POST /v1/telemetry/events" .-> Tel
  GW -. "曝光 / 零结果 / 延迟" .-> Tel
  Approve -. "生效规则集与管线下发" .-> GW
  Engine -. "实时连接器" .-> Eval
  Engine -. "沙箱回放" .-> Strategy
```

---

## 核心能力矩阵

| 能力域 | 核心特性 |
| :--- | :--- |
| **AI 助手（默认首页 `/assistant`）** | 自然语言跨模块查询与诊断，复用 `@verqua/mcp` 工具源并继承调用者 RBAC 与项目权限；多轮工具调用溯源、历史会话、快捷指令与实时脉搏指标；写操作（`write_confirm`）暂停等待对话内人工确认，L2 生产审批/激活/结题等受限工具（`restricted`）不对模型开放，AI 回答类工具按项目开关启用。 |
| **离线评测与回归门禁 (`eval`)** | 遥测预设（Top PV / 零结果 / 低 CTR）与低分查询集、人机协同预标注与仲裁工作台、盲测校准与 Prompt 锁定、基线/候选回归门禁。 |
| **Badcase 治理 (`cases`)** | 遥测异常自动扫描、单 Query AI 自动诊断、语义归簇与合并建议、人工确认归因、双轨分流（规则轨 / 算法模型轨 / 数据工程轨）与 7 日修复验证。 |
| **规则、管线、QU、补全与 Open LTR (`rules`)** | 可插拔阶段管线（`recall` / `rank` / `rerank` / `ad_mix` / `rule_hook`）、版本化规则集与两级黑名单、Query Understanding、低延迟 `/v1/suggest` 搜索补全（内置或外部接管）、开放式排序模型与 Auto-LTR、单条/批量 SERP Before/After 沙箱。 |
| **搜索 AI 回答（AI Answers）** | 多源 RAG 与 SSE 流式输出、触发策略与 Prompt 版本管理、5 维质量评估、会话解决率埋点与防虹吸护栏。 |
| **线上 A/B 实验 (`experiments`)** | 正交实验层与桶位冲突检测、自定义指标库（`core_search` / `ai_answer` / 自定义）、Welch t 检验、95% Wald 置信区间、SRM 检测、自动护栏告警/暂停与结题联动上线。 |
| **Fail-Open 网关、SDK、CLI 与 MCP** | Node 22 / Cloudflare Workers 双运行时网关、**Apache-2.0** 协议 `@verqua/sdk`（`createTelemetryClient` 与本地分桶）、统一 `@verqua/cli` 以及面向 AI Agent 的 `@verqua/mcp` stdio 服务。 |
| **多租户与生产治理** | 租户模块开关（`eval` / `cases` / `rules` / `experiments`）、项目级 RBAC、发布审批策略（`dual_review` / `self_review` / `gate_auto_admit`）、人工独占生产 `change_requests`、加密密钥、审计日志与中英双语界面。 |

---

## 快速启动（3 分钟）

### 方式一：Docker Compose（推荐自托管）

```bash
cp .env.example .env
# 公网或生产部署前务必替换默认密钥：openssl rand -hex 32
# 带上内置 demo-v2 搜索引擎（396 条商品），开箱即可体验评测、沙箱与实验
docker compose --profile demo up -d --build
```

- Web 控制台：`http://127.0.0.1:8080`
- API 服务：`http://127.0.0.1:8790`
- 网关服务：`http://127.0.0.1:8787`
- `--profile demo` 会一并启动内置 `demo-v2` 引擎；若接入自有 Elasticsearch / OpenSearch / REST 搜索引擎可省略该参数，并在连接器中配置上游地址。PostgreSQL 与 Cloudflare Workers 部署详情见 [自托管与部署指南](./docs/guides/self-hosting.md)。

### 方式二：本地全栈（开发与体验）

环境要求：**Node.js >= 22.12** 与 **pnpm 10**（`corepack enable`）。

```bash
pnpm install
pnpm dev:fullstack
```

- Web 控制台：`http://127.0.0.1:5173`（默认登录：`demo` / `admin@verqua.dev` / `verqua123`）
- API 服务：`http://127.0.0.1:8790`（默认持久化 SQLite：`.local/verqua-dev.sqlite`）
- Demo 搜索引擎：`http://127.0.0.1:7801`（396 条商品、13 类目、7 类可复现 Badcase）
- 随时通过 `pnpm dev:fullstack --reset` 清空本地状态并重新灌入演示数据。

---

## 文档导航

| 文档 | 内容说明 |
| :--- | :--- |
| [文档总览](./docs/README.md) | 使用指南、截图资产、演进 Backlog 与历史需求归档索引。 |
| [自托管与部署指南](./docs/guides/self-hosting.md) | Docker 多 target 镜像、Compose、PostgreSQL、环境变量全表、Cloudflare Workers + D1 与验证命令。 |
| [架构设计概览](./docs/guides/architecture.md) | Monorepo 分层、双数据库方言（SQLite/D1 + PG）、五步闭环数据流与 RBAC/审批安全模型。 |
| [连接器、SDK 与网关接入](./docs/guides/connectors-and-sdk.md) | ES/OpenSearch/REST 连接器、LLM 探活与启发式兜底、`@verqua/sdk` 埋点、网关、CLI 与 MCP。 |
| [Demo 演练指南](./docs/guides/demo-walkthrough.md) | 4 个演示账号、`demo-v2` 数据集、双人审批与生产变更审批演示、中英双语切换。 |
| [设计体系](./DESIGN.md) | 高对比单色画布 + Geist 字体设计规范与全局 UX 约束。 |
| [安全策略](./SECURITY.md) | 安全漏洞私密上报方式。 |

---

## 项目定位与开源协议

本项目以实际搜索质量运营与个人端到端系统架构能力展示为主，欢迎提交 Issue 与技术讨论。

- **开源协议与双授权说明**：本项目主代码以 **`AGPL-3.0-only`** 开源（[`LICENSE`](./LICENSE)），客户端集成包 `packages/sdk` 单独以 **`Apache-2.0`** 开源（[`packages/sdk/LICENSE`](./packages/sdk/LICENSE)）；如需闭源商用或企业授权，请通过 GitHub 联系作者获取商业许可。
- **商标声明**：“Verqua” 名称与品牌标识保留权利，二次分发不得冒充官方版本。
