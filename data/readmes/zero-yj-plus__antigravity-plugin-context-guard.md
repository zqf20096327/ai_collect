# Antigravity Context & Stream Guard | 上下文与流防爆卫士

**[English](#english)** | **[简体中文](#zh-cn)** | **[独立中文页 (README.zh-CN.md)](./README.zh-CN.md)**

<a id="english"></a>

A zero-dependency native plugin for **Google Antigravity** that eliminates **60-second SSE `unexpected EOF` retry death spirals** and **context window bloat** using runtime transcript hooks, chunked file writes, native subagent isolation, and lightweight disk checkpoints.

---

## Why Does Your Agent Hit Infinite Retries at Second 60?

Most developers blame "long chats" or "server outages" when Antigravity enters an endless retry loop (`stream reading error: unexpected EOF`). Forensic inspection of `transcript.jsonl` reveals the real culprit: **output-side single-tool-call stream saturation**.

```mermaid
sequenceDiagram
    participant A as Antigravity Client
    participant P as Proxy / Gateway (60s Timeout)
    participant M as Model SSE Stream

    Note over A,M: Without Context Guard (100k+ input context + 1,000-line write_file)
    A->>M: streamGenerateContent?alt=sse (100k cached tokens)
    M-->>A: Reasoning + message text (0s - 15s)
    M-->>P: Streaming huge write_file JSON string (15s - 60s...)
    P--xA: 60s Proxy/Gateway Read Timeout -> unexpected EOF!
    Note over A: File never written -> Auto-Retry x8 repeats exact same 1,000-line write!

    Note over A,M: With Context Guard (Rules + Runtime Hook Breaker)
    A->>M: Chunked write_file <= 200 lines (~10s - 14s per turn)
    M-->>A: Slice 1 Overwrite=true (12s) -> Saved!
    M-->>A: Slice 2 Append=true (11s) -> Saved!
    M-->>A: Slice 3 Append=true (11s) -> Validated!
```

### How Existing Tools Compare

| Capability | `context-mode` | `planning-with-files` / `GSD` | **Context & Stream Guard** |
| :--- | :---: | :---: | :---: |
| Truncate terminal / build output | Yes | No | Via Subagent Isolation |
| Persistent Markdown progress | No | Yes | **Yes (`.agent-progress.md`)** |
| **Prevent 60s `write_file` SSE `EOF` loops** | No | No | **Yes (Chunked Rules + Runtime Hook)** |
| **Real-time `transcript.jsonl` EOF circuit breaker** | No | No | **Yes (`PreInvocation` Hook)** |
| **Token watermark alerts (85k / 140k)** | No | No | **Yes (`PreInvocation` Hook)** |
| Zero runtime dependencies & zero workflow lock-in | Yes | Partial | **Yes (Pure Node >= 18)** |

---

## What's Inside the Bundle

1. **Runtime Lifecycle Hooks (`hooks.json` + `scripts/guard-hook.mjs`)**
   - **Zero overhead on normal turns**: Reads only the last 64 KB of `transcriptPath` in `< 10ms` and outputs `{}` (0 extra tokens) when healthy.
   - **Stream Timeout Circuit Breaker**: Detects `unexpected EOF` / `stream reading error` / `Client.Timeout` on the previous turn and automatically injects an emergency directive forcing the model down to `<= 100` lines per tool call (`Overwrite: true` then `Append: true`).
   - **Token Watermark Monitor**: Tracks `input_tokens + cache_read_tokens` from transcript telemetry, alerting once at `85k` (warning) and `140k` (critical handoff / `/compact`).
   - **SessionStart Checkpoint Discovery**: Detects an existing `.agent-progress.md` in the workspace when starting a fresh chat so the agent resumes without re-ingesting 150+ KB of raw PRDs.
2. **Always-On Guard Rules (`rules/AGENTS.md`)**
   - Enforces `<= 220` lines per `write_file` / `edit_file`, delegates >40 KB multi-doc reads and verbose test runs to native `invoke_subagent` (`research` / `self`), and keeps `.agent-progress.md` updated on multi-phase builds.
3. **On-Demand Relay Skill (`skills/checkpoint-handoff/SKILL.md`)**
   - Activated via `/checkpoint-handoff` or automatically on spec-heavy multi-milestone projects.

---

## Quick Install

### Option 1: `npx` (Recommended — Cross-Platform)

```bash
# Install globally for all Antigravity sessions
npx antigravity-plugin-context-guard install

# Or install per-workspace (.agents/plugins/context-guard)
npx antigravity-plugin-context-guard install --workspace

# Check status or uninstall
npx antigravity-plugin-context-guard status
npx antigravity-plugin-context-guard uninstall
```

### Option 2: Direct Git Clone into Antigravity Plugins

```bash
# macOS / Linux
git clone https://github.com/zero-yj-plus/antigravity-plugin-context-guard.git ~/.gemini/config/plugins/context-guard
```

```powershell
# Windows PowerShell
git clone https://github.com/zero-yj-plus/antigravity-plugin-context-guard.git "$HOME\.gemini\config\plugins\context-guard"
```

Changes take effect **live** on the next conversation turn in Google Antigravity — no restart or host-bundle patching required.

---

## Optional Configuration

Create `~/.gemini/config/context-guard.json` (global) or `<workspace>/.agents/context-guard.json` (per-project) to customize thresholds:

```json
{
  "warnTokens": 85000,
  "criticalTokens": 140000,
  "autoBreakEofLoop": true,
  "detectProgressFile": true,
  "progressFileName": ".agent-progress.md",
  "lang": "auto"
}
```

- `lang`: `"auto"` (detects OS locale for inline UI notices), `"en"`, or `"zh"`.

---

## Development & Testing

```bash
npm test
```

## License

MIT

---

<a id="zh-cn"></a>

## 简体中文说明（上下文与流防爆卫士）

专为 **Google Antigravity** 打造的零依赖原生插件，通过 **运行时日志熔断钩子（`hooks.json`）+ 大文件强制分块写入规则 + 原生子智能体上下文隔离 + 磁盘轻量断点锚点**，从根源终结 **第 60 秒准时触发的 `unexpected EOF` 无限重试死循环** 与长会话上下文膨胀。

### 为什么你的 Antigravity 总在第 60 秒报 `unexpected EOF` 并无限重试？

通过对底层会话日志 `transcript.jsonl` 的实测复盘：当主会话累积了较高上下文（如 100k tokens），且模型在单次 `write_file` 工具调用中试图一次性吐出上千行代码（例如 30+ 张表的 `schema.prisma` 或长 SQL 迁移）时，单轮 SSE 流传输会超过 **60 秒**，直接触发本地代理节点或网关的 60 秒流读取超时（`stream reading error: unexpected EOF`）。由于文件未落盘，自动重试与手动重试每次醒来仍试图一次性写完上千行，从而陷入死循环并迅速烧光额度。

### 核心防爆机制

1. **运行时硬护栏钩子（`hooks.json` + `scripts/guard-hook.mjs`）**
   - **平时零开销**：仅读取 `transcriptPath` 尾部 64 KB（`< 10ms`），会话健康时返回 `{}`，**零额外 Token 消耗**。
   - **流超时实时自动熔断（`PreInvocation`）**：一旦检测到上一轮出现 `unexpected EOF` / `stream reading error` / `Client.Timeout`，下一轮自动注入强制降级指令，将单次工具写入切换为 **<= 100 行极小分块追加模式**，瞬间打破重试死循环。
   - **上下文水位雷达（`PreInvocation`）**：实时追踪 `input_tokens + cache_read_tokens`，在 `85k`（提醒下沉子智能体）与 `140k`（提示落盘并执行 `/compact` 或换新会话）各精准预警一次。
   - **新会话断点感知（`SessionStart`）**：新开聊天若检测到工作区存在 `.agent-progress.md`，自动引导直接续接，避免重复吞入十几万字原始 PRD。
2. **常驻全局防爆规则（`rules/AGENTS.md`）**
   - 限制单次 `write_file` / `edit_file` 不超过 **220 行**；超过 40 KB 的多文档精读、全库检索与冗长测试排错自动派发给原生 `invoke_subagent`（`research` / `self`）。
3. **按需断点接力技能（`skills/checkpoint-handoff/SKILL.md`）**
   - 支持 `/checkpoint-handoff` 调用，在多阶段工程中自动维护 120 行以内的 `.agent-progress.md` 进度锚点。

### 一键安装（中文速查）

```bash
# 方式一：npx 一键全局安装（推荐，Windows / macOS / Linux 通用）
npx antigravity-plugin-context-guard install

# 仅安装到当前项目工作区（.agents/plugins/context-guard）
npx antigravity-plugin-context-guard install --workspace

# 查看安装状态 / 卸载
npx antigravity-plugin-context-guard status
npx antigravity-plugin-context-guard uninstall
```

```powershell
# 方式二：Git 直接克隆至官方插件目录（Windows PowerShell）
git clone https://github.com/zero-yj-plus/antigravity-plugin-context-guard.git "$HOME\.gemini\config\plugins\context-guard"
```

```bash
# 方式二：Git 直接克隆至官方插件目录（macOS / Linux）
git clone https://github.com/zero-yj-plus/antigravity-plugin-context-guard.git ~/.gemini/config/plugins/context-guard
```

> 安装后在 Google Antigravity 中**下一轮对话自动热生效**，无需重启客户端，不修改任何宿主核心文件（如 `workbench.html`）。完整中文对照表格与配置项也可查看 [README.zh-CN.md](./README.zh-CN.md)。
