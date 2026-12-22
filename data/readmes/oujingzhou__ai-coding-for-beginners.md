# The Modern Software Developer

> 基于 Stanford University CS146S: The Modern Software Developer

**[English Version](README_EN.md)** | **[日本語版](README_JA.md)** | [学习检查清单](CHECKLIST.md) | [资源汇总](resources/README.md)

---

## 课程简介

CS146S: The Modern Software Developer（斯坦福大学，Fall 2026，3 units）。

大语言模型已经把软件开发从以手动编码为主的流程，变成开发者与日益强大的 coding agents 协作的过程。这一转变要求新的工作方式：**定义意图（intent）、组织工作（structuring work）、协调工具（coordinating tools）**，让 agents 能在复杂的软件项目中有效贡献。

本课程考察 AI-native software development 背后的新兴实践与技术，包括 **MCP、agent skills、spec-driven development、loop engineering 和 software factory**。学生将学习：

- 为 agents 提供正确的上下文与能力
- 把产品需求转化为可执行的规格（executable specifications）
- 设计迭代工作流，让人类与 agents 一起计划、构建、评估、改进软件

通过动手作业、项目和来自下一代开发者工具建设者的讲座，学生将探索当前 coding agents 的能力与局限。课程结束时，应能设计有效的 agent-driven 工作流、把工具与 skills 组合成可靠的开发系统，并应用 software-factory 原则以更快速度、更大规模构建和演进软件。

> **重要**：这**不是一门 "vibe coding" 课程**（"This class is about principles, not tools"）。你不能盲目相信 AI 的输出。**Human-agent engineering** 才是核心——人类工程师作为 AI 的管理者和决策者，需要阅读和审查大量代码，理解什么是优秀的软件。

---

## Fall 2026 新增内容

> 官网已更新为 Fall 2026 学期：主题转向 AI-native software development（MCP、agent skills、spec-driven development、loop engineering、software factory）。详见 [fall2026/](fall2026/README.md)。

| 周 | 主题 | 笔记 | Slides |
|----|------|------|--------|
| Week 1 | The Internals of Coding Agents | [Chapter 1](fall2026/chapter1.md) | [L1](slides/fall2026/week1-lecture1-course-intro-claude-code-200-lines.pdf) / [L2](slides/fall2026/week1-lecture2-coding-agent-system-prompts.pdf) |
| Week 2 | Advanced Context Engineering（RePPIT / MCP） | [Chapter 2](fall2026/chapter2.md) | [L1](slides/fall2026/week2-lecture1-advanced-prompting-reppit-spec-driven.pdf) / [L2](slides/fall2026/week2-lecture2-mcp-tool-calling.pdf) |
| Week 3 | Agent Skills and CLI + Guest: Lee Robinson | [Chapter 3](fall2026/chapter3.md) | [L1](slides/fall2026/week3-lecture1-agent-skills.pdf) / [L2](slides/fall2026/week3-lecture2-guest-lee-robinson-always-on-agents.pdf) |
| Week 4 | Customizing Your Agent and Repository + Guest: Boris Cherny | [Chapter 4](fall2026/chapter4.md) | [L1](slides/fall2026/week4-lecture1-customizing-agent-repo.pdf) |
| Week 5 | Agent-Ready Codebases + Guest: Eno Reyes | [Chapter 5](fall2026/chapter5.md) | [L1](slides/fall2026/week5-lecture1-agent-ready-codebases.pdf) / [L2](slides/fall2026/week5-lecture2-guest-eno-reyes-agent-readiness.pdf) |
| Week 6 | Agentic Code Review + Guest: Silas Alberti | [Chapter 6](fall2026/chapter6.md) | [L1](slides/fall2026/week6-lecture1-agentic-code-review.pdf) |
| Week 7 | Security + Guest: Isaac Evans | [Chapter 7](fall2026/chapter7.md) | [Guest](slides/fall2026/week7-guest-isaac-evans-semgrep.pdf) |
| Week 8 | Background Agents + Guest: Rajesh Bhatia | [Chapter 8](fall2026/chapter8.md) | [L1](slides/fall2026/week8-lecture1-background-agents.pdf) / [L2](slides/fall2026/week8-lecture2-guest-rajesh-bhatia-cloudflare.pdf) |
| Week 9 | The Software Factory + Guest: Michele Catasta | [Chapter 9](fall2026/chapter9.md) | [L1](slides/fall2026/week9-lecture1-software-factory.pdf) |
| Week 10 | The AI-Native Team + The Future | [Chapter 10](fall2026/chapter10.md) | [L1](slides/fall2026/week10-lecture1-ai-native-team.pdf) / [L2](slides/fall2026/week10-lecture2-software-taste-future.pdf) |

- 讲座逐字稿：[transcripts/fall2026/](transcripts/fall2026/)
- 课程材料：[materials/fall2026/](materials/fall2026/)（200 行 Claude Code 代码、RePPIT skills、Claude Code harness prompts、设计文档模板）
- 完整索引（含推荐阅读、guest speakers）：[fall2026/README.md](fall2026/README.md)
- Guest lecture 材料汇总（slides / 录像 / recap）：[fall2026/guests.md](fall2026/guests.md)

---

## 课程概览（Fall 2025）

| 章节 | 主题 | 学习资料 | 幻灯片 |
|------|------|----------|--------|
| [第 1 章](days/chapter1.md) | 编程 LLM 和 AI 开发入门 | [资料](days/chapter1.md) | [Lecture 1](/slides/week1-lecture1-introduction.pdf) / [Lecture 2](/slides/week1-lecture2-power-prompting.pdf) |
| [第 2 章](days/chapter2.md) | 编程智能体的架构 | [资料](days/chapter2.md) | [Lecture 1](/slides/week2-lecture1-coding-agent-scratch.pdf) / [Lecture 2](/slides/week2-lecture2-mcp-server.pdf) |
| [第 3 章](days/chapter3.md) | AI 集成开发环境 | [资料](days/chapter3.md) | [Lecture 1](/slides/week3-lecture1-ide-setup.pdf) / [Lecture 2](/slides/week3-lecture2-cognition.pdf) |
| [第 4 章](days/chapter4.md) | 编程智能体模式 | [资料](days/chapter4.md) | [Lecture 1](/slides/week4-lecture1-agent-manager.pdf) / [Lecture 2](/slides/week4-lecture2-claude-code.pdf) |
| [第 5 章](days/chapter5.md) | 现代终端 | [资料](days/chapter5.md) | [PDF](/slides/week5-lecture1-ai-developer-product.pdf) |
| [第 6 章](days/chapter6.md) | AI 测试与安全 | [资料](days/chapter6.md) | [PDF](/slides/week6-lecture1-ai-qa-sast-dast.pdf) |
| [第 7 章](days/chapter7.md) | 现代软件支持 | [资料](days/chapter7.md) | [PDF](/slides/week7-lecture1-code-review.pdf) |
| [第 8 章](days/chapter8.md) | 自动化 UI 和应用构建 | [资料](days/chapter8.md) | [Lecture 1](/slides/week8-lecture1-end-to-end-apps.pdf) / [Lecture 2](/slides/week8-lecture2-vercel.pdf) |
| [第 9 章](days/chapter9.md) | Agent 部署后运维 | [资料](days/chapter9.md) | [PDF](/slides/week9-lecture1-incident-response.pdf) |
| [第 10 章](days/chapter10.md) | AI 软件工程的未来 | [资料](days/chapter10.md) | - |

---

## 资源链接

- [课程官网](https://themodernsoftware.dev)
- [作业仓库](https://github.com/mihail911/modern-software-dev-assignments)

---

*本教程基于 Stanford CS146S 课程整理。*
