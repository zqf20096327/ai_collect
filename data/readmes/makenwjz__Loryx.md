<div align="center">

<img src="docs/showcase/loryx-icon.png" width="132" alt="Loryx Icon — Original Mascot Xiyin" />

# Loryx

**面向 Android 与 Windows 的本地优先长篇小说写作与开放式多 Agent 创作工作区**

[![Version](https://img.shields.io/badge/version-v0.8.0-2a65d8?style=flat-square)](upstream/packages/neuro-book/CHANGELOG.md)
[![Platforms](https://img.shields.io/badge/platforms-Android%20%7C%20Windows-1d7f57?style=flat-square)](CROSS-PLATFORM.md)
[![Future](https://img.shields.io/badge/roadmap-iOS%20%7C%20HarmonyOS-6b5ce7?style=flat-square)](CROSS-PLATFORM.md)
[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0--only-blue?style=flat-square)](LICENSE)

[**简体中文**](README.md) · [**English**](README.en.md) · [**多端架构设计**](CROSS-PLATFORM.md) · [**维护与构建**](MAINTAINING.md)

</div>

---

## 项目简介

**Loryx** 是一个专为长篇小说连载创作者打造的**本地优先（Local-First）、跨平台 AI 协同写作工作区**。所有作品文稿、世界设定、伏笔账本、大纲结构与对话历史全部保存在用户本机，离线可用、隐私可控，同时通过统一运行时与极薄原生宿主壳，在 **Android（手机 / 平板）** 与 **Windows（纯原生软件桌面端）** 上提供一致的创作体验，并面向未来 **iOS** 与 **鸿蒙（HarmonyOS）** 预留统一宿主桥接层。

### 艺术级 Liquid Glass 2.0 液态玻璃美学

内置 3 张原创艺术氛围壁纸、三档玻璃折射清晰度（**晶莹液态 / 柔雾磨砂 / 纯净极简**）与双层镜面高光材质，所有非高频控件采用顺滑折叠收纳，将最大视野留给正文与设定星图：

| 青瓷星阁（浅色折射） | 暮夜汐海（深色夜景） | 雪羽水墨（东方文学） |
| :---: | :---: | :---: |
| <img src="docs/showcase/wall-celadon.webp" width="220" alt="Celadon Atrium" /> | <img src="docs/showcase/wall-twilight.webp" width="220" alt="Twilight Sea" /> | <img src="docs/showcase/wall-inkmist.webp" width="220" alt="Ink Mist" /> |

---

## 核心工程亮点（Loryx 原创架构与功能模块）

> Loryx 底层复用 AGPL-3.0 开源工作区内核以保持 `.nbook` 作品与 `@notnotype/nb-plugin-sdk` 第三方插件协议的双向兼容；在此底座之上，**本仓库独立设计与实现了跨平台原生宿主、移动端/桌面端液态玻璃应用层以及全部 `src/loryx/` 创作子系统**：

### 1. 跨平台原生宿主与统一桥接（Android + Windows，面向 iOS / 鸿蒙）
- **无 Gradle Android 原生宿主**（[`android-host/`](android-host/) · [`build-tools/`](build-tools/)）：Java 8 + Android WebView + Storage Access Framework (SAF) + `WebMessagePort` 通信桥；内嵌 ARM64 / x86_64 双架构 Bun 1.4.5 回环引擎，实现本机作品包/插件导入导出与 `.txt` 原生保存，解决 Android SELinux 阻止 `link(2)` 与目录 `fsync` 导致的只读写入问题。
- **纯软件模式 Windows 桌面端**（[`windows-host/`](windows-host/) · [`Build-Windows.ps1`](Build-Windows.ps1)）：原生 Win32 + 内嵌 **Microsoft Edge WebView2** 独立桌面窗口（不拉起外部浏览器），支持 Per-Monitor DPI V2 高分屏锐利渲染、单实例保护、启动过渡页、优雅落盘关机及 U 盘便携模式（`portable.flag`），通过 `window.LoryxHost` 接通原生 `SaveFileDialog`。
- **统一跨平台宿主抽象**（[`platform-bridge.ts`](upstream/packages/neuro-book/src/loryx/platform-bridge.ts) · [`CROSS-PLATFORM.md`](CROSS-PLATFORM.md)）：将文件导入导出、外链安全拉起与平台识别统一封装在极薄接口后，为后续扩展 iOS (`WKWebView`) 与 HarmonyOS (`ArkWeb`) 奠定零返工基础。

### 2. 「主编 + 专职写手 + 0-Token 体检」双脑写稿流水线
- **角色职责分离**（[`writer-profile.ts`](upstream/packages/neuro-book/src/loryx/writer-profile.ts) · [`tavern-extension.ts`](upstream/packages/neuro-book/src/loryx/tavern-extension.ts)）：
  - **主编（Main Editor）**保持逻辑清醒，不挂 RP 预设，负责讨论剧情、规划地点、维护世界设定与编写《本章派工单》；
  - **专职写手（`nbook.agent.loryx-writer`）**专吃酒馆预设/世界书/样文落笔成文；
  - **酒馆预设三档作用域隔离**：默认「仅专职写手生效」，既支持 250+ 条 SillyTavern Preset / 内嵌正则 / 世界书与分书绑定方案，又 **100% 不干扰主编与第三方插件**。
- **0-Token 节奏与去 AI 味体检工具**（[`anti-cliche.ts`](upstream/packages/neuro-book/src/loryx/anti-cliche.ts) · [`prose-tool.ts`](upstream/packages/neuro-book/src/loryx/prose-tool.ts)）：本地毫秒级扫描高频 AI 套话、弱副词千字密度、对话占比、手机超长文字墙（>160 字）与章末强行升华，同时提供 UI 点击定位与内置 Agent 工具 `check_prose`。
- **零复制粘贴直连与原地流式改写**（[`agent-bridge.ts`](upstream/packages/neuro-book/src/loryx/agent-bridge.ts) · [`InlineRewriteDialog.vue`](upstream/packages/neuro-book/src/loryx/InlineRewriteDialog.vue) · [`ChapterSyncDialog.vue`](upstream/packages/neuro-book/src/loryx/ChapterSyncDialog.vue)）：支持大纲派单与去味精修一键直发主编对话、写作页原地流式 **A/B 双版本抽卡 + 红绿 Diff 替换**，以及**完稿一键提取新人物/地点/状态变化入库**。

### 3. 可视化故事大纲板 & 世界设定可视化 2.0
- **故事大纲板**（[`outline.ts`](upstream/packages/neuro-book/src/loryx/outline.ts) · [`OutlineBoard.vue`](upstream/packages/neuro-book/src/loryx/OutlineBoard.vue)）：卷 → 章 → 5 色场景节拍卡、SVG 剧情张力折线图（1–5 档）、GPU 加速 FLIP 排序微动效、双格式落盘同步可读的 `大纲/故事大纲.md`。
- **世界与剧情中心 2.0**（[`WorldCodex.vue`](upstream/packages/neuro-book/src/loryx/WorldCodex.vue) · [`codex.ts`](upstream/packages/neuro-book/src/loryx/codex.ts) · [`chara-card.ts`](upstream/packages/neuro-book/src/loryx/chara-card.ts)）：百科卡片、**地点场景容器卡**、可缩放点击聚焦流光连线的 **全书关系星图（支持图内拉连线）**、**伏笔 5 阶段可视化进度轨**、角色目标与秘密知情表，以及 **SillyTavern 角色卡 PNG (`chara`/`ccv3` 二进制 chunk) & JSON 一键解析入库**。

### 4. 「星墨画室」全协议 AI 生图（兼容云端 & 电脑本地开源模型）
- **后端统一生图引擎与 Agent 工具**（[`image-studio.ts`](upstream/packages/neuro-book/src/loryx/image-studio.ts) · [`image-gen-route.ts`](upstream/packages/neuro-book/src/loryx/image-gen-route.ts) · [`image-tool.ts`](upstream/packages/neuro-book/src/loryx/image-tool.ts) · [`ImageStudioDialog.vue`](upstream/packages/neuro-book/src/loryx/ImageStudioDialog.vue)）：
  - 后端零 CORS/CSP 路由统一支持 **OpenAI 兼容 API**（全平台）、电脑本地 **Stable Diffusion WebUI / Forge**（`/sdapi/v1/txt2img`）与 **ComfyUI**（内置标准 Checkpoint 工作流 + 自定义 Flux / SD3.5 API Workflow JSON 占位符/节点注入）；
  - 电脑端专属 **一键「扫描本机」**（`GET /api/nbook.agent/loryx-image-probe`）自动探测本机 7860 / 8188 / 8080 服务与已下载 `.safetensors` 模型；
  - 注册内置 Agent 工具 **`generate_image`**，允许 AI 主编在对话中直接调用云端或本机开源模型绘制立绘/插画并保存至 `project://插画/`，支持一键插图进正文、设为本书封面或设为液态玻璃艺术壁纸。

### 5. 原创看板娘「汐音」全面弱引导与全套写作体验
- 蓝白渐变长发原创看板娘 **「汐音」（Loryx）**：全套 12 款原创 WebP 表情、零强弹窗的 8 步弱引导体系、实时环境/预设/伏笔内部审计与 7 天码字打卡周报（[`mascot-guide.ts`](upstream/packages/neuro-book/src/loryx/mascot-guide.ts) · [`MascotGuide.vue`](upstream/packages/neuro-book/src/loryx/MascotGuide.vue)）。
- 手机/宽屏写作利器：沉浸全屏写作开关、上下章快速翻页、网文快捷标点条、4 款护眼纸感、本章出场人设速查浮窗、本地 10 份历史快照红绿 Diff、全书搜索批量替换与原生导出阅读版 `.txt`。

---

## 系统架构概览

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                    Shared Loryx Vue 3 + Liquid Glass 2.0 UI             │
│  Bookshelf · Editor (Diff/De-AI/Rewrite) · Outline Board · Codex 2.0    │
│  Starlight Image Studio · Tavern Studio · Xiyin Weak-Guidance & Audit   │
└───────────────────────────────┬──────────────────────────┬──────────────┘
                                │ HTTP / WebSocket RPC     │ window.LoryxHost
                                ▼                          ▼
┌──────────────────────────────────────────┐  ┌───────────────────────────┐
│     Local Bun 1.4.5 Runtime Server       │  │   Thin Native OS Hosts    │
│  Hono API · Agent Kernel · World Canon   │  │ • android-host (Java/SAF) │
│  loryx-writer · check_prose              │  │ • windows-host (WebView2) │
│  generate_image (OpenAI / SD / ComfyUI)  │  │ • ios-host (planned)      │
│  Plugin Platform (nb-plugin-sdk compat)  │  │ • harmonyos-host (planned)│
└──────────────────────────────────────────┘  └───────────────────────────┘
```

---

## 快速构建与测试

### 环境要求
- [Bun](https://bun.sh/) `>= 1.4.4`、JDK 17、Android SDK 35 + Build Tools 35.0.0（仅构建 APK 需要）、Windows 10/11（构建 Windows `Loryx.exe` 需要，直接复用系统 `.NET Framework 4.x` 与 Edge WebView2）。

### 类型检查与单元测试
```powershell
cd upstream/packages/neuro-book
bun test src/loryx src/mobile src/plugins/tasks/tasks.test.ts
bunx tsc --noEmit
bunx vue-tsc --noEmit -p tsconfig.web.json
```

### 打包双端发行物
```powershell
# 1. 构建 Android APK（ARM64 + x86_64，支持真机直接安装）
.\Build-Mobile.ps1 -ApkName 'Loryx-v0.8.0.apk'

# 2. 构建 Windows 纯软件桌面便携包（内嵌 WebView2 Loryx.exe + 自托管 Bun）
.\Build-Windows.ps1 -Version '0.8.0'
```

---

## 开源协议与致谢（License & Attribution）

- 本项目遵循 **[GNU Affero General Public License v3.0 (AGPL-3.0-only)](LICENSE)** 开源发布。
- **上游致谢**：Loryx 底层工作区服务、世界引擎（`nb-canon`）、Agent 内核（`nb-harness`）、基础组件库（`nb-ui`）与插件 SDK 协议衍生自开源项目 [notnotype/neuro-book](https://github.com/notnotype/neuro-book)（AGPL-3.0-only）。Loryx 在完整保留其开源许可与 `.nbook` / `@notnotype/nb-plugin-sdk` 协议兼容性的前提下，独立构建了跨平台 Android / Windows 原生宿主、Liquid Glass 2.0 移动端与桌面端应用层以及全部 `src/loryx/` 创作模块。
- 更多社区预设致谢请参阅 [`upstream/ACKNOWLEDGEMENTS.md`](upstream/ACKNOWLEDGEMENTS.md)。
