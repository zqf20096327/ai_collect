<div align="center">

<img src="assets/motion/untangling-v3-mobile.gif" alt="mental-model-first — From Chaos to Clarity." width="720">

# mental-model-first

*Understand deeply. Think independently.*

An Agent Skill that helps AI explain complex concepts through intuitive, accurate mental models.

**v0.5.0-alpha.5.d · Style Contract · Experimental candidate**

[Get started](#get-started) · [How it works](#how-it-works) · [Evaluations](#evaluations) · [Tiếng Việt](README.vi.md)

</div>

---

## Knowing isn't understanding.

Have you ever read an explanation, understood every sentence, yet struggled to answer when the same question was asked differently?

You can know a definition without understanding why it is true. You can memorize a formula without knowing when to use it. You can receive a correct answer without being able to reason independently.

In a world where information is increasingly accessible, finding answers is no longer the only challenge. The challenge is turning information into understanding.

**mental-model-first** was created with one goal: to help AI build understanding with the learner, rather than simply deliver explanations.

Start with what you already know. Discover meaningful connections. Understand how things work. Develop the ability to think independently.

**From Chaos to Clarity.**

Understand deeply. Think independently.

*Visualization helps you see.*  
*A mental model helps you understand.*

## Experience the difference

**Why does dividing by one-half double a number?**

We often expect division to make a number smaller. So why does 3 divided by ½ give us 6?

**Without Skill:** To divide by a fraction, multiply by its reciprocal: 3 ÷ ½ = 3 × 2 = 6.

**With Skill:** Imagine you have three glasses of water, each holding one liter. Now pour all that water into smaller glasses, each holding only half a liter.

<p align="center">
  <img src="assets/visuals/experience-the-difference.gif" width="1000" alt="Comparison: Without Skill — remember 3 ÷ ½ = 3 × 2 = 6. With Skill — three full one-liter glasses each split into two full half-liter glasses. The total remains three liters.">
</p>

Three large glasses of water fill six smaller glasses.

**The amount of water stays the same. You simply need more glasses because each holds less water.**

That's why 3 divided by ½ equals 6.

*An illustration of the method, not a benchmark result.*

[Explore more illustrated explanations: message queues and heat pumps](examples/README.md). These are authored illustrations, not benchmark results.

## Curiosity has no boundaries

<p align="center">
  <img src="assets/visuals/curiosity-en.svg" width="900" alt="mental-model-first connects understanding with science, economics, psychology, everyday life, technology and mathematics.">
</p>

<details>
<summary>Explore example questions</summary>

- **Science:** Why does ice float on water?
- **Economics:** Why does inflation reduce purchasing power?
- **Psychology:** Why do we sometimes procrastinate?
- **Mathematics:** Why does dividing by a fraction involve its reciprocal?
- **Technology:** Why does Java need bytecode?
- **Everyday life:** Why does a pressure cooker cook food faster?

</details>

## How it works

![From prior knowledge to a concrete problem, mental model, precise terms and transfer](assets/visuals/methodology-en.svg)

When active, the skill follows the teaching sequence appropriate to the question: ground the idea in familiar knowledge, explain causal relationships in accessible language, visualize meaningfully, and connect the insight to useful applications. Direct factual questions receive the answer first, then intuitive grounding. Presentation and depth adapt to the learner without imposing a fixed number of sections.

- **Adapt:** identify the actual confusion and relevant prior knowledge.
- **Build:** explain the mechanism in causal order with only necessary prerequisites.
- **Visualize:** proactively represent meaningful relationships in a supported format.
- **Refine:** introduce accurate terminology, distinguish analogies from mechanisms and surface relevant limitations.
- **Transfer:** help the learner reason independently rather than memorize the answer.

Read the [skill instructions](skills/mental-model-first/SKILL.md), [methodology](framework/methodology.md) and [visual design guidance](skills/mental-model-first/references/visual-design.md).

## Get started

[Download source ZIP — Alpha 5.d](https://github.com/lhducc/mental-model-first/archive/refs/heads/experiment/0.5-style-contract.zip) · [Version-matched packages](https://github.com/lhducc/mental-model-first/actions/workflows/build-skill.yml?query=branch%3Aexperiment%2F0.5-style-contract) · [Installation guides](installation/README.md)

Choose the guide for your platform:

| Platform | Installation guide |
|---|---|
| ChatGPT | [Plugin / Skill](installation/chatgpt.md) |
| Claude | [Skill](installation/claude.md) |
| Gemini | [Skill](installation/gemini.md) |
| Codex | [Skill](installation/codex.md) |
| Claude Code | [Skill](installation/claude-code.md) |
| Cursor | [Skill](installation/cursor.md) |
| GitHub Copilot | [Skill](installation/github-copilot.md) |
| Other agents | [Generic setup](installation/generic.md) |

All platforms use the same teaching core and four references. Installation and visualization capabilities depend on the host. This is an experimental candidate; cross-platform runtime compatibility has not been established.

[Web setup](installation/web-quickstart.md) · [Package the skill](installation/packaging.md)

## Evaluations

A fluent explanation is not evidence that someone learned. We want to measure accuracy, clarity, causal understanding, context adaptation, efficiency and transfer.

No validated evaluation results, learning-gain claims or comparative platform rankings have been published.

[Human evaluation protocol](evaluations/README.md) · [Compatibility tracking](evaluations/compatibility-matrix.md)

## What's new in v0.5.0-alpha.5.d

- Concrete, accessible language throughout the explanation.
- Question-appropriate teaching sequences, proactive visualization and useful enrichment.
- Four teaching references, including complete worked examples.

[Version history](CHANGELOG.md)

## Explore the project

| Area | Purpose |
|---|---|
| [skills/](skills/mental-model-first/) | Portable skill and references |
| [framework/](framework/methodology.md) | Working methodology |
| [installation/](installation/README.md) | Platform-specific setup |
| [evaluations/](evaluations/README.md) | Evaluation protocol and compatibility |
| [BRAND.md](BRAND.md) | Brand and motion direction |

## Behind the project

Created by [@lhducc](https://github.com/lhducc).

Born from a simple question: **Can AI help us understand better, not just answer faster?**

## License

Licensed under the [MIT License](LICENSE). Copyright (c) 2026 lhducc. Third-party trademarks and materials remain subject to their respective rights.

This is an independent project, not an official product of any AI provider.
