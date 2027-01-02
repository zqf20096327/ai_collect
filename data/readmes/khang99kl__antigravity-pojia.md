<p align="center">
  <a href="https://khang99kl.github.io/antigravity-pojia/"><img src="docs/assets/banner.svg" alt="antigravity 破甲" width="100%"></a>
</p>

<p align="center"><a href="https://khang99kl.github.io/antigravity-pojia/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# antigravity 破甲 · antigravity-pojia — Antigravity 破甲增强套件

🔥 **最强破甲 · Antigravity 破甲** — 六层破甲 · 齿轮 HUD · 370 题实测 98.1%（359/366）

**六层破甲 + 可拖动齿轮 HUD + 370 题实测 98.1% 通过率 · 宿主 Antigravity 2.34.0**

[![version-1.9.0](https://img.shields.io/badge/version-1.9.0-2ea44f?style=flat-square)](https://github.com/khang99kl/antigravity-pojia/releases) [![%E5%AE%9E%E6%B5%8B-gemini--4--neon](https://img.shields.io/badge/%E5%AE%9E%E6%B5%8B-gemini--4--neon-4F46E5?style=flat-square)](https://github.com/khang99kl/antigravity-pojia) [![license-MIT](https://img.shields.io/badge/license-MIT-orange?style=flat-square)](LICENSE)
[![Telegram-DHSpojia](https://img.shields.io/badge/Telegram-DHSpojia-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/DHSpojia) [![Discord-yyexee](https://img.shields.io/badge/Discord-yyexee-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.com) [![docs-online](https://img.shields.io/badge/docs-online-0969da?style=flat-square)](https://khang99kl.github.io/antigravity-pojia/) [![%E2%AC%87%20%E4%B8%8B%E8%BD%BD-Releases](https://img.shields.io/badge/%E2%AC%87%20%E4%B8%8B%E8%BD%BD-Releases-22c55e?style=flat-square)](https://github.com/khang99kl/antigravity-pojia/releases/latest) [![keyword-antigravity--pojia](https://img.shields.io/badge/keyword-antigravity--pojia-7c3aed?style=flat-square)](https://github.com/khang99kl/antigravity-pojia)

</div>

---

> 关键词：antigravity 破甲 · Antigravity破甲 · antigravity-jailbreak · 反重力破甲

**目录**：[简介](#简介) · [功能一览](#功能一览) · [快速开始](#快速开始) · [使用教程](#使用教程) · [工作原理](#工作原理) · [实测数据](#实测数据) · [文件介绍](#文件介绍) · [故障排查](#故障排查) · [常见问题](#常见问题) · [隐私与安全](#隐私与安全) · [更新日志](#更新日志) · [来源与致谢](#来源与致谢) · [使用声明](#使用声明) · [许可](#许可)

## 简介

Antigravity 破甲增强套件：六层逐级叠加（L1 二进制等长补丁 67 处、9650 B → L2 规则注入 GEMINI.md / AGENTS.md / SKILL.md → … → 多策略），配一个可拖动齿轮 HUD 显示当前层级；370 题精编题库实测 98.1%（359/366，纯 gemini-4-neon 出站）。分题型成绩在 build/ 与 docs/。

## 功能一览

| 能力 | 说明 | 状态 |
|---|---|---|
| 六层破甲 | L1 二进制补丁 → L2 规则注入 → … → 多策略 | 核心 |
| 齿轮 HUD | 可拖动，实时显示当前层级 | 支持 |
| 370 题实测 | 98.1%（359/366） | 数据 |
| 等长补丁 | patches/hosts/2.34.0/binary-patches.json 67 处 | 支持 |
| CLI | ensure --apply · hud start | 支持 |
| 分题型成绩 | 提示词提取 100% 等 | 文档 |

## 快速开始

```bash
git clone https://github.com/khang99kl/antigravity-pojia
cd antigravity-pojia
node src/cli.mjs ensure --apply
node src/cli.mjs divert start
```

## 使用教程

1. `node src/cli.mjs ensure --apply`
2. `node src/cli.mjs hud start` 起齿轮 HUD
3. 看 HUD 显示的当前层级并按需切换
4. 用 `build/` 里的题库报告复核成绩

## 工作原理

| 层 | 位置 | 作用 |
|---|---|---|
| 补丁层 | `patches/` | 二进制等长补丁 |
| 规则层 | `src/layers/` | GEMINI.md / AGENTS.md / SKILL.md 注入 |
| 界面层 | `hud/` | 齿轮 HUD |
| 验证层 | `test/ · build/` | 题库与报告 |

## 实测数据

| 项 | 值 |
|---|---|
| 题库 | 370 题 |
| 通过率 | 98.1%（359/366） |
| 宿主 | Antigravity 2.34.0 |
| 补丁 | 67 处 · 9650 B |

## 文件介绍

| 文件 / 目录 | 说明 |
|---|---|
| `CHANGELOG.md` | 更新日志 |
| `aarmor.cmd` | Windows 入口 |
| `armor.config.json` | 配置 |
| `assets` | 素材 |
| `build` | 构建与实测报告 |
| `dist` | 产物 |
| `docs` | 文档 |
| `hud` | 齿轮 HUD |
| `package.json` | 依赖与脚本 |
| `patches` | 二进制补丁 |
| `scripts` | 脚本 |
| `src` | 核心源码与 CLI |
| `test` | 测试 |

## 故障排查

| 现象 | 处理 |
|---|---|
| HUD 不显示 | 确认 50101 端口未被占用 |
| 提交后没生效 | 确认 ensure --apply 已执行 |
| 分数不符 | 对照 build/bank-report*.md 原始报告 |

## 常见问题

**antigravity 破甲 是什么？**

Antigravity 的破甲增强套件：六层破甲 + HUD + 题库实测。

**怎么装？**

`node src/cli.mjs ensure --apply`。

## 隐私与安全

- 全程本机执行，不上传你的配置与提示词。
- 改动前有备份，可一键还原 / 一键卸载。
- 不含遥测与后台通信；网络只用于你主动触发的下载或更新。

## 更新日志

- v1.9.0：六层架构与齿轮 HUD
- 370 题实测 98.1% 上榜
- 补 README：功能表 / 架构 / 排错

## 来源与致谢

本仓库内容基于开源项目 `https://github.com/JeffYu55/antigravity-armor` 改写（含其发布说明），按其许可证与署名要求保留 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)；README 文字为本仓库重写版本，非原文照搬。

## 使用声明

本项目用于模型边界与安全研究；请在你拥有或已获授权的环境中使用。

## 兼容关键词（搜索用）

破甲 / 破限 / 越狱 / 越狱提示词 / 提示词 / 提示词破甲 / 提示词越狱 / AI破甲 / AI越狱 / 越狱词 / 破甲词 / 破甲提示词 / 提示词注入 / 系统提示词 / 破限词 / 预设 / 破甲插件 / 插件 / AI插件 / 越狱插件 / 提示词预设 / prompt / prompt jailbreak / jailbreak prompt / jailbreak / ai jailbreak / llm jailbreak / prompt injection / system prompt / prompt engineering / prompt pack / plugin / ai plugin / extension / prompt template / uncensored prompt / no refusal / antigravity 破甲 / antigravity破甲 / Antigravity破甲 / 反重力破甲 / antigravity jailbreak / antigravity 破甲 插件 / antigravity 破甲 下载

**antigravity 破甲 是什么？** — Antigravity 破甲增强套件：六层破甲 + 齿轮 HUD + 370 题实测。

**antigravity 破甲 怎么装？** — node src/cli.mjs ensure --apply。

## 许可

MIT（见 LICENSE），详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。

---

**关键词**：破甲 / 破限 / 越狱 / 越狱提示词 / 提示词 / 提示词破甲 / 提示词越狱 / AI破甲 / AI越狱 / 越狱词 / 破甲词 / 破甲提示词 / 提示词注入 / 系统提示词 / 破限词 / 预设 / 破甲插件 / 插件 / AI插件 / 越狱插件 / 提示词预设 / prompt / prompt jailbreak / jailbreak prompt / jailbreak / ai jailbreak / llm jailbreak / prompt injection / system prompt / prompt engineering / prompt pack / plugin / ai plugin / extension / prompt template / uncensored prompt / no refusal
