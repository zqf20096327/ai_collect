# LLMcalc — LLM Infrastructure Calculator

> A precision-first, fully client-side tool for estimating GPU memory, throughput, latency, and cloud costs for any LLM workload.

Built for ML engineers, infrastructure architects, and developers who need accurate hardware estimates — not ballpark guesses.

---

## What it does

LLMcalc answers the questions you actually have before deploying or training a large language model:

- **How much VRAM does this model need?** — broken down by weights, KV cache, activations, gradients, and optimizer states
- **Which GPU can run it?** — ranked by tier (Budget / Balanced / Performance) with utilization bars
- **What will it cost on cloud?** — sortable table across AWS, Azure, GCP, Lambda, RunPod, CoreWeave and Nebius (Vast marketplace snapshots are historical)
- **How fast will it run?** — tokens/sec estimate using the roofline model, with prefill/decode breakdown
- **What's the cheapest option per million tokens?** — cost efficiency metric computed automatically
- **How many concurrent users can it serve?** — capacity planning with SLO-aware TTFT and TPOT targets
- **What's the on-prem vs cloud TCO?** — full total cost of ownership with breakeven analysis
- **How do I set up the software stack?** — OS, driver, CUDA, PyTorch, container, and monitoring recommendations

The calculator runs in the browser without a backend or account. The web app includes Google Analytics with consent-mode settings.
<img width="2936" height="1668" alt="image" src="https://github.com/user-attachments/assets/072b10f6-7a8d-4537-ab32-3a06078e0a0a" />

---

## Features

### Workload Modes

| Mode | What it calculates |
|---|---|
| **Inference** | Weights + KV cache + overhead, throughput, cost per token |
| **Train** | Pre-training, full fine-tuning, LoRA, QLoRA and alignment methods. Includes weights, activations, gradients and optimizer state. |
| **Reverse** | Given a GPU, which models fit? |

### Calculation Engine

The calculation engine is TypeScript. Vitest covers the formulas, store, share links and data pipeline with unit and property-based tests.

| Component | Formula |
|---|---|
| Weight memory | `num_params × bytes_per_param / 1e9` |
| KV cache | `2 × layers × batch × seq_len × kv_heads × head_dim × bytes / 1e9` |
| Activation memory | `layers × seq × batch × hidden × (34 + 5×seq×heads/hidden) × 2` |
| Optimizer (Adam) | `14 × num_params` bytes |
| Throughput | `bandwidth_GBs / active_weights_GB × efficiency_factor` |
| Cost / 1M tokens | `(hourly_cost / (tok_per_sec × 3600)) × 1_000_000` |

The KV formula above is for conventional attention. Where the checkpoint supplies the fields, LLMcalc accounts for MLA latent dimensions, sliding-window layers, hybrid attention/recurrent layers and fixed-size state. For inference, it reserves the larger of the configured batch at full context or the concurrent requests at average prompt + output length (capped at context). It does not count the same requests twice.

The framework sets the bandwidth-efficiency assumption. Multi-GPU estimates include a communication discount; they are not measured benchmarks. MoE weight memory uses total parameters, while decode uses active parameters when known. The overhead multiplier adds an explicit safety margin. LoRA rank and target projections affect adapter memory; alpha changes adapter scaling, not memory. Token lengths refer to the selected model’s own tokenizer.

### Precision Options

| Format | Bytes/param |
|---|---|
| FP32 | 4.0 |
| FP16 / BF16 | 2.0 |
| INT8 / FP8 | 1.0 |
| INT4 | 0.5 |
| GGUF Q4\_K\_M | 0.606 |
| GGUF Q5\_K\_M | 0.711 |
| GGUF Q8\_0 | 1.0625 |

KV cache precision is set independently from weight precision.

### Model Database

The December 23, 2026 snapshot has **613 model entries across 78 families**, including legacy names retained for existing share links. Examples include Gemma 4 (local/global attention), Nemotron 3 and Jamba (hybrid recurrent/attention), Qwen3.5 (linear/full attention), and Qwen2.5-VL (vision). These are estimates for the modeled decoder, not a guarantee that a serving runtime supports the checkpoint. The catalog date for Hub-sourced entries is the repository creation date, not necessarily the public release date.

### GPU Database

150 accelerator and system entries across 12 vendors:

| Vendor | Coverage |
|---|---|
| NVIDIA | Consumer (RTX 20/30/40/50 series), Workstation (RTX Ada, RTX Pro), Datacenter (A100, H100, H200, Blackwell, Rubin) |
| AMD | RDNA consumer (RX 7900 XTX), Instinct datacenter (MI300X, MI350X, MI355X, MI455X) |
| Apple Silicon | M1 through M4 variants (all chip tiers) |
| Intel | Arc consumer, Gaudi datacenter |
| Google | TPU v4, v5e, v5p |
| AWS | Trainium through Trainium3, Inferentia |
| Cerebras | WSE-2, WSE-3 (wafer-scale) |
| Groq | LPU |
| SambaNova | RDU |
| Tenstorrent | Grayskull, Wormhole |
| Qualcomm | Cloud AI 100 |
| Huawei | Ascend |

### Cloud Database

**74 cloud configurations across 8 providers**: AWS, Azure, Google Cloud, Lambda, RunPod, CoreWeave, Nebius and Vast. At this snapshot, **52** have a listed hourly rate, **19** have no comparable public on-demand rate, and **3** are historical. Only listed offers enter cost rankings. Each offer has a source and date, with a reference region when applicable. Per-GPU offers are multiplied by the GPU count once. Serverless per-token prices and reserved-capacity quotes are not on-demand VM-hour prices.

The currency picker converts displayed prices using bundled exchange rates. Prices are stored in USD; editable costs labeled USD stay in USD. Check the provider before buying: spot, region, availability and billing terms can change.

### Advanced Panels

| Panel | What it provides |
|---|---|
| **KV Cache Config** | Precision picker, cache size curve chart, per-layer breakdown |
| **Concurrent Users** | Capacity planning with TTFT/TPOT SLO targets, log-scale slider up to 10K users |
| **Speculative Decoding** | Draft model, Medusa, EAGLE-2, EAGLE-3, Lookahead, Prompt Lookup — with speedup estimates and VRAM overhead |
| **Parallelism** | Tensor, pipeline, ZeRO-3, MoE parallelism strategies with topology diagram |
| **Cluster** | Multi-node sizing, interconnect (NVLink / InfiniBand / PCIe), cluster topology visualization |
| **Failover** | Replica redundancy and failover cost modeling |
| **TCO** | On-prem vs cloud total cost of ownership with breakeven analysis (capex, PUE, electricity, colo, staff) |
| **Storage** | Checkpoint size, disk IOPS requirements |
| **Network** | Bandwidth requirements for distributed training |
| **Power** | TDP-based power draw and energy cost estimates |
| **Tokenizer** | Vocab size, embedding VRAM, fertility rate per model |
| **Multimodal** | Vision encoder VRAM overhead for VLMs |
| **Dataset Estimator** | Training dataset size and token count estimation |
| **Format Recommendation** | Quantization format advisor based on VRAM budget |
| **Warmup** | Model load and warmup time estimates |
| **Request Cost** | Per-request cost breakdown by prompt/output token ratio |
| **Prefill/Decode Breakdown** | Separate prefill and decode throughput and latency |
| **Latency Curve** | Throughput vs latency tradeoff chart |
| **Batch Processing** | Offline batch throughput and cost modeling |
| **Auto-scale** | Replica auto-scaling thresholds and cost |

### Compare Mode

Add up to 3 configurations side-by-side. Numeric deltas are shown relative to the anchor config — green for improvement, red for regression — across VRAM, throughput, cloud cost, and cost per million tokens.

### Reverse Mode

Flip the calculator: pick a GPU (or enter custom VRAM), set a context length and workload mode, and see every model in the database ranked by fit status. Overflow models show the minimum precision required to fit.

### Shareable URLs

Share links include the selected model and GPU, precisions, workload, GPU count and strategy, framework, margin, request settings and training options. Display currency is a local preference. Share a link and the recipient sees exactly the same configuration.

### Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `⌘K` | Open model search |
| `⌘\` | Toggle dark / light mode |
| `⌘↵` | Copy share URL |
| `?` | Show all shortcuts |
| `i` `f` `t` `r` | Switch mode (Inference / Fine-tune / Train / Reverse) |
| `c` | Add current config to compare |
| `g` → `m` | Go to Models catalog |
| `g` → `h` | Go to Hardware catalog |
| `Esc` | Close dialog or drawer |

---

## Pages

| Route | Description |
|---|---|
| `/` | Main calculator |
| `/compare` | Side-by-side configuration comparison |
| `/reverse` | GPU → model fit grid |
| `/models` | Sortable, filterable model catalog |
| `/hardware` | Sortable, filterable GPU catalog |
| `/guides` | Methodology docs, quantization guide, glossary |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | React 18 + Vite 5 + TypeScript |
| Styling | Tailwind CSS 3 + CSS custom properties |
| State | Zustand + validated URL query serializer |
| Routing | React Router v7 |
| Search | Fuse.js (fuzzy model search) |
| Formulas | KaTeX (rendered math) |
| Charts | Recharts |
| Tables | React tables with client-side sorting and filtering |
| Icons | Lucide React |
| Testing | Vitest + fast-check (property-based tests) |
| Container | Docker (node:20-alpine → nginx:1.27-alpine) |

---

## Getting Started

### Prerequisites

- Node.js 20+
- npm 10+

### Local Development

```bash
git clone https://github.com/kkpkishan/llm-infra-planner.git
cd llm-infra-planner
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173).

### Run Tests

```bash
# Unit + property-based tests
npm test

# Watch mode
npm run test:watch

# Validate data files against schemas
npm run validate
```

### Production Build

```bash
npm run build
# Output in dist/
```

---

## Docker

```bash
# Build and run
docker build -t llm-hardware-calculator:latest .
docker run -p 3000:80 llm-hardware-calculator:latest
```

```bash
# Docker Compose (recommended)
docker compose up -d
```

Open [http://localhost:3000](http://localhost:3000).

The production image is a two-stage build:

1. **Builder** — `node:20-alpine` installs dependencies and runs `npm run build`
2. **Runner** — `nginx:1.27-alpine` serves static assets with gzip, 1-year immutable cache for hashed assets, SPA routing, and rate limiting

Image size is approximately 25 MB.

---

## Project Structure

```
src/
├── components/
│   ├── calculator/     # All calculator UI components (50+ components)
│   ├── feedback/       # Toast, EmptyState, Skeleton
│   ├── layout/         # TopBar, ModeTabsBar, PageShell, Footer
│   └── primitives/     # Input, Slider, Dialog, Popover, Tooltip
├── data/
│   ├── models.json     # Generated model specs
│   ├── gpus.json       # Generated hardware specs
│   ├── cloud.json      # Generated cloud offers and price provenance
│   └── meta.json       # Data version and build timestamp
├── lib/
│   ├── formulas/       # Pure calculation kernel (40+ formula modules)
│   ├── keyboard-shortcuts.ts
│   ├── url-serializer.ts
│   └── use-theme.ts
├── pages/              # Home, Compare, Reverse, Models, Hardware, Guides
├── store/              # Zustand calculator store
└── styles/             # Tailwind config, design tokens, globals
scripts/
├── ingest-models.ts    # HuggingFace model ingestion pipeline
├── refresh-cloud-prices.ts
├── refresh-hardware.ts
└── validate-data.ts    # Build-time JSON schema validation
```

---

## Data

The browser reads bundled files in `src/data/`. To make changes that survive regeneration, edit the source and run its generator:

| Source | Command | Output |
|---|---|---|
| `data/models.yml` (Hub IDs), `data/models-override.yml` | `npx tsx scripts/ingest-models.ts` | `src/data/models.json` and `data/.model-cache.json` |
| `data/hardware.yml` | `npx tsx scripts/refresh-hardware.ts` | `src/data/gpus.json` |
| `data/cloud-overrides.yml` | `npx tsx scripts/refresh-cloud-prices.ts` | `src/data/cloud.json`, exchange rates and snapshot metadata |

Run `npm run validate`, `npm test`, `npm run lint` and `npm run build` before committing. The cloud script rebuilds **curated** USD prices; running it is not a new verification of each provider price. Verify the billed configuration, region and unit before changing `lastPriceUpdate`. Omit unpublished hardware power instead of treating it as zero.

Model ingestion uses [Hugging Face Hub metadata](https://huggingface.co/docs/hub/api) and checkpoint configs. Set `FULL_REFRESH=true` to ignore the revision cache. Without an authorized `HF_TOKEN`, gated models can refresh public metadata but retain their prior architecture. Unavailable or unsupported candidates are reported separately. A failed network refresh keeps the previous snapshot.

### Sources for this refresh

- Hardware: [NVIDIA Rubin architecture](https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/), [Rubin dense compute figures](https://flopper.io/gpu/nvidia-rubin-sxm), [AMD MI350X](https://www.amd.com/en/products/accelerators/instinct/mi350/mi350x.html), [MI355X](https://www.amd.com/en/products/accelerators/instinct/mi350/mi355x.html), [MI455X specification](https://www.dalco.ch/wp-content/uploads/2026/09/MI455X_DATASHEET_5158303_COMPLETE.pdf), and [AWS Neuron Trainium3 architecture](https://awsdocs-neuron.readthedocs-hosted.com/en/latest/about-neuron/arch/neuron-hardware/trainium3.html).
- Instance rates: [EC2 Instances by Vantage](https://instances.vantage.sh/), [Azure Retail Prices](https://learn.microsoft.com/en-us/rest/api/cost-management/retail-prices/azure-retail-prices), [Google Cloud accelerator-optimized VM totals](https://cloud.google.com/products/compute/pricing/accelerator-optimized), [Lambda](https://lambda.ai/pricing), [RunPod](https://www.runpod.io/pricing), [CoreWeave](https://www.coreweave.com/pricing) and [Nebius](https://nebius.com/prices). Links on the individual offers identify their source.

---

## Contributing

1. Fork the repo
2. Create a feature branch: `git checkout -b feat/your-feature`
3. Make changes and add tests
4. Run `npm test` and `npm run lint` — both must pass
5. Open a pull request

---

## License

MIT
