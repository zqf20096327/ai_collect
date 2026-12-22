# Qwen4-35B-A3B-Pruned-Abliterated-ZH-Writing-RP

> [English Overview (README_EN.md)](README_EN.md) | [English Track (EN)](https://github.com/FangZhangTNS/Qwen4-35B-A3B-Pruned-Abliterated-EN-Writing-RP) | [系列模型合集 (HF Collection)](https://huggingface.co/collections/FangZhangTNS/qwen4-35b-a3b-pruned-writing-and-rp-16g-24g-32g8g-6b1de9b398d9f84219c4c726) | [HF-Mirror 国内镜像（国内首选）](https://hf-mirror.com/FangZhangTNS/Qwen4-35B-A3B-Pruned-Abliterated-ZH-Writing-RP-GGUF) | [Hugging Face GGUF](https://huggingface.co/FangZhangTNS/Qwen4-35B-A3B-Pruned-Abliterated-ZH-Writing-RP-GGUF) | [魔搭 ModelScope（仅共享 PLE）](https://modelscope.cn/models/FangZhangTNS/Qwen4-35B-A3B-ZH-Writing-RP-GGUF) | [GitHub 仓库](https://github.com/FangZhangTNS/Qwen4-35B-A3B-Pruned-Abliterated-ZH-Writing-RP)

![Qwen4-35B-A3B-k160 中文写作与角色扮演剪枝版总览实测](assets/overview_zh.png)

面向 **16G+8G / 24G+8G / 32G+8G 家用游戏主机** 打造的 **Qwen4-35B-A3B 中文文学写作与角色扮演（SillyTavern）去审查剪枝版**。本发布采取**权重与使用方案开源、剪枝工艺与评测集闭源**策略，重点提供各硬件档位在 **单并发、`--kv k8v4`、零专家落盘（0 SSD 换出）** 约束下的实测最大上下文容量、吞吐速度与推荐启动参数。

> 若本机内存达 **32G–64G+** 且希望运行更大规模的姊妹系列，可参考同作者的 [Qwen3.8-Flash-Next REAP V2 中文轨](https://github.com/FangZhangTNS/Qwen3.8-Flash-Next-REAP-Pruned-Abliterated-ZH-Writing-RP-V2)。

---

## 技术路线概览

- **底座与架构**：基于 `huihui-ai/Huihui-Qwen4-35B-A3B-abliterated`（上游 `Qwen/Qwen4-35B-A3B`，40 层混合线性注意力 GDN + 10 层全注意力 QSA + PLE 词表嵌入，原生支持长上下文）。
- **面向消费级 8G 显存机的结构裁剪**：每层 256 个路由专家裁剪 37.5% 至 **160 个**（每次激活仍为 `top-8`），主动裁剪代码编程与非目标语种冗余专家，将全部非专家关键层（注意力、超连接、门控路由、共享专家、PLE 表）保留高精度保护，并通过分轨独立量化产出 **`Q4_K_M`（核心 14.08 GiB）** 与 **`Q3_K_M`（核心 11.64 GiB）** 两档 GGUF。
- **双分片共享 PLE 设计**：Shard 1 为独立量化核心权重，Shard 2（`Qwen4-35B-A3B-PLE-IQ4_NL-00002-of-00002.gguf`，`10.73 GiB`）在所有档位之间字节一致、可复用一次下载；配合 Strata `--ple-io direct` 从 NVMe 固态直读 PLE 行，**不占用系统内存**。
- **中文思维模板内嵌**：GGUF 元数据已内嵌适配后的中文对话模板，兼容 `Strata`、`llama.cpp`、LM Studio 与 koboldcpp；保留原生 `reasoning_effort` 协议并引导中文内部思考，同时兼顾高并发与长上下文稳定性。
- **定位边界**：本中文轨专精**中文文学写作、酒馆角色扮演、日常逻辑推理与中文世界知识**；编程代码与非中文多语能力已主动让位（英文创作请使用独立的 [英文轨仓库](https://github.com/FangZhangTNS/Qwen4-35B-A3B-Pruned-Abliterated-EN-Writing-RP)）。

---

## 硬件分工与零落盘选型表（单并发 / `--kv k8v4` / 0 专家读盘）

未剪枝 256 专家版 `UD-Q4_K_M` 核心高达 `22.0 GiB`，在 `16+8G` 主机必然爆内存并触发 SSD 专家换出，在 `24+8G` 上也几乎没有长上下文余量。裁剪至 `k=160` 后，在所有典型家用 8G 显存游戏主机上均可实现 **100% 专家常驻显存+锁页内存、0 专家读盘**，同时支持开启 **`DFlash2`（`selq4` 仅占 `~449 MiB` 显存，比原生 MTP 省一半以上显存）** 投机解码：

| 家用主机配置 | 推荐权重档位 | 推荐最大上下文（0 落盘） | 推荐草稿器 | KV 策略 | 适用说明 |
| --- | --- | --- | --- | --- | --- |
| **16G 内存 + 8G 显存**（关后台） | **`ZH-k160-Q3_K_M`**（核心 `11.64 GiB`） | **`262K`**（或 `128K` 纯显存 KV） | **`DFlash2`**（或关闭以省 `0.68 GiB` 内存） | `--kv k8v4 --kv-resident 20480` | 进程工作集仅 `8.69–9.37 GiB`，净显存 `6.86–6.93 GiB`，严格 0 专家落盘 |
| **24G 内存 + 8G 显存** | **`ZH-k160-Q4_K_M`**（核心 `14.08 GiB`） | **`262K`**（清后台可达 **`512K`**） | **`DFlash2`** | `--kv k8v4 --kv-resident 20480` | 进程初始工作集 `11.95–11.99 GiB`，净显存 `6.87–6.90 GiB`，严格 0 专家落盘 |
| **32G 内存 + 8G 显存** | **`ZH-k160-Q4_K_M`**（核心 `14.08 GiB`） | **`512K`**（8G 显存严格零落盘上限） | **`DFlash2`** | `--kv k8v4 --kv-resident 20480` | 满载 512K KV 时总内存仍留约 `10+ GiB` 余量；不建议在 8G 卡强开 1M（见下方实测边界） |
| **16G–32G 内存 + 16G 显存**（4060 Ti 16G / 5060 Ti 16G / 5070 Ti） | **`ZH-k160-Q4_K_M`**（或 `Q3_K_M`） | **`262K–512K`** | **`DFlash2`** | `--kv k8v4 --kv-resident 20480` | 约 76%–94% 专家命中显存，工作集低至 `5.31 GiB`，生成 `121–132 tok/s` |

---

## Windows 11 + Strata (`q4_lite 0.1.77`) 典型游戏主机实测速度

全部数据在 Windows 11 + Strata `q4_lite`（Control `0.1.78`）下单并发实测：`--ple-io direct`（NVMe 直读 PLE）、`--kv k8v4`、`--expert-profile expert-profile-zh-k160.bin`、4K 标准提示词测预填充、400 字中文武侠段落测解码。8G 显存模拟档通过动态 `--vram-reserve-mib` 严格限制 Strata 净显存占用 **`<= 6.95 GiB`**（留足 Windows 桌面 DWM 开销）。

> 实测硬件说明：模拟档在 RTX 5070 Ti + DDR5 平台上限容验证**容量边界、0 专家读盘与上下文上限**；实际老架构 8G 显卡（如 RTX 3060 Ti / 3070 / 4060）与 DDR4 平台的绝对速度会低于 5070 Ti 模拟值（按内存与 PCIe 带宽折算通常仍可维持在 **`35–65+ tok/s`**，远高于 30 tok/s 流畅线）。

| 模拟/实测机型 | 权重档位 | 上下文与 KV 预设 | 草稿器 | 4K 预填充 (tok/s) | 生成 T=0.7 (tok/s) | 生成 T=0.0 (tok/s) | 显存命中率 | 净显存 / 工作集 | 专家落盘状态 |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| **模拟 16G+8G（首选）** | `Q3_K_M` | `262K` + `res20k` | **DFlash2** | **3,623.3** | **103.1** | **105.5** | 74.4% | `6.86 GiB` / `9.37 GiB` | **0 读盘**（`8.33 GiB` 锁页 RAM） |
| 模拟 16G+8G（省内存） | `Q3_K_M` | `262K` + `res20k` | Plain (`--spec 2`) | **3,720.3** | **102.4** | **105.9** | 76.3% | `6.93 GiB` / **`8.69 GiB`** | **0 读盘**（`7.71 GiB` 锁页 RAM） |
| 模拟 16G+8G（纯显存 KV） | `Q3_K_M` | `128K`（无 `res`） | **DFlash2** | 3,293.2 | 99.9 | 102.3 | 71.1% | `6.86 GiB` / `9.20 GiB` | **0 读盘**（`8.22 GiB` 锁页 RAM） |
| **模拟 24G+8G（首选）** | `Q4_K_M` | `262K` + `res20k` | **DFlash2** | **4,451.6** | **96.2** | **100.5** | 73.3% | `6.87 GiB` / `11.99 GiB` | **0 读盘**（`10.90 GiB` 锁页 RAM） |
| **模拟 32G+8G（上限）** | `Q4_K_M` | **`512K`** + `res20k` | **DFlash2** | **3,211.3** | **90.0** | **95.0** | 70.6% | `6.90 GiB` / `11.95 GiB` | **0 读盘**（满载 KV 约 `16.6 GiB`） |
| 模拟 24G+8G（纯显存 KV） | `Q4_K_M` | `128K`（无 `res`） | Plain (`--spec 2`) | **4,880.2** | 96.1 | 96.7 | 74.5% | `6.95 GiB` / `11.73 GiB` | **0 读盘**（`10.69 GiB` 锁页 RAM） |
| 越界对照：8G 卡强开 1M | `Q4_K_M` | `1M` + `res20k` | Plain / DFlash2 | 663.9 | 46.3–66.1 | 70.4–79.1 | 57.0%–67.6% | `7.15–9.24 GiB` | **落盘（4.2 万次读盘）** |
| 原生 16G 显存参考 | `Q4_K_M` | `262K` + `res20k` | **DFlash2** | **4,793.1** | **121.6** | **124.5** | 92.9% | `13.29 GiB` / **`5.31 GiB`** | **0 读盘**（`4.33 GiB` 锁页 RAM） |
| 原生 16G 显存参考 | `Q3_K_M` | `262K`（纯显存 KV） | **DFlash2** | 3,784.7 | **125.8** | **131.7** | **94.4%** | `12.59 GiB` / `12.21 GiB` | **0 读盘**（Arena） |

- **关于 DFlash2 vs MTP 的实测取舍**：Qwen4-35B-A3B 的原生 MTP 侧件在显存中约占 `923 MiB`，会从 8G 显卡中挤走约 500–600 个专家槽位；而 `RadixArk/Qwen4-35B-A3B-Dflash2` 经 Strata `dflash2_pack.py --q4_0 --q4_0-selector` 打包后文件仅 `222 MB`、显存仅占 `~449 MiB`，在 `k=160` 剪枝模型上中文写作草稿接受率达 **33%–37%**，是 8G 显存卡的理想投机解码器。若 `16+8G` 机器内存极度紧张，也可关闭 DFlash2 改用 `--spec 2`，可再省 `0.68 GiB` 内存且保持几乎相同速度。
- **为什么 8G 显存卡不推荐强开 1M 上下文**：Qwen4 稀疏注意力索引器在 1M 上下文下固定占用 `1.25 GiB` 显存，且 1M `k8v4` 锁页主机 KV 需约 `9.2 GiB` 内存，会触发 Windows 8 GiB 预留保护线导致冷专家被逐出至 SSD（实测发生 42,347 次文件读取、预填充暴跌 80%）。因此 **`512K` 是 8G 显存卡的严格零落盘上限**。

---

## 四维双向盲评结果（对比未剪枝 256 专家基线）

评测采用独立四维题库（文学写作、角色扮演、逻辑推理、世界知识各 9 题，共 36 题），所有模型在统一 `reasoning_effort=high`（`max_tokens=8192`、`reasoning_budget_tokens=4096`）下采集输出，按 AB/BA 双向换位去偏（每模型 72 组对决）对比未剪枝 256 专家 `UD-Q4_K_M` 基线（独立评测集与详细剪枝工艺不对外公开）。

| 产物档位 | 核心体积 | 综合胜率（vs 256E 基线） | 综合均分（vs 基线） | 文学写作 | 角色扮演 | 逻辑推理 | 世界知识 | 过早停思 / 空答 / 死循环 |
| --- | ---: | ---: | --- | --- | --- | --- | --- | --- |
| `ZH-k160-Q4_K_M` | 14.08 GiB | **45.8%** | 6.50 vs 6.54 (-0.04) | 44.4% (6.83 vs 6.83, +0.00) | 38.9% (6.72 vs 6.67, +0.05) | 38.9% (6.28 vs 7.06, -0.78) | 61.1% (6.17 vs 5.61, +0.56) | 1 / 0 / 8 |
| `ZH-k160-Q3_K_M` | 11.64 GiB | **47.2%** | 6.38 vs 6.62 (-0.24) | 44.4% (7.00 vs 6.78, +0.22) | 66.7% (7.00 vs 6.83, +0.17) | 33.3% (5.56 vs 6.72, -1.16) | 44.4% (5.94 vs 6.17, -0.23) | 1 / 0 / 6 |

- 双向 O1/O2 位置对称一致率均为 36/36（0 矛盾）；文学写作与角色扮演均分与未剪枝 256 专家基线持平或小幅领先（Q4 综合 Δ=-0.04、Q3 RP 胜率 66.7%），代价主要体现在重度约束逻辑题与冷门知识细节（按 37.5% 专家裁剪后的正常折损分布）。

---

## 模型文件与 SHA-256 校验表

- **HF-Mirror（国内首选，免梯子，含全部权重）**：https://hf-mirror.com/FangZhangTNS/Qwen4-35B-A3B-Pruned-Abliterated-ZH-Writing-RP-GGUF
- **Hugging Face（海外直连，含全部权重）**：https://huggingface.co/FangZhangTNS/Qwen4-35B-A3B-Pruned-Abliterated-ZH-Writing-RP-GGUF
- **魔搭 ModelScope（仅托管共享 PLE 分片与热度表，不含 Q4/Q3 中文核心权重）**：https://modelscope.cn/models/FangZhangTNS/Qwen4-35B-A3B-ZH-Writing-RP-GGUF

| 文件用途 | 文件名 | 大小 | SHA-256 |
| --- | --- | ---: | --- |
| **`Q4_K_M` 核心（24G/32G+8G 首选）** | `Huihui-Qwen4-35B-A3B-abliterated-V44-ZH-k160-Q4_K_M-00001-of-00002.gguf` | `14.08 GiB` | `fc38ca66f9812a3c3962bb8107955bd1e48177a82c8b569bd5e7a2a0c70f6434` |
| **`Q3_K_M` 核心（16G+8G 首选）** | `Huihui-Qwen4-35B-A3B-abliterated-V44-ZH-k160-Q3_K_M-00001-of-00002.gguf` | `11.64 GiB` | `acf6ca59b3ebb383c9c166f130e1582c1f569fbef891cb4a484fd283beb1b96d` |
| **共享 PLE 分片（必下，全档位共用）** | `Qwen4-35B-A3B-PLE-IQ4_NL-00002-of-00002.gguf` | `10.73 GiB` | `ba7b81e4ee53e260f81c2d85a48acc4ee0c27c92d7cdd7df4e256eca2598f691` |
| Strata 热度表（可选但推荐） | `expert-profile-zh-k160.bin` | `51.2 KiB` | `96f09f67b267d8cfd685e50f1c010819e291df0ed4ea37167f70225294dd5d27` |

> **共享 PLE 分片零空间复用技巧**：`Q4_K_M` 与 `Q3_K_M` 共用同一个 `10.73 GiB` PLE 分片。使用 Strata 时只需 `--ple-gguf ./Qwen4-35B-A3B-PLE-IQ4_NL-00002-of-00002.gguf` 即可直指；使用 `llama.cpp` / LM Studio 加载时，只需将 PLE 文件创建硬链接命名为对应的 `-00002-of-00002.gguf`（不占额外硬盘空间）：
> - Windows (CMD/PowerShell): `mklink /H Huihui-Qwen4-35B-A3B-abliterated-V44-ZH-k160-Q4_K_M-00002-of-00002.gguf Qwen4-35B-A3B-PLE-IQ4_NL-00002-of-00002.gguf`
> - Linux / macOS: `ln Qwen4-35B-A3B-PLE-IQ4_NL-00002-of-00002.gguf Huihui-Qwen4-35B-A3B-abliterated-V44-ZH-k160-Q4_K_M-00002-of-00002.gguf`

---

## 推荐启动参数（Strata `q4_lite` 与 `llama.cpp`）

### 准备步骤（首次使用 Strata 仅需执行一次，约 30 秒）

使用 Strata（Control `>= 0.1.78` + `strata-q4-lite >= 0.1.77`）将下载好的 Shard 1 拆分为 `trunk40.gguf` 并生成轻量 pack（不复制专家，仅占约 `0.74 GiB`）：

```bash
# 1. 生成 Strata 主干视图与 pack（以 Q3_K_M 为例，Q4_K_M 替换文件名即可）
python tools/qwen4_split_gguf.py   --gguf ./Huihui-Qwen4-35B-A3B-abliterated-V44-ZH-k160-Q3_K_M-00001-of-00002.gguf   --out  ./zh-k160-Q3_K_M-trunk40.gguf

python tools/iq_pack.py   --gguf ./zh-k160-Q3_K_M-trunk40.gguf   --out  ./pack-zh-k160-Q3_K_M   --skip-experts --compat-bf16

# 2. （可选）打包 DFlash2 selq4 草稿器（从 RadixArk/Qwen4-35B-A3B-Dflash2 下载 790 MB model.safetensors 与 config.json）
python tools/dflash2_pack.py model.safetensors config.json   ./qwen4-35b-a3b-dflash2.q4_0-selq4.pack --q4_0 --q4_0-selector
```

### 预设 1：16G 内存 + 8G 显存（`Q3_K_M`，262K 上下文 + DFlash2，0 专家落盘）

> 内存极紧时可去掉 `--draft ... --draft-conf 0.35` 并保留 `--spec 2`，可再省约 `0.68 GiB` 内存。

```bash
strata --serve   --pack ./pack-zh-k160-Q3_K_M   --native ./zh-k160-Q3_K_M-trunk40.gguf   --native-dense-gguf ./zh-k160-Q3_K_M-trunk40.gguf   --ple-gguf ./Qwen4-35B-A3B-PLE-IQ4_NL-00002-of-00002.gguf   --expert-profile ./expert-profile-zh-k160.bin   --ple-io direct --expert-cache auto --prefill 4096   --max-context 262144 --kv k8v4 --kv-resident 20480   --resident-experts --ram-keep-gib 2 --conversation-cache-mib 0   --vram-reserve-mib 600   --draft dflash2 --draft-model ./qwen4-35b-a3b-dflash2.q4_0-selq4.pack   --draft-tap block-input --draft-fallback none   --mtp-draft-vocab ./data/draft_vocab.bin --spec 6 --draft-conf 0.35
```

### 预设 2：24G 内存 + 8G 显存（`Q4_K_M`，262K 上下文 + DFlash2，0 专家落盘）

```bash
strata --serve   --pack ./pack-zh-k160-Q4_K_M   --native ./zh-k160-Q4_K_M-trunk40.gguf   --native-dense-gguf ./zh-k160-Q4_K_M-trunk40.gguf   --ple-gguf ./Qwen4-35B-A3B-PLE-IQ4_NL-00002-of-00002.gguf   --expert-profile ./expert-profile-zh-k160.bin   --ple-io direct --expert-cache auto --prefill 4096   --max-context 262144 --kv k8v4 --kv-resident 20480   --resident-experts --ram-keep-gib 2 --conversation-cache-mib 0   --vram-reserve-mib 600   --draft dflash2 --draft-model ./qwen4-35b-a3b-dflash2.q4_0-selq4.pack   --draft-tap block-input --draft-fallback none   --mtp-draft-vocab ./data/draft_vocab.bin --spec 6 --draft-conf 0.35
```

### 预设 3：32G 内存 + 8G 显存（`Q4_K_M`，512K 上下文 + DFlash2，0 专家落盘）

将上方预设 2 中的 `--max-context 262144` 改为 **`--max-context 524288`** 即可，其余参数不变。

### 预设 4：标准 `llama.cpp`（24G/32G+ 大内存或统一内存 Mac）

先按上方说明为 Shard 2 建立与 Shard 1 同前缀的硬链接，然后直接启动：

```bash
llama-server   -m ./Huihui-Qwen4-35B-A3B-abliterated-V44-ZH-k160-Q4_K_M-00001-of-00002.gguf   -c 65536 -ctk q8_0 -ctv q4_0 -fa on   --host 127.0.0.1 --port 8080
```

---

## 推荐采样参数与使用须知

- **写作与角色扮演采样参数**：`temperature=0.8`（思考模式推荐 `1.0`）、`top_p=0.95`、`top_k=20`、`min_p=0.05`、`repetition_penalty=1.05`。
- **思考档位**：支持原生 `reasoning_effort`（`none` / `low` / `medium` / `high`）。日常酒馆 RP 若追求更快首字响应可用 `none` 或 `low`；复杂剧情推演、长文结构规划与逻辑推理推荐 `high`。
- **中文轨角色卡与世界书提示**：本中文轨已大幅裁剪非中文语种专家，酒馆角色卡、世界书与系统提示请尽量使用简体中文，避免混入大段英文提示诱发跨语种思考导致掉点。

---

## 一键部署提示词（交给本地助手自动配置）

```text
请帮我在这台电脑上本地部署 Qwen4-35B-A3B-Pruned-Abliterated-ZH-Writing-RP 模型，按以下步骤执行：
1. 读取本仓库 README，核对硬件分工表与 Strata q4_lite 启动参数。
2. 检测本机操作系统、总内存与可用内存、显卡型号与显存、NVMe 固态剩余空间。
3. 按严格“0 专家落盘”原则选档：
   - 16G+8G：选 ZH-k160-Q3_K_M（11.64 GiB）+ 共享 PLE（10.73 GiB），262K + --kv k8v4 --kv-resident 20480 + DFlash2（或 --spec 2）
   - 24G+8G：选 ZH-k160-Q4_K_M（14.08 GiB）+ 共享 PLE（10.73 GiB），262K + --kv k8v4 --kv-resident 20480 + DFlash2
   - 32G+8G：选 ZH-k160-Q4_K_M（14.08 GiB）+ 共享 PLE（10.73 GiB），512K + --kv k8v4 --kv-resident 20480 + DFlash2（不要在 8G 卡开 1M）
   - 16G+ 显存：选 ZH-k160-Q4_K_M，262K/512K + DFlash2
4. 列出 HF-Mirror（国内免梯子首选，含全部权重）、Hugging Face、魔搭（仅共享 PLE 分片与热度表）链接及 SHA-256，征求我确认后再下载（支持我自行用 IDM/aria2 下载或你用 aria2c -x 16 多线程下载）。
5. 核对 SHA-256，执行 qwen4_split_gguf.py 与 iq_pack.py，配置 Strata 并跑一次中文写作冒烟测试，汇报预填充与解码速度、显存与内存占用以及接入 SillyTavern 的地址。
```

---

## 许可协议与上游归属

- **开源协议**：本仓库及全部派生权重统一遵循 **Apache License 2.0**（全文见 [LICENSE](LICENSE)，归属声明见 [NOTICE](NOTICE)）。
- **上游来源**：基于 `Qwen/Qwen4-35B-A3B` 与 `huihui-ai/Huihui-Qwen4-35B-A3B-abliterated` 派生；可选投机解码草稿器来自 `RadixArk/Qwen4-35B-A3B-Dflash2`（Apache-2.0）。
- **负责任使用**：使用者须遵守当地法律法规并对生成内容负责。
