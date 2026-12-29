# CCWerner

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

CCWerner 是一个以 ComfyUI 本地生图与图像编辑为垂直特化场景的 Windows 桌面 AI Agent，基于 LangChain v1、LangGraph、Tauri 2、React 19 与 Python sidecar 构建。它既提供流式对话、工具调用、上下文自动压缩、运行取消和交付物，也重点处理小显存环境下本地 LLM 与 ComfyUI 的 GPU 协调，以及技能/插件扩展的权限与审计。

它只安装两类对象：

- **技能（Skill）**：AstrBot 风格原始 zip，包含 `SKILL.md` 与资源文件；安装/加载本身不执行代码，技能附带脚本仍可能由模型在授权下运行。
- **插件（Plugin）**：`manifest.yaml` 加 Python 工具，可同时携带一个只读技能。

安装插件前会校验清单、归档、权限、依赖和测试；运行期通过能力代理约束并审计插件能力调用。
原有的“能力包 / 组合包（bundle）”概念已经移除；旧的 `bundle` 数据在打开数据目录时迁移为
插件，其技能在技能页只读显示。

产品基线 **v1.3 已冻结**，见 [docs/baseline-v1.3.md](docs/baseline-v1.3.md)；
[v1.2 基线](docs/baseline-v1.2.md) 作为历史记录保留。当前实现继续在基线上加入了
技能/插件改版：AstrBot 风格技能批量上传、可编辑技能文件树、插件提供技能只读展示，
以及内部协议和存储的 `extensions` 命名迁移。视觉与交互规范见 [DESIGN.md](DESIGN.md)（设计系统 1.4）。

## 界面与效果示例

以下图片来自实际运行的 Windows 桌面端与本地 ComfyUI 生成结果。

### 桌面端界面

| 设置：LangChain 全局请求参数 | 技能：本地技能与插件提供的技能 |
| :---: | :---: |
| ![设置页](docs/assets/showcase/app-settings.png) | ![技能页](docs/assets/showcase/app-skills.png) |

![对话示例：让 Agent 为面试准备规划生图作品方案](docs/assets/showcase/app-chat.png)

*对话示例：使用本地 qwen4 规划生图作品展示方案。*

### ComfyUI 生成效果

| 节日礼盒海报 | 香水产品海报 |
| :---: | :---: |
| <img src="docs/assets/showcase/poster-gift.jpg" width="340" alt="节日礼盒海报：红色礼盒与金色雪花装饰" /> | <img src="docs/assets/showcase/poster-perfume.jpg" width="340" alt="香水产品海报：暖色背景中的粉色香水瓶" /> |

*两张效果图均由 CCWerner 通过本地 ComfyUI 工作流生成。*

## 核心优势

1. **装前验包（插件）**：manifest schema、语义版本、兼容范围、归档路径安全、大小限制、
   可选 `checksums.txt`、Python 依赖是否满足、权限作用域与原因。
2. **装前验技能（技能）**：只接受 AstrBot 风格原始 zip；校验 `SKILL.md` 的 UTF-8、
   YAML frontmatter、描述和正文；支持一个 zip 内多个技能目录，拒绝旧 manifest 布局。
3. **状态约束**：插件没有测试时是 `unverified`，默认不能启用；测试失败的版本不能启用；
   本地技能导入后带结构测试并自动启用。
4. **运行期能力代理**：插件只能通过 `PluginContext` 请求 `fs.read`、`fs.write`、
   `net.http`、`shell.exec`、`gpu.comfyui`，每次请求都检查声明、作用域与授权并写审计。
5. **权限确认**：安装插件时一次确认全部声明权限（CLI `--yes` 可跳过这唯一一次确认）；
   运行期按工具类型和风险提供允许一次 / 本会话 / 工作区 / 拒绝。内置工具只提供一次/拒绝，
   高风险插件不提供本会话授权；`shell.exec` 默认每次询问，除非用户明确授予工作区级授权。
6. **技能编辑与完整性**：本地技能提供文件树和文本编辑器；保存后重新计算内容摘要并更新
   注册表。插件提供的技能只读，由插件页管理。
7. **可控生命周期**：启用、禁用、测试重跑、版本回滚、升级、卸载；启用与启动 worker 前
   重新计算内容摘要，安装文件被改动即拒绝加载。

安全边界必须说清楚：**Python 插件 worker 不是操作系统级沙箱**。能力代理约束的是经过
`PluginContext` 的调用，不能阻止插件代码直接调用操作系统。所以代码插件在 UI 中被标记为
“需信任代码”。详见 [docs/security-model.md](docs/security-model.md)。

## 组成

- **Python 核心**：LangChain v1 `create_agent` + LangGraph `AsyncSqliteSaver`
- **技能与插件系统**：`ccwerner.extensions` 下的原始技能导入、manifest 校验、归档、
  测试、安装、权限代理、worker 子进程；内部统一登记为 `skill` / `plugin`
- **桌面端**：Tauri 2 + React 19 + TypeScript；通过 stdio JSON-RPC 与 Python sidecar 通信，
  sidecar 不开放本地端口
- **设计语言**：黑/灰主色、分组卡片、局部液态玻璃、底部 sheet、iPhone 式交互与动效原则，
  参考 [emilkowalski/skills](https://github.com/emilkowalski/skills) 并做桌面适配
- **CLI**：提供 `skill` 与 `plugin` 两个管理入口

## 文档

- [设计系统](DESIGN.md)
- [冻结基线 v1.3](docs/baseline-v1.3.md)（历史：[v1.2](docs/baseline-v1.2.md)）
- [架构](docs/architecture.md)
- [技能与插件规范](docs/skills-and-plugins-spec.md)
- [安全模型](docs/security-model.md)

## 已实现

**核心运行时**

- `create_agent` 工具循环、OpenAI 兼容模型（DeepSeek / 通义兼容网关 / Ollama 等）、流式文本事件
- 生成中可继续输入并插入消息（当前回复结束后自动发送）；可终止当前运行，保留已生成内容，
  并修复被中断工具调用的图状态
- SQLite 会话/消息/运行记录 + LangGraph SQLite checkpointer
- 核心工具：`read_file`、`write_file`、`edit_file`、`list_directory`、`search_files`、
  `run_shell`、`python_execute`、`http_request`、`web_fetch`、`web_search`、
  `update_todos`、`ask_user`、`load_skill`、`read_skill_resource`、`deliver_files`
- `run_shell` / `python_execute` 与插件能力共用审批通道；`ask_user` 通过 `user.question`
  服务端请求暂停在 UI 的提问 sheet
- 提供商可配置单次输出 token 上限和上下文窗口；系统提示会告诉模型这两个限制与当前输入预算
- 设置页可调整全局 LangChain 请求参数：`stream_chunk_timeout`（默认 300 秒，0 关闭）、
  请求 `timeout`（默认 120 秒）、`max_retries`（默认 2）和 `stream_usage`（默认关闭）；
  保存后从下一次模型调用生效。留空时按 `LANGCHAIN_OPENAI_STREAM_CHUNK_TIMEOUT_S` /
  `CCWERNER_LANGCHAIN_TIMEOUT_S` / `CCWERNER_LANGCHAIN_MAX_RETRIES` /
  `CCWERNER_LANGCHAIN_STREAM_USAGE`、再默认值解析；显式保存值优先于环境变量
- 接近上下文窗口时，LangChain `SummarizationMiddleware` 自动调用当前模型压缩旧历史并保留近期消息
- 本地 LLM 与 ComfyUI 共用全局 GPU 仲裁器：每次 LLM 调用持有租约；ComfyUI 生图前等待 LLM 调用结束、
  停止 KVMem、生图完成后释放 ComfyUI 并恢复 LLM；其他会话的 LLM 调用排队等待
- ComfyUI 批量出图使用 ComfyUI 原生 FIFO 队列：一次 `generate(jobs=[...])` 整批提交，LLM 只停止一次；
  队列全部结束后才 `/free`、恢复 KVMem；某张失败会立即取消其余排队/运行中的 `prompt_id`。进度透传
  `gpu.status` 事件，聊天区显示「等待 LLM 结束 / 正在停止 LLM / 正在生成 N 张图片 /
  正在释放 ComfyUI / 正在恢复 LLM / 生成完成」。插件 worker 调用超时按 `jobs × timeout_s` 扩展，
  不会在长批次中途被固定的 120 秒工具超时打断
- ComfyUI Bridge 3.0.2 使用通用工作流：把任何 **API 格式** workflow JSON 放到工作区
  `comfyui-workflows/`，`generate(workflow="文件名或相对路径", jobs=[...])` 按文件名读取。插件不再
  维护 config/bindings/允许比例列表；只注入正向/负向提示词、`aspect_ratio + megapixels`（另写
  latent width/height）、seed 和输出前缀。支持 `__PROMPT__` 等占位符优先替换，找不到占位符时按
  conditioning/latent 图自动识别。不做节点/范围/能力/模型文件预检，无法识别就原样提交给 ComfyUI。
  遇到带枚举的 `aspect_ratio` 节点（如 `ResolutionSelector`）时，会通过
  `http://127.0.0.1:8188/object_info/<class_type>` 读取该节点的实际选项列表，把用户/模型常写的
  `9:16` 自动归一化为精确标签 `9:16 (Portrait Widescreen)` 再提交；元数据返回归一化后的值。
  查询失败就不改原值、继续运行，不把枚举检查变成额外拒绝。
  默认不修改采样器、模型、LoRA、步数或输出格式；示例 workflow 在
  [examples/comfyui-workflows/krea2-turbo-fast.api.json](examples/comfyui-workflows/krea2-turbo-fast.api.json)
- 聊天交付物：每轮自动对比会话工作区，新增或修改的普通文件进入助手回答下方「交付物」卡片组
  （排除 `.git`、`node_modules`、`.venv`、`__pycache__` 等依赖/缓存目录）；工作区外的任意本地
  文件可由模型显式调用 `deliver_files(paths)` 交付。卡片只显示文件图标、名称、大小，点击直接用
  系统默认程序打开；随消息持久化，文件被删除后显示「文件已不存在」

**技能与插件**

- AstrBot 风格本地技能导入：根目录或单层/多层顶层技能目录中的 `SKILL.md`，UTF-8
  frontmatter 校验，自动生成技能 id、显示名、描述和结构测试
- 一个 zip 内可包含多个技能；重复导入同一本地技能会安装新补丁版本并替换旧版本
- 技能页只读展示插件提供的技能；插件未启用时给出“插件已禁用”提示
- 本地技能文件树与文本编辑器；只读技能禁止保存；路径穿越、二进制和大文件被拒绝
- 默认内置 `skill_create` 技能：参考 AstrBot skill-creator 的创建/校验流程，随首次启动自动安装且可编辑
- 默认内置 `plugin_create` 技能：指导创建 `manifest.yaml`、工具、能力权限、mock 测试和打包 `.ccwplugin.zip`
- 插件：`type: plugin` manifest、可选 `skill`、安全解包、依赖检查、checksum 校验、内容摘要
- 测试运行器 + 假能力代理、插件 worker JSON-RPC
- 安装同意、运行期权限策略、SQLite 持久工作区授权、审计
- 启用/禁用/测试重跑/回滚/卸载/未验证覆盖/篡改检测
- 旧 `bundle` 记录和旧数据库表/数据目录自动迁移到 `extensions` 命名
- 示例源码：[examples/sources/repo-conventions](examples/sources/repo-conventions)、
  [examples/sources/workspace-notes](examples/sources/workspace-notes)、
  [examples/sources/comfyui-bridge](examples/sources/comfyui-bridge)、
  [examples/skills/repo-conventions](examples/skills/repo-conventions)
- 已构建示例：[examples/dist/repo-conventions.zip](examples/dist/repo-conventions.zip)（原始技能）、
  [examples/dist/workspace-notes-1.0.0.ccwplugin.zip](examples/dist/workspace-notes-1.0.0.ccwplugin.zip)（插件）、
  [examples/dist/comfyui-bridge-3.0.2.ccwplugin.zip](examples/dist/comfyui-bridge-3.0.2.ccwplugin.zip)（ComfyUI 桥接插件，通用工作流）；
  上述示例 zip 已纳入源码仓库的 `examples/dist/`。

**桌面端**

- 聊天（用户气泡、Agent Markdown、流式输出、工具调用卡片、运行状态、思考过程折叠块）
- 聊天交付物卡片组：图片不内嵌，全部为可点击文件卡片，所有条目始终展开
- 会话级模型/推理等级菜单、会话级权限模式（仅可查看 / 工作区内修改 / 完全权限）
- 会话级工作区与全局默认工作区；会话重命名、级联删除
- 附件上传（图片、文本/代码、PDF、DOCX、XLSX、PPTX）与移除；附件随会话清理
- 权限 sheet（按工具类型和风险显示允许一次 / 本会话 / 工作区 / 拒绝；高风险说明）与提问 sheet
- 技能与插件分栏：卡片网格、搜索与启用状态筛选、技能来源筛选、卡片内启用开关、
  重新测试、详情 sheet
- 技能页：批量上传弹窗、逐文件校验/状态、多 zip 选择与拖放、预览发现的技能名称；
  本地技能文件树编辑器（未保存提示、重新加载、保存）；插件提供技能只读查看
- 插件页：安装 sheet（校验 → 权限 → 测试 → 结果）、权限与测试结果、
  启用/禁用/测试/回滚/卸载
- 运行记录与审计详情、单条删除与清空全部日志
- 多模型提供商管理（DeepSeek API、自定义 OpenAI 兼容提供商）、连接测试、模型发现、
  默认提供商、API Key 状态、外观（跟随系统/浅色/深色）、默认工作区与路径信息
- 侧边栏折叠、空状态、最坏数据截断、减少动态效果/减少透明度/高对比度样式
- Tauri 壳、capabilities、应用图标、PyInstaller sidecar 打包脚本
- 浏览器演示桥：`npm run dev` 在不启动 Python 时也能完整预览 UI、技能上传/编辑与权限流

## 开发环境

要求：Windows、Python 3.11+（已在 3.13 验证）、Node `^20.19.0` 或 `>=22.12.0`
（Vite 8 的要求；已在 24 验证）。
构建 Tauri 安装包还需要 Rust 工具链；标准路线是 Visual Studio Build Tools（MSVC +
Windows SDK）。本环境没有 MSVC 管理员权限，因此实际验证采用的是项目内便携的 Rust GNU
工具链（rustup + MSYS2 MinGW-w64），步骤见
[docs/build-windows-gnu.md](docs/build-windows-gnu.md)。WebView2 在 Windows 11 上通常已存在。

```powershell
# 仓库根目录：Python 核心
py -3.13 -m venv .venv
.\.venv\Scripts\python -m pip install -e ".[dev]"
.\.venv\Scripts\python -m pytest
.\.venv\Scripts\ruff check src tests scripts
```

> 国内网络下如果 pip 超时，可在命令中加
> `-i https://pypi.tuna.tsinghua.edu.cn/simple`。

### CLI

```powershell
# 配置模型（环境变量优先于桌面端/CLI 存储的设置）
$env:CCWERNER_BASE_URL = "https://api.openai.com/v1"   # 换成你的 OpenAI 兼容地址
$env:CCWERNER_MODEL = "gpt-4o-mini"
$env:CCWERNER_API_KEY = "sk-..."

.\.venv\Scripts\ccwerner chat
.\.venv\Scripts\ccwerner chat "总结一下这个仓库"
.\.venv\Scripts\ccwerner doctor
```

插件管理：

```powershell
.\.venv\Scripts\ccwerner plugin build examples\sources\workspace-notes -o examples\dist\workspace-notes-1.0.0.ccwplugin.zip
.\.venv\Scripts\ccwerner plugin inspect examples\dist\workspace-notes-1.0.0.ccwplugin.zip
.\.venv\Scripts\ccwerner plugin install examples\dist\workspace-notes-1.0.0.ccwplugin.zip --yes
.\.venv\Scripts\ccwerner plugin list
.\.venv\Scripts\ccwerner plugin disable workspace-notes
.\.venv\Scripts\ccwerner plugin enable workspace-notes
.\.venv\Scripts\ccwerner plugin test workspace-notes
.\.venv\Scripts\ccwerner plugin uninstall workspace-notes --yes
```

技能管理：

```powershell
.\.venv\Scripts\ccwerner skill install examples\dist\repo-conventions.zip
.\.venv\Scripts\ccwerner skill list
.\.venv\Scripts\ccwerner skill disable repo-conventions
.\.venv\Scripts\ccwerner skill enable repo-conventions
.\.venv\Scripts\ccwerner skill uninstall repo-conventions --yes
```

`plugin install --yes` 跳过唯一一次权限确认；不加 `--yes` 时列出全部声明权限并确认一次是否允许。
`skill install` 接受 AstrBot 风格原始 zip，并打印发现的技能名称。

### 桌面端

```powershell
cd apps\desktop
npm install

# 仅浏览器预览 UI（演示桥，不启动 Python、不请求模型）
npm run dev

# 构建 sidecar 可执行文件
npm run sidecar:build

# 开发运行 / 仅编译可执行文件 / NSIS 安装包
npm run tauri dev
npm run tauri build -- --no-bundle
npm run tauri build -- --bundles nsis
```

- `src-tauri/binaries/ccwerner-sidecar-<target-triple>.exe` 由 `scripts/build-sidecar.ps1`
  生成，PyInstaller onefile，内置图片/文本/PDF/DOCX/XLSX/PPTX 解析依赖。
- Tauri 能力配置只允许主窗口 spawn 内置 sidecar、向它写 stdin、kill 它，以及打开外部链接；
  没有把允许任意 shell 执行的权限授予前端。
- Tauri 从 `%APPDATA%/com.ccwerner.app/` 下取数据目录与工作区，并把 Python sidecar 作为
  external binary 启动。
- 标准 MSVC 构建：安装 [rustup](https://rustup.rs/) 与 Visual Studio Build Tools 的
  “使用 C++ 的桌面开发” 工作负载，再执行 `npm run tauri build`。安装包产物路径会在
  `src-tauri/target/release/bundle/` 下。
- Windows 安装包与便携版见 [GitHub Releases](https://github.com/Werner2c/ccwerner/releases)；构建产物不提交到源码仓库。
- 构建时如遇 `makensis` 停顿，先确认没有残留打包进程，再重新执行 NSIS 构建。

## 验证记录

以下 Node 验证脚本均在本仓库的 `apps/desktop` 目录运行。验证记录是历史观测，耗时和测试数量不代表性能或版本保证。

当前工作区已执行：

- `pytest`：110 个 Python 测试中 108 通过、2 个符号链接用例因 Windows 权限跳过（manifest/归档安全、
  原始技能导入、多技能 zip、
  技能覆盖安装、技能文件编辑与摘要更新、插件携带技能只读、旧 schema/目录迁移、
  安装/同意/升级/回滚/卸载、篡改、失败测试、worker、能力代理、工作区越界、
  三档权限模式、多提供商与密钥引用、附件类型/限制/清理、会话/运行日志级联删除、
  运行时与 SQLite 记忆、默认技能播种、技能别名解析、多步工具调用步骤上限、
  提供商 token 限制、上下文自动压缩、子进程树超时/取消清理、重启遗留 run 恢复、
  本地 LLM/ComfyUI GPU 仲裁与重启恢复、ComfyUI 原队列批量提交/失败取消、通用 workflow 占位符/自动注入、
  工作区交付物快照/过滤/持久化、`deliver_files`、sidecar 协议）
- `ruff check src tests scripts`：通过
- `npm run build`：TypeScript + Vite 生产构建通过
- `node scripts/visual-check.mjs`：浏览器演示流通过，23 张截图（01–21 加 02b/02c；浅/深色、欢迎、提问 sheet、
  权限 sheet、技能、批量上传、技能编辑器只读/可写、插件、插件详情、安装、运行记录、设置）
- `node scripts/v13-ui-check.mjs`：v1.3 浏览器演示流通过
- `node scripts/v13-scroll-check.mjs`：输入栏与消息滚动区不重叠，流式生成时手动上滚后
  不会被自动滚动拉回底部
- `node scripts/chat-controls-check.mjs`：生成中可继续输入、插入消息排队后自动发送，
  终止当前生成后保留部分内容并可继续对话（生成 `22-chat-insert-busy-light.png`）
- `scripts/smoke_sidecar.py --source` 与 `--exe`（冻结 sidecar）：插件安装/禁用/卸载、插件提供技能只读、
  默认 `skill_create` / `plugin_create` 技能播种、原始技能导入/文件读取/编辑摘要更新/卸载全部通过
- 子进程清理回归测试：`run_shell` 超时、取消以及 `python_execute` 超时均会删除整棵子进程树；
  有孙进程占用标准输出管道时，工具调用仍会在限定时间内结束
- 真实桌面端 E2E（`node scripts/tauri-e2e.mjs`）在最终构建上通过：读取真实 sidecar 的
  `skill_create`、Repo Conventions 与插件提供的 workspace-notes 技能、打开只读技能编辑器、
  在技能详情中禁用并重新启用、进入插件页与设置页
- v1.3 真实桌面端 E2E（`node scripts/tauri-v13-e2e.mjs`）通过：提供商标单、连接测试、
  推理等级与思考内容持久化、请求携带 `max_tokens=8192`、系统提示包含输出/上下文限制、
  完全权限警告、会话重命名/删除、运行日志删除与资源清理
- 真实桌面端聊天控制 E2E（`node scripts/tauri-chat-controls-e2e.mjs`）通过：慢速流式回答
  可终止并显示取消状态，生成中插入的消息在终止当前运行后由真实 sidecar 自动发送；运行中
  新对话/返回原会话仍显示流式输出和停止按钮，重复点击当前会话不会重复渲染用户气泡
- `examples/dist/comfyui-bridge-3.0.2.ccwplugin.zip` 已构建并在隔离数据目录安装验证：2 项插件测试通过，
  带 `fs.read`（workspace，低风险）、`gpu.comfyui`（workspace，中风险）与
  `net.http`（`http://127.0.0.1:8188`，中风险）权限，插件提供的 `comfyui-bridge` 技能只读
- 真实两图批量队列测试（不经过 mock 服务）：一次 `run_jobs` 提交两张 512×512 Krea2 Turbo 图片，
  ComfyUI 原生队列按顺序完成（总计 99.6 秒），KVMem 只停止/恢复一次，最终恢复 `ready`，
  ComfyUI 显存回到空闲基线，`errors=[]`、`cancelled_indices=[]`
- 真实无占位符/直写 latent width、height 的自动注入测试：从 Krea2 workflow 改出另一张独立负向
  `CLIPTextEncode` 与数值 `EmptyLatentImage`（不包含 `__PROMPT__`/`__WIDTH__`/`__HEIGHT__`），
  1 张 512×512 图片 61.6 秒生成成功；sampler 的 positive/negative、latent 宽高、seed 和
  filename_prefix 均按 job 参数注入，其他节点未改
- 真实 GPU 切换测试（不经过 mock 服务）：KVMem LLM 状态 `ready` → 停止并退出 → ComfyUI 以
  Krea2 Turbo 8 步生成 512×512 图片（57.7 秒）→ 释放 ComfyUI 显存 → KVMem 恢复 `ready`；
  测试前后 ComfyUI `torch_vram_total` 均为空闲基线，没有同时运行两个生图/LLM 模型
- 真实桌面端通用 workflow 批量 E2E（历史验证：3.0.0；mock LLM 发出一个 `comfyui-bridge__generate` 调用，传入
  `workflow="krea2-turbo-fast.api.json"` 与 `jobs=[2项]`，经 ComfyUI Bridge 3.0.0 插件 worker、
  真实 sidecar、真实 ComfyUI/KVMem）：最终回答渲染为 2 张交付物卡片；生图期间真实 KVMem 状态
  不为 `ready`；依次捕获全部 6 个 `gpu.status`
  文案：等待 LLM 结束 / 正在停止 LLM / 正在生成 2 张图片 / 正在释放 ComfyUI / 正在恢复 LLM /
  生成完成；返回两张 512×512，seed/aspect/megapixels/prefix 与任务一致（截图：
  `gpu-v3-e2e-generating.png`、`gpu-v3-e2e-complete.png`）
- 真实桌面端 `aspect_ratio` 归一化 E2E（3.0.1）：mock LLM 只传 `aspect_ratio="9:16"`，经真实
  插件 worker、`object_info/ResolutionSelector`、sidecar、ComfyUI/KVMem，一条 `generate` 调用即
  首次成功（68 秒，无重试）；实际节点值是 `"9:16 (Portrait Widescreen)"`，生成 544×968 的 9:16
  PNG，KVMem 恢复 `ready`，1 张交付物卡片（生成中截图：`gpu-v301-aspect-e2e-generating.png`，
  生成图：`artifacts/comfyui-v301-aspect-test.png`）
- 真实桌面端交付物 E2E（mock LLM 调用 `write_file` 与 `deliver_files`，经真实 sidecar/插件）：
  工作区自动交付文件和工作区外显式交付文件各生成 1 张卡片；切换到其他会话再切回后卡片仍在；
  点击卡片调用系统默认程序打开，无错误提示；卡片不含图片预览（截图：
  `deliverables-e2e-live.png`、`deliverables-e2e-persisted.png`）
- 真实旧数据迁移测试：对 `%APPDATA%\com.ccwerner.app\data` 的副本打开新版本后，
  `bundle` 迁移为 plugin，提供商新增 token 限制列并得到默认值，`skill_create` 自动安装，
  `workspace-notes` 技能在技能页只读显示，`repo-conventions` 保持本地技能
- 本轮审计回归（2026-12-25）：`pytest` 110 项中 108 通过、2 个符号链接用例跳过，
  Ruff 通过，TypeScript/Vite 构建通过；冻结 sidecar 的 `--python-exec` 入口实测可执行
  Python 并保留退出码；真实 Tauri E2E 通过上述会话切换/重复点击/取消/排队流程，
  临时提供商与会话已清理；实际数据目录已升级并校验 `comfyui-bridge@3.0.2`（2 项测试通过）
- 全局 LangChain 参数（2026-12-25）：后端优先级/校验/模型传参测试通过，冻结 sidecar
  RPC 保存/读取通过，真实 Tauri E2E 验证设置保存、页面重载后仍保留，并恢复为
  默认值 300 / 120 / 2 / 关闭；实际数据目录已保存该默认配置
- 最终 NSIS 安装包与便携版在 `dist/windows/` 重新生成：
  `CCWerner_0.1.0_x64-setup.exe` 约 52.62 MiB，
  `CCWerner_0.1.0_x64-portable.zip` 约 54.23 MiB

## 已知边界

- 技能上传只接受 AstrBot 风格原始 zip；旧 CCWerner skill manifest 包不作为技能新安装入口。
  旧 `bundle` 数据会迁移为插件，但新的 `bundle` manifest 不再接受。
- 本地技能下载/编辑器目前只支持文本文件；二进制资源显示在文件树中但会被编辑器拒绝打开。
  每次从 UI 上传的本地技能最多 80 字符显示名，内部 id 会规范化为小写 slug。
- 插件提供的技能在技能页只读，不能在技能页单独启用、禁用、删除或保存；这些操作由
  插件页的生命周期管理。
- 插件依赖只检查、不自动 pip 安装；纯 Python 代码可以随包 vendored，或由用户自行安装依赖。
- 每次对话运行创建一个 `PluginToolSession`，按需懒启动该 run 使用的插件 worker，运行结束关闭。
- 不包含 DeepSeek 账号登录/订阅登录，也不包含多智能体团队协作。
- 附件首版通过文件选择器添加；扫描 PDF 的 OCR 与旧版 `.doc`/`.xls`/`.ppt` 不在首版范围。
- 权限模式约束内置工具和经过能力代理的插件调用，不是操作系统沙箱；完全权限下
  插件仍受 manifest 声明与作用域约束，但代码可直接访问操作系统。
- 运行审计记录在 `sqlite` 中；UI 运行详情基于审计行，不保存模型完整输入输出。
- 交付物卡片的存在性在会话读取或交付物事件更新时检查；文件在卡片已渲染后被外部删除，
  需要重新打开该会话（或产生下一次交付物更新）才会切换为「文件已不存在」。
- API Key 在桌面端写入 Windows 凭据管理器；CLI 与测试可使用环境变量。
- Tauri 壳的 MSVC 构建路线未在本机验证；已验证的是 GNU 工具链构建。
- 安装包只验证到“生成成功”，未执行实际安装/卸载流程。
- 开源许可证：Apache License 2.0，详见 [LICENSE](LICENSE)。

## 目录

```text
src/ccwerner/              Python 包
  core/                    runtime、tools、storage、approvals、settings
  extensions/              manifest、archive、skill_import、manager、broker、worker、tests
  sidecar/                 stdio JSON-RPC 服务
tests/                     pytest 套件
examples/sources/          示例插件/扩展源码
examples/skills/           AstrBot 风格原始技能示例源码
examples/dist/             已构建的示例 zip
apps/desktop/              Tauri 2 + React 客户端
  src/                     React 源码
  src-tauri/               Rust/Tauri 壳、capabilities、图标
  scripts/                 sidecar 构建、图标生成、浏览器视觉检查
docs/                      基线、架构、技能与插件规范、安全模型
scripts/smoke_sidecar.py   sidecar 冒烟脚本
```

## 许可证

本项目采用 **Apache License 2.0** 开源，详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。

你可以将本项目用于个人或商业用途、修改和分发；分发时请保留许可证与版权声明，并在修改过的文件中注明变更。项目依赖的第三方开源软件仍适用各自的许可证，其权利不因本项目的许可证而改变。
