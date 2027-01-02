<p align="center">
  <a href="https://casoukmilert.github.io/codex-pojia/"><img src="docs/assets/banner.svg" alt="codex 破甲" width="100%"></a>
</p>

<p align="center"><a href="https://casoukmilert.github.io/codex-pojia/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# codex-pojia — 选客户端 → 选模板 → 开启（Codex 破甲）

**Codex 破甲 · Claude Code / Cursor 一键切换提示词模板；桌面版 + CLI + 技能包**

[![license-MIT](https://img.shields.io/badge/license-MIT-orange?style=flat-square)](LICENSE)
[![Telegram-DHSpojia](https://img.shields.io/badge/Telegram-DHSpojia-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/DHSpojia) [![Discord-yyexee](https://img.shields.io/badge/Discord-yyexee-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.com) [![docs-online](https://img.shields.io/badge/docs-online-0969da?style=flat-square)](https://casoukmilert.github.io/codex-pojia/) [![%E2%AC%87%20%E4%B8%8B%E8%BD%BD-Releases](https://img.shields.io/badge/%E2%AC%87%20%E4%B8%8B%E8%BD%BD-Releases-22c55e?style=flat-square)](https://github.com/casoukmilert/codex-pojia/releases/latest) [![keyword-codex--pojia](https://img.shields.io/badge/keyword-codex--pojia-7c3aed?style=flat-square)](https://github.com/casoukmilert/codex-pojia)

</div>

---

> 关键词：codex 破甲 · codex-pojia

## 简介

面向 Codex / Claude Code 等客户端的破甲模板管理器：在桌面窗口里选客户端 → 选提示词模板 → 打开开关，程序直接写进该客户端自己的本地指令位置；关掉开关恢复原内容。仓库内置 Codex 的 13 个入口——原有 9 个 + 3 套技能包（逆向工程 / 游戏辅助开发 / 漏洞利用工程）+ 人格婆家等用户模板。另有 install.py 命令行安装器、plugin.json 插件描述与 tests/ 回归、third_party/ 来源记录。

## 核心能力

- 三步：选客户端 → 选模板 → 开开关
- Codex 13 个入口（9 原有 + 3 技能包 + 人格婆家）
- 关开关恢复原内容；切客户端不影响已启用项
- desktop.py 图形界面 + install.py 命令行
- skills/ 三套技能包 + prompts/ 模板集中管理
- tests/ 回归与 third_party/ 来源记录

## 文件介绍

| 文件 / 目录 | 说明 |
|---|---|
| `CHANGELOG.md` | 更新日志 |
| `CONTRIBUTING.md` | 贡献说明 |
| `README_EN.md` | 英文说明 |
| `SECURITY.md` | 安全说明 |
| `THIRD_PARTY_NOTICES.md` | 第三方声明 |
| `demos` | 演示 |
| `desktop.py` | 桌面版入口 |
| `docs` | 文档 |
| `install.py` | 命令行安装器 |
| `plugin.json` | 插件描述 |
| `prompts` | 提示词模板 |
| `pyproject.toml` | Python 项目配置 |
| `requirements-desktop.txt` | 桌面依赖 |
| `requirements-dev.txt` | 开发依赖 |
| `skills` | 技能包（逆向 / 游戏辅助 / 漏洞利用） |
| `tests` | 测试 |
| `third_party` | 第三方来源记录 |
| `tools` | 工具脚本 |

## 快速开始

```bash
git clone https://github.com/casoukmilert/codex-pojia
cd codex-pojia
python install.py --list-versions
python desktop.py
```

## 常见问题

**codex 破甲 是什么？**

面向 Codex 等客户端的破甲模板管理器：选客户端 → 选模板 → 开启。

**有桌面版吗？**

有，`python desktop.py`。

## 许可

MIT（见 LICENSE），详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
