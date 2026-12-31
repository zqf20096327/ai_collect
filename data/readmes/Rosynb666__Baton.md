<p align="center"><strong>简体中文</strong> · <a href="README_EN.md">English</a></p>

# Baton

**让 Codex 或 Claude Code 在独立的 Git worktree 里改代码、跑测试，由你审阅 Diff 后应用到主工作区。**

Baton 是本地运行的工作流画布。你可以把命令行 Agent、测试命令和人工审批连起来，按测试结果走不同分支，也可以附带意见打回指定步骤。

[下载 v0.4.2](#下载与启动) · [免密钥试跑](#试跑-git-worktree-示例) · [从源码构建](#从源码构建)

[![Baton 审阅节点显示 Git worktree 中的一行修复，等待人工审批](https://raw.githubusercontent.com/Rosynb666/Baton/main/docs/assets/Baton-worktree-preview.png)](https://github.com/Rosynb666/Baton/blob/main/docs/assets/Baton-worktree-demo.mp4)

[观看 30 秒视频（MP4）](https://github.com/Rosynb666/Baton/blob/main/docs/assets/Baton-worktree-demo.mp4) · [查看 GIF](https://github.com/Rosynb666/Baton/blob/v0.4.2/docs/assets/worktree-demo.gif)

约 30 秒实录。订单金额恰好达到免运费门槛时，测试失败。示例在独立 worktree 中应用固定补丁，跑通回归测试，再提交 Diff 给你审批。

## 下载与启动

各平台便携包与示例对应同一版本。解压到可写目录，运行对应的启动脚本。

| 平台 | v0.4.2 便携包 | 启动 |
| :--- | :--- | :--- |
| Windows 10 / 11 · x64 | [ZIP](https://github.com/Rosynb666/Baton/releases/download/v0.4.2/baton-v0.4.2-windows-x86_64.zip) | 双击 `start.bat`，或在 PowerShell 运行 `.\start.ps1` |
| macOS · Apple Silicon | [tar.gz](https://github.com/Rosynb666/Baton/releases/download/v0.4.2/baton-v0.4.2-macos-arm64.tar.gz) | 进入解压目录，运行 `./start.sh` |
| Linux · x64 | [tar.gz](https://github.com/Rosynb666/Baton/releases/download/v0.4.2/baton-v0.4.2-linux-x86_64.tar.gz) | 进入解压目录，运行 `./start.sh` |
| Linux · ARM64 | [tar.gz](https://github.com/Rosynb666/Baton/releases/download/v0.4.2/baton-v0.4.2-linux-arm64.tar.gz) | 进入解压目录，运行 `./start.sh` |

[GitHub Release](https://github.com/Rosynb666/Baton/releases/tag/v0.4.2) · [SHA-256 校验值](https://github.com/Rosynb666/Baton/releases/download/v0.4.2/SHA256SUMS.txt) · [更新日志](CHANGELOG.md)

默认访问地址为 [http://127.0.0.1:3840](http://127.0.0.1:3840/)。无头或 SSH 环境下可在终端查看地址。按 <kbd>Ctrl</kbd> + <kbd>C</kbd> 停止服务。

<details>
<summary>自定义监听地址和端口</summary>

```bash
# macOS / Linux
PORT=3841 ./start.sh
HOST=0.0.0.0 PORT=3840 BATON_NO_BROWSER=1 ./start.sh
```

```powershell
.\start.ps1 -Port 3841
```

</details>

> [!NOTE]
> Windows 包尚无 Authenticode 签名，macOS 包使用临时签名且未经 Apple 公证，系统可能提示无法验证发布者。升级前请停止旧实例并完整备份 `data/`。等待人工审批的运行会保留，因服务中断遗留的运行会标记为失败。

## 试跑 Git worktree 示例

安装 Git 和 Python 3.9+，按示例说明创建一次性 Git 仓库并导入工作流。Baton 先复现失败，再在独立 worktree 中应用固定补丁并重跑测试。打开审核节点查看 Diff，选择应用到示例仓库或拒绝并回滚。整个示例无需模型 API 密钥。

[试跑说明](examples/worktree-review/README.md)也包含如何把固定补丁步骤换成已安装并登录的 Codex 或 Claude Code CLI。

## 核心亮点

- **审批与修订**。在画布上查看每一步的输出、耗时和费用。可带批注放行，或打回指定上游节点并保留修订历史。
- **按测试结果编排**。用退出码、正则或 JSON 字段选择后续节点，为修复循环设定重试次数和运行预算。
- **按节点续跑**。修改提示词或代码后从指定节点续跑，复用符合缓存条件的结果。
- **本地工作台**。便携包内置浏览器界面，工作流和运行历史默认保存在本机 SQLite。支持接入模型 API、本机 Agent 和 MCP 工具。

## 试跑产品策划示例

![产品策划工作流的模拟运行结果](https://raw.githubusercontent.com/Rosynb666/Baton/v0.4.2/docs/assets/workflow.jpg)

无需填写任何 API 密钥，1 分钟即可在本地完整体验多模型接力与断点续跑：

1. **选择示例**：点击左上角的工作流名称，从 7 套内置示例中选择 **「产品策划与商业分析工作流」**，保留默认模拟模型。
2. **输入构想**：点击 **「产品构想输入」** 节点，换成你自己的想法（或直接使用默认示例），然后点击右上角 **「运行工作流」**。
3. **审阅产物**：等待底部状态栏显示 **「已完成 · `5 / 5`」** 后点击 **「查看结果」**；也可展开底部 **「控制台」** 逐节点查看输出、Token 与耗时。
4. **体验续跑**：试着修改原型节点的提示词并点击该节点的 **「续跑」**，观察未改动的上游节点如何命中缓存跳过、仅重跑受影响的下游步骤。

> [!NOTE]
> 模拟模型仅用于熟悉编排与界面，输出为演示数据。要接入真实模型，请打开左侧 **「接入源」** 配置服务，点击 **「测试并获取模型」** 后为各节点指定可用模型。接入外部服务时节点输入会发往对应服务并可能产生费用。

---

## 节点与架构

```mermaid
flowchart LR
  subgraph Studio["React Flow 本地画布工作台"]
    A["任务输入 / Prompt 生成 DAG"] --> B["11 类节点可视化编排"]
    B --> C["控制台 · 阅读器 · 费用看板"]
  end

  subgraph Engine["Rust 并行执行引擎 (Axum + Tokio + SQLite)"]
    D["DAG 调度与并发 JoinSet"] --> E["BLAKE3 内容寻址缓存"]
    E --> F["MiniJinja 提示词与方言翻译"]
  end

  subgraph Targets["模型 · 沙盒 · 工具 · 本机 Agent"]
    G["多模型 API / 中转站 / A·B 竞技场"]
    H["代码沙盒 (Python / Node·TS / Rust / LaTeX / Shell)"]
    I["工具与 MCP (HTTP / DOI / stdio MCP)"]
    J["本机 Agent 复现 (Antigravity / Claude / Codex / DSH)"]
  end

  B -->|REST + SSE| D
  F --> G & H & I & J
  G & H & I & J --> K{"审稿循环 / 人工检查点"}
  K -->|打回修订| D
  K -->|通过交付| L["REPORT.md · 代码 ZIP · Runbook 复现包"]
```

<details>
<summary><strong>查看 11 类编排节点与 7 套内置工作流</strong></summary>

### 11 类画布节点

| 分类 | 节点类型 | 核心能力 |
| :--- | :--- | :--- |
| **输入与编排** | `任务输入` · `智能路由` · `提示词模板` | 承载多模态附件与任务文本；按领域自动路由；复用 38 套跨学科 MiniJinja 模板 |
| **模型与对比** | `领域模型` · `A/B 竞技场` | 为不同步骤指定最擅长的模型或本机 Agent；支持多模型并排盲测与择优 |
| **执行与工具** | `代码沙盒` · `工具 / MCP` | 本地运行 Python / Node·TS / Rust / LaTeX / Shell 校验；调用 HTTP、Crossref DOI 与 stdio MCP Server |
| **质量与协作** | `审稿循环` · `人工检查点 (HITL)` | 结构化打分与自动打回修订；在关键节点暂停等待人工审批或桌面端回填 |
| **汇聚与复用** | `产物汇聚` · `子工作流` | 合并多分支产物；支持框选多节点一键打包为可复用的子工作流 |

### 7 套开箱即用工作流

- **产品策划与商业分析工作流**：竞品拆解 + PRD + 交互原型 + 评审门控
- **全栈研发多模型工作流**：后端架构 + 前端实现 + 契约沙盒 + 审查循环
- **AI Agent / RAG 与全栈系统闭环**：架构设计 + AI 评测 + 数据库 + 前端 + 安全审计
- **代码重构、算法性能优化与回归验证流**：RCA 诊断 + 算法优化 + 重构 + 沙盒压测 + ADR 文档
- **通用科研论文全链路**：理论建模 + 神经网络/PINN 实验 + 数据图可视化 + 论文撰写 + 审稿
- **科研全自动多模型工作流**：公式推导 + 代码沙盒验证 + 论文起草 + 审稿循环
- **智能领域路由工作流**：按任务领域自动分发给对应专长模型

</details>

---

## 一起维护 Baton

我们正在寻找愿意长期共同维护 Baton 的开发者。可以先挑一个自己常用的功能，在 [Issues](https://github.com/Rosynb666/Baton/issues) 留下复现步骤或改动思路，也可以直接提交带测试的 PR。

<table>
  <tr>
    <td width="64%" valign="top">
      <p><strong>你可以从这些方向切入：</strong></p>
      <ul>
        <li><strong>画布与交互 · React / TypeScript</strong><br>在窄窗口里体验连线、撤销和快捷键，为遇到的问题补一条交互测试。</li>
        <li><strong>执行引擎 · Rust / SQLite</strong><br>为审批恢复、子工作流嵌套和 BLAKE3 缓存补充回归用例。</li>
        <li><strong>模型与本机 Agent 接入</strong><br>用模拟响应验证模型参数、超时处理与桌面端回填流程。</li>
        <li><strong>跨平台测试与工作流示例</strong><br>在干净环境中验证启动脚本，或分享脱敏后的实战工作流模板。</li>
      </ul>
      <p>
        📖 <a href="CONTRIBUTING.md"><strong>贡献指南</strong></a> &nbsp;·&nbsp;
        🛠️ <a href="MAINTENANCE.md"><strong>源码目录与打包</strong></a> &nbsp;·&nbsp;
        🧪 <a href="qa/README.md"><strong>测试说明</strong></a>
      </p>
    </td>
    <td width="36%" align="center" valign="middle">
      <a href="https://raw.githubusercontent.com/Rosynb666/Baton/v0.4.2/docs/assets/qq-group.jpg">
        <img src="https://raw.githubusercontent.com/Rosynb666/Baton/v0.4.2/docs/assets/qq-group.jpg" width="188" alt="Baton 项目维护 QQ 群二维码，群号 375274432">
      </a>
      <br>
      <a href="https://qm.qq.com/q/GjtuJ21ZKK"><strong>加入维护 QQ 群 · 375274432</strong></a>
      <br>
      <sub>点击链接、QQ 扫码或搜索群号</sub>
    </td>
  </tr>
</table>

---

## 从源码构建

前端使用 **React 19 + TypeScript + React Flow**，Rust 服务将编译后的静态页面直接嵌入单二进制可执行文件中，工作流与运行历史保存在本机 **SQLite** 数据库中。

**构建环境要求**：Rust `1.89+`、Node.js `22` 或 `24`、npm 及系统编译工具；运行完整测试需要 Python `3.9+`（首次构建需联网拉取依赖）。

<details>
<summary><strong>macOS / Linux 从源码构建</strong></summary>

```sh
git clone https://github.com/Rosynb666/Baton.git
cd Baton
(cd web && npm ci && npm test && npm run build)
cargo build --release --locked --bin baton
./target/release/baton serve --port 3840
```

</details>

<details>
<summary><strong>Windows 10 / 11 x64 从源码构建</strong></summary>

安装 Rust MSVC 工具链及 Visual Studio Build Tools 的「使用 C++ 的桌面开发」组件。以下 PowerShell 命令会自动完成测试、编译、打包校验并启动工作台：

```powershell
git clone https://github.com/Rosynb666/Baton.git
cd Baton
.\scripts\build-windows.ps1
.\start.ps1
```

</details>

---

## 进阶用法

<details>
<summary><strong>用本机 Agent 复现工作流（Antigravity / Claude / Codex / DeepSeek Harness）</strong></summary>

打开工作台的 **Agent 复现** 或 **接入源**。选择 **「仅生成复现包」** 会写出 Runbook、Manifest、提示词和独立工作流快照，不会启动外部工具；使用桌面接入源的专家节点会等待用户回填回复。自动审稿和模型对比需要直接返回产物的接入源。命令行参数可用引号保留路径中的空格。

CLI 的模型记录区分「已请求的模型」与「工具自行选择的模型」，默认模型列表仅作示例，使用前请填入目标工具支持的模型标识。

| 本机 Agent | 探测与执行方式 |
| :--- | :--- |
| **Antigravity / Claude / Codex** | 同时探测终端 CLI（含 Windows `.cmd`/`.bat`/`.exe` shim）与本机桌面端应用（macOS `/Applications/*.app`、Windows 开始菜单 `.lnk` 及常见安装路径 `.exe`） |
| **DeepSeek Harness** | 桌面端专属模式（无终端 CLI）：自动探测桌面端，生成 Runbook + Manifest + `PROMPT.txt`，复制启动提示词到剪贴板并拉起窗口与目录，按 <kbd>Cmd/Ctrl</kbd> + <kbd>V</kbd> 即可复现 |
| **自定义 CLI / 自定义桌面端** | 支持任意第三方 CLI 命令模板或本机 `.app` / `.exe` / `.lnk` 应用 |

</details>

<details>
<summary><strong>画布编辑、提示词模板、运行历史与快捷键一览</strong></summary>

- **编排**：从节点库选择或拖入 11 类节点；双击空白处定位；点击普通连线上的加号可直接插入节点（审稿回线与子流边界不支持直接插入，显式引用旧节点的模板需自行核对）。
- **提示词**：在用户模板中输入 `{{` 唤出上游变量补全 — `{{ input }}` 读取直接上游合并内容，`{{ step_id.output }}` 读取指定上游节点输出。支持放大编辑、保存及对照最近 12 个提示词快照（编辑器中 Token 数按字符长度估算）。
- **运行**：支持单节点运行、指定节点续跑、BLAKE3 缓存、人工检查点与 A/B 模型对比。手动选择的竞技场每次都需要确认；并行审批依次处理，嵌套审批在父运行的子流节点中完成。
- **本地编码闭环（Git 沙盒与受控修复）**：
  - **Git worktree + Diff 审核**。启用 Git worktree 后，节点在独立工作区和临时分支中运行。到达人工检查点后可审阅 Diff，选择把补丁应用到主工作区或丢弃临时工作区。
  - **人工审核交互升级（Resume with Feedback）**：断点暂停时支持直接编辑上游产出、输入自然语言批注并在放行后自动注入下游上下文、或定点打回任意上游节点重跑并对比历史轮次。
  - **条件路由与受控自动修复循环**：路由与连线支持基于退出码（Exit Code）、正则与 JSON 字段判断分支；工程沙盒支持配置失败回流目标与 **最大重试次数（Max Retries）**，并与 **单次运行预算上限（Budget Cap）** 构成双保险熔断——超限自动挂起转为人工审核确认而非死循环或硬中断。
- **历史**：切换工作流不会中断后台任务，可从历史记录随时重新进入。带快照的历史运行即使原节点已被移除仍可完整审阅（早期无快照记录除外）。
- **导出**：在工作流管理中导入/导出 JSON；在运行统计中一键下载 `REPORT.md` 与抽取代码交付包；Agent 复现支持先落盘复现文件再按需拉起工具。

| 操作 | macOS | Windows / Linux |
| :--- | :--- | :--- |
| 搜索节点、工作流和命令 | <kbd>⌘</kbd> + <kbd>K</kbd> | <kbd>Ctrl</kbd> + <kbd>K</kbd> |
| 定位节点 | <kbd>⌘</kbd> + <kbd>F</kbd> | <kbd>Ctrl</kbd> + <kbd>F</kbd> |
| 保存 / 运行或前往审批 | <kbd>⌘</kbd> + <kbd>S</kbd> / <kbd>⌘</kbd> + <kbd>Enter</kbd> | <kbd>Ctrl</kbd> + <kbd>S</kbd> / <kbd>Ctrl</kbd> + <kbd>Enter</kbd> |
| 复制选中节点 | <kbd>⌘</kbd> + <kbd>D</kbd> | <kbd>Ctrl</kbd> + <kbd>D</kbd> |
| 撤销 / 重做 | <kbd>⌘</kbd> + <kbd>Z</kbd> / <kbd>⇧</kbd> + <kbd>⌘</kbd> + <kbd>Z</kbd> | <kbd>Ctrl</kbd> + <kbd>Z</kbd> / <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Z</kbd> |
| 框选多个节点并打包为子流 | 按住 <kbd>Shift</kbd> 拖动 | 按住 <kbd>Shift</kbd> 拖动 |
| 快捷键说明 / 收起当前面板 | <kbd>?</kbd> / <kbd>Esc</kbd> | <kbd>?</kbd> / <kbd>Esc</kbd> |

<sub>窄窗口下，部分工具入口会自动收进右上角的「更多操作」菜单中。</sub>

</details>

<details>
<summary><strong>无头 CLI 命令行模式</strong></summary>

```bash
# 查看内置工作流列表
./bin/baton --db ./data/baton.db list

# 零密钥无头运行完整示例工作流
./bin/baton --db ./data/baton.db run wf-product-strategy --force
```

</details>

---

## 数据与执行环境

- **数据存储**：默认目录为 `data/`，数据库文件为 `data/baton.db`，可通过 `BATON_DB_PATH` 或 `--db` 覆盖。请勿让两个 Baton 进程同时读写同一份数据库。
- **凭证隔离与密钥安全**：
  - 接入源 API Key 与节点配置支持 `${ENV_VAR}` 环境变量占位符（如 `${OPENAI_API_KEY}`、`${WORKSPACE}`），仅在运行时解析，不以明文落入工作流定义与运行快照。
  - 界面保存明文 API Key 时，优先写入系统钥匙串（macOS Keychain / Windows Credential Manager / Linux Secret Service），SQLite 仅保存 `keychain://baton/<provider_id>` 引用；无头环境不可用时自动降级并提示改用 `${ENV_VAR}`。
  - 导出工作流（界面「安全导出 JSON」或 `baton export`）默认自动扫描并脱敏泄露的 API Key / Token / 私钥，并将本机绝对路径规范化为 `${WORKSPACE}` 相对变量，方便安全分享模板。
- **本地运行依赖**：Python、Node、Rust 与本机 Agent 节点依赖宿主机已安装的对应工具链；TS / TSX 节点执行语法校验而非项目级类型检查，JavaScript 片段会在本机执行。便携包请保留同目录下的 `bin/typescript.cjs` 与授权文件。

> [!CAUTION]
> **安全边界提示**：建议仅在可信本机环境使用，保持默认监听地址 `127.0.0.1`。代码沙盒、命令工具和本机 Agent 可访问宿主机资源；运行外部导入的工作流前请先检查节点内容与外部连接，对外分享复现包前请核对是否包含任务输入与本机路径。

---

## 项目动态 · Activity &amp; Star History

<p align="center">
  <a href="https://github.com/Rosynb666/Baton/stargazers"><img src="https://img.shields.io/github/stars/Rosynb666/Baton?style=flat-square&color=0EA5E9&label=Stars" alt="GitHub Stars"></a>
  <a href="https://github.com/Rosynb666/Baton/network/members"><img src="https://img.shields.io/github/forks/Rosynb666/Baton?style=flat-square&color=3B82F6&label=Forks" alt="GitHub Forks"></a>
  <a href="https://github.com/Rosynb666/Baton/issues"><img src="https://img.shields.io/github/issues/Rosynb666/Baton?style=flat-square&color=7C3AED&label=Issues" alt="Open Issues"></a>
  <a href="https://github.com/Rosynb666/Baton/commits/main"><img src="https://img.shields.io/github/commit-activity/m/Rosynb666/Baton?style=flat-square&color=EC4899&label=Commits" alt="Commit Activity"></a>
</p>

<p align="center">
  <a href="https://star-history.com/#Rosynb666/Baton&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rosynb666/Baton&type=Date&theme=dark">
      <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=Rosynb666/Baton&type=Date">
      <img alt="Baton Star History Chart" src="https://api.star-history.com/svg?repos=Rosynb666/Baton&type=Date" width="100%">
    </picture>
  </a>
</p>

---

## 许可与第三方声明

Baton 采用 **[MIT 许可证](LICENSE)** 开源，允许自由使用、修改、分发与商用；分发本软件副本或实质性部分时请保留版权声明与许可声明。

第三方组件遵循各自原始许可证，详见：[前端依赖声明](web/THIRD_PARTY_NOTICES.txt) · [Rust 依赖声明](THIRD_PARTY_RUST.txt) · [补充署名](NOTICE.txt)。

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Rosynb666/Baton/v0.4.2/docs/assets/divider-dark.svg">
    <img src="https://raw.githubusercontent.com/Rosynb666/Baton/v0.4.2/docs/assets/divider-light.svg" width="100%" alt="">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/Rosynb666/Baton/releases/latest">获取最新版</a> &nbsp;·&nbsp;
  <a href="https://github.com/Rosynb666/Baton/issues">提交反馈</a> &nbsp;·&nbsp;
  <a href="CONTRIBUTING.md">参与贡献</a> &nbsp;·&nbsp;
  <a href="https://github.com/Rosynb666">维护者 Rosy</a>
</p>
