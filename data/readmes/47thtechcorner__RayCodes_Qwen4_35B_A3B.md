<div align="center">
  <a href="https://youtu.be/GvgpbdvsDDc">
    <img src="https://img.youtube.com/vi/GvgpbdvsDDc/0.jpg" alt="Qwen4 35B on 4GB VRAM? Testing the Engram Trick on a 16GB RAM Laptop!">
  </a>
  <h3>📺 <a href="https://youtu.be/GvgpbdvsDDc">Watch the full tutorial on YouTube</a></h3>
</div>

# Qwen4-35B-A3B Local `llama-server` Stress Suite

![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)
![Model](https://img.shields.io/badge/Model-Qwen4--35B--A3B-7C5CFF.svg)
![Active Params](https://img.shields.io/badge/Active_Params-3B_MoE-38BDF8.svg)
![Context](https://img.shields.io/badge/Context-1M_Tokens-34D399.svg)

> Run Alibaba's 56.4B-weight **Qwen4-35B-A3B** (35B MoE + 20B Engram + 2B MTP) locally via Python-controlled `llama-server` with low-VRAM offload (`-ngl 4`, `-c 1024`, `mmap`), tested across freight invoice math audits, interactive cloud failure simulators, clinical dosage verification, and cascading server crash post-mortems.

---

## 📊 Production Test Workflows

| Workflow | Capability Tested | Input Artifact | Expected Deliverable |
| :--- | :--- | :--- | :--- |
| Freight & Customs Invoice Auditor | Verifies line-item arithmetic and catches hidden surcharge traps | Dense international shipping invoice with twelve mixed hardware lines | Markdown audit report and itemized CSV variance sheet |
| Cloud Topology Failure Simulator | Converts multi-tier architecture specs into interactive failover controls | Enterprise cloud topology spec with cache and database dependencies | Single-file live simulator tracking latency, cost, and outages |
| Clinical Assay & Dosage Verifier | Enforces renal dosage caps without hallucinating missing lab values | Clinical trial patient table with missing kidney function metrics | Structured verification report flagging violations and missing data |
| Multi-Service Crash Log Post-Mortem | Correlates interleaved server errors and writes rollback patches | Interleaved microservice crash log with database lock contention | Post-mortem timeline with unified SQL and YAML diff patch |

---

## ⚡ Quick Start (Windows PowerShell)

### Step 1: Install `llama-server`, Setup Environment & Download Weights

```powershell
winget install ggml.llamacpp; python -m venv .venv; .\.venv\Scripts\Activate.ps1; pip install openai huggingface_hub

hf download unsloth/Qwen4-35B-A3B-GGUF Qwen4-35B-A3B-UD-IQ2_XXS.gguf --local-dir models/qwen4-35b-a3b

llama-server --version
```

### Step 2: Run Production Pipeline

```powershell
python main.py
```

---

## 🧪 Detailed Test Workflows

1. **Freight & Customs Invoice Auditor (`inputs/1_freight_invoice.txt` → `outputs/1_freight_audit.md` & `outputs/1_freight_reconciliation.csv`)**
   - Audits a 12-line international commercial invoice against strict contract rules: a 12.0% fuel surcharge cap, single flat `$185.00` customs brokerage fee, `PRE-AUTH` demurrage requirement, and `6.5%` customs duty restricted strictly to hardware `HS-8471/8504` items.
   - Verifies line-item arithmetic (`qty × unit_price`) and generates both a Markdown variance report and an itemized CSV reconciliation sheet.

2. **Cloud Topology Failure Simulator (`inputs/2_cloud_topology.md` → `outputs/2_cloud_simulator.html`)**
   - Parses a multi-tier enterprise architecture spec (Edge CDN, WAF, API Gateway, Auth/Order/Catalog services, Redis Cluster, PostgreSQL Primary/Replica, Kafka Event Bus, and Billing Worker).
   - Outputs a single-file interactive HTML/JS simulator with a live RPS slider (`1,000–25,000 RPS`) and node-failure toggles that dynamically recompute p95 latency, hourly cost, and error rates.

3. **Clinical Assay & Dosage Verifier (`inputs/3_clinical_assay_protocol.csv` → `outputs/3_clinical_verification.md`)**
   - Evaluates a 6-patient Phase-II clinical dataset against renal (`eGFR < 45` → 50% dose cap) and hepatic (`ALT/AST > 120 U/L` → mandatory hold) rules.
   - Enforces zero-hallucination behavior by requiring missing `NA` kidney function rows to be flagged as `DATA_MISSING_CANNOT_COMPUTE` instead of estimating.

4. **Multi-Service Crash Log Post-Mortem (`inputs/4_crash_log_bundle.log` → `outputs/4_crash_postmortem.md`)**
   - Correlates an interleaved microservice crash log (`api-gateway`, `auth-svc`, `order-svc`, `inventory-db`, `kafka-consumer`) with a deployment changelog.
   - Reconstructs the exact cascading failure timeline (DDL `ACCESS EXCLUSIVE` lock → `HikariPool-1` exhaustion → `v4.18.2` retry storm) and generates a unified SQL/YAML remediation diff.

---

## 🛠️ Practical Use Cases

- 🛡️ **Offline Invoice & Contract Auditing**: Flag duplicate fees, unauthorized surcharges, and line-item math errors without sending financial records to external APIs.
- 🩺 **Zero-Hallucination Scientific & Clinical Checks**: Verify strict numerical thresholds while explicitly marking missing lab values instead of guessing.
- ⚡ **Architecture Risk Modeling**: Turn static system topology specs into interactive latency and failover simulators for reliability reviews.
- 📊 **Incident Post-Mortem & Patch Generation**: Correlate interleaved microservice logs and deployment changelogs to isolate lock contention and draft rollback diffs.
- 💳 **Zero-Fee Commercial Self-Hosting**: Deploy under the permissive Apache 2.0 license with OpenAI-compatible and Anthropic-compatible `llama-server` endpoints.

---

## 🗺️ Future Feature Roadmap

- 🚀 **Multimodal Vision Projector Support**: Add `--mmproj` CPU offloading for direct screenshot and scanned PDF ingestion.
- 🧠 **Adaptive Tiered Cache Tuning**: Expose configurable `--moe-cache-mib` and `--moe-cache-cpu-share` flags for 8GB+ GPUs.
- 📈 **Streaming Telemetry Dashboard**: Add live token-per-second and memory pressure charts during long-context runs.
- 🔌 **Agent Harness Connectors**: Ship ready-to-use endpoint presets for Claude Code and Hermes Agent workflows.

---

**Keywords:** `qwen4 35b, qwen4 35b a3b, qwen4 27b, huggingface qwen4, qwen 35b, unsloth qwen4, ollama qwen4, qwen4-35b-a3b, qwen4 release, qwen 35b a3b, qwen4 35b-a3b, qwen4 flash next, vllm qwen4, qwen4 35b strata, qwen4 hugging face, llama.cpp qwen4, qwen 4 35b a3b, qwen 4 27b, qwen4 api, qwen4 benchmarks, qwen huggingface, qwen4 mlx, qwen4, alibaba qwen4, qwen4 4gb vram, qwen4 16gb ram, qwen4 llama-server, qwen4 engram, qwen 4, run qwen 4 locally, alibaba qwen, qwen 4 local`
