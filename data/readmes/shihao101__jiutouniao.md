# 九头鸟 v1.0.0

全新开发的授权安全测试智能体项目。该仓库从空仓库开始建设，不迁移或复用历史版本的代码、目录结构、架构或数据模型。

## 产品边界

- AI 负责安全分析、测试规划、假设生成、结果研判和证据交付；模型输出必须经过确定性校验，不能直接触发执行。
- 六大安全领域：Web、API、Cloud、Mobile、小程序、LLM/AI 应用。
- 五大引擎：资产侦察、威胁分析、漏洞评估、安全验证、攻击路径与交付。
- 所有目标必须受有效授权和不可绕过的 Policy 控制；执行隔离、凭据管理、审计和紧急停止仍是后续必须完成的核心部分。
- 后端 Go；数据库 PostgreSQL；前端 React、TypeScript、Ant Design；Docker Compose 部署。

## 本地启动

1. 复制 `.env.example` 为 `.env`。
2. 修改 `POSTGRES_PASSWORD` 和 `APP_DATABASE_PASSWORD`。示例密码仅用于占位；密码应使用 URL 安全字符，或同步正确编码数据库连接 URL。
3. 执行 `docker compose up --build`。
4. 打开控制台 `http://localhost:3000`；后端健康检查为 `http://localhost:8080/healthz` 和 `http://localhost:8080/readyz`。

Compose 会先启动 PostgreSQL，再用独立迁移容器执行数据库迁移，最后启动 Go API 和 Nginx 前端。迁移容器使用管理连接；应用容器只获得非超级用户、无 `BYPASSRLS` 权限的运行时数据库账号。

本地直接运行 Go 命令时，先配置 `MIGRATION_DATABASE_URL` 与 `DATABASE_URL`，执行 `go run ./cmd/migrate`，再执行 `go run ./cmd/server`。前端开发可在 `frontend` 目录执行 `npm install` 和 `npm run dev`。

## 开发与测试

```bash
gofmt -w ./cmd ./internal ./migrations
go vet ./...
go test -race ./...
go build ./cmd/server
go build ./cmd/migrate
cd frontend && npm run build
```

CI 使用真实 PostgreSQL 服务执行迁移、重复迁移校验、租户 RLS 隔离和 VERIFIED Finding 证据约束测试；前端执行 TypeScript 检查和生产构建。迁移文件一经应用不得修改；后续数据库变化必须新增编号迁移。

## 已实现的基础能力

- 授权范围匹配与默认拒绝：域名、URL、IP、CIDR、云账号和应用标识；授权版本与任务 Scope 版本必须一致。
- Policy 核心：R4 永久禁止；R3 审批必须来自数据库中的已批准记录，绑定动作摘要、参数、目标、任务和 Scope 版本；执行创建时原子消费审批，防止重放。
- 任务 PostgreSQL Repository：创建时校验授权仍有效且 Scope 非空；状态迁移使用任务行锁和版本冲突检查，事务内写入 task_transitions、Outbox 和审计事件；授权撤销或过期后禁止继续推进任务，只允许取消。
- OpenAI 兼容 LLM Gateway，支持 HTTPS 云端服务及 loopback 本地模型服务。
- 六大领域规划元数据目录与只读能力查询 API；元数据与可执行能力注册表分离，尚未接入执行器的能力明确标记为不可执行。
- AI 规划器只向模型暴露已启用且有执行器标识的非 R4 能力，并校验参数 Schema、目标类型和授权范围。
- 内部 Agent Runtime 已打通规划到受控 HTTP 探测：HEAD/OPTIONS 为 R1；GET 为 R3，必须取得精确动作审批。探测器禁用代理和重定向、拒绝查询串、限制响应体，并固定 DNS 解析地址；私网地址必须有显式 IP/CIDR 授权。
- 执行生命周期与审计持久化：Policy 决策、开始、成功/失败结果写入 executions，并与 audit_events 在租户事务中提交；R3 审批验证与消费和执行创建关联；结果大小受限。\n- PostgreSQL 迁移、迁移校验和租户 RLS；授权 Scope 版本不可变，Scope 只能在草稿阶段添加，激活后数据库触发器冻结范围成员；VERIFIED Finding 必须具备确认验证记录和证据。
- React/Ant Design 控制台已建立基础安全总览和能力目录页面；当前只连接健康检查与能力元数据 API，任务、资产、漏洞、攻击路径等导航尚未接通真实业务 API。

## 尚未完成

当前代码不是完整 v1.0.0 产品。AgentRun 持久化及完整任务—规划—执行关联、Worker 与真正的隔离沙箱、更多工具和原生协议运行时、六大领域专业执行能力包、云凭据和移动端制品分析、完整资产/发现/证据仓储与 API、Reviewer、报告、前端各业务工作台和端到端验收仍需继续开发。不能把能力目录、单一 HTTP 探测器或控制台骨架描述为完整自主渗透测试产品。

## 首次租户初始化

首次部署时，在 `.env` 设置强随机 `JWT_SIGNING_KEY`（至少 32 字节）、`BOOTSTRAP_TENANT_NAME`、`BOOTSTRAP_USER_ID` 和 `BOOTSTRAP_ROLE=owner`。启动数据库并完成迁移后执行：

```bash
docker compose up -d
docker compose run --rm --entrypoint /bootstrap migrate
```

Bootstrap 会创建一个租户，并输出一个 12 小时有效的 HS256 Bearer Token。该 Token 只在初始化时显示，请安全保存。用它访问 `GET /v1/me`，然后通过 `POST /v1/projects` 创建项目、通过 `POST /v1/projects/{projectID}/authorizations` 建立带明确 Scope 的授权，再通过 `POST /v1/projects/{projectID}/tasks` 创建测试任务。重复执行 bootstrap 会创建新的租户，不要把它当作日常登录流程。
