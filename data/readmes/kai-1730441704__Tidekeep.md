# Tidekeep（潮汐记忆）

**让 AI 跨对话找回项目上下文与长期记忆** — 面向 [DeepSeek Harness (DSH)](https://github.com/deepseek-ai) 的本地优先记忆与上下文连续性套件。

> **为什么叫 Tidekeep？** *Tide*（潮汐）+ *Keep*（留存 / 守望）。对话如潮水有涨有落：日常寒暄与过期噪点随退潮自然散去，真正重要的个人习惯与项目约定则长久留在岸上——用时顺手递回手边，想忘时也能彻底抹净不留残影。

- **解决什么问题**：新开会话或长对话压缩后，AI 容易忘记之前敲定的偏好、代码规范与项目背景；单纯向量拼接又容易在日常闲聊时误塞旧话串台。
- **适合谁**：使用 DSH 进行日常陪伴对话或长期工程开发的用户，以及需要复用本地记忆底座的插件或框架开发者。
- **记住什么**：明确立下的规则、对话中沉淀的事实与项目约定，以及 `USER.md` / `MEMORY.md` 热层笔记；数据全部存在本机单文件 SQLite，无需外置数据库。
- **何时找回**：话题相关时由意图门控自动带出，复杂场景由模型调用 `dsh_memory_search` 按词、文档或小节精准补查；普通寒暄则保持克制。

> **示例**：周一在会话 A 写下约定“本仓库默认用 `pnpm` 构建，改表前必须先建迁移脚本”（可通过面板新增、显式规则快轨或对话提纯写入本地 `mem_v2.sqlite`）。周三新开会话 B 问“给订单表加字段并跑构建怎么改”时，系统自动检出该约定并注入上下文，AI 直接按迁移脚本与 `pnpm` 流程作答，无需重复交代。

> **English Summary**: **Tidekeep** is a local-first memory & continuity suite for [DSH](https://github.com/deepseek-ai): 3 Cordis plugins + SQLite WAL/FTS5 full-text + dual-0.6B worker (~2.45 GiB `L0` GPU or CPU `L3`).
> Covers low false-positive (FPR) hybrid retrieval, write filtering/dedup, grounded compaction, KV-cache pruning, cascade erasure, and stdlib ops CLIs.

导航：[模型](docs/MODELS.md) · [运维排错](docs/OPERATIONS.md) · [评测](docs/BENCHMARKS.md) · [架构与 0.4.x](docs/ARCHITECTURE.md) · [变更日志](CHANGELOG.md)

## 定位与组件

- **标准 DSH 插件即插即用**：停用旧记忆插件即零代码切换，兼顾日常陪伴（时间锚定、防串人、自然回忆）与工程工作（多跳、精确标识、4h 折页、`>8 KiB` 工具按 KV-Cache 裁剪）。
- **作为一体化框架的记忆底座**（如 AuraBot V2）：通过 `dshMemoryWorker` / `dshAutoRecall` 或 stdio JSON-RPC 提供存储、检索、提纯、遗忘与压缩能力，上层保留各自的情感、社交或人设逻辑。

| 组件 | 职责 |
| :--- | :--- |
| `plugins/dsh-memory-panel` | Worker 托管、HTTP/SSE、反向提纯 RPC 与 3 页治理面板（CAS、回滚、降级横幅） |
| `plugins/dsh-auto-recall` | `agent/pre-step` 意图门控召回、主动工具 `dsh_memory_search`（`source`/`section`/`actor`/`offset`）、流式采纳与 Qwen3 分级 |
| `plugins/dsh-continuity` *(可选)* | 证据锚定手帐 Loom（HMAC `§ops:`）、4h 工作折页、KV-Cache 裁剪与遗忘摘要遮罩 |
| `runtime/sandbox_v2/worker_v2.py` | Python JSON-RPC 2.0 后端：SQLite WAL + 同事务 FTS5 全文索引、7 轮写窗、双 0.6B 与级联遗忘 |

## 1. 从零上手：CPU / `L3` 端到端示例

**模式与术语速览**：
- **`FTS5`**：SQLite 内置全文检索引擎（按词面与 BM25 匹配，零 GPU 开销）。
- **部署模式 `L3`（纯 CPU / FTS5）**：仅启用 FTS5，不下载模型、不占显存；适合无 NVIDIA 显卡、Linux/macOS 快速试用或轻量部署。
- **部署模式 `L0`（双 0.6B GPU，推荐）**：启用 `Qwen3-Embedding-0.6B` + `Qwen3-Reranker-0.6B`（合计约 `2.45 GiB / 2,510.3 MiB` 显存，建议启动前空闲 `>= 6 GiB` 以保留 `> 2.5 GiB` 余量）；显著降低误召回并提升多跳与跨语种命中率。
- **运行态回退档 `L1` / `L2`**：非独立部署模式；`L1` 在单步重排偏慢时自动收紧预算，`L2`（FTS5 + Embedding，约 `+1.05 GiB`）在重排不可用或显存不足触发 NVML 卸载时自动回退（亦用于第 4 节消融对比）。

**前置条件**：Git、Python `>= 3.12`（实测 `3.13`）、Node.js（DSH `0.3.x` 需 `>= 22.16.0`；`0.4.x` 需 `^24.22.3 || >=26.13.1`）及 DeepSeek Harness。
若仅先离线试跑 Worker 写入与检索，只需 Git + Python `>= 3.12`（运行 `doctor.py` 的 `runtime_env` 检查另需 Node.js `>= 22.16.0`）。

### 步骤 1：获取代码并安装依赖

```bash
git clone https://github.com/kai-1730441704/Tidekeep.git
cd Tidekeep
pip install -r requirements.txt   # Linux/macOS 可用 python3 -m pip
```

### 步骤 2：初始化数据目录并完成首次写入、检索与体检（纯 CPU `L3`）

**Windows (PowerShell)**：

```powershell
$DATA = "D:\dsh-memory"   # 改为本机仓库外任意绝对路径
New-Item -ItemType Directory -Force "$DATA\runtime" | Out-Null
Copy-Item examples\USER.example.md "$DATA\runtime\USER.md"
Copy-Item examples\MEMORY.example.md "$DATA\runtime\MEMORY.md"
[Console]::OutputEncoding = $OutputEncoding = [Text.UTF8Encoding]::new($false)
$env:DSH_MEM_SANDBOX="1"; $env:DSH_MEM_ALLOWED_ROOTS=$DATA; $env:DSH_MEM_NO_PREWARM="1"; $env:PYTHONUTF8="1"

# 1) 写入一条项目约定记忆
'{"jsonrpc":"2.0","id":1,"method":"memory.edit_or_create","params":{"target_type":"memory","kind":"fact","subject":"构建约定","text":"本仓库默认使用 pnpm 构建，改表前必须先建迁移脚本。"}}' |
  python runtime/sandbox_v2/worker_v2.py --db "$DATA\mem_v2.sqlite" --hot-dir "$DATA\runtime" --no-prewarm

# 2) 在新会话中用 FTS5 (L3) 检索
'{"jsonrpc":"2.0","id":2,"method":"recall.query","params":{"query":"pnpm 迁移脚本","mode":"fts","purpose":"active","retrieval_profile":"v2_safe","k":3,"budget":800,"session_id":"demo-session-2"}}' |
  python runtime/sandbox_v2/worker_v2.py --db "$DATA\mem_v2.sqlite" --hot-dir "$DATA\runtime" --no-prewarm

# 3) 只读体检
python scripts/doctor.py --db "$DATA\mem_v2.sqlite" --hot-dir "$DATA\runtime"
```

**Linux / macOS (bash)**：

```bash
DATA_DIR="$HOME/dsh-memory"
mkdir -p "$DATA_DIR/runtime"
cp examples/USER.example.md "$DATA_DIR/runtime/USER.md"
cp examples/MEMORY.example.md "$DATA_DIR/runtime/MEMORY.md"

# 1) 写入一条项目约定记忆
printf '%s\n' '{"jsonrpc":"2.0","id":1,"method":"memory.edit_or_create","params":{"target_type":"memory","kind":"fact","subject":"构建约定","text":"本仓库默认使用 pnpm 构建，改表前必须先建迁移脚本。"}}' \
  | DSH_MEM_SANDBOX=1 DSH_MEM_ALLOWED_ROOTS="$DATA_DIR" DSH_MEM_NO_PREWARM=1 \
    python3 runtime/sandbox_v2/worker_v2.py --db "$DATA_DIR/mem_v2.sqlite" --hot-dir "$DATA_DIR/runtime" --no-prewarm

# 2) 在新会话中用 FTS5 (L3) 检索
printf '%s\n' '{"jsonrpc":"2.0","id":2,"method":"recall.query","params":{"query":"pnpm 迁移脚本","mode":"fts","purpose":"active","retrieval_profile":"v2_safe","k":3,"budget":800,"session_id":"demo-session-2"}}' \
  | DSH_MEM_SANDBOX=1 DSH_MEM_ALLOWED_ROOTS="$DATA_DIR" DSH_MEM_NO_PREWARM=1 \
    python3 runtime/sandbox_v2/worker_v2.py --db "$DATA_DIR/mem_v2.sqlite" --hot-dir "$DATA_DIR/runtime" --no-prewarm

# 3) 只读体检
python3 scripts/doctor.py --db "$DATA_DIR/mem_v2.sqlite" --hot-dir "$DATA_DIR/runtime"
```

**预期结果**：
- 写入返回 `{"jsonrpc":"2.0","id":1,"result":{"ok":true,"mode":"direct","id":"1","result":{"ok":true,"memory_id":1,...},...}}`，并在数据目录创建 `mem_v2.sqlite`。
- 检索返回 `"level":"L3"`、`"backend_used":"fts"`，`items` 包含 1 条命中 `mem_id: 1` 的记录（JSON 默认将非 ASCII 字符转义为 `\uXXXX`）。
- `doctor.py` 输出 `runtime_env`、`contracts`、`database`、`hot_layer` 均为 `[PASS]`，`models` 为 `[SKIP] models: model_root_not_configured`，`traces` 为 `[SKIP] traces: not_configured`，末尾显示 `Overall: PASS`。
  若本机未装 Node.js `>= 22.16.0`，仅 `runtime_env` 报 `[FAIL]`，其余三项仍为 `[PASS]`。

### 步骤 3：挂载到 DSH（含 Windows 与 Linux/macOS 路径差异）

在 DSH CLI profile 中注册本地插件包（使用桌面版时先启动一次初始化 profile，完全退出后将 `<profile>` 改为 `desktop` 执行，或按对应 profile 目录配置）：

```bash
dsh plugin --profile <profile> add ./plugins/dsh-memory-panel ./plugins/dsh-auto-recall ./plugins/dsh-continuity
```

参考 [`examples/cordis.patch.example.yml`](examples/cordis.patch.example.yml)（可选环境变量见 [`examples/.env.example`](examples/.env.example)）合并插件配置，注意双平台路径与解释器差异：

| 配置项 | Windows | Linux / macOS |
| :--- | :--- | :--- |
| `cordis.patch.yml` | `%USERPROFILE%\.dsh\profiles\desktop\cordis.patch.yml` | `~/.dsh/profiles/<profile>/cordis.patch.yml` |
| 数据绝对路径写法 | `D:/dsh-memory/mem_v2.sqlite`（YAML 推荐 `/` 或 `\\`） | `/home/<user>/dsh-memory/mem_v2.sqlite` 或 `/Users/<user>/dsh-memory/mem_v2.sqlite`（须展开绝对路径，勿用 `~`） |
| `pythonBin` 自动探测 | 留空优先 `%LOCALAPPDATA%\Programs\Python\Python313/312/311\python.exe` 再回退 `python` | 留空默认 `python3` |

- **Python 解释器覆盖**：Windows 与 Linux/macOS 的 venv / Conda 环境均请显式设 `pythonBin` 或 `DSH_PYTHON_BIN`（若 Windows LocalAppData 仅装有 Python 3.11，也请指向 Python `>= 3.12`）。
- **纯 CPU `L3` 配置要点**：保持不配 `modelAssetRoot`，设 `prewarmModels: false`（或 `DSH_MEM_NO_PREWARM=1`，否则默认尝试预热）。
- **挂载后预期结果**：重启 DSH 后侧边栏出现记忆面板并显示 `就绪 (L3)`，即可在面板中浏览或新增条目，并在跨会话对话中体验自动召回与 `dsh_memory_search`。

> 离线测试（Pytest/JS/E2E）、隐私审计与 `esbuild` 重建面板 `client.js`，见 [`docs/OPERATIONS.md`](docs/OPERATIONS.md)。

## 2. 升级双 0.6B GPU 模式（`L3 → L0`）

NVIDIA GPU（建议启动前空闲显存 `>= 6 GiB`；双 0.6B 占用约 **2.45 GiB / 2,510.3 MiB**，加载后保留 `> 2.5 GiB` 空闲以避免触发 NVML 自动卸载重排至 `L2`）3 步启用 `L0`（见 [`docs/MODELS.md`](docs/MODELS.md)）：

1. 装依赖（PyTorch 匹配 CUDA）并拉取资产（支持 `--dry-run` / `--hf-mirror` / `--llama-tag`）：
   ```bash
   pip install -r requirements-setup.txt -r requirements-reranker.txt
   python scripts/setup-models.py --model-root /abs/models --download-all
   # 国内网络可加 --hf-mirror https://hf-mirror.com
   ```
2. 在 `cordis.patch.yml` 配 `modelAssetRoot` 与 `prewarmModels: true`，并**同时**在 `dsh-memory-panel` 与 `dsh-auto-recall` 启用 `retrieval_profile: c1_live`。
3. 重启后运行 `python scripts/doctor.py --db <db> --model-root <models>` 确认 `[PASS] models: L0`（`--json` 中为 `L0_ready`）。

## 3. DSH 多版本兼容矩阵

| 组件 / 版本 | 状态 | 说明 |
| :--- | :--- | :--- |
| **DSH `0.3.0-rc.2` – `0.3.0-rc.5`** | **完全支持** | Node `>= 22.16.0`（桌面内置 `24.22.3`）；逐包核验面板、`'tool-calls'` 与 PTC schema |
| **DSH `0.4.0-rc.2`** *(`29eacede`)* | **核心已适配** | Node `^24.22.3 \|\| >=26.13.1`；与 `session-search-sqlite` 共存，宿主会话日志与索引独立于 `mem_v2.sqlite` 遗忘范围 |
| **DSH `0.4.1-alpha.1`** *(`feb0b027`)* | **核心已适配** | 适配 `ptc`（`run_code`）与双版压缩指令；`chat` 预设下启用被动召回与隐私记录，`dsh config schema` 显示 `unsupported` |
| **Python** | `>= 3.12` *(测 `3.13`)* | 3 项核心依赖（`numpy`、`pydantic`、`markdown-it-py`）；`backup-restore.py` 纯标准库 |
| **SQLite** | `WAL` · `user_version=4` / `schema='5'` | 单文件零外置库；迁前自动 `VACUUM main INTO` 落 `.vN.bak` 快照 |
| **GPU (`L0`)** | Win CUDA 12/13 | Q8_0 Embed + `bf16` Reranker；Linux/macOS 开箱 `L3` 并可接 POSIX `llama-server` |

> 完整宿主适配机制（双键认证、preset 隔离、14 项上下文源、PTC 等）见 [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) 第 3 节。

## 4. 核心基准摘要（RTX 5080 实测）

- **术语**：**`R@3` / `R@8`（Recall@K）** 为前 3 / 前 8 条召回中至少命中 1 条金标证据的比例；**`EvR@8`** 为前 8 条覆盖全部金标证据的平均比例；**`MRR`** 为首个命中证据的倒数排名均值；**`FPR`（误召回率）** 为困难负例下错误注入旧记忆的比例（越低越好）。
- **数据集**：200 条中英双语合成集（日常陪伴 + 工程场景，60 正 / 60 难负）；Snap Research **LoCoMo-10 v3**（10 段长对话、272 会话、5,882 条英文轮次，1,535 条带证据 Cat 1–4 问答 + 446 条 Cat 5 对抗归因问答）；30 例治理对抗矩阵与 5 项写链路验证。
- **评测口径**：`strict_slot_parity=true`（每槽至多计入 1 条金标证据）；合成全链路 `auto` 接入真实 JS 门控；LoCoMo 在零云端 LLM 模式下直接检索原始对话轮次，Cat 5 单独以 `purpose="auto"` 统计主动弃权率。
- **实测环境**：Windows 11 · 24-core CPU · RTX 5080 Laptop GPU (16 GiB) · Python `3.13.15` · PyTorch `2.11.0+cu130` · CUDA `13.0`。
- **适用范围**：合成集侧重典型双语失效模式，LoCoMo 为纯英文原始轮次检索且不含云端提纯与 Reader 评分（完整分析与端到端 `--qa-eval` 见 [`docs/BENCHMARKS.md`](docs/BENCHMARKS.md)）；延迟与显存随硬件、系统与语料规模变化。

原始 JSON：[`results.json`](benchmarks/results.json) · [`locomo_results.json`](benchmarks/locomo_results.json) · [`write_pipeline_results.json`](benchmarks/write_pipeline_results.json)

| 维度 | `L3` (FTS5) | `L2` (+ Embed) | `L0` (双 0.6B + C1) | 要点 |
| :--- | :--- | :--- | :--- | :--- |
| **显存 / 冷启** | `0 MiB` | `+1,049.2 MiB` (冷启 `2.94 s`) | **`+2,510.3 MiB`** (`~2.45 GiB`) | 重排冷启 `11.19 s`；2 行 `lm_head` + SDPA 提速 **1.45×**、省 **327.7 MiB** |
| **5k `auto` 延迟** | `25.60 / 26.54 ms` | `42.57 / 45.93 ms` | **`87.17 / 109.79 ms`** | P50 / P95（P99 `118.90 ms`，`budget=1200`，30 次） |
| **200 条合成** *(60 正/60 难负)* | R@3 `66.67%` · FPR `95.0%` | R@3 `81.67%` · FPR `25.0%` | **R@3 `100.0%` · FPR `0.00%`** | 全链路 `auto` R@1 `98.33%` / R@3 `100.0%`、FPR `0/60`、复活 `0` |
| **LoCoMo-10 v3** | R@8 `61.50%` · Cat5 弃权 `0.00%` | R@8 `69.45%` · Cat5 弃权 `0.00%` | **R@8 `75.83%` · Cat5 弃权 `55.83%`** | R@1 `57.13%` / R@3 `72.83%` / EvR@8 `67.69%` / MRR `0.6459`；`test8` R@8 `76.53%` |
| **治理 / 写链路** | 治理 `30/30` · 写 `4/4` | — | **治理 `30/30` · 写 `5/5`** | 7 轮批窗省 **85.7%** 云调用；硬规则 **`126.4 ms`** 落 `L_pinned` |

## 5. 本地运维与排错速览

- **只读体检**（[`scripts/doctor.py`](scripts/doctor.py)）：查环境、8 组契约、SQLite `?mode=ro`（完整性/签名漂移/墓碑）、热层、模型与 Trace。
- **纯标准库热备**（[`scripts/backup-restore.py`](scripts/backup-restore.py)）：WAL 热备 + SHA-256；恢复落 `.pre-restore` 并以 `forgetEpoch` 防复活。
- **降级与 Trace**：异常时面板顶部以琥珀色胶囊/横幅提示 `索引异常 (L0)` / `降级 L1/L2/L3`；`requestId`/`turnId` 记入 `auto-recall.jsonl`（`5 MiB`/3 份、`0o600`、私密零落盘）。
- **遗忘与快照**：永久删除仅返匿名计数、广播 `forgetEpoch` 遮罩摘要并 `wal_checkpoint(TRUNCATE)`；迁前落 `.vN.bak`。

```bash
python scripts/doctor.py --db /abs/mem_v2.sqlite --hot-dir /abs/runtime --model-root /abs/models
python scripts/backup-restore.py backup --db /abs/mem_v2.sqlite --hot-dir /abs/runtime --out /abs/outside-repo/mem-backup.tar.gz
```

> 完整参数（`verify`/`restore`/`--request-id`/加密）、**5 项排错表**、**卸载**与**离线测试**见 [`docs/OPERATIONS.md`](docs/OPERATIONS.md)。

## 文档导航、Roadmap 与许可

- [`docs/MODELS.md`](docs/MODELS.md) — 双 0.6B 布局、`setup-models.py` 与签名漂移
- [`docs/OPERATIONS.md`](docs/OPERATIONS.md) — 体检、热备/防复活、Trace、排错与卸载
- [`docs/BENCHMARKS.md`](docs/BENCHMARKS.md) — RTX 5080 全量评测与复现命令
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — 拓扑、迁前快照、降级、遗忘与适配层
- [`CHANGELOG.md`](CHANGELOG.md) — `v0.2.1` / `v0.2.0` / `v0.1.0` 变更日志

**Roadmap**：
- **蓝绿影子向量重建 CLI**：更换模型或 `model_sig_mismatch` 时零停机重建并原子切换。
- **多 Profile 并发隔离压测**：验证共享宿主机的锁竞争、缓存与配额边界。
- **写时 Grounded Facet（`window_distill` v2）**：Open-Domain / Multi-Hop 原文校对双索引融合。

**致谢与许可**：面向 [DSH](https://github.com/deepseek-ai) 生态；内置 Apache-2.0 [`Qwen3`](https://huggingface.co/Qwen) 分词器（`plugins/dsh-auto-recall/lib/assets/tokenizer.json`）。
本地检索支持 `Qwen3-Embedding/Reranker-0.6B`（[`llama.cpp`](https://github.com/ggml-org/llama.cpp) + PyTorch），公开评测采用 Snap Research [`LoCoMo`](https://github.com/snap-research/locomo)（按需拉取）。许可：[MIT](LICENSE)
