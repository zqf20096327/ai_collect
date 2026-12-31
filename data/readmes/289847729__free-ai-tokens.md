# Free AI Tokens Tracker（全网免费 AI 模型 & 开发者额度状态追踪）

[![Last Verified](https://img.shields.io/badge/Last%20Verified-2026--12--31-10b981?style=flat-square)](#)
[![Channels](https://img.shields.io/badge/Channels-18%2B-38bdf8?style=flat-square)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-f59e0b?style=flat-square)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-a855f7?style=flat-square)](.github/ISSUE_TEMPLATE/submit-provider.md)
[![Follow on X](https://img.shields.io/badge/X-@GANGDANwangw-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/GANGDANwangw)

持续追踪全网公开可用的 **免费 AI 模型、API 免费层额度与限时免费窗口存活状态**，重点适配 OpenAI / Anthropic 兼容协议与开源本地模型网关（如 [@yetone](https://github.com/yetone) 开源的 [Magpie](https://github.com/yetone/magpie)）。

> **持续维护中（已接入 12 家供应商，本地暴露 155 个模型实例 / 全库 295 个目录）**：所有渠道均附上**实测日期、真实到账情况与已过期辟谣**。觉得有用欢迎点右上角 **Star** 防走丢，也可以关注我的 X [@GANGDANwangw](https://x.com/GANGDANwangw)。
>
> 🤖 **每日自动更新**：每天 09:00（北京时间）自动巡查全网新免费额度，核实后更新本表（Last Verified 徽章即最后核实日期）。
>
> 🤖 **懒人一键配路由**：领完各家免费模型后，直接把 [一键让 AI 自动配好 Magpie 5 维度路由 Prompt](prompts/magpie-auto-router.md) 发给 Claude Code / Antigravity / Muse / Codex，30 秒全自动建好 7 个专业分流组并测通！
> 📖 **配套实测长文**：[穷人 Token 自由实战（上）：不开一家 AI 会员，本地聚合 6 家厂商、43 个免费模型（附白嫖总表）](https://x.com/GANGDANwangw/status/2126512318137999840)

---

## ⚠️ 安全与风控红线（使用前必读）

> 1. **切勿将 Codex / Gemini / Claude / Antigravity 等海外主力付费账号接入第三方反代网关**，极易触发平台风控标记、限频甚至封号（11-28 社区已出现 Antigravity 反代集中封号案例）。
> 2. **切勿使用日常主账号或主手机号测试各类新平台额度**，建议使用独立测试账号体验免费层，并遵守各厂商服务条款（ToS）。
> 3. **隐私边界**：OpenCode Zen 等匿名共享免费池可能收集请求用于改进模型，**严禁向其发送敏感业务代码、密钥或个人隐私数据**。
> 4. **合规边界**：本仓库**仅记录**各家公开免费的 API 层、新用户试用额度与官方限时活动，**不提供**任何共享 Key、破解工具、批量注册脚本或风控绕过方案。

---

## 🔥 2026-12-31 临期与避坑速报

- **🚨 今日到期 / 临期**
  - **领取窗口今日（12-31）最后一天**：**微信 AI 小程序成长计划**（报名）、**腾讯云 TokenHub** 新人包、**超算互联网 SCNet MaaS**；蚂蚁数科 DTMaaS 邀请奖励本轮亦至今日。**七牛云 Conatus 已延期至 2027-01-31**（见下），不在今日到期名单。
  - **WorkBuddy 国际版** DeepSeek V4.1 Flash 零积分至今日（`2026-12-31`），Hy4.1 Flash 限免至 **`2027-01-31`**，以客户端模型旁扣费显示为准；华为码道每日签到亦至今日。
  - **Sybil 全模型免费至 `2027-01-01 09:00 PT`（北京时间 01-02 01:00）**，之后须套餐或 credits、**无免费档**，优先消耗；今日实时列表 **74 → 73** 个模型，标 `unbilled: true` 的 **71 → 70** 个。
  - **Openference `Qwen4-35B-A3B-Uncensored-Free` 免费至今日**（`free_until: 2026-12-31`），`DeepSeek-V4.1-Flash-1214-Free` 至 2027-01-31；全库 80 → **77** 个模型，免费仍为 **2 个**。
  - **硅基流动 SiliconFlow 中国站旧 Key 明日（2027-01-01）统一失效**（`2026-12-09 20:00` 前创建的旧版 Key，仅 siliconflow.cn），还在用的尽快在控制台新建、替换后再删旧 Key。
  - **Kimi K2 系列计划 2026 年 12 月底退役**（官方未公布具体日期），还在调 `kimi-k2.6` / `kimi-k2.7-code` 的尽快迁 `kimi-k3.1-pro`。
  - **Inception Mercury API 已于 `2026-12-28` 关停**：今日实时 `/v1/models` 仍返回 4 个模型（含 `mercury-3`），勿据列表仍在判定可用、勿再新接入。
- **✅ 2026-12-31 新增待测（4 家，见第二节）**
  - **System Duo（vLLM Semantic Router）**：官方文档 + info 接口今日核实，**免注册、免绑卡**一键生成免费 Key（只显示一次），每 Key 每日 **200 万次请求 / 100 亿 Tokens**、720 RPM、30M TPM、16 并发；OpenAI / Anthropic 双兼容 `https://app.vllm-sr.ai/v1`，实时 `/v1/models` 今日实测 **14** 个模型，试用 `vllm-sr/auto`（官方 info 称路由至 Kimi K3.1 Pro / DeepSeek V4.1 Flash）；⚠️ **仅限研究与评估、禁商用**，请求会被记录，**禁发敏感内容**。
  - **PiRouter**：官方博客核实新年活动 **12-29 至 12-31（今日最后一天，时区未公布）**，`openai/gpt-6.2-sol-free` 登录后 $0 余额可调、免绑卡，`openai/gpt-6.3-astra-free` 仅 Tier 2+（累计付费 $50 解锁）；OpenAI 兼容 `https://api.pirouter.ai/v1`，实时 `/v1/models` 今日实测 **63** 个模型、免费 ID **3 个**；免费限速官方未公布，第三方路由、模型真实性自测，**禁发敏感内容**。
  - **SuperToken**：官方免费页今日直读，免费档全站共享 **每日 2 亿 Tokens**（00:00 UTC 重置），免绑卡、须注册建个人 Key（共享公开 Key 已退役）；OpenAI 兼容 `https://std.ai.id/v1`，试用 `supertoken/deepseek-v4.1-flash` / `supertoken/GLM-5.3-Flash`（官方免费页在列）；`/v1/models` 需 Key、实时列表未核实，共享额度可能日内耗尽报 429，**禁发敏感内容**。
  - **Heli**：多源 12-27 至 12-30 引官方免费页，`:free` 模型 **13 个**（含 `z-ai/glm-5.3:free`、`google/gemma-4-31b-it:free`），邮箱验证后 0 余额可调、免绑卡，**10 RPM / 100 次/天**；OpenAI 兼容 `https://getheli.ru/v1`；⚠️ 今日官网与 `/v1/models` 直连超时、实时列表未核实，俄语站，免费模型可无通知转付费，**禁发敏感内容**。
- **🔄 2026-12-31 实测变化**
  - **七牛云 Conatus 延期**：官方活动页今日直读，活动期改为 2026-10-24 至 **2027-01-31 23:59**（原 2026-12-31），实名每日 1 亿 Token、单笔充值 >¥100 升每日 10 亿不变，第二节已更新。
  - **阿里云百炼免费额度再收缩**：官方《已下架的免费额度》**2026-12-23 新增 75 个模型**（含 `glm-5.3`、`MiniMax-M2.5`、`qwen3.7-plus`、`qwen3.5-35b-a3b`），此后新开通用户不再发放这批新人额度；已领的照旧用到耗尽或到期（90 天），第二节已更新。
  - **OpenCode Zen 免费池 9 → 10**：新增 `crux-alpha-free`，`muse-ember-1.1-free` 仍在；全库 145 → **144** 个模型，第二节名单已更新。
  - **Hanzo AI 610 → 621** 个模型（`free: true` 仍为 **34 个**）；**Plugsky 42 → 44** 个（free 档仍为 2 个）；**Void AI 99 → 100** 个（free 档仍为 53 个）；**BazaarLink 152 → 150** 个（$0 `:free` 入口仍为 **6 个**）；**LLM7.io 80 → 78** 个（免费档可用仍为 6 个）；**Vercel AI Gateway 574 → 572** 个（$0 聊天路由仍为 **6 个**）。
  - **BlockRun 无变化**：仍为 **126** 个模型、$0 共 **9 个**，标 `available: true` 的仍为 **2 个**（`nvidia/nemotron-3-super-120b`、`nvidia/nemotron-3-ultra-550b`），以调用时实测为准。
  - **OpenRouter / Kilo Gateway / xKiro / Coarena / GrexLabs / OVHcloud / Kado / Dahl / Pollinations / Berget AI / cheapllm.shop / Synap / Requesty / Gonka Broker / Entrim / OrcaRouter / Vaaya / Moark / Aion Labs / CLōD / Munito AI / Neuralwatt 无变化**：今日实测仍为 **491（`:free` 15 个）/ 482（`isFree` 14 个）/ 148（$0 共 46 个）/ 8（$0 共 5 个）/ 304（`:free` 21 个）/ 33 / 1 / 3 / `openai-fast` 在列 / 15 / 4 / 19 / 843（$0 聊天模型 4 个）/ 4 / 8 / 220（免费 ID 3 个）/ 345（免费 ID 9 个）/ 178 / 6 / 81 / 10 / 26（`glm-5.3-flash` 在列）** 个模型。
  - **Malibu 公开目录今日不可达**（连接被关闭，昨日 63 条），不据此判定下线；**OpenTyphoon** 实时 `/v1/models` 今晨首测返回 7 个模型、复测超时，实时列表仍未核实，以官方文档为准。
  - **Novita AI 仍不收录**：官方 `GET /v1/models` 连续 **27 天 503**（12-05 起），v3 端点今日 **42 个**模型，仍无 `apodex/apodex-1.1-mini`。

## 🔥 2026-12-30 临期与避坑速报

- **🚨 已到期 / 临期**
  - **Sybil 全模型免费至 `2027-01-01 09:00 PT`**，之后须套餐或 credits、**无免费档**，优先消耗；今日实时列表仍为 **74** 个模型，标 `unbilled: true` 的仍为 **71** 个。
  - **硅基流动 SiliconFlow 中国站旧 Key 临期**：多源引官方公告，`2026-12-09 20:00` 前创建的旧版 API Key 将于 **`2027-01-01` 统一失效清理**（仅 siliconflow.cn），还在用旧 Key 的尽快在控制台新建、替换配置后再删旧 Key。
  - **WorkBuddy 国际版** DeepSeek V4.1 Flash 零积分至 **`2026-12-31`**，Hy4.1 Flash 限免至 **`2027-01-31`**，以客户端模型旁扣费显示为准。
  - 领取窗口均至 **`2026-12-31`**（只剩 1 天）：**七牛云 Conatus**、**微信 AI 小程序成长计划**、**腾讯云 TokenHub**、**超算互联网 SCNet MaaS**；蚂蚁数科 DTMaaS 邀请奖励本轮亦至 12-31。
  - **Kimi K2 系列计划 2026 年 12 月底退役**（官方定价页公告口径，具体日期官方未公布），还在调 `kimi-k2.6` / `kimi-k2.7-code` 的尽快迁 `kimi-k3.1-pro`。
  - **Inception Mercury API 已于 `2026-12-28` 关停**：今日实时 `/v1/models` 仍返回 4 个模型（含 `mercury-3`），勿据列表仍在判定可用、勿再新接入。
- **✅ 2026-12-30 新增待测（3 家，见第二节）**
  - **BazaarLink**：官方免费页今日核实，**5 个免费模型、免绑卡**，无余额账号 **10 RPM / 每日 60 加权单位**（有余额 20 RPM / 120 单位，免费模型共享额度、00:00 UTC 重置、长输入消耗更多）；OpenAI 兼容 `https://api.bazaarlink.ai/v1`，实时 `/v1/models` 今日实测 **152** 个模型，$0 的 `:free` 入口 **6 个**（含 `auto:free`），试用 `qwen/qwen3.7-flash:free` / `deepseek/deepseek-flash-free:free` / `reflection/beam-contributor:free`。
  - **CLōD**：官方定价/文档今日核实，免费文本模型每日 **50 次请求 + 200K Tokens**（单次上限 8K 输入 / 2K 输出，免绑卡、超限报错不转付费，另有每日免费生图/视频）；OpenAI 兼容 `https://api.clod.io/v1`，实时 `/v1/models` 今日实测 **81** 个模型，试用 `clod/gemma-4-31b-it` / `clod/trinity-mini`（官方免费示例含 Gemma 4 31B、Qwen3.5 9B、Trinity Mini，以模型页免费标记为准）。
  - **OpenTyphoon（Typhoon API）**：官方文档今日核实 Free Tier，文本模型 **5 请求/秒、200 请求/分钟**、未公布每日上限，Playground 注册生成免费 Key；OpenAI 兼容 `https://api.opentyphoon.ai/v1`，试用 `typhoon-v2.5-30b-a3b-instruct`（128K）/ `typhoon-v2.1-12b-instruct`（56K，均为官方文档在列）；⚠️ 今日实时 `/v1/models` 直连失败、实时列表未核实，泰英双语向、研究展示性质，**禁发敏感内容**。
- **🔄 2026-12-30 实测变化**
  - **Malibu 公开目录 87 → 63 条**，免费 ID 仍有 4 个（含 `deepseek-v4.1-flash-1214-free`）；**Plugsky 47 → 42** 个模型，free 档仍为 2 个（`plugsky-micro` / `plugsky-lite`）；**Munito AI 11 → 10** 个模型。
  - **Openference 76 → 80** 个模型，免费仍为 **2 个**（DeepSeek 至 2027-01-31、Qwen 未审查版至 12-31）；**Requesty 841 → 843** 个，$0 聊天模型仍为 **4 个**；**Vercel AI Gateway 575 → 574** 个，$0 路由仍为 **6 个**。
  - **BlockRun $0 可用性回落**：仍为 **126** 个模型、$0 共 **9 个**，标 `available: true` 的由昨日 4 个降至 **2 个**（`nvidia/nemotron-3-super-120b`、`nvidia/nemotron-3-ultra-550b`），以调用时实测为准。
  - **OpenRouter / Kilo Gateway / OpenCode Zen / xKiro / Coarena / GrexLabs / Void AI / OVHcloud / Kado / Dahl / Pollinations / LLM7.io / Berget AI / cheapllm.shop / Synap / Gonka Broker / Entrim / OrcaRouter / Hanzo AI / Vaaya / Moark / Aion Labs 无变化**：今日实测仍为 **491（`:free` 15 个）/ 482（`isFree` 14 个）/ 145（免费 9 个，`muse-ember-1.1-free` 仍在）/ 148 / 8 / 304（`:free` 21 个）/ 99 / 33 / 1 / 3 / `openai-fast` 在列 / 80 / 15 / 4 / 19 / 4 / 8 / 220（免费 ID 3 个）/ 610（`free: true` 34 个）/ 345（免费 ID 9 个）/ 178 / 6** 个模型。
  - **Novita AI 仍不收录**：官方 `GET /v1/models` 连续 **26 天 503**（12-05 起），v3 端点今日 **42 个**模型，仍无 `apodex/apodex-1.1-mini`。
  - **⚠️ 未收录**：SEA-LION 免费 API（10 RPM、仅 POC）官方文档未给出可直填的 Base URL 与模型 ID，未核实不写；Nous Portal Free 档仅限其客户端内免费模型、API Key 按 credits 计费，进不了 Magpie 免费路由，不收。

## 🔥 2026-12-29 临期与避坑速报

- **🚨 已到期 / 临期**
  - **Inception Mercury API 已于昨日（`2026-12-28`）关停**：今日实时 `/v1/models` 仍返回 4 个模型（含 `mercury-3`），但官方 wind-down 口径为 12-28 后请求不再服务、平台数据不可访问，勿再新接入、勿据列表仍在判定可用。
  - **Sybil 全模型免费至 `2027-01-01 09:00 PT`**，之后须套餐或 credits、**无免费档**，优先消耗；今日实时列表 **75 → 74** 个模型，标 `unbilled: true` 的 **72 → 71** 个，试用 ID 仍在列。
  - **WorkBuddy 国际版** DeepSeek V4.1 Flash 零积分至 **`2026-12-31`**，Hy4.1 Flash 限免至 **`2027-01-31`**，以客户端模型旁扣费显示为准。
  - 领取窗口均至 **`2026-12-31`**（只剩 2 天）：**七牛云 Conatus**、**微信 AI 小程序成长计划**、**腾讯云 TokenHub**、**超算互联网 SCNet MaaS**；蚂蚁数科 DTMaaS 邀请奖励本轮亦至 12-31。
  - **Kimi K2 系列计划 2026 年 12 月底退役**（官方定价页公告口径，具体日期官方未公布），还在调 `kimi-k2.6` / `kimi-k2.7-code` 的尽快迁 `kimi-k3.1-pro`。
- **✅ 2026-12-29 新增待测（2 家，见第二节）**
  - **Moark（Gitee AI / 模力方舟）**：官方文档今日直读，每账号每日 **100 次免费模型调用**（免费体验访问令牌，精选模型可用，超限报 400 须购资源包）；OpenAI 兼容 `https://api.moark.ai/v1`，实时 `/v1/models` 今日实测 **178** 个模型，试用 `DeepSeek-V4.1-Flash-1214` / `GLM-5.3-Flash` / `qwen3.8-27b` 均在列；Gitee 账号登录，第三方称须手机号验证、免绑卡，以注册页为准；按次数计、长对话消耗快。
  - **Aion Labs**：Free 档每日 **20,000 Tokens**（15 RPM / 20,000 TPM，多源 12-20 至 12-26 引官方定价/限速页）；OpenAI 兼容 `https://api.aionlabs.ai/v1`，实时 `/v1/models` 今日实测 **6** 个模型，试用 `aion-labs/aion-3.5-mini` / `aion-labs/aion-3.0-mini`；⚠️ **2026-12-23 起新免费账号须绑卡验证**（Stripe 验证、不扣费，一卡一号，未验证调用报 403，旧口径「免绑卡」已过期）；角色扮演/长篇写作向小模型，额度很小、仅适合轻量兜底。
- **🔄 2026-12-29 实测变化**
  - **Entrim 10 → 8** 个模型，DeepSeek V4.1 Flash **1017 两款已按期退役下线**，试用 ID 仍在列；**OrcaRouter 222 → 220** 个，免费 ID 4 → **3 个**（`orcarouter/free-tier` 已退出）；**Kilo Gateway 486 → 482** 个，`isFree` 入口 15 → **14 个**；**OpenRouter 496 → 491** 个，`:free` 仍为 **15 个**名单无变化。
  - **BlockRun $0 可用性回升**：仍为 **126** 个模型、$0 共 **9 个**，标 `available: true` 的由昨日 3 个增至 **4 个**（`nvidia/nemotron-3-super-120b`、`nvidia/nemotron-3-nano-omni-30b-a3b-reasoning`、`nvidia/nemotron-3.5-lightning`、`poolside/laguna-xs-2.1`），以调用时实测为准。
  - **Hanzo AI 616 → 610** 个，标 `free: true` 的 32 → **34 个**；**Vaaya 349 → 345** 个、免费 ID 仍为 **9 个**；**Vercel AI Gateway 574 → 575** 个、$0 路由仍为 **6 个**；**Malibu 公开目录恢复**：今日 **87** 条，`deepseek-v4.1-flash-1214` 在列（昨日不可达）。
  - **OpenCode Zen / xKiro / Coarena / Openference / GrexLabs / Void AI / OVHcloud / Kado / Dahl / Pollinations / LLM7.io / Berget AI / Plugsky / cheapllm.shop / Synap / Requesty / Gonka Broker / Munito AI 无变化**：今日实测仍为 **145（免费 9 个，`muse-ember-1.1-free` 仍在）/ 148（$0 共 46 个）/ 8（$0 共 5 个）/ 76（免费 2 个，`free_until` 不变）/ 304（`:free` 21 个）/ 99（53 个 free 档）/ 33 / 1 / 3 / `openai-fast` 在列 / 80（免费档可用 6 个）/ 15 / 47（free 2 个）/ 4 / 19 / 841（$0 聊天模型 4 个）/ 4 / 11** 个模型。
  - **Novita AI 仍不收录**：官方 `GET /v1/models` 连续 **25 天 503**（12-05 起），v3 端点今日 **44 个**模型，仍无 `apodex/apodex-1.1-mini`。
  - **⚠️ 未收录**：MOSI MOSS 新用户 30 积分为语音/生图/转写类、非聊天模型，进不了 Magpie 聊天路由，不收。

## 🔥 2026-12-28 临期与避坑速报

- **🚨 已到期 / 临期**
  - **Inception Mercury API 今日（`2026-12-28`）关停**：今晨实时 `/v1/models` 仍返回 4 个模型（含 `mercury-3`），但官方 wind-down 口径为今日彻底关停、关停后 API 与平台数据均不可访问，100M 免费额度与数据尽快用完/导出，勿再新接入。
  - **Sybil 全模型免费至 `2027-01-01 09:00 PT`**，之后须套餐或 credits、**无免费档**，优先消耗；今日实时列表 **110 → 75** 个模型，标 `unbilled: true` 的 **107 → 72** 个，目录明显缩水，试用 ID 仍在列。
  - **WorkBuddy 国际版** DeepSeek V4.1 Flash 零积分至 **`2026-12-31`**，Hy4.1 Flash 限免至 **`2027-01-31`**（Kimi K3.2 Flash 零积分已于 12-26 结束），以客户端模型旁扣费显示为准。
  - 领取窗口均至 **`2026-12-31`**：**七牛云 Conatus**、**微信 AI 小程序成长计划**、**腾讯云 TokenHub**、**超算互联网 SCNet MaaS**；蚂蚁数科 DTMaaS 邀请奖励本轮亦至 12-31（见下）。
  - **Kimi K2 系列计划 2026 年 12 月底退役**（官方定价页公告口径，具体日期官方未公布），还在调 `kimi-k2.6` / `kimi-k2.7-code` 的尽快迁 `kimi-k3.1-pro`。
- **✅ 2026-12-28 新增待测（3 家，见第二节）**
  - **蚂蚁数科 DTMaaS**：Token Plan 新客免费版 **1,000 Credits**（¥0、新客限领一次，官方估算约 2,000 次文本对话；多源 12-18 至 12-27 核对官网定价页）；注册后 24 小时内绑邀请码双方各再得 2,000 Credits（本轮至 `2026-12-31`、邀请积分 30 天有效）；OpenAI 兼容 `https://maas-api.antdigital.com/v1`，⚠️ **须用 Token Plan for Agent 专属 Key**（按量付费 Key 不抵扣积分），支付宝/手机号登录，`/v1/models` 需 Key、实时列表未核实，模型以控制台为准。
  - **Liquid AI**：官方计费文档已核实，个人工作区一次性 **$2 试用额度、364 天有效、免绑卡**（官方定价页口径为每新组织 $2，口径略有出入以控制台为准；用完/过期后暂停直至绑卡）；OpenAI 兼容 `https://api.liquid.ai/openai/v1`，试用 `lfm3-1.7b`（官方模型页在列，262K 上下文）；`/v1/models` 需 Key、实时列表未核实；小模型为主，**无长期免费层**。
  - **Munito AI**：官方限速/定价文档已核实 Free 档 **$0、免绑卡、须验证手机号**，每组织每模型每日额度：`deepseek-ai/deepseek-v4.1-flash-1214` / `-1017` / `zai-org/glm-5.3-flash` 各 **100 万 Tokens/天**，其余聊天模型各 **400 万 Tokens/天**（00:00 UTC 重置，单请求 ≤256K，免费档走闲置算力、低优先级、可能 503）；OpenAI / Anthropic 双兼容 `https://api.munito.ai/inference/v1`，实时 `/v1/models` 今日实测共 **11** 个模型，试用 ID 均在列；欧盟托管、官方称不训练。
- **🔄 2026-12-28 实测变化**
  - **Coarena 目录恢复**：实时 `/api/v1/models` 由昨日 0 个恢复至 **8** 个，计价 $0 的 **5 个**（`deepseek-v4-1-flash-1017` 回归，另 `gpt-6-1-sol` / `gpt-6-1-terra` / `gpt-6-2-sol` / `gpt-6-luna`）。
  - **xKiro 144 → 148** 个模型，输入输出均 $0 的免费模型 42 → **46 个**；**OrcaRouter 220 → 222** 个，免费 ID 3 → **4 个**（新增 `orcarouter/free-tier`）。
  - **BlockRun $0 可用性回落**：仍为 **126** 个模型、$0 共 **9 个**，标 `available: true` 的由昨日 5 个降至 **3 个**（`nvidia/nemotron-3-nano-omni-30b-a3b-reasoning`、`nvidia/nemotron-3.5-lightning`、`poolside/laguna-xs-2.1`），以调用时实测为准。
  - **OpenRouter 495 → 496** 个模型，`:free` 仍为 **15 个**名单无变化；**Kilo Gateway 485 → 486** 个，`isFree` 入口仍为 **15 个**；**Openference 76 → 77** 个，免费仍为 **2 个**、`free_until` 不变；**Requesty 839 → 841** 个，$0 聊天模型仍为 **4 个**；**Hanzo AI 615 → 616** 个，标 `free: true` 仍为 **32 个**；**Neuralwatt 27 → 26** 个，`glm-5.3-flash` 仍在列。
  - **OpenCode Zen / Vaaya / GrexLabs / Void AI / OVHcloud / Kado / Dahl / Pollinations / LLM7.io / Berget AI / Plugsky / cheapllm.shop / Synap / Vercel AI Gateway / Gonka Broker / Entrim 无变化**：今日实测仍为 **145（免费 9 个，`muse-ember-1.1-free` 仍在）/ 349（免费 ID 9 个）/ 304（`:free` 21 个）/ 99（53 个 free 档）/ 33 / 1 / 3 / `openai-fast` 在列 / 80（免费档可用 6 个）/ 15 / 47（free 2 个）/ 4 / 19 / 574（$0 路由 6 个）/ 4 / 10** 个模型；Entrim 的 DeepSeek 1017 两款今日退役日仍在列表，勿再新接入旧 ID。
  - **Malibu 公开目录今日仍不可达**（连接被关闭），不据此判定下线；**Novita AI 仍不收录**：官方 `GET /v1/models` 连续 **24 天 503**（12-05 起），v3 端点今日 **43 个**模型，仍无 `apodex/apodex-1.1-mini`。

## 🔥 2026-12-27 临期与避坑速报

- **🚨 已到期 / 临期**
  - **WorkBuddy 国际版 Kimi K3.2 Flash 零积分已于 12-26 结束**；国际版 DeepSeek V4.1 Flash 零积分至 **`2026-12-31`**，Hy4.1 Flash 限免至 **`2027-01-31`**，以客户端模型旁扣费显示为准。
  - **Inception Mercury API 明日（`2026-12-28`）关停**，100M 免费额度须关停前用完，关停后 API 与平台数据均不可访问。
  - **Sybil 全模型免费至 `2027-01-01 09:00 PT`**，之后须套餐或 credits、**无免费档**，优先消耗；今日实时列表 111 → **110** 个模型，标 `unbilled: true` 的 108 → **107** 个，试用 ID 仍在列。
  - 领取窗口均至 **`2026-12-31`**：**七牛云 Conatus**、**微信 AI 小程序成长计划**、**腾讯云 TokenHub**、**超算互联网 SCNet MaaS**。
  - **Kimi K2 系列计划 2026 年 12 月底退役**（官方定价页公告口径，多源 12-26 引述；新注册用户 10-31 起已不可用，存量用户用到退役，具体日期官方未公布），还在调 `kimi-k2.6` / `kimi-k2.7-code` 的尽快迁 `kimi-k3.1-pro`；`kimi-k3.2-flash` 官方文档称暂未上线 API、须联系销售，勿照价目表直接改 ID。
- **✅ 2026-12-27 新增待测（2 家，见第二节）**
  - **小红书 Dots（Dots Studio）**：官方接口文档已核实，`dots3-note-prev` **当前免费体验、暂不收费**（标价 $0.14/$0.28 每百万 Tokens，恢复收费前官网与 API 页提前告知，无公布截止日）；512K 上下文、文本/图片/视频/音频输入；OpenAI / Anthropic 双兼容，Base URL `https://note3-prev-api.askdiandian.com`（OpenAI 路径 `/v1/chat/completions`），⚠️ **认证走 `api-key` 请求头、非 Bearer**，接 Magpie 须确认自定义请求头支持（第三方 12-25 实测已接通 Magpie）；单 Key 默认限流 **60 RPM / 1.5M TPM**；`/v1/models` 路径不存在（今日实测 404），模型 ID 以官方文档为准；手机号或小红书账号扫码登录建 Key。
  - **Entrim**：官方页已核实新用户 **$10 免费 credits**，OpenAI 兼容 `https://api.entrim.ai/v1`，实时 `/v1/models` 今日实测共 **10** 个模型，试用 `zai-org/GLM-5.3-Flash` / `deepseek-ai/DeepSeek-V4.1-Flash-1214`（beta）；⚠️ **领取须绑卡做 $1 临时授权冻结验证**（第三方 12-24 引官方条款：邮箱验证后 7 天内领取、发放后 14 天过期、未付费充值不延长，并非所有国家/账号可用）；⚠️ 列表中 DeepSeek V4.1 Flash **1017 两款标 deprecated、2026-12-28 退役**，勿用旧 ID；欧盟自有数据中心、官方称不训练提示词。
- **🔄 2026-12-27 实测变化**
  - **Hanzo AI 恢复**：昨日 502、12-25 为 517 个且无 `free: true`，今日实时列表 **615** 个模型、标 `free: true` 的 **32 个**（含 `hanzo/zen`、`zen-coder`、`zen-vl` 及多款图像/语音模型）；免费额度数字官方仍未公布，以控制台到账为准、勿充值。
  - **xKiro 143 → 144** 个模型，输入输出均 $0 的免费模型 41 → **42 个**；**BlockRun** 仍为 **126** 个、$0 共 **9 个**，今日标 `available: true` 的 **5 个**（`nvidia/nemotron-3-super-120b`、`nvidia/nemotron-3-nano-omni-30b-a3b-reasoning`、`nvidia/nemotron-3.5-lightning`、`poolside/laguna-xs-2.1`、`nvidia/nemotron-3.5-bolt`），仍以调用时实测为准。
  - **OpenRouter 490 → 495** 个模型，`:free` 仍为 **15 个**名单无变化；**Kilo Gateway 480 → 485** 个，`isFree` 入口仍为 **15 个**；**Vaaya 348 → 349** 个，免费 ID 仍为 **9 个**；**OrcaRouter 219 → 220** 个，免费 ID 仍为 **3 个**；**Neuralwatt 26 → 27** 个模型，`glm-5.3-flash` 仍在列。
  - **Coarena 目录仍为空**：实时 `/api/v1/models` 今日仍返回 **0** 个模型，暂勿按旧试用 ID 调用；**Malibu 公开目录今日不可达**（连接被关闭，昨日 88 条），不据此判定下线。
  - **OpenCode Zen / Openference / GrexLabs / Void AI / OVHcloud / Kado / Dahl / Pollinations / LLM7.io / Berget AI / Plugsky / cheapllm.shop / Synap / Requesty / Vercel AI Gateway / Gonka Broker 无变化**：今日实测仍为 **145（免费 9 个，`muse-ember-1.1-free` 仍在）/ 76（免费 2 个，`free_until` 不变）/ 304（`:free` 21 个）/ 99（53 个 free 档）/ 33 / 1 / 3 / 80（免费档可用 6 个）/ 15 / 47（free 2 个）/ 4 / 19 / 839（$0 聊天模型 4 个）/ 574（$0 聊天路由 6 个）/ 4** 个模型，Pollinations `openai-fast`、Synap `qwen3-coder-30b`、cheapllm `qwen4-35b-a3b` 均在列。
  - **Novita AI 仍不收录**：官方 `GET /v1/models` 连续 **23 天 503**（12-05 起）；v3 端点今日 **43 个**模型，仍无 `apodex/apodex-1.1-mini`。
  - **⚠️ 未收录**：AI21 Labs 官方定价页口径 $10 试用 credits 免绑卡，但有效期官方口径冲突（定价页 7 天 vs 文档 3 个月），且第三方 12-18 称注册入口已跳回官网首页、新号能否领到未核实，暂不收录；Jina / Voyage AI 免费额度为向量/重排类、非聊天模型，进不了 Magpie 聊天路由，不收。

## 🔥 2026-12-26 临期与避坑速报

- **🚨 已到期 / 临期**
  - **WorkBuddy 国际版 Kimi K3.2 Flash 零积分今日（12-26）最后 1 天**（国际版官方账号 12-23 公告、多源 12-24/25 核实，国内版不参加、具体截止时刻官方未公布）；国际版 DeepSeek V4.1 Flash 零积分至 **`2026-12-31`**，Hy4.1 Flash 限免至 **`2027-01-31`**，以客户端模型旁扣费显示为准。
  - **Sybil 全模型免费至 `2027-01-01 09:00 PT`**（官方定价页今日直读），之后须套餐或 credits、**无免费档**，优先消耗。
  - 领取窗口均至 **`2026-12-31`**：**七牛云 Conatus**、**微信 AI 小程序成长计划**、**腾讯云 TokenHub**、**超算互联网 SCNet MaaS**。
  - **Inception Mercury API 将于 `2026-12-28` 关停**，100M 免费额度须关停前用完。
- **✅ 2026-12-26 新增待测（2 家，见第二节）**
  - **Sybil（Manifold Labs）**：官方定价页已核实，全部开放模型用量**免费至 `2027-01-01 09:00 PT`**，之后无免费档；OpenAI 兼容 `https://api.hub.sybil.com/v1`，实时 `/v1/models` 今日实测共 **111** 个模型、其中 **108** 个标 `unbilled: true`，试用 `deepseek-ai/DeepSeek-V4.1-Flash-1214` / `zai-org/GLM-5.3-Flash`；免费限速官方未公布固定数字（第三方称动态限流），统一 API 中转，**禁发敏感内容**。
  - **Gonka Broker**：官方免费页与文档已核实，每账号每月**至少 1M Tokens** 免费档（每月 1 日刷新、未用过期，DeepSeek V4 Flash / GLM-5.3-Flash 约 1.2M），免绑卡；⚠️ **激活免费档须短信验证手机号**（一号一档，VoIP/座机不收，第三方 9 月实测 +86 号被拒，以注册页为准）；OpenAI 兼容 `https://proxy.gonkabroker.com/v1`（另支持 Anthropic 兼容），实时 `/v1/models` 今日实测共 **4** 个模型，试用 `deepseek-ai/DeepSeek-V4-Flash-0731` / `zai-org/GLM-5.3-Flash`；免费档限速低于付费、官方未公布数字。
- **🔄 2026-12-26 实测变化**
  - **Coarena 目录变空**：实时 `/api/v1/models` 今日返回 **0** 个模型（昨日 7 个、$0 共 4 个），第二节已标注，暂勿按旧试用 ID 调用，待恢复再复核。
  - **Synap 22 → 19** 个模型，`qwen3-coder-30b` 仍在列；**Malibu 公开目录 79 → 88** 条，`deepseek-v4.1-flash` 在列。
  - **BlockRun $0 可用性剧烈波动**：仍为 **126** 个模型、$0 共 **9 个**，但标 `available: true` 的在数分钟内多次复测于 **0–4 个**之间跳动（昨日 3 个），以调用时实测为准、勿依赖单次列表。
  - **Hanzo AI 今日 502**：实时列表连续不可达（昨日 517 个、无模型标 `free: true`），不据此判定下线，免费额度仍以控制台为准、勿充值。
  - **OpenRouter 489 → 490** 个模型，`:free` 仍为 **15 个**名单无变化；**OrcaRouter 218 → 219** 个、免费 ID 仍为 **3 个**；**Requesty 838 → 839** 个、$0 聊天模型仍为 **4 个**；**Vercel AI Gateway 575 → 574** 个、$0 聊天路由仍为 **6 个**。
  - **OpenCode Zen / xKiro / Kilo / Vaaya / Openference / GrexLabs / Void AI / OVHcloud / Kado / Dahl / Pollinations / LLM7.io / Berget AI / Plugsky / cheapllm.shop / Neuralwatt 无变化**：今日实测仍为 **145（免费 9 个，`muse-ember-1.1-free` 仍在）/ 143（$0 共 41 个）/ 480（`isFree` 15 个）/ 348（免费 ID 9 个）/ 76（免费 2 个，`free_until` 不变）/ 304（`:free` 21 个）/ 99（53 个 free 档）/ 33 / 1 / 3 / 80（免费档可用 6 个）/ 15 / 47 / 4 / 26** 个模型，Pollinations `openai-fast` 仍在列。
  - **Novita AI 仍不收录**：官方 `GET /v1/models` 连续 **22 天 503**（12-05 起）；v3 端点今日 **43 个**模型，仍无 `apodex/apodex-1.1-mini`。
  - **⚠️ SambaNova 不改判**：官方限速文档（2026-11-25 更新）仍写 Free Tier（未绑支付方式时适用），但 plans 页与 10-02 无卡 Key `402` 实测冲突，口径未统一前维持「免费层已停」，勿为此注册。

## 🔥 2026-12-25 临期与避坑速报

- **🚨 已到期 / 临期**
  - **xKiro 的 SubQ Savant 入口今日退出**：`subquadratic/subq-savant-1.4:free` 已不在实时列表（Ember 入口 12-23 已退出）；全库 144 → **143**，$0 免费模型 42 → **41 个**。OpenCode Zen `muse-ember-1.1-free` 今日仍在（全库 **145**、免费池 **9 个**，名单无变化），优先消耗。
  - 领取窗口均至 **`2026-12-31`**：**七牛云 Conatus**、**微信 AI 小程序成长计划**、**腾讯云 TokenHub**、**超算互联网 SCNet MaaS**。
  - **Inception Mercury API 将于 `2026-12-28` 关停**，100M 免费额度须关停前用完。
- **✅ 2026-12-25 新增待测（1 家，见第二节）**
  - **Experiential Labs**：官方定价页与文档已核实 Free 档 **$0/月**，核心模型（GPT-6 Luna、DeepSeek Flash Latest 1214、Clef 决策端点）共享 **每日 1M Tokens**（输入+输出，00:00 UTC 重置，每模型 10 RPM / 250K 输入 TPM）；OpenAI 兼容 `https://api.experientiallabs.ai/v1`，试用 `gpt-6-luna:free`（官方文档 `<slug>:free` 为仅免费、超额停用不扣费）；⚠️ **须 $1 绑卡验证**（官方称临时冻结、自动释放，不充入余额），`/v1/models` 需 Key、实时列表未核实；统一 API 中转，**禁发敏感内容**。
- **⚠️ 纠正：Mistral 无免费 API 额度**
  - 官方文档今日直读确认：Free mode 只含 Vibe / Studio 试用额度，**不含 API 用量**，Free 账号的 Key 调用聊天接口报 **HTTP 402（code 2314）**，须开预付按量付费或升 Pro / Max / Team。第二节 Mistral 行已由「待测」改为「免费层已停」，旧「每月含免费额度」口径作废，勿再为此注册。
- **🔄 2026-12-25 实测变化**
  - **Hanzo AI 554 → 517** 个模型，今日实时列表中**无模型标 `free: true`**（复测时端点一度返回 502）；免费额度本就未公布数字，以控制台到账为准、勿充值。
  - **Vaaya 免费 ID 8 → 9**：`openrouter/free` 今日回归（全库仍为 **348**）；**cheapllm.shop 3 → 4** 个模型，新增付费的 `deepseek-v4.1-flash-1214-tee`，免费的 `qwen4-35b-a3b` 仍在列。
  - **BlockRun $0 可用性回落**：仍为 **126** 个模型、$0 共 **9 个**，标 `available: true` 的由昨日 4 个降至 **3 个**（`nvidia/nemotron-3-super-120b`、`nvidia/nemotron-3-nano-omni-30b-a3b-reasoning`、`poolside/laguna-xs-2.1`）。
  - **Kilo Gateway 479 → 480** 个模型，`isFree` 入口仍为 **15 个**；**OpenRouter 仍为 489** 个、`:free` **15 个**名单无变化；**Vercel AI Gateway 574 → 575** 个、$0 聊天路由仍为 **6 个**；**Requesty 841 → 838** 个、$0 聊天模型仍为 **4 个**；**LLM7.io 77 → 80** 个、免费档可用仍为 **6 个**。
  - **Openference / GrexLabs / OrcaRouter / Void AI / OVHcloud / Kado / Dahl / Synap / Pollinations / Berget AI / Plugsky / Coarena / Neuralwatt / Malibu 无变化**：今日实测仍为 **76（免费 2 个，`free_until` 不变）/ 304（`:free` 21 个）/ 218（免费 3 个）/ 99（53 个 free 档）/ 33 / 1 / 3 / 22 / 15 / 47（free 2 个）/ 7（$0 共 4 个）/ 26** 个模型，Pollinations `openai-fast`、Synap `qwen3-coder-30b`、Malibu 目录 **79** 条 `deepseek-v4.1-flash` 均在列。
  - **Novita AI 仍不收录**：官方 `GET /v1/models` 连续 **21 天 503**（12-05 起）；v3 端点今日 **43 个**模型，仍无 `apodex/apodex-1.1-mini`。
  - **⚠️ 未收录**：移动云 MoMA「2500 万 Tokens 免费试用（至 2026-12-31）」多源引述官方帮助页，但今日官方页直连失败、Base URL 与可用模型 ID 未能在官方页核实，暂不收录，领取前先在移动云控制台确认；CCode Free 是终端编程智能体内的额度、官方称其他工具须付费档，进不了 Magpie，不收。

## 🔥 2026-12-24 临期与避坑速报

- **🚨 已到期 / 临期**
  - **OpenCode Zen 免费池 10 → 9**：`subq-savant-1.4-free` 今日已退出实时列表（全库 146 → **145**）；`muse-ember-1.1-free` 仍在。xKiro `subquadratic/subq-savant-1.4:free` 今日仍在、$0 免费模型仍为 **42 个**（全库 **144**），Ember 入口仍未回归，优先消耗。
  - **Openference 免费池 3 → 2**：`DeepSeek-V4.1-Flash-1017-Free` 今日已退出实时列表（原 `free_until` 为 2026-12-31，提前下线）；剩 `DeepSeek-V4.1-Flash-1214-Free`（至 2027-01-31）与 `Qwen4-35B-A3B-Uncensored-Free`（至 2026-12-31）；全库 78 → **76** 个模型。
  - 领取窗口均至 **`2026-12-31`**：**七牛云 Conatus**、**微信 AI 小程序成长计划**、**腾讯云 TokenHub**、**超算互联网 SCNet MaaS**。
  - **Inception Mercury API 将于 `2026-12-28` 关停**，100M 免费额度须关停前用完。
- **✅ 2026-12-24 新增待测（7 家，见第二节）**
  - **TokenRouter**：官方模型目录 2 个模型标价 $0：`deepseek/deepseek-v4.1-flash-1214-free`、`nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free`；OpenAI 兼容 `https://api.tokenrouter.com/v1`；⚠️ 免费限额/截止/免绑卡官方未公布，未核实；统一 API 中转，**禁发敏感内容**（勿与 BYOK 网关 tokenrouter.io 混淆）。
  - **dl.new**：官方 Free 档每周 **10M DeepSeek V4.1 Flash tokens**（按缓存命中折算，周一 00:00 UTC 重置，用完暂停、无超额收费），免绑卡、GitHub 登录；OpenAI 兼容 `https://api.dl.new/v1`，试用 `deepseek/deepseek-v4.1-flash-1214`。
  - **AxForge**：每 30 天 **3M 免费 serverless tokens**（launch offer，可变更）；⚠️ **须绑卡验证**（Stripe card check、不扣款，每卡 12 个月限解锁一次）；OpenAI 兼容 `https://api.axforge.ai/v1`，试用 `qwen3.8-27b`（官方文档清单，实时列表需 Key 未核实）。
  - **Nebius Token Factory**：Builder Program 免费加入送 **$25 Token Factory credit**（发放后 90 天过期，官方条款）；OpenAI 兼容 `https://api.tokenfactory.nebius.com/v1/`，试用 `deepseek-ai/DeepSeek-V4.1-Flash-1017`（官方公开目录在列）；⚠️ 账单文档称 onboarding 须建 billing account 且需银行卡、有自动扣款机制，$25 能否免绑卡用掉未核实，领前留意。
  - **Lyceum**：新账号 **$20 注册赠金**（官方称不过期）；⚠️ **须绑卡验证**（Stripe 保存支付方式做检查，官方称不扣费），赠金用完后按量后付费，建议给 Key 设 spend limit；OpenAI 兼容 `https://api.lyceum.technology/openai/v1`，试用 `z-ai/glm-5.3-flash`（官方文档模型表，实时列表需 Key 未核实）。
  - **Neuralwatt**：添加支付方式得试用额度，⚠️ **官方口径冲突**（FAQ 称 $5/30 天，文档称 $1），以控制台到账为准；OpenAI 兼容 `https://api.neuralwatt.com/v1`，试用 `glm-5.3-flash`（实时 `/v1/models` 今日实测在列，共 26 个）；Trial 并发 2、仅供评估。
  - **腾讯云 EdgeOne Makers**：免费版内置模型 **500,000 tokens/月**（官方限额文档，商业化后可调整），官方称无需信用卡；OpenAI 兼容 `https://ai-gateway.edgeone.link/v1`，试用 `@makers/deepseek-flash`；仅供技术验证、不建议生产。
- **🔄 2026-12-24 实测变化**
  - **BlockRun $0 可用性回升**：仍为 **126** 个模型、$0 共 **9 个**，标 `available: true` 的由昨日 2 个增至 **4 个**（`nvidia/nemotron-3-super-120b`、`nvidia/nemotron-3-nano-omni-30b-a3b-reasoning`、`nvidia/nemotron-3.5-lightning`、`poolside/laguna-xs-2.1`）。
  - **Vaaya 350 → 348** 个模型，免费 ID 9 → **8 个**（`openrouter/free` 已不在列）；**LLM7.io 91 → 77** 个模型，免费档可用仍为 **6 个**、名单无变化。
  - **OpenRouter 487 → 489** 个模型，`:free` 仍为 **15 个**（含 `openrouter/free`）；**Kilo Gateway 478 → 479** 个，`isFree` 入口仍为 **15 个**。
  - **Vercel AI Gateway 570 → 574** 个模型，$0 聊天路由仍为 **6 个**；**Requesty 840 → 841** 个，$0 聊天模型仍为 **4 个**；**OrcaRouter 216 → 218** 个，免费 ID 仍为 **3 个**。
  - **GrexLabs / Void AI / OVHcloud / Kado / Dahl / Synap / Pollinations / Berget AI / Plugsky / cheapllm.shop / Hanzo AI / Coarena / Malibu 无变化**：今日实测仍为 **304（`:free` 21 个）/ 99（53 个 free 档）/ 33 / 1 / 3 / 22 / 15 / 47（free 2 个）/ 3 / 554 / 7（$0 共 4 个）** 个模型，Pollinations `openai-fast`、Synap `qwen3-coder-30b`、Malibu 目录 **79** 条 `deepseek-v4.1-flash` 均在列。
  - **Novita AI 仍不收录**：官方 `GET /v1/models` 连续 **20 天 503**（12-05 起）；v3 端点今日 **43 个**模型，仍无 `apodex/apodex-1.1-mini`。
  - **⚠️ 不收录**：Keenable / Gainflow 是搜索抓取 API、非模型推理，进不了 Magpie；MegaSeek 运营方不明、额度异常大不收；OakLM 官方无出处；金山云星流免费额度无官方出处，未核实不写。

## 🔥 2026-12-23 临期与避坑速报

- **🚨 已到期 / 临期**
  - **Meta Muse Ember 1.1 / SubQ Savant 1.4 免费窗口已过，入口继续收窄**：今日实测 OpenCode Zen `muse-ember-1.1-free`、`subq-savant-1.4-free` 仍在实时列表；**xKiro 的 `meta/muse-ember-1.1:free` 今日已退出**（`subquadratic/subq-savant-1.4:free` 仍在），OpenRouter / Kilo 的 Ember 入口仍未回归，以实时列表为准、优先消耗。
  - 领取窗口均至 **`2026-12-31`**：**七牛云 Conatus**、**微信 AI 小程序成长计划**、**腾讯云 TokenHub**、**超算互联网 SCNet MaaS**。
  - **Inception Mercury API 将于 `2026-12-28` 关停**，100M 免费额度须关停前用完。
- **✅ 2026-12-23 新增待测（4 家，见第二节）**
  - **Inferaft**：官方定价页已核实，免套餐、免绑卡，每日 **500 万 Tokens**（输入+输出合计，00:00 UTC 重置，任意 5 小时内上限 200 万，2 并发），仅限 DeepSeek V4.1 Flash，**至 `2027-03-30`**；OpenAI 兼容 `https://inferaft.com/v1`，试用模型 `deepseek-v4.1-flash`（第三方目录在列；`/v1/models` 需 Key、实时列表未核实）；其余模型须付费套餐/额度。
  - **Plugsky**：官方文档已核实 Free 档 **$0、免绑卡**，新账号（2026-11-02 起）每日 **100 次请求 / 50,000 Tokens**、30 RPM、1 并发、单请求输入 ≤32K / 输出 ≤2K；OpenAI 兼容 `https://api.plugsky.com/v1`，实时 `/v1/models` 今日实测共 **47** 个模型，免费档 2 个：`plugsky-micro`、`plugsky-lite`；统一 API 中转，**禁发敏感内容**。
  - **cheapllm.shop**：官方文档已核实 `qwen4-35b-a3b` **免费、无每小时上限、免绑卡**（每账号最多 4 并发，1M 上下文，支持图文）；OpenAI 兼容 `https://cheapllm.shop/v1`（另支持 Anthropic `/v1/messages`），实时 `/v1/models` 今日实测共 **3** 个模型，该 ID 在列；⚠️ DeepSeek 两款已改为**仅预付额度付费、无免费档**（旧「每小时免费额度」口径已过期，勿再照抄），免费模型官方称可随时限流或撤下，**禁转售/共享代理、禁发敏感内容**。
  - **Hanzo AI**：OpenAI 兼容 `https://api.hanzo.ai/v1`，实时 `/v1/models` 今日实测共 **554** 个模型，标 `free` 的聊天模型在列（如 `hanzo/zen`、`zen-coder`、`zen-vl`、`nvidia/nemotron-3-ultra-550b-a55b`）；⚠️ **免费额度官方未公布数字**（官方 agents 页仅称注册送少量免费额度），第三方 12-22 称其免费 API 已取消、API 转按量付费，与实时列表口径冲突，**以控制台到账为准、未核实前勿充值**；统一 API 中转，**禁发敏感内容**。
- **🔄 2026-12-23 实测变化**
  - **OpenRouter `:free` 仍为 15 个（一出一进）**：`scaledown/toolcall-fast:free` 已退出，`particle-ai/particle-1:free` 再次回归；全库 488 → **487** 个模型。**Kilo Gateway `isFree` 入口仍为 15 个**（同步同一出一进），全库仍为 **478** 个。
  - **xKiro 145 → 144** 个模型，输入输出均 $0 的免费模型 43 → **42 个**（Ember 入口退出，见上）。
  - **Coarena 目录大变**：10 → **7** 个模型，计价 $0 的 7 → **4 个**（`gpt-6-1-sol`、`gpt-6-1-terra`、`gpt-6-2-sol`、`gpt-6-luna`）；原 `deepseek-v4-1-flash-1017`、`glm-5-3-free`、`recursive-flint-v1-1-free` 已不在实时列表，第二节试用模型已更新。
  - **BlockRun 124 → 126** 个模型，$0 仍为 **9 个**，标 `available: true` 的由昨日 4 个降至 **2 个**（`nvidia/nemotron-3-ultra-550b`、`poolside/laguna-xs-2.1`），以实测为准。
  - **Openference 69 → 78** 个模型，免费池仍为 **3 个**、名单与 `free_until` 无变化；**Vaaya 346 → 350** 个模型，免费 ID 仍为 **9 个**（`deepseek/deepseek-v4.1-flash:free` 在列）；**Vercel AI Gateway 566 → 570** 个模型，$0 聊天路由仍为 **6 个**；**Requesty 838 → 840** 个模型，$0 聊天模型仍为 **4 个**；**LLM7.io 92 → 91** 个模型，免费档可用仍为 **6 个**。
  - **OpenCode Zen / GrexLabs / OrcaRouter / Void AI / OVHcloud / Kado / Dahl / Synap / Pollinations / Berget AI / Malibu 无变化**：今日实测仍为 **146（免费 10 个）/ 304（`:free` 21 个）/ 216（免费 3 个）/ 99（53 个 free 档）/ 33 / 1 / 3 / 22 / 15** 个模型，Pollinations `openai-fast`、Synap `qwen3-coder-30b` 仍在列，Malibu 公开目录仍为 **79** 条、`deepseek-v4.1-flash` 在列。
  - **Novita AI 仍不收录**：官方 `GET /v1/models` 连续 **19 天 503**（12-05 起）；v3 端点今日 **47 个**模型，仍无 `apodex/apodex-1.1-mini`。

## 🔥 2026-12-22 临期与避坑速报

- **🚨 已到期 / 临期**
  - **Meta Muse Ember 1.1 / SubQ Savant 1.4 免费窗口已过，入口仍在**：今日实测 OpenCode Zen `muse-ember-1.1-free`、`subq-savant-1.4-free` 与 xKiro `meta/muse-ember-1.1:free`、`subquadratic/subq-savant-1.4:free` 仍在实时列表；OpenRouter / Kilo 的 Ember 入口仍未回归，以实时列表为准、优先消耗。⚠️ **Vercel 的 SubQ 已转付费**（见下）。
  - 领取窗口均至 **`2026-12-31`**：**七牛云 Conatus**、**微信 AI 小程序成长计划**、**腾讯云 TokenHub**、**超算互联网 SCNet MaaS**。
  - **Inception Mercury API 将于 `2026-12-28` 关停**，100M 免费额度须关停前用完。
- **✅ 2026-12-22 新增待测（3 家，见第二节）**
  - **GrexLabs**：官方页已核实 `:free` 模型**免注册、免 Key、免绑卡**（fair-use 口径，官方称不限量；第三方 12-17 称无 Key 每 IP 100 次/天、免费 Key 1,000 次/天，口径冲突以实测为准）；OpenAI 兼容 `https://www.grexlabs.in/api/v1`，实时 `/v1/models` 今日实测共 **304** 个模型、`:free` **21 个**（含 `auto:free`、`deepseek/deepseek-v4:free`、`moonshotai/kimi-k4:free`、`google/gemma-4-31b-it:free`）；统一 API 中转，**禁发敏感内容**。
  - **OrcaRouter**：官方 offers 页已核实旋转 $0 模型、免绑卡，**10 RPM / 50 次/天**（累计付费 $20 后升 20 RPM / 800 次/天）；OpenAI 兼容 `https://api.orcarouter.ai/v1`，实时 `/v1/models` 今日实测共 **216** 个模型，免费 ID **3 个**：`orcarouter/free`、`deepseek/deepseek-v4.1-flash-1214-free`、`z-ai/glm-5.3-flash-free`；⚠️ 须绑定有历史的 GitHub 账号（或已有付费记录）才开放免费模型；统一 API 中转，**禁发敏感内容**。
  - **Coarena**：此前公开端点连续 503/403 未收录，今日恢复；官方文档口径（多源引述）每日 **$5 模型用量免费、免绑卡、30 RPM / 2 并发**；OpenAI 兼容 `https://coarena.ai/api/v1`，实时 `/api/v1/models` 今日实测共 **10** 个模型、计价 $0 的 **7 个**（含 `deepseek-v4-1-flash-1017`、`glm-5-3-free`、`gpt-6-luna`、`recursive-flint-v1-1-free`，其余 3 个计价非 $0 慎用）；⚠️ 提示词/回复可能被存储用于 arena 数据，**禁发敏感内容**，免费额度以控制台为准。
- **🔄 2026-12-22 实测变化**
  - **Vercel AI Gateway 549 → 566** 个模型，$0 聊天路由 8 → **6 个**（`langchain/raven-1`、`nvidia/nemotron-3.5-lightning-free`、`recursive/flint-v1.1`、`reflection/beam-contributor`、`scaledown/toolcall`、`stealth/glyph-cluster`）；⚠️ `subquadratic/subq-savant-1.4` 与 `subq-snap-1.3` 今日计价已非 $0，勿再按免费调用。
  - **Kilo Gateway 474 → 478** 个模型，`isFree` 入口 14 → **15 个**（含 `reflection/beam-contributor`、`stealth/glyph-cluster`）；**OpenRouter 479 → 488** 个模型，`:free` 仍为 **15 个**、名单无变化。
  - **OpenCode Zen 144 → 146** 个模型，免费池仍为 **10 个**，名单无变化；**Requesty 831 → 838** 个模型，$0 聊天模型仍为 **4 个**；**LLM7.io 91 → 92** 个模型，免费档可用仍为 **6 个**。
  - **BlockRun $0 模型可用性回升**：仍为 **124** 个模型、$0 共 **9 个**，标 `available: true` 的由昨日 3 个增至 **4 个**（`nvidia/nemotron-3-super-120b`、`nvidia/nemotron-3-nano-omni-30b-a3b-reasoning`、`nvidia/nemotron-3.5-lightning`、`poolside/laguna-xs-2.1`），以实测为准。
  - **Malibu 公开目录恢复**：今日 **79** 条，`deepseek-v4.1-flash` 在列（昨日空响应、12-20 为 76 条）。
  - **Openference / xKiro / Vaaya / Void AI / OVHcloud / Kado / Dahl / Synap / Pollinations / Berget AI 无变化**：今日实测仍为 **69（3 个免费）/ 145（43 个 $0）/ 346（9 个免费 ID）/ 99（53 个 free 档）/ 33 / 1 / 3 / 22 / 15** 个模型，Pollinations `openai-fast`、Synap `qwen3-coder-30b` 仍在列。
  - **Novita AI 仍不收录**：官方 `GET /v1/models` 连续 **18 天 503**（12-05 起）；v3 端点今日 **47 个**模型，仍无 `apodex/apodex-1.1-mini`。

## 🔥 2026-12-21 临期与避坑速报

- **🚨 已到期 / 临期**
  - **Meta Muse Ember 1.1 / SubQ Savant 1.4 免费窗口已过，入口仍在**：今日实测 OpenCode Zen `muse-ember-1.1-free`、`subq-savant-1.4-free` 与 xKiro `meta/muse-ember-1.1:free`、`subquadratic/subq-savant-1.4:free` 仍在实时列表；OpenRouter / Kilo 的 Ember 入口仍未回归，以实时列表为准、优先消耗。
  - 领取窗口均至 **`2026-12-31`**：**七牛云 Conatus**、**微信 AI 小程序成长计划**、**腾讯云 TokenHub**、**超算互联网 SCNet MaaS**。
  - **Inception Mercury API 将于 `2026-12-28` 关停**，100M 免费额度须关停前用完。
- **🔄 2026-12-21 实测变化**
  - **Openference 免费池 4 → 3**：`Inkling-2-Mini-Uncensored-Free` 今日已退出实时列表（原 `free_until` 为 2026-12-31，提前下线）；剩 `DeepSeek-V4.1-Flash-1214-Free`（至 2027-01-31）、`DeepSeek-V4.1-Flash-1017-Free` 与 `Qwen4-35B-A3B-Uncensored-Free`（均至 2026-12-31）；全库 71 → **69** 个模型。
  - **xKiro 148 → 145** 个模型，输入输出均 $0 的免费模型 46 → **43 个**（Ember / Savant 入口仍在；原试用 `deepseek/deepseek-v4.1-flash-free`、`z-ai/glm-5.3-flash-free` 已不在列表）。
  - **BlockRun $0 模型可用性回落**：仍为 **124** 个模型、$0 共 **9 个**，但标 `available: true` 的由昨日 6 个降至 **3 个**（`nvidia/nemotron-3-nano-omni-30b-a3b-reasoning`、`poolside/laguna-xs-2.1`、`thinkingmachines/inkling-2-small`），以实测为准。
  - **OpenCode Zen 137 → 144** 个模型，免费池仍为 **10 个**，名单无变化。
  - **Groq 免费档限额已下调**：第三方 12-15 / 12-20 读官方限速页确认，自 **2026-12-14** 起 `openai/gpt-oss-120b`、`openai/gpt-oss-20b`、`qwen/qwen3.8-27b` 由 30 RPM / 1,000 RPD 降至 **10 RPM / 100 RPD**（8K TPM / 200K TPD 不变），第二节 Groq 行已更新。
  - **OpenRouter / Kilo / Vaaya / Vercel / Requesty / Void AI / OVHcloud / Kado / Dahl / Synap / Pollinations / LLM7.io / Berget AI 无变化**：今日实测仍为 **479（`:free` 15 个）/ 474（`isFree` 14 个）/ 346（9 个免费 ID）/ 549（$0 路由 8 个）/ 831（4 个 $0 聊天模型）/ 99（53 个 free 档）/ 33 / 1 / 3 / 22 / 91（6 个免费档可用）/ 15** 个模型，Pollinations `openai-fast`、Synap `qwen3-coder-30b` 仍在列。
  - **Novita AI 仍不收录**：官方 `GET /v1/models` 连续 **17 天 503**（12-05 起）；v3 端点今日 **47 个**模型，仍无 `apodex/apodex-1.1-mini`；**Malibu / Coarena 今日未核实**（Malibu 公开目录今日空响应），不据此判定下线。
  - **⚠️ Together AI / Articul8 不收录**：Together 官方定价页 `Prism-ML/Ternary-Bonsai-27B` 虽标 Free，但官方文档称无免费试用、须先充值至少 $15 才能建 Key 调用，零余额领不到；Articul8 Bivia 前 10,000 名送 10 亿 Tokens（官方页、免绑卡），但它是**决策模型**（只回结构化判定、不生成文本，走 `/bivia/*` 专用端点），接不进 Magpie 聊天路由，按 $0.042/百万输入 Tokens 折算约 $42，勿当聊天额度。

## 🔥 2026-12-20 临期与避坑速报

- **🚨 已到期 / 临期**
  - **Meta Muse Ember 1.1 / SubQ Savant 1.4 免费窗口已过，入口仍在**：今日实测 OpenCode Zen `muse-ember-1.1-free`、`subq-savant-1.4-free` 与 xKiro `meta/muse-ember-1.1:free`、`subquadratic/subq-savant-1.4:free` 仍在实时列表；OpenRouter / Kilo 的 Ember 入口仍未回归，以实时列表为准、优先消耗。
  - 领取窗口均至 **`2026-12-31`**：**七牛云 Conatus**、**微信 AI 小程序成长计划**、**腾讯云 TokenHub**、**超算互联网 SCNet MaaS**。
  - **Inception Mercury API 将于 `2026-12-28` 关停**，100M 免费额度须关停前用完。
- **✅ 2026-12-20 新增待测（2 家，见第二节）**
  - **LLM7.io**：OpenAI 兼容 `https://api.llm7.io/v1`，实时 `/v1/models` 今日实测共 **91** 个模型，其中 `usage_based_only: false`（非纯按量、免费档可用口径）**6 个**：`gemma4:31b`、`gpt-oss:120b`、`gpt-oss:20b`、`kimi-k2.7-code`、`minimax-m3`、`mistral-Nemo-Instruct-2407`；⚠️ 官方当前未公布免费额度 / 限速数字（旧 limits 页已下线，第三方 12-04 实测无 Key 仅少量请求即 429），免费 token 额度**未核实**，以控制台为准；统一 API 中转，**禁发敏感内容**。
  - **Berget AI**：官方定价页已核实 Trial 档含 **€5 起始额度**、无需订阅即可试 API，75 RPM；OpenAI 兼容 `https://api.berget.ai/v1`，实时 `/v1/models` 今日实测共 **15** 个模型（含 `zai-org/GLM-5.3-Flash`、`moonshotai/Kimi-K3.1-Pro`、`google/gemma-4-31B-it`、`deepseek-ai/DeepSeek-V4.1-Flash-1214`）；⚠️ 官方文档称建号须绑卡（以注册页为准），€5 用完后须开 €25/月起的套餐、无纯按量付费，**无长期免费层**。
- **🔄 2026-12-20 实测变化**
  - **OpenRouter `:free` 14 → 15**：新增 `prime-intellect/intellect-4:free`（实时列表计价 $0）；全库 478 → **479** 个模型。**Kilo Gateway `isFree` 入口 13 → 14**（同步新增同一模型），全库仍为 **474** 个。
  - **BlockRun $0 模型可用性好转**：仍为 **124** 个模型、$0 共 **9 个**，但标 `available: true` 的由昨日 2 个增至 **6 个**（`nvidia/nemotron-3-super-120b`、`nvidia/nemotron-3-nano-omni-30b-a3b-reasoning`、`nvidia/nemotron-3.5-lightning`、`nvidia/nemotron-3-ultra-550b`、`poolside/laguna-xs-2.1`、`thinkingmachines/inkling-2-small`），其余 3 个仍标 `available: false`，以实测为准。
  - **OpenCode Zen 135 → 137** 个模型，免费池仍为 **10 个**（`muse-ember-1.1-free`、`subq-savant-1.4-free` 仍在）；**Vaaya 344 → 346** 个模型，免费 ID 8 → **9 个**（新增嵌入模型 `qwen/qwen3-embedding-8b:free`）。
  - **Vercel AI Gateway 553 → 549** 个模型，$0 路由今日见 **8 个**（`langchain/raven-1`、`nvidia/nemotron-3.5-lightning-free`、`recursive/flint-v1.1`、`reflection/beam-contributor`、`scaledown/toolcall`、`stealth/glyph-cluster`、`subquadratic/subq-savant-1.4`、`subquadratic/subq-snap-1.3`）。
  - **Openference / xKiro / Void AI / Requesty / OVHcloud / Kado / Dahl / Synap / Pollinations / Malibu 无变化**：今日实测仍为 **71（4 个免费）/ 148（46 个 free）/ 99（53 个 free 档）/ 831（4 个 $0 聊天模型）/ 33 / 1 / 3 / 22** 个模型（Synap `qwen3-coder-30b` 仍在列），Pollinations `openai-fast` 仍在列，Malibu 公开目录仍为 **76** 条、`deepseek-v4.1-flash` 在列。
  - **Novita AI 仍不收录**：官方 `GET /v1/models` 连续 **16 天 503**（12-05 起）；v3 端点今日 **47 个**模型，仍无 `apodex/apodex-1.1-mini`；**Coarena 今日未核实**，模型 ID 未能在实时列表复核。

## 🔥 2026-12-19 临期与避坑速报

- **🚨 已到期 / 临期**
  - **Meta Muse Ember 1.1 / SubQ Savant 1.4 免费窗口已过，入口仍在**：今日实测 OpenCode Zen `muse-ember-1.1-free`、`subq-savant-1.4-free` 与 xKiro `meta/muse-ember-1.1:free`、`subquadratic/subq-savant-1.4:free` 仍在实时列表；OpenRouter / Kilo 的 Ember 入口仍未回归，以实时列表为准、优先消耗。
  - 领取窗口均至 **`2026-12-31`**：**七牛云 Conatus**、**微信 AI 小程序成长计划**、**腾讯云 TokenHub**、**超算互联网 SCNet MaaS**。
  - **Inception Mercury API 将于 `2026-12-28` 关停**，100M 免费额度须关停前用完。
- **✅ 2026-12-19 新增待测（2 家，见第二节）**
  - **BlockRun**：官方免费页已核实**免注册、免 Key、免绑卡**（免费模型可无鉴权调用，付费模型走 USDC x402 / 预付 Key）；OpenAI 兼容 `https://blockrun.ai/api/v1`，实时 `/v1/models` 今日实测共 **124** 个模型、输入输出均 $0 的 **9 个**（含 `nvidia/nemotron-3-ultra-550b`、`poolside/laguna-xs-2.1`、`nvidia/nemotron-3.5-lightning`、`nvidia/minimax-m3.1-flash`、`stepfun/step-5-preview`）；⚠️ 今日列表中仅 `nvidia/nemotron-3-ultra-550b` 与 `poolside/laguna-xs-2.1` 标 `available: true`，其余 7 个 $0 模型标 `available: false`，能否调通以实测为准；免费请求体上限 128KB，上游免费档可能用提示词改进服务，**禁发敏感内容**。
  - **小米 MiMo 开放平台**：官方文档已核实 OpenAI 兼容 `https://api.xiaomimimo.com/v1`（按量付费 Key `sk-` 开头；Token Plan 走独立端点与 `tp-` Key，勿混用），试用模型 `mimo-v2.6-flash`（官方预置模型）；免费额度为赠金：第三方 12-11 引官方活动 FAQ 称大陆新号首次实名到账 **¥5**、注册 3 天内经邀请绑定双方各 **¥10**，均 **40 天有效**、仅抵 API 按量调用、不能买 Token Plan（**官方固定数额未直读，以控制台到账为准**）；⚠️ 百万亿 Token 激励计划已于 2026-05-28 截止，勿再照旧帖申请；`/v1/models` 需 Key、实时列表未核实。
- **🔄 2026-12-19 实测变化**
  - **Openference 免费池 3 → 4**：新增 `DeepSeek-V4.1-Flash-1214-Free`（$0，`free_until` 至 **2027-01-31**）；⚠️ 原 `DeepSeek-V4.1-Flash-1017-Free` 的 `free_until` 由 2027-01-31 **缩短至 2026-12-31**；全库 67 → **71** 个模型。
  - **Kilo Gateway 470 → 474** 个模型，`isFree` 入口 **14 → 13**；**OpenRouter `:free` 仍为 14 个**，名单无变化，全库 472 → **478** 个模型。
  - **OpenCode Zen 132 → 135** 个模型，免费池仍为 **10 个**（`muse-ember-1.1-free`、`subq-savant-1.4-free` 仍在）。
  - **Requesty 815 → 831** 个模型，$0 聊天模型仍为 **4 个**；**Vercel AI Gateway 547 → 553** 个模型，$0 路由今日见 8 个（含新增 `subquadratic/subq-snap-1.3`、`scaledown/toolcall`、`stealth/glyph-cluster`）。
  - **xKiro / Void AI / Vaaya / OVHcloud / Kado / Dahl / Synap / Pollinations / Malibu 无变化**：今日实测仍为 **148（46 个 free）/ 99（53 个 free 档）/ 344（8 个免费 ID）/ 33 / 1 / 3 / 22** 个模型（Synap `qwen3-coder-30b` 仍在列），Pollinations `openai-fast` 仍在列，Malibu 公开目录仍为 **76** 条、`deepseek-v4.1-flash` 在列。
  - **Novita AI 仍不收录**：官方 `GET /v1/models` 连续 **15 天 503**（12-05 起）；v3 端点今日 **47 个**模型，仍无 `apodex/apodex-1.1-mini`；**Coarena 今日未核实**，模型 ID 未能在实时列表复核。
  - **⚠️ Telnyx Pretrial $25 不收录**：官方帮助页称免绑卡送 $25 AI credits，但官方开发者文档（2026-10-16 更新）写明 Pretrial 账号**不能用 Inference / 建 AI Assistant**，升级后 $25 被 $5 通用额度替换——接不进 Magpie，勿为此注册。

## 🔥 2026-12-18 临期与避坑速报

- **🚨 已到期 / 临期**
  - **Meta Muse Ember 1.1 / SubQ Savant 1.4 免费窗口已过，入口仍在**：今日实测 OpenCode Zen `muse-ember-1.1-free`、`subq-savant-1.4-free` 与 xKiro `meta/muse-ember-1.1:free`、`subquadratic/subq-savant-1.4:free` 仍在实时列表且 $0，OpenRouter / Kilo 的 Ember 入口仍未回归，Vercel Ember 仍为付费（$0.07/$0.35 每百万 Tokens）；以实时列表为准、优先消耗。
  - 领取窗口均至 **`2026-12-31`**：**七牛云 Conatus**、**微信 AI 小程序成长计划**、**腾讯云 TokenHub**、**超算互联网 SCNet MaaS**。
  - **Inception Mercury API 将于 `2026-12-28` 关停**，100M 免费额度须关停前用完。
- **✅ 2026-12-18 新增待测（2 家，见第二节）**
  - **Requesty**：官方定价页已核实 Free 档 **$0、免绑卡**，免费模型每日 **200 次请求**；OpenAI 兼容 `https://router.requesty.ai/v1`，实时 `/v1/models` 今日实测共 **815** 个模型，输入输出均 $0 的聊天模型 **4 个**：`nvidia/nemotron-3.5-lightning-30b-a3b`、`nvidia/nemotron-3-ultra-550b-a55b`、`nvidia/nemotron-3-nano-omni-30b-a3b-reasoning`、`google/gemma-4-31b-it`；统一 API 中转，**禁发敏感内容**。
  - **云知声 Unisound U Plan**：官方 Token Plan 页已核实 **Free 档免费领**，每周 **2,500 积分**（每 7 天刷新、未用不结转），另含语音转写 / 合成、OCR 等专项赠额；OpenAI 兼容 `https://maas-api.unisound.com/v1`（端点实测存在、需 Key），试用模型 `u2-flash`；**须手机号登录并实名认证**，Free 档须手动领取、使用套餐专属 Key，`/v1/models` 需 Key、实时列表未核实，以控制台为准。
- **🔄 2026-12-18 实测变化**
  - **Kilo Gateway 469 → 470** 个模型，`isFree` 入口 **12 → 14**；⚠️ 此前计价非 $0 的 `~z-ai/glm-latest:free` 今日实时列表已为 **$0**，旧警告解除（仍以调用时控制台为准）。
  - **OpenRouter `:free` 仍为 14 个**，名单无变化；全库 473 → **472** 个模型。
  - **OpenCode Zen 130 → 132** 个模型，免费池仍为 **10 个**（`muse-ember-1.1-free`、`subq-savant-1.4-free` 仍在）。
  - **Void AI 100 → 99** 个模型，free 档 54 → **53** 个；**Vaaya 345 → 344** 个模型，免费 ID 仍为 8 个；**Vercel AI Gateway 543 → 547** 个模型，$0 路由仍在，另见 `fish-audio/s3-pro-free` 计价 $0（语音模型）；**Malibu** 公开目录 75 → **76** 条，`deepseek-v4.1-flash` 在列。
  - **Openference / xKiro / OVHcloud / Kado / Dahl / Synap / Pollinations 无变化**：今日实测仍为 **67（3 个免费，`free_until` 不变）/ 148（46 个 free 且 $0）/ 33 / 1 / 3 / 22** 个模型（Synap `qwen3-coder-30b` 仍在列），Pollinations `openai-fast` 仍在列。
  - **Novita AI 仍不收录**：官方 `GET /v1/models` 连续 **14 天 503**（12-05 起）；v3 端点今日 **47 个**模型，仍无 `apodex/apodex-1.1-mini`；**Coarena 仍不收录**：今日公开端点返回 **503**，模型 ID 未能在实时列表核实。

## 🔥 2026-12-17 临期与避坑速报

- **🚨 已到期 / 临期**
  - **Meta Muse Ember 1.1 免费窗口已结束**：今日实测 OpenRouter `meta/muse-ember-1.1:free`、Kilo 的 Ember 入口均已退出实时列表，Vercel `meta/muse-ember-1.1` 已转付费（$0.07/$0.35 每百万 Tokens）；但 **OpenCode Zen `muse-ember-1.1-free` 与 xKiro `meta/muse-ember-1.1:free` 今日仍在实时列表**，以实时列表为准、优先消耗。
  - **SubQ Savant 1.4**：Zen `subq-savant-1.4-free`、xKiro `subquadratic/subq-savant-1.4:free`、Vercel `subquadratic/subq-savant-1.4`（$0）今日仍在列。
  - 领取窗口均至 **`2026-12-31`**：**七牛云 Conatus**、**微信 AI 小程序成长计划**、**腾讯云 TokenHub**、**超算互联网 SCNet MaaS**（见下）。
  - **Inception Mercury API 将于 `2026-12-28` 关停**，100M 免费额度须关停前用完。
- **✅ 2026-12-17 新增待测（2 家，见第二节）**
  - **Inferbase**：官方文档已核实 Free 档 **$0、免绑卡**，每月 **5,000 次请求**；自有托管模型免费试用为组织创建后 **10 天内每日 50 次、每日 $0.50 用量**（10 RPM，单请求输入 ≤8,192、输出 ≤1,024 Tokens，仅限输出价 ≤$2/百万 Tokens 的模型；10 天后须至少充值一次 $10 才保留每日免费额）；OpenAI / Anthropic 双兼容 `https://api.inferbase.ai/v1`，试用模型 `auto`（官方文档在列，`/v1/models` 需 Key、实时列表未核实）；统一 API 中转，**禁发敏感内容**。
  - **超算互联网 SCNet MaaS**：官方活动页口径，活动期 **`2026-08-13` 至 `2026-12-31 23:59`** 内首次注册的新用户可免费领 **1,000 万 Tokens** 量包（模型 `GLM-5.3-Flash`，领后 30 天有效、实时到账；⚠️ 网传「1 亿 Tokens」与官方 MaaS 页 1,000 万口径不一致，**以控制台到账为准**）；免费量包用尽后自动扣现金余额，**用完前停用防扣费**；Base URL 未核实，以控制台为准。
- **🔄 2026-12-17 实测变化**
  - **OpenRouter `:free` 仍为 14 个（一出一进）**：`meta/muse-ember-1.1:free` 已下线，`openrouter/free` 自动路由计入；全库仍为 **473** 个模型。
  - **Kilo Gateway 470 → 469** 个模型，`isFree` 入口 **13 → 12**（Ember 退出；`stealth/glyph-cluster` 标 free 且 $0）；⚠️ `~z-ai/glm-latest:free` 计价仍**非 $0**，慎用。
  - **OpenCode Zen 129 → 130** 个模型，免费池仍为 **10 个**（`muse-ember-1.1-free`、`subq-savant-1.4-free` 仍在）。
  - **Kado 2 → 1** 个模型：实时列表今日仅剩 `kado`，`kado-overflow` 已不在列。
  - **xKiro 147 → 148** 个模型，free 档仍为 **46 个**；**Vaaya 343 → 345** 个模型，免费 ID 仍为 8 个；**Vercel AI Gateway 542 → 543** 个模型，Ember 转付费，其余 $0 路由仍在。
  - **Openference / Void AI / OVHcloud / Dahl / Synap / Pollinations 无变化**：今日实测仍为 **67（3 个免费，`free_until` 不变）/ 100（54 个 free 档）/ 33 / 3 / 22** 个模型，Pollinations `openai-fast` 仍在列；**Malibu** 公开目录今日恢复，`models` **75** 条，`deepseek-v4.1-flash` 在列。
  - **Novita AI 仍不收录**：官方 `GET /v1/models` 连续 **13 天 503**（12-05 起）；v3 端点今日 **47 个**模型，仍无 `apodex/apodex-1.1-mini`；**Coarena 今日未核实**：公开端点返回 302，模型 ID 未能在实时列表复核。

## 🔥 2026-12-16 临期与避坑速报

- **🚨 已到期 / 今日临期**
  - **天翼 TeleAI 领取窗口已于 `12-15` 结束**：没领的已领不了；已领券的须在领后 10 天内核销、核销后 30 天有效，并检查付费默认是否已关闭防自动扣费。
  - **packet.ai Token Factory 免费期已结束**（`12-16 00:00 UTC` 起按量计费）：真领了的立即停用/删 Key 防扣费。
  - **Meta Muse Ember 1.1 免费至今日 `12-15 23:59 PT`（北京时间今日 15:59）**（第三方口径，官方未核实）：今日上午实测 OpenRouter `meta/muse-ember-1.1:free`、Zen `muse-ember-1.1-free`、Kilo / xKiro / Vercel 的 Ember 入口仍在实时列表且 $0，临期优先消耗，明日复核是否下线。
  - **SubQ Savant 1.4 约至 `12-13` 的免费窗口已过**，但今日 Zen 的 `subq-savant-1.4-free` 与 xKiro 的 `subquadratic/subq-savant-1.4:free` **仍在实时列表**，以实时列表为准。
  - 领取窗口均至 **`2026-12-31`**：**七牛云 Conatus**、**微信 AI 小程序成长计划**、**腾讯云 TokenHub**（新用户免费包领取截止；领到后额度自领取日起 1 年有效）。
- **✅ 2026-12-16 新增待测（1 家，见第二节）**
  - **火山引擎方舟（豆包）**：官方文档口径为新用户注册即得**免费推理试用额度**，按模型分别计算、仅抵扣按 Token 后付费的在线推理，额度耗尽后调用失败（不开通后付费不自动扣费）；**各模型具体数额官方未公布固定表**（第三方多称每模型 50 万 Tokens，**未核实**，以控制台「开通管理」显示为准）；OpenAI 兼容 `https://ark.cn-beijing.volces.com/api/v3`，须实名、先在开通管理启用模型，`model` 填接入点 `ep-` ID 或控制台允许直传的 Model ID；⚠️ 建议开启安全体验模式，免费额度耗尽自动停用防误扣。
  - **⚠️ 避坑：美团 LongCat「每日 5500 万」是旧口径**：官方更新日志确认 `LongCat-Flash-Lite` / `Flash-Chat` / `Flash-Thinking` 等已于 **2026-05-29 退役**，网传每日额度帖勿再照抄，暂不收录。
- **🔄 2026-12-16 实测变化**
  - **OpenRouter `:free` 13 → 14**：新增 `scaledown/toolcall-fast:free`（实时列表计价 $0）；全库 469 → **473** 个模型。
  - **Kilo Gateway 免费入口 12 → 13**：同步新增 `scaledown/toolcall-fast:free`；全库 469 → **470** 个模型；⚠️ `~z-ai/glm-latest:free` 在 Kilo 实时列表里计价仍**非 $0**，慎用该 ID。
  - **OpenCode Zen 免费池仍为 10 个**，名单无变化（`subq-savant-1.4-free`、`muse-ember-1.1-free` 仍在）；全库仍为 **129** 个模型。
  - **Openference 全库 66 → 67**，3 个免费模型不变（`free_until` 复核：DeepSeek 至 2027-01-31、另两个至 12-31）；**Void AI 99 → 100** 个模型，free 档 53 → **54** 个；**xKiro 无变化**：仍为 **147** 个模型、**46 个** free 且 $0。
  - **OVHcloud / Kado / Dahl / Synap / Pollinations 无变化**：今日实测实时列表仍为 **33 / 2 / 3 / 22** 个模型（Synap `qwen3-coder-30b` 仍在列），Pollinations `openai-fast` 仍在列。
  - **Vaaya 340 → 343** 个模型，免费 ID 新增两个音频模型 `hexgrad/kokoro-82m:free`、`openai/whisper-large-v3-turbo:free`；**Vercel AI Gateway 539 → 542** 个模型，$0 路由（`meta/muse-ember-1.1`、`nvidia/nemotron-3.5-lightning-free`、`recursive/flint-v1.1`、`subquadratic/subq-savant-1.4`）仍在列。
  - **Novita AI 仍不收录**：官方 `GET /v1/models` 连续 **12 天 503**（12-05 起）；v3 端点今日实测仍为 **46 个**模型，仍无 `apodex/apodex-1.1-mini`，继续观察。
  - **Coarena / Malibu 今日未核实**：公开端点今日连接失败（昨日 Coarena 403、Malibu 目录 90 条），模型 ID 未能在实时列表复核，继续观察，不据此判定下线。

## 🔥 2026-12-15 临期与避坑速报

- **🚨 今日最后 1 天（路由优先消耗 / 还没领的抓紧）**
  - **天翼 TeleAI 领取窗口至今日 `12-15`**：10 亿 Tokens 资源包券，领后 10 天内核销、30 天有效，**还没领的今天抓紧**；开通后付费默认开启，领完须手动关闭防自动扣费。
  - **packet.ai Token Factory 免费至今日 `12-15`**（官方文档口径，`12-16 00:00 UTC` 起按量计费）：全部 Token $0，**真领了的 12-16 前停用/删 Key 防扣费**。
  - **Meta Muse Ember 1.1 免费至今日 `12-15 23:59 PT`**（第三方多源核实，官方未核实），之后 $0.07/$0.35 每百万 Tokens；今日实测 OpenRouter `meta/muse-ember-1.1:free`、Zen `muse-ember-1.1-free`、Kilo / xKiro / Vercel 的 Ember 入口仍在实时列表，明日复核是否下线。
  - **SubQ Savant 1.4 约至 `12-13` 的免费窗口已过**，但今日 Zen 的 `subq-savant-1.4-free` 与 xKiro 的 `subquadratic/subq-savant-1.4:free` **仍在实时列表**，以实时列表为准、临期优先消耗。
  - 领取窗口均至 **`2026-12-31`**：**七牛云 Conatus**、**微信 AI 小程序成长计划**、**腾讯云 TokenHub**（新用户免费包领取截止；领到后额度自领取日起 1 年有效）。
- **✅ 2026-12-15 新增待测（1 家，见第二节）**
  - **Vercel AI Gateway**：官方页面已核实，每团队每月 **$5 免费额度**（Free Credit，仅限 free-tier eligible 模型、限速低于付费档；买过 Credits 后免费额度结束）；OpenAI 兼容 `https://ai-gateway.vercel.sh/v1`，实时 `/v1/models` 今日实测共 **539** 个模型，$0 路由在列：`meta/muse-ember-1.1`（免费至 12-15）、`nvidia/nemotron-3.5-lightning-free`、`recursive/flint-v1.1`、`subquadratic/subq-savant-1.4`；⚠️ 第三方 12-14 核实称**须先绑有效支付方式**才能用免费额度（否则报 `403 customer_verification_required`，官方口径未核实），统一 API 中转，**禁发敏感内容**。
- **🔄 2026-12-15 实测变化**
  - **OpenRouter `:free` 11 → 13**：新增 `z-ai/glm-5.3:free` 与 `~z-ai/glm-latest:free`（实时列表计价均为 $0）；全库 466 → **469** 个模型。
  - **Kilo Gateway 免费入口 9 → 12**：新增 `z-ai/glm-5.3:free`、`~z-ai/glm-latest:free` 与 `upstage/solar-mini-4-5-free`；全库 465 → **469** 个模型；⚠️ 其中 `~z-ai/glm-latest:free` 在 Kilo 实时列表里计价**非 $0**（$1.40/$4.40 每百万 Tokens），疑似标价异常，调用前以控制台为准、慎用该 ID。
  - **OpenCode Zen 免费池仍为 10 个**，名单无变化（`subq-savant-1.4-free`、`muse-ember-1.1-free` 仍在）；全库 128 → **129** 个模型。
  - **Openference / Void AI / xKiro 无变化**：今日实测实时列表仍为 **66（3 个免费）/ 99（53 个 free 档）/ 147（46 个 free 且 $0）** 个模型。
  - **OVHcloud / Kado / Dahl / Pollinations 无变化**：今日实测实时列表仍为 **33 / 2 / 3** 个模型，Pollinations `openai-fast` 仍在列；**Synap 21 → 22** 个模型（`qwen3-coder-30b` 仍在列）；**Vaaya 339 → 340** 个模型，免费 ID 新增自动路由 `openrouter/free`；**Malibu** 公开目录仍为 **90** 条记录。
  - **Novita AI 仍不收录**：官方 `GET /v1/models` 连续 **11 天 503**（12-05 起）；v3 端点 `GET /v3/openai/models` 今日实测共 **46 个**模型（昨日 45），仍无 `apodex/apodex-1.1-mini`，继续观察。
  - **Coarena 仍不收录**：今日实测其公开模型端点返回 **403**（此前为 503），模型 ID 未能在实时列表核实，继续观察。

## 🔥 2026-12-14 临期与避坑速报

- **🚨 即将到期（路由优先消耗）**
  - **天翼 TeleAI 领取窗口至 `12-15`**（仅剩 1 天）：10 亿 Tokens 资源包券，领后 10 天内核销，**还没领的抓紧**；开通后付费默认开启，领完须手动关闭。
  - **packet.ai Token Factory 免费至 `12-15`**（官方文档口径，`12-16 00:00 UTC` 起按量计费）：全部 Token $0，仅剩约 1–2 天，路由优先消耗，**12-16 前记得停用/删 Key 防扣费**。
  - **Meta Muse Ember 1.1 直连免费至 `12-15 23:59 PT`**（第三方 12-09 核实，官方未核实），之后 $0.07/$0.35 每百万 Tokens；OpenRouter / Kilo / Zen / xKiro 的 `:free` 入口今日仍在。
  - **SubQ Savant 1.4 约至 `12-13` 的免费窗口已过**（第三方口径，官方未核实具体截止时间），但今日 OpenCode Zen 的 `subq-savant-1.4-free` 与 xKiro 的 `subquadratic/subq-savant-1.4:free` **仍在实时列表**，以实时列表为准、临期优先消耗。
  - 领取窗口均至 **`2026-12-31`**：**七牛云 Conatus**、**微信 AI 小程序成长计划**、**腾讯云 TokenHub**（新用户免费包领取截止；领到后额度自领取日起 1 年有效）。
- **✅ 2026-12-14 新增待测（3 家，见第二节）**
  - **Vaaya**：官方免费页已核实，每日 **200,000 Tokens**、30 RPM、免绑卡，须绑定注册满 90 天的 GitHub 账号（一号一 Key，印度时间午夜重置）；OpenAI 兼容 `https://vaaya.ai/api/llm/v1`，实时 `/v1/models` 今日实测共 **339** 个模型，免费 ID 在列：`vaaya/free`、`openai/gpt-oss-120b:free`、`deepseek/deepseek-v4-flash:free`、`google/gemma-4-26b-a4b-it:free`、`openai/gpt-oss-20b:free`；⚠️ 官方条款写明**免费模型不在中国大陆提供**，统一 API 中转，**禁发敏感内容**。
  - **Malibu**：官方文档已核实，GitHub / 即时邮箱账号每日 **1,000,000 免费 Tokens**（合资格标准 Apple Silicon 模型，UTC 午夜重置），免绑卡、无 KYC；OpenAI / Anthropic 双兼容 `https://api.malibu.tech/v1`，公开实时目录 `GET /v1/stats/router.json` 今日实测 **90** 条模型记录，试用 `deepseek-v4.1-flash` 在列（`/v1/models` 需 Key，未核实）；⚠️ 免费额度跑在社区 Apple Silicon 节点上，节点运营者可能看到提示词，**禁发敏感内容**；空钱包账号免费额度为 0，合资格模型以控制台为准。
  - **packet.ai Token Factory**：官方文档已核实，**全部 Token $0 至 `2026-12-15`**（`12-16 00:00 UTC` 起按量计费）；OpenAI 兼容 `https://api.packet.ai/v1`，官方模型页在列：`nvidia-deepseek-v4-1-flash-nvfp4`、`minimaxai-minimax-m3-1-flash`、`qwen-qwen2-5-1-5b-instruct`（`/v1/models` 需 Key，实时列表未核实）；⚠️ 须手机验证，免费期后自动从钱包扣费，**12-16 前停用/删 Key**。
- **🔄 2026-12-14 实测变化**
  - **OpenCode Zen 免费池仍为 10 个**，名单无变化（`subq-savant-1.4-free` 仍在）；全库 118 → **128** 个模型。
  - **OpenRouter `:free` 仍为 11 个 / Kilo Gateway 免费入口仍为 9 个**，名单无变化；全库仍为 **466 / 465** 个模型。
  - **Openference / Void AI / xKiro 无变化**：今日实测实时列表仍为 **66（3 个免费）/ 99（53 个 free 档）/ 147（46 个 free 且 $0）** 个模型。
  - **OVHcloud / Kado / Dahl / Synap / Pollinations 无变化**：今日实测实时列表仍为 **33 / 2 / 3 / 21** 个模型，Pollinations `openai-fast` 仍在列。
  - **Novita AI 仍不收录**：官方 `GET /v1/models` 连续 **10 天 503**（12-05 起）；v3 端点 `GET /v3/openai/models` 今日实测共 **45 个**模型，仍无 `apodex/apodex-1.1-mini`、也无 $0 模型，继续观察。
  - **Coarena 仍不收录**：今日实测其公开 `GET /api/v1/models` 仍返回 **503**，模型 ID 未能在实时列表核实，继续观察。

## 🔥 2026-12-13 临期与避坑速报

- **🚨 即将到期（路由优先消耗）**
  - **SubQ Savant 1.4 免费窗口约至 `12-13`**（第三方 12-07 核实，官方未核实具体截止时间，**今日约最后 1 天**）；OpenCode Zen 的 `subq-savant-1.4-free` 今日仍在列表，之后转 $0.10/$0.50 每百万 Tokens。
  - **Meta Muse Ember 1.1 直连免费至 `12-15 23:59 PT`**（第三方 12-09 核实，官方未核实），之后 $0.07/$0.35 每百万 Tokens、150 RPM / 3M TPM；OpenRouter / Kilo / Zen 的 `:free` 入口今日仍在。
  - **天翼 TeleAI 领取窗口至 `12-15`**（仅剩 2 天）：10 亿 Tokens 资源包券，领后 10 天内核销，**还没领的抓紧**。
  - 领取窗口均至 **`2026-12-31`**：**七牛云 Conatus**、**微信 AI 小程序成长计划**、**腾讯云 TokenHub**（新用户免费包领取截止；领到后额度自领取日起 1 年有效）。
- **✅ 2026-12-13 新增待测（1 家，见第二节）**
  - **xKiro AI**：官方定价文档已核实 **Free $0 档**，免费模型每日 **500K Tokens**（Telegram 验证后 **1M/天**），另含每日 20 次联网搜索；OpenAI 兼容 `https://api.xkiro.com/v1`，实时 `/v1/models` 今日实测共 **147** 个模型、**46 个**标注 free 且输入输出均 $0（含 `deepseek/deepseek-v4.1-flash-free`、`z-ai/glm-5.3-flash-free`、`qwen/qwen3.8-max:free`、`meta/muse-ember-1.1:free`）；统一 API 中转，**禁发敏感内容**，免费额度以控制台为准。
- **🔄 2026-12-13 实测变化**
  - **OpenCode Zen 免费池 11 → 10**：`seaglass-alpha-free` 已退出免费池；全库 119 → **118** 个模型。
  - **Openference 免费池 2 → 3（回归）**：`Qwen4-35B-A3B-Uncensored-Free` 昨日到期下线后今日**回归**实时列表，`free_until` 延至 **`2026-12-31`**；全库 65 → **66** 个模型。
  - **Void AI 缩水**：今日实测共 **99** 个模型（昨日 104），标注 free 档 56 → **53** 个，目录中仍无 $0 模型。
  - **OpenRouter `:free` 仍为 11 个 / Kilo Gateway 免费入口仍为 9 个**，名单无变化；全库仍为 **466 / 465** 个模型。
  - **OVHcloud / Kado / Dahl / Synap / Pollinations 无变化**：今日实测实时列表仍为 **33 / 2 / 3 / 21** 个模型，Pollinations `openai-fast` 仍在列。
  - **Novita AI 仍不收录**：官方 `GET /v1/models` 连续 **9 天 503**（12-05 起）；v3 端点 `GET /v3/openai/models` 今日实测共 **45 个**模型，仍无 `apodex/apodex-1.1-mini`、也无 $0 模型，继续观察。
  - **Coarena 仍不收录**：今日实测其公开 `GET /api/v1/models` 仍返回 **503 maintenance_mode**，模型 ID 未能在实时列表核实，继续观察。

## 🔥 2026-12-12 临期与避坑速报

- **🚨 即将到期（路由优先消耗）**
  - **SubQ Savant 1.4 免费窗口约至 `12-13`**（第三方 12-07 核实，官方未核实具体截止时间，**仅剩约 1 天**）；OpenCode Zen 的 `subq-savant-1.4-free` 今日仍在列表，之后转 $0.10/$0.50 每百万 Tokens。
  - **Meta Muse Ember 1.1 直连免费至 `12-15 23:59 PT`**（第三方 12-09 核实，官方未核实），之后 $0.07/$0.35 每百万 Tokens、150 RPM / 3M TPM；OpenRouter / Kilo / Zen 的 `:free` 入口今日仍在。
  - **天翼 TeleAI 领取窗口至 `12-15`**（仅剩 3 天）：10 亿 Tokens 资源包券，领后 10 天内核销，**还没领的抓紧**。
  - 领取窗口均至 **`2026-12-31`**：**七牛云 Conatus**、**微信 AI 小程序成长计划**、**腾讯云 TokenHub**（新用户免费包领取截止；领到后额度自领取日起 1 年有效）。
- **✅ 2026-12-12 新增待测（1 家，见第二节）**
  - **Pollinations Classic API**：**免注册、免 Key、免绑卡**（官方 APIDOCS 已核实）；OpenAI 兼容 `https://text.pollinations.ai/openai`，实时 `/models` 今日实测在列模型 `openai-fast`（GPT-6 Luna，无推理）；每 IP 文本 1 并发、间隔 ≥45 秒、每日最多 **100 条**（00:00 UTC 重置），提示词 ≤16,000 字符、回复 ≤1,500 Tokens；⚠️ best-effort 无可用性保证，仅适合低频兜底，**禁发敏感内容**。
- **🔄 2026-12-12 实测变化**
  - **Openference 免费池 3 → 2**：`Qwen4-35B-A3B-Uncensored-Free` 免费至 12-11 已到期，今日实时列表已无该 ID；剩 `DeepSeek-V4.1-Flash-1017-Free`（至 2027-01-31）与 `Inkling-2-Mini-Uncensored-Free`（至 12-31）；全库 66 → **65** 个模型。
  - **Kilo Gateway 免费入口 11 → 9**：`google/gemma-4-31b-it:free` 与 `liquid/lfm-3-1.7b:free` 已退出（OpenRouter 侧两者仍在）；全库 472 → **465** 个模型。
  - **OpenRouter `:free` 仍为 11 个**，名单无变化；全库 474 → **466** 个模型。
  - **OpenCode Zen 免费池仍为 11 个**，名单无变化；全库 117 → **119** 个模型。
  - **OVHcloud / Void AI / Kado / Dahl / Synap 无变化**：今日实测实时列表仍为 **33 / 104（56 个 free 档）/ 2 / 3 / 21** 个模型。
  - **Novita AI 仍不收录**：官方 `GET /v1/models` 连续 **8 天 503**（12-05 起）；v3 端点 `GET /v3/openai/models` 今日实测共 **45 个**模型，仍无 `apodex/apodex-1.1-mini`、也无 $0 模型，继续观察。
  - **Coarena 暂不收录**：第三方称每日 $5 免费额度、免绑卡，但今日实测其公开 `GET /api/v1/models` 返回 **503**，模型 ID 未能在实时列表核实，按规则暂不收录，持续观察。

## 🔥 2026-12-11 临期与避坑速报

- **🚨 即将到期（路由优先消耗）**
  - **Openference `Qwen4-35B-A3B-Uncensored-Free` 免费至 `2026-12-11`**（**今日最后 1 天**，路由优先消耗，明日复核是否下线）；`Inkling-2-Mini-Uncensored-Free` 至 **`2026-12-31`**；`DeepSeek-V4.1-Flash-1017-Free` 免费期延至 **`2027-01-31`**（实时列表 `free_until` 字段今日复核不变）。
  - **SubQ Savant 1.4 免费窗口约至 `12-13`**（第三方 12-07 核实，官方未核实具体截止时间）；OpenCode Zen 的 `subq-savant-1.4-free` 今日仍在列表，之后转 $0.10/$0.50 每百万 Tokens。
  - **Meta Muse Ember 1.1 直连免费至 `12-15 23:59 PT`**（第三方 12-09 核实，官方未核实），之后 $0.07/$0.35 每百万 Tokens、150 RPM / 3M TPM；OpenRouter / Kilo / Zen 的 `:free` 入口今日仍在。
  - **天翼 TeleAI 领取窗口至 `12-15`**（仅剩 4 天）：10 亿 Tokens 资源包券，领后 10 天内核销。
  - 领取窗口均至 **`2026-12-31`**：**七牛云 Conatus**、**微信 AI 小程序成长计划**、**腾讯云 TokenHub**（新用户免费包领取截止；领到后额度自领取日起 1 年有效）。
- **✅ 2026-12-11 新增待测（1 家，见第二节）**
  - **Synap by Linkrra**：官方账号页已核实「Free key · one model」「Free to sign up. No card needed」，免绑卡；OpenAI 兼容 `https://synap402.com/v1`，免费 Key 跑 **`qwen3-coder-30b`**（实时 `/v1/models` 今日实测共 21 个模型，该 ID 在列）；每日免费额度第三方称 100,000 Tokens + 50 次请求（**官方未写明数额，未核实**，以控制台为准）；统一 API 中转，**禁发敏感内容**。
- **🔄 2026-12-11 实测变化**
  - **OpenRouter `:free` 12 → 11**：`particle-ai/particle-1:free` **再次下线**（12-02 下线、12-04 回归、今日又退出）；全库 475 → **474** 个模型。
  - **Kilo Gateway 全库 476 → 472**，免费入口 12 → **11**（同上 `particle-ai/particle-1:free` 退出；实时列表中仍无 `~recursive/flint-latest:free` 与 `google/gemma-4-26b-a4b-it:free`）。
  - **OpenCode Zen 免费池仍为 11 个**，无变化；全库 116 → **117** 个模型。
  - **OVHcloud 无变化**：今日实测 `/v1/models` 仍为 **33 个**端点。
  - **Openference 无变化**：今日实测共 **66** 个模型，3 个免费聊天模型不变（`Qwen4-35B-A3B-Uncensored-Free` 免费至 12-11，**今日最后 1 天**）。
  - **Void AI 无变化**：今日实测共 **104** 个模型（昨日 103），**56 个**标注 free 档不变。
  - **Kado / Dahl 无变化**：今日实测实时列表仍为 **2 / 3** 个模型。
  - **Novita AI 仍不收录**：官方 `GET /v1/models` 连续 **7 天 503**（12-05 起）；今日改走 v3 端点 `GET /v3/openai/models`，实测共 **46 个**模型，仍无 `apodex/apodex-1.1-mini`、也无 $0 模型，继续观察。

## 🔥 2026-12-10 临期与避坑速报

- **🚨 即将到期（路由优先消耗）**
  - **Openference `Qwen4-35B-A3B-Uncensored-Free` 免费至 `2026-12-11`**（仅剩 1 天，路由优先消耗）；`Inkling-2-Mini-Uncensored-Free` 至 **`2026-12-31`**；`DeepSeek-V4.1-Flash-1017-Free` 免费期延至 **`2027-01-31`**（实时列表 `free_until` 字段今日复核不变）。
  - **SubQ Savant 1.4 免费窗口约至 `12-13`**（第三方 12-07 核实，官方未核实具体截止时间）；OpenCode Zen 的 `subq-savant-1.4-free` 今日仍在列表，之后转 $0.10/$0.50 每百万 Tokens。
  - **Meta Muse Ember 1.1 直连免费至 `12-15 23:59 PT`**（第三方 12-09 核实，官方未核实），之后 $0.07/$0.35 每百万 Tokens、150 RPM / 3M TPM；OpenRouter / Kilo / Zen 的 `:free` 入口今日仍在。
  - **天翼 TeleAI 领取窗口至 `12-15`**（仅剩 5 天）：10 亿 Tokens 资源包券，领后 10 天内核销。
  - 领取窗口均至 **`2026-12-31`**：**七牛云 Conatus**、**微信 AI 小程序成长计划**、**腾讯云 TokenHub**（新用户免费包领取截止；领到后额度自领取日起 1 年有效）。
- **✅ 2026-12-10 新增待测（1 家，见第二节）**
  - **Void AI**：OpenAI 兼容 `https://api.voidai.app/v1`，实时 `/v1/models` 今日实测 **103 个**模型、**56 个**标注 free 档（含 `gpt-oss-120b`、`gemma-4-31b-it` 等）；每日免费 credits（第三方称 125,000/天、100 RPM，**官方文档未写明数额，以控制台为准**）；⚠️ 目录中**无 $0 模型**，全部按 credits 计费，免费 credits 用完须充值；统一 API 中转，**禁发敏感内容**。
- **🔄 2026-12-10 实测变化**
  - **OpenCode Zen 免费池 12 → 11**：`flint-40b-free` 与 `tinsel-alpha-free` 已退出免费池；新增 `flint-v1.1-free`；全库 115 → **116** 个模型。
  - **OpenRouter `:free` 仍为 12 个**，无变化；全库 476 → **475** 个模型。
  - **Kilo Gateway 全库仍为 476**，免费入口仍为 **12** 个，无变化（实时列表中仍无 `~recursive/flint-latest:free` 与 `google/gemma-4-26b-a4b-it:free`）。
  - **OVHcloud 无变化**：今日实测 `/v1/models` 仍为 **33 个**端点。
  - **Openference 无变化**：今日实测共 **66** 个模型（昨日 67），3 个免费聊天模型不变（`Qwen4-35B-A3B-Uncensored-Free` 免费至 12-11，**仅剩 1 天**）。
  - **Kado / Dahl 无变化**：今日实测实时列表仍为 **2 / 3** 个模型。
  - **Novita AI 仍不收录**：官方 `GET /v1/models` 连续 **6 天 503**（12-05 起）；今日改走 v3 端点 `GET /v3/openai/models`，实测共 **46 个**模型，仍无 `apodex/apodex-1.1-mini`、也无 $0 模型，继续观察。
  - **⚠️ Cloudflare Workers AI 避坑**：第三方多源核实，Kimi K2.6/K2.7、GLM-5.2/5.3/5.3-Flash、DeepSeek V4/Pro 等前沿模型**须付费方式**（Workers Paid 或预付 AI Gateway credits），免费档调用报 403；每日免费 1 万 Neurons 仅覆盖非前沿模型（Llama、GPT-OSS 等），第二节 Cloudflare 行已加注。

## 🔥 2026-12-09 临期与避坑速报

- **🚨 即将到期（路由优先消耗）**
  - **Openference `Qwen4-35B-A3B-Uncensored-Free` 免费至 `2026-12-11`**（仅剩 3 天，路由优先消耗）；`Inkling-2-Mini-Uncensored-Free` 至 **`2026-12-31`**；`DeepSeek-V4.1-Flash-1017-Free` 免费期延至 **`2027-01-31`**（实时列表 `free_until` 字段，12-04 口径 12-31 已更新）。
  - 领取窗口均至 **`2026-12-31`**：**七牛云 Conatus**、**微信 AI 小程序成长计划**、**腾讯云 TokenHub**（新用户免费包领取截止；领到后额度自领取日起 1 年有效）。
- **✅ 2026-12-09 新增待测（4 家，见第二节）**
  - **Kado**：Managed Free **永久 $0 免费层、免绑卡、无付费档**（官方文档已核实）；OpenAI 兼容 `https://api.kado.so/v1`，模型 `kado`（DeepSeek-V4.1-Flash-1017，128K）/`kado-overflow`（DeepSeek-V4-Flash）；实时 `/v1/models` 今日实测在列（2 个）；每用户限速 60 RPM / 5 并发，软上限 200 次或 40 万 Tokens/天（超了切 overflow），硬上限 1,000 次 / 200 万 Tokens/天；⚠️ 广告资助（商业问题回答里可能插入合作方推荐）、每次请求须带 `safety_identifier`，**禁发敏感内容**。
  - **Dahl Inference**：注册送 **1 亿 Tokens 一次性额度**，免绑卡、免邮箱（用户名 + 指纹登录）；OpenAI 兼容 `https://inference.dahl.global/v1`；实时 `/v1/models` 今日实测 3 个模型：`MiniMaxAI/MiniMax-M2.7`、`deepseek-ai/DeepSeek-V4-Flash-0731`、`zai-org/GLM-5.3-Flash`；⚠️ 免费额度 **7 天无请求即清零**，新 Key 初始 0 额度、须先从池子里划拨；去中心化 Gonka 算力网关，**禁发敏感内容**。
  - **ModelBest（面壁智能）**：`MiniCPM-V-4.7-1B` / `MiniCPM-V-4.7-35B-A3B` 两款视觉模型**限时免费**（官方目录 `is_free`、输入输出均 $0，256K 上下文，图文+视频）；OpenAI / Anthropic 双兼容 `https://api.modelbest.cn/v1`（国际站 `https://api.modelbest.ai/v1`）；新用户另送 100 积分；⚠️ 国内站须大陆手机号登录，`/v1/models` 需 Key、实时列表未核实，以控制台为准；免费期无公布截止日，厂商承诺转付费前提前 1 周通知。
  - **百川智能 Baichuan AI**：新用户一次性 **¥80 赠金**（约 1,000 万 Baichuan2-Turbo Tokens），**3 个月有效**；OpenAI 兼容 `https://api.baichuan-ai.com/v1`；官方定价页原话已核实（2024-05-22 起新注册即送，第三方 11-24 复核）；免绑卡口径，模型较旧（Baichuan2-Turbo），以控制台为准。
- **🔄 2026-12-09 实测变化**
  - **Inception Mercury API 将于 `2026-12-28` 彻底关停**（官方 wind-down 公告，多方交叉核实）：100M 免费额度须在关停前用完，关停后 API 与平台数据均不可访问；此前「结束时间未公布」口径作废，第二节 Inception 行已更新。
  - **LG EXAONE 更名**：官方更新日志确认 `K-EXAONE 2.5` 已于 12-07 更名为 **`K-EXAONE`**（用法不变），试用模型 ID 改为 `k-exaone`；上下文 512K → **1M**（官方模型页已更新）。
  - **OpenRouter `:free` 11 → 12**：新增 `meta/muse-ember-1.1:free`（Meta 新模型）；全库 470 → **476** 个模型。
  - **Kilo Gateway 全库 471 → 476**，免费入口 11 → **12**（新增 `meta/muse-ember-1.1:free`；实时列表中仍无 `~recursive/flint-latest:free` 与 `google/gemma-4-26b-a4b-it:free`）。
  - **OpenCode Zen 免费池 11 → 12**：新增 `muse-ember-1.1-free`；全库 111 → **115** 个模型。
  - **OVHcloud 无变化**：今日实测 `/v1/models` 仍为 **33 个**端点。
  - **Openference 无变化**：今日实测仍为 **67** 个模型，3 个免费聊天模型不变（`Qwen4-35B-A3B-Uncensored-Free` 免费至 12-11，**仅剩 2 天**）。
  - **Novita AI 仍不收录**：官方 `GET /v1/models` 连续 **5 天 503**（12-05 起）；今日改走 v3 端点 `GET /v3/openai/models`，实测共 **46 个**模型（昨日 48），仍无 `apodex/apodex-1.1-mini`、也无 $0 模型，继续观察。
  - **⚠️ SubQ Savant 1.4 免费窗口临近**：第三方 12-07 核实称 SubQ 自家 API 的 Savant 1.4 免费至约 **12-13**，之后转 $0.10/$0.50 每百万 Tokens（官方未核实具体截止时间）；OpenCode Zen 的 `subq-savant-1.4-free` 今日仍在列表，继续观察。
- **✅ 2026-12-08 新增待测（2 家，见第二节）**
  - **天翼 AI 开放平台（TeleAI）星辰大模型**：10 亿 Tokens 资源包券免费送，模型 `Xing4.1-Preview`；领取窗口 **2026-11-27 至 12-15**，领后 10 天内核销，资源包 30 天有效；页面标价 ¥999、券后实付 **¥0**、免绑卡（第三方实测 walkthrough，官方活动页领取说明原话已交叉核实）；⚠️ **开通后付费默认开启**，资源包用尽后自动转按量计费，领完须手动关闭；Base URL 未核实，以控制台为准。
  - **Regolo.ai**：注册即开 **30 天试用、免绑卡**，全部 Core 模型可用（`deepseek-v4.1-flash`、`glm5.3`、`qwen3.8-27b`、`gpt-oss-120b` 等）；OpenAI 兼容 `https://api.regolo.ai/v1`（官方文档已核实）；每日额度以控制台为准（第三方称 100 万/天，**未核实**）；30 天到期后须订阅或按量，**无长期免费层**。
- **🔄 2026-12-08 实测变化**
  - **OpenRouter `:free` 12 → 11**：`baidu/ernie-5.5-flash-preview:free` 已下线（付费版 `baidu/ernie-5.5-flash-preview` 仍在，$0.28/$1.13 每百万 Tokens）；全库 464 → **470** 个模型。
  - **Kilo Gateway 全库 460 → 471**，免费入口仍为 **11 个**（9 个 `:free` + `kilo-auto/free` / `openrouter/free` 两个自动路由），但实时列表中已无 `~recursive/flint-latest:free` 与 `google/gemma-4-26b-a4b-it:free`（与 OpenRouter 列表不一致，以实时列表为准）。
  - **OpenCode Zen 免费池仍为 11 个**，无变化；全库 110 → **111** 个模型。
  - **OVHcloud 无变化**：今日实测 `/v1/models` 仍为 **33 个**端点。
  - **Openference 无变化**：今日实测仍为 **67** 个模型，3 个免费聊天模型不变（`Qwen4-35B-A3B-Uncensored-Free` 免费至 12-11，**仅剩 2 天**）。
  - **Inception Mercury API 将于 `2026-12-28` 彻底关停**（官方 wind-down 公告，12-09 核实）：100M 免费额度须在关停前用完，关停后 API 与平台数据均不可访问。
  - **天翼 TeleAI 领取窗口至 `12-15`**（仅剩 6 天）：10 亿 Tokens 资源包券，领后 10 天内核销。
  - **Novita AI 仍不收录**：官方 `GET /v1/models` 连续 **4 天 503**（12-05 起）；今日改走官方博客所载 v3 端点 `GET /v3/openai/models`，实测共 **48 个**模型，仍无 `apodex/apodex-1.1-mini`、也无 $0 模型，继续观察。
  - **Hetzner Inference API 免费实验已于今日（2026-12-08）结束**：官方实验页已改为“The experiment ended on 8 December 2026”；正式版按量计费、**无免费试用**，继续不收录。
- **✅ 2026-12-07 新增待测（1 家，见第二节）**
  - **LG EXAONE（K-EXAONE 2.5）**：LG AI Research 官方文档已核实：OpenAI 兼容 `https://api.exaone.ai/v1`，模型 `k-exaone_v2.5`（750B 总参数 / 31B 激活，524,288 上下文，纯文本、韩英双语）；自 **2026-11-09** 起免费开放（LG 官方新闻稿 + 文档更新日志口径），**结束时间官方未公布**；⚠️ 服务条款限定**非商用**、API Key **30 天有效**、须年满 19 岁；限速未公布，以控制台为准。
- **🔄 2026-12-07 实测变化**
  - **OpenRouter `:free` 仍为 12 个**，无变化；全库仍为 **464** 个模型。
  - **Kilo Gateway 免费池仍为 11 个**，无变化；全库仍为 **460** 个模型。
  - **OpenCode Zen 免费池仍为 11 个**，无变化；全库共 110 个模型。
  - **OVHcloud 无变化**：今日实测 `/v1/models` 仍为 **33 个**端点。
  - **Openference 无变化**：今日实测仍为 **67** 个模型，3 个免费聊天模型不变（`Qwen4-35B-A3B-Uncensored-Free` 免费至 12-11，**仅剩 4 天**）。
  - **Novita AI 仍不收录**：官方 `GET /v1/models` 连续 **3 天 503**（12-05 起）；今日改走官方博客所载 v3 端点 `GET /v3/openai/models`，实测共 **47 个**模型，其中无 `apodex/apodex-1.1-mini`、也无 $0 聊天模型（仅 2 个生图模型 `ming-image-0.1-design`，输入 $0 / 输出 $2 每百万 Tokens）；第三方称 apodex $0 的口径与实时列表不符，继续观察。
  - **Hetzner Inference API 结论：不收录**：官方实验页已将其列入 Completed experiments，写明免费实验于 **`2026-12-08`** 结束；正式版按量计费、**无免费试用**，无免费层可领。
  - **Google Cloud $300 赠金收口（官方 Free Program 文档）**：自 **2026-11-16** 起新开试用或升级的账号，$300 赠金不可用于 Gemini Platform（原 Vertex AI）；Gemini API in AI Studio 的费用也一直不在 $300 覆盖内（走 AI Studio 免费层或预付费）；生成式 AI 合作方模型（MaaS，如 Claude）同样不可用。想白嫖 Gemini 仍走 AI Studio 免费层。
- **✅ 2026-12-06 新增待测（1 家，见第二节）**
  - **Agnes AI（新加坡 Sapiens AI）**：官方文档已核实：默认 API Key 下 Flash 模型现价 **$0**（Angel User Trial 推广价，结束时间官方未公布）；文本 `agnes-3.0-flash`（512K 上下文）、生图 `agnes-image-2.5-flash` / 视频 `agnes-video-2.5-flash` 同为 $0；OpenAI 兼容 `https://apihub.agnes-ai.com/v1`（端点实测存在，需 Key）；免费 Key 约 10–20 RPM（来源口径不一，以控制台为准）；`agnes-2.5-flash` 已于 **2026-11-30** 退役，勿用。
- **🔄 2026-12-06 实测变化**
  - **OpenCode Zen 免费池 10 → 11**：新增 `tinsel-alpha-free`（2026-12-04 上线，限时免费推理模型，1M 上下文，工具调用 + 推理均支持，实时列表计价 $0）。
  - **OpenRouter `:free` 仍为 12 个**，无变化；全库 471 → **464** 个模型。
  - **Kilo Gateway 免费池仍为 11 个**，无变化；全库 467 → **460** 个模型。
  - **OVHcloud 无变化**：今日实测 `/v1/models` 仍为 **33 个**端点。
  - **Openference 无变化**：今日实测仍为 **67** 个模型，3 个免费聊天模型不变（`Qwen4-35B-A3B-Uncensored-Free` 免费至 12-11，仅剩 5 天）。
  - **Novita AI 今日未核实**：官方 `GET /v1/models` 返回 **503**，`apodex/apodex-1.1-mini` 仍未确认，继续观察。
  - **Hetzner Inference API 暂不收录**：第三方转述官方文档称实验期至 **2026-12-08** 结束；今日实测官方文档已改为按量计费口径、不再写明免费，免费状态未确认，待 12-08 后再看。
- **❌ 已过期**
  - **商汤小浣熊 SenseNova**：`sensenova-6.8-flash` / `sensenova-6.8-flash-lite` 小浣熊侧限免已于 **`2026-12-01`** 到期；**SenseNova Token Plan ¥0/月公测免费档仍在**（`6.8 Flash Lite` / `U1 Fast`，每 5 小时 1,500 次免费请求），以控制台为准。
  - **腾讯 WorkBuddy 混元 HY4 Flash**：限免已于 **`2026-11-30 23:59`** 到期（约 100 万上下文，实测 ~150 TPS）；每日签到积分不受影响。
  - **智谱 AutoClaw 活动积分**：`10,000` 活动积分已于 **`2026-11-29 23:59`** 清零（基础积分不受影响）。
  - **Openference `GLM-5.3-Flash-Free`**：已于 **`2026-12-04`** 后下线（12-05 实测实时列表已无该 ID，仅剩付费版 `GLM-5.3-Flash`）。
- **✅ 2026-12-05 新增待测（2 家，见第二节）**
  - **Fireworks AI**：官方计费 FAQ 已核实：新用户 **$1 一次性试用额度**，免绑卡；10 RPM；用完后账号暂停直至绑定支付方式；OpenAI 兼容 `https://api.fireworks.ai/inference/v1`，试用模型 `accounts/fireworks/models/glm-5p3-flash`（官方 Quickstart 在列）；**无长期免费层**。
  - **讯飞星火 Spark Lite**：官方 HTTP 调用文档已核实：`lite` 模型「支持免费使用」（永久免费口径）；OpenAI 兼容 `https://spark-api-open.xf-yun.com/v1`；**须实名认证**；另有 Spark-X2.6 新用户 10 亿 Tokens / 31 天（第三方多源，官方活动页未核实；领取页注意取消自动续扣勾选）。
- **🔄 2026-12-05 实测变化**
  - **Openference 免费池 3 → 3（一出一进）**：`GLM-5.3-Flash-Free` 已下线；新增 `Qwen4-35B-A3B-Uncensored-Free`（$0，免费至 12-11）；`DeepSeek-V4.1-Flash-1017-Free` 免费期延至 2027-01-31；全库 51 → **67** 个模型。
  - **OpenCode Zen 免费池 9 → 10**：新增 `subq-savant-1.4-free`（2026-12-04 上线，4M 上下文推理模型，beta，实测计价 $0）。
  - **OpenRouter `:free` 仍为 12 个**，无变化；全库 468 → **471** 个模型。
  - **Kilo Gateway 免费池仍为 11 个**，无变化；全库 465 → **467** 个模型。
  - **OVHcloud 无变化**：今日实测 `/v1/models` 仍为 **33 个**端点。
  - **Novita AI 仍不收录**：今日实测其官方 `GET /v1/models` 共 **47 个**模型，`apodex/apodex-1.1-mini` 仍未出现（第三方称其 $0，但实时列表无此模型，继续观察）。
- **✅ 2026-12-04 新增待测（4 家，见第二节）**
  - **腾讯云 TokenHub**：官方文档已核实（2026-12-02 更新）：每语言模型 **100 万 Tokens** 免费体验包，自领取日起 **1 年**有效；活动领取窗口至 **`2026-12-31`**；含 `hy4-preview`、`deepseek-v4-pro`、`glm-5.2`、`kimi-k2.6`、`minimax-m3` 等；OpenAI 兼容 `https://tokenhub.tencentmaas.com/v1`（端点实测存在，需 Key）。⚠️ 领用会冻结账户余额（混元语言模型 $30、其他语言模型 $10），删端点后退还；须实名认证并开通 TokenHub。
  - **书生·端砚 Intern InkStone Token Plan**：官方 Token Plan 页标 `intern-s2` / `Atria-Dawn` / `Agents-A1` / `Sage-A1.5` 四模型「限时免费」（0 墨点）；测试期每月另送免费墨点（数额官方未公布，第三方称 10 墨点/月，**未核实**）；OpenAI / Anthropic 双兼容 `https://discovery-api.intern-ai.org.cn/v1`；`/v1/models` 需 Key，实时列表未核实，以控制台为准。
  - **Zro by MoonMath**：官方定价页已核实：免费档每日可用 **DeepSeek V4.1 Flash**（每日重置，具体额度未公布）；OpenAI 兼容 `https://zro.moonmath.ai/v1`（端点实测存在，需 Key）；免费档请求内容与日志可能被保留，**禁发敏感内容**。
  - **Openference**：官方文档 + 实时 `GET /v1/models`（51 个模型）双核实：3 个免费模型均 $0 计价——`GLM-5.3-Flash-Free`（**今日最后一天**）、`DeepSeek-V4.1-Flash-1017-Free` 与 `Inkling-2-Mini-Uncensored-Free`（均至 12-31）；OpenAI 兼容 `https://api.openference.com/v1`；⚠️ 无套餐账号需账上至少 **$1** 余额（免费调用不扣费，不足报 402）。
- **🔄 2026-12-04 实测变化**
  - **OpenRouter `:free` 11 → 12**：`particle-ai/particle-1:free` 12-02 下线后今日**回归**实时列表；全库 469 → **468** 个模型。
  - **Kilo Gateway 免费池 10 → 11**：同上 `particle-ai/particle-1:free` 回归；全库 466 → **465** 个模型。
  - **OpenCode Zen / OVHcloud 无变化**：今日实测 Zen 免费仍为 **9 个**（与 12-02、12-03 名单一致），OVHcloud 仍为 **33 个**端点。
  - **Novita AI 仍不收录**：今日实测其官方 `GET /v1/models` 共 **47 个**模型，`apodex/apodex-1.1-mini` 仍未出现，仅有的 2 个 $0 模型是生图模型（`ming-image-0.1-design`），继续观察。
- **✅ 2026-12-03 新增待测（1 家，见第二节）**
  - **Mistral**：**Free mode 默认开启、免绑卡**，每月含免费额度（具体数额官方未公布，以控制台 Limits 页为准；9 月曾标的 $10/月已于 10-07 从定价页下架，勿再引用）；OpenAI 兼容 `https://api.mistral.ai/v1`，试用模型 `mistral-small-4-0-26-03`（官方模型页已核实，256K 上下文）。
- **🔄 2026-12-03 实测变化**
  - **OpenRouter `:free` 10 → 11**：`recursive/flint-v1.0:free` 改名 `recursive/flint-v1.1:free`，新增 `~recursive/flint-latest:free`（以 `GET /v1/models` 实时列表为准，全库共 469 个模型）。
  - **Kilo Gateway 免费池仍为 10 个**：`recursive/flint-v1.0:free` 同步改名 `v1.1`；全库 461 → **466** 个模型。
  - **OpenCode Zen / OVHcloud 无变化**：今日实测 Zen 免费仍为 **9 个**（与 12-02 名单一致），OVHcloud 仍为 **33 个**端点。
  - **Novita AI 暂不收录**：第三方仍标 `apodex/apodex-1.1-mini` 输入输出 $0，但今日实测其官方 `GET /v1/models`（45 个模型）与定价页均未出现该模型，疑似下线或未公开，按“模型须在实时列表中查到”规则暂不收录，持续观察。
- **✅ 2026-12-02 新增待测（2 家，见第二节）**
  - **Kilo Gateway**：**匿名免注册、免 Key**，每 IP **200 次/小时**；实测 `GET /v1/models` 共 461 个模型，免费入口 **10 个**（8 个 `:free` 模型 + `kilo-auto/free` / `openrouter/free` 两个自动路由）。
  - **七牛云 Conatus**：模型 `qiniu/conatus-free`，实名认证后每日 **1 亿 Token**（单笔充值 >¥100 已到账后升至每日 10 亿），活动至 **`2026-12-31 23:59`**；融合模型，基座未公开。
- **🔄 2026-12-02 实测变化**
  - **OpenCode Zen 免费池 10 → 9**：今日实测 `GET /v1/models`，`beam-free` 已退出免费池；其余 9 个 `-free` 模型仍在。
  - **OpenRouter `:free` 一进一出、仍为 10 个**：`particle-ai/particle-1:free` 已下线，新增 `scaledown/toolcall:free`（Kilo Gateway 实时列表同步印证：无 `particle-1:free`，有 `scaledown/toolcall:free`）。
  - **OVHcloud 无变化**：今日实测 `/v1/models` 仍为 **33 个**端点。
  - **SenseNova 小浣熊限免到期**：`6.8 Flash` / `6.8 Flash Lite` 小浣熊侧免费至 2026-12-01 已结束（商汤官方 11-02 发布口径，多家媒体交叉核实）；Token Plan ¥0/月公测免费档（`6.8 Flash Lite` / `U1 Fast`）仍在，以控制台为准。
  - **Qoder 换 12 月新活动**：旧活动已于 2026-12-01 09:59 结束，12 月新优惠 10:00 起上线（结束时间官方写「另行公告」）；登录页黄屏异常未解决，仍跳过。
  - **阿里云百炼免费额度收口**：官方「已下架的免费额度」清单共 **385 个**模型条目，在架 **81 个**大陆主体自研模型（新用户以在架为准，每模型 100 万 Tokens、90 天有效）。
  - **Gemini 2.5 系列已停用**：自 `2026-12-01` 起，`gemini-2.5-pro` 自动路由至 `gemini-3.8-flash`、`gemini-2.5-flash` 自动路由至 `gemini-3.5-flash-lite`，按新模型计费（Google 官方 11-04 更新日志）；`gemini-2.5-flash-lite` 不受影响。
  - **SambaNova 免费层已停**：自 2026-08 起须绑卡充值才能调用，10-02 第三方实测无卡 Key 报 `402 PAYMENT_METHOD_REQUIRED`（官方文档仍写旧免费层描述，以 plans 页为准）。
- **❌ 2026-11-29 实测踩坑与模型下线辟谣**
  - **3 个旧教程模型已下线**：`OpenCode Zen` 的 `deepseek-v4-flash-free`（以及 `mimo-v2.5-free`、`minimax-m2.5-free`）、`OpenRouter` 的 `deepseek/deepseek-chat-v3.1:free`、`Groq` 的 `llama-3.3-70b-versatile`（已于 2026-08-16 对免费/开发者档停用）；`ModelScope` 的 `Qwen/Qwen3-8B` 已无服务商支持（报 `400 has no provider supported`）；`Z.ai` 旧 `glm-4.5-flash` 已下线。接入前务必先查 `GET /v1/models` 实时列表！
  - **机房 IP 注册反作弊拦截**：`Groq`（`signup_blocked`）与 `OpenRouter` 注册阶段均检测机房/代理 IP，须走住宅宽带直连或代理规则 `DIRECT` 完成注册与建 Key。
  - **NVIDIA NIM `+86` 验证码死结**：验证弹窗常缺失 `+86` 选项或收不到短信，**切勿反复点重发**（已有用户触发 12h 封号），须走官方邮件人工核验（模板见文末附录）。
  - **AWS Quick 注册收紧提醒**：11-28 社区反馈新注册与部分客户端反代出现收紧提示，已接入账号目前实测仍可调用（4 个模型）。
  - **智谱 AutoClaw 国内版**：网传「新号送 2 亿 Token」活动已于 2026 年 10 月过期，实测注册到账 `20,200` 积分。
  - **阿里 Qoder / Qoder CN**：旧版 0 限免已于 11 月初结束，`Qoder CN` 登录页黄屏异常且无法由网关代领，继续跳过。

---

## 本地模型网关与接入起点

| 项目 / 起点 | 说明 | 仓库 / 备注 |
| :--- | :--- | :--- |
| **Magpie** | 轻量级本地模型网关与路由工具（`127.0.0.1:3425`），兼容 OpenAI / Anthropic / Gemini 协议 | [yetone/magpie](https://github.com/yetone/magpie)（感谢 [@yetone](https://github.com/yetone)） |
| **Magpie 社区插件库** | 一键登录类厂商 Auth 插件集合 | [magpie-community/plugins](https://github.com/magpie-community/plugins) |
| **AWS Quick** | 导入 Magpie 后实测可用（4 个模型：`fast` / `balanced` / `smart` / `advanced`） | ✅ 已接入（注意社区反馈新注册已收紧） |

---

## 一、Magpie 一键登录 / 平台直连型（实测 7 家已接入）

> **插件维护建议**：社区提供聚合包 `magpie-our-free-model`（一个面板管理码道 / WorkBuddy / Qoder / ZCode / 小浣熊），但主力渠道建议**单装独立插件**——厂商调整接口时，聚合包统一发版往往会滞后。

| 状态 | 供应商 | 接入方式 / 插件 | 免费额度与模型亮点 | 实测备注（2026-11-29） |
| :--- | :--- | :--- | :--- | :--- |
| ✅ 已接入 | **腾讯 WorkBuddy** | 国内 `workbuddy` / 国际 `workbuddy-ai` | 混元 **HY4 Flash** 限免已于 **`2026-11-30 23:59` 到期**；每日签到 100 积分；目录共 17 个模型 | 当前暴露 `hy4flash-free`（1/17）；限免到期后以签到积分为主 |
| ✅ 已接入 | **千问办公 QwenWork** | `qwenwork` | 每日刷新 100 积分，涵盖 `qwen4-max`、`qwen3.8-max`、`glm-5.4`、`deepseek-v4-pro`、`kimi-k3.1-pro`、`step-5-preview` 等 | ✅ **11-29 补测已接入**，共 **14 个模型**全量可用 |
| ✅ 已接入 | **智谱 AutoClaw 国内** | `@magpie-community/opencode-autoclaw-auth` | 装好提供 `autoclaw-cn`（含 `zai_glm-x-preview` GLM-5.4、`zaicoding_glm-5.3` 等）；10,000 活动积分已于 **`11-29 23:59` 到期清零** | 已接入 **6 个模型**；活动积分已清零，基础积分照常；网传 2 亿 Token 已过期 |
| ✅ 已接入 | **华为码道 CodeArts** | `officeace-auth`（华为云 OAuth） | 新号 4000 积分（30 天，学生认证 +4000），12-31 前日签 100–200 积分；含 `GLM-5.3`、`Kimi-K3.1-Pro`、`openpangu-2.1-pro`、`DeepSeek-V4.1-Flash` | 已接入 **12 个模型**，性价比高且稳定 |
| ✅ 已接入 | **华为果办 OfficeAce** | `officeace-auth`（同账号共享） | 首注 4000 + 体验 500 积分；含 `glm-5.3`、`kimi-k3.1-pro-highspeed`、`openpangu-2.1-pro` 等 | 已接入 **9 个模型**；面板暂不支持查询剩余额度（黑盒） |
| ✅ 已接入 | **商汤小浣熊 Raccoon** | `raccoon` | 注册送 3000 + 登录送 3000 + 每日 00:00 发 300 积分；`sensenova-6.8-flash` / `lite` 小浣熊限免已于 **`12-01` 到期**，Token Plan ¥0/月公测免费档（`6.8 Flash Lite` / `U1 Fast`）仍在；含 `sn-qwen4-max`、`sn-kimi-k3-1-pro` | 已接入 **11 个模型**；SenseNova 小浣熊限免已于 12-01 到期，改走 Token Plan 免费档（以控制台为准） |
| ✅ 已接入 | **AWS Quick** | `aws-quick` | `fast` / `balanced` / `smart` / `advanced` 4 档路由 | 已接入 **4 个模型**；新号注册收紧，已登录通道目前可用 |
| ⚠️ 跳过 | **阿里 Qoder / Qoder CN** | `@magpie-community/opencode-qoder-auth` | 每日 10:00 桌面端手动领 100 Credits（30 天有效）；旧 0 限免已结束 | 登录页黄屏异常且无法由网关代领，跳过 |

---

## 二、OpenAI / Anthropic 兼容 API Key 免费池（12-31 新增 System Duo / PiRouter / SuperToken / Heli，实测共 5 家已接入）

通过命令行即可添加进本地网关，**`试用的模型` 请务必填写正在运行的聊天模型（勿留空）**：

```bash
magpie provider add <provider-name> sk-your-api-key
```

| 状态 | 平台 | Base URL / 接入协议 | 免费额度与代表模型 | 11-29 实测状态与踩坑 |
| :--- | :--- | :--- | :--- | :--- |
| ✅ 已接入 | **AMD Token Factory 中国站** | `https://developer.amd.com.cn`（Custom） | 共 **13 个模型**：`DeepSeek-V4.1-Flash`、`GLM-5.3-Flash`、`Gemma-4-31B-IT`、`Hy4-flash`、`MiMo-V2.6-Flash`、`Qwen3.8-27B`、`MiniCPM-V-4.7-35B-A3B` 等 | 测试时勿留空模型（会随机抽到分类器 `Clef` 报错） |
| ✅ 已接入 | **智谱 Z.ai** | `https://open.bigmodel.cn/api/paas/v4`（OpenAI） | 新用户 **2000 万 Tokens 体验包**（据称永久有效）；`glm-4.7-flash` 等 8 个模型单价为 0；本地目录暴露 13 个模型（含 `glm-5.4` / `5.3` / `5.3-flash`） | **须手机号 + 身份证实名**；建 Key 渠道选「**智谱专用**」（选通用易 404）；旧 `glm-4.5-flash` 已下线 |
| ✅ 已接入 | **硅基流动 SiliconFlow** | `https://api.siliconflow.cn/v1`（**推荐 Anthropic 协议**） | 新用户约 **¥16 额度** + 9B 以下开源模型（如 `Qwen3.5-9B`、`Qwen3.5-4B`）免费；全库 71 模型（本地已暴露 24 个） | 须实名；**Magpie 检测 OpenAI 20s 超时、Anthropic 3.9s 通过**（官方原生支持 `/v1/messages`，且免费冷启动较慢） |
| ✅ 已接入 | **ModelScope 魔搭** | `https://api-inference.modelscope.cn/v1`（OpenAI） | 每天登录领 **250 魔粒**（轻量模型每次 0.5 魔粒）；全库 36 模型（本地已暴露 24 个，含 `Qwen3.5-397B-A17B`、`DeepSeek-V4-Pro`、`Kimi-K3.1-Pro`、`InternVL3_5-241B`） | **必须绑定已实名阿里云账号**且权限选「**全部权限**」；`Qwen/Qwen3-8B` 已无服务商支持，改用 `MiniMax/MiniMax-M1-80k` 或 `DeepSeek-V4-Pro` 测试 |
| ✅ 已接入 | **OpenCode Zen** | `https://opencode.ai/zen/v1`（OpenAI，Key 填任意值如 `public`） | **免注册、免 Key、免绑卡**；实时免费 **10 个**：`crux-alpha-free`（12-31 新增）、`mimo-v2.6-flash-free`、`deepseek-v4.1-flash-free`、`iceman-free`、`nemotron-3.5-super-vl-free`、`jev-1.13-free`、`nemotron-3.5-lightning-free`、`hy4-flash-free`、`muse-ember-1.1-free`（12-09 新增）、`flint-v1.1-free`（12-10 新增）；`subq-savant-1.4-free` 已于 12-24 退出 | **仅限公开模型，只看 OpenAI 检测行**；共享免费池极易遇 `429 FreeUsageLimitError`；`deepseek-v4-flash-free` 等旧 ID 已下线；`big-pickle` 11-30、`beam-free` 12-02 已退出免费池；12-05 复测为 10 个，新增 `subq-savant-1.4-free`；**12-06 复测为 11 个，新增 `tinsel-alpha-free`**；**12-08 复测仍为 11 个，全库 110 → 111**；**12-09 复测为 12 个，新增 `muse-ember-1.1-free`，全库 111 → 115**；**12-10 复测为 11 个，`flint-40b-free` 与 `tinsel-alpha-free` 已退出，新增 `flint-v1.1-free`，全库 115 → 116**；**12-11 复测仍为 11 个，全库 116 → 117**；**12-12 复测仍为 11 个，全库 117 → 119**；**12-13 复测为 10 个，`seaglass-alpha-free` 已退出，全库 119 → 118**；**12-14 复测仍为 10 个，名单无变化，全库 118 → 128**；**12-15 复测仍为 10 个，名单无变化，全库 128 → 129**；**12-16 复测仍为 10 个，名单无变化，全库仍为 129**；**12-18 复测仍为 10 个，名单无变化，全库 130 → 132**；**12-19 复测仍为 10 个，名单无变化，全库 132 → 135**；**12-20 复测仍为 10 个，名单无变化，全库 135 → 137**；**12-21 复测仍为 10 个，名单无变化，全库 137 → 144**；**12-22 复测仍为 10 个，名单无变化，全库 144 → 146**；**12-24 复测为 9 个，`subq-savant-1.4-free` 已退出，全库 146 → 145**；**12-31 复测为 10 个，新增 `crux-alpha-free`，全库 145 → 144**；**禁发敏感内容** |
| ⏳ 待测 | **Kimi (Moonshot)** | `https://api.moonshot.cn/v1` | 国内站实名赠 **15 元代金券**（3 个月有效，无需绑卡）；试用 `kimi-k3.1-pro` | 国内站（`platform.kimi.com`）与国际站（`platform.kimi.ai`）账号不互通；K2 系列计划 2026 年底退场 |
| ⏳ 待测 | **DeepSeek 官方** | `https://api.deepseek.com/v1` | 网传赠金无官方统一承诺 | 注册后先看余额页，有赠金再接，无则跳过 |
| ❌ 已关停 | **Inception** | `https://api.inceptionlabs.ai/v1`（OpenAI） | 每新 Key 送 **1 亿免费 Tokens**（Mercury 3 扩散式 LLM，100 万上下文；免费档限速提升 10 倍）；试用模型 `mercury-3` | 官方博客已核实；⚠️ **Mercury API 于 2026-12-28 关停**（官方 wind-down 公告，12-09 核实；12-28 今晨列表仍返回 4 个模型），勿再新接入；Mercury 2 / 2.5 已不对新用户开放 |
| ⏳ 待测 | **百度千帆 Qianfan** | `https://qianfan.baidubce.com/v2`（OpenAI） | 新用户 17 个指定模型各 **100 万 Tokens**（ERNIE-4.5-Turbo、DeepSeek-R1/V3、Qwen3、Kimi-K2 等），3 个月有效，仅抵扣在线推理 | 首次开通自动发放（官方文档 2026-11-11 更新）；余量在控制台模型详情页可查 |
| ⏳ 待测 | **阿里云百炼 Model Studio** | `https://dashscope.aliyuncs.com/compatible-mode/v1`（OpenAI） | 新用户每模型通常 **100 万 Tokens**，90 天有效（仅华北 2 北京地域）；含 Qwen / DeepSeek / GLM / Kimi 等；官方已下架清单 2026-12-23 新增 75 个模型（含 `glm-5.3`、`MiniMax-M2.5`、`qwen3.7-plus`），新开通用户不再发放这批；已领的照旧用到耗尽/到期 | 官方帮助文档已核实；**须实名认证**；额度用完自动转按量付费，务必先开「**免费额度用完即停**」 |
| ⏳ 待测 | **Cloudflare Workers AI** | Worker 绑定 `env.AI` / AI Gateway REST（OpenAI 兼容） | 每天 **10,000 Neurons** 免费（00:00 UTC 重置），免绑卡；含 Llama-3.3-70B、GPT-OSS-120B、DeepSeek-V4.1-Flash、GLM-5.3-Flash、Kimi-K2.5 等 | 官方定价页已核实（2026-11-18 更新）；Magpie 直连方式待测；超量后须 Workers Paid（$0.011 / 千 Neurons）；⚠️ 第三方多源核实（2026-12-10）：Kimi K2.6/K2.7、GLM-5.2/5.3/5.3-Flash、DeepSeek V4/Pro 等前沿模型须付费方式，免费档调之报 403，免费 1 万 Neurons 仅覆盖非前沿模型 |
| ⏳ 待测 | **Cerebras** | `https://api.cerebras.ai/v1`（OpenAI） | 新用户 **$5 试用额度**（30 天有效）；试用模型 `gpt-oss-120b` / `qwen-3.8-27b`，5 RPM / 1M TPD | 官方限速文档已核实（2026-11-05）；**无永久免费层**，须验证支付方式才能领试用，用完即停；旧“每天 100 万 Tokens 免费、免绑卡”口径已过期 |
| ⏳ 待测 | **Cohere** | `https://api.cohere.com/compatibility/v1`（OpenAI 兼容） | 注册自动发 **Trial Key**：每月 **1,000 次调用**，Chat 20 RPM；`command-a-plus-05-2026` 等 | 官方限速文档已核实；**仅限评估测试，禁生产/商用**；免绑卡 |
| ❌ 免费层已停 | **Mistral** | `https://api.mistral.ai/v1`（OpenAI） | **Free mode 不含 API 用量**（只含 Vibe / Studio 试用额度）；Free 账号 Key 调用聊天接口报 HTTP 402（code 2314），须开预付按量付费或升 Pro / Max / Team | 官方文档直读核实（2026-12-25）：旧「每月含免费额度」口径作废，9 月曾标的 $10/月已于 10-07 从定价页下架；勿为免费 API 注册 |
| ⏳ 待测 | **OVHcloud AI Endpoints** | `https://oai.endpoints.kepler.ai.cloud.ovh.net/v1`（OpenAI） | **匿名免注册、免 Key**（Key 填任意值）：每 IP 每模型 **2 RPM**；含 `gpt-oss-120b`、`Qwen3.5-397B-A17B`、`DeepSeek-V4.1-Flash-1017`、`Mistral-Small-3.2` 等 | 2026-12-04 实测 `GET /v1/models` 仍为 **33 个**端点，无变化；**12-05 实测仍为 33 个端点，无变化**；**12-09 实测仍为 33 个端点，无变化**；**12-10 实测仍为 33 个端点，无变化**；2 RPM 仅适合低频调用/兜底；数据不用于训练 |
| ⏳ 待测 | **Kilo Gateway** | `https://api.kilo.ai/api/gateway`（OpenAI，Key 填任意值） | **匿名免注册、免 Key**，每 IP **200 次/小时**；含 `nvidia/nemotron-3-ultra-550b-a55b:free`、`recursive/flint-v1.1:free` 等（`meta/muse-ember-1.1:free` 已于 12-17 退出） | 2026-12-04 实测 `GET /v1/models` 共 **465 个**模型，免费入口 **10 → 11 个**（9 个 `:free` + `kilo-auto/free` / `openrouter/free` 两个自动路由；`particle-ai/particle-1:free` 12-02 下线后回归）；**12-05 实测共 467 个模型，免费入口仍为 11 个，无变化**；**12-08 实测共 471 个模型，免费入口仍为 11 个，但 `~recursive/flint-latest:free` 与 `google/gemma-4-26b-a4b-it:free` 已不在实时列表**；**12-09 实测共 476 个模型，免费入口 11 → 12，新增 `meta/muse-ember-1.1:free`**；**12-10 实测共 476 个模型，免费入口仍为 12 个，无变化**；**12-11 实测共 472 个模型，免费入口 12 → 11，`particle-ai/particle-1:free` 再次退出**；**12-12 实测共 465 个模型，免费入口 11 → 9，`google/gemma-4-31b-it:free` 与 `liquid/lfm-3-1.7b:free` 退出**；**12-13 实测共 465 个模型，免费入口仍为 9 个，无变化**；**12-14 实测共 465 个模型，免费入口仍为 9 个，无变化**；**12-15 实测共 469 个模型，免费入口 9 → 12，新增 `z-ai/glm-5.3:free`、`~z-ai/glm-latest:free`（Kilo 侧计价非 $0，慎用）与 `upstage/solar-mini-4-5-free`**；**12-16 实测共 470 个模型，免费入口 12 → 13，新增 `scaledown/toolcall-fast:free`**；**12-18 实测共 470 个模型，`isFree` 入口 14 个，`~z-ai/glm-latest:free` 计价已为 $0**；**12-19 实测共 474 个模型，`isFree` 入口 14 → 13**；**12-20 实测共 474 个模型，`isFree` 入口 13 → 14，新增 `prime-intellect/intellect-4:free`**；**12-23 实测共 478 个模型，`isFree` 入口仍为 15 个，`scaledown/toolcall-fast:free` 退出、`particle-ai/particle-1:free` 回归**；免费池轮换快，提示词可能被上游用于训练，**禁发敏感内容** |
| ⏳ 待测 | **七牛云 Conatus** | `https://api.qnaigc.com/v1`（OpenAI） | 模型 `qiniu/conatus-free`，实名认证后每日 **1 亿 Token**（单笔充值 >¥100 已到账后升至每日 10 亿）；1M 上下文，128K 最大输出 | 官方活动页今日直读（2026-12-31）：活动期 2026-10-24 至 **2027-01-31 23:59**（已由原 2026-12-31 延期）；**须实名认证**；融合模型基座未公开；额度用尽直接报错、不转按量计费、不扣余额 |
| ⏳ 待测 | **腾讯云 TokenHub** | `https://tokenhub.tencentmaas.com/v1`（OpenAI） | 每语言模型 **100 万 Tokens** 免费体验包（自领取日起 1 年有效）；试用 `hy4-preview` / `deepseek-v4-pro` / `glm-5.2` / `kimi-k2.6` / `minimax-m3` 等 | 官方文档已核实（2026-12-02 更新）；活动领取窗口至 **2026-12-31**；**须实名认证**并开通 TokenHub；⚠️ 领用冻结余额（混元 $30、其他 $10），删端点后退还；端点实测存在，需 Key |
| ⏳ 待测 | **书生·端砚 Intern InkStone** | `https://discovery-api.intern-ai.org.cn/v1`（OpenAI / Anthropic 双兼容） | `intern-s2` / `Atria-Dawn` / `Agents-A1` / `Sage-A1.5` 四模型「限时免费」（0 墨点）；测试期每月另送免费墨点（数额未公布） | 官方 Token Plan 页已核实（第三方 10-28 复核）；每月墨点数额**未核实**；`/v1/models` 需 Key，实时列表未核实，以控制台为准 |
| ⏳ 待测 | **Zro by MoonMath** | `https://zro.moonmath.ai/v1`（OpenAI） | 免费档每日可用 **DeepSeek V4.1 Flash**（每日重置，具体额度未公布）；零保留、不训练（付费档；免费档内容与日志可能被保留） | 官方定价页已核实（2026-12-04）；端点实测存在，需 Key；**禁发敏感内容** |
| ⏳ 待测 | **Openference** | `https://api.openference.com/v1`（OpenAI） | 2 个免费模型（$0 计价）：`DeepSeek-V4.1-Flash-1214-Free`（至 2027-01-31）、`Qwen4-35B-A3B-Uncensored-Free`（至 12-31）；`DeepSeek-V4.1-Flash-1017-Free` 已于 12-24 提前下线，`Inkling-2-Mini-Uncensored-Free` 已于 12-21 提前下线，`GLM-5.3-Flash-Free` 已下线 | 官方文档 + 实时 `GET /v1/models`（67 个模型）双核实（2026-12-05）；12-08 复测仍为 67 个，3 个免费模型不变；**12-09 复测仍为 67 个，3 个免费模型不变**（`Qwen4-35B-A3B-Uncensored-Free` 免费至 12-11，**仅剩 2 天**）；**12-10 复测共 66 个，3 个免费模型不变**（`Qwen4-35B-A3B-Uncensored-Free` 免费至 12-11，**仅剩 1 天**）；**12-11 复测共 66 个，3 个免费模型不变**（`Qwen4-35B-A3B-Uncensored-Free` 免费至 12-11，**今日最后 1 天**）；**12-12 复测共 65 个，免费池 3 → 2，`Qwen4-35B-A3B-Uncensored-Free` 到期下线**；**12-13 复测共 66 个，免费池 2 → 3，`Qwen4-35B-A3B-Uncensored-Free` 回归且 `free_until` 延至 2026-12-31**；**12-14 复测共 66 个，3 个免费模型不变**；**12-16 复测共 67 个，3 个免费模型不变**；**12-19 复测共 71 个，免费池 3 → 4，新增 `DeepSeek-V4.1-Flash-1214-Free`（至 2027-01-31），`DeepSeek-V4.1-Flash-1017-Free` 的 `free_until` 缩短至 2026-12-31**；**12-21 复测共 69 个，免费池 4 → 3，`Inkling-2-Mini-Uncensored-Free` 提前下线**；⚠️ 无套餐账号需账上至少 **$1** 余额（免费调用不扣费，不足报 402） |
| ⏳ 待测 | **Fireworks AI** | `https://api.fireworks.ai/inference/v1`（OpenAI） | 新用户 **$1 一次性试用额度**，免绑卡；10 RPM；试用模型 `accounts/fireworks/models/glm-5p3-flash` | 官方计费 FAQ + Quickstart 已核实（2026-12-05）；**无长期免费层**，用完即暂停账号直至绑支付方式；$1 在 DeepSeek-V4-Flash 上约合 ~700 万输入 Tokens（第三方口径，未核实） |
| ⏳ 待测 | **讯飞星火 Spark** | `https://spark-api-open.xf-yun.com/v1`（OpenAI） | `lite` 模型**永久免费**（官方文档口径）；另有 Spark-X2.6 新用户 10 亿 Tokens / 31 天（未核实） | 官方 HTTP 调用文档已核实（2026-12-05）：「支持免费使用」；**须实名认证**；X2.6 赠额领取页注意取消自动续扣勾选（第三方提醒） |
| ⏳ 待测 | **Agnes AI** | `https://apihub.agnes-ai.com/v1`（OpenAI；另支持 Anthropic `/v1/messages`） | 默认 Key 下 Flash 模型现价 **$0**（Angel User Trial 推广价，结束时间官方未公布）；试用 `agnes-3.0-flash`（512K 上下文），另有生图/视频 Flash 模型同为 $0 | 官方文档已核实（2026-12-06）：端点实测存在（401 需 Key）；免费 Key 约 10–20 RPM（来源口径不一，以控制台为准）；`agnes-2.5-flash` 已于 11-30 退役；免费期结束时间未公布，领到即用、临期优先 |
| ⏳ 待测 | **LG EXAONE** | `https://api.exaone.ai/v1`（OpenAI） | `k-exaone` **现价 $0**（原 `k-exaone_v2.5`，12-07 官方更名，用法不变；自 2026-11-09 免费开放，结束时间官方未公布）；750B 总参数 / 31B 激活，上下文 512K → **1M**，纯文本、韩英双语 | 官方模型文档已核实（2026-12-09）：`POST /v1/chat/completions`，模型 ID 已更名为 `k-exaone`（原 `k-exaone_v2.5`）；⚠️ 服务条款限定**非商用**、Key **30 天有效**、须年满 19 岁；限速与免费结束时间未公布，以控制台为准 |
| ⏳ 待测 | **天翼 AI 开放平台 TeleAI** | 星辰 MaaS 平台（Base URL 未核实） | **10 亿 Tokens 资源包券**免费送，模型 `Xing4.1-Preview`；领取 11-27 至 **12-15（窗口已结束）**，已领券领后 10 天内核销，30 天有效 | 第三方实测已核实（2026-12-08）：页面标价 ¥999、券后实付 ¥0、免绑卡；⚠️ **开通后付费默认开启**，用尽后自动转按量计费，领完须手动关闭；API 接入方式未核实，以控制台为准 |
| ⏳ 待测 | **Regolo.ai** | `https://api.regolo.ai/v1`（OpenAI） | 注册即开 **30 天试用、免绑卡**，全部 Core 模型可用（`deepseek-v4.1-flash`、`glm5.3`、`qwen3.8-27b`、`gpt-oss-120b` 等） | 官方定价页 + 文档已核实（2026-12-08）：免费一个月、零数据保留（ZDR）、EU 托管；每日额度以控制台为准（第三方称 100 万/天，**未核实**）；30 天后须订阅/按量，**无长期免费层** |
| ⏳ 待测 | **Kado** | `https://api.kado.so/v1`（OpenAI） | Managed Free **永久 $0、免绑卡、无付费档**；试用 `kado`（DeepSeek-V4.1-Flash-1017，128K；`kado-overflow` 已于 12-17 退出实时列表） | 官方文档 + 实时 `GET /v1/models`（2 个模型）双核实（2026-12-09）：每用户 60 RPM / 5 并发，软上限 200 次或 40 万 Tokens/天（超了切 overflow），硬上限 1,000 次 / 200 万 Tokens/天；⚠️ 广告资助、每次请求须带 `safety_identifier`，**禁发敏感内容** |
| ⏳ 待测 | **Dahl Inference** | `https://inference.dahl.global/v1`（OpenAI） | 注册送 **1 亿 Tokens 一次性额度**，免绑卡、免邮箱；试用 `zai-org/GLM-5.3-Flash` / `deepseek-ai/DeepSeek-V4-Flash-0731` / `MiniMaxAI/MiniMax-M2.7` | 官方首页 + 实时 `GET /v1/models`（3 个模型）双核实（2026-12-09）：⚠️ 免费额度 **7 天无请求即清零**，新 Key 初始 0 额度、须先从池子里划拨；去中心化 Gonka 算力网关，**禁发敏感内容** |
| ⏳ 待测 | **ModelBest（面壁智能）** | `https://api.modelbest.cn/v1`（OpenAI / Anthropic；国际站 `https://api.modelbest.ai/v1`） | `MiniCPM-V-4.7-1B` / `MiniCPM-V-4.7-35B-A3B` 两款视觉模型**限时免费**（输入输出均 $0，256K 上下文，图文+视频）；新用户另送 100 积分 | 官方目录 `is_free` 口径（第三方 11-28 核实，12-07 复核）：⚠️ 国内站须大陆手机号登录；`/v1/models` 需 Key，实时列表未核实，以控制台为准；免费期无公布截止日，厂商承诺转付费前提前 1 周通知 |
| ⏳ 待测 | **百川智能 Baichuan AI** | `https://api.baichuan-ai.com/v1`（OpenAI） | 新用户一次性 **¥80 赠金**（约 1,000 万 Baichuan2-Turbo Tokens），**3 个月有效**；试用 `Baichuan2-Turbo`（32K 上下文） | 官方定价页原话已核实（2024-05-22 起新注册即送，第三方 11-24 复核）：免绑卡口径；模型较旧，以控制台为准 |
| ⏳ 待测 | **Void AI** | `https://api.voidai.app/v1`（OpenAI；另支持 Responses / Anthropic Messages） | 每日免费 credits（第三方称 125,000/天、100 RPM，**官方文档未写明数额，以控制台为准**）；试用 `gpt-oss-120b` / `gemma-4-31b-it` / `gpt-5-nano` 等 | 官方文档 + 实时 `GET /v1/models`（103 个模型）双核实（2026-12-10）：**56 个**模型标注 free 档；**12-11 复测共 104 个模型，56 个 free 档不变**；**12-13 复测共 99 个模型，53 个 free 档**；**12-14 复测共 99 个模型，53 个 free 档不变**；**12-16 复测共 100 个模型，54 个 free 档**，但目录中**无 $0 模型**，全部按 credits 计费；统一 API 中转，**禁发敏感内容** |
| ⏳ 待测 | **Synap by Linkrra** | `https://synap402.com/v1`（OpenAI） | 免费 Key 跑 **`qwen3-coder-30b`**；每日免费额度第三方称 100,000 Tokens + 50 次请求（**官方未写明数额，未核实**） | 官方账号页 + 实时 `GET /v1/models`（21 个模型）双核实（2026-12-11）；**12-15 复测共 22 个模型，`qwen3-coder-30b` 仍在列**：「Free key · one model」「Free to sign up. No card needed」，免绑卡；统一 API 中转，**禁发敏感内容** |
| ⏳ 待测 | **Pollinations Classic API** | `https://text.pollinations.ai/openai`（OpenAI 兼容，免 Key） | **免注册、免 Key、免绑卡**；试用 `openai-fast`（GPT-6 Luna，无推理）；每 IP 文本 1 并发、间隔 ≥45 秒、每日最多 **100 条**（00:00 UTC 重置） | 官方 APIDOCS + 实时 `GET /models` 双核实（2026-12-12）：提示词 ≤16,000 字符、回复 ≤1,500 Tokens，超限报 402 并带 `Retry-After`；⚠️ best-effort 无可用性保证，仅适合低频兜底，**禁发敏感内容** |
| ⏳ 待测 | **xKiro AI** | `https://api.xkiro.com/v1`（OpenAI） | **Free $0 档**：免费模型每日 **500K Tokens**（Telegram 验证后 **1M/天**），另含每日 20 次联网搜索；试用 `qwen/qwen3.8-max:free`（`meta/muse-ember-1.1:free` 12-23、`subquadratic/subq-savant-1.4:free` 12-25 已退出实时列表；原 `deepseek/deepseek-v4.1-flash-free`、`z-ai/glm-5.3-flash-free` 12-21 已不在实时列表） | 官方定价文档 + 实时 `GET /v1/models`（147 个模型、46 个 free 且 $0）双核实（2026-12-13）；**12-21 复测共 145 个模型，$0 免费模型 46 → 43 个**；**12-23 复测共 144 个模型，$0 免费模型 43 → 42 个，Ember 入口退出**；**12-25 复测共 143 个模型，$0 免费模型 42 → 41 个，Savant 入口退出**；**12-27 复测共 144 个模型，$0 免费模型 41 → 42 个；12-28 复测共 148 个模型，$0 免费模型 42 → 46 个**；统一 API 中转，**禁发敏感内容**；免费额度以控制台为准 |
| ⏳ 待测 | **Vaaya** | `https://vaaya.ai/api/llm/v1`（OpenAI） | 每日 **200,000 Tokens**、30 RPM、免绑卡；试用 `vaaya/free` / `deepseek/deepseek-v4-flash:free` / `openai/gpt-oss-120b:free` / `google/gemma-4-26b-a4b-it:free` | 官方免费页 + 实时 `GET /v1/models`（339 个模型，5 个免费 ID 在列）双核实（2026-12-14）；**12-15 复测共 340 个模型，免费 ID 新增自动路由 `openrouter/free`**；**12-16 复测共 343 个模型，免费 ID 新增音频 `hexgrad/kokoro-82m:free`、`openai/whisper-large-v3-turbo:free`**：须绑定注册满 90 天的 GitHub 账号，一号一 Key，印度时间午夜重置；⚠️ 官方条款写明**免费模型不在中国大陆提供**；统一 API 中转，**禁发敏感内容**；**12-20 复测共 346 个模型，免费 ID 8 → 9，新增嵌入模型 `qwen/qwen3-embedding-8b:free`** |
| ⏳ 待测 | **Malibu** | `https://api.malibu.tech/v1`（OpenAI / Anthropic 双兼容） | GitHub / 即时邮箱账号每日 **1,000,000 免费 Tokens**（合资格标准 Apple Silicon 模型，UTC 午夜重置），免绑卡；试用 `deepseek-v4.1-flash` | 官方文档 + 公开实时目录 `GET /v1/stats/router.json`（90 条模型记录）双核实（2026-12-14）：`/v1/models` 需 Key、实时列表未核实，合资格模型以控制台为准；⚠️ 免费额度跑社区 Apple Silicon 节点，节点运营者可能看到提示词，**禁发敏感内容**；空钱包账号免费额度为 0 |
| ❌ 免费期已结束 | **packet.ai Token Factory** | `https://api.packet.ai/v1`（OpenAI） | **全部 Token $0 至 2026-12-15，已结束**（12-16 00:00 UTC 起按量计费，立即停用/删 Key 防扣费）；试用 `nvidia-deepseek-v4-1-flash-nvfp4` / `minimaxai-minimax-m3-1-flash` / `qwen-qwen2-5-1-5b-instruct` | 官方文档 + 官方模型页双核实（2026-12-14）：`/v1/models` 需 Key、实时列表未核实；⚠️ 须手机验证，免费期后自动从钱包扣费，**12-16 前停用/删 Key 防扣费** |
| ⏳ 待测 | **Vercel AI Gateway** | `https://ai-gateway.vercel.sh/v1`（OpenAI） | 每团队每月 **$5 免费额度**（Free Credit，仅限 free-tier eligible 模型）；试用 `nvidia/nemotron-3.5-lightning-free` / `recursive/flint-v1.1` / `subquadratic/subq-savant-1.4`（实时列表计价 $0） | 官方页面 + 实时 `GET /v1/models`（539 个模型）双核实（2026-12-15）：买过 Credits 后免费额度结束，免费档限速低于付费档；⚠️ 第三方核实称须先绑有效支付方式才能用免费额度（官方口径未核实）；`meta/muse-ember-1.1` 免费至 12-15 23:59 PT（北京时间 12-16 15:59）；**12-16 复测共 542 个模型，$0 路由仍在列**；**12-19 复测共 553 个模型，$0 路由 8 个（含 `subquadratic/subq-snap-1.3`）**；**12-20 复测共 549 个模型，$0 路由仍为 8 个**；统一 API 中转，**禁发敏感内容** |
| ⏳ 待测 | **火山引擎方舟（豆包）** | `https://ark.cn-beijing.volces.com/api/v3`（OpenAI） | 新用户**免费推理试用额度**（按模型分别计算，仅抵扣按 Token 后付费在线推理；具体数额官方未公布固定表，第三方多称每模型 50 万 Tokens，**未核实**）；试用以控制台「开通管理」启用模型后填接入点 `ep-` ID / Model ID 为准 | 官方文档口径已核实（2026-12-16）：额度耗尽后调用失败、不开通后付费不自动扣费；**须实名**，先开通模型再建 Key；⚠️ 建议开启安全体验模式防误扣；Coding Plan 走独立端点 `/api/coding/v3`，勿与按量端点混用 |
| ⏳ 待测 | **Inferbase** | `https://api.inferbase.ai/v1`（OpenAI / Anthropic 双兼容） | Free 档 **$0、免绑卡**，每月 **5,000 次请求**；托管模型免费试用：组织创建后 10 天内每日 50 次 / $0.50 用量（10 RPM，输入 ≤8,192、输出 ≤1,024 Tokens，仅输出价 ≤$2/百万 Tokens 模型；10 天后须充值 ≥$10 一次才保留）；试用 `auto` | 官方定价与计费文档已核实（2026-12-17）；`/v1/models` 需 Key、实时列表未核实；统一 API 中转，**禁发敏感内容** |
| ⏳ 待测 | **超算互联网 SCNet MaaS** | MaaS 平台（Base URL 未核实，以控制台为准） | 活动期至 **`2026-12-31 23:59`** 内首次注册新用户免费领 **1,000 万 Tokens**（`GLM-5.3-Flash`，领后 30 天有效）；网传 1 亿口径与官方页不一致，以到账为准 | 官方活动页口径多源交叉核实（2026-12-17）；免费量包用尽后自动扣现金余额，**用完前停用防扣费** |
| ⏳ 待测 | **Requesty** | `https://router.requesty.ai/v1`（OpenAI；另支持 Anthropic） | Free 档 **$0、免绑卡**，免费模型每日 **200 次请求**；试用 `nvidia/nemotron-3-ultra-550b-a55b` / `google/gemma-4-31b-it` / `nvidia/nemotron-3.5-lightning-30b-a3b` | 官方定价页 + 实时 `GET /v1/models`（815 个模型、4 个 $0 聊天模型）双核实（2026-12-18）；**12-19 复测共 831 个模型，$0 聊天模型仍为 4 个**；统一 API 中转，**禁发敏感内容** |
| ⏳ 待测 | **云知声 Unisound U Plan** | `https://maas-api.unisound.com/v1`（OpenAI） | **Free 档免费领**，每周 **2,500 积分**（每 7 天刷新、未用不结转），另含语音 / OCR 专项赠额；试用 `u2-flash` | 官方 Token Plan 页已核实（2026-12-18）：**须手机号 + 实名认证**，Free 档手动领取、使用套餐专属 Key；端点实测存在（401 需 Key），实时列表未核实，以控制台为准 |
| ⏳ 待测 | **BlockRun** | `https://blockrun.ai/api/v1`（OpenAI，免费模型免 Key） | **免注册、免 Key、免绑卡**；实时 $0 模型 9 个，试用 `poolside/laguna-xs-2.1` / `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning`（12-24 实测 4 个标 `available: true`） | 官方免费页 + 实时 `GET /v1/models`（124 个模型）双核实（2026-12-19）：12-19 其余 7 个 $0 模型标 `available: false`；**12-20 复测仍为 124 个模型、$0 共 9 个，`available: true` 增至 6 个**；**12-21 复测仍为 124 / 9 个，`available: true` 回落至 3 个**；**12-23 复测共 126 个模型、$0 仍为 9 个，`available: true` 降至 2 个**；**12-24 复测仍为 126 / 9 个，`available: true` 回升至 4 个**；**12-25 复测仍为 126 / 9 个，`available: true` 回落至 3 个；12-27 复测 `available: true` 为 5 个；12-28 复测回落至 3 个；12-29 复测回升至 4 个**，以实测为准；免费请求体上限 128KB；付费模型走 USDC x402 / 预付 Key；统一 API 中转，**禁发敏感内容** |
| ⏳ 待测 | **小米 MiMo 开放平台** | `https://api.xiaomimimo.com/v1`（OpenAI；另支持 Anthropic `/anthropic`） | 新客赠金：大陆新号首次实名 **¥5**、注册 3 天内邀请绑定双方各 **¥10**（第三方引官方 FAQ，40 天有效、仅抵 API 按量调用）；试用 `mimo-v2.6-flash` | 官方文档已核实端点与模型（2026-12-19）：赠金固定数额**官方未直读，以控制台到账为准**；按量 Key `sk-` 与 Token Plan Key `tp-` / 端点互不通用；百万亿 Token 激励计划已于 2026-05-28 截止；`/v1/models` 需 Key，实时列表未核实 |
| ⏳ 待测 | **LLM7.io** | `https://api.llm7.io/v1`（OpenAI） | 免费档可用模型（实时列表 `usage_based_only: false`）6 个：`gemma4:31b` / `gpt-oss:120b` / `gpt-oss:20b` / `kimi-k2.7-code` / `minimax-m3` / `mistral-Nemo-Instruct-2407`；免费额度数字官方未公布 | 实时 `GET /v1/models`（91 个模型）实测（2026-12-20）；⚠️ 旧 limits 页已下线，第三方实测无 Key 仅少量请求即 429，免费 token 额度**未核实**，以控制台为准；统一 API 中转，**禁发敏感内容** |
| ⏳ 待测 | **Berget AI** | `https://api.berget.ai/v1`（OpenAI） | Trial 档 **€5 起始额度**、75 RPM；试用 `zai-org/GLM-5.3-Flash` / `moonshotai/Kimi-K3.1-Pro` / `google/gemma-4-31B-it` | 官方定价页 + 实时 `GET /v1/models`（15 个模型）双核实（2026-12-20）；⚠️ 官方文档称建号须绑卡（以注册页为准），€5 用完后须开 €25/月起套餐、无纯按量付费，**无长期免费层** |
| ⏳ 待测 | **GrexLabs** | `https://www.grexlabs.in/api/v1`（OpenAI，`:free` 模型免 Key） | **免注册、免 Key、免绑卡**（fair-use，官方称不限量；第三方称无 Key 100 次/天、免费 Key 1,000 次/天，口径冲突以实测为准）；试用 `auto:free` / `deepseek/deepseek-v4:free` / `moonshotai/kimi-k4:free` | 官方页 + 实时 `GET /v1/models`（304 个模型、21 个 `:free`）双核实（2026-12-22）；统一 API 中转，**禁发敏感内容** |
| ⏳ 待测 | **OrcaRouter** | `https://api.orcarouter.ai/v1`（OpenAI） | 旋转 $0 模型、免绑卡，**10 RPM / 50 次/天**；试用 `orcarouter/free` / `deepseek/deepseek-v4.1-flash-1214-free` / `z-ai/glm-5.3-flash-free` | 官方 offers 页 + 实时 `GET /v1/models`（216 个模型、3 个免费 ID）双核实（2026-12-22）；**12-28 复测 222 个模型、免费 ID 4 个（新增 `orcarouter/free-tier`）；12-29 复测 220 个模型、免费 ID 回落至 3 个**；⚠️ 须绑定有历史的 GitHub 账号或已有付费记录；统一 API 中转，**禁发敏感内容** |
| ⏳ 待测 | **Coarena** | `https://coarena.ai/api/v1`（OpenAI；另支持 Anthropic） | 每日 **$5 模型用量免费、免绑卡、30 RPM / 2 并发**（官方文档口径多源引述）；试用 `gpt-6-1-sol` / `gpt-6-1-terra` / `gpt-6-2-sol` / `gpt-6-luna` | 实时 `GET /api/v1/models`（10 个模型、7 个计价 $0）实测（2026-12-22，此前连续 503/403）；**12-23 复测共 7 个模型、4 个计价 $0；12-26 复测实时列表为空（0 个模型）；12-28 复测恢复至 8 个模型、5 个计价 $0（`deepseek-v4-1-flash-1017` 回归）**；⚠️ 提示词可能被存储，**禁发敏感内容**；免费额度以控制台为准 |
| ⏳ 待测 | **Inferaft** | `https://inferaft.com/v1`（OpenAI） | 免套餐、免绑卡，每日 **500 万 Tokens**（输入+输出合计，00:00 UTC 重置，任意 5 小时上限 200 万，2 并发），仅限 DeepSeek V4.1 Flash，**至 2027-03-30**；试用 `deepseek-v4.1-flash` | 官方定价页已核实（2026-12-23）；`/v1/models` 需 Key、实时列表未核实；其余模型须付费套餐/额度；统一 API 中转，**禁发敏感内容** |
| ⏳ 待测 | **Plugsky** | `https://api.plugsky.com/v1`（OpenAI） | Free 档 **$0、免绑卡**，新账号每日 **100 次请求 / 50,000 Tokens**、30 RPM、1 并发、输入 ≤32K / 输出 ≤2K；试用 `plugsky-micro` / `plugsky-lite` | 官方文档 + 实时 `GET /v1/models`（47 个模型、2 个免费档）双核实（2026-12-23）；统一 API 中转，**禁发敏感内容** |
| ⏳ 待测 | **cheapllm.shop** | `https://cheapllm.shop/v1`（OpenAI；另支持 Anthropic `/v1/messages`） | `qwen4-35b-a3b` **免费、无每小时上限、免绑卡**（最多 4 并发，1M 上下文）；DeepSeek 两款已改为仅预付额度付费、无免费档 | 官方文档 + 实时 `GET /v1/models`（3 个模型）双核实（2026-12-23）；⚠️ 免费模型官方称可随时限流或撤下，禁转售/共享代理；统一 API 中转，**禁发敏感内容** |
| ⏳ 待测 | **Hanzo AI** | `https://api.hanzo.ai/v1`（OpenAI） | 注册送少量免费额度（**官方未公布数字**）；试用 `hanzo/zen` / `zen-coder` / `zen-vl` / `nvidia/nemotron-3-ultra-550b-a55b`（实时列表标 `free`） | 实时 `GET /v1/models`（554 个模型）实测（2026-12-23）；⚠️ 第三方 12-22 称免费 API 已取消、转按量付费；**12-25 复测共 517 个模型、无模型标 `free: true`（复测时一度 502）**；**12-27 复测恢复至 615 个模型、32 个标 `free: true`；12-28 复测 616 个模型、仍为 32 个**，**以控制台到账为准、未核实前勿充值**；统一 API 中转，**禁发敏感内容** |
| ⏳ 待测 | **TokenRouter** | `https://api.tokenrouter.com/v1`（OpenAI） | 官方模型目录 2 个模型标价 **$0**：`deepseek/deepseek-v4.1-flash-1214-free`、`nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free`；试用前者 | 官方模型目录 + FAQ 已核实（2026-12-24）；免费限额/截止/免绑卡官方未公布，未核实；统一 API 中转，**禁发敏感内容**；勿与 BYOK 网关 tokenrouter.io 混淆 |
| ⏳ 待测 | **dl.new** | `https://api.dl.new/v1`（OpenAI；另支持 Anthropic `/anthropic`） | Free 档每周 **10M DeepSeek V4.1 Flash tokens**（按缓存命中折算，周一 00:00 UTC 重置，用完暂停、无超额收费），免绑卡、GitHub 登录；试用 `deepseek/deepseek-v4.1-flash-1214` | 官方 free 页 + 文档已核实（2026-12-24）；一人一免费账号，免费档速度下限 60 tok/s |
| ⏳ 待测 | **AxForge** | `https://api.axforge.ai/v1`（OpenAI；另支持 Anthropic `/v1/messages`） | 每 30 天 **3M 免费 serverless tokens**（launch offer，可变更）；试用 `qwen3.8-27b` | 官方站 + 条款 + 接入文档已核实（2026-12-24）；⚠️ **须绑卡验证**（Stripe card check、不扣款，每卡 12 个月限解锁一次）；`/v1/models` 需 Key，模型 ID 以官方文档清单为准 |
| ⏳ 待测 | **Nebius Token Factory** | `https://api.tokenfactory.nebius.com/v1/`（OpenAI） | Builder Program 免费加入送 **$25 credit**（发放后 90 天过期）；试用 `deepseek-ai/DeepSeek-V4.1-Flash-1017` | 官方 Builder 条款 + 公开模型目录已核实（2026-12-24）；⚠️ 账单文档称 onboarding 须建 billing account 且需银行卡、有自动扣款机制，$25 能否免绑卡用掉未核实 |
| ⏳ 待测 | **Lyceum** | `https://api.lyceum.technology/openai/v1`（OpenAI；另有 Anthropic 兼容端点） | 新账号 **$20 注册赠金**（官方称不过期）；试用 `z-ai/glm-5.3-flash` | 官方文档已核实（2026-12-24）；⚠️ **须绑卡验证**（官方称不扣费），赠金用完后按量后付费，建议给 Key 设 spend limit；`/models` 需 Key，模型 ID 以官方文档为准 |
| ⏳ 待测 | **Neuralwatt** | `https://api.neuralwatt.com/v1`（OpenAI） | 添加支付方式得试用额度，⚠️ 官方口径冲突（FAQ $5/30 天 vs 文档 $1），以控制台到账为准；试用 `glm-5.3-flash` | 官方 FAQ + 文档 + 实时 `GET /v1/models`（26 个）已核实（2026-12-24）；**12-27 复测 27 个模型；12-28 复测 26 个模型**；Trial 并发 2、仅供评估 |
| ⏳ 待测 | **腾讯云 EdgeOne Makers** | `https://ai-gateway.edgeone.link/v1`（OpenAI） | 免费版内置模型 **500,000 tokens/月**（商业化后可调整），官方称无需信用卡；试用 `@makers/deepseek-flash` | 官方限额文档 + 模型文档已核实（2026-12-24）；仅供技术验证、不建议生产，实名要求未核实 |
| ⏳ 待测 | **Experiential Labs** | `https://api.experientiallabs.ai/v1`（OpenAI；另支持 Anthropic Messages） | Free 档 **$0/月**，核心模型 GPT-6 Luna / DeepSeek Flash Latest 1214 / Clef 共享**每日 1M Tokens**（00:00 UTC 重置，每模型 10 RPM / 250K 输入 TPM）；试用 `gpt-6-luna:free`（仅免费、超额停用不扣费） | 官方定价页 + 文档已核实（2026-12-25）；⚠️ **须 $1 绑卡验证**（官方称临时冻结自动释放）；`/v1/models` 需 Key、实时列表未核实；统一 API 中转，**禁发敏感内容** |
| ⏳ 待测 | **Sybil** | `https://api.hub.sybil.com/v1`（OpenAI） | 全部开放模型用量**免费至 2027-01-01 09:00 PT**，之后须套餐/credits、**无免费档**；试用 `deepseek-ai/DeepSeek-V4.1-Flash-1214` / `zai-org/GLM-5.3-Flash` | 官方定价页 + 实时 `GET /v1/models`（111 个模型、108 个 `unbilled: true`）双核实（2026-12-26）；**12-27 复测 110 个模型、107 个 `unbilled: true`；12-28 复测 75 个模型、72 个 `unbilled: true`，目录缩水**；免费限速官方未公布固定数字；统一 API 中转，**禁发敏感内容** |
| ⏳ 待测 | **Gonka Broker** | `https://proxy.gonkabroker.com/v1`（OpenAI；另支持 Anthropic 兼容） | 每月**至少 1M Tokens** 免费档（每月 1 日刷新、未用过期），免绑卡；试用 `deepseek-ai/DeepSeek-V4-Flash-0731` / `zai-org/GLM-5.3-Flash` | 官方免费页/文档 + 实时 `GET /v1/models`（4 个模型）双核实（2026-12-26）；⚠️ **激活须短信验证手机号**（一号一档，VoIP/座机不收，+86 能否通过未核实）；免费档限速官方未公布数字 |
| ⏳ 待测 | **小红书 Dots（Dots Studio）** | `https://note3-prev-api.askdiandian.com`（OpenAI / Anthropic 双兼容；⚠️ 认证走 `api-key` 请求头） | `dots3-note-prev` **当前免费体验、暂不收费**（恢复收费前提前告知，无公布截止日）；512K 上下文，多模态输入；单 Key **60 RPM / 1.5M TPM** | 官方接口文档已核实（2026-12-27）：标价 $0.14/$0.28 每百万 Tokens；`/v1/models` 路径 404，模型 ID 以文档为准；手机号或小红书扫码登录建 Key；第三方 12-25 实测已接通 Magpie（自定义请求头） |
| ⏳ 待测 | **Entrim** | `https://api.entrim.ai/v1`（OpenAI） | 新用户 **$10 免费 credits**；试用 `zai-org/GLM-5.3-Flash` / `deepseek-ai/DeepSeek-V4.1-Flash-1214`（beta） | 官方页 + 实时 `GET /v1/models`（10 个模型）双核实（2026-12-27）：⚠️ **领取须绑卡 $1 临时授权验证**，邮箱验证后 7 天内领取、发放后 14 天过期（第三方引官方条款），并非所有国家/账号可用；DeepSeek 1017 两款已于 2026-12-28 退役下线（12-29 复测 8 个模型）；欧盟自有数据中心 |
| ⏳ 待测 | **蚂蚁数科 DTMaaS** | `https://maas-api.antdigital.com/v1`（OpenAI） | Token Plan 新客免费版 **1,000 Credits**（¥0、新客限领一次，官方估算约 2,000 次文本对话）；注册后 24 小时内绑邀请码双方各再得 2,000 Credits（本轮至 2026-12-31、30 天有效）；试用模型以控制台为准（DeepSeek / GLM / Kimi / Qwen 等） | 多源核对官网定价页（2026-12-28 收录）：⚠️ **须用 Token Plan for Agent 专属 Key**，按量付费 Key 不抵扣积分；支付宝/手机号登录；`/v1/models` 需 Key、实时列表未核实 |
| ⏳ 待测 | **Liquid AI** | `https://api.liquid.ai/openai/v1`（OpenAI） | 个人工作区一次性 **$2 试用额度、364 天有效、免绑卡**（定价页口径为每新组织 $2，以控制台为准）；试用 `lfm3-1.7b`（262K 上下文） | 官方计费文档 + 模型页已核实（2026-12-28）：用完/过期后暂停直至绑卡，**无长期免费层**；`/v1/models` 需 Key、实时列表未核实 |
| ⏳ 待测 | **Munito AI** | `https://api.munito.ai/inference/v1`（OpenAI / Anthropic 双兼容） | Free 档 **$0、免绑卡、须验证手机号**：`deepseek-ai/deepseek-v4.1-flash-1214` / `-1017` / `zai-org/glm-5.3-flash` 各 **100 万 Tokens/天**，其余聊天模型各 **400 万 Tokens/天**（00:00 UTC 重置，单请求 ≤256K） | 官方限速/定价文档 + 实时 `GET /v1/models`（11 个模型）双核实（2026-12-28）：免费档走闲置算力、低优先级、可能 503；欧盟托管、官方称不训练 |
| ⏳ 待测 | **Moark（Gitee AI）** | `https://api.moark.ai/v1`（OpenAI） | 每账号每日 **100 次免费模型调用**（免费体验访问令牌，精选模型可用）；试用 `DeepSeek-V4.1-Flash-1214` / `GLM-5.3-Flash` / `qwen3.8-27b` | 官方文档 + 实时 `GET /v1/models`（178 个模型）双核实（2026-12-29）：Gitee 账号登录，第三方称须手机号验证、免绑卡，以注册页为准；按次数计、超限报 400 |
| ⏳ 待测 | **Aion Labs** | `https://api.aionlabs.ai/v1`（OpenAI） | Free 档每日 **20,000 Tokens**（15 RPM / 20,000 TPM）；试用 `aion-labs/aion-3.5-mini` / `aion-labs/aion-3.0-mini` | 多源引官方定价/限速页（2026-12-29 收录）+ 实时 `GET /v1/models`（6 个模型）实测：⚠️ **2026-12-23 起新免费账号须绑卡验证**（Stripe 不扣费、一卡一号、未验证报 403）；角色扮演向，额度很小 |
| ⏳ 待测 | **BazaarLink** | `https://api.bazaarlink.ai/v1`（OpenAI） | **5 个免费模型、免绑卡**：无余额 **10 RPM / 每日 60 加权单位**（有余额 20 RPM / 120 单位，00:00 UTC 重置）；试用 `qwen/qwen3.7-flash:free` / `deepseek/deepseek-flash-free:free` / `auto:free` | 官方免费页 + 实时 `GET /v1/models`（152 个模型、$0 `:free` 入口 6 个）双核实（2026-12-30）；免费额度为共享加权单位、长输入消耗更多，统一网关**禁发敏感内容** |
| ⏳ 待测 | **CLōD** | `https://api.clod.io/v1`（OpenAI） | 免费文本模型每日 **50 次请求 + 200K Tokens**（单次 ≤8K 输入 / 2K 输出，免绑卡）；试用 `clod/gemma-4-31b-it` / `clod/trinity-mini` | 官方定价/文档 + 实时 `GET /v1/models`（81 个模型）双核实（2026-12-30）；超限报错不转付费，免费模型名单以模型页标记为准 |
| ⏳ 待测 | **OpenTyphoon** | `https://api.opentyphoon.ai/v1`（OpenAI） | 官方 Free Tier：文本模型 **5 请求/秒、200 请求/分钟**，未公布每日上限；试用 `typhoon-v2.5-30b-a3b-instruct` / `typhoon-v2.1-12b-instruct` | 官方文档核实（2026-12-30），Playground 注册生成免费 Key；⚠️ 今日实时 `/v1/models` 直连失败、实时列表未核实；泰英双语向，**禁发敏感内容** |
| ⏳ 待测 | **System Duo（vLLM Semantic Router）** | `https://app.vllm-sr.ai/v1`（OpenAI / Anthropic 双兼容） | **免注册、免绑卡**一键生成免费 Key（只显示一次）；每 Key 每日 **200 万次请求 / 100 亿 Tokens**、720 RPM、30M TPM、16 并发；试用 `vllm-sr/auto`（路由至 Kimi K3.1 Pro / DeepSeek V4.1 Flash） | 官方文档 + info 接口 + 实时 `GET /v1/models`（14 个模型）三核实（2026-12-31）；⚠️ **仅限研究与评估、禁商用**，请求会被记录，限额可随时调整，**禁发敏感内容** |
| ⏳ 待测 | **PiRouter** | `https://api.pirouter.ai/v1`（OpenAI） | 新年活动 **2026-12-29 至 12-31**：`openai/gpt-6.2-sol-free` 登录后 $0 余额可调、免绑卡；`openai/gpt-6.3-astra-free` 仅 Tier 2+（累计付费 $50 解锁） | 官方博客 + 实时 `GET /v1/models`（63 个模型、免费 ID 3 个）双核实（2026-12-31，**活动今日最后一天**，时区官方未公布）；免费限速官方未公布；第三方路由，**禁发敏感内容** |
| ⏳ 待测 | **SuperToken** | `https://std.ai.id/v1`（OpenAI / Anthropic 双兼容） | 免费档全站共享 **每日 2 亿 Tokens**（00:00 UTC 重置），免绑卡、须注册建个人 Key（共享公开 Key 已退役）；试用 `supertoken/deepseek-v4.1-flash` / `supertoken/GLM-5.3-Flash` | 官方免费页今日直读（2026-12-31）；`/v1/models` 需 Key、实时列表未核实；共享额度可能日内耗尽报 429；统一网关**禁发敏感内容** |
| ⏳ 待测 | **Heli** | `https://getheli.ru/v1`（OpenAI） | `:free` 模型 **13 个**（含 `z-ai/glm-5.3:free`、`google/gemma-4-31b-it:free`），邮箱验证后 0 余额可调、免绑卡，**10 RPM / 100 次/天** | 多源 12-27 至 12-30 引官方免费页核实；⚠️ 2026-12-31 官网与 `/v1/models` 直连超时、实时列表未核实；俄语站，免费模型可无通知转付费，**禁发敏感内容** |
| ⚠️ 风控拦截 | **Groq** | `https://api.groq.com/openai/v1` | 免费档仅剩 `openai/gpt-oss-120b`、`openai/gpt-oss-20b`、`qwen/qwen3.8-27b`（**10 RPM / 100 RPD** / 8K TPM / 200K TPD，2026-12-14 起由 30 RPM / 1,000 RPD 下调） | 注册遇 `signup_blocked`，须**住宅宽带直连**（`DIRECT`）；`llama-3.3-70b-versatile` 已于 2026-08-16 停用 |
| ⚠️ 风控拦截 | **OpenRouter `:free`** | `https://openrouter.ai/api/v1` | 未充值每天限 **50 次请求**；当前实时免费 **15 个**：`prime-intellect/intellect-4:free`、`particle-ai/particle-1:free`、`openrouter/free`、`z-ai/glm-5.3:free`、`~z-ai/glm-latest:free`、`nvidia/nemotron-3-ultra-550b-a55b:free`、`google/gemma-4-31b-it:free`、`google/gemma-4-26b-a4b-it:free`、`liquid/lfm-3-1.7b:free`、`recursive/flint-v1.1:free`、`~recursive/flint-latest:free`、`nvidia/nemotron-3.5-super-vl:free`、`nvidia/nemotron-3.5-lightning:free`、`nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free`、`scaledown/toolcall:free` | 注册拦截机房 IP（须住宅宽带直连）；`deepseek/deepseek-chat-v3.1:free` 已下线，新增 `scaledown/toolcall:free`（12-02 实测）；12-03 实测：`flint-v1.0:free` 改名 `v1.1`，新增 `~recursive/flint-latest:free`；**12-04 实测：`particle-ai/particle-1:free` 12-02 下线后回归，共 12 个，全库 469 → 468**；**12-05 实测：仍为 12 个，全库 468 → 471**；**12-08 实测：`baidu/ernie-5.5-flash-preview:free` 已下线，共 11 个，全库 464 → 470**；**12-09 实测：`:free` 11 → 12，新增 `meta/muse-ember-1.1:free`，全库 470 → 476**；**12-10 实测：`:free` 仍为 12 个，全库 476 → 475**；**12-11 实测：`:free` 12 → 11，`particle-ai/particle-1:free` 再次下线，全库 475 → 474**；**12-12 实测：`:free` 仍为 11 个，全库 474 → 466**；**12-13 实测：`:free` 仍为 11 个，全库仍为 466，无变化**；**12-14 实测：`:free` 仍为 11 个，全库仍为 466，无变化**；**12-15 实测：`:free` 11 → 13，新增 `z-ai/glm-5.3:free` 与 `~z-ai/glm-latest:free`，全库 466 → 469**；**12-16 实测：`:free` 13 → 14，新增 