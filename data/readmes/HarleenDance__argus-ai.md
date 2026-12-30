<p align="center">
  <img src="docs/argus.svg" width="100%" alt="Argus AI · 从代码变更到团队验收">
</p>

<p align="center">
  <a href="https://github.com/HarleenDance/argus-ai/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/HarleenDance/argus-ai?color=5855d6&amp;label=release"></a>
  <a href="https://github.com/HarleenDance/argus-ai/actions/workflows/ci.yml"><img src="https://github.com/HarleenDance/argus-ai/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="backend/pyproject.toml"><img alt="Python 3.11" src="https://img.shields.io/badge/Python-3.11-316ca0"></a>
  <a href="frontend/package.json"><img alt="React and TypeScript" src="https://img.shields.io/badge/React-TypeScript-117b93"></a>
  <a href="docker-compose.yml"><img alt="Docker Compose" src="https://img.shields.io/badge/Docker-Compose-2266bc"></a>
</p>

<p align="center">
  <a href="https://github.com/HarleenDance/argus-ai/releases/download/v0.60.1/Argus-AI-Setup-0.60.1-x64.exe"><strong>⬇️ Windows 安装包 (v0.60.1)</strong></a> ·
  <a href="https://github.com/HarleenDance/argus-ai/releases/download/v0.60.1/Argus-AI-Tutorial-zh-CN-0.60.1.mp4"><strong>🎬 5 分钟视频教程 (1080p)</strong></a> ·
  <a href="https://github.com/HarleenDance/argus-ai/releases/download/v0.60.1/Argus-AI-Guide-zh-CN-0.60.1.pdf">📖 使用手册 PDF</a> ·
  <a href="benchmarks/README.md">公开评测</a> ·
  <a href="#快速启动"><strong>快速启动</strong></a> ·
  <a href="docs/engineering.md">质量工作台</a> ·
  <a href="docs/team-integrations.md">团队接入</a> ·
  <a href="CHANGELOG.md">迭代记录</a> ·
  <a href="README.en.md">English</a>
</p>

# Argus AI

> **一键下载开箱即用（Windows 10/11 x64，内置 Python 与 SQLite，零依赖双击安装）**
>
> | 资源 | 点击直接下载 | 说明 |
> | :--- | :--- | :--- |
> | **Windows 独立安装包** | [⬇️ Argus-AI-Setup-0.60.1-x64.exe](https://github.com/HarleenDance/argus-ai/releases/download/v0.60.1/Argus-AI-Setup-0.60.1-x64.exe) | 零依赖单机桌面端，内置可视化 Git 冲突合并器，默认管理员 `admin / 123456`（支持 30 天免登录缓存） |
> | **全流程实战视频教程** | [🎬 Argus-AI-Tutorial-zh-CN-0.60.1.mp4](https://github.com/HarleenDance/argus-ai/releases/download/v0.60.1/Argus-AI-Tutorial-zh-CN-0.60.1.mp4) | 5 分钟 1080p 真实界面演示 + 中文配音硬字幕（[外挂 SRT 字幕](https://github.com/HarleenDance/argus-ai/releases/download/v0.60.1/Argus-AI-Tutorial-zh-CN-0.60.1.srt)） |
> | **中文图文使用手册** | [📖 Argus-AI-Guide-zh-CN-0.60.1.pdf](https://github.com/HarleenDance/argus-ai/releases/download/v0.60.1/Argus-AI-Guide-zh-CN-0.60.1.pdf) | 完整安装、模型配置与 7 步研发闭环手册（[在线 Markdown 版](docs/USER_GUIDE.md)） |
> | **完整性校验** | [🔒 SHA256SUMS.txt](https://github.com/HarleenDance/argus-ai/releases/download/v0.60.1/SHA256SUMS.txt) | 全部发布资产 SHA-256 哈希核验（[查看所有版本](https://github.com/HarleenDance/argus-ai/releases/tag/v0.60.1)） |

**把一段 Git Diff 变成一份能复核的审查报告。** Argus AI 是可以自己部署的代码审查与研发协作平台。个人开发者可以在提 PR 前定位可疑改动，团队可以把需求、测试结果、提交号和验收意见放在一起，回答“改了什么、谁确认过、后来又改过没有”。

先用内置示例试跑，无需模型密钥或 GitHub 授权。需要理解业务上下文、生成补丁或编写测试时，再接入自己的模型。

![一次真实的本地规则审查。报告标出需要人工确认的 SQL 拼接位置，并展示分析方式、Token 用量和后续处理入口。](docs/guide-images/review.png)

*上图使用内置 SQL 示例。审查定位到 `app/db/users.py:15`，评审人可以核对上下文、登记意见，或将结果导出为 Markdown。*

## 两份审查都通过了，为什么 18 岁的用户还报不了名？

开发者把“年满 18 岁”写成了“超过 18 岁”。原有测试只检查 16 岁和 20 岁。试着加上刚满 18 岁的申请人，看看怎样复现错误、修改判断，再复跑全部用例。

**[下载中英双语离线演示](https://github.com/HarleenDance/argus-ai/releases/download/v0.59.0/Argus-AI-Demo-0.59.0.html)** · [验证中心指南](docs/validation-lab.md) · [查看版本变化](CHANGELOG.md)

下载后直接用浏览器打开 HTML，也可以在已部署的登录页点「免登录体验审查」。示例的两份模型意见是模拟数据，边界判断在浏览器内实际计算，无需密钥。

![加入反例后，18 岁申请人被错误拒绝，三项测试只通过两项](docs/guide-images/quality-demo.png)

**用自己的项目试试。** 在「质量工作台 → 验证中心」导入授权仓库的指定文件，或从自己的已完成报告点击「带入验证中心」。

| 提交之前 | 合并之前 | 发布之后 |
| --- | --- | --- |
| 根据业务规则找反例，用变异测试查断言盲区 | 核对 PR 新变更和 API 契约，按仓库规则给出合并建议 | 从已证实的故障补充评测样本，查看重复问题和修复趋势 |
| 多文件修复先看完整差异，复测后再批准 | 使用限时链接分享脱敏结论 | 对照相同样本评估模型、提示词和检索配置，按步骤恢复评测 |

## 改了一行，哪些接口和测试跟着受影响？

订单摘要里移除了一次空列表判断。打开 **质量工作台**，选中 `summary`，可以顺着调用关系找到 `/orders` 接口，看到建议复跑的 `test_average_empty`，再点进下游函数核对边界条件。

[用示例项目试一次](examples/verification) · [工作台指南和 PR 接入](docs/engineering.md) · [查看八次迭代](CHANGELOG.md)

![本地订单示例，工作台沿变更行显示调用方、接口、测试和同名推测](docs/guide-images/engineering.png)

| 想确认的事 | 在 Argus 里怎么做 |
| --- | --- |
| 哪些需求还缺证据？ | 导入验收条件，并排核对实现与测试。可以先在本地查看候选代码，再选择是否交给模型。 |
| 这次修复有效吗？ | 先用旧代码复现，再用补丁复测。已有测试在两个版本都要通过，最后由人批准写入。 |
| 同一个坑会再踩吗？ | 记录人工确认的根因，下一次审查按仓库召回，并支持更正、停用和过期。 |
| 复核值得花多少钱？ | 按变更规模和模型单价选择主审。回放每步用量，换一个模型生成独立报告，比较发现和成本。 |
| PR 更新后还能相信旧结论吗？ | 绑定 GitHub 仓库和复核账号，拉取变更前后核对提交，回评前再查一次。 |

图谱和影响分析使用静态证据。当前补丁验证支持单个完整 Python 文件，需 Docker 或独立运行节点。

## 两次审查都没报问题，接下来呢？

**没有候选问题时，一致度不适用。** 开启质证后，你可以抽检一部分没有争议的审查。Argus 会重新检查改动，为新线索查找源码依据。如果后续确认漏报，同一账号在该仓库接下来的 30 天会执行更严格的复核。

[下载交互流程图](https://github.com/HarleenDance/argus-ai/releases/download/v0.35.0/Argus-AI-Consensus-0.35.0.html) · [抽检规则和反馈范围](docs/verification.md) · [流程图源码](docs/consensus-flow.html)

![两次审查均未报告问题，抽检另行发现空列表边界条件。](docs/guide-images/review-audit.png)

*本地模拟模型演示。为稳定复现，图中抽检比例设为 100%。开启质证后默认 10%，可以调整或关闭。*

## 一条告警，为什么撤回？

提交的代码直接调用了 `average(orders)`，主审担心空列表会引发除零异常。第二个模型有不同意见。开启**质证与抽检**后，Argus 在指定工作区检索函数定义，找到实际的空值保护。你可以逐行核对这次撤回的依据。

![订单统计示例。主审报告空列表风险，复核引用 stats.py 第二、三行，展示保护分支并撤回原告警。](docs/guide-images/review-verification.png)

*本地演示使用两个模拟模型和示例工程。截图中的耗时、用量与费用仅用于展示界面。模型判断仍需人工复核。*

在 **审查报告 → 新建审查 → 跨模型复核** 选择另一模型。要补查代码，先把改动后的项目导入工作区，勾选质证与抽检并填写目录。启用前请确认代码可发送给两个模型。默认关闭，普通审查和 GitHub 自动审查流程保持不变。

[动手复现与评测说明](docs/verification.md) · [示例工程](examples/verification/orders) · [示例 Diff](examples/verification/changes.diff)

## 用自己的仓库试一次

**[⬇️ Windows x64 安装包 (v0.60.1)](https://github.com/HarleenDance/argus-ai/releases/download/v0.60.1/Argus-AI-Setup-0.60.1-x64.exe)**　·　**[🎬 5 分钟视频教程](https://github.com/HarleenDance/argus-ai/releases/download/v0.60.1/Argus-AI-Tutorial-zh-CN-0.60.1.mp4)**　·　[安装、校验与卸载](docs/windows-install.md)　·　[配套示例](examples/verification)

**v0.60.1** 在 AI 工作区新增 **Git 合并冲突可视化一键合并器**（支持面板一键合并分支、自动识别冲突文件、Monaco 分色高亮冲突块、逐块/批量点选「采用当前 / 采用传入 / 保留两者 / AI 智能合并」以及一键保存 `git add` 与完成合并提交）；同时包含 v0.60.0 全套分组智能体、沙盒三级审批、零配置内嵌终端、30 天 DPAPI 免登录缓存与高精度神经语音转写。

安装版自带 Python 和 SQLite，无需 Docker，全新空库默认管理员 `admin / 123456`（部署到服务器时务必通过环境变量覆盖或登录后立即修改）。安装包尚未购买付费代码签名，下载后请对照 [SHA256SUMS.txt](https://github.com/HarleenDance/argus-ai/releases/download/v0.60.1/SHA256SUMS.txt) 核对哈希。

| 选择范围 | 识别影响 | 发起审查 |
| --- | --- | --- |
| 从本机目录或 GitHub 选取改动、调用方和测试。每次最多 20 个文件、500 KB。 | 读取同一目录的改后源码与补丁，沿调用链定位受影响的接口，检查哪些测试值得复跑。 | 将补丁带入草稿，核对分支、模型与费用后再提交。可从最近导入中继续查看。 |

![使用安装包内置服务分析 Argus 自身的四个源文件](docs/guide-images/local-project.png)

*示例来自 Argus 公开源码的固定快照。导入与影响分析不调用模型。独立安装版默认关闭代码执行沙箱和 WebSocket 终端。*

## 公开评测，逐条看误报与漏报

[打开评测数据集](benchmarks/README.md) · [下载交互报告 HTML](https://github.com/HarleenDance/argus-ai/releases/download/v0.59.0/Argus-AI-Benchmark-0.59.0.html) · [逐条判定 JSON](benchmarks/baseline.json)

在 16 对手写 Python 补丁中，静态规则从 16 条风险样本里找出 9 条，在 16 条对照中误报 4 条。另有 8 个真实源码探针，记录线程回调与模块别名修正前后的变化。两组均未调用模型，样本参与过调试，不能用来推断线上效果。安装后端依赖后运行 `python benchmarks/run.py --check` 可复核数据。

## 快速启动

准备好 Git、Python 3.10+ 和带 Compose v2 的 Docker。首次启动需要下载镜像和依赖。Python 在这里只负责生成本地配置，Linux 或 macOS 上可将 `python` 换成 `python3`。

```sh
git clone https://github.com/HarleenDance/argus-ai.git
cd argus-ai
python scripts/init_env.py
docker compose up --build -d
docker compose ps
```

三个服务都显示 `healthy` 后，打开 **[http://127.0.0.1:8080](http://127.0.0.1:8080)** 并注册。也可以打开 [数据库健康检查](http://127.0.0.1:8080/api/health)，确认返回 `"db":"connected"`。使用 `docker compose down` 停止服务，保留数据库卷。

> [!IMPORTANT]
> 空库的首位注册用户自动成为管理员。默认仅对本机开放。初始化脚本生成独立密钥和数据库密码，遇到已有 `.env` 会退出。升级时请先备份原配置与数据库，按[接入指南](docs/team-integrations.md)限制团队入口。

## 试一次代码审查

进入 **审查报告 → 新建审查**，选择下表中的示例，再点 **开始 AI 审查**。未配置模型时，报告会标明“规则降级引擎”。

| 选择示例 | 本地规则的实测结果 | 你可以继续做什么 |
| --- | --- | --- |
| 干净代码示例 | 建议通过，未检出问题 | 读分页函数，核对它对上限和负数的处理 |
| SQL 注入示例 | 建议修改，1 项待人工确认 | 查看第 15 行及后续调用，确认查询参数如何传入数据库 |

两次示例的模型用量均为 0 Token。规则只覆盖部分模式，仍需结合调用链和测试判断风险。接入模型后，结论可能不同。

**换成自己的代码**　先在目标仓库运行 `git diff --cached`，检查并去掉密钥、个人信息和不宜发送的内容，再把差异粘贴到新建审查窗口。报告会列出忽略的文件和截断情况。代码变更后新建一份报告，便于与上次结果对照。

## 团队怎么用

以“订单列表默认每页 20 条，最多 100 条”为例。

| 环节 | 在 Argus AI 里做什么 | 带来的帮助 |
| --- | --- | --- |
| 定需求 | 用 SDD 模板明确缺省、越界和空值的处理规则，拆为任务并指派 | 开发和测试拿到同一套验收条件 |
| 写代码 | 用 `@codebase` 检索工作区，按项目规则生成多文件修改提案 | 在写入前逐个文件查看差异，保留或放弃改动 |
| 做测试 | 生成边界与回归用例，检查 0、1、100、101 等输入 | 区分“已生成测试”和“实际运行通过” |
| 审改动 | 提交 Diff 或接入 GitHub PR，跟踪问题、修复建议和人工复核 | 每个问题都能回到代码位置核对 |
| 做交接 | 执行人提交凭证，需求负责人复核。可绑定指定分支的 GitHub Actions | 新运行到来时提示复验，避免沿用过期结论 |
| 看进度 | 从项目空间筛出未分配、未测试、待验收的任务，导出晨会简报 | 开会时直接讨论卡住的任务 |

<table>
  <tr>
    <td width="50%" valign="top"><a href="docs/guide-images/team-qa.png"><img src="docs/guide-images/team-qa.png" alt="批量测试设计与用例草案"></a><br><strong>测试设计</strong> · 检查用例的步骤与预期结果</td>
    <td width="50%" valign="top"><a href="docs/guide-images/team-ops.png"><img src="docs/guide-images/team-ops.png" alt="项目集成与审计"></a><br><strong>集成与审计</strong> · 核对工作流与提交记录</td>
  </tr>
</table>

[查看项目晨会](docs/guide-images/project.png) · [查看交付验收](docs/guide-images/task.png) · [查看多文件提案](docs/guide-images/preview.png) · [下载团队交接包](https://github.com/HarleenDance/argus-ai/releases/latest)

## 按需接入

| 能力 | 配置与边界 |
| --- | --- |
| 个人模型与知识检索 | 支持兼容 OpenAI 接口的服务，可按用户配置。检索内容与代码片段可能发往模型服务，先确认数据范围、费用和额度。 |
| GitHub 与 IDE | [VS Code](output/plugins/Argus-Team-0.1.0.vsix) 和 [JetBrains](output/plugins/Argus-Team-JetBrains-0.1.0.zip) 插件可复制暂存差异。PR 审查回写与 Actions 验收分别配置。 |
| Python 执行 | Compose 默认关闭。需要运行测试时按[隔离执行说明](docs/team-integrations.md#三运行-python-的两种团队部署方式)配置独立节点。 |
| 终端与发布演练 | SSH 会操作真实主机。部署管道未绑定主机时为模拟，绑定后写入并读回清单。业务发布、健康检查和回退仍交给正式发布系统。 |

## 开发与文档

React、TypeScript 和 Monaco 构成浏览器工作区。Nginx 把 API、SSE 与 WebSocket 转给 FastAPI，业务数据存储在 PostgreSQL。后端单元测试使用独立 SQLite 数据库。

- **第一次使用**　[16 页图文手册](output/pdf/Argus-AI-研发团队使用与推广手册.pdf) · [离线 HTML 源文件](frontend/src/handbook/team-guide.html) · 应用内「使用指南」
- **团队负责人**　[接入与验收](docs/team-integrations.md) · [交接单模板](docs/team-handover.md)
- **开发者**　[配置、接口与备份](docs/reference.md) · [开发和发版流程](CONTRIBUTING.md) · [第三方资源](docs/third-party.md)
- **参与项目**　[查看每次迭代](CHANGELOG.md) · [提交问题或建议](https://github.com/HarleenDance/argus-ai/issues/new/choose)

反馈时请附上版本、复现步骤和脱敏后的实际结果。请勿在公开 Issue 中粘贴私有仓库代码、密钥或完整日志。
