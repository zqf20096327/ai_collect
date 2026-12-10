<div align="center">

<img src="assets/images/luemi_logo.png" width="108" height="108" alt="luemi 映微 Logo" style="border-radius: 22px;" />

# luemi · 映微

**一字入微，声影成卷 — 全平台原生 AI 动态漫剧创作工作台**

[![Flutter](https://img.shields.io/badge/Flutter-3.29+-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Platforms](https://img.shields.io/badge/Platforms-macOS%20%7C%20Linux%20%7C%20Windows%20%7C%20iOS%20%7C%20Android-F59E0B)](#全平台原生支持)
[![OpenAI Compatible](https://img.shields.io/badge/API-OpenAI%20Compatible-10B981)](#全量-openai-兼容模型配置)
[![Docs](https://img.shields.io/badge/Docs-Online%20Guide-D97706)](https://agions.github.io/luemi/)

</div>

---

## ✨ 产品简介

**luemi（映微）** 是一款专为小说漫剧与短剧创作者打造的全平台原生桌面/移动创作工作台。项目摒弃传统的单页堆砌表单与 mock 示例数据，采用 **三层解耦工作流** 与 **纯中文剧组顺序交接流水线**，让创作者从一句故事灵感出发，与「总编剧」多轮对话打磨并定稿剧本，再由「美术指导 → 分镜导演 → 质检监制 → 声画后期」按序协同接管，直至输出 4K 动态漫剧成片与剪映专业版草稿。

---

## 📸 界面预览

### 1. 首页创作指挥台（暗房影院 / 暖白浅色双主题）
> 选定画风预设、目标画幅与计划集数后，由「总编剧」先生成分集剧本并与您多轮对话修改，确认定稿后再交付下游剧组生产。

![首页暗房模式](docs/public/screenshots/01_home_dark.png)

![首页浅色模式](docs/public/screenshots/02_home_light.png)

### 2. 项目管理中心与独立剧集内容管理
> 剧集内容管理与单集生产编辑台彻底解耦：点击上方任意工程卡片即可原地切换工程，下方实时联动展示该工程的完整剧集目录（`EP 01`、`EP 02`…），支持独立新增剧集与一键进入单集生产。

![项目管理与剧集内容管理](docs/public/screenshots/03_projects_episodes.png)

### 3. 单集生产编辑台（剧组顺序流水线 + 分镜画布 + 双轨时间轴 + 检查器）
> 顶部内嵌纯中文剧组顺序流水线（`美术指导 ──▶ 分镜导演 ──▶ 声画后期`），上一岗位完成后自动交接下一岗位；支持人工复核断点、角色锚点过滤、单镜重绘与底部双轨时间轴直接点击编辑对白字幕。

![单集生产编辑台](docs/public/screenshots/04_storyboard_studio.png)

### 4. 全量 OpenAI 兼容模型与工作区配置
> 零默认模型预设，完全由用户自主配置文字、图像、视频、语音（含小米 MiMo TTS）及自定义兼容模型的 `Model ID`、`Base URL` 与 `API Key`，并支持接口连通性校验与本地 ComfyUI 节点接入。

![OpenAI 兼容模型设置](docs/public/screenshots/05_model_settings.png)

---

## 🏗️ 核心架构亮点

```text
① 首页 · 立项与剧本共创定稿室（对话循环态）
   选择画风/画幅/集数/灵感 ──▶ 总编剧生成分集剧本 ◀──▶ 多轮对话反复打磨 ──▶ 确认剧本定稿 (Checkpoint)
                                                                                    │
② 项目管理中心 · 独立剧集与资产库（管理态）                                          ▼
   多集目录管理 (EP 01 / EP 02 / +新增剧集)  +  跨集全局角色与场景资产库 ──▶ 选中单集进入生产编辑台
                                                                                    │
③ 单集生产编辑台 · 严格顺序交接（顺序状态机）                                        ▼
   01 美术指导（资产确认） ──▶ 02 分镜导演（分镜画布） ──▶ 03 质检监制（一致性复核） ──▶ 04 声画后期（成片压制）
```

- **零 Mock 纯净工作区**：启动即纯净工作区，不预置示例工程、假角色、假场景与假音色；AI 生成均直接调用已配置的 OpenAI 兼容接口。
- **全平台原生体验**：基于 Flutter 原生渲染（Impeller / Skia），针对 macOS 深度适配 `unifiedCompact` 融合标题栏、原生中文系统菜单栏与 Apple `h264_videotoolbox` 硬件加速。
- **统一 5 级视觉排版体系**：全站收敛至 `22 / 16 / 14 / 12 / 11px` 规范字号，暗色/浅色双主题全覆盖，桌面三栏 / 平板双栏 / 移动底部导航无缝自适应。

---

## 🚀 快速开始

### 运行应用
```bash
# 安装 Flutter 依赖
flutter pub get

# 运行 macOS 原生桌面端
flutter run -d macos

# 运行 Linux / Windows / iOS / Android
flutter run -d linux
flutter run -d windows
```

### 运行测试与静态分析
```bash
flutter analyze
flutter test
```

---

## 📖 在线文档站点

项目内置基于 **VitePress** 的完整在线文档站点（位于 [`docs/`](docs/)），包含快速开始、三层解耦工作流详解、OpenAI 兼容模型配置、多端原生构建指南及架构演进文档：

```bash
cd docs
npm install
npm run docs:dev      # 启动本地文档预览
npm run docs:build    # 构建静态站点用于部署（GitHub Pages / Vercel / Cloudflare Pages）
```

---

## 🖥️ 全平台原生支持

| 平台 | 构建命令 | 说明 |
| :--- | :--- | :--- |
| **macOS** | `flutter build macos --release` | Apple Silicon / Intel，融合标题栏 + VideoToolbox 硬件加速 |
| **Linux** | `flutter build linux --release` | 原生 GTK3 桌面端 |
| **Windows** | `flutter build windows --release` | 原生 Win32 桌面端 |
| **iOS** | `flutter build ios --release` | 移动端自适应底部导航布局 |
| **Android** | `flutter build apk --release` | 全尺寸 mipmap 图标与自适应布局 |

---

## 📬 联系与版权

- **Copyright © 2026 Agions. All rights reserved.**
- **联系邮箱**：[agions.qq@gmail.com](mailto:agions.qq@gmail.com)
