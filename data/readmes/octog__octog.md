# octog

简体中文 | [English](README.en.md)

> Rust 原生的 **Personal Agent Runtime**：管执行生命周期、权限、资源、审批、状态持久化与崩溃恢复，Agent 能力由可插拔 Engine 提供。

octog 不是模型 SDK，也不是某个 Coding Agent 的包装器。它把「Agent 执行过程中的安全与恢复」当成第一等问题：状态机、资源锁、审批票据、副作用账本、崩溃对账都必须能被检查和测试，而不是只写在文档里的承诺。

## 当前状态

**Phase 0～19 已完成，Phase 20 已实施并验收**。仓库已有核心契约、双引擎、MCP、
双 Lane、SQLite 安全恢复、Memory / Worktree、Task HTTP API、Operation Review 与可信宿主保留边界；
Phase 18 已把 Outbox、审批恢复、票据绑定、SSE/监控和 trusted-host Router 接入主服务。
Phase 0～17 的 contract/library 交付与验证边界记录在对应 Issue 的关闭评论中，仓库不再保留
阶段报告文件。Phase 19 已交付 SignalWatcher、SQLite cursor、Feed Adapter、Unix/Windows 目录
Adapter 与服务装配。Linux、Windows 与 macOS 的验收范围和结果以 [#239](https://github.com/octog/octog/issues/239) 关闭评论为准。
Phase 20 已交付 Quiet Gate、Notice 账本/Dispatcher、Inbox API 与通知 DLP，验收记录见
[#249](https://github.com/octog/octog/issues/249) 关闭评论；Phase 21（受控能力进化 L1/L2/L3）已实施，
验收以 [#221](https://github.com/octog/octog/issues/221) 与
[#266](https://github.com/octog/octog/issues/266) 关闭评论为准；Phase 22（不可变进程 Supervisor）
已实施（P22-A 契约 RFC 0269 #277、P22-B #278、P22-C #279、P22-D #280），尚未验收，验收以
[#222](https://github.com/octog/octog/issues/222) 关闭评论为准。
`GET /healthz` 自 P22-B 起返回 `{status, version, commit, boot_id}` JSON（不再是纯文本 `ok`），
`GET /readyz` 不变；启动失败的退出码 2（配置）/ 3（数据目录被占用）/ 4（监听地址被占用）见
[docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)。

### 进程 Supervisor

`octog-supervisor` 是一次有界的运行（不是守护进程）：`run --config <file>` 以 `env_clear()` + 白名单启动
octog，用有界探活证明端口后面是本次启动、预期提交的进程；只有新版本身份不匹配且 E0–E6 全部可证明时
才执行至多一次回退（`git reset --hard <anchor.commit>` → 一次重建 → 一次重启），否则停止并输出脱敏诊断。
`anchor --config <file>` 在候选版本已检出、稳定版本仍运行时写入 `<data_dir>/supervisor/stable.json`。
配置表、退出码与 Windows 重建输出目录的做法见 [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)「进程 Supervisor」。

| 内容 | 位置 | 状态 |
| --- | --- | --- |
| 项目规格（唯一需求事实源） | [docs/PROJECT_SPEC.md](docs/PROJECT_SPEC.md) | 已定稿 |
| 协作与执行规则 | [AGENTS.md](AGENTS.md) | 已定稿 |
| 契约层与领域逻辑 | `src/` | Phase 0 已交付 |
| Engine 注册表与路由器 | `src/adapters/engines/` | Phase 1 已交付 |
| 架构检查 | `tools/archcheck`（二进制 `octog-archcheck`） | Phase 0 已交付 |
| ACP Engine（Claude Code / Codex CLI） | `src/adapters/engines/acp/` | Phase 1 已交付 |
| ModelProviderEngine | `src/adapters/engines/llm/` | Phase 1 已交付（需配置供应商） |
| MCP Server 与 Scoped Token | `src/adapters/mcp/`、`src/kernel/` | Phase 2 已交付 |
| 双 Lane 与调度 | `src/runtime/` | Phase 3 已交付 |
| 持久化 / 安全恢复 | `src/adapters/storage/` | Phase 4 已交付 |
| Context / Memory / Worktree | `src/` | Phase 5 已交付 |
| HTTP / SSE / Watchdog / Sandbox | `src/` | Phase 6 已交付 |
| 服务生命周期与发布准备 | `docs/DEPLOYMENT.md` | Phase 7 已交付 |
| Operation Review 与可信宿主保留边界 | `src/runtime/`、`src/adapters/storage/` | Phase 8～17 已交付 contract/library 范围 |
| 生产装配收口 | `bootstrap/composition_root.rs`、服务生命周期与端到端测试 | Phase 18 已交付 |
| 0-Token 外部信号感知 | `src/runtime/signal_watcher.rs`、`src/adapters/signals/` | Phase 19 Unix/Windows 范围已交付；跨平台验收见 #239 |
| 安静门控、Notice 账本与 Inbox | `src/runtime/`、`src/adapters/` | Phase 20 已交付；无默认外部通知通道，验收见 #249 |
| 受控能力进化 L1/L2/L3 | `src/runtime/evolution_l1.rs`、`evolution_l2.rs`、`evolution_l3.rs`，`src/adapters/worktree/`，`src/adapters/gates/` | Phase 21 已交付；仅在 `[evolution]` 已配置时装配，无 HTTP 入口，无自动合并，验收见 #221、#266 |

## 设计要点

- **双引擎**：ACP Engine（外部 Agent 进程，官方 `agent-client-protocol` SDK）与 ModelProviderEngine（直接调用模型）。两者对上层暴露同一组 Ports。
- **双轨道**：Chat Lane 承载交互式短会话，Task Lane 承载长任务；两者的锁、审批、恢复语义不同，不能混用。
- **确定性资源锁**：资源键排序后批量获取，单事务内 `BEGIN IMMEDIATE` 完成；冲突整体回滚，不留部分锁。
- **人工审批与安全恢复**：进入 `WaitingApproval` 释放锁；批准后重新抢锁、校验 Worktree `HEAD`、原子消费 30 秒一次性票据；`HEAD` 漂移转 `NeedsHumanCheck`。
- **副作用账本**：外部调用前先提交 `Executing`；重启发现 `Executing` 一律置 `Unknown` 并**禁止自动重放**。
- **事件与 Outbox**：Task 状态、`task_events`、`outbox` 同事务提交，至少一次投递 + 消费侧按 `event_id` 幂等。
- **协议契约**：Task API 请求/响应集中在单一强类型协议模块，并通过 `/api/schema/tasks` 提供版本化 JSON Schema。
- **受控能力进化（Phase 21，RFC 0268）**：三级都只在配置了 `[evolution]` 时装配，没有 HTTP 入口，也没有调用方。
  - **L1 Skill 写入**：Runtime 只通过 Port 写数据目录内的 Skill 文件与独立 Git 审计仓库；产品源码永远不是写入目标。
  - **L2 工具离线验证**：在 Docker Sandbox 内验证工具目录，通过后摘要登记到数据目录内的注册表。
  - **L3 核心变更**：补丁在 Runtime 自己的 Worktree（`worktrees/<request_id>`，分支 `evolution/<request_id>`，
    基于配置的 `stable_commit`）里应用，经路径策略（只允许 `allowed_paths`，Supervisor 路径永远禁止）与四道
    cargo 门禁后提交为**一个** commit，再走人工审批。**没有自动合并**：Runtime 不含任何 `git merge` / `git push`
    路径，用户源仓库的 index、工作区与 `HEAD` 保持不变；合并由人在审批后手工完成。
  - 等级只能由人通过带新授权引用的审计操作提升；L1/L2 失败永不升级。数据目录布局：`skills/`、`evolution-audit/`、
    `tools/registry.json`、`worktrees/`（路径均相对 `data_dir`，`worktrees/` 必须位于任何 Git 工作区之外）。

## 架构

```
bootstrap/      配置加载、composition root（唯一装配点）
  ├─ adapters/  engines(acp, llm) · mcp · storage · sandbox · channels
  ├─ runtime/   chat_lane · task_lane · resource_lock · approval_gate · recovery
  ├─ kernel/    effort_router · tool_registry · event_bus
  ├─ domain/    task_fsm · policy
  └─ contracts/ ports · models · events · permissions · errors
```

依赖方向单向内聚：`contracts/` 不依赖任何基础设施 crate，`kernel/`、`domain/` 不依赖 `runtime/`、`adapters/`，SQLite 只出现在 `adapters/storage/`。这条规则由 `tools/archcheck` 强制（Phase 0 交付，`cargo run --locked --quiet -p octog-archcheck`）。

## 阶段路线

| 阶段 | 内容 |
| --- | --- |
| Phase 0 | 骨架、contracts、Task FSM、EffortRouter、架构门禁 |
| Phase 1 | 双引擎（ACP + ModelProvider）与统一取消机制 |
| Phase 2 | MCP 与 Scoped Token 权限 |
| Phase 3 | 双 Lane 与调度 |
| Phase 4 | 持久化与安全恢复（**第一个 MVP 到此为止**） |
| Phase 5 | Context、Memory、Worktree |
| Phase 6 | 服务化与 Sandbox |
| Phase 7 | 部署、观测与端到端发布 |
| Phase 8 | Operation Ledger 人工核验与 fail-closed 收口 |
| Phase 9～17 | 可信宿主核验、保留/清除结果边界、持久化、HTTP 与审计投影 |
| Phase 18 | 生产装配与安全闭环收口 |
| Phase 19 | 0-Token 外部信号感知 |
| Phase 20 | 安静优先主动触达与崩溃安全通知 |
| Phase 21 | L1/L2/L3 受控能力进化 |
| Phase 22 | 独立进程监督与单次受控回退 |

必须按顺序实施：前一阶段验收通过才能进入下一阶段（详见规格 §16）。

## 验收命令

在根目录执行（Phase 1 收口时 CI 与 WSL 本地均通过；见各阶段 Issue 的关闭评论）：

```
cargo fmt --all -- --check
cargo clippy --locked --workspace --all-targets -- -D warnings
cargo test --locked --workspace
cargo run --locked --quiet -p octog-archcheck
```

## 文档

- [docs/PROJECT_SPEC.md](docs/PROJECT_SPEC.md)：规格。状态机、锁、审批、账本、恢复的权威定义都在这里。
- [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)：部署、验证与回滚步骤。
- [AGENTS.md](AGENTS.md)：仓库协作规则，AI 宿主与人类贡献者共用。
- [docs/rfcs/](docs/rfcs/README.md)：重大设计提案的流程与模板。
- [README.en.md](README.en.md)：英文版 README，与本文同步维护。

文档语言规则（详见 [AGENTS.md](AGENTS.md)「语言规则」）：代码与代码注释一律英文；README 中英文各一份；RFC 中英文各一份；PR 标题与正文一律英文。

## 许可与归属

本项目以 [Apache License 2.0](LICENSE) 发布。

部分仓库级文件曾参考 OceanBase Mate 项目（Apache-2.0）改写；历史归属声明见 [NOTICE](NOTICE)。
