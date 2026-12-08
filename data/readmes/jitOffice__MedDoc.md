<!--
  MedDoc AI README
  Screenshots are stored under docs/readme-assets/.
  Keep this document aligned with the actual source code and .env.example.
-->
<div align="center">

<table align="center">
  <tr>
    <td align="center" valign="middle" width="112">
      <img src="docs/readme-assets/meddoc-logo.webp" alt="MedDoc 系统 Logo" width="88">
    </td>
    <td align="left" valign="middle">
      <h1>MedDoc AI</h1>
      <h3>智能医疗档案协同系统</h3>
      <p><strong>医疗文书协同 · 全程质量控制 · AI 证据问答 · 医疗数据可视化</strong></p>
    </td>
  </tr>
</table>

<p>
  <strong>产品线上地址：</strong>
  <a href="https://med.jitword.com/">https://med.jitword.com/</a>
  &nbsp;·&nbsp;
  <strong>GitHub 开源地址：</strong>
  <a href="https://github.com/jitOffice/MedDoc">jitOffice/MedDoc</a>
</p>

<p>
  <a href="https://github.com/jitOffice/MedDoc">
    <img src="https://img.shields.io/badge/GitHub-jitOffice%2FMedDoc-181717?logo=github" alt="GitHub Repository">
  </a>
  <a href="https://github.com/jitOffice/MedDoc/blob/main/LICENSE">
    <img src="https://img.shields.io/github/license/jitOffice/MedDoc" alt="GPL-3.0 License">
  </a>
  <img src="https://img.shields.io/badge/Vue-3-42b883?logo=vuedotjs" alt="Vue 3">
  <img src="https://img.shields.io/badge/NestJS-10-ea2845?logo=nestjs" alt="NestJS 10">
  <img src="https://img.shields.io/badge/Prisma-5-2D3748?logo=prisma" alt="Prisma 5">
  <img src="https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite" alt="SQLite">
</p>

</div>

---

## 项目简介

**MedDoc AI** 是一个面向医疗业务场景的智能医疗档案协同系统。项目以医疗档案和临床文书为核心，将文书编辑、多人协作、版本管理、审核归档、医疗质量控制、患者档案、医学知识检索与 AI 问答整合到统一平台。

系统采用前后端分离的 Monorepo 架构，通过服务端身份认证、角色权限与患者/科室/文书数据范围控制，支撑不同医疗岗位在授权范围内协同工作。

MedDoc 的设计重点不是单一的病历编辑页面，而是覆盖医疗文书从创建、编辑、审核、质控到归档的业务过程，并让 AI 回答能够关联检索证据，便于使用者核对来源。

> **医疗安全边界：** MedDoc 提供档案管理、文书协作、质量控制与信息检索辅助能力，不替代医生的临床判断、诊断或治疗决策。AI 生成内容须由具备相应资质的医务人员审核确认。

## 系统界面

<p align="center">
  <img src="docs/readme-assets/01-quality-dashboard.png" alt="MedDoc 全程实时质控工作台" width="100%">
  <br>
  <strong>全程实时质控工作台</strong><br>
  <sub>综合质控评分、病历及时率、缺陷分布、科室排名与常见质控问题</sub>
</p>

<p align="center">
  <img src="docs/readme-assets/02-collaborative-editor.png" alt="MedDoc 协同病历编辑器" width="100%">
  <br>
  <strong>协同病历编辑器</strong><br>
  <sub>病历目录、JitWord 文书编辑、版本操作、实时质控与协作状态</sub>
</p>

<p align="center">
  <img src="docs/readme-assets/03-ai-knowledge-qa.png" alt="MedDoc 医学知识问答" width="100%">
  <br>
  <strong>医学知识问答</strong><br>
  <sub>检索范围选择、AI 回答、引用证据与证据来源展示</sub>
</p>

## 核心功能

### 1. 医疗文书与协同编辑

- 提供医疗文书创建、编辑、保存及版本管理能力。
- 集成 JitWord 文档编辑与协同能力，支持多人协作场景。
- 业务后端负责文档访问授权、协同票据、持久化回调与版本快照等业务侧管理。
- 编辑器将病历正文、文书目录、版本信息和质控信息整合在统一工作界面。

### 2. 审核、归档与只读管理

围绕医疗文书建立可追踪的流转状态：

```text
草稿（draft）
   │
   ▼
提交审核（in_review）
   ├── 退回修改（returned） ──► 重新提交审核
   │
   ▼
审核通过（approved）
   │
   ▼
正式归档（archived）
   │
   ▼
归档只读
```

- 按角色与文书归属控制提交、审核和归档操作。
- 审核退回要求填写意见，重新提交后继续进入审核流程。
- 对非法状态流转、重复操作及并发审核进行服务端校验。
- 归档文书进入只读状态，并保留工作流历史与审计记录。
- 对存在严重质控缺陷的特殊归档场景，提供例外归档申请与复核流程。

### 3. 全程实时质控

- 规则引擎与 AI 语义分析分层协作。
- 内置 30 条质控规则，覆盖时限、完整性、逻辑一致性和规范性等类别。
- 支持文书质控执行、缺陷定位、严重程度展示和正式评分记录。
- 提供质控看板、科室/医生维度统计、常见问题分析。
- 支持整改工单分配、整改反馈、复核、催办及状态跟踪。
- 质控执行结果与文书版本、工作流及审计记录关联。

### 4. AI 医学知识问答与文书辅助

- 支持在系统内配置 DeepSeek、Kimi、通义千问及 OpenAI 兼容服务。
- 支持按知识库、当前病历、患者资料及授权病历范围组织检索。
- 回答展示引用证据与来源信息；证据不足时明确提示，不将推测包装成临床事实。
- AI 服务密钥由服务端加密保存，避免在前端暴露。
- AI 生成的病历内容作为待审核草稿，需由医生确认后才能进入正式文书。

**轻量检索架构：** 使用 SQLite FTS5 全文检索、结构化条件过滤与现有排序机制；当前实现不依赖 Embedding 模型或向量数据库，也不引入 Redis、Kafka 等消息队列作为 AI 检索前置依赖。

### 5. 患者档案与医疗数据

- 患者 360 档案与就诊信息聚合。
- 患者/家属门户通过服务端核验的患者绑定关系访问授权范围内的信息。
- 护士患者授权与诊疗关系管理。
- 生命体征、诊断记录、检查影像及检验报告管理。
- DICOM 影像查看支持多平面重建（MPR）、调窗及相关影像操作。
- 检验结果结构化解析，并通过 ECharts 展示指标及变化趋势。

### 6. 科研、通知与安全审计

- 科研数据查询、去标识化/脱敏处理、最小样本量限制及受控导出。
- 站内通知与业务事件联动。
- 关键业务操作留存审计记录。
- 支持异常访问、频繁查看、异常导出及越权行为等风险事件识别。
- 本地文件存储对路径进行安全约束，降低目录穿越风险。

## JitWord 产品矩阵

MedDoc 是 JitWord 产品矩阵中的医疗档案协同系统。以下为产品矩阵中的官方网站入口：

<table>
  <tr>
    <td align="center" width="25%">
      <h3>JitWord</h3>
      <a href="https://jitword.com/">访问产品官网 ↗</a>
    </td>
    <td align="center" width="25%">
      <h3>JitKnow</h3>
      <a href="https://know.jitword.com/">访问产品官网 ↗</a>
    </td>
    <td align="center" width="25%">
      <h3>JitOffice</h3>
      <a href="https://office.jitword.com/">访问产品官网 ↗</a>
    </td>
    <td align="center" width="25%">
      <h3>PxCharts</h3>
      <a href="https://pxcharts.jitword.com/">访问产品官网 ↗</a>
    </td>
  </tr>
</table>

---

## 角色与权限

系统在共享角色定义与后端 RBAC 权限策略中维护以下角色：

| 角色代码 | 角色 | 主要职责 |
|---|---|---|
| `DOCTOR` | 临床医师 | 负责授权患者的医疗文书创建、书写、提交及相关诊疗业务 |
| `CHIEF` | 科室主任 | 负责本科室文书审核、归档及相关质量管理 |
| `NURSE` | 护理人员 | 在授权范围内参与护理协作、患者相关业务与档案查看 |
| `QC` | 质控专员 | 查看授权范围内的病历质控信息，管理缺陷、整改与复核 |
| `CODER` | 编码员 | 处理医疗编码相关业务 |
| `RESEARCHER` | 科研人员 | 在授权与脱敏规则下查询、分析和导出科研数据 |
| `ADMIN` | 信息管理员 | 管理系统配置、用户角色、权限及安全审计 |
| `PATIENT` | 患者/家属账号 | 通过已核验的绑定关系查看本人或获授权的患者档案摘要 |

> 前端菜单和按钮展示不构成安全边界。最终数据访问权限由后端 JWT、角色、权限及患者/文书/科室数据范围校验决定。

## 技术架构

### 技术栈

| 层次 | 技术 |
|---|---|
| 前端框架 | Vue 3.5、TypeScript、Vite 5 |
| 状态与路由 | Pinia、Vue Router 4 |
| UI 与样式 | Ant Design Vue 4、UnoCSS |
| HTTP 通信 | Axios |
| 数据可视化 | ECharts 5 |
| 医学影像 | Cornerstone3D、dicom-parser |
| 后端框架 | NestJS 10 |
| ORM 与数据库 | Prisma 5、SQLite |
| 身份认证 | JWT、RBAC、服务端权限守卫 |
| 全文检索 | SQLite FTS5 |
| 文档协作 | JitWord SDK 与协同服务 |
| 工程管理 | pnpm Workspace Monorepo、TypeScript、Vitest、Playwright |

### 架构示意

```mermaid
flowchart TB
    U[医疗业务用户] --> WEB[Vue 3 Web 应用]
    WEB <--> JW[JitWord 编辑与协同能力]
    WEB --> API[NestJS API]
    API --> AUTH[JWT / RBAC / 数据范围授权]
    API --> DOC[医疗文书与审核归档]
    API --> QC[质控规则 / 评分 / 整改工单]
    API --> AI[AI 服务与证据问答]
    API --> PAT[患者 / 影像 / 检验 / 科研]
    DOC --> DB[(Prisma + SQLite)]
    QC --> DB
    PAT --> DB
    AI --> FTS[SQLite FTS5 全文检索]
    FTS --> DB
    AI --> LLM[可配置的大语言模型服务]
    API --> FILE[本地文件存储抽象层]
```

### 关键架构说明

- **前后端分离：** Web 端负责页面交互，NestJS 提供统一 API。
- **共享业务类型：** `packages/shared` 维护角色、权限、业务类型及共享定义。
- **存储抽象：** `packages/storage` 提供本地文件存储能力；结构化业务数据使用 SQLite。
- **文档协作边界：** 实时协同能力由集成的 JitWord SDK/协同服务提供；MedDoc 负责业务身份、访问策略、票据和业务侧持久化管理。
- **AI 检索边界：** SQLite FTS5 与结构化条件负责检索及权限过滤，模型负责理解问题和基于证据组织回答。

## 项目目录

以下目录根据当前本机源码整理：

```text
MedDoc/
├── apps/
│   ├── web/                       # Vue 3 前端
│   │   └── src/
│   │       ├── components/        # 编辑器、影像、检验及通用组件
│   │       ├── layouts/           # 应用主布局
│   │       ├── router/            # 路由与页面访问控制
│   │       ├── services/          # API 与前端服务
│   │       ├── stores/            # Pinia 状态管理
│   │       └── views/             # 工作站、编辑器、质控、知识问答等页面
│   └── api/                       # NestJS 后端
│       ├── prisma/                # Schema、迁移、质控规则与种子脚本
│       └── src/
│           ├── common/            # 守卫、过滤器、拦截器、文件存储
│           ├── modules/           # AI、认证、文书、质控、患者等业务模块
│           ├── repositories/      # 数据访问与仓储实现
│           └── prisma/            # Prisma 服务
├── packages/
│   ├── shared/                    # 共享类型、角色、权限与业务定义
│   └── storage/                   # 本地文件存储抽象
├── docs/                          # 技术说明、开发记录与截图
├── prd/                           # 需求、架构、验收文档及原型
├── deploy/                        # Windows 启停与部署脚本
├── data/                          # 本地运行数据（不应提交 Git）
├── .env.example                   # 环境变量模板
├── pnpm-workspace.yaml
└── README.md
```

## 本地开发

### 环境要求

- Windows 10/11、macOS 或 Linux。
- Node.js **20 或更高版本**。
- pnpm **9.15.9**（仓库 `packageManager` 指定版本）。
- JitWord 服务配置：需要真实使用文档协作能力时，配置可访问的 JitWord API 与协同服务。

### 安装依赖

Windows PowerShell 示例：

```powershell
cd D:\MedDoc

# 按 package.json 中指定的版本准备 pnpm
corepack enable
corepack prepare pnpm@9.15.9 --activate

pnpm.cmd install

# 首次初始化环境配置
Copy-Item .env.example .env
```

### 配置环境变量

编辑项目根目录的 `.env`。至少检查以下配置：

| 配置项 | 用途 |
|---|---|
| `NODE_ENV` / `APP_ENV` | 当前运行环境 |
| `PORT` | API 端口，默认 5008 |
| `WEB_PORT` | Web 端口，默认 5173 |
| `DATABASE_URL` | Prisma SQLite 数据库连接 |
| `JWT_SECRET` | JWT 签名密钥；生产环境必须替换为足够强的随机值 |
| `AI_CONFIG_ENCRYPTION_SECRET` | AI 服务配置中 API Key 的服务端加密密钥 |
| `JITWORD_API_BASE_URL` | JitWord API 地址 |
| `JITWORD_TENANT_KEY` / `JITWORD_PROVIDER_KEY` / `JITWORD_CLIENT_SECRET` | JitWord 服务端接入凭据 |
| `JITWORD_ORIGIN` / `JITWORD_ALLOWED_ORIGINS` | 编辑器来源与允许的页面 Origin |
| `JITCOLLAB_BASE_URL` / `JITCOLLAB_CALLBACK_TOKEN` | 协同服务与业务回调校验配置 |

请勿将真实密钥写入源码、README 或提交到 Git。AI 服务商及模型可在系统的 AI 服务设置中配置；启用 AI 配置加密时，应为 `AI_CONFIG_ENCRYPTION_SECRET` 设置独立强随机密钥。

### 数据库初始化与启动

```powershell
# 生成 Prisma Client、准备数据目录并执行已存在的数据库迁移
pnpm.cmd db:prepare

# 同时启动 API 与 Web 开发服务
pnpm.cmd dev
```

启动后访问：

| 服务 | 地址 |
|---|---|
| Web 前端 | http://localhost:5173 |
| 登录页面 | http://localhost:5173/login |
| API 健康检查 | http://localhost:5008/api/health |
| Swagger API 文档 | http://localhost:5008/api/docs |

也可以分别启动：

```powershell
pnpm.cmd dev:api
pnpm.cmd dev:web
```

### 演示数据

普通启动和 `pnpm db:prepare` 不会自动写入演示数据。若要在本地独立演示数据库中初始化虚构演示数据，需要明确设置：

```env
MEDDOC_ALLOW_DEMO_SEED=1
```

然后执行：

```powershell
pnpm.cmd db:seed:demo
```

破坏性重置演示数据还需要额外设置 `MEDDOC_ALLOW_DEMO_RESET=1`，再执行 `pnpm.cmd db:seed:reset`。种子脚本具有环境与数据库路径安全校验，生产环境禁止执行。

**不要将真实患者数据用于公开演示或测试。不要在生产数据库执行演示数据初始化或重置。**

## 构建与测试

根目录提供以下常用命令：

| 命令 | 说明 |
|---|---|
| `pnpm build` | 构建 shared、storage、API 与 Web |
| `pnpm typecheck` | 执行全工作区类型检查 |
| `pnpm lint` | ESLint 代码检查 |
| `pnpm test` | 执行 storage、API 与 Web 测试 |
| `pnpm test:e2e` | 执行 Playwright 端到端测试 |
| `pnpm db:prepare` | 准备数据库、生成 Prisma Client 并执行迁移 |
| `pnpm db:seed:demo` | 显式初始化演示数据 |

Windows PowerShell 环境如果遇到 `pnpm.ps1` 执行策略限制，可使用 `pnpm.cmd` 调用相同命令。Playwright 端到端测试需要可用的 Chrome 浏览器。

## 生产启动

项目提供 Windows PowerShell 启停脚本：

```powershell
# 构建并以生产模式启动
powershell -ExecutionPolicy Bypass -File deploy/start.ps1 -Production

# 停止服务
powershell -ExecutionPolicy Bypass -File deploy/stop.ps1
```

生产启动会校验 JWT 密钥及演示数据开关，并检查所需构建产物和端口状态。正式部署前还需要根据实际网络环境配置反向代理、HTTPS、数据目录、JitWord 服务和 AI 服务。

## 安全与数据保护

- **认证与授权：** 后端统一执行 JWT、角色和权限守卫，关键业务接口不依赖前端隐藏按钮实现安全控制。
- **数据范围：** 患者、文书、科室与临时授权范围在服务端校验；检索先限定授权数据范围，再组织候选证据。
- **文书只读：** 审核中、审核通过及归档状态受文书编辑策略约束，归档后禁止普通编辑。
- **协同票据：** JitWord 接入凭据仅保留在服务端环境；协同票据使用短时效与服务端校验策略。
- **AI 密钥：** 服务商 API Key 由服务端加密保存，不应暴露给浏览器。
- **审计与风险：** 记录关键档案操作、权限变更和敏感行为，并对异常访问进行识别。
- **文件安全：** 本地存储限制相对路径范围，拒绝盘符路径与目录穿越。
- **隐私保护：** 公开仓库不得包含真实患者病历、身份证号、联系方式、数据库、访问令牌或生产密钥。

## 文档与开源

- **GitHub 仓库：** [https://github.com/jitOffice/MedDoc](https://github.com/jitOffice/MedDoc)
- **本地需求与技术资料：** `prd/`
- **开发与集成说明：** `docs/`
- **环境变量模板：** `.env.example`

欢迎通过 GitHub Issues 反馈问题、提出改进建议；欢迎提交 Pull Request。提交前请确保类型检查、Lint 与相关测试通过，并避免提交本地数据库、密钥、日志及患者数据。

## 免责声明

MedDoc AI 是医疗档案协同与信息管理软件示例。部署单位应自行评估适用的医疗质量、数据安全、个人信息保护、网络安全及行业监管要求。系统中的 AI 回答、质控提示和数据分析结果均需由具备相应职责与资质的人员核验，不应被视为独立的临床诊断或治疗建议。

---

<div align="center">

**MedDoc AI · 让医疗档案协同更高效，让质量管理更清晰**

[GitHub 项目主页](https://github.com/jitOffice/MedDoc)

</div>
