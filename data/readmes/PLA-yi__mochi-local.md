<p align="center">
  <img src="assets/hero-mark.svg" width="292" alt="Mochi Local">
</p>

<p align="center">在 Mac 上查原文、写文章、做图文和短片。</p>

<p align="center">
  <a href="docs/crawler.md"><picture><source media="(max-width: 600px)" width="408" srcset="assets/hero-crawler-small.svg"><img src="assets/hero-crawler.svg" width="49%" alt="爬虫 Harness · 找到原文，核对引文和出处"></picture></a>
  <a href="docs/harness.md"><picture><source media="(max-width: 600px)" width="408" srcset="assets/hero-creative-small.svg"><img src="assets/hero-creative.svg" width="49%" alt="创作 Harness · 带着资料写稿，选中一页单独改"></picture></a>
</p>

<p align="center">
  <a href="https://github.com/PLA-yi/mochi-local/releases/download/v0.2.0/Mochi-Local-0.2.0-mac-arm64.dmg"><img src="assets/desktop-zh.svg" width="140" alt="下载桌面版 · DMG · macOS 13+"></a>
  <a href="https://github.com/PLA-yi/mochi-local/releases/download/v0.2.0/Mochi-Local-Web-0.2.0-mac-arm64.zip"><img src="assets/browser-zh.svg" width="140" alt="下载本地网页版 · ZIP · macOS 13.5+"></a>
</p>

<p align="center">
  Apple 芯片 · <a href="https://github.com/PLA-yi/mochi-local/releases/tag/v0.2.0">v0.2.0</a> · <a href="docs/installation.md">安装说明</a> · <a href="README.en.md">English</a>
</p>

---

<a id="crawler"></a>

## 爬虫 Harness

从月球轨道拍下第一张地球照片的，真是阿波罗 8 号吗？

- **1966 年 8 月 23 日**　[月球轨道器 1 号](https://science.nasa.gov/resource/first-lunar-earthrise-old-and-new/)首次从月球轨道拍下地球。
- **1968 年 12 月 24 日**　[阿波罗 8 号](https://science.nasa.gov/resource/apollo-8s-iconic-earthrise/)首次载人绕月。比尔·安德斯在飞船上拍下了彩色的《地出》。

遇到这类具体问题，Mochi 会自己决定翻本地全文库还是顺着引用回读原文，也能换语种找反例。它会根据证据是否充分、搜索结果是否重复，决定继续补查还是停下来，把出处、原句和待查问题记进资料卡。

开启模型分工后，轻量模型负责常规搜集。遇到会改变结论的分歧，Mochi 可以请主模型复核。

> 我们故意给 1966 年的摘录配上了 1968 年的链接。Mochi 提示「对应原文的已读部分没有这句原话」。它只核对已读片段，漏读或概括走样仍要作者把关。

[爬虫设计](docs/crawler.md) · [错引记录](examples/earthrise/checks.json) · [补读实测](docs/validation.md#一次来源抽样)

<a id="harness"></a>

## 创作 Harness

查回来的资料卡留在项目里，随时能核对原句和日期。「每页只讲一件事」这类长期偏好按需读取，「这次做三页」只管眼下这篇。

> 第二页的开头改短一点，署名留着。

选中第二页，把这句话发给 Mochi，就能单独预览改过的这一页。不满意，还可以撤销本轮记录的文件修改。

<p align="center">
  <a href="examples/earthrise/01.jpg"><img width="32%" src="examples/earthrise/01.jpg" alt="封面。地出，从月球轨道看地球，谁按下了第一次快门？"></a>
  <a href="examples/earthrise/02.jpg"><img width="32%" src="examples/earthrise/02.jpg" alt="1966 年，月球轨道器 1 号拍下地球。"></a>
  <a href="examples/earthrise/03.jpg"><img width="32%" src="examples/earthrise/03.jpg" alt="1968 年，阿波罗 8 号首次载人绕月。"></a>
</p>

这组《地出》的网址、摘录、文案和版式都由人提供，未调用外部模型，只跑了抓取、错引核对和导出。另一次改稿测试里，我们把 1966 年那句设为保留句，只写安德斯的短稿被标出 1 处遗漏。补回原句，检查通过。

[创作工具](docs/harness.md) · [测试与影像署名](examples/earthrise/README.md) · [试做这组图](examples/earthrise/README.md#自己试一次)

---

## 地图和海鸟

周六下午走进街角书店，本来只想买一本地图，出门时手里却多了一本讲海鸟的书。

<p align="center">
  <a href="https://raw.githubusercontent.com/PLA-yi/mochi-local/main/examples/bookshop/bookshop.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/studio-still.webp">
      <img src="assets/studio-demo.webp" width="100%" alt="Mochi 剪辑台与书店短片预览。点击打开 12 秒有声原片。">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://raw.githubusercontent.com/PLA-yi/mochi-local/main/examples/bookshop/bookshop.mp4"><strong>有声原片 12 秒</strong></a> · <a href="docs/bookshop.md">制作手记</a> · <a href="docs/features.md">功能地图</a>
</p>

这件事是虚构的，我们拿它看同一条线索在不同载体里怎么换节奏。放进长文里，它是一段慢悠悠的开场。拆成四张小红书图文，得落成三个具体的逛店动作。剪进 12 秒竖屏短片，就只剩四个三秒镜头，多余的铺垫一句都放不下。

<p align="center">
  <a href="examples/bookshop/wechat.png"><img width="32%" src="assets/article-zh.webp" alt="阅读公众号长图"></a>
  <a href="docs/bookshop.md#一组图文每页给一个动作"><img width="32%" src="assets/carousel-zh.webp" alt="查看四张小红书图文"></a>
  <a href="https://raw.githubusercontent.com/PLA-yi/mochi-local/main/examples/bookshop/bookshop.mp4"><img width="32%" src="assets/film-zh.webp" alt="播放竖屏短片"></a>
</p>

<p align="center"><a href="examples/bookshop/article.md">读文字原稿</a> · <a href="examples/bookshop/">图文原图</a> · <a href="assets/timeline.png">看分镜</a></p>

书店示例全部使用预先准备好的文案、动画和配乐，在 Mochi Local v0.1.0 里完成排版、渲染和导出。

---

## 从哪里开始

- 手头只有问题或链接，先在[首页助手](assets/home.png)和[选题广场](assets/research.png)查出处。
- 手里已经有稿子，直接进[长文编辑器](assets/writing.png)看公众号和 X 版式，或者去[画布](assets/cards.png)上[微调图文](assets/cards-tune.png)。
- 带着截图或参考片来做视频，先整理[素材库](assets/materials.png)，再去[剪辑台](assets/book-preview.png)对字幕和配音。

其余功能位置和实测情况整理在[功能地图](docs/features.md)与[版本实测](docs/validation.md)。

## 下载与首次启动

> **安装前请读**　两个版本均在 Mac 本地运行，作品与设置分开保存。安装包未经 Apple 公证，请先[核对来源与文件校验值](docs/installation.md)。升级前请备份作品并退出旧版。

**[v0.2.0 新功能](https://github.com/PLA-yi/mochi-local/releases/tag/v0.2.0)**　用截图和旁白[制作产品宣传片](docs/features.md#做一支产品宣传片)。改一句台词，后面的镜头、声音和字幕会跟着调整。

| 版本 | 适用系统 | 启动方式 | 校验 |
| --- | --- | --- | --- |
| [Mac 桌面版 · 148 MB](https://github.com/PLA-yi/mochi-local/releases/download/v0.2.0/Mochi-Local-0.2.0-mac-arm64.dmg) | Apple 芯片，macOS 13+ | 打开 DMG，拖入「应用程序」 | [SHA-256](https://github.com/PLA-yi/mochi-local/releases/download/v0.2.0/Mochi-Local-0.2.0-mac-arm64.dmg.sha256) |
| [本地网页版 · 66 MB](https://github.com/PLA-yi/mochi-local/releases/download/v0.2.0/Mochi-Local-Web-0.2.0-mac-arm64.zip) | Apple 芯片，macOS 13.5+ | 完整解压 ZIP，双击「启动 Mochi.command」 | [SHA-256](https://github.com/PLA-yi/mochi-local/releases/download/v0.2.0/Mochi-Local-Web-0.2.0-mac-arm64.zip.sha256) |

手动编辑可以直接开始。使用 AI 时，在「设置 → AI 模型」连接自己的服务，相关调用可能产生费用。部分导出需要 Chrome，视频工具首次使用时单独安装。

[安装与常见问题](docs/installation.md)　·　[安装包实测](docs/validation.md)　·　[所有版本](https://github.com/PLA-yi/mochi-local/releases)

<details>
<summary><strong>架构说明、服务与数据边界</strong></summary>

展开查看架构图和实例，也可以直接读 [爬虫 Harness](docs/crawler.md) · [创作 Harness](docs/harness.md) · [记忆系统](docs/memory.md) · [系统架构](docs/architecture.md)。

<details>
<summary><strong>创作助手如何理解要求、修改作品和撤销操作</strong></summary>

**“把这篇书店随笔改成四张小红书卡片，保留手写推荐卡的原话。”** 这句话里有目标、素材和一条不能改的约束。Mochi 负责把它们交给模型，并让模型拿到每次工具执行的结果。

![Harness 架构图。作者指令、项目资料和偏好进入项目任务。模型按需调用检索、编辑、构建和检查工具，读取结果后继续处理，作者最后审阅或撤销。](assets/agent-loop.png)

1. **准备上下文。** 项目任务接收选区、当前版本、资料和本篇约定。按作品类型与当前阶段提供工具，长文可以按章节改写，卡片可以逐页预览。
2. **执行并回看。** 模型决定下一步。Mochi 读取项目、查找素材、写入修改，把结果或错误返回给模型。发现文字溢出时，可以只改那一页再渲染。
3. **让作者接手。** 在本机服务运行期间，刷新页面后仍能查看任务进度。作者可以中途补充要求、停止任务，或撤销被记录的文件修改。已发生的外部调用和费用不会随撤销退回。

[深入了解任务状态、工具调用、审读与撤销](docs/harness.md)

</details>

<a id="memory"></a>
<details>
<summary><strong>记忆如何区分长期偏好与本篇要求</strong></summary>

**“我的卡片每页只讲一件事”** 可以跨作品复用。**“这次只做四页”** 留在当前项目。两条要求进入下一次创作的方式不同。

![记忆架构图。作者明确指令和待确认的修改样本分开处理。根页、分支和叶页按层级存储，当前任务只补读相关原则和例子。](assets/memory-flow.png)

- **写入。** 作者可以明确要求记住、改写或忘掉一条偏好。手改对照和复盘发现的候选先交给作者判断，采纳后才作为偏好使用。
- **存储。** 记忆树以本地 Markdown 页面组织。「关于你」记录作者与读者，分支保留主题摘要，具体页面存放原则、理由和修改前后的例子。
- **召回。** 先取作者信息和本篇约定，再按任务关键词与体裁找相关页面。写卡片时可以取用版式偏好，文章里的一次措辞修改不会自然变成所有视频的规则。

[查看六类记忆、检索示例和管理界面](docs/memory.md)

</details>

<details>
<summary><strong>爬虫如何从标题找到正文，生成选题推荐</strong></summary>

**同一条资讯有三种进度。** 来源返回了标题，正文可能还在队列里，选题推荐则还要经过聚合和筛选。把三者分开，才能判断问题出在哪一步。

![爬虫架构图。来源调度和增量读取先保存线索，后台分站补读正文。SQLite FTS5 支撑检索，后台线程聚合事件并排序，失败来源独立等待重试。](assets/crawler-engine.png)

- **按来源调度。** 定时巡检与手动刷新共用进行中的请求。支持条件请求的来源可以跳过未变化内容，失败来源单独退避，不用等所有来源结束才看到更新。
- **按网站补读。** 后台最多同时处理三个站点，同一站点依次读取。限流时记录下次可重试时间。正文、部分内容、公开摘录和仅有链接的记录分别处理。
- **搜索与推荐分开。** SQLite FTS5 检索标题、摘要和已取得的正文。另一条路径在后台线程归并同一事件的不同来源，供选题广场排序。

**一次抽样实测**　6 个公开来源返回 66 条线索。其中近 14 天的 63 条里，39 条随订阅带有正文，首轮后台补读又取回 24 条。两次重启后仍有 63 条带正文记录。该计数按本地入库状态统计，未逐字比对原网页，也不代表全部来源的长期覆盖率。

[查看调度、补读策略和排障步骤](docs/crawler.md) · [查看测试口径和复现方法](docs/validation.md)

</details>

<a id="system"></a>
<details>
<summary><strong>哪些数据留在 Mac，哪些会发给服务商</strong></summary>

![系统架构图。Electron 界面与命令行共用本地工作台。作品、素材、设置与索引保存在本机，按需连接公开信息源、模型和下载服务。](assets/system-map.png)

桌面端和命令行共用项目与数据目录。你可以直接编辑本地作品。抓取、联网搜索与远程 AI 功能会连接对应服务，相关文本、素材和偏好可能发给你配置的服务商。部分图文导出依赖 Chrome，视频工具首次使用时单独安装。

[系统组件、存储位置和联网边界](docs/architecture.md)

</details>

</details>

---

本仓库提供安装包、使用指南和示例，应用源码未公开。GitHub 自动生成的 Source code 压缩包只包含本仓库的公开文件。

[报告问题](https://github.com/PLA-yi/mochi-local/issues/new?template=bug.yml)　·　[提出建议](https://github.com/PLA-yi/mochi-local/issues/new?template=feature.yml)　·　[English](README.en.md)
