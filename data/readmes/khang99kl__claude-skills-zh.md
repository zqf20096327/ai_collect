<p align="center">
  <a href="https://khang99kl.github.io/claude-skills-zh/"><img src="docs/assets/banner.svg" alt="claude skills 中文" width="100%"></a>
</p>

<p align="center"><a href="https://khang99kl.github.io/claude-skills-zh/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# claude skills 中文 · Claude Code Skills 中文精选集

**24 个原创中文 Agent Skills** — 英文 Skill 本地化 / 中文极简省 Token / 防过度工程 / 代码审查 / 文档与 README / 测试 / 安全 / 性能 / CI/CD / Git 工作流；中文说明，安装即用。

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Skills](https://img.shields.io/badge/skills-24-green.svg)](#技能清单)
[![keyword](https://img.shields.io/badge/keyword-claude--skills--zh-7c3aed?style=flat-square)](https://github.com/khang99kl/claude-skills-zh)

</div>

---

## 它是什么

面向中文开发者的 Claude Code Skills 精选集：**24 个原创中文技能**（`skills/*/SKILL.md`），兼容 Claude Code / Codex / Cursor / Gemini CLI 等支持 Agent Skill 的工具。

## 技能清单

| 类别 | 技能 |
|---|---|
| 中文体验 | `zh-code-reviewer` 中文代码审查 · `zh-docgen` 中文文档生成 · `zh-readme` 中文 README · `zh-concise-mode` 中文极简省 Token · `zh-anti-overengineering` 防过度工程 |
| 本地化 | `skill-translator` 英文 Skill 本地化与安全预检 |
| 质量 | `test-generator` 单测生成 · `api-tester` API 测试 · `refactor-advisor` 重构建议 · `perf-profiler` 性能分析 · `error-translator` 报错翻译 · `log-analyzer` 日志分析 |
| 安全/依赖 | `security-audit` 源码安全审计 · `dep-auditor` 依赖审计 · `env-manager` 环境变量管理 |
| 工程流 | `git-workflow` · `github-actions-gen` CI/CD · `db-migrator` 数据库迁移 · `i18n-helper` 国际化 · `changelog-gen` 变更日志 · `ds-mapper` 项目结构地图 · `eslint-fix` · `skill-curator` 技能收录评估 · `ai-video-producer` AI 视频制作 |

## 快速开始

```bash
git clone https://github.com/khang99kl/claude-skills-zh
cd claude-skills-zh

# 浏览全部技能
ls skills/

# 用 Claude Code 的插件市场安装（含 .claude-plugin 清单）
# 或在 Claude Code 里直接把某个 skill 目录加入
```

在 Claude Code 中安装插件：

```bash
claude plugin marketplace add https://github.com/khang99kl/claude-skills-zh
claude plugin install zh-skills@claude-skills-zh
```

## 目录

| 路径 | 作用 |
|---|---|
| `skills/*/SKILL.md` | 24 个原创中文技能定义 |
| `.claude-plugin/plugin.json` | 插件清单（名称 / 版本 / 描述） |
| `.claude-plugin/marketplace.json` | 市场清单 |
| `scripts/` | README 审计 / 站点同步 / social preview 生成脚本 |

## 常见问题

**claude skills 中文怎么装？** — 用 `claude plugin marketplace add https://github.com/khang99kl/claude-skills-zh` 后 `claude plugin install zh-skills@claude-skills-zh`，或直接把 `skills/<name>/SKILL.md` 放进你的 skills 目录。

**有哪些技能？** — 见上面清单：中文审查、中文文档、省 Token、本地化、测试、安全、性能、CI/CD、Git 工作流等 24 个。

## 许可

MIT，见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
