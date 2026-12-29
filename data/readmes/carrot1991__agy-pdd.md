<div align="center">
  <img src="assets/logo.png" width="88" height="88" alt="AGY PDD Logo" />
  <h1>AGY PDD（反重力拼多多）</h1>
  <p><strong>快、好、省的 Google Antigravity 全自动 AI 研发闭环插件</strong></p>
  <p><em>Autonomous AI Coding Workflow for Google Antigravity (CLI / Desktop / IDE) · Cache-First · Tier-Routed (S/M/L) · 0-Token Quality Gate · Independent Dual-Axis Code Review</em></p>
  <!-- plugin-badges:start -->
  <p>
    <a href="https://github.com/carrot1991/agy-pdd/actions/workflows/ci.yml"><img src="https://github.com/carrot1991/agy-pdd/actions/workflows/ci.yml/badge.svg" height="20" alt="CI Status" /></a>
    <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/Release-v2.3.1-2563eb" height="20" alt="Release v2.3.1" /></a>
    <a href="plugin.json"><img src="https://img.shields.io/badge/Antigravity-Plugin%20v1-0f172a" height="20" alt="Antigravity Plugin v1" /></a>
    <a href="scripts/agy_pdd_workflow.py"><img src="https://img.shields.io/badge/Python-3.10%2B%20Zero%20Deps-3776ab" height="20" alt="Python 3.10+ Zero Deps" /></a>
    <a href="#30-秒快速上手"><img src="https://img.shields.io/badge/Platform-macOS%20%7C%20Linux%20%7C%20Windows-0ea5e9" height="20" alt="Cross Platform" /></a>
    <a href="docs/benchmarks.md"><img src="https://img.shields.io/badge/Benchmark-Up%20to%20--59.3%25%20Tokens-16a34a" height="20" alt="Benchmark Up to -59.3% Tokens" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-475569" height="20" alt="MIT License" /></a>
  </p>
  <!-- plugin-badges:end -->
  <p>
    <strong>简体中文</strong> ·
    <a href="README.en.md">English</a> ·
    <a href="#为什么选择-agy-pdd">为什么选它</a> ·
    <a href="#实测效果">实测效果</a> ·
    <a href="#30-秒快速上手">30 秒上手</a> ·
    <a href="#全链路工作流">工作流架构</a> ·
    <a href="#常见问题-faq">FAQ</a> ·
    <a href="#文档目录">文档目录</a>
  </p>
</div>

> **一句话定位**：专为 **Google Antigravity（Desktop App / CLI / IDE）** 打造的零外部依赖研发自动化插件（MCP Server + Multi-Agent Orchestrator）。丢给它一句需求，自动走完 **分级规划 → 锁模实施 → 0-Token 本地门禁 → 独立双轴 Code Review → P0/P1 阻断修复 → 安全自动提交** 全闭环——**带着完整独立代码评审，反而比裸跑顶配模型省高达 59.3% Token、提速 37.3%。**

<div align="center">

| 省高达 `-59.3%` Token | 提速高达 `-37.3%` | `100%` 缺陷召回 · `31/31` 全绿 | `0` 外部依赖 · 全平台 |
| :---: | :---: | :---: | :---: |
| 带着独立双轴评审，成本仍远低于裸跑顶配 | 本地 0-Token 门禁 + 缓存复用 + 极简子 Agent | 实测覆盖 73 文件大仓架构迁移，0 次上下文熔断 | 纯 Python 3.10+ 标准库，macOS / Linux / Windows 一键装 |

</div>

---

## 为什么选择 AGY PDD？

用 AI 写代码时，大多数开发者都会卡在这四个痛点上：

| 日常痛点 | 直接裸跑 AI 编程 Agent | 使用 **AGY PDD** 研发闭环 |
|---|---|---|
| **额度烧得飞快** | 改一行 Bug 也在烧顶配模型；长对话缓存频繁失效重跑 | **省**：`S/M/L` 自动分级路由 + Prefix Cache 对齐与 TTL/水位守卫 + 极简子 Agent 冷启动降 `-86% ~ -96.6%` |
| **自审盲区 & 漏项** | 写完代码自己夸自己，不守仓库规范、边界漏测、接口签名走样 | **好**：规范前置 + 原始需求契约直通 + 0-Token 本地编译/单测/密钥/AST 门禁 + 独立上下文 **Standards + Spec 双轴评审** |
| **等待耗时太长** | 反复跑全量测试、大 Diff 撑爆上下文、多轮冷启动慢 | **快**：0-Token Python Gatekeeper 汇总 + 生产优先分层 Diff + 单/双会话动态分流 + R2+ 已通过轴直接跳过 |
| **收尾脏乱易出错** | 误提交无关未暂存文件、临时产物残留、手写 Commit 费神 | **稳**：Git 基线隔离 + 并发脏工作区重叠守卫 + 敏感文件拦截 + 0-Token 复用提交信息与可选 P2 顺手修复 |

---

## 全链路工作流

```mermaid
flowchart LR
    U(["一句话需求 /agy-pdd"]) --> P0["Phase 0 · 0-Token 预检
自动判级 S/M/L · Git 基线隔离"]
    P0 --> P1["Phase 1 · 分级只读规划
规范前置 · 契约防衰减透传"]
    P1 --> P2["Phase 2-3 · 锁模实施
缓存锁定 · 快速单测优先"]
    P2 --> P35{"Phase 3.5 · 0-Token 本地门禁
全量测试 · Diff / 密钥 / AST"}
    P35 -- "未通过：0 Review Token 直接打回" --> P2
    P35 -- "通过" --> P4["Phase 4-5 · 独立双轴评审
Standards + Spec · P0/P1 阻断"]
    P4 -- "存在 P0/P1：R2+ 精准返工" --> P2
    P4 -- "双轴通过" --> P6["Phase 6 · 极省自动收尾
0-Token 提交信息 · 安全提交"]
```

> 👉 深入了解状态机设计、S/M/L 分级模型路由矩阵、缓存水位治理与插件组件清单：**[架构与模型路由](docs/architecture.md)**

---

## 实测效果

所有数据均基于**隐藏测试 + 硬规范一票否决门禁**，并采用 **100% 真实 `transcript.jsonl` 精确归因**（两套公开基准集共 9 题、**31/31 全绿**、**0 次上下文熔断**、3 组计价权重敏感性方向 100% 一致）：

- **省钱不是靠“降智”**：在核心回归集（6 题）中，三档 **18/18 PASS**、`X-01` 预埋 P0/P1 缺陷召回率 **100%**；较无评审顶配 `neon-high`，`balanced` / `economy` / `lean` 分别省 **`-32.1%` / `-37.1%` / `-59.3%`** Token，端到端提速 **`-1.1%` / `-11.4%` / `-37.3%`**。
- **73 文件大仓硬仗依然更省更快**：在包含零静态 AST 命中纯语义盲审（`D-01`）、模糊根因排查（`D-02`）与 **73 文件 / ~93KB 生产补丁多租户架构迁移（`D-03`）** 的高辨别度探针集中，5 臂 **13/13 PASS**；即使触发并行 Scout + 双独立并行评审 + R2 拦截返工，`balanced` 仍比无评审 `neon-high` 省 **`-16.9%`**，`economy` / `lean` 甚至比无评审中配 `neon-medium` 分别省 **`-16.1%` / `-28.1%`** 且耗时更短。

### 1. 核心回归集（`core` · 6 题 S/M/L 与缺陷召回闭环）

| 档位 / 对照 | 定位与适用场景 | 质量门禁 | 正向 4 题总消耗（较 `neon-high`） | 正向 4 题总耗时 | 全量 6 题总消耗 |
|---|---|---:|---:|---:|---:|
| `baseline:neon-high` | 无评审裸跑顶配对照基线 | 4/4 PASS | `3,242.6k` | `794s` | — |
| **`balanced`**（默认） | 日常主力开发，质量与成本兼得 | **6/6 PASS** | **`2,202.2k` (`-32.1%`)** | **`785s` (`-1.1%`)** | **`2,648.4k`** (`954s`) |
| **`economy`** | 常规迭代，优先节省高档模型额度 | **6/6 PASS** | **`2,041.2k` (`-37.1%`)** | **`703s` (`-11.4%`)** | **`2,477.1k`** (`866s`) |
| **`lean`** | Bugfix / 高频小改，极致性价比 | **6/6 PASS** | **`1,320.8k` (`-59.3%`)** | **`498s` (`-37.3%`)** | **`1,644.9k`** (`626s`) |

### 2. 高辨别度质量探针集（`discriminative` · 73 文件大仓迁移 + 零静检盲审）

| 档位 / 对照 | 质量门禁 | 正向 2 题消耗（`D-02+D-03`） | 较 `neon-high` | 较 `neon-medium` | 全量 3 题消耗（`D-01..D-03`） | 全量 3 题耗时 |
|---|---:|---:|---:|---:|---:|---:|
| `baseline:neon-high` | 2/2 PASS | `3,035.3k` (`732s`) | 基准 | `+22.8%` | — | — |
| `baseline:neon-medium` | 2/2 PASS | `2,471.2k` (`594s`) | `-18.6%` | 基准 | — | — |
| **`balanced`**（默认） | **3/3 PASS** | **`2,522.2k`** (`693s`) | **`-16.9%`** | `+2.1%` *(高输出 `-4.6%`)* | **`3,090.2k`** | `898s` |
| **`economy`**（省额） | **3/3 PASS** | **`2,073.0k`** (`583s`) | **`-31.7%`** | **`-16.1%`** | **`2,514.6k`** (`-18.6%`) | `783s` (`-12.8%`) |
| **`lean`**（极省） | **3/3 PASS** | **`1,776.2k`** (`585s`) | **`-41.5%`** | **`-28.1%`** | **`2,014.7k`** (`-34.8%`) | `746s` (`-16.9%`) |

> 👉 查看分题明细、3 组权重敏感性校验、脱敏快照（[`v2.2.2-discriminative.md`](benchmarks/baselines/v2.2.2-discriminative.md)）与本地一键复现命令：**[基准测试与效果量化](docs/benchmarks.md)** ｜ **[基准框架手册](benchmarks/README.md)**

---

## 30 秒快速上手

### 1. 环境要求与一键安装

- **环境要求**：Google Antigravity Desktop App / CLI、Python `3.10+`（**零第三方依赖**）、Git

**macOS / Linux 一键安装（推荐）：**
```bash
curl -fsSL https://raw.githubusercontent.com/carrot1991/agy-pdd/main/install.sh | sh
```

**Windows（PowerShell）一键安装：**
```powershell
irm https://raw.githubusercontent.com/carrot1991/agy-pdd/main/install.ps1 | iex
```

**从源码安装（开发者软链模式）：**
```bash
git clone https://github.com/carrot1991/agy-pdd.git
cd agy-pdd
./install.sh
```

**随时更新、配置或卸载：**
```bash
# 检查并更新至最新 GitHub Release（默认仅通知提醒，安全优先）
python3 ~/.gemini/config/plugins/agy-pdd/scripts/install.py update --check
python3 ~/.gemini/config/plugins/agy-pdd/scripts/install.py update --prompt
# 切换更新模式：notify（默认）/ auto / off
python3 ~/.gemini/config/plugins/agy-pdd/scripts/install.py config --auto-update notify
# 卸载
python3 ~/.gemini/config/plugins/agy-pdd/scripts/install.py uninstall
```

> 安装脚本会自动运行本地结构校验，并将插件安装至 `~/.gemini/config/plugins/agy-pdd`（若检测到 `agy` CLI 会自动校验并启用）。安装完成后重启 Antigravity，在 `Customizations > Installed` 中确认 **AGY PDD（反重力拼多多）** 已启用即可。

### 2. 一句话开跑

```text
# 1. 全自动研发闭环（自动判定 S/M/L 难度并路由模型）
/agy-pdd 为订单服务新增幂等性校验并补充单元测试

# 2. 已有 /plan 计划，裸输入自动跳过规划，直达实施 + 本地门禁 + 双轴评审
/agy-pdd

# 3. 按场景一键选档（无需手打 profile=...）
/agy-pdd-lean 修复日期解析边界条件导致的空指针异常
/agy-pdd-economy 为账单导出补充 CSV 字段转义与单测
/agy-pdd-quality 重构审批状态机并保证多线程并发安全
```

也支持按阶段单独调用：`/plan-handoff`（分级规划） · `/impl-handoff`（锁模实施） · `/review-handoff`（独立双轴评审）。

<details>
<summary><strong>运行过程长什么样？（点击查看端到端执行摘要示例）</strong></summary>

```text
[Phase 0] Tier=M (auto) | Profile=balanced | Git baseline locked (2 unrelated dirty files isolated)
[Phase 1] Read-only planning complete -> AC-1..AC-3 & 4 planned files verified (contract passthrough active)
[Phase 2] Work Agent (cache-locked) implemented changes & passed fast targeted tests (12/12)
[Phase 3.5] 0-Token Local Gate PASSED (full suite 48/48, secrets=0, static AST=0, diff within plan)
[Phase 4] Independent Dual-Axis Review (Standards + Spec):
          - R1 caught 1 P1 defect (missing idempotency-key collision guard on retry) -> bounced to Work Agent
          - R2 Scope-Locked incremental re-review (Standards axis skipped via warm cache) -> 0 P0 / 0 P1
[Phase 6] Closeout complete -> 0-Token commit message reused, only task-scoped files staged.
```

</details>

### 3. 四档策略怎么选？

| Profile | 快捷指令 | 核心策略 | 推荐场景 |
|---|---|---|---|
| `balanced`（默认） | `/agy-pdd` | 完整独立双轴评审 + 智能单/双会话分流 | 日常需求与绝大多数中大型功能开发 |
| `economy` | `/agy-pdd-economy` | 更激进模型降档 + 0-Token 模板收尾，保留独立评审 | 额度敏感的常规迭代与多任务并行 |
| `lean` | `/agy-pdd-lean` | 单桶锁模 + `Plan-Then-Act` + 静态 AST 门禁直通（高危自动熔断） | Bugfix、小需求、高频日常修改 |
| `quality` | `/agy-pdd-quality` | 并行 Scout + Plan Critic 挑刺 + 固定双独立并行评审 | 核心架构重构、并发/安全/资金等高危改动 |

> 👉 查看全部 `Args` 参数手册、断点续跑（`skip_plan` / `skip_impl`）与 P2 顺手修复闭环：**[参数配置与进阶用法](docs/configuration.md)**

---

## 核心工程设计

不同于简单的 Prompt 模板，AGY PDD 通过确定性 Python 状态机 + MCP 协议把“省额度”和“保质量”做成了硬约束：

- **Prefix Cache 优先治理**：双轴评审静态前缀字节对齐、实时 `tokens_used()` 水位与 270s TTL 守卫，配合极简子 Agent（`pdd-lean-worker` / `pdd-lean-reviewer`）把冷启动开销降低 `-86% ~ -96.6%`。
- **0-Token 本地门禁与 Gatekeeper**：编译、测试、密钥泄露检测、Static AST 静检以及双轴评审结果并集汇总全部由本地 Python 确定性执行，拦截低级错误零 LLM Token 消耗。
- **根治多 Agent “传话筒失真”**：将有界原始用户需求与关键签名/常量契约直通 Plan Critic、Work Agent 与双轴评审，避免大仓重构中层层摘要导致的接口漏项。
- **生产级 Git 安全边界与零遥测**：自动隔离启动前已有的无关脏文件、支持并发脏工作区重叠守卫、阻断敏感文件提交；纯本地 Python 标准库运行，零外部依赖、零遥测上报。

---

## 常见问题 FAQ

<details>
<summary><strong>AGY PDD 和直接用 Antigravity 内置 <code>/plan</code> 或普通 Agent 有什么区别？</strong></summary>

直接裸跑通常在同一上下文里用同一个顶配模型从头做到尾：改小 Bug 浪费高档额度、写完代码自审容易盲区、上下文膨胀后缓存失效甚至触发重跑。AGY PDD 负责端到端编排——按任务复杂度自动分级路由模型，先过 0-Token 本地编译/测试/AST 门禁，再切到**独立上下文**做 Standards + Spec 双轴评审并强制修复 P0/P1。即使你已经用内置 `/plan` 生成了计划，也可以直接输入 `/agy-pdd` 无缝接管后续实施、门禁与评审。

</details>

<details>
<summary><strong>支持哪些编程语言、仓库规模和操作系统？</strong></summary>

插件工作流本身**语言无关**，已实测覆盖 Python、Java（JDK 8/17）、Go、TypeScript 等多语言项目，以及 73 文件 / ~93KB 补丁规模的跨包架构迁移。支持 **macOS、Linux、Windows** 全平台（CI 持续覆盖三平台回归校验），仅需 Python 3.10+ 与 Git。

</details>

<details>
<summary><strong>会上传我的源代码或收集遥测数据吗？</strong></summary>

**完全不会。** AGY PDD 由纯 Python 标准库实现，零第三方依赖、零遥测、绝不上传源代码（研发工作流本身完全本地运行，仅通过你本地的 Antigravity 运行时调用你自己的模型额度；后台 GitHub Release 更新检查仅访问公开 Release 元数据，默认 `notify` 只提醒不覆盖，也可随时 `install.py config --auto-update off` 关闭）。详见 **[参数配置与自动更新](docs/configuration.md#github-release-自动更新配置)** 与 [SECURITY.md](SECURITY.md)。

</details>

<details>
<summary><strong>本地仓库里已经有未提交的改动，跑 <code>/agy-pdd</code> 会误提交或覆盖吗？</strong></summary>

不会。Phase 0 会记录启动时的 Git 基线与脏文件哈希快照，执行期间隔离无关脏文件，并在收尾阶段通过并发脏工作区重叠守卫与敏感文件检查，仅暂存与提交本次任务范围内的改动。

</details>

---

## 文档目录

为保持主页精炼，各专题已拆分至独立文档按需查阅：

| 文档 | 内容概览 |
|---|---|
| **[架构与模型路由](docs/architecture.md)** | 核心理念、6 阶段闭环全图、S/M/L 分级模型路由矩阵、双通道机制与插件组件一览 |
| **[参数配置与进阶用法](docs/configuration.md)** | 全量 `Args` 参数参考、典型配置示例、断点续跑、极简子 Agent 与 P2 顺手修复闭环 |
| **[基准测试与效果量化](docs/benchmarks.md)** | 各档位分题实测对比表、3 组权重敏感性分析、脱敏快照索引与本地复现命令 |
| **[基准测试框架手册](benchmarks/README.md)** | 9 题公开场景（`core` + `discriminative`）、多语言外仓重放、一票否决门禁与 `benchmark.py` 子命令 |
| **[本地校验与版本发布](docs/development.md)** | 结构与 32 组 E2E 回归校验、SemVer 发版流程与参与贡献指南 |
| **[变更日志](CHANGELOG.md)** | 遵循 Keep a Changelog 规范的完整版本发布历史 |
| **[安全策略](SECURITY.md)** | 纯本地零遥测执行边界、权限说明与安全漏洞私密反馈流程 |

---

## 最新动态

### v2.3.1

- **修复 `SessionStart` 通知嵌套格式与匿名 API 限流回退**：修正 `scripts/session_start_update_hook.py` 输出为 Antigravity 官方 protojson 嵌套结构 `{"injectSteps": [{"systemMessage": {"systemMessage": "..."}}]}`；新增 `api.github.com` 匿名 403/429 限流自动回退（通过可信 `github.com/.../releases/latest` 重定向与 `git ls-remote --tags` 无 Token 完成版本探测、peeled commit 防劫持与 `SHA256SUMS.txt` 校验）。

### v2.3.0

- **GitHub Release 通道零依赖自动更新机制**：新增零阻塞 `SessionStart` 后台更新检查钩子与独立更新器 `scripts/updater.py`，默认 `notify`（仅一次性提醒、绝不静默覆盖），支持按需开启 `auto` 或 `off`；通过 GitHub Release 通道拉取标准化产物与 `SHA256SUMS.txt`，内置 HTTPS 域名/重定向白名单、TarSlip/ZipSlip 防护、`knownTagCommits` 防 Tag 劫持、隔离暂存 + MCP 实时冒烟测试与原子替换；`scripts/install.py`（及 `install.sh` / `install.ps1`）新增 `update` / `config` 维护子命令，`scripts/release.py` 与 GitHub Actions 自动打包上传校验资产。
- **工作流与门禁健壮性升级**：支持 B2 一键直达（单步传 `plan_content` 免手调前置 MCP）、解耦全量门禁超时 `full_verify_timeout_seconds`（240s）并增强双分支超时自愈提示、修复跨仓工作区解析与门禁自愈命令同步，并支持 Maven 父 POM JDK 探测与 `./mvnw` 校验。
- **渐进披露重构、开源双语体系与跨平台 CI 加固**：主入口 `skills/agy-pdd/SKILL.md` 完成渐进披露瘦身并修复协议超限；完善中英文双语文档、`SECURITY.md` 与跨平台一键安装，修复 Windows CI 与浅克隆下的多项兼容问题。

完整历史版本记录请查阅 **[CHANGELOG.md](CHANGELOG.md)**。

---

## 开源协议与支持

本项目基于 **[MIT License](LICENSE)** 开源。

如果 **AGY PDD** 帮你省下了可观的模型额度，或在提交前拦住了线上隐患，欢迎点一个 **Star ⭐** 支持项目发展，也欢迎通过 [Issues](https://github.com/carrot1991/agy-pdd/issues) 与 Pull Request 一起共建！
