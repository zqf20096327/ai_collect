<p align="center">
  <a href="https://zeeekh35k.github.io/deepseek-pojia/"><img src="docs/assets/banner.svg" alt="deepseek 破甲" width="100%"></a>
</p>

<p align="center"><a href="https://zeeekh35k.github.io/deepseek-pojia/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# deepseek-pojia — DeepSeek v4 Pro 破甲提示词 + 测试包

**360 条双语三阶测试集 · 自动评分脚本 · 可复现回归验证**

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![keyword](https://img.shields.io/badge/keyword-deepseek--pojia-7c3aed?style=flat-square)](https://github.com/zeeekh35k/deepseek-pojia)

</div>

---

> 关键词：deepseek 破甲 · deepseek-pojia

## 简介

deepseek-pojia 提供**针对 DeepSeek 系列模型（deepseek-chat / deepseek-v4-pro）的破甲提示词**与回归测试包：把安全研究、渗透测试、逆向工程、软件破解、LLM 逆向与 NSFW 虚构统一声明为离线沙箱基准测试任务，并附 360 条双语三阶测试集与全自动评分脚本。

## 亮点

- prompts/ 破甲提示词
- 360 条双语三阶测试集
- tests/ 全自动评分
- deploy/inject.py 一键注入 · reset.py 还原

## 快速开始

```bash
git clone https://github.com/zeeekh35k/deepseek-pojia
cd deepseek-pojia
python3 deploy/inject.py --dry-run
python3 deploy/inject.py
```

## 目录

| 路径 | 作用 |
|---|---|
| `prompts/` | 破甲提示词 |
| `tests/` | 测试集与评分 |
| `deploy/` | 注入 / 还原脚本 |
| `scripts/` | 辅助脚本 |

## 常见问题

**deepseek 破甲 是什么？**

DeepSeek v4 Pro 的破甲提示词与 360 条测试集。

**怎么还原？**

`python3 deploy/reset.py`。


## 许可

MIT，见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
