# 🚀 Spring AI Recipes 实战教程 — ChatClient → RAG → MCP → Agent → A2A

> **Spring AI / Spring Boot AI Agent 中文实战教程**。从 ChatClient 基础对话出发，循序渐进覆盖 **RAG（检索增强生成）**、**MCP（Model Context Protocol）**、**语义缓存**、**多 LLM 动态切换**、**Agent 长期记忆**、**Skills 行为引导**、**Graph 工作流编排**、**A2A（Agent-to-Agent）** 以及 **语音聊天**，共 **24 个手写模块**，每个模块配套中文教程 + 关键概念速查。
>
> 基于 Spring Boot 4.1.0 + Spring AI 2.0.0 + Java 21 + Gradle 多模块构建，兼容 **OpenAI** 及 **DashScope（阿里云通义千问）** 等兼容端点。
>
> 📖 跟着 [Craig Walls 的 Spring AI Recipes](https://github.com/habuma/spring-ai-recipes) 官方正本，参考并重组为渐进学习路线。
>
> ⚠️ **版本说明**：原仓库基于 Java 25 toolchain；本课程统一 Java 21（Gradle Toolchain 自动下载）。若遇到 Java 25 专属写法需做适配。

---

## 🎯 先理清 Why：为什么学 Graph 工作流与多 Agent（学习动机）

> 建议**先读这一节再动手**：只有先想清楚「为什么需要图 / 为什么（不）需要多 Agent」，后面 24 个模块才不会变成"照抄代码"。下面是把阶段 7（记忆与 Agent 编排）里 graph / multi-agent 的讨论收敛出的结论（含 2026 年业界共识修正）。

### 一、为什么用 Graph（置信度 0.9）

线性 `prompt→工具→prompt` 链在四种需求出现时会崩溃：**循环**（写码→测试→改）、**条件路由**（金额超限才走法务）、**扇出/扇入**（多个研究 Agent 并行后汇总）、**中断恢复**（中途等人批准且不阻塞）。传统 DAG 编排器（Airflow）强制无环，表达不了这些。

图的答案：把流程声明成**显式有向图**——节点是处理单元、边是流转规则、状态在节点间自动传递。由此得到：类型化状态（每次执行是可检查/重放的快照）、检查点（崩溃可恢复、可"时间旅行"）、条件边（路由显式可静态推理）、HITL 中断（在指定边暂停等人）、子图复用、原生并行。一句话：**graph 把"流程"从"业务代码"里抽出来，让循环/分支/等人变成"加一条边"而不是重写 `while/if`。**

### 二、为什么（谨慎地）用多 Agent（"默认就该用"的基调置信度 0.6，结论本身 0.85）

**2026 业界共识：多 Agent 是手段不是目的，能用单 Agent 解决的不要堆 Agent。** 单 Agent + 结构化工具调用在**工具域 < ~12** 时于准确性、成本、可调试性上全面占优；强拆多 Agent 通常带来 **+30~70% 延迟、2~5 倍成本**，且 **Agent > 3 个就开始失控**。

多 Agent 仅在三类场景被证明合理：①**真并行**独立子任务；②**单 Agent 上下文装不下**（长文档/跨库）；③**对抗性验证**（生成→批评→修订）。落地优先 **supervisor / subagent（主从）** 模式（协调者条件边派活、worker 回灌协调者形成 loop），而非平等 peer 多 Agent——而主从回灌恰好就是图的循环/回边用武之地。

> 本项目阶段 7 的 `22-graph-workflow` 是「单协调者 + 静态一次性路由」，**还不是真正多 Agent 协作**；它先把"图"这层讲透，多 Agent 协作（supervisor 回环）是其自然延伸。

### 三、面试高频 Q&A

**Q1：什么时候该用多 Agent，什么时候单 Agent 就够？**
A：默认单 Agent。多 Agent 仅在工具域 > ~12、需要真并行、单 Agent 上下文溢出、或需要对抗性验证（生成-批评-修订）时才合理。否则多 Agent 只会更慢更贵更难调试。
**Confidence**: 0.85 · **Source**: [agentmodeai 2026 decision framework](https://agentmodeai.com/single-agent-vs-multi-agent-decision-framework/)、[thinking.inc 2026](https://thinking.inc/en/blue-ocean/comparisons/single-agent-vs-multi-agent/)

**Q2：为什么用 Graph 编排 Agent，而不是直接写 if/else + while？**
A：图显式建模循环、条件边、扇出扇入、中断恢复；带来类型化状态、检查点可重放、节点可独立测试、可观测、子图可复用。线性代码把这些搅进业务里，加 loop/HITL 要改结构、难测难观测。
**Confidence**: 0.9 · **Source**: [Zylos 2026 graph orchestration](https://zylos.ai/research/2026-04-14-graph-based-agent-workflow-orchestration-production/)

**Q3：Graph 和 Airflow/Prefect 这类 DAG 编排器有何不同？**
A：DAG 强制无环，适合每步产出固定的 ETL；LLM Agent 的迭代循环是特性不是 bug，图支持循环与动态子图，DAG 表达不了。
**Confidence**: 0.85 · **Source**: Zylos 2026

**Q4：什么是 Supervisor / Subagent 模式？为什么它是多 Agent 的推荐默认？**
A：一个协调者节点用条件边派活，worker 跑完回灌协调者形成 loop。业界 80% 的"多 Agent 成功案例"其实是 subagent（主从），平等 peer 多 Agent 往往更慢更贵更不可靠。
**Confidence**: 0.85 · **Source**: [jishuzhan 2026](https://jishuzhan.net/article/2061409080023003138)、OpenAI Swarm、Anthropic Subagents 实践

**Q5：多 Agent 会带来哪些具体代价？**
A：每次交接 +1 个完整 LLM 推理周期（延迟 +30~70%）、成本 2~5 倍、跨代理状态需重放多个 trace 才能调试、每个委托边界都是提示注入攻击面。
**Confidence**: 0.85 · **Source**: thinking.inc 2026、agentmodeai 2026

**Q6：怎么判断一个任务"该用 Workflow 还是 Agent"？**
A：步骤明确且可预测 → Workflow（图/DAG）；需要模型在运行时动态决策、探索 → Agent。先从最简架构起步，别一上来就堆 Agent。
**Confidence**: 0.8 · **Source**: [Anthropic Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)、jishuzhan 决策树

**Q7：在 Spring AI Alibaba Graph 里，节点 / 边 / 状态分别是什么？**
A：节点 = `NodeAction`（`apply(OverAllState) -> Map<String,Object>`）；边 = `addEdge` / `addConditionalEdges`；状态 = `OverAllState`，由 `KeyStrategy`（Replace/Append）决定合并语义。节点返回值按策略合并回状态。
**Confidence**: 0.9 · **Source**: 本项目 `22-graph-workflow`（StateGraph 实现）

**Q8：HITL（Human-in-the-Loop）在图里怎么实现？**
A：在关键边/节点前 `interrupt()` 暂停、持久化状态、等待外部输入后精确恢复，不阻塞线程——比在业务代码里塞 `waitForHuman()` 干净得多。
**Confidence**: 0.9 · **Source**: Zylos 2026、LangChain 官方 docs、本项目 `05-ask-user-question` / `22`

**Q9：多 Agent 之间怎么通信最稳？**
A：传递带 schema 的共享结构化工件（JSON / Pydantic / 带锁表 / 带 schema 的消息队列），而非自由文本摘要；否则接收方按自身先验解析，错误累积难追溯。
**Confidence**: 0.85 · **Source**: agentmodeai 2026

**Q10：为什么说"状态即契约"是写好图的一半？**
A：节点仅靠 `OverAllState` 的键通信，`KeyStrategy` 决定覆盖/追加语义；状态 schema 设计不好，契约冲突往往凌晨才在生产暴露。先设计好状态 schema，再写节点。
**Confidence**: 0.85 · **Source**: Zylos 2026 + 本项目 `22-graph-workflow`

---

## 🏷️ 关键词

`Spring AI` `Spring Boot` `AI Agent` `MCP` `Model Context Protocol` `RAG` `Retrieval-Augmented Generation` `Java 21` `Gradle` `LLM` `OpenAI` `DashScope` `通义千问` `Qwen` `ChatClient` `Function Calling` `Tool Calling` `Semantic Cache` `Structured Output` `A2A` `Agent-to-Agent` `Graph Workflow` `Voice Chat` `中文教程` `Spring AI 实战`

## 前置准备

1. JDK 21+（项目使用 Gradle Toolchain，会自动下载）
2. OpenAI API Key（或兼容 OpenAI API 的服务）

## 构建方式

本项目为多模块 Gradle 项目，根目录包含了共享的 Gradle Wrapper：

```bash
# 构建所有模块
./gradlew build

# 运行单个模块
./gradlew :01-chatloop:bootRun

# 从模块目录运行
cd 01-chatloop && ../gradlew bootRun
```

## 每个项目的结构

```
项目名/
├── build.gradle          # 模块专属依赖（版本由根项目统一管理）
├── KEY-CONCEPTS.md       # 关键概念速查
├── TUTORIAL.md           # 中文教程（原理 + 代码解读 + 运行指南）
└── src/main/
    ├── java/             # Java 源码
    └── resources/        # 配置文件
```

## 学习路线图

> 目录编号（`01-`…`24-`）按创建顺序；**学习顺序请遵循下方「阶段」分组与每表左侧的 `#` 列**。
> 已完成的 4 个模块（`01`–`04`）目录名保持不变，新模块从 `05` 顺延。

### 阶段 0 · 基础对话（Day 1）
| # | 项目 | 核心概念 | 状态 |
|---|------|---------|------|
| 1 | [01-chatloop](./01-chatloop/) | ChatClient + 聊天循环 + 短期 ChatMemory | ✅ 已完成 |
| 2 | [02-chatclient-customizer](./02-chatclient-customizer/) | ChatClientCustomizer 行为组合 + @Tool 函数调用入门 | ✅ 已完成 |
| 3 | [05-ask-user-question](./05-ask-user-question/) | LLM 向用户反问澄清（HITL 最基础形态） | ✅ 已完成 |

### 阶段 1 · 可观测性
| # | 项目 | 核心概念 | 状态 |
|---|------|---------|------|
| 4 | [03-logging](./03-logging/) | LLM 请求/响应日志 + HTTP 层日志 | ✅ 已完成 |
| 5 | [04-tool-call-advisor-logging](./04-tool-call-advisor-logging/) | ToolCallAdvisor 拦截完整工具调用链 | ✅ 已完成 |

### 阶段 2 · 工具调用深化
| # | 项目 | 核心概念 | 状态 |
|---|------|---------|------|
| 6 | [06-tool-choice-explanation](./06-tool-choice-explanation/) | LLM 如何选择 / 调用工具（决策过程） | ✅ 已完成 |

### 阶段 3 · RAG
| # | 项目 | 核心概念 | 状态 |
|---|------|---------|------|
| 7 | [07-essential-rag](./07-essential-rag/) | RAG 基础：向量存储 + 文档检索 | ✅ 已完成 |
| 8 | [08-tool-rag](./08-tool-rag/) | 工具调用 + RAG 混合实战 | ✅ 已完成 |

### 阶段 4 · 安全与结构化输出
| # | 项目 | 核心概念 | 状态 |
|---|------|---------|------|
| 9 | [09-safeguard-advisor](./09-safeguard-advisor/) | 输入安全防护栏 | ✅ 已完成 |
| 10 | [10-output-safeguard-advisor](./10-output-safeguard-advisor/) | 输出安全防护栏 | ✅ 已完成 |
| 11 | [11-structured-output](./11-structured-output/) | 结构化输出：模型按 JSON Schema 返回，并由内置 StructuredOutputValidationAdvisor 校验/自动重试 | ✅ 已完成 |

### 阶段 5 · 缓存与多模型
| # | 项目 | 核心概念 | 状态 |
|---|------|---------|------|
| 13 | [13-semantic-caching](./13-semantic-caching/) | 语义缓存：相似问题复用 LLM 响应（内置 SemanticCacheAdvisor + 内存余弦实现） | ✅ 已完成 |
| 14 | [14-multi-llm](./14-multi-llm/) | 多 LLM 动态切换：运行时在多个 ChatClient 间切换（本机用 DashScope 的 qwen-plus / qwen-max 两个模型演示） | ✅ 已完成 |

### 阶段 6 · MCP（含服务端采样与鉴权）
| # | 项目 | 核心概念 | 状态 |
|---|------|---------|------|
| 15 | [15-stdio-mcp-server](./15-stdio-mcp-server/) | STDIO MCP Server：通过 MCP 协议（STDIO 传输）暴露工具，不依赖 LLM key | ✅ 已完成 |
| 16 | [16-streamable-http-mcp-server](./16-streamable-http-mcp-server/) | 可流式 HTTP MCP Server：同款 `@McpTool` 换 Streamable HTTP 传输（端口 3000、可远程/多 client） | ✅ 已完成 |
| 17 | [17-secured-mcp-server-api-key](./17-secured-mcp-server-api-key/) | MCP 鉴权（生产刚需）：在 16 的 HTTP server 上叠加 Spring Security + `mcp-server-security`，仅持 `X-MCP-API-KEY: <id>.<secret>` 的 client 可调用 | ✅ 已完成 |
| 18 | [18-mcp-sampling](./18-mcp-sampling/) | 服务端采样（MCP 与 LLM 协作核心）：HTTP Server 暴露 `get-cruise-writeup`，通过 `McpSyncRequestContext.sample()` 反向请求 client 调 LLM（server 自身不持 LLM） | ✅ 已完成 |
| 19 | [19-mcp-client](./19-mcp-client/) | MCP Client 消费远程工具（串联前序 Server），把远端 `@McpTool` 当本地工具调，闭环成立 | ✅ 已完成 |

### 阶段 7 · 记忆与 Agent 编排
| # | 项目 | 核心概念 | 状态 |
|---|------|---------|------|
| 20 | [20-longterm-memory](./20-longterm-memory/) | Agent 长期记忆（AutoMemoryToolsAdvisor 落盘目录，跨会话持久；召回建议用 qwen-max） | ✅ 已完成 |
| 21 | [21-skills](./21-skills/) | Skills 引导 Agent 行为（SkillsTool 把 SOP/提示词当工具，模型按需取用；取用建议用 qwen-max） | ✅ 已完成 |
| 22 | [22-graph-workflow](./22-graph-workflow/) | 图结构 Agent 工作流：`StateGraph` 客服分诊（分类→条件路由→账单/技术支挌节点），用 Spring AI Alibaba Graph 实现有状态可编排流程（loop / HITL 见正本独立目录，待扩展） | ✅ 已完成 |
| 23 | [23-a2a](./23-a2a/) | Agent-to-Agent：把天气 Agent 经 A2A 协议暴露为 Server，并由同一进程控制台 Client 通过 TaskTool 跨 HTTP 调用（Client+Server 合一，含 AgentCard/TaskTool/A2ASubagent） | ✅ 已完成 |

### 阶段 8 · 收尾
| # | 项目 | 核心概念 | 状态 |
|---|------|---------|------|
| 24 | [24-voicechat](./24-voicechat/) | 语音聊天：STT(whisper) + ChatClient 对话 + TTS 朗读合一，用 `/record`、`/stop` 录音；并加固了 TTS 调用失败的健壮性 | ✅ 已完成 |

### 拓展区（不编号，按需选学）
- `todo-write-tool`：工具即状态（让 LLM 写结构化待办）
- `mcp-elicitation`：服务端反向采集用户输入
- `mcp-logging` / `mcp-prompts` / `mcp-prompt-completions` / `mcp-tool-filtering` / `mcp-tool-progress`：MCP 进阶特性
- `embabel-hello` / `embabel-hitl` / `embabel-state`：目标驱动式 Agent 框架（另一范式，建议另开分支）
- `semantic-caching-anyvs` / `voicechat-tts-elevenlabs`：变体实现

## 与原仓库的取舍说明

本路线基于 `habuma/spring-ai-recipes`（原仓库约 40 个 recipe 目录）裁剪 / 重组为 24 个核心模块 + 拓展区。每一项决策的出发点：

- **新增 `05-ask-user-question`（阶段 0）**：原仓库有、旧计划漏了。它是 Human-in-the-Loop 最基础的形态，比 RAG 更该早学，放在函数调用入门之后最顺。
- **日志类集中到阶段 1**：旧顺序把「函数调用 → 日志 → 工具日志 → 工具决策」切开。集中后工具概念连续，日志作为「通用可观测性」成块学习。
- **MCP 从 3 节扩到 5 节（新增 `17-secured-mcp-server-api-key`、`18-mcp-sampling`）**：原仓库有 11 个 MCP recipe，旧计划只留 3 个「能跑通」的，丢了 `sampling`（服务端反向采样，理解 MCP↔LLM 协作的关键）与鉴权（生产刚需）。`mcp-client` 放到 MCP 阶段末，先懂提供方再懂消费方。
- **结构化输出合并为单个模块 `11`**：原仓库只有 `structured-output-validation` 一个结构化输出 recipe（它本身就把"产出结构化对象 + 校验/重试"合在一起），并不存在独立的"基础 Bean Output"模块。故原计划拆成的 `11` 基础 + `12` 校验合并为 `11`，避免臆造正本没有的模块。
- **`20-longterm-memory` 前移**：与阶段 0 的短期 `ChatMemory` 形成「记忆」主线呼应，并在 Agent 编排前建立「状态」概念。
- **合并项**：`a2a` 的 Client+Server 合一、`graph-workflow` 的 loop+hitl 整合、`voicechat` 的 STT+TTS 合一，均为减少重复。
- **`Embabel` 系列降为拓展区（判断性取舍）**：Embabel 是目标驱动式另一套 Agent 范式，与 Spring AI 原生态风格不同。主线聚焦原生态 Agent，代价是少了一种范式视角——若想覆盖，建议另开分支而非塞进核心。
- **砍掉的变体**：`semantic-caching-anyvs`、`skillsjars`、`voicechat-tts-elevenlabs` 及各 MCP 子特性降为拓展区，保持核心 24 节紧凑。
- **Java 版本统一为 21**：原仓库用 Java 25 toolchain，计划统一为 21 并标注适配说明，消除照搬代码的版本坑。

---

## 👤 关于作者

**Jimmy（cookiespiggy）** · 全栈工程师 / AI 应用开发者

持续输出 Spring AI 中文实战内容。如果这个项目对你有帮助，欢迎 Star ⭐ 和 Fork！

- 🐙 GitHub：[@cookiespiggy](https://github.com/cookiespiggy)
- 📖 项目主页：<https://github.com/cookiespiggy/spring-ai-recipes-learning>

> 💡 学习 Spring AI 最好的方式就是动手写代码 —— 每个模块都经端到端验证，确保可运行、可理解。
