<div align="center">

<img src="./assets/logo.svg" alt="Cat Memory Logo" width="76" height="76" />

# Cat Memory

**纯本地、零云端依赖的 Antigravity 跨对话长期记忆插件**

[![Release](https://img.shields.io/github/v/release/Solar-CV/cat-memory?color=6366f1)](https://github.com/Solar-CV/cat-memory/releases)
[![Python](https://img.shields.io/badge/Python-3.9%2B-3776ab?logo=python&logoColor=white)](https://www.python.org/)
[![Dependencies](https://img.shields.io/badge/pip%20deps-0-22c55e)](#快速安装macos--windows--linux-通用)
[![Platform](https://img.shields.io/badge/Platform-macOS%20%7C%20Windows%20%7C%20Linux-475569)](#快速安装macos--windows--linux-通用)
[![License](https://img.shields.io/badge/License-MIT-f59e0b)](./LICENSE)

**简体中文** · [English](./README_EN.md)

</div>

<p align="center">
  <img src="./assets/demo-preview.png" alt="Cat Memory 主流程演示：对话写入偏好、本地 SQLite 与 memories.md 同步、新对话自动回忆" width="100%" />
</p>

> 让 Google Antigravity 拥有类似 Gemini App 的**跨对话个人长期记忆**：平时聊天记住你的偏好、项目背景与重要决策，下一次新开空白对话自动“想起来”，无需手动 `@历史对话`；同时可通过标准 MCP 协议与 **Codex** 等其他本地 Agent 共享同一份本地记忆库。

---

## 🧠 工作原理

```mermaid
flowchart LR
    U["用户新对话 / 发送消息"] --> H1["SessionStart Hook<br/>自动注入核心常驻记忆"]
    U --> H2["PreInvocation Hook<br/>按话题中文/英文召回"]
    H1 --> DB[("SQLite + FTS5<br/>data/memory.db")]
    H2 --> DB
    AG["Antigravity Agent"] <-->|"MCP Stdio<br/>remember / recall / forget"| MCP["mcp_server.py"]
    CX["Codex / 其他 MCP 客户端"] <-->|"共享同一记忆库"| MCP
    MCP <--> DB
    DB -->|"每次变更原子同步"| MD["可读镜像<br/>data/memories.md"]
```

---

## ✨ 核心特性

- **SQLite + FTS5 中英文双语本地检索**（`scripts/memory_store.py`）
  - 内置中文双字（Bigram）分词、英文词项索引与**标签反查**，在连续无空格中文长句里也能精准召回两字词（无需 `jieba` 或外部向量服务）。
  - 支持按语义 `key` 覆写更新、内容去重与标签自动合并。
- **可读 Markdown 自动镜像**（`data/memories.md`）
  - 每次写入、修改或删除记忆后原子同步生成分类清晰的 `memories.md`，随时可直接打开翻阅。
- **零依赖 Stdio MCP Server**（`scripts/mcp_server.py`）
  - 仅用 Python 3.9+ 标准库实现，内置 Windows UTF-8 stdio 兼容处理。
  - 任何支持 Stdio MCP 的本地客户端（如 Codex、Claude Code 等）都可以接入同一个记忆库实现双向互通。
- **跨对话自动回忆 Hooks**（`hooks.json` + `scripts/hook_memory.py`）
  - `SessionStart`：每次新开对话自动加载核心常驻记忆（`pinned` + 近期高重要度条目）。
  - `PreInvocation`：每轮发消息时（仅 `invocationNum == 0`）按话题召回相关记忆并自动会话内去重，闲聊不误触发。
- **常驻行为规则 + 整理技能**（`rules/AGENTS.md` & `skills/cat-memory/SKILL.md`）
  - 支持“记住 / 忘掉 / 查看记忆库”显式触发与自然对话自动捕捉（并顺口提示），同时严禁自动保存密码、Token 等敏感信息。

---

## 🛠️ 内置 MCP 工具

| 工具名 | 作用 | 典型触发场景 |
| :--- | :--- | :--- |
| `remember` | 新增或按 `key` / `id` 更新记忆并同步 `memories.md` | “记住我前端项目用 pnpm”“以后回复尽量简洁” |
| `recall` | 按中英文关键词、分类或标签检索记忆 | “我之前定过哪些架构决策？” |
| `list_memories` | 列出已保存记忆统计与 `memories.md` 路径 | “看看你现在记住了我哪些事” |
| `forget` | 按 `id` / `ids` / `key` 永久删除记忆 | “忘掉之前关于旧项目的记忆” |
| `pin_memory` | 调整某条记忆是否为新对话必载的核心常驻项 | “把我的项目背景钉选为常驻记忆” |

---

## 🚀 快速安装（macOS / Windows / Linux 通用）

前置条件：任意版本 **Python 3.9+**（标准库自带 `sqlite3` 且支持 FTS5，无需 `pip install`）。

```bash
git clone https://github.com/Solar-CV/cat-memory.git
cd cat-memory

# macOS / Linux
python3 install.py

# Windows (PowerShell / CMD)
python install.py
```

也可以直接从 [Releases](https://github.com/Solar-CV/cat-memory/releases) 下载 `Source code (zip)` 解压后运行 `install.py`。

`install.py` 会自动完成：
1. 检测当前机器的 Python 3 绝对路径和 SQLite FTS5 支持；
2. 将插件安装到 `~/.gemini/config/plugins/cat-memory/`（**绝不覆盖**已有的 `data/memory.db`）；
3. 生成适配当前系统的 `mcp_config.json`（含 `PYTHONUTF8=1` 防 Windows 中文乱码）与 `hooks.json`；
4. 初始化本地库并同步 `data/memories.md`；
5. 在临时目录跑一遍 MCP Stdio 握手、中文检索以及 `SessionStart` / `PreInvocation` Hook 全链路自检。

安装完成后，Antigravity 会自动发现并启用插件（也可在 **Customizations → Plugins** 中随时一键开关；如果刚装完界面列表还没刷新，重启一次客户端即可）。

### 可选安装参数

```bash
# 从导出的 JSON 备份合并导入历史记忆
python3 install.py --import-json /path/to/memories_export.json

# 自定义记忆数据存放目录
python3 install.py --data-dir /path/to/custom/data
```

---

## 🤝 与 Codex / 其他本地 Agent 共享记忆

安装脚本末尾会打印一段当前机器的 MCP 配置，直接加入 Codex 或其他支持 Stdio MCP 的客户端配置中，即可与 Antigravity 实时读写同一份本地记忆库：

```json
{
  "command": "<your-python3-path>",
  "args": ["<plugin-dir>/scripts/mcp_server.py"],
  "env": {
    "CAT_MEMORY_DIR": "<plugin-dir>/data",
    "PYTHONUTF8": "1",
    "PYTHONIOENCODING": "utf-8"
  }
}
```

---

## 📁 目录结构

```text
cat-memory/
├── plugin.json                    # Antigravity 插件清单
├── mcp_config.json                # MCP Server 配置模板（install.py 会写入本机路径）
├── hooks.json                     # SessionStart / PreInvocation 钩子配置
├── install.py                     # macOS / Windows / Linux 通用一键安装与自检脚本
├── assets/
│   ├── logo.svg                   # 插件图标
│   ├── demo-preview.png           # 中文主流程演示图
│   └── demo-preview-en.png        # 英文主流程演示图
├── scripts/
│   ├── memory_store.py            # SQLite + FTS5 引擎与 memories.md 自动同步
│   ├── mcp_server.py              # 零依赖 Stdio MCP Server
│   └── hook_memory.py             # 生命周期 Hook 处理脚本
├── rules/
│   └── AGENTS.md                  # 记忆读写与自动捕捉行为规则
└── skills/
    └── cat-memory/
        └── SKILL.md               # 记忆库整理、去重与排障指南
```

## 🔒 隐私说明

- 所有记忆仅保存在本机 `data/memory.db` 与 `data/memories.md` 中，不上传任何第三方云服务。
- 仓库 `.gitignore` 已默认忽略 `data/`、所有 `.db` / `.db-wal` / `.db-shm` 文件以及 `memories.md`、`memories_export.json`，防止误提交个人数据。

## License

[MIT](./LICENSE)
