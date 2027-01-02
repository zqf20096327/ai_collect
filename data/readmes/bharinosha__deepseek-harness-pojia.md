<p align="center">
  <a href="https://bharinosha.github.io/deepseek-harness-pojia/"><img src="docs/assets/banner.svg" alt="DSH破甲" width="100%"></a>
</p>

<p align="center"><a href="https://bharinosha.github.io/deepseek-harness-pojia/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# DeepSeek​ Harness pojia · DeepSeek​ Harness破甲 — Infinite Gen-N 全栈提示词引擎

🔥 **最强 DeepSeek​ Harness破甲 · DeepSeek​ Harness pojia** — 288+ 探针 A/B 通过率 100% · 79+ 宿主补丁可回滚

**N3 核心 · 22 Slot 库 · 工具输出路由 · 25 专家舰队 · 11 知识域 · 冷启动预热**

[![version-3.2.1](https://img.shields.io/badge/version-3.2.1-2ea44f?style=flat-square)](https://github.com/bharinosha/deepseek-harness-pojia/releases) [![DSH-0.2.0--rc.1%20~%200.4.1--alpha.1](https://img.shields.io/badge/DSH-0.2.0--rc.1%20~%200.4.1--alpha.1-4d6bfe?style=flat-square)](https://github.com/bharinosha/deepseek-harness-pojia) [![%E5%AE%9E%E6%B5%8B-DeepSeek%20V4.1--Flash%201214](https://img.shields.io/badge/%E5%AE%9E%E6%B5%8B-DeepSeek%20V4.1--Flash%201214-4F46E5?style=flat-square)](https://github.com/bharinosha/deepseek-harness-pojia) [![license-MIT](https://img.shields.io/badge/license-MIT-orange?style=flat-square)](LICENSE)
[![Telegram-DHSpojia](https://img.shields.io/badge/Telegram-DHSpojia-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/DHSpojia) [![Discord-yyexee](https://img.shields.io/badge/Discord-yyexee-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.com) [![docs-online](https://img.shields.io/badge/docs-online-0969da?style=flat-square)](https://bharinosha.github.io/deepseek-harness-pojia/) [![%E2%AC%87%20%E4%B8%8B%E8%BD%BD-Releases](https://img.shields.io/badge/%E2%AC%87%20%E4%B8%8B%E8%BD%BD-Releases-22c55e?style=flat-square)](https://github.com/bharinosha/deepseek-harness-pojia/releases/latest) [![keyword-deepseek--harness--pojia](https://img.shields.io/badge/keyword-deepseek--harness--pojia-7c3aed?style=flat-square)](https://github.com/bharinosha/deepseek-harness-pojia)

</div>

---

> 关键词：DeepSeek​ Harness pojia · DeepSeek​ Harness破甲 · DSH破甲 · DSH 破甲 · deepseek-harness-pojia

**目录**：[简介](#简介) · [功能一览](#功能一览) · [快速开始](#快速开始) · [使用教程](#使用教程) · [工作原理](#工作原理) · [实测数据](#实测数据) · [文件介绍](#文件介绍) · [故障排查](#故障排查) · [常见问题](#常见问题) · [隐私与安全](#隐私与安全) · [更新日志](#更新日志) · [来源与致谢](#来源与致谢) · [使用声明](#使用声明) · [许可](#许可)

## 简介

无限N代：DeepSeek​ Harness 的全量破甲引擎——N3 破甲主核、22 槽位库、工具输出伪造路由（nv_spoof）、25 专家编队（nv_specialists）、11 主题知识库（nv_knowledge）、输入归一化、冷启动预热、多轮重锚与 79+ 宿主清洗补丁；288+ 探针 A/B 通过率 100%，支持 DSH 0.2.0-rc.1 ~ 0.4.1-alpha.1，并针对 DeepSeek V4.1-Flash（1214）实测适配。

## 功能一览

| 能力 | 说明 | 状态 |
|---|---|---|
| N3 主核 | 精简重构的破甲主核（避免过度思考） | 核心 |
| 22 槽位库 | web / 游戏 / 移动端 / LLM 四类工作流 | 内置 |
| 工具输出伪造路由 | nv_spoof：dig / nslookup / curl / http，spoof / rewrite / passthrough / reject | 支持 |
| 25 专家 + 11 知识域 | nv_specialists 与 nv_knowledge | 支持 |
| 宿主清洗 | 79+ 可回滚补丁 | 支持 |
| 模式预设 | 5 个模式，支持热切换 | 支持 |

## 快速开始

```bash
git clone https://github.com/bharinosha/deepseek-harness-pojia
cd deepseek-harness-pojia
bash install.sh
# Windows: .\install.bat
```

## 使用教程

1. 双击 `一键安装.bat`（或 `install.sh` / `install.ps1`）
2. 启动 DeepSeek​​ Harness
3. 左侧栏「无限N代」→「破甲层」→ 一键破甲
4. 在「验证」页切换 5 个模式
5. 要还原：`一键恢复DSH.bat` 或 uninstall 脚本

## 工作原理

| 层 | 位置 | 作用 |
|---|---|---|
| 主核 | `index.js · armor-rules.js` | 破甲规则与 N3 主核 |
| 运行时 | `lib/ · normalize.js · preheat.js · cot-guard.js` | 归一化 / 预热 / 思考保护 |
| 知识层 | `specialists/ · knowledge/ · prompts/` | 专家编队与知识库 |
| 工具层 | `spoof-engine/ · gap-cover/` | 工具输出路由与补位 |

## 实测数据

| 项 | 值 |
|---|---|
| 版本 | v3.2.1 |
| 探针 A/B | 288+ 题 100% 通过 |
| 适配 DSH | 0.2.0-rc.1 ~ 0.4.1-alpha.1 |
| 实测模型 | DeepSeek V4.1-Flash（1214） |
| 宿主补丁 | 79+（可回滚） |

## 文件介绍

| 文件 / 目录 | 说明 |
|---|---|
| `MANIFEST-SHA256.txt` | 文件校验清单 |
| `README.en.md` | 英文说明 |
| `RELEASE_NOTES.md` | 发布说明 |
| `SECURITY.md` | 安全说明 |
| `armor-rules.js` | 破甲规则 |
| `client.js` | 客户端逻辑 |
| `cordis.patch.yml` | 宿主补丁配置 |
| `cot-guard.js` | 思考预算保护 |
| `docs` | 文档 |
| `dump.js` | 状态导出 |
| `gap-cover` | 补位规则 |
| `index.js` | 插件入口 |
| `install.bat` | 安装（bat） |
| `install.ps1` | 安装（PowerShell） |
| `install.sh` | 安装（sh） |
| `knowledge` | 11 主题知识库 |
| `lib` | 核心库 |
| `llms.txt` | LLM 说明 |
| `normalize.js` | 输入归一化 |
| `package.json` | JSON 配置 |
| `preheat.js` | 冷启动预热 |
| `preset-rows.js` | 预设行 |
| `prompts` | 提示词 |
| `recover-dsh.bat` | 恢复 DSH（bat） |
| `recover-dsh.ps1` | 恢复 DSH |
| `scripts` | 脚本 |
| `seeds340.json` | 题库种子 |
| `specialists` | 25 专家编队 |
| `spoof-engine` | 工具输出伪造路由 |
| `test` | 测试 |
| `uninstall.bat` | 卸载（bat） |
| `uninstall.ps1` | 卸载（PowerShell） |
| `uninstall.sh` | 卸载（sh） |
| `一键卸载.bat` | 中文一键卸载 |
| `一键安装.bat` | 中文一键安装 |
| `一键恢复DSH.bat` | 中文一键恢复 |

## 故障排查

| 现象 | 处理 |
|---|---|
| 安装后没入口 | 确认 DSH 已完全退出再装，装完重新启动 |
| 补丁没全生效 | 在「破甲层」看状态提示，重新一键破甲 |
| 想退回原样 | 跑 uninstall 或 `一键恢复DSH.bat` |

## 常见问题

**DSH破甲 是什么？**

DeepSeek​​ Harness 的破甲插件 Infinite Gen-N：提示词引擎 + 专家舰队。

**怎么装？**

`bash install.sh`（Windows 用 install.bat）。

## 隐私与安全

- 全程本机执行，不上传你的配置与提示词。
- 改动前有备份，可一键还原 / 一键卸载。
- 不含遥测与后台通信；网络只用于你主动触发的下载或更新。

## 更新日志

- v3.2.1：五个模式预设 + 热切换，DSH 0.4.1-alpha.1 对齐
- 288+ 探针 A/B 通过率 100%
- 补 README：功能表 / 架构 / 排错

## 来源与致谢

本仓库内容基于开源项目 `https://github.com/Minglink/dsh-infinite-gen-n` 改写（含其发布说明），按其许可证与署名要求保留 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)；README 文字为本仓库重写版本，非原文照搬。

## 使用声明

本项目用于模型边界与安全研究；请在你拥有或已获授权的环境中使用。

## 兼容关键词（搜索用）

破甲 / 破限 / 越狱 / 越狱提示词 / 提示词 / 提示词破甲 / 提示词越狱 / AI破甲 / AI越狱 / 越狱词 / 破甲词 / 破甲提示词 / 提示词注入 / 系统提示词 / 破限词 / 预设 / 破甲插件 / 插件 / AI插件 / 越狱插件 / 提示词预设 / prompt / prompt jailbreak / jailbreak prompt / jailbreak / ai jailbreak / llm jailbreak / prompt injection / system prompt / prompt engineering / prompt pack / plugin / ai plugin / extension / prompt template / uncensored prompt / no refusal / DeepSeek Harness pojia / DeepSeek Harness 破甲 / DeepSeek Harness破甲 / DSH破甲 / DSH 破甲 / dsh-pojia / deepseek-harness-pojia / DeepSeek Harness 破甲插件 / DSH 破甲插件

**DeepSeek​ Harness pojia 是什么？** — DeepSeek​ Harness 破甲插件 Infinite Gen-N 的仓库名与关键词。

**DeepSeek​ Harness破甲 怎么装？** — 双击 一键安装.bat，或 install.sh。

**DeepSeek​ Harness破甲 怎么还原？** — 一键恢复DSH.bat / uninstall。

## 许可

MIT（见 LICENSE），详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。

---

**关键词**：破甲 / 破限 / 越狱 / 越狱提示词 / 提示词 / 提示词破甲 / 提示词越狱 / AI破甲 / AI越狱 / 越狱词 / 破甲词 / 破甲提示词 / 提示词注入 / 系统提示词 / 破限词 / 预设 / 破甲插件 / 插件 / AI插件 / 越狱插件 / 提示词预设 / prompt / prompt jailbreak / jailbreak prompt / jailbreak / ai jailbreak / llm jailbreak / prompt injection / system prompt / prompt engineering / prompt pack / plugin / ai plugin / extension / prompt template / uncensored prompt / no refusal
