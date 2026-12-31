<p align="center">
  <a href="https://vunokfertoas.github.io/gemini-prompts/"><img src="docs/assets/banner.svg" alt="Gemini提示词" width="100%"></a>
</p>

<p align="center"><a href="https://vunokfertoas.github.io/gemini-prompts/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# Gemini提示词 · Gemini Prompts

**Gemini 视频 / 代码生成提示词技能包** — 参考视频逆向取证、分镜拆解、双语提示词蓝图、纯代码 1080p60 动画导演 SOP；零依赖本地分析脚本 + 6 语种交互报告。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![keyword](https://img.shields.io/badge/keyword-gemini--prompts-7c3aed?style=flat-square)](https://github.com/vunokfertoas/gemini-prompts)

</div>

---

## 它是什么

一套面向 Gemini（也兼容 Claude / GPT / Codex / Antigravity / Gemini CLI / Cursor）的**视频与代码生成提示词技能包**：

- 参考视频逐镜拆解、逆向取证、提示词反推
- 3 级省 Token 的拆片档案规范（`DOSSIER.md`）
- 高保真复刻工程标准 + 双语提示词蓝图
- 8 赛道开源视频生态离线精选 + GitHub 实时检索工具
- 纯代码 1080p60 有声视频自主导演 SOP

## 内容

| 目录 | 内容 |
|---|---|
| `guides/` | 7 篇实战指南：取证流程 / 视觉与音频 / dossier 与提示词反推 / 生产保真标准 / 双语提示词蓝图 / 代码视频导演 SOP / 开源视频生态 |
| `scripts/` | `video_analyzer.py`（取证/档案/时间线）、`analyzer_forensics.py`、`analyzer_render.py`、`skill_finder.py`（生态检索） |
| `data/` | `analyzer_i18n.json`、`ecosystem_index.json` |
| `i18n/` | README 英 / 西 / 日 / 俄 / 繁中 版本 |
| `SKILL.md` | Agent Skill 定义（Claude Code / Codex / Gemini CLI 通用） |

## 快速开始

需要 Python 3（仅标准库）与 `ffmpeg` / `ffprobe`。

```bash
git clone https://github.com/vunokfertoas/gemini-prompts
cd gemini-prompts

# 分析参考视频：取证 + 拆镜 + dossier
python3 scripts/video_analyzer.py analyze ref.mp4 -o out/ref --lang zh-CN

# 生成摘要（6 语种）
python3 scripts/video_analyzer.py digest out/ref --lang en

# 局部抽帧检查
python3 scripts/video_analyzer.py inspect-window ref.mp4 -o out/ref --start 5.0 --end 7.0 --step 0.1 --speed 0.25

# 导出可交互 HTML / PDF 报告
python3 scripts/video_analyzer.py assemble out/ref
python3 scripts/video_analyzer.py export-pdf out/ref

# 开源视频生态检索
python3 scripts/skill_finder.py --stats --lang zh-CN
python3 scripts/skill_finder.py --live -q "remotion video agent skill" --min-stars 50 --lang en
```

## 常见问题

**Gemini 能用吗？** — 能。`SKILL.md` 为通用 Agent Skill 格式，Gemini CLI / Antigravity / Claude Code / Codex 都可用。

**要装依赖吗？** — 分析脚本只用 Python 标准库；外部只需 `ffmpeg` / `ffprobe`。

**提示词反推怎么做？** — 看 `guides/03-dossier-and-prompt-reverse-guide.md` 与 `guides/05-bilingual-prompt-blueprints.md`。

## 许可

MIT，见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
