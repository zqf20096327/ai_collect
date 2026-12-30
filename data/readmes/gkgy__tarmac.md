<p align="left">
  <img src="assets/icon.svg" width="56" height="56" alt="Tarmac Icon">
</p>

# Tarmac

**Apple Silicon macOS 本地多模态 AI 统一内存跑道、OpenAI 兼容网关与 MCP 控制面（v1.0.2 · Pure Go + Native Swift）**

[中文说明](#中文说明) · [English](#english) · [Agent Skill (`SKILL.md`)](SKILL.md) · [Stress Benchmark](benchmarks/README.md) · [Parity Checklist](docs/v1-go-parity-checklist.md) · [Releases](https://github.com/gkgy/tarmac/releases/latest) · [License (`MITNC-1.0`)](LICENSE)

---

## v1.0.2 更新要点 / What's New in v1.0.2

- **启动失败脱敏诊断（`head 1KB + tail 1KB`）与 SSE 断流显式错误帧**：
  - 本地托管引擎启动失败时，先对 `stderr` 执行确定性脱敏（遮罩 `Authorization` 头、`Bearer`、常见 API Key/Token 前缀、`--api-key`/`--hf-token`/`--token`/`--secret`/`--password` 等 CLI 参数、键值密文与 `/Users/<name>/`、`/home/<name>/`、`C:\Users\<name>\`、`/Volumes/<vol>/` 路径），再按 UTF-8 安全边界保留 **前 1 KB + 截断标记 + 后 1 KB**，首行未知参数报错与尾部退出堆栈同时可见，并安全开启 `SplashAdapter` 启动诊断。
  - `/v1/chat/completions` 与 `/v1/responses` 在响应头已发出（HTTP 200 `text/event-stream`）后遭遇上游异常断流时，在客户端仍在线的前提下自动闭合半行边界并补发脱敏后的协议错误帧（客户端主动 cancel 或正常 `[DONE]` 流零影响）。
- **跨引擎 SSD 盘缓存防磨损护栏**：
  - **Splash 三层防磨损保护**：未配置 `max_cache_disk`（含 `onboard` 新收录）默认 `--max-cache-disk 0`；开启非零盘缓存且未设 `max_cache_disk_writes` 时自动追加 `--max-cache-disk-writes 50G` 日写入上限并拦截 `extra_args` 绕过；托管子进程默认将 `TMPDIR`/`TMP`/`TEMP`/`TEMPDIR` 与 `HOME` 隔离至外置盘，同时支持在 `engine_config` 中通过 `tmp_dir`（`temp_dir`）与 `home_dir`（`state_dir`）自定义隔离目录。
  - **`tarmac doctor` 跨引擎盘缓存磨损体检**：温和检查 `Splash`、`oMLX`、`Sushi`、`MTPLX` 是否在内盘默认开启无上限盘缓存，发现风险输出非致命 `warn` 与清晰防磨损建议（关盘缓存、设写入/容量上限或迁至外置盘），不误杀合法现网配置。
- **`16 GB / 24 GB / 32 GB / 64 GB` Mac 跑道自动预算速查表**：按 `internal/config/config.go` 的 `RecommendedMemory` 真实换算公式列出四档精确预算，并如实标注 IDE 与 Coding Agent 共存边界。

---

## 给 AI Agent 的一句话安装与接入指令 / One-Line Prompt for Any Coding Agent

**中文版：**

```text
请读取 https://github.com/gkgy/tarmac 的 README.md 与 SKILL.md，帮我在这台 Apple Silicon Mac 上下载并校验最新 Release（v1.0.2）的 Tarmac-v1.0.2-Installer.dmg，安装到 /Applications/Tarmac.app 并启动 127.0.0.1:19000 网关；然后运行 tarmac status --json 与 tarmac scan --json 扫描本机已有模型，先用 tarmac onboard --dry-run --json 给我看预览清单，待我确认后再收录并把 ~/.local/bin/tarmac mcp 与 Skill 接入当前客户端。
```

**English:**

```text
Read README.md and SKILL.md from https://github.com/gkgy/tarmac, download and verify Tarmac-v1.0.2-Installer.dmg against SHA256SUMS.txt on this Apple Silicon Mac, install /Applications/Tarmac.app and start the local 127.0.0.1:19000 gateway, then run `tarmac status --json`, `tarmac scan --json`, and `tarmac onboard --dry-run --json` for my confirmation before onboarding local models and wiring `~/.local/bin/tarmac mcp` plus the Tarmac Skill into this client.
```

---

<a id="中文说明"></a>

## 中文说明

### Tarmac 解决什么问题

在同一台 Apple Silicon Mac（16 GB / 24 GB / 32 GB / 64 GB / 128 GB 统一内存）上同时运行 Ollama、LM Studio、llama.cpp、oMLX、Splash、Strata、ComfyUI、Whisper、TTS、OCR 与视频模型时，Tarmac 在本机 `127.0.0.1:19000` 提供一层极速、低占用的统一调度与控制面：

- **统一内存跑道与租约调度**：依据内核内存压力（`sysctl kern.memorystatus_vm_pressure_level`）、wired 内存与软/硬预算红线管理 `micro` / `warm` / `exclusive` 三级驻留；支持空闲回收（Idle TTL）、前台优先抢占后台与预填、卸载后 wired 页回落短轮询、单模型并发/KV 余量护栏、可重试 409 `Retry-After` 退避头及一键「清空跑道」。
- **多模态一等接入**：提供 OpenAI 兼容端点（`/v1/chat/completions`、`/v1/responses`、`/v1/images/generations`、`/v1/audio/transcriptions`、`/v1/audio/speech`）与原生端点（`/v1/videos/generations`、`/v1/ocr`、`/v1/systemone`、`/api/prefill`）；内置虚拟自动路由（`engine: auto_route`）、两级工具调用防死循环断路器与局域网远程 `llama_cpp` 节点挂载。
- **外接 SSD 守卫与防磨损体检**：通过 `VolumeGuard` 校验真实挂载卷，将缓存、临时目录与媒体输出隔离至外接盘；`Splash` 默认关闭盘缓存并在开启时自动追加 50G 写入上限；`tarmac doctor` 对 `Splash`、`oMLX`、`Sushi`、`MTPLX` 提供温和的 SSD 盘缓存磨损风险提示。
- **六源扫描与 Agent 控制面**：零侵入发现本机 Ollama、LM Studio、Hugging Face / MLX、GGUF、Splash、Strata 六类来源；原生提供 18 个 stdio MCP 工具、可导出 `SKILL.md` 与「对外模型名总控台」。

### Mac 统一内存跑道自动预算速查表（16 GB / 24 GB / 32 GB / 64 GB）

首次初始化配置时，Tarmac 通过 `config.RecommendedMemory` 读取 `hw.memsize` 自动计算以下四项预算（公式：`soft = 62%`、`hard = 77%`、`micro = clamp(total / 16, 3, 6)`、`OS 预留 = total - hard = 23%`；全局实时 wired 准入红线为 `92%`）：

| Mac 统一内存 | `soft_budget_gb`（62%） | `hard_budget_gb`（77%） | `micro_budget_gb` | OS 预留（23%） | 推荐模型档位 | IDE（VS Code / Cursor / Xcode）+ Coding Agent（Claude Code / Codex / Orca / Pi）共存真实边界 |
| --- | --- | --- | --- | --- | --- | --- |
| **16 GB** | **9.92 GB** | **12.32 GB** | **3.00 GB** | **3.68 GB** | 1 个 7B–9B Q4（~5–7 GB）或轻量 MoE（≤ 9 GB，中等上下文 8K–16K） | **仅适合单活跃小模型或轻量 MoE**。IDE + 浏览器 + Agent 本身就会吃掉 6–10 GB，切忌同时常驻多个模型，主要依靠 Tarmac 闲置驱逐（`idle_ttl_sec`）与前台优先避免 swap 抖动。 |
| **24 GB** | **14.88 GB** | **18.48 GB** | **3.00 GB** | **5.52 GB** | 1 个 14B Q4（~9–11 GB）或轻量 30B-A3B MoE 4-bit（~15–17 GB，`exclusive`） | **适合单活跃小/中模型或轻量 MoE** 与 IDE + Coding Agent 稳定共存；靠 Tarmac 闲置驱逐在编码间隙及时释放权重避免 swap 抖动，不建议并发常驻两个 10 GB+ 模型。 |
| **32 GB** | **19.84 GB** | **24.64 GB** | **3.00 GB** | **7.36 GB** | 1 个 24B–32B Q4 / 30B-A3B MoE Q4–Q6（~16–23 GB），或 1 个中等 `warm` 对话模型 + 1 个 `micro` 语音/分类模型 | 日常主力甜蜜点：可稳定支撑 IDE + Coding Agent + 1 个 32K–64K 上下文的本地主力模型，切往生图/OCR/语音时由 Tarmac 自动换槽。 |
| **64 GB** | **39.68 GB** | **49.28 GB** | **4.00 GB** | **14.72 GB** | 27B–35B Q6/Q8（~28–36 GB `exclusive`），或 2 个 `warm` 模型（对话 + VLM/OCR/TTS）+ `micro` 辅助模型，按需切重型生图/视频（24–30 GB） | 14.72 GB 系统预留充裕，可同时开多个 IDE、浏览器与多 Agent 会话并常驻高精度本地模型；调用重型多模态引擎时自动排空驱逐。 |

> 以上为新装自动默认值，随时可在 `~/.tarmac/tarmac.yaml` 中按实际常驻 IDE 内存占用微调（已有配置文件原地升级不会被覆盖）。

### 适用环境

- **硬件**：Apple Silicon Mac（M1 / M2 / M3 / M4 / M5 系列）
- **系统**：macOS 14（Sonoma）及以上
- **运行时**：离线 DMG 仅包含原生 Swift 桌面壳与单个纯 Go `arm64` 二进制，**零内嵌 Python 运行时**；外部引擎（llama.cpp、Splash、oMLX、Strata、ComfyUI、外部 Python 语音/OCR venv 等）由本机已有安装按需调起。

### 安装与快速上手

```sh
# 1. 下载 v1.0.2 离线安装包与校验文件
curl -fL -o /tmp/Tarmac-v1.0.2-Installer.dmg \
  https://github.com/gkgy/tarmac/releases/download/v1.0.2/Tarmac-v1.0.2-Installer.dmg
curl -fL -o /tmp/SHA256SUMS.txt \
  https://github.com/gkgy/tarmac/releases/download/v1.0.2/SHA256SUMS.txt
(cd /tmp && shasum -a 256 -c SHA256SUMS.txt)

# 2. 挂载并安装到 /Applications/Tarmac.app
hdiutil attach /tmp/Tarmac-v1.0.2-Installer.dmg -readonly -nobrowse -mountpoint /tmp/tarmac-dmg
cp -R /tmp/tarmac-dmg/Tarmac.app /Applications/
hdiutil detach /tmp/tarmac-dmg

# 3. 安装用户级 CLI（~/.local/bin/{tarmac,tarmacd,tarmac-mcp}）并启动 127.0.0.1:19000 网关
/Applications/Tarmac.app/Contents/Resources/bootstrap.sh install
~/.local/bin/tarmac --version   # 1.0.2

# 4. 检查状态、SSD 盘缓存体检、六源扫描、预览并收录模型
~/.local/bin/tarmac status --json
~/.local/bin/tarmac doctor
~/.local/bin/tarmac scan --json
~/.local/bin/tarmac onboard --dry-run --json
~/.local/bin/tarmac onboard --json

# 5. 接入 MCP、导出 Skill 与配置对外展示名
~/.local/bin/tarmac skill --export ~/.agents/skills/tarmac
~/.local/bin/tarmac connect codex --json
~/.local/bin/tarmac naming --badge-style plane_icon --verbosity ultra_short --apply --sync --json
```

### 从源码编译与构建离线 DMG

```sh
# 运行全量测试（含 -race 竞争检测）
go vet ./...
go test -race ./...

# 编译 Apple Silicon 纯 Go 单二进制
GOOS=darwin GOARCH=arm64 CGO_ENABLED=0 go build \
  -trimpath -ldflags="-s -w" -o tarmac ./cmd/tarmac

# 用 Mock 引擎在本地预览控制台
./tarmac up --mock

# 构建离线 Apple Silicon DMG（需 Go 1.24+ 与 Xcode Command Line Tools）
scripts/build_dmg.sh /Volumes/AI-SSD/Outputs/tarmac/v1.0.2-dist
```

---

<a id="english"></a>

## English

### What Tarmac Does

**Tarmac v1.0.2** is a Pure Go (`arm64`) local multimodal AI control plane, unified-memory lease scheduler, and OpenAI-compatible gateway (`http://127.0.0.1:19000`) paired with a native macOS Swift desktop shell (`Tarmac.app`).

- **Zero Embedded Python Runtime**: Single self-contained `darwin/arm64` Go binary (`CGO_ENABLED=0`) with embedded Pure Go SQLite WAL and `//go:embed` Runway WebUI — compact DMG, fast cold starts, and low idle RSS.
- **Unified-Memory Runway & Lease Scheduler**: Admission uses macOS kernel VM pressure (`kern.memorystatus_vm_pressure_level`), wired memory, and soft/hard budgets across `micro`, `warm`, and `exclusive` tiers, with idle TTL eviction, foreground preemption, bounded post-eviction wired settle, per-model concurrency/KV headroom guards, RFC 9110 `Retry-After` on retryable HTTP 409, and one-click runway clearing.
- **Safer Diagnostics & SSD Wear Protection**: Startup failure logs are deterministically redacted before UTF-8-safe `head 1KB + tail 1KB` truncation (including `SplashAdapter`); mid-stream SSE disconnects emit sanitized protocol error frames without affecting normal `[DONE]` streams or client cancels; Splash enforces `--max-cache-disk 0` by default with an automatic `50G` write cap when disk caching is enabled plus configurable `TMPDIR`/`HOME` isolation; `tarmac doctor` reports non-fatal SSD disk-cache wear warnings across `Splash`, `oMLX`, `Sushi`, and `MTPLX`.
- **First-Class Multimodal Gateway & 18 MCP Tools**: Serves `/v1/chat/completions`, `/v1/responses`, `/v1/images/generations`, `/v1/audio/*`, `/v1/videos/generations`, `/v1/ocr`, `/v1/systemone`, `/api/prefill`, `engine: auto_route`, the two-tier tool-loop circuit breaker, LAN remote `llama_cpp` nodes, six-source discovery, and 18 stdio MCP tools (`tarmac mcp`).

### Apple Silicon Unified-Memory Auto-Budget Quick Reference (16 GB / 24 GB / 32 GB / 64 GB)

On first run, `config.RecommendedMemory` reads `hw.memsize` and computes the runway budgets deterministically (`soft = 62%`, `hard = 77%`, `micro = clamp(total / 16, 3, 6)`, `OS reserve = total - hard = 23%`; live wired admission ceiling is `92%`):

| Unified Memory | `soft_budget_gb` (62%) | `hard_budget_gb` (77%) | `micro_budget_gb` | OS Reserve (23%) | Recommended Model Tier | Realistic Coexistence Boundary with IDEs (VS Code / Cursor / Xcode) + Coding Agents (Claude Code / Codex / Orca / Pi) |
| --- | --- | --- | --- | --- | --- | --- |
| **16 GB** | **9.92 GB** | **12.32 GB** | **3.00 GB** | **3.68 GB** | 1 active 7B–9B Q4 (~5–7 GB) or lightweight MoE (<= 9 GB, 8K–16K context) | **Best suited for one active small model or lightweight MoE.** IDEs + browser + coding agents already take 6–10 GB; rely on Tarmac idle eviction (`idle_ttl_sec`) rather than keeping multiple models resident to avoid swap thrashing. |
| **24 GB** | **14.88 GB** | **18.48 GB** | **3.00 GB** | **5.52 GB** | 1 active 14B Q4 (~9–11 GB) or lightweight 30B-A3B MoE 4-bit (~15–17 GB, `exclusive`) | **Comfortable for one active small/medium model or lightweight MoE** alongside an IDE and coding agent; Tarmac idle eviction releases weights between bursts to prevent swap thrashing. Avoid co-loading two 10+ GB warm models. |
| **32 GB** | **19.84 GB** | **24.64 GB** | **3.00 GB** | **7.36 GB** | 1 active 24B–32B Q4 or 30B-A3B MoE Q4–Q6 (~16–23 GB), or 1 medium `warm` chat model + 1 `micro` audio/utility model | Daily-driver sweet spot for an IDE + coding agent + one 32K–64K local coding/chat model, with clean automatic eviction when switching to multimodal tasks. |
| **64 GB** | **39.68 GB** | **49.28 GB** | **4.00 GB** | **14.72 GB** | 27B–35B Q6/Q8 (~28–36 GB `exclusive`), or 2 `warm` models (chat + VLM/OCR/TTS) + `micro` helpers, plus heavy image/video on demand (24–30 GB) | Comfortable 14.72 GB OS reserve for multiple IDEs, browsers, and multi-agent workflows alongside high-precision local models, automatically clearing slots for exclusive multimodal jobs. |

> Existing `~/.tarmac/tarmac.yaml` files are preserved untouched during upgrades; you can adjust these budgets anytime to match your IDE workload.

### Build From Source

```sh
go vet ./...
go test -race ./...
GOOS=darwin GOARCH=arm64 CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o tarmac ./cmd/tarmac
./tarmac up --mock
```

---

## License & Acknowledgements

- **License**: [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE) (`SPDX-License-Identifier: LicenseRef-MITNC-1.0`), Copyright (c) 2026 随性人啊 (gkgy).
- **Ecosystem**: Built to coordinate open local inference engines on Apple Silicon, including `llama.cpp`, `MLX` / `oMLX`, `Ollama`, `LM Studio`, `Splash`, `Strata`, `ComfyUI`, `faster-whisper`, `Qwen3-TTS`, and `GLM-OCR`.
