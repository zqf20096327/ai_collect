# 免费资源核验库 · Verified Free API Resources

> 免费 LLM API / 免费额度资源库，带每日探活状态与注册门槛结构化字段（免手机 / 免绑卡）。
> Free-tier API resources with liveness checks and structured signup-requirement fields.
>
> 免费额度到期提醒：Telegram 频道「NexusAI」[@wzrjjl](https://t.me/wzrjjl)，每天核免费额度与限免到期，写清截止、门槛、绑卡冻结。

## 定位 / What this is

现有免费 API 清单只告诉你「有这家」，不告诉你「还活着吗、要不要绑卡、要不要手机号」。
本库每条资源带：免费额度、免手机、免绑卡、注册门槛、探活状态、最后核验时间、来源链接。
查不到的字段标 `unknown`，绝不编造。

Existing lists tell you a provider exists. This database also tells you whether its
site is alive today, whether signup needs a phone or a card, and when it was last verified.
Unknown fields are marked `unknown`, never guessed.

## 数据 / Data

- `data.json` — 机器可读全量数据（entries 数组，字段见下）
- `status.json` — 最近一次探活结果
- 种子数据来源：[awesome-free-llm-apis](https://github.com/mnfst/awesome-free-llm-apis)
  （CC0-1.0）整理 + 官网逐条引用，每条附 `source_url`。

字段：`name / category / site_url / api_base_url / free_quota / no_phone /
no_card / signup_requirement / source_url / evidence / evidence_note /
last_verified / probe_status`

## 核验方法 / Verification

`python3 probe.py` 对每条资源的官网做一次公开 HTTP GET：
遵守 robots.txt、请求间隔 ≥2 秒、不绕登录、不调用 API 接口、不用任何密钥。
记录状态码、响应时间、页面是否含免费额度关键词，结果写回 `status.json` 与 `data.json`。

Probing is a single public GET per homepage: robots-aware, ≥2s apart,
no login bypass, no API calls, no keys.


## 字段覆盖率（2026-12-28 核验，60 条）

| 字段 | 已证是 | 已证否 | unknown |
|---|---|---|---|
| 免手机 no_phone | 14 | 8（需手机/实名） | 38 |
| 免绑卡 no_card | 42 | 8（需绑卡） | 10 |

核验口径：逐条查官方定价页/注册页/文档/FAQ，结论附 `evidence`（URL+原文要点）；
公开页查不到的保持 unknown，不凭常识填、不注册实测。第三方清单口径与官方冲突时以官方为准
（例：SiliconFlow 免绑卡因无官方原文由 true 降为 unknown；Brave Search 免费额度官方明示须绑卡）。
GitHub Models 已于 2026-07-30 退役，条目标记 retired 保留作记录。

品类：LLM API 34、Search API 6、Hosting 5、Database 3、Vector Database 3、
Voice 2、Image 2、Web Scraping 2、Email 1、Embedding 1、Search/Reader 1。

## 状态徽章 / Badge

提供方可以在自己仓里挂状态徽章（shields.io 动态 JSON 或直接引用本库数据）：

```markdown
![free tier verified](https://img.shields.io/badge/free%20tier-verified-brightgreen)
```

正式徽章端点随 GitHub Pages 上线后提供 per-entry JSON。

## 提交新条目 / Contribute

提 Issue 或 PR，附：名称、官网、免费额度原文链接、是否免手机/免绑卡的证据链接。
没有证据的字段请写 unknown，维护者核验后合并。

## 声明 / Disclaimer

非官方项目，与所列厂商无关。免费额度随时可能变更，以官网为准；
探活「可用」只代表官网页面可达，不保证 API 额度未变。

## 特性 / Features

- 60 条免费资源逐条结构化：免费额度、免手机、免绑卡、注册门槛、探活状态、最后核验时间
- 每条结论附官方来源证据链接，查不到的字段标 `unknown`，不编造
- `data.json` 机器可读全量数据，`status.json` 最近一次探活结果
- `probe.py` 公开探活脚本：遵守 robots.txt、间隔 ≥2 秒、不绕登录、不用密钥

## 快速开始 / Quick Start

直接看数据：打开 `data.json`，按 `no_phone` / `no_card` / `category` 字段筛选。

自己跑探活（Python 3，无第三方依赖）：

```bash
git clone https://github.com/xwdeshenghuo/verified-free-apis.git
cd verified-free-apis
python3 probe.py
```

探活结果写回 `status.json` 与 `data.json` 的 `probe_status` 字段。

## 许可证 / License

MIT，见 [LICENSE](LICENSE)。种子数据整理自 awesome-free-llm-apis（CC0-1.0）并逐条附官网引用。

## 每日更新提醒

免费额度到期与AI订阅价格变动,同步发在Telegram频道 NexusAI:https://t.me/wzrjjl
开源工具精选 Nexus Tools:https://t.me/OpenSourceBrief ｜ 实测 Nexus Labs:https://t.me/AIShengzhang

<!-- BEGIN FREE-QUOTAS -->
## 免费额度清单（自动生成，2026-12-28）

共 60 条：有效 55、待复核 4、已失效 1。自动化只标失效/待复核，不改额度数字；额度以官方来源为准。

| 名称 | 免费额度 | 条件 | 核验日 | 到期日 | 状态 | 来源 |
|---|---|---|---|---|---|---|
| Aion Labs | Permanent free tier. API access requires verifying a payment card, which is never charged. 15 RPM, 20K tokens/day. Specialized for roleplay and storytelling. | 免手机；需绑卡/验卡 | 2026-12-27 | — | 有效 | [来源](https://github.com/mnfst/awesome-free-llm-apis) |
| Cohere | Free "Trial" API key, no credit card. 1,000 API calls/month. Non-commercial use only. | 免手机；免绑卡 | 2026-12-27 | — | 有效 | [来源](https://github.com/mnfst/awesome-free-llm-apis) |
| Google Gemini | Free tier, no credit card. Free-tier prompts may be used by Google to improve products. [^1] | 免绑卡 | 2026-12-27 | — | 有效 | [来源](https://github.com/mnfst/awesome-free-llm-apis) |
| Z AI (Zhipu AI) | Permanent free models, no credit card required. [^12] | 需手机/实名；免绑卡 | 2026-12-27 | — | 有效 | [来源](https://github.com/mnfst/awesome-free-llm-apis) |
| AxForge | Permanent free tier: 3M tokens every 30 days, shared across models, after a card check (nothing charged). Open models hosted in the EU (Stockholm, Sweden). OpenAI SDK-compatible. [^16] | 需绑卡/验卡 | 2026-12-27 | — | 有效 | [来源](https://github.com/mnfst/awesome-free-llm-apis) |
| CLōD | Permanent free tier, no credit card: 50 requests and 200K tokens per day, shared across the free text models. Open models hosted on CLōD's own infrastructure. OpenAI SDK-compatible. [^20] | 免绑卡 | 2026-12-27 | — | 待复核 | [来源](https://github.com/mnfst/awesome-free-llm-apis) |
| Cloudflare Workers AI | 10,000 Neurons/day free, no credit card required. 60+ models available on the free tier. [^11] | 免手机；免绑卡 | 2026-12-27 | — | 有效 | [来源](https://github.com/mnfst/awesome-free-llm-apis) |
| Gonka Broker | Permanent free tier, no credit card required; phone verification required. ~1M tokens/month (shared, varies by model), resets monthly. Model lineup rotates with network governance — live list at /v1/models. [^14] | 需手机/实名；免绑卡 | 2026-12-27 | — | 待复核 | [来源](https://github.com/mnfst/awesome-free-llm-apis) |
| Groq | Free tier, no credit card. Ultra-fast LPU inference. [^2] | 免绑卡 | 2026-12-27 | — | 有效 | [来源](https://github.com/mnfst/awesome-free-llm-apis) |
| Inpherio | Permanent free tier, no credit card: an account with a verified email and two-factor sign-in (2FA) can call the models marked Free*, up to 25 free calls a day across them. A UK marketplace where independent hosts serve open models on their own GPUs and Macs. OpenAI SDK-compatible. [^18] | 免手机；免绑卡 | 2026-12-27 | — | 有效 | [来源](https://github.com/mnfst/awesome-free-llm-apis) |
| Kilo Code | Free models with no credit card and no API key required. `kilo-auto/free` auto-router dynamically routes to models in the free pool. [^5] | 免手机；免绑卡 | 2026-12-27 | — | 有效 | [来源](https://github.com/mnfst/awesome-free-llm-apis) |
| LLM7.io | API gateway whose `turbo` models answer with no key and no account. LLM7 no longer documents this free access or its limits, so it can end without notice. [^10] | unknown | 2026-12-27 | — | 有效 | [来源](https://github.com/mnfst/awesome-free-llm-apis) |
| ModelScope | Free API-Inference for registered users. Requires Alibaba Cloud account binding + real-name verification. [^6] | 需手机/实名；免绑卡 | 2026-12-27 | — | 有效 | [来源](https://github.com/mnfst/awesome-free-llm-apis) |
| NVIDIA NIM | Free with NVIDIA Developer Program membership. 100+ models. Rate-limited per model. [^15] | 免绑卡 | 2026-12-27 | — | 有效 | [来源](https://github.com/mnfst/awesome-free-llm-apis) |
| OpenRouter | 17 free models (marked with `:free` suffix). OpenAI SDK-compatible. [^4] | 免绑卡 | 2026-12-27 | — | 有效 | [来源](https://github.com/mnfst/awesome-free-llm-apis) |
| OVHcloud AI Endpoints | Free anonymous tier (no API key, no signup): 2 RPM per IP per model. 20+ open-weight models hosted in EU. OpenAI SDK-compatible. [^7] | 免手机；免绑卡 | 2026-12-27 | — | 有效 | [来源](https://github.com/mnfst/awesome-free-llm-apis) |
| Runcrate | Free usage on five open models with a GitHub sign-in, no credit card required (the no-card free usage applies to GitHub sign-ins only; a Google sign-up needs a card on file). One allowance per GitHub account at least 30 days old, limited per week (resets every Monday). [^17] | 免手机；免绑卡 | 2026-12-27 | — | 待复核 | [来源](https://github.com/mnfst/awesome-free-llm-apis) |
| SiliconFlow | Permanently free models, no credit card required. Identity verification required. 100+ models in the catalog, most of them paid. [^9] | 需手机/实名 | 2026-12-27 | — | 有效 | [来源](https://github.com/mnfst/awesome-free-llm-apis) |
| Vaaya | Permanent free tier, no credit card. 200,000 tokens/day and 30 RPM per account on open-weight models, plus 1,000,000 embedding tokens/day. Sign-up needs a GitHub account at least 90 days old. [^19] | 免绑卡 | 2026-12-27 | — | 有效 | [来源](https://github.com/mnfst/awesome-free-llm-apis) |
| Mistral AI | unknown（以官网定价/额度页为准，待人工核验） | 需绑卡/验卡 | 2026-12-27 | — | 有效 | [来源](https://mistral.ai/pricing) |
| Cerebras | unknown（以官网定价/额度页为准，待人工核验） | 需绑卡/验卡 | 2026-12-27 | — | 有效 | [来源](https://www.cerebras.ai/inference) |
| SambaNova | unknown（以官网定价/额度页为准，待人工核验） | 免绑卡 | 2026-12-27 | — | 有效 | [来源](https://sambanova.ai/pricing) |
| Hugging Face Inference | unknown（以官网定价/额度页为准，待人工核验） | 需绑卡/验卡 | 2026-12-27 | — | 有效 | [来源](https://huggingface.co/docs/inference-providers/pricing) |
| GitHub Models | unknown（以官网定价/额度页为准，待人工核验） | 服务已于2026-07-30退役（官方文档） | 2026-12-27 | — | 已失效 | [来源](https://github.com/marketplace/models) |
| Pollinations | unknown（以官网定价/额度页为准，待人工核验） | 免手机；免绑卡 | 2026-12-27 | — | 有效 | [来源](https://pollinations.ai) |
| Tavily | unknown（以官网定价/额度页为准，待人工核验） | 免绑卡 | 2026-12-27 | — | 有效 | [来源](https://tavily.com/pricing) |
| Brave Search API | unknown（以官网定价/额度页为准，待人工核验） | 免手机；需绑卡/验卡 | 2026-12-27 | — | 有效 | [来源](https://brave.com/search/api/) |
| Exa | unknown（以官网定价/额度页为准，待人工核验） | 免绑卡 | 2026-12-27 | — | 有效 | [来源](https://exa.ai/pricing) |
| Jina AI | unknown（以官网定价/额度页为准，待人工核验） | unknown | 2026-12-27 | — | 有效 | [来源](https://jina.ai/reader) |
| 阿里云百炼 | unknown（以官网定价/额度页为准，待人工核验） | 免绑卡 | 2026-12-27 | — | 有效 | [来源](https://help.aliyun.com/zh/model-studio/billing-for-model-studio) |
| 百度千帆 | unknown（以官网定价/额度页为准，待人工核验） | 需手机/实名 | 2026-12-27 | — | 有效 | [来源](https://cloud.baidu.com/product/wenxinworkshop) |
| 火山方舟 | unknown（以官网定价/额度页为准，待人工核验） | 免绑卡 | 2026-12-27 | — | 有效 | [来源](https://www.volcengine.com/product/ark) |
| 腾讯混元 | unknown（以官网定价/额度页为准，待人工核验） | 需手机/实名；免绑卡 | 2026-12-27 | — | 有效 | [来源](https://cloud.tencent.com/product/hunyuan) |
| 阶跃星辰 StepFun | unknown（以官网定价/额度页为准，待人工核验） | 需手机/实名 | 2026-12-27 | — | 有效 | [来源](https://platform.stepfun.com/docs) |
| MiniMax | unknown（以官网定价/额度页为准，待人工核验） | 需手机/实名 | 2026-12-27 | — | 有效 | [来源](https://platform.minimaxi.com/document/Price) |
| Cloudflare Pages | Free计划：500次构建/月、单站至多20,000文件（官方limits文档） | 免绑卡 | 2026-12-27 | — | 有效 | [来源](https://developers.cloudflare.com/pages/platform/limits) |
| Vercel | Hobby免费：100GB Fast Data Transfer/月、1M CDN请求/月、1M Function调用/月等，超限封顶不可加购 | unknown | 2026-12-27 | — | 待复核 | [来源](https://vercel.com/pricing) |
| Netlify | Free $0 forever：300 credits/月硬上限（生产部署15 credits/次），用尽项目暂停 | 免绑卡 | 2026-12-27 | — | 有效 | [来源](https://www.netlify.com/pricing/) |
| Render | 每workspace 750免费实例小时/月；免费Postgres创建30天后过期 | 免绑卡 | 2026-12-27 | — | 有效 | [来源](https://render.com/docs/free) |
| Modal | Starter $0：$30/月计算额度（GPU/CPU/内存），另有存储与出站额度 | 需绑卡/验卡 | 2026-12-27 | — | 有效 | [来源](https://modal.com/resources/best-free-llm-apis-open-weight-models) |
| Supabase | Free $0/月：500MB数据库、2个活跃项目、50,000 MAU、5GB出站、1GB文件存储；1周不活跃暂停 | 免绑卡 | 2026-12-27 | — | 有效 | [来源](https://supabase.com/docs/guides/platform/billing-faq) |
| Neon | Free $0永久：至多100项目，每项目100 CU-hours/月、1GB存储（全账号20GB）、5GB传输/月 | 免绑卡；可免账号试用（Claimable，72小时内认领） | 2026-12-27 | — | 有效 | [来源](https://neon.com/pricing) |
| Upstash | Redis Free $0：250MB数据、500K命令/月、10GB带宽/月、1个数据库 | 免手机；免绑卡；可免注册（POST start-redis，3天未认领删除） | 2026-12-27 | — | 有效 | [来源](https://upstash.com/docs/redis/overall/billing) |
| Resend | Free：3,000封/月（100封/天）、1,000联系人 | 免绑卡 | 2026-12-27 | — | 有效 | [来源](https://resend.com/docs/knowledge-base/what-is-resend-pricing) |
| Deepgram | 新账号$200免费额度（不过期，约43,000分钟Nova-3转写） | 免绑卡 | 2026-12-27 | — | 有效 | [来源](https://deepgram.com/pricing) |
| AssemblyAI | 新账号$50免费额度（STT/TTS等，不过期；LLM Gateway不含） | 免绑卡 | 2026-12-27 | — | 有效 | [来源](https://www.assemblyai.com/docs/billing-and-pricing) |
| fal.ai | 部分在线工具免费运行（free runs，免账号试用、下载需免费账号）；API免费额度官方未明示 | 免手机；免绑卡；工具免账号试用 | 2026-12-27 | — | 有效 | [来源](https://fal.ai/tools/image-upscaler) |
| Replicate | Try for Free合集模型：建号后可免购额度限次运行（次数未公布），超限需绑卡购额度 | 免绑卡；需注册账号 | 2026-12-27 | — | 有效 | [来源](https://replicate.com/collections/try-for-free) |
| Together AI | unknown（官方未见免费额度明示；按量付费） | 免绑卡 | 2026-12-27 | — | 有效 | [来源](https://www.together.ai/lp/model/deepseek-4-1-flash) |
| Fireworks AI | 新账号$1免费额度（官方对比文口径）；免费训练层另计 | 免绑卡 | 2026-12-27 | — | 有效 | [来源](https://fireworks.ai/blog/best-llm-api-providers) |
| DeepInfra | 新账号$1免费额度（官方对比文口径） | unknown | 2026-12-27 | — | 有效 | [来源](https://deepinfra.com/blog/best-inference-apis-for-ai-agents) |
| Voyage AI | 每账号首200M tokens免费（voyage-4系列/多模态/rerank-3等；finance/law为50M） | unknown | 2026-12-27 | — | 有效 | [来源](https://docs.voyageai.com/docs/pricing) |
| Pinecone | Starter免费：2GB存储、2M write units、1M read units/月（AWS us-east-1） | 免绑卡 | 2026-12-27 | — | 有效 | [来源](https://www.pinecone.io/pinecone-answers/) |
| Qdrant Cloud | Free Tier永久：单节点0.5vCPU/1GB RAM/4GB磁盘；1周不活跃暂停、4周删除 | 免手机；需绑卡/验卡；邮箱/Google/GitHub注册，建免费集群须绑卡（不扣费） | 2026-12-27 | — | 有效 | [来源](https://qdrant.tech/pricing/) |
| Weaviate Cloud | Free永久：1数据库/用户、100,000对象、1GB内存/10GB磁盘、Embeddings 2,000请求/天、Query Agent 1,000请求/月 | 免绑卡 | 2026-12-27 | — | 有效 | [来源](https://weaviate.io/pricing.html) |
| Algolia | Free Plan：10K搜索请求/月、50K records、5K推荐请求/月、5K crawls/月 | 免绑卡 | 2026-12-27 | — | 有效 | [来源](https://www.algolia.com/pricing/free-plan) |
| Meilisearch Cloud | Cloud 14天免费试用（之后$20/月起）；开源版自托管永久免费 | 免绑卡 | 2026-12-27 | — | 有效 | [来源](https://www.meilisearch.com/pricing) |
| Typesense Cloud | 一次性免费层：首720节点小时+10GB带宽（账号终身一次，不月续） | 免手机；免绑卡；可免账号建免费集群（MCP路径，未认领72小时删除） | 2026-12-27 | — | 有效 | [来源](https://cloud-help.typesense.org/article/how-does-the-free-tier-work) |
| Firecrawl | Free：1,000 credits/月（约1,000页或500次搜索），月刷新不结转；另有免key层（按IP日限） | 免手机；免绑卡；可免账号免key（keyless层） | 2026-12-27 | — | 有效 | [来源](https://www.firecrawl.dev/pricing) |
| Browserbase | Free $0：1浏览器小时/月、3并发、1,000 Search调用/月 | 免绑卡 | 2026-12-27 | — | 有效 | [来源](https://docs.browserbase.com/account/billing/plans) |

<!-- END FREE-QUOTAS -->
