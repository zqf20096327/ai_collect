# Antigravity Chat Importer

> 一键将本地 **Claude Code** 与 **Codex** 对话无缝导入 **Google Antigravity** —— 支持 4 级智能项目匹配、增量去重、完整 Markdown 归档与“点开即续聊”的上下文交接。

[English README](./README.en.md) · MIT 协议 · Python 3.10+（零第三方依赖）

---

## 为什么做这个工具？

在 **Claude Code / Claude Desktop（Code 标签）**、**Codex CLI / Desktop** 和 **Google Antigravity** 之间切换开发时，最痛的不是切工具，而是丢掉几十上百轮的排查过程、设计约束和当前进度。

**Antigravity Chat Importer** 是一个标准的 Antigravity 插件与 Skill（`/import-chats`），它能够：

- **只读扫描**本地 Claude 与 Codex 的 JSONL 日志（绝不修改源文件）。
- **自动去噪**：自动跳过 Claude 的自动安全审查 hook、Codex 的 Guardian 审查和子任务 rollout，只导入你真正的对话。
- **4 级智能项目匹配**：自动把对话原始目录（含子目录、Git worktree、搬家目录）匹配到你 Antigravity 里的对应项目。
- **完整归档 + 高密度交接**：导出完整可读的 `transcript.md` 与精炼的 `handoff.md`（自动保留历史压缩摘要 `compact summary`、改过的文件清单和最近多轮进展）。
- **官方 API 合规导入**：通过 Antigravity 官方 `ConversationService` 倒序创建对话，保证你最近活跃的对话排在侧边栏最上方，点开即可接着聊。

---

## 核心特性

### 1. 统一支持 Claude + Codex
- **Claude Code / Claude Desktop (Code)**：读取 `~/.claude/projects/` 与桌面端 `claude-code-sessions/`（自动获取桌面端标题与原始工作目录）。
- **Codex CLI / Desktop**：读取 `~/.codex/sessions/` 与 `session_index.jsonl`（可选 `--include-archived` 包含归档会话），支持直接传入 `codex://threads/<uuid>` 精准导入单条对话。

### 2. 4 级智能项目匹配
1. **精确路径匹配**：兼容 Antigravity 的普通本地文件夹与 Git 仓库项目。
2. **Git Worktree 与 Remote 还原**：自动把 `.claude/worktrees/...` 或 linked `.git` worktree 还原回主仓库，也支持按 Git `origin` remote URL 匹配。
3. **子目录向上归属**：例如 Codex 对话位于 `~/Documents/Codex/2026-11-26/task-a`，只要 Antigravity 里把父目录 `~/Documents/Codex` 加为项目，所有子目录对话都会自动归入其中。
4. **搬家目录兜底与自定义别名**：旧目录已不存在时，可按唯一同名项目兜底匹配，也可在 `~/.antigravity-chat-importer/aliases.json` 中配置路径映射。

### 3. 缺项目预检 + 增量去重
- 每次导入前先执行 `scan` 预检，明确列出“已匹配多少条”以及“还缺哪几个项目目录未添加到 Antigravity Projects”，方便你一键补加（**加一次，以后永久自动匹配**）。
- 所有已导入记录保存在 `~/.antigravity-chat-importer/state.json`，重复运行绝不建重复对话。

### 4. 三种导入模式
- **`handoff`（默认推荐）**：注入精炼上下文交接包（默认用轻量 `flash_lite` 省额度完成载入），点开即可直接说“继续”（随时切回主力模型）。
- **`empty`（零 Token 消耗）**：只创建带标题和项目归属的空对话，同时保存本地完整归档与总索引 `INDEX.md`。
- **`archive-only`（纯离线归档）**：不调用 Antigravity API，在任意外部终端都能把 Claude / Codex 对话导出成干净的 Markdown 归档。

---

## 快速安装（小白友好，任选一种）

### 方式 1：直接发一句话给 Antigravity（最简单！不用开终端、不用装 Git）

直接打开 **Antigravity** 任意对话，复制下面这句话发给它：

```text
帮我安装这个 Antigravity 插件：https://github.com/kuangre123/antigravity-chat-importer
```

Antigravity 会自己下载并安装到 `~/.gemini/config/plugins/antigravity-chat-importer`，全程无需敲任何命令。

---

### 方式 2：下载压缩包双击安装（像装普通软件一样）

1. 打开 [GitHub Releases 最新版本](https://github.com/kuangre123/antigravity-chat-importer/releases/latest)，下载 `antigravity-chat-importer-vX.Y.Z.zip`。
2. 解压后双击对应的安装文件：
   - **macOS**：双击 `双击安装-macOS.command`（首次如提示“无法验证开发者”，**右键点击 → 打开** 即可）
   - **Windows**：双击 `双击安装-Windows.bat`

---

### 方式 3：一行命令安装（不需要装 Git）

**macOS / Linux 终端**：
```bash
curl -fsSL https://raw.githubusercontent.com/kuangre123/antigravity-chat-importer/main/remote-install.sh | bash
```

**Windows (PowerShell)**：
```powershell
irm https://raw.githubusercontent.com/kuangre123/antigravity-chat-importer/main/install.ps1 | iex
```

---

### 方式 4：官方 CLI 或 `git clone`（开发者）

```bash
# 如果已安装 Antigravity CLI (agy)
agy plugin install https://github.com/kuangre123/antigravity-chat-importer

# 或直接 git clone
git clone https://github.com/kuangre123/antigravity-chat-importer.git \
  ~/.gemini/config/plugins/antigravity-chat-importer
```

> Antigravity 会自动加载 `~/.gemini/config/plugins/` 下的插件，**无需重启**，下一轮对话直接输入 `/import-chats` 即可使用。

---

## 使用示例

在 Antigravity 任意对话中输入：

```text
/import-chats scan all --limit 20
/import-chats codex 15
/import-chats claude 30
/import-chats codex://threads/01a21ad3-730a-7493-83af-064189d159c1
/import-chats all --project bike
/import-chats all --since 7d
```

### 进阶：配合 `/schedule` 实现每日自动增量同步

如果你平时还会同时用 Claude Code 或 Codex，可以直接用 Antigravity 内置的 `/schedule` 命令建一个定时任务，每天自动把新增对话同步进来：

```text
/schedule 每天 23:00 运行 /import-chats all --since 24h --only-matched
```

### 外部终端离线导出

在任意终端（无需在 Antigravity 内）都可以扫描或离线导出 Markdown 归档：

```bash
python3 skills/import-chats/scripts/import_chats.py scan --source all --limit 30
python3 skills/import-chats/scripts/import_chats.py import --source all --limit 30 --mode archive-only
```

---

## 自定义旧目录别名映射（可选）

如果某些旧项目文件夹曾经搬家或改名，可以创建 `~/.antigravity-chat-importer/aliases.json`：

```json
{
  "/Users/you/Documents/TRASNLATE": "/Users/you/TRASNLATE",
  "/Users/you/old-workspace/demo": "my-demo-project"
}
```

右侧既可以是新的磁盘路径，也可以直接写 Antigravity 中已有的项目名称。

---

## 安全性与边界说明

- **绝不改写原日志与内部配置**：对 `~/.claude/`、`~/.codex/` 和 `~/.gemini/config/projects/` 严格只读。
- **为何不自动替你创建 Antigravity 项目？** Antigravity 目前只开放了官方的对话管理 API（`ConversationService`），没有公开的“创建项目”API（且项目文件同时承担目录访问权限边界控制）。本工具坚持走官方合规路径，通过 `scan` 预检把缺失目录清晰列出来，你在侧边栏点一下 `+` 即可永久自动匹配。
- **纯本地运行**：所有解析与归档完全在本机完成，不向任何第三方上传数据。

---

## 运行测试

```bash
python3 -m unittest discover -s tests -v
```

## 作者

狂热AI（X：[@CrazyAIAgent](https://x.com/CrazyAIAgent)）

## 开源协议

[MIT License](./LICENSE)
