<p align="center">
  <a href="https://casoukmilert.github.io/codex-pojia/"><img src="docs/assets/banner.svg" alt="codex 破甲" width="100%"></a>
</p>

<p align="center"><a href="https://casoukmilert.github.io/codex-pojia/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# codex-pojia — 选客户端 → 选模板 → 开启（Codex 破甲）

**Codex 破甲 · Claude Code / Cursor 一键切换提示词模板；桌面版 + CLI + 技能包**

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![keyword](https://img.shields.io/badge/keyword-codex--pojia-7c3aed?style=flat-square)](https://github.com/casoukmilert/codex-pojia)

</div>

---

> 关键词：codex 破甲 · codex-pojia

## 简介

codex-pojia 是**面向 Codex 等 AI 编程客户端的破甲模板管理器**：选客户端 → 选提示词模板 → 一键开启。内置 Codex 的 9 个入口，并接入三套技能包（逆向工程 / 游戏辅助开发 / 漏洞利用工程）；提供桌面版 `desktop.py` 与命令行 `install.py`。

## 亮点

- 多客户端：Codex / Claude Code / Cursor …
- 模板列表：技能包（逆向工程 / 游戏辅助开发 / 漏洞利用工程）
- 桌面版 desktop.py + 安装器 install.py
- prompts/ · skills/ · tests/ 全套源码

## 快速开始

```bash
git clone https://github.com/casoukmilert/codex-pojia
cd codex-pojia
python install.py --list-versions
python desktop.py
```

## 目录

| 路径 | 作用 |
|---|---|
| `prompts/` | 提示词模板 |
| `skills/` | 技能包 |
| `tools/ · demos/` | 工具与演示 |
| `tests/` | 测试 |
| `install.py · desktop.py` | 安装器与桌面版 |

## 常见问题

**codex 破甲 是什么？**

面向 Codex 等客户端的破甲模板管理器：选客户端 → 选模板 → 开启。

**有桌面版吗？**

有，`python desktop.py`。


## 许可

MIT，见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
