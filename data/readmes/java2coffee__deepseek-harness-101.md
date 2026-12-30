![DeepSeek Harness 101 教程封面](assets/DSH-cover.png)

# DeepSeek Harness 零基础保姆级教程

> 面向中文开发者的 DeepSeek Harness（DSH）开源图文教程

## 项目介绍

DeepSeek Harness 101 是一套面向中文开发者的 DeepSeek Harness（DSH）零基础教程。项目英文名称仍为 DeepSeek Harness 101，仓库名称保持 `deepseek-harness-101`。

教程包含六个模块、30 篇中文图文文章，从安装配置、核心功能开始，逐步深入插件开发、项目实战、源码架构和工程最佳实践。每篇教程都提供真实操作截图或可复现的技术图表，关键章节配套可运行示例与验证证据；技术结论以官方文档、官方源码或实际运行结果为依据。


项目地址：<https://github.com/java2coffee/deepseek-harness-101>

在线教程：<https://java2coffee.github.io/deepseek-harness-101/>


## DeepSeek Harness 技术架构

![DeepSeek Harness 总体技术架构](assets/dsh-architecture.svg)

*图 1：DeepSeek Harness 总体技术架构。图示依据官方架构文档与源码整理，按职责与插件归属分组；箭头只表示已核对的装配或服务关系，不表示严格调用顺序。*

DSH 运行在 Cordis 插件框架之上，模型适配器、工具注册表、会话日志和 Agent Loop 本身都是可替换插件，不存在需要打补丁的特权内核。Web UI、Desktop、CLI、ACP 与 Python SDK 等入口通过 Profile 启动；Profile 选择组合包，Bundle 与多层 Patch 按顺序叠加配置行，最终装配成插件树。

运行时的 Agent Loop、Session、System Prompt、Tools、LLM Adapter 与 Agent Registry 协作完成轮次推进和工具调用。文件操作、Bash、Skills、MCP、Subagent、Agent Teams 与 Schedule 等能力以插件形式接入；工具执行还会经过权限预设、审批与沙箱边界。

架构细节与源码依据从模块五开始阅读：[DSH-501 · 整体架构：Cordis 插件树、Profile 与 Bundle](chapters/05-architecture/01-cordis-profile-bundle/README.md)。模块五共 5 篇，依次讨论整体架构、Agent Loop、工具系统、会话日志和多智能体运行时。

## 适用读者

- 希望从零开始学习 DeepSeek Harness 的中文开发者，不需要 DSH 使用经验。
- 已能使用终端、Git 和基本命令行工具，希望用 DSH 处理真实项目。
- 希望系统了解 DSH 的模型接入、工具执行、会话、插件、MCP、自动化、Agent Teams 与源码架构的读者。
- 正在评估 DSH、需要可复现步骤和明确能力边界的团队。


## 教程学习路线

![DeepSeek Harness 教程学习路线](assets/learning-roadmap.png)

*图 2：六个模块的学习路线。图中章节名为便于阅读的简化标题，完整标题见下方目录；模块一至四为主线，模块五、六为进阶与可选阅读方向。*

### 主线：从安装到项目实战

按 **模块一 → 模块二 → 模块三 → 模块四** 学习。模块一建立可运行环境与最小闭环，模块二掌握核心协作能力，模块三学习扩展和定制，模块四把能力用于完整项目。建议按编号顺序学习。

### 插件与架构方向

`DSH-101` → `DSH-102` → `DSH-201` → `DSH-301` → `DSH-302` → `DSH-501` → `DSH-502` → `DSH-503` → `DSH-504` → `DSH-505`，配合 `DSH-405` 完成可安装插件包。重点理解 Profile/Bundle 分层、Cordis 插件和工具执行流水线。

### 自动化与实战方向

`DSH-101` 至 `DSH-105` → `DSH-201`、`DSH-202`、`DSH-206` → `DSH-304`、`DSH-305` → `DSH-402`、`DSH-403`、`DSH-404`、`DSH-406` → `DSH-602`、`DSH-603`。重点是任务拆分、外部能力接入、定时投递和安全边界。

模块五、六作为进阶内容，可按需穿插：想读源码时先学模块五，想建立团队规范时先学模块六。各章的具体前置条件以对应章节的 README.md 为准。

## 完整章节目录

本教程共六个模块、30 篇文章。点击文章名可查看各章的学习目标、主要内容、前置条件、实战案例、技术依据与验证记录。

### 模块一：DSH 快速入门（5 篇）

| 编号 | 文章 | 学习重点 |
| --- | --- | --- |
| DSH-101 | [认识 DeepSeek Harness：定位、入口形态与能力边界](chapters/01-quick-start/01-what-is-dsh/README.md) | 产品定位、入口形态、能力地图和学习路径 |
| DSH-102 | [安装与首次启动：桌面版、npm 与 Python SDK](chapters/01-quick-start/02-install-and-launch/README.md) | 三种安装入口、token 与会话、默认工作区和安全停止 |
| DSH-103 | [DeepSeek Harness 桌面版使用：界面、首次配置与实战任务](chapters/01-quick-start/03-dsh-desktop-usage/README.md) | 桌面版界面、模型与工作区配置、访问模式、CSV 统计与网页生成 |
| DSH-104 | [模型配置：DeepSeek、目录提供方与自定义提供方](chapters/01-quick-start/04-configure-models/README.md) | 提供方类型、密钥只写存储、模型列表更新、自定义提供方、推理等级、图片输入与排错 |
| DSH-105 | [DSH Python SDK：安装、运行与隔离边界](chapters/01-quick-start/05-dsh-python-sdk/README.md) | SDK 安装、最小示例、会话复用、`sdk-minimal` 工具与 `danger-full-access` 边界 |

### 模块二：DSH 核心功能（6 篇）

| 编号 | 文章 | 学习重点 |
| --- | --- | --- |
| DSH-201 | [代码上下文与文件工具：read、grep、glob、edit 与 apply_patch](chapters/02-core/01-files-and-code-context/README.md) | 定位文件、读取上下文、最小修改和可核对输出 |
| DSH-202 | [命令执行与后台任务：Bash、job_* 与终端工具](chapters/02-core/02-shell-and-jobs/README.md) | 前后台命令、输出收集、终止任务和终端扩展 |
| DSH-203 | [长任务管理：计划模式、Goal 与待办清单](chapters/02-core/03-plan-goal-todo/README.md) | `/plan` 评审、跨轮次 Goal、待办状态与停止条件 |
| DSH-204 | [委派与协作：Subagent、Agent Teams 与共享任务板](chapters/02-core/04-subagents-and-agent-teams/README.md) | 上下文隔离与继承、成员通信、任务认领和写入边界 |
| DSH-205 | [联网、视觉与 Office：网页检索、图像输入和文档处理](chapters/02-core/05-web-image-office/README.md) | 网页取证、图像输入、office 技能与渲染校验 |
| DSH-206 | [Schedule 自动化：把提醒和重复任务交给 DSH](chapters/02-core/06-schedule-automation/README.md) | 重复规则、投递目标、运行记录和宿主边界 |

### 模块三：DSH 扩展与定制（5 篇）

| 编号 | 文章 | 学习重点 |
| --- | --- | --- |
| DSH-301 | [Profile、Bundle 与插件管理：安装、启用和回退扩展](chapters/03-extension/01-profiles-and-plugin-management/README.md) | Profile 分层、Bundle 安装、兼容性检查和配置回退 |
| DSH-302 | [插件开发入门：编写并挂载一个自定义工具插件](chapters/03-extension/02-first-plugin-and-tool/README.md) | Cordis `apply`、依赖注入、`defineTool` 和本地加载 |
| DSH-303 | [Skills 与 Agent 预设：定制可复用流程和会话能力](chapters/03-extension/03-skills-and-agent-presets/README.md) | 项目级技能、加载优先级、调用策略与预设选择 |
| DSH-304 | [MCP 扩展：接入外部工具、资源与项目记忆](chapters/03-extension/04-mcp-integration/README.md) | stdio 与 Streamable HTTP、工具发现、记忆验证和安全边界 |
| DSH-305 | [自动电脑操作：让 DSH 在授权桌面应用中执行任务](chapters/03-extension/05-computer-use/README.md) | 系统权限、应用授权、PTC 操作和失败边界 |

### 模块四：DSH 项目实战（6 篇）

| 编号 | 文章 | 学习重点 |
| --- | --- | --- |
| DSH-401 | [项目一：接手陌生仓库，完成可复现的缺陷修复](chapters/04-projects/01-bugfix-and-regression/README.md) | 复现、定位、回归测试、最小修复和验收证据 |
| DSH-402 | [项目二：用 Agent Teams 完成跨模块重构](chapters/04-projects/02-team-refactor/README.md) | 任务拆分、共享任务板、集成复核和测试回归 |
| DSH-403 | [项目三：用 Office 技能生成并校验项目周报](chapters/04-projects/03-office-weekly-report/README.md) | 本地项目数据、Word 周报、渲染预览和交付校验 |
| DSH-404 | [项目四：用 Schedule 搭建每日项目巡检](chapters/04-projects/04-scheduled-project-audit/README.md) | 定时投递、检查清单、运行记录和清理策略 |
| DSH-405 | [项目五：开发并验证一个可安装的插件包](chapters/04-projects/05-plugin-package/README.md) | Bundle 清单、工具注册、版本兼容、安装和卸载验证 |
| DSH-406 | [项目六：用 Python SDK 将 DSH 接入自动化流水线](chapters/04-projects/06-python-sdk-pipeline/README.md) | 隔离 Home、`DeepSeekHarness`、会话复用和结果验收 |

### 模块五：DSH 技术架构与源码分析（5 篇）

| 编号 | 文章 | 学习重点 |
| --- | --- | --- |
| DSH-501 | [整体架构：Cordis 插件树、Profile 与 Bundle](chapters/05-architecture/01-cordis-profile-bundle/README.md) | 一切皆插件、服务、可逆副作用和配置分层 |
| DSH-502 | [Agent Loop：一个轮次如何组装请求、调用工具并推进](chapters/05-architecture/02-agent-loop-turn/README.md) | Turn、Step、请求组装、工具循环和恢复边界 |
| DSH-503 | [工具系统：注册表、执行流水线、策略钩子与结果记录](chapters/05-architecture/03-tool-pipeline/README.md) | 作用域、Schema、三段流水线、审批与结果持久化 |
| DSH-504 | [会话日志与持久化：模型可见即已记录](chapters/05-architecture/04-session-persistence/README.md) | 追加日志、事件回放、投影、压缩与会话恢复 |
| DSH-505 | [多智能体运行时：Subagent、Agent Teams 与协作边界](chapters/05-architecture/05-multi-agent-runtime/README.md) | 提供方接口、成员关系、共享任务板与并发边界 |

### 模块六：DSH 最佳实践（3 篇）

| 编号 | 文章 | 学习重点 |
| --- | --- | --- |
| DSH-601 | [项目上下文设计：用 AGENTS.md、工作区与 Skills 建立稳定协作边界](chapters/06-best-practices/01-project-context/README.md) | 指令链、嵌套加载、Skills 分工和上下文预算 |
| DSH-602 | [模型与成本策略：主模型、辅助模型、推理等级与数据边界](chapters/06-best-practices/02-models-and-cost/README.md) | 辅助模型路由、推理等级、上下文计量和日志上传 |
| DSH-603 | [安全与可复现交付：权限、沙箱、凭据和验收证据](chapters/06-best-practices/03-security-and-reproducibility/README.md) | 权限预设、审批、沙箱边界、凭据保护和验收证据 |

## 项目结构与本地检查

```text
deepseek-harness-101/
├── .github/workflows/    # 文档检查工作流
├── assets/               # 封面、架构图与学习路线图
│   └── archify/          # Archify 原生 JSON 与交互 HTML
├── chapters/             # 六个模块、30 篇教程
├── docs/                 # GitHub Pages 教程站点
│   └── evidence/         # 30 篇教程的公开证据与说明
├── scripts/              # 文档检查器、Pages 构建脚本与自动测试
├── CHANGELOG.md          # 版本变更记录
├── CONTRIBUTING.md       # 贡献指南
├── LICENSE               # MIT License
├── README.md             # 项目首页
├── ROADMAP.md            # 章节规划与维护说明
└── THIRD_PARTY_NOTICES.md # 第三方组件与许可证说明
```

每个章节拥有独立目录，正式图片位于该章的 `imges/` 目录（这是项目固定拼写，不是 `images`），需要独立代码的章节使用 `examples/`。章节内的图表在 `imges/archify/` 中保留原生 JSON、交互 HTML 与最终图片；项目级架构图与学习路线图的源文件位于 `assets/archify/`。

GitHub Pages 站点由 `scripts/build_pages.py` 从 `README.md` 与 `chapters/` 生成到 `docs/`；章节正文仍以 `chapters/` 为唯一来源。修改章节或首页后，可以重新运行该脚本更新站点。

仓库检查只依赖 Python 3.10+ 标准库；CI 使用 Python 3.12。在仓库根目录运行：

```bash
python3 scripts/check_all.py
python3 -m unittest discover -s scripts/tests -p 'test_*.py' -v
```

检查覆盖六个模块 30 篇的目录与结构、图片与 Archify 源文件配对、内部链接、锚点、占位内容和敏感信息。自动检查不能替代技术事实、图片语义、版权与语言质量的人工复核。

## DeepSeek Harness 官方资源

- [官方项目](https://github.com/deepseek-ai/deepseek-harness)
- [官方文档](https://deepseek-harness.github.io/deepseek-harness/)
- [官方仓库许可证](https://github.com/deepseek-ai/deepseek-harness/blob/master/LICENSE)

本教程独立编写；官方项目与文档是技术事实的主要依据。第三方名称、图标与商标归其权利人所有。

## 贡献方式

欢迎通过 [GitHub Issues](https://github.com/java2coffee/deepseek-harness-101/issues) 报告错别字、事实错误和命令失效，也欢迎 Pull Request 改进教程、图表与检查脚本。开始较大改动前，请先开 Issue 对齐范围，并阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。

贡献时请遵守以下边界：

- 技术结论必须有官方依据或可复现实测，不能编造命令、输出、截图或运行结果；维护者明确指定并登记来源的资料按其核对范围使用。
- 提交前运行 `python3 scripts/check_all.py` 和自动测试；新增或修改检查规则时要补测试。
- 不要提交 API Key、Token、Cookie、账号信息、私有工作区内容或本机配置。
- 截图必须来自实际运行的 DSH，先脱敏；图片放入对应章节的 `imges/`。维护者指定并登记来源的第三方实机截图按其许可与使用范围处理。
- 新增或修改技术图表时使用 Archify，并保留原生 JSON、交互 HTML 与最终 SVG。

## 开源许可证

除第三方内容外，本项目采用 [MIT License](https://opensource.org/license/mit)，完整法律文本见 [LICENSE](LICENSE)。版权持有人为 `java2coffee`。

教程正文、章节 README、项目文档、配图与图表、检查脚本、GitHub Actions 配置和示例代码均按该许可证提供。图表内嵌的 Archify 运行时代码与字体等第三方内容仍按各自许可证使用，详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## 致谢

- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)：本教程介绍的产品与官方技术来源。
- [Archify](https://github.com/tt-a1i/archify)：技术图表的绘图工具，版本与许可证见第三方声明。
