<p align="center">
  <img src="./assets/banner.svg" alt="dsh-plugin-memory-bridge Banner" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-0.4.1-f59e0b?style=flat-square" alt="version 0.4.1" />
  <img src="https://img.shields.io/badge/LLM_Cost-0_Tokens-38bdf8?style=flat-square" alt="0 LLM Tokens" />
  <img src="https://img.shields.io/badge/dependencies-0_runtime-10b981?style=flat-square" alt="zero runtime dependencies" />
  <img src="https://img.shields.io/badge/node-%3E%3D18.18-slate?style=flat-square" alt="node >= 18.18" />
  <img src="https://img.shields.io/badge/license-MIT-a78bfa?style=flat-square" alt="MIT license" />
</p>

**DeepSeek Harness (`dsh`) 零依赖、零 LLM 成本「会话内压缩 + 跨会话项目记忆 + 防失忆简报」三位一体插件**（基于 Cordis 架构）。直接继承官方 `@deepseek-ai/dsh-compaction-basic`，复用官方 `ctx.tokenMeter` 与工具配对边界校验，用毫秒级本地归约替代 LLM 摘要；`v0.4.1` 支持短期项目约束 TTL 自动过期、同会话同版本记忆注入去重，以及 `appendOnlyPrefix` 多轮压缩追加冻结前缀以保 KV-Cache；同时在 `v0.4.0` 把会话内的硬约束与决策沉淀为跨会话工程记忆，并在新会话冷启动或派发子代理时编译出 `<=1500` 字的开工简报——**无需 Python、无需后台服务、零 npm 运行时依赖**。

---

## 架构一览（虚拟内存换页 + 持久化防失真）

<p align="center">
  <img src="./assets/architecture.svg" alt="Virtual Memory Compaction Architecture" width="100%" />
</p>

---

## 为什么用它替代默认 `dsh-compaction-basic`？

| 维度 | 官方 `dsh-compaction-basic` | **`dsh-plugin-memory-bridge`** |
| :--- | :--- | :--- |
| **安装门槛** | 内置 | **零 Python、零外部服务**，一条 `dsh plugin add` 开箱即用 |
| **压缩阶段 LLM 消耗** | 每轮调 `ctx.llm.stream()`（4 轮实测消耗 **44,206 Tokens**） | **0 LLM Tokens**（纯本地 6 类工程事件归约，约 15ms） |
| **多轮连续压缩防失真** | 对旧摘要再摘要，易出现“复印机失真”与漏/编待办 | 按 `session.id` 持久化 `carry_state`，重启不断链，硬约束 **100%** 留存 |
| **20 题多轮续答实测** | 16/20（80%，动态待办仅 1/4） | **19/20（95%，+15pp，压缩阶段 0 Tokens）** |
| **被压工具输出 / 报错栈** | 裁剪/摘要后难以原样找回 | 头尾保真卸载至 Swap，自动注册 `memory_bridge_swap_recall` 工具精确回捞 |
| **短冷区安全保护** | 摘要大于原文会报错 | 动态自适应预算防触发 `summary-is-not-smaller` |
| **高可用兜底** | — | `remote(可选ONNX)` → `standalone(内置纯JS)` → `BasicCompactionEngine(LLM)` |

---

## v0.4.1：短期记忆 TTL、注入去重与 KV-Cache 冻结前缀

- **`ttlDays` 短期项目约束自动过期**：`saveProjectMemory` 与 `memory_bridge_project_remember` 支持可选 `ttlDays`，写入 `t_expired`；到期条目自动从召回与简报中跳过并计入 `stats.expiredSkipped`。
- **`injectedVersions` 同会话同版本去重**：`compileContextBrief` 支持传入/返回 `injectedVersions`，同会话内内容未变更的条目不再重复注入正文，改为一行摘要引用并统计 `dedupedItems` 与 `charsSavedByDedupe`。
- **`appendOnlyPrefix` 追加冻结前缀保 KV-Cache**：开启后多轮压缩的 Tier 1 严格保留上轮前缀行（0 字节偏移），新活跃约束/决策仅在预算内追加到末尾；`stats.prefix_lcp_ratio` 量化前缀稳定度（默认 `false` 保持向后兼容）。

---

## v0.4.0：跨会话项目记忆与防失忆简报

会话内压缩只覆盖单条会话；跨会话工程约束、架构决策与踩坑需要独立沉淀，子代理尤其容易在冷启动时遗漏。v0.4.0 在纯 JS 层补齐两层能力（零外部依赖、零 LLM 成本）：

- **项目长期记忆**：默认按 `repo` 隔离存放 `<swapDir>/projects/<repo>.json`，全局工程偏好存 `<swapDir>/projects/_owner.json`，采用 `.tmp.<pid>` + `renameSync` 原子写入；复用 `local-compactor.js` 的密钥脱敏（`[REDACTED_SECRET]`），自动同文去重。新条目含改口信号（`改用/改为/放弃/switched to/instead of`）且与旧条目存在文件/符号/语义关联，或文本重合度 `>= 0.55` 时，旧条目标记为 `superseded`（同文件下不同主题且无改口词的决策不会误替代），记录 `t_invalid` 与 `superseded_by` 双时间轴；召回默认仅返回活跃条目，问句含 `以前/原来/曾经/为什么放弃/history/previously` 或 `includeHistory=true` 时附带 `[已替代]` 历史。
- **防失忆简报编译器**：`compileContextBrief` 按预算（默认 `<=1500` 字）融合三段内容——项目长期铁律与相关决策、当前会话热状态（活跃硬约束/最新决策/未闭环待办/已修改文件）、相关 Swap 冷区指针（1~2 条精简原文提示）。

宿主工具与命令（可选注册，宿主无扩展点时静默跳过）：

| 工具 / 命令 | 用途 |
| :--- | :--- |
| `memory_bridge_swap_recall` | 会话内 Swap 冷区精确回捞 |
| `memory_bridge_project_remember` | 写入跨会话项目记忆（`scope: repo \| owner`） |
| `memory_bridge_project_recall` | 联合召回项目记忆与全局偏好，支持历史回溯 |
| `memory_bridge_promote` | 将当前会话 `carry_state` 中的活跃约束/决策升格到项目库（`dry_run` 可预览） |
| `memory_bridge_brief` / `/mb-brief` | 编译新会话或子代理开工简报 |

直接调用核心函数（`@dsh-plugin-memory-bridge/cross-session` 或主入口导出）：

```js
import {
  saveProjectMemory,
  recallProjectMemory,
  promoteSessionToProject,
  compileContextBrief,
} from "dsh-plugin-memory-bridge/cross-session";

saveProjectMemory({
  repo: "memory_bridge",
  kind: "constraint",
  content: "严禁改动上层 v2_final 任何代码或配置文件",
});

const brief = compileContextBrief({
  repo: "memory_bridge",
  sessionId: "session_round_1",
  task: "补齐跨会话记忆并回捞 MAX_WAL_FRAMES 4096",
}); // brief.brief.length <= 1500
```

---

## 实测表现

### 1. 本地零依赖双语基准（`npm run bench`，0 LLM Token）

| 场景 | 原文字数 | 压缩后 | 压缩比 | 耗时 | Swap 回捞 | 结果 |
| :--- | ---: | ---: | ---: | ---: | :---: | :---: |
| 中文多轮滚动压缩 + 重启恢复 | 8,910 | 413 | **4.6%** | 20.2 ms | PASS | PASS |
| 纯英文仓库重构 + 重启恢复 | 10,596 | 564 | **5.3%** | 13.5 ms | PASS | PASS |
| 密钥全谱系脱敏 + 大日志折叠 | 1,950 | 202 | **10.4%** | 5.6 ms | PASS | PASS |

### 2. `/mb-stats` 终端脱敏统计卡片

```text
╭──────────────────────────────────────────────────────╮
│  dsh-plugin-memory-bridge · Virtual-Memory Stats     │
├──────────────────────────────────────────────────────┤
│  累计压缩次数   : 6      (JS:6 / Py:0 / LLM:0)
│  冷区释放比例   : [███████████████████░] 94.5%
│  估算节省 Token : ~8,110 Tokens (0 LLM Cost)
│  Swap 精确回捞  : 3 次
│  平均压缩延迟   : 13.1 ms
╰──────────────────────────────────────────────────────╯
```

### 3. 一键启动交互式可视化演示面板

内置零外部 CDN 依赖的暗夜工程风可视化面板（含动态上下文水位条、Page-Out 换页动画、Swap 脉冲回捞实验室、跨会话记忆升格与子代理简报演示，以及本机 `_stats.json` 监控）：

```powershell
npm run demo
# 浏览器打开 http://127.0.0.1:8791（或直接双击打开 dashboard/index.html）
```

---

## 快速配置

<details open>
<summary><strong>方式 A：默认开箱模式（推荐，零后台服务）</strong></summary>

在 DSH 的 `cordis.yml` 中用本插件替代 `@deepseek-ai/dsh-compaction-basic`：

```yaml
plugins:
  dsh-plugin-memory-bridge:
    mode: standalone
    budgetChars: 3200
    keepRecentTurns: 0
    adaptiveBudget: true
    offload: true
    thresholdRatio: 0.8
    retainRatio: 0.16
```

</details>

<details>
<summary><strong>方式 B：进阶对接完整 Python <code>memory_bridge</code>（享本地 ONNX <code>bge-m3</code> 向量检索）</strong></summary>

```yaml
plugins:
  dsh-plugin-memory-bridge:
    mode: remote
    bridgeUrl: http://127.0.0.1:8770
    budgetChars: 3200
    keepRecentTurns: 0
    offload: true
```

</details>

---

## 隐私承诺与开发验证

- **零隐私采集**：本地账本 `~/.dsh/memory-bridge-swap/_stats.json` 仅记录纯数字指标（含 `projectMemoriesSaved` / `projectRecalls` / `briefsCompiled`），绝不写入任何对话原文、代码片段或文件路径。
- **一键运行测试与基准**：

```powershell
npm test      # 9 项全链路单测（含重启恢复 / 英文双语 / 跨会话记忆 / 防失忆简报 / 5 工具注册 / 降级）
npm run bench # 中英双语离线基准（0 LLM Token）
npm run demo  # 启动交互式可视化面板 (http://127.0.0.1:8791)
```
