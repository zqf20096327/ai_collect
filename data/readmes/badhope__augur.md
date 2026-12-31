<p align="center">
  <img src="docs/assets/brand/banner.svg" alt="Augur 观兆问事：传统文化研究与问事会诊平台" width="100%">
</p>

<p align="center">
  <strong>先算事实，再谈选择。</strong><br>
  以确定性排盘为事实底座的传统文化研究与问事会诊平台。
</p>

<p align="center">
  <a href="https://github.com/badhope/augur/actions/workflows/ci.yml"><img src="https://github.com/badhope/augur/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://github.com/badhope/augur/releases/tag/v2.5.3"><img src="https://img.shields.io/badge/version-2.5.3-c0392b" alt="version"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2c6e49" alt="license"></a>
  <img src="https://img.shields.io/badge/Nuxt-4.x-00DC82" alt="Nuxt 4">
  <img src="https://img.shields.io/badge/Agent-Mastra-111827" alt="Mastra">
  <a href="https://augur.badhope.top"><img src="https://img.shields.io/badge/online-augur.badhope.top-d8b36b" alt="online"></a>
</p>

**当前版本：** `v2.5.3` · **运行环境：** Node.js ≥ 22.5 · **在线入口：** <https://augur.badhope.top>

Augur 名字取自古罗马的「观兆者」。它把传统术数放回可核对、可讨论、可被证伪的位置：**盘面由确定性程序计算，观点由不同门派分别给出，引文逐字回到古籍原文，判断交给时间和应验簿检验。**

- **明暗双主题 + 实时 3D 观星台**：首次访问默认亮色「宣纸青岚」，顶部导航与移动抽屉可一键切换暗色「玄穹观星台」并记住偏好；两种主题都加载真实 Three.js 3D 观星台（亮色桌面为右侧宣纸渐隐舞台，平板/手机为 Hero 背景叠合层、标题紧贴观星台；手机相机把浑天仪放大并偏右上方凸显，宣纸渐隐集中在左侧文字区），不再用 2D 插画替代主视觉。
- **知识图谱 `/graph`**：把 14 条词条、12 部古籍、六师与 7 篇方法论文章连成关系网络（39 节点 / 94 条关系）；基于 AntV G6，支持力导向/环形/同心/网格布局、搜索高亮、类型筛选、缩放/全屏、节点详情与 `?node=` 深链分享。
- **确定性排盘**：子平八字、紫微斗数、梅花易数、奇门遁甲、大六壬与相法观察六套本地内核；真太阳时、节气月令、四柱十神、十二宫四化、本互变三卦、奇门九宫拆补定局、六壬四课三传与相法文字信号都不经过模型。
- **六师选对、两师独立会诊**：每次问事从六位先生中按问题、领域与日期稳定选两位（有生辰 15 对、无生辰 6 对，Web 与 Agent 共用同一配对函数），各自按本门盘面与方法论作答并排呈现分歧；未填生辰时只排梅花/奇门/六壬/相法可排之盘。
- **12 部古籍全文可核**：约 187 万字公版古籍，支持繁简归一检索、章节阅读、逐条引文回原文定位；速查面板 `⌘K` 可直接检索全文并高亮摘录。
- **知识库与方法论文章**：14 条可回查术语词条与 7 篇方法论文章，全部经过内容门禁。
- **应验簿与六师榜**：报告中的可验证断言自动进入应验簿，到期由本人回填；榜单使用 ELO + 威尔逊下界，小样本明确标注。
- **个人数据与隐私**：出生档案、报告、追问、盘面、云端书架、章节划线笔记均以 AES-256-GCM 加密存储；个人中心可导出完整 JSON 数据包，或用确认口令注销账号并事务清理数据。
- **重型应用的小工具**：全局回到顶部（滚动进度环）、章节/文章阅读进度条、图谱与词条一键复制链接、六师榜与知识库直达知识图谱；个人中心的报告分享收进可展开菜单，界面保持分级展开。
- **云端书架与笔记**：匿名书架仅存本机，登录后自动合并上云；章节页支持三色划线、写笔记、编辑与二次确认删除；`/library/notes` 跨书总览支持搜索、筛选、排序、导出 Markdown 与 1080px 摘录长图。
- **报告分享**：只读分享链接不含出生信息，支持离屏 HTML 模板 + `modern-screenshot` 生成脱敏长图；同一盘追问最多 3 次，加密保存且不进公开分享。
- **玄穹观星台 3D · 17 张高清 PBR 贴图、刚体物理与仿真环境**：首页实时 Three.js 场景（古铜铭文浑天仪、太极日食、观星台、双阁、云海星河、PMREM 环境反射）；首帧后异步升级 17 张高清贴图——古铜 albedo/bump/roughness/normal 法线、金饰 albedo/rough、木柱木纹、琉璃瓦、青苔铺地石板、宣纸灯笼、星云全景与云海 alpha 贴图；`cannon-es` 物理引擎驱动檐角悬灯单摆刚体、浑天仪飞轮角动量与双阁檐角铜风铃 `DistanceConstraint` 链（点击共振同步施力，轻量档回退解析风摆）；天穹大气 shader 极光/高层云缓慢流动，多层仿真云海漂移、远景孔明灯升空、山腰萤火浮尘游走；按设备能力分 `ultra / high / lite` 三档（超清 HDR Bloom + 2048 实时软阴影 + 2x DPR；高画质 1024 阴影 + 全量贴图 + 物理；轻量低模 30fps），运行期帧率不足按 `ultra → high → lite` 自动降档，无 WebGL / 减少动态偏好回退 3D 实拍图。
- **AI 流式会诊**：报告页进入后自动触发独立 Mastra Agent，完整读取问题与追问上下文（问题 4000 字 / 追问 1000 字），结合确定性盘面与古籍检索思考并调用只读工具（复核八字、紫微、梅花、奇门、六壬、相法，查阅古籍原文）；后端经 AI SDK v7 UIMessage Stream（SSE + 心跳）输出，前端使用官方 `@ai-sdk/vue` `useChat`，按 text / tool parts 渲染 Markdown 正文与可展开的工具复核卡（状态徽章、传入参数、结果摘要/古籍原文）；隐藏思考块自动展开并在完成后收起，显示耗时与隐藏字数；支持停止生成、复制会诊意见/全文、重新会诊、**多轮 AI 追问、编辑追问重发、追问建议、选中回答文字「引用追问」**、**会诊模型偏好选择（自动/指定候选，失败仍回退）**、**浏览器中文语音输入追问**；展示**本次证据清单（盘面事实/两师摘要/古籍片段/上下文）与上下文预算**；每条回答支持**复制 / 有用 / 需要改进反馈**；支持**导出会诊记录（Markdown / JSON，可选是否包含工具参数与证据）**与**回到最新**；**服务端加密保存完整多轮对话与反馈**（跨标签页恢复，刷新与重新打开不重复请求）；**v2.0.0 全计划收口**：会话内查找（Ctrl/⌘+F、命中高亮与计数）、长回答大纲、四种快捷改写（更简洁/更展开/行动清单/只留验证点）、引用扩展至证据与历史回答、TXT/MD 背景资料附件（≤20KB）、会话摘要与主题标签、多标签页实时同步、移动端底部快捷条、可打印 HTML 与全版本导出、流式追问排队、重新会诊 8 秒撤销、断线恢复、失败回滚旧回答、发送幂等与软限流、上下文预算强制压缩、模型健康冷却与 `/admin` 观测/脱敏反馈复盘、Prompt v1/v2 与 A/B、黄金评测与 Playwright E2E 脚本；官方 `@mastra/ai-sdk` `handleChatStream` 提供可切换通道（默认仍走自有适配层，失败自动回退）；**v2.1.0 跨项目吸收**：模型下拉显示来自真实请求的实测均耗时/成功率（无样本不虚报）、有 ≥2 模型时提供「模型对照」双模型并排流式比较（不覆盖当前会诊、不进快照）、追问草稿刷新恢复与流式离开确认、本机「长期背景速记」（≤8 条×500 字，启用后进入会诊 context 与证据面板，仅存本机浏览器、不进公开快照）；支持主备模型回退与会话缓存，失败时保留两位先生的确定性会诊。
- **v2.3.0 结构收口**：首页「六副镜片」补齐奇门遁甲、大六壬、相法观察三张体系卡与六套独立 SVG 插图；关于页同步六系统默认引擎与问事流程；全站版本号收敛为 `@augur/shared` 的 `AUGUR_VERSION` 单一真源（Web `/api/health`、Agent `/health`、页脚、关于页）；移除旧 `/api/consult`、`/api/consult/stream` 代理与 Agent 旧 NDJSON 路由，只保留 UIMessage Stream；清理旧版会诊结果死 CSS，`main.css` 按域拆分为 `main / report / knowledge / reader / ai-consult-v2` 五个样式模块。

- **v2.4.0 体验收口**：修复首页水合不一致（Toaster 改为客户端挂载，SSR 不再输出错位属性 div）；首页统计条从 3 套更正为 6 套排盘内核；典籍 / 六师榜页签与排盘七页签支持方向键、Home、End 键盘漫游焦点与 `aria-selected` / `tabindex` 管理；典籍检索结果区增加 `aria-live` 播报。

- **v2.5.3 滚动与动效收口**：移除全局 CSS `scroll-behavior: smooth`，换页与跨页锚点改为即时归位，不再保留旧滚动位置缓慢上滑；新增 `motion.ts` 统一页面内滚动（easeOutCubic 460ms、尊重减少动态偏好、用户滚轮/触摸即时让出控制）；回到顶部与报告/排盘/问事页跳转统一接入；浅色主题首屏恢复入场动效并改用宣纸轻阴影的卡片倾斜；触屏不再挂 `data-tilt` 合成层；导航下拉补 14px 透明桥接区避免慢速下滑提前收起。

- **v2.5.2 全量代码扫描与修复**：日期/时间校验改用 Zod 内置 ISO 校验（拒绝 2023-02-29、24:00 等非法值，共享到 Web 与 Agent）；检索高亮先定位原文再分段转义，关键词 amp/quot 不再破坏 HTML 实体；投票、书架、AI 会诊、反馈复盘改用原子 upsert，分享令牌、快照替换、追问/盘面/划线上限与清空操作改为事务；盲测选对、离线截止日、今日气象、八字流年与账号导出统一按北京时间换日；补全 Drizzle schema 漏导出的三张表，已存盘面列表与保存统一为 50 张上限；AI 会诊大纲改用 marked 词法分析；限流桶达到 maxKeys 时硬淘汰最老活跃桶；oxlint correctness 清零。

- **v2.5.1 补丁**：修正字体子集引入——仅引入拉丁与中文扩展子集（`latin-400.css` + `extra-400.css`），不再让韩文子集因空格字符被连带下载（减少 258KB 冗余请求）；「跳到主要内容」去除位移动画，键盘聚焦即完整显现。

- **v2.5.0 语义与可访问性强化**：典籍章节页与知识词条页移除嵌套 `<main>`（统一改为 `<article>`，全站唯一主区域）；默认布局新增「跳到主要内容」跳转链接与 `#main-content`；典籍 / 六师榜 / 排盘页签补齐 `aria-controls` 与 `role="tabpanel"` 面板关联，排盘结果区加 `aria-live`；图谱画布退出 Tab 顺序并加 `role="img"` 说明；主题切换按钮移除与动态动作标签冲突的 `aria-pressed`；`color-scheme` 元信息改为 `light dark`。

---

## 实拍预览

| 首页 · 玄穹观星台 | 排盘 · 合盘对比 |
| --- | --- |
| ![首页](docs/assets/screenshots/home-desktop.jpg) | ![合盘对比](docs/assets/screenshots/chart-compare.jpg) |
| **亮色首页 · 宣纸青岚 3D 观星台** | **知识图谱 · 关系网络** |
| ![亮色首页](docs/assets/screenshots/home-light-desktop.jpg) | ![知识图谱](docs/assets/screenshots/graph-desktop.jpg) |
| **典籍阅览室 · 原文阅读** | **我的笔记 · 跨书总览** |
| ![典籍阅读](docs/assets/screenshots/library-reader.jpg) | ![我的笔记](docs/assets/screenshots/notes-desktop.jpg) |

<p align="center">
  <img src="docs/assets/screenshots/home-mobile.jpg" width="300" alt="移动端首页">
  <br><sub>移动端首页 · 3D 观星台背景叠合，标题紧贴模型（弱设备自动轻量/实拍回退）</sub>
</p>

---

## 产品地图

| 路由 | 能力 |
| --- | --- |
| `/` | 首页：玄穹观星台 3D、今日节气/四柱/日主历法 HUD、问事入口、流程演示、六师与典籍文章入口 |
| `/divine`、`/reading/:id`、`/s/:token` | 问事、会诊报告（盘面速览 / 两师 / 引文 / 断言 / 追问 / 投票 / AI 流式会诊 / 分享长图）、脱敏只读分享 |
| `/chart` | 排盘工作台：八字、紫微、梅花、合盘对比四页签，含大运流年与紫微大限时间轴 |
| `/oracle` | 摇签小玩：16 支原创签文 + 梅花报数起卦，娱乐向、不存记录 |
| `/library`、`/library/:book/:chapter` | 典籍阅览室、分章阅读、全文检索、书架同步、三色划线与章节笔记 |
| `/library/notes` | 我的笔记：跨书总览、搜索筛选排序、编辑删除、回原文定位、Markdown 与摘录长图导出（私密 noindex） |
| `/knowledge`、`/knowledge/:slug` | 知识库：术语白话、要点、常见误读与古籍原文 |
| `/graph` | 知识图谱：AntV G6 关系网络，四布局、搜索、类型筛选、缩放/全屏、详情侧栏、`?node=` 深链分享 |
| `/masters`、`/articles`、`/ledger` | 六师榜、方法论文章、应验簿 |
| `/me`、`/login`、`/admin` | 个人中心（档案/记录/导出/注销）、邮箱登录注册、运营后台 |
| `/about`、`/robots.txt`、`/sitemap.xml` | 平台定位与边界、抓取规则、动态站点地图 |

---

## 技术架构

```text
apps/web          Nuxt 4（Vue 3 + Nitro）+ TypeScript：SSR 页面、/api、Better Auth、语料阅读
apps/agent        Mastra + Hono 独立 AI 会诊服务：AI SDK UIMessage Stream（SSE）、官方 @mastra/ai-sdk 可切换通道、NDJSON 兼容、主备模型回退与冷却、Workflow、观测、离线评测
packages/core     确定性内核：八字 / 紫微 / 梅花 / 历法 / 安全网关 / 古籍检索 / 两师读象
packages/shared   Zod 共享契约、领域常量与 14 条知识库词条
packages/db       Drizzle ORM + better-sqlite3：schema、幂等 DDL 与管理员脚本
scripts           check-boundaries.mjs / check-content.mjs / smoke.mjs / ai-consult-eval.mjs / e2e-ai-consult.mjs
docs              PLATFORM.md / PRODUCT-AUDIT.md / QUALITY-AUDIT.md / ECOSYSTEM-AUDIT.md / assets
```

**关键边界**：排盘、卦象、历法、安全判断与古籍检索都在 `@augur/core`，模型不能改盘或编引文；问事创建、Agent HTTP 入口与 Mastra 工作流三处都先过 `checkSafety` / `isBlocking`；敏感数据在服务端以 AES-256-GCM 加密后入库；前端不直接引用数据库、文件系统、服务端 utils 或 Agent 包。

---

## 快速开始

环境要求：**Node.js ≥ 22.5**、npm ≥ 10。

```bash
# 1. 安装依赖
npm install --legacy-peer-deps

# 2. 配置环境变量（至少修改 BETTER_AUTH_SECRET、AUGUR_ENCRYPTION_KEY）
cp .env.example .env

# 3. 启动 Web（默认 http://127.0.0.1:3000）
npm run dev

# 4. 可选：启动 AI 会诊模块（默认 http://127.0.0.1:3100；不配模型也能启动）
npm run dev:agent
```

生产构建与启动：

```bash
npm run build          # 构建 apps/web 与 apps/agent
npm run start          # 启动 Web（apps/web/.output）
node apps/agent/dist/server.mjs   # 可选：启动 Agent
```

首次启动自动创建 SQLite（WAL 模式、外键开启）并写入 7 篇原创文章。环境变量完整说明见 [`.env.example`](./.env.example)；数据库、部署、SEO 与隐私设计见 [`docs/PLATFORM.md`](./docs/PLATFORM.md)。

---

## 质量与验证

```bash
npm run check        # typecheck + 边界门禁 + 433 条单测 + 内容门禁 + Web/Agent 构建
npm run eval -w @augur/agent   # Agent harness 离线评测 7 例
npm run eval:consult # AI 会诊黄金评测 20 例（本地 Agent：--base http://127.0.0.1:3100；线上加 --online）
node scripts/e2e-ai-consult.mjs --base http://127.0.0.1:3000 --screenshots ./验收目录  # Playwright E2E（按需加载，不入生产依赖）
npm run smoke        # 部署后冒烟（默认 http://127.0.0.1:3000）
```

- 单测：**433 条**（core 221 / web 151 / agent 61），CI 必需检查 `Type check & build`。
- 边界门禁：客户端越权、机器人/IM 渠道回流、硬编码密钥、安全网关位置、版本号与文档版本一致性。
- 内容门禁：每篇文章汉字数、二级标题、引用、边界表达与禁用词检查。
- 体验层：全字库霞鹜文楷（34,715 字形）、`motion-v` 弹簧动效、`vue-sonner` 轻提示队列、`@number-flow/vue` 数字滚动、原生 View Transitions 页面过渡；`@vueuse/core` 接管组件事件与防抖。
- 生态审计：图标、站点地图、缓存、API 校验、组件交互、长图导出已改用成熟开源实现，逐模块替换/保留矩阵见 [`docs/ECOSYSTEM-AUDIT.md`](./docs/ECOSYSTEM-AUDIT.md)。
- 发布验收：桌面 26 页 + 移动 12 页巡检、13 页可访问性扫描、17 项真实点击交互、线上冒烟与实拍复验；详细记录见 [`docs/QUALITY-AUDIT.md`](./docs/QUALITY-AUDIT.md) 与 [`docs/AI-CONSULT-AUDIT.md`](./docs/AI-CONSULT-AUDIT.md)。

---

## 文档与边界

- [docs/PLATFORM.md](./docs/PLATFORM.md) — 架构、页面、数据、安全、缓存、SEO 与部署
- [docs/PRODUCT-AUDIT.md](./docs/PRODUCT-AUDIT.md) — 最终产品能力矩阵、边界与收尾结论
- [docs/QUALITY-AUDIT.md](./docs/QUALITY-AUDIT.md) — v0.16.0 全仓审计、v1.0.0 收尾复验与 v1.1.0 生态替换复验
- [docs/ECOSYSTEM-AUDIT.md](./docs/ECOSYSTEM-AUDIT.md) — v1.1.0 全模块生态替换、v1.2.0 体验层升级、v1.3.0 图谱与主题生态矩阵、v1.3.1 物理引擎与后处理渲染
- [docs/AI-CONSULT-AUDIT.md](./docs/AI-CONSULT-AUDIT.md) — AI 会诊逐项对标审计、v1.6–v1.10 超集覆盖矩阵与 v2.0.0 依赖评估/安全审计
- [docs/AI-CONSULT-MASTER-PLAN.md](./docs/AI-CONSULT-MASTER-PLAN.md) — AI 会诊对标总计划书：31 项已全部完成（v2.0.0）、验收标准与执行日志（唯一真源）
- [CHANGELOG.md](./CHANGELOG.md) — 完整版本沿革

Augur 不承诺「必应验」「100% 准确」，不提供医疗诊断、法律意见或投资建议；涉及自伤 / 他伤的问题直接阻断并给出求助渠道。所有术数内容仅供传统文化研究、阅读与个人反思，不能预测未来，也不能替代你基于现实信息的判断。

MIT License © 2026 Augur