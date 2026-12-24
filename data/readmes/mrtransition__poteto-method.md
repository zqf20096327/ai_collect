# poteto-method

> 「土豆姐」Lauren Tan 的 AI 协作方法包 —— 一个可直接安装的 [DeepSeek Harness (DSH)](https://github.com/deepseek-ai) Skill。

把提示词从"帮我优化一下"改造成"让它没法靠打补丁交差"，并且**用证据验收、把重复错误焊进代码**。

## 这是什么

一份按真实工作顺序组织的方法包：**开口 → 派活 → 验收 → 沉淀**。跳过任何一段，都会在后面以返工的形式补回来。

| 文件 | 内容 |
| :-- | :-- |
| `SKILL.md` | 总纲：三条纪律、信任倒金字塔、阶段路由、最短可用版五句、反模式 |
| `references/01-briefing.md` | 开口：让对方复述需求、口述交接的六件事、反向采访、分清目标与流程 |
| `references/02-prompting.md` | 派活："有点离谱"的提示词配方、对照表、1.5x→10x→100x 升级阶梯、刹车约束 |
| `references/03-verification.md` | 验收：实证证据表、"试着把这次改动搞崩"、真实用户路径 checklist |
| `references/04-hardening.md` | 沉淀：信任倒金字塔逐层用法、禁注释的机制、/correct 五步、审干分离 |
| `references/05-non-coders.md` | 不写代码的 4 条：/sharpen 四维、完成标准四件套、好 Bot 四条、熬成 SKILL.md |
| `references/06-prompts.md` | P1–P15 提示词库，中英对照，可直接复制 |

## 安装

Skill 就是磁盘上的一个目录，DSH 会扫描并热加载，**装完不需要重启**。

### 用户级（推荐，所有项目生效）

```bash
git clone https://github.com/mrtransition/poteto-method.git ~/.dsh/skills/poteto-method
```

Windows PowerShell：

```powershell
git clone https://github.com/mrtransition/poteto-method.git "$env:USERPROFILE\.dsh\skills\poteto-method"
```

### 项目级（只在该仓库生效，优先级高于用户级）

```bash
git clone https://github.com/mrtransition/poteto-method.git .dsh/skills/poteto-method
```

### 不用 git

下载 ZIP → 解压出 `poteto-method/` 整个目录 → 放进上面的任一 `skills` 目录。目录里的 `README.md`、`LICENSE`、`.gitignore` 不参与 skill 发现，放着不影响。

### 其他 agent（Claude Code / Codex / Cursor 等）

没有 DSH 也能用：`SKILL.md` 是纯 Markdown，把正文贴进你的规则文件，或让 agent 直接读这个仓库的文件。

## 用法

装好后直接点名，或描述匹配的场景（如"帮我改这段提示词""审一下这次改动"），agent 会自动加载；它随后按需读取对应 reference，而不是一次灌入全套。

最短可用版五句（先抄这五句，剩下的按需再看）：

1. **复述** —— "动手前用你自己的话复述：我要解决什么问题、给谁交什么、对方拿到后要做什么。指出一处最可能被理解成两件事的地方。"
2. **采访** —— "我缺少这个领域的词汇。先列出顶级专家会关注的术语，每个一句话解释，再帮我重写需求。一次只问一个问题。"
3. **离谱目标** —— "在不破坏任何现有行为的前提下，让 X 快 100 倍。先跑 benchmark 再交前后对比。"
4. **实证** —— "用实际运行或可核查资料证明结论，给出证据与结论的对应关系，标出仍未验证的部分。"
5. **搞崩** —— "试着把这次改动搞崩。每条问题都必须附针对真实代码的运行实锤；没跑过验证的猜测全部删掉。没查出问题就直接说没发现。"

## 目录结构

```
poteto-method/
├── SKILL.md              # 入口：frontmatter + 总纲（约 80 行）
├── references/           # 按阶段拆开，按需加载
│   ├── 01-briefing.md
│   ├── 02-prompting.md
│   ├── 03-verification.md
│   ├── 04-hardening.md
│   ├── 05-non-coders.md
│   └── 06-prompts.md
├── README.md
├── LICENSE
└── .gitignore
```

设计取舍：**入口只放判断与路由，细节放 references**。这样每次加载只花几百 token，需要深挖时再读对应一篇，不会一上来灌满上下文。

## 适用与不适用

**适用**：给 agent 派活前把需求说清；提示词效果差、AI 只做表面微调；验收与对抗式审查；同一个坑反复翻车；设计多代理分工；把经验沉淀成 Skill。

**不适用**：需求目标本身还没定（妄想版只会让它瞎猜）；不可回退的生产变更（数据迁移、公开发布）；纯粹的探索阶段（这时该要三个方向的草图，不是 100 倍）。

## 来源与致谢

- 方法出处：Lauren Tan（X: [@poteto](https://x.com/poteto)）的公开帖子与演讲，以及她把方法论整理成的 pstack 工具集。本仓库是一份中文的**操作化再组织**——补了判定标准、失败模式、刹车约束，并按 DSH 的落地方式（subagent 审干分离、todo 写完成标准、护栏进 lint/测试）重写。
- 文中人物背景、PR 数量、回退率、浏览量等数字来自整理稿，**未逐一核实**，仅作背景，不作为结论依据。
- 方法里"离谱提示词"指**目标高度**离谱，不是放宽权限：花钱、对外发消息、公开发布三类动作始终保留人工确认。

## 许可

[MIT](LICENSE)。方法是公开分享的，文字整理与结构由本仓库作者完成；人名、账号、产品名归其各自所有者。
