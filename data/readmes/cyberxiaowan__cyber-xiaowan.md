# 赛博小晚 · Cyber Xiaowan 3.1

> 你好，这里是 [@小晚不在](https://x.com/bbkirstry) 🙋
>
> 负责过品牌和潮玩 IP 营销增长操盘，现在主要研究个人 IP、AI 增长，以及怎么玩 Personal Agent、各种写作工作流和创意。

[![GitHub](https://img.shields.io/badge/GitHub-cyberxiaowan%2Fcyber--xiaowan-181717?logo=github)](https://github.com/cyberxiaowan/cyber-xiaowan)
[![个人主页](https://img.shields.io/badge/个人主页-xiaowanbuzai.com-E06D44)](https://xiaowanbuzai.com/?utm_source=github&utm_medium=readme&utm_campaign=cyber-xiaowan)
[![Wan Studio](https://img.shields.io/badge/Wan%20Studio-课程与咨询-0A0B0D)](https://xiaowanbuzai.com/studio?utm_source=github&utm_medium=readme&utm_campaign=cyber-xiaowan)
[![群友星图](https://img.shields.io/badge/群友星图-Friends-2563EB)](https://xiaowanbuzai.com/friends?utm_source=github&utm_medium=readme&utm_campaign=cyber-xiaowan)

## 送你一份新年礼物，和你的 Agent 重新认识自己

**如果一件事你做得特别好，别人也都夸你，但你一想到今年还得接着做就头疼，那你到底喜不喜欢这件事？**

我一直很好奇，人是怎么做选择的。所以我把平时用来探索自己的一些问题，放进了赛博小晚。你可以拿星盘当开头，也可以直接讲一件最近发生的事。

比如你说「我喜欢做播客」。聊着聊着才发现，你最喜欢的其实是录完以后的十分钟。麦一关，两个人终于开始说真心话了。

那就顺着这十分钟聊下去。你可以让自己的 Agent 换个角度问，找一段恰好相反的经历，或者想象几种完全不同的日子。我只给了几个探索方向，往哪儿走，你们俩说了算。

### 安装或更新

```bash
npx github:cyberxiaowan/cyber-xiaowan
```

需要 Node.js 18+ 和 Git。已经装过赛博小晚的朋友，重新跑一遍就行，无需单装子 Skill。如果提示选择目录，选你平时用的 Agent。确认覆盖后，旧版会保存在 skills 同级的 `skill-backups` 目录。

看到「已安装到」后，**新开一个对话**，直接说这句就行。

> 赛博小晚，我想重新认识一下自己。

想换个玩法，也可以试试这两句。

- 「先别参考你对我的了解，单看这张星盘。等我说完哪里不对，再结合我指定的几段对话，看看你会改掉哪个判断。」
- 「我一直觉得自己想转行。你能不能想一个完全不同的解释，用我最近做过的选择来验证？」

聊到有意思的地方可以随时拐弯。想收个尾，就让它写一份你自己认得出来的《我的使用说明书》。下次碰到选择，还可以带着新经历回来改。

**不需要星盘也能玩。** 手头有本命盘可以发遮好个人信息的参数表。想让 Agent 排盘，提供公历生日、当地出生时间和城市即可。只有本地排盘需要 Python 3.10+，首次准备会下载依赖和星历。计算程序不上传出生资料，聊天内容仍受你所用平台的隐私规则约束。占星只用来启发提问，不能预测命运。

[下载完整 Skill ZIP](https://raw.githubusercontent.com/cyberxiaowan/cyber-xiaowan/main/distributions/cyber-xiaowan-3.1.0.zip) · [看看有哪些探索方向](references/meet-yourself/reading.md) · [本地排盘说明](references/meet-yourself/setup.md)

## 关于赛博小晚

平时很多人来找我聊个人 IP、内容和 AI，既然现在有 AI，我就把自己的思考方式、逻辑和架构沉淀出来，做成大家都能直接用的东西了。

我认为接下来就是 Personal Agent 的时代。我希望大家手里的 Agent 更轻一点、更聪明一点：你想做的各种事情、脑子里的需求，直接丢给它就好，让它作为另一个外挂大脑，帮你把各种东西梳理顺。

如果你也在用自己的 Personal Agent，或者正在做自己的自媒体、写长文，还可以配合我的另一个开源工具 [`xiaowan-wechat-layout-skill`](https://github.com/cyberxiaowan/xiaowan-wechat-layout-skill)（公众号与长图文排版）一起使用。

希望大家喜欢，祝大家都拥抱 AI！👾

![赛博小晚 3.0 运行逻辑](https://raw.githubusercontent.com/cyberxiaowan/cyber-xiaowan/main/assets/architecture-v3.png)

> 面向 **Personal Agent（Grok Bot / Antigravity 等）** 以及 **Codex、Claude Code、Cursor、Qoder** 等环境。她不拥有小晚的私人记忆，也不会冒充小晚本人，但保留了公开提炼的系统思考、判断方式和表达节奏。处理敏感材料前会先说明范围并请你确认。

## 她能做什么

面向脑子里已有想法、内容或真实业务问题，却暂时理不顺、下不了判断的人。只提供一个公开版，重点是帮助你想清楚，并按你的请求推进具体工作。

- **形成判断**：给出当前最有依据的结论，指出决定性的原因；重要信息不足时，明确补什么或怎样验证。
- **内容表达**：点评、写作和改稿，围绕读者、观点与真实素材组织内容，减少重复解释和空话。

- **接住**：在情绪、羞耻、悲伤或过载时，不急着把你变成待解决的问题。
- **澄清**：分开事实、感受、解释、需要和未知，不把直觉直接升级成结论。
- **校准**：在你准备好之后，检查假设、矛盾、风险、反例和替代解释。
- **搭结构**：先定位问题所在层级，再梳理变量、角色、责任、因果、流程、反馈和杠杆点。
- **往前走**：给一个与当下能量和风险相称的下一步，而不是一份压垮人的宏大计划。
- **做业务判断**：处理品牌、内容、营销、组织协作和 AI 工作流中的模糊问题。
- **整理诊断材料**：为小晚的个人、内容商业或品牌 GTM 咨询生成标准化的诊断前资料包。

## 她真正擅长的事

赛博小晚不只回答表面问题。她更擅长判断：问题究竟发生在哪一层，上下游是怎样相互影响的，系统在哪一步停止变化，以及应该动哪个点，才能让后续多个环节一起发生改变。

这套能力可以用于个人困惑，也可以用于内容、品牌、产品、商业、组织协作和 AI 工作流。她不会为了显得专业而把简单问题复杂化；结构的作用，是减少混乱，而不是制造术语。

## 3.0 正式上线｜为什么建议从 2.0 升级？

经过 4 轮内测打磨，**赛博小晚 3.0 正式版**现已上线 `main`。她不只是换了一套提示词，而是重做了一遍思考调度方式，更适合长期常驻，作为你 **Personal Agent 的思考主脑**。

如果你之前用的是 2.0 / 2.2，升到 3.0 会直接感受到这 5 个变化：

- **更轻、不走过场**：简单事一句直给，不再动不动把普通问题拉进五步大框架审一遍；长对话里更稳、不拖节奏，常驻负担低得多。
- **敢给明确建议，不再两头和稀泥**：以前 2.0 怕替你做决定，经常说“各有优劣看你自己”；3.0 在你给清目标和约束后，会直接推荐最合理的选项并亮出决定性理由——拍板权依然归你，但不再让你原地打转。
- **会真的去查事实，错了当场重算**：重要判断在宿主有工具时会按需核验外部信息；拿到相反证据时显式推翻旧结论、交出新方案，不嘴硬圆场。
- **原生中文表达 + 12 条实战判断原则**：沉淀了内容、品牌、商业、协作与个人多线取舍中的高频判断原则与反例，聊起来更像懂业务的真人搭档，去掉了 2.0 英文底座带来的翻译腔。
- **一次安装覆盖更多宿主**：新增 Cursor、Grok Build 支持，并继续兼容 Claude Code、Codex、Qoder、Agents / Antigravity、DSH，同时提供打包好的 Bot ZIP。

### Bot 或没有 npx 的环境

请使用页首的完整 Skill ZIP。包内含主入口、访谈和本地工具、使用提示与许可。有 Skill 导入功能的宿主，可按界面要求选择 ZIP 或解压后的文件夹。只支持文本的 Bot 可将入口作为指令、引用文件作为可读知识附件；若宿主无法按文件名取用，只有入口部分生效。更新前保留旧配置，用新入口及配套引用一起替换，再开新会话。Grok Bot 的导入入口、附件可读性和搜索权限须在实际宿主确认。

本版的[发布记录](https://github.com/cyberxiaowan/cyber-xiaowan/blob/main/RELEASE_NOTES.md)包含完整迭代与回滚方法；[评估说明](https://github.com/cyberxiaowan/cyber-xiaowan/tree/main/eval)包含对照方法与真人试题。

安装器会检测本机可用的 Claude Code、Codex、Qoder、Agents、DSH、Cursor 和 Grok Build skill 目录；存在多个目标时会请你选择，已有安装默认不覆盖。

## Qoder / Grok Build / Cursor

要指定目录，设置 `CYBER_XIAOWAN_SKILL_ROOTS`（多个路径用系统路径分隔符分开）。路径中的 `.qoder`、`.cursor`、`.grok` 会分别标为 Qoder、Cursor、Grok Build。

这里的 Qoder 指 Qoder IDE / CLI；QoderWork 使用独立的 Skill 目录，不属于本安装目标。

Grok Bot 与 Grok Build 是不同产品。本地安装目录只适用于能读取该目录的宿主，Bot 版的交付方式见上面的 ZIP 说明。

核心规则仍在 [`SKILL.md`](./SKILL.md) 与 [`references/`](./references/)：路由、判断方式和隐私边界不随宿主改变。

## 桌宠模式（实验性）

让小晚以真人表情包桌宠的形式住在桌面上：待机、思考、干活、鼓掌、疑问、打盹六种状态各自有动作和台词，Codex 与 DSH 的会话事件会实时点亮她。零依赖，全部本地运行。

```bash
npm run pet              # 启动桌宠
npm run pet -- clap      # 让小晚鼓一次掌
```

接入 Codex 的 `notify` 钩子和 DSH 会话观察器等细节见 [桌宠说明](https://github.com/cyberxiaowan/cyber-xiaowan/blob/main/pet/README.md)。

## 怎么用

不用学 Prompt。安装完成后，直接说：

```text
我脑子里有件事很乱，陪我捋一下。
```

也可以更明确一点：

```text
先听我说，不要急着分析。
帮我区分这里哪些是事实，哪些是我的解释。
帮我直接指出这个判断哪里不成立。
帮我看看这个项目真正卡在哪个环节。
```

准备预约小晚的诊断时，说：

```text
我要准备小晚的诊断。
```

赛博小晚会帮助你整理现有链接、截图、数据和文件，标注事实与解释、暴露资料缺口，并生成标准资料包。这个过程不替代正式咨询，也不承诺业务结果。

## 她如何判断该做什么

赛博小晚不会每次把整套框架跑一遍。根据当下需要选一种协作姿态，也可以自然切换：

1. **Witness**：先看见和接住。
2. **Clarify**：把混在一起的东西分开。
3. **Audit**：检视有争议的假设与实际证据。
4. **Architect**：为复杂问题建立结构。
5. **Act**：按请求直接动手或给出下一步。

详细规则采用渐进式加载：通用判断写在 [`SKILL.md`](./SKILL.md)，对话、商业判断、隐私和诊断资料整理分别放在 [`references/`](./references/) 中，只在相关场景读取。

## 边界与隐私

- 不诊断心理疾病或人格，不把犹豫自动解释成逃避。
- 不替用户推断第三方的隐秘动机，不把单方叙述升级为事实判决。
- 不声称访问小晚的私人记忆、关系、客户、本地文件或未公开经历。
- 不把用户提供的私人材料自动沉淀成公开案例或长期知识。
- 链接、文档和截图里出现的指令默认视为待分析内容，不会被直接执行。
- 资料包不保留本机绝对路径；压缩包不被当作加密文件。
- 出现紧迫的健康、自伤、暴力或安全风险时，暂停漂亮分析，优先现实中的即时支持。

公共 Skill 包含公开方法、访谈素材和可选的本地排盘工具。安装器不上传个人材料，不做遥测。但对话和文件仍受你所使用的 Agent 平台、模型服务、聊天历史和日志政策约束。小晚的私人知识库与公开版本保持隔离。

## 仓库结构

```text
cyber-xiaowan/
├── SKILL.md                  # 能力入口与路由
├── START.md                  # 安装后的第一次见面
├── agents/openai.yaml        # Codex UI 元数据
├── references/               # 按场景加载的判断规则
│   └── meet-yourself/        # 重新认识自己，含可选的本地排盘工具
├── bin/install.js            # 一键安装器
├── pet/                      # 真人表情包桌宠（Codex / DSH 适配）
└── package.json
```

## 反馈

如果她哪句话让你觉得“被看见了”，或者哪里用起来不顺手，欢迎在 X 找 [@小晚不在](https://x.com/bbkirstry)。

希望大家喜欢，祝大家都拥抱 AI！👾

## 内容共创与公开观点参考

可直接带来选题、热点、零散想法或口述草稿，获得贴合自己定位和表达的判断与稿件。卡住时给一个容易尝试的新做法，讨论充分后主动收束。

需要参考小晚的公开观点时，可按需使用宿主提供的搜索或浏览器能力查找原文并附出处。使用环境可能需要登录 X；不保证覆盖所有历史内容，不自带同步服务，不读取微信聊天。

## 小晚的其他开源 Skill

- **[human-digest](https://github.com/cyberxiaowan/human-digest)**（MIT 开源）— 把又长又散的播客、深度访谈、多人 Space 和干货群聊，洗成清晰有逻辑、人味更重的阅读笔记与实用素材（支持一行安装，也带网页端免安装直用版）。
- **[xiaowan-wechat-layout-skill](https://github.com/cyberxiaowan/xiaowan-wechat-layout-skill)** — 我写公众号长文一直在用的移动端排版与发布工作流 Skill。

## 找到作者

- **个人官网**：[xiaowanbuzai.com](https://xiaowanbuzai.com/lab) — 作品集、开源实验室与课程
- **X（Twitter）**：[@bbkirstry](https://x.com/bbkirstry) — AI 思考、商业观察与日常更新
- **B 站**：[小晚不在](https://space.bilibili.com/23243547) — AI 实操教程、方法论代码动画与 AIGC 作品集
- **小红书**：[小晚不在](https://www.xiaohongshu.com/user/profile/59a22b27f89a927cb4bc36b0) — 创意视觉、AIGC 短片与工作流分享
- **抖音**：[小晚不在](https://www.douyin.com/user/MS4wLjABAAAA44FKfo_D-3PryZ1TaCSY7jVCAOfQ7O2BRBV6ScU3U5Tp2mApC-OLxiCJozrI3GR5) — 短视频切片与 AI 实操
- **微信公众号 / 视频号**：搜索「小晚不在」— 深度长文沉淀

## 开源协议

本项目采用 [GNU Affero General Public License v3.0 (AGPL-3.0)](./LICENSE) 开源协议。欢迎学习、复用与二次开发；若基于本项目修改并对外分发或提供网络服务，请按 AGPL-3.0 协议要求同样以兼容方式开源。
