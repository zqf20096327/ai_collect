<p align="center">
  <a href="https://binkljinokef.github.io/claude-code-skills/"><img src="docs/assets/banner.svg" alt="claude code skills" width="100%"></a>
</p>

<p align="center"><a href="https://binkljinokef.github.io/claude-code-skills/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# claude code skills · 短剧 / 漫剧创作技能包（12 个技能）

**一个 Claude Code skills 包：从点子或原著 → 分集剧本 → 分镜 → 图片/视频提示词 → 成片** —— 12 个可组合技能，覆盖短剧创作全流程。

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Skills](https://img.shields.io/badge/Skills-12-081431?style=flat-square)](#技能一览)
[![keyword](https://img.shields.io/badge/keyword-claude--code--skills-7c3aed?style=flat-square)](https://github.com/binkljinokef/claude-code-skills)

</div>

---

## 它是什么

面向编剧、漫剧工作室与编导的 **Claude Code skills** 集合：12 个 `skills/short-drama-*/SKILL.md`，
按创作流程串联，可单独调用也可全链路跑。

## 技能一览

| 技能 | 作用 |
|---|---|
| `short-drama` | 总控：全流程串联 |
| `short-drama-develop` | 从点子/原著开发故事 |
| `short-drama-novel-analyze` | 原著小说拆解 |
| `short-drama-breakdown` | 分集拆解 |
| `short-drama-write` | 分集剧本写作 |
| `short-drama-storyboard` | 分镜脚本 |
| `short-drama-image-prompts` | 图片提示词 |
| `short-drama-video-prompts` | 视频提示词 |
| `short-drama-assets` | 资产清单 |
| `short-drama-produce` | 制作流程 |
| `short-drama-edit` | 剪辑脚本 |
| `short-drama-review` | 审稿/质检 |

## 快速开始

```bash
git clone https://github.com/binkljinokef/claude-code-skills
cd claude-code-skills

# 把 skills/ 放入 Claude Code 的 skills 目录，或在仓库里直接调用
ls skills/

# 例：在 Claude Code 中说「用 short-drama 帮我把这个点子做成 3 集短剧」
```

## 目录

| 路径 | 作用 |
|---|---|
| `skills/` | 12 个短剧技能（SKILL.md） |
| `src/` · `tools/` | 技能打包/校验工具 |
| `evaluations/` · `tests/` | 评测与测试 |
| `docs/` · `examples/` | 文档与示例 |

## 常见问题

**claude code skills 怎么用？** — 克隆后把 `skills/short-drama*` 放入 Claude Code 的 skills 目录，直接说需求即可。

**有多少个技能？** — 12 个，覆盖故事开发、小说拆解、分集、剧本、分镜、提示词、资产、制作、剪辑、审稿。

## 许可

MIT，见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
