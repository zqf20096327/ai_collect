# mcp-server (`mcpd`)

> **中文** | [English](./README.en.md)
>
> Mac 远程 AI 工作流分工：让云端 **Gemini / ChatGPT** 网页版与手机 App 安全操作你的 Mac → 用本仓库的 **`mcpd`**；出门在外用手机直接查看和接管 Mac 本机的 **Claude Code / Codex / OpenCode** 会话与终端 → 搭配同团队的 **[Ping4U](https://ping4u.cc/ping4u/?utm_source=github&utm_medium=mcp-server&utm_campaign=readme-top)**；浏览全部官方自研开源工具与零后端在线诊断集合 → **[Ping4U AI Labs](https://ping4u.cc/lab?utm_source=github&utm_medium=mcp-server&utm_campaign=readme-top)**。

**让你已经付费的 Gemini 网页端和手机 App（同时支持 ChatGPT / Codex）直接安全操作你的 Mac，把闲置的 Gemini 网页订阅额度真正用起来。**

[![Platform](https://img.shields.io/badge/platform-macOS%20(Apple%20Silicon)-black)]()
[![Language](https://img.shields.io/badge/language-C23-blue)]()
[![License](https://img.shields.io/badge/license-MIT-green)](./LICENSE)

![mcpd 工作流概览](./docs/assets/hero-workflow.svg)

---

## 装完它，你能直接干什么？

1. **把 Gemini 网页端和手机 App 的订阅额度真正用起来（同时兼容 ChatGPT / Codex）**  
   ChatGPT 网页额度如今已和 Codex 合并共享，但 **Gemini Pro / Ultra** 网页版与手机 App 里的大把额度依然被困在浏览器沙盒里，看不到本机文件，真要干活时还得另烧 API 或顶着 Claude Code / Codex 的限额硬扛。连上它之后，Gemini（以及 ChatGPT）网页版和手机端都能直接翻代码仓库、搜 Obsidian / Markdown 笔记、查 Git 变更、安全改文件、跑你允许的本地脚本，不用再手工来回复制粘贴。
2. **挂几十上百个工具也不撑爆上下文、不把 Gemini 搞报错**  
   给 AI 一次挂太多 MCP 工具时，对话还没开始，工具清单就先吃掉几千上万 Token，模型变慢不说，Gemini 还经常因为参数结构太复杂直接报错。`mcpd` 默认只向模型暴露 2 个轻量入口，用到哪个再按需查哪个——挂 50 个工具时菜单体积可压掉约 **89%–96%**，Gemini 也能稳定运行。
3. **自带 Chrome 扩展：本地模板库 + 网页版 AI 定时自动发任务**  
   附带开箱即用的 [Chrome 扩展](./extension/README.md)（目前支持 **ChatGPT、Gemini 和豆包**）：常用提示词可以按分类存成本地 Markdown 模板一键插入，也能按星期和时间自动打开新会话、填好当天的日期和时间变量定时发出任务（比如每日简报或固定检查）。触发时只需保持 Chrome 和 `mcpd` 在运行且网站已登录。
4. **放心长期开在主力 Mac 上，不养一堆 Node / Python 进程**  
   你指定允许碰哪些目录、允许跑哪些命令，超出范围一律拦下；改文件前会自动核对内容有没有被人改过，避免覆盖你刚写的代码。底层是单个原生小进程常驻后台，不用为内置工具养一堆占内存的脚本运行时。

---

## 三步连上 Gemini / ChatGPT（含本机客户端）

当前支持 **Apple Silicon macOS**（需要 Xcode Command Line Tools 和 Homebrew）。

### 第 1 步：安装依赖并编译启动

```bash
brew install llhttp yyjson pcre2
./scripts/install.sh
```

脚本会自动编译并把服务装到 `~/.local/share/mcp-server/`，首次运行自动生成随机密钥（保存在 `config/secrets.json`）和默认 `$HOME` 工作目录配置并启动服务。重装不会覆盖已有的 `config.json` 和 `secrets.json`。

### 第 2 步：暴露 HTTPS 并写入 `publicOrigin`

把外部端口 `8790` 暴露成 HTTPS，最省事的方式是用 Tailscale Funnel（也可用 Nginx / Caddy 反代，模板见 [docs/deployment.md](./docs/deployment.md)）：

```bash
tailscale funnel --bg 8790
```

拿到类似 `https://your-mac.tailXXXX.ts.net` 的地址后，替换下面命令末尾的域名，写入 `config.json` 的 `publicOrigin` 并重启：

```bash
python3 -c 'import json, pathlib, sys; p = pathlib.Path("~/.local/share/mcp-server/config/config.json").expanduser(); d = json.loads(p.read_text("utf-8")); d["publicOrigin"] = sys.argv[1].rstrip("/"); p.write_text(json.dumps(d, indent=2, ensure_ascii=False) + "\n", "utf-8")' 'https://your-mac.tailXXXX.ts.net'
~/.local/share/mcp-server/mcp-server restart
```

### 第 3 步：在客户端填入地址与授权码

先复制本机生成的授权码（Owner Code）：

```bash
~/.local/share/mcp-server/mcp-server owner-code -c
```

- **Gemini（网页版 / 手机 App / Gemini CLI）**：在客户端的 MCP / Connector 设置中填入 `https://<你的域名>/mcp` 并完成跳转授权（粘贴授权码）；`mcpd` 会自动识别 Gemini 客户端并切换兼容模式。
- **ChatGPT（网页版 & 手机 App）**：在网页端进入 **Settings → Apps & Connectors**（或开启 Developer Mode 后的 MCP / Connector 设置）添加远程 MCP，Server URL 填 `https://<你的域名>/mcp`，认证方式选 OAuth；跳转到本机授权页后粘贴授权码确认即可。网页端绑定完成后，手机 App 会同步使用同一个连接器。
- **本机 Claude Code / Codex / Cursor**：不需要 HTTPS 反代，直接连 `http://127.0.0.1:8791/mcp`，请求头加 `Authorization: Bearer <localBearerToken>`（Token 在 `~/.local/share/mcp-server/config/secrets.json` 里）。

日常管理只用记这 4 条命令：

```bash
~/.local/share/mcp-server/mcp-server status        # 查看服务与 Tailscale Funnel 状态
~/.local/share/mcp-server/mcp-server owner-code -c # 复制 OAuth 授权码
~/.local/share/mcp-server/mcp-server logs          # 查看运行日志
~/.local/share/mcp-server/mcp-server restart       # 修改配置后重启
```

完整反代配置（含 Nginx 模板）、多目录权限与排障见：[部署指南 (`docs/deployment.md`)](./docs/deployment.md) · [Chrome 定时发送扩展 (`extension/README.md`)](./extension/README.md)

---

## 实测对比：为什么挂 50 个工具也只占 2 个入口？

传统方式会在每轮对话里把所有工具的参数说明一次性塞进上下文，而 `mcpd` 默认只暴露 `search_tools` 和 `call_tool` 两个入口（对 Gemini 自动切换为 `gemini-compact`），按需再拉取目标工具定义。

![mcpd compact 模式与传统多进程 MCP 对比](./docs/assets/compact-comparison.svg)

以下是基于源码实测的 `tools/list` 序列化载荷大小（`yyjson` 紧凑输出，按 `~4 bytes/token` 估算）：

| 对比项 | 传统 Native 全量展开 | `mcpd` Compact 模式 | 变化幅度 |
| :--- | :--- | :--- | :--- |
| **14 个内置工具（精确实测）** | `4,452 B`（`~1,113 tokens`） | `1,518 B`（`~380 tokens`）<br/>`gemini-compact`: `1,603 B`（`~401 tokens`） | **-65.9%**（约 2.9× 缩减） |
| **40 个工具**（14 内置 + 上游 Provider） | `~12.7 KB`（`~3,175 tokens`，内置精简密度 `316 B`/工具）<br/>`~24–32 KB`（`~6,000–8,000 tokens`，典型上游 `600–800 B`/工具） | 固定 2 个元工具（每增 1 个工具包 L0 索引仅增 `~55–85 B`） | **-87% ~ -95%** |
| **50 个工具**（14 内置 + 3 个上游工具包） | `~15.9 KB`（`~3,968 tokens`，内置精简密度）<br/>`~30–40 KB`（`~7,500–10,000 tokens`，典型上游密度） | `~1,690 B`（`~422 tokens`） | **-89% ~ -96%** |
| **运行形态与上游管理** | 多个 Node.js / Python 进程长期常驻 | 单一原生 C23 进程（7,709 行代码，无脚本运行时）；上游 `mcpStdio` 支持 `lazy` 懒启动与空闲自动回收 | 按需常驻 |

---

## 给开发者看的技术细节

`mcpd` 共 **7,709 行**纯 **C23** 代码（37 个 `.c`/`.h` 文件，`-Wall -Wextra -Werror -Wpedantic` 零警告），基于 macOS `kqueue`、`llhttp`、`yyjson`、`pcre2`、SQLite WAL 和 CommonCrypto 构建（Windows / Linux 暂不支持）：

```mermaid
flowchart LR
    Ext["ChatGPT / Gemini / Codex<br/>(HTTPS 反代 / Tailscale Funnel)"] -->|"OAuth 2.1 + PKCE<br/>127.0.0.1:8790"| Pub["Public Plane"]
    Loc["本机 Agent / CLI / Chrome 扩展"] -->|"Static Bearer Token<br/>127.0.0.1:8791"| Local["Local Plane"]

    Pub --> Kernel["MCP Kernel<br/>Streamable HTTP & SSE<br/>compact / gemini-compact / native"]
    Local --> Kernel
    Local --> Tpl["Local Templates API<br/>/api/templates"]

    Kernel --> Reg["Tool Registry<br/>原子引用计数快照 + 平面可见性"]
    Reg --> Builtin["14 个内置工具<br/>realpath 沙箱 / SHA-256 CAS / posix_spawn"]
    Reg --> HttpP["mcpHttp Providers<br/>(仅限本机 127.0.0.1)"]
    Reg --> StdioP["mcpStdio Providers<br/>(支持 lazy 懒启动与空闲回收)"]
    Kernel --> DB[("SQLite WAL<br/>OAuth / Session / Jobs / Audit")]
```

- **双平面隔离与 OAuth 2.1**：外部平面（`:8790`）完整实现 OAuth 2.1 Protected Resource / Authorization Server 发现文档、`/oauth/register` 动态客户端注册、PKCE `S256`、Owner Code 确认页及可选的按工具白名单签发（`scoped_access`）；本机平面（`:8791`）仅绑定 `127.0.0.1`，默认采用静态 Bearer Token 认证，模板接口的 CORS 仅放行 `chrome-extension://`。每个工具与 Provider 可独立配置 `public` / `local` / `all` 可见性（外部 Provider 默认 `visibility: "local"` 失效关闭）。
- **`compact` / `gemini-compact` 工具发现**：默认只向模型暴露 `search_tools` 和 `call_tool` 并附带 L0 工具包索引；`search_tools` 默认返回 `detail="summary"`、`limit=3`，按需再加载 `detail="schema"` 与 `tool_ref`（`tr_v1_<sha256>`）供 `call_tool` 调用。自动识别 Gemini 客户端并切换为 JSON 字符串传参，也可通过 `?exposure=native` 切回全量展开。
- **沙箱边界、双代协议与扩展机制**：文件操作经 `realpath` 校验锁死在 `projects` / `workspaceRoots` 内，防目录穿越与软链逃逸；写入与编辑支持 `expected_sha256` CAS 乐观锁；`run_process` 与 `git` 走无隐式 Shell 的 `posix_spawn`，只放行 `executableAliases` 白名单。同一 `/mcp` 端点同时兼容 `2024-11-05`–`2025-11-25` 有状态 SSE 会话与 `2026-07-28` 现代无状态模式，并聚合本机 `mcpHttp`（防 SSRF 仅限 `127.0.0.1`）、支持 `lazy` 懒启动与 `idleTimeoutSeconds` 空闲回收的 `mcpStdio` 以及 `fileTransform` Provider。配套的 Manifest V3 扩展经 `127.0.0.1:8791/api/templates*` 同步本地模板（页内提供本地改写前缀封装、不调外部模型 API、保留最近 20 条草稿历史），定时任务由 `chrome.alarms` 驱动，发送前校验空白会话、登录态与模板 SHA-256，延迟超 5 分钟跳过不补发。

<details>
<summary>查看内置的 14 个工具与本地编译测试命令</summary>

| 分类 | 工具名 | 说明 |
| :--- | :--- | :--- |
| 项目与 Git | `list_projects`、`project_overview`、`git` | 查看已注册项目、仓库概览、无 Shell 执行 Git 子命令 |
| 文件与搜索 | `list_files`、`read_files`、`search_text` | 列目录、按行读文件并返回 SHA-256、PCRE2 正则与字面搜索 |
| 安全编辑 | `write_file`、`apply_file_edits`、`apply_file_batch` | 支持 `expected_sha256` CAS 乐观锁的原子写入、替换与批量编辑 |
| 进程与任务 | `list_executables`、`run_process`、`observe_job`、`cancel_job`、`get_operation` | 白名单可执行文件调用、增量读取异步输出、终止任务与查询操作状态 |

```bash
make test      # Debug + ASan/UBSan 单元与 E2E 测试
make release   # 编译优化版 bin/mcpd
```

更多模块划分见 [架构说明 (`docs/architecture.md`)](./docs/architecture.md)。

</details>

---

## 延伸工具与同系列仓库

- 让 **Gemini / ChatGPT 网页版与手机 App** 安全读写本机代码库与笔记 → 使用本仓库的 **`mcpd`**。
- 出门在外用手机查看和接管 Mac 本机的 **Claude Code / Codex / OpenCode** 会话与真实终端 → 搭配同团队的 **[Ping4U](https://ping4u.cc/ping4u/?utm_source=github&utm_medium=mcp-server&utm_campaign=readme)**（原生 macOS + iOS/Android 客户端，端到端加密直连本机）。

如果你也在排查海外 AI 订阅出口、报错码或 API 中转站倍率，下面几个免费工具和开源仓库可以按需取用：

| 工具 / 仓库 | 用途 | 链接 |
| :--- | :--- | :--- |
| **Ping4U AI Labs** | 官方自研开源工具商店与零后端在线诊断集（含 PingTodo、mcpd、中转验真、报错速查、IP 体检） | [ping4u.cc/lab](https://ping4u.cc/lab?utm_source=github&utm_medium=mcp-server&utm_campaign=readme) |
| **Ping4U IP 纯净度检测** | 5 秒核对 ChatGPT / Claude / IPv6 / WebRTC / DNS 六路出口是否一致 | [ping4u.cc/ip](https://ping4u.cc/ip?utm_source=github&utm_medium=mcp-server&utm_campaign=readme) |
| **Ping4U AI 报错速查** | 55+ 条 OAuth / 403 / 429 / 限流 / 断流报错，粘原文直接看排查步骤 | [ping4u.cc/errors](https://ping4u.cc/errors?utm_source=github&utm_medium=mcp-server&utm_campaign=readme) |
| **Ping4U API 中转实测榜** | 对比多家中转站的分组倍率、Prompt Caching 命中率与企业开票支持 | [ping4u.cc/api-transit](https://ping4u.cc/api-transit?utm_source=github&utm_medium=mcp-server&utm_campaign=readme) |
| **ai-split-tunnel-and-antiban-kit** | Clash / Surge / Sing-box 双层精准 AI 分流规则与终端 IP 守卫 | [GitHub](https://github.com/l0vest0rm/ai-split-tunnel-and-antiban-kit) |
| **ai-api-relay-benchmark** | 本地 API 中转站四维验真脚本与 10 大客户端配置模板 | [GitHub](https://github.com/l0vest0rm/ai-api-relay-benchmark) |

---

## License

[MIT](./LICENSE)
