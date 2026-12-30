<div align="center">

# Eden Agent

**为未说完的话，留一处相会的地方。**

![伊芙与莉莉安，EDEN 启动器的浅色和深色主题](docs/assets/eden-themes.jpg)

Eden Agent 是一个桌面智能体。你可以和喜欢的角色聊天、用语音交流，也可以打开项目，让她一起读代码、改文件。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/workspace-dark.jpg">
  <img width="100%" src="docs/assets/workspace-light.jpg" alt="Eden Agent 工作台，左侧是会话列表，中间是夜间观测计划和清单读取记录，右侧是调月莉音的记忆大厅">
</picture>

*Eden Agent 2.1.0 工作台 · 对话和文件读取记录使用演示数据*

[![CI](https://github.com/jiang357357357/EdenAgent/actions/workflows/ci.yml/badge.svg)](https://github.com/jiang357357357/EdenAgent/actions/workflows/ci.yml)
![TypeScript](https://img.shields.io/badge/TypeScript-host-3178c6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-22.23.1-339933?logo=nodedotjs&logoColor=white)

**简体中文** · [English](README.en.md)

[快速开始](#快速开始) · [功能一览](#功能一览) · [项目结构](#项目结构) · [文档中心](文档/README.md)

</div>

<details>
<summary>名字的由来</summary>

> “要用皂荚木作一柜。”<br>
> “我要在那里与你相会。”
>
> ——[《出埃及记》25:10、25:22](https://zh.wikisource.org/zh-hans/聖經_(和合本)/出埃及記#第二十五章)，和合本节选。

Eden Agent 的灵感来自《蔚蓝档案》里的「什亭之匣」。

</details>

## 功能一览

### 今天谁来值日？

你可以给每个角色单独设置档案、声线和模型。想换套衣服，打开「值日生」就能试穿。静态立绘、Spine 和 Live2D 都能移动、缩放和左右翻转。

![值日生页面，左侧选择角色，右侧调整莉莉安的立绘](docs/assets/duty.jpg)

收起聊天窗口后，可以把她留在桌面上当桌宠。点开原子岛就能发消息。配置好语音服务后，还能直接开口和她说话，听她念出回复。

<p align="center"><img width="76%" src="docs/assets/companion.jpg" alt="原子岛快速聊天与莉莉安桌宠并排展示"></p>

### 一起工作

> 这份自检报告每次都得翻到最后才知道哪里没通过。帮我把失败的项目放到最前面。

给这段会话选好工作区，她就可以查找生成报告的代码、修改文件、运行命令。打开生成的 HTML，左边是源码，右边是预览，改完就能看效果。

<details>
<summary>查看工作区截图 · HTML 源码与预览</summary>

![工作区分栏显示一份示例自检报告的 HTML 源码和预览](docs/assets/workspace-editor.png)

</details>

任务多的时候，可以让几个子智能体分头处理。切到别的窗口后，从原子岛也能看进度、停止当前任务。需要她操作电脑时，可以用桌面控制。

### 记忆、日记与备忘录

| 角色记忆 | 我的备忘录 |
| --- | --- |
| ![莉莉安记住了每周录一种声音的约定](docs/assets/memory.jpg) | ![备忘录里的渡口和老街录音计划](docs/assets/memos.jpg) |

比如，让莉莉安记住「每周去城里录一种声音」的约定，再把周末要去的地点写进备忘录。想回头看看那天聊了什么，可以翻日记，也可以打开原来的会话接着聊。配置好调度服务和通知渠道后，还能安排提醒和自醒。

会话和长期记忆保存在本机。使用云端模型或外部服务时，相应请求会发给服务提供方。

### 扩展与共享

你可以安装技能和插件，也可以通过 MCP 接入工具，或用连接器接入其他消息平台。

Eden Agent 可以发现局域网里的共享资料库，配对后就能接收文件。自己发布资料库需要安装 SharedWorkspace 扩展包。

## 项目结构

| 源码 | 职责 |
| --- | --- |
| [EdenAgentFrontend](https://github.com/jiang357357357/EdenAgentFrontend) | React 与 Vite 界面、Electron 窗口和桌面桥接 |
| [EdenAgentServer](https://github.com/jiang357357357/EdenAgentServer) | TypeScript 与 Node.js 宿主、JSON-RPC、工具执行和数据持久化 |
| [共享包](packages) · [工程脚本](Script/Project) | 公共代码、开发启动和构建工具 |

## 快速开始

本仓库提供 Eden Agent 的源码。首图展示的是 EDEN 桌面发行版的启动器主题，启动器和角色原画不随本仓库分发。

从源码运行需要 **Node.js 22.23.1、npm 和 Git**。前后端都依赖本仓库的共享包和脚本，克隆时请带上子模块。

```sh
git clone --recurse-submodules https://github.com/jiang357357357/EdenAgent.git
cd EdenAgent
npm ci
npm --prefix frontend ci
```

首次克隆后，从 `.monconfig.example` 创建本机 `.monconfig`：

<details>
<summary>Windows PowerShell</summary>

```powershell
if (-not (Test-Path .monconfig)) { Copy-Item .monconfig.example .monconfig }
```

</details>

<details>
<summary>Linux / macOS shell</summary>

```sh
test -e .monconfig || cp .monconfig.example .monconfig
```

</details>

启动器的「EDEN」分组列出桌面客户端和核心服务。核心服务默认使用 `40092` 端口，可独立运行或随桌面客户端启动。请登录 EDEN 账号，为角色或导演绑定模型。

```sh
npm run dev
```

开发 Web 默认地址为 `http://127.0.0.1:40091`。登录后新建会话并确认有可用模型。

## 项目文档

- [开发与运行](文档/开发与运行.md)：运行结构、模型与数据、脚本、扩展和执行策略。
- [文档目录](文档/README.md)：设计说明、操作手册与历史参考。
- [实施跟踪](文档/技术/Eden%20Agent%20TS%20迁移实施跟踪.md)：实际验证结果与未完成项。
- [贡献指南](CONTRIBUTING.md) · [版本记录](CHANGELOG.md) · [安全策略](SECURITY.md)。

## 使用与授权

终端、插件、技能、MCP 和连接器当前使用系统账户权限本机执行，OS 沙箱处于暂停状态；工具审批、超时和取消仍然生效。账号分别保存会话数据。本机执行仍受操作系统账户权限约束。

源码依据 [PolyForm Noncommercial 1.0.0](LICENSE) 提供非商业使用，商业使用须取得[单独书面授权](COMMERCIAL-LICENSE.md)。这是一项源代码公开项目，并非 OSI 定义的开源许可。许可历史见 [LICENSING.md](LICENSING.md)。

本项目与《蔚蓝档案》官方无关联。第三方角色，以及 Spine、Live2D、声线、模型等资源不包含在本项目软件授权中；代码仓库不附带角色二进制资源。资源说明见[第三方声明](THIRD-PARTY-NOTICES.md)。
