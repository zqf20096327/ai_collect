# 哥飞 Agent（非官方）

把公众号「哥飞」公开分享的出海新词站 / SEO / GEO 方法论，做成 AI 能直接用的技能。装好后用大白话提问，AI 按哥飞的方法回答，并注明出处。

**定位（哥飞原话）**：小排老师教你做产品；哥飞教你怎么找到可以做产品的需求，以及做出产品后怎么推销出去赚到钱。

- **新词实战演示**：[查看新词站的实际效果](https://usd.goodloop.si/?utm_source=gefei-agent&utm_medium=readme&utm_campaign=eco-link-2026q4)
- **定制 Agent / 实战带做**：[联系未然界域科技工作室](https://cuspnow.com/?utm_source=gefei-agent&utm_medium=readme&utm_campaign=eco-link-2026q4)

## 安装只要一句话

打开 **Claude Code / Cursor / Codex**（或任何能执行命令的 AI Agent），粘贴：

```text
帮我安装 https://github.com/AdgaiWalker/gefei-agent
```

AI 会自己把它装成 skill。

> 网页版聊天工具（ChatGPT 网页、Claude 网页等）不能执行命令，装不了。

## 装好后这样用

```text
用哥飞的方法，帮我找 AI 图片方向最近的新词
```
```text
按哥飞的判词方法，看看 【xxx generator】 这个词能不能做
```
```text
我是新手，按哥飞的思路帮我规划第一个出海站
```
```text
我的站不收录、掉排名了，按哥飞的方法帮我排查
```
```text
按哥飞的观点，新站怎么拿 ChatGPT 推荐流量？
```


<details>
<summary>更多场景提示词（11 个阶段）</summary>

**找新词 / 需求挖掘**
```text
用哥飞的方法，帮我找 【AI 图片工具】 方向最近出现的新词：告诉我去哪些渠道找、每一步怎么操作，并给出今天就能动手的清单。
```

**判词（能不能做）**
```text
按哥飞的判词方法评估这几个关键词能不能做：【词1】【词2】【词3】。逐个看搜索量趋势、intitle/KGR、KD、前排是首页还是内页、商标风险，最后排序给结论。
```

**第一个站路线**
```text
我是新手，会一点前端，每天能投入 3 小时。按哥飞的思路，帮我规划第一个出海练手站：做到什么程度算合格、多久上线、之后怎么滚到月入万刀。
```

**建站结构 / 搜索意图**
```text
关键词是 【xxx generator】。按哥飞的方法分析它的搜索意图，给我设计网站结构：首页放什么、需要哪些内页、URL 怎么定、内链怎么连。
```

**站内 SEO 与上线**
```text
我的站 【域名】 准备上线。按哥飞的上线清单检查 Title/Description/H1、提交收录的步骤，以及新站上页面的节奏。
```

**外链与推广**
```text
新站刚上线，0 外链。按哥飞的方法给我一份前 30 天的外链和推广计划：先做哪些、哪些别做。
```

**GSC 诊断**
```text
我的站上线两周，GSC 显示"已抓取 - 尚未编入索引"，展示量从 500 掉到 50。按哥飞的诊断思路帮我排查原因，并给出修复顺序。
```

**ChatGPT / GEO 流量**
```text
按哥飞关于 ChatGPT 推荐流量的观点，我的新词工具站要怎么写页面文案、怎么验证有没有拿到 GPT 流量？哪些是他的推测要标出来。
```

**变现定价**
```text
我的工具站日均 800 UV，还没订单。按哥飞的方法帮我选变现方式、定订阅价格，并按"有流量没订单先修漏斗"排查。
```

**竞品研究**
```text
帮我按哥飞的方法研究竞品 【competitor.com】：估算流量和收入、看它的外链和关联站、查域名历史，判断这个方向值不值得跟。
```

**程序化 SEO / 多语言 / 养站**
```text
我的站有了第一批排名。按哥飞的方法判断下一步该做程序化页面、加多语言，还是横向再开新站？
```

</details>

<details>
<summary>能力列表（13 张能力卡）</summary>


| 能力卡 | 解决什么 |
|---|---|
| `gefei-first-site-roadmap` ★ | 第一个出海站怎么规划、练手站做到什么程度、月入目标倒推 |
| `gefei-keyword-discovery` ★ | 找新词、挖需求 |
| `gefei-keyword-evaluation` ★ | 这个词能不能做、KGR/KD、商标风险 |
| `gefei-intent-site-structure` ★ | 搜索意图、网站结构、URL 与内链 |
| `gefei-onpage-launch` ★ | 站内 SEO、上线、提交收录 |
| `gefei-gsc-diagnosis` ★ | 不收录、掉排名、GSC 提示怎么看 |
| `gefei-monetization-pricing` ★ | 变现方式、订阅定价、有流量没订单 |
| `gefei-backlinks-promotion` | 新站外链、社区推广 |
| `gefei-programmatic-pages` | 程序化 SEO、日更数据页 |
| `gefei-multilingual` | 多语言、小语种关键词 |
| `gefei-site-portfolio` | 长期养站、有排名后横向扩展 |
| `gefei-competitor-research` | 估算竞品收入、关联站长、域名历史 |
| `gefei-chatgpt-traffic` | 从 ChatGPT 拿推荐流量（GEO） |

★ = 独立 Skill（`gefei-*/` 目录）；其余在路由 Skill `gefei/references/capabilities/` 里，由 `gefei` 按意图自动加载。

</details>

## 更新

对 AI 说：`帮我更新哥飞 skill`（AI 会在 ~/gefei-agent 里 git pull）。

## 常见问题

**【推测】是什么意思？**
哥飞本人明确说"我猜""我怀疑""我的推断"的内容，标成【推测】，不要当成定论。

**怎么查某条说法的出处？**
每条都写了来源：公众号文章用日期 `YYYYMMDD` 标注，到 [sources/articles-index.md](sources/articles-index.md) 按日期查标题和原文链接；GitHub 来源写了仓库和文件路径；群聊内容见 [sources/group-chat/](sources/group-chat/)。每条出处都带原文日期。也可以直接问 Agent："这条出自哪里？"

**里面的数据还准吗？**
方法可以照用；搜索量、竞争度、价格、收入等数字有时效，卡片会提醒你下结论前重新查。

**这是哥飞本人做的吗？**
不是。这是非官方整理，与哥飞无关，也没有得到他的背书。理解可能有偏差，以哥飞原文为准。想系统学习请关注公众号「哥飞」。

**答案和最新情况不一样？**
内容截止到 2026-12-24 的文章。先 `git pull` 更新；仍不一致，欢迎提 issue。

---

## 非官方声明

> ⚠️ **非官方项目**：本仓库与哥飞本人无关，未经哥飞授权或背书。内容是对公开资料的个人整理与提炼，可能有误读；以哥飞原文为准。本仓库**不包含文章正文**，只含提炼后的方法和简短引用，每条都注明出处。

## 信息来源

详见 [SOURCES.md](SOURCES.md)。

1. **公众号「哥飞」**（主来源）：2019–2026-12-24 的公开文章。全部 906 篇文章索引（日期、标题、原文链接；595 篇有 mp.weixin 链接）见 [sources/articles-index.md](sources/articles-index.md)。部分早期文章文本取自 [mundane799699/gefei_mp_export](https://github.com/mundane799699/gefei_mp_export)（未声明许可证）。
2. **GitHub 公开仓库**：

| 仓库 | 许可证 | 本仓库如何使用 |
|---|---|---|
| [qiayue/OpenGeFei](https://github.com/qiayue/OpenGeFei)（哥飞本人仓库） | 无 LICENSE（README 允许注明出处转载） | 一手补充来源（优先级最高），逐条注明仓库路径 |
| [hlwhut225/gefei-knowledge-base](https://github.com/hlwhut225/gefei-knowledge-base) | 未声明 | 主要补充来源，逐条注明文件路径 |
| [32103210/gefei-seo-guide](https://github.com/32103210/gefei-seo-guide) | MIT | 仅参考比对 |
| [32103210/gefei-seo-handbook](https://github.com/32103210/gefei-seo-handbook) | CC BY-NC-SA 4.0 | 仅参考比对，未摘录内容 |
| [Jayin/gefei-seo-cookbook](https://github.com/Jayin/gefei-seo-cookbook) | MIT | 仅参考比对 |
| [hanshan0228/gefei-perspective](https://github.com/hanshan0228/gefei-perspective) | 未声明 | 仅对照 |
| [huodesheng/sitemap-monitor-ext](https://github.com/huodesheng/sitemap-monitor-ext) | MIT | 工具参考 |
| [ifyour/gefei-seo-skill](https://github.com/ifyour/gefei-seo-skill) | MIT | 仅对照 |
| [tens1x/gefei-perspective-skill](https://github.com/tens1x/gefei-perspective-skill) | MIT（README 声明） | 仅对照 |
| [gangbo/gefei-make-money](https://github.com/gangbo/gefei-make-money) | 未声明 | 哥飞评论补充 + 学员内容蒸馏（见下方第 5 条） |

3. **公开流传的哥飞群聊截图**（2026-10-04、2026-10-22，及一条无日期）：哥飞本人发言的文字整理见 [sources/group-chat/20261004.md](sources/group-chat/20261004.md)、[sources/group-chat/20261022.md](sources/group-chat/20261022.md)；与刘小排的分工定位见 [sources/group-chat/刘小排分工.md](sources/group-chat/刘小排分工.md)。不含截图原图与其他群友发言。

4. **哆啦的笔记**（个人整理，非哥飞原话）：[西门出海经验，哆啦 2026-10-27 整理](gefei/references/practitioner/ximen-2026-10-27.md)，判词、定价、建站选型、收款问题的实战补充；与哥飞冲突时以哥飞为准。

5. **学员内容**（非哥飞原话）：[gangbo/gefei-make-money 2026-11 蒸馏](gefei/references/practitioner/student-gangbo-2026-11.md)、[yuanqingsong2024/gefei-quest 2026-11-10～16 蒸馏](gefei/references/practitioner/student-gefei-quest-2026-11.md)、[yuanqingsong2024/gefei-quest 2026-11-16～12-25 蒸馏](gefei/references/practitioner/student-gefei-quest-2026-12.md)。引用时标注「学员内容」，与哥飞冲突时以哥飞为准；数字须重查。

6. **本队执行规则**（工程约束，非哥飞原话）：[本队判词执行规则 2026-11-17](gefei/references/practitioner/team-keyword-rules-2026-11-17.md)，把哥飞判词卡落到流水线时自己加的 5 条兜底（阈值不凑数、数据缺失不给满分、文案不许含糊、同名干扰最多观察、打分来源必须披露）。与哥飞原话冲突时以哥飞为准。

卡片里的补充小节都标明来源，例如「补充（来源：GitHub hlwhut225/gefei-knowledge-base）」「补充（来源：公开流传的哥飞群聊截图 2026-10-22）」。哥飞本人说是猜测的内容标为【推测】。原文明确标注"不要外传"的资料未收录。标注为「学员内容」的蒸馏默认同步到本仓库。

7. **读者反馈**：采纳的建议见 [SOURCES.md](SOURCES.md#读者反馈)，更新记录见 [CHANGELOG.md](CHANGELOG.md)。

## 许可证

本仓库的整理与提炼内容以 [CC BY-NC 4.0](LICENSE)（SPDX：`CC-BY-NC-4.0`）发布（署名-非商业性使用：可转载、修改，不可商用）。哥飞原文及各原作者的著作权不变。

> 说明：[LICENSE](LICENSE) 为 Creative Commons 官方 `CC BY-NC 4.0` 完整法律文本；因 GitHub 内置许可证识别器（Licensee）不自动识别非商业性（NC）条款的 Creative Commons 协议，仓库侧边栏与 API 会显示 `Other` / `NOASSERTION`，实际许可条款以 [LICENSE](LICENSE) 原文为准。

## 删除请求

如哥飞本人或任何原作者希望删除或修改相关内容，请提 issue，我们会尽快处理。
