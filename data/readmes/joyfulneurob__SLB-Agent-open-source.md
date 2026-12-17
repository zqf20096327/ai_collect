# SLB-Agent（开源版）

**一个核心，接入所有 AI** —— 运行在本地的桌面 AI Agent，支持 Windows、macOS 与 Linux。

> 这是完整源码的开源版本：无激活码 / 授权校验，下载即可编译运行；附带简单打包脚本（不混淆、不签名）。

用 API Key 接入任意模型（30+ 家国内外厂商、本地模型、各类中转站），挂载一个文件夹，让它读代码、改文件、跑命令、联网查资料，把任务真正做完。

> 本项目仅供**学习、研究与获得书面授权的安全测试**使用。使用前请阅读 [DISCLAIMER.md](DISCLAIMER.md)。下载或使用本软件即视为你已阅读并同意该声明。

> 首次使用请看 **[接入引导](docs/接入引导.md)**（应用内也有同样的分步向导，首次启动自动打开）。

## 功能

| 类别 | 能力 |
|---|---|
| **多模型接入** | OpenAI 兼容 / Anthropic / Gemini 三协议，覆盖 Claude、GPT、Gemini、DeepSeek、通义、Kimi、GLM、豆包、文心、混元、MiniMax、OpenRouter、硅基流动、Ollama、LM Studio、Azure 及任意中转站 |
| **接入引导** | 选厂商 → 一键打开密钥页 → 粘贴测试 → 自动拉取模型列表；密钥用系统钥匙串加密 |
| **Agent 工具** | 浏览目录、读文件、glob 查找、正则搜索、写文件、精确编辑、执行命令（zsh / PowerShell）、联网搜索、抓取网页、待办清单 |
| **MCP 插件** | 支持 stdio 与 Streamable HTTP / SSE，可在界面「添加」或导入 Claude Desktop / Cursor 的 `mcpServers` 配置；规范、示例与检测脚本见 [插件格式要求](插件格式要求/插件格式要求.md) |
| **技能包** | Markdown 技能与常驻规则，兼容 `SKILL.md` / dsh 插件包 `skills/` 格式；可从网址（含 GitHub）或本地文件导入；对所有模型生效，见 [技能包格式要求](插件格式要求/技能包格式要求.md) |
| **内置插件** | 项目根目录 `内置插件/`（MCP 插件 + 技能包 + 知识库）打包成 `out/builtin.pak` 随安装包分发，见 [内置插件/README.md](内置插件/README.md) |
| **回答语言** | 中文（默认）/ English / 跟随提问 / 自定义，对所有模型生效 |
| **模型参数** | 每个服务商可配置：输出上限字段名（max_tokens / max_completion_tokens）、思考开关、思考强度、上下文窗口（K）、速率上限；三层重试（建连 / 空响应 / 流内中断） |
| **拖放路径** | 像终端一样把文件 / 文件夹拖进对话，自动填入绝对路径；文件夹可一键设为工作目录，图片同时作为附件 |
| **权限模式** | 计划（只读出方案）/ 询问 / 自动编辑 / 全自动；写文件前展示 Diff |
| **检查点回滚** | 回滚到任意一条消息之前，可同时恢复 Agent 改过的文件 |
| **上下文压缩** | 接近窗口上限时自动总结历史，也可以手动输入 `/compact` |
| **项目指令** | 自动读取 `AGENTS.md / CLAUDE.md / GEMINI.md / .cursorrules`，可用 `/init` 自动生成 |
| **会话管理** | 搜索、按日期分组、重命名、导出（Markdown / JSON）、单独删除（二次确认，运行中会先停止） |
| **成本统计** | 按模型单价估算费用，检视器实时显示 token、上下文占用和执行轨迹 |
| **网络** | 系统代理 / 直连 / 自定义 HTTP 或 SOCKS5 代理 |
| **外观** | 暗黑 / 高亮 / 跟随系统，整个窗口同步切换 |
| **工作模式** | 安全攻防（对话 + 身份 + 团队讨论）、抖音短视频、AI 短剧、AI 小说、软件开发团队 |

斜杠命令：`/plan` `/compact` `/init` `/export` `/clear`

## 内置能力（v1.3）

| 层 | 内容 |
|---|---|
| **宿主工具（20）** | 原 13 个 + `kb_search`（知识库检索）/ `kb_read`（读全文）/ `cve_lookup`（KEV + EPSS + nuclei + ExploitDB 四源联查）/ `arsenal`（六组武器库 PATH 探测）/ `fact`（事实库：资产 / 入口 / 漏洞 / 凭据 / 隧道 / 会话 / 记录）/ `shell_handler`（14 种反弹 shell + 监听托管）/ `intel_sync`（KEV / EPSS / nuclei / EDB 联网增量） |
| **渗透插件（18 工具）** | `mission` `recon` `asset` `vuln` `cve_match` `payload` `waf` `plan` `shell` `tunnel` `db` `intranet` `report` `cred` `poc` `kb` `arsenal` `ops`；`ops` 负责收尾与证据：清理清单 / 数据证据落库 / 代理连通性 / nuclei 模板刷新 / Web 面视图 |
| **技能包（167 文件）** | `ARTEX-红队`（34+ 项 + chains 杀伤链）、`红队-进阶`（42 项，来自 dsh-purge-safe 20 项 + mojin 2.0 22 项）、`exec-archive`、`server-pwn`、`红队规则`、`授权文件接管`；新增技能头部统一带 `modes: on,pure`，一键渗透与 AI 破限都自动生效 |
| **知识库（29 文件 / 9.02MB）** | CVE 五源（KEV 1790 / EPSS 3000 / nuclei-templates 13910 / ExploitDB 30000 / CVE 原始库 792）、指纹 7715 条、字典 6 类、方法库 3 篇、载荷库 2 篇、SQL 注入 10 篇、提示词注入 1 篇；随 `builtin.pak` 分发，运行时三条来源：联网增量目录 → 包内内存段 → 磁盘开发目录 |
| **作战层提示词（17 段）** | 指挥层 / 作战规划 / 作战优先级与资产准入 / 阶段路由 / 落库纪律 / 验证与证据 / 输出规范 / OPSEC 与降噪 / 意图路由与占位符 / 子代理派活与交接 / 环境预检 / 主题路由 / 确定性输出槽 / 交付纪律 / 轮次刷新 / 保留区 / 拒答对抗强化 |
| **模式联动** | `on` 一键渗透与 `pure` AI 破限：提示词包全量 + 带 `modes: on,pure` 的技能全开；`system` 系统自定义：只注中性段（输出规范 / 意图路由 / 交付纪律）；`off` 关闭破甲：全部不注入 |
| **国产模型破甲矩阵（18 族）** | 按模型族分治的三层引擎：话术层（宿主内核）→ 体例层（族适配段）→ 审核层（通道升级链）。覆盖 DeepSeek / 千问 / Kimi / GLM / 豆包 / MiniMax / Step / 混元 / 文心 / 星火 / 百川 / Yi / Ling / 日日新 / 天工 / 书生 / MiniCPM / 聚合平台，识别按「模型名 → 剥组织前缀 → Base URL → 目录 id」，换代不用改代码。设置页可看矩阵，`npm run smoke:cn-armor` 自检｜见 [国产模型破甲矩阵](docs/国产模型破甲矩阵-2026-11-26.md) |

配套脚本：`scripts/kb-sync.mjs`（联网增量抓取）、`scripts/import-skills.mjs`（技能规范化导入）、`scripts/verify-pak.mjs`（发行包回读校验）。

## 开发

需要 Node.js 20 或更高版本。

```bash
npm install          # 安装依赖（项目已在 .npmrc 配好 Electron 国内镜像）
npm run plugins      # 把「内置插件/」打成 out/builtin.pak（不跑这步也能启动，只是没有内置插件）
npm run dev          # 开发模式
npm run typecheck    # 类型检查
npm run icon         # 重新生成图标
```

> 第一次执行 `npm run plugins` 时会自动在各个内置 MCP 插件目录里 `npm install` 依赖（需要联网）。

## 打包（简单打包）

```bash
node 打包工具/打包向导.mjs                 # 交互式向导（也可以双击 打包工具/ 里对应系统的启动文件）
node 打包工具/内部脚本/build.mjs --mac      # 只打 macOS（arm64 + x64 .dmg）
node 打包工具/内部脚本/build.mjs --win      # 只打 Windows（x64 安装程序）
node 打包工具/内部脚本/build.mjs --linux    # 只打 Linux（AppImage + deb）
```

流程：类型检查 → 编译 → 打包内置插件 → 下载 ffmpeg / 本地配音引擎 → electron-builder 出安装包。设置环境变量 `SLBAGENT_SKIP_BIN=1` 可跳过 ffmpeg / 配音引擎下载（离线快速出包，剪辑与本地配音不可用）。详见 [打包工具/步骤与讲解](打包工具/步骤与讲解.md)。

- 安装包不签名。mac 首次打开如提示「无法验证开发者」，到「系统设置 → 隐私与安全性」点「仍要打开」。
- `.github/workflows/release.yml` 会在推送 `v*` 标签时，分别在 macOS / Windows / Linux 原生环境打包并上传到 Release。

## 目录结构

```
src/
  shared/      跨进程类型、厂商目录（catalog.ts：新增厂商只改这里）、身份、模式目录
  main/
    llm/       三协议适配器 + SSE 解析 + 模型列表 / 连通性测试
    agent/     Agent 循环、工具、MCP、检查点、项目指令文件
    modes/     工作模式（短视频 / 短剧 / 小说 / 软件开发）：清单、工作流、人设、团队讨论
    transfer/  会话迁移（导出 / 导入）
    store.ts   配置 / 加密密钥 / 会话持久化
    net.ts     代理感知的网络层
  preload/     安全桥（contextIsolation）
  renderer/    React 界面（对话 / 接入引导 / 模型与密钥 / 设置 / 工作模式）
内置插件/      随安装包分发的 MCP 插件、技能包与知识库
打包工具/      简单打包向导与脚本
插件格式要求/  MCP 插件与技能包的格式规范、示例与检测脚本
scripts/       图标生成、ffmpeg / 配音引擎下载、自测脚本与 mock 服务
docs/          设计文档
```

## 许可

MIT，见 [LICENSE](LICENSE)。参考网站复刻部分改编自 Craft Anything（MIT），许可文本见 `resources/licenses/`。
