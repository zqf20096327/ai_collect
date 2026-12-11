<h1 align="center">NerveCenter</h1>

<p align="center">
  new-api / sub2api 中转站账号管理中心与模型验真平台：多站点余额、API Key、用量、倍率监控、模型验真、签名溯源与群管机器人，汇入同一个控制台。
</p>

<p align="center">
  <a href="https://nvcenter.cc"><img alt="Website: nvcenter.cc" src="https://img.shields.io/badge/website-nvcenter.cc-6366f1"></a>
  <img alt="Supported panels: new-api and sub2api" src="https://img.shields.io/badge/panels-new--api%20%7C%20sub2api-0ea5e9">
  <a href="https://t.me/NerverCenter_bot"><img alt="Telegram bot: @NerverCenter_bot" src="https://img.shields.io/badge/Telegram-%40NerverCenter__bot-26a5e4?logo=telegram&logoColor=white"></a>
  <a href="CHANGELOG.md"><img alt="Changelog: updated 2026-12" src="https://img.shields.io/badge/changelog-2026--12-10b981"></a>
  <img alt="Closed source, showcase only" src="https://img.shields.io/badge/source-closed%2C%20showcase%20only-64748b">
</p>

<p align="center">
  <a href="https://nvcenter.cc">在线使用</a> ·
  <a href="https://nvcenter.cc/intro">产品介绍</a> ·
  <a href="https://nvcenter.cc/checks">模型验真记录</a> ·
  <a href="https://nvcenter.cc/tools/kyc">Claude KYC 业务</a> ·
  <a href="https://nvcenter.cc/leaderboard">模型比价榜</a> ·
  <a href="CHANGELOG.md">更新日志</a> ·
  <a href="docs/product-intro.zh.md">完整文档</a> ·
  <a href="#english">English</a>
</p>

<p align="center">
  <img src="docs/images/hero-zh.jpg" alt="NerveCenter 首页首屏：标语“所有中转站账号汇入一个神经中枢”，旁边是用示例数据的控制台预览，列出总余额、渠道数、Key 数和各站点的倍率、余额与状态">
</p>

> [!NOTE]
> 本仓库只包含产品介绍、更新时序、几张网站截图和一小部分网页前端代码，用于展示，不是完整源码，也无法单独构建运行。NerveCenter 服务本身不开源。

## 适合谁

- **中转站站长与运营**：手上有一串上游账号，每个面板都要单独登录——查余额要一个个点开，Key 散在各处，倍率调了不知道，余额见底往往是用户报错才发现；同时也需要核验上游渠道是不是真模型、有没有复用签名或偷偷注入提示词，以及管理 Telegram 用户群。
- **在多个中转站都有账号的开发者与用户**：想知道同一个模型在哪个站最便宜、最稳，以及手里的中转 Key 背后是不是官方原生模型。

你在某个 new-api 或 sub2api 面板上的一个账号，在这里叫一个“渠道”。接进来以后，余额、Key、调用记录和分组倍率由 NerveCenter 定时同步。

## 近期更新时序

完整版本记录见 [CHANGELOG.md](CHANGELOG.md)。

| 时间 | 核心更新 |
| :--- | :--- |
| **2026-12-10** | **Claude 签名溯源防伪升级**：新增密文载荷去重（抓出“只改时间戳”复用）、protobuf 结构异常核验，以及**双请求密码学明文绑定实测**（原样回传 + 篡改思考明文回传）。 |
| **2026-12-09** | **AI 群管防误杀优化 & 3D 实测增强**：重构贝叶斯防误杀评分与大模型复核机制、支持纠错反哺学习；3D 实测开放完整 `max_tokens` 阶梯预算与重测保留表单。 |
| **2026-12-08** | **模型验真 3D 对比实验室 & 0 注入样本库 & KYC 工具**：新增 3D 樱花神社交互场景同屏实测对比、请求 ID 来源核验、检测过程实时看结果与随时停止；0 注入检测新增低频轮换本地样本库；Claude KYC 支持免登录零售 CDK、机器人与自助 API。 |
| **2026-11** | **签名溯源独立页、AI 群管机器人与 GPT 工具箱**：上线 `/sigtrace` 实时探针与离线签名拆解、`/aibot` Telegram 群组智能反广告机器人、`/tools/gpt` 批量账号工具箱与模型验真第三批检测项。 |
| **2026-10-31** | **模型验真与 0 注入检测发布**：上线 40+ 项 Anthropic 原生与通用验真能力、公开检测记录页 `/checks`，以及动态合成探针的 0 注入检测 `/leaktest`。 |
| **2026-10-26 ~ 29** | **公开模型比价榜、Telegram 群播报与实时汇率**：上线免登录 `/leaderboard` 比价榜、群组变更播报 `/broadcasts`、机器人实时 USDT/CNY 汇率查询与云浏览器 Turnstile 适配。 |
| **2026-10-22 ~ 24** | **核心多站点中控台上线**：new-api / sub2api 统一接入（F12 / 扩展 / 云浏览器）、余额与日志、倍率简报、模型比价、告警推送、信封加密与团队工作区。 |

## 多站点总览：余额、Key 和用量

<p align="center">
  <img src="docs/images/overview.png" width="755" alt="两张功能卡片：余额总览（总余额与消耗、消耗曲线和余额趋势、需要处理的渠道）和密钥管理（新建、修改、停用、删除上游 Key，所有 Key 汇总一页）">
</p>

- **中控台**：当前工作区所有渠道的总余额、今日和近 7 天消耗、近 14 天消耗曲线、30 天余额趋势、近 7 天热门模型，也可以按平台分开看。
- **需要处理**：需重新授权、余额不足、凭据即将过期、同步出错、上游故障的渠道集中列出，点进去就能处理。
- **API Key 管理**：不登录面板也能新建、修改、停用、重新启用、删除上游 Key。所有 Key 汇总在一页，可以按渠道、平台、状态、分组筛选，并显示每把 Key 所在分组的倍率；面板未统计不限额度 Key 用量时自动用本站记录补齐。
- **用量日志**：按天、按模型统计请求数和费用，逐条调用明细（模型、密钥、分组、输入/输出 token、费用、耗时），筛选结果可导出为 CSV 或 NDJSON。

## 倍率、模型比价与提醒

<p align="center">
  <img src="docs/images/pricing-alerts.jpg" alt="六张功能卡片：用量与日志、倍率与价格、渠道简报与健康、模型比价、通知提醒、Telegram 机器人">
</p>

- **倍率与价格**：只列你能用的分组，显示你本人实际适用的倍率。模型价格统一换算成每 1M token 的输入价和输出价，按次计费的显示每次价格，各个站点同一口径。
- **渠道简报**：面板本身不保留倍率和模型的变更历史，NerveCenter 默认每 10 分钟比对一次分组倍率、每 30 分钟比对一次模型列表，涨价、降价、新分组、分组下线、模型上下架都记在近 7、30、90 天的时间线里。
- **健康数据**：读取面板自己统计的成功率、平均耗时、首字耗时、输出速度（sub2api 读取渠道监控数据）。不用你的 Key 发测试请求，不产生费用。
- **模型比价与公开榜单**：在控制台内横向对比自己各渠道的价格与稳定性；同时提供公开的[模型比价排行榜](https://nvcenter.cc/leaderboard)，免登录即可按模型与稳定性组合筛选。
- **通知提醒与群播报**：余额预警、渠道异常、倍率与模型变化、安全提醒和平台公告进站内消息中心，也可推送到 Telegram 私聊、**Telegram 群组播报**或 Webhook（带 HMAC-SHA256 签名）。每一项都能单独开关，倍率、分组和模型的变化检测到后几秒内推送。

简报里的几条记录大概长这样（示例）：

```text
今天   涨价    default 分组倍率上调 ×1 → ×1.2
昨天   新分组  新增分组 vip
昨天   上架    vip 分组上架 3 个模型
```

## 模型验真、签名溯源与 0 注入检测

面向中转站站长与重度用户，NerveCenter 内置了完整的中转渠道真实性核验套件：

- **模型验真（`/verify` & 公开记录 [nvcenter.cc/checks](https://nvcenter.cc/checks)）**：
  - 覆盖 50+ 项检测维度：模型指纹归因、请求/回复 ID 规范核验（区分官方、Bedrock 与格式转换）、Beta 头与参数规则指纹、分词器代际计费核验、官方代码执行与联网搜索工具防伪、安全对齐、推理与常识、结构化输出、多轮记忆、多模态、长上下文、缓存 TTL 与流式一致性；
  - 支持自选检测项、检测过程中实时点开已完成项、随时停止任务、导出报告、重测保留表单，以及向平台提交自定义检测方法反馈；
  - **3D 樱花神社微缩场景对比实验室（可选）**：实测模型生成三渲二可交互 3D 场景，与官方基准效果同屏并排拖拽对比，并自动核查 10 项画面与动效细节。
- **Claude 签名溯源与密码学防伪（`/sigtrace`）**：
  - 针对 Anthropic thinking 签名（v2 明文头 / v4 加密头），实测签名是否实时生成、是否与回复 ID 时间匹配、签名内模型与上游账号 UUID 是否一致；
  - **深度防伪校验**：支持密文载荷去重（抓出“只改时间戳”的复用伪装）、protobuf 信封结构异常识别，以及**双请求密码学明文绑定实测**（原样回传 400 拒收 / 篡改思考明文仍返回 200 放行即直接现形）；
  - 同时提供免请求的**粘贴签名离线解析**，逐字段拆解完整响应 JSON 或流式 `signature_delta`。
- **0 注入检测（`/leaktest`）**：
  - 动态合成多轮探针，检测渠道是否存在隐式系统提示词注入、缓存命中异常、隐性 thinking 与 `max_tokens` 计费偏差；
  - 配备低频轮换本地基准样本库与官方对照双模式，保留逐条探针明细与历史复查。

## Telegram 机器人、群播报与 AI 群管

<table>
<tr>
<td width="300" valign="top">
<img src="docs/images/mobile.jpg" width="280" alt="手机浏览器里的 NerveCenter 首页：标语、注册按钮和控制台预览">
</td>
<td valign="top">

网站适配手机屏幕，配合官方 Telegram 机器人 [@NerverCenter_bot](https://t.me/NerverCenter_bot) 覆盖移动运维与群组管理：

- **随身控制台**：私聊发送 `/menu` 查看余额总览、我的渠道、今日用量、倍率变化，支持分步新建/停用/删除 Key 与定时自动销毁明文。
- **实时汇率查询**：私聊与群聊均可直接查询 USDT/CNY 实时汇率。
- **群播报（`/broadcasts`）**：绑定自有 Telegram 群组，自动推送选中站点的倍率/模型变更、定时汇总与渠道成功率。
- **AI 群管机器人（`/aibot` · [使用指南](https://nvcenter.cc/guide/aibot)）**：规则指纹 + 贝叶斯自学习 + 大模型二次复核混合防误杀引擎，自动清理群内广告与引流消息，支持群主一键纠错反哺学习。

</td>
</tr>
</table>

## Claude KYC 提取与生成业务

面向 Claude 账号个人用户、号商与自动化集成方，提供**网页自助、Telegram 机器人、标准 RESTful API** 三端一体的 Claude KYC（Persona）提取与生成服务（[进入页面](https://nvcenter.cc/tools/kyc) · [对外 API 文档](https://nvcenter.cc/tools/kyc/api)）：

- **已弹 KYC 免费直提**：输入账号 `sessionKey`（支持自定义代理，留空自动走服务器代理池），免费一键提取 Persona 认证链接（`inquiry_url` / `inquiry_id`）、链接过期时间、账号邮箱及当前状态。
- **KYC 状态查询**：随时查询指定账号的实名验证进度与最终结果（待认证 / 通过 / 失败及完成时间）。
- **未弹 KYC 自动生成**：针对尚未弹出 KYC 验证的账号，自动完成前置流程并直出认证链接，提供三种灵活接入方式：
  - **网页免登录零售提交**：使用零售卡密（`KYC-` 开头）直接在网页端免登录提交，无需注册即可完成。
  - **Telegram 机器人提交**：直接通过官方机器人 [@NerverCenter_bot](https://t.me/NerverCenter_bot) 提交零售卡密，手机端随时办理。
  - **开发者自助 API 接入**：注册登录 NerveCenter 账户后，在 KYC 页面底部**免审核即时开通** `kyck_…` 专属 API Key，并使用 API 次数卡密（`KAPI-` 开头）自助充值调用次数；完整提供 `extract`（免费直提）、`status`（状态查询）、`pay`（未弹生成）、`records/{id}`（记录查询）四个标准接口及清晰的 Token 失效/阶段错误反馈。
- **实时脱敏看板**：页面公开展示脱敏后的累计成功总数、今日/近 24 小时成功数与近期提取动态（区分网页直提、零售卡密、TG 机器人、API 等来源），运行状态透明可查。

## 实用工具箱

- **浏览器离线两步验证器（[nvcenter.cc/tools/2fa](https://nvcenter.cc/tools/2fa)）**：没有手机时在本地浏览器实时算出 6 位验证码，密钥不发送、不保存。
- **GPT 账号工具箱（`/tools/gpt`）**：登录用户可使用账单核查、资格查询、账号预览、TOTP/邮箱/通行密钥管理及批量处理工具。

## 怎么接入一个中转站

<p align="center">
  <img src="docs/images/binding.jpg" alt="三步接入示意：注册账号、添加渠道、集中查看与告警；右侧是多个示例站点连到中心的示意图">
</p>

添加渠道时粘贴面板地址，系统会识别它是 new-api 还是 sub2api，识别不出来可以手动选。

接入的难点在于面板只认浏览器里的登录，而登录往往带验证码。所以登录始终由你本人完成，有三种办法，添加渠道时页面上会列出当前开放的几种（开放哪几种由站点运营方决定）：

- **从浏览器复制登录（F12，默认）**：在你自己的浏览器里正常登录面板，验证码照常完成，再按页面上的图文教程把登录凭据复制过来。不用装任何东西。
  - **new-api**：推荐“一行命令 + 面板密码”，在面板标签页的控制台运行一行命令，输入一次面板密码，自动生成访问令牌（180 天后过期，到时重新授权）。也可以复制 Cookie，或在面板里手动创建访问令牌。
  - **sub2api**：在面板标签页的控制台运行一行命令复制登录凭据，然后立刻清除网站数据，再粘贴回来。
- **浏览器扩展**：在你自己的浏览器里登录面板，由 NerveCenter Connector 扩展把登录交给我们。站内直接下载 zip，解压后手动加载（不在应用商店里），用一次性配对码和账号配对一次即可，之后不用再填服务器地址。只支持 Chrome、Edge 这类 Chromium 浏览器。适合要接入好几个面板的人。
- **云浏览器**：在我们服务器上的临时可见浏览器里打开面板自己的登录页，你照常登录、完成验证码（支持 Cloudflare Turnstile），我们只保存登录后的会话。本机什么都不用装。这台浏览器用完即弃，同时在用的数量有限。注意：云浏览器里不能用第三方账号登录（如“用 Google 登录”），这种账号请用前两种方式。

三种方式保存下来的东西是一样的，接入之后没有区别。

添加时可以选“仅自己”或“团队共享”。首次同步一般要一两分钟，还会回溯一段历史用量。每个渠道接入后会逐项检测面板能力，每天复检一次；面板没有某项功能时会直接说明原因，不会莫名报错。

<details>
<summary><b>支持的面板与限制</b></summary>

- 支持 new-api（以及能识别出的改版面板）和 sub2api。其他面板会提示“该地址上没有找到支持的面板”。
- 云浏览器里不能用第三方账号登录（如“用 Google 登录”）；浏览器扩展需手动加载，不在 Chrome 应用商店里，只支持 Chromium 浏览器。
- 无法代你完成通行密钥（Passkey）验证。只能用通行密钥验证的 new-api 账号用不了“一行命令”，请改用复制 Cookie 或手动创建访问令牌。
- 部分 sub2api 站点会把登录和 IP、浏览器绑定，复制过来的登录可能被站点撤销，这时需要重新授权。
- 健康数据只在较新版本的 new-api，或开了渠道监控的 sub2api 上才有。
- 有的面板限制日志的查询跨度，更早的历史可能回溯不全，页面上会注明。
- 用量导出单次最多 10 万行。
- 模型验真、签名溯源与 0 注入检测会使用你提供的 Key 发送少量真实探针请求，服务器不保存临时的检测 Key。

</details>

## 安全

<p align="center">
  <img src="docs/images/security.png" width="568" alt="两张安全卡片：信封加密（上游凭据与 Key 明文先用主密钥封装再入库）和全程审计（敏感操作先写审计再返回结果）">
</p>

- **凭据加密**：上游凭据和查看过的 Key 明文，入库前都用主密钥加密封装；每条上游凭据有自己的数据密钥，用 AES-256-GCM 加密。
- **管理员也看不到**：平台管理员看不到你的上游凭据。管理员如需查看某把 Key 的明文，只能逐把查看，要先通过两步验证，每次都记入审计。
- **全程审计**：绑定渠道、查看明文、调整权限等敏感操作，先写审计再返回结果，审计不记录任何令牌和密码。查看明文有频率限制，默认还会给你发安全提醒。
- **密码不经过我们**：“一行命令”里的面板密码只发给面板本身，不经过 NerveCenter；sub2api 的复制命令只把登录信息复制到你的剪贴板。
- **账号安全**：账号密码只保存 argon2id 哈希。两步验证附带 10 个一次性恢复码；可以查看每台登录设备、单独让它退出；登录、改密码等记录都在安全动态里。没有手机时，[两步验证工具](https://nvcenter.cc/tools/2fa)在你的浏览器里算出验证码，密钥不发送、不保存。

从面板复制出来的登录凭据，作用和你本人登录一样。只把它粘贴到你信任的 NerveCenter。

## 团队与自动化

- **工作区**：渠道和成员放在工作区里，可以新建多个，在顶部随时切换。
- **邀请与角色**：按邮箱邀请，角色有管理员、操作员、只读成员。渠道可以设为“仅自己”或“团队共享”，管理密钥、查看明文等权限单独授予。所有者和管理员可以查看审计日志。
- **个人 API 令牌**：给脚本和自动化工具用。权限按需勾选（只读、管理密钥、查看密钥明文、触发同步、修改渠道名称），有效期 1 到 365 天或永不过期。令牌能做的永远不超过你本人，也不能绑定或删除渠道、管理成员、改密码和两步验证。
- **问题反馈**：在网站上提交问题或补充新的模型检测方法，随时看到是否采纳和处理进度。

## 三步上手

1. **注册**：打开 [nvcenter.cc](https://nvcenter.cc)，用邮箱注册，注册后直接进入你的工作区。
2. **添加第一个渠道**：“渠道 → 添加渠道”，粘贴面板地址，点“识别站点”，按页面上的步骤复制登录，点“连接”。
3. **看中控台**：一两分钟后，余额、Key 和用量就会出现。顺手设一条余额提醒线、连上 Telegram，再开两步验证，把恢复码存好；也可以直接使用模型验真与签名溯源检测任意中转站。

## 完整产品介绍

每项功能的细节、限制和常见问题，在网站的[产品介绍页](https://nvcenter.cc/intro)和本仓库的 [docs/product-intro.zh.md](docs/product-intro.zh.md) 里（English: [docs/product-intro.en.md](docs/product-intro.en.md)）。

<p align="center">
  <img src="docs/images/intro-page.jpg" alt="nvcenter.cc 产品介绍页：左侧目录，右侧是“为什么做它”和“它能帮你做什么”">
</p>

## 本仓库包含什么

```
CHANGELOG.md                      更新日志与功能演进时序（中英）
docs/product-intro.zh.md          完整产品介绍（中文）
docs/product-intro.en.md          Full product introduction (English)
docs/images/                      README 用到的网站截图
web/src/pages/Landing.tsx         首页
web/src/pages/Intro.tsx           产品介绍页
web/src/components/landing/       首页插图、控制台预览和功能介绍
web/src/components/ui.tsx         通用界面组件
web/src/lib/messages.landing.ts   首页文案（中英）
web/src/index.css                 全局样式
```

前端使用 React、TypeScript 和 Tailwind CSS。这些文件引用了未公开的模块，无法单独构建。

## 链接

- 网站：https://nvcenter.cc
- 产品介绍：https://nvcenter.cc/intro
- 公开模型验真记录：https://nvcenter.cc/checks
- 公开模型比价榜：https://nvcenter.cc/leaderboard
- AI 群管机器人指南：https://nvcenter.cc/guide/aibot
- 两步验证工具（纯浏览器计算，不上传）：https://nvcenter.cc/tools/2fa
- Claude KYC 自助工具与 API 文档：https://nvcenter.cc/tools/kyc · https://nvcenter.cc/tools/kyc/api
- Telegram 机器人：https://t.me/NerverCenter_bot

## English

<p align="center">
  <img src="docs/images/hero-en.jpg" alt="NerveCenter home page in English: the headline “Every AI relay account, one nerve center” next to a console preview with sample data showing total balance, channels, keys, and each site's ratio, balance and status">
</p>

NerveCenter brings your accounts on many **new-api** and **sub2api** relay panels (中转站) into one console — alongside a full suite for **model authenticity verification**, **Claude thinking-signature forensics**, **zero-injection testing**, **Telegram group broadcasts**, and **AI group moderation**.

### Release timeline

See [CHANGELOG.md](CHANGELOG.md) for the full history.

- **2026-12-10** — Signature Trace anti-spoofing upgrade: payload-fingerprint deduplication (catching timestamp-rewriting relays), protobuf envelope structure anomaly checks, and two-probe cryptographic thinking-text binding verification.
- **2026-12-09** — AI Moderation Bot anti-false-positive engine (Bayes prior/damping overhaul + LLM second-opinion confirmation + one-click correction learning) and full `max_tokens` ladder for 3D visual verification.
- **2026-12-08** — Interactive **3D Sakura Shrine visual benchmark lab**, Request ID provenance checks, live in-progress report viewing & cancellation, rotating local sample bank for Zero-Injection testing, and self-service Claude KYC web/bot/API tools.
- **2026-11** — Standalone **Signature Trace (`/sigtrace`)**, **AI Moderation Bot (`/aibot`)**, **GPT Account Toolbox (`/tools/gpt`)**, and third wave of Model Verification checks.
- **2026-10-31** — Launched **Model Verification (`/verify`, `/checks`)** and **Zero-Injection Testing (`/leaktest`)**.
- **2026-10-26 – 29** — Public **Model Price Leaderboard (`/leaderboard`)**, **Telegram Group Broadcasts (`/broadcasts`)**, live USDT/CNY rates in `@NerverCenter_bot`, and visible Cloud Browser sessions for Turnstile panels.
- **2026-10-22 – 24** — Core multi-panel console for new-api & sub2api, F12 / extension / cloud-browser onboarding, envelope encryption, audit logs, and offline browser 2FA tool.

### Multi-site overview, ratios & alerts

- Total balance, today's and 7-day spend, spend and balance trends, top models, and a "needs attention" queue across every channel.
- Manage upstream API keys without signing in to each panel; filter by channel, platform, status and group; export usage logs as CSV or NDJSON.
- Standardised per-1M-token prices with your actual group ratios, automated ratio/model change timelines, zero-cost panel health metrics, workspace & public [model price leaderboard](https://nvcenter.cc/leaderboard), and instant alerts via in-app inbox, Telegram, group broadcasts, or HMAC-SHA256 webhooks.

### Model verification, signature trace & zero-injection testing

- **Model Verification (`/verify`, `/checks`)**: 50+ checks spanning Anthropic-native parameter rules, tokenizer generation billing, Request ID format, server-side tool anti-spoofing (code execution & web search), safety alignment, reasoning, structured output, multimodal, long context, caching, and an optional **interactive 3D Sakura Shrine visual benchmark**.
- **Signature Trace (`/sigtrace`)**: Live probing and offline protobuf decoding for Claude thinking signatures (v2 & v4), detecting reused signatures, timestamp-rewritten payloads, malformed forged envelopes, and failed cryptographic text-binding checks.
- **Zero-Injection Testing (`/leaktest`)**: Synthesised multi-turn probes to uncover hidden prompt injection, cache anomalies, and billing discrepancies, backed by both a rotating local sample bank and official reference mode.

### Claude KYC extraction, generation & API

Self-service Claude Persona KYC tooling across **web**, **Telegram bot**, and **REST API** ([nvcenter.cc/tools/kyc](https://nvcenter.cc/tools/kyc) · [API docs](https://nvcenter.cc/tools/kyc/api)):

- **Free extraction & status check**: Extract active Persona verification URLs (`inquiry_url` / `inquiry_id`, expiry, account email, current outcome) from a `sessionKey` for free via web or API, with optional custom proxy or built-in server proxy pool.
- **Automated KYC link generation**: Generate verification links for accounts that have not yet triggered KYC, via:
  - **Signed-out web retail CDK (`KYC-…`)** submission;
  - **Telegram bot** submission through [@NerverCenter_bot](https://t.me/NerverCenter_bot);
  - **Instant self-service API (`kyck_…`)**: Registered users can provision an API key immediately without manual approval, top up generation quota with API CDKs (`KAPI-…`), and integrate `extract`, `status`, `pay`, and `records/{id}` endpoints.
- **Transparent live stats**: Public masked counters (all-time, today, 24h) and recent activity feed by source (web, retail CDK, Telegram bot, API).

### Telegram bot, AI moderation & utility toolbox

- [@NerverCenter_bot](https://t.me/NerverCenter_bot) provides mobile console management, live USDT/CNY quotes, automated **group broadcasts**, Claude KYC retail submission, and an **AI group moderation bot** (`/guide/aibot`) combining fingerprints, local Bayes learning, and LLM verification.
- Built-in utilities include the offline browser **2FA authenticator** (`/tools/2fa`) and **GPT account toolbox** (`/tools/gpt`).

### Connecting a panel & security

- Connect via **F12 copy (default)**, **NerveCenter Connector browser extension**, or **disposable Cloud Browser** (with visible Turnstile support).
- Envelope encryption (per-credential AES-256-GCM data keys), argon2id password hashing, TOTP two-step verification with recovery codes, scoped personal API tokens (`nct_…`), team workspaces, and pre-response audit logging.

Full details: [docs/product-intro.en.md](docs/product-intro.en.md) (English) · [docs/product-intro.zh.md](docs/product-intro.zh.md) (中文) · [CHANGELOG.md](CHANGELOG.md) · https://nvcenter.cc/intro

This repository holds only the product introduction, changelog, screenshots of the site and a small excerpt of the web front end, for reference. It isn't the full source and doesn't build on its own. NerveCenter is a closed-source service: https://nvcenter.cc

## 版权 / Copyright

© NerveCenter. 保留所有权利。本仓库代码仅供展示，未授予开源许可。详见 [LICENSE](LICENSE)。

All rights reserved. The code here is shown for reference only; no open-source licence is granted. See [LICENSE](LICENSE).
