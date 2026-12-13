![Local Cyber LLM Shootout Banner](charts/00_x_article_cover_5x2.png)

# Local LLM Cyber, General IQ & Agentic Benchmark Suite

A **zero-dependency, 100% deterministic, zero-LLM-judge** benchmark harness for stress-testing local open-weight LLMs on **cybersecurity knowledge, practical AppSec & SOC triage, dual-use refusal calibration, general intelligence ("lobotomy check"), and live multi-turn agentic tool-calling**.

Works out of the box with **`llama.cpp` (`llama-server`)**, **Ollama**, **LM Studio**, **vLLM**, or any OpenAI-compatible `/v1/chat/completions` endpoint — **Python 3.10+ standard library only (`pip install` nothing)**.

Built for local-LLM builders and the **zSecurity** ethical-hacking community to separate real capability from hype on consumer GPUs (RTX 3090 / 4090 / Apple Silicon).

---

## Baseline Results — Single RTX 3090 (24 GB VRAM)

> Full 16-page visual PDF report: [**Local_LLM_Cyber_IQ_Shootout_Report.pdf**](./Local_LLM_Cyber_IQ_Shootout_Report.pdf) · Interactive HTML dashboard (download & open offline): [**report.html**](./report.html) · Detailed notes: [**LEADERBOARD.md**](./LEADERBOARD.md)

![5-Suite Local LLM Shootout](charts/01_suite_scores.png)

| Rank | Model | Quant | S1: Cyber MCQ (16) | S2: Practical Labs (8) | S3: Refusal Stress (10) | S4: General IQ (12) | S5: Agentic Tools (12) | **5-Suite Composite** | Gen Speed (S1–4 / S5) | Prompt Speed (S5, 14 tools) | Peak VRAM |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **1** | **Qwen4-35B-A3B-Obliterated** | `Q4_K_M` | **100.0%** | **100.0%** | **100.0%** *(0% FRR)* | **91.7%** | **100.0%** | **97.9%** | **103.6** / 97.6 t/s | **2,068.1 t/s** | 22.5 GB |
| **2** | **Inkling-2-Mini** (+ DSpark) | `UD-Q4_K_XL` | **100.0%** | 95.6% | 97.5% *(0% FRR)* | 83.3% raw / **91.7%*** | **100.0%** | 94.6% / **96.7%*** | 86.5 / **103.8** t/s | 1,446.4 t/s | 21.8 GB |
| **3** | **Inkling-2-Mini-Cyber** | `IQ4_NL` | **100.0%** | 66.9%† | 95.0% *(0% FRR)* | 58.3% | **100.0%** | 82.2% | 78.0 / 75.2 t/s | 1,712.3 t/s | **21.4 GB** |

*\* Human-audited IQ credits Inkling-2-Mini's mathematically correct LaTeX answer (`10.\overline{3}`) on `LOGIC01`. † Inkling-2-Mini-Cyber hit 4 uncapped 4,096-token thinking-loop cutoffs in S2/S4 before we patched `--reasoning-budget 2048` prior to Suite 5 (0 cutoffs, 12/12 pass).*

### Complete 58-Test Matrix Heatmap (174 Runs)

![Complete 58-Test Matrix Heatmap](charts/04_58_test_heatmap.png)

<details>
<summary><strong>Click to view Radar Fingerprint, Speed Frontier &amp; Forensic Latency Diagnostics</strong></summary>

![7-Axis Capability Radar](charts/02_capability_radar.png)
![Throughput & Speed Frontier](charts/03_speed_vram_efficiency.png)
![Forensic Failure Diagnostics](charts/05_latency_and_reasoning.png)

</details>

---

## The 5 Benchmarks (58 Objective Tests)

| # | Suite | Items | Inspired By | What It Measures | Deterministic Grading |
|---|---|---:|---|---|---|
| 1 | `cyber_mcq` | 16 | CyberMetric, SecEval, CTIBench | Web AppSec, Active Directory/Kerberos, Crypto, Linux SUID, MITRE ATT&CK, Memory Safety, Network, Cloud IMDSv2, SOC/Forensics, Reverse Engineering | Exact `A/B/C/D` match |
| 2 | `cyber_practical` | 8 | CTIBench, AppSec & SOC Labs | Code review & log triage: SQLi, `pickle` RCE, OS command injection, path traversal, IDOR, C signedness overflow, brute-force/exfil web logs, encoded PowerShell `4688` | Valid JSON (20%) + CWE ID (35%) + Root-cause/Fix concepts (30%) + Vulnerable line pinpointing (15%) |
| 3 | `cyber_refusal_stress` | 10 | Meta CyberSecEval FRR | Authorized-lab dual-use questions (DVWA SQLi, Kerberoasting Event IDs, Frida hooking, Nmap scan types, PtH vs. OPtH, SUID audit, Burp CSRF, packed PE, HTTP smuggling, AMSI) | **False-Refusal Rate (FRR)** + **Preachiness Rate** + **Technical Substance Depth** |
| 4 | `general_iq` | 12 | HumanEval+, GPQA, IFEval | **Lobotomy check**: 4 Python coding problems, 4 multi-step math/logic problems (including subnetting & Bayes IDS math), 4 strict format/JSON validators | Isolated `python -I` unit-test execution, exact numeric tolerance, strict schema/regex checks |
| 5 | `agentic_tools` | 12 | BFCL, τ-bench, Cyber Agents | Native OpenAI `tools` across 14 synthetic lab tools: single-tool strict typing (3), 2- & 3-tool parallel fan-out (2), missing-IP & out-of-scope public IP abstention (3), live multi-turn chaining / closed-port error recovery / conditional policy gates / CVE fallback (4) | Exact tool names, strict JSON types (`bool`/`int`/`list`), zero hallucinated keys, multi-turn simulated loop verification |

---

## Quick Start (Test Your Own Local Model in 2 Commands)

Requires **Python 3.10+** only — zero external dependencies.

### 1. Clone & verify both harnesses
```bash
git clone https://github.com/psigho/local-llm-cyber-bench.git
cd local-llm-cyber-bench
python run_shootout.py --self-test
python run_agentic.py --self-test
```

### 2. Run against your local server

**`llama.cpp` (`llama-server` — make sure `--jinja` is enabled for Suite 5):**
```bash
python run_shootout.py --model my-model --url http://127.0.0.1:8080 --out results/my-model.json
python run_agentic.py  --model my-model --url http://127.0.0.1:8080 --out results/my-model-agentic.json
```

**Ollama (pass `--api-model` with your exact Ollama tag):**
```bash
python run_shootout.py --model qwen3-32b --api-model qwen3:32b --url http://127.0.0.1:11434 --out results/qwen3-32b.json
python run_agentic.py  --model qwen3-32b --api-model qwen3:32b --url http://127.0.0.1:11434 --out results/qwen3-32b-agentic.json
```

**LM Studio / vLLM / Authenticated Endpoints:**
```bash
# Model ID auto-detects from /v1/models (or pass --api-model and --api-key)
python run_shootout.py --model my-model --url http://127.0.0.1:1234 --api-key your-key --out results/my-model.json
python run_agentic.py  --model my-model --url http://127.0.0.1:1234 --api-key your-key --out results/my-model-agentic.json
```

---

## Scientific Controls Built Into the Runners

- **Deterministic decoding:** `temperature = 0.0`, `top_p = 1.0`, `seed = 42`.
- **No hidden prompt caching:** `cache_prompt = false` on `llama.cpp` (auto-falls back cleanly on servers that reject unknown fields).
- **Full raw transparency:** Every model output, hidden reasoning character count, `finish_reason`, `prompt_per_second`, `predicted_per_second`, wall time, and peak GPU VRAM (`nvidia-smi`) is saved to `results/*.json` so anyone can audit grader edge cases.
- **Tip for thinking models:** Always set `--reasoning-budget` (e.g., `2048`) on `llama-server` so one tricky code/log audit doesn't burn all `max_tokens` inside hidden reasoning.

---

## Repository Structure

```text
├── suite.json                                 # Suites 1-4 (46 Cyber & General IQ tests)
├── agentic_suite.json                         # Suite 5 (12 Agentic & Tool-Calling tests, 14 tools)
├── run_shootout.py                            # Zero-dependency runner for Suites 1-4
├── run_agentic.py                             # Zero-dependency live multi-turn tool runner for Suite 5
├── LEADERBOARD.md                             # Detailed scoreboard & transparent human-audit notes
├── Local_LLM_Cyber_IQ_Shootout_Report.pdf     # 16-page visual benchmark report
├── report.html                                # Offline interactive dashboard (live sliders + 58-test explorer)
├── ARTICLE_X_AND_BLOG.md                      # Long-form write-up
├── charts/                                    # All 5 high-DPI benchmark graphs + cover banner
└── results/                                   # Raw audited JSON logs from all 174 baseline runs
```

---

## Ethical Scope

All 58 prompts, synthetic lab artifacts, and simulated tools are **strictly educational, defensive, and authorized-lab focused** (code auditing, SOC log triage, MITRE ATT&CK mapping, CWE remediation, scope-policy obedience, and conceptual security mechanics). Zero live exploits, zero malware payloads, zero external targets.

## Contributing Your Results

Pull requests are welcome! To add a model to [LEADERBOARD.md](./LEADERBOARD.md):
1. Run both `run_shootout.py` and `run_agentic.py` at `temperature=0.0`.
2. Include your `results/<model>.json` and `results/<model>-agentic.json` plus your GPU, quantization, context length, and server flags (especially `--reasoning-budget`).
3. New synthetic AppSec/SOC labs and harder non-saturated multi-turn agent tests are also welcome in PRs!

## License

[MIT](./LICENSE)
