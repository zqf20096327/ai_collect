<p align="center">
  <img src="assets/hero-mark.svg" width="292" alt="Mochi Local">
</p>

<p align="center">在自己的电脑上查原文、写文章、做图文和短片。</p>

<p align="center">
  <a href="docs/crawler.md"><picture><source media="(max-width: 600px)" width="408" srcset="assets/card-crawler-zh-small.svg"><img src="assets/card-crawler-zh.svg" width="32.9%" alt="爬虫 Harness。找到原文，逐字核对引文，证据不够就换个找法。"></picture></a>
  <a href="docs/harness.md"><picture><source media="(max-width: 600px)" width="408" srcset="assets/card-creative-zh-small.svg"><img src="assets/card-creative-zh.svg" width="32.9%" alt="创作 Harness。带着你的原话写稿排版，改到哪一页当场看得见。"></picture></a>
  <a href="docs/film.md"><picture><source media="(max-width: 600px)" width="408" srcset="assets/card-film-zh-small.svg"><img src="assets/card-film-zh.svg" width="32.9%" alt="特效剪辑 Harness。画面和动作都写成代码，导出前逐帧审一遍。"></picture></a>
</p>

<p align="center">
  <a href="https://github.com/PLA-yi/mochi-local/releases/download/web-v0.3.0/Mochi-Local-Web-0.3.0-mac-arm64.zip"><img src="assets/mac-zh.svg" width="140" alt="下载 Mac 版 · ZIP · Apple 芯片，macOS 13.5+"></a>
  <a href="https://github.com/PLA-yi/mochi-local/releases/download/web-v0.3.0/Mochi-Local-Web-0.3.0-win-x64.zip"><img src="assets/windows-zh.svg" width="140" alt="下载 Windows 版 · ZIP · Windows 10 / 11"></a>
</p>

<p align="center">
  Mac（Apple 芯片）· Windows 10 / 11 · <a href="https://github.com/PLA-yi/mochi-local/releases/tag/web-v0.3.0">0.3.0</a> · <a href="docs/installation.md">安装说明</a> · <a href="README.en.md">English</a>
</p>

---

## 模型决定怎么做，工作台守住事实

三个 Harness 管三件不同的事，骨架是同一副。去哪查、讲什么、怎么拍，都由模型定。工作台替它执行，把结果量成事实交回去。模型停下以后走哪条路，工作台只看事实，不评好坏。

<p align="center"><picture><source media="(max-width: 600px)" srcset="assets/harness-loop-zh-small.svg"><img src="assets/harness-loop-zh.svg" width="100%" alt="你说要什么，模型决定怎么做，工作台执行后量出事实再交回模型。模型停下以后有六种走向：接着做、改错、请人看会回到模型，等你回答、收工、说明情况会交给你。"></picture></p>

| | 爬虫 | 创作 | 特效剪辑 |
| --- | --- | --- | --- |
| **模型决定** | 去哪找，用什么语言，何时够 | 讲什么，分几页，怎么排 | 怎么讲，怎么拍，切多快 |
| **工作台量** | 新链接几条，重读多少字 | 字放不放得下，图在不在 | 字出画、叠住、太小、来不及读 |
| **底线** | 引文要逐字出现在原文里 | 指定的句子丢了就不写入 | 黑屏、断声、停住 5 秒要改 |
| **旁观者** | 复核，看不到助手怎么想 | AI 读者，只看得到成品 | 观众，只看得到画面和字幕 |

图里的六种走向用在图文和视频上。查资料时，补不补查看复核结果。长文落稿后，下一步由你定。

---

## 同一个问题，走一遍三个 Harness

> 第一张从月球轨道拍到的地球照片，是谁拍的？

很多人会答 1968 年阿波罗 8 号的《地出》。它更出名，但月球轨道器 1 号早两年就拍到了。下面的资料、图文和短片，都从这个问题出来。

<a id="crawler"></a>

### 爬虫 Harness　先把话查实

<p align="center"><a href="docs/crawler.md"><picture><source media="(max-width: 600px)" srcset="assets/harness-crawler-zh-small.svg"><img src="assets/harness-crawler-zh.svg" width="100%" alt="找、读、核、记四类工具，共 19 件，每一类都交回量出来的事实。下方是三次引文核对：配对的档案通过，换错的档案和截掉「不再」的摘录不通过。"></picture></a></p>

- **查到哪算够，它自己判断。** 每查一批，工作台都报一次账：几条链接是新的，多少字是重读的，哪几页没打开。
- **引文逐字核对。** 摘录要在这一轮读过的原文里一字不差地找到。我们故意把 1966 年那句配上 1968 年的链接，它回「对应原文的已读部分没有这句原话」。
- **难题才请主模型。** 日常搜集交给轻量模型。碰到会改变结论的分歧，它可以把这一处交给主模型，问完再接着查。这一项要看接入方式是否支持。
- **后台一直在收。** 85 个来源按各自的节奏更新，正文补进本机全文库。提问时，这也是一处可以翻的地方。

逐字对上，只说明这句话在读过的那一段里。概括有没有走样，仍要你把关。

**[拆解爬虫 Harness](docs/crawler.md)**　·　[两份档案和检查记录](examples/earthrise/README.md)

<a id="harness"></a>

### 创作 Harness　改到哪，当场看得见

> 第二页的标题改直接一点，1966 年那句原话留着。

<p align="center"><a href="docs/harness.md"><img src="assets/cards-live-earthrise.webp" width="100%" alt="图文边改边看。中间停在正在改的第二页，标题已经换成「无人探测器先到了」。右侧列出标题和正文从什么改成了什么，1966 年那句原话没有动。"></a></p>

一句话发出去，画面翻到正在改的那一页。模型还没写完，新的版面已经排了出来，哪几个字从什么改成了什么，逐处列在旁边。不满意，可以看原来的，也可以撤销这一轮。

<p align="center"><a href="docs/harness.md"><picture><source media="(max-width: 600px)" srcset="assets/harness-creative-zh-small.svg"><img src="assets/harness-creative-zh.svg" width="100%" alt="做一组图文的五步：存下原话、模型动手、浏览器里量、AI 读者看、逐句对原话。下方表格说明，AI 读者只看得到成品画面，看不到你的原话、资料、上一版和对话。"></picture></a></p>

- **你的原话单独存。** 对话长了，早先的内容会被挤掉。你说过的要求另存一份，每一轮都放在最前面，验收时也拿它逐句对。
- **读者不知道你想讲什么。** AI 读者只拿到成品，说自己看懂了什么、会不会点开。他的意见和你的要求冲突时，听你的。
- **不能丢的话，丢了就不写入。** 重写长文时可以指定保留句。新稿里少了这句，现稿不动。
- **记忆要你点头。** 你说「记住」的立刻生效。它自己归纳出来的，先放在待确认里。

<p align="center">
  <a href="examples/earthrise/01.jpg"><img width="32%" src="examples/earthrise/01.jpg" alt="封面。地出，从月球轨道看地球，谁按下了第一次快门？"></a>
  <a href="examples/earthrise/02.jpg"><img width="32%" src="examples/earthrise/02.jpg" alt="1966 年，月球轨道器 1 号拍下地球。"></a>
  <a href="examples/earthrise/03.jpg"><img width="32%" src="examples/earthrise/03.jpg" alt="1968 年，阿波罗 8 号首次载人绕月。"></a>
</p>

**[拆解创作 Harness](docs/harness.md)**　·　[记忆怎么分层](docs/memory.md)　·　[51 套图文模板](assets/cards-templates.png)

<a id="film"></a>

### 特效剪辑 Harness　动作写成代码，量过再交

<p align="center">
  <a href="https://raw.githubusercontent.com/PLA-yi/mochi-local/main/examples/earthrise/earthrise.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/earthrise-still-zh.webp">
      <img src="assets/earthrise-zh.webp" width="100%" alt="《地出》短片。地球从月面后面升起，胶片倒回 1966 年，照片一条条扫出来，最后两个地球并成一个。点击打开 21 秒有声原片。">
    </picture>
  </a>
</p>

<p align="center"><a href="https://raw.githubusercontent.com/PLA-yi/mochi-local/main/examples/earthrise/earthrise.mp4"><strong>有声原片 21 秒</strong></a> · <a href="examples/earthrise/README.md#做成短片">这条片子怎么做的</a></p>

地球从月面后面升起，胶片倒回两年，1966 年的照片一条条扫出来。这里没有片型和镜头库可选，每个镜头都是一份单独写的代码，动作可以精确到帧，也可以只改其中一镜。

<p align="center"><a href="docs/film.md"><picture><source media="(max-width: 600px)" srcset="assets/harness-film-zh-small.svg"><img src="assets/harness-film-zh.svg" width="100%" alt="《地出》短片的真实时间线。模型写 6 个镜头、11 处动作和 10 声音效。工作台量版面取 46 帧，给观众看 24 张，导出审片过全部 639 帧。"></picture></a></p>

- **动作挂在台词上。** 模型写下哪个词该触发哪个动作，时间由程序去算。台词改了，画面和音效一起挪。
- **每块字都量。** 约每半秒取一帧，量字有没有出画、被挡、叠住、太小、来不及读，一共十类。下面两镜是我们故意弄坏的，框是它量出来的位置。
- **导不出来，不算做完。** 黑屏、该有声音的地方没声音、整屏 5 秒以上一动不动，收工前就会被退回去改。
- **请一位没看过思路的观众。** 他只拿到截图和字幕，说自己记住了什么、会在哪里划走。要是改着改着拿掉了你要讲的内容，工作台会指出来。
- **拉片，学别人的手法。** 贴一条链接，工作台逐帧量出每一刀怎么切，模型看过再写成一条条手法，留着下次用。

<p align="center"><a href="docs/film.md#每块字都量"><picture><source media="(max-width: 600px)" srcset="assets/film-measured-zh-small.webp"><img src="assets/film-measured-zh.webp" width="100%" alt="故意弄坏的两镜。左边标出两行字叠在一起，一行字只有 24 像素。右边标出对比度 1.32 的淡字，以及右边出画 299 和 230 像素的两行。"></picture></a></p>

**[拆解特效剪辑 Harness](docs/film.md)**　·　[剪辑台长什么样](assets/film-studio.webp)　·　[拉片的结果页](assets/film-study.webp)

---

《地出》的网址、摘录、文案、版式和画面代码都是事先写好的，运行时没有调用外部模型。抓取、核对、排版、量测、审片和导出由 Mochi 完成。[实测范围](docs/validation.md)

## 下载与首次启动

> **安装前请读**　两个版本都只在自己的电脑上运行。安装包没有 Apple 公证，也没有微软签名，请先[核对来源与文件校验值](docs/installation.md)。升级前请备份作品。

| 版本 | 适用系统 | 启动方式 | 校验 |
| --- | --- | --- | --- |
| [Mac 版 · 775 MB](https://github.com/PLA-yi/mochi-local/releases/download/web-v0.3.0/Mochi-Local-Web-0.3.0-mac-arm64.zip) | Apple 芯片，macOS 13.5+ | 完整解压 ZIP，双击「启动 Mochi.command」 | [SHA-256](https://github.com/PLA-yi/mochi-local/releases/download/web-v0.3.0/Mochi-Local-Web-0.3.0-mac-arm64.zip.sha256) |
| [Windows 版 · 69 MB](https://github.com/PLA-yi/mochi-local/releases/download/web-v0.3.0/Mochi-Local-Web-0.3.0-win-x64.zip) | Windows 10 / 11，64 位 | 全部解压缩，双击「启动 Mochi.cmd」 | [SHA-256](https://github.com/PLA-yi/mochi-local/releases/download/web-v0.3.0/Mochi-Local-Web-0.3.0-win-x64.zip.sha256) |

Mac 版带齐了出图和做视频要用的工具，所以比较大。Windows 版能写文章、做图文、看选题，还不能做视频和拉片，出图用电脑上的 Edge 或 Chrome。

手动编辑可以直接开始。使用 AI 时，在「配置 AI 模型」连接自己的服务，相关调用可能产生费用。桌面版最后一版是 [v0.2.0](https://github.com/PLA-yi/mochi-local/releases/tag/v0.2.0)。

## 继续读

| 想知道什么 | 去哪看 |
| --- | --- |
| 每个 Harness 怎么运转，底线在哪 | [爬虫](docs/crawler.md) · [创作](docs/harness.md) · [特效剪辑](docs/film.md) |
| 一条偏好怎么记下、怎么忘掉 | [记忆系统](docs/memory.md) |
| 什么留在本机，什么会发给服务商 | [系统架构](docs/architecture.md) |
| 某个功能在哪里 | [功能地图](docs/features.md) |
| 测过什么，没测什么 | [安装包实测](docs/validation.md) |
| 另一个完整案例 | [一篇书店随笔的三种成品](docs/bookshop.md) |

作品、素材和设置都存在本机。抓取、联网搜索和远程模型会连接对应服务，相关文本、素材和偏好可能发给你配置的服务商。

---

本仓库提供安装包、使用指南和示例，应用源码未公开。GitHub 自动生成的 Source code 压缩包只包含本仓库的公开文件。

[更新记录](https://github.com/PLA-yi/mochi-local/releases)　·　[报告问题](https://github.com/PLA-yi/mochi-local/issues/new?template=bug.yml)　·　[提出建议](https://github.com/PLA-yi/mochi-local/issues/new?template=feature.yml)　·　[English](README.en.md)
