# LLM & Agent Harness Roadmap

An English-first knowledge base for training language models and building coding agents. Each of the **67 topics** has three skills to practice, a short exercise and a way to check the result.

[Read online](https://hanyiaa.github.io/llm-agent-harness-roadmap/) · [Full knowledge tree](docs/roadmap.md) · [Quick checklist](docs/checklist.md) · [Project briefs](projects/README.md) · [Note templates](templates/README.md)

## Try an experiment

Browse the [interactive directory](docs/experiments.md) for English and Chinese walkthroughs, visualizations and small implementations. The [math lessons](docs/02-mathematics/index.md) pair each derivation with a local control and a Python check. Open the built website to use the controls and expand the code snippets.

[中文实验目录](docs/experiments.md) · [从概率到困惑度](docs/02-mathematics/information-theory/guide.zh-CN.md) · [手算一次梯度下降](docs/02-mathematics/optimization/guide.zh-CN.md) · [从检索到回答](docs/10-ai-system-engineering/rag/guide.zh-CN.md)

## Choose a path

```text
01  Programming and computer science
├── Train a language model
│   ├── 02  Mathematics and deep learning
│   ├── 03  Data engineering
│   ├── 04  Model architecture
│   ├── 05  Model training
│   └── 06  Model evaluation and experiments
├── Build a coding agent with an existing model
│   ├── 07  Agent harness design
│   ├── 08  Agentic patterns and framework studies
│   └── 09  Software engineering
└── Operate either system
    └── 10  AI systems and deployment
```

## Start with a concrete problem

**Which checkpoint should ship?** Run [the checkpoint exercise](projects/checkpoints/README.md) with Python 3.10 or newer. It uses synthetic validation results and the standard library. Tighten the regression limit and predict which candidate survives.

```sh
python projects/checkpoints/select_checkpoint.py
```

**How should an agent fix a bug?** Follow [one CSV parsing error through 21 design patterns](docs/08-agentic-design-patterns/design-patterns/catalog.md), then use the [agent loop exercise](docs/07-agent-harness/agent-loop/index.md) to define the tools, evidence and stopping rule.

## Module guide

| Module | Topics | Practical goal |
| --- | ---: | --- |
| [01 · Programming and computer science](docs/01-programming/index.md) | 6 | Parse a stream of examples and inspect a failed task. |
| [02 · Mathematics and deep learning](docs/02-mathematics/index.md) | 6 | Explain gradients, cross-entropy and rewards. |
| [03 · Data engineering](docs/03-data-engineering/index.md) | 7 | Collect, clean, split, distill and tokenize a corpus. |
| [04 · Model architecture](docs/04-model-architecture/index.md) | 7 | Trace a Transformer block and estimate its cost. |
| [05 · Model training](docs/05-model-training/index.md) | 8 | Train a decoder and choose optional post-training stages. |
| [06 · Model evaluation and experiments](docs/06-model-evaluation/index.md) | 5 | Diagnose a run and select a checkpoint. |
| [07 · Agent harness design](docs/07-agent-harness/index.md) | 9 | Connect a model to tools, permissions and persistent state. |
| [08 · Agentic patterns and framework studies](docs/08-agentic-design-patterns/index.md) | 6 | Compare Pi, LangChain, LangGraph, Codex and Claude Code. |
| [09 · Software engineering](docs/09-software-engineering/index.md) | 7 | Organize, test and maintain a growing project. |
| [10 · AI systems and deployment](docs/10-ai-system-engineering/index.md) | 6 | Deploy, trace and evaluate a retrieval or agent service. |

## Add what you learn

Put notes, references, code and experiment results next to the matching topic. Use the [contribution guide](CONTRIBUTING.md) for examples, publication checks and local builds. On the website, checklist progress stays in the current browser. For a lasting record, [open a learning task](https://github.com/Hanyiaa/llm-agent-harness-roadmap/issues/new?template=learning-task.md) and link your evidence.

## Licenses

Code is available under [MIT](LICENSE). Original documentation is licensed under [CC BY 4.0](LICENSE-DOCS.md). External resources retain their own terms.
