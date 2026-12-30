<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/Mostafa3wad/llm-prod-lab"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Mostafa3wad/llm-prod-lab/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Mostafa3wad/llm-prod-lab/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="Mostafa3wad/llm-prod-lab star, fork and clone history" src="https://opensourceads.com/api/widget/Mostafa3wad/llm-prod-lab/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/Mostafa3wad/llm-prod-lab"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Mostafa3wad/llm-prod-lab/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Mostafa3wad/llm-prod-lab/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="Mostafa3wad/llm-prod-lab sponsor" src="https://opensourceads.com/api/widget/Mostafa3wad/llm-prod-lab/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Mostafa3wad/llm-prod-lab/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Mostafa3wad/llm-prod-lab/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/Mostafa3wad/llm-prod-lab/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->

<h1 align="center">llm-prod-lab</h1>

<p align="center">A free, hands-on course in taking LLM apps to production, written as Python notebooks.</p>

[![Stars](https://img.shields.io/github/stars/Mostafa3wad/llm-prod-lab?style=social)](https://github.com/Mostafa3wad/llm-prod-lab) [![Last commit](https://img.shields.io/github/last-commit/Mostafa3wad/llm-prod-lab)](https://github.com/Mostafa3wad/llm-prod-lab/commits) [![Open issues](https://img.shields.io/github/issues/Mostafa3wad/llm-prod-lab)](https://github.com/Mostafa3wad/llm-prod-lab/issues) [![Top language](https://img.shields.io/github/languages/top/Mostafa3wad/llm-prod-lab)](https://github.com/Mostafa3wad/llm-prod-lab)

This repository is a mirror of the course [calmrocks/ai-engineer-notebooks](#provenance-and-credits). It covers evals, operations, RAG, AI agents, tool calling, MCP, prompt-injection defenses and model serving, built from raw API calls without LangChain. You build each part, measure whether it works, and then practice the work that comes after the demo.

## Table of contents

- [What it does](#what-it-does)
- [Features](#features)
- [Quick start](#quick-start)
- [Usage](#usage)
- [Configuration](#configuration)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## What it does

The course is a sequence of Jupyter notebooks grouped into twelve sections. Each notebook is meant to be run from top to bottom and to leave you with something you can measure. The material is organized around four questions:

- **Does it work?** Golden sets, LLM-as-judge checked against human labels, and regression evals.
- **What happens in production?** Tracing, retries, fallbacks, prompt-injection defenses, and serving arithmetic.
- **Can you debug retrieval?** Embeddings and vector search in NumPy, BM25 hybrid search, reranking, chunking, and failure diagnosis.
- **Can an agent be trusted with actions?** The tool-calling loop, tool design, budgets, human approval, and MCP.

The notebooks use Groq through an OpenAI-compatible API, so the patterns carry over to OpenAI and, with small changes, Anthropic.

## Features

| Area | What you get |
|---|---|
| Model APIs | Prompting, structured output, tool calling, streaming, context and caching ([`01-model-apis/`](01-model-apis/)) |
| Evals | Measuring outputs, golden sets, LLM as judge, regression evals ([`02-evals-basics/`](02-evals-basics/), [`04-evals/`](04-evals/)) |
| RAG | Embeddings, hybrid search and reranking, chunking, why RAG fails ([`03-rag/`](03-rag/)) |
| Agents | Agent loop from scratch, tool design, guardrails and budgets, MCP, skills, harness engineering ([`05-agents/`](05-agents/)) |
| Debug lab | A broken agent with test files and a solutions guide ([`05-agents/07-debug-lab/`](05-agents/07-debug-lab/)) |
| Adaptation | Prompting vs. RAG vs. fine-tuning, and what LoRA does ([`06-adaptation/`](06-adaptation/)) |
| Security | Prompt injection and the trust boundary ([`07-security/`](07-security/)) |
| Operations | Observability, reliability and fallbacks, experiment tracking ([`08-operations/`](08-operations/)) |
| Serving | Serving frameworks, inference performance, GPU capacity math, monitoring ([`09-serving-inference/`](09-serving-inference/)) |
| System design | Two design interviews worked end to end ([`10-ml-system-design/`](10-ml-system-design/)) |
| Customer craft | Scoping requests and customer role-plays ([`11-customer-craft/`](11-customer-craft/)) |
| Case studies | Five worked projects and a capstone ([`12-case-studies-and-capstone/`](12-case-studies-and-capstone/)) |

## Quick start

### Option 1: Google Colab (nothing to install)

1. Create a free API key at Groq. No credit card is required.
2. In Google Colab, open `00-setup/00-environment.ipynb` from this repository through the GitHub tab, pointing at `Mostafa3wad/llm-prod-lab`.
3. Click the key icon in the left sidebar, add a secret named `GROQ_API_KEY`, and enable notebook access.
4. Run the cells from top to bottom. Colab asks you to allow secret access in each new notebook.

### Option 2: Your own machine

```bash
git clone https://github.com/Mostafa3wad/llm-prod-lab.git
cd llm-prod-lab
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt && pip install -e .
export GROQ_API_KEY=your-key
jupyter notebook
```

The second `pip install` installs `aien`, the small helper package in [`aien/`](aien/) that loads your key. Keep the key in a Colab secret or an environment variable, and never paste it into a notebook cell.

### Cost and limits

| Item | Detail |
|---|---|
| Cost | Groq's free plan, with no credit card |
| Rate limits | Free-tier limits apply per model. Check Groq's current rate-limit documentation before a long run |
| On a `429` error | Wait, or switch models with `setup(model="openai/gpt-oss-20b")`. Each model has its own limits |
| Heaviest notebook | [Case study B](12-case-studies-and-capstone/02-contract-extraction-pipeline-vs-agent.ipynb) makes at least 180 requests by default. Set `REPEATS = 1` on the free plan |
| No API key needed | [Can you trust the number?](04-evals/04-can-you-trust-the-number.ipynb), the [debug lab](05-agents/07-debug-lab/), [experiment tracking](08-operations/03-experiment-tracking-and-registry.ipynb), and sections 09 and 10 |
| GPU | Needed only for optional parts: the appendices in sections 06 and 09, and one evaluation in case study D. These were built for a free Colab T4 |

## Usage

Work through the sections in order, or jump to a path that matches your goal.

| Section | What you'll learn |
|---|---|
| [00 Setup](00-setup/) | API keys, spend limits, choosing a model |
| [01 Model APIs](01-model-apis/) | Prompting, structured output, tool calling, streaming, caching |
| [02 Evals I](02-evals-basics/) | Measuring output before you tune anything |
| [03 RAG](03-rag/) | Embeddings, hybrid search, reranking, chunking, failure diagnosis |
| [04 Evals II](04-evals/) | Golden sets, LLM as judge, regression evals, statistics |
| [05 Agents](05-agents/) | Agent loop, tool design, guardrails, MCP, skills, harness engineering |
| [06 Adaptation](06-adaptation/) | Prompting, RAG, or fine-tuning, and what LoRA does |
| [07 Security](07-security/) | Prompt injection and the trust boundary |
| [08 Operations](08-operations/) | Observability, reliability, experiment tracking |
| [09 Serving](09-serving-inference/) | Serving frameworks, batching, KV cache, GPU sizing, monitoring |
| [10 System design](10-ml-system-design/) | Two design interviews, worked end to end |
| [11 Customer craft](11-customer-craft/) | Scoping vague requests, customer role-plays |
| [12 Case studies](12-case-studies-and-capstone/) | Five worked projects, then a capstone you build yourself |

### Pick a path by goal

| Goal | Start here |
|---|---|
| Understand agents | [Tool calling](01-model-apis/02-tool-calling.ipynb) → [Agent loop](05-agents/01-agent-loop-from-scratch.ipynb) → [Tool design](05-agents/02-tool-design.ipynb) → [Guardrails and budgets](05-agents/03-guardrails-and-budgets.ipynb) |
| Build RAG that works | [What is RAG?](03-rag/00-what-is-rag.ipynb) → [Embeddings and retrieval](03-rag/01-embeddings-retrieval.ipynb) → [Hybrid and reranking](03-rag/02-hybrid-and-reranking.ipynb) → [Why RAG fails](03-rag/04-why-rag-fails.ipynb) |
| Learn evals | [Measuring outputs](02-evals-basics/01-measuring-outputs.ipynb) → [Golden sets](04-evals/01-golden-sets.ipynb) → [LLM as judge](04-evals/02-llm-as-judge.ipynb) → [Regression evals](04-evals/03-regression-evals.ipynb) |
| Prepare for interviews | [Debug lab](05-agents/07-debug-lab/) → [Designing an agent](10-ml-system-design/02-designing-an-agent.ipynb) → [Designing an inference service](10-ml-system-design/01-designing-an-inference-service.ipynb) → [Scoping and discovery](11-customer-craft/01-scoping-and-discovery.ipynb) |
| Serve models on GPUs | [Serving frameworks](09-serving-inference/01-serving-frameworks.ipynb) → [Inference performance](09-serving-inference/02-inference-performance.ipynb) → [GPU capacity math](09-serving-inference/03-gpu-capacity-math.ipynb) |

## Configuration

The only setting the course needs is the Groq API key:

| Name | Where it's set | Purpose |
|---|---|---|
| `GROQ_API_KEY` | Colab secret, or environment variable | Authenticates calls to the Groq API |

Model choice is made in the setup helper:

```python
setup(model="openai/gpt-oss-20b")
```

The setup notebook is [`00-setup/00-environment.ipynb`](00-setup/00-environment.ipynb). Dependencies are listed in [`requirements.txt`](requirements.txt), and package metadata is in [`pyproject.toml`](pyproject.toml).

## Project structure

<details>
<summary>Top-level layout (click to expand)</summary>

```text
.
├── 00-setup/                  # Environment and API key setup
├── 01-model-apis/             # Prompting, structured output, tool calling
├── 02-evals-basics/           # Measuring outputs
├── 03-rag/                    # Retrieval-augmented generation
├── 04-evals/                  # Golden sets, LLM as judge, regression evals
├── 05-agents/                 # Agent loop, tools, MCP, debug lab
├── 06-adaptation/             # Prompting vs. RAG vs. fine-tuning
├── 07-security/               # Prompt injection
├── 08-operations/             # Observability, reliability,

