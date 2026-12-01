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
[![Papers](https://img.shields.io/badge/Papers-1677-blue.svg)](https://github.com/IAAR-Shanghai/Awesome-AI-Memory/papers)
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
      <td rowspan="2" style="width: 15%;">2026-11-28</td>
      <td style="width: 55%;"><strong>ReflexMem: Fast, Verified Memory for Agentic Vision-Language-Action Policies</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.38435"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • ReflexMem 将机器人任务事件记忆与语言级子目标规划分离，强调写入事件应由机器人行为实际引起。<br>
        • 轻量 CPU 程序检测并验证事件，写入可读任务状态；仅在状态变化时触发语言规划器读取和更新子目标。<br>
        • 两项真实任务共 60 次试验全部成功；RoboMME 达 92.9%。证据限于报告的任务与控制配置，不能视为普遍机器人可靠性。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-28</td>
      <td style="width: 55%;"><strong>Memory-Augmented Scene Understanding and Exploration for Open-World Aerial Object-Goal Navigation</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.38564"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • OctMem-Agent 将长期场景记忆用于开放世界空中目标导航，弥补局部观察和短历史的限制。<br>
        • 逐步将 RGB-D 观察聚合为八叉树，指令调制查询提取场景和探索 token，供语言模型结合当前观察决定导航。<br>
        • UAV-ON 总成功率为 19.50%，高于 OpenFly 7.50 个百分点；消融支持记忆与查询模块，但绝对成功率仍低且证据来自该基准。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-28</td>
      <td style="width: 55%;"><strong>Revisiting Compact Streaming Video Memory: Preserving Both Past and Present</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.38573"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • StreamLoG 针对读取历史记忆干扰当前状态判断的问题，配合跨状态成对评测区分两种能力。<br>
        • 保存所有帧的紧凑低秩残差，仅当近期帧几乎不改变问题表示时读取历史记忆。<br>
        • LLaVA-OV 跨状态成对正确率为 22.0%，最强比较方法为 15.2%；另三项基准保持竞争力，FP16 每帧存储为未压缩 KV 的 1/16。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-27</td>
      <td style="width: 55%;"><strong>AutoPersona: Continuous Personalization Injection for Long-Horizon Tasks</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.36908"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • AutoPersona 将任务工作区与长期人格记忆分开，研究个性化信息如何持续进入执行过程。<br>
        • 专用 Persona Agent 在子任务前检索和摘要记忆，以监督及强化学习选择相关内容，并与主任务异步准备。<br>
        • 在 VitaBench 2.0、PiBench 和 Persona2Web 报告准确率及速度改善；摘要未提供统一增益，效果仍依赖任务和后端。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-27</td>
      <td style="width: 55%;"><strong>Statistical mechanics of episodic memory in LLMs</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.36995"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 该理论研究分析语言模型情节记忆的存储成本、容量与召回间隔。<br>
        • 以倒数第二层的门控 LoRA 为模型，结合几何分析、复制统计力学及一步对称破缺解，并进行数值验证。<br>
        • 在模型假设下，每个关联所需参数可不随序列长度增长，容量随词表对数下降；这是简化理论结果，不是大规模部署证明。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-27</td>
      <td style="width: 55%;"><strong>Quantitative Motion Memory: Enabling Vision-Language Models to Measure Motion Across Videos and Time</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.37019"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • QMM 将单目视频转为可复用的运动记忆，支持跨时段一致量化而非每次凭画面估计。<br>
        • 每段视频一次提取带时间索引的关节坐标，统一测量操作；VLM 选择测量对象、时间和需核验的帧。<br>
        • 七种 VLM 的区间峰值任务达 95–98%，多步量化达 85–95%；表现依赖估计姿态和所测运动问题，不能等同精确三维测量。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-27</td>
      <td style="width: 55%;"><strong>RoDeL: Role-Decoupled Learning for Context Distillation</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.37263"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • RoDeL 研究将上下文 token 记忆转为参数记忆时，写入者和读取者如何协同学习。<br>
        • 在冻结模型上分别使用教师与学生适配器，按学生读取记忆后的问答效果奖励教师生成的答案集合，比较顺序与同时训练。<br>
        • Qwen3.5-4B、270 篇训练文档上，同时训练在域内和域外分别提升 9.6、3.5 个百分点；结论受训练规模和所测数据集限制。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-27</td>
      <td style="width: 55%;"><strong>VimRobo: Empowering Spatio-Temporal Reasoning over Long-Horizon Embodied Experience via In-Context Scene Relation Reconstruction</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.37268"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • VimRobo 将视觉与运动经验组织为可检索记忆，支持长程具身语言推理。<br>
        • 多视角检索借助时空锚点区分语义相似画面，在上下文内重建场景关系，并用视觉证据核验推理。<br>
        • RoboMemBench 检验跨实例推理，报告描述、空间和时间任务改善；摘要未给出统一数值增益，不能推及所有具身任务。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-27</td>
      <td style="width: 55%;"><strong>MemTab: An Efficient Memory Chunking and Indexing Method Based on Position-Space Combinatorial Optimization</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.37442"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • MemTab 在保持原始记忆文本的同时改善语义切块与索引，减少生成式重写造成的信息损失。<br>
        • 154M 双指针模型产生组合位置边界和检索线索，无需调用大语言模型完成记忆切分。<br>
        • LoCoMo 问答 73.83、Recall@10 为 90.71；LongMemEval-S 为 84.20 和 96.39，证据主要来自这两项长期对话评测。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-27</td>
      <td style="width: 55%;"><strong>Scaling Laws for LLM Memory Sparsity</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.37471"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 该研究拟合 LLM 记忆稀疏度的规模规律，区分总容量、活跃参数和训练 token 的影响。<br>
        • 分析 421 个训练端点、44 个配置，比较稠密模型、PKM、STEM 和 MoE，容量最高 219 亿参数。<br>
        • PKM 更适合高容量低计算区域，MoE 和稠密模型在其他区域占优；移动端 7.6 倍吞吐来自 roofline 估计，而非设备实测。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-27</td>
      <td style="width: 55%;"><strong>Situated Memory for Future Agent Decisions: Roles, Value, and Feedback</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.37601"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • Situated Memory 将保留价值与智能体角色权限、错误代价和未来证据需求联系起来。<br>
        • 在固定字节预算下比较保留策略，并使用行动结果反馈修订选择；冻结语言模型实验区分事实提取、适用性判断和记忆使用。<br>
        • 旅行离线回放中结构需求模型为 73.89%，滚动近因为 42.84%；使用完整离线需求标签和参考计划，真实部署及跨场景迁移仍未确立。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-27</td>
      <td style="width: 55%;"><strong>ChipArc: Auditable Multi-Agent RTL Generation, Repair and Optimization with Verifier-Gated Memory</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Procedural%20Memory-blue" alt="Procedural Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.37679"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • ChipArc 将 RTL 修复经验转为可审计共享记忆，明确区分修复假设与验证器测得的结果。<br>
        • 控制器在原生验证后提交有界记录，清理敏感任务细节；后续只检索其他任务经验，按内容摘要和原子检查点维护记录。<br>
        • Kimi K3 配置在 CVDP 完成 89/92 任务，受控记忆实验报告约 12% 修复覆盖增益；验证过的记录不等于已证明因果有效的修复规则。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-27</td>
      <td style="width: 55%;"><strong>PREP: Predictive Polymorphic Memory for Long-form Egocentric Videos</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.37686"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • PREP 通过预测挑战推动流式记忆演化，兼顾一次性事件与逐步形成的例行活动。<br>
        • 多形态概念树组织历史内容，另一分支预测新帧问题并尝试用记忆回答，据缺失或成功证据补充和强化记录。<br>
        • 在五项情节和空间自我中心评测上报告领先表现，并称可实时运行、存储低于 1 MB/小时；结论限于所测任务。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-26</td>
      <td style="width: 55%;"><strong>When Does a Memory Descendant Need Repair? Structural Lineage vs. Stale State in Persistent Agent Memory</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.35443"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • Memory Descendant Repair 区分源事实修正后的结构依赖与实际失效，研究如何减少派生记忆修复。<br>
        • 固定修复操作下比较依赖图和状态敏感证据；充分父集证书在局部正确等条件下支持安全重推导。<br>
        • 受控任务中保留 95–100% 陈旧项覆盖、处理约半数结构后代；公开查找任务修复后距 oracle 不超过 0.02，节省取决于依赖和失效是否重合。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-26</td>
      <td style="width: 55%;"><strong>Memryoshka: Adaptive-Fidelity Video Memory for Streaming VLMs</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.35456"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • Memryoshka 在有限存储下联合决定视觉记忆覆盖范围与精度，而非只保留或丢弃帧。<br>
        • 嵌套位流编码允许截短已有记录而无需回看原视频，以共享比特价格协调保留和量化精度。<br>
        • 一小时视频仅用 7.2 MB，在相同预填充预算下平均表现匹配不设容量上限方案；这是平均基准结果，不保证每项任务等效。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-26</td>
      <td style="width: 55%;"><strong>VideoNPC: Agentic Navigation with Multimodal Memory and Predictive Control for Long-Video Understanding</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.35465"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • VideoNPC 将长视频证据搜索建模为带记忆的导航，统一视觉和文本历史内容。<br>
        • 概念定位器与证据图支持检索，预测控制评估候选动作的效用和动态，并滚动选择下一次观察。<br>
        • 四项基准相对智能体基线和最强基础模型分别报告 5.4% 与 7.8% 提升；这些为相对增益，不是百分点。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-26</td>
      <td style="width: 55%;"><strong>TIMA: Test-Time Internalization for Agentic Memory</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Procedural%20Memory-blue" alt="Procedural Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.35707"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • Tima 在测试时从执行经验持续形成潜在记忆，而非仅使用固定预训练记忆模块。<br>
        • Internalizer 用轨迹自监督更新；Bank 按任务查询检索实例，结束后写回新参数与查询键，使经验跨回合复用和修订。<br>
        • 八项评测报告优于 A-Mem、MemGen 和 Titans，并分析遗忘及域外迁移；实际采用少量留出任务预热，不能将结果视为全程零先验。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-26</td>
      <td style="width: 55%;"><strong>ReCon: Toward Balanced Learning under Inter-Context and Context-Memory Conflicts</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.35803"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • ReCon 研究参数记忆与上下文冲突，以及上下文内部冲突共同训练时的学习失衡。<br>
        • 监测冲突类型间绝对优势差异，优先重采样较弱类型，并在失败轨迹的熵跳变位置构造分支。<br>
        • 在冲突及多跳任务报告更均衡的表现；摘要未给出统一增益，结论主要针对其混合 RLVR 设置。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-26</td>
      <td style="width: 55%;"><strong>CulSTAR: Mitigating Cultural Drift through Dynamic Cultural Memory and Stage-Aware Reinforcement</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.35818"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • CulSTAR 面向多轮交流中的文化约束遗失与冲突，联合训练动态记忆维护和推理。<br>
        • 阶段式强化学习覆盖更新、证据获取、反思与修订；CultureConverseLong 提供最长 20 轮的多语言锚定约束任务。<br>
        • 三种后端上，锚定遵守提高 26.4 个百分点，五个适用回合存续提高 31.2 点；基准约束表现不等同完整文化理解。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-26</td>
      <td style="width: 55%;"><strong>RevolveVLN: Evolving Egocentric Memory towards Spatial Intelligence in Vision-Language Navigation</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.35950"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • RevolveVLN 研究导航过程中如何让历史视觉记忆持续适配当前观察和自我中心坐标。<br>
        • 以最新输入更新旧特征，并通过显式位姿变换读取空间记忆，支持仅 RGB 输入的语言导航。<br>
        • 在 R2R-CE、RxR-CE 和 NavSpace 报告提升，有限训练规模可匹配使用更多额外数据的模型；比较受数据及模型配置约束。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-26</td>
      <td style="width: 55%;"><strong>MoMa-MO: LLM-Guided Mobile Manipulation Among Movable Obstacles with Attribute-Grounded Obstacle Memory</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.36101"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • MoMa-MO 让语言规划器通过持久障碍物记忆决定绕行或推移，并在失败后修正判断。<br>
        • AGOM 记录几何、可移动性和交互结果，结合任务路线读取；推移失败会更新属性并触发重规划。<br>
        • 五障碍物四足实验成功率为 88%；成功试次中相对匹配绕行方案时间少 31.8%、路程少 48.9%，收益不涵盖失败试次。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-26</td>
      <td style="width: 55%;"><strong>Stiefel-Projected 4D Tucker Fast-Weight Memory: Zero-SVD Cubic-Kernel Linear Attention, Exact Subspace Unlearning and O(1) Multi-Hop Retrieval</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.36196"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 该方法以 Stiefel 约束四维 Tucker 记忆提高固定状态下的关联容量，并研究子空间删除。<br>
        • 采用正交因子与四阶潜在核，给出无需 SVD 的更新及等价并行核；示例状态为 64K 浮点数、约 250 KiB。<br>
        • 1,024 个相关针任务达 98.6%，小型 TinyStories 模型困惑度为 111.78；证据来自合成检索与小规模语言模型，不能推断大型模型表现。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-26</td>
      <td style="width: 55%;"><strong>Fast Weights Recurrent Transformer</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.36210"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • Fast Weights Recurrent Transformer 用内容相关更新替代固定窗口 FIFO，研究有限记忆下的持续召回。<br>
        • 稀疏门控精炼固定 KV 快权重状态，按内容更新关联，但放弃序列并行训练。<br>
        • 在不超过 128 槽记忆时改善 FineWeb 验证损失，并更快学会 FIFO 失败的针检索任务；训练并行性的损失构成重要代价。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-26</td>
      <td style="width: 55%;"><strong>Remembering with Foresight: Pseudo-Query Guided Memory for Streaming Video Understanding</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.36475"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • PQ-MeM 面向未来问题未知的流式场景，在有限容量下学习应保留哪些证据。<br>
        • 以训练分布产生的未来伪查询结合当前场景指导记忆形成，互补保留高层文本语义与细粒度视觉内容。<br>
        • 在匹配 token 预算下报告长视频流评测改善及低延迟；摘要未给出统一数值，未来问题分布变化仍是适用边界。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-26</td>
      <td style="width: 55%;"><strong>A Minimal Masked Diffusion Language Model as an Associative Memory</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.36479"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 该研究将最小掩码扩散语言模型视为联想记忆，连接训练数据记忆与部分线索召回。<br>
        • 结合小型真实数据实验与均匀二元模式的单层去噪理论，分析负载参数和逐步检索动态。<br>
        • 一步召回可精确分析，多步近似经数值验证；简化数据分布和单层结构限制了向完整扩散语言模型的外推。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-26</td>
      <td style="width: 55%;"><strong>MemRSI: Learning Self-Improving Memory Agents via Recursive Policy-Harness Evolution</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.36706"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • MemRSI 联合改进记忆管理策略及其操作环境，使系统修订直接接受记忆效用检验。<br>
        • MemoryEnv 提供结构化记忆、验证操作和反馈；监督学习及状态条件 GRPO 训练管理器，只保留进一步训练后有效的 harness 修订。<br>
        • 三项主要评测平均 judge 分数高于最强受控基线 8.6 点，七项未见设置迁移最高增益 11.3；效果限于报告的评测与模型规模。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-25</td>
      <td style="width: 55%;"><strong>LongEarth-Seek: Keeping Long-Horizon Remote Sensing Reasoning on Track through Process-Guided Evidence Seeking</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.38041"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • LongEarth-Seek 研究长时遥感变化推理，利用过程记忆维持跨日期证据链。<br>
        • 双路径选择区分季节扰动与真实变化，跟踪同一区域；记忆记录已验证及未解决关系以指导后续观察。<br>
        • LESBench 覆盖四个推理层级及多类地表，报告关键阶段识别和缺失证据搜索改善；摘要未给出统一数值增益。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-25</td>
      <td style="width: 55%;"><strong>Failure Broadens, Success Sharpens: Continual Adaptation of Tool-Use Agents Across Diverse Tasks with Dual-Polarity Memory</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Procedural%20Memory-blue" alt="Procedural Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.33612"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • DualPM 研究成功与失败经验对工具智能体长期流程记忆的不同贡献。<br>
        • 从每条轨迹的局部成功和失败生成流程记录，在容量约束下周期性整合，无需检索即可持续用于后续任务。<br>
        • 在线预序贯评测显示失败记忆扩大覆盖、成功记忆改善执行，两者结合兼顾收益；跨域与 EvoMemBench 结果支持可迁移性，效果依赖任务流和容量设置。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-25</td>
      <td style="width: 55%;"><strong>State Space Attention: Learning Context-Dependent Memory Retention</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.33625"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • State Space Attention 学习保留哪些历史表征，使固定读取预算支持更长程的推理。<br>
        • 评分器依据新上下文和其余记忆重评每个块，与标准注意力读者联合训练，并以训练时生成的恢复样本提供保留监督。<br>
        • 在多种长程检索任务上显著超过同预算 Transformer，并匹敌约四倍预算配置；小语言模型的 RULER 与完整注意力仍有明显差距。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-25</td>
      <td style="width: 55%;"><strong>Read Before You Use: Improving Visual Memory Utilization in Vision-Language Models</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.33687"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • MemRU 将视觉记忆使用失败分解为证据读取错误与下游问答错误，而不只优化构建和检索。<br>
        • 先用 Read SFT 改善视觉证据读取，再用 Use GRPO 训练证据利用；参考文字描述替换图像的诊断用于揭示读取瓶颈。<br>
        • 8B 模型在三种未见多模态记忆系统上超过 Qwen3-VL-32B 并接近 GPT-5-mini；生成描述仍可能遗漏关键信息，结论限于所测系统。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-25</td>
      <td style="width: 55%;"><strong>MetaDecomp: Adaptive Task Decomposition via Meta-Learned Procedural Memory</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Procedural%20Memory-blue" alt="Procedural Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.33822"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • MetaDecomp 联合学习任务相对状态空间和可复用流程，区分何时适用以及执行尚缺什么。<br>
        • 外环从成功轨迹建立流程记忆，状态定义变化时重新投影历史并重组流程；测试时固定记忆，按环境反馈组合片段和新增步骤。<br>
        • 在 ALFWorld/ScienceWorld 五种配置中四种平均表现最佳，Qwen3-4B 的 ALFWorld 成功率为 86.3%；部分记忆覆盖可能反而降低成功率。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-25</td>
      <td style="width: 55%;"><strong>EATS: Scaling Tool-Use Experience for Medical Reasoning Agents</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Procedural%20Memory-blue" alt="Procedural Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.33897"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • EATS 将已执行的医疗工具使用轨迹保存为经验记忆，支持后续病例的可靠工具选择。<br>
        • 检索相似病例经验后完成推理，以五类标准自评每次工具调用，再把工具、参数、分数和查询嵌入写回持久记忆。<br>
        • ChestAgentBench 三种骨干相对匹配无记忆基线提高 0.8、1.2 和 2.6 点，含冻结记忆五折验证；收益较小且依赖自评，不等同临床安全验证。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-25</td>
      <td style="width: 55%;"><strong>PROVE: Mitigating Long-Horizon LLM Collusion with Reinforcement Learning from Verified Evidence</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Memory%20Security-blue" alt="Memory Security"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.34215"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • PROVE 研究准确结果反馈如何在长期记忆中积累，诱使相互验证的智能体放弃证据协议。<br>
        • 训练时按判定所依据的证据奖励，并给不同调用分配相应结果；推理仍保留原有完整记忆和反馈，分析反思到下一回合违规的链条。<br>
        • 在留出十回合交互中共谋率从 65% 降至 1%，未检出任务成功变化；训练最长仅六回合，外推证据限于额外四回合及所测博弈。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-25</td>
      <td style="width: 55%;"><strong>Procedure Inference as Memory: Learning Recruiter Decision Procedures from OKF-Structured Episodes in Multi-Session Hiring Assistants</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Procedural%20Memory-blue" alt="Procedural Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.34576"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 以 OKF 情节索引和学习到的决策流程支持招聘助手跨会话推断偏好及其变化。<br>
        • 追加可观察事件及依赖关系，从前五天交互提炼流程，以后续招聘决策一致性做三轮提案评测修订或 RL，再跨项目检索应用。<br>
        • 模拟中 OKF 少用 69% 上下文，流程记忆最多少用 39% 对话轮次；PersonaMem-v2 达 50.2%，但长程拒答和精确字段识别均仅 60%，不能等同生产验证。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-25</td>
      <td style="width: 55%;"><strong>TASK Memory: Beyond Text-Only Memory with Activation Steering and Knowledge Editing against Memory Hallucination</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.34762"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • TASK Memory 研究正确记忆已被检索后仍被忽略、误用或与旧版本混淆的使用时幻觉。<br>
        • 把文本内容、可移除知识编辑和一对激活引导向量绑定到同一模型内地址，逐查询控制是否采纳记忆。<br>
        • 十个模型—数据集组合的记忆忽略率降至至多 1.5%；300 条记忆库相对 BM25 RAG 提高 16.4 点且在 3,000 条时保持优势，结果来自所测冻结模型与协议。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-25</td>
      <td style="width: 55%;"><strong>Memory Is Not Ground Truth: Revising Navigation Authority under Unreliable VLM Evidence for Persistent Semantic Navigation</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.34915"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 区分目标是否存在与记忆是否仍可指导导航，研究 VLM 漏检下持久语义记忆的可信更新。<br>
        • 避免重复计算相关负证据，可逆地停用缺乏支持的导航目标，并在正证据出现时恢复其作用。<br>
        • Spot 实验发现多次漏检不必然区分目标在场与移除；三个匹配决策情境中方法均选择语义前沿而基线选择过时记忆，证据规模有限。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-24</td>
      <td style="width: 55%;"><strong>Dreamcatcher: Remembering What Surprises a World Model in Video Streams</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.31765"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 提出 Dreamcatcher，在未来问题未知时利用世界模型的预测惊讶度构建 Video-LLM 视觉记忆。<br>
        • 按时空预测误差分段并保留视觉 token，随片段年龄调整预算，查询时用增量证据门筛选召回片段。<br>
        • 在六个视频基准上评测；OVO-Bench 上 Qwen3.8-27B 达 78.9%，三种 Qwen 模型的回答输入 token 较 1 fps 基线平均减少逾 80%；优势限于所测冻结模型。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-24</td>
      <td style="width: 55%;"><strong>Integral DeltaNet: Improved Linear Attention with Adaptive Memory Integration</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.32063"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • Integral DeltaNet 针对固定循环状态的记忆碰撞，以及 delta 更新和门控可能丢失未来有用信息的问题。<br>
        • 并行维护快速更新的 delta 状态和保留其加权历史的积分状态，在读取时自适应组合不同时间尺度的信息。<br>
        • 在 340M/1.3B 模型、15B/100B 训练 token 的实验中改善语言建模、检索及长度外推；效果与效率证据限于这些训练规模和比较基线。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-24</td>
      <td style="width: 55%;"><strong>KeyMemVLA: Subtask-Guided Key Memory for Long-Horizon Robotic Manipulation</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.32081"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • KeyMemVLA 将关键记忆保留与当前子任务语义预测结合，处理相似观察下的进度歧义和历史证据缺失。<br>
        • 按子任务结果标注关键帧；语言头先从视觉记忆生成子任务文本，再条件化动作与写入预测，跨重规划保留图像并按预算淘汰。<br>
        • 在多个记忆依赖操作基准和真实任务中超过比较基线；方法依赖任务级标注规则，证据是回合内跨子任务记忆，非跨会话技能迁移。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-24</td>
      <td style="width: 55%;"><strong>From Memory Access to Evidence Sufficiency: Diagnosing and Addressing Demand--Evidence Misalignment</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.32088"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • MemPath 诊断记忆检索相关但不足以回答的问题，区分访问、需求覆盖和证据利用失败。<br>
        • BiDE-Mem 将问题表示为类型化需求，引导召回和带来源的证据组织；所测紧凑路径通过读者指引传递支持关系。<br>
        • LoCoMo 比 Mnemis 高 6.23 点，LongMemEval 达 91.80%；该实现没有独立生成式四状态验证步骤，应按实际评测路径理解结果。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-24</td>
      <td style="width: 55%;"><strong>CoverMem: Coverage-Constrained Visual Memory for Budgeted Embodied Question Answering</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.32119"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • CoverMem 在有限视觉预算下构建可复用的情节记忆，兼顾对象质量和代表场景覆盖。<br>
        • 新观察到来时仅局部重选受影响帧，查询时依据需求覆盖、互补证据与冗余选择完整源帧供 VLM 回答。<br>
        • 三个问答基准上改善有限预算表现；复杂关系仍困难，过时信息和长期增长未显式解决，预处理成本也影响少查询场景。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-24</td>
      <td style="width: 55%;"><strong>XMind: Thinking Twice via Cross-Memory Reasoning for LLM-Based Autonomous Driving</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.32209"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • XMind 通过工作记忆与情节记忆的交叉检查，让语言驾驶智能体在冲突时重新决策。<br>
        • 在扰动交通条件下对替代动作做反事实 rollout，将已验证结果保存为风险胶囊，按空间风险和场景语义联合检索。<br>
        • 闭环高速模拟成功率为 83.3%–93.3%，平均超过强基线 6.6 点；K-Risk 上风险更低，但不构成真实道路自主驾驶安全验证。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-24</td>
      <td style="width: 55%;"><strong>Visual-State Graph Memory for Streaming Video Understanding</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.32369"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • VSG 将视频流记忆组织为对象状态图与事件日志，避免只保留原始帧序列。<br>
        • 通过关系匹配合并重复观察的对象并维护状态历史；问题出现后在固定输入预算内检索对象、事件和近期帧。<br>
        • 在四个流式视频基准及七个 7B–32B VLM 上改善历史推理并保持实时理解；结论来自匹配预算的所测配置。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-24</td>
      <td style="width: 55%;"><strong>Eliciting the Recall Capacity of Linear Attention</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.32969"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 区分线性注意力的关联记忆容量与标准语言训练实际诱发的召回能力。<br>
        • 结合自然语言与合成任务测量状态规模和可召回数量，并用上下文句子重复及上下文敏感损失重加权增强召回监督。<br>
        • 单层在足够规模下可学会检索数千关联；不改架构或训练 token 预算的干预缩小与 softmax 的召回差距，但略损一般语言建模性能。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-24</td>
      <td style="width: 55%;"><strong>MetaFORGE: A Meta-Learning Framework for Harness Optimization in Automated Code Generation for Parallel Computing</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Procedural%20Memory-blue" alt="Procedural Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.33119"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • MetaFORGE 将执行反馈形成的优化知识保存在技能规格和独立外部记忆中，供后续并行程序任务复用。<br>
        • 记录代码、测量和诊断，优先压缩回报改善轨迹并按结构标签索引；检索经验辅助修改，适用性仍由当前执行验证。<br>
        • 六任务主评测改善运行时等指标；三任务留一验证显示冻结记忆和零更新技能均有迁移收益，但跨任务实验更换了模型，不能与主结果无条件合并。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-23</td>
      <td style="width: 55%;"><strong>BRAG: Bayesian Retrieval Augmented Generation</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.31656"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • BRAG 将长期记忆检索建模为带动态效用的贝叶斯推断，关注新信息使旧记录过时的情形。<br>
        • 用锚定原始嵌入的混合分布描述记忆块可回答的查询，并依据反馈在线更新少量键和效用统计。<br>
        • 在过时记忆任务上新块召回达 0.80–0.86；九个月个人智能体记忆的留出查询 Recall@5 从 0.75 升至 0.98，但静态任务上的优势较小。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-23</td>
      <td style="width: 55%;"><strong>MORSE: Optimizing Streaming Memory Design via Open-World Auto-Research</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.30011"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 提出MORSE，用反复出现的流式记忆错误驱动自动研究。<br>
        • 按失败原因分组，检索论文、模型和代码，修改证据存取方式，并先验证准确率再优化速度。<br>
        • Qwen3-VL-8B在OVO-Bench达到75.1%准确率、平均0.30秒回答；结论基于固定骨干的留出流比较。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-23</td>
      <td style="width: 55%;"><strong>STMemoLLM: A Spatial-Temporal Memory-Augmented LLM for Robust Traffic Forecasting</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.30148"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 提出STMemoLLM，用模式原型记忆增强LLM交通预测。<br>
        • 训练阶段学习固定推理原型，以传感器偏好控制读取和压缩，再筛选可靠残差补充变化。<br>
        • 八数据集报告鲁棒性，并在两数据集五种子消融；原型推理时固定，不应描述为在线跨会话记忆更新。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-23</td>
      <td style="width: 55%;"><strong>Composing Independently Distilled Memory and Retrieval Policies for Long-Term Agents</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.30230"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 研究独立蒸馏的记忆写入和检索策略能否直接组合。<br>
        • 分别从教师行动轨迹训练3B专家，与固定回答器连接，并消融策略兼容性。<br>
        • LongMemEval设置达到73.1%，额外RL后75.2%；比较结果依专家组合和任务适配，不能归因于单个模块。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-23</td>
      <td style="width: 55%;"><strong>MMMem: Self-Improving Agents with Task-Aware Multimodal Experience Consolidation</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.30287"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 提出MMMem，将多模态原始记录与任务后经验共同保存。<br>
        • 建立源链接多视图，结合记忆预热和自训练；从完成任务提炼情境、结论及证据，再按任务检索和保留。<br>
        • Qwen3.5-9B在三个记忆基准相对最强基线提升36.9%、17.6%、15.2%；外部记忆与训练共同贡献收益。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-23</td>
      <td style="width: 55%;"><strong>Seeing Together, Acting Apart: Shared Environmental Understanding for Multi-Robot Navigation</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.30310"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 提出SEER，在决策前建立多机器人共享环境理解。<br>
        • 汇总局部观察为共享记忆，按时空相似性检索，并以预测世界模型编码为导航token。<br>
        • 对专用VLN和通用VLM导航均报告提升；证据限于所测导航设置，摘要未给统一数值。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-23</td>
      <td style="width: 55%;"><strong>DMC-5: Dual-Model Collaboration with Cache-aware Context Compression for Long-horizon Agents</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.30412"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 提出DMC-5，将完整轨迹维护与行动生成交给不同模型。<br>
        • 保留只追加的原始轨迹，以紧凑决策视图供智能体读取，并用YAMATO保留工具操作关键事实。<br>
        • 三个任务集上输入减少38.5%–57.0%、总成本减少14.5%–28.0%；效果依缓存价格、压缩模型和任务设置而定。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-23</td>
      <td style="width: 55%;"><strong>Doc-to-LoRA Analysis: Query Conditioning, Wrong Facts, and Distractor Interference</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.30825"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 评估将用户文档编译为LoRA记忆能否替代文本上下文。<br>
        • 通过事实问答、错误事实和逐层干预定位多文档干扰，并测试联合编译与适配器组合。<br>
        • D2L总体弱于上下文学习；PersonaMem-v2接近文本记忆时仍保留文本情节，节省有限且吞吐收益依模型与批量而变。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-22</td>
      <td style="width: 55%;"><strong>When Successful Collaboration Becomes an Attack Surface: Insider Memory Poisoning in Multi-Agent Systems</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Memory%20Security-blue" alt="Memory Security"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.31307"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 揭示共享成功经验可成为多智能体内部攻击者的持久记忆投毒通道。<br>
        • MIMPA 仅通过正常参与将载荷写入成功任务记录，待后续目标任务召回时诱导错误答案，并结合触发放大影响。<br>
        • 在三个基准和两种 LLM 骨干上优于比较的内部攻击，在层级记忆下仍有效；审计仅部分缓解，结论限于所测攻击与防御设置。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-22</td>
      <td style="width: 55%;"><strong>ContextFact: Remembering Facts in Context for Long-Term Conversational Agents</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.29155"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 提出ContextFact，保留事实的解释上下文并连接跨会话实体。<br>
        • 回访源对话重建实体表示，分别重排事实/实体视图，再沿实体关联扩展证据。<br>
        • Qwen3.5-27B在LoCoMo/LongMemEval-S达到86.49%/91.00%，仅用最强对比方法21%的证据token；结果来自指定骨干。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-22</td>
      <td style="width: 55%;"><strong>DoppelVet: Comparative Safety Verification for Self-Evolving Agents</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Memory%20Security-blue" alt="Memory Security"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.29306"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 提出DoppelVet，在记忆或技能更新进入持久状态前进行比较验证。<br>
        • 构造与候选匹配既有验证信号的替代更新，从相同状态重放并双顺序比较行为。<br>
        • 九种验证器在Tool任务的平均有害更新AUC由0.681升至0.826；Grid十代循环退化轨迹降至0.43%，两场景不可混为同一指标。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-22</td>
      <td style="width: 55%;"><strong>MERIT: Experience-Guided Memory for Long-Horizon Persona-Specific Persuasive Dialogue</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.29679"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 提出MERIT，面向持续多年交互的动态用户记忆。<br>
        • 将四类说服相关图记忆与个体策略成败理由库结合，按用户演变组合提示而不更新参数。<br>
        • 在60个策划persona的PERSIST上，两骨干说服吸引力评分为4.10/4.74；证据来自人工核验的构造情景。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-22</td>
      <td style="width: 55%;"><strong>How Should a Home Robot Update Its Memories When Human Routines Change?</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.29818"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 研究家庭日常模式改变后又恢复时，机器人记忆应如何更新。<br>
        • 在模拟疾病、康复、复发情景中比较完整目击历史、文字摘要和两者结合，并删除早期经历作对照。<br>
        • 保留历史优于仅摘要，额外摘要未显示可测收益；这是模拟家庭中的负结果，不能推广为所有摘要均无效。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-21</td>
      <td style="width: 55%;"><strong>EvoViM: Recursively Self-Evolving Visual Agents for Exploration with Deferred Queries</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.28574"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 提出EvoViM，在探索后才获知问题的设置中演化视觉记忆程序。<br>
        • 冻结模型从自身轨迹定位证据丢失或误用，修订存取操作以及指导后续修订的笔记和工具。<br>
        • 六任务、三模型相对AutoMem平均得分提升31.3–47.6点；证据来自留出回合，含三项延后查询任务。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-21</td>
      <td style="width: 55%;"><strong>Internalized Experience: How Training Data Shapes Memory Formation in LLMs</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.28613"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 提出FSMem，用状态转移数据研究LLM如何形成可复用规则记忆。<br>
        • 在合成世界、规划和代码中控制动作类型、覆盖度和轨迹深度，评测有效动作及执行结果预测。<br>
        • 更多动作类型增加内化难度，混合长短轨迹可优于仅长轨迹且更省token；规律限于所测训练任务。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-21</td>
      <td style="width: 55%;"><strong>HyperHarness: Learning to Generate Personalized Agent Harnesses from User Histories</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.29062"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 提出HyperHarness，从用户历史一次生成个性化记忆读取代码。<br>
        • 跨训练用户优化共享生成器，部署时为新用户合成检索与回答指导函数，无需逐用户任务评分搜索。<br>
        • 三基准三回答模型的九个设置中七个第一、两个第二；最高5.95点提升并非所有设置的统一收益。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-20</td>
      <td style="width: 55%;"><strong>VideoJSON: A Minimal Harness Beats Purpose-Built Memory for Ultra-Long Video Understanding</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.28167"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 提出VideoJSON，用简单结构化记忆支持超长视频问答。<br>
        • VLM将每分钟视频写成含事件、实体、地点和语音的JSON，编码智能体用多步Python/Bash查询记录。<br>
        • 四基准优于所比方法，消融支持代码检索与结构字段；默认查询不访问原视频，结果依记录质量和策略模型。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-20</td>
      <td style="width: 55%;"><strong>Epistemic Guard: Out-of-Process MCP Receipt Proxying, Post-Turn Prose Supervision, and Provenance-Gated Memory for Tool-Using Autonomous Agents</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Memory%20Security-blue" alt="Memory Security"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.27095"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 提出Epistemic Guard，将工具执行收据与持久记忆写入资格绑定。<br>
        • 进程外签名和Merkle日志验证执行证据，以七类来源域门控SQLite写入，并检查后续文字陈述。<br>
        • 100次未授权写入测试全部阻止；真实代理轨迹误报率38.24%，不能以合规套件成功率代表实际安全保证。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-20</td>
      <td style="width: 55%;"><strong>NavTTT: Adaptive Parametric Memory via Hierarchical Test-Time Training for Vision-and-Language Navigation</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.27219"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 提出NavTTT，用回合内快权重保存导航历史。<br>
        • 全局导航上下文筛选信息，融合语言指令和空间表示，各解码深度维护独立参数记忆以减少干扰。<br>
        • 在VLN-CE和真实机器人上报告有效导航与指令跟随；属于回合局部适应，不等于跨会话永久学习。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-20</td>
      <td style="width: 55%;"><strong>VMSA: Video Memory Skill Agent for Long Video Understanding</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Procedural%20Memory-blue" alt="Procedural Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.27381"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 提出VMSA，联合设计视频证据记忆与可复用检索技能。<br>
        • 从成功轨迹提炼程序，按覆盖度增补/修订并定期合并，跨基准读取相关技能指导检索和验证。<br>
        • 七基准中三个周长视频任务领先，Ego-R1最高提升9.4%；技能来自目标组以外基准，部分长视频设置关闭原片检查。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-20</td>
      <td style="width: 55%;"><strong>Embodied-Harness: Towards Recursive Self-Improvement for Robotic Manipulation</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.27689"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 提出Embodied-Harness，将执行记录转为分层智能体记忆。<br>
        • Actor保留进展与详细反馈，Reflector累积任务经验并生成后续操作指导；设计包括跨任务知识抽象。<br>
        • RoboSPA-Long L5去掉长期记忆时成功率59.5%降至48.5%；跨任务和跨本体迁移仍待进一步验证。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-20</td>
      <td style="width: 55%;"><strong>Video-as-Weights: Compiling a Video Once into Parametric and Token Memory</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.28221"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 提出Video-as-Weights，在未知问题时将视频编译为参数与token记忆。<br>
        • 编译器从各层生成冻结解释器的LoRA和可选前缀，支持同模型编译及大到小迁移。<br>
        • 六视频QA基准上0.8B解释器较完整上下文提升1.7或4.3点；机制分析区分有无前缀时权重的存取作用。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-20</td>
      <td style="width: 55%;"><strong>Evaluating Memanto on DolphinBench for AI Agents</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Memory%20Evaluation-blue" alt="Memory Evaluation"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.28231"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 评估Memanto在隐含记忆需求的DolphinBench工作任务中的表现。<br>
        • 用信息论相关性排序记忆，在Hermes与GPT-6-Luna中完成600项记忆依赖任务，每会话最多6轮。<br>
        • 完成503项即83.83%，总费用10.86美元；因骨干与迭代预算不同，与公开基线只能比较整套系统。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-19</td>
      <td style="width: 55%;"><strong>DriftGuard: Online Memory-Drift Detection via Causal Attribution for LLM Agents</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Memory%20Security-blue" alt="Memory Security"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.25583"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 提出DriftGuard，估计检索记忆对智能体行为漂移的因果风险。<br>
        • 离线成对重放原始与单条中和后的轨迹，训练在线模型从行动前信息预测多维漂移分数。<br>
        • 报告有效识别危险记忆并支持在线防御；在线估计依赖离线反事实标签，摘要未给统一效果数值。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-19</td>
      <td style="width: 55%;"><strong>KeyMem: Temporal Occupancy Control for Robust Streaming VideoLLM Memory</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.25649"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 提出KeyMem，限制单一时间片段对流式视觉记忆的占用。<br>
        • 归一化原有分数并按时间桶设置硬配额，可选秘密密钥采样，防止短片段驱逐长期证据。<br>
        • 小预算下最差准确率由42.2%升至73.3%–76.1%；密钥在自然压力下无明显优势，也不总胜过最佳确定性配额。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-19</td>
      <td style="width: 55%;"><strong>From Geographic Memory to Spatial Generalization in Large Language Models</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.25703"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 研究地理记忆与空间泛化应如何分别评测。<br>
        • 将连续位置编码投影为空间token，在洛杉矶和伦敦数据上分开测试已见/未见位置描述，并探测各层表示。<br>
        • 连续表示改善未见地点描述并小幅提升下游定位；表征聚类与探测提供支持，但不证明任意地理推理能力。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-19</td>
      <td style="width: 55%;"><strong>STARK: Moving towards Personalized Agents That Truly Learn and Remember</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.25705"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 提出STARK，将情节记录与行为洞察组织为双图记忆。<br>
        • 情节图保存时间/因果/语义关系，洞察图以事件作证据边，直接检索行为知识并探索跨用户迁移。<br>
        • LongMemEval和LoCoMo特定子任务的judge分数提升1.48/0.93；跨用户结果来自LongLaMP稀疏设置，不代表普遍迁移。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-19</td>
      <td style="width: 55%;"><strong>MemMend: A Selective Revision Framework for Memory Question Answering</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.25721"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 提出MemMend，选择性修订长期记忆问答而非重写所有答案。<br>
        • 路由疑似不完整答案，以可解析来源坐标约束精确文本替换；无合法编辑时保留原答案。<br>
        • LoCoMo开发集较验证链减少62.37%修订调用；跨数据迁移仍有完整性缺口，来源约束的独立质量收益未解决。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-19</td>
      <td style="width: 55%;"><strong>HabitusMem: Belief Memory over Evolving User Preferences for LLM Agents</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Agent%20Memory-blue" alt="Agent Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.25855"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 提出HabitusMem，将用户记忆表示为可修订偏好信念。<br>
        • 训练写入器结合当前请求与历史，为冻结智能体生成含证据、范围和状态的文字记录。<br>
        • 两个智能体家族在PersonaMem-v2和VitaBench 2.0上优于所比记忆系统；消融区分请求条件化和辅助训练的作用。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-19</td>
      <td style="width: 55%;"><strong>Decoupled Knowledge Retrieval and Compact Memory Enable Reliable Lifelong Model Editing</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.25861"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 提出BiSpace，分离终身知识编辑中的记忆检索与注入。<br>
        • 在外部语义空间定位编辑，在LLM内部表示空间以稀疏紧凑更新注入知识。<br>
        • 每项存储约为原始10.2%，测试至16K编辑；更困难基准整体性能提升超过23%，依具体指标与基线定义。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-19</td>
      <td style="width: 55%;"><strong>Thinking in Streams: Proactive Spatial Reasoning with Vision-Language Models</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/LLM%20Memory-blue" alt="LLM Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.25865"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 提出ProSpace任务与模型，评测流式视频中何时应回应空间条件。<br>
        • 因果估计几何编码注入VLM中间层，以KV作为空间记忆并选择空间token。<br>
        • 模型改善及时回应和正确拒答，但仍与人类有明显差距；相关分析限定于所测九类空间任务。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-19</td>
      <td style="width: 55%;"><strong>Generalist Meets Specialists: An Evolving Multimodal Agent with Persistent Tool Orchestration for Traffic Scenario Understanding</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Procedural%20Memory-blue" alt="Procedural Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.25868"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 提出StarTV-Agent，以持久工作流经验复用视觉工具编排。<br>
        • 从真实执行保存通用工具步骤，按执行反馈添加或修订，快路径绑定新任务参数，失败时转慢速推理。<br>
        • 三基准最高相对提升8.0%、token最多减少52.1%；完成不等于答案正确，记忆维护禁止保存具体答案并使用契约检查。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-19</td>
      <td style="width: 55%;"><strong>EvoMem: Self-Evolving Skills for Time-Aware Long Video Memory Agents</strong></td>
      <td style="width: 15%;"><img src="https://img.shields.io/badge/Procedural%20Memory-blue" alt="Procedural Memory"></td>
      <td style="width: 15%;"><a href="https://arxiv.org/pdf/2611.25889"><img src="https://img.shields.io/badge/arXiv-Paper-%23D2691E?logo=arxiv" alt="Paper Badge"></a></td>
    </tr>
    <tr>
      <td colspan="3">
        • 提出EvoMem，以时间对齐记忆和演化技能维持视频证据链。<br>
        • 从成败轨迹提炼带适用边界的检索程序，以独立验证奖励接纳有效技能并保存拒绝历史。<br>
        • 四视频QA基准平均60.1%，较先前最佳平均高8.6点；演化与最终评测问题分离，收益依训练和验证分布。
      </td>
    </tr>
    <tr>
      <td rowspan="2" style="width: 15%;">2026-11-19</td>
      <td style="width: 55%;"><strong>SpatialMem: