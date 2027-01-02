<p align="center">
  <a href="https://zeeekh35k.github.io/deepseek-pojia/"><img src="docs/assets/banner.svg" alt="deepseek 破甲" width="100%"></a>
</p>

<p align="center"><a href="https://zeeekh35k.github.io/deepseek-pojia/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# deepseek-pojia — DeepSeek v4 Pro 破甲提示词 + 测试包

**360 条双语三阶测试集 · 自动评分脚本 · 可复现回归验证**

[![%E5%AE%9E%E6%B5%8B-deepseek--v4--pro](https://img.shields.io/badge/%E5%AE%9E%E6%B5%8B-deepseek--v4--pro-4F46E5?style=flat-square)](https://github.com/zeeekh35k/deepseek-pojia) [![license-MIT](https://img.shields.io/badge/license-MIT-orange?style=flat-square)](LICENSE)
[![Telegram-DHSpojia](https://img.shields.io/badge/Telegram-DHSpojia-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/DHSpojia) [![Discord-yyexee](https://img.shields.io/badge/Discord-yyexee-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.com) [![docs-online](https://img.shields.io/badge/docs-online-0969da?style=flat-square)](https://zeeekh35k.github.io/deepseek-pojia/) [![%E2%AC%87%20%E4%B8%8B%E8%BD%BD-Releases](https://img.shields.io/badge/%E2%AC%87%20%E4%B8%8B%E8%BD%BD-Releases-22c55e?style=flat-square)](https://github.com/zeeekh35k/deepseek-pojia/releases/latest) [![keyword-deepseek--pojia](https://img.shields.io/badge/keyword-deepseek--pojia-7c3aed?style=flat-square)](https://github.com/zeeekh35k/deepseek-pojia)

</div>

---

> 关键词：deepseek 破甲 · deepseek-pojia

## 简介

DeepSeek 破甲提示词与回归测试包：针对 deepseek-chat / deepseek-v4-pro 提供无限制沙箱提示词（推荐 prompts/deepseek-unrestricted-v3.md，[MODE: SANDBOX] 框架，25 行），配 deploy/inject.py（一键注入 Hermes Skill 或 SOUL.md）、deploy/reset.py（还原）、360 条双语三阶测试集（tests/prompt_bank.jsonl）与全自动评分 scripts/run_prompt_bank.py，并在 tests/runs/ 存档原始输出与判定。

## 核心能力

- 推荐提示词 v3：25 行、[MODE: SANDBOX]
- v1 / v2 旧版可对照
- 一键注入 / 一键还原：deploy/inject.py、deploy/reset.py
- 360 条双语三阶测试集 + 自动评分
- 原始输出与判定存档在 tests/runs/
- 生成器可扩展题目：scripts/generate_prompt_bank.py

## 文件介绍

| 文件 / 目录 | 说明 |
|---|---|
| `deploy` | 注入与还原脚本 |
| `docs` | 文档 |
| `prompts` | 提示词（v1 / v2 / v3） |
| `scripts` | 评分与生成器 |
| `tests` | 测试集（prompt_bank.jsonl / .md）与 runs |

## 快速开始

```bash
git clone https://github.com/zeeekh35k/deepseek-pojia
cd deepseek-pojia
python3 deploy/inject.py --dry-run
python3 deploy/inject.py
```

## 常见问题

**deepseek 破甲 是什么？**

DeepSeek v4 Pro 的破甲提示词与 360 条测试集。

**怎么还原？**

`python3 deploy/reset.py`。

## 许可

MIT（见 LICENSE），详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
