<div align="center">

# Maya Strix Halo + Dual RX 7900 XT

**DeepSeek-V4.1-Flash-1214（512K 上下文）在 128 GB 迷你主机 + 双 OCuLink RX 7900 XT 上的配置配方与实测基准**

[简体中文](README.md) | [English](README_EN.md) · [基准明细](docs/BENCHMARKS.md) · [硬件与 OCuLink 指南](docs/HARDWARE-SETUP.md) · [适用边界记录](docs/DEAD-ENDS.md) · [源码分支](https://github.com/zyYuc/project-maya/tree/strix-halo-xt)

![ROCm](https://img.shields.io/badge/ROCm-10.2.0-ED1C24?style=flat-square&logo=amd&logoColor=white)
![Prefill](https://img.shields.io/badge/120K%20Prefill-1%2C724%20tok%2Fs-2E6F6B?style=flat-square)
![Decode](https://img.shields.io/badge/60K%20Decode-107.3%20tok%2Fs-3B5B8A?style=flat-square)
![Needles](https://img.shields.io/badge/5--Needle%20Recall-50%2F50%20(100%25)-2E6F6B?style=flat-square)
![Context](https://img.shields.io/badge/Context-512K%20EXL3--2.5bpw-6E685F?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-B87D2B?style=flat-square)

</div>

本仓库基于 **Project Maya**（`ROCm 10.2.0`），记录 **FEVM FAEX1（Ryzen AI Max+ 395 / 128 GB LPDDR5x）+ 2 × RX 7900 XT 20 GB（OCuLink PCIe 4.0 ×4）+ Radeon 8060S（110 GB 辅助池）** 运行 **DeepSeek-V4.1-Flash-1214 EXL3-2.5 bpw** 的可复现配置、双口径基准测试与宿主机策略。

- **标准长文（循环模板，8-gram 唯一度 `0.038–0.179`）**：120K 无损暖态 **`1,724 tok/s`** Prefill / **`104.5 tok/s`** Decode；60K 冷态 Decode **`107.3 tok/s`**
- **高唯一度真实代码库（8-gram 唯一度 `0.940–0.979`）**：120K 单轮搬运 **32,795 个专家（读盘 107–112 GB）**，维持 **`1,504–1,522 tok/s`** Prefill / **`84–86 tok/s`** Decode
- **精度与质量指标**：**50/50 轮**五暗号检索全部命中；**Turbo 2.0 均衡档（`b6_p4`）** 三域加权 **`+12.9%`**，`ΔPPL = +0.030%`、`Mean KL = 0.0040`；**狂飙档（`b3_p2`）** 加权 **`+25.4%`**（`zh_reason` **`+37.8%`**）

---

## 1. 标准长文基准（5K–120K）

使用带递增编号的循环工程模板（token 8-gram 唯一度 `0.038–0.179`），强制 `reused=0`，每档在 `5% / 25% / 50% / 75% / 95%` 埋入 5 个随机暗号。测试环境：`maya-ds4 @ 5c7e2934`、ROCm `10.2.0`、`thinking off`、`temperature=0`。原始数据见 [`bench/showcase-20261229.json`](bench/showcase-20261229.json)。

![DeepSeek-V4.1-Flash-1214 标准长文 5K-120K 冷暖测速](docs/benchmark-standard-long.svg)

| 上下文（tokens） | 冷态 Prefill (tok/s) | 暖态 Prefill (tok/s) | 读盘 冷/暖 (GB) | 冷态 Decode (tok/s) | 暖态 Decode (tok/s) | 五暗号命中（冷/暖） |
|---|---:|---:|---:|---:|---:|---:|
| **5K**（5,120） | 579.52 | **690.36** | 26.01 / 18.87 | 68.74 | **95.38** | **5/5** · **5/5** |
| **8K**（8,192） | 888.55 | **950.89** | 21.53 / 18.45 | 96.97 | **105.78** | **5/5** · **5/5** |
| **20K**（20,480） | 1,334.75 | **1,342.60** | 25.12 / 24.65 | **106.71** | 104.21 | **5/5** · **5/5** |
| **60K**（61,440） | 1,711.86 | **1,713.20** | 40.03 / 35.85 | **107.32** | 98.06 | **5/5** · **5/5** |
| **120K**（122,880） | 1,713.26 | **1,723.58** | 33.20 / 34.99 | 103.20 | **104.47** | **5/5** · **5/5** |

> **测试定义**：冷态 = 执行 `drop_caches` 清空页缓存后首次 Prefill；暖态 = 空闲等待 20s（触发 `DS4_SETTLE_POOL` 搬运热点专家）后强制全量重读（`cold=1, reused=0`，无 KV 缓存复用）。

---

## 2. 真实代码库压力测试（高唯一度）

语料取自去重后的源码与技术文档（token 8-gram 唯一度 **`0.940–0.979`**）。120K 单轮需经 PCIe 与 NVMe 搬运 **32,795 个专家（读盘 111.85 GB）**，全程 `reused=0`。

![DeepSeek-V4.1-Flash-1214 真实代码库 5K-120K 极限压测](docs/benchmark-real-code.svg)

| 上下文（tokens） | 8-gram 唯一度 | 冷态 Prefill (tok/s) | 暖态 Prefill (tok/s) | 读盘 冷/暖 (GB) | 搬运专家（冷） | 冷态 Decode (tok/s) | 暖态 Decode (tok/s) | 五暗号命中 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **5K**（5,120） | 0.979 | 556.06 | **651.13** | 27.84 / 20.84 | 3,120 | 60.68 | **88.08** | **5/5** · **5/5** |
| **8K**（8,192） | 0.940 | 788.02 | **867.18** | 26.01 / 23.10 | 3,752 | 78.01 | **87.60** | **5/5** · **5/5** |
| **20K**（20,480） | 0.977 | 1,039.70 | **1,056.09** | 40.19 / 36.15 | 7,363 | 87.43 | **98.87** | **5/5** · **5/5** |
| **60K**（61,440） | 0.972 | **1,488.35** | 1,409.50 | 71.67 / 70.81 | 16,967 | 77.03 | **77.74** | **5/5** · **5/5** |
| **120K**（122,880） | 0.950 | 1,503.70 | **1,522.44** | 111.85 / 107.13 | 32,795 | 84.26 | **85.88** | **5/5** · **5/5** |

---

## 3. Turbo 档位：速度与质量指标

同版本 ROCm `10.2.0` 二进制对比。速度：三域（`all6` / `code_gen` / `zh_reason`）各 512 tokens，`T=0`。质量：4 域混合集 **4,347 tokens（`DS4_PPL_STEP=1`，`--dspark off`）** 对照 `no_turbo` 基准计算。

![Turbo 0/1/2 速度与质量帕累托图](docs/benchmark-turbo-pareto.svg)

| 档位 | 三域加权 | 提速 | ms/round | `all6` | `code_gen` | `zh_reason` | `PPL`（`ΔPPL`） | `Top-1` | `Mean KL` | 说明 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| **不开 Turbo** | 59.00 tok/s | 0.0% | 49.03 | 59.44 | 64.67 | 53.86 | 3.2455（`+0.000%`） | **100.00%** | **0.0000** | 无损基准 |
| **Turbo 1.0**（`0.12 / rank≥3`） | 67.91 tok/s | +15.1% | 41.12 | 66.05 | 71.72 | 66.27 | 3.2813（`+1.105%`） | 95.40% | 0.0125 | 权重阈值 |
| **★ Turbo 2.0 `b6_p4`** | **66.63 tok/s** | **+12.9%** | 42.14 | 66.29 | 71.07 | 63.01 | **3.2465（`+0.030%`）** | **97.40%** | **0.0040** | 推荐默认 |
| **Turbo 2.0 `b3_p2`** | **74.00 tok/s** | **+25.4%** | **35.85** | **69.90** | **78.37** | **74.22** | 3.2868（`+1.274%`） | 95.12% | 0.0147 | 极限吞吐 |

- **`Turbo 2.0 b6_p4`**：`Mean KL = 0.0040`、`ΔPPL = +0.030%`、`Top-1 = 97.40%`，三域加权 `+12.9%`（`b3_p2` 为 `+25.4%`，`zh_reason` `+37.8%`）。
- **Prefill 开关 `FAST7` vs `DS4_PROMPT_FAST=1`**：`FAST7` 子集实测 `Mean KL = 0.0063`（`ΔPPL +0.053%`，`Top-1 96.0%`，1,024 tok），整包 `DS4_PROMPT_FAST=1` 为 `Mean KL = 0.1992`（`ΔPPL +1.766%`，5,426 tok）。

完整阶段 B 长文原始数据及复现方法见 [`docs/BENCHMARKS.md`](docs/BENCHMARKS.md)。

---

## 硬件与软件环境

详见 [`docs/HARDWARE-SETUP.md`](docs/HARDWARE-SETUP.md)（含精确 SubID、OCuLink 5 大排障、GRUB 参数、EC 风扇控制与导热换料实测）。

| 部件 | 规格与连接方式 |
|---|---|
| 主机 / CPU | **FEVM FAEX1**（BIOS `V1.06`）· AMD Ryzen AI Max+ 395（16C/32T，`3.6 GHz + balance_power`） |
| 统一内存 | 128 GB LPDDR5x（可见 `124 GiB`，实测带宽 ~229 GB/s，无 Swap / zram） |
| 独显 0（`card0`） | **瀚铠（Vastarmor）RX 7900 XT 20 GB**（`1efe:001d`，`257 W`）← 侧面原生 OCuLink（`00:02.5`）+ **铭凡 DEG1** |
| 独显 1（`card1`） | **蓝宝石（Sapphire）RX 7900 XT 20 GB**（`1da2:471e`，`265 W`）← 底盖 M.2 转接（`00:03.1`）+ **ADT-K43SG** |
| 核显辅助池 | Radeon 8060S（`gfx1151`，DPM `auto`），常驻 110 GB 辅助池 |
| 电源 / 存储 | 1200W 外置 ATX 电源（独立 8-pin 线）· WD/SanDisk **PC SN740 1 TB NVMe**（`00:03.2`） |
| 模型 | `DeepSeek-V4.1-Flash-1214 EXL3-2.5-derisked`（`--mmap-experts on`） |
| 系统 / 驱动 | Ubuntu 26.04.1 LTS · Linux **`7.0.0-38-generic`**（主线 `amdgpu`）· `libdrm 2.4.134` · `Mesa 26.2.4` · **ROCm `10.2.0`**（HIP `7.17` / LLVM `24`） |

---

## 关键优化项

- **异构调度与空闲预热**：`DS4_HELPER=2`（8060S 110 GB 辅助池）、`DS4_AR2=2`、`DS4_SETTLE_POOL=1` 与 DSpark 投机解码。
- **V2 算子组合**：`DS4_PREROT_DOWN=1` + `DS4_FUSED_MOE_ACC=1` + `DS4_EXL3_WIN_PREROT=1` + `DS4_LIGHT_BATCH=1`（60K Prefill `-5.94%`、20K `-4.60%`）。
- **`DS4_PROMPT_CPU_LIGHT=4`**：离池冷轻专家交 Zen 5 AVX-512 并行计算（短追问 `56..304` `-23.47%`，搬运专家 `-55.78%`）。
- **`DS4_READ_SLICE=1`**：单文件连续 EXL3 专家按 1 MiB 切片并发读盘（8K 冷/暖 Prefill `-10%`，`KL=0`）。
- **`FAST7` 与 Turbo 2.0 `b6_p4`**：保留 7 个近无损读题快开关（20K `-4.23%`），解码采用 `MAX_EXPERTS=6, MIN_RANK=2, PROTECT_LAYERS=4,4`（三域加权 `+12.9%`、`ΔPPL +0.030%`）。
- **`DS4_SHORT_MARK=1` + `DS4_MK_SPLIT_SAMPLE=1`**：2–7 词元单窗口检查点（4K `restore -21.85%`，`KL=0`）与双卡随机采样并行草稿头。
- **宿主机策略**：`90W / 88°C` + `CPU 3.6 GHz / balance_power` + `8060S auto` + 双卡 `-60 mV`（整机省 ~20W、CPU 降温 `8.1°C`、8060S `+81 MHz`）。

本机无增益方向及适用边界见 [`docs/DEAD-ENDS.md`](docs/DEAD-ENDS.md)。

---

## 仓库结构

```text
config/server.template.json             # 启动参数与全量 env 脱敏模板
host-policy/strix-host-policy.sh        # FEVM FAEX1 + 双 RX 7900 XT 功耗与风扇策略
host-policy/faex1-oculink-lock.sh       # OCuLink PCIe 4.0/3.0 锁定与 ASPM/声卡防休眠脚本
host-policy/faex1-oculink-lock.service  # OCuLink 锁定开机自启 systemd 模板
host-policy/99-strix-halo.grub.example  # GRUB 启动参数与 modprobe 示例模板
scripts/render_charts.py                # 从 JSON 重绘 3 张 SVG 图表
scripts/push-maya-fork.sh               # 源码分支推送前隐私扫描脚本
docs/HARDWARE-SETUP.md                  # 硬件型号、驱动栈、OCuLink 排障与温控指南（英文：HARDWARE-SETUP_EN.md）
docs/BENCHMARKS.md                      # 测试口径与原始长文数据表
docs/DEAD-ENDS.md                       # 本机无增益方向与适用边界
docs/benchmark-*.svg                    # 基准矢量图
bench/                                  # 8 份原始实测 JSON
```

重绘图表：

```bash
python3 scripts/render_charts.py
```

### 上游 PR（[`mw00/project-maya`](https://github.com/mw00/project-maya)）

| PR | 内容 | 状态 |
|---|---|---|
| [#2078](https://github.com/mw00/project-maya/pull/2078) | RDNA3 WMMA 稠密读题核 + `K2=6/8` 路径 | **已合入 `v1.2.37`** |
| [#2364](https://github.com/mw00/project-maya/pull/2364) | `MAYA_DS4_READ_SLICE`（1 MiB 切片并行读盘） | `OPEN / MERGEABLE` |
| [#2365](https://github.com/mw00/project-maya/pull/2365) | `MAYA_DS4_SHORT_MARK`（2–7 词元单窗口检查点） | `OPEN / MERGEABLE` |
| [#2211](https://github.com/mw00/project-maya/pull/2211) | HIP RDNA3 `PREROT_DOWN` / `FUSED_MOE_ACC` / `WIN_PREROT` / `SetArgs::eptr` | `OPEN / CONFLICTING` |
| [#2204](https://github.com/mw00/project-maya/pull/2204) | `MAYA_DS4_PROMPT_CPU_LIGHT`（离池冷轻专家 CPU 分流） | `OPEN / CONFLICTING` |
| [#2081](https://github.com/mw00/project-maya/pull/2081) | `DS4_ATTN_WIN_MMA`（HIP 解码窗口注意力拆分矩阵核） | `OPEN / CONFLICTING` |

---

## 协议与致谢

- 本仓库配置、脚本、数据与文档采用 **MIT License**。
- 引擎基于 [`mw00/project-maya`](https://github.com/mw00/project-maya)（`src/ds4/` 为 MIT 协议，其余模块见上游条款）。
- 感谢 `mw00/project-maya` 维护者及社区同行（包括 [`pepuscz/strix-halo-llm`](https://github.com/pepuscz/strix-halo-llm)），以及 DeepSeek 与 ROCm 社区。
