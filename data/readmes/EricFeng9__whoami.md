<p align="center">
  <img src="assets/who-am-i.png" width="72" height="72" alt="">
</p>
<h1 align="center">Who-am-I</h1>
<p align="center"><strong>简体中文</strong> · <a href="README.en.md">English</a> · <a href="#快速开始">快速开始</a> · <a href="#升级个人库">升级个人库</a></p>
<p align="center"><strong>换个Personal Agent，不用重新介绍自己。</strong></p>

你有哪些偏好、最近在忙什么、手头的事办到了哪一步，都是 Personal Agent 理解你时用得上的背景。**这份个人上下文，应该由你自己保管。**

本框架可以让你用最低的成本搭建并维护自己的个人上下文仓库，让不同的 Agent 共用一份个人上下文。搭建并接入本框架到任意一个Agent后，其会在聊天过程中把值得记住的事整理成笔记，把针对你的个人记忆写入到同一个上下文仓库中，让不同的Agent都认识同一个你。
<p align="center">⭐ 如果 Who-am-I 对你有帮助，欢迎给这个项目点个 <strong>Star</strong>。</p>

## 日常使用

### 场景 1 · 换个 Agent，也能接着聊

周六来吃饭的朋友里，一位吃素，一位不吃辣。你在一个 Agent 里提过这件事，换个 Agent 直接问「周六请客，做点什么菜好？」它就能照顾到两位朋友的忌口。

<picture>
  <source media="(max-width: 680px)" srcset="assets/demos/zh/small-01-cross-ai-dinner.gif">
  <img alt="第一个 Agent 记下朋友的忌口。另一个 Agent 读到聚餐安排，推荐了菌菇豆腐煲和蒜蓉时蔬。" src="assets/demos/zh/01-cross-ai-dinner.gif">
</picture>

### 场景 2 · 事情有进展，待办跟着更新

你让 Agent 列好搬家清单。过了几天，你跟另一个 Agent 说「纸箱买好了，宽带也退了」。它在同一张清单上划掉两项，只剩下约搬家车。

<picture>
  <source media="(max-width: 680px)" srcset="assets/demos/zh/small-02-progress-moving.gif">
  <img alt="搬家清单上的三件事办完了两件，换个 Agent 也能接着更新进度。" src="assets/demos/zh/02-progress-moving.gif">
</picture>

### 场景 3 · 改了主意，自己改一行笔记

你打开笔记，把送妈妈的生日礼物从茶叶改成运动鞋。下次请 Agent 写贺卡，你没提买了什么，它却写到了穿上新鞋去散步。

<picture>
  <source media="(max-width: 680px)" srcset="assets/demos/zh/small-03-edit-yourself-gift.gif">
  <img alt="你把笔记里的茶叶改成了轻便运动鞋。新对话里，Agent 在贺卡中写到了穿新鞋散步。" src="assets/demos/zh/03-edit-yourself-gift.gif">
</picture>

### 场景 4 · 发票存进 Google Drive，报销时直接用

出差回来，让 Agent 把酒店发票存到 Google Drive。过几天报销，换个 Agent 问「杭州那次住宿费是多少？帮我把发票也找出来。」它就能通过出差笔记里的链接，把金额和 PDF 原件一起给你。

<picture>
  <source media="(max-width: 680px)" srcset="assets/demos/zh/small-04-drive-invoice.gif">
  <img alt="一个 Agent 把酒店发票存到 Google Drive，在杭州出差的笔记里留下链接。另一个 Agent 找回 PDF，查到住宿费是 680 元。" src="assets/demos/zh/04-drive-invoice.gif">
</picture>

### 场景 5 · 说好打球的时间，日历自动更新

连接 Google 日历，设为主日历，允许 Agent 同步已确定的安排。以后你说「周三晚上七点到九点，去城南球馆打羽毛球」，这场球就会自动加进日历。临时改到八点，跟它说一声，原来的日程就会往后挪一小时。

<picture>
  <source media="(max-width: 680px)" srcset="assets/demos/zh/small-05-calendar-badminton.gif">
  <img alt="Agent 把周三 19:00 到 21:00 的羽毛球活动加进 Google 日历。开打时间推迟一小时，原来的日程移到 20:00 至 22:00。" src="assets/demos/zh/05-calendar-badminton.gif">
</picture>

### 场景 6 · 让 Agent 读面试邮件，排好日程和提醒

Gmail 收到面试邀请，直接跟 Agent 说「看看刚收到的面试邮件，帮我加到日历，提前半小时提醒我。」它会按邮件里的时间把面试排在周五 15:00，还会设好 14:30 的提醒「记得带上作品集」。

<picture>
  <source media="(max-width: 680px)" srcset="assets/demos/zh/small-06-gmail-interview.gif">
  <img alt="Agent 根据 Gmail 里的邀请，在 Google 日历添加周五 15:00 到 15:30 的面试，并设置 14:30 提醒，内容是记得带上作品集。" src="assets/demos/zh/06-gmail-interview.gif">
</picture>

## 快速开始

### 1、初始化仓库

把下面这段话发给能读写文件或 GitHub 仓库的 Agent。

```text
请按这里的 AGENTS.md 帮我建好个人上下文仓库，叫 whoami-private。
https://github.com/EricFeng9/whoami
```

建议建在你自己的 GitHub 账号下，设为**私有仓库**，方便跨设备、跨 Agent 访问。建好后，Agent 会把仓库地址或文件夹路径发给你。

### 2、接入 Agent

**刚建好仓库**，跟着 Agent 的提示继续设置就行。如果还没拿到提示词，可以在刚才的对话里说「把我的 Who-am-I 系统提示词发给我，帮我填好仓库地址」。

**换一个 Agent**，在下面填上你自己的仓库地址或文件夹路径，再把这段话发给它。

```text
请按仓库里的 AGENTS.md 帮我接入已有的 Who-am-I 个人上下文仓库。
<你的私有仓库地址或本地文件夹路径>
请引导我设置长期指令，让新对话也能自动找到这个仓库。
```

Agent 会引导你把提示词加到**自定义指令、System Prompt 或工作区规则**里，让新对话也能找到仓库。它能帮你填时，会先征得你的同意。

手动添加时，直接复制 Agent 填好地址的那段话就行。你也可以用下面的模板，把 `<私人仓库地址或路径>` 换成自己的地址或路径。

```text
我的 Who-am-I 仓库在 <私人仓库地址或路径>。涉及我的个人情况时，按库内 AGENTS.md 和 INDEX.md 查阅原文，在授权范围内维护记录，每次更新都告诉我。
```

用 ChatGPT 的话，可以看[获取提示词和添加自定义指令的图解](#chatgpt-instructions)。

### 3、尝试记录第一件事

告诉 Agent 一件你想让它记住的事。它会告诉你记了什么、存在哪里。

新开一段对话，或者换一个接入同一仓库的 Agent，直接问起这件事，看看它能不能接着聊。

## 支持的 AI 和功能

**基础功能**只需要 Agent 能读写文件。记录近况、整理个人档案、写日记、管理待办，都可以直接在仓库里完成。（推荐放在自己的 GitHub 私有仓库中使用）

**扩展功能**取决于你用的 Agent 及接入的外部工具。比如你想让它把聚餐加到日历里，Agent 就需要连接相应的日历应用（如 Google Calendar）。

下面是作者试过的几个 Agent。

✅ 作者推荐可用　- 作者不推荐使用　⚙️ 需要配置　❌ 不能用

| AI | 是否可用 | GitHub 读写 | 日历 | 提醒 | 云盘 | 邮件 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| ChatGPT 网页版 | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| Muse | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| ChatGPT（Codex）客户端 | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| Antigravity | ✅ | ⚙️ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |
| Gemini 网页版（仅导入时的内容） | - | ❌ | ⚙️ | ⚙️ | ⚙️ | ⚙️ |

## 工作原理

### 个人上下文仓库

光是周六吃什么、提前准备些什么，你就能聊上半个小时。换个 Agent 时，需要带过去的个人上下文可能就这么一行。

> 周六在家请客，加上自己一共五个人。一位朋友吃素，一位不吃辣。六点到家，想在七点开饭。

**你用的 Agent 负责从聊天中整理出这些信息，Who-am-I 提供一套通用的文件结构和读写规则。** 一个 Agent 写下来的记录，另一个 Agent 也知道去哪里找、该怎么更新。

<picture>
  <source media="(max-width: 680px)" srcset="assets/diagrams/small-architecture.svg">
  <img width="100%" src="assets/diagrams/architecture.svg" alt="两个 Agent 读写同一份个人上下文仓库，你也可以直接查看和修改。库里有操作规则、查找目录、元事件、日记和附件。">
</picture>

仓库里的笔记都是 Markdown 文件，用记事本就能打开。你可以直接改，也可以交给 Agent 维护。接入时，Agent 会先读 `AGENTS.md` 了解你的要求，具体操作按 `rules/` 里的规则执行。

### 元事件

今天你把「约搬家车」加到待办里，明天你说搬家车下单了，后天又说司机接单了。即使三次聊天用的是三个不同的 Agent，说的也都是同一件事。

**一件事只保留一份原始记录，有了新进展就接着更新。我们把这份记录叫作「元事件」。**

<picture>
  <source media="(max-width: 680px)" srcset="assets/diagrams/small-meta-event.svg">
  <img width="100%" src="assets/diagrams/meta-event.svg" alt="搬家计划、待办清单和当天的日记都指向 events/moving-truck.md。约车的编号是 moving-truck，类型是 task，已下单但还在等司机确认，状态为 waiting。">
</picture>

搬家计划、待办清单和当天的日记里都可以提到「约搬家车」。这三处都链接到同一份 `events/moving-truck.md`。司机接单后，更新这一份记录，其他 Agent 从这三处都能查到最新进展。

买纸箱、退宽带和约搬家车可以分别办完，所以各自对应一个元事件，有各自的编号（`id`）。你的经历、决定、项目和个人档案也都可以用元事件来组织。

### 从记录到待办

你说「月底要搬家」，Agent 会把它记作近况。你让它跟进哪件事，它就把哪件事加到待办里。Agent 觉得有必要跟进时，也会主动问你。

| 你和 Agent 说的话 | 约车的进展 | 在哪里看 |
| --- | --- | --- |
| 帮我把约搬家车单独加到待办里。 | 待办 `pending` | Todo |
| 搬家车下单了，还在等司机接单。 | 等待结果 `waiting` | Todo |
| 司机接单了，车约好了。 | 已完成 `completed` | Done |

Todo 和 Done 里放的都是指向元事件的链接。事情办完了，链接从待办移到当年的完结清单，之前的过程也都还在。

### 从不同的线索找到同一件事

刚建好仓库时，只有待办和已完结两份清单。以后聊得多了，Agent 会根据你的记录逐渐建立分类。

比如，你和朋友聚餐时聊到过大家的忌口。下次你问「周六做什么菜」，Agent 可以从「朋友」或「做饭」找到同一份聚餐记录。有人改了口味，只用改这一份。

<picture>
  <source media="(max-width: 680px)" srcset="assets/diagrams/small-lookup.svg">
  <img width="100%" src="assets/diagrams/lookup.svg" alt="示例中，总目录下的朋友和做饭两个分类都指向同一份聚餐记录。Agent 打开原文，确认一位朋友吃素、一位不吃辣。">
</picture>

`INDEX.md` 列出你的分类。每个分类链接到相关的元事件，元事件也用 `indexes` 记下自己属于哪些分类。两边对一下，就能发现哪些链接没补上。一个分类内容多了，还可以细分。

问「搬家还有什么没办」，Agent 会查待办。问「搬家那天心情怎么样」，它会按日期直接翻到当天的日记，顺着链接就能看到那天发生的事。

### 整理个人仓库

说「**检查一下我的 Who-am-I**」，Agent 只检查，告诉你发现了什么。说「**帮我整理一下我的 Who-am-I**」，它会在授权范围内补齐链接，看看还有哪些记录值得放到其他分类。你也可以只让它整理一个项目。改了什么它会告诉你，合并或删除之前会先问你。

### 手动修改与同步

你可以直接打开妈妈生日那条笔记，把「送茶叶」改成「送一双轻便的运动鞋」。改完这一次，所有接入仓库的 Agent 下次读到的都是你改过的内容。

在自己的电脑上，几个 Agent 可以直接读写同一个文件夹。跨设备使用时，把修改同步到同一个 GitHub 私有仓库或自己的 NAS 就可以了。

## 隐私与权限

**你的个人上下文仓库由你自己保管。** 你可以让几个 Agent 共同维护，也可以让其中某个 Agent 只读。授权后，相应的平台可以处理 Agent 读取到的内容。

你也可以直接跟 Agent 说「这次聊天别记进仓库」，或者「以后写日记前先问我」。保存敏感信息、修改长期偏好或工作规则之前，Agent 会先征求你的意见。

## 升级个人库

框架发布新版本后，把这段话发给任意一个能读写仓库的 Agent。几个 Agent 共用同一个仓库，升级一次就够了。

```text
请按这里的 rules/upgrade.md 把我的个人上下文仓库升级到最新版。
https://github.com/EricFeng9/whoami
```

Agent 会先告诉你有哪些改动，你确认后它会完成备份和升级，保留你的个人记录和自定义规则。如果新结构需要整理已有内容，你可以批准自动整理、指定其他方案或暂不迁移。

## 使用帮助

| 你想做的事 | 可以直接跟 Agent 说 |
| --- | --- |
| 整理第一份个人档案 | 只用我说过的信息整理一份个人档案，先给我看看。 |
| 回顾最近的生活 | 翻翻这个月的日记，我最近都在忙些什么？ |
| 检查遗漏 | 看看科研相关的记录有没有漏收的，先告诉我结果。 |
| 整理分类 | 帮我整理科研相关的记录，补齐遗漏的链接。 |
| 设置提醒 | 周六下午五点提醒我买菜。 |
| 取消提醒 | 菜已经买好了，帮我把提醒关了。 |

## Q&A

以 ChatGPT 为例，点击左侧的 **Plugins（插件）**，搜索对应的插件，按照提示登录并授权即可。

<picture>
  <source media="(max-width: 680px)" srcset="assets/faq/small-chatgpt-plugins.png">
  <img width="100%" src="assets/faq/chatgpt-plugins.png" alt="ChatGPT 左侧的 Plugins 入口，以及插件列表里的 1 GitHub、2 Gmail、3 Google Calendar。">
</picture>

**1. 如何接入 GitHub？**

搜索并连接 **GitHub**，完成授权后，按照「快速开始」中的步骤搭建或接入个人上下文仓库。

**2. 如何接入邮箱？**

根据自己使用的邮箱，搜索并连接 **Gmail** 或 **Outlook Email**。连接后就可以让 Agent 帮你查阅邮件、整理重要信息和跟进相关事务。

**3. 如何接入日历？**

选择自己平时使用的日历应用，连接对应的插件。以 Google 日历为例，搜索并连接 **Google Calendar**，然后告诉 Agent：

```text
以后用 Google 日历作为我的主日历，帮我统一管理日程。
```

确认哪些日程需要同步后，Agent 就会把符合要求的安排添加到主日历里。换一个接入同一份 Who-am-I 的 Agent，也会沿用你的选择。

<a name="chatgpt-instructions"></a>

**4. 建好仓库后，怎么获取 Who-am-I 的 System Prompt 并添加到 ChatGPT？**

System Prompt（系统提示词）是 AI 在对话开始前就收到的指令。在 ChatGPT 里，你可以把自己的要求写进**自定义指令**，告诉它去哪儿找你的笔记、怎么读写。这样就不用每次开新对话都重发仓库地址了。

**第一步**　回到建仓库的那段对话里。如果 Agent 还没发给你提示词，直接问它。

```text
把我的 Who-am-I 系统提示词发给我，帮我填好仓库地址。
```

只需复制回复里以「我的 Who-am-I 仓库在……」开头的那段话。下图中，点卡片右上角红框里的按钮就能复制。

![向建库的 Agent 索要 Who-am-I 提示词。回复中的卡片已填好私人仓库地址，红框标出了卡片右上角的复制按钮。](assets/faq/chatgpt-get-prompt.png)

**第二步**　打开 ChatGPT 网页版或桌面端。如果仓库放在 GitHub，先按上面第 1 条授权 ChatGPT 访问它。点左下角的头像，在弹出的菜单里选 **Settings（设置）**。

![ChatGPT 头像菜单，红框标出了 Profile 下方的 Settings。](assets/faq/chatgpt-settings-menu.png)

**第三步**　点左侧的 **Personalization（个性化）**，在右侧找到 **Custom instructions（自定义指令）**。点 **ChatGPT** 这一行最右边的 **Edit（编辑）**。如果提示启用，点「启用」。

![设置页左侧的 Personalization 和右侧 ChatGPT 这一行已用红框标出。Edit 在这一行的最右侧。](assets/faq/chatgpt-personalization.png)

**第四步**　把刚才复制的提示词粘贴到页面顶部的大输入框里。如果已有其他指令，就在末尾另起一行。点右上角的 **Save（保存）**。

![ChatGPT 自定义指令编辑页，红框标出了 Nickname 上方的大输入框和右上角的 Save。](assets/faq/chatgpt-instructions-editor.png)

想试试有没有生效，可以新开一个对话，不贴仓库地址，直接问一件之前记过的事，看看 ChatGPT 能不能找到那条笔记的原文。

**5. 如何把文件存到 Google Drive？**

连接 **Google Drive**，允许 Agent 读写文件。把文件发给它，告诉它「把原件存到我的 Google Drive，链接记在这件事的笔记里」。以后说起这件事，接入同一份 Who-am-I 且能访问这份文件的 Agent 就能找到原件。

只记得年份或材料名称时，打开个人库的[原件索引](indexes/documents.md)，就能按类别找文件和相关笔记。

## 许可协议

Who-am-I 采用 [The Shop](https://github.com/the-shop/mitnc/blob/v1.1/LICENSE) 发布的 [MIT + No Capture License (MITNC-1.1)](https://github.com/EricFeng9/whoami/blob/main/LICENSE)，标识为 `LicenseRef-MITNC-1.1`。这是一份源码可用许可证，授权限制详见第 2 条。

复制或分发框架时，请保留 `LICENSE` 文件。
