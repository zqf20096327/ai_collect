<div align="center">

# SeekTitle

### 搜索标题生成器

**让每次创作，都有搜索流。**

从抖音作品与评论中找搜索线索，用 AI 分析需求，再生成带完整话题的标题。

A Windows desktop tool for Douyin keyword research and AI-assisted title creation.

[![Download for Windows](https://img.shields.io/badge/下载_Windows_版-v1.0.1-2563eb?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/WSJ694/SeekTitle/releases/download/v1.0.1/SeekTitle-1.0.1-Windows-x64.zip)
[![Latest Release](https://img.shields.io/github/v/release/WSJ694/SeekTitle?label=最新版本&style=for-the-badge)](https://github.com/WSJ694/SeekTitle/releases/latest)

[下载与安装](#下载与安装) · [功能介绍](#功能介绍) · [界面预览](#界面预览) · [使用指南](docs/使用指南.md) · [常见问题](#常见问题) · [问题反馈](https://github.com/WSJ694/SeekTitle/issues/new/choose)

</div>

![SeekTitle 深色工作台：项目侧栏、多关键词输入、标题生成与研究结果](docs/images/workspace.png)

## 这是什么软件？

**SeekTitle（搜索标题生成器）是一款面向抖音内容创作者的 Windows 桌面工具。** 输入你要创作的主题关键词，它会采集同主题作品、评论需求和搜索相关词，整理有依据的搜索表达，再结合你设置的固定话题与禁用词生成标题，帮助你减少手动找词、整理材料和反复拼标题的工作。

例如输入「圣诞树代码」与「OCS网课助手」，每行一个词，软件会依次独立研究两个主题；你可以查看标题、搜索词库、AI 需求和采集报告，再复制或导出适合实际作品的标题。

本仓库提供 **Windows 成品下载、使用说明与更新记录**。当前没有公开应用源代码；下载软件请使用 Releases 中的 Windows ZIP。

## 下载与安装

| 下载入口 | 说明 |
| --- | --- |
| **[直接下载 Windows 64 位版 ZIP](https://github.com/WSJ694/SeekTitle/releases/download/v1.0.1/SeekTitle-1.0.1-Windows-x64.zip)** | 当前版本 **1.0.1**，文件名 `SeekTitle-1.0.1-Windows-x64.zip` |
| [打开最新版本发布页](https://github.com/WSJ694/SeekTitle/releases/latest) | 查看版本介绍、更新记录与全部附件 |
| [下载 SHA256 校验文件](https://github.com/WSJ694/SeekTitle/releases/download/v1.0.1/SHA256SUMS.txt) | 可选，用于检查下载完整性 |

1. 点击上方的 **直接下载 Windows 64 位版 ZIP**。如果进入发布页，展开底部 **Assets（附件）**，点击 `SeekTitle-1.0.1-Windows-x64.zip`。
2. 等待下载完成，右键 ZIP，选择 **全部解压缩**，解压到你准备存放软件的文件夹。
3. 打开解压后的文件夹，双击 **搜索标题生成器.exe**。保持 `_internal` 文件夹与 EXE 在一起。
4. 进入左下角 **设置 → 连接与偏好**，选择 AI 服务，填写**你自己的 API Key**，并测试连接。
5. 新建或选择项目，设置固定话题，输入关键词，再点击 **一键生成标题**。首次采集需要在软件的专用浏览器窗口登录抖音；后续按需复用登录状态。

> **系统要求：** Windows 10/11 64 位、Microsoft Edge / WebView2、网络连接。无需安装 Python 或 Node.js。AI 服务按所选服务商的规则计费，发布包不含作者密钥。
>
> **下载时认准 Windows ZIP。** 绿色 `Code` 按钮里的 `Download ZIP` 和发布页的 `Source code (zip)` 是仓库文档包，不能运行软件。

[查看带界面说明的完整使用指南 →](docs/使用指南.md)

## 功能介绍

| 功能 | 能做什么 |
| --- | --- |
| 多关键词依次处理 | 每行一个关键词，最多 20 个；按顺序分别采集、分析和生成，避免不同主题混用 |
| 同主题作品筛选 | 在同一关键词下按点赞、分享的相对高低优选候选作品 |
| 搜索线索采集 | 整理同行标题与话题、评论区「大家都在搜」蓝黄词、普通评论需求、搜索联想、相关搜索与逐层扩展 |
| 图文与官方来源 | 识别可见封面/画面文字，尝试读取当前账号有权限访问的官方关键词与趋势等来源；逐项展示实际结果 |
| AI 需求分析 | 从作品和评论材料中分析用户想找什么，扩展与主题相关的搜索表达 |
| 标题与五话题编排 | 每批 1–100 条；固定话题紧挨、原顺序保留，其余话题补足并轮换；话题整组的位置可变 |
| 项目独立设置 | 每个项目单独保存固定话题与禁用词，可随时修改 |
| 字数与时间设置 | 设置标题字符上限与每个词的采集预算；63 秒、90 秒等整数时长都可用，登录等待另计 |
| 复制、导出和复用 | 逐条/批量复制、收藏、历史、TXT / CSV 导出；可复用本轮研究重新生成 |
| AI 服务配置 | 预设 DeepSeek、OpenAI；其他 OpenAI Chat Completions 兼容服务可填写接口地址和模型名称 |
| 深浅色与桌面体验 | 深色/浅色切换、液态玻璃控件、蓝色话题标识；平时在后台采集，需要本人登录或验证时显示窗口 |
| 帮助与更新 | 设置内含使用说明、问题反馈和关于作者；通过 GitHub Releases 检查更新，无需额外更新服务器 |

采集只使用抖音相关来源，不接入其他平台、个人创作者后台搜索统计或视频口播识别。原始读取、AI 扩展与尚未核验的表达分别标识；AI 推测不代表官方搜索量。

## 界面预览

以下是 **1.0.1 Windows 正式程序**在隔离的新用户环境中的实际界面，没有使用作者密钥或个人历史。截图展示操作布局，输入框内容为示例，不代表已取得采集结果。

| 浅色工作台 | 内置使用说明 |
| --- | --- |
| [![SeekTitle 浅色工作台](docs/images/workspace-light.png)](docs/images/workspace-light.png) | [![设置内的使用说明及左侧导航](docs/images/help-light.png)](docs/images/help-light.png) |

点击图片可查看完整大图。顶部主图为深色工作台；深浅色均可在右上角随时切换。

## 第一次生成

1. **设置服务。** 选择 DeepSeek 或 OpenAI，填写自己的 Key。使用其他兼容服务时，同时填写该服务商的 API 地址和模型 ID。
2. **设置项目。** 给项目起名，填写固定话题；需要时添加项目禁用词。固定话题会连续保留原顺序。
3. **输入主题。** 搜索框每行一个关键词，例如 `圣诞树代码`。按需设置生成数量、字数上限与挖词时间。
4. **点击生成。** 软件依次完成采集、需求分析与标题编排。遇到抖音登录或验证码时，由本人完成，识别成功后继续。
5. **核对并导出。** 在「标题结果」复制或导出；在「搜索词库」「AI 需求」「采集报告」查看来源依据与缺口。请结合作品实际内容核对标题。

## 常见问题

**在哪里下载？为什么下载后没有 EXE？** 直接使用上方 Windows 下载按钮。误下 `Source code` 或 `Code → Download ZIP` 时，请回到 [Releases](https://github.com/WSJ694/SeekTitle/releases/latest)，下载 Assets 内的 Windows ZIP。

**需要作者提供 Key 吗？** 每位用户填写自己的 Key。发布包不包含作者的 API 设置、抖音 Cookie、登录资料或项目历史。Key 在当前 Windows 账户下加密保存。

**为什么有的来源没有结果？** 页面内容、登录权限、平台验证与关键词收录情况会影响结果。软件显示本轮真实状态，不把空结果算成采到内容。某个来源有功能入口，不代表每个词都能读到对应数据。

**设置 63 秒后，为什么整个任务超过 63 秒？** 挖词时间是每个关键词的采集预算。本人登录/验证等待与后续 AI 分析、生成单独计时；多关键词依次执行。

**如何更新？** 关闭软件，下载并完整解压新版。项目、历史和加密设置保存在 `%LOCALAPPDATA%\SoutiDesktop`。**从 1.0.0 升级的用户请手动下载一次 1.0.1**，本版已将内置更新地址切换到 SeekTitle；之后继续通过新仓库检查更新。

**旧仓库地址还能用吗？** GitHub 会将原 `WSJ694/search-title-generator` 项目地址重定向到此仓库。分享时建议使用 **https://github.com/WSJ694/SeekTitle**。搜索可输入 `SeekTitle user:WSJ694`，若改名尚未同步到搜索，直接链接即可访问。

## 问题反馈与支持

- [提交 Bug 或功能建议](https://github.com/WSJ694/SeekTitle/issues/new/choose)
- 邮箱：**262457917@qq.com**，软件内也可进入 **设置 → 问题反馈**。
- 反馈请附软件版本、操作步骤、预期和实际结果，以及遮住个人信息的截图。请勿附上 Key、Cookie 或整个本地数据目录。
- 感谢你的使用与支持。关于作者和自愿支持方式在 **设置 → 关于作者**，使用和反馈同样受到欢迎。

[更新记录](CHANGELOG.md) · [本版发布说明](RELEASE_NOTES.md) · [测试范围与结果](TEST_REPORT.md)

第三方组件的版权与许可证随软件包提供，见包内「第三方组件许可」。
