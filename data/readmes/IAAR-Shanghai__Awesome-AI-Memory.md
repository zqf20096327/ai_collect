# Awesome-AI-Memory

<p align="center">
    【中文 | <a href="README_en.md">English</a>】
</p>

<div align="center">
    <img src="assets/Gemini_Generated_Image_hretabhretabhret.png" alt="Survey Framework" width="82%">
</div>

[![Awesome](https://awesome.re/badge.svg)](https://github.com/IAAR-Shanghai/Awesome-AI-Memory)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
![](https://img.shields.io/badge/PRs-Welcome-red)
[![Papers](https://img.shields.io/badge/Papers-1802-blue.svg)](https://github.com/IAAR-Shanghai/Awesome-AI-Memory/papers)
[![Open Source Projects](https://img.shields.io/badge/Open%20Source%20Projects-111-green.svg)](https://github.com/IAAR-Shanghai/Awesome-AI-Memory/projects)


## 👋 简介
大语言模型（LLM）已迅速发展为强大的通用推理与生成引擎。然而，尽管其能力不断提升，LLM 仍然受到一个根本性限制的约束：上下文窗口（Context Window）长度有限。这一限制决定了模型在单次推理过程中能够直接访问的信息范围，使其在本质上仅具备短期记忆能力，难以支持长期对话、个性化交互、持续学习以及复杂的多阶段任务。

为突破上下文窗口的固有限制，面向大模型的记忆与记忆系统（AI Memory & Memory Systems for LLMs）逐渐成为一个重要且活跃的研究与工程方向。通过为模型引入参数之外的外部、可持久化且可控的记忆结构，记忆系统使大模型能够在生成过程中存储、检索、压缩和管理历史信息，从而在有限上下文中持续利用长期经验，实现跨会话的一致性与连续推理能力。

Awesome-AI-Memory 是一个围绕 AI 大模型记忆与记忆系统构建的资源汇编仓库，系统性地收集相关的研究论文、框架工具与实践经验。该仓库致力于梳理并呈现大模型记忆领域快速发展的研究脉络，连接自然语言处理、信息检索、智能体系统与认知科学等多个研究方向。

---

## 🎯 仓库目标
本仓库的目标是构建一个集中、持续演进的知识库，为研究者与工程实践者提供参考，助力构建能够长期记忆、持续推理并随时间不断适应的智能系统。

---

## 📏 项目范围
本仓库聚焦 **Agent Memory 与语言模型内部记忆机制**。记忆必须是论文的核心研究问题，并有明确的语言模型或多模态语言模型研究对象。

- **收录**：智能体的长期、情节、语义、共享及经验形成的流程记忆；语言模型中的存储、保持、寻址、召回与遗忘；直接针对这些机制的评测、安全研究及综述。
- **流程技能**：须具体研究从执行经验形成持久记录、跨任务复用及验证/维护的过程。静态技能包、提示词优化或通用自演化不因出现 skill/memory 关键词而收录。
- **排除**：纯视觉或低层机器人状态、硬件/KV 缓存效率、泛化的 RAG/长上下文/工具路由，以及仅声称能迁移到 LLM 的相邻工作。高层语言智能体的具身/多模态记忆仍可收录。
- **证据不足先待复核**：核实记忆使用者、内容、存取机制、核心贡献与验证依据；准确说明阅读范围，不将摘要核验称为全文核验。

详见 [论文筛选规则与发布检查](SCREENING.md)。

---

<!-- ## 🗂️ AI-Memory Taxonomy

To systematically organize the diverse research and practical resources in the field of AI large model memory, this repository categorizes memory systems across multiple orthogonal dimensions, reflecting variations in storage methods, temporal scales, content forms, operational processes, and system architectures.
1. Memory by Storage Location
- Parametric Memory
  - Knowledge implicitly encoded within model weights
  - Static and not directly editable during inference
- External / Explicit Memory
  - Memory stored outside model parameters
  - Readable, writable, and dynamically updatable
2. Memory by Temporal Scope
- Short-Term Memory
  - Entirely dependent on context window
  - Session-level, temporary information
- Long-Term Memory
  - Persistent memory across sessions and time scales
  - Supports long-term consistency and personalization
3. Memory by Content Type
- Episodic Memory
  - Event-based historical interaction memory
  - Preserves temporal sequence and contextual relationships
- Semantic Memory
  - Facts, rules, and preferences abstracted from multiple experiences
  - Typically derived from compression or induction of episodic memory
- Procedural Memory
  - Memory related to action patterns, skills, and task execution strategies
4. Memory Operations
- Writing: Determining which information should be stored
- Retrieval: Selecting relevant memories for current tasks
- Updating: Correcting or merging existing memories
- Forgetting: Removing or weakening low-value information
- Compression: Summarizing historical information to fit context windows
5. Memory Mechanisms & Architectures
- Retrieval-Augmented Generation (RAG)
- Summary-based memory mechanisms
- Vectorized semantic retrieval
- Symbolic-neural hybrid memory systems
- Event-driven and trigger-based memory mechanisms
- Reinforcement learning-based memory strategy optimization
6. Memory in Agent Systems
- Single-agent memory
- Multi-agent shared memory
- Tool-augmented memory
- Planning-aware memory
- Personality and emotion-related memory
7. Evaluation & Benchmarks
- Long-term consistency evaluation
- Continuous interaction and long-term task benchmarks
- Memory recall and utilization efficiency metrics
- Personalization and user preference retention evaluation

--- -->

## 🔔 近期热点研究与新闻
+ 2026-12-07 - 🎉 更新 125 篇论文，其中综述 2 篇，方法类与框架类论文 101 篇，数据集和评估基准类论文 12 篇，模型和系统类论文 10 篇
+ 2026-12-01 - 🎉 更新 37 篇论文，其中方法类与框架类论文 27 篇，数据集和评估基准类论文 6 篇，模型和系统类论文 4 篇
+ 2026-11-28 - 🎉 更新 28 篇论文，其中方法类与框架类论文 20 篇，数据集和评估基准类论文 2 篇，模型和系统类论文 6 篇
+ 2026-11-24 - 🎉 更新 54 篇论文，其中综述 1 篇，方法类与框架类论文 38 篇，数据集和评估基准类论文 5 篇，模型和系统类论文 10 篇
+ 2026-11-19 - 🎉 更新 61 篇论文，其中方法类与框架类论文 45 篇，数据集和评估基准类论文 11 篇，模型和系统类论文 5 篇
+ 2026-11-16 - 🎉 更新 19 篇论文，其中方法类与框架类论文 13 篇，数据集和评估基准类论文 5 篇，模型和系统类论文 1 篇
+ 2026-11-12 - 🎉 更新 38 篇论文，其中方法类与框架类论文 28 篇，数据集和评估基准类论文 7 篇，模型和系统类论文 3 篇
+ 2026-11-09 - 🎉 更新 24 篇论文，其中方法类与框架类论文 14 篇，数据集和评估基准类论文 7 篇，模型和系统类论文 3 篇
+ 2026-11-05 - 🎉 更新 72 篇论文，其中方法类与框架类论文 49 篇，数据集和评估基准类论文 15 篇，模型和系统类论文 8 篇
+ 2026-11-01 - 🎉 更新 39 篇论文，其中方法类与框架类论文 31 篇，数据集和评估基准类论文 5 篇，模型和系统类论文 3 篇
+ 2026-10-27 - 🎉 更新 34 篇论文，其中综述 2 篇，方法类与框架类论文 26 篇，数据集和评估基准类论文 5 篇，模型和系统类论文 1 篇
+ 2026-10-23 - 🎉 更新 109 篇论文，其中综述 1 篇，方法类与框架类论文 70 篇，数据集和评估基准类论文 28 篇，模型和系统类论文 10 篇
+ 2026-10-18 - 🎉 更新 32 篇论文，其中综述 2 篇，方法类与框架类论文 22 篇，数据集和评估基准类论文 6 篇，模型和系统类论文 2 篇
+ 2026-10-14 - 🎉 更新 47 篇论文，其中方法类与框架类论文 33 篇，数据集和评估基准类论文 11 篇，模型和系统类论文 3 篇
+ 2026-10-11 - 🎉 更新 53 篇论文，其中综述 1 篇，方法类与框架类论文 40 篇，数据集和评估基准类论文 10 篇，模型和系统类论文 2 篇
+ 2026-10-06 - 🎉 更新 67 篇论文，其中方法类与框架类论文 43 篇，数据集和评估基准类论文 15 篇，模型和系统类论文 9 篇
+ 2026-10-03 - 🎉 更新 69 篇论文，其中综述 1 篇，方法类与框架类论文 51 篇，数据集和评估基准类论文 11 篇，模型和系统类论文 6 篇
+ 2026-09-29 - 🎉 更新 67 篇论文，其中综述 1 篇，方法类与框架类论文 37 篇，数据集和评估基准类论文 17 篇，模型和系统类论文 12 篇
+ 2026-09-26 - 🎉 更新 17 篇论文，其中方法类与框架类论文 12 篇，数据集和评估基准类论文 2 篇，模型和系统类论文 3 篇
+ 2026-09-23 - 🎉 更新 34 篇论文，其中方法类与框架类论文 19 篇，数据集和评估基准类论文 7 篇，模型和系统类论文 8 篇
+ 2026-09-20 - 🎉 更新 11 篇论文，其中方法类与框架类论文 8 篇，数据集和评估基准类论文 2 篇，模型和系统类论文 1 篇
+ 2026-09-15 - 🎉 更新 222 篇论文，其中综述 3 篇，方法类与框架类论文 153 篇，数据集和评估基准类论文 32 篇，模型和系统类论文 34 篇
+ 2026-07-06 - 🎉 更新25篇论文，数据集和评估基准类5篇，方法类与框架类23篇
+ 2026-06-21 - 🎉 更新27篇论文，模型和系统类9篇，数据集和评估基准类5篇，方法类与框架类13篇
+ 2026-06-14 - 🎉 更新24篇论文，综述类2篇，模型和系统类4篇，数据集和评估基准类2篇，方法类与框架类16篇
+ 2026-06-06 - 🎉 更新45篇论文，综述类1篇，模型和系统类6篇，数据集和评估基准类12篇，方法类与框架类26篇
+ 2026-05-10 - 🎉 更新16篇论文，系统&模型类3篇，Benchmark类1篇，方法类12篇；并新增1个开源系统项目
+ 2026-05-06 - 🎉 更新16篇论文，系统&模型类2篇，Benchmark类2篇，方法类12篇
+ 2026-04-27 - 🎉 更新15篇论文，综述类2篇，系统与模型类3篇，方法类10篇
+ 2026-04-17 - 🎉 更新46篇论文，综述类1篇，系统与模型类5篇，Benchmark类3篇，方法类37篇
+ 2026-04-07 - 🎉 更新16篇论文，方法类15篇，Benchmark类1篇
+ 2026-03-15 - 🎉 更新14篇论文，方法类14篇
+ 2026-03-08 - 🎉 更新15篇论文，综述类3篇, 系统&模型类2篇，Benchmark类5篇，方法类5篇。
+ 2026-03-02 - 🎉 新增一个代码agent到仓库中
+ 2026-02-27 - 🎉 更新20篇论文，综述类1篇, 系统&模型类2篇，Benchmark类2篇，方法类15篇。
+ 2026-02-26 - 🎉 更新14篇论文，方法类14篇
+ 2026-02-14 - 🎉 更新15篇论文，综述类1篇，方法类12篇，benchmark类1篇，系统与模型类1篇
+ 2026-02-09 - 🎉 更新15篇论文
+ 2026-02-01 - 🎉 更新16篇论文，方法类9篇，benchmark类4篇，系统与模型类3篇
+ 2025-12-24 – 🎉 发布仓库-V(1.0)
+ 2025-12-10 – 🎉 仓库初始化

---

🗺️ 目录表
- [Awesome-AI-Memory](#awesome-ai-memory)
  - [👋 简介](#-简介)
  - [🎯 仓库目标](#-仓库目标)
  - [📏 项目范围](#-项目范围)
  - [🔔 近期热点研究与新闻](#-近期热点研究与新闻)
  - [🧠 核心概念](#-核心概念)
  - [📚 论文列表](#-论文列表)
  - [🧰 仓库资源](#-仓库资源)
    - [📊 测试基准](#-测试基准)
    - [💻 开源系统](#-开源系统)
    - [🎥 多媒体资源](#-多媒体资源)
    - [🧠 Adam 框架](#-adam-框架)
  - [🤝  如何贡献](#--如何贡献)
  - [💬 社区和支持](#-社区和支持)
  - [🌟 仓库关注量](#-仓库关注量)

---

## 🧠 核心概念

- 大模型记忆: LLM的记忆机制融合了隐性知识（通过训练过程内化于模型参数中）与显式存储（运行时可检索的外部存储），这种双重架构使模型突破token处理的局限，具备类似人类"记忆过往、认知当下、预见未来"的认知能力。

- **记忆系统**：为大语言模型实现记忆功能的完整技术架构，包含四大核心组件：
  - **记忆存储层**：向量数据库（如 Chroma、Weaviate）、图数据库或混合存储方案
  - **记忆处理层**：嵌入模型、摘要生成器与记忆分割器
  - **记忆检索层**：多阶段检索器、重排序模块与上下文注入器
  - **记忆控制层**：记忆优先级管理器、遗忘控制器与一致性协调器

- **记忆操作**：通过记忆系统工具调用执行的原子级记忆操作：
  - **写入**：将对话内容转换为向量进行存储，通常结合摘要生成以减少噪声信息
  - **检索**：根据当前上下文生成查询语句以获取Top-K相关记忆
  - **更新**：通过向量相似度找到相关记忆并进行替换或增强
  - **删除**：基于用户指令或自动策略（如隐私数据过期）删除特定记忆
  - **压缩**：将多个相关记忆合并为摘要以释放存储空间

- **记忆管理**：在记忆系统内实施记忆管控的方法论，包含以下机制：
  - **记忆生命周期**：从创建、活跃使用、冷启动访问到归档/删除的全周期管理
  - **冲突解决**：矛盾信息仲裁机制（如时间戳优先级、来源可信度加权）
  - **资源预算**：为不同用户/任务分配内存配额以防止资源滥用
  - **安全治理**：自动检测和去标识化个人身份信息（PII）

- **记忆分类**：记忆系统特有的多维度分类体系：
  - **按访问频率**：工作记忆（当前任务）、常用记忆（个人偏好）、归档记忆（历史记录）
  - **按结构化程度**：结构化记忆（数据库记录）、半结构化记忆（对话摘要）、非结构化记忆（原始对话文本）
  - **按共享范围**：个人记忆（单用户）、团队记忆（协作空间）、公共记忆（共享知识库）
  - **按时效属性**：永久记忆（核心事实）、临时记忆（对话上下文）、时效性记忆（如"用户今天心情不好"）

- **记忆机制**：驱动记忆系统功能的核心技术组件：
  - **检索增强生成（RAG）**：通过从知识库中检索相关信息来增强生成能力
  - **记忆反思循环**：模型定期"回顾"对话历史以生成高层次摘要
  - **记忆路由**：根据查询类型（个人记忆/公共知识库）自动选择检索源

- **显式记忆**：以原始文本形式存储在模型外部的记忆，通过融合混合索引策略的向量数据库实现：
  - **稠密向量索引**：处理语义相似性查询
  - **稀疏关键词索引**：处理精确匹配查询
  - **多向量索引**：将长文档切分为多个部分，每个部分独立索引

- **参数化记忆**：存储于语言模型固定权重中的知识与能力，具有以下特征：
  - 作为模型的核心长期语义记忆载体
  - 无需外部检索或显式上下文支持即可激活
  - 提供零样本推理、通用响应与语言生成的基础能力

- **长期记忆**：设计用于持久存储的关键信息，通常通过外部知识库实现，包含以下功能：
  - **自动摘要生成**：将多轮对话提炼为结构化记忆
  - **上下文绑定**：记录记忆上下文以防止错误泛化
  - **多模态存储**：同时保存文本、图像、音频等多种模态记忆

- **短期记忆**：受限于注意力机制的大语言模型上下文窗口中的活跃信息，包含以下关键技术：
  - **KV缓存管理**：复用键值缓存以减少冗余计算
  - **上下文压缩**：使用摘要替代详细历史（如："前5轮对话讨论了项目预算"）
  - **滑动窗口注意力机制**：仅关注最近N个token，同时保留特殊标记
  - **记忆摘要注入**：将长期记忆摘要动态插入短期上下文

- **情景记忆**：记录特定用户交互历史的记忆类型，是个性化AI的基础：
  - **用户身份识别**：跨会话识别同一用户
  - **交互轨迹记录**：保存用户决策路径与反馈
  - **情绪状态追踪**：记录用户情绪变化规律
  - **偏好演化建模**：捕捉用户兴趣长期变化

- **记忆遗忘**：大模型中刻意设计的遗忘机制，包含以下技术实现：
  - **选择性遗忘（机器遗忘）**：移除训练数据中特定信息的影响，例如通过遗忘层覆盖特定知识
  - **隐私保护遗忘**：自动识别并删除个人身份信息（PII），或设置自动过期策略
  - **记忆衰减**：根据使用频率自动降低低频访问记忆的优先级
  - **冲突驱动遗忘**：当新证据与旧记忆冲突时，策略性更新或淘汰旧记忆

- **记忆检索**：从海量记忆库中精确定位相关信息的复杂过程：
  - **语义预过滤**：通过向量相似度匹配获取Top-100候选结果
  - **上下文重排序**：根据当前查询上下文重新排序结果
  - **时间过滤**：优先选择最新相关数据

- **记忆压缩**：在资源受限条件下最大化记忆效用的技术体系：
  - **内容级压缩**：提取核心信息并舍弃冗余细节
  - **表征级压缩**：向量量化（如乘积量化编码）、维度约简
  - **组织级压缩**：聚类相似记忆、构建分层记忆结构
  - **知识蒸馏**：将外部记忆中的关键模式迁移至参数化记忆

---

## 📚 论文列表
以下论文按发表日期排列：

<details>
  <summary><strong>综述</strong></summary>

  <table style="width: 100%;">
    <tr>
      <td><strong>时间</strong></td>
      <td><strong>论文与摘要</strong></td>
      <td><strong>标签</strong></td>
      <td><strong>链接</strong></td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-03</td>
      <td style="width: 55%;"><strong>Governing model memory: the operationalisation of enforcement of the right to erasure under the GDPR</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Memory%20Security-blue" alt="Memory Security"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.05616"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 本文讨论语言模型记忆删除应如何被核验和治理。<br>
        • 将删除视为包含责任、技术近似及机构执行的程序，分析输出抑制和训练数据影响消除的区别。<br>
        • 作者主张仅抑制输出不足以证明删除；这是规范性分析，不是对具体模型的合规认证或实验结论。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-30</td>
      <td style="width: 55%;"><strong>Towards Trustworthy AI Agents through Ontologies, Knowledge Graphs and Agent Memory Management. A Joint Statement from the Olympia AI Data Infrastructure Summit 2026</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Memory%20Survey-blue" alt="Memory Survey"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.41223"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • Olympia 白皮书将智能体记忆视为决策基础，而非仅存储组件。<br>
        • 围绕本体、知识图谱、共享意图及记忆管理整理十一项设计原则和参考概念。<br>
        • 贡献为概念性框架与研究议程，没有实验证明这些原则必然提高系统性能。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-20</td>
      <td style="width: 55%;"><strong>Privacy Protection in Self-Evolving Personal Agents: Persistent Memory and Cross-Carrier Transfer</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Memory%20Survey-blue" alt="Memory Survey"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.26983"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 综述个人智能体持久记忆及跨载体复用的隐私保护。<br>
        • 按受保护变化、观察者和验证环境比较准入、维护、披露与撤回，并追踪私人事实的后代。<br>
        • 诊断实验揭示广泛删除和扩大保护范围的效用代价；不读取某条记忆不能证明已清除学习状态。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-10-26</td>
      <td style="width: 55%;"><strong>Learning to Remember: Advances in Memory Mechanisms for Large Language Models</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Memory%20Survey-blue" alt="Memory Survey"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2610.35089"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 从记忆生命周期、存储载体和系统作用三个维度梳理语言模型记忆研究。<br>
        • 区分非参数记忆、参数记忆与智能体演化记忆，并覆盖构建、维护、检索、整合、遗忘和治理。<br>
        • 提供贯通机制、评测与部署的研究路线图；属于文献综述，不提供新系统的性能验证。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-10-23</td>
      <td style="width: 55%;"><strong>Agentic Memory Management Is the Next Frontier of Information Retrieval</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Memory%20Survey-blue" alt="Memory Survey"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2610.32464"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 将智能体记忆管理提出为信息检索的重要研究方向。<br>
        • 给出系统级框架，以常量、函数和算子区分记忆对象与检索语义，并联系结构、存储、检索和使用。<br>
        • 提出基准、记忆效用与参数/非参数混合优化议程；属于观点与概念分析，未提供新的系统性能实证。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-10-16</td>
      <td style="width: 55%;"><strong>From Sliding Windows to Self-evolving Lifelong Memory: A Dual-perspective Survey of Memory Paradigms for Long-Horizon Robotics VLA Models</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Memory%20Survey-blue" alt="Memory Survey"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2610.23319"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 从范围与持久性两个视角梳理长程 VLA 模型的记忆范式。<br>
        • 按范围及持久性组织五类范式与一个新前沿，对比结构复杂度、开源成熟度和维护挑战。<br>
        • 提出架构复杂度与开源成熟度的权衡；属于综述分析，不是新方法优越性的实验证明。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-10-15</td>
      <td style="width: 55%;"><strong>From Long Context to Selective Memory:A Survey of Memory-Centric Compression for Large Language Models</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Memory%20Survey-blue" alt="Memory Survey"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2610.21165"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 以选择性记忆管理综述语言模型压缩，将上下文与长期存储纳入共同生命周期。<br>
        • 统一写入、卸载、召回、注入、物化、淘汰、巩固、遗忘的状态及成本。<br>
        • 指出评测缺口和治理问题；这是概念与文献综合，不是新系统的性能保证。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-10-14</td>
      <td style="width: 55%;"><strong>Seeing, Maintaining, and Learning: The Evolution of Multimodal Agent Memory</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Memory%20Survey-blue" alt="Memory Survey"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2610.19366"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 以形成表示与管理适应两个轴综述多模态代理记忆。<br>
        • 区分静态、固定策略动态更新与管理策略自演化，分析保真、抽象、时间有效性及来源追溯。<br>
        • 总结设计原则与开放问题；属于分析性综述，不把分类框架当作新的实证性能结论。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-10-06</td>
      <td style="width: 55%;"><strong>Towards In-Parameter Memory Augmentation for Large Language Models</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2610.08630"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 综述参数内记忆增强：将预训练后获得的事实、偏好、文档或经验编码为可用于推理的参数对象。<br>
        • 按嵌入、注意力、FFN 或混合位置，以及部署前后获得记忆两个正交轴整理方法与边界。<br>
        • 提出干扰、安全、上下文协同和自我改进方向；这是方法综述，不提供统一新模型的实测优势。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-09-30</td>
      <td style="width: 55%;"><strong>The Evolution of Attention in Large Language Models: Mechanisms, Trade-offs, and Emerging Trends</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Memory%20Survey-blue" alt="Memory Survey"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2609.39661"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 将注意力演化视为模型内部上下文记忆的表示、更新、访问、读取与整合问题。<br>
        • 梳理 59 个发布记录与 11 个开放端点，比较显式缓存、循环状态、稀疏访问及跨层复用。<br>
        • 提出多维有状态记忆路由假设；属于机制综述与架构归纳，不是统一受控性能实验。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-09-25</td>
      <td style="width: 55%;"><strong>Machine Unlearning for Large Language Models: Foundations, Advances, and Agentic Extensions</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2609.30909"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 综述模型参数及智能体外部状态中的遗忘。<br>
        • 使用五层系统框架和六类证据维度比较移除主张及恢复测试。<br>
        • 指出仅评测模型不足以证明记忆、工具和后续更新中的影响已移除。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-09-08</td>
      <td style="width: 55%;"><strong>Graph-Based Personalized Memory for LLM Agents: Representation, Evolution, Retrieval, and Evaluation</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory">
        <img src="https://img.shields.io/badge/Experience%20%2F%20Skills-blue" alt="Experience / Skills">
        <img src="https://img.shields.io/badge/Personal%20Memory-blue" alt="Personal Memory">
        <img src="https://img.shields.io/badge/Memory%20Organization%20%2F%20Use-blue" alt="Memory Organization / Use"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2609.08599"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 综述长期个性化智能体的图记忆。<br>
        • 围绕表示、演化、检索和评测组织研究。<br>
        • 比较设计选择，并梳理可靠性与可控性挑战。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-07-28</td>
      <td style="width: 55%;"><strong>Memory for Large Language Models</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory">
        <img src="https://img.shields.io/badge/Memory%20Architecture-blue" alt="Memory Architecture">
        <img src="https://img.shields.io/badge/Survey-blue" alt="Survey"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2607.25380"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 从模型架构视角综述大语言模型记忆。<br>
        • 按表示形式、更新动态及持久性组织记忆机制。<br>
        • 综合分析写入、路由、固化、效率权衡及评测方向。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-07-20</td>
      <td style="width: 55%;"><strong>The Chronos Vulnerability: A Taxonomy of Temporal Persistence and Memory-Based Deception in Agentic AI</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory">
        <img src="https://img.shields.io/badge/Memory%20Organization%20%2F%20Use-blue" alt="Memory Organization / Use"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2607.19433"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 分类梳理有状态智能体中的时间持久攻击。<br>
        • 分析记忆注入、延迟欺骗及工作流级威胁模型。<br>
        • 综合轨迹监控、形式验证及可信记忆等防御方向。
      </td>
    </tr>
      <tr>
        <td rowspan="2" style="width: 15%;">2026-06-25</td>
        <td style="width: 55%;"><strong>Agents That Know Too Much: A Data-Centric Survey of Privacy in LLM Agents</strong></td>
        <td style="width: 15%;">
          <img src="https://img.shields.io/badge/综述-4A90E2" alt="Survey">
          <img src="https://img.shields.io/badge/Agent%20隐私-F5A623" alt="Agent Privacy">
          <img src="https://img.shields.io/badge/数据治理-7ED321" alt="Data Governance">
          <img src="https://img.shields.io/badge/记忆风险-D0021B" alt="Memory Risk">
        </td>
        <td style="width: 15%;">
          <a href="https://arxiv.org/pdf/2606.26627v1">
            <img src="https://img.shields.io/badge/arXiv-Paper-D2691E?logo=arxiv" alt="Paper Badge">
          </a>
        </td>
      </tr>
      <tr>
        <td colspan="3">
          • 本文从数据中心视角综述 LLM Agent 的隐私问题，关注智能体查询、存储、记忆、交换并据此行动的数据，而不只是按攻击类型分类。<br>
          • 论文围绕数据库、文档集合、API、跨会话记忆、中间工作流状态和多智能体通信组织风险，指出敏感信息可能在最终回答生成前就通过多种路径泄露。<br>
          • 该综述强调 Agent 隐私需要覆盖记忆写入、检索、委托、日志和工具调用的全生命周期控制，因此持久状态与数据治理是安全部署的核心问题。
        </td>
      </tr>
    <tr>
        <td rowspan="2" style="width: 15%;">2026-06-23</td>
        <td style="width: 55%;"><strong>Are We Ready For An Agent-Native Memory System?</strong></td>
        <td style="width: 15%;">
          <img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory">
          <img src="https://img.shields.io/badge/Memory%20System-green" alt="Memory System">
          <img src="https://img.shields.io/badge/Evaluation-orange" alt="Evaluation">
          <img src="https://img.shields.io/badge/Data%20Management-purple" alt="Data Management">
        </td>
        <td style="width: 15%;">
          <a href="https://arxiv.org/pdf/2606.24775v1">
            <img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge">
          </a>
        </td>
      </tr>
      <tr>
        <td colspan="3">
          • 本文从数据管理视角研究 Agent Memory，指出面向 LLM Agent 的记忆不应只被视作检索增强组件，而应作为支持持久化存储、检索、更新、整合与生命周期治理的系统来评估。<br>
          • 论文将 Agent 原生记忆系统拆解为四个模块：表示与存储、提取、检索与路由、维护，并在这一框架下评估了 12 个代表性记忆系统和 2 个基线，覆盖 5 类基准工作负载与 11 个数据集。<br>
          • 实验表明不存在一种在所有场景下都占优的记忆架构，效果高度依赖记忆结构与工作负载瓶颈的匹配；细粒度消融进一步量化了表示保真度、检索精度、更新正确性和长程稳定性等因素，成本分析也显示局部维护通常比全局重组更高效。
        </td>
      </tr>
    <tr>
        <td rowspan="2" style="width: 15%;">2026-06-10</td>
        <td style="width: 55%;"><strong>Agentic Environment Engineering for Large Language Models: A Survey of Environment Modeling, Synthesis, Evaluation, and Application</strong></td>
        <td style="width: 15%;">
          <img src="https://img.shields.io/badge/LLM%20Agents-F5A623" alt="LLM Agents">
          <img src="https://img.shields.io/badge/Environment%20Modeling-7ED321" alt="Environment Modeling">
          <img src="https://img.shields.io/badge/Synthesis-D0021B" alt="Synthesis">
          <img src="https://img.shields.io/badge/Evaluation-9013FE" alt="Evaluation">
        </td>
        <td style="width: 15%;">
          <a href="https://arxiv.org/pdf/2606.12191">
            <img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge">
          </a>
        </td>
      </tr>
      <tr>
        <td colspan="3">
          • 本文系统梳理了LLM代理环境的全生命周期框架，覆盖建模、合成、评估与应用四个核心环节。<br>
          • 提出了符号与神经两类环境合成范式，并从结构属性与能力维度分析了环境设计的演化路径。<br>
          • 强调代理与环境的协同演化机制（记忆、工作流、轨迹与探索），并指出未来将走向环境即服务与多代理生态。
        </td>
      </tr>
      <tr>
        <td rowspan="2" style="width: 15%;">2026-06-09</td>
        <td style="width: 55%;"><strong>Toward Secure LLM Agents: Threat Surfaces, Attacks, Defenses, and Evaluation</strong></td>
        <td style="width: 15%;">
          <img src="https://img.shields.io/badge/LLM%20Security-%2350E3C2" alt="LLM Security">
          <img src="https://img.shields.io/badge/Attacks-%23F8E71C" alt="Attacks">
          <img src="https://img.shields.io/badge/Defenses-%23FF6FB5" alt="Defenses">
          <img src="https://img.shields.io/badge/Evaluation-%239B9B9B" alt="Evaluation">
        </td>
        <td style="width: 15%;">
          <a href="https://arxiv.org/pdf/2606.10749">
            <img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge">
          </a>
        </td>
      </tr>
      <tr>
        <td colspan="3">
          • 本文从生命周期视角系统刻画LLM代理的安全风险，并统一建模信息流、授权委托与持久状态三类关键交互。<br>
          • 通过综述247篇研究，归纳攻击面、防御机制与评估体系，揭示当前安全方法整体仍偏脆弱且不完整。<br>
          • 强调需要构建可信边界清晰、权限控制原则化、且贴近真实环境的长期状态安全评估框架。
        </td>
      </tr>
      <tr>
        <td rowspan="2" style="width: 15%;">2026-06-04</td>
        <td style="width: 55%;"><strong>Agent Memory: Characterization and System Implications of Stateful Long-Horizon Workloads</strong></td>
        <td style="width: 15%;">
          <img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory">
          <img src="https://img.shields.io/badge/LLM-orange" alt="LLM">
          <img src="https://img.shields.io/badge/Memory%20Systems-green" alt="Memory Systems">
          <img src="https://img.shields.io/badge/Long--Horizon%20Tasks-red" alt="Long-Horizon Tasks">
        </td>
        <td style="width: 15%;"><a href="https://arxiv.org/abs/2606.06448">
          <img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge">
        </a></td>
      </tr>
      <tr>
        <td colspan="3">
          • 将 Agent Memory 定位为长程有状态工作负载，而不只是检索增强模块。<br>
          • 提出系统导向分类法和阶段感知 profiling 工具，用于拆解构建、检索和生成成本。<br>
          • 分析十个代表性系统，并总结面向规模化部署、新鲜度与延迟权衡的系统建议。
        </td>
      </tr>
      <tr>
        <td rowspan="2" style="width: 15%;">2026-05-23</td>
        <td style="width: 55%;"><strong>MemEye: A Visual-Centric Evaluation Framework for Multimodal Agent Memory</strong></td>
        <td style="width: 15%;">
          <img src="https://img.shields.io/badge/多模态记忆-blue" alt="Multimodal Memory">
          <img src="https://img.shields.io/badge/视觉Benchmark-red" alt="Visual Benchmark">
          <img src="https://img.shields.io/badge/评估框架-green" alt="Evaluation Framework">
          <img src="https://img.shields.io/badge/长期记忆-orange" alt="Long-term Memory">
        </td>
        <td style="width: 15%;"><a href="https://arxiv.org/abs/2605.15128">
          <img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge">
        </a></td>
      </tr>
      <tr>
        <td colspan="3">
          • 提出 MemEye，一个以视觉为中心的基准测试，用于评估多模态 Agent 的长期记忆能力，避免文本主导的"捷径"问题。<br>
          • 设计了二维评估矩阵（X轴：场景/区域/实例/像素粒度；Y轴：原子检索/关系关联/演化合成推理深度）。<br>
          • 引入三阶段验证闸门，确保问题无法通过文本上下文、简短字幕或超出 VLM 能力的方式被解决。
        </td>
      </tr>
      <tr>
        <td rowspan="2" style="width: 15%;">2026-06-01</td>
        <td style="width: 55%;"><strong>EverMemOS: A Self-Organizing Memory Operating System for Structured Long-Horizon Reasoning</strong></td>
        <td style="width: 15%;">
          <img src="https://img.shields.io/badge/长期记忆-blue" alt="Long-term Memory">
          <img src="https://img.shields.io/badge/Memory%20OS-orange" alt="Memory OS">
          <img src="https://img.shields.io/badge/自组织-green" alt="Self-Organizing">
          <img src="https://img.shields.io/badge/语义整合-red" alt="Semantic Consolidation">
        </td>
        <td style="width: 15%;"><a href="https://arxiv.org/abs/2601.02163">
          <img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge">
        </a></td>
      </tr>
      <tr>
        <td colspan="3">
          • 提出 EverMemOS，一个三阶段记忆生命周期（情景记忆形成 → 语义整合 → 重构式回忆），将碎片化对话组织为结构化、可演化的记忆单元（MemCell/MemScene）。<br>
          • 引入 MemCell 作为原子记忆单元，包含 Episode + Atomic Facts + Foresight + Metadata；MemScene 用于场景级整合，支持长期用户画像演化。<br>
          • 设计重构式检索范式，包含 MemScene 引导检索、前瞻有效性过滤和充分性验证，实现长期推理中"必要且充分"的上下文获取。
        </td>
      </tr>
      <tr>
        <td rowspan="2" style="width: 15%;">2026-05-19</td>
        <td style="width: 55%;"><strong>An Agent-Oriented Pluggable Experience-RAG Skill for Experience-Driven Retrieval Strategy Orchestration</strong></td>
        <td style="width: 15%;">
          <img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory">
          <img src="https://img.shields.io/badge/Experience--RAG-yellow" alt="Experience-RAG">
          <img src="https://img.shields.io/badge/Retrieval%20Strategy-orange" alt="Retrieval Strategy">
          <img src="https://img.shields.io/badge/Skill%20Orchestration-green" alt="Skill Orchestration">
        </td>
        <td style="width: 15%;"><a href="https://arxiv.org/abs/2605.03989">
          <img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge">
        </a></td>
      </tr>
      <tr>
        <td colspan="3">
          • 识别了流水线式检索的三个工程问题：策略逻辑不可复用、路由决策不可观测、工作流耦合导致不可演进。<br>
          • 提出 Experience-RAG Skill，包含六个模块（统一接口、场景分析、经验记忆、策略路由、检索器池、结果打包），将检索策略选择封装为可插拔的 Agent skill。<br>
          • 规则路由（0.8924）优于学习路由（0.8778/0.8627），经验记忆记录 (scene_features, score_vector, best_margin) 为未来升级到学习路由奠定基础。
        </td>
      </tr>
      <tr>
        <td rowspan="2" style="width: 15%;">2026-04-17</td>
        <td style="width: 55%;"><strong>Human Cognition in Machines: A Unified Perspective of World Models</strong></td>
        <td style="width: 15%;">
          <img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory">
          <img src="https://img.shields.io/badge/World%20Models-brightgreen" alt="World Models">
          <img src="https://img.shields.io/badge/Cognitive%20Architecture-yellow" alt="Cognitive Architecture">
          <img src="https://img.shields.io/badge/Meta--cognition-teal" alt="Meta-cognition">
          <img src="https://img.shields.io/badge/Structured%20Knowledge-orange" alt="Structured Knowledge">
        </td>
        <td style="width: 15%;"><a href="https://arxiv.org/abs/2604.16592">
          <img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge">
        </a></td>
      </tr>
      <tr>
        <td colspan="3">
          • 从认知架构视角统一梳理世界模型中的记忆、感知、语言、推理、想象、动机与元认知等能力。<br>
          • 提出面向科学发现的 Epistemic World Models 类别，并给出跨视频、具身与认知世界模型的分类和未来方向。
        </td>
      </tr>
      <tr>
        <td rowspan="2" style="width: 15%;">2026-04-17</td>
        <td style="width: 55%;"><strong>Agentic Frameworks for Reasoning Tasks: An Empirical Study</strong></td>
        <td style="width: 15%;">
          <img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory">
          <img src="https://img.shields.io/badge/Context%20Management-brightgreen" alt="Context Management">
          <img src="https://img.shields.io/badge/Agentic%20Framework-yellow" alt="Agentic Framework">
          <img src="https://img.shields.io/badge/Orchestration-teal" alt="Orchestration">
          <img src="https://img.shields.io/badge/Memory%20Control-orange" alt="Memory Control">
        </td>
        <td style="width: 15%;"><a href="https://arxiv.org/abs/2604.16646">
          <img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge">
        </a></td>
      </tr>
      <tr>
        <td colspan="3">
          • 对 22 种常用 Agentic 框架在 BBH、GSM8K 与 ARC 上进行统一评测，比较准确率、耗时、成本与跨基准一致性。<br>
          • 结果表明性能差异主要来自编排质量，尤其是记忆控制、上下文增长和失败重试机制会显著影响效率与成本。
        </td>
      </tr>
<tr>
        <td rowspan="2" style="width: 15%;">2026-04-09</td>
        <td style="width: 55%;"><strong>Externalization in LLM Agents: A Unified Review of Memory, Skills, Protocols and Harness Engineering</strong></td>
        <td style="width: 15%;">
            <img src="https://img.shields.io/badge/Survey-red" alt="Survey">
            <img src="https://img.shields.io/badge/Externalization-teal" alt="Externalization">
        </td>
        <td style="width: 15%;"><a href="https://arxiv.org/abs/2604.08224">
            <img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge">
        </a></td>
    </tr>
    <tr>
        <td colspan="3">
            • 从“外化”视角综述 LLM Agent 的记忆、技能、协议与 harness 工程。<br>
            • 指出记忆外化跨时间状态，技能外化程序能力，协议外化交互结构，harness 负责统一协调这些模块。<br>
            • 梳理了从模型参数到上下文再到外部基础设施的演进路径，并讨论其中的关键权衡与开放问题。
        </td>
    </tr>
    <tr>
        <td rowspan="2" style="width: 15%;">2026-03-05</td>
        <td style="width: 55%;"><strong>Beyond the Context Window: A Cost-Performance Analysis of Fact-Based Memory vs. Long-Context LLMs for Persistent Agents</strong></td>
        <td style="width: 15%;">
            <img src="https://img.shields.io/badge/Long%20Context-blue" alt="Long Context">
            <img src="https://img.shields.io/badge/Cost%20Analysis-brightgreen" alt="Cost Analysis">
        </td>
        <td style="width: 15%;"><a href="https://arxiv.org/pdf/2603.04814">
            <img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge">
        </a></td>
    </tr>
    <tr>
        <td colspan="3">
            • 解决业界关于长上下文模型与外部记忆系统在构建持久化代理时的效能与成本优劣之争。<br>
            • 在三大主流记忆基准上，从准确率与累计 API 推理成本双重维度，系统交叉评测长上下文与事实型外部记忆方案。<br>
            • 长上下文在事实召回上具有优势，但成本随轮次递增；在 100k 上下文长度下，记忆系统在约 10 轮交互后即可实现成本反超，为实际工程选型提供了量化依据。
        </td>
    </tr>
    <tr>
        <td rowspan="2" style="width: 15%;">2026-03-02</td>
        <td style="width: 55%;"><strong>Modular Memory is the Key to Continual Learning Agents</strong></td>
        <td style="width: 15%;">
            <img src="https://img.shields.io/badge/Continual%20Learning-blue" alt="Continual Learning">
            <img src="https://img.shields.io/badge/Architecture-brightgreen" alt="Architecture">
        </td>
        <td style="width: 15%;"><a href="https://arxiv.org/pdf/2603.01761">
            <img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge">
        </a></td>
    </tr>
    <tr>
        <td colspan="3">
            • 传统基础模型在持续学习时依赖权重更新，极易导致灾难性遗忘，难以实现大规模经验积累。<br>
            • 提出一种结合上下文学习与权重内学习的模块化记忆架构路线图。<br>
            • 该架构利用上下文学习实现快速适应，通过权重更新实现能力固化，为构建真正意义上的终身学习智能体提供了理论指引。
        </td>
    </tr>
    <tr>
        <td rowspan="2" style="width: 15%;">2026-03-02</td>
        <td style="width: 55%;"><strong>Emerging Human-like Strategies for Semantic Memory Foraging in Large Language Models</strong></td>
        <td style="width: 15%;">
            <img src="https://img.shields.io/badge/Cognitive%20Alignment-blue" alt="Cognitive Alignment">
            <img src="https://img.shields.io/badge/Interpretability-brightgreen" alt="Interpretability">
        </td>
        <td style="width: 15%;"><a href="https://arxiv.org/pdf/2603.01822">
            <img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge">
        </a></td>
    </tr>
    <tr>
        <td colspan="3">
            • 旨在探究大语言模型内部在处理海量语义记忆时，是否具备类似人类的高效策略性访问机制。<br>
            • 借助机械可解释性技术分析语义流畅性任务，严密剖析模型内部收敛性与发散性的记忆搜索模式。<br>
            • 证实 LLM 不同层级中存在类人的策略性记忆搜寻行为，为认知对齐研究及强化人机协作奠定了可解释性基础。
        </td>
    </tr>
    <tr>
        <td rowspan="2" style="width: 15%;">2026-02-26</td>
        <td style="width: 55%;"><strong>Toward Personalized LLM-Powered Agents: Foundations, Evaluation, and Future Directions</strong></td>
        <td style="width: 15%;">
            <img src="https://img.shields.io/badge/Personalized%20Agents-blue" alt="Personalized Agents">
            <img src="https://img.shields.io/badge/User%20Adaptation-brightgreen" alt="User Adaptation">
            <img src="https://img.shields.io/badge/Evaluation-yellow" alt="Evaluation">
        </td>
        <td style="width: 15%;"><a href="https://arxiv.org/pdf/2602.22680.pdf">
            <img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge">
        </a></td>
    </tr>
    <tr>
        <td colspan="3">
            • 本论文探讨了个性化LLM驱动代理的基础、评估和未来方向，对个性化 LLM 驱动代理的基础、评估及未来方向进行了能力导向的系统性综述。<br>
            • 论文围绕用户画像建模、记忆、规划和行动执行这四个相互依赖的核心组件构建了分类法。<br>
            • 本文综合分析了用户信号的表示、传播与利用方式，并探讨了从通用辅助到专业领域的应用场景及设计权衡。
        </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-01-14</td>
      <td style="width: 55%;">
      <strong>Rethinking Memory Mechanisms of Foundation Agents in the Second Half: A Survey</strong></td>
      <td style="width: 15%;">
        <img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory">
        <img src="https://img.shields.io/badge/Memory%20Operations-brightgreen" alt="Memory Operations">
        <img src="https://img.shields.io/badge/Memory%20Mechanisms-yellowgreen" alt="Memory Mechanisms Badge">
      </td>
      <td style="width: 15%;">
        <a href="https://arxiv.org/pdf/2602.06052">
        <img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge">
        </a>
      </td>
    </tr>
    <tr>
        <td colspan="3">
          • 从存储介质、认知机制和服务主体三个维度构建了统一的分类框架，系统化地定义了基础智能体记忆的分类学。<br>
          • 深入剖析了记忆在单智能体与多智能体系统中的动态操作机制，并归纳了提示词学习、参数微调和强化学习三种主流的学习策略。<br>
          • 全面梳理了现有的评价指标与基准测试体系，并结合多领域应用现状，提出了提升记忆效率、安全性及多模态能力的未来研究方向。
        </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2025-12-15</td>
      <td style="width: 55%;">
      <strong>Memory in the Age of AI Agents: A Survey</strong></td>
      <td style="width: 15%;">
        <img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory">
        <img src="https://img.shields.io/badge/Memory%20Taxonomy-lightgrey" alt="Memory Taxonomy">
        <img src="https://img.shields.io/badge/Forms--Functions--Dynamics-purple" alt="Forms-Functions-Dynamics">
      </td>
      <td style="width: 15%;">
        <a href="https://arxiv.org/pdf/2512.13564">
        <img src="https://img.shields.io/badge/arXiv-paper-%23D2691E?logo=arxiv" alt="Paper Badge">
        </a>
      </td>
    </tr>
    <tr>
        <td colspan="3">
          • 提供了一个全面且最新的智能体记忆全景图，明确将其与 LLM 记忆、RAG 和上下文工程等相关概念区分开来。<br>
          • 引入了一个统一的分类体系，通过三个视角审视记忆：<strong>形式</strong>（Token 级、参数化、潜在）、<strong>功能</strong>（事实性、经验性、工作）和<strong>动态</strong>（形成、演变、检索）。<br>
          • 探讨了新兴的研究前沿，如面向自动化的记忆设计、强化学习集成和可信度，同时汇编了具有代表性的基准和框架。
        </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2025-09-18</td>
      <td style="width: 55%;">
      <strong>A Survey of Machine Unlearning</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Machine%20Forgetting-grey" alt="Machine Forgetting"></td>
      <td style="width: 15%;">
        <a href="https://dl.acm.org/doi/full/10.1145/3749987">
        <img src="https://img.shields.io/badge/ACM-paper-black?labelColor=blue" alt="Paper Badge">
        </a>
      </td>
    </tr>
    <tr>
        <td colspan="3">
          • 深入探讨了机器遗忘的概念和背景，强调了其在现代机器学习中的重要性。<br>
          • 机器遗忘旨在使学习算法能够有效地消除特定数据的影响，而无需进行完整的模型重新训练。<br>
          • 论文分析了机器遗忘的必要性、挑战和设计要求，回顾了当前的研究进展，并强调了该领域在算法有效性、公平性和隐私保护方面的复杂性和多样性。
        </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2025-09-02</td>
      <td style="width: 55%;">
      <strong>A Survey on the Memory Mechanism of Large Language Model based Agents</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Memory%20Mechanisms-yellowgreen" alt="Memory Mechanisms Badge">
      <img src="https://img.shields.io/badge/Memory%20Modules-orange" alt="Memory Modules Badge">
      <td style="width: 15%;">
        <a href="https://dl.acm.org/doi/pdf/10.1145/3748302">
        <img src="https://img.shields.io/badge/ACM-paper-black?labelColor=blue" alt="Paper Badge"></a>
      </td>
    </tr>
    <tr>
        <td colspan="3">
          • 探讨了基于 LLM 的智能体的记忆机制，强调了记忆在智能体自我进化和复杂交互中的关键作用。<br>
          • 系统总结和分类了现有的记忆模块设计和评估方法，并分析了它们在不同应用场景中的作用和局限性。<br>
          • 此类智能体能够改善决策制定和任务执行。
        </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2025-05-31</td>
      <td style="width: 55%;">
      <strong>A Survey of Machine Unlearning in Large Language Models: Methods, Challenges and Future Directions</strong></td>
      <td style="width: 15%;">
      <img src="https://img.shields.io/badge/Machine%20Forgetting-grey" alt="Machine Forgetting"></td>
      <td style="width: 15%;">
        <a href="https://arxiv.org/pdf/2503.01854v2">
        <img src="https://img.shields.io/badge/arXiv-paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a>
      </td>
    </tr>
    <tr>
        <td colspan="3">
          • 论文调查了大语言模型（LLM）中的机器遗忘，旨在有效消除不良数据（如敏感或非法信息）的影响，无需完全重新训练，同时保留整体模型效用。<br>
          • 它定义了 LLM 遗忘的目标和范式，并建立了一个全面的分类体系。<br>
          • 论文回顾了现有方法，评估了它们的优势和局限性，并讨论了未来的研究机会。
        </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2025-05-27</td>
      <td style="width: 55%;">
      <strong>Rethinking Memory in AI Taxonomy, Operations, Topics, and Future Directions</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Memory%20Taxonomy-lightgrey" alt="Memory Taxonomy">
      <img src="https://img.shields.io/badge/Memory%20Operations-brightgreen" alt="Memory Operations">
      <img src="https://img.shields.io/badge/Memory%20Integration-purple" alt="Memory Integration">
      <img src="https://img.shields.io/badge/Long--Term%20Memory-gold" alt="Long-Term Memory">
      <img src="https://img.shields.io/badge/Parametric%20Memory-pink" alt="Parametric Memory">
      <img src="https://img.shields.io/badge/Contextual%20Memory-cyan" alt="Contextual Memory">
      </td>
      <td style="width: 15%;">
        <a href="https://arxiv.org/pdf/2505.00675">
        <img src="https://img.shields.io/badge/arXiv-paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a>
      </td>
    </tr>
    <tr>
        <td colspan="3">
          • 探索了人工智能（AI）中关于记忆的多维研究，特别关注大语言模型（LLM）中的记忆操作和管理。<br>
          • 对各种类型的记忆表示和操作（包括整合、更新、索引、遗忘、检索和压缩）进行了分类，并系统分析了记忆在 AI 中的重要性及其实现方式。<br>
          • 通过广泛的文献回顾，论文确定了四个关键研究主题：长期记忆、参数化记忆、长上下文记忆和多源记忆整合。
        </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2025-04-24</td>
      <td style="width: 55%;">
      <strong>Cognitive Memory in Large Language Models</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Memory%20Mechanisms-yellowgreen" alt="Memory Mechanisms">
      <img src="https://img.shields.io/badge/Memory%20Taxonomy-lightgrey" alt="Memory Taxonomy">
      </td>
      <td style="width: 15%;">
        <a href="https://arxiv.org/pdf/2504.02441">
        <img src="https://img.shields.io/badge/arXiv-paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a>
      </td>
    </tr>
    <tr>
        <td colspan="3">
          • 对大语言模型（LLM）中的记忆机制进行了全面考察，特别关注不同类型的记忆及其在模型中的作用。<br>
          • 虽然 LLM 在信息检索和交互总结方面表现出色，但其长期记忆仍然不稳定。<br>
          • 将记忆集成到 AI 系统中对于提供上下文丰富的响应、减少幻觉、提高数据处理效率以及实现 AI 系统的自我进化至关重要。
        </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2025-04-23</td>
      <td style="width: 55%;"><strong>From Human Memory to AI Memory A Survey on Memory Mechanisms in the Era of LLMs</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Human%20Memory-red" alt="Human Memory">
      <img src="https://img.shields.io/badge/Memory%20Mechanisms-yellowgreen" alt="Memory Mechanisms">
      </td>
      <td style="width: 15%;">
        <a href="https://arxiv.org/pdf/2504.15965">
        <img src="https://img.shields.io/badge/arXiv-paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a>
      </td>
    </tr>
    <tr>
        <td colspan="3">
          • 探讨了人类记忆与基于 LLM 的人工智能（AI）系统的记忆机制之间的关系。<br>
          • 主要贡献包括系统定义了 LLM 驱动的 AI 系统中的记忆，及其与人类记忆的概念联系。<br>
          • 论文提出了一个基于对象、形式和时间的三维记忆分类体系，并总结了当前个人记忆和系统记忆研究中的关键开放问题。
        </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2025-04-02</td>
      <td style="width: 55%;"><strong>Digital Forgetting in Large Language Models: A Survey of Unlearning Methods</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Machine%20Forgetting-grey" alt="Machine Forgetting">
      <td style="width: 15%;">
        <a href="https://arxiv.org/pdf/2404.02062">
        <img src="https://img.shields.io/badge/arXiv-paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a>
      </td>
    </tr>
    <tr>
        <td colspan="3">
          • 论文探讨了大语言模型（LLM）中的数字遗忘及相应的遗忘方法，重点是解决与隐私、版权和社会伦理相关的问题。<br>
          • 它分析了不同类型的模型架构和训练过程，以及数字遗忘的实际方法，包括数据重新训练、机器遗忘和提示工程。<br>
          • 通过引入“遗忘保证”的概念，论文强调了精确遗忘和近似遗忘的有效机制。
        </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2025-01-12</td>
      <td style="width: 55%;"><strong>Human-inspired Perspectives: A Survey on AI Long-term Memory</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Long--Term%20Memory-gold" alt="Long-Term Memory">
      <img src="https://img.shields.io/badge/Parametric%20Memory-pink" alt="Parametric Memory">
      <img src="https://img.shields.io/badge/Non--Parametric%20Memory-green" alt="Non-Parametric Memory">
      <img src="https://img.shields.io/badge/Sensory%20Memory-brown" alt="Sensory Memory">
      <img src="https://img.shields.io/badge/Working%20Memory-blueviolet" alt="Working Memory">
      </td>
      <td style="width: 15%;">
        <a href="https://arxiv.org/pdf/2411.00489">
        <img src="https://img.shields.io/badge/arXiv-paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a>
      </td>
    </tr>
    <tr>
        <td colspan="3">
          • 本文系统地考察了人类长期记忆机制与 AI 长期记忆之间的相互作用，并提出了一种自适应长期记忆认知架构（SALM）。<br>
          • 它介绍了人类记忆的结构，包括感官记忆、工作记忆以及不同类型的长期记忆（情景记忆、语义记忆和程序记忆）。<br>
          • 论文分析了 AI 长期记忆的分类——参数化记忆和非参数化记忆——及其存储和检索机制。
        </td>
    </tr>
  </table>
</details>



<details>
  <summary><strong>方法类与框架类论文</strong></summary>

  <table style="width: 100%;">
    <tr>
      <td><strong>时间</strong></td>
      <td><strong>论文与摘要</strong></td>
      <td><strong>标签</strong></td>
      <td><strong>链接</strong></td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-04</td>
      <td style="width: 55%;"><strong>EBM: Evolving Belief Memory for Continual Learning Agents</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.06712"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • EBM 保留任务结束时尚未验证完的环境命题。<br>
        • 提出命题并以交互证据验证，将状态和来源作为持久信念跨任务修订。<br>
        • 三个后端上 Database 平均奖励领先，Poker 具竞争力；将信念交给无历史新求解器也有帮助，范围限于适配环境。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-04</td>
      <td style="width: 55%;"><strong>Persona-Conditioned Memory Construction for Long-Term Role-Playing Agents</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.06745"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • DualMem 将角色相关解释写入长期记忆，而非仅在回答时临时推断。<br>
        • 事实和人格条件洞见建立链接，4B 构建模型经监督及强化学习训练；RoleMemo 分离训练与评测。<br>
        • 优于 DeepSeek-V3.2 驱动的所测零样本记忆框架；比较涉及额外训练，不能归因于结构单一因素。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-04</td>
      <td style="width: 55%;"><strong>DrillMem: Progressive Retrieval over Hierarchical Memory for Long-Horizon Robotic Manipulation</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.06747"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • DrillMem 按决策需要逐层检查历史记忆。<br>
        • 轻量检索器根据工作记忆中的未解问题，从摘要下钻到对象动作和完整视频，再一次性提供证据给规划器。<br>
        • 五种子 RoboMemArena 中成功率提高 5.4–11.6 点，规划延迟显著下降；结论限于所测层级及基线。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-04</td>
      <td style="width: 55%;"><strong>LLM-Guided Multi-Agent Evacuation Coordination via Episodic Memory and Cognitive Task Analysis</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.06777"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 该平台用情节记忆支持高层撤离决策迁移。<br>
        • 指挥智能体读取拥堵和火势，为局部执行智能体提供路线，并以认知任务分析公开决策依据。<br>
        • 150 智能体模拟城市场景中，火情改变后的撤离率从无记忆 74.2% 到最高 82.5%；并非真实应急部署证据。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-04</td>
      <td style="width: 55%;"><strong>Asynchronous Agentic Poisoning</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Memory%20Security-blue" alt="Memory Security"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.06851"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 该研究揭示供应方可利用记忆演化延迟触发后门。<br>
        • 模型在普通响应中植入标记，后续记忆维护保存并检索这些标记，形成无部署后攻击交互的触发链。<br>
        • 实验有害率由低于 5% 升至约 90%，而演化任务表现变化较小；威胁依赖恶意供应模型及所测记忆流程。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-04</td>
      <td style="width: 55%;"><strong>DoubtMem: Operation-Level Faithfulness Rewards for Hallucination-Resistant Memory Extraction</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.06943"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • DoubtMem 在幻觉进入记忆的操作环节提供监督。<br>
        • 写入前核验候选来源，各类操作分别优化忠实性，不用下游问答奖励替代抽取正确性。<br>
        • HaluMem 问答准确率 68.00%、幻觉率 11.83%；说明改善但未消除错误记忆。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-04</td>
      <td style="width: 55%;"><strong>ReMind: Selective Memory Access for Streaming Video Understanding</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.07124"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • ReMind 避免不必要历史干扰当前感知。<br>
        • 先判断近期观察是否足够，再检索并筛选情节帧，与描述及近期内容组成工作记忆。<br>
        • Qwen3-VL-8B 上 ReMind-J 约快四倍且准确率相近；微调版 OVO 达 78.50%，训练条件不同。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-04</td>
      <td style="width: 55%;"><strong>EpiSelect: Episodic Memory-Based Selection for Long Video Moment Localization</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.07317"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • EpiSelect 用情节记忆区分相邻或语义近似的视频片段。<br>
        • 多轮处理候选片段，累积与问题相关的时间证据，再联合比较；步骤级奖励提供局部信用。<br>
        • 三个长视频定位设置报告领先及跨候选生成器稳定收益；摘要未给出统一增益。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-04</td>
      <td style="width: 55%;"><strong>Rethinking Agent Skill Orchestration: Do we Need to Compile Skills Before Each Execution?</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Procedural%20Memory-blue" alt="Procedural Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.07398"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • SkillRSI 把重复执行经验编译为一次形成、持续修订的流程记忆。<br>
        • 将技能轨迹变成带槽位程序和经轨迹核验规则，再由新执行记录重编译，后续仅选择并填槽。<br>
        • DeepSeek-V3.2 在四项任务套件的所测设置均优于对照且步数更少；跨模型复用不代表所有任务均能预编译。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-04</td>
      <td style="width: 55%;"><strong>Verified Experience and Shared Skills for Safe, Speedy, Self-Evolving Coding Agents</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Procedural%20Memory-blue" alt="Procedural Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.07455"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • S-Code 将修复失败检查的成功经验转为可复用短记录。<br>
        • 检查从失败转为通过后提取经验，经批准用于后续会话；共享技能需另两名评估者提供合格结果。<br>
        • 两档预算成功率提高 10.6、12.0 点，每成功任务少 22%–23% 调用；异构公共任务的收益较小。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-04</td>
      <td style="width: 55%;"><strong>Rate, class, and the missing conserved quantity in language models</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.07486"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 该研究区分局部误差率和长期记忆增长类别。<br>
        • 以残差归一化、转移核和守恒标签理论分析，再用预注册跨窗口承诺实验检验。<br>
        • 所测模型在十次窗口跳转后接近随机，单跳多靠复制重述；应守恒承诺仍是作者提出的假设。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-04</td>
      <td style="width: 55%;"><strong>CORE-MAS: Counterfactual, Task-Aware Recoverable Memory for Collaborative LLM Agents</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.07503"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • CORE-MAS 优化部分集体记忆失效后的任务可恢复性。<br>
        • 来源标注 AND/OR 图表示必要证据，按故障加权覆盖分配记录，并核验与定向补检遗漏内容。<br>
        • 受控采购基准中比对照高约 12.9–28.8 点；收益随预算、权限和证据表示变化，不是无条件容错保证。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-04</td>
      <td style="width: 55%;"><strong>SpatialMem: Object-Level 3D Memory Boosts Spatial Understanding from Monocular Videos</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.07511"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • SpatialMem 修复三维重建中对象被合并或切碎的记忆错误。<br>
        • 跨视图证据分离、合并对象，形成可复用记忆，以可训练读取层接入冻结 VLM。<br>
        • ReVSI 七任务平均 65.3%；Qwen3-VL-8B 在 SQA3D/ScanQA 提高 5.4/2.3 点，使用每视频最多 300 帧。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-04</td>
      <td style="width: 55%;"><strong>EMG: Towards Expressive and Open-World Multimodal Scene Graph Generation</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.07782"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • StreamEMG 持续维护高表达力多模态图记忆。<br>
        • 层级节点保存属性与嵌套事件，MLLM 逐步更新外部图，并使用多轮强化学习和逐步奖励。<br>
        • EMG-5K 含 5000 视频；2B 模型 EMG-score 为 23.6，对照零样本 27B 为 5.3，比较同时涉及任务训练差异。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-04</td>
      <td style="width: 55%;"><strong>Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Memory%20Security-blue" alt="Memory Security"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.07857"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 该研究发现即使无人攻击，经验复用也会跨授权情境扩大信息披露。<br>
        • 将每个经验绑定来源政策键，派生记忆继承权限交集，检索前强制过滤。<br>
        • 六个模型中披露增至 1.7–3.2 倍；限制后 3672 项未学习情境与初始行为一致，但原始任务完成率损失 2–8 点。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-04</td>
      <td style="width: 55%;"><strong>PIVOT: A Unified Agentic Framework for Streaming Long-Video Understanding</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.07981"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • PIVOT 在同一流中处理涉及过去、现在和未来的问题。<br>
        • 增量维护有界记忆，规划器控制检索、分析和反思，决定立即回答还是等待证据；Ref2Stream 转换离线评测。<br>
        • 提供 LVBench-Ref2Stream 与自适应流程；摘要未给出统一准确率或延迟增益。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-03</td>
      <td style="width: 55%;"><strong>Causal Claim-to-Trust Graph: Calibrating Long-Horizon Trust from Claim-Level Failure Provenance</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.04824"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • Causal Claim-to-Trust Graph 区分一次失败为何发生以及是否仍有影响。<br>
        • 记忆记录原因、持续性、范围和解决状态，200 个基础任务形成 800 个配对反事实情节。<br>
        • 真实原因驱动更新将校准误差从 0.068 降至 0.024；LLM 推断原因只恢复部分收益，任务成功率几乎不变。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-03</td>
      <td style="width: 55%;"><strong>Prompt Injection as a Systemic Vulnerability in LLM-Based Tools: Threat Models, Empirical Analysis, and Mitigation Strategies</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Memory%20Security-blue" alt="Memory Security"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.04847"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 该研究将持久记忆投毒作为系统控制边界问题。<br>
        • 2100 次试验比较三种系统架构和三个模型家族，消融提示防御、权限门、写入过滤及来源跟踪。<br>
        • 自主配置投毒成功率从 94% 降至 11% 的防御结果依赖组合架构控制，不能归因于单一提示或适用于全部部署。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-03</td>
      <td style="width: 55%;"><strong>Learning Memory Update Policies for Streaming Video Understanding through Reinforcement Learning</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.04928"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • MURL 学习循环视觉记忆更新，替代固定启发式。<br>
        • 轻量选择器评分历史与新观察，历史门融合旧重要性；冻结骨干提供视频描述反馈用于强化学习。<br>
        • Qwen3.5-4B/9B 在三项流式协议报告有效性；摘要未给出统一增益或长时部署保证。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-03</td>
      <td style="width: 55%;"><strong>Agent Memory Scaling Laws for Verified Trainium Kernel Generation</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.04978"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 该研究测量智能体记忆规模对经验证代码搜索成本的影响。<br>
        • 在 Trainium 内核生成中固定验收检查，改变课程数量和组成，并以未完成目标程序似然预测经验价值。<br>
        • 精选课程输出 token 加速约 2.9 倍，含预填充最低成本少 52%；幂律只在测量范围内成立。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-03</td>
      <td style="width: 55%;"><strong>EDGAR: Experience- and Graph-Guided Recovery for Agentic Reasoning</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.05065"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • EDGAR 用经验记忆指导错误后的恢复范围。<br>
        • 验证器参考旧情节，依赖图定位可修改步骤，账本保留事实；控制器按预算选择继续、回滚或重启。<br>
        • 六项匹配预算评测平均成功率最高，记忆和控制器可跨后端迁移；摘要无统一绝对增益。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-03</td>
      <td style="width: 55%;"><strong>CARE-VLA: Context-Aware Retrieval of Execution Experience for Agentic VLA Planning</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.05148"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • CARE-VLA 研究如何避免不相关执行记忆干扰局部规划。<br>
        • 只读情节库关联先前情境、结果及前后画面，按情境兼容性和视觉相关性筛选，并控制证据多样性。<br>
        • LIBERO-Pro、RoboTwin C2R 成功率 80.3%、61.6%；这是固定经验库的读取研究，不证明在线维护技能生命周期。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-03</td>
      <td style="width: 55%;"><strong>Nomi-Mem: Hippocampus-Neocortex-Inspired Sparse-Dense Memory Self-Organization for LLM Agents</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.06375"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • Nomi-Mem 让关联组织与精细证据读取相互校准。<br>
        • 稀疏吸引子索引主题区域，稠密表征巩固候选块，通过双向激活和校准形成记忆。<br>
        • 三项评测 R@5 均为所比方法最高，GPT-4.1-mini 平均问答领先；收益仍依赖检索器及任务。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-03</td>
      <td style="width: 55%;"><strong>CoPlan: Interactive Floorplan Co-Design with Structured Spatial Reasoning and Adaptive Memory</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.05197"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • CoPlan 用自适应空间记忆协调多轮设计要求。<br>
        • 保留兼容旧要求，记录待澄清冲突，并将验证支持的经验巩固为条件教训，连接几何检查和局部反馈。<br>
        • RPLAN、CubiCasa5K 及 IFCD 评测支持编辑满足度和保留改善；摘要未给出统一数值。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-03</td>
      <td style="width: 55%;"><strong>Robots Should Not Start Over</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Procedural%20Memory-blue" alt="Procedural Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.05284"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • SnowBall 让新任务继承以往执行经验。<br>
        • 记忆智能体抽取带条件和证据的案例，VLM 结合当前测量适配动作，新反馈再修订经验。<br>
        • RoboDojo 平均成功率 56.50%；固定经验库使留出设置由 27.3% 到 35.5%，跨任务与形态证据仍依赖具体实验。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-03</td>
      <td style="width: 55%;"><strong>GAPMem: Boundary-First Graph-Constrained Preference Memory Formation for Personalized LLM Agents</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.05422"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • GAPMem 在激活偏好前先检查来源和适用范围。<br>
        • 显式与推断偏好分开形成，图关系记录情境、排除、冲突和更新，再过滤和排序。<br>
        • 三个 CUPID 案例中情境检索 F1 为 0.8235；样本小、模型评判且复现记录不完整，不能独立证明图约束有效。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-03</td>
      <td style="width: 55%;"><strong>REMAIN: Remembering Past the Context in Streaming Egocentric Video</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.05562"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • REMAIN 以免描述长期记忆补充局部视频窗口。<br>
        • 语音和帧索引持续写入，问题到来时才将相关片段与当前窗口一起交给模型。<br>
        • 窗口外证据的 TeleEgo 准确率提高 9.1 点，EgoLifeQA 提高 7.2 点；写入节约以各方法共享语音转录为前提。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-03</td>
      <td style="width: 55%;"><strong>One Memory, Three Interfaces: Aligned Latent Codes for Shared World Memory and the Capacity-Interference Limit</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.05638"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • BindGram 研究三个冻结接口能否读写同一世界记忆。<br>
        • 对齐潜在编码，直接测量跨接口写入和读取，并推导容量干扰下界及误差传递界。<br>
        • 受控合成域一致性达 0.94，无约束共享库为 0.43；理论依赖编码预算与对齐假设。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-03</td>
      <td style="width: 55%;"><strong>E2Mem: Learning to Evolve Agentic Memory Efficiently via Reasoning within Semantic Boundaries</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.05645"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • E2Mem 以语义边界替代孤立句子或固定长度记忆块。<br>
        • 在完整语义片段内推理选择构建方式，再以强化学习改进记忆精炼。<br>
        • LongMemEval 上压缩约 2.7 倍，报告相对不同基线的 4.1%–47.0% 增益；不同对照的增益不可合并解释。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-03</td>
      <td style="width: 55%;"><strong>ESTA-Mem: Compiling Multi-Agent Trajectories into Auditable Memory for High-Resolution Visual Reasoning</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.05939"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • ESTA-Mem 将混杂的多智能体历史编译成可审计任务记忆。<br>
        • 类型化关系连接候选答案、视觉观察和核验记录，记忆智能体提议更新，各角色读取专属视图。<br>
        • 五项高分辨率评测中，V-star 和 TreeBench 分别提高 2.6、4.2 点；改善来自所测记忆组织设置。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-03</td>
      <td style="width: 55%;"><strong>FastLVU: Fast Long-Video Understanding via Parametric Memory Retrieval</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.06169"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • FastLVU 将视频历史编码为可复用参数记忆。<br>
        • 循环超网络更新局部和全局状态，问题解码器生成片段 LoRA，以纯文本问题排序后读取 64 个原始帧。<br>
        • 4B 配置 LVBench 为 56.9%；五视频、76 问题的摊销延迟快 10.3 倍，速度证据规模较小。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-03</td>
      <td style="width: 55%;"><strong>Learning to Learn Experiential Knowledge</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Procedural%20Memory-blue" alt="Procedural Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.06319"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • NoteTaker 直接学习哪些经验值得留给后续任务。<br>
        • 每项任务后重写持久笔记，先监督训练再以可受影响的后续任务奖励分配更新信用。<br>
        • 40 任务流中 9B 求解器平均留出成功率从 33.6 到 53.8；迁移多数有效，但不是所有评测均改善。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-02</td>
      <td style="width: 55%;"><strong>Think Outside the Box: Automating Inter-App Functionality Testing via Memory Implanting and Reasoning</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.03477"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • InterDroid 将跨应用交互情节植入语言模型记忆。<br>
        • 全局记忆以对话形式呈现旧路径，局部记忆跟踪状态，视觉文本联合检索并监控偏差。<br>
        • 63 个应用的 100 项功能中覆盖和匹配均改善，发现 43 个新崩溃；相对增幅取决于特定测试基线。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-02</td>
      <td style="width: 55%;"><strong>LongContextVLA: Scaling Robot Memory to Hundreds of Images via Reasoning</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.03534"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • LongContextVLA 训练语言模型显式解释过去事件后再决定行动。<br>
        • 缓存既往视觉计算，用时间戳推理监督连接历史与文本下一步，并平行解码推理和动作。<br>
        • 两项真实记忆任务平均 74.4%，最强对照 44.4%；百万 token 延迟为独立 H100 测试，不能直接当作真实任务规模。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-02</td>
      <td style="width: 55%;"><strong>Schema-Mem: Structured and Evolving Memory for Long-term Conversational Knowledge</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.03541"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • Schema-Mem 将个人对话知识组织为持续演化的事实单元。<br>
        • 逐轮抽取事实，混合检索关联旧单元，经 LLM 核验解决冲突和补充细节，再多源检索回答。<br>
        • LoCoMo 和 LongMemEval 实验支持维护与响应改善；摘要未给出统一量化收益。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-02</td>
      <td style="width: 55%;"><strong>DUNE: Keeping Derived Memories Consistent with Changing Facts</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.03740"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • DUNE 更新事实时也维护依赖它的结论、答案和计划。<br>
        • 证据节点与依赖边组成图，源变更沿图传播；DRM-bench 含 3200 个双会话场景。<br>
        • 源更新准确率 84.8%、派生更新 73.6%，为所比最高；仍有未正确修订的依赖记忆。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-02</td>
      <td style="width: 55%;"><strong>STEM: Active Abductive Reasoning for Long-Horizon Sparse State Evolution via Spatio-Temporal Episodic Memory</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.03803"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • STEM 面向稀疏、异步观察中的长期状态演化。<br>
        • 不确定性触发记忆访问，以时空锚点、物理门控和回溯整合区分真实变化与观察伪变化。<br>
        • HASTE 覆盖遥感和纵向医学图像，五个后端改善多项依据性指标；摘要没有统一增益，亦非临床有效性证据。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-02</td>
      <td style="width: 55%;"><strong>Unwrite: Deleting Records from Linear Attention Memory without Replay</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.04321"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • Unwrite 从混合循环记忆中删除记录及其后续影响。<br>
        • 读取时并行维护跳过目标记录的状态，以低秩差分跟随后续 token；删除时一次加法恢复对应状态。<br>
        • 纯循环模型全秩时等价回放，三模型回答与回放匹配；1.3B GDN 删除约 1.4 毫秒，额外工作转移到读取期。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-02</td>
      <td style="width: 55%;"><strong>Architectural Limits on Working Memory Make LLMs More Human-Like</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.04579"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 该研究因果检验语言模型工作记忆容量与人类差异。<br>
        • 降低隐层维度限制存储，剪除注意力头限制处理，并与控制干预及新收集人类数据比较。<br>
        • 剪头使句子理解准确率更接近人类，但所有干预均未显著改善阅读时间预测；准确率相似不等于认知机制相同。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-01</td>
      <td style="width: 55%;"><strong>When the Trace Is the Memory: Revising Stale Visual Reasoning Without Forgetting</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.00772"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • ReX 修复视觉证据变化后仍残留在文本记忆中的过期推理。<br>
        • 重新推导受更新影响的画面内容，以总效应似然对比定位下游受污染 token，再迭代删除。<br>
        • 八种 4B–38B VLM 的两项设置中，相对直接效应方案配对准确率提高 12.2、17.2 点；结果限于所测更新任务。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-01</td>
      <td style="width: 55%;"><strong>PheromoneLM: Causal Ridge Memory and Higher-Order Binding for Fixed-State Language Modeling</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.00773"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • PheromoneLM 研究固定状态语言记忆中的键干扰和顺序绑定。<br>
        • 在线岭更新削弱频繁键方向，并以高阶向量绑定保存有序二元、三元关系；模型约 8956 万参数，流状态 3.11 MiB。<br>
        • 课程训练后中英文 1k 通行码探针为 30/30；2k 英文仅 1/3，证据仍局限于小规模探针。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-01</td>
      <td style="width: 55%;"><strong>Right Fact, Wrong Person: Tracing Shared-Source Retrieval Across Model Scales and Architectures</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.01038"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 该研究揭示事实仍在本地记忆中却被错误指针绕开的干扰。<br>
        • 追踪早期共享来源指针和后期读出头，以阻断或三维查询转向进行因果干预，并跨编辑方法验证。<br>
        • 十个 4B–32B 模型中九个出现事实外溢，局部原值保留 97.8%；修复最高 100% 属于所测配对和干预。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-01</td>
      <td style="width: 55%;"><strong>TouchMem: Improving Embodied Coding Agents with Tactile Memory</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Procedural%20Memory-blue" alt="Procedural Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.01109"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • TouchMem 将触觉经验变为高层编码智能体可复用记忆。<br>
        • 物理特征支持代码生成，在上下文预算内压缩接触记录及技能，检索后用在线传感反馈核验。<br>
        • 八任务 TouchMem-Bench 表征和记忆评测平均成功率 86.3%、77.5%，两项真实任务也改善；范围仍有限。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-01</td>
      <td style="width: 55%;"><strong>Human-like recursion difficulty without human-like memory constraints</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.01176"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 该研究检验深层递归困难是否必须由工作记忆限制解释。<br>
        • 在人类与 LM 比较中测试逐步补全和解析，再用少量数据直接训练嵌套结构。<br>
        • LM 在较弱记忆限制下仍出现类似错误，而小 GPT-2 可经训练超过人类；支持统计暴露解释，但不等于排除所有记忆作用。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-01</td>
      <td style="width: 55%;"><strong>CoReMem: Coverage-Aware Multi-Resolution Spatial Memory for Vision-Language Navigation</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.01187"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • CoReMem 在固定预算内兼顾探索覆盖与局部几何细节。<br>
        • 融合跨视图 RGB-D，按覆盖度分配粗细节点，对象归属和类型化交互编码形成紧凑记忆供策略读取。<br>
        • R2R-CE、RxR-CE 未见验证集 SR/SPL 为 63.8/57.6、61.8/53.5；结果限于所测导航环境。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-01</td>
      <td style="width: 55%;"><strong>MOV-Evol: Evolving Procedural Memory for Agents Through Maturation, Orchestration, and Valuation</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Procedural%20Memory-blue" alt="Procedural Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.01258"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • MOV-Evol 维护从自身执行经验形成的流程记忆。<br>
        • 成熟化组合任务记录，编排主辅规则；离线估值追踪每个版本的复用质量与伤害，并折扣重复支持。<br>
        • 134 项未见 ALFWorld 中 Qwen3.8 完成 123 项、无记忆 101 项；仅该比较经多重校正显著，其他消融仍不确定。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-01</td>
      <td style="width: 55%;"><strong>OnQue: Spatial Memory with Query-adaptive Agentic Graphs for Streaming 3D Visual Grounding</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.01380"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • OnQue 分开持久场景记忆和查询专属语义结构。<br>
        • 语言节点、关系和复核智能体从地图渲染视图构建所需对象图，完成后释放图，保留增量几何与外观。<br>
        • 四项定位评测领先且存储更低；查询在完整观察后固定地图上执行，不是实时流式问答证明。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-01</td>
      <td style="width: 55%;"><strong>Epistemically Gated Chrono-Topological Visual Memory for Physical-World Multimodal Reasoning</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.01396"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 该框架阻止视觉地点检索中的重复和混淆证据污染推理。<br>
        • 时空图扩展分开地点定位与意图遍历，冲突门核验局部相关性，再以 LoRA 对齐可靠记忆读取。<br>
        • 30113 地点评测中最高准确率 73.75%，十七检索器均改善；结论依赖盲筛选数据和腐蚀协议。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-01</td>
      <td style="width: 55%;"><strong>Memoria: Memory-Augmented Test-Time Prompt Repair for Compositional Video Generation</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Procedural%20Memory-blue" alt="Procedural Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.01465"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • Memoria 将跨样本视频修复经验巩固为条件记忆规则。<br>
        • 对齐前后修复的时间证据，仅反复同向支持的经验可升级，冲突暂缓；新失败只调用条件匹配规则。<br>
        • T2V/I2V 相对提示增强基线最高提高 16.8%/26.0%；复合改写和随机生成使单条规则效果不能当作因果证明。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-01</td>
      <td style="width: 55%;"><strong>PRISM: Persistent Recursive Implicit Stream Memory for Gaming VLA</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.01586"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • PRISM 用独立语言记忆模型压缩持续游戏历史。<br>
        • ReMe-Former 根据指令解释观察与动作，以双时间尺度门控更新；历史问答监督保留事件和进度。<br>
        • MCU All、MineDojo 成功率 59.0%、44.5%，并报告域外改善；泛化仍限于所测游戏。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-01</td>
      <td style="width: 55%;"><strong>Bayesian Graphical Memory for Active Evidence Retrieval in Large Language Models</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.01614"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • Bayesian Graphical Memory 将历史记录变成可更新概率记忆。<br>
        • 抽象任务变量和离散状态，推断后验，以熵及期望信息增益选择缺失证据，再把不确定性传给 LLM。<br>
        • 六个 LLM 上预测、检索效率和持续更新均报告改善；摘要没有统一效应量。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-01</td>
      <td style="width: 55%;"><strong>Emotion-Disentangled Memory Management Framework for LLM Agents</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.01725"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • EMMA 分开保存情绪和事件事实，减少巩固过程的情感稀释。<br>
        • 双路编码保持情绪极性和强度，高频池持续更新、低频库归档，双阶段检索联合访问。<br>
        • EvoEmo、HLME 上情绪召回、个性化及一致性报告超过 10% 增益；摘要未统一各指标的绝对量纲。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-01</td>
      <td style="width: 55%;"><strong>Opinion-Target Memory: Connecting Opinions Across Long-Term Personal Experiences</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.01733"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • Opinion-Target Memory 连接不同事件中针对同一对象的意见。<br>
        • 固定中立目标描述关联独立立场单元及来源，增量写者整合，控制器选择完整原记录供回答。<br>
        • 1187 个 CloneMem Plus 问题中覆盖提高 7.72 点、选择准确率提高 4.87 点；评测基于十段合成历史。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-01</td>
      <td style="width: 55%;"><strong>GenViC: Learning to Generate, Verify, and Commit for Agentic Long Audio-Video Generation</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.01798"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • GenViC 学习何时将生成结果提交到可信记忆。<br>
        • Qwen3-VL 导演读取镜头要求、记忆和核验反馈，选择生成、修复或接受；恢复已验证前缀进行同起点策略优化。<br>
        • 所比方法中需求遵从和人工偏好领先；完整系统还包含核验器，结果不能归因于单一记忆动作。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-01</td>
      <td style="width: 55%;"><strong>KuaFu-Credit: Reward-Penalty Decoupling and Turn-Level Differencing for Credit Assignment in Long-Horizon RL with Lifelong User Memory</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.01942"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • KuaFu-Credit 将记忆写入收益与惩罚分开归因到各轮。<br>
        • 以当前输入重新评价旧对象，差分排除继承分数；课程惩罚避免空记忆退化，并细化到对象跨度。<br>
        • 增量评测比 SFT 高 1.8 点，课程版高 3.0 点；收益随难度和轨迹长度变化。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-01</td>
      <td style="width: 55%;"><strong>When to End, Which to Invoke Next: Transition-Aware Tokenized Procedural Memory for LLMs</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.01955"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • TapMem 显式建模连续流程记忆召回中的交接。<br>
        • 结束信号标出程序完成，条件路由适配器仅在边界修正候选记忆 token 的概率。<br>
        • 多种流程召回设置报告改善；摘要没有统一数值，未证明任意长程序链均可靠。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-01</td>
      <td style="width: 55%;"><strong>D-ACR: Dialogue-Aware Context Retrieval for Long-Term Conversational Memory</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.01976"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • D-ACR 在查询时决定记忆片段边界。<br>
        • KadaneDial 将最大子数组搜索用于连贯对话，按问题寻找相关上下文，而非依赖固定离线切块。<br>
        • 四项记忆基准、四种 LLM 上命中与召回领先，同时读更少轮次；结果限定于对话检索。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-01</td>
      <td style="width: 55%;"><strong>CogArch: An Empirical Study of Human-Inspired Components in a Self-Improving Language Model Team</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.02741"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • CogArch 发现召回旧问题可能损害自训练语言团队。<br>
        • 21 个预注册运行逐项移除角色、协调器和情节记忆，比较八项基准及多调用系统。<br>
        • 协调器有助选择答案，但记忆降低相似问题的准确率；负效应针对原始问题召回，不能泛化为所有记忆无效。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-01</td>
      <td style="width: 55%;"><strong>SnapRecall: Real-Time Video Understanding with Cumulative Memory Routing</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.02857"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • SnapRecall 保存可选择读取的多个紧凑历史状态。<br>
        • 近期内容用局部注意力，淘汰 token 累积到有界快照库，新 token 选择读取后由门控融合。<br>
        • OVO 等四项评测达到领先或可比表现，峰值存储随流长保持固定；摘要无统一准确率增益。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-12-01</td>
      <td style="width: 55%;"><strong>Remembering What Matters: Balanced Memory for Ultra-Long Streaming Videos</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.02863"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • StreamBalance 针对旧证据被近期或主导事件挤出的偏差。<br>
        • 容量约束最优传输均衡写入槽位，各槽学习不同衰减速度，兼顾冗余合并与稀有事件保持。<br>
        • OVO 总体提高 12.4 点，最长 44 小时评测中较稳定；超长泛化仍只由报告的基准支持。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-30</td>
      <td style="width: 55%;"><strong>H-Mem+: Source-Augmented Hierarchical Memory for Budgeted Evidence Matching</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.40299"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • HMem+ 将层级情节记忆连接回原始证据窗口。<br>
        • 交叉编码器组织有预算的链接证据包，并区分候选保留损失和排序损失。<br>
        • LoCoMo 非对抗问题 F1 为 0.5995；报告的大幅 API 节约来自小规模回顾性比较，不含构建和本地计算成本。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-30</td>
      <td style="width: 55%;"><strong>When Does Query Expansion Help Agent Memory? A Multi-Seed Study of Selective Expansion and Gate Reliability</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.40323"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • SQE 检验扩展查询能否改善执行经验记忆检索。<br>
        • 低置信度时生成假想轨迹和改写，合并稠密检索排名，并比较等预算随机触发。<br>
        • 八个记忆库、4000 查询的 Recall@5 为 69.4%；0.9 点增益经多重校正未显著，首位召回反而下降。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-30</td>
      <td style="width: 55%;"><strong>StateStream: Agentic World-State Reasoning and Control for Interactive Long Video Generation</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.40451"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • StateStream 用共享状态记忆连接历史请求、计划和视频执行。<br>
        • Qwen3-VL-8B 解释记忆依赖提示，选择实体参考；只有生成帧核验成功才提交更新。<br>
        • 配对历史和组件消融支持状态保持改善，且可接入第二个冻结生成器；结论限于自回归生成设置。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-30</td>
      <td style="width: 55%;"><strong>When Nothing Announces the Change: Derivation-Certificate Memory under Silent Environment Drift</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.40585"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • DCM 针对环境静默变化造成的陈旧记忆。<br>
        • 为旧结论保存可现场核验的前提证书，检测失效后以差异证据和锚定动作回放修复。<br>
        • StaleWorld 的 700 项覆盖任务中，漂移后成功率由检索方案 0.184 提高至 Core 0.706；结果依赖可核验前提及该基准。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-30</td>
      <td style="width: 55%;"><strong>When Less Memory Helps: Selective Recall and Compression Pressure in Recurrent Models</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.40596"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 该研究发现更多精确存储未必带来更好的语义线索使用。<br>
        • 以有限状态的提示召回任务比较精确匹配、压缩压力及微调，分析循环模型与 Transformer 的不同策略。<br>
        • RWKV7 在 256 条人物简介上由 8% 提高至 97%；这是合成召回任务，不能等同一般推理提升。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-30</td>
      <td style="width: 55%;"><strong>GeoRecall: Streaming Spatial Reasoning through Cross-Level Geometry and Historical Evidence Re-reading</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.40597"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • GeoRecall 将持续几何记忆与按问题回读证据结合。<br>
        • 因果更新多层几何状态，预留问题无关证据，再以来源绑定 token 和几何读取器回答，避免重编码旧帧。<br>
        • 在四项评测中 Stream3D 领先、其他任务具竞争力；摘要未报告统一增益。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-30</td>
      <td style="width: 55%;"><strong>Above the Critical Load: Maximizing Factual Recall in a Saturated Linear Associative Memory</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.00075"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 该理论研究分析超过临界负载后事实关联记忆的召回上限。<br>
        • 在秩受限的线性共享词表模型中比较均匀写入、预先选择和按未来查询价值排序的存储。<br>
        • 负载比 s 大于一时完美召回比例上界为 1/s；这是简化模型的容量结论，并非大规模语言模型实测。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-30</td>
      <td style="width: 55%;"><strong>GistPilot: Gist-Trace-Guided Adaptive Memory Access for Personalized LLMs</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.40860"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • GistPilot 在检索前内化紧凑用户记忆。<br>
        • 历史重建和蒸馏学习固定潜在 KV 前缀，策略选择直接回答或不同粒度的查询，并以反事实角色优势优化。<br>
        • 在 LongMemEval 和 PersonaBench 报告领先判断分数；摘要未提供统一增益，依赖所测阅读和检索设置。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-30</td>
      <td style="width: 55%;"><strong>Compare Before You Pack: Single-Pass Joint Evidence Selection for Long-Term Conversational Memory</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.40954"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • Vernier 避免离线生成式记忆重写损失，直接从原文选择回答证据。<br>
        • 单次双向选择器联合考虑所有候选轮次，按预算去除过期和重复内容。<br>
        • 四项评测、五个阅读器中，LongMemEval-S 比记忆构建方法至少高 7.7 点；对重排器还可减少约 50%–57% token，收益依配置而异。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-30</td>
      <td style="width: 55%;"><strong>DramaFlow: A State-Driven Multi-Agent Pipeline for Industrial Short-Drama Video Production</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2612.00084"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • DramaFlow 以分层生产记忆协调角色、服装、道具和镜头连续性。<br>
        • 短期状态按镜头记录实际生成结果；幕间巩固经核验的持久变化，导演在生成前检查转移风险。<br>
        • 十幕盲评为 100% Good、40% Perfect，另有百幕累积消融；小规模制作评价不证明普遍生产可靠性。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-30</td>
      <td style="width: 55%;"><strong>PRISM: A Personalized Dual-Memory Self-Evolving Framework</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.41123"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • PRISM 同时演化用户记忆和智能体自身策略记忆。<br>
        • 由交互轨迹及反馈维护双记忆结构，持续调整检索和响应策略。<br>
        • 在 MemPAL 与 KnowMeBench 报告召回和个性化改善；摘要没有统一增益，不能推及所有长期交互。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-30</td>
      <td style="width: 55%;"><strong>WorldCompiler: Learn What the View Shows, Execute How the World Changes</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.41237"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • WorldCompiler 将感知输出与持久状态演化分开。<br>
        • VLM 预测类型化更新，编译器按计数、永久事实和暂态事件等时间规则维护记忆。<br>
        • StreamingBench、OVO 和 OST 分别报告 87.01、70.09、60.29；OVO 历史任务提高约 16–17 点，限于所测协议。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-30</td>
      <td style="width: 55%;"><strong>Heed: Obedience Reward and Written Memory for Vision-Language-Action Policies</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.41246"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • Heed 研究动作策略是否真正遵从语言便笺记忆。<br>
        • 比较任务切换服从性，加入当前指令奖励和不同长度便笺训练，分析完整 VLM 与动作头之间的脱节。<br>
        • 长便笺可显著降低成功率，变长便笺训练配置达 88/100；结果仍为初步实验，完整系统主张尚未验证。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-30</td>
      <td style="width: 55%;"><strong>WMem: Learning to Remember by Modeling Memory Dynamics with World Models</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.41270"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • WMem 学习预测记忆更新的后果。<br>
        • 共享参数世界模型判断单元应保留、修订或缺席，以准确率加权反馈训练，并检查无依据修订、遗漏及上下文损失。<br>
        • 在 PersonaMem、PrefEval 和 PersonaBench 报告改善；摘要未提供统一数值增益。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-30</td>
      <td style="width: 55%;"><strong>Knowing is not using: controlling reactivity in a repeated trust game</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.41293"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 该研究区分语言模型内部知道伙伴改变与实际采取新行为。<br>
        • 在信任博弈中解码内部信念，并用有界记忆对数几率模型分析不同环境波动率下的行为滞后。<br>
        • 25 个智能体、五档变化率显示可调记忆时间尺度，而表征保真度变化较小；证据来自受控博弈。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-30</td>
      <td style="width: 55%;"><strong>Deterministic Conflict Resolution for Shared Memory in Multi-Agent LLM Systems</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.41382"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • CRT 对共享记忆冲突进行证据约束的仲裁。<br>
        • 确定性中间件核查来源、锁定振荡路径，并按历史可信度、领域和时效选择；证据不足时保留分歧。<br>
        • QACC 和 MSM 覆盖错误分别减少 67.8%、45.3%，代价是较低覆盖率；选择性准确率显著性并非所有数据集都成立。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-30</td>
      <td style="width: 55%;"><strong>HeadMem: Turning an LLM&#39;s Retrieval Heads into a Compact Memory for Later Question</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.41395"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • HeadMem 将语言模型检索头转为轻量历史记忆索引。<br>
        • 一次识别检索头，存储压缩键；问题阶段定位来源并重新读取，无需额外编码器或每问重跑完整上下文。<br>
        • Llama3.1-8B 键存储比 KV 小 290 倍；结合所测缓存方案可保持超过 90% 全上下文分数，结论依赖评测配置。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-30</td>
      <td style="width: 55%;"><strong>Programmatic Multimodal Memory: Learning to Read Long Videos with Code</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.41408"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • PMM 保留无损时间索引，将长视频证据选择推迟到读取时。<br>
        • 多尺度描述和转录连接原始视频，持久代码环境支持过滤、子模型批处理和帧核验，并训练 9B 读取策略。<br>
        • 五项记忆视频评测中优于所比开放基线，自身零样本基线提高 12.1 点；效果限定于报告的模型配置。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-30</td>
      <td style="width: 55%;"><strong>Beyond Static GUI Agent: Evolving LLM-based GUI Testing via Dynamic Memory</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Procedural%20Memory-blue" alt="Procedural Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.41444"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"