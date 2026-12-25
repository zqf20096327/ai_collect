# llm-interview-warehouse

大模型与算法岗位的面试资料库。面经以 2023—2026 年的中文帖子为主，另有专题题解、招聘岗位、技术实测、开源实验和竞赛清单。

[打开网页版](https://pyramiding.github.io/llm-interview-warehouse/) · [收录说明](docs/methodology.md)

<!-- STATS:START -->
270篇面经 · 23个专题 · 31个细分方向

另有119份参考资料、518道专题题解和26道项目/手写练习。论文、文档和原帖共637个去重链接，见[来源目录](docs/source-catalog.md)。
<!-- STATS:END -->

## 从这里开始

| 你想做什么 | 入口 |
|---|---|
| 准备 Agent 和推理系统面试 | [四个方向的大厂面经](docs/interviews/frontier-cases.md) · [自进化](https://pyramiding.github.io/llm-interview-warehouse/?view=interviews&specialty=eng-evolution#library) · [长期记忆](https://pyramiding.github.io/llm-interview-warehouse/?view=interviews&specialty=eng-memory#library) · [Agentic RL](https://pyramiding.github.io/llm-interview-warehouse/?view=interviews&specialty=eng-agent-rl#library) · [LLM Infra](https://pyramiding.github.io/llm-interview-warehouse/?view=interviews&collection=infra#library) |
| 看某家公司或方向问过什么 | [网页版面经](https://pyramiding.github.io/llm-interview-warehouse/?view=interviews#library) · [按公司](docs/interviews/by-company.md) · [按方向](docs/interviews/by-topic.md) |
| 看岗位、确定准备范围 | [找岗位](https://pyramiding.github.io/llm-interview-warehouse/?view=jobs#library) · [岗位备战路线](https://pyramiding.github.io/llm-interview-warehouse/preparation.html) · [27 届校招](https://pyramiding.github.io/llm-interview-warehouse/career.html?module=campus) |
| 刷题或模拟一轮 | [专题题解](https://pyramiding.github.io/llm-interview-warehouse/?view=questions#library) · [Agent 开发专项](docs/topics/07-agents-and-tool-use.md#agent-development) · [模拟面试与评分](https://pyramiding.github.io/llm-interview-warehouse/career.html?module=mock) |
| 查技术方案或做项目 | [团队与技术](https://pyramiding.github.io/llm-interview-warehouse/technology.html) · [技术选型与实测](https://pyramiding.github.io/llm-interview-warehouse/career.html?module=benchmarks) · [项目作品集](https://pyramiding.github.io/llm-interview-warehouse/career.html?module=portfolio) |
| 找历届赛题 | [算法竞赛清单](https://pyramiding.github.io/llm-interview-warehouse/career.html?module=competitions) |
| 查研究者、团队或行业动态 | [人物目录](https://pyramiding.github.io/llm-interview-warehouse/?view=people#library) · [话题区](https://pyramiding.github.io/llm-interview-warehouse/?view=discussions#library) · [裁员动态](https://pyramiding.github.io/llm-interview-warehouse/?view=layoffs#library) |

## 找面经

- [全部面经](docs/interviews/README.md)按年份收录，每篇附原帖、摘要、问题摘录和可读范围。
- 想看特定业务，可以按[公司和业务](docs/interviews/company-direction.md)、[细分方向](docs/interviews/by-specialty.md)或[业务领域](docs/interviews/by-domain.md)找。训练系统、推理引擎、CUDA/Triton 和 GPU 平台有单独的[LLM Infra 索引](docs/interviews/llm-infra.md)。
- 也可以按[岗位](docs/interviews/by-role.md)、[年份](docs/interviews/by-year.md)或[平台](docs/interviews/by-platform.md)浏览。常用入口有[牛客](docs/interviews/by-platform.md#platform-nowcoder)、[LeetCode 中文站](docs/interviews/by-platform.md#platform-leetcode-cn)和[LeetCode 国际站](docs/interviews/by-platform.md#platform-leetcode-global)。
- 题库、教程和转载解析见[参考资料](docs/interviews/resources.md)。

## 找岗位

岗位页收录校招、社招和实习，可按方向、公司、城市、渠道和投递状态筛选。在岗位详情点「按这条 JD 准备」，可以接着看相关技能、面经和练习。投递前可凭原链接和核验日期回官网确认。 [招聘索引](docs/recruiting/README.md) · [备战清单](docs/preparation/role-preparation.md)

- 官网入口 · [校招](https://pyramiding.github.io/llm-interview-warehouse/?view=jobs&platform=%E6%8B%9B%E8%81%98%E5%AE%98%E7%BD%91&job_type=%E6%A0%A1%E6%8B%9B#library) · [社招](https://pyramiding.github.io/llm-interview-warehouse/?view=jobs&platform=%E6%8B%9B%E8%81%98%E5%AE%98%E7%BD%91&job_type=%E7%A4%BE%E6%8B%9B#library)
- 公司索引 · [字节、阿里、腾讯、京东](docs/recruiting/README.md#major-employers) · [国内其他企业](docs/recruiting/README.md#domestic-employers) · [海外企业](docs/recruiting/README.md#global-employers) · [在华外企](docs/recruiting/README.md#china-foreign-employers) · [大模型公司与研究机构](docs/recruiting/README.md#model-employers) · [机器人与计算机视觉](docs/recruiting/README.md#robotics-employers) · [运营商与金融机构](docs/recruiting/README.md#telecom-finance-employers)

## 复习题目

临近面试可以先做一轮模拟，再针对薄弱环节复习。题解附作答要点、追问和参考链接。 [准备路线](docs/preparation/learning-paths.md) · [30 个易错点](docs/preparation/quick-reference.md) · [项目深挖与系统设计](docs/preparation/projects-and-system-design.md) · [手写与估算](docs/preparation/coding-and-estimation.md) · [全部题目索引](docs/question-index.md)

- **基础与训练** · [01 Transformer 与数学](docs/topics/01-transformer-and-math.md) · [02 预训练与数据](docs/topics/02-pretraining-and-data.md) · [03 SFT 与微调](docs/topics/03-sft-and-peft.md) · [04 对齐与强化学习](docs/topics/04-alignment-and-rl.md) · [05 MoE 与长上下文](docs/topics/05-architectures-moe-long-context.md)
- **检索、智能体与系统** · [06 RAG 与检索](docs/topics/06-rag-and-retrieval.md) · [07 Agent 与工具](docs/topics/07-agents-and-tool-use.md) · [08 推理优化与服务](docs/topics/08-inference-and-serving.md) · [09 分布式与 AI Infra](docs/topics/09-distributed-training.md) · [10 量化、压缩与蒸馏](docs/topics/10-compression-and-distillation.md)
- **推理、评测与研究** · [11 测试时计算](docs/topics/11-reasoning-and-test-time-compute.md) · [12 多模态](docs/topics/12-multimodal.md) · [13 评测与安全](docs/topics/13-evaluation-and-safety.md) · [14 代码模型与具身智能](docs/topics/14-code-and-embodied-models.md) · [15 领域模型与研究设计](docs/topics/15-domain-models-and-research.md)
- **应用方向** · [16 搜索](docs/topics/16-llm-search.md) · [17 广告](docs/topics/17-llm-ads.md) · [18 推荐](docs/topics/18-llm-recommendation.md) · [19 增长](docs/topics/19-llm-growth.md) · [20 营销](docs/topics/20-llm-marketing.md) · [21 风控](docs/topics/21-llm-risk.md) · [22 语音](docs/topics/22-llm-speech.md) · [23 客服](docs/topics/23-llm-service.md)

## 团队与技术

| 资料 | 可以查什么 |
|---|---|
| [土豆姐的 AI 编程课](docs/technology/lauren-tan-pstack.md) | pstack 十章导读、演讲时间点、可运行的 Python 例子和 Skill 盲评练习 |
| [前沿实战](docs/technology/frontiers-2026-12.md#labs) · [网页版](https://pyramiding.github.io/llm-interview-warehouse/?view=resources&q=%E5%89%8D%E6%B2%BF%E5%AE%9E%E6%88%98#library) | 10 个可运行的 Python 实验，含搜索 Agent 自进化、长期记忆、Agentic RL、KV 缓存等，附 20 道新题和 20 篇延伸阅读 |
| [12 月大模型前沿选读](docs/technology/frontiers-2026-12.md) | 按 10 个方向读 24 篇论文，每组都能跳到对应的面试题解 |
| [公司与团队技术地图](docs/technology/team-map.md) | 团队公开项目、技术方向和项目出处 |
| [工业技术案例库](docs/technology/industrial-cases.md) | 系统如何设计、效果怎样量、指标适用于什么条件 |
| [JD 技能图谱](docs/technology/jd-skills.md) | 本站收录的校招、社招和实习 JD 中出现的技能词 |
| [开源实战与复现](docs/technology/open-source-labs.md) | 环境、步骤、基线和验收指标 |
| [复现记录](docs/technology/reproduction.md) | 实跑、部分验证和待补记录，附运行条件 |

## 面试实战与选型

| 资料 | 可以查什么 |
|---|---|
| [模拟面试与评分](docs/career/mock-interviews.md) | 基础、项目深挖和系统设计的模拟题与评分点 |
| [技术选型与实测](docs/career/benchmarks.md) | 同一批样本上的搜索召回、向量近邻和 CPU 批处理对照 |
| [27 届校招与招聘趋势](docs/career/campus-2027.md) | 公开招聘入口、核验日期和站内岗位档案的收录变化 |
| [项目作品集与面试复盘](docs/career/portfolio.md) | 合成项目的样本、验收、失败案例、成本和面试追问 |
| [算法竞赛清单](docs/career/competitions.md) | KDD Cup、Kaggle、天池、腾讯和 RecSys 的历届赛题与出处 |

[打开面试实战与选型网页版](https://pyramiding.github.io/llm-interview-warehouse/career.html)

## 人物目录

[热点人物与回应（68 条）](docs/people-in-the-news.md) · [按公司查人事与争议](docs/people-in-the-news.md#cn-teams) · [本周进展](docs/people-in-the-news.md#week-1225) · [数学证明争议](docs/people-in-the-news.md#science) · [模型与 Agent](docs/people-in-the-news.md#model) · [孙俊涵与 JEPA](docs/people-in-the-news.md#junhan-sun) · [交嵘智能张林与人形机器人计划](docs/people-in-the-news.md#zhang-lin) · [网页版](https://pyramiding.github.io/llm-interview-warehouse/?view=discussions&discussion_category=spotlight#library)

[六家大模型团队人物](docs/people-model-teams.md) · [按研究方向查](docs/people-model-teams.md#model-directions)。收录阿里通义、腾讯混元、DeepSeek、Kimi、智谱和 MiniMax 研究者。

[字节跳动与 Seed 人物](docs/people-bytedance-seed.md) · [网页版查 Seed](https://pyramiding.github.io/llm-interview-warehouse/?view=people&people_team=seed#library)

人物条目附研究方向、公开主页或机构档案，以及代表作或获奖介绍。部分条目附已核对的 Google Scholar 作者页。 [GitHub 人物索引](docs/people.md) · [大模型人物专题](docs/people.md#llm) · [网页只看大模型人物](https://pyramiding.github.io/llm-interview-warehouse/?view=people&people_area=llm#library) · [按公司或实验室查人物](docs/people-by-team.md)

| 名录 | GitHub 索引 | 网页筛选 |
|---|---|---|
| 领军人物与新一代大模型研究者 | [人物专题](docs/people-highlights.md) · [国内领军人物](docs/people-domestic-leaders.md) | [新一代研究者](https://pyramiding.github.io/llm-interview-warehouse/?view=people&people_focus=new-generation#library) · [有出生年份出处的 90 后](https://pyramiding.github.io/llm-interview-warehouse/?view=people&people_focus=nineties#library) · [国内领军人物](https://pyramiding.github.io/llm-interview-warehouse/?view=people&people_focus=domestic-leaders#library) |
| 国内企业 | [互联网公司](docs/people-domestic-internet.md) · [传统 AI](docs/people-domestic-industry.md) · [论文作者](docs/people-publications.md) | [互联网公司](https://pyramiding.github.io/llm-interview-warehouse/?view=people&people_focus=domestic-internet#library) · [传统 AI](https://pyramiding.github.io/llm-interview-warehouse/?view=people&people_focus=domestic-industry#library) · [论文作者](https://pyramiding.github.io/llm-interview-warehouse/?view=people&people_focus=domestic-publications#library) |
| 国内学术界 | [高校与科研院所](docs/people-by-team.md#teams-academic-domestic) · [论文作者](docs/people-academia.md) | [按院校与方向](https://pyramiding.github.io/llm-interview-warehouse/?view=people&people_focus=domestic-academia#library) |
| 海外企业与学术界 | [企业作者](docs/people-overseas-industry.md) · [学术作者](docs/people-overseas-academia.md) | [按公司与方向](https://pyramiding.github.io/llm-interview-warehouse/?view=people&people_focus=international-publications#library) · [按院校与方向](https://pyramiding.github.io/llm-interview-warehouse/?view=people&people_focus=international-academia#library) |

传统方向 · [搜索与信息检索](docs/people.md#information-retrieval) · [计算广告](docs/people.md#computational-advertising) · [推荐系统](docs/people.md#recommender-systems) · [自然语言处理](docs/people.md#natural-language-processing) · [计算机视觉](docs/people.md#computer-vision) · [语音与音频](docs/people.md#speech-and-audio) · [图学习与数据挖掘](docs/people.md#graph-learning-and-mining)

## 话题区

### GitHub Trending

[打开项目榜](https://pyramiding.github.io/llm-interview-warehouse/trending.html) · [大模型与应用](docs/github-trending.md#trending-model) · [Agent](docs/github-trending.md#trending-agent) · [LLM Infra](docs/github-trending.md#trending-infra)

每个项目都附仓库链接、用途、Star 总数和上榜周期内的新增量。网页版可按日榜、周榜、月榜分别比较。

### 社区讨论

[X 前沿文章与讨论](docs/x-frontier.md) · [网页筛选与收藏](https://pyramiding.github.io/llm-interview-warehouse/?view=discussions&discussion_category=frontier#library) · [长期记忆与自进化](docs/x-frontier.md#x-memory) · [LLM Infra](docs/x-frontier.md#x-infra) · [具身智能与世界模型](docs/x-frontier.md#x-world)

[全部话题](docs/discussions.md) · [只看 GitHub](https://pyramiding.github.io/llm-interview-warehouse/?view=discussions&platform=GitHub#library) · [只看大厂动态](https://pyramiding.github.io/llm-interview-warehouse/?view=discussions&discussion_category=bigtech#library)

[GitHub 话题索引](docs/github-discussions.md)把原帖和后续改动放在一起。可以从这三个问题开始读。

- [Copilot 审查代码要不要等 CI 跑完？](docs/discussions.md#disc160)
- [OpenClaw 为什么会把一次性要求学成长期规则？](docs/discussions.md#disc169)
- [同组奖励完全相同，GRPO 怎么算出了非零优势？](docs/discussions.md#disc187)

## 裁员动态

按公司查公开的调整消息。条目注明涉及的地区或业务、人数口径和核验状态。 [时间线与公司清单](docs/layoffs.md)

## 来源

- **面经**沿用原作者对公司、岗位和面试过程的描述。条目标注可读范围，也会注明只看到搜索摘要、付费截断或日期不明的情况。 [收录规则](docs/methodology.md)
- **岗位**保留职责、任职要求、原链接和投递核验日期。27 届校招页的趋势表对应本站归档快照。 [27 届校招档案](docs/career/campus-2027.md)
- **练习与实测**附题解、样本或运行条件，便于复查结论。模拟题和作品集中的示例独立编写，竞赛清单回链公开赛题或赛事公告。 [实测记录](docs/career/benchmarks.md) · [来源目录](docs/source-catalog.md)

## 最近更新

- **2026-12-25** 新增 [34 条 X 前沿文章与讨论](docs/x-frontier.md)，按六个方向整理。可以从 [CLI 和 MCP 的取舍](docs/discussions.md#disc300)、[按字节训练和先分词的争论](docs/discussions.md#disc284)和 [Kimi 推理成本](docs/discussions.md#disc291)开始读。
- **2026-12-25** [国内 AI 公司与团队](docs/people-in-the-news.md#cn-teams)增补 22 条人物话题，跟进 4 条已有讨论。可按公司查团队调整和当事人发言，包括[腾讯混元](docs/discussions.md#disc254)、[通义千问](docs/discussions.md#disc267)和 [Kimi](docs/discussions.md#disc248)。
- **2026-12-25** [热点人物](docs/people-in-the-news.md#week-1225)新增 16 条讨论，跟进 4 条。可对照[孙俊涵的真机演示与第三方仿真成绩](docs/people-in-the-news.md#junhan-sun)，也可查[Claude 预训练研究限制](docs/discussions.md#disc235)和[蔡盛曲的世界模型论文](docs/discussions.md#disc239)。
- **2026-12-18** 收录 [50 个 GitHub Trending 项目](docs/github-trending.md)，[热点人物](docs/people-in-the-news.md)整理了 30 条讨论，附小红书、脉脉、知乎和 X 的原帖，区分本人回应、机构答复和待核实消息。
- **2026-12-18** 新增 [45 条 GitHub 话题](docs/github-discussions.md)，涉及开源协作、Agent 记忆与自进化、强化学习、推理和评测，另附 15 条关联链接。
- **2026-12-16** [四个方向的大厂面经](docs/interviews/frontier-cases.md)新增 51 篇记录和 153 个问题，另补充腾讯算法岗二面内容。
- **2026-12-16** 补充[十个前沿实验](docs/technology/frontiers-2026-12.md#labs)，每篇附可运行代码、预期输出和两道面试题。
- **2026-12-16** 新增[土豆姐 pstack 中文导读](docs/technology/lauren-tan-pstack.md)、[12 月前沿论文选读](docs/technology/frontiers-2026-12.md)和 12 道配套练习。 [网页版查教程](https://pyramiding.github.io/llm-interview-warehouse/?view=resources&q=%E5%9C%9F%E8%B1%86%E5%A7%90#library)
- **2026-12-11** 整理六家大模型团队的 44 位负责人和研究者，附公开任职或贡献出处、主页及代表作。 [六家大模型团队人物](docs/people-model-teams.md)
- **2026-12-11** 人物目录新增 22 位字节相关人物，补充 4 位已有档案的论文与学术入口。 [字节跳动与 Seed 人物](docs/people-bytedance-seed.md)
- **2026-12-11** 新增 23 篇面经、17 条官网岗位、5 份备考资料和 8 条话题。 [更新详情](docs/incremental-2026-12-11.md)
- **2026-12-04** 新增 [Agent 开发专项](docs/topics/07-agents-and-tool-use.md#agent-development) 72 道模拟题，覆盖工具调用、MCP/A2A、上下文、评测和运行时等 12 个方向。 [网页版](https://pyramiding.github.io/llm-interview-warehouse/?view=questions&topic=07#library)
- **2026-12-01** 增加[岗位备战路线](docs/preparation/role-preparation.md)、[复现记录](docs/technology/reproduction.md)、[模拟面试](docs/career/mock-interviews.md)、[技术实测](docs/career/benchmarks.md)、[27 届校招](docs/career/campus-2027.md)、[项目作品集](docs/career/portfolio.md)和[算法竞赛清单](docs/career/competitions.md)。整理了首页入口和手机端导航。
- **2026-11-20** 新增 35 篇面经和 47 条官网岗位，复核 39 条已有岗位。 [更新详情](docs/incremental-2026-11-20.md)
- **2026-11-06** 复核 8 篇面经，补充 32 条改写问题和可读范围说明。 [复核记录](docs/source-verification-2026-11-06.md)
- **2026-11-05** 回补应用算法和 LLM Infra 面经、参考资料，以及细分方向索引。 [方向扩充](docs/expansion-applications-infra-2026-11-05.md) · [当天较早的更新](docs/incremental-2026-11-05.md)

此前的[11 月 2 日更新](docs/incremental-2026-11-02.md)、[牛客与 LeetCode 补录](docs/nowcoder-leetcode-2026-10-23.md)、[其他平台补录](docs/platform-expansion-2026-10-23.md)及各方向的[收录情况](docs/coverage.md)仍可查阅。

## 本地检索与验证

`data/` 保存源数据，下面的检索和检查命令只用到 Python 标准库。

```sh
# 按关键词、方向或公司检索
python3 tools/search.py GRPO
python3 tools/search.py --interviews --topic 06
python3 tools/search.py --interviews --company 字节跳动
python3 tools/search.py --interviews --specialty infra-kernel

# 生成索引，检查链接、内容结构与算例
python3 tools/build_indexes.py
python3 tools/validate.py
python3 tools/check_examples.py
python3 tools/build_site.py
python3 tools/check_site.py
```

检索可叠加 `--year`、`--platform` 和 `--domain`。显存、LoRA 和 DPO 的小型算例可以运行 `python3 tools/interview_math.py`。

## 补充与纠错

- 有可公开的面经原帖，可以附上链接、日期和岗位。 [提交来源](https://github.com/Pyramiding/llm-interview-warehouse/issues/new?template=source.yml)
- 发现错误，写明题目编号或页面位置。 [提交纠错](https://github.com/Pyramiding/llm-interview-warehouse/issues/new?template=correction.yml)
- 修改源数据和生成索引的步骤见[贡献说明](CONTRIBUTING.md)。

原创文字采用 CC BY 4.0，工具代码采用 MIT。第三方内容保留原许可与权利。 [许可证](LICENSE.md)
