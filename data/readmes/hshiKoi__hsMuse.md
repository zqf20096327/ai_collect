<!-- ==================== 置顶：内测微信群 START（不需要时整段删除即可） ==================== -->
<div align="center">
  <table>
    <tr>
      <td align="center" width="140">
        <img src="screenshots/wechat_beta_qr.png" alt="hsMuse 内测微信群" width="120" />
      </td>
      <td align="left" width="460">
        <strong>💬 加入 hsMuse 内测交流群（微信）</strong><br /><br />
        • 抢先体验最新内测版本与新功能预告<br />
        • Bug 优先反馈、模型配置答疑与提示词/词库分享<br />
        • 微信扫码直接入群（若二维码过期，可添加微信号 <code>hshi2026</code> 备注 <code>hsMuse</code> 拉群）
      </td>
    </tr>
  </table>
</div>
<!-- ==================== 置顶：内测微信群 END ==================== -->

<div align="center">

<h1>
  <a href="hoshi/" title="Meet Hoshi (Star) — Mascot of HshiKoi"><img src="hoshi/Hoshi05.png" alt="Hoshi" height="54" align="absmiddle" /></a>&nbsp;hsMuse
</h1>

**本地模块化 AI 绘画提示词工作室 & 离线识图与训练集批量打标工作台**  
**Local Visual Prompt Studio & Offline Dataset Captioning Workbench**

[![Release](https://img.shields.io/github/v/release/hshiKoi/hsMuse?style=for-the-badge&label=Release&color=0DA5E8)](https://github.com/hshiKoi/hsMuse/releases/latest)
[![HuggingFace Models](https://img.shields.io/badge/HuggingFace-hsMuse--models-F59E0B?style=for-the-badge&logo=huggingface&logoColor=white)](https://huggingface.co/hshiKoi/hsMuse-models)
[![Platform](https://img.shields.io/badge/Platform-Windows%20x64-1E4E8C?style=for-the-badge)](#)
[![Languages](https://img.shields.io/badge/UI-简%20|%20繁%20|%20EN%20|%20日本語%20|%20한국어-10B981?style=for-the-badge)](#)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-64748B?style=for-the-badge)](TERMS.md)

[简体中文](#-简体中文) • [English](#-english) • [📥 下载最新版 / Download](https://github.com/hshiKoi/hsMuse/releases/latest) • [🤗 视觉模型库 / Models](https://huggingface.co/hshiKoi/hsMuse-models) • [📋 更新日志 / Changelog](CHANGELOG.md) • [⚖️ 使用条款 / Terms](TERMS.md)

</div>

> [!IMPORTANT]
> **最新版本 V2.4 已发布（双源联网直采 · 定向角色解析 · 双语权重编排 · 饰品剥离）：** 本次 **V2.4** 正式上线 **Danbooru / Civitai 双源联网直采**（支持 80+ 底模生态筛选、内存蓄水池 `0ms` 连采与 **1500 条跨会话持久化去重**），新增 **批量定向角色智能直采**（绕过匿名 2 标签上限，支持中/英文角色名与一键填入当前角色）、**权重编排按需双语释义胶囊**、**清洗台精准饰品配饰剥离**，以及 **首次启动系统语言自适应、五种语言离线 HTML 指南与 Windows 失效代理（10061）自动容错**。欢迎通过 [GitHub Issues](https://github.com/hshiKoi/hsMuse/issues) 随时反馈。
>
> **下载建议：** 优先下载安装向导版 **`hsMuse_*_Setup.exe`**（`--onedir` 低误报目录架构，冷启动更快，覆盖升级与卸载永久保留 6 大用户目录及外置模型）；`hsMuse_*.exe` 仅作绿色便携备用。主程序保持**零内置模型轻量化**，所有功能完整开放。
>
> **首次安装提示：** 因个人独立开发暂未购买商业代码签名证书，Windows 首次运行若弹出「Windows 已保护你的电脑」蓝窗，点击 **「更多信息」→「仍要运行」** 即可（安装包纯净无捆绑，可查阅 [VirusTotal 安全检测报告](在此粘贴Setup.exe的VirusTotal链接)）。
>
> ---
>
> **Latest Release V2.4 (Dual-Source Live Fetch, Targeted Characters, Bilingual Board & Accessory Filter):** **V2.4** adds **Danbooru / Civitai Dual-Source Live Fetch** (80+ base model ecosystems, `0ms` memory buffer & **1,500-item persistent deduplication**), **Targeted Character Batch Fetching** (auto-resolving canonical tags and bypassing Danbooru's 2-tag limit), **On-Demand Bilingual Weight Board**, **Cleaner Accessory Stripper**, **OS Language Auto-Detection with fully localized 5-language offline HTML guides**, and **automatic stale-proxy (`WinError 10061`) recovery**. Download **`hsMuse_*_Setup.exe`** first for faster startup, fewer antivirus false positives, and 100% preservation of local data & models on upgrade (`hsMuse_*.exe` is for portable single-file use only).
>
> **First-Run Note:** As an unsigned indie release without a commercial code-signing certificate, Windows SmartScreen may show *"Windows protected your PC"* on first launch—simply click **"More info" → "Run anyway"** (view the [VirusTotal Scan Report](在此粘贴Setup.exe的VirusTotal链接)).

<a id="preview"></a>

## 🖼️ 界面预览 / Interface Preview

<p align="center">
  <sub>4 套常驻皮肤 0ms 瞬切 · 支持 12 套随机灵感配色与自定义主题色（点击图片可查看大图）<br/>4 Built-in Skins with Instant Switching · 12 Random Palettes & Custom Theme Colors (Click to zoom)</sub>
</p>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/theme_01_night.png" width="100%" alt="暗夜 Night" />
      <br />
      <sub><b>暗夜 · Night</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/theme_02_pure.png" width="100%" alt="留白 Pure" />
      <br />
      <sub><b>留白 · Pure</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/theme_03_sakura.png" width="100%" alt="落樱 Sakura" />
      <br />
      <sub><b>落樱 · Sakura</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/theme_04_cobalt.png" width="100%" alt="沧澜 Cobalt" />
      <br />
      <sub><b>沧澜 · Cobalt</b></sub>
    </td>
  </tr>
</table>

---

## 🇨🇳 简体中文

### 简介
**hsMuse** 是一款面向 AI 绘画创作者与模型训练师的本地模块化工作台，全面适配主流标签系与自然语言绘画工作流及 LoRA / 微调模型训练。采用 **「一核双端」** 架构，桌面客户端与本地浏览器网页版共享同一套实时界面与数据，支持严格唯一窗口互斥、首次启动按操作系统自动适配五种语言，并针对 **1K / 2K / 4K / 8K** 全分辨率提供护眼弹性排版。

### 核心主打功能
- **🌐 双源联网直采 · 批量定向角色 · 跨会话防重记忆（V2.4 新增）**
  - **Danbooru / Civitai 双源引擎**：设置内自由切换默认采集源——默认 `Danbooru` 多源竞速（带首选优先窗口），或切至 `Civitai` 按 80+ 热门底模生态拉取高赞实战提示词（支持可选硬件加密令牌与内存蓄水池 `0ms` 连采）；双源自动跨源容灾兜底，并内置 Windows 失效代理（`10061`）自动绕过直连重试。
  - **批量定向角色智能解析**：批量弹窗选择联网直采时按需展开定向条，支持临时切源、直接输入中/英文角色名或场景词（如 `Makima` / `Naruto` / `kimono`）及一键 **「填入当前角色」**，自动双轨解析规范词条并绕过匿名 2 标签上限。
  - **1500 条持久去重 & 自动净词**：跨单次、跨批量与跨重启共享去重指纹并自动翻页寻新；自动剥离 `<lora:...>`、拦截 ComfyUI 节点 JSON 碎片与纯画质废词，高审美词条自动沉淀进可进化的「灵感潮汐」记忆库。
- **🎯 双核离线识图反推（零内置模型轻量化架构）**
  - **0ms 全链路原图元数据秒读**：拖入、点选或 `Ctrl+V` 粘贴 PNG / WebP / JPEG 图片，0ms 秒读 SD WebUI / ComfyUI / NovelAI 内嵌正负面提示词与采样参数，深度兼容复杂连线拼接节点、WebP EXIF 偏移解析与工作流兜底读取。
  - **本地 ONNX 标签词条反推**：外置 `models/tagger/`，自动嗅探 GPU 加速并零显存回退 CPU；提供 4 档评级分布、可单击剔除/恢复的条形置信度排行、一键提取为角色档案、送入清洗台及 2~5 张参考图提炼共性画风并直通配方保存。
  - **可选自然语言视觉大模型（本地 GGUF / 视觉 API）**：主程序保持轻盈不捆绑大模型权重；可选在软件内通过官方 **[HuggingFace 模型库](https://huggingface.co/hshiKoi/hsMuse-models)**（支持官方源与国内 HF-Mirror 断点续传及完整度校验）或 **[国内夸克网盘](https://pan.quark.cn/s/c141e7abfce0)** 获取 `models/vlm/` 扩展包（建议 6.5~8GB 空闲显存），无独显亦可直连本地推理服务或云端视觉 API。支持 **4 种描写风格 + 5 档输出篇幅 + 固定前后缀 + 标签锚点联合反推**，点击 **「释放显存」** 瞬间 100% 清空显存。
- **🗂️ AI 模型训练集批量打标 & 数据体检工作台**
  - 支持递归扫描子目录、独立输出路径、4 种冲突模式（断点续跑跳过 / 覆盖 / 追加 / 前置）、触发词前置、角色 LoRA 外貌剥离、颜文字豁免下划线转换、括号转义、批量参数自动记忆、单图异常自动重试及 **「完成后释放显存」**。
  - 同步支持 **标准标签序列 `.txt`** 与 **英文自然语言 `.txt`** 双轨落盘，广泛适配各类标签系与自然语言大模型训练。
  - 内置 **全库词频体检**（点击 `🔍` 反查对应图片、一键筛未标、`Shift` 多选子集改标）、**图文逐张微调（`Ctrl+S` + 一键双语翻译核对）**，以及零体积 **数据体检三件套**（坏图/低分辨率/透明通道体检、透明底一键铺白/浅灰底、两阶段安全原子配对重命名与异常自动回滚）。
- **🧬 可进化模块化知识库 · 双轨角色 · 权重编排双语释义**
  - **10 格模块化 JSON 记忆库**：自由编辑、排序、AI 一键导入无限个专属美学词库；配合四大世界观隔离锁 + 室内外空间锁 + 6 套纯净美学基调 + 3 种输出语法方言（`标准标签` / `NovelAI` / `自然语言`）。
  - **词条文本 ↔ 权重编排（V2.4 新增双语释义）**：随时切入权重编排拖拽排序、滚轮调权（`0.5~1.8`）、单击暂禁，或点亮 **「双语释义」** 展开极简双行译文胶囊精准删词。
  - **双轨角色与画风配方**：支持用户 **自定义新建分类**、关闭「穿搭服饰」锁定原版官服，以及画风配方原地编辑/新建与一键叠加。
- **✨ 外科手术级清洗台 · 流式无损音乐 · 云同步与五种语言**
  - **200 行批量清洗 & 饰品剥离（V2.4 新增）**：一键剥离 `<lora:...>`、权重括号、画质废词、人物外貌、基础服装及 **饰品配饰（头饰/耳饰/项链/腰链/手镯/眼镜等，严格保护角色本体特征）**，支持尺度转换与 SD / NovelAI 语法互转。
  - **HTML5 原生流式背景音乐**：零后台线程、无体积限制，通吃 `.mp3 / .wav / .flac / .m4a / .aac / .ogg / .opus`，支持四态切换（`🔁/🔀/🔂/🔇`）、长按 0.5 秒切歌与双端防重音。
  - **极简画廊交互与数据中心**：4 套常驻皮肤 0ms 瞬切 + 12 套灵感配色 + 自定义主题色；独立 4 引擎翻译弹窗（Youdao / MyMemory / Google / 自定义 AI）；对称双栏 **云同步与数据中心**（GitHub Private Gist 加密漫游 + 本地离线备份）与首次启动自适应 **五种语言**（含同语系离线 HTML 指南）。

### 快速开始与快捷键
1. 前往 [**Releases 页面**](https://github.com/hshiKoi/hsMuse/releases/latest) 下载最新版安装向导（`hsMuse_*_Setup.exe`）双击安装（免管理员权限，支持自由选盘，覆盖升级 100% 保留个人数据与 `models/`）。
2. 如需离线识图反推：在软件内打开 **「识图反推」** → **「模型扩展包」** 或 **「视觉大模型配置」** 一键下载，或前往 **[HuggingFace 模型库](https://huggingface.co/hshiKoi/hsMuse-models)** / **[国内夸克网盘](https://pan.quark.cn/s/c141e7abfce0)** 获取模型包放入对应 `models/` 目录即可。
3. 常用快捷键：`F5` 抽卡 ｜ `Ctrl + Z` 智能回退 ｜ `Ctrl + D` 收藏 Tag ｜ `Ctrl + M` 切换音乐 ｜ `Alt + 1~4` 极速切页 ｜ `Ctrl + V` 贴图识图 ｜ `Ctrl + S` 保存训练标注；双击空白区或右键托盘一键恢复默认窗口尺寸。
4. 想用 AI 扩展自定义词库或角色？请查看 [`templates/`](templates/) 目录中的范例与指令。

### 支持与交流
- **HuggingFace 模型仓库**：[huggingface.co/hshiKoi/hsMuse-models](https://huggingface.co/hshiKoi/hsMuse-models)
- **Patreon**：[patreon.com/c/hshiKoi](https://www.patreon.com/c/hshiKoi)
- **Ko-fi**：[ko-fi.com/hshikoi](https://ko-fi.com/hshikoi)
- **Civitai**：[civitai.red/user/HshiKoi](https://civitai.red/user/HshiKoi)
- **社群交流**：QQ 群 `978336169` ｜ 微信群 `hshi2026` ｜ 公众号 `画不出明天`
- **问题反馈**：欢迎直接提交 [GitHub Issues](https://github.com/hshiKoi/hsMuse/issues)

---

## 🌐 English

### Overview
**hsMuse** is a local modular visual prompt studio and offline dataset captioning workbench designed for AI artists and LoRA / fine-tuning model trainers. Built on a unified **Desktop + Local WebUI** architecture with strict single-window exclusivity, OS-aware 5-language auto-detection, and responsive eye-care typography for **1K / 2K / 4K / 8K** displays, it unifies evolvable prompt engineering with professional offline image tagging and dataset management.

### Flagship Features
- **🌐 Dual-Source Live Fetch, Targeted Characters & Persistent Deduplication (New in V2.4)**
  - **Danbooru / Civitai Dual Engine**: Switch defaults in Setup between `Danbooru` (multi-source race with priority window) and `Civitai` (filterable across 80+ base model ecosystems, optional hardware-encrypted API token, and a `0ms` memory buffer) with automatic cross-source failover and automatic recovery from stale Windows proxy ports (`WinError 10061`).
  - **Targeted Character Batch Fetching**: Batch Live Fetch reveals an on-demand target bar—switch source on the fly, type any character or concept (`Makima`, `Naruto`, `kimono`), or click **Use Current Char**; dual-track resolution maps aliases to canonical tags and bypasses Danbooru's 2-tag anonymous limit.
  - **1,500-Item Deduplication & Quality Gate**: Remembers fetched prompts across single rolls, batches, and restarts, automatically strips `<lora:...>` tags and ComfyUI JSON junk, and distills curated tags into your evolving inspiration memory bank.
- **🎯 Dual-Core Offline Image Tagger (Zero-Bloat External Architecture)**
  - **0ms Full-Chain Metadata Reader**: Drag, select, or `Ctrl+V` PNG / WebP / JPEG images to read embedded SD WebUI / ComfyUI / NovelAI parameters in 0ms—including complex linked string-join node graphs, WebP EXIF decoding, and workflow fallbacks.
  - **Local ONNX Tag Extraction**: External `models/tagger/` models with automatic GPU acceleration and zero-VRAM CPU fallback. Features 4-tier rating distribution, clickable confidence ranking bars, one-click Character Profile extraction, and multi-image Style Recipe distillation with direct save.
  - **Optional Vision LLM Captioning (Local GGUF / Vision API)**: Keep the installer lightweight—optionally download external GGUF packs directly in-app from **[HuggingFace (`hshiKoi/hsMuse-models`)](https://huggingface.co/hshiKoi/hsMuse-models)** with resumable integrity-checked downloads (~6.5–8 GB available VRAM recommended), or connect any OpenAI-compatible Vision API with zero local VRAM. Supports **4 styles, 5 length presets, hard prefix/suffix wrapping, tag-anchor guidance**, and instant 100% VRAM release via **Free VRAM**.
- **🗂️ Dataset Batch Captioning & Audit Studio**
  - Recursive folder scanning, custom output directory, 4 conflict modes (Ignore/Resume, Overwrite, Append, Prepend), trigger words, character-LoRA appearance stripping, kaomoji-safe underscore replacement, bracket escaping, persistent preferences, automatic per-image retry, and **Auto-Free VRAM** after completion.
  - Dual-format `.txt` export (**Standard Tags** or **Natural Language**) compatible with both tag-based and natural-language image models.
  - Includes **Dataset Tag Frequency Audit** (`🔍` filter images by tag, filter untagged, `Shift` multi-select subset editing), **Side-by-Side Image Review (`Ctrl+S` + instant bilingual translation)**, and a zero-dependency **Dataset Toolkit** (corrupt/low-res/alpha inspection, one-click transparent PNG flattening, and 2-phase atomic pair renaming with rollback protection).
- **🧬 Evolvable Modular KBs, Dual-Track Characters & Bilingual Weight Board**
  - **10-Slot Modular JSON Knowledge Bases**: Edit, reorder, share, or AI-import unlimited custom aesthetic packs backed by 4-Era Worldview Isolation, Space Locks, 6 Pure Aesthetic Tones, and 3 Universal Syntax Dialects (`Standard Tags` / `NovelAI` / `Natural Language`).
  - **Tag Editor ↔ Weight Board (Bilingual Gloss in V2.4)**: Drag-sort tags, scroll-wheel weigh (`0.5–1.8`), single-click mute, or toggle **Bilingual** (non-English UI) for cached two-line gloss chips.
  - **Dual-Track Characters & Style Recipes**: Create custom character categories, lock canonical outfits when Outfit is toggled off, and edit/create Style Recipes in place.
- **✨ Surgical Prompt Cleaner, Lossless Streaming Audio & Data Center**
  - **200-Line Batch Cleaner & Accessory Stripper (New in V2.4)**: One-click removal of `<lora:...>`, weights, quality filler, character traits, base outfits, and **wearable accessories** (headwear, earrings, chokers, waist chains, bracelets, glasses) while protecting core character features; includes instant SD / NovelAI syntax conversion.
  - **Native HTML5 Streaming BGM Engine**: Zero background threads and no file size limit; streams `.mp3 / .wav / .flac / .m4a / .aac / .ogg / .opus` with 4-state cycling (`🔁/🔀/🔂/🔇`), hold-0.5s skip, and dual-client anti-overlap.
  - 4 resident themes with 0ms optimistic switching + 12 inspiration palettes + custom accent color, dedicated 4-engine translation popup (Youdao / MyMemory / Google / Custom AI), Private GitHub Gist sync + local backup Data Center, and OS-aware 5-language localization with localized offline HTML user guides.

### Quick Start & Shortcuts
1. Download `hsMuse_*_Setup.exe` from the [**Releases Page**](https://github.com/hshiKoi/hsMuse/releases/latest) (no admin rights required; upgrades preserve all personal data and `models/`).
2. Download optional local ONNX taggers or the Vision LLM GGUF pack in-app, or visit **[huggingface.co/hshiKoi/hsMuse-models](https://huggingface.co/hshiKoi/hsMuse-models)**.
3. Shortcuts: `F5` Roll ｜ `Ctrl + Z` Smart Undo ｜ `Ctrl + D` Save Tag ｜ `Ctrl + M` Toggle Music ｜ `Alt + 1–4` Switch Tabs ｜ `Ctrl + V` Paste Image ｜ `Ctrl + S` Save Dataset Caption; double-click blank area or use tray menu to reset window size.
4. Check [`templates/`](templates/) for sample JSON packs and AI builder prompts.

### Links & Support
- **HuggingFace Models**: [huggingface.co/hshiKoi/hsMuse-models](https://huggingface.co/hshiKoi/hsMuse-models)
- **Patreon**: [patreon.com/c/hshiKoi](https://www.patreon.com/c/hshiKoi)
- **Ko-fi**: [ko-fi.com/hshikoi](https://ko-fi.com/hshikoi)
- **Civitai**: [civitai.red/user/HshiKoi](https://civitai.red/user/HshiKoi)
- **Feedback**: [GitHub Issues](https://github.com/hshiKoi/hsMuse/issues)

<!-- ==================== 底部：特别鸣谢名单（收到博主头像与链接后，删掉本行和最末行注释符即可启用）
---

<div align="center">
  <h2>🙏 特别鸣谢 / Special Thanks</h2>
  <p>感谢以下创作者与 AI 博主对 <strong>hsMuse</strong> 的试用、反馈与分享支持（排名不分先后）</p>

  <table>
    <tr>
      <td align="center" width="150">
        <a href="https://对方主页链接1" target="_blank" rel="noopener noreferrer">
          <img src="credits/博主A.png" width="72" height="72" alt="博主A" /><br />
          <sub><b>博主A</b></sub>
        </a>
      </td>
    </tr>
  </table>
</div>
==================== 底部：特别鸣谢名单 END ==================== -->

---

<div align="center">
Copyright © 2026 HshiKoi. All rights reserved.
</div>
