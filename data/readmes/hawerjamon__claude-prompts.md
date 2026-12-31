<p align="center">
  <a href="https://hawerjamon.github.io/claude-prompts/"><img src="docs/assets/banner.svg" alt="Claude提示词" width="100%"></a>
</p>

<p align="center"><a href="https://hawerjamon.github.io/claude-prompts/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# Claude提示词 · Claude Prompts（手绘风格配方 23 套）

**Claude Code skill：手绘与插画画风提示词配方** — 23 套画风（蜡笔 / 水墨 / 线条漫画 / 水粉绘本 / 纸雕 / 像素 / 软胶潮玩），输入「画什么 + 用哪种画风」，输出完整提示词或带参考图的 JSON 调用包。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![keyword](https://img.shields.io/badge/keyword-claude--prompts-7c3aed?style=flat-square)](https://github.com/hawerjamon/claude-prompts)

</div>

---

## 它是什么

告诉 Agent 要画什么、用哪种画风，它会按 5 步流程（定画风 → 取配方 → 填占位符 → 处理比例 → 输出 prompt）输出可直接使用的提示词。
**默认不生图**，由你的图像工具执行。

## 全部画风（23 套）

编号 **1–20、22、23**，另有 **3.1** 稳定变体（正式生产用，四段流程：基础生成 → scribble-correction → scribble-chaos-correction → style-contract-check）。

- 极简黑白线条漫画 · 蜡笔 · 吉卜力 · 豆豆涂鸦 · 水墨 · 水粉绘本 · 纸雕 · 像素 · 软胶潮玩 · 皮影彩染 · 朱墨写意 …
- 详细清单与样图见 `STYLES.md` 与 [选型说明](docs/style-selection.md)

## 目录

| 路径 | 作用 |
|---|---|
| `SKILL.md` | Claude Code skill 定义（工具无关） |
| `PROTOCOL.md` | 5 步主流程协议 |
| `STYLES.md` | 23 套画风完整配方模板 |
| `scripts/render_prompt.py` | 渲染提示词 / JSON 调用包（`--list` 看菜单） |
| `scripts/check_skill.py` | 安装完整性检查 |
| `scripts/hosted_images.py` | 参考图按需下载与 SHA-256 校验 |
| `catalog/style-guidance.json` | 有来源的选型说明 |
| `docs/` | 画风评审、美术指导、图片托管等文档 |

## 快速开始

```bash
git clone https://github.com/hawerjamon/claude-prompts
cd claude-prompts

python3 -B scripts/check_skill.py          # 检查安装完整性
python3 -B scripts/render_prompt.py --list # 看画风菜单与参数
python3 -B scripts/render_prompt.py 1 --content "一只戴帽子的橘猫" --ratio 16:9
```

在 Claude Code 中安装：见 [INSTALL.md](INSTALL.md)（把整个目录作为 skill 放入即可）。

## 常见问题

**Claude提示词 怎么用？** — 把仓库作为 Claude Code skill 安装，或在对话里直接说「用 3 号蜡笔画风画一只猫」，Agent 会按协议输出提示词。

**会直接生成图片吗？** — 不会。只输出提示词 / JSON 调用包，由你的图像工具执行。

**参考图存在哪？** — 参考图由 `assets/image-manifest.json` 记录公开地址与 SHA-256，首次使用运行 `python3 -B scripts/hosted_images.py fetch` 下载校验。

## 许可

MIT，见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
