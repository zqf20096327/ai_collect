<div align="center">

<img src="docs/assets/app-icon-512.png" width="128" alt="DeepForge" />

# DeepForge · 深度工坊

**手机上的 AI 深度工坊 —— 对话、沙箱、工具链，一处搞定**

中文 · [English](README.en.md)

装一个 APK，配一个 OpenAI 兼容的 API Key，模型就能在一台完整 Linux 里替你干活：
读写文件、跑 shell、装工具链、联网搜索、调 MCP。

`v1.142.0` · Android arm64 · API 26+ · 65 MB

</div>

---

## 这是什么

DeepForge 是 **Android 上的 AI Agent 宿主**，不是聊天壳子，重心是「让 agent
真的能干完活」。下面先把**已经能用、且逐项有验收断言**的主干能力列清楚，
再把**仍在实验、默认关闭**的两块单独说明 —— 它们不影响上面的主链路。
完整逐项清单见下方「功能」四张表。

**已经落地、逐项可验的能力：**

- **真 Linux 沙箱与多工作区隔离**：proot + Alpine rootfs 跑在 App 私有目录，
  免 root；每个工作区独立 rootfs / 工具链 / 会话，切区即切世界；完整 PTY 终端、
  外部目录挂载、proot 启动自愈与系统 shell 兜底；
- **工具链按需装、装一次可复用**：Go / Node 20·22（musl 与 glibc 双版）/ Python /
  Rust / JDK / **Android SDK 35 + Gradle 8.7**；apk 型工具链「全局化」带完整依赖
  闭包供别区一键启用，v1.96.0 起「已下载未启用」零下载启用（[docs/30](docs/30-toolchain-enablement-gate.md)）；
- **多服务商与双协议**：13 家预设（OpenAI / DeepSeek / 通义 / Kimi / 智谱 /
  Claude 兼容…）+ 完全自定义，Chat Completions 与 Responses API 双路径，
  自定义请求头、思考档位、模型体检、服务商余额查询；
- **完整 Agent 循环与会话**：流式输出、工具调用、中断 / 重试、分支树（重新生成 /
  编辑消息 / 切分支）、跨会话全文搜索并命中定位；
- **上下文工程**：提前压缩 + 压缩历史可复核；v1.95.0 起参数化重压（保留 2–40 条
  可调、附加说明）、编辑当前摘要、一键恢复原始摘要，四层提示词叠加、长期记忆库
  （[docs/29](docs/29-context-compaction.md)）；
- **工具与任务编排**：文件读写编辑 / glob / grep、串行 bash、多源联网搜索
  （含 Bing 免 Key）、Skills、远程 HTTP MCP、PTC / `run_code`、子代理 `task`
  （并发 / 后台作业 / 取消重试 / 过程可视化）、todo、检查点撤销、后台终端、
  Git 只读面板、图片输入与读图；
- **本地推理（离线可用）**：设备画像 + GGUF 推荐下载 + llama-server 动态端口，
  作为第 14 个 provider 接入、Agent 回路零改动；原始模型文件可从存储直接导入；
  采样参数双层级覆盖。见 [docs/37](docs/37-local-llm.md)、[docs/40](docs/40-generation-params.md)；
- **语音与本地生图**：系统 TTS + 云端 provider 双路、语音输入与连续对话；系统识别被
  ROM 卡死时自动切到独立沙箱跑 sherpa-onnx + SenseVoice（离线、与工作区隔离）；
  sd.cpp 静态 musl 引擎随包内置，SD1.5 / SD-Turbo / Anima 三档，文生图 + 图生图，
  结果图带文件名 / 导出相册 / 删除。见 [docs/36](docs/36-voice-chat.md)、
  [docs/voice-engine-sherpa.md](docs/voice-engine-sherpa.md)、[docs/41](docs/41-local-image-gen.md)；
- **用量与安全**：Token 精确记账、费用估算、四类结算周期限额、按范围导出；
  危险操作按 read / write / exec 三档审批、输出必截断、联网 / MCP 等花钱能力默认关；
- **治理与对外接口**：v1.98.0 起按工作区逐项启用 / 禁用 21 个工具（v1.99.0 静态清单增至 22 条，新增的手机操作默认关、需真机验证），禁用会同时从
  工具表和系统提示词移除（[docs/32](docs/32-agent-tools.md)）；v1.97.0 起可把当前
  配置档透传成 OpenAI 兼容端点供其它应用调用，复用同一本账本与限额
  （默认关、实验，[docs/31](docs/31-local-gateway.md)）；
- **可查的质量体系**：9 包 + app 静态分析 0 issue、3507 项单测、47 项端到端、
  80 节 / 1389 项 APK 级源码与二进制断言、沙箱探针全过 —— 每条断言对应一个
  踩过的坑（见「质量状态」）。

**仍在实验 / 尚未完善（默认关，不影响上面的主链路）：**

- **插件（未完善）**：自研 dsh（Cordis）兼容层自 v1.82.0 冻结在「轻量预览」，
  `ctx.tools` / `ctx.systemPrompt` 等深度 service 不实现；实测至今没有一个插件
  在 App 里跑出完整效果。扩展商店、Node 22 运行时、webview 界面都在，但装上的
  插件多数只能加载、不能干活。v1.94.0 起的「dsh 实验模式」（默认关）改由官方
  dsh 容器承载插件，仍在真机验证中（[docs/28](docs/28-dsh-experimental-mode.md)）。
- **ACP 互操作（接口预留）**：协议层与内置服务端代码已有（默认关、仅本机回环、
  需 adb forward，[docs/acp-dev-guide.md](docs/acp-dev-guide.md)），但尚无真机
  端到端验收：Zed 等外部客户端接管会话无实测记录，App 反向接入 dsh 的链路
  也还没打通。

> 不配 API Key 也能装、能开、能看界面；所有"要花钱"的动作都由你显式开启。

---

## 功能

### 沙箱与执行

| 能力 | 说明 |
|---|---|
| Linux 沙箱 | proot + Alpine（arm64 musl），App 私有目录，无需 root |
| 多工作区隔离 | 每区独立 rootfs / 工具链状态 / 会话历史，切区即切世界 |
| 终端 | 完整 PTY，可以手敲命令（不只是让 AI 跑）；proot 挂了有系统 shell 兜底 |
| 工具链 | Go / Node 20 / Node 22（musl 与 glibc 双版）/ Python / Rust / JDK / **Android SDK 35 + Gradle 8.7**，按需下载 |
| 启用闸门 | v1.96.0 起「已下载未启用」不再重复下载：弹窗确认后零下载启用，判据以实跑 `--version` 为准，清单 ≠ 实态（[docs/30](docs/30-toolchain-enablement-gate.md)） |
| 本地网关 | v1.97.0 起（实验、默认关）把当前配置档透传成 OpenAI 兼容端点供其它应用调用；**复用同一本用量账本与限额**，网关 Key 与上游 Key 隔离（[docs/31](docs/31-local-gateway.md)） |
| Agent 工具管理 | v1.98.0 起按工作区逐项启用/禁用 21 个内置与宿主工具（v1.99.0 清单增至 22 条，新增的手机操作默认关、需真机验证）；禁用后工具表在下一轮生效、提示词在新对话生效（会话内固定以保前缀缓存），页面区分「已启用」与「实际生效」，MCP 动态工具只读展示；v1.131.0 起执行类 6 工具（run_code / git / terminal_bg / video / glibc_bash / 扩展）统一受「允许执行命令」约束，子代理也认逐项禁用（[docs/32](docs/32-agent-tools.md)） |
| 全局化仓库 | apk 型工具链打包**完整依赖闭包**进共享仓库，别的工作区启用即解压 |
| 挂载 | 挂其它工作区目录 / 外部目录进沙箱，路径自动映射 |

### AI 对话

| 能力 | 说明 |
|---|---|
| 多服务商 | 13 家预设（OpenAI / DeepSeek / 通义 / Kimi / 智谱 / Claude 兼容…）+ 完全自定义 |
| 协议 | OpenAI Chat Completions 与 Responses API 双路径；自定义请求头；思考档位 |
| 会话 | 流式输出、工具调用、中断/重试、分支树（重新生成 / 编辑消息 / 切分支） |
| 搜索 | 跨会话搜历史消息（跳过工具输出），点一条直接跳到那条并高亮 |
| 上下文 | 提前压缩 + 压缩历史可复核；v1.95.0 起支持**重压**（保留 2–40 条可调、附加说明）、**编辑当前摘要**、一键恢复原始摘要；上下文占用条；长期记忆库（Markdown）（[docs/29](docs/29-context-compaction.md)） |
| 提示词 | 四层叠加：默认 → 全局 → 工作区 → 工作目录 |
| 用量 | Token 精确记账、费用估算、限额（自然日/周/月/滚动窗口） |
| 余额 | 服务商余额查询（可配 JSON 路径），聊天页顶栏直接看 |
| 导出 | 按范围导出，工具日志三档，带环境信息 |

### 工具与能力

| 能力 | 说明 |
|---|---|
| 文件 | `read_file` / `write_file` / `edit_file` / `glob` / `grep` |
| 命令 | `bash`（强制串行 —— 有意为之，避免乱序与临时目录竞争） |
| 联网搜索 | `web_search`：Tavily / 博查 / Serper / Brave / 自建 + Bing 免 Key |
| Skills | 丢一个 `SKILL.md` 到 `.agents/skills/`，模型按需 `load_skill`；支持导入 zip |
| MCP | 远程 HTTP MCP（手机上跑不了 stdio 子进程），工具自动进对话 |
| 代码执行 | PTC / `run_code`：guest 内脚本回调宿主工具（桥接通道） |
| 任务编排 | 子代理 `task`（指定模型 / 并发可调 / 后台作业 / 单任务取消重试 / 过程可视化）/ todo 清单 / 检查点撤销 / 后台终端 |
| 工程 | Git 只读面板 / SSH 后端 / 多发行版镜像 |

### 插件（实验 / 未完善）

> **注意**：下表是**已写的代码组件**，不代表插件能用：自研兼容层已冻结，实测
> 没有一个插件在 App 里跑出完整效果。整块能力仍在实验阶段（默认关），见「这是什么」。

| 能力 | 说明 |
|---|---|
| 现状 | 装得上、能加载、能起界面，但多数插件干不了活；`ctx.tools` / `ctx.systemPrompt` / `slots` 等深度 service 不做（[docs/26](docs/26-dsh-runtime.md)） |
| 实验模式 | v1.94.0 起可选（默认关）：冻结这套自研兼容层，插件完全在官方 dsh 容器里跑，App 只负责设服务商 / 取消息 / WebView 小窗口。主聊天链路不变，关掉即回退（[docs/28](docs/28-dsh-experimental-mode.md)） |
| 兼容层 | dsh（Cordis）插件：真 `cordis@3` 容器 + L2 services（http/fs/assets/config）+ WASM 替身 |
| 真宿主 | 可选在设备上装 `@deepseek-ai/dsh`，后台跑 `--profile web`，插件工具经桥接插件变成 MCP，直接进工具表（[docs/26](docs/26-dsh-runtime.md)） |
| 扩展商店 | npm `keywords:dsh-plugin` + GitHub `topic:dsh-plugin` 双源检索，装前适配 |
| 运行时 | Node 22 专用（不替换系统 Node 20），musl 原生版 / glibc + gcompat 备选 |
| 插件界面 | webview 会话 + 宿主 HTTP API（models/sessions/chat/files），无常驻 daemon |
| 诊断 | 试加载报告把「缺什么」如实给出：Node 版本 / service / 原生依赖 |
| 下载器 | 多镜像并行分片 + 断点续传 + 镜像容错；不支持分段的源会**如实说明原因**；全局设置 →「下载器」可调线程数 / 限速 / 校验并查看、取消、重试当前任务 |

### 界面

**四套主界面外壳**（无底栏单页 / 有底栏多页 / 项目编辑器 / 本地模型部署，
设置与初始引导里随时切换；本地模型部署的主页是本地模型实验台五页，
并自动进「本地离线」工作区）、沉浸首页、文件浏览器（复制/移动/重命名/归档等七项）、
编辑器悬浮 AI 面板、工程主页驾驶舱、小白模式（收起高级/危险设置）、通知栏保活。

**中英双语**：界面全部文案走 `tr('中文原文')`，切 English 即整屏英文
（P0 主界面已覆盖，当前 2574 条译文）；引导页第一步就能选语言，
并且**选英文会自动关掉「仅国内镜像」**（国外网络绕加速站反而更慢）。

---

## 快速开始

### 装 APK

1. 下载 `deepforge-v1.162.0-arm64-release.apk`（**仅 arm64**，Android 8.0 / API 26+）；
2. 安装后按引导走：选工作区 → 下载 rootfs → 配一个 API Key；
3. 想用本地推理或本地生图，再装引擎插件 `deepforge-engines-v1.162.0-arm64.apk`
   ——两个包都在 Releases / 交付 zip 里，也可在应用内「本地模型 → 推理运行时」
   横幅里直接下载安装。只聊云端 API 可以不装插件，不影响主聊天。

> 两个 APK 需**用同一签名**。本地引擎（llama.cpp / Prism / 生图 Vulkan）都在插件里，
> 主包不含这些二进制；不装插件时云端功能照常，本地功能会提示去装插件。

### 从源码构建

环境要求：Flutter 3.47+（自带 Dart 3.13）、Android SDK、NDK、Go（编探针）、
Zig 0.13.0 + cmake + ninja（编生图引擎）。

```bash
git clone https://github.com/haothtrteen/deepforge-harness.git
cd deepforge-harness

# 国内网络建议
export FLUTTER_STORAGE_BASE_URL=https://storage.flutter-io.cn
export PUB_HOSTED_URL=https://pub.flutter-io.cn

# 先拉 / 编不入库的四个资产：rootfs、探针、生图引擎。
# 缺任何一个 flutter build 都会因 pubspec 里声明的 assets 路径不存在而失败。
bash scripts/fetch-rootfs.sh
bash scripts/gen-probe-binaries.sh
bash scripts/build-sd-cli.sh            # 需 zig；脚本头部写明词表取舍与上游 commit

# 可选：超大 MoE 引擎（13 个 .so，约 20MB）。不跑这个功能可以不拉，
# 构建不受影响；缺它时「超大 MoE」入口会明确报「引擎未打包」。
bash scripts/fetch-bmoe-engine.sh

# 质量门（9 包 analyze + 全量单测 + e2e）
bash scripts/check-all.sh

# 出包 + 验收
flutter build apk --release
bash scripts/verify-r2-apk.sh   build/app/outputs/flutter-apk/app-release.apk
bash scripts/verify-app-features.sh build/app/outputs/flutter-apk/app-release.apk
```

⚠️ **改代码前先读 [`docs/10-developer-guide.md`](docs/10-developer-guide.md)** ——
环境坑、命令口径、验收惯例都在那里，直接上手大概率卡在 SDK 版本上。

---

## 架构

```
apps/harness_std            ← Flutter UI + 子系统装配
      │
      ├─► harness_core      ← Agent 循环 / Provider 协议 / 审批闸门（平台无关）
      ├─► agent_core        ← 具体工具 + ToolKit 装配
      ├─► harness_proot     ← Android proot 沙箱（ExecutionEnv 实现）
      ├─► exec_env          ← 执行环境抽象
      ├─► provider          ← OpenAI 兼容适配（含 Responses API）
      ├─► mcp               ← MCP JSON-RPC 客户端（纯 Dart，零 IO）
      ├─► acp               ← ACP 协议层（外部客户端接入 / 反向 client）
      ├─► harness_foa       ← FOA 工具集（vendored）
      └─► downloader        ← 多镜像分片下载器
```

设计原则（详见 [`docs/01-architecture.md`](docs/01-architecture.md)）：

1. **Agent 核心不依赖 `dart:io`** —— 平台能力一律走 `ExecutionEnv` 抽象；
2. **命令统一** —— 沙箱内 go-busybox 提供统一 POSIX 命令集，模型不用生成平台差异命令；
3. **输出必截断** —— 所有 shell 输出流式截断，O(1) 内存；
4. **危险操作必审批** —— 工具声明 `read` / `write` / `exec` 三档，闸门按档拦截；
5. **先证伪再实现** —— 高风险假设先在 `docs/reports/` 验证再写业务代码；
6. **默认关闭** —— 联网、MCP 等"要花钱"的能力，不配就不生效。

---

## 质量状态（v1.142.0）

| 检查 | 结果 |
|---|---|
| 静态分析 | 9 包 + app，全部 0 issue |
| 单元测试 | **3507** 项（9 包 + app，全量 `flutter test`） |
| 端到端联调 | **47** 项（假 LLM 服务端 + 真 Agent 循环 + 真工具） |
| APK 探针验收 | `verify-r2-apk.sh`（解析 APK）+ `verify-app-features.sh` **80 节 / 1389 项**断言，双绿 |
| 沙箱探针 | `quick-build.sh --verify` 验收 1/2，全过 |
| 真机验收 | 早期能力（工具链安装 / Android SDK 35 / 插件加载）有实测记录；**本地生图、Anima、空闲超时为 v1.139–1.140 新增，其中 Anima 修正在 x86 沙箱无法验证 2B DiT，只保证了词表入包与命令拼装，需真机出图确认**。**v1.141.0 超大 MoE 引擎同样未在真机跑过**：沙箱是 x86，arm64 二进制无法执行，只验证了打包（AArch64 PIE / Stored / 未 strip / 依赖闭包完整），exec 通道需要 `--version` 一次确认。**v1.142.0 的两种加载模式与长驻会话**有 17 项单测钉参数拼装与分片扫描，但同样未真机验证。近期多个实验能力（dsh 实验模式、本地网关、Agent 工具管理、圆桌等）仍待真机复测 |

验收脚本是**代码级锚点 + APK 二进制检查**，不是"打勾清单"——
每一条断言对应一个踩过的坑（见 [`CHANGELOG.md`](CHANGELOG.md)）。

---

## 已知限制

- **从源码构建需自行准备五个不入库资产**：rootfs、探针、sd-cli 生图引擎、语音词表、
  超大 MoE 引擎（13 个 `libbmoe*/libllama*/libggml*`）；分别由 `fetch-rootfs.sh` /
  `gen-probe-binaries.sh` / `build-sd-cli.sh` / 语音安装流程 / `fetch-bmoe-engine.sh`
  生成或获取。前三个缺任何一个 `flutter build` 都会因 pubspec 声明的 assets 路径
  不存在而失败；**bmoe 引擎缺失只影响该功能**（构建照常，运行时报「引擎未打包」）
- **仅 arm64**，32 位设备装不上；**debug key 签名**，不能上架应用商店
- API Key **明文**存 `SharedPreferences`（正式版应换 EncryptedSharedPreferences）
- 沙箱是 **proot**，不是真容器 —— 隔离性弱于 Docker 类方案
- `bash` 工具**强制串行**（有意）：模型一次请求多条命令不会并行加速
- 压缩以**单轮摘要**为主，不是完整的 AutoCompactor；v1.95.0 起可重压（保留条数可调）、编辑/恢复当前摘要，但仍**不支持压缩撤销**（回到压缩前完整原文）与任意指定区间压缩
- 全盘存储权限在，**不能上 Google Play**
- 卸载 App 会丢掉 rootfs 与已装工具链
- **GitHub tarball 源不支持分段下载**（上游无 206），安装为单连接；npm 源支持多连接
- **子代理后台作业只存在进程内**：重启 App 后 job 与结果丢失，不恢复执行
- **图片输入需要模型支持视觉**：相册/拍照可直发，`read_file` 也能读图；文本模型会在发送前被拦住。工具读到的图不持久化（重启后消失），子代理与桥接不传图。见 [`docs/16`](docs/16-multimodal-plan.md)
- **glibc 工作区是实验性的**：工作区设置里可换成 Alpine 3.19–3.22 或 Ubuntu 20.04/22/24.04（arm64，每版 3–4 个下载源）。glibc 镜像下**受管工具链页停用**，请改用 `apt`；只发布 x86_64 的工具（aapt2 / gen_snapshot）可一键装 **x86-64 兼容层**（qemu，约 20MB），用 `x64run` / `x64wrap`。见 [`docs/18`](docs/18-glibc-workspace.md)
- **插件尚未完善，不算可用能力**：自研兼容层 v1.82.0 起冻结在「轻量预览」，`ctx.tools` / `ctx.systemPrompt` / `slots` / `commands` 这些 dsh 深度 service 不实现；实测至今没有一个插件在 App 里跑出完整效果，多数只能装、能加载、能起界面，却干不了活。v1.94.0 「dsh 实验模式」（默认关）改由官方 dsh 容器承载，仍在真机验证（[docs/28](docs/28-dsh-experimental-mode.md)）。要完整兼容得另装「dsh 宿主」（≈700MB，[docs/26](docs/26-dsh-runtime.md)）
- **ACP 互操作尚是接口预留**：协议层 + 内置服务端代码已有，但服务端默认关、仅监听 `127.0.0.1`、需 `adb forward` 才能从电脑访问；Zed 等外部客户端端到端接管会话**没有真机验收记录**，App 作为 ACP 客户端反向接入 dsh 的链路也未打通（[docs/acp-dev-guide.md](docs/acp-dev-guide.md)）
- **只有 Android**：Windows / Linux 平台只有规格文档（[`docs/04`](docs/04-windows.md)、[`docs/05`](docs/05-linux.md)），未实现

完整清单见 [`docs/09-risk-register.md`](docs/09-risk-register.md)。

---

## 文档

| 想知道什么 | 读哪篇 |
|---|---|
| **改动前该知道的事** | [`docs/10-developer-guide.md`](docs/10-developer-guide.md) |
| 项目目标与范围 | [`docs/00-overview.md`](docs/00-overview.md) |
| 分层设计与数据流 | [`docs/01-architecture.md`](docs/01-architecture.md) |
| `ExecutionEnv` 契约 | [`docs/02-execution-env.md`](docs/02-execution-env.md) |
| Android 沙箱实现 | [`docs/03-android.md`](docs/03-android.md) |
| 威胁模型与安全边界 | [`docs/06-security.md`](docs/06-security.md) |
| MCP 集成 | [`docs/07-mcp.md`](docs/07-mcp.md) |
| ACP 开发指南 | [`docs/acp-dev-guide.md`](docs/acp-dev-guide.md) |
| 路线图与验收标准 | [`docs/08-roadmap.md`](docs/08-roadmap.md) |
| 已知硬伤 | [`docs/09-risk-register.md`](docs/09-risk-register.md) |
| 子代理模型与任务展示 | [`docs/14-subagent-model-and-ui.md`](docs/14-subagent-model-and-ui.md) |
| UTF-16 截断异常修复 | [`docs/15-utf16-truncation.md`](docs/15-utf16-truncation.md) |
| glibc 工作区（实验性） | [`docs/18-glibc-workspace.md`](docs/18-glibc-workspace.md) |
| 在手机上打安卓 APK | [`docs/27-android-build.md`](docs/27-android-build.md) |
| 插件能跑到什么程度 | [`docs/26-dsh-runtime.md`](docs/26-dsh-runtime.md) |
| dsh 实验模式（默认关，v1.94.0） | [`docs/28-dsh-experimental-mode.md`](docs/28-dsh-experimental-mode.md) |
| 压缩参数 / 摘要可编辑（v1.95.0） | [`docs/29-context-compaction.md`](docs/29-context-compaction.md) |
| 工具链「已下载未启用」闸门（v1.96.0） | [`docs/30-toolchain-enablement-gate.md`](docs/30-toolchain-enablement-gate.md) |
| **运行环境与可用性证据链（v1.128.0）** | [`docs/43-tool-environments.md`](docs/43-tool-environments.md) |
| **任务中插话 + 多模型圆桌（v1.130.0，运行中补一句不打断 · 成员是模型而非服务商 · 聊到收敛才停 · 成员之间匿名 / 结果对用户署名）** | [`docs/44-steering-and-panel.md`](docs/44-steering-and-panel.md) |
| **本地反代网关（v1.97.0，已实现 · 默认关 / 实验）** | [`docs/31-local-gateway.md`](docs/31-local-gateway.md) |
| **Agent 工具管理页（v1.98.0，v1.131.0 收口执行类工具与子代理，v1.132.0 加「纯对话」零工具模式，已实现）** | [`docs/32-agent-tools.md`](docs/32-agent-tools.md) |
| 模型网关重方案（CLIProxyAPI / OAuth，未实现） | [`docs/11-model-gateway.md`](docs/11-model-gateway.md) |
| **手机操作能力 Phone Use（v1.101.0，已实现 · 静态验收 / 真机待验 · 默认关；黑名单与能力可配置，操作时自动退后台并显示悬浮球；后台提问可悬浮在其它应用上，用户当场授权可一次性放行）** | [`docs/33-phone-use.md`](docs/33-phone-use.md) |
| **工具链自动归档（v1.101.0，已实现 · 静态验收 / 真机待验 · 默认开）** | [`docs/34-toolchain-auto-archive.md`](docs/34-toolchain-auto-archive.md) |
| **聊天页语音（v1.104.3，气泡播放 / 自动播报 / 语音输入双通道 / 连续对话 · 系统识别被 ROM 限制时自动跳系统语音输入界面 · 不新增依赖）** | [`docs/36-voice-chat.md`](docs/36-voice-chat.md) |
| TTS 语音页（v1.103.2，原生系统 TTS + 云端 provider · 诊断会列引擎并逐个兜底，页面显示版本号） | [`docs/35-tts-voices.md`](docs/35-tts-voices.md) |
| **本地模型 P0（v1.110.0，设备画像 + GGUF 推荐/下载 + 预编译组件解包到私有目录 + 动态端口 llama-server · 10 包含 ggml CPU 后端 + 启动注入 `GGML_BACKEND_PATH` + 日志 listening 兜底就绪判定 + 本地档精简请求/真实窗口修复聊天 400 · 作为第 14 个 provider 接入，Agent 回路零改动 · 运行时不碰系统软件源 · v1.132.0 起「本地离线」区默认纯对话（零工具、写/执行全关））** | [`docs/37-local-llm.md`](docs/37-local-llm.md) |
| **本地语音识别（v1.115.0，系统引擎被厂商授权卡死 → 独立 Ubuntu glibc 沙箱跑 sherpa-onnx + SenseVoice · 与工作区完全隔离 · 离线 wheel + SHA256 · APK 内不含语音模型）** | [`docs/voice-engine-sherpa.md`](docs/voice-engine-sherpa.md) |
| **模型下载保活与断点续传（v1.107.0，前台服务 + 通知栏进度/暂停 · 2 秒周期落盘 + 片内 written 断点 · 杀进程重启后「继续下载」· 不自动续传）** | [`docs/39-model-download-resume.md`](docs/39-model-download-resume.md) |
| **采样参数（v1.119.0，温度/Top P/Top K/输出上限/两个惩罚项/上下文轮数 · 提供商默认 + 本会话覆盖两层 · 在线与本地模型同一条链路 · `max_tokens` 三态 · 按轮裁不切工具配对）** | [`docs/40-generation-params.md`](docs/40-generation-params.md) |
| **本地多模态生图（v1.120.0 起，sd.cpp 交叉编译静态 musl 引擎随包内置 13.47MB · SD1.5 + SD-Turbo + Anima 三档 · 文生图 + 图生图 · 一次性进程 + VAE tiling · 进度解析 + 工作区落盘 · v1.139 补 Qwen / v1.140 补 T5 词表并改空闲超时判据）** | [`docs/41-local-image-gen.md`](docs/41-local-image-gen.md) |
| **生图超时与 Anima 修复（v1.140.0，空闲判定 + 产物抢救 + 引擎版本戳 + 结果图文件名/导出/删除）** | [`docs/52-image-timeout-and-anima.md`](docs/52-image-timeout-and-anima.md) |
| **搜索与网页正文抓取（v1.138.0，默认时效 / 默认站点 / 同站上限 / 正文预算）** | [`docs/49-search-and-fetch.md`](docs/49-search-and-fetch.md) |
| **设置页 IA（v1.138.0，四个分区下沉到设置 Tab）** | [`docs/50-settings-ia.md`](docs/50-settings-ia.md) |
| 图片输入与工具读图 | [`docs/16-multimodal-plan.md`](docs/16-multimodal-plan.md) |
| **超大 MoE 手机部署（研究笔记，BigMoeOnEdge 拆解：专家流式 + tensor 重绑 + 缓存悬崖 + 迁移评估）** | [`docs/53-bigmoeonedge-moe-streaming.md`](docs/53-bigmoeonedge-moe-streaming.md) |
| **超大 MoE 引擎集成（v1.142.0，原生 exec 不过 proot · API 29 闸门 · **全量/流式两种加载模式** · 长驻会话与多轮对话）** | [`docs/54-bmoe-native-engine.md`](docs/54-bmoe-native-engine.md) |
| **两种加载模式为什么这么选（研究笔记：全量 vs 流式、内存账、长驻协议）** | [`docs/55-bmoe-two-load-modes.md`](docs/55-bmoe-two-load-modes.md) |
| **第四套导航模式「本地模型部署」（v1.143.0，bmoe 三页升为主页 · embedded 复用 · 返回链第④级）** | [`docs/56-bmoe-as-home-layout.md`](docs/56-bmoe-as-home-layout.md) |
| **本地模型实验台（v1.144.0，HTTP 服务通道 · 五个屏全接通 · 12 条路由 · 逐 token CSV）** | [`docs/57-bmoe-lab-http-channel.md`](docs/57-bmoe-lab-http-channel.md) |
| **主页就是实验台（v1.145.0，主页换五页 · 共享 Tab · 轻量模式退路）** | [`docs/58-home-is-the-lab.md`](docs/58-home-is-the-lab.md) |
| **纯对话的工具开关（v1.146.0，只读白名单 · 默认全禁 · 老区迁移 · 提示词不再自相矛盾）** | [`docs/59-local-offline-tool-switches.md`](docs/59-local-offline-tool-switches.md) |
| **本地模式收口（v1.147.0，云端入口默认隐藏 · 工作区锁定「本地离线」· 本地对话换成云端界面）** | [`docs/60-local-mode-collection.md`](docs/60-local-mode-collection.md) |
| **下载管理进本地模式 + HF 国内镜像（v1.148.0，MoE 下载并入全局任务表 · 默认 hf-mirror · 引擎 catalog 落盘改写）** | [`docs/61-local-download-manager.md`](docs/61-local-download-manager.md) |
| 交付包怎么验 | [`docs/真机测试说明.md`](docs/真机测试说明.md) |
| 各阶段调研结论 | [`docs/reports/`](docs/reports/) |

变更历史见 [`CHANGELOG.md`](CHANGELOG.md)（每个版本的问题 → 根因 → 改法 → 验证）。

---

## 许可

[MIT](LICENSE) © 2026 haothtrteen
