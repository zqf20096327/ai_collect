<p align="center">
  <a href="https://casoukmilert.github.io/chatgpt-prompts/"><img src="docs/assets/banner.svg" alt="ChatGPT提示词" width="100%"></a>
</p>

<p align="center"><a href="https://casoukmilert.github.io/chatgpt-prompts/"><b>⬆ 在线浏览 · Live Demo</b></a></p>

<div align="center">

# ChatGPT提示词 · ChatGPT Prompts

**5,785 条中文 AI 提示词：按主题探索、快速搜索、复制即用** — 11 大类 · 79 个细分主题 · 中英双语 · 无需登录（纯静态站，可一键部署）

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![keyword](https://img.shields.io/badge/keyword-chatgpt--prompts-7c3aed?style=flat-square)](https://github.com/casoukmilert/chatgpt-prompts)

</div>

---

## 它是什么

一个免费开源的中文 AI 绘画提示词库：把适用于 Midjourney、Stable Diffusion、Flux、ChatGPT、Gemini、即梦、可灵、豆包、海螺等工具的提示词整理成**可搜索、可筛选、可收藏**的作品集，并附生成效果图。

站点是纯静态架构：无需注册、无账号，收藏/备注/使用记录保存在浏览器本地。

## 功能

- **11 大类、79 个细分主题**：实时条数，桌/平板/手机自适应
- **快速搜索**：模糊匹配、标签、ID、拼音首字母（如 `sbpk` → 赛博朋克）
- **组合筛选**：分类 / 媒介 / 风格 / 色调；只看收藏、已备注、已用过
- **多种浏览**：瀑布流 / 列表，按最新 / 最热 / 随机
- **收藏与备注**：存浏览器本地
- **中英双语界面**
- **纯静态**：`chatgpt-prompts-unified/` 直接丢到任何静态托管

## 快速开始

```bash
git clone https://github.com/casoukmilert/chatgpt-prompts
cd chatgpt-prompts
cd chatgpt-prompts-unified
python -m http.server 8000
# 打开 http://127.0.0.1:8000/
```

部署：把 `chatgpt-prompts-unified/` 整个目录上传到 GitHub Pages / Cloudflare Pages / 任意静态托管即可。

## 目录

| 路径 | 作用 |
|---|---|
| `chatgpt-prompts-unified/` | 纯静态站点（index / gallery / detail / search / favorites …） |
| `chatgpt-prompts-unified/data/` | 提示词数据（分片 JSON：prompts.part1-3、list.part1-3、categories、pinyin、meta） |
| `chatgpt-prompts-unified/userscript/` | 浏览器油猴脚本 |
| `chatgpt-prompts-unified/tools/` | 构建/校验脚本（拼音、版本、i18n） |

## 常见问题

**ChatGPT提示词 有多少条？** — 5,785 条，11 大类、79 个细分主题。

**要 API Key 吗？** — 不用，纯静态、纯前端搜索。

**怎么部署自己的？** — 把 `chatgpt-prompts-unified/` 上传到任意静态托管即可。

## 许可

MIT，见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
