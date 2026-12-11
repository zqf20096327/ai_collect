<div align="center">

# 🔧 Prompt Levers

**Change how AI thinks in one sentence.**

Ordinary prompts tell AI *what* to do. Lever prompts change *how* AI thinks.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Levers](https://img.shields.io/badge/Levers-41-brightgreen.svg)](en/levers/README.md)
[![Domains](https://img.shields.io/badge/Domains-22-orange.svg)](#-domain-index)
[![Prompts](https://img.shields.io/badge/Prompts-390%2B-purple.svg)](#-domain-index)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**English** | [简体中文](README.zh-CN.md)

</div>

---

## 💡 Origin

These five one-line prompts consistently produce dramatically better AI responses:

> 1. Make this code 100x faster.
> 2. Delete half the code while preserving all functionality.
> 3. Find every potential edge case and logic flaw.
> 4. Assume you have infinite time—re-evaluate the entire technical architecture.
> 5. Polish this project to the standard of a world-class engineer.

The magic isn't the phrasing—each line pulls a distinct **cognitive lever**:

| Prompt | Lever | Why It Works |
|---|---|---|
| Make it 100x faster | `#order-of-magnitude` | 10% needs tweaks; 100x forces a fundamentally different path |
| Cut half, keep all features | `#contradictory-constraints` | Satisfying conflicting limits forces insight into essentials |
| Find **all** edge cases | `#exhaustive-search` | Shifts AI from giving examples to systematic enumeration |
| Assume infinite time | `#infinite-time` | Removes "good enough for now" bias |
| World-class engineer bar | `#standard-anchoring` | Sets a high bar that pulls output quality upward |

**Prompt Levers** systematizes **41 cognitive levers** across **8 categories** and applies them to **22 real-world domains**—fully available in **English** and **Chinese**.

---

## ⚡ Fastest Way to Use: Lever Assistant

Don't want to browse docs? Paste the 👉 [Lever Assistant System Prompt](en/assistant/README.md) into ChatGPT, Gemini, or Claude, then just send your ordinary request:

```text
You:       Help me write a weekly status update
Assistant: 🔧 Levers: #ask-first #user-embodiment #extreme-compression
           ✨ High-Leverage Prompt: ... (ready to copy)
           Would you like me to run this prompt right now?
```

- Start with `Run:` → Applies levers directly and delivers the final output
- Start with `Boost:` → Audits your existing prompt and layers on missing levers

---

## 🧩 For Coding Agents: Refinement Coach Skill

In **Antigravity, Codex, or Claude Code**, it supports two modes:

- **`refine:` (when you have a rough idea)**: reads your current conversation and codebase, asks 2–4 pointed questions, flags related risks/suggestions it noticed, then generates a lever-powered prompt.
- **`diagnose:` (when you don't know what to improve)**: e.g. `diagnose: this project` or `diagnose: src/auth/`—inspects read-only, outputs 3–8 evidence-backed improvements ranked by impact/effort, and writes a refined prompt for each item you pick.

```text
You: refine: the auth module is a mess, I want to clean it up
AI:  I looked at src/auth/. Three questions:
     1. Session and JWT logic coexist. After the refactor:
        A. Keep only JWT (recommended)  B. Support both  C. Keep only Session
     ...
     💡 I also noticed (optional—reply with numbers to add to scope):
     4. src/auth/ has no tests → add core test cases first
     5. login.ts line 37 compares passwords with == → fix timing risk

     Example reply: "1A 2C 3A add 4 5", or "you decide" to accept recommendations.
You: 1A 2C 3A add 4 5
AI:  🎯 What you actually want / 🔧 Selected levers / ✨ Refined prompt
     Reply "run" to start, or copy it into a fresh session.
```

- **Stays out of the way**: triggers only on `refine:`, `lever:`, `clarify:`, or `diagnose:`; otherwise it costs just a one-line description.
- **Refines, never executes**: no files are touched until you confirm, and every suggestion must cite concrete file/line evidence.
- **Self-contained output**: the refined prompt includes file paths, current state, and constraints, so it works in a brand-new session.

**Install**: copy the whole [skills/prompt-levers-en](skills/prompt-levers-en/SKILL.md) folder (or the Chinese [skills/prompt-levers](skills/prompt-levers/SKILL.md)) into:

| Tool | Global skills folder |
|---|---|
| Antigravity | `~/.gemini/config/skills/prompt-levers-en/` |
| Codex | `~/.codex/skills/prompt-levers-en/` |
| Claude Code | `~/.claude/skills/prompt-levers-en/` |

---

## 🚀 Manual Quick Start (30 Seconds)

1. Pick your domain 👉 [Domain Index](#-domain-index)
2. Copy a prompt and swap in your own context
3. Need deeper reasoning? Stack 2–4 levers with [Universal Combos](en/combos.md)
4. Append the [Safety Tail](en/pitfalls.md#-safety-tail-append-to-any-prompt) to prevent hallucinations

**Not sure where to start?** Paste this universal deep-think combo:

```text
Regarding [Your Problem]:
1. Ask me the 5 most important clarifying questions first
2. State the essence of the problem in one sentence
3. Propose 5 fundamentally different approaches
4. Run a pre-mortem on each approach (assume it failed—why?)
5. Score them and recommend one
6. Critique your own recommendation, then give the final answer with confidence tags
```

---

## 🔧 41 Cognitive Levers

Full catalog with explanations, patterns, and examples 👉 [en/levers/README.md](en/levers/README.md)

| Category | Levers |
|---|---|
| **A. Goals** · Push targets to the extreme | `#order-of-magnitude` `#extreme-compression` `#zero-out` `#ideal-end-state` `#10x-better` |
| **B. Constraints** · Force creativity through limits | `#contradictory-constraints` `#resource-deprivation` `#forced-tradeoff` `#ban-the-obvious` `#strict-format` |
| **C. Perspectives** · Change the lens | `#standard-anchoring` `#adversarial-lens` `#roundtable` `#novice-lens` `#user-embodiment` `#cross-domain` |
| **D. Time** · Move along the timeline | `#infinite-time` `#future-hindsight` `#pre-mortem` `#from-scratch` `#time-compression` |
| **E. Search** · Leave nothing unexamined | `#exhaustive-search` `#inversion` `#first-principles` `#root-cause` `#second-order-effects` `#counterexample` |
| **F. Structure** · Scaffold the thinking | `#multi-option` `#scoring-matrix` `#mece` `#analogy-mapping` `#scale-shift` |
| **G. Metacognition** · Make AI examine itself | `#self-critique` `#iterative-push` `#confidence-tags` `#ask-first` `#expose-assumptions` |
| **H. Verification** · Prevent hallucinations | `#falsifiable` `#steelman` `#evidence-chain` `#red-team` |

---

## 📂 Domain Index

| Tech & Engineering | Business & Product | Personal & Life | Writing & Knowledge |
|---|---|---|---|
| [💻 Coding & SWE](en/domains/01-coding.md) | [📦 Product Management](en/domains/03-product.md) | [🧭 Career Growth](en/domains/13-career.md) | [✍️ Writing & Content](en/domains/05-writing.md) |
| [🏗️ Architecture & DevOps](en/domains/02-architecture-devops.md) | [📣 Marketing & Growth](en/domains/06-marketing-growth.md) | [💰 Investing & Finance](en/domains/16-investing-finance.md) | [🎬 Creative Arts](en/domains/19-creative-arts.md) |
| [🎨 UI / UX Design](en/domains/04-ui-ux.md) | [💼 Business Strategy](en/domains/07-business-strategy.md) | [🏃 Health & Fitness](en/domains/17-health-fitness.md) | [📚 Learning & Mastery](en/domains/10-learning.md) |
| [📊 Data Analysis](en/domains/09-data-analysis.md) | [🚀 Startups](en/domains/08-startups.md) | [⏱️ Productivity & Life](en/domains/18-productivity-life.md) | [🔬 Research & Academia](en/domains/11-research-academia.md) |
| [🤖 AI & Prompt Eng.](en/domains/20-ai-prompt-engineering.md) | [👥 Team Management](en/domains/14-management.md) | [🤝 Communication](en/domains/15-communication-negotiation.md) | [🍎 Education & Teaching](en/domains/12-education.md) |
| [⚖️ Legal & Compliance](en/domains/21-legal-compliance.md) | | | [🧠 Thinking & Decisions](en/domains/22-thinking-decisions.md) |

Every domain file ends with a ready-to-copy **🔥 Signature Combo**.

---

## 📖 More Resources

| File | Description |
|---|---|
| [🤖 en/assistant/](en/assistant/README.md) | Lever Assistant: paste once, auto-apply levers to any request |
| [🧩 skills/prompt-levers-en](skills/prompt-levers-en/SKILL.md) | Refinement Coach skill for Codex, Claude Code, and Antigravity: asks context-aware questions, then adds levers |
| [🧬 en/combos.md](en/combos.md) | 10 universal combos: Red vs. Blue, Pre-Mortem, Extreme Reforge, Roundtable… |
| [📐 en/templates.md](en/templates.md) | Universal formula, goal-to-lever lookup table, 5 structured templates |
| [⚠️ en/pitfalls.md](en/pitfalls.md) | Pitfalls & Safety Guide: avoid hallucinations and silent omissions |
| [🇨🇳 README.zh-CN.md](README.zh-CN.md) | Complete Chinese edition (完整中文版) |

---

## 🤝 Contributing

New levers, domain prompts, combos, and real before/after examples are all welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) ([中文指南](CONTRIBUTING.zh-CN.md)).

## 📄 License

[MIT](LICENSE) — free to use, modify, and share.
