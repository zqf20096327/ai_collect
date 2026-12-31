<div align="center">

<img src="src-tauri/icons/icon.png" alt="Atelier Canvas Logo" width="112" height="112" />

# Atelier Canvas

**守护设计师的肝和钱包 · AI 驱动的多模态无限画布桌面创作工作室**

[![Version](https://img.shields.io/badge/version-1.4.0-111827?style=flat-square)](package.json)
[![Tauri](https://img.shields.io/badge/Tauri-2.9-24C8DB?style=flat-square&logo=tauri&logoColor=white)](src-tauri/tauri.conf.json)
[![React](https://img.shields.io/badge/React-18.3-61DAFB?style=flat-square&logo=react&logoColor=black)](package.json)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178C6?style=flat-square&logo=typescript&logoColor=white)](tsconfig.json)
[![MCP](https://img.shields.io/badge/MCP-Canvas%20Bridge-10B981?style=flat-square)](scripts/canvas-mcp.mjs)
[![License: MIT](https://img.shields.io/badge/License-MIT-F59E0B?style=flat-square)](LICENSE)

[赞助商](#赞助商) · [更新公告](#更新公告) · [效果展示](#效果展示) · [核心能力](#核心能力) · [系统架构](#系统架构) · [快速开始](#快速开始) · [目录结构](#目录结构) · [开源致谢与声明](#第三方开源项目致谢与声明) · [联系方式](#联系方式)

</div>

---

## 赞助商

<table>
  <tr>
    <td align="center" width="180">
      <a href="https://soonstudio.ai/" target="_blank" rel="noopener noreferrer">
        <img src="docs/assets/sponsors/soonstudio.png" alt="SoonStudio" width="56" height="56" />
        <br />
        <strong>SoonStudio</strong>
      </a>
    </td>
    <td>
      <a href="https://soonstudio.ai/" target="_blank" rel="noopener noreferrer"><strong>SoonStudio（超速空间站）</strong></a> 是面向创作者与开发者的一站式多模态模型 API 平台，把<strong>文本、图像、视频、音频</strong>四类主流模型能力接入同一条创作流程——按能力发现模型、在 Playground 在线试跑，并通过 API 无缝连接画布工作流。Atelier Canvas 已内置原生通道支持（涵盖 OpenRouter、Runware、Fal、GPT Image 2.6、Nano Banana 3、Seedance 2.6、Midjourney V9、HappyWan 等主流模型）。👉 <a href="https://soonstudio.ai/" target="_blank" rel="noopener noreferrer">访问 SoonStudio 官网</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="180">
      <a href="https://metaso.cn/minimax-h3/?s=Madax" target="_blank" rel="noopener noreferrer">
        <img src="docs/assets/sponsors/metaso.png" alt="秘塔科技 META SOTA" width="56" height="56" />
        <br />
        <strong>秘塔科技</strong>
      </a>
    </td>
    <td>
      <strong>MiniMax H3 视频生成 API｜秘塔科技</strong> 秘塔科技提供高性价比的 MiniMax H3 视频生成服务：视频生成 1 分钱一秒，8000 张 GPU 支撑服务，<strong>768P 低至 0.01 元/秒，1080P 低至 0.016 元/秒</strong>。支持直出 30 秒视频，API 兼容 OpenAI 协议，同时支持 ComfyUI，比本地部署还便宜。【HappyWan】限时折扣：<strong>5.8 折！</strong> 🎁 通过 <a href="https://metaso.cn/minimax-h3/?s=Madax" target="_blank" rel="noopener noreferrer">专属链接注册</a>，即可享受赠送额度及专属优惠。
    </td>
  </tr>
</table>

---

## 更新公告

> **2027-01-01 更新** · 完整记录见 [CHANGELOG.md](CHANGELOG.md)
>
> - **Nano Banana 3 · Google 官方通道全面接入工具箱与透明底**：角色拆件 / Live2D 拆层与图像提取新增 `Nano Banana 3 · Google` 直连拆层模式（原生透明 PNG + 单层对话二次拆图）；智能扩图、橡皮工具、涂鸦精灵与对话 Agent 偏好同步支持 Google 官方图像模型与透明底。
> - **Google 官方改图 / 扩图 / 直接超分体验优化**：修复官方图像模型在改图/扩图流程中的路由隔离与鉴权，支持「直接超分」无连线时自动使用当前节点原图，并补充出口地区受限（`User location is not supported`）时的中文排查提示。
> - **2026-12-30 亮点回顾**：新增 Google 官方全模态 API 渠道（Gemini 4/3.x、Gemma 4、Nano Banana 3/2、Omni 1.2 Flash 4K、Veo 3.1）、内置 Google 礼金余额显示与同步扩展，并合并社区首个 PR [#1](https://github.com/zhengxinlan1995-code/Atelier-Canvas/pull/1)（感谢 [@fkxianzhou](https://github.com/fkxianzhou)）。

---

## 效果展示

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshots/01-studio-home.png" alt="Atelier Studio 首页工作台" width="100%" />
      <br />
      <sub><b>Studio 首页工作台</b> · 多模态快捷创作与 Harness 对话入口</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshots/02-canvas-dark.png" alt="无限节点画布（深色主题）" width="100%" />
      <br />
      <sub><b>无限节点画布（深色）</b> · 文本 → 绘画 → 视频多模态连线编排与小地图</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshots/03-canvas-light.png" alt="无限节点画布（浅色主题）" width="100%" />
      <br />
      <sub><b>无限节点画布（浅色）</b> · 明亮工作室主题与双主题即时切换</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshots/04-toolbox.png" alt="创作与游戏工具箱" width="100%" />
      <br />
      <sub><b>创作与游戏工具箱</b> · 84 项图像精修、电商套图、空间设计与游戏美术工具</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshots/05-inspiration.png" alt="视觉灵感库" width="100%" />
      <br />
      <sub><b>视觉灵感库</b> · 聚合社区开源灵感源、标签筛选与一键复用提示词</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshots/06-api-access.png" alt="开放式 API 接入中心" width="100%" />
      <br />
      <sub><b>开放式 API 接入中心</b> · 统一管理多厂商密钥、自定义协议与赞助商通道</sub>
    </td>
  </tr>
</table>

---

## 简介

**Atelier Canvas**（Atelier 1.4）是一款基于 **Tauri 2 + React + TypeScript + Three.js** 构建的跨平台桌面端多模态创作工作室。它将**无限节点画布**、**内置图像与 3D 创作工具箱**、**开放式多渠道 AI 模型网关**以及 **MCP（Model Context Protocol）双向编排能力**整合在统一工作台中，面向视觉设计、分镜影视、游戏美术、UI/PSD 生产与 AIGC 创作者打造。

- **自带密钥（BYOK）与开放协议**：不绑定任何私有内部接口，所有模型服务均由用户自行配置官方 API Key、第三方聚合网关、本地模型服务或通用 HTTP 协议。
- **本地优先存储**：支持本地缓存目录与 SQLite 历史/项目持久化，并可选配阿里云 OSS、Cloudinary、七牛云或 S3 兼容图床。
- **内置专业工具集**：无需频繁切换外部软件，内置 PhotoCraft 图像工作台、3D 地形编辑器、PSD 图层工坊、PSD 转 Unity UI、Spine 动画实验室、3D 导演台等数十项专项工具。

---

## 核心能力

### 1. 无限节点画布（Infinite Node Canvas）

| 模块 | 能力说明 |
| --- | --- |
| **多模态节点体系** | 文本节点、AI 绘画、AI 视频、AI 音乐、语音合成 / 音色克隆、3D 生成、涂鸦画板、图层融合板、图层分解板、分镜表、视频分析、智能抠图、高清放大节点 |
| **图生 / 多模态连线** | 支持节点连线自动组装参考素材（`@1`、`@2` 引用标签）、首尾帧锁定、多图/视频/音频混合参考、角色与主体库引用 |
| **大画布性能与交互** | GPU 合成平移缩放、视口 LOD 轻壳渲染、小地图导航、框选对齐与自动宫格/流式排布、历史画廊（双列 / 卡片视图）与撤销重做 |
| **项目与分享管理** | 多项目分组与置顶、本地文件夹管理、项目记忆与创作档案统计、安全脱敏快照分享 |

### 2. 创作与游戏工具箱（Creative & Game Toolbox）

<details open>
<summary><strong>图像、设计与影视创作工具</strong></summary>

- **内置图像编辑（PhotoCraft）**：本地 WASM 图像编辑工作台，支持多图层、选区变换、PSD 导出及接入画布模型的生成式填充（Generative Fill）
- **PSD 与 UI 生产**：PSD 图层工坊（按原稿画风批量出方案）、PSD 转 Unity UI（切图规则/九宫格/命名校验与导出）、UI 草图精绘
- **图像精修与重绘**：质感增强、本地 GPU 分块图像放大、智能抠补、黑白图抠图、图层拆分、角色透明分层（See-through）、局部修改、智能对象编辑
- **创意视觉与空间设计**：3D 图层拆解、SVG 图层编辑器、2.5D 视差海报、平面蓝图重绘、贴图笔刷、纸艺拼贴、贴纸工坊、形态填充、电商套图与室内空间设计、剧本创作、媒体下载与本地文件格式转换

</details>

<details open>
<summary><strong>游戏美术与动画生产工具</strong></summary>

- **3D 地形编辑器（Procedural Terrains）**：内置完整 Three.js 3D 地形生成与手绘引擎，支持高度图 / GLB / OBJ / 引擎资源导出
- **3D 导演台（Director 3D）**：可摆放角色姿态、道具、灯光与多机位，直接渲染多机位分镜参考图回传画布
- **像素与序列帧流水线**：基础/预设像素角色、角色八方向、场景生成、角色全动作、标准 HD2D 角色与模型优化、特效序列、GIF 排序合并、序列图调整、瓦片调整、自由序列、视频转序列帧、光流补帧、涂鸦精灵
- **地图与骨骼动画**：地图拼接、地图延展重绘、智能图层合成、角色拆件、Spine 动画实验室

</details>

### 3. 开放式多模型渠道（BYOK Multi-Provider）

- **对话与推理**：OpenAI、Anthropic Claude、Google Gemini（含官方直连 Gemini 4 / 3.x / Gemma 4 与 Search Grounding）、DeepSeek、Kimi、GLM、Qwen、Grok、Xiaomi MiMo、OpenRouter、Runware、RunningHub、本地 Ollama / llama.cpp
- **图像与视频**：Google 官方直连（Nano Banana 3/2、Omni 1.2 Flash、Veo 3.1 / Fast / Lite，内置赠金余额同步）、GPT Image、Seedream、Midjourney、Grok Imagine、Qwen Image、MiniMax H3 Image、Kling Image、Seedance、Kling、Veo、Sora、Wan 3.0 / HappyWan、Vidu、MiniMax H3 / Hailuo、Flux、Runware、RunningHub、Replicate、ComfyUI 及即梦 CLI 本地桥接
- **音频与 3D**：Suno、ElevenLabs、Seed Audio、MiniMax Music/Speech、Hunyuan 3D、Tripo 3D、Abot World
- **通用 HTTP 自定义协议**：支持粘贴服务商 cURL / JSON 响应，声明式映射同步与异步轮询模型（无需手写代码）

### 4. Agent 与 MCP 生态

- **内置 Canvas MCP Server（`qiaodoumayi-canvas`）**：通过本机 HTTP Bridge + Stdio MCP 协议安全开放画布能力，支持 **Codex、Claude、Cursor、Trae、WorkBuddy、DeepSeek Harness、Antigravity** 等客户端一键配置与自检。
- **开放工具能力**：读取后台/前台画布状态（`canvas_get_state`）、节点增删改连线与自动宫格排版（`canvas_execute`）、读取与保存原图（`canvas_read_image` / `canvas_save_image`）、PSD 读写与切图（`canvas_psd_*` / `psd_ui_*`）、3D 导演台编排（`canvas_director`）、像素游戏工具（`game_*`）及 UI 草图精绘（`sketch_ui_draw_layer`）。
- **Studio Harness 与 Bot 工作台**：内置本地工作区协作、Skill 管理、多 Bot 分工与项目视觉规范（`DESIGN.md` / `REFERENCES.md`）维护。

---

## 系统架构

```mermaid
flowchart LR
    subgraph Desktop["Atelier Desktop (Tauri 2 + React 18 + Vite 6)"]
        Shell["Studio Shell & 侧栏导航"]
        Canvas["无限节点画布 & 历史/项目库"]
        Toolbox["图像 / 3D / 游戏工具箱"]
        Engines["内置本地引擎\nPhotoCraft WASM · ProceduralTerrains · Spine WebGL"]
        Rust["Tauri Rust 后端\n代理请求 · SQLite/本地缓存 · 图床上传 · 本地模型管理"]
    end

    subgraph External["外部生态（用户按需配置）"]
        Providers["AI 模型服务\nOpenAI / Gemini / Ark / DashScope / Fal / Runware / Custom HTTP"]
        Storage["云图床（可选）\nAliyun OSS / Cloudinary / 七牛云 / S3 POS"]
        MCP["外部 AI Agent\nCodex / Claude / Cursor / Trae / DeepSeek Harness"]
    end

    Shell --> Canvas
    Shell --> Toolbox
    Toolbox --> Engines
    Canvas --> Rust
    Toolbox --> Rust
    Rust --> Providers
    Rust --> Storage
    MCP <--> |"Stdio MCP ↔ Localhost Bridge"| Rust
```

---

## 快速开始

### 环境要求

- **Node.js** >= 20.x（推荐 LTS）
- **Rust** >= 1.77.2（桌面端 Tauri 编译需要，可通过 [rustup](https://rustup.rs/) 安装）
- **系统依赖**：
  - Windows：WebView2 Runtime（Windows 10/11 通常已预装）与 Visual Studio C++ Build Tools
  - macOS：Xcode Command Line Tools

### 安装与启动

```bash
# 1. 克隆仓库
git clone https://github.com/zhengxinlan1995-code/Atelier-Canvas.git
cd Atelier-Canvas

# 2. 安装前端依赖
npm install

# 3. 按需准备环境变量（可选，所有 API Key 也可直接在应用设置页配置）
cp .env.example .env

# 4. 启动完整桌面开发模式（Tauri + Vite）
npm run tauri dev
```

如果仅需在浏览器中快速预览前端界面：

```bash
npm run dev
```

### 构建与校验

```bash
# 类型检查
npm run typecheck

# 构建前端与 Canvas MCP Server
npm run build

# 生产打包桌面可执行文件（跳过安装包，输出到 src-tauri/target/release/）
npm run tauri:build:prod

# 完整打包桌面安装包（Windows NSIS / macOS DMG）
npm run tauri:build

# 运行单元测试
npm test
```

> **提示**：应用根目录的 `赞助者.txt`（可为空，顿号/逗号/换行分隔）用于驱动内置赞助感谢墙；`.env` 已被 `.gitignore` 忽略，请勿向公开仓库提交任何真实 API Key。

---

## 目录结构

```text
Atelier-Canvas/
├── src/                        # React + TypeScript 主应用源码
│   ├── app/                    # Studio Shell、画布交互、MCP Bridge、项目持久化、Harness
│   ├── components/             # 画布节点、设置面板、历史面板、弹窗与通用 UI 组件
│   ├── config/                 # 开放模型目录、渠道端点、自定义 HTTP 协议与能力清单
│   ├── features/               # 50+ 创作与游戏工具模块、灵感库、PhotoCraft 桥接、3D/Spine 等
│   ├── hooks/                  # 生成调度、分镜、任务刷新、缓存同步与节点交互 Hooks
│   ├── i18n/                   # 多语言词库与语言管理
│   ├── services/               # 对话代理、图像融合与本地模型命令服务
│   ├── stores/                 # 全局运行态、任务队列与外部网关状态管理
│   └── utils/                  # 图床托管（OSS/Cloudinary/七牛/POS）、缓存与媒体工具
├── src-tauri/                  # Tauri 2 Rust 桌面后端、本地代理、SQLite/缓存与打包资源
├── scripts/                    # 构建脚本、Canvas MCP Server、PhotoCraft/地形构建工具
├── cli/qiaodoumay-cli/         # 本地 CLI 辅助桥接
├── electron/                   # Codex / Antigravity / 文件转换本机 Worker
├── tools/                      # PSD-UI 与 Sketch-UI 辅助工具源码
├── third_party/                # 上游集成源码（Procedural Terrains，含原仓库 MIT 许可）
├── public/                     # 静态资源、PhotoCraft 本地 WASM 引擎、第三方 NOTICE 与许可文件
├── docs/                       # 界面实机截图与赞助商品牌视觉素材
├── browser-extensions/         # OpenAI 余额与 Google 赠金余额同步浏览器扩展
├── CHANGELOG.md                # 版本更新公告与变更记录
├── THIRD_PARTY_NOTICES.md      # 完整的第三方开源组件、作者与许可证声明清单
└── LICENSE                     # MIT 开源许可证
```

---

## 第三方开源项目致谢与声明

Atelier Canvas 的实现集成、借鉴或索引了众多优秀的开源项目与社区提示词资源。我们在此向所有原作者致以诚挚感谢，并按原仓库要求保留署名与许可声明（更详尽的逐文件版权与上游衍生项清单请参见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)）：

### 核心集成组件、引擎与技术参考

| 开源项目 | 作者 / 组织 | 用途说明 | 许可证 |
| --- | --- | --- | --- |
| [storytold/photocraft](https://github.com/storytold/photocraft) | [@storytold](https://github.com/storytold) & ArtCraft Team | 内置本地 WASM 图像编辑器 v0.20.2（上游子依赖详见 `public/photocraft/ATTRIBUTION.md`） | MIT / Apache-2.0 |
| [ZyFou/ProceduralTerrains](https://github.com/ZyFou/ProceduralTerrains) | [@ZyFou](https://github.com/ZyFou) | 内置 3D 地形编辑器 v2.0.1（`third_party/procedural-terrains/`） | MIT |
| [komoot/photon](https://github.com/komoot/photon) | [@komoot](https://github.com/komoot) | 地形编辑器内嵌地名检索服务 | Apache-2.0 |
| [Fei2411/DeepSeek-Bot](https://github.com/Fei2411/DeepSeek-Bot) | [@Fei2411](https://github.com/Fei2411) | Bot 角色矢量形象路径数据（`public/third-party/ds-bot/NOTICE.txt`） | Apache-2.0 |
| [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) | [@deepseek-ai](https://github.com/deepseek-ai) | Studio Harness 预设规范与插件结构参考 | MIT |
| [shitagaki-lab/see-through](https://github.com/shitagaki-lab/see-through) | [@shitagaki-lab](https://github.com/shitagaki-lab) | 角色透明图层分层与遮挡补全模型 | 见原仓库 |
| [jtydhr88/ComfyUI-See-through](https://github.com/jtydhr88/ComfyUI-See-through) | [@jtydhr88](https://github.com/jtydhr88) | 角色分层本地 ComfyUI 节点集成 | 见原仓库 |
| [jtydhr88/ComfyUI-qwenmultiangle](https://github.com/jtydhr88/ComfyUI-qwenmultiangle) | [@jtydhr88](https://github.com/jtydhr88) | Qwen 多角度 3D 机位控制参数与交互参考 | 见原仓库 |
| [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI) | [@Comfy-Org](https://github.com/Comfy-Org) | 本地图像放大与模型工作流运行时（按需下载） | GPL-3.0 |
| [xinntao/Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) | [@xinntao](https://github.com/xinntao) | 本地图像超分模型权重与 Vulkan 引擎（按需下载） | BSD-3-Clause |
| [city96/ComfyUI-GGUF](https://github.com/city96/ComfyUI-GGUF) | [@city96](https://github.com/city96) | 本地超分 GGUF 量化推理节点（按需下载） | Apache-2.0 |
| [ssitu/ComfyUI_UltimateSDUpscale](https://github.com/ssitu/ComfyUI_UltimateSDUpscale) & [Coyote-A/ultimate-upscale](https://github.com/Coyote-A/ultimate-upscale-for-automatic1111) | [@ssitu](https://github.com/ssitu) · [@Coyote-A](https://github.com/Coyote-A) | 本地分块重绘超分工作流（按需下载） | GPL-3.0 |
| [KnifeLemon/Filee](https://github.com/KnifeLemon/Filee) | [@KnifeLemon](https://github.com/KnifeLemon) | 本地文件格式转换基础组件（按需下载） | 见原仓库 |
| [GyanD/codexffmpeg](https://github.com/GyanD/codexffmpeg) | [@GyanD](https://github.com/GyanD) | 本地音视频转码 FFmpeg 组件（按需下载） | GPL / LGPL |
| [ip7z/7zip](https://github.com/ip7z/7zip) | [@ip7z](https://github.com/ip7z) | 本地组件包解压工具（按需下载） | LGPL / BSD |
| [ARahim3/DigUp](https://github.com/ARahim3/DigUp) | [@ARahim3](https://github.com/ARahim3) | 本地素材检索组件集成 | 见原仓库 |
| [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) & [ollama/ollama](https://github.com/ollama/ollama) | [@ggml-org](https://github.com/ggml-org) · [@ollama](https://github.com/ollama) | 本地大语言模型推理接入支持 | MIT |
| [lobehub/lobe-icons](https://github.com/lobehub/lobe-icons) | [@lobehub](https://github.com/lobehub) | 厂商与模型透明单色图标（`LOBE-ICONS-LICENSE`） | MIT |
| [CherryHQ/cherry-studio](https://github.com/CherryHQ/cherry-studio) | [@CherryHQ](https://github.com/CherryHQ) | 部分服务商图标来源（`CHERRY-STUDIO-LICENSE`） | Apache-2.0 |
| [YahiaAngelo/Film-Luts](https://github.com/YahiaAngelo/Film-Luts) | [@YahiaAngelo](https://github.com/YahiaAngelo) | 电影胶片调色 LUT 目录来源 | 见原仓库 |
| [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground) | [@CookSleep](https://github.com/CookSleep) | 自定义模型声明式 `submit/poll/result` 映射参考 | 见原仓库 |
| [K-Dense-AI/claude-scientific-skills](https://github.com/K-Dense-AI/claude-scientific-skills) | [@K-Dense-AI](https://github.com/K-Dense-AI) | Skill 创作规范示例参考 | 见原仓库 |
| [google/fonts](https://github.com/google/fonts)（Noto Sans SC） | [@google](https://github.com/google) | 内置中文字体支持 | SIL OFL 1.1 |

> PhotoCraft 内置上游依赖还包含 [@storytold](https://github.com/storytold)（`egui`、`craft-fonts`）、[@rsms](https://github.com/rsms)（`inter`）、[@JetBrains](https://github.com/JetBrains)（`JetBrainsMono`）、[@lucide-icons](https://github.com/lucide-icons)（`lucide`）、[@feathericons](https://github.com/feathericons)（`feather`）与 [@ShiqiYu](https://github.com/ShiqiYu)（`libfacedetection`），完整版权清单见 [`public/photocraft/ATTRIBUTION.md`](public/photocraft/ATTRIBUTION.md) 与 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)。

### 灵感库社区 GitHub 来源声明

以下社区开源仓库作为**灵感库**（`src/features/inspiration/`）的默认索引来源，使用时请遵守各自原作者的署名与使用许可：

| 灵感来源仓库 | 作者 / 组织 | 类别 | 许可说明 |
| --- | --- | --- | --- |
| [YouMind-OpenLab/awesome-seedance-2-prompts](https://github.com/YouMind-OpenLab/awesome-seedance-2-prompts) | [@YouMind-OpenLab](https://github.com/YouMind-OpenLab) | Seedance 2.0 视频提示词 | CC BY 4.0 |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) | [@YouMind-OpenLab](https://github.com/YouMind-OpenLab) | GPT Image 2 提示词 | CC BY 4.0 |
| [YouMind-OpenLab/awesome-nano-banana-pro-prompts](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts) | [@YouMind-OpenLab](https://github.com/YouMind-OpenLab) | Nano Banana Pro 提示词 | CC BY 4.0 |
| [YouMind-OpenLab/awesome-gemini-3-prompts](https://github.com/YouMind-OpenLab/awesome-gemini-3-prompts) | [@YouMind-OpenLab](https://github.com/YouMind-OpenLab) | Gemini 3 图像提示词 | CC BY 4.0 |
| [YouMind-OpenLab/awesome-grok-imagine-prompts](https://github.com/YouMind-OpenLab/awesome-grok-imagine-prompts) | [@YouMind-OpenLab](https://github.com/YouMind-OpenLab) | Grok Imagine 视频提示词 | CC BY 4.0 |
| [glidea/banana-prompt-quicker](https://github.com/glidea/banana-prompt-quicker) | [@glidea](https://github.com/glidea) | Nano Banana 提示词库 | MIT |
| [freestylefly/awesome-gpt-image-2](https://github.com/freestylefly/awesome-gpt-image-2) | [@freestylefly](https://github.com/freestylefly) | GPT Image 2 案例库 | MIT |
| [ZeroLu/awesome-gpt-image](https://github.com/ZeroLu/awesome-gpt-image) & [ZeroLu/awesome-nanobanana-pro](https://github.com/ZeroLu/awesome-nanobanana-pro) | [@ZeroLu](https://github.com/ZeroLu) | GPT Image / Nano Banana Pro 提示词 | MIT / 见原仓库 |
| [PicoTrex/Awesome-Nano-Banana-images](https://github.com/PicoTrex/Awesome-Nano-Banana-images) | [@PicoTrex](https://github.com/PicoTrex) | Nano Banana 案例图集 | Apache-2.0 |
| [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) | [@anhao](https://github.com/anhao) | 姿势参考库 | 代码 MIT（素材归原作者，非商） |
| [yang0/handraw-style](https://github.com/yang0/handraw-style) | [@yang0](https://github.com/yang0) | 手绘风格提示词库 | 请保留 [@yang0](https://github.com/yang0) 与原仓库链接 |

### 专项运行时许可提示（Spine Runtimes）

> 本项目集成了 `@esotericsoftware/spine-webgl` 以支持 **Spine 动画实验室** 预览功能。根据 [Spine Runtimes License Agreement](public/licenses/spine-runtimes.txt)（Copyright © 2013–2025 Esoteric Software LLC），任何分发或使用包含 Spine Runtimes 的衍生软件时，各使用方须自行持有有效的 Spine Editor 许可并保留原始版权声明。

---

## 联系方式

项目定制二次开发需求 / AI 工作流与生图 API 合作可联系。

微信：`GnehzXinLan` · QQ 邮箱：[291973855@qq.com](mailto:291973855@qq.com)

## 赞助支持

本项目长期开放广告赞助与合作，欢迎品牌 / 产品投放，你的支持是持续更新的动力！

有广告赞助意向请通过上方联系方式沟通。

---

## 参与贡献

欢迎通过 Issue 或 Pull Request 参与改进 Atelier Canvas！提交代码前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)，并确保：

1. 不包含任何真实 API Key、Token、Cookie、隐私路径或未授权闭源接口；
2. 保持 `npm run typecheck` 与相关单元测试通过；
3. 若新增第三方代码、图标、字体或提示词源，请同步在 `THIRD_PARTY_NOTICES.md` 与 `README.md` 补充作者与许可声明。

---

## 开源协议

本项目主体原创代码基于 [MIT License](LICENSE) 开源。各内嵌第三方组件、字体、图标与社区素材分别遵循其各自原始许可证（详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)）。
