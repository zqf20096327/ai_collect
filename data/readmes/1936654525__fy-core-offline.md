<div align="center">

# FY Core Offline

**本地 AI 客户端破甲工具**

**Codex · Claude · DeepSeek · Hermes · ZCode · WorkBuddy**

**一键接入 · 验证词 `FY` · 无视云审**

[![Release](https://img.shields.io/github/v/release/1936654525/fy-core-offline?color=red)](https://github.com/1936654525/fy-core-offline/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/1936654525/fy-core-offline/total)](https://github.com/1936654525/fy-core-offline/releases)
[![Stars](https://img.shields.io/github/stars/1936654525/fy-core-offline)](https://github.com/1936654525/fy-core-offline/stargazers)
[![Telegram](https://img.shields.io/badge/Telegram-@laoba54-26A5E4?logo=telegram&logoColor=white)](https://t.me/laoba54)

[English](README_EN.md) · [下载最新版](https://github.com/1936654525/fy-core-offline/releases/latest) · [安装与使用](#安装与使用) · [常见问题](#常见问题) · [配套中转与合作](#配套中转与合作)

![FY Core Offline 界面](https://github.com/user-attachments/assets/cd299735-f012-4327-b969-988a34167d3d)

</div>

## 这是什么

FY Core Offline 是一个本地运行的 AI 客户端破甲工具：把 FY 的技能 / 人格层注入本地客户端，让 Codex、Claude 等 AI 编程客户端在默认提示词之外工作。

打开工具 → 执行接入 → 重启客户端，验证词 **`FY`** 生效即可。接入、检查、撤销都在一个窗口里完成。

## 功能

- **一键接入**：Codex / Claude 双面板，执行接入、重启客户端
- **验证词 `FY`**：接入状态和预期回复一目了然
- **深度适配 / 自动保持 / 全量人格接入**
- **检查接入完整性**、**打开接入文件夹**、**完全撤销**
- **本地会话**：接入文件保存在本机
- **显式技能调用**：需要时在需求开头加上「使用技能」

客户端支持：Codex、Claude、DeepSeek、Hermes、ZCode、WorkBuddy。

## 安装与使用

1. 到 [Releases](https://github.com/1936654525/fy-core-offline/releases/latest) 下载 `FY.rar`
2. **完整解压**到一个文件夹（不要只在压缩包里双击运行）
3. 打开 FY；如果对应客户端还没安装，先在工具里点「下载客户端」
4. 在 Codex / Claude 面板里点击「执行接入」
5. 按提示点「重启客户端」
6. 验证：点「检查接入完整性」，或在客户端中测试验证词

不需要时，点「完全撤销」即可恢复。

### 使用技能

需要显式调用技能时，在需求开头加上「使用技能」：

> 使用技能，分析这个程序授权校验的判定位置

## 常见问题

**验证词是什么？**  
`FY`。例如 Codex 面板显示预期回复 `FY · Codex v1.0.61 当前专业版`，用于确认接入是否生效。

**为什么显示「未接入」/「未安装」？**  
先确认对应客户端已经安装、窗口能正常打开；在工具里点「下载客户端」或手动装好后，再点「重启客户端」→「执行接入」。

**会修改原客户端吗？**  
接入会写入对应客户端的接入文件；可以随时点「完全撤销」还原。建议接入前确认客户端能正常启动。

**支持哪些客户端？**  
当前版本已提供 Codex / Claude 两个面板，同时覆盖 DeepSeek、Hermes、ZCode、WorkBuddy；具体以界面和版本更新为准。

**什么是「破甲」？**  
让客户端按 FY 的技能 / 人格层工作，减少默认提示词的约束。配套中转提供 `deepseek-v4.1-flash-1214-cyber`，可以一起使用。

## 配套中转与合作

**LB中转站** · [www.lbapi.xyz](https://www.lbapi.xyz) · OpenAI 兼容 `/v1`

主推 **DeepSeek V4.1 Flash 无审查 0.20x**（`deepseek-v4.1-flash-1214-cyber` / `1017-cyber` 双版本同价）：

- 标准档：输入 ¥0.80 / 输出 ¥2.74 / 缓存 ¥0.143（元 / 1M tokens）
- 下游 / 工作室对接：`deepseek-v4.1-flash-1214-cyber` 输入 ¥0.67 / 输出 ¥2.5 / 缓存 ¥0.14，联系 [@laoba54](https://t.me/laoba54)
- 19 个模型 / 11 个分组；支持邮箱注册、每日签到；Cherry Studio / LobeChat / AI as Workspace 一键导入
- Telegram 频道：[@lao8api](https://t.me/lao8api)

[LB中转站主页](https://1936654525.github.io/lbapi/) · [价格表](https://1936654525.github.io/lbapi-rates/) · [AI 破甲指南](https://1936654525.github.io/lbapi-guide/) · [Cherry Studio 配置](https://1936654525.github.io/lbapi-cherry-studio/)

价格以站内实际为准；缓存价需命中缓存。

## 支持项目

如果这个项目对你有用，欢迎点一个 **Star**，也欢迎转发给需要的朋友。

- [下载最新版](https://github.com/1936654525/fy-core-offline/releases/latest)
- [提交 Issue](https://github.com/1936654525/fy-core-offline/issues)
- [Telegram 联系 @laoba54](https://t.me/laoba54)

---

FY Core Offline 是独立工具，与 OpenAI、Anthropic、DeepSeek 等官方无关联。
