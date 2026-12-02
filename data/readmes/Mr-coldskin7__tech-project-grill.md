# tech-project-grill

**Grill your project before an interviewer does — and find out if it's actually a good project.**
**在面试官拷打你的项目之前，先自己拷打一遍，看看它到底算不算一个好项目。**

[English](#english) · [中文](#中文)

---

## English

Engineering interviewers don't spend long on *what* you built. They ask **why they should believe you**:

- *"Are you actually using this?"*
- *"How is this different from just using an existing tool — or, for an AI project, adding a skill or plugin?"*
- *"Your test set scores 100%. Who wrote the cases?"*
- *"Why did you pick this stack? What else did you consider?"*

If a project can't answer these honestly, better phrasing won't save it. `tech-project-grill` is an agent skill that asks these questions **while you can still change the project** — before you build it, before it goes on your resume, or right after an interview went badly — and gives a verdict on the project itself.

**Scope:** software, AI / LLM / agent, data, backend and full-stack projects. The examples focus on AI-agent development.

### Four lenses

| Lens | Question |
|---|---|
| **Reality** | Who uses it, are they using it now, and what real data exists? |
| **Necessity** | Compared with the cheapest alternative — a script, a prompt, a plugin, an existing product — what does this do that nothing simpler can? |
| **Evidence** | How do you know it works, against what baseline, and why should anyone trust the measurement? |
| **Engineering** | What did *you* build, why this stack and these technical choices, and what does it prove? |

### What you get

- The strongest skeptical question for each claim, the follow-up it invites, and a ✅ / ⚠️ / ❌ grade
- A **stack check**: every technology and design decision tested for requirement → alternatives → deciding criterion → trade-off → switch point
- A verdict on the project: **Strong / Fixable / Weak**
- A fix plan — change the project or gather evidence, not just the wording
- Your resume line rewritten to match the evidence you actually have
- 30-second answers, only for questions the project can support

Modes: **idea** (before building), **resume**, **mock interview** (one question at a time), **post-mortem** (you just got grilled).

Worked example: [`examples/pr-review-agent.en.md`](examples/pr-review-agent.en.md) — a fictional AI code-review agent graded "Weak" and turned into a defensible project.

### Install

Two language versions of the same skill. Install **one** of them.

```bash
git clone https://github.com/Mr-coldskin7/tech-project-grill.git
mkdir -p ~/.claude/skills

# English
ln -s "$(pwd)/tech-project-grill/skills/tech-project-grill" ~/.claude/skills/tech-project-grill
# or Chinese
ln -s "$(pwd)/tech-project-grill/skills/tech-project-grill-zh" ~/.claude/skills/tech-project-grill-zh
```

Then describe a project idea or paste your resume's project section. Other agents: point them at the skill folder's `SKILL.md` and `references/`.

### Contents

```
skills/tech-project-grill/          English
skills/tech-project-grill-zh/       Chinese
  SKILL.md                          process, output format, rules
  references/lenses.md              questions, evidence ladders, red flags per lens
  references/tech-selection.md      justifying the stack and each technical choice
  references/engineering-signal.md  making engineering ability visible
  references/evaluation-credibility.md   credible numbers and self-built test sets
examples/                           worked examples (en / zh)
```

### Contributing

The most valuable contribution is a **real question you were asked** in an interview that this skill would not have predicted. Open an issue with the question, the project type and (optionally) your answer. Please anonymise companies and people.

### License

MIT

---

## 中文

工程面试官很少一直问你"做了什么"，他们问的是**凭什么相信你**：

- "你自己现在有在用吗？"
- "这跟直接用现成工具有什么区别？AI 项目的话：跟加个 skill、装个插件有什么区别？"
- "测试集上 100%，用例是谁写的？"
- "为什么选这个技术栈？还考虑过什么？"

如果一个项目诚实地回答不了这些问题，换个说法也救不回来。`tech-project-grill` 是一个 agent skill，在你**还能改项目的时候**把这些问题问出来：开工之前、写进简历之前，或者刚被面试拷打完之后。它会对项目本身给出结论。

**适用范围：** 软件、AI / 大模型 / Agent、数据、后端、全栈等工程类项目。例子以 Agent 开发为主。

### 四个角度

| 角度 | 核心问题 |
|---|---|
| **真实性** | 谁在用？现在还在用吗？有什么真实数据？ |
| **必要性** | 和最便宜的替代方案（一个脚本、一段 prompt、一个插件、现成产品）比，它能做到什么更简单的方案做不到的事？ |
| **证据** | 你怎么知道它有效？和什么基线比？别人凭什么相信你的评测？ |
| **工程能力** | 哪部分是*你*做的？为什么选这个技术栈、这些技术方案？它证明了你什么能力？ |

### 你会得到

- 每条主张最狠的质疑、它引出的追问、✅ / ⚠️ / ❌ 判定
- **技术栈检查**：每个技术和设计决策都过一遍"需求 → 候选方案 → 决定标准 → 代价 → 什么时候换"
- 对项目的结论：**好项目 / 可以救 / 弱项目**
- 改进计划：改项目、补证据，而不只是改说法
- 按你真实拥有的证据改写的简历描述
- 30 秒回答，只为项目撑得住的问题写

四种模式：**构思**（开工前）、**简历**、**模拟面试**（一次一个问题）、**复盘**（刚被拷打完）。

完整示例：[`examples/pr-review-agent.zh.md`](examples/pr-review-agent.zh.md)，一个虚构的 AI 代码评审 Agent，先被判为"弱项目"，再一步步改成站得住的项目。

### 安装

同一个 skill 有中英两个版本，**装一个**就行，命令见上方 Install。中文版的 skill 目录是 `skills/tech-project-grill-zh`。

### 参与贡献

最欢迎的贡献：你在面试里被问到、而这个 skill 没有预料到的问题。开个 issue 写上问题、项目类型，愿意的话附上你当时的回答。请隐去公司和人名。

### 许可证

MIT
