# Resume Optimizer · 简历优化助手（agent/大模型方向）

面向技术岗位的中英文简历修改 Skill。把岗位要求对应到已有证据，写清个人贡献，保留真实的评测范围。

## 一分钟看效果

以下为虚构案例。用户负责知识库的文档切分与检索评测，回答生成由同事完成。用户对比了两种切分方案并整理了漏召回案例。项目只在离线测试中验证，岗位要求包含检索、生成和服务部署。

**原稿**

> 参与智能知识库建设，提升了整体问答准确率。

**改写后**

> 负责知识库文档切分与离线检索评测，对比不同切分方案并整理漏召回案例。

如果没有实际做过方案对比和错例整理，保留“负责知识库文档切分与离线检索评测”即可。岗位要求中的生成和部署没有个人证据，不能直接补入技能栏。

## 在 Codex 中使用

将 [技能目录](skills/resume-optimizer) 完整复制到用户的 Codex 技能目录，保留 references 子目录。默认入口为 `~/.codex/skills/resume-optimizer/SKILL.md`。自定义 CODEX_HOME 时使用其下的 skills 目录。若已有同名版本，先核对差异。开启新会话后尝试以下请求。

```text
$resume-optimizer 请根据这份 JD 只改我的项目经历，最多三条。缺少的岗位要求单独告诉我。
```

```text
$resume-optimizer 帮我把项目压缩成适合在线简历的两行。没有实测数据，保留已交付内容。
```

```text
$resume-optimizer Rewrite the internship in English. Keep the offline evaluation scope and distinguish my contribution from the team's work.
```

## 功能与限制

- [JD 匹配](skills/resume-optimizer/references/jd-tailoring.md) 结合岗位职责分析证据与差距。
- [STAR 改写](skills/resume-optimizer/references/star-playbook.md) 将项目背景、个人行动和结果整理成可核实的经历。
- [版式与措辞](skills/resume-optimizer/references/structure-and-wording.md) 支持整份优化和指定段落精简。
- [投递前检查](skills/resume-optimizer/references/review-checklist.md) 核查归属、时间、数字和措辞。评分仅供修改参考，不模拟真实招聘筛选。
- [文件交付](skills/resume-optimizer/references/document-delivery.md) 依赖宿主提供的文档编辑与渲染工具。此仓库不包含 Word 引擎或 PDF 转换器。

技能本身只包含指令与参考文档。处理私人简历前请确认宿主的数据处理方式。公开 issue 请使用虚构或已脱敏的材料。可用[行为测试清单](tests/scenarios.md)手动复测。
