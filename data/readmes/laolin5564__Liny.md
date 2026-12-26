<p align="center">
  <img src="docs/showcase/studio.webp" width="100%" alt="Liny · 在电脑和手机上调度多位 AI 编程助手">
</p>

<h1 align="center">一个人的 AI 开发团队</h1>

<p align="center">
  Claude 写代码，Codex 审，DeepSeek 测。<br>
  也可以各写一版，跑同一套测试，<strong>你来选。</strong>
</p>

<p align="center">
  <a href="#下载安装"><img src="docs/showcase/download.svg" width="139" alt="下载 Liny"></a>&nbsp;
  <a href="#不填密钥试一遍"><img src="docs/showcase/try.svg" width="139" alt="本地试玩，无需密钥"></a>
</p>

<p align="center">
  <a href="#接入模型">模型</a> · <a href="#五种团队流程">协作</a> · <a href="#方案竞赛">竞赛</a> · <a href="#用手机接着写">手机</a> · <a href="#平台对照">平台</a> · <strong><a href="README.en.md">English</a></strong>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/showcase/workbench-dark.webp">
  <img src="docs/showcase/workbench.webp" width="100%" alt="星图笔记的 Mac 工作区。左侧切换项目，中间的 ChatGPT 已收到 Claude 和 DeepSeek 两份改动，右侧等待审阅三个文件。">
</picture>

<p align="center"><sub><a href="docs/showcase/crew.webp">协作中</a> · <a href="docs/showcase/workbench.webp">浅色</a> · <a href="docs/showcase/workbench-dark.webp">深色</a> · <a href="https://github.com/laolin5564/Liny/releases/download/v2.1.0/Liny-2.1.0-Guide.zip">下载离线导览 ↓</a></sub></p>

**Liny 是一个开源的多模型编程客户端。** 在 Mac、Windows 或 Linux 上打开一个文件夹，就能问代码、改文件、跑命令。手机连上电脑，可以接着聊、看差异、合并或撤回。局域网里用一台电脑就能开始，无需 NAS。

[macOS][mac]　·　[Windows](#下载安装)　·　[Ubuntu / Linux](#下载安装)　·　[Android][apk]　·　[iPhone](#下载安装)　·　[版本 2.1.0][release]　·　[MIT](LICENSE)

## 一条需求，三种做法

> 在「星图笔记」里搜索「观星」，打开第三条笔记再返回。每次都要重新搜索，还得往下翻。请保留搜索词和阅读位置，补一条回归测试。

**想换个角度。** 先请 Claude 找出状态在哪里丢了，再点输入框下方的模型名，换成 Codex，直接问「如果那条笔记被删了呢？」Liny 会把前面可见的问答带给新模型。三个桌面版都可以这样用。

**想让几个人一起交付。** 在 Mac 的同一条对话里点「协作」，让当前模型主持。你可以自己分工，也可以让主持人先拟一份计划。

> Claude 负责列表恢复逻辑，DeepSeek 负责测试。等实现完成后，请 Antigravity 检查大字号下的位置。你来整合改动，告诉我哪些情况还没测。

每人有自己的副本。要让 Antigravity 等 Claude 做完，点它旁边的「并行开始」，勾选 Claude。等实现交付，它就能拿到改过的代码。中途可给一位成员发消息、单独停止，或再请一位加入。各份改动先在主持人的副本里合并，最后整轮交付，也能一起撤回。

**想把几条思路都留下来。** Windows 和 Linux 在新对话里点双人图标「并行对话」，选不同服务并行开工，每条对话都能分别追问。Mac 按 **⇧⌘T** 打开「多人协作」，还可以安排执行顺序、交接和汇总。

<p align="center"><sub>「星图笔记」使用 Liny 的原生界面与演示数据。项目、账号、额度、对话和验收结果均为示例，不能用于比较模型表现。</sub></p>

## 五种团队流程

在 Mac 上选好流程，给每个人指定模型、思考强度和职责。可以重复选择同一个模型，分别扮演实现者、评审人和测试者。常用分工可以保存，下次直接套用。

<img src="docs/showcase/workflows.svg" width="100%" alt="直接并行让成员各做一份。并行后汇总把结果交给一人。顺序接力逐步交接。先做后评在实现后分头审查，再汇总。方案竞赛对每份实现独立验收。">

**比如选「先做后评」。** 实现者改了保存位置的逻辑。复核者把同一条测试放回旧版，确认它真的能抓到这次回归。汇总人再追问一句，「要是那条笔记已经被用户删了，列表该停在哪儿？」

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/showcase/review-dark.webp">
  <img src="docs/showcase/review.webp" width="100%" alt="先做后评。ChatGPT 提交改动，Claude 在旧版验证回归，Antigravity 汇总并建议补测删除笔记的情况。">
</picture>

[原对话协作](docs/Crew-2.0.md) · [五种流程与交接规则](docs/TeamWorkflow.md) · [照着做一遍](docs/Playbook.md#让成员接力)

## 方案竞赛

**三个版本，两份通过，该合哪份？** 「方案竞赛」让每个人从同一份项目快照出发。在 Mac 上填一条项目已有的测试命令，Liny 会在每份候选各自的临时目录里执行。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/showcase/competition-dark.webp">
  <img src="docs/showcase/competition.webp" width="100%" alt="同一命令验收三个方案。第一份和第三份通过，第二份失败。展开候选可查退出码、测试输出和文件差异。">
</picture>

图中第一份改了 3 个文件，第三份改了 4 个。两份都通过，Liny 建议先看第一份。点开差异，再判断多改的那个文件有没有必要。**建议只是查看顺序，采纳哪一份由你决定。**

- 想排除测试偶发失败，点「统一验收」。这一步只重跑命令，不再调用模型。
- 想知道第二份为什么失败，点「打开会话」追问。点「重跑候选」会用最初的项目版本和验收命令重新做这一份，保留另外两份。
- 打开「用量与耗时」，查看每次任务启动前后的用时和各平台上报的 Token，重跑也有记录。[查看本组用量](docs/showcase/timing.webp)

> [!TIP]
> **[亲手跑一次方案竞赛](docs/Playbook.md)**　两份代码都能恢复搜索词。删掉原笔记再返回，只有一份能处理。用附带的网页练习和本地脚本就能看出差别，免密钥。Mac 可同时验收，Windows 和 Linux 可逐份试。

### 持续目标

方向已经定了，接下来想让模型修到测试通过？回到 Mac 的普通项目对话，选「编辑」或「开发」，开启「持续目标」。填一条项目实际支持的验收命令，例如 `npm test`。这时也可以由主持人邀请成员一起修。

<p align="center">
  <a href="docs/showcase/goal.webp"><img src="docs/showcase/goal.webp" width="66%" alt="第一轮测试找到了滚动回首行的问题。第二轮用笔记 ID 恢复位置，验收通过，正在等人合并。"></a>
  <a href="docs/showcase/iphone-active.webp"><img src="docs/showcase/iphone-active.webp" width="30%" alt="在 iPhone 上给持续目标补充大字号的要求，查看第二轮进展和暂停入口。"></a>
</p>

第一轮，搜索词保住了，列表却跳回第一条。验收没过，下一轮沿用之前的改动，改用笔记 ID 恢复位置，再跑一遍测试。命令不存在或缺少执行权限时，任务会停下来等你处理。

你可以点「本轮后暂停」，补充条件再继续，也可以随时停止。**验收通过**和**已写回项目**分别记录，手动合并时仍可先审差异。

每次调用都使用相应服务的额度。持续目标没有固定轮数，适合有明确通过条件的任务。[如何读验收记录](docs/Playbook.md#把验收交给命令)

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

## 接入模型

Mac 按 **⌥⌘A**，Windows / Linux 按 **Ctrl + ,**。选一个你已有的账号，或者接入自己的服务。

<p align="center">
  <a href="docs/portable/agents.png"><img src="docs/portable/agents.png" width="52%" alt="Mac 管理已登录的官方客户端与自定义 API，图中为示例账号"></a>
  <a href="docs/portable/add.png"><img src="docs/portable/add.png" width="43%" alt="添加模型 API。选择预设或自定义地址、协议、模型目录、流式回复和项目工具。"></a>
</p>

| 接入方式 | 怎么开始 |
| --- | --- |
| **已有官方账号** | 在 Claude Code、使用 ChatGPT 登录的 Codex、Google Antigravity 或 Grok Build 的官方命令行工具里登录。回到 Liny 点「刷新连接」。 |
| **有 API 密钥** | 点「添加模型 API」，选 DeepSeek、OpenAI、Anthropic 或 Google Gemini 预设，填入密钥，获取模型目录。 |
| **在本机跑模型** | 选 Ollama 或 LM Studio，核对端口。服务无需认证时密钥留空。 |
| **自己搭了网关** | 填提供商 ID、显示名称和地址。可用 OpenAI Chat Completions、Anthropic Messages 或 Gemini generateContent。可以获取目录或手填模型 ID，按服务能力选择流式回复和项目工具。 |

**第一次打开项目。** 按 **⌘O** 或 **Ctrl + O** 选文件夹。用「问答」读代码，用「编辑」改副本，需要运行命令时选「开发」。也可以先开自由对话。Mac 可拖入文件、粘贴截图，或按 **⇧⌘O** 加附件。

**订阅和 API 分开管理。** 官方命令行工具可能需要独立登录。Liny 只显示工具明确返回的套餐信息，不读浏览器 Cookie，不导出登录令牌。使用 API 时由相应服务单独计费。

<details>
<summary><strong>DeepSeek 断流恢复、实时额度和远程 Claude</strong></summary>

- **DeepSeek**　Mac 内置入口按币种显示余额，支持调整思考强度。短暂断流时只重试当次模型请求，已完成的文件修改和命令不会重放。[断流恢复与长日志](docs/DeepSeek-2.0.md)
- **订阅用量**　按 **⇧⌘U** 查看上报的额度窗口、重置倒计时与更新时间。切到「本机用量」，按日期、项目和模型看输入、输出及缓存。未上报的值单独标记。[查看用量示例](docs/showcase/usage.webp)
- **Claude 在另一台 Mac 上**　默认用本机。也可在「执行位置」填 SSH 别名。Claude 使用目标 Mac 的登录与工作副本，需要 Xcode 时可启用本机命令。账号留在登录的电脑上。[配置方法](docs/Official-Clients.md)

</details>

[Mac 官方登录](docs/Official-Clients.md) · [Mac 自定义模型](docs/Custom-API.md) · [Windows / Linux 登录](Desktop/docs/Official.md) · [协议配置](Desktop/docs/API.md) · [Ubuntu 设置实拍](docs/portable/desktop-api.png)

## 一天里同时做几个项目

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/showcase/board-dark.webp">
  <img src="docs/showcase/board.webp" width="100%" alt="任务看板按待开始、进行中、待处理、已完成显示 11 个对话。其中 3 个进行中、2 个待合并。">
</picture>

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

## 下载安装

先装桌面版。常见的 Intel 和 AMD 电脑选 x64，ARM 电脑选 ARM64。手机连接运行中的电脑，局域网里无需 NAS 或域名。

| 平台 | 下载 2.1.0 | 安装说明 |
| --- | --- | --- |
| **macOS** | [Apple Silicon][mac] | macOS 14+，社区版临时签名，未公证。[旧版升级](docs/Portable-2.1.md#从旧版升级) |
| **Windows** | [x64][win-x] · [ARM64][win-a] | 免安装版下载 [x64][zip-x] 或 [ARM64][zip-a]，整包解压 |
| **Ubuntu / Debian** | [amd64][deb-x] · [arm64][deb-a] | deb 包。[用 apt 安装](Desktop/README.md#选择安装包) |
| **其他 Linux** | [x64][linux-x] · [ARM64][linux-a] | tar.gz 包，需 glibc 和图形运行库。[启动说明](Desktop/README.md#选择安装包) |
| **Android** | [APK][apk] | 8.0+，测试签名。[安装与配对](Android/README.md) |
| **iPhone** | [未签名 IPA][ipa] | iOS 17+，需要自行签名。也可用 [Xcode 部署](iOS/README.md) |

Windows 包未签名。两种架构的安装和卸载已在 Wine 验证，原生 Windows 界面仍待真机验证。手机端使用模拟器和实际连接代码测试。详见[各平台验证记录](docs/Verification-2.1.md)。

[全部下载与版本说明][release]　·　[原始附件校验值][sums]　·　[导览包校验值](docs/Verification-2.1.md#离线图文导览)　·　[源码包][src]　·　[MIT 许可证](LICENSE)

## 不填密钥试一遍

**只用浏览器就能试。** [下载离线图文导览][guide]（4.8 MiB），解压后双击 `Liny.html`，点右上角「星图练习」。打开第三条再返回，切到方案 A 和 B，看看原笔记被删除时会发生什么。页面内的体验不需要安装 Liny 或 Node.js。

**想让 Liny 真的改文件？** 下面的 Hello 演示可以试换模型、合并与撤回。也可以用导览包里的 [星图笔记项目](docs/Playbook.md)，在两个修复方案中选一个。

<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="docs/showcase/preview-dark.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/showcase/preview.png">
  <source media="(prefers-color-scheme: dark)" srcset="docs/showcase/walkthrough-dark.webp">
  <img src="docs/showcase/walkthrough.webp" width="100%" alt="在 Ubuntu 的 Liny 中，先问项目里有什么，换模型编辑 hello.txt，查看差异，合并后撤回。">
</picture>

<p align="center"><sub>Ubuntu 实录 · 回复由本地脚本提供，文件操作由 Liny 执行 · <a href="docs/showcase/preview.png">对话</a> · <a href="docs/showcase/diff.png">差异</a></sub></p>

准备好桌面版和 Node.js 22.14+，下载[演示包][demo]并解压。在包含 `examples` 的目录运行下面这条命令，不用安装依赖。

```sh
node examples/demo.mjs
```

1. 打开 Mac 的「模型与智能体」或 Windows / Linux 的「模型与设置」，点「添加模型 API → 自定义模型 API」。提供商 ID 填 `demo`，名称填 `本地演示`。协议选 **OpenAI Chat Completions**，地址填 `http://127.0.0.1:19981/v1`，密钥留空。开启项目工具，获取并选中两个模型，点「创建并启用」。
2. 打开 **`examples/hello` 文件夹**。选 `demo-chat` 和「问答」，发送 `这个项目里有什么文件？`
3. 在原对话切到 `demo-code` 和「编辑」，关闭自动合并，发送 `把问候语改成中文。`
4. 点开文件变更，检查这一行修改。点「合并」后打开 `hello.txt` 看看，再点「撤回」。

```diff
-Hello
+你好，世界！
```

示例服务只在本机按固定剧本回复。读取文件、生成差异、合并和撤回都由 Liny 实际执行。用完按 `Ctrl+C` 停止服务。[查看带截图的演示说明](examples/README.md)

## 代码和密钥放在哪里

- 所选服务可能收到消息、可见历史、附件和工具结果。远程 Claude 会收到发往指定 Mac 的工作副本。各台电脑的资料库相互独立。
- Mac 的 API 密钥存在钥匙串。Windows 和 Linux 优先使用系统加密存储。Linux 缺少可用的系统密钥库时，界面会提示并将密钥明文保存在仅当前用户可读写的文件中。[凭据说明](Desktop/README.md#连接手机和保存资料)
- Android 通过系统 Keystore 管理加密密钥，设备凭据、草稿和待重试请求加密存放在应用私有目录。[手机端存储说明](Android/README.md)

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

- [Android](Android/README.md) 需要 JDK 17 和 Android SDK。用 `./Android/check.sh` 测试，`./Android/build.sh` 构建。
- [iPhone](iOS/README.md) 需要完整 Xcode。用 `./iOS/check.sh` 运行模拟器测试，`./iOS/package.sh` 导出待签名设备包。
- [中继与网页](Relay/README.md) 使用 Node.js 22+ 或 Docker。[手机协议](docs/PhoneProtocol.md)介绍配对、消息和重试。

</details>

## 参与开发

从[组件约定](docs/Contracts.md)了解代码结构，给模型接入增加能力可先看[提供商接口](docs/Provider-2.0.md)。[报告问题](https://github.com/laolin5564/Liny/issues/new)时请附系统、架构、版本和最小复现步骤，隐去密钥、配对码和私人项目内容。

Liny 使用 [MIT 许可证](LICENSE)。第三方运行时、客户端、模型服务与商标遵循各自的条款。

[guide]: https://github.com/laolin5564/Liny/releases/download/v2.1.0/Liny-2.1.0-Guide.zip
[release]: https://github.com/laolin5564/Liny/releases/tag/v2.1.0
[mac]: https://github.com/laolin5564/Liny/releases/download/v2.1.0/Liny-2.1.0-macOS-arm64.zip
[win-x]: https://github.com/laolin5564/Liny/releases/download/v2.1.0/Liny-2.1.0-Windows-x64-setup.exe
[win-a]: https://github.com/laolin5564/Liny/releases/download/v2.1.0/Liny-2.1.0-Windows-arm64-setup.exe
[zip-x]: https://github.com/laolin5564/Liny/releases/download/v2.1.0/Liny-2.1.0-Windows-x64-portable.zip
[zip-a]: https://github.com/laolin5564/Liny/releases/download/v2.1.0/Liny-2.1.0-Windows-arm64-portable.zip
[deb-x]: https://github.com/laolin5564/Liny/releases/download/v2.1.0/liny_2.1.0_amd64.deb
[deb-a]: https://github.com/laolin5564/Liny/releases/download/v2.1.0/liny_2.1.0_arm64.deb
[linux-x]: https://github.com/laolin5564/Liny/releases/download/v2.1.0/Liny-2.1.0-Linux-x64.tar.gz
[linux-a]: https://github.com/laolin5564/Liny/releases/download/v2.1.0/Liny-2.1.0-Linux-arm64.tar.gz
[apk]: https://github.com/laolin5564/Liny/releases/download/v2.1.0/Liny-Android-2.1.0-1-test.apk
[ipa]: https://github.com/laolin5564/Liny/releases/download/v2.1.0/Liny-iPhone-2.1.0-8-unsigned.ipa
[relay]: https://github.com/laolin5564/Liny/releases/download/v2.1.0/Liny-2.1.0-Relay.zip
[demo]: https://github.com/laolin5564/Liny/releases/download/v2.1.0/Liny-2.1.0-Demo.zip
[sums]: https://github.com/laolin5564/Liny/releases/download/v2.1.0/SHA256SUMS
[src]: https://github.com/laolin5564/Liny/releases/download/v2.1.0/Liny-2.1.0-source.zip
