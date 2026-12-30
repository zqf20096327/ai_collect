# Zotero Assistant

**装一个顶十个 · Zotero × Obsidian × Word 端到端科研生产力引擎（Zotero 7–11 全能本地科研工作台）**

- **官网与下载**：https://za.hesperosai.com/download/
- **中文文档**：https://za.hesperosai.com/docs/
- **6 款免费在线科研工具箱**：https://za.hesperosai.com/tools/ （AI 假文献核验 / DOI 转 GB/T 7714 & BibTeX / SCI 期刊分区与 CCF 速查 / 文献综述对比矩阵 / PRISMA 2020 流程图 / Karpathy 知识库蓝图，免登录即开即用）
- **English Homepage & Free Tools**：https://za.hesperosai.com/en/ · https://za.hesperosai.com/en/tools/
- **适配版本**：**Zotero 7.0 – Zotero 11**（已支持 Zotero 10 / 11 多主窗口与新版架构）；本地桌面协同服务支持 **Windows 10/11（x64）** 与 **macOS（Apple Silicon M1–M4）**
- **最新公开版本**：`v5.0.1`
- **联系与反馈**：support@hesperosai.com

---

## 核心功能

### 免费版（Free · 永久免费，无需登录）
- **期刊指标与分区常亮列**：文献列表直显中科院分区（含 Top 标记）、JCR Q1–Q4、影响因子（IF）与计算机 CCF A/B/C 等级，支持 **EasyScholar 自定义数据集**、**本地知识库 JSON 导入导出**，并可在设置页**独立开关各列**（本地 SQLite 离线缓存，秒开不卡）。
- **纯 Rust 全能文献工具箱（一站替代 Jasminum / Zoplicate / Better BibTeX 基础 / Attanger / 撤稿体检）**：
  - 中文 CNKI / 万方 / 硕博论文题录解析与多级 PDF 大纲书签识别；
  - 三层智能去重与白名单（DOI / PMID / arXiv 忽略版本号 / ISBN 精确对齐、预印本→正式发表自动认主、中英文模糊匹配）；
  - 100% 合法 OA 全文瀑布补全（Unpaywall / OpenAlex / arXiv / Europe PMC / Semantic Scholar）；
  - 撤稿、关注声明（EoC）、勘误、PubPeer 同行质疑与中科院预警期刊诚信扫描；
  - 下载目录 PDF 智能匹配与安全废纸篓体检；
  - Live `.bib` / CSL-JSON 原子导出与 **GB/T 7714-2025** 一键快捷复制。
- **8 套永久免费 Obsidian 学术笔记模板**：采用双区无损合并机制，反复同步绝不覆盖你的手写想法与双链。
- **Zotero PDF 阅读流增强**：阅读器内置悬停引文/图表卡、`Alt+1..5` 阅读流标签、`Cmd/Ctrl+Shift+C` 快捷引文面板、划词双语翻译与学术生词本，以及阅读进度条与 Obsidian 同步状态列。
- **8 客户端一键 MCP 配置向导与 `<20ms` 中英混合本地检索**：一键检测并配置 Claude Desktop / Claude Code / Codex / Cursor / Windsurf / VS Code / Antigravity / WorkBuddy，支持毫秒级中英双语 BM25F 本地文献检索。
- **100% 本地硬盘存储**：不静默上传用户 PDF 全文与笔记。

### 专业版（Pro · 含 14 天全功能免费试用，无需提前绑卡）
- **24 套 Obsidian 学科模板商城（含 16 套 Pro 精品模板 + 自定义模板包 JSON 导入导出）**：覆盖临床循证医学（PICO / RCT）、计算机顶会复现、社科实证、人文法学、基金评审与卡片盒知识图谱。
- **Obsidian → 学术 Word (`.docx`) & LaTeX (`.tex + .bib`) 零 Pandoc 一键出版工作台**：告别 Better BibTeX + Zotero Integration + Templater + Pandoc + CSL 繁琐拼装，纯 Rust 原生 OOXML 引擎直接将含 `[@citekey]` 的 Markdown 草稿渲染为**中文学位论文规范**（黑体/宋体、1.5 倍行距、首行缩进、三线表、上标引文与 GB/T 7714-2025）或**英文顶刊排版**（APA 7 / IEEE / Nature / Vancouver / MLA 9）。
- **多智能体带页码精读**：接入本机已有 Claude Code / Codex / AntiGravity 或第三方 API，支持单 Agent 与多角色交叉挑刺，所有结论强制附带精确 PDF 原文页码跳转。
- **保留公式整篇双语对照 PDF**：内置 BabelDOC 版面保真引擎，翻译双栏论文不炸数学公式、图表与排版。
- **手稿引文真伪与本地 PDF 逐句核查**：粘贴草稿、LaTeX `\cite{}` 或参考文献列表，结合 Crossref / OpenAlex 与本地 Zotero PDF 原文揪出假文献、错年份与张冠李戴，导出净版 `.bib`。
- **PRISMA 2020 双盲文献初筛**：选定任意集合执行双角色背靠背初筛、冲突置顶人工裁决、可选写回 `ZA:PRISMA-*` 标签并导出出版级 PRISMA 2020 矢量图。
- **MindLoom 多维表格 / 流程图原生桥接**：一键将综述对比矩阵与已核验证据链导出为 MindLoom 多维表格（`.table.md`）与流程图（`.flow.md`）。
- **19+ 项内置 MCP 工具调用与 7 天离线使用**（含 v5.0 新增 8 项工具：混合检索、智能去重、合法 OA、诚信风控、中文大纲、题录快拷、24 套 Obsidian 模板与 Word/LaTeX 直出）。

---

## 安装方式

1. **推荐（新手一键安装 / AI 一句话安装）**：前往 [官方下载页](https://za.hesperosai.com/download/) 复制一句话发给豆包 / WorkBuddy / Claude Code / Codex 自动安装，或下载对应平台的图形向导安装包（macOS Apple Silicon `.pkg` / Windows 10/11 64 位 `.exe`，约 8 MB）。
2. **通过 Zotero 插件市场或手动安装 `.xpi`**：在 Zotero 7–11 中打开 `工具 → 插件` → 点击右上角齿轮 → `Install Add-on From File...` 选择 `zotero-assistant.xpi` 并重启 Zotero。若仅安装了 `.xpi`，首次打开面板按引导下载约 8 MB 本地协同服务即可（默认随 Zotero 启动自动唤醒、关闭 Zotero 自动退出，零后台常驻占内存）。

---

## 远程 MCP 与科研知识库生态

- **本地文库 MCP（19+ 工具）**：`http://127.0.0.1:23333/mcp`（直连本机 Zotero 7–11 SQLite 与 PDF 全文）
- **免安装远程 Streamable-HTTP MCP**：
  - 全球端点（Claude / ChatGPT / Codex / Antigravity）：`https://mcp.hesperosai.com/zotero/mcp`（全能套件：`https://mcp.hesperosai.com/mcp`）
  - 中国大陆高速端点（腾讯 WorkBuddy / 国内直连）：`https://mcp.sukli.top/zotero/mcp`
  - 云端工具：BibTeX 专有名词清洗去重（`zotero_clean_bibtex`）、APA 7 / GB/T 7714 / Vancouver 引文格式化（`zotero_format_bibliography`）、15 列文献综述对比矩阵（`zotero_build_literature_matrix`）与 MindLoom 科研桥接（`zotero_build_mindloom_bridge`）
- **Hesperos 科研与写作生态**：[Hesperos 主站](https://hesperosai.com/) · [科研实战指南](https://hesperosai.com/docs/guides) · [MindLoom 思维导图与多维表](https://mindloom.hesperosai.com/) · [WikiLoom 开源 AI 知识库 (MIT)](https://github.com/hesperos-lab/wikiloom) · [WePress 公众号排版](https://wepress.sukli.top/) · [Lumno Ultra (GPL-3.0)](https://github.com/hesperos-lab/lumno-ultra)

---

## 隐私与合规说明

- 文献库数据库（`zotero.sqlite`）与 PDF 附件均在用户本机只读访问；如需写回标签/笔记，通过插件安全队列执行。
- 仅在用户主动触发联网核验（如 Crossref / OpenAlex / Unpaywall / PubPeer 公开元数据查询或账户授权校验）时发起对应请求。
- 插件不含广告、不捆绑无关软件、不静默上传文库内容。详见 [隐私政策](https://za.hesperosai.com/privacy/)。
