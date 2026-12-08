# SuperAgentDroy

[English](README.en.md) · **简体中文**

<p>
  <a href="https://github.com/deepseek-ai/deepseek-harness"><img src="https://img.shields.io/badge/DSH_Bundle-dsh--superagent-6554c0?style=flat-square" alt="DSH Bundle" /></a>
  <img src="https://img.shields.io/badge/Mode-Local--First-333333?style=flat-square" alt="Local-First Mode" />
  <a href="https://github.com/vectorize-io/hindsight"><img src="https://img.shields.io/badge/Memory-Hindsight_Dual--Bank-333333?style=flat-square" alt="Hindsight Dual-Bank Memory" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-333333?style=flat-square" alt="MIT License" /></a>
</p>

面向 DeepSeek Harness（DSH）的个人化本地 SuperAgent 插件——在单窗口实现准全双工对话与多角色后台调度，用双层 Hindsight 记忆库与 Core4 身份核心守护长期上下文。

[**快速安装**](SETUP.md) · [核心理念](docs/000-philosophy.md) · [领域模型](docs/001-domain.md) · [面板说明](docs/005-panel.md) · [部署指南](docs/006-deployment.md) · [架构文档](docs/007-architecture.md)

![SuperAgentDroy 系统架构总览](assets/readme/architecture.zh-CN.png)

SuperAgentDroy 将你的主对话窗口升级为常驻的个人主控中枢（`Droy`）：日常交流、偏好沉淀与快速问答在当前会话内即时响应；复杂的架构设计、代码实现与长文撰写则自动派发至后台独立工作区（`Droy's table`）由专业角色 Worker 并行闭环。当后台 Worker 正在执行时，你依然可以在同一对话框内继续聊天、切换话题或随时补充指令，所有跟进都会在 Worker 的下一跳步边界（Next-Step Auto-Steer）无感生效。

---

<a id="changes"></a>

## 相比官方原型的核心演进

SuperAgentDroy 基于 DeepSeek 官方开源的 [`dsh-superagent-prototype`](https://github.com/deepseek-ai/dsh-superagent-prototype) 深度改造而来。官方原型重点面向团队值守场景（接入 GitHub Webhook、飞书机器人、Source Eval 入站分流与按人配额治理）；SuperAgentDroy 则将其重构为**面向个人开发者的纯本地长期主控助手**，移除了外部集群 webhook 依赖，补齐了个人身份核心、双层记忆隔离与多角色自定义调度体系：

| 维度 | 官方 `dsh-superagent-prototype` | SuperAgentDroy（个人本地深化版） |
| :--- | :--- | :--- |
| **核心场景定位** | 面向多人团队的外部事件分流台（GitHub PR/Issue + 飞书群消息自动值守） | **个人本地优先（Local-First）**长期主控伙伴，开机即用，零外部 Webhook 强依赖 |
| **主控与执行命名** | 工程化内部术语（Router / Executor / Source Eval / Admission） | 直觉化双空间模型：**SuperAgent 主控（`Droy`）** + **后台执行工作台（`Droy's table`）** |
| **对话交互体验** | 偏重后台工单派发与状态流转展示 | **单窗口准全双工对话**：主会话永不阻塞，支持步间自动引导（Next-Step Auto-Steer）与自然简短的口语化反馈 |
| **长期记忆架构** | 基础记忆接入，未针对个人隐私与执行经验做严格分库 | **Hindsight 双层记忆库（Dual-Bank）**：主控独占私有库（`droy-core`）+ 全局经验共享库（`droy-shared`） |
| **身份与边界控制** | 统一运行时提示词规则（Runtime Prompt Parts） | **Core4 四文件身份核心**（`identity.md` / `principles.md` / `relationship.md` / `focus.md`）+ 双重确认审阅、写入前自动备份与三级权限隔离 |
| **Worker 角色体系** | 固定执行器配置，角色与模型绑定颗粒度较粗 | **多角色可定制 Worker 池**（内置 `architect` / `engineer` / `writer`，支持新增自定义角色与独立模型/推理强度） |
| **工作区目录结构** | 混用执行目录与状态缓存 | 物理目录解耦：主控工作区（`Droy`）、工单隔离池（`Droy's table/<ticket>`）、身份核心目录（`Core4`）各自独立 |

---

<a id="features"></a>

> 本项目为基于官方原型独立维护的衍生项目，并非 DeepSeek 官方发布。

## 核心架构特性

### 1. 对话框内准全双工交互与步间自动引导

在传统单线程 Agent 会话中，一旦触发耗时代码检索、多文件重构或长文生成，整个聊天输入框就会陷入漫长的等待。SuperAgentDroy 通过**主控会话（SuperAgent）与后台执行会话（Worker）的双层解耦**，在单个对话框内实现了准全双工（Quasi-Full-Duplex）交互体验：

![对话框内准全双工交互与步间自动引导流程](assets/readme/duplex-flow.zh-CN.png)

- **即时派发，主窗不卡（`orchestrator_dispatch`）**：当你交代耗时任务时，SuperAgent 主控在毫秒级创建工单并移交后台 Worker，随即用简短自然的话语向你确认（不堆砌工单号与内部状态字段），把输入框立刻交还给你。
- **步间无感引导（`orchestrator_direct_followup` + Next-Step Auto-Steer）**：后台 Worker 执行期间，你在主对话框补充的任何新约束或方向调整，都会由主控转化为定向跟进消息注入目标工单，并在 Worker 当前工具调用结束的**下一跳步边界（Next-Step Boundary）**自动生效，无需打断重来。
- **随时急停与收口（`orchestrator_direct_stop`）**：若任务方向改变，只需在对话框说一句“先停一下刚才那个任务”，主控即刻安全终止对应后台 Worker 并保留已完成现场。

![单窗口准全双工真实对话界面](assets/readme/chat-duplex.zh-CN.png)

---

### 2. Core4 身份核心与三级权限隔离边界

为了让个人 Agent 既具备稳定的性格、记忆与默契，又不会在派发后台任务时将个人隐私泄漏给执行器提示词或外部仓库，SuperAgentDroy 建立了 **Core4 身份核心**与严格的**三级权限边界**：

| Core4 文件 | 职责定位 | 典型承载内容 | 访问权限 |
| :--- | :--- | :--- | :--- |
| `identity.md` | **我是谁（身份定义）** | 名字（如 Droy）、角色定位、基础自我认知与职责边界 | **仅受管主控工具开放**；不注入 Worker 提示词 |
| `principles.md` | **判断原则（行事与记忆准则）** | 事实与推断区分、诚实原则、主动联系尺度与安全边界 | **仅受管主控工具开放**；不注入 Worker 提示词 |
| `relationship.md` | **关系约定（我们如何相处）** | 用户画像、双方协作关系、沟通语气偏好与互动约定 | **仅受管主控工具开放**；不注入 Worker 提示词 |
| `focus.md` | **近期焦点（当前关注事项）** | 近期推进的核心目标、阶段性重点与长期主线 | **仅受管主控工具开放**；不注入 Worker 提示词 |

- **确认审阅与写前自动备份（`core/backup`）**：受管 Core4 修改要求明确确认与变更摘要；面板提供 Diff 和两个确认勾选框，并非经过身份认证的双人签名。写入前生成 SHA-256 版本化备份，支持恢复。
- **主控与工作台目录分离（并非 OS 沙箱）**：SuperAgent 主控运行在个人主目录 `Droy`；每个后台工单运行在 `Droy's table/<ticket-name>` 独立子目录，拥有显式的文件读写授权范围（Scope）与禁用命令列表（如禁止未经授权的 `git push`）。

---

### 3. 多角色可定制 Worker 调度池

SuperAgent 主控本身不直接承担繁重的编码或长篇写作，而是根据任务性质将其路由给最契合的专业 Worker 角色。系统内置三大经过深度调优的岗位预设，并支持在面板中自由扩展：

- **架构师（`architect`）**：负责需求边界厘清、跨模块架构设计、接口契约定义与迁移方案评审；默认遵循“未获实现授权不改源码”的严谨规范。
- **工程师（`engineer`）**：负责功能实现、缺陷修复、重构与自动化测试验证；在独立工单目录内闭环编码与自测，严禁宣称未实际运行的测试通过。
- **写作者（`writer`）**：负责中英双语技术文档、架构说明、研究报告与交付材料撰写；强调一手来源核实、结构化表达与事实/推断区分。

每个角色均可独立绑定最适合的 **Provider / Model / Reasoning Effort**（例如为 `architect` 配置高推理强度的推理模型，为 `engineer` 配置高吞吐编码模型，为 `writer` 配置擅长长文与多语言润色的模型），并由 **`3 普通槽 + 1 紧急槽`** 算力池统一调度。

---

<a id="memory"></a>

## Hindsight 双层记忆库架构与部署

SuperAgentDroy 原生集成 [Hindsight](https://github.com/vectorize-io/hindsight) 长期记忆引擎，并创新性地采用**双记忆库（Dual-Bank）应用层分离设计**，将“个人私密上下文”与“跨工单工程经验”彻底分层：

| 记忆库层级 | 默认 Bank 标识 | SuperAgent 主控（`Droy`）权限 | 后台 Worker（`Droy's table`）权限 | 核心存储内容 |
| :--- | :--- | :--- | :--- | :--- |
| **Private Bank（私有记忆库）** | `droy-core` | **完整读写**（Recall / Retain） | **严禁访问**（工具层硬拦截） | 个人偏好、长期规划、跨会话日常对话记忆、只属于你与 Droy 的上下文 |
| **Shared Bank（共享记忆库）** | `droy-shared` | **只读**（Recall） | **允许读写**（Recall / Retain） | 项目架构规范、排错经验、验证记录、代码库约定与可复用的工作日志 |

双层记忆库架构在系统中承担三大核心作用：

1. **个人隐私与工作信息隔离**：私有库（`droy-core`）仅对主控开放，存放个人偏好、关系约定与日常对话背景；主控只读访问共享库（`droy-shared`），后台 Worker 可读写共享库，存放项目规范与工单经验。后台 Worker 在权限层面被硬性阻断访问私有库，减少个人上下文被意外传入工程任务的风险。
2. **解决跨会话信息继承**：无论是新开对话窗口还是跨周期协作，主控都能自动召回长期上下文；Worker 完工后的关键经验也会通过 SQLite Effects 自动沉淀至共享库，解决多窗口、跨 Session 的信息断层。
3. **为后续简化 Trigger 沿 Thread 处理流程打下基础**：官方原型依赖沉重的 `Trigger → Thread` 历史重放链路来维持上下文；有了双层记忆底座后，后续引入日常个人 Trigger 时无需挂载冗长的 Thread 评估链路，即可轻量唤醒并共享上下文。

### 快速启动本地 Hindsight 服务

Hindsight **默认关闭**，本地对话与派单无需部署。可选部署请使用随包附带的 [Hindsight 技能指南](skills/hindsight/SKILL.md) 和[上游说明](https://github.com/vectorize-io/hindsight)：单独配置提取模型及凭据、将端口绑定回环地址、启用服务端认证、初始化双库并验证 retain/recall。不要将凭据贴入聊天或提交到仓库；仅设置容器环境变量不会为 DSH 宿主配置凭据。

随后在 SuperAgentDroy 面板的 **设置 -> 记忆与核心** 页签中填入：

- **Hindsight 服务地址（Endpoint）**：`http://127.0.0.1:8888`
- **API Key 环境变量名**：`HINDSIGHT_API_TENANT_API_KEY`（或指定本地密钥文件路径）
- **Private Bank 名称**：`droy-core`
- **Shared Bank 名称**：`droy-shared`

Bank 名是可配置的兼容默认值，并非个人账号；换名后须先初始化目标 Bank，不会自动迁移原有记忆。
- **自动挂载顶层会话（`autoAttachTopLevelRouters`）**：开启后，新建的顶层对话会自动注入 SuperAgent 主控能力与双层记忆上下文。

---

<a id="interface"></a>

## 面板与界面导览

SuperAgentDroy 在 DeepSeek Harness 内置了完整的原生深色可视化控制台，所有运行态指标、Worker 角色模型与记忆边界均可一屏掌控：

以下截图使用离线演示数据，图中的工单、对话、路径与模型均为示例，不是个人运行记录或必填配置；架构图为概念说明，不代表 OS 沙箱保证。记忆面板展示的是已配置示例，**Hindsight 与自动挂载顶层会话实际均默认关闭**。

### 概览面板（Overview）

实时展示当前主控会话状态、普通/紧急算力槽占用（默认 `3 普通 + 1 紧急`）、正在执行的后台 Direct 工单列表（含负责角色、隔离目录与任务目标）以及 24 小时吞吐统计，支持一键跳转到任一主控或 Worker 会话现场。

![SuperAgentDroy 概览面板](assets/readme/panel-overview.zh-CN.png)

### Connect（0.2.0）

Connect 以固定协调节点管理受邀节点、工作区传输、Git Worktree Worker 隔离、跨节点调度与报告合回、冷历史投影和显式 Handoff。服务映射与 Hindsight Outbox 使用版本及权限栅栏；协调节点离线不会自动选主或提升副本。

「外部服务与 Skills / 操作与诊断」提供 rclone、EasyTier、Tailscale、Hindsight 的 Router-only 配置准备入口与完整计划审阅。健康状态来自具体契约证据，不以进程存活或模型声称成功为准。**默认 App 尚未绑定独立用户批准、受控执行及健康探测 adapter，apply 会拒绝 `UNSUPPORTED`；这不是开箱即用的外部服务安装器。** HTTP/UI 勾选不能代替模型工具无法伪造的带外批准。外部服务默认不安装、不启动，不降级为任意 shell；显式 Host fixture 中验证的批准/执行/健康链路见下方记录。

升级、同包三节点部署与回退步骤见 [Connect 升级指南](<docs/connect-upgrade.md>)；自动化测试与真实三机验收必须分别留存证据，未执行项目不可宣称通过。本次代码构建不会自动更新已运行的 DSH 页面，也没有替你安装 profile 或触碰其他机器。

### Worker 设置面板（Worker Settings）

集中管理多角色岗位预设（`architect` / `engineer` / `writer` 及自定义岗位）的适用场景、岗位提示词与专属模型配置，同时控制系统最大并发 Worker 数、紧急预留槽位、工单执行根目录（`Droy's table`）、工作区准备命令与安全禁用命令。

![SuperAgentDroy Worker 设置面板](assets/readme/panel-worker-settings.zh-CN.png)

### 记忆与核心面板（Memory & Core4）

配置 Hindsight 双层记忆库连接参数与读写策略，并提供内置的 **Core4 身份核心在线编辑器**（支持切换编辑 `identity.md`、`principles.md`、`relationship.md`、`focus.md`，查看目录修订版本与一键恢复历史自动备份）。

![SuperAgentDroy 记忆与核心面板](assets/readme/panel-memory-core.zh-CN.png)

---

<a id="get-started"></a>

## 快速开始

### 1. 环境准备

- 已安装 **DeepSeek Harness（DSH）** 桌面客户端
- 本机已安装 **Node.js `^22.19.0 || >=24.0.0`**、**pnpm `11.7.0`**、**Git >=2.32**；DSH 版本须满足 [package.json](package.json) 的 `engines.dsh`
- （可选）本地或内网可访问的 **Hindsight** 记忆服务实例

### 2. 安装依赖与构建

克隆本仓库并在根目录执行：

```bash
git clone https://github.com/moonoops/dsh-super-agent-droy.git
cd dsh-super-agent-droy
pnpm install --frozen-lockfile
pnpm run build
```

构建生成 `lib/index.js`、类型声明与 `lib/client.js`（已内嵌客户端 CSS）。本项目没有单独的 `bundle` 命令或目录；DSH 应加载**包根目录**，连同清单、patch、提示词、技能、词典及 Core4 模板一起使用。

```bash
pnpm run check       # 类型检查、全量测试及前后端构建
pnpm pack            # 先构建，再生成本地安装归档
```

包保留 `private` 标记，本次不向 npm 发布。开发依赖与本轮契约验证锁定 DSH `0.2.1-alpha.2`；其他 alpha/rc 版本仍须核对宿主契约，不以 semver 范围代替实测。版本变化见 [变更记录](<CHANGELOG.md>)。

### 3. 链接 DeepSeek Harness 并启用主控预设

先选择实际 profile 并备份其配置，然后从仓库根目录执行以下三条命令（`desktop` 仅为示例，勿盲目覆盖已有配置）：

```sh
export PROFILE_DIR="${DSH_HOME:-$HOME/.dsh}/profiles/desktop" PACKAGE_DIR="$(pwd)"
node --input-type=module -e 'import fs from "node:fs"; import path from "node:path"; const f=path.join(process.env.PROFILE_DIR,"package.json"); const p=JSON.parse(fs.readFileSync(f,"utf8")); p.dependencies={...p.dependencies,"dsh-superagent":"link:"+process.env.PACKAGE_DIR}; p.dsh??={}; p.dsh.profile??={}; p.dsh.profile.bundles=[...new Set([...(p.dsh.profile.bundles??[]),"dsh-superagent"])]; fs.writeFileSync(f,JSON.stringify(p,null,2)+"\n")'
pnpm --dir "$PROFILE_DIR" install
```

再按下述步骤合并本地 patch、选择工作区并显式重载；这些安装示例不会自动执行。

1. 按 [本地安装指南](SETUP.md#2a-local-mode-setup-mode-local--recommended) 将**包根目录**链接至所选 DSH profile，加入 `dsh.profile.bundles`，安装 profile 依赖，并合并[本地模式配置](examples/local.cordis.patch.yml)。必须设置绝对 `stateDir`；`mode` 默认是 `local`。
2. 重载 DSH，打开 **SuperAgentDroy** 面板。无需 GitHub/飞书账号、Hindsight 服务或单独配置岗位模型。新 Router/Worker 默认继承宿主模型；配置映射在宿主目录中不存在时同样回退，不覆盖已有会话的模型选择。
   - **主控工作区（`Droy`）**：首次使用前在「设置 → 执行」明确选择自己的绝对目录；`~/Documents/Droy` 仅保留为兼容默认值，不代表必须使用该位置。
   - **Worker 执行工作台（`Droy's table`）**：默认 `<stateDir>/table`。
   - **Core4 身份核心目录**：可选，留空仅预览中性模板；配置自己的目录并确认审阅后的写入，才会初始化四个文件。
3. 在新对话选择 **SuperAgent模式**（技术 ID：`dsh-superagent-router`）；派发的 Worker 使用 **Worker模式**（`dsh-superagent-worker`）。也可按需启用 `autoAttachTopLevelRouters` 自动挂载新顶层会话。

完整步骤及排错见 [SETUP.md](SETUP.md) 和[部署指南](docs/006-deployment.md)。可选服务 CLI 需要 Unix、Python 3 与 tmux，是面向可写 checkout 的管理工具，不是桌面本地模式的依赖，也不承诺全局只读安装下的跨平台守护能力。

---

<a id="roadmap"></a>

## 路线图与迭代状态

- [x] **Local-First 纯本地主控改造**：剥离 GitHub / 飞书强耦合与繁琐的研发 Trigger/Thread 评估链路，配置 profile 链接与状态目录后即可本地启动主控与工单池
- [x] **单窗口准全双工交互闭环**：实现后台非阻塞派发（`orchestrator_dispatch`）、步间自动引导（Next-Step Auto-Steer）与即时急停
- [x] **Hindsight 双层记忆库隔离**：落盘 `droy-core` 私有记忆库与 `droy-shared` 共享记忆库的权限硬边界与跨会话信息继承
- [x] **Core4 四文件身份核心**：内置面板在线编辑器、双重确认审阅、SHA-256 版本校验与写前自动备份回滚
- [x] **多角色 Worker 岗位预设与独立模型绑定**：支持 `architect`、`engineer`、`writer` 及自定义角色按需动态注入提示词并路由至对应模型
- [x] **中英双语界面与文档体系**：完整的 `zh-CN` / `en` 客户端词典、双语架构图与真实 UI 离线渲染验证
- [ ] **轻量化日常个人 Trigger 与简化 Thread 处理流**：引入日程、本地文件变更、桌面通知等适合日常个人使用的 Trigger，并依托双层记忆库简化 Trigger 沿 Thread 的处理流程
- [ ] **多模态交互与前端视图扩展**：在主控对话与后台工单中原生支持文生图、语音对话、视频生成及可扩展前端面板视图
- [ ] **去中心化的 Mesh 协同架构**：支持个人超级助理在本地桌面端、Mac mini、家庭 NAS 与云端节点之间去中心化组网、任务流转与状态同步
- [ ] **Android / iOS Droy 客户端互联**：与移动端项目 [Droy](https://github.com/moonoops/Droy) 打通，实现手机端与桌面端的跨设备对话接力、工单通知与双层记忆共享

---

<a id="faq"></a>

## 常见问题（FAQ）

### Hindsight 连接排错

- `DISABLED` 表示功能未启用；本地对话/派单不需要开启。确认 endpoint、端口及两个 Bank 均已初始化，再主动启用。
- `AUTH` 对应直连 HTTP 401/403：检查 DSH Host 进程能否读取所配置的环境变量或密钥文件；不要把密钥放进聊天。Connect 的授权拒绝可能仅返回 `FORBIDDEN`，不能据此伪造 HTTP 状态。
- `TIMEOUT` / `UNAVAILABLE`：检查 endpoint、回环绑定、网络与服务可达性；`RATE_LIMITED` 按上游限流退避。`UPSTREAM` / `INVALID_RESPONSE` 检查服务版本及 API 契约。
- 工具返回的 `code`、`stage`、`retryable` 与可选 `status` 是诊断依据；页面未就绪或异步写入已接收均不等于记忆提取完成。

<details>
<summary><strong>Q1：SuperAgentDroy 的后台 Worker 与普通内置 subagent 有什么本质区别？</strong></summary>
<p>
普通 <code>subagent</code> 是当前会话回合内的同步或半同步子调用，父会话通常需要等待其返回结果后才能结束当前回合；而且子代理默认共享同一工作区上下文。SuperAgentDroy 的后台 Worker 则由独立的持久化 Ticket 驱动，运行在物理隔离的 <code>Droy's table/&lt;ticket&gt;</code> 目录中，拥有独立的生命周期、角色模型与双层记忆权限边界。主控派发后当前对话回合立即结束，你可以零等待继续聊天，并通过步间引导随时向运行中的 Worker 追加指令。
</p>
</details>

<details>
<summary><strong>Q2：如果不部署 Hindsight 记忆服务，插件还能正常使用吗？</strong></summary>
<p>
完全可以。Hindsight 双层记忆库属于可插拔增强模块。未开启 Hindsight 时，SuperAgentDroy 的单窗口准全双工对话、多角色 Worker 后台调度、<code>Droy's table</code> 隔离工作区以及 Core4 身份核心文件（<code>identity.md</code> / <code>principles.md</code> / <code>relationship.md</code> / <code>focus.md</code>）均基于本地文件系统完整运作。
</p>
</details>

<details>
<summary><strong>Q3：为什么后台 Worker 不能直接读取 Core4 文件和 Private Bank（droy-core）？</strong></summary>
<p>
Core4 不会自动注入 Worker 提示词，受管私有记忆工具也会拒绝 Worker 访问。这是应用与工具边界，并非 OS 沙箱或 Hindsight 租户隔离；同一系统用户下的无限制 shell 仍可能读取可访问的文件与凭据。需要更强隔离时，请使用专用系统用户或容器以及服务端访问控制，并避免把私密上下文写进派单目标。
</p>
</details>

<details>
<summary><strong>Q4：后台 Worker 正在改代码或写文档时，我在对话框里追加的新要求会打断它吗？</strong></summary>
<p>
不会粗暴打断正在执行的原子步骤。主控通过 <code>orchestrator_direct_followup</code> 将你的补充要求投递到该工单的输入队列，Worker 会在当前工具步骤完成后的<strong>下一跳步边界（Next-Step Auto-Steer）</strong>立即读取并融入后续执行计划；只有在你明确要求停止时，主控才会调用 <code>orchestrator_direct_stop</code> 终止任务。
</p>
</details>

---

<a id="acknowledgements"></a>

## 致谢与参考来源

SuperAgentDroy 的设计与演进站在以下优秀开源项目与技术社区的肩膀之上，谨此致谢：

- [**DeepSeek Harness（DSH）**](https://github.com/deepseek-ai/deepseek-harness)：提供强大的多会话 Agent 运行时、客户端插件插槽体系与原生工具链支持。
- [**dsh-superagent-prototype**](https://github.com/deepseek-ai/dsh-superagent-prototype)：DeepSeek 团队开源的 Super-agent 官方原型实现，以及配套技术文章 *Exploring Super-agent Design: Towards a More Autonomous Agent System* 对主控与执行器解耦架构的深刻阐述。
- [**Hindsight**](https://github.com/vectorize-io/hindsight)：Vectorize 团队开源的 Agent 长期记忆系统，为本项目的 `droy-core` / `droy-shared` 双层记忆隔离提供了坚实底座。
- [**LINUX DO 社区**](https://linux.do)：感谢社区伙伴们的测试、反馈与一路支持。

---

<a id="license"></a>

## 开源协议

本项目基于 [**MIT License**](LICENSE) 开源，由 [**@moonoops**](https://github.com/moonoops) 维护与持续演进。欢迎提交 Issue 或 Pull Request 共同完善个人化 SuperAgent 体验。

### 文档导航索引

| 文档路径 | 内容概要 |
| :--- | :--- |
| [`SETUP.md`](SETUP.md) | 从零配置本地工作区、Hindsight 记忆服务与插件导入的完整手把手指南 |
| [`docs/000-philosophy.md`](docs/000-philosophy.md) | 个人化 SuperAgent 的设计哲学、准全双工交互理念与边界原则 |
| [`docs/001-domain.md`](docs/001-domain.md) | 主控（`Droy`）、工单池（`Droy's table`）、Core4 与双层记忆的领域模型定义 |
| [`docs/005-panel.md`](docs/005-panel.md) | 概览、执行、Worker 设置与记忆核心四大面板页签的详细操作说明 |
| [`docs/006-deployment.md`](docs/006-deployment.md) | 本地构建、Bundle 打包、环境变量与 Hindsight 容器化部署手册 |
| [`docs/007-architecture.md`](docs/007-architecture.md) | 服务端调度引擎、SQLite 状态机、步间引导机制与权限拦截的技术架构详解 |
| [Connect 架构](<docs/connect-architecture.md>) | 通用节点设计、核心契约与验收边界 |
| [Connect 升级指南](<docs/connect-upgrade.md>) | 0.2.0 同包部署、安全审批与保留数据回退 |
| [变更记录](<CHANGELOG.md>) | 版本变化、兼容性与验证边界 |
| [`LICENSE`](LICENSE) | MIT 开源许可证全文 |
