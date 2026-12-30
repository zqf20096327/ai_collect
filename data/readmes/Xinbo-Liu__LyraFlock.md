<p align="center"><img src="docs/readme/header.svg" width="1120" alt="LyraFlock · 面向个人与团队的自托管智能体平台"></p>

**在 LyraFlock 工作台，你可以创建、运行和管理智能体。** 你可以把一项工作交给一个智能体独立完成，也可以让多个智能体分工协作。任务开始后，你可以随时查看进度，在需要时补充信息或调整分工。

<p align="center">
  <a href="#快速开始"><img src="docs/readme/start.svg" width="134" height="48" alt="快速开始"></a>
  <a href="docs/product-preview/README.md"><img src="docs/readme/preview.svg" width="134" height="48" alt="产品预览"></a>
  <a href="docs/getting_started.md"><img src="docs/readme/guide.svg" width="134" height="48" alt="用户指南"></a>
  <a href="deploy/README.md"><img src="docs/readme/deploy.svg" width="134" height="48" alt="部署指南"></a>
  <a href="docs/README.md"><img src="docs/readme/docs.svg" width="134" height="48" alt="文档中心"></a>
</p>

<p align="center"><a href="docs/product-preview/README.md"><img src="docs/product-preview/images/workbench.png" width="1120" alt="查看产品预览。工作台显示读书会的名额复核、签到通知和汇总进度。"></a></p>

<a id="可以做什么"></a>
<a id="智能体管理"></a>

# LyraFlock 平台概览

**创建与复用**　把经常重复的工作要求写成指令，明确智能体的职责，选好它能使用的工具。组织管理员和平台管理员可以发布共享智能体，成员在智能体广场就能找到自己有权使用的智能体。

**试用与发布**　你可以先试用草稿，其他成员仍然使用已发布的版本。即使新版本已经发布，正在执行的任务也会沿用原来的版本。[智能体版本与权限](docs/module_design/agent_management.md)

## 任务执行与协作

**自主执行**　你只需说明目标。智能体会根据进展决定下一步做什么，调用获准使用的工具，并根据返回结果继续工作。缺少关键信息时，它可以暂停任务向你提问。你可以直接在原任务中回复。

**多智能体协作**　你可以自己安排分工，也可以先让模型拟定计划。互不依赖的步骤可以同时进行。需要用到前面工作成果的智能体，会等结果齐全后再接手。修改其中一步时，你可以只重做这一步和受它影响的后续步骤。

**跟踪任务**　在任务中心，你可以看到每项任务进行到了哪一步、调用过哪些工具。即使关闭了对话，重新打开后也能找到原来的任务和结果。

<details>
<summary>查看协作示例 · 并行执行与选择性重算</summary>

以项目评审为例。三个智能体同时工作，一个审阅技术方案，一个复核成本，另一个检查验收条款。等三份意见都到齐，负责写作的智能体再汇总成报告。

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Microsoft YaHei, SimHei, Arial, sans-serif","fontSize":"17px","lineColor":"#9aabbe","background":"#ffffff"},"flowchart":{"curve":"bumpX","htmlLabels":false,"diagramPadding":22,"nodeSpacing":23,"rankSpacing":94,"padding":18,"useMaxWidth":false}}}%%
flowchart LR
    plan["技术方案"] --> tech("方案评审")
    cost["成本清单"] --> budget("成本复核")
    spec["验收规范"] --> rules("条款核对")
    tech --> report("汇总评审报告")
    budget --> report
    rules --> report
    classDef source fill:#f6f8fa,stroke:#c4ced9,color:#354659
    classDef retained fill:#fff,stroke:#9fb2c6,color:#354659
    classDef updated fill:#eaf2ff,stroke:#3268bf,color:#184782,stroke-width:1.5px
    classDef result fill:#193962,stroke:#193962,color:#fff
    class plan,spec source
    class tech,rules retained
    class cost,budget updated
    class report result
    linkStyle default stroke:#9aabbe,stroke-width:1.4px
    linkStyle 1,4 stroke:#2d6bcc,stroke-width:2.5px
```

如果成本清单有变，只需重做成本复核和报告汇总，图中用蓝色标出了这两步。技术方案和验收条款的评审结果可以继续使用。每个智能体都有自己的访问权限。负责汇总的智能体只需收到成本复核结果，无需读取原始清单。

</details>

[自动规划](docs/module_design/planning.md) · [协作与重算](docs/module_design/collaboration.md) · [补充信息与恢复任务](docs/module_design/task_execution.md)

## 扩展智能体能力

你可以根据任务需要，指定智能体能使用哪些工具和资料。每次执行时，系统都会检查用户权限、组织授权和站点设置。

- **工具调用**　通过模型上下文协议（MCP）接入外部服务。管理员可以限制可用操作和访问目标，由服务端保管凭据。
- **知识与文档**　你可以授权智能体读取对话中的附件，或让它检索有权访问的团队知识库。点击回答中的引用，就能查看对应的 PDF 页面或表格单元格。
- **图像与文字识别**　接入视觉服务分析图片内容，或调用 OCR 提取扫描件上的文字。

<details>
<summary>查看工作台中的文档引用示例</summary>

![工作台引用窗口。在同一窗口核对借阅指南的引用摘录与 PDF 原页。](docs/readme/source-preview.svg)

[工作台导航与输入区布局](docs/frontend/workbench.png) · [控件与输入说明](src/business_workbench/interaction.md#控件与输入区)

图中使用的是虚构资料。上传同名文件不会改变旧引用指向的版本。每次打开原文时，系统都会重新检查你是否仍有访问权限。

</details>

[工具管理](docs/plugins/mcp-operations.md) · [知识检索与引用](docs/module_design/knowledge.md) · [账号与权限](docs/governance/identity_scope_material_flow.md)

<a id="按角色查阅"></a>

## 快速开始

已有账号？登录工作台，选择一个智能体开始对话。发送消息后，你可以在任务中心查看进度。[用户入门](docs/getting_started.md) · [English Quick Start](deploy/quickstart.md#english-quick-start)

### Linux 单机部署

如果想先在自己的电脑上试用，可以选择 Linux amd64 单机包。包内已包含工作台、Python 和 PostgreSQL。安装和登录无需本机配备 GPU。要让智能体执行任务，还需自行准备模型权重和推理服务。单机包不启用知识库。

按照[安装指南](deploy/quickstart.md#先准备)确认安装包来自可信来源，并比对 SHA-256 校验值。解压后，在**单机包根目录**运行以下命令。如果你下载的是源码，请先[构建单机包](docs/development/workbench_package.md)。

```sh
sudo ./lyfk instance check
sudo ./lyfk instance init
sudo ./lyfk instance status
```

[首次登录](deploy/quickstart.md#从空目录登录) · [接入文本服务](deploy/quickstart.md#接入第一个文本服务) · [备份与恢复](deploy/quickstart.md#停机备份和同版恢复)

### 团队部署

如果要让多人访问工作台、按组织分配权限、发布知识或管理插件，请部署[受管工作台](deploy/workbench_host/README.md#安装与日常使用)。启用知识库还需配置文档解析服务、知识库专用的 PostgreSQL、Qdrant 和嵌入服务。

[服务依赖](docs/governance/capabilities.md) · [配置参考](docs/governance/configuration_reference.md) · [运行维护](deploy/OPERATIONS.md)

### 模型与数据流向

在[模型目录](docs/governance/model_configuration.md#在工作台注册模型)中添加 Ollama 或 vLLM 文本服务。要让智能体读取附件、检索知识库或使用外部工具，请选择能调用工具并根据返回结果继续回答的模型。提取扫描件中的文字需要 OCR 服务，分析图片内容需要视觉服务。

会话和资料保存在你部署的实例中。调用外部服务时，系统会把已获授权的文本、图像或工具参数发送给相应服务。[查看各项服务会收到哪些数据](docs/governance/capabilities.md#模型与资料去向)

## 架构与开发

浏览器通过同源接口访问工作台。应用服务管理账号、会话与任务状态，智能体运行时通过模型网关和工具适配器执行任务。应用数据存储在 PostgreSQL 中，知识库单独管理原件、解析结果与检索索引。

[系统架构](docs/governance/system_architecture.md) · [请求执行流程](docs/architecture/execution_flow.md) · [数据库字典](docs/database_descriptions/README.md) · [开发入门](docs/development/first_change.md)

<a id="贡献与安全反馈"></a>
<a id="许可证"></a>

## 贡献、安全与许可

- 提交改动前请阅读[贡献指南](CONTRIBUTING.md)。版本进展与兼容范围见[更新日志](CHANGELOG.md)。
- 发现越权访问、凭据泄露等安全问题，请按[安全反馈指南](SECURITY.md)私下报告。
- 项目自有代码、Logo 和天文台插图采用 [MIT 许可](LICENSE)。运行时及其他依赖见[第三方声明](THIRD_PARTY_NOTICES.md)。

## 仓库导航

下方的目录树列出源码目录和文件的用途。使用单机包时，请参阅包内的 `deploy/quickstart.md`。

<!-- BEGIN GENERATED: scripts.docs.sync_repository_responsibilities -->
<!-- GENERATED BODY: repository-responsibilities/v2; DO NOT EDIT -->
> 目录与职责取自当前仓库文件，链接指向对应实现或说明。

<details>
<summary>展开目录与文件职责</summary>

- **[.github/](.github)**
  - **[workflows/](.github/workflows)**
    - [ci.yml](.github/workflows/ci.yml) — 手工触发远端准出；与本地共用验证入口，真实镜像验收由显式输入选择。
- **[contracts/](contracts/README.md)** — 平台数据契约与工具目录
- **[deploy/](deploy/README.md)** — 部署与运行
- **[docs/](docs/README.md)** — LyraFlock 文档
- **[frontend/](frontend/README.md)** — 工作台前端
- **[release/](release/README.md)** — 当前发布版本与构建信息
- **[scripts/](scripts/README.md)** — scripts 工程与运维脚本
- **[src/](src/README.md)** — src 正式 Python 源码
- **[tests/](tests/README.md)** — 怎样选择测试和判断验收结果
- [.dockerignore](.dockerignore) — 限制通用镜像构建上下文，排除本地状态、凭据、缓存和验证产物。
- [.editorconfig](.editorconfig) — 统一仓库文本编码、换行和主要语言的缩进规则。
- [.gitattributes](.gitattributes) — 固定受跟踪文本的 LF 规范化。
- [.gitignore](.gitignore) — 排除本地依赖、缓存、运行状态和构建验证产物，不忽略交付真源。
- [.importlinter](.importlinter) — Canonical dependency graph roots; physical source paths are owned by tool.lyraflock.repository-layout.
- [.python-version](.python-version) — 锁定受支持的本地工具链版本，供版本管理器和发布身份一致性检查消费。
- [CHANGELOG.md](CHANGELOG.md) — 这里介绍各版本的主要变化、安装方式和使用限制。查看当前源码对应的应用版本，请参阅版本信息。
- [CONTRIBUTING.md](CONTRIBUTING.md) — 建议从一个容易验证的小改动开始。在提交说明里写清楚谁遇到了什么问题、你改了什么，以及其他人怎样验证效果。
- [LICENSE](LICENSE) — 规定项目代码的 MIT 授权条件、版权声明与免责声明。
- [lyfk](lyfk) — 从源码根目录启动 LyraFlock 运维命令，定位与项目版本匹配的 Python。
- [PACKAGE.md](PACKAGE.md) — LyraFlock 是面向个人与团队的自托管智能体平台。服务端负责管理智能体版本，调度单个智能体的任务或多个智能体之间的协作。每次读取资料或调用工具前，服务端都会重新检查权限。
- [pyproject.toml](pyproject.toml) — 声明 Python 运行依赖、开发工具及统一 lint、类型、测试和覆盖率规则。
- [SECURITY.md](SECURITY.md) — 如果发现有人能越权读取资料、取消授权后仍能访问原文、凭据泄露，或工具在未经授权的情况下被调用，请停止尝试。只保留说明问题所必需的证据，并通过下方的私密渠道报告。
- [start.py](start.py) — 启动工作台 HTTP 服务，或读取并显示脱敏的运行配置。
- [THIRD\_PARTY\_NOTICES.md](THIRD_PARTY_NOTICES.md) — 查阅第三方组件的许可和随附声明时，请先确认你使用的是哪个版本。源码中的依赖锁定文件、构建清单和安装目录可以帮助你识别实际使用的组件。
- [uv.lock](uv.lock) — 锁定 Python 依赖的解析版本、来源和校验信息，供 uv 锁定安装与供应链一致性检查消费。

</details>
<!-- END GENERATED: scripts.docs.sync_repository_responsibilities -->
