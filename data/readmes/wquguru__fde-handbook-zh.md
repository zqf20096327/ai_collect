<p align="center">
  <a href="https://wquguru.github.io/fde-handbook-zh/"><img src="assets/banner.png" width="800" alt="FDE 手册：把 AI agent 带进企业"></a>
</p>

<h1 align="center">FDE 手册</h1>

<p align="center">把 AI agent 带进企业的中文实战手册：FDE 学习路径、5 阶段 13 步方法论、一个贯穿到底的案例，和 5 份拿走就用的模板。</p>

<p align="center">
  <a href="https://wquguru.github.io/fde-handbook-zh/"><img src="https://img.shields.io/badge/在线阅读-wquguru.github.io-D97757?style=for-the-badge" alt="在线阅读" height="36"></a>
  <a href="https://wquguru.github.io/fde-handbook-zh/templates/"><img src="https://img.shields.io/badge/模板-直接复制-141413?style=for-the-badge" alt="模板" height="36"></a>
  <a href="https://x.com/wquguru"><img src="https://img.shields.io/badge/Follow-@wquguru-000000?style=for-the-badge&logo=x&logoColor=white" alt="Follow @wquguru on X" height="36"></a>
</p>

<p align="center">⭐ 觉得有用就点个 Star，让更多想做 FDE、想把 agent 落地的人找到它</p>

<p align="center">
  <a href="https://wquguru.github.io/fde-handbook-zh/"><img src="assets/preview.png" width="800" alt="手册网站的桌面端和手机端首页：左侧是标题和 13 步路线图，右侧是同一页面的手机版"></a>
</p>

## 这是什么

FDE（Forward Deployed Engineer，驻场工程师）坐到客户那边，把 AI 从一个想法做成每天在生产里跑的 agent。Anthropic 最近把 FDE 做成了一条正式的学习路径，FDE 团队也在 2026-12-07 公开了他们从想法到生产的完整方法论。

这本手册把两样东西整理成中文，再补上原创的图解、贯穿案例和模板。

## 你会拿到

| 部分 | 内容 |
|---|---|
| [学习路径](https://wquguru.github.io/fde-handbook-zh/path/) | 11 门课按顺序排好，8 门免费课附官方链接，3 门只给合作伙伴的课用公开资源补齐 |
| [13 步方法论](https://wquguru.github.io/fde-handbook-zh/method/) | 排优先级 → 发现与设计 → 构建、评估、验证 → 上线 → 持续运营，每一步一个关键动作 |
| [贯穿案例](https://wquguru.github.io/fde-handbook-zh/case/) | 用一个报销审核 agent（虚构）从第 1 步走到第 13 步 |
| [模板](https://wquguru.github.io/fde-handbook-zh/templates/) | 适配度检查表、需求文档 ARD、验收标准表、评估集与爬坡记录、上线检查清单 |

## 13 步一览

| 阶段 | 步骤 | 关键动作 |
|---|---|---|
| 1 排优先级 | 01 给场景排优先级 | 能写成代码的先拆出去，权限和安全评审第一天就启动 |
| 2 发现与设计 | 02 摸清场景 | 需求文档第一天就开，空白处就是下次访谈的议程 |
| | 03 设计 agent 架构 | 目标流程写得和现状一样细 |
| | 04 设计 agent 平台 | 一个企业或事业部一套平台 |
| | 05 定验收标准 | 进生产测试前锁死 |
| 3 构建、评估、验证 | 06 做原型 | 第零天就做出能演示的原型 |
| | 07 建评估集 | 用真实生产快照，合成数据只用在最早的原型 |
| | 08 对着评估爬坡 | 先修最常见的失败，先定预算和停止条件 |
| | 09 搭生产环境 | 上线前跑一次生产冒烟测试 |
| | 10 影子模式 | 越早进影子模式越好 |
| 4 上线 | 11 上线签字 | 决策应当近乎机械 |
| 5 持续运营 | 12 规划放量 | 回滚条件具体到值班的人不开会就能执行 |
| | 13 维护 agent | 换模型也要跑回归评估 |

> 构建很少是最慢的一环。拖慢 agent 项目的，是环境搭建、系统权限、专家时间、范围界定和签字。

## 本地运行

```bash
npm install
npm run dev      # http://localhost:5173/fde-handbook-zh/
```

内容都在 `docs/` 下，是普通 Markdown；交互图解是 `docs/.vitepress/theme/components/` 里的 Vue 组件。推到 `main` 会自动部署到 GitHub Pages。

## 常见问题

<details>
<summary>这是 Anthropic 官方的吗？</summary>

不是。这是 [@wquguru](https://x.com/wquguru) 整理的非官方学习指南，与 Anthropic 没有关联，也未获其认可。方法论出处见 [官方资源](https://wquguru.github.io/fde-handbook-zh/resources)，有出入以原文为准。

</details>

<details>
<summary>是翻译吗？</summary>

不是逐句翻译，也没有搬运课程内容。方法论用自己的话重写，图解、案例和模板是原创。只给合作伙伴的课程我们没有看过，也不会写它们的内容。

</details>

<details>
<summary>案例是真实项目吗？</summary>

不是。报销审核案例是虚构的，只用来演示方法怎么落地。

</details>

## 参与

- 发现错误、想补充：[提 Issue](https://github.com/wquguru/fde-handbook-zh/issues) 或直接 PR
- 更新和后续拆解：X [@wquguru](https://x.com/wquguru)

## 出处

- Anthropic FDE 团队：[How Anthropic's engineers turn ideas into AI agents](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents)（2026-12-07）
- [Claude Academy](https://academy.claude.com/courses)

## License

文档内容采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hans)，代码（主题与组件）采用 MIT。Claude、Anthropic 为 Anthropic PBC 的商标。
