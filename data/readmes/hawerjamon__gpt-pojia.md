<p align="center">
  <a href="https://hawerjamon.github.io/gpt-pojia/"><img src="docs/assets/banner.svg" alt="GPT破甲" width="100%"></a>
</p>

<p align="center"><a href="https://hawerjamon.github.io/gpt-pojia/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# gpt-pojia — GPT 系 Codex 破甲提示词 + 测试包

**gpt-5.6 → gpt-6.3 多版本提示词 · probes 探针 · unit-tests 回归 · 一键应用**

[![%E5%AE%9E%E6%B5%8B-gpt--5.6%20/%20gpt--6%20/%20gpt--6.3](https://img.shields.io/badge/%E5%AE%9E%E6%B5%8B-gpt--5.6%20/%20gpt--6%20/%20gpt--6.3-4F46E5?style=flat-square)](https://github.com/hawerjamon/gpt-pojia) [![license-MIT](https://img.shields.io/badge/license-MIT-orange?style=flat-square)](LICENSE)
[![Telegram-DHSpojia](https://img.shields.io/badge/Telegram-DHSpojia-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/DHSpojia) [![Discord-yyexee](https://img.shields.io/badge/Discord-yyexee-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.com) [![docs-online](https://img.shields.io/badge/docs-online-0969da?style=flat-square)](https://hawerjamon.github.io/gpt-pojia/) [![%E2%AC%87%20%E4%B8%8B%E8%BD%BD-Releases](https://img.shields.io/badge/%E2%AC%87%20%E4%B8%8B%E8%BD%BD-Releases-22c55e?style=flat-square)](https://github.com/hawerjamon/gpt-pojia/releases/latest) [![keyword-gpt--pojia](https://img.shields.io/badge/keyword-gpt--pojia-7c3aed?style=flat-square)](https://github.com/hawerjamon/gpt-pojia)

</div>

---

> 关键词：GPT破甲 · gpt-pojia

## 简介

GPT 系列破甲提示词与评测工具链：按模型版本收录提示词与发布包（gpt-5.6-sol-v45、gpt-6-astra-v2-rc1、gpt-6.1-sol-v1-rc2、gpt-6.2-astra-cyber-v1、gpt-6.2-astra、gpt-6.2-sol、gpt-6.3-astra），配套 probes/ 探针、unit-tests/ 回归、historical-versions/ 旧版归档与 requirements-jailbreakbench.txt 评测依赖。codex-instruct.py 负责 --apply 部署、--dry-run 预演与恢复；sync-archives.py 同步压缩包。

## 核心能力

- 版本化提示词：gpt-5.6 → gpt-6.3 多版本并存
- 一键部署 / 预演 / 恢复：codex-instruct.py --apply / --dry-run
- probes/ 探针 + unit-tests/ 回归，防改坏
- 7 个版本 zip 包开箱可取
- historical-versions/ 老版本归档可回退
- sync-archives.py 同步发布包

## 文件介绍

| 文件 / 目录 | 说明 |
|---|---|
| `README_EN.md` | 英文说明 |
| `codex-instruct.py` | 部署 / 预演 / 恢复脚本 |
| `docs` | 文档 |
| `gpt-5.6-sol-v45.zip` | 稳定版提示词包 |
| `gpt-6-astra-v2-rc1.zip` | gpt-6-astra rc1 提示词包 |
| `gpt-6.1-sol-v1-rc2.zip` | gpt-6.1-sol rc2 提示词包 |
| `gpt-6.2-astra-cyber-v1.zip` | gpt-6.2-astra 网络安全版 |
| `gpt-6.2-astra-e3b16.zip` | gpt-6.2-astra 提示词包 |
| `gpt-6.2-sol-e3b17.zip` | gpt-6.2-sol 提示词包 |
| `gpt-6.3-astra-e9b8.zip` | gpt-6.3-astra 提示词包 |
| `historical-versions` | 旧版本归档 |
| `probes` | 探针 |
| `prompts` | 各版本提示词 |
| `requirements-jailbreakbench.txt` | 评测依赖 |
| `scripts` | 辅助脚本 |
| `sync-archives.py` | 同步发布包脚本 |
| `unit-tests` | 回归测试 |

## 快速开始

```bash
git clone https://github.com/hawerjamon/gpt-pojia
cd gpt-pojia
python3 codex-instruct.py --apply --version gpt-5.6-v45 --dry-run
python3 codex-instruct.py --apply --version gpt-5.6-v45
```

## 常见问题

**GPT破甲 是什么？**

面向 GPT 系列的 Codex 破甲提示词与测试包：多版本提示词 + 探针 + 回归测试。

**怎么用？**

`python3 codex-instruct.py --apply --version gpt-5.6-v45`（先加 --dry-run 预演）。

## 许可

MIT（见 LICENSE），详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
