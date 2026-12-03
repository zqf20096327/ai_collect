# 自动论文获取工具 · Auto Paper Fetcher

**把 arXiv 论文检索、筛选和阅读整理成一个可持续使用的本地工作台。**


A local arXiv paper discovery and reading workspace with configurable research topics, cached screening decisions, evidence-based reading, and a lightweight web interface.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Linux-lightgrey)
![Source](https://img.shields.io/badge/papers-arXiv-b31b1b)
![Interface](https://img.shields.io/badge/interface-local%20web-green)

适合需要持续追踪某个研究方向、希望保留可追溯阅读记录的研究者。默认提供 **ASR、TTS、全双工语音交互** 模板，也可以切换到计算机视觉或自定义领域。代码中的内部名称 `PaperLens` 指同一个项目。

[快速开始](#快速开始) · [如何使用](#如何使用) · [完整研究流程](#完整研究流程) · [常见问题](#常见问题)

## 能做什么

- **自动获取论文**：按关键词、arXiv 学科和日期窗口检索；支持自定义关键词与去重。
- **自定义研究方向**：在网页中编辑纳入、排除标准和分析重点，或导入/导出 JSON 配置。
- **分阶段筛选与深读**：先判断是否相关，再阅读全文；证据不足的论文保留待办状态。
- **保留阅读证据**：结构化记录研究问题、方法、训练/推理过程、实验对照、局限与原文图表。
- **本地论文库**：按方向和日期浏览、标记已读、收藏；已有分析可继续查阅。
- **论文问答**：连接使用者本机已登录的 Codex CLI，结合已有分析和本地全文提问。
- **可恢复工作流**：记录每次运行、失败和剩余队列，中断后可继续处理；复用有效缓存。

核心检索、网页服务使用 Python 标准库；PDF 解析依赖按需安装，无需数据库或 Node.js 前端构建。

## 快速开始

### 1. 安装与启动

需要 **Python 3.10+、Git、curl**。推荐 macOS 或 Linux；目前状态锁依赖 `fcntl`，Windows 请使用 WSL。

```bash
git clone https://github.com/GaoXinJian-USTC/auto-paper-fetcher.git
cd auto-paper-fetcher

python3 --version
python3 -m venv .venv
source .venv/bin/activate

# 需要 PDF 解析和图表处理时安装
python -m pip install -r requirements.txt

# 启动本地网页服务
bash run.sh server.py
```

打开 [http://127.0.0.1:8787](http://127.0.0.1:8787)。前台运行时按 `Ctrl+C` 停止。

macOS 的系统 `/usr/bin/python3` 可能版本偏旧，请先确认版本。只有浏览网页和检索元数据时，可以跳过 PDF 依赖安装。

### 2. 设置研究方向

进入网页的“研究设置”：

1. 选择语音或视觉模板，或新建自己的方向。
2. 填写关键词、arXiv 分类、纳入/排除标准和分析重点。
3. 保存后通过首页拉取论文，或在终端执行 `bash run.sh`。

关键词之间使用 OR；多个 arXiv 分类之间使用 OR；关键词组与分类组之间使用 AND。arXiv 分类留空表示不限制学科。

**首次运行是空论文库。抓取只登记候选；分类确认后才进入目标论文列表，全文解读需要继续执行研究流程。**


### 3. 启用模型能力（可选）

网页浏览和元数据抓取不要求 API Key。论文问答需要自行安装并登录 Codex CLI，安装及登录方式见 [Codex 官方文档](https://learn.chatgpt.com/docs/codex/cli)。

先在终端运行 `codex` 完成登录；如果服务进程找不到 CLI，可在启动服务前指定路径：

```bash
export CODEX_CLI="/absolute/path/to/codex"
bash run.sh server.py
```

当前项目工作流约定：分类和全文深读由独立 `gpt-6-luna / medium` 子 agent 执行，项目关联由独立 `gpt-6-luna / high` 子 agent 执行，创建时使用 `fork_turns=none`。相应模型及推理模式需要使用者账户可用；无法调用时应保留待办并报告。

`.env.example` 中的 `LLM_*` 是兼容接口配置；设置它们不会自动完成分类与研究。网页问答使用 Codex CLI 的登录状态。

## 如何使用

### 获取论文

按当前研究方向抓取：

```bash
bash run.sh
```

按自定义关键词和日期抓取，例如：

```bash
bash run.sh --custom "text-to-speech,speech synthesis" \
  --start 2026-10-01 --end 2026-10-07 --category tts
```

`--category` 使用当前配置中的方向 ID；默认语音模板可用 `asr`、`tts`、`full_duplex`，也可使用 `auto`。

### 浏览、收藏与问答

分类入库后，可在网页按方向和日期查看论文，打开详情阅读分析及图表，标记已读或收藏。问答面板使用本地已保存的全文和分析；全文缺失时会明确提示，回答仍需与原文核对。

### 修改配置

```bash
cp .env.example .env
```

`.env` 已排除在 Git 版本管理之外。常用选项：

- `LOOKBACK_DAYS=14`：命令行每日抓取的默认回溯天数。
- `MAX_RESULTS_PER_CATEGORY=30`：抓取请求的类别批次大小；每日路径可能继续分页，请勿把它当作总量硬上限。
- `AUTO_FETCH_DAYS=30`：网页自动拉取默认回溯天数。
- `AUTO_FETCH_MAX_RESULTS=100`：网页自动拉取的类别批次大小。
- `FETCH_INTERVAL_SECONDS=3`：类别之间的请求间隔。
- `PAPERLENS_PORT=8787`：本地网页端口。
- `PAPERLENS_PROFILE=/absolute/path/profile.json`：使用另一份研究配置。
- `PAPERLENS_PYTHON=/absolute/path/python`：为 `run.sh` 显式指定 Python；此项需在 shell 中 `export`，不能仅写进 `.env`。
- `CODEX_CLI=/absolute/path/codex`：指定问答使用的 CLI。

例如临时更换端口：

```bash
PAPERLENS_PORT=8788 bash run.sh server.py
```

## 完整研究流程

以下是**交给 Codex 编排的流程**，命令本身不会自动调用独立子 agent。先阅读 [AUTOMATION_WORKFLOW.md](AUTOMATION_WORKFLOW.md)、[CLASSIFICATION_WORKFLOW.md](CLASSIFICATION_WORKFLOW.md) 和 [READING_PROMPT_V2.md](READING_PROMPT_V2.md)。

```mermaid
flowchart LR
    A[arXiv 元数据] --> B[候选队列与去重]
    B --> C[模型分类]
    C --> D[确认相关的论文]
    D --> E[全文与图表核读]
    E --> F[校验并写回本地论文库]
    F --> G[网页浏览与问答]
    F --> H[可选：项目关联]
```

1. **建立运行记录与抓取**：`bash run.sh daily_workflow.py start`，记录基线、尝试抓取并准备队列；重复执行会恢复同一时段记录。
2. **分类**：独立 Luna medium 子 agent 处理运行目录的分类包；通过 `classification.py import` 和 `apply` 落盘。
3. **全文深读**：用 `bash run.sh _pending_papers.py` 读取合格待办；独立 Luna medium 子 agent 核对全文与图表，每完成一篇立即用 `reader_writeback.py` 导入，再处理下一篇。
4. **项目关联（可选）**：配置自己的项目背景后，独立 Luna high 子 agent 处理 `project_relevance.py prepare` 的结果，通过 `import` 写回。公开仓库不带作者的个人项目背景和远端配置。
5. **检查与结束**：每批执行 `bash run.sh daily_workflow.py checkpoint`；最后执行 `bash run.sh daily_workflow.py finish`，退出 0 才代表检查通过；退出 2 表示仍有待办或失败，应查看报告继续处理。

子 agent 的真实任务 ID 使用 `daily_workflow.py worker --stage ... --task-id ...` 登记，不能把登记命令当成已经执行模型的证明。

手动查看与导入分类结果：

```bash
bash run.sh classification.py prepare --output work/classification_queue.json
# 由独立模型任务按队列协议生成 work/classification_decisions.json
bash run.sh classification.py import work/classification_decisions.json
bash run.sh classification.py apply
```

导入单篇、已核验的全文分析候选：

```bash
bash run.sh reader_analysis.py work/ARXIV_ID.candidate.json
bash run.sh reader_writeback.py work/ARXIV_ID.candidate.json
```

结构校验仅检查完整性，不能证明科学结论准确。不要直接覆盖 `processed.json`、`analyzed_history.json` 或用旧脚本重写分类缓存。

需要定时执行时，请在自己的 Codex 环境创建本机自动化，并使用仓库的真实绝对路径。参考工作流采用 Asia/Shanghai 每天 09:00、18:00；克隆仓库不会复制作者的定时任务。安装网站常驻服务也不等于创建论文研究自动化。

## 项目结构

```text
.
├── server.py / static/          # 本地 API 与网页
├── pipeline.py / arxiv_fetcher.py
│                               # 元数据抓取
├── research_profile.py         # 研究方向与配置校验
├── profiles/                   # 语音、视觉公共模板
├── classification.py           # 分类队列、缓存与导入
├── reader_analysis.py          # 全文分析结构校验
├── reader_writeback.py         # 单篇合法写回
├── paper_figures.py            # 原文图表获取
├── paper_chat.py               # 本机 CLI 问答
├── daily_workflow.py           # 运行记录与恢复
├── project_relevance.py        # 可选的项目关联
├── tests/                      # 不依赖在线服务的回归检查
├── analyze_results/            # 运行后生成：论文库、索引、对话
├── work/ / logs/               # 运行后生成：队列、运行记录、日志
└── knowledge/                  # 可选：使用者自行维护的项目背景
```

生成的数据目录、个人研究配置、论文图片、`.env`、备份及账户信息均不上传。迁移自己的论文库时，请另外备份 `analyze_results/`、`static/figures/`、`research_profile.json` 及需要保留的本地背景；全文记录中的绝对路径可能需要调整。

## 开发与验证

```bash
bash run.sh tests/test_workflow_reliability.py
```

测试覆盖分页失败保留已抓取候选、分类元数据不回退、异常索引不被静默覆盖等场景，不需要联网或模型账户。

导出不含个人资料的便携源码包：

```bash
bash run.sh export_portable.py --output paperlens-portable.zip
```

macOS 可选使用 `bash serve.sh` 后台启动网页，或 `bash install_scheduler.sh` 安装当前目录的网站常驻服务。研究任务仍需单独配置；本地服务默认仅监听 `127.0.0.1`，适用于单用户电脑。

## 常见问题

**为什么抓取后首页还是空的？**

候选尚未通过模型分类时不会显示为目标论文；先检查分类队列，再执行深读流程。

**为什么没有自动生成解读？**

抓取、分类和全文分析是独立阶段。仅运行 `run.sh`、设置 API Key 或启动网页都不代表已完成全文研究。

**抓取失败怎么办？**

检查网络、curl 和 arXiv 限流；已有本地论文仍可使用。工作流会保留失败信息；确认网络恢复后可用 `daily_workflow.py start --retry-fetch` 重试，不要并行启动多个抓取。

**支持其他研究领域吗？**

可以修改研究模板与筛选标准。当前数据源是 arXiv，请先判断它是否覆盖你的领域。

**能直接部署成多人在线服务吗？**

目前按本地单用户工作台设计；GitHub 仓库用于分享源码。公开部署需要另外设计账户、权限及服务隔离。

**如何更新代码或贡献？**

欢迎通过 [Issues](https://github.com/GaoXinJian-USTC/auto-paper-fetcher/issues) 提交可复现问题、研究模板和功能建议，或提交 Pull Request。反馈时请附运行环境、操作步骤和已去除敏感信息的错误日志。

已配置写入权限的维护者可以这样上传后续修改：

```bash
git status
git add README.md  # 按实际修改逐项添加
git commit -m "docs: improve usage guide"
git push
```

如果项目对你有帮助，欢迎 Star，让更多研究者发现它。
