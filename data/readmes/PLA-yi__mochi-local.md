<p align="center">
  <img src="assets/creator-cover.png" width="100%" alt="Mochi Local · 一站式自媒体创作平台">
</p>

<h1 align="center">Mochi Local · 一站式 AI 自媒体创作平台</h1>

<p align="center">在 Mac 上聚合资讯、策划选题，把素材做成小红书图文、竖屏视频、微信公众号文章和 X 长文。</p>

<p align="center">
  <a href="https://github.com/PLA-yi/mochi-local/releases/download/v0.1.0/Mochi-Local-0.1.0-mac-arm64.dmg"><img src="assets/download.png" width="224" alt="下载 Mochi Local v0.1.0 安装包"></a><br>
  <b>v0.1.0</b>　·　Apple 芯片　·　macOS 13+　·　139 MB<br>
  <a href="docs/installation.md">安装与校验</a>　·　<a href="docs/features.md">功能地图</a>　·　<a href="docs/bookshop.md">作品案例</a>　·　<a href="docs/validation.md">实测报告</a>　·　<a href="README.en.md">English</a>
</p>

> 这个版本使用本地签名，尚未经过 Apple 公证。请先阅读[安装说明](docs/installation.md)。应用源码未公开，安装请选择 DMG。

## Mochi 怎么工作

[01　Agent Harness](#harness)　 /　 [02　记忆系统](#memory)　 /　 [03　爬虫架构](#crawler)　 /　 [04　系统总览](#system)

<a id="harness"></a>

### 01　Agent Harness · 从一句要求到可审阅的修改

**“把这篇书店随笔改成四张小红书卡片，保留手写推荐卡的原话。”** 这句话里有目标、素材和一条不能改的约束。Mochi 负责把它们交给模型，并让模型拿到每次工具执行的结果。

![Harness 架构图。作者指令、项目资料和偏好进入项目任务。模型按需调用检索、编辑、构建和检查工具，读取结果后继续处理，作者最后审阅或撤销。](assets/agent-loop.png)

1. **准备上下文。** 项目任务接收选区、当前版本、资料和本篇约定。按作品类型与当前阶段提供工具，长文可以按章节改写，卡片可以逐页预览。
2. **执行并回看。** 模型决定下一步。Mochi 读取项目、查找素材、写入修改，把结果或错误返回给模型。发现文字溢出时，可以只改那一页再渲染。
3. **让作者接手。** 在本机服务运行期间，刷新页面后仍能查看任务进度。作者可以中途补充要求、停止任务，或撤销被记录的文件修改。已发生的外部调用和费用不会随撤销退回。

[深入了解任务状态、工具调用、审读与撤销](docs/harness.md)

<a id="memory"></a>

### 02　记忆系统 · 区分长期偏好和单次要求

**“我的卡片每页只讲一件事”** 可以跨作品复用。**“这次只做四页”** 留在当前项目。两条要求进入下一次创作的方式不同。

![记忆架构图。作者明确指令和待确认的修改样本分开处理。根页、分支和叶页按层级存储，当前任务只补读相关原则和例子。](assets/memory-flow.png)

- **写入。** 作者可以明确要求记住、改写或忘掉一条偏好。手改对照和复盘发现的候选先交给作者判断，采纳后才作为偏好使用。
- **存储。** 记忆树以本地 Markdown 页面组织。「关于你」记录作者与读者，分支保留主题摘要，具体页面存放原则、理由和修改前后的例子。
- **召回。** 先取作者信息和本篇约定，再按任务关键词与体裁找相关页面。写卡片时可以取用版式偏好，文章里的一次措辞修改不会自然变成所有视频的规则。

[查看六类记忆、检索示例和管理界面](docs/memory.md)

<a id="crawler"></a>

### 03　爬虫架构 · 标题先入库，正文在后台补读

**同一条资讯有三种进度。** 来源返回了标题，正文可能还在队列里，选题推荐则还要经过聚合和筛选。把三者分开，才能判断问题出在哪一步。

![爬虫架构图。来源调度和增量读取先保存线索，后台分站补读正文。SQLite FTS5 支撑检索，后台线程聚合事件并排序，失败来源独立等待重试。](assets/crawler-engine.png)

- **按来源调度。** 定时巡检与手动刷新共用进行中的请求。支持条件请求的来源可以跳过未变化内容，失败来源单独退避，不用等所有来源结束才看到更新。
- **按网站补读。** 后台最多同时处理三个站点，同一站点依次读取。限流时记录下次可重试时间。正文、部分内容、公开摘录和仅有链接的记录分别处理。
- **搜索与推荐分开。** SQLite FTS5 检索标题、摘要和已取得的正文。另一条路径在后台线程归并同一事件的不同来源，供选题广场排序。

**一次抽样实测**　6 个公开来源返回 66 条线索。其中近 14 天的 63 条里，39 条随订阅带有正文，首轮后台补读又取回 24 条。两次重启后仍有 63 条带正文记录。该计数按本地入库状态统计，未逐字比对原网页，也不代表全部来源的长期覆盖率。

[查看调度、补读策略和排障步骤](docs/crawler.md) · [查看测试口径和复现方法](docs/validation.md)

<a id="system"></a>

### 04　系统架构 · 哪些留在 Mac 上，哪些需要联网

![系统架构图。Electron 界面与命令行共用本地工作台。作品、素材、设置与索引保存在本机，按需连接公开信息源、模型和下载服务。](assets/system-map.png)

桌面端和命令行共用项目与数据目录。你可以直接编辑本地作品。抓取、联网搜索与远程 AI 功能会连接对应服务，相关文本、素材和偏好可能发给你配置的服务商。部分图文导出依赖 Chrome，视频工具首次使用时单独安装。

[系统组件、存储位置和联网边界](docs/architecture.md)

## 一个选题，三种成品

书店里的一次偶遇，放在长文里是开场，放在小红书里是三个可以照做的动作，剪成短视频则用四个镜头讲完。点击下图查看由 Mochi 导出的 **12 秒竖屏样片**。

[![同一个书店选题的公众号排版、小红书封面和竖屏短片截图。点击打开 MP4。](assets/case-story.png)](https://raw.githubusercontent.com/PLA-yi/mochi-local/main/examples/bookshop/bookshop.mp4)

[阅读完整案例](docs/bookshop.md) · [公众号预览](examples/bookshop/wechat.png) · [小红书四张原图](examples/bookshop/) · [下载 MP4](https://raw.githubusercontent.com/PLA-yi/mochi-local/main/examples/bookshop/bookshop.mp4)

## 从哪里开始

| 我想做什么 | 打开这里 | 可以得到什么 |
| --- | --- | --- |
| 找选题、核对原文 | [选题广场](assets/research.png) | 事件、来源链接、可检索的原文片段 |
| 持续跟进产品和模型 | [产品跟踪与模型跟踪](docs/features.md) | 版本、公告与价格变化的时间线 |
| 拆解参考片、准备素材 | [素材库](assets/materials.png)与视频工具 | 可复用的图片、录屏和镜头参考 |
| 写文章、适配平台 | [长文编辑器](assets/writing.png) | 微信公众号与 X 两种排版 |
| 设计小红书图文 | [精修](assets/cards-tune.png)与[画布](assets/cards.png) | 逐页调整和整组导出 |
| 剪视频、调整音画 | [视频剪辑台](assets/book-preview.png) | 时间线、配音、图层、关键帧与 MP4 |

[完整功能地图和界面实拍](docs/features.md)　·　[安装与常见问题](docs/installation.md)　·　[版本发布](https://github.com/PLA-yi/mochi-local/releases/latest)　·　[反馈问题](https://github.com/PLA-yi/mochi-local/issues/new/choose)
