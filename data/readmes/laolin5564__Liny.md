<h1 align="center">Liny</h1>

<p align="center">
  <strong>让几个 AI 一起改代码，也可以让它们各交一版。</strong><br>
  Liny 是开源的多模型编程客户端。接入 Claude Code、Codex 或本地模型，在电脑上看差异，在手机上接着审。
</p>

<p align="center">
  <a href="#下载安装"><img src="docs/showcase/download.svg" width="139" alt="下载 Liny"></a>&nbsp;
  <a href="#不填密钥试一遍"><img src="docs/showcase/try.svg" width="139" alt="本地试玩，无需密钥"></a>
</p>

<p align="center">
  <a href="README.en.md">English</a> · <a href="#接入模型">接入模型</a> · <a href="#方案竞赛">方案竞赛</a> · <a href="#用手机接着写">手机配对</a> · <a href="#从源码运行">源码构建</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/showcase/workbench-dark.webp">
  <img src="docs/showcase/workbench.webp" width="100%" alt="星图笔记的 Mac 工作区。左侧切换项目，中间的 ChatGPT 已收到 Claude 和 DeepSeek 两份改动，右侧等待审阅三个文件。">
</picture>

**[v2.2.2][release]** · [macOS][mac] · [Windows / Linux](#下载安装) · [Android][apk] · [iPhone](#下载安装) · [MIT](LICENSE)

三种桌面版都能独立运行。**Mac 版**还能让多个模型从同一份代码出发，跑同一条测试，再由你挑选要合并的版本。截图使用「星图笔记」演示数据。

## 下载安装

先装桌面版。常见的 Intel 和 AMD 电脑选 x64，ARM 电脑选 ARM64。手机连接运行中的电脑，局域网里无需 NAS 或域名。

| 平台 | 下载 2.2.2 | 安装说明 |
| --- | --- | --- |
| **macOS** | [Apple Silicon][mac] | macOS 14+，自签名，未公证。[首次打开和旧版升级](docs/Portable-2.1.md#从旧版升级) |
| **Windows** | [x64][win-x] · [ARM64][win-a] | 未签名。免安装版下载 [x64][zip-x] 或 [ARM64][zip-a]，整包解压 |
| **Ubuntu / Debian** | [amd64][deb-x] · [arm64][deb-a] | deb 包。[用 apt 安装](Desktop/README.md#选择安装包) |
| **其他 Linux** | [x64][linux-x] · [ARM64][linux-a] | tar.gz 包，需 glibc 和图形运行库。[启动说明](Desktop/README.md#选择安装包) |
| **Android** | [APK][apk] | 8.0+，测试签名。[安装与配对](Android/README.md) |
| **iPhone** | [未签名 IPA][ipa] | iOS 17+，需要自行签名。也可用 [Xcode 部署](iOS/README.md) |

**以后怎么更新**　Mac 版从 2.2.2 起可以在应用内更新，更早的版本先手动装一次。Windows 和 Linux 版会提醒有新版，点一下打开下载页。桌面版每 6 小时向 GitHub 查询一次新版本，不发送项目和账号信息，可以在设置里关掉。

[发布说明][release] · [SHA-256][sums] · [源码包][src] · [平台对照](#平台对照) · [使用指南](docs/Guide.md)

## 不填密钥试一遍

**只用浏览器就能试。** [下载离线图文导览][guide]（[独立校验值](docs/Verification-2.1.md#离线图文导览)，4.8 MiB），解压后双击 `Liny.html`，点右上角「星图练习」。打开第三条再返回，切到方案 A 和 B，看看原笔记被删除时会发生什么。页面内的体验不需要安装 Liny 或 Node.js。

**想试一次真实的文件修改？** 下面是 Ubuntu 上的操作实录。切换模型，把 `Hello` 改成 `你好，世界！`，检查差异后合并，再撤回。

<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="docs/showcase/preview-dark.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/showcase/preview.png">
  <source media="(prefers-color-scheme: dark)" srcset="docs/showcase/walkthrough-dark.webp">
  <img src="docs/showcase/walkthrough.webp" width="100%" alt="在 Ubuntu 的 Liny 中，先问项目里有什么，换模型编辑 hello.txt，查看差异，合并后撤回。">
</picture>

<p align="center"><sub>Ubuntu 实录 · 回复由本地脚本提供，文件操作由 Liny 执行 · <a href="docs/showcase/preview.png">对话</a> · <a href="docs/showcase/diff.png">差异</a></sub></p>

<details>
<summary><strong>跟着实录做一遍 · 桌面版 + Node.js 22.14+</strong></summary>

准备好桌面版和 Node.js 22.14+，下载[演示包][demo]并解压。在包含 `examples` 的目录运行下面这条命令，不用安装依赖。

```sh
node examples/demo.mjs
```

按原样发送下面两句中文，包括标点。

1. 打开 Mac 的「模型与智能体」或 Windows / Linux 的「模型与设置」，点「添加模型 API → 自定义模型 API」。提供商 ID 填 `demo`，名称填 `本地演示`。协议选 **OpenAI Chat Completions**，地址填 `http://127.0.0.1:19981/v1`，密钥留空。开启项目工具，获取并选中两个模型，点「创建并启用」。
2. 打开 **`examples/hello` 文件夹**。选 `demo-chat` 和「问答」，发送 `这个项目里有什么文件？`
3. 在原对话切到 `demo-code` 和「编辑」，Mac 选「查看差异后手动合并」，Windows / Linux 取消「自动合并」，发送 `把问候语改成中文。`
4. 点开文件变更，检查这一行修改。点「合并」后打开 `hello.txt` 看看，再点「撤回」。

```diff
-Hello
+你好，世界！
```

示例服务只在本机按固定剧本回复。读取文件、生成差异、合并和撤回都由 Liny 实际执行。用完按 `Ctrl+C` 停止服务。[查看带截图的演示说明](examples/README.md)

</details>

## 接入模型

Mac 按 **⌥⌘A**，Windows / Linux 按 **Ctrl + ,**。选一个你已有的账号，或者接入自己的服务。

| 接入方式 | 怎么开始 |
| --- | --- |
| **已有官方账号** | 在 Claude Code、使用 ChatGPT 登录的 Codex、Google Antigravity 或 Grok Build 的官方命令行工具里登录。回到 Liny 点「刷新连接」。 |
| **有 API 密钥** | 点「添加模型 API」，选 DeepSeek、OpenAI、Anthropic 或 Google Gemini 预设，填入密钥，获取模型目录。 |
| **在本机跑模型** | 选 Ollama 或 LM Studio，核对端口。服务无需认证时密钥留空。 |
| **自己搭了网关** | 填提供商 ID、显示名称和地址。可用 OpenAI Chat Completions、Anthropic Messages 或 Gemini generateContent。可以获取目录或手填模型 ID，按服务能力选择流式回复和项目工具。 |

**第一次打开项目。** 按 **⌘O** 或 **Ctrl + O** 选文件夹。用「问答」读代码，用「编辑」改副本，需要运行命令时选「开发」。也可以先开自由对话。Mac 可拖入文件、粘贴截图，或按 **⇧⌘O** 加附件。

**订阅和 API 分开管理。** 官方命令行工具可能需要独立登录。Liny 只显示工具明确返回的套餐信息，不读浏览器 Cookie，不导出登录令牌。使用 API 时由相应服务单独计费。

[Mac 官方登录](docs/Official-Clients.md) · [Mac 自定义模型](docs/Custom-API.md) · [Windows / Linux 登录](Desktop/docs/Official.md) · [协议配置](Desktop/docs/API.md) · [Ubuntu 设置实拍](docs/portable/desktop-api.png)

<details>
<summary><strong>DeepSeek 断流恢复、实时额度和远程 Claude</strong></summary>

- **DeepSeek**　Mac 内置入口按币种显示余额，支持调整思考强度。短暂断流时只重试当次模型请求，已完成的文件修改和命令不会重放。[断流恢复与长日志](docs/DeepSeek-2.0.md)
- **订阅用量**　按 **⇧⌘U** 查看上报的额度窗口、重置倒计时与更新时间。切到「本机用量」，按日期、项目和模型看输入、输出及缓存。未上报的值单独标记。[查看用量示例](docs/showcase/usage.webp)
- **Claude 在另一台 Mac 上**　默认用本机。也可在「执行位置」填 SSH 别名。Claude 使用目标 Mac 的登录与工作副本，需要 Xcode 时可启用本机命令。账号留在登录的电脑上。[配置方法](docs/Official-Clients.md)

</details>

## 从一个问题开始

> 搜索「观星」，打开第三条笔记再返回。搜索词没了，列表也跳回了顶部。请恢复搜索词和位置，并补上回归测试。

**换个模型追问。** 先让 Claude 找到状态丢失的位置，再点输入框下方的模型名切到 Codex，问「如果原笔记被删了呢？」新模型会看到之前的问答。想让两边独立思考，Windows 和 Linux 可在新对话里点「并行对话」。

## 方案竞赛

在 Mac 按 **⇧⌘T**，选「方案竞赛」。给两个候选填同一条验收命令 `node verify.mjs`。[星图笔记练习](docs/Playbook.md)提供两份固定的修复，Windows 和 Linux 也能逐份运行。

| 验收用例 | 方案 A | 方案 B |
| --- | --- | --- |
| 返回列表时保留搜索词 | 通过 | 通过 |
| 顺序变化后仍找到原笔记 | 通过 | 通过 |
| 原笔记被删时回到首条，空列表时取消定位 | 失败 | 通过 |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/showcase/competition-dark.webp">
  <img src="docs/showcase/competition.webp" width="100%" alt="同一命令验收三个方案。第一份和第三份通过，第二份失败。展开候选可查退出码、测试输出和文件差异。">
</picture>

上图是另一场三人竞赛。第一份和第三份都通过了测试。先看差异，判断第三份多改的文件是否必要。点「统一验收」可单独重跑测试，不会再次调用模型。[查看用量与耗时](docs/showcase/timing.webp)

## 五种团队流程

如果要共同交付一份改动，在 Mac 选「先做后评」。让 Claude 修列表，DeepSeek 补测试，Codex 把测试放回旧版，确认它能复现问题。每位成员在自己的副本上工作。

<img src="docs/showcase/workflows.svg" width="100%" alt="直接并行让成员各做一份。并行后汇总把结果交给一人。顺序接力逐步交接。先做后评在实现后分头审查，再汇总。方案竞赛对每份实现独立验收。">

[原对话协作](docs/Crew-2.0.md) · [五种流程与交接规则](docs/TeamWorkflow.md) · [照着做一遍](docs/Playbook.md#让成员接力)

<details>
<summary><strong>让模型持续修改，直到验收通过</strong></summary>

方向已经定了，接下来想让模型修到测试通过？回到 Mac 的普通项目对话，选「编辑」或「开发」，开启「持续目标」。填一条项目实际支持的验收命令，例如 `npm test`。这时也可以由主持人邀请成员一起修。

<p align="center">
  <a href="docs/showcase/goal.webp"><img src="docs/showcase/goal.webp" width="66%" alt="第一轮测试找到了滚动回首行的问题。第二轮用笔记 ID 恢复位置，验收通过，正在等人合并。"></a>
  <a href="docs/showcase/iphone-active.webp"><img src="docs/showcase/iphone-active.webp" width="30%" alt="在 iPhone 上给持续目标补充大字号的要求，查看第二轮进展和暂停入口。"></a>
</p>

第一轮，搜索词保住了，列表却跳回第一条。验收没过，下一轮沿用之前的改动，改用笔记 ID 恢复位置，再跑一遍测试。命令不存在或缺少执行权限时，任务会停下来等你处理。

你可以点「本轮后暂停」，补充条件再继续，也可以随时停止。**验收通过**和**已写回项目**分别记录，手动合并时仍可先审差异。

每次调用都使用相应服务的额度。持续目标没有固定轮数，适合有明确通过条件的任务。[如何读验收记录](docs/Playbook.md#把验收交给命令)

</details>

## 直接在代码和网页上提意见

<p align="center">
  <img src="docs/showcase/annotations.webp" width="84%" alt="左边在文件差异中给一行代码批注，右边在网页预览中点选加入书架按钮并附上样式。">
</p>

**指着某一行说。** Mac 按 **⇧⌘D**，在差异里点行号，写下「这里清空了整个选择，能否只移除已经失效的项？」跨文件攒几条批注，点「追加到草稿」。路径、行号和上下文一起带过去。

**指着页面说。** 按 **⇧⌘E** 打开本地开发地址、网页或 HTML 文件。点中「加入书架」，写「小屏下让它占满一行」。Liny 会带上元素选择器和文字，还能附上样式与当前画面。

**决定何时写回。** 默认会自动合并无冲突的改动。想逐行看完再决定，发送前改为手动合并。每轮从磁盘上已保存的文件开始，上一轮待合并的改动要先写回，下一轮才能从项目里读到。

<details>
<summary><strong>如果我也在改同一个文件呢？</strong></summary>

Liny 对照发送时的版本、模型交付的版本和你现在的文件，尝试三方合并。两处独立编辑可以保留，同一处有冲突时保留本地文件并标出路径。普通文件夹也能用。合并不自动提交、推送或改动 Git 暂存区。

撤回只处理 Liny 实际写入的文件。开发模式中的命令以当前用户权限运行，可能访问副本外的文件和网络。命令造成的外部操作不随文件撤回。[合并与撤回细节](docs/Merge.md)

</details>

## 用手机接着写

离开座位时，三个方案还在跑。打开手机看哪两份通过，点进候选，核对 `NoteList.swift` 的差异，再决定合并还是追问。

<img src="docs/showcase/phone-review.webp" width="100%" alt="左侧 iPhone 比较方案，中间 Android 查看候选交付，右侧 iPhone 展示逐行差异。三份候选中两份通过，第一份改了三个文件。">

<p align="center"><sub>模拟器原图 · <a href="docs/showcase/iphone-comparison.webp">iPhone 对比</a> · <a href="docs/showcase/android-review.webp">Android 交付</a> · <a href="docs/showcase/iphone-changes.webp">iPhone 差异</a></sub></p>

1. 在电脑上按 **⇧⌘M** 或 **Ctrl + Shift + M**，选「局域网直连」，点「开启连接」。如果还没显示二维码，再点「配对新手机」。
2. 保持配对页打开。用 [Android](Android/README.md) 或 [iPhone](iOS/README.md) 扫码，也可粘贴完整配对链接。
3. 选项目和对话。模型仍在电脑端接入，手机无需再填密钥。使用期间让电脑保持唤醒并运行 Liny。

手机和电脑能互访就能直连。跨网络使用或想从浏览器打开，可以[下载中继][relay]，用 Node.js 或 Docker 运行[自己的 HTTPS 服务](Relay/README.md)。图中的方案竞赛需要 Mac 主机。在手机上发起竞赛，先在 Mac 保存带验收命令的分工模板。[更多手机操作](docs/Playbook.md#从手机处理待办)

## 找回上次讨论的那一行

只记得报错里的文件名？先搜所有对话，再在当前对话中定位。选中结果按回车，直接回到那一轮。

| 范围 | Mac | Windows / Linux |
| --- | --- | --- |
| 搜全部对话 | ⌘K | Ctrl + K |
| 查当前对话 | ⌘F | Ctrl + Shift + F |

Mac 还可以只搜「成员」或「文件」。在 iPhone 上点放大镜逐条查看，关闭查找后回到刚才读的位置。

**先看等你的事。** Mac 按 **⌘J** 打开任务收件箱，找出冲突、待合并和失败项。用 **⇧⌘K** 按状态查看所有项目，把一句还没想好的需求存成草稿。

**再把昨天的线索带过来。** 在输入框用 `@` 引用其他会话、某条回复、成员答复、文件改动、验收记录或导入的对话。发送时保存引用片段。「进展」把目标、后来的纠正、已做的事和待验收项放在一起，保留来源。

<details>
<summary><strong>展开 Mac 工作区的常用操作与快捷键</strong></summary>

| 想做什么 | 在哪里做 |
| --- | --- |
| 找回以前的工作 | **⌥⌘O** 导入可读的 Codex、Claude Code、Antigravity 记录，保留原会话。**⌘K** 搜对话，**⌘J** 查任务编号。 |
| 中途纠正方向 | 看到「引导」时，按 **↩** 给当前任务补要求，用 **⌘↩** 排下一轮。也可向原成员定向追问。 |
| 让下一轮记住约定 | **⇧⌘I** 管理项目记忆和跨项目的个人偏好，选择始终引用、相关时引用或停用。 |
| 从文件直达问题 | **⌘P** 搜文件和行号，选一段代码引用。**⇧⌘G** 管理 Git 工作树。 |
| 固定常用角色 | **⌥⌘B** 设置 Bot 的模型、职责和长期备注。内置开发搭档、代码审查和交互设计。 |
| 复用提示词和命令 | **⇧⌘P** 保存全局或项目快捷操作。**⇧⌘J** 按工作日、每天或间隔定时运行。 |
| 让模型实际操作电脑 | **⌥⌘M** 为新「开发」任务选择屏幕识别、鼠标键盘、浏览器或自定义 stdio MCP 服务。Claude 另有本机命令开关。 |
| 更快地切换现场 | 打开多个标签，置顶或归档对话，恢复草稿。用 **⌘/** 查快捷键并直接执行。 |

</details>

[实战手册](docs/Playbook.md) · [Mac 操作指南](docs/Guide.md) · [Windows 和 Linux 指南](Desktop/README.md)

## 平台对照

| 平台 | 可以做什么 |
| --- | --- |
| **三个桌面版** | 独立打开项目，接入官方账号或模型 API，换模型续聊，并行开多条对话，审查、合并和撤回改动，连接手机。 |
| **macOS** | 另有主持协作、五种团队流程、持续目标、历史导入、代码与网页批注、工作树、Bot、定时任务、远程 Claude、电脑控制和 MCP。 |
| **Windows / Linux** | 在本机独立工作，可为不同服务分别开启并行对话。上面一行的 Mac 进阶功能暂未提供。 |
| **Android / iPhone** | 连电脑后可选项目和模型、追问、停止、看差异、合并与撤回。连 Mac 还可跟进团队、处理批准请求、查看竞赛和推进持续目标。 |

每台电脑独立保存资料库，应用界面为简体中文。

## 代码和密钥放在哪里

- 所选服务可能收到消息、可见历史、附件和工具结果。远程 Claude 会收到发往指定 Mac 的工作副本。各台电脑的资料库相互独立。
- Mac 内置 DeepSeek 的密钥以明文保存在仅当前用户可读写的本机文件中。升级后可在「模型与智能体」中点「从钥匙串迁移」。自定义 API 的密钥仍使用钥匙串。Windows 和 Linux 优先使用系统加密存储。Linux 缺少可用的系统密钥库时，界面会提示并将密钥明文保存在仅当前用户可读写的文件中。[凭据说明](Desktop/README.md#连接手机和保存资料)
- Android 通过系统 Keystore 管理加密密钥，设备凭据、草稿和待重试请求加密存放在应用私有目录。[手机端存储说明](Android/README.md)

## 仓库结构

| 目录 | 从这里看起 |
| --- | --- |
| [Client](Client/) · [Backend](Backend/) | Mac 原生界面、Python 引擎、模型接入和任务调度 |
| [Desktop](Desktop/) | Windows 和 Linux 的 Electron 客户端及本地引擎 |
| [iOS](iOS/) · [Android](Android/) · [Mobile](Mobile/) | iPhone 客户端、Android 应用和移动网页 |
| [Relay](Relay/) | 可选的自托管 HTTPS 中继 |
| [examples](examples/) · [docs](docs/) | 可运行的练习、使用指南与协议 |
| [Tests](Tests/) · [tools](tools/) | 回归测试、构建与归档脚本 |

## 从源码运行

```sh
git clone https://github.com/laolin5564/Liny.git
cd Liny
```

<details>
<summary><strong>macOS 原生版</strong> · SwiftUI / AppKit / Python</summary>

安装 Xcode 命令行工具、Git、Python 3 和 [uv](https://docs.astral.sh/uv/)。构建脚本查找 Python 3.14 和 PyInstaller。Claude 项目副本还使用 Perl、rsync，远程执行使用 SSH。

```sh
./tools/build.sh "$PWD/.dist/community" community
open "$PWD/.dist/community/Liny.app"
```

运行 `./tools/check.sh` 检查客户端和引擎。完整测试需要 Node.js 22+、Git、Perl 和解锁的桌面会话。[Mac 操作指南](docs/Guide.md) · [升级和构建说明](docs/Portable-2.1.md)

</details>

<details>
<summary><strong>Windows 和 Linux</strong> · Electron / Node.js</summary>

使用 Node.js 22.14+ 和 npm，在仓库根目录运行以下命令。

```sh
cd Desktop
npm ci
npx --no-install install-electron
npm start
```

使用 `npm test` 检查引擎，`npm run test:gui` 检查图形流程。构建安装包见[打包说明](Desktop/README.md)。

</details>

<details>
<summary><strong>手机端和中继</strong> · Android / iOS / HTTPS</summary>

- [Android](Android/README.md) 需要 Node.js 22+、JDK 17、Android SDK Platform 30+ 和 Build Tools 34+。用 `./Android/check.sh` 测试，`./Android/build.sh` 构建。
- [iPhone](iOS/README.md) 需要完整 Xcode 和 Node.js 22+。用 `./iOS/check.sh` 运行模拟器测试，`./iOS/package.sh` 导出待签名设备包。
- [中继与网页](Relay/README.md) 使用 Node.js 22+ 或 Docker。[手机协议](docs/PhoneProtocol.md)介绍配对、消息和重试。

</details>

## 参与开发

从[组件约定](docs/Contracts.md)了解代码结构，给模型接入增加能力可先看[提供商接口](docs/Provider-2.0.md)。[报告问题](https://github.com/laolin5564/Liny/issues/new)时请附系统、架构、版本和最小复现步骤，隐去密钥、配对码和私人项目内容。

Liny 使用 [MIT 许可证](LICENSE)。第三方运行时、客户端、模型服务与商标遵循各自的条款。

[guide]: https://github.com/laolin5564/Liny/releases/download/v2.1.0/Liny-2.1.0-Guide.zip
[release]: https://github.com/laolin5564/Liny/releases/tag/v2.2.2
[mac]: https://github.com/laolin5564/Liny/releases/download/v2.2.2/Liny-2.2.2-macOS-arm64.zip
[win-x]: https://github.com/laolin5564/Liny/releases/download/v2.2.2/Liny-2.2.2-Windows-x64-setup.exe
[win-a]: https://github.com/laolin5564/Liny/releases/download/v2.2.2/Liny-2.2.2-Windows-arm64-setup.exe
[zip-x]: https://github.com/laolin5564/Liny/releases/download/v2.2.2/Liny-2.2.2-Windows-x64-portable.zip
[zip-a]: https://github.com/laolin5564/Liny/releases/download/v2.2.2/Liny-2.2.2-Windows-arm64-portable.zip
[deb-x]: https://github.com/laolin5564/Liny/releases/download/v2.2.2/liny_2.2.2_amd64.deb
[deb-a]: https://github.com/laolin5564/Liny/releases/download/v2.2.2/liny_2.2.2_arm64.deb
[linux-x]: https://github.com/laolin5564/Liny/releases/download/v2.2.2/Liny-2.2.2-Linux-x64.tar.gz
[linux-a]: https://github.com/laolin5564/Liny/releases/download/v2.2.2/Liny-2.2.2-Linux-arm64.tar.gz
[apk]: https://github.com/laolin5564/Liny/releases/download/v2.2.2/Liny-Android-2.2.1-3-test.apk
[ipa]: https://github.com/laolin5564/Liny/releases/download/ios-v2.2.3/Liny-iPhone-2.2.3-12-unsigned.ipa
[relay]: https://github.com/laolin5564/Liny/releases/download/v2.2.2/Liny-2.2.2-Relay.zip
[demo]: https://github.com/laolin5564/Liny/releases/download/v2.2.2/Liny-2.2.2-Demo.zip
[sums]: https://github.com/laolin5564/Liny/releases/download/v2.2.2/SHA256SUMS
[src]: https://github.com/laolin5564/Liny/releases/download/v2.2.2/Liny-2.2.2-source.zip
