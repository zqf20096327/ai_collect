<p align="center">
  <a href="https://casoukmilert.github.io/ponytail/"><img src="docs/assets/banner.svg" alt="ponytail" width="100%"></a>
</p>

<p align="center"><a href="https://casoukmilert.github.io/ponytail/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# ponytail · 让 AI Agent 像「最懒的资深开发」

**Makes your AI agent think like the laziest senior dev in the room.** — 一句话：最好的代码是你没写的代码。一个 `SKILL.md` 提示词 + 20 个 Agent 插件（Claude Code / Codex / Cursor / Gemini / OpenCode…）。

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![keyword](https://img.shields.io/badge/keyword-ponytail-7c3aed?style=flat-square)](https://github.com/casoukmilert/ponytail)

</div>

---

## 它是什么

Ponytail 是**一条提示词**（`skills/ponytail/SKILL.md`）：让 AI Agent 在写代码前先停下来问「这真的需要写吗」，
能用一行就不写三行，能删就不加，先走「最懒的资深开发」阶梯——**少写代码、少花 token、少坑**。

## 命令

| 命令 | 作用 |
|---|---|
| `/ponytail [lite \| full \| ultra \| off]` | 设置强度 / 关闭 |
| `/ponytail-review` | 按「会被半夜叫起来的资深开发」标准审当前 diff |
| `/ponytail-audit` | 对整个仓库做同样审查，按重要性排序 |
| `/ponytail-debt` | 收集 `shortcut:` 注释变成债务台账 |
| `/ponytail-gain` | 看量化战报（更少代码 / 更少成本 / 更快） |
| `/ponytail-task-to-pr` | 把任务（ticket / issue / 文本）做成 GitHub PR 再审 |
| `/ponytail-help` | 命令速查 |

## 安装

```bash
# Claude Code
/plugin marketplace add casoukmilert/ponytail
/plugin install ponytail@ponytail

# Codex
codex plugin marketplace add casoukmilert/ponytail
codex plugin add ponytail@ponytail
```

其它 Agent：把 `AGENTS.md` 复制进项目，或让 Agent 安装 `skills/ponytail/SKILL.md`。
仓库里还带 `.claude-plugin` / `.codex-plugin` / `.cursor` / `.gemini` / `.opencode` 等 20 个 Agent 的插件清单。

## 目录

| 路径 | 作用 |
|---|---|
| `skills/ponytail/SKILL.md` | 核心提示词 |
| `AGENTS.md` | 通用 Agent 入口 |
| `.claude-plugin/` · `.codex-plugin/` 等 | 各 Agent 插件清单（20 个） |
| `assets/` | 图片与 banner |
| `docs/` | 文档 |

## 常见问题

**ponytail 是什么？** — 一条让 AI Agent「像最懒的资深开发」的提示词/技能：能不写就不写。

**怎么装？** — Claude Code：`/plugin marketplace add casoukmilert/ponytail` 后 `/plugin install ponytail@ponytail`；其它 Agent 复制 `AGENTS.md` 或装 `skills/ponytail/SKILL.md`。

**会降低代码质量吗？** — 不会；它要求先过「最懒的资深开发阶梯」，再决定写多少。

## 许可

MIT，见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
