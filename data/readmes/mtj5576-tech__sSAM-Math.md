<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ssam_logo_dark.png"/>
    <source media="(prefers-color-scheme: light)" srcset="assets/ssam_logo.png"/>
    <img src="assets/ssam_logo.png" alt="sSAM True O(1) Ring KV Cache Logo" width="152"/>
  </picture>
</p>

<h1 align="center">sSAM-Math</h1>

<p align="center">
  <strong>True O(1) Ring KV Cache · Bounded-NLL Exact Recall · Zero-VRAM Speculative Decoding</strong><br/>
  Mathematical Foundation &amp; External Evaluation Reports (English &amp; 简体中文)
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Peak_VRAM-True_O(1)-38bdf8.svg" alt="True O(1) Peak VRAM"/>
  <img src="https://img.shields.io/badge/16K_NVIDIA_RULER-88.41%25_(41.28x_KV)-10b981.svg" alt="16K NVIDIA RULER 88.41%"/>
  <img src="https://img.shields.io/badge/1x_A100_80GB-4M_Tokens_@_97.97_MiB-6366f1.svg" alt="4M Context on Single A100"/>
  <img src="https://img.shields.io/badge/License-Non--Commercial-f59e0b.svg" alt="License: Non-Commercial"/>
  <img src="https://img.shields.io/badge/Exclusion-No_Claude_%2F_MITNC--1.1-dc2626.svg" alt="Exclusion: No Claude / MITNC-1.1"/>
  <img src="https://img.shields.io/badge/Open--Source_Community-Welcome-brightgreen.svg" alt="Open-Source Community Welcome"/>
</p>

<p align="center">
  <a href="#english">English</a> · <a href="#简体中文">简体中文</a> · <a href="reports/sSAM_v0.4.2_Official_RULER_External_Report_EN.pdf">RULER Report PDF</a> · <a href="https://github.com/mtj5576-tech/ssam-inference">Public Telemetry &amp; Verification Repo</a>
</p>

### Headline Benchmarks at a Glance

| Evaluation Regime | Native Full-KV | Best Equal-Budget SOTA | **sSAM** | Key Takeaway |
| :--- | :---: | :---: | :---: | :--- |
| **Official NVIDIA/RULER 16K** (13 tasks, 388 KV slots, L4 7B) | 88.92% (876.3 MiB) | 32.51% SnapKV / 28.33% PyramidKV | **88.41% (21.23 MiB, 41.28x)** | **-0.51 pp vs Full-KV**, **+55.9 to +77.3 pp** over 6 SOTA baselines, **true O(1) peak VRAM** |
| **1x A100 80GB Dense 72B-Int8** (71.83 GiB weights, up to 2M) | CUDA OOM @ 32K | Post-prefill OOM | **166.56 MiB KV @ 2M (3,934.6x)** | **+0.77 MiB** peak growth (2K–2M), **12.72x** zero-VRAM speculative speedup |
| **1x A100 80GB MoE 30B-A3B BF16** (56.93 GiB weights, up to 4M) | CUDA OOM @ 256K | Post-prefill OOM | **97.97 MiB KV @ 4M (4,013.6x)** | Linear **3,930 tok/s** prefill to 4M, **9.33x** MoE speculative speedup |
| **Consumer RTX 3060 6GB** (7B-4bit, up to 32K) | Thrashing @ 12K (0.21 tok/s) | OOM / Collapse | **13.09 tok/s @ 12K (62.3x)** | Flat **4,464 MiB** peak VRAM, steady **13.4–13.9 tok/s** at 32K |

<p align="center">
  <img src="reports/figures_v042/fig1_ruler_v042_3panel.png" alt="Official NVIDIA/RULER 13-Task Benchmark: sSAM v0.4.2 vs Full-KV and 6 SOTA KV Baselines" width="100%"/>
</p>

---

<a id="english"></a>

## English

### Overview

**sSAM** (**Symbolic Suffix-Automaton Memory**) caps long-context KV cache memory at a constant size, restores exact literal recall after eviction, and accelerates decoding with zero extra GPU memory using a single CPU suffix automaton.

This public repository publishes **two core assets** to share the theoretical groundwork and verified empirical benchmarks with the open-source AI systems community:

1. **External Evaluation Reports** (`reports/`): Sanitized cross-hardware and official NVIDIA/RULER 13-task benchmark reports in English and Simplified Chinese.
2. **Bilingual Mathematical Foundation** (`math_foundation/en/` and `math_foundation/zh/`): The complete 5-part mathematical formulation of sSAM presented as high-resolution visual formula cards.

> **Open-Source Community Notice**: **Any non-Excluded open-source contributor, independent developer, researcher, student, or academic group is explicitly welcome and permitted to study, reproduce, implement, and build upon this mathematical foundation for non-commercial open-source and research work** under our composite **MIT Non-Commercial + No Claude / No Capture License (MITNC-1.0 / MITNC-1.1 exclusion)** (see [LICENSE](LICENSE)).

### 1. Mathematical Foundation (English)

sSAM unites permutation-invariant constant-size ring truncation with true positional phase, a linear-size recency-first suffix automaton for single-hop lookup, dual-channel entropy and branch-uniqueness gating, closed-form probability interpolation with a strict single-step cross-entropy bound, and lossless residual-renormalized speculative sampling in one framework.

![01 GPU Physical Split](math_foundation/en/01_gpu_physical_split_ring_sink_rope.png)
![02 CPU State-Graph Construction and Single-Hop Lookup](math_foundation/en/02_cpu_sam_graph_single_hop_lookup.png)
![03 Output Merge Step 1: Safety Guards and Hybrid Dual-Channel Gating](math_foundation/en/03_dual_gate_safety_guards.png)
![04 Output Merge Step 2: Exact Bounded-NLL Probability Interpolation](math_foundation/en/04_bounded_nll_prob_interpolation.png)
![05 Zero-VRAM Speculative Drafting and Lossless Sampling](math_foundation/en/05_zero_vram_speculative_sampling.png)

### 2. External Evaluation Reports & Verification

- **English (v0.4.2 Official NVIDIA/RULER 13-Task + Cross-Hardware)**: [Markdown](reports/sSAM_v0.4.2_Official_RULER_External_Report_EN.md) | [PDF](reports/sSAM_v0.4.2_Official_RULER_External_Report_EN.pdf)
- **Simplified Chinese (Cross-Hardware Black-Box Evaluation Edition)**: [Markdown](reports/sSAM_External_Evaluation_Report_ZH.md)
- **Raw JSON Logs & Public Verification Harness**: [ssam-inference](https://github.com/mtj5576-tech/ssam-inference)

### Repository Layout

```text
sSAM-Math/
├── README.md                                                     # Bilingual documentation (EN / ZH)
├── LICENSE                                                       # Composite MIT Non-Commercial + No Claude / No Capture License (MITNC-1.1)
├── assets/                                                       # sSAM Ring-KV O(1) logo (SVG/PNG) & Social Preview banner
├── reports/
│   ├── sSAM_v0.4.2_Official_RULER_External_Report_EN.md          # Official NVIDIA/RULER 13-task & cross-hardware report (EN)
│   ├── sSAM_v0.4.2_Official_RULER_External_Report_EN.pdf         # Printable PDF edition (EN)
│   ├── sSAM_External_Evaluation_Report_ZH.md                     # Cross-hardware evaluation report (ZH)
│   ├── figures/                                                  # Cross-hardware scaling & roofline figures
│   └── figures_v042/                                             # Official NVIDIA/RULER 13-task figures
└── math_foundation/
    ├── en/                                                       # English mathematical foundation cards (01–05)
    └── zh/                                                       # Simplified Chinese mathematical foundation cards (01–05)
```

### License & Citation (MIT Non-Commercial + No Claude / No Capture)

This repository is released under a composite **MIT Non-Commercial + No Claude / No Capture License** (`LicenseRef-MIT-NonCommercial-MITNC-1.1`, see [LICENSE](LICENSE)), combining non-commercial protection with the community [MITNC-1.0 / MITNC-1.1](https://github.com/the-shop/mitnc) exclusion and text-and-data-mining reservation terms (EU Directive 2019/790 Art. 4(3)):

- **Permitted (Non-Commercial Open-Source & Research)**: Any non-Excluded open-source contributor, independent developer, researcher, or academic institution may freely use, reproduce, implement, and extend these materials for non-commercial open-source projects, research, benchmarking, and education with attribution.
- **Restricted (Non-Commercial)**: Commercial production, paid hosted services, or proprietary enterprise deployments require prior written commercial authorization from the copyright holders.
- **Excluded Parties (No Claude / No Capture & TDM Opt-Out)**: All rights — including scraping, ingestion, training, evaluation, and distillation — are strictly reserved against Anthropic, PBC and its automated crawlers/models (per MITNC-1.0), as well as any AI lab that trains general-purpose models on public works while imposing asymmetric research restrictions or asymmetric VIP gating (per MITNC-1.1), unless and until publicly cured under Section 3(e). Independent non-Excluded users remain free to use third-party AI tools for ephemeral session inference without granting retention or training rights.

```bibtex
@misc{ssam2026math,
  title  = {sSAM: Symbolic Suffix-Automaton Memory — Mathematical Foundation and External Evaluation Reports},
  author = {sSAM Contributors},
  year   = {2026},
  url    = {https://github.com/mtj5576-tech/sSAM-Math}
}
```

---

<a id="简体中文"></a>

## 简体中文

### 项目简介

**sSAM**（**Symbolic Suffix-Automaton Memory，符号后缀自动机记忆**）通过单个 CPU 侧在线后缀自动机，将长上下文 KV 缓存显存封顶为真 O(1) 常数规模，在物理驱逐后恢复精确字面召回，并以零额外 GPU 显存开销加速自回归解码。

本公开仓库聚焦服务开源与科研社区，**仅收录两项核心资产**：

1. **中英双语数学底座**（`math_foundation/zh/` 与 `math_foundation/en/`）：以高清公式卡片图片形式完整公开 sSAM 的五部分核心数学定义与边界定理。
2. **对外技术评估报告**（`reports/`）：中英双语脱敏对外实测报告，涵盖官方 NVIDIA/RULER 13 项基准与跨硬件单卡极限评测。

> **开源社区使用声明**：**本项目明确允许并欢迎任何非排除方的开源工作者、独立开发者、高校及科研人员，在遵循本仓库复合协议（MIT 非商业协议 + 社区 No Claude / MITNC-1.1 排除条款）的前提下，自由学习、复现、实现并基于本数学底座开展非商业开源与学术研究工作**（完整条款见 [LICENSE](LICENSE)）。

### 一、数学底座（中文版）

sSAM 的数学底座将保持真实位置相位的置换不变常数环形截断、严格线性规模的近因优先后缀自动机单跳索引、基于香农熵与分支唯一性的双通道门控、单步交叉熵严格封顶的闭式概率插值以及残差重归一化无损投机采样统一于同一套计算框架。

![01 GPU 端物理分流](math_foundation/zh/01_gpu_physical_split_ring_sink_rope.png)
![02 CPU 端状态图构建与单跳查表](math_foundation/zh/02_cpu_sam_graph_single_hop_lookup.png)
![03 末端合流第一步：安全守卫与双通道混合门控](math_foundation/zh/03_dual_gate_safety_guards.jpg)
![04 末端合流第二步：有界 NLL 精确概率插值](math_foundation/zh/04_bounded_nll_prob_interpolation.png)
![05 零显存投机草稿与无损采样公式](math_foundation/zh/05_zero_vram_speculative_sampling.png)

### 二、对外评估报告与核验入口

- **中文对外实测评估报告**：[sSAM_External_Evaluation_Report_ZH.md](reports/sSAM_External_Evaluation_Report_ZH.md)
- **英文官方 NVIDIA/RULER 13 项基准与跨硬件报告（v0.4.2）**：[Markdown 版](reports/sSAM_v0.4.2_Official_RULER_External_Report_EN.md) | [PDF 版](reports/sSAM_v0.4.2_Official_RULER_External_Report_EN.pdf)
- **原始机读 JSON 日志与公开核验仓**：[ssam-inference](https://github.com/mtj5576-tech/ssam-inference)

### 协议与授权说明（MIT 非商业 + No Claude / MITNC-1.1 复合协议）

本仓库采用复合源码可用协议 **MIT Non-Commercial + No Claude / No Capture License**（标识符 `LicenseRef-MIT-NonCommercial-MITNC-1.1`，完整条款见 [LICENSE](LICENSE)），同时生效非商业限制与社区 [MITNC-1.0 / MITNC-1.1](https://github.com/the-shop/mitnc) 排除及文本数据挖掘权利保留条款（含欧盟指令 2019/790 第 4 条第 3 款）：

- **允许范围（非商业开源与科研）**：明确允许任何非排除方的开源工作者、科研人员、教师、学生及开源社区在保留署名、完整协议与权利声明的前提下，免费用于非商业开源项目、算法复现、基准评测与学术研究。
- **商业限制（Non-Commercial）**：未经版权方事先书面授权，不得直接用于商业闭源产品、付费推理云服务或营利性企业生产部署。
- **排他与防抓捕条款（No Claude / MITNC-1.1 + TDM 权利保留）**：明确排除 Anthropic, PBC 及其关联方、爬虫与模型（对应 MITNC-1.0），并按行为排除任何抓取公开作品训练通用大模型却对公众实施不对称科研限制或 VIP 门控的机构（对应 MITNC-1.1），全面保留抓取、收录、训练、微调、蒸馏与评测等一切权利（满足 30 天公开可验证整改后方可恢复非商业权限）。普通非排除用户仍可在个人非商业工作流中将其粘贴至第三方 AI 工具进行临时会话推理，但该服务不因此获得任何留存或训练授权。
