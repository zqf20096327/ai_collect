# AI Agent 面试宝典

**110 道面试题 · 330 个追问 · 4 套模拟面试 · 29 章工程原理**

准备 AI Agent 或大模型应用开发面试？先用 60 秒讲清一个项目决策，再练习面试官会怎样追问。覆盖 RAG、MCP、Function Calling、记忆、多 Agent 协作、评测和系统设计。

**[在线抽题自测](https://harrytted.github.io/ai-agent-interview-playbook/practice/drill/) · [面试精选 20 题](practice/sprint.md) · [7 天冲刺](practice/sprint.md#七天冲刺) · [全部 110 题](docs/question-index.md)**

## 创建工单等了十秒还没响应，能直接重试吗？

![工单服务已经写入，但响应在返回途中丢失。先按原操作编号核对结果。](website/assets/timeout.svg)

<details>
<summary>展开参考回答和追问</summary>

我会先把状态记为“结果未知”。超时只能说明调用方没收到响应。用原操作编号查到工单，就直接返回工单号。如果接口支持幂等重试，沿用相同的键和参数。既查不到又无法保证幂等时，暂停自动重试，转人工核对。

**追问：本地已经有去重表，为什么还会创建两张工单？**

远端可能已经写入，本地却在保存结果前崩溃。恢复后，本地表里没有成功记录。此时换一个编号重发，远端就可能当成新请求。

[看 Q042 的完整解析](questions/Q042.md) · [动手复现崩溃恢复](examples/advanced/README.md)

</details>

再试两题：[检索到正确文档，回答为什么还会错？](questions/Q024.md) · [企业知识库客服 Agent 怎么设计？](questions/Q049.md)

## 按面试时间选路线

| 剩余时间 | 练习安排 |
| --- | --- |
| 明天面试 | [先练 10 题](practice/sprint.md#明天面试)，每题说出一个失败场景。 |
| 还有 3 天 | [精选 20 题](practice/sprint.md#三天精选)，每天留出时间重答卡住的追问。 |
| 还有 7 天 | [每天 5 题](practice/sprint.md#七天冲刺)，最后用自己的项目做一次模拟面试。 |
| 有一个月 | [30 天路线](docs/00-roadmap.md)，从基础实验做到项目演示。 |

**[四套模拟面试](practice/mock-interviews.md)** 可按岗位选一轮计时练习。基础与执行 45 分钟，系统设计 60 分钟，项目深挖 30 分钟，进阶系统 60 分钟。

[三题自测与参考答案](practice/three-question-preview.md) · [在线阅读](https://harrytted.github.io/ai-agent-interview-playbook/) · [知识主线](learning/knowledge-map.md) · [19 章进阶目录](advanced/README.md)

<div id="从组成看懂协作"></div>
<div id="基础课程"></div>

## 基础原理

从模型与上下文读起，再看工具怎样执行、证据怎样进入回答、任务状态怎样保存。最后用评测与可靠性章节串起整条链路。

[基础十章目录](learning/README.md) · [模型、工具、记忆与规划的关系图](learning/01-system-map.md#模型工具记忆与规划) · [术语表](learning/glossary.md)

<div id="进阶课程"></div>

## 工程进阶

进阶章节讲运行机制、设计取舍和失效条件。做项目遇到具体问题时，可以直接从对应小节读起。

| 查阅主题 | 用于 |
| --- | --- |
| [RAG 证据排查](advanced/06-agentic-rag.md#分层测量与对照实验) | 区分召回遗漏、排序变化和模型输入里的证据丢失。 |
| [写入超时与恢复](advanced/02-durable-execution.md#外部写入与故障窗口) | 沿原操作编号核对外部结果，判断何时能重试。 |
| [Agent 技能验证](advanced/04-memory-and-skills.md#技能选择与效果验证) | 分别判断技能是否选对、启用后结果是否变好。 |
| [评测改动](advanced/09-evaluation-and-feedback.md#配对差异与不确定性) | 用同一批任务比较版本，分清修复与退步。 |
| [上线与回退](advanced/19-incident-review-and-release.md#回退与在途任务) | 回退版本时核对任务状态，处理已经派发的动作。 |

项目主线：[模型 API](advanced/13-model-api-and-output-contracts.md) → [最小任务服务](advanced/16-service-deployment-and-operations.md#16a--持久接收与只读任务) → [知识摄取](advanced/14-ingestion-and-index-lifecycle.md) → [批准写入与恢复](advanced/16-service-deployment-and-operations.md#16b--批准写入与恢复)。

[进阶十九章目录](advanced/README.md) · [项目工作坊](advanced/project-workshop.md) · [进阶参考资料](advanced/official-learning-map.md)

<div id="知识地图"></div>
<div id="每天怎么学"></div>

## 面试复习

可以先做 [三道试读题](practice/three-question-preview.md)，也可以直接看 [110 题索引](docs/question-index.md)。基础和通用工程题为 Q001–Q056。Q057–Q110 对应进阶第 01–18 章。

[分主题题解](questions/README.md) · [模拟面试](practice/mock-interviews.md) · [复习工具](practice/README.md)

<div id="理解以后再用实验和项目加深"></div>

## 离线实验与项目

文档可直接阅读。下面两条命令需要 Python 3.10+，在仓库根目录执行。第一条抽三道题，第二条验证外部提交后中断怎么恢复。

```bash
python3 scripts/study.py draw --count 3
python3 examples/advanced/runtime_lab.py --scenario replay
```

[走完一次任务](learning/00-first-agent.md) · [基础数学实验](examples/foundations/README.md) · [进阶机制实验](examples/advanced/README.md) · [七天项目路线](docs/engineering/08-project-lab.md)

## 参与完善

发现内容或运行问题，可以通过 [Issue](https://github.com/harrytted/ai-agent-interview-playbook/issues/new) 提交章节位置、预期结果和实际结果。补充内容可按 [贡献指南](CONTRIBUTING.md) 提交 Pull Request。

## 参考资料与延伸阅读

[基础参考资料](learning/verification.md) · [学习资源索引](research/README.md) · [AI 编程字典](https://agent.harrylab.cn/dictionary/) · [Agent 技术博客](https://agent.harrylab.cn/articles/)

仓库内容采用 [MIT 许可](LICENSE)。引用资料和外部项目适用各自的许可。
