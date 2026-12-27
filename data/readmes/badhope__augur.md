# Augur · 传统文化研究与问事会诊平台

> 先算事实，再谈选择。

[![CI](https://github.com/badhope/augur/actions/workflows/ci.yml/badge.svg)](https://github.com/badhope/augur/actions/workflows/ci.yml)
[![Version](https://img.shields.io/badge/version-0.12.0-c0392b)](https://github.com/badhope/augur/releases/tag/v0.12.0)
[![License](https://img.shields.io/badge/license-MIT-2c6e49)](LICENSE)
[![Nuxt](https://img.shields.io/badge/Nuxt-4.x-00DC82)](https://nuxt.com)
[![Mastra](https://img.shields.io/badge/Agent-Mastra-111827)](https://mastra.ai)
[![StarBridge 星桥 · 本站帮点](https://starbridge.badhope.top/badge/5.svg)](https://starbridge.badhope.top/p/badhope/augur)

**当前版本：** `0.12.0` · **运行环境：** Node.js ≥ 22.5 · **当前状态：** 已上线（https://augur.badhope.top）

Augur 是一个**独立 Web 平台**。名字取自古罗马的“观兆者、占卜师”，对应观象问事、先算事实的定位。平台以传统文化研究为底座：

- 用确定性程序排 **子平八字、紫微斗数、梅花易数**，盘面事实由本地内核计算，不经过模型；
- 每次问事由两位不同门派的先生各自按本门盘面与方法论独立作答，保留**分歧、缺盘说明与可核引文**；
- 报告中的可验证断言自动进入**应验簿**，到期由用户回填，长期形成公开榜单；
- 收录 **12 部公版古籍全文（约 187 万字）**，支持繁简归一检索、章节阅读与引文回原文核对；
- 建有 **可回查的知识库（13 条术语词条、6 大分类）**：白话解释、三点要点、常见误读与古籍原文；
- AI 会诊（Mastra）只是**可替换的补充模块**（`apps/agent`）；未配置模型密钥时，全站依靠本地规则、历法干支与古籍检索照常运行；
- **默认离线可用**：问时干支五行、排盘、梅花体用、签文与古籍引文全部由本机确定性算法给出；
- **引必有用**：只列本次盘面或本门方法论实际用到的原文；用不到的不挂名、不凑数，没有匹配时整段引文隐藏；
- **数据可携带、账号可注销**：个人中心「数据与隐私」可把账号名下的出生档案、问事报告与追问、应验记录、票选与已存盘面导出为 JSON；注销需勾选知晓并输入确认口令「注销我的账号」，事务内清理名下数据、分享链接与登录凭据，写脱敏审计日志；
- **书架云端同步、章节可划线记笔记**：匿名时书架仅存本机；登录后自动把本机匿名收藏与阅读进度合并上云，跨设备同步。章节页拖选原文即可划线或写笔记（鎏金 / 青玉 / 朱砂三色，单条 500 字、每章 100 条），支持点击改色改笔记、二次确认删除与本章笔记面板跳转；搜索高亮与划线可叠加，笔记加密保存、仅本人可见并纳入数据导出与注销；
- **玄穹观星台视觉**：玄黑夜空、鎏金铜环、朱砂日食与青玉云气；首页主视觉为实时 Three.js WebGL 观星台场景（7 层铭文铜环、太极日食核心、观星台、云海星河与灵气带）；v0.5.0 接入 2048px 古铜/青石 PBR 贴图（albedo + bump + roughness）、2048×1024 星云全景与 PMREM 环境反射，并加入悬灯单摆、引力微粒、灵气带波动、流星、拖拽观星与点击共振；v0.12.0 起按设备能力自动分档：低端手机 / 省流模式进入独立轻量 WebGL 档（低面数几何、半分辨率程序化贴图、1x DPR、约 30fps、不加载高清全景与 PBR 大图，仍有完整可交互浑天仪），运行期帧率低于约 26fps 自动降档；无 WebGL / 减少动态偏好（优先）/ 上下文丢失时回退到新场景实拍图；
- **阅读与导航**：顶部四组下拉导航 + 频道内二级栏 + 移动端抽屉；`/` 或 `⌘K` 全站速查；典籍检索定位、命中计数与字号记忆；公共内容页 SWR 缓存、静态资源分级缓存与认证预热。

### 版本沿革（近期）

- **v0.3.1**：首页主视觉只保留真实 WebGL 观星台场景，移除旧静态海报与旧星盘节点，刷新不再新旧同屏。
- **v0.3.2 – v0.3.4**：修复访客反馈「提交的问题回答不了」：补全是非题与「要不要」识别；缺盘席改为回指问题、说明无法排盘、引用本门总纲，不再随机抽取通用句。
- **v0.4.0**：全仓代码审计与大扫除。移除旧「共鸣断语池」引擎、旧工具注册表、旧 localStorage 竞技场、旧 HTML 报告器、旧 CLI/MCP 运行时；清理未消费导出、冗余依赖与 190 余条死 CSS 规则；统一共享领域契约；补齐两师会诊文案与文档。
- **v0.5.0**：继续深挖观星台与产品功能。新增 2048px 古铜（albedo / bump / roughness）与青石（albedo / bump）高清 PBR 贴图、2048×1024 无缝星云全景并烘成环境反射；新增檐角悬灯单摆、中心引力环绕微粒、灵气带波动、偶发流星、弹簧阻尼相机 / 环组、拖拽轨道视差与点击「星盘共鸣」脉冲；补自适应降载、加载失败回退与桌面/移动动效验收；新增 `docs/PRODUCT-AUDIT.md` 记录模块能力现状与优先级路线。
- **v0.6.0**：补齐 P1 两项。**同一盘追问**：报告页新增「还有一层没问清？」区，沿用原报告生辰、盘面与两位先生，只换问题、不重排，每份报告最多 3 次；完整问答加密存入新表 `reading_followups`（不进公开分享与应验簿，只读查看时隐藏表单）；新增 `GET/POST /api/readings/:id/followups`，继续走安全网关与确定性读象。**应验提醒**：新增轻量 `GET /api/ledger/summary`，导航「手记」显示红点，应验簿菜单项与移动抽屉显示「N 条近 7 天到期 / 已逾期」。
- **v0.7.0**：**观星台历法联动**：核心历法快照新增当前节气、下一节气与交节时间；首页观星台右侧新增今日天文历法 HUD（节气、四柱、日主五行、农历与下一节气），3D 轮廓光随当日日主五行微调；交互提示并入 HUD。**古籍书架**：典籍阅览室新增本机「我的书架」——收藏书目与最近阅读进度，章节页可一键收藏，继续阅读直达上次章节；纯本地存储，不上传服务端。
- **v0.8.0**：**排盘时间轴与合盘对比**。八字结果新增「九步大运 × 十年流年」时间轴：大运节点可点选，当前大运/流年高亮，流年标干支与日主十神；紫微新增「十二宫大限」时间轴，按年龄排序并可联动高亮命盘宫位。排盘工作台新增「合盘对比」页签与导航入口：八字合盘并排日主生克、四柱十神、同柱地支合冲害与五行计数差；紫微合盘并排命身宫、五行局、四化落宫与十二宫主星；只列结构，不做合婚评分或吉凶判断。
- **v0.9.0**：**报告分享长图**。报告页与只读分享页新增「生成分享长图」：纯 Canvas 在本地绘制 1080px 玄穹夜空长图——问题、盘面摘要、两师断语与行动建议、可验证断言、古籍引文、站点署名与典籍回查入口；只读取白名单字段，不含出生日期、时刻、经度与档案姓名；弹窗预览可保存 PNG，Esc 或点击遮罩关闭。
- **v0.10.0**：**个人数据导出与账号注销**。个人中心新增「数据与隐私」：一键导出账号名下的出生档案、问事报告与追问（含盘面、两师回答、引文与分享状态）、应验记录、票选与已存盘面为 JSON 数据包（只导出当前登录账号，文件含解密后的自有内容）；注销账号需勾选知晓并输入确认口令「注销我的账号」，事务内清除账号名下数据、只读分享、会话与登录凭据，写脱敏审计日志（仅用户哈希与删除计数）；管理员 / 站长账号受保护不可在站内注销；注销后旧会话、旧密码与旧分享链接失效，当前设备未绑定账号的匿名记录保留。
- **v0.11.0**：**书架云端同步与章节划线笔记**。匿名时书架仍仅存本机 localStorage；登录后自动把本机匿名收藏与最近阅读和云端合并迁移（收藏并集、进度取较新），此后改动静默 350ms 防抖上传，换设备/刷新以云端为准，同步失败保留本机可重试，登出清理本机账号缓存。章节阅读页新增拖选划线/写笔记：桌面浮层与手机底部选区浮条、三色划线（鎏金/青玉/朱砂）、仅划线或写笔记弹窗与字数计数；点击划线可查看、改色、改笔记与二次确认删除；工具栏「笔记 N」抽屉汇总本章划线并支持跳转定位；搜索命中与划线同屏叠加。服务端新增 `library_shelves` 与 `chapter_annotations`（payload AES-256-GCM 加密），校验偏移与原文一致、重叠返回 409、每章 100 条上限；导出与注销已覆盖书架与划线笔记。
- **v0.12.0**：**观星台移动端轻量 WebGL 档与帧率自动降档**。新增 `heroQuality` 设备能力判断：数据节省模式、`deviceMemory ≤ 4GB`、`hardwareConcurrency ≤ 4`，以及未知内存的小屏触屏设备（核心数 ≤ 6）直接进入轻量档；轻量档使用低面数几何（环带 48 段、台座 32 段、星点 420、轨道微粒 32、山脉采样减半）、半分辨率程序化底纹与星云天穹（不再加载 6 张 2048px PBR/全景大图，不生成 PMREM 环境反射）、1x DPR 与约 30fps，并在每两帧更新一次微粒与灵气带；高画质档挂独立 rAF 帧率探针，2.2s 稳定期后按 30 帧窗口采样，平均帧间隔超过 38ms（约 26fps 以下）自动降为轻量渲染档（1x DPR、约 30fps、关闭环境反射、隐藏星系/星座/流星/部分云雾、隔帧更新）；`prefers-reduced-motion` 仍优先于所有分档直接回退 3D 场景实拍图。

当前版本：`0.12.0`。正式入口为 **https://augur.badhope.top**。应用与 SQLite 运行在腾讯云轻量应用服务器，香港节点做 TLS 终结与反向代理；域名直连腾讯云会被未备案拦截，因此不直接解析到源站。

---

## 功能地图

| 路由 | 说明 |
| --- | --- |
| `/` | 首页：WebGL 玄穹观星台（含今日节气 / 四柱 / 日主历法 HUD，随日主五行微调轮廓光）、问事入口、今日一卦、流程演示、三师与典籍文章入口 |
| `/divine` | 问事：填写问题、领域与可选生辰，可从已保存的加密出生档案带入；进入两师盲测会诊 |
| `/oracle` | 摇签小玩：16 支原创签文 + 梅花报数起卦，按问题主题与问法给出玄学口吻的「签落你事」与可行一步；娱乐向、不登录、不存记录 |
| `/reading/:id` | 报告：盘面速览、两师页签（断语 / 行动建议 / 可验断言 + 折叠盘面事实与古籍）、**同一盘追问（最多 3 次，仅自己可见）**、双栏引文、投票、AI 会诊补充；本人可生成或撤销只读分享链接，可导出脱敏分享长图 |
| `/s/:token` | 报告只读分享页：凭随机令牌阅读脱敏报告，不开放投票与修改；可导出脱敏分享长图 |
| `/chart` | 排盘工作台：八字 / 紫微 / 梅花，支持 `?tab=bazi\|ziwei\|meihua\|compare` 直达并保存、载入盘面；八字含大运流年时间轴、紫微含大限联动时间轴，合盘对比支持八字/紫微双盘结构并排 |
| `/library`、`/library/:book`、`/library/:book/:chapter` | 典籍阅览室：按子平 / 紫微 / 易占 / 三式 / 相法 / 医理六门分类，书目与全文检索双视图、引文定位与分章阅读；「我的书架」匿名只存本机，登录后云端同步收藏与最近阅读；章节页支持拖选三色划线、写笔记、本章笔记面板、编辑/删除与检索命中导航 |
| `/knowledge`、`/knowledge/:slug` | 知识库：13 条可回查词条、6 大分类、白话解释、三点要点、常见误读与古籍原文 |
| `/masters` | 三师介绍与公开榜单（ELO + 威尔逊下界，样本不足明确标注） |
| `/articles`、`/articles/:slug` | 方法论文章（7 篇原创，经内容门禁检查） |
| `/ledger` | 应验簿：应验率与逾期概览、近 7 天到期 / 逾期导航提醒角标、搜索、状态筛选、排序与命中 / 未中 / 说不清回填 |
| `/me` | 个人中心：问事记录筛选与只读分享管理、加密出生档案、统计与账号；「数据与隐私」支持导出 JSON 数据包（含云端书架与章节笔记）与注销账号（勾选 + 确认口令二次确认） |
| `/login` | 邮箱密码注册 / 登录（Better Auth） |
| `/admin` | 运营后台：用量、报告、安全命中、Agent harness 观测、用户搜索与角色管理、审计日志 |
| `/about` | 平台定位、流程、架构与边界声明 |
| `/robots.txt`、`/sitemap.xml` | 搜索引擎抓取规则与站点地图 |

---

## 技术架构

```
apps/web                 Nuxt 4 全栈（Vue 3 + Nitro）：SSR 页面 + /api 接口 + Better Auth
apps/agent               AI 会诊模块（Mastra Agent + Workflow + Hono），可独立部署与替换
packages/core            确定性内核：八字 / 紫微 / 梅花 / 历法 / 安全网关 / 古籍检索 / 两师读象
packages/shared          共享 Zod 契约、领域选项与知识库内容（单一来源）
packages/db              Drizzle ORM + better-sqlite3 数据模型与初始化
scripts                  check-content.mjs（内容门禁）、check-boundaries.mjs（边界门禁）
docs/PLATFORM.md         平台设计文档
```

关键边界：

1. **确定性内核与会诊层分离**：排盘、历法、安全网关、古籍检索都在 `@augur/core`；模型只整理补充，不能改盘或编引文。
2. **安全网关前置**：问事创建、Agent HTTP 入口、Mastra 工作流三处都调用 `checkSafety` / `isBlocking`；阻断级问题不排盘、不生成内容、不写断言，安全日志只存哈希与分级。
3. **敏感数据应用层加密**：出生信息、完整会诊报告、个人盘面使用 AES-256-GCM 加密入库（`AUGUR_ENCRYPTION_KEY`）。
4. **平台独立**：不引入 QQ / 微信 / 飞书 / Telegram / Discord 机器人渠道；不接国外社交登录；模型默认国内可选（DeepSeek 等）。
5. **面向用户文案为中文**；对外文案保持克制，不承诺「必应验」，不提供医疗、法律或投资结论。

### 核心代码速览（`packages/core/src`）

- `core/`：`bazi.ts`、`ziwei.ts`、`meihua.ts`、`gua.ts`、`ganzhi.ts`、`solarTime.ts`、`safety.ts` 等确定性算法；
- `engine/`：`understand.ts`（问题理解）、`voices.ts`（门派读象）、`advice.ts`（分领域行动建议）；
- `arena/readingFlow.ts`：唯一会诊入口 `composeBlindMatch`（安全网关 → 随机展示顺序 → 排盘 → 两师各自作答 → 领域边界提示）；
- `ai/offline.ts`、`ai/parse.ts`：本地模式回答与结构化断言 / 引文解析（只认 `[截止 YYYY-MM-DD]` 格式）；
- `data/corpus.ts`、`knowledge/retrieve.ts`：古籍语料加载、繁简检索与引文定位；
- `masters/registry.ts`：三位已启用先生（子平沈砚舟、梅花梅叟、紫微观星女史）与规划中门派的方法卡。

---

## 快速开始

环境要求：**Node.js ≥ 22.5**、npm ≥ 10。

```bash
# 1. 安装依赖（仓库在部分 npm 版本下普通 install 会触发 arborist edgesOut 错误）
npm install --legacy-peer-deps

# 2. 配置环境变量
cp .env.example .env
# 至少修改 BETTER_AUTH_SECRET、AUGUR_ENCRYPTION_KEY；生产环境不要使用示例值

# 3. 启动 Web（默认 http://127.0.0.1:3000）
npm run dev

# 4. 可选：启动 AI 会诊模块（默认 http://127.0.0.1:3100；未配模型也可启动）
npm run dev:agent
```

首次启动会自动创建 SQLite（WAL 模式、外键开启）、写入 7 篇原创文章种子，并注入语料读取器（`apps/web/public/corpus`）。

生产构建与启动：

```bash
npm run build          # 构建 apps/web + apps/agent
npm run start          # 启动 apps/web（读取 apps/web/.output）
node apps/agent/dist/server.mjs   # 可选：启动 Agent 构建产物
```

`apps/web` 默认读取仓库根 `.env`；数据库与语料路径可通过 `AUGUR_DB_PATH`、`AUGUR_PUBLIC_DIR` 覆盖。线上由 systemd 托管 `augur-web`（`127.0.0.1:3000`）与 `augur-agent`（`127.0.0.1:3100`），香港节点 Nginx 负责 HTTPS 与回源。详细设计见 [`docs/PLATFORM.md`](./docs/PLATFORM.md)。

---

## 环境变量

| 变量 | 作用 | 默认 / 说明 |
| --- | --- | --- |
| `BETTER_AUTH_SECRET` | Better Auth 会话签名密钥 | 生产必须设置 |
| `BETTER_AUTH_URL` | 站点访问地址 | `http://127.0.0.1:3000` |
| `AUGUR_ENCRYPTION_KEY` | 敏感字段 AES-256-GCM 密钥 | 未设置时回退到 `BETTER_AUTH_SECRET` |
| `AUGUR_DB_PATH` | SQLite 文件路径 | `<仓库根>/.data/augur.sqlite` |
| `AUGUR_PUBLIC_DIR` | 静态资源与语料目录 | `apps/web/public` |
| `AUGUR_ADMIN_EMAILS` | 管理员邮箱（逗号分隔） | 会话层自动提升为 admin |
| `AUGUR_AGENT_URL` | Web 调用 Agent 的地址 | 留空则 `/api/consult` 返回 503，平台仍用本地规则 |
| `AUGUR_AGENT_HOST` / `AUGUR_AGENT_PORT` | Agent 监听地址与端口 | `127.0.0.1` / `3100` |
| `NUXT_PUBLIC_SITE_URL` | 站点对外规范地址，用于 canonical、OG、sitemap 与 robots | `https://augur.badhope.top` |
| `AUGUR_AGENT_MODEL` | Mastra 模型标识 | 留空时有 `DEEPSEEK_API_KEY` 用 `deepseek/deepseek-chat`，否则纯本地规则 |
| `AUGUR_AGENT_BASE_URL` | OpenAI 兼容网关地址（填到 `/v1`） | 与 `AUGUR_AGENT_API_KEY` 搭配使用；配置后强制走 `/chat/completions` |
| `AUGUR_AGENT_API_KEY` | 网关分组令牌 | 也兼容 `OPENAI_API_KEY`；`AUGUR_` 变量优先 |
| `AUGUR_AGENT_TIMEOUT_MS` | 单次模型会诊总预算 | 默认 `75000`，范围 `5000–120000`；Web 代理额外多等 15 秒 |
| `AUGUR_AGENT_FALLBACK_MODELS` | 备用模型列表 | 逗号/空格分隔，按顺序回退，最多 4 个候选（含主模型）；未配置主模型时不启用 |
| `AUGUR_AGENT_ATTEMPT_TIMEOUT_MS` | 单候选尝试超时 | 不填时按候选数均分总预算；范围 `5000–60000` 且不超过总预算 |
| `AUGUR_AGENT_MAX_STEPS` | 单轮模型工具调用步数 | 默认 `3`，范围 `1–6` |
| `AUGUR_AGENT_METRICS_MAX` | 进程内 harness 观测保留条数 | 默认 `200`，范围 `10–2000`；不存问题原文与用户身份 |
| `DEEPSEEK_API_KEY` 等 | 模型供应商密钥 | 仅配置模型时需要 |

完整示例见 [`.env.example`](./.env.example)。

---

## 质量门禁与测试

```bash
npm run typecheck        # core / shared / db / agent / web 全部类型检查
npm run test             # core 214 + web 60 + agent 26（共 300 条）
npm run eval -w @augur/agent # Agent harness 离线评测 7 例：安全拦截、契约、超时/空返回回退、全失败降级
npm run check:content    # 文章内容门禁
npm run check:boundaries # 架构 / 安全 / 中文页面 / 版本号门禁
npm run check            # typecheck + boundaries + test + content + build 一条龙
```

- **内容门禁**：每篇正文汉字数 ≥ 900、至少 3 个二级标题、至少一段引用、禁用绝对承诺与恐吓词、必须包含可执行建议与边界说明，分类覆盖方法论 / 排盘 / 典籍 / 校准。
- **边界门禁**：`apps/web/app/**` 不得导入数据库、文件系统、加密模块、服务端 utils 或 `@augur/agent`；源码不得含常见密钥形态；问事 POST 必须经过 `createReading`，会诊入口必须经过 `checkSafety` / `isBlocking`；Agent 不得依赖 `@augur/db` / `better-sqlite3` / `drizzle-orm`；workspace 版本统一 `MAJOR.MINOR.PATCH`（当前 `0.6.0`）；公版语料至少 12 部、150 万字。

---

## AI 会诊模块（`apps/agent`）

`apps/agent` 是独立 Hono 服务，内置 Mastra，完全可选：

- `src/tools.ts`：4 个会诊辅助工具（八字、紫微、梅花、语料检索），只调用 `@augur/core` 确定性函数；`listConsultToolIds()` 供健康检查展示已注册工具；
- `src/agents.ts`：配置模型后创建 `augur-advisor` Agent，支持 OpenAI 兼容网关并强制 Chat Completions；`resolveAdvisorModelPlan` 解析主模型 + 备用模型（去重、最多 4 个），`resolveAttemptTimeoutMs` 按候选数均分总预算，`resolveAgentMaxSteps` 约束工具步数；
- `src/harness.ts`：`runAdvisorHarness` 按候选顺序尝试，每次带独立 AbortController 与超时，记录 `success / timeout / error / empty`；首个非空结果即返回；全部失败返回本地模式、`degraded: true`，不抛异常；
- `src/metrics.ts`：进程内环形观测（默认 200 条，不存问题原文与身份），聚合成功率、回退/降级、平均与 P95 耗时、模型与工具统计；
- `src/workflow.ts`：Mastra Workflow 三步：`prepare-consult`（安全网关、选两位先生、检索古籍）→ `compose-blind-match`（调用 `composeBlindMatch` 生成两师本地回答）→ `advisor-note`（配置模型时补充 3 条、150 字以内「会诊补充」，失败自动回退本地）；
- `src/evals.ts` / `src/eval.ts`：离线评测 7 例；
- HTTP：
  - `GET /health` → 版本、模式（`local` / `mastra`）、模型与候选列表、工具 ID、步数上限；
  - `GET /api/harness/metrics` → 聚合观测与模型计划；
  - `POST /api/consult` → 入参 `{ question, domain?, birth?, askedAt? }`，返回 `{ ok: true, data: { match, mode, model, passages, agentNote, engine, harness } }`；安全阻断返回 `422 SAFETY_BLOCK`。

Web 端 `/api/consult` 是可选代理：只有配置 `AUGUR_AGENT_URL` 才转发；Agent 不可用时明确提示「继续使用本地模式」，不影响主问事流程。报告页展示 `agentNote`、核对到的古籍片段与 harness 胶囊（整理用时、尝试次数、回退/降级、Token）；运营后台通过 `GET /api/admin/agent-harness` 读取观测。

---

## 数据库与管理员

- SQLite 默认位于 `.data/augur.sqlite`；schema 在 `packages/db/src/schema.ts`，幂等 DDL 在 `packages/db/src/client.ts`。
- Better Auth 表：`user`、`session`、`account`、`verification`；`user.role` 取值 `user / operator / admin / owner`。
- 提升管理员：`npm run promote-admin -w @augur/db -- you@example.com`，或将邮箱加入 `AUGUR_ADMIN_EMAILS`（会话层动态提升）。
- 后台 `/admin` 支持用户搜索、活跃统计与按权限调整角色：运营仅可查看；管理员可调整普通用户与运营；只有站长可授予管理员；受保护账号不可修改，每次调整写入审计日志；不提供删除用户或查看问事原文。
- 重置本地数据：停止服务后删除 `.data/augur.sqlite`（及 `-wal` / `-shm`），重新启动即可。

---

## 隐私与内容边界

- 匿名访客使用 `tj_vid` 安全 Cookie 关联本机记录；登录后问事历史与应验进度按「账号 + 当前设备」合并。
- 报告正文、应验断言、出生档案、已存盘面均加密存储；`/api/readings/:id` 只有本人账号、当前访客设备或管理员可读。
- 安全事件只记等级、分类与哈希，不存问题原文。
- 平台不承诺「必应验」「100% 准确」，不提供医疗诊断、法律意见、投资建议；涉及自伤 / 他伤的问题直接阻断并给出求助渠道（12356 等）。
- 所有术数内容仅供传统文化研究、阅读与个人反思，不能预测未来，也不替代专业意见。

---

## 相关文档

- [平台设计文档](./docs/PLATFORM.md)
- [产品深挖与功能路线](./docs/PRODUCT-AUDIT.md)
- [环境变量示例](./.env.example)
- [CI 工作流](./.github/workflows/ci.yml)
- [版本发布](https://github.com/badhope/augur/releases)
