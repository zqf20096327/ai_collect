<p align="center">
  <img src="assets/logo/studymap-logo-512.png" width="108" alt="StudyMap logo" />
</p>

<h1 align="center">学图 · StudyMap</h1>

<p align="center">
  <strong>把任意学习目标，变成一张会生长的知识地图。</strong><br>
  Windows 桌面 · Android 原生客户端 · 本地单机 / 自托管服务器双模式
</p>

<p align="center">
  <a href="https://060709.xyz/studymap.html">作品集介绍</a> ·
  <a href="https://060709.xyz/studymap.html#promo">宣传片（2 分 05 秒 / 1080p）</a> ·
  <a href="#在线演示">在线演示</a> ·
  <a href="../../releases/latest">下载 v1.0.0</a>
</p>

---

## 在线演示

**在线体验地址：<https://1.92.90.5:18443>**（浏览器直接打开即可；Windows 推荐下载下方的「演示服务器版」安装包，安装后点开始菜单「StudyMap 演示服务器」直达）

- 演示账号：`xulaoliu`
- 演示密码：`studymap2026`
- 演示账号已配置 **Ollama Cloud** 文本模型：默认 `deepseek-v4.1-flash:1214`（支持 thinking / tools / vision，可切换其它 29 个云端模型）。
- 全双工语音导师：实时识别使用通义千问 `qwen3-asr-flash-realtime`，TTS 使用浏览器本地朗读。
- 演示账号为公共体验账号，**请勿上传隐私或重要文件**，数据可能被重置；演示服务器已关闭公开注册，只保留演示账号与作者个人账号。
- 只想自己单机使用：下载 Windows「本地版」安装包，不需要服务器和 Docker，数据保存在 `%LOCALAPPDATA%\StudyMapDesktop`。如需连接自托管服务器，运行 `studymap.exe --remote <服务器地址>`；服务器端不在本发行仓库内，需从源码自行构建。

### 宣传片

<p align="center">
  <a href="https://060709.xyz/studymap.html#promo">
    <img src="assets/promo/cover.jpg" alt="StudyMap 宣传片" width="640" />
  </a>
</p>

- [在线观看宣传片（作品集内嵌播放器，1080p）](https://060709.xyz/studymap.html#promo)
- [直接播放 / 下载 MP4（作品集直链，1080p，约 22MB）](https://060709.xyz/assets/media/studymap/promo.mp4)
- [下载 1080p 原片（MP4，约 40MB，GitHub Releases）](../../releases/download/v1.0.0/StudyMap-Promo-v1.0.0-1080p.mp4)
- [开场画面](assets/promo/opening.jpg)

> GitHub 网页不会内嵌播放仓库中的 MP4 文件，推荐通过上方作品集播放器在线观看；仓库内同时保留 720p 压缩版（`assets/promo/studymap-promo.mp4`，约 4.3MB），1080p 原片作为 Release 附件提供。

---

## 下载（v1.0.0 · Windows 两个安装包 + Android 客户端）

| 版本 | 文件 | 说明 |
| --- | --- | --- |
| **Windows 本地版** | [StudyMap-Setup-v1.0.0-x64.exe](../../releases/download/v1.0.0/StudyMap-Setup-v1.0.0-x64.exe) | 自己用（约 178 MB）：开始菜单只有「StudyMap」，双击即启动本地单机模式，内置后端与数据全部在本机，不需要服务器和 Docker。 |
| **Windows 演示服务器版** | [StudyMap-Demo-Setup-v1.0.0-x64.exe](../../releases/download/v1.0.0/StudyMap-Demo-Setup-v1.0.0-x64.exe) | 看在线演示（约 178 MB）：开始菜单「StudyMap 演示服务器」带 `--remote https://1.92.90.5:18443`，双击直达演示服务器；与本地版独立安装、可同时存在。 |
| **Android** | [StudyMap-Android-v1.0.0-universal.apk](../../releases/download/v1.0.0/StudyMap-Android-v1.0.0-universal.apk) | 通用 APK（约 23 MB，含 arm64-v8a / armeabi-v7a / x86 / x86_64）：纯客户端，连接页填 `https://1.92.90.5:18443` 或扫码连接，登录演示账号体验。 |

> 备用 Android 包：[arm64-v8a 精简版](../../releases/download/v1.0.0/StudyMap-Android-v1.0.0-arm64-v8a.apk) · [全部发行文件](../../releases/latest)

### 首次使用

**Windows 本地版（自己用）**

1. 运行 `StudyMap-Setup-v1.0.0-x64.exe` 完成安装（当前用户目录，无需管理员权限）。
2. 开始菜单打开 **StudyMap** → 本地单机模式：数据保存在 `%LOCALAPPDATA%\StudyMapDesktop`，不需要服务器和 Docker；在「模型连接」里配置自己的 API Key 即可使用。右键图标可固定到「开始」屏幕。
3. 如需连接自己的服务器：运行 `studymap.exe --remote https://你的服务器地址`（自托管服务器需自行从源码构建，本仓库不包含服务器端）。

**Windows 演示服务器版（看演示）**

1. 运行 `StudyMap-Demo-Setup-v1.0.0-x64.exe` 完成安装（与本地版目录独立，可同时安装）。
2. 开始菜单打开 **StudyMap 演示服务器** → 自动连接 `https://1.92.90.5:18443`，用 `xulaoliu / studymap2026` 登录。

**Android**

1. 安装 APK，打开后在连接页填写 `https://1.92.90.5:18443`（或扫描服务端登录页二维码）。
2. 登录演示账号 `xulaoliu / studymap2026`。语音需允许麦克风权限。

---

## 项目简介

学图 StudyMap 是一个 AI 驱动的个人学习工作空间。输入一个真实的学习目标（例如“三个月学完线性代数”或“上手 Next.js”），它会把目标拆成一条可视化知识路线，并把每个节点变成可学习的内容：文档、练习、笔记、交互式卡片与语音对话。

### 核心能力

- **目标 → 知识图谱**：AI 生成带前置依赖的知识节点并渲染为可交互图谱；节点可展开、标记进度、关联资料。
- **可追溯的文档学习**：导入 PDF、EPUB、Markdown、DOCX、PPTX 等资料，阅读原文时对照学习要点，支持来源标注到具体片段。
- **智能学习卡片 / 练习 / 复习**：练习、错题本、复习中心、概念卡片，支持交互式子应用（HTML/JS、Three.js 等离线运行库）。
- **全双工语音导师**：实时语音对话、打断、朗读；桌面 WebView2 与 Android 原生壳均可使用。
- **记忆与反思**：学习过程沉淀为可管理的记忆与阶段反思，反哺下一轮规划。
- **Agent 工作区**：受控 Docker 沙箱内的代码执行、文件读写、文档转换、浏览器任务、Skill 脚本与隔离 stdio MCP。
- **桌面 / 远程双模式**：Windows 安装包默认即本地单机（不带参数运行）；需要连接自托管服务器时使用 `--remote <url>`。Android 作为原生客户端连接同一服务器，双端同一账号数据互通。
- **模型可插拔**：演示与个人账号均已接入 Ollama Cloud（默认 `deepseek-v4.1-flash:1214`）；支持 OpenAI 兼容接口、通义千问等模型服务。

### 技术架构

```
Windows（Flutter + WebView2 外壳） ──┐
                                    ├── HTTPS / WSS ──► StudyMap Server
Android（Kotlin + Compose + WebView）─┘                    ├─ FastAPI + SQLAlchemy + SQLite
                                                           ├─ React 19 + Vite + TypeScript 前端
                                                           ├─ 独立 preview 进程（子应用预览）
                                                           ├─ Pipecat 语音运行时（WSS）
                                                           └─ Docker 沙箱（Agent / 技能 / MCP）
```

- 桌面壳：Flutter 3.50 + WebView2；`--remote <url>` 远程模式跳过内置 Python 直接加载服务器，本地模式内置 CPython + FastAPI。
- Android：原生 Kotlin + Jetpack Compose + WebView + CameraX，原生语音 / 下载 / 通知 / 分享桥接。
- 后端：FastAPI（Python 3.12）、SQLite、多租户 / 工作区 / RBAC、AES 加密 Provider 密钥。
- 前端：React 19、Vite、TypeScript、Tailwind。

---

## 界面预览

| 知识图谱 | 文档学习 |
| --- | --- |
| ![知识图谱](assets/screenshots/desktop-graph.jpg) | ![文档学习](assets/screenshots/desktop-doc.jpg) |

| 学习工作台 | AI 对话 |
| --- | --- |
| ![工作台](assets/screenshots/desktop-home.jpg) | ![AI 对话](assets/screenshots/desktop-chat.jpg) |

| 练习与复习 | 笔记 |
| --- | --- |
| ![练习](assets/screenshots/desktop-practice.jpg) | ![笔记](assets/screenshots/desktop-note.jpg) |

| Android 首页 | Android 笔记 |
| --- | --- |
| ![Android 首页](assets/screenshots/android-home.jpg) | ![Android 笔记](assets/screenshots/android-note.jpg) |

更多截图见 [assets/screenshots](assets/screenshots)。

---

## 作品集与文档

- 作者作品集（StudyMap 专页）：<https://060709.xyz/studymap.html>
- 作品集首页：<https://060709.xyz/>
- 宣传片：在线观看 <https://060709.xyz/studymap.html#promo> · 仓库内 720p 压缩版（4.3MB）· 1080p 原片见 [Releases v1.0.0](../../releases/tag/v1.0.0)

> 本仓库为 **发行与展示仓库**，用于发布安装包、Android APK、宣传片与项目介绍，**不包含源代码**；源代码由作者私有维护。

---

## 版本记录

当前版本：**v1.0.0**（2026-12-18）· 详见 [CHANGELOG.md](CHANGELOG.md)

- 首个正式发行版本（v1 系列起点）
- Windows 安装器：真正的 StudyMap 远程 EXE（双模式，默认本地，支持 `--remote`），品牌化安装界面，单一快捷方式
- Android 客户端：通用 / arm64 双 APK
- 部署在线演示服务器：Ollama Cloud 文本模型 + 通义实时语音识别 + Docker 沙箱 + 独立预览进程
- 演示账号 `xulaoliu` 已预置满数据工作区并配置 Ollama 模型

---

## 许可与致谢

- 代码采用 MIT License，见 [LICENSE](LICENSE)。
- 第三方表情图片等资源许可见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
- 文档与截图仅用于项目介绍；演示服务器不承诺 SLA，请勿存放敏感信息。
