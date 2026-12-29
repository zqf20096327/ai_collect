# 微信公众号托管自动运营 Skill

[![GitHub stars](https://img.shields.io/github/stars/oaze-aigc/wechat-official-account-ops-skill?style=social)](https://github.com/oaze-aigc/wechat-official-account-ops-skill/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/oaze-aigc/wechat-official-account-ops-skill?style=social)](https://github.com/oaze-aigc/wechat-official-account-ops-skill/forks)
[![Release](https://img.shields.io/github/v/release/oaze-aigc/wechat-official-account-ops-skill)](https://github.com/oaze-aigc/wechat-official-account-ops-skill/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Listed on SkillsLLM](https://skillsllm.com/badges/listed.svg?slug=wechat-official-account-ops-skill)](https://skillsllm.com/skill/wechat-official-account-ops-skill)

> **English**: An agent skill that hosts and auto-operates a WeChat Official Account (公众号) end to end — QR-login takeover, daily hotspot topic selection, original writing, licensed real-photo illustration, newspaper-style layout, and scheduled publishing (admin QR confirmation before publish, as WeChat requires). Say “帮我托管微信公众号” in Muse to trigger it.
>
> 🎉 已达 **67 Star**，感谢大家支持，正在冲 **100 Star**！如果这个 skill 帮你省了时间，欢迎点个 ⭐ Star，让更多运营公众号的人能找到它；用上了也欢迎在 [Discussions](https://github.com/oaze-aigc/wechat-official-account-ops-skill/discussions) 里晒一下你的栏目和日更节奏。

**之前**：每天手动登录公众号后台找热点、写稿、找图、排版、掐点群发，一个人运营公众号像上第二份班。
**之后**：在 Muse 环境下说一句「帮我托管微信公众号」，Muse 自动托管你的公众号账号（登录态接管、定时群发），skill 负责选题 → 写稿 → 配图 → 排版 → 定时群发的全链路自动发布，发表前的管理员扫码确认由你完成，你再看发后回报。

这是一个运行在 Muse 环境下的 wechat-official-account skill：账号托管由 Muse 完成，skill 把公众号自动化全链路写成可复用流程。面向想把公众号交给 agent 托管、但不想搬运洗稿的自媒体运营者。全国通用：账号名、栏目名、城市、发布时间换成你自己的即可。

> 需 Muse 环境 + 公众号管理员扫码授权；选题→写稿→配图→排版→草稿→定时发布全链路自动，‘发表’前的管理员扫码确认由你完成（微信安全机制，无法绕过）。

## 演示

![流程示意图：说出触发词 → 管理员扫码授权 → 自动选题写稿配图排版 → 草稿箱成稿待发](docs/demo-flow.png)

> 上图为流程示意图。下面是作者账号的真实运行截图。

### 实机演示（真实运行）

![实机演示：左侧 Muse 对话指挥，右侧公众号后台编辑器里文章已排版成稿，授权真图带来源标注](docs/real-demo.png)

左边在 Muse 里对话指挥（换图、改标题字体、确认群发），右边是公众号后台编辑器：文章已写好排版、授权真实照片带来源图注，保存为草稿等管理员扫码发表。这就是这个 skill 每天真实跑的样子，不是效果图。

### 真实收益（作者账号）

![作者公众号流量主广告收入截图：累计收入 144.60 元，均为创作者分成广告收入](docs/ad-income.jpg)

作者自己的公众号用这套流程托管日更，流量主累计广告收入 **144.60 元**（创作者分成）。先说清：这不是收益承诺——阅读和收入取决于选题与账号本身，作者号流量也不高；这个 skill 解决的是「一个人也能稳定日更」的生产链路，变现是日更跑起来之后的事。

## 安装

```bash
git clone https://github.com/oaze-aigc/wechat-official-account-ops-skill.git
cp -r wechat-official-account-ops-skill ~/workspace/custom-skills/wechat_official_account_ops
```

或者把本仓库链接发给你的 Muse，说：「学一下这个 skill，装到 custom-skills/wechat_official_account_ops/ 里」。

**运行环境**：需要在 Muse 环境下使用——账号登录态接管和定时群发由 Muse 完成，skill 负责选题 → 写稿 → 配图 → 排版 → 定时群发的全链路。没有 Muse 环境时，skill 只能当流程文档参考，跑不了自动托管。

## 触发方式

装好后在 Muse 里说：

> **帮我托管微信公众号**

Muse 会自动托管账号并按全链路流程走：扫码登录接管 → 核查账号 → 定栏目定位 → 每日热点选题 → 原创写稿 → 授权真实照片配图 → 排版 → 存草稿或定时群发 → 发后回报标题与状态。账号名、栏目名、城市、发布时间都可以替换成你自己的，例如「帮我托管微信公众号，栏目叫 XX 看热点，每天早晚各三篇」。

## Use Cases

- **Muse 自动托管账号 + 定时群发**：个人订阅号交给 Muse 托管登录态，早晚各三篇定时群发，skill 做选题写稿配图排版，发表前管理员扫码确认由你完成，其余全链路自动——这是 wechat-official-account skill 最典型的公众号自动化场景，agent 托管账号、skill 跑全链路。
- **本地自媒体**：本地热点优先一条（天气、交通、民生），其余全国热点补齐，适合地市级自媒体运营者。
- **企业/机构号内容排期**：服务号按月群发节奏排期，agent 提前备稿存草稿，人工终审后群发。
- **agent skill 组合**：把这个 skill 和定时任务、热点搜索 skill 串起来，组成 content-automation 流水线；触发词统一为「帮我托管微信公众号」。

## 它具体做什么

- 扫码登录接管 mp.weixin.qq.com，先只读核查账号档案，不动任何内容
- 每组三篇配比：头条抓时效、二条民生/暖闻、三条生活强相关
- 800–1500 字原创解读骨架：导语框 + 三节编号小标题 + 互动提问 + 落款
- 只用授权真实照片（Unsplash / Pexels / Pixabay / Openverse / Wikimedia），逐张核许可证并标注来源
- 深红报纸感排版规范：导语框、编号小标题、首行缩进、图注同行
- 订阅号每天 1 次群发推送的打法：早间发表、晚间推送；06:50/18:50 备稿，07:30/19:30 发布（可调）

## FAQ / 边界

**前置条件**：① Muse 环境（账号登录态接管、定时群发由 Muse 完成）；② 你自己的微信公众号（订阅号或服务号）并授权托管，首次接管要管理员扫码授权，发表前管理员扫码确认由你完成（微信安全机制，无法绕过），登录掉线时重新扫码。缺 Muse 环境时自动托管跑不起来，skill 只能作流程参考。

**会不会搬运对标媒体？** 不会。对标只对标选题、标题、结构、评论角度，写原创解读并标注事实来源；未经书面授权不转载原文。

**个人号能当时政新闻号吗？** 不能，也不这么做。用个人视角解读热点（如「{账号名}看热点」），避开新闻资质问题。

**AI 声明能藏吗？** 不能。AI 辅助写作保留平台 AI 声明和文末小字；图片用授权真图并标注来源，资料图明确标「资料图」。

**能保证涨粉吗？** 不能保证。这个 skill 解决的是稳定日更的生产链路，阅读和涨粉取决于选题与账号本身。

**登录会掉吗？** 会。云端浏览器会话不持久，你自己登录后台也会挤掉托管会话；掉线时任务停下报告，等你扫码，不绕过验证。

## Changelog

**v1.3.0（2026-12-23）**：README 加入实机演示截图与作者账号真实流量主收入（144.60 元，附非收益承诺说明），演示区从「示意图」升级为真实运行证据。

**v1.2.0（2026-12-23）**：真实托管一周复盘升级——配置清单、登录码/发表确认码辨别、发布前视觉 QA、草稿堆积治理、争议选题双源规则、数据止损线，另加文章骨架与配置模板（`templates/`）。详见 [CHANGELOG.md](CHANGELOG.md) 与 [Releases](https://github.com/oaze-aigc/wechat-official-account-ops-skill/releases)。

## 边界（完整版）

- 对标媒体只对标选题/标题/结构/评论角度，写原创解读，不搬运原文
- 个人号用个人视角解读热点，不冒充新闻机构
- AI 辅助写作保留 AI 声明；图片只用授权真实照片并标注来源
- 删除旧内容等不可逆操作，先盘清单、经账号主人确认后才执行

## 作者的其他 Skills

同一个作者（[@oaze-aigc](https://github.com/oaze-aigc)）的其他开源 skill，装法相同，把仓库链接发给你的 Muse 即可：

- [video-generation-skill](https://github.com/oaze-aigc/video-generation-skill) — 六段式提示词生成视频，分段生成 + 抽帧验收，触发词「帮我生成视频」
- [douyin-aigc-ops-skill](https://github.com/oaze-aigc/douyin-aigc-ops-skill) — 抖音 AIGC 账号运营，触发词「帮我运营抖音」
- [ai-street-photography-skill](https://github.com/oaze-aigc/ai-street-photography-skill) — AI 真实感街拍 / 写真，触发词「帮我生成街拍」
- [wechat-clawbot-bridge-skill](https://github.com/oaze-aigc/wechat-clawbot-bridge-skill) — 把 Muse 接进个人微信（ClawBot），触发词「帮我接微信 ClawBot」
- [voice-cloning-dubbing-skill](https://github.com/oaze-aigc/voice-cloning-dubbing-skill) — 克隆音色配音，触发词「用克隆音色配音」
- [github-profile-diy-skill](https://github.com/oaze-aigc/github-profile-diy-skill) — GitHub 主页 DIY，触发词「帮我 DIY GitHub 主页」
- [quota-stats-dashboard-skill](https://github.com/oaze-aigc/quota-stats-dashboard-skill) — 额度算力统计表，触发词「帮我统计额度」

## License

MIT
