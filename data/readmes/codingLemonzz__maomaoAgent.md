<div align="center">
  <img src="docs/maomao-logo.png" alt="MaoMaoAgent Logo" width="108" height="108" />
  <h1>MaoMaoAgent · 企业级多 Agent 治理与协作工作台</h1>
  <p>
    基于 <strong>RuoYi-Vue-Plus 6.x</strong> + <strong>DeepSeek Harness (DSH)</strong> 构建的企业级多 Agent 权限隔离、集中管控与安全沙箱执行平台
  </p>
  <p>
    <a href="README_EN.md">English</a> ·
    <a href="#界面预览">界面预览</a> ·
    <a href="#为什么选择-maomaoagent对比原生-dsh">对比原生 DSH</a> ·
    <a href="#核心能力">核心能力</a> ·
    <a href="#系统架构">系统架构</a> ·
    <a href="#快速开始">快速开始</a> ·
    <a href="LICENSE">MIT License</a>
  </p>
</div>

---

## 项目定位

**MaoMaoAgent** 专为**企业级用户与研发/业务团队**设计，解决 AI Agent 从「个人玩具 / 本地 CLI」走向「企业全员生产落地」时最核心的痛点——**权限隔离、资源管控、安全执行与成本审计**。

本项目采用 **「控制面 + 执行面」** 分离架构：
- **企业级控制面（Java / Spring Boot）**：基于成熟的开源企业级框架 **[RuoYi-Vue-Plus 6.x](https://gitee.com/dromara/RuoYi-Vue-Plus)** 构建，天然复用完善的组织架构（部门/岗位/角色/用户）、Sa-Token 认证鉴权、OSS 对象存储与后台管理体系，对 **主脑 / 子 Agent、Skill 技能包、MCP 服务、模型密钥、历史会话与成本用量** 进行统一纳管与精细化隔离。
- **自主编排执行面（Node.js / TypeScript）**：基于 **[DeepSeek Harness (DSH)](https://github.com/deepseek-ai/deepseek-harness)** 协议理念与自主编排模式构建企业级执行网关 `dsh-enterprise-gateway`，兼容 OpenAI / DeepSeek 模型与 DSH SDK 插件桥接，原生支持多轮自主工具调用、子 Agent 委派、Docker 隔离沙箱执行、异步长任务轮询与文件产物回传。

---

## 界面预览

#### 1. AI 智能工作台（多主脑切换 / 个人记忆 / 无痕会话）
![AI 智能工作台](docs/screenshots/workspace.png)

#### 2. 管理后台首页（运营数据概览与趋势大盘）
![运营数据概览](docs/screenshots/dashboard.png)

#### 3. 多 Agent 编排、4 级权限与对外发布（A2A / SSE / MCP）
![多 Agent 管理](docs/screenshots/agent-manage.png)

#### 4. Token 消耗与成本统计（按部门 / 用户 / 模型多维分析）
![Token 消耗统计](docs/screenshots/usage.png)

#### 5. 系统品牌与外观定制（手动拖拽裁剪 Logo / 实时多场景预览）
![品牌与外观定制](docs/screenshots/branding.png)

#### 6. 统一登录入口（支持动态品牌名称与 Logo）
![统一登录入口](docs/screenshots/login.png)

---

## 为什么选择 MaoMaoAgent？（对比原生 DSH）

原生 **DeepSeek Harness (DSH)** 是一款极其出色的单人/本地自主 Agent 执行引擎，擅长个人开发者的本机代码与文件自动化；但在**企业多员工、多部门协作**场景下，直接分发原生 DSH 往往面临权限失控、密钥泄漏、沙箱裸奔和无法审计等问题。

**MaoMaoAgent 并非简单套壳，而是将 DSH 的自主执行能力完整企业化**：

| 对比维度 | 原生 DeepSeek Harness (DSH) | MaoMaoAgent（基于 RuoYi-Vue-Plus 6.x + DSH） |
| :--- | :--- | :--- |
| **目标场景** | 个人开发者 / 单机本地使用 | **企业全员、多部门协作与统一 AI 治理平台** |
| **组织与权限隔离** | 无企业组织架构与多用户 RBAC | **4 级资源可见范围**（`ALL` 全员 / `DEPT` 指定部门 / `ROLE` 指定角色 / `PRIVATE` 仅创建人 + 指定用户白名单），覆盖 **Agent / Skill / MCP / 模型** 四类核心资产 |
| **双层防越权机制** | 依赖本机配置与本地环境变量 | **控制面裁剪 + 执行期短期 JWT 穿透**：每轮会话实时按员工身份裁剪授权清单并签发短期 HS256 JWT，未授权资源对大模型不可见、执行期二次强校验 |
| **密钥与凭据安全** | API Key / MCP Token 明文存放在本机配置文件 | 后台统一托管并支持数据库 AES 加密，全链路对员工与前端不可见；模型密钥、MCP/外部 Agent 鉴权（`BEARER` / `API_KEY` / `INTERNAL_JWT`）统一由后端下发与审计 |
| **多用户沙箱与文件隔离** | 直接操作宿主机本地目录与进程 | **按用户+会话强隔离**；生产支持独立 Docker 容器沙箱（非 root、只读根文件系统、禁用外网、CPU/内存/PID 限额）；文件走本地隔离目录或 MinIO/S3 私有桶与后端鉴权代理，支持按轮次归类与在线预览 |
| **多主脑路由与切换** | 单一本地配置，需手动修改配置切换 | 支持创建**多个企业主脑**，后台按「用户 > 角色 > 部门 > 全局默认」配置默认主脑，员工工作台也可在授权范围内自由切换 |
| **对外能力开放** | 仅限本地客户端交互 | 支持将平台内/外部 Agent 一键对外发布为 **A2A / HTTP_SSE / MCP** 三种标准协议（含独立 API Key、RPM 限流、过期时间、代表运行身份与外部文件上传） |
| **异步长任务与稳定性** | 模型频繁轮询消耗大量步骤与 Token | 内置**网关侧安全异步轮询（`mcp_poll_until`）**与通用进度卡片，大幅降低长耗时外部工具（如文档解析/翻译/数据分析）的 Token 消耗；支持容器超时保活与单机自愈 |
| **企业审计与成本治理** | 无集中账单与会话审计 | 提供**后台历史会话全局审计、按部门/用户/模型/来源维度的 Token 与成本统计、回答点赞/点踩与 Badcase 闭环治理、Agent/Skill 版本快照与一键回滚** |
| **团队知识沉淀** | 无内置多用户记忆与分享机制 | 内置**员工个人长期记忆**（常驻核心记忆 + 归档按需召回 + 对话后自动提取）及**企业内只读会话分享** |

### 哪些团队适合使用本项目？
1. **需要向内部员工开放 AI 工作台，但严控数据与权限边界的企业**：研发、财务、法务、运营等不同部门看到不同的主脑、Skill、MCP 和模型，互不越权。
2. **已有 RuoYi-Vue-Plus 技术栈，希望快速落地生产级 Multi-Agent 平台的团队**：零成本复用现有组织架构、SSO/认证体系与运维习惯。
3. **希望整合公司已有内部系统与外部 Agent 的团队**：通过 A2A、HTTP_SSE、MCP 快速聚合内部老系统，同时又能把编排好的专家 Agent 标准输出给第三方应用调用。

---

## 核心能力

- **全链路 4 级权限治理与防越权**
  - Agent、Skill、MCP 服务、模型均支持 `ALL / DEPT / ROLE / PRIVATE` 与指定用户细粒度授权。
  - 控制面按「当前员工权限 ∩ 主脑绑定清单」实时裁剪上下文；执行期网关通过短期内部 JWT 验签，严格绑定 `userId`、`deptId`、`sessionId`、`traceId`。
- **多 Agent 自主编排与双形态接入**
  - **平台配置型（CONFIG）**：可视化配置主脑/子 Agent 的提示词、默认模型、绑定的 Skill/MCP/子 Agent 与沙箱共享策略。
  - **外部服务型（EXTERNAL）**：一键探测并接入外部 **A2A（Agent Card）**、**HTTP_SSE** 与 **MCP（Streamable HTTP / SSE）** 服务，支持健康检查与工具清单缓存。
  - **多主脑路由**：支持多个主脑并存，按「用户 > 角色 > 部门 > 全局默认」自动匹配默认主脑，前端支持授权内单选切换。
- **Agent 对外标准协议发布**
  - 任意授权 Agent 可一键发布为 **A2A**、**HTTP_SSE**、**MCP** 外部接口，内置独立 API Key 签发、RPM 限流、有效期管控与外部附件上传。
- **高安全隔离沙箱与产物交付**
  - 支持 `local`（本地/容器内隔离目录）与 `docker`（生产每用户强隔离容器）双模式，内置安全 Python 依赖管理与 Skill ZIP 签名校验挂载。
  - 支持最高 100MB 附件上传、上传进度展示与取消、按对话轮次分组展示文件、流式 Multipart 产物回传与 SHA-256 完整性校验，支持 PDF / Office / Markdown / 代码 / 图表在线预览。
- **全过程可观测与运营闭环**
  - 实时展示思考过程、计划进度（TodoPanel）、通用异步任务进度条、执行轨迹时间线、TTFT / 吞吐率 / 上下文占用与缓存命中率。
  - 后台提供**历史会话审计**、**Token 消耗与成本统计（按部门/用户/模型/多来源拆解）**、**用户反馈与 Badcase 处理闭环**、**Agent & Skill 配置版本快照与一键回滚**。
- **企业品牌白标与一键外观定制**
  - 管理后台内置「系统管理 → 品牌与外观」，支持上传图片前**手动拖拽、缩放与旋转裁剪 1:1 Logo**，自定义项目全称、简称与英文副标语，保存后登录页、白色侧边栏、AI 工作台、分享页与浏览器标签页全站实时生效，并支持一键恢复默认。

---

## 系统架构

```text
                    ┌──────────────────────────────────────────┐
                    │       Web 前端 (Vue 3 + Element Plus)     │
                    │   员工 AI 工作台  |  企业治理与审计管理后台  │
                    └─────────────────────┬────────────────────┘
                                          │ HTTP / SSE
                    ┌─────────────────────▼────────────────────┐
                    │   Java 控制面 (RuoYi-Vue-Plus 6.x / JDK21)│
                    │  • RBAC 4级权限裁剪   • 多主脑路由与发布   │
                    │  • 短期内部 JWT 签发  • 会话/轨迹/用量审计 │
                    │  • 加密托管密钥与凭据 • OSS 文件鉴权代理   │
                    └─────────┬───────────────────────┬────────┘
                              │                       │
             Internal JWT + SSE/HTTP           MySQL / Redis / MinIO
                              │                       │
                    ┌─────────▼───────────────────────▼────────┐
                    │   执行面网关 (dsh-enterprise-gateway / TS) │
                    │  • DSH 兼容编排循环   • 外部 A2A/MCP 桥接  │
                    │  • 网关侧安全异步轮询 • Skill ZIP 安全挂载 │
                    │  • 个人长期记忆抽取   • 流式产物回传校验   │
                    └─────────────────────┬────────────────────┘
                                          │
                    ┌─────────────────────▼────────────────────┐
                    │    隔离执行沙箱 (Local / Docker 容器池)    │
                    │  非 root / 只读根盘 / 禁外网 / 配额限制     │
                    └──────────────────────────────────────────┘
```

---

## 目录结构

```text
multi-agent-workbench/
├── multi-agent-backend/         # Java 21 / Spring Boot 控制面（基于 RuoYi-Vue-Plus 6.x）
│   ├── ruoyi-admin/             # 启动入口与本地配置 (application-local.yml)
│   ├── ruoyi-common/            # 通用安全、加密、OSS、Redis、Web 等基础模块
│   └── ruoyi-modules/
│       └── ruoyi-multi-agent/   # 多 Agent 核心治理、调度、审计与对外发布模块
├── dsh-enterprise-gateway/      # Node 22 / TypeScript 执行面网关（DSH 兼容编排 + 沙箱 + 插件桥）
├── multi-agent-web/             # Vue 3 + TypeScript + Element Plus 工作台与管理后台前端
├── sql/
│   └── init.sql                 # 唯一全量初始化 SQL（MySQL 8.0+，一键导入即用）
├── docs/
│   ├── maomao-logo.png          # MaoMaoAgent 默认品牌图标
│   └── screenshots/             # 系统核心页面界面预览截图
├── docker-compose.yml           # Docker / Podman 通用一键编排（MySQL / Redis / MinIO / 全栈服务）
├── .env.example                 # 可选环境变量模板
├── THIRD_PARTY_NOTICES.md       # 开源组件与上游协议致谢清单
└── LICENSE                      # MIT 开源许可证
```

---

## 快速开始

### 方式一：Docker / Podman 一键启动（推荐，零前置配置）

> 支持 **Docker Compose v2** 或 **Podman（`podman compose` / `podman-compose`）**。MySQL 8、Redis 7、MinIO 与前后端全栈均在本地容器启动，**无需预先填写 `LLM_API_KEY`，直接即可启动并登录后台可视化配置模型**。

1. **直接一键构建并启动**

   - **使用 Docker**：
     ```bash
     docker compose up -d --build
     ```
   - **使用 Podman**（macOS 请先确认 `podman machine start`，建议虚拟机内存 ≥ 4 GB）：
     ```bash
     podman compose up -d --build
     # 若未配置 compose provider，可直接用：
     podman-compose up -d --build
     ```

   MySQL 首次启动时会自动执行唯一初始化脚本 [`sql/init.sql`](sql/init.sql) 创建全部表结构、菜单权限与初始种子数据。

2. **访问系统并配置大模型**
   - 浏览器打开：`http://127.0.0.1:8088`
   - 默认管理员账号：`admin` / `admin123`（**首次登录后请立即修改密码**）
   - 登录后进入 **「多Agent管理 → 模型管理」**，编辑或新增模型并填入你的 `Base URL` 与 `API Key`（兼容 DeepSeek / 通义千问 / OpenAI / 本地 vLLM / Ollama 等所有 OpenAI 兼容协议），保存后即可直接点击左侧菜单 **「AI工作台」** 开始对话。
   - 如需通过环境变量预设全局兜底模型或自定义端口/密码，可按需 `cp .env.example .env` 修改（后台「模型管理」配置的密钥与地址优先级高于 `.env`）。

---

### 方式二：本地源码开发运行

> 环境要求：**JDK 21**、**Maven 3.9+**、**Node.js 22+**、**pnpm 10+**，以及本机运行的 **MySQL 8.0**（`127.0.0.1:3306`）、**Redis 6/7**（`127.0.0.1:6379`），可选 **MinIO**（`127.0.0.1:9000`）。

#### 1. 初始化数据库（仅需执行一个 SQL 文件）

```bash
mysql -h 127.0.0.1 -u root -p -e "CREATE DATABASE IF NOT EXISTS multi_agent_service DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
mysql -h 127.0.0.1 -u root -p multi_agent_service < sql/init.sql
```

#### 2. 启动执行面网关 (`dsh-enterprise-gateway`)

```bash
cd dsh-enterprise-gateway
npm install
export INTERNAL_JWT_SECRET='dev-multi-agent-internal-jwt-secret-change-me-32bytes'
export DSH_RUNTIME_MODE=embedded
# 可选：LLM_BASE_URL / LLM_API_KEY / LLM_MODEL 仅作全局兜底，也可直接在后台「模型管理」页面配置
npm run build && npm start
# 默认监听 http://127.0.0.1:8787
```

#### 3. 启动 Java 控制面 (`multi-agent-backend`)

默认配置 [`application-local.yml`](multi-agent-backend/ruoyi-admin/src/main/resources/application-local.yml) 已全部指向 `127.0.0.1`：

```bash
cd multi-agent-backend
mvn -pl ruoyi-admin -am spring-boot:run -Dspring-boot.run.profiles=dev,local
# 默认监听 http://127.0.0.1:8080
```

#### 4. 启动前端 (`multi-agent-web`)

```bash
cd multi-agent-web
pnpm install
pnpm dev
```

---

## 生产部署安全提醒

1. **务必修改所有默认密钥**：生产环境必须通过环境变量替换 `MYSQL_PASSWORD`、`REDIS_PASSWORD`、`MINIO_ROOT_PASSWORD`、`MULTI_AGENT_JWT_SECRET`（≥32 字节强随机串）、`MULTI_AGENT_ENCRYPTION_KEY`（32 字节 AES 密钥）及默认管理员密码。
2. **生产沙箱必须使用 Docker 模式**：将网关环境变量设为 `SANDBOX_MODE=docker` 并配置受控沙箱镜像（`SANDBOX_IMAGE`），严禁在多用户生产环境使用 `local` 模式执行不可信代码。
3. **长耗时任务超时联动**：若涉及大文档解析/翻译等 30~60 分钟级长任务，请同步保持 Nginx `proxy_read_timeout`、Java `multi-agent.gateway.chat-timeout-seconds`、网关 `GATEWAY_RUN_TIMEOUT_MS` 与 `MULTI_AGENT_JWT_TTL_SECONDS` 一致。

---

## 致谢与开源协议

- 本项目以 **MIT License** 开源，详见 [LICENSE](LICENSE)。
- 衷心感谢上游优秀开源项目：
  - **[RuoYi-Vue-Plus](https://gitee.com/dromara/RuoYi-Vue-Plus)** (MIT License) — 提供稳定完善的企业级 Java 控制面与前端底座。
  - **[DeepSeek Harness (DSH)](https://github.com/deepseek-ai/deepseek-harness)** (MIT License) — 提供自主 Agent 编排协议与插件化设计灵感。
- 第三方依赖与声明详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
- 欢迎通过 Issue / PR 参与共建，详见 [CONTRIBUTING.md](CONTRIBUTING.md) 与 [SECURITY.md](SECURITY.md)。
