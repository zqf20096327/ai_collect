<p align="center"><img src="docs/images/hikabase.png" width="88" alt="Hikabase"></p>

# Hikabase

本地优先的 AI 笔记、白板与阅读器。把 PDF、EPUB、RSS 和网页带进收件箱，把值得留下的内容存成卡片，再在白板上连起想法。笔记保存在本机；AI、云备份和同步按需连接。

**简体中文** ｜ [English](#english)

[下载安装包](https://github.com/atlas-comstock/hikabase-public/releases)　·　[官网](https://hikabase.hika.fyi)　·　[网页版](https://app.hika.fyi)　·　[更新日志](https://github.com/atlas-comstock/hikabase-public/blob/master/CHANGELOG.md)　·　[问题反馈](https://github.com/atlas-comstock/hikabase-public/issues)

<img src="docs/images/board-zh.webp" alt="白板上用连线连接的卡片：街道的夏天">

| 预测：概率随观察更新 | AI 会话：围绕一张卡片提问 |
| --- | --- |
| <img src="docs/images/predictions-zh.webp" alt="预测页面：初始概率 65%，修订为 72%，下方是判断历史"> | <img src="docs/images/chat-zh.webp" alt="AI 会话页面：用户提问，回答带线索和关联卡片"> |

## 下载

| 平台 | 文件 | 说明 |
| --- | --- | --- |
| macOS（Apple Silicon） | `Hikabase-<版本>-mac-arm64.zip` | 解压后把 Hikabase 拖到「应用程序」。当前安装包未签名、未公证，首次打开请右键点击图标选「打开」。 |
| Windows（x64） | `Hikabase-<版本>-windows-x64.exe` | 单用户安装包，按提示安装。未签名版本，Windows 可能弹出安全提示。 |
| 网页版 | [app.hika.fyi](https://app.hika.fyi) | 无需安装，数据保存在浏览器本地；桌面版功能更完整。 |

每个 Release 都附带 `SHA256SUMS`，可以校验下载文件是否完整：

```sh
shasum -a 256 -c SHA256SUMS
```

## 第一次打开

1. 选择界面语言（简体中文 / English）、主题和阅读字号。AI 可以稍后在「设置」里配置。
2. 从收件箱导入一本 PDF 或 EPUB、订阅一个 RSS 源，或者直接新建一张卡片。
3. 阅读时选中重要段落，把它高亮或存成卡片；把相关的几张卡片放进同一张白板。

## 主要功能

### 收件箱与阅读

- **文件**：导入 PDF、EPUB，弹窗阅读，查看目录，在正文上高亮、划线、写批注，并从笔记回到原文出处。
- **RSS**：订阅和管理来源，按来源、关键词或未读状态筛选；支持稍后读、归档和清理。阅读中可高亮、另建卡片或围绕选段提问。
- **网页与微信文章**：保存为卡片后在应用内阅读可提取的正文，并能回到原始链接。
- **定期阅读**：按设置的主题和频率生成带原文链接的阅读简报，也可以手动运行。
- **AI 会话**：从一个问题或一份资料开始独立会话，重要回答、选段和图表可以存成卡片。

### 卡片与白板

- **卡片编辑**：富文本、Markdown 输入、嵌套列表、待办、引用、代码块和表格；支持图片、音频和附件，LaTeX 公式与 Mermaid 图表。
- **引用与整理**：链接或嵌入已有卡片，查看反向链接和卡片所在白板。卡片库支持搜索、多选、排序和保存筛选组合；标签库支持自定义属性和 CSV 导出。
- **白板**：卡片、文件、文字、思维导图、分区和子白板自由摆放，可添加连线和手写笔迹。同一张卡片可以放在多张白板上共用正文。
- **日记与待办**：按日期记录，用日历回看；卡片和日记里的待办可以在收件箱统一处理。
- **本地 Markdown**：直接打开 `.md` / `.markdown` 文件，用卡片编辑器修改后存回原文件。

### AI 学习与研究

- 以选中文字、整张卡片、白板上多张卡片，或 PDF、网页、RSS 正文作为上下文提问。
- 回答可以继续追问，也可以生成概念关系图、分类图、推理图和四象限图，并保存为卡片。
- 连接方式自选：本机的 Codex CLI、Claude Code 或 Pi，或兼容的模型 API。通过 MCP 可以把工作区接给支持该协议的客户端。

### 预测与复盘

为一个能明确判断的事件设置截止日期、判断标准和概率，之后追加观察、修订概率。到期后标记结果，用 Brier Score 和概率区间图对比初始判断、最后一次修订与实际结果。

## 本地优先

- 笔记、附件索引、版本历史和恢复快照保存在本机 SQLite；附件按 SHA-256 存为不可变文件。默认目录：macOS 为 `~/Library/Application Support/Hikabase`，Windows 为 `%APPDATA%\Hikabase`。
- 可以完全不联网、不登录、不配置 AI 也能使用全部本地功能。
- AI 请求使用你自己配置的服务和密钥，密钥保存在本机私有文件中，不进入备份归档。
- 云备份是可选项，按设备单独暂停。

## 导入、导出与备份

- **导入**：Obsidian 文件夹、Notion 的 Markdown & CSV 导出、Markdown / 纯文本文件，以及 Heptabase 工作区备份。
- **导出**：Markdown 和原始附件，或包含版本历史与附件的完整工作区 ZIP。
- **恢复**：恢复完整备份前会先保留本地恢复副本；主库损坏时可以确认后从恢复副本恢复。

## 授权

- 桌面版新用户可试用 14 天，无需绑卡，不需要账号。试用到期后仍可阅读、复制和导出，编辑变为只读。
- 到期后可以订阅 Pro，或激活永久授权。已有永久授权继续有效。
- **创始用户计划**：限量 1,000 份，使用 v1.0.0 或更高版本，在「设置 → 授权」输入 HIKA 开头的激活码。每码可登记 3 台电脑，首次激活需联网，之后可以离线使用。云服务需单独开通。

### 长期使用承诺

如果有一天 Hikabase 停止运营，我们会发布一个无需联网激活的最终桌面版。换了电脑也能继续阅读、编辑和导出自己的笔记。

## 系统要求与已知限制

- macOS 安装包目前只提供 Apple Silicon 版本，且未签名、未公证。
- Windows 版本为 x64 未签名安装包，尚未做 Windows 11 客户端、输入法和高分屏的完整验证。
- 目前没有自动更新服务器，新版本需手动下载安装。
- 网页版使用浏览器本地存储，与桌面版的工作区互相独立。

## 反馈

- 问题、建议和功能需求请开 [Issue](https://github.com/atlas-comstock/hikabase-public/issues)，附上系统版本、Hikabase 版本和复现步骤。
- 涉及数据或安全的问题，请先通过 Issue 说明影响范围，不要在公开内容里粘贴私密笔记或个人密钥。

## 关于本仓库

本仓库只用于发布安装包和收集反馈，不包含应用源代码。Hikabase 为闭源商业软件，文档、截图和名称版权归 Hikabase 所有。第三方软件与字体许可随应用附带。版本变更见 [CHANGELOG.md](https://github.com/atlas-comstock/hikabase-public/blob/master/CHANGELOG.md)。

---

# English

A local-first reading and knowledge workspace for notes, whiteboards and AI. Bring PDFs, EPUBs, RSS feeds and web pages into an inbox, keep what matters as cards, and connect the cards on a whiteboard. Notes stay on your machine. AI, cloud backup and sync are optional.

[Download](https://github.com/atlas-comstock/hikabase-public/releases)　·　[Website](https://hikabase.hika.fyi)　·　[Web app](https://app.hika.fyi)　·　[Changelog](https://github.com/atlas-comstock/hikabase-public/blob/master/CHANGELOG.md)　·　[Issues](https://github.com/atlas-comstock/hikabase-public/issues)

<img src="docs/images/board-en.webp" alt="Cards connected by labelled arrows on a whiteboard: Summer on the street">

| Predictions: probability updated by observations | Chat: ask about a card |
| --- | --- |
| <img src="docs/images/predictions-en.webp" alt="A prediction page: 65% initially, revised to 72%, with judgment history"> | <img src="docs/images/chat-en.webp" alt="A chat page: a question with an answer, clues and related cards"> |

## Download

| Platform | File | Notes |
| --- | --- | --- |
| macOS (Apple Silicon) | `Hikabase-<version>-mac-arm64.zip` | Unzip and move Hikabase to Applications. The build is unsigned and not notarized, so right-click the icon and choose Open the first time. |
| Windows (x64) | `Hikabase-<version>-windows-x64.exe` | Per-user installer. Unsigned build, so Windows may show a security prompt. |
| Web | [app.hika.fyi](https://app.hika.fyi) | No install. Data stays in the browser and is separate from the desktop workspace. |

Each release includes `SHA256SUMS` so you can check the downloads:

```sh
shasum -a 256 -c SHA256SUMS
```

## First steps

1. Pick the interface language, theme and reading size. You can set up AI later in Settings.
2. Import a PDF or EPUB, subscribe to an RSS feed, or create a card.
3. Select a passage while reading, highlight it or save it as a card, then put related cards on a whiteboard.

## What it does

### Inbox and reading

- **Files**: import PDFs and EPUBs, read them in a window, follow the table of contents, highlight, underline and annotate, and jump back from a note to its source.
- **RSS**: subscribe to feeds, filter by source, keyword or unread state, keep for later, archive or clean up. Highlight, save a card or ask about a passage while reading.
- **Web and WeChat articles**: save a page as a card, read the extracted text in the app, and return to the original link.
- **Scheduled reading**: build briefs on the topics and schedule you set, with links to the sources, or run one on demand.
- **AI sessions**: start from a question or a source, keep the thread of a conversation, and save answers, selections and diagrams as cards.

### Cards and whiteboards

- **Card editor**: rich text, Markdown input, nested lists, todos, quotes, code blocks and tables, with images, audio and attachments, LaTeX math and Mermaid diagrams.
- **Linking and organising**: link or embed existing cards, see backlinks and the whiteboards a card sits on. The card library supports search, multi-select, sorting and saved filters; the tag library supports custom properties and CSV export.
- **Whiteboards**: place cards, files, text, mind maps, sections and child whiteboards, and draw connectors or freehand strokes. One card can appear on several whiteboards and share the same body.
- **Journals and todos**: write by date and browse with the calendar. Todos from cards and journals collect in the inbox.
- **Local Markdown**: open `.md` and `.markdown` files directly, edit them in the card editor and save back to the same file.

### AI study and research

- Ask with a selection, a whole card, several cards on a whiteboard, or the text of a PDF, page or feed item as context.
- Follow up on an answer, or ask for a concept map, classification, reasoning map or four-quadrant view, and save it as a card.
- Choose the connection: a local Codex CLI, Claude Code or Pi, or a compatible model API. MCP lets clients that support the protocol work with the workspace.

### Predictions and review

Set a deadline, a clear resolution rule and a probability for an event, then add observations and revisions. Resolve it when it is due and compare your first estimate, your last revision and the result with a Brier score and a probability chart.

## Local first

- Notes, attachment index, version history and recovery snapshots live in local SQLite. Attachments are stored as immutable files by SHA-256. Data directory: `~/Library/Application Support/Hikabase` on macOS, `%APPDATA%\Hikabase` on Windows.
- Every local feature works without an account, a network connection or a configured AI provider.
- AI requests use the service and key you configure. Keys stay in a private local file and are not included in backup archives.
- Cloud backup is optional and can be paused per device.

## Import, export and backup

- **Import**: Obsidian folders, Notion Markdown & CSV exports, Markdown and plain text files, and Heptabase workspace backups.
- **Export**: Markdown with original attachments, or a full workspace ZIP with version history and attachments.
- **Restore**: a local recovery copy is kept before a full backup restore, and a damaged main database can be restored from it after you confirm.

## Licensing

- New desktop users get a 14-day trial with no card and no account. When it ends, reading, copying and exporting still work and editing becomes read-only.
- After the trial you can subscribe to Pro or activate a permanent license. Existing permanent licenses keep working.
- **Founding user plan**: 1,000 codes. Use v1.0.0 or later, open Settings → License and enter a code that starts with HIKA. Each code covers 3 computers; the first activation on each computer needs a network connection, and local features keep working offline afterwards. Cloud services are separate.

### Long-term commitment

If Hikabase ever shuts down, we will release a final desktop build that needs no online activation. You keep reading, editing and exporting your notes on any computer.

## Requirements and limits

- The macOS build is Apple Silicon only and is unsigned and not notarized.
- The Windows build is an unsigned x64 installer. Windows 11 client behaviour, input methods and high-DPI screens are not fully verified yet.
- There is no auto-update server yet, so new versions are installed by hand.
- The web app keeps data in browser storage, separate from the desktop workspace.

## Feedback

- Open an [issue](https://github.com/atlas-comstock/hikabase-public/issues) with your OS, Hikabase version and the steps to reproduce.
- For anything involving data or security, describe the impact in the issue first and do not paste private notes or keys in public.

## About this repository

This repository publishes installers and collects feedback. It does not contain the application source. Hikabase is a closed-source commercial product; the documentation, screenshots and name are copyright Hikabase. Third-party software and font notices ship with the app. See [CHANGELOG.md](https://github.com/atlas-comstock/hikabase-public/blob/master/CHANGELOG.md) for version history.
