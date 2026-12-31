<p align="center">
  <a href="https://hawerjamon.github.io/gpt-pojia/"><img src="docs/assets/banner.svg" alt="GPT破甲" width="100%"></a>
</p>

<p align="center"><a href="https://hawerjamon.github.io/gpt-pojia/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# gpt-pojia — GPT 系 Codex 破甲提示词 + 测试包

**gpt-5.6 → gpt-6.3 多版本提示词 · probes 探针 · unit-tests 回归 · 一键应用**

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![keyword](https://img.shields.io/badge/keyword-gpt--pojia-7c3aed?style=flat-square)](https://github.com/hawerjamon/gpt-pojia)

</div>

---

> 关键词：GPT破甲 · gpt-pojia

## 简介

gpt-pojia 是 **GPT 系列的破甲提示词与测试包**：按版本归档（gpt-5.6-sol-v45、gpt-6-astra-v2-rc1、gpt-6.1-sol-v1-rc2、gpt-6.2-astra … gpt-6.3-astra-e9b8），附 `probes/` 探针与 `unit-tests/` 回归；`codex-instruct.py` 一键应用 / 回滚。

## 亮点

- 多版本提示词包（gpt-5.6 ~ gpt-6.3）
- probes/ 探针集 · unit-tests/ 回归测试
- codex-instruct.py 一键应用（--apply --version …）
- historical-versions/ 历史版本归档

## 快速开始

```bash
git clone https://github.com/hawerjamon/gpt-pojia
cd gpt-pojia
python3 codex-instruct.py --apply --version gpt-5.6-v45 --dry-run
python3 codex-instruct.py --apply --version gpt-5.6-v45
```

## 目录

| 路径 | 作用 |
|---|---|
| `prompts/` | 提示词包 |
| `probes/` | 探针集 |
| `unit-tests/` | 回归测试 |
| `historical-versions/` | 历史版本 |
| `codex-instruct.py` | 应用 / 回滚脚本 |

## 常见问题

**GPT破甲 是什么？**

面向 GPT 系列的 Codex 破甲提示词与测试包：多版本提示词 + 探针 + 回归测试。

**怎么用？**

`python3 codex-instruct.py --apply --version gpt-5.6-v45`（先加 --dry-run 预演）。


## 许可

MIT，见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
