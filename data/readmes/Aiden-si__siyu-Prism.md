# siyu-Prism

面向 AI Agent Skill 的本地多 CLI 统一调度器：**一个入口，多个 Agent，统一调度，真实验证。**

## 支持的七大 CLI Agent

| 正式名称 | 支持别名（不区分大小写） | 对应工具 |
| --- | --- | --- |
| `claude` | `cc`、`claude-code` | Claude Code |
| `codex` | `gpt`、`GPT`、`CODEX` | Codex |
| `antigravity` | `agy`、`anti`、`gemini`、`Gemini` | Antigravity |
| `workbuddy` | `wb`、`codebuddy`、`cbc` | WorkBuddy |
| `dsh` | `deepseek`、`deepseek-harness`、`dsh` | DeepSeek Harness |
| `grok` | `grok-build`、`cursor`、`gork` | Grok Build |
| `copilot` | `github-copilot`、`gh-copilot`、`co`、`github`、`GitHub`、`Copilot` | GitHub Copilot CLI |

> 注：`cursor` 作为 `grok` 的兼容别名保留，实际调用统一的 `grok` CLI 并在结果中显式提示，不调用旧版 `cursor-agent` 或 IDE 启动器。

## 核心特性

- **四层轻量架构**：Skill 入口层（`SKILL.md`）→ 任务调度层（`delegate.py` + `core/`）→ Runner 适配层（`runners/`）→ 执行与验证层（`execution/` + `verification/`）。
- **严格 Read / Write 模式**：调用各 CLI 原生只读或写权限机制，并支持 `--allow-path`、`--forbid-path` 提示词约束与工作区内变更事后审计。
- **原生 Session 绑定与防伪恢复**：在本地状态目录（默认 `~/.siyu-prism`，可通过 `SIYU_PRISM_HOME` 覆盖）以 `sha256` 索引绑定 `session_id`、`runner` 与 `workspace`，拒绝未知、跨 Runner、跨目录或未返回原 ID 的假续接。
- **Windows 优先工程细节**：解析 `.cmd`/`.bat` npm 包装避开 `cmd.exe` 多行截断；超时或中断时通过 `taskkill /F /T /PID` 清理整棵进程树并限时排空管道。
- **Git 无损前后对比与真实验证**：只读抓取执行前后 `git status --porcelain=v1 -z -uall` 与文件哈希，区分执行前已有修改与任务期间新增变更，不破坏用户未提交修改；仅在 Agent 成功且无权限越界后真实执行 `--verify` 命令。

## 目录结构

```text
siyu-Prism/
├── SKILL.md
├── README.md
├── LICENSE
├── .gitignore
├── scripts/
│   ├── delegate.py
│   ├── core/          # exceptions.py, models.py, dispatcher.py
│   ├── runners/       # base.py + 7 个 CLI 适配器
│   ├── execution/     # process.py, permissions.py, session.py
│   └── verification/  # git.py, verify.py
└── tests/
    ├── test_copilot.py
    ├── test_dispatcher.py
    ├── test_runners.py
    ├── test_session.py
    ├── test_permissions.py
    ├── test_verification.py
    └── test_windows_shim.py
```

## 安装 Skill

### 方式一：AI 一句话安装（推荐）

将仓库上传到 GitHub 后，把下面这句话发给支持 Skill 的 AI Agent（如 Antigravity / Claude Code / Codex）：

```text
请帮我安装这个 Skill：https://github.com/Aiden-si/siyu-Prism
```

### 方式二：命令行安装

```bash
npx skills add Aiden-si/siyu-Prism
```

### 方式三：手动安装（Windows / Antigravity 说明）

将本仓库中的 `SKILL.md`、`README.md`、`LICENSE` 与 `scripts/` 复制到全局 Skill 目录即可，例如：

- Antigravity：`~/.gemini/config/skills/siyu-prism/`（Windows 下请使用**真实目录复制**，不要使用 Junction 软链接，否则可能被跳过发现）

## 快速用法

环境要求：Python 3.10+，以及至少一个本机已安装并完成认证的目标 CLI（无第三方 Python 依赖）。

```bash
# 只读审查
python scripts/delegate.py run \
  --runner codex \
  --workspace /path/to/repo \
  --mode read \
  --file src/auth.py \
  --prompt "检查登录模块潜在空指针与权限漏洞" \
  --json

# 写入修复并真实运行测试
python scripts/delegate.py run \
  --runner claude \
  --workspace /path/to/repo \
  --mode write \
  --allow-path src/ \
  --forbid-path config/ \
  --verify "python -m unittest discover -s tests" \
  --prompt "修复登录校验异常" \
  --json

# 续接原会话
python scripts/delegate.py run \
  --runner claude \
  --workspace /path/to/repo \
  --mode write \
  --session <session_id> \
  --prompt "补充边界情况的单元测试" \
  --json
```

可使用环境变量 `SIYU_PRISM_<RUNNER>_BIN` 覆盖指定 Runner 的可执行文件路径（例如 `SIYU_PRISM_CODEX_BIN`）。

常用参数：`--home`（状态目录）、`--file`、`--allow-path`、`--forbid-path`、`--verify`（均可重复）、`--verify-timeout`、`--session`/`--session-id`、`--dry-run`、`--json`。结果状态为 `completed`、`failed`、`timed_out` 或 `interrupted`；dry-run 返回 `DRY_RUN`。

## 输出说明

- `--json` / `result.json`：机器可读的结构化契约（唯一真相），包含 `status`、`success`、`response`、`git` 审计、`permission_violations`、`verification`、`session_id`、路径等。
- `output.md`：可读 Markdown 副本，格式为 `## Summary (<runner>)` + 模型回复正文，失败时追加 `## Error` 段。
- 默认 stdout（未加 `--json`）：固定输出 7 行 KV 摘要：`status=`、`session_id=`、`runner=`、`output_path=`、`result_path=`、`events_path=`、`elapsed=`。

## 版本说明

当前版本：`1.1.0`（可通过 `python scripts/delegate.py --version` 查看）。

- `1.1.0`：新增第 7 个 Runner `copilot`（GitHub Copilot CLI）及 `APP_VERSION` 版本管理。

## 运行测试

```bash
python -m unittest discover -s tests -p "test_*.py" -v
```

## 安全与能力边界

- 默认 `write` 模式会向外部 CLI 传入最高权限参数（如 `--dangerously-skip-permissions`、`--always-approve`、`danger-full-access`、`bypassPermissions`、`--allow-all`），等同于授权外部 Agent 在本机执行操作；请仅用于可信任务与可信环境。
- `--verify` 会以当前用户权限通过 shell 直接执行传入命令，切勿传入不可信或未经审核的命令。
- `--file` 仅允许指向工作区内的入口文件，工作区外路径会被拒绝。
- `copilot` 的 `read` 模式使用 `--mode plan` 并通过 `COPILOT_ALLOW_ALL=false`、`COPILOT_ASSISTED_APPROVAL=false` 覆盖宿主机环境变量，属于 CLI 工具级约束加事后 Git 审计，非操作系统级强隔离；`write` 模式传 `--allow-all`。
- `allow-path` / `forbid-path` 为提示词约束加工作区内变更事后审计，无法在内核层面拦截写入或回滚工作区外副作用。
- Git 前后对比默认以单任务独占工作区为前提；外部并发修改可能混入观测结果。
- 状态目录 `~/.siyu-prism/runs/` 会保留 `prompt.txt`、`output.md`、`events.jsonl`、`stderr.log`、`result.json` 等运行记录（可能包含 diff 与 CLI 输出）；Windows 下未收紧文件权限，建议定期清理。
- 本工具不会保存或向外部传递 API Key / Token，也不修改本机 CLI 的全局配置。

## License

Apache-2.0

Copyright 2026 Aiden-si
