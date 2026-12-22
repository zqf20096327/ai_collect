# The Last Mile of Retrieval: A Survey of Evolving Retrieval Roles in the LLM Era

[![Paper: alphaXiv](https://img.shields.io/badge/Paper-alphaXiv-B31B1B?style=flat)](https://www.alphaxiv.org/abs/2611.retrieval-roles-llm-era)
[![Hugging Face Collection: TTC Models](https://img.shields.io/badge/%F0%9F%A4%97%20Collection-TTC%20Models-FFBF47?style=flat)](https://huggingface.co/collections/Yuki131/retrieval-as-test-time-compute)
[![Index: TTC Methods](https://img.shields.io/badge/Index-TTC%20Methods-007EC6?style=flat)](#ttc-methods)
[![Benchmarks: Browse](https://img.shields.io/badge/Benchmarks-Browse-4C8C4A?style=flat)](#benchmark-index)
[![Contribute: Guidelines](https://img.shields.io/badge/Contribute-Guidelines-7957B8?style=flat)](#contributing)

**Is Retrieval Dead? 🤨 What’s Next for IR Research in the Post-RAG Era? 🤔**

In traditional search, retrieval serves as **Output**: the system returns a ranked list, and the user takes it from there. We call the work between finding relevant material and using it to complete a task **the last mile of retrieval**.

LLMs take on more of that work across three roles. In **Context**, the model answers using passages selected by a retriever. In **Tool**, the model decides when and what to search for, while the retriever selects the results. In **Test-Time Compute (TTC)**, the model exercises greater agency by computing over corpus material at test time and using intermediate results to guide further exploration. This extends the last mile to include work traditionally handled by specialized retrieval systems.

Our survey reviews representative methods and benchmarks across all four retrieval roles and outlines what IR research should focus on in the post-RAG era.

**Paper** · [alphaXiv](https://www.alphaxiv.org/abs/2611.retrieval-roles-llm-era) · [Preprints.org](https://www.preprints.org/manuscript/202612.0134)
<!--
**🤗 Hugging Face Collection** · [Models for Retrieval as TTC](https://huggingface.co/collections/Yuki131/retrieval-as-test-time-compute)
-->
<a name="start-here"></a>**Contents** · [Evolving Roles](#four-evolving-retrieval-roles) · [Retrieval Systems](#retrieval-systems-under-growing-llm-agency) · [Reading List](#reading-list) · [TTC Methods](#ttc-methods) · [Benchmark Index](#benchmark-index) · [Trends](#retrieval-trends) · [Contributing](#contributing) · [Contact](#contact) · [Our Paper](#our-paper) · [Citation](#citation)

<a href="assets/four-retrieval-roles.png"><img src="assets/four-retrieval-roles.png" width="800" alt="Four retrieval roles illustrating who directs search and who works with corpus material"></a>

_Four retrieval roles, from ranked results that users inspect to corpus operations that models compose at test time._

<a name="survey-comparison"></a>

<a name="comparison-with-related-surveys"></a>

## 🔎 Comparison with Related Surveys

The surveys below cover information retrieval, retrieval-augmented generation, and search agents. The last column shows which retrieval roles each one emphasizes.

| Survey                                                       | Primary Scope                   | Organizing Principle                                         | Representative Retrieval Roles     |
| ------------------------------------------------------------ | ------------------------------- | ------------------------------------------------------------ | ---------------------------------- |
| [Lin et al. (2021)](https://arxiv.org/abs/2010.06467v3)      | Transformer-based text ranking  | Dense retrieval and reranking                                | Output                             |
| [Kuo et al. (2024)](https://arxiv.org/abs/2406.01197v2)      | Generative retrieval            | Generative retrieval: numerical vs. string DocIDs            | Output                             |
| [Zhang et al. (2025a)](https://arxiv.org/abs/2507.20783)     | General-purpose text embeddings | Basic and advanced roles of PLMs in embedding models         | Output                             |
| [Gao et al. (2023d)](https://arxiv.org/abs/2312.10997)       | RAG for LLMs                    | RAG paradigms and pipeline components                        | Context, Tool                      |
| [Fan et al. (2024)](https://arxiv.org/abs/2405.06211)        | Retrieval-augmented LLMs        | RAG architectures, training strategies, and applications     | Context                            |
| [Wu et al. (2026b)](https://link.springer.com/article/10.1007/s10462-026-11605-7) | RAG for NLP                     | Retriever, retrieval fusion, and generator                   | Context                            |
| [Li et al. (2025f)](https://arxiv.org/abs/2507.09477)        | RAG-Reasoning Systems           | Reasoning for RAG, RAG for reasoning, and their integration  | Context, Tool                      |
| [Singh et al. (2025)](https://arxiv.org/abs/2501.09136)      | Agentic RAG                     | Agentic workflow patterns and a taxonomy of agentic RAG systems | Tool                               |
| [Xi et al. (2026)](https://aclanthology.org/2026.acl-long.374/) | LLM-based search agents         | Search agent architectures, optimization, applications, and evaluation | Tool                               |
| **This survey**                                              | The last mile of retrieval      | Evolving Retrieval Roles in the LLM Era                      | **Output, Context, Tool, and TTC** |

<a name="four-retrieval-roles"></a>

<a name="four-evolving-retrieval-roles"></a>

## 🍀 Four Evolving Retrieval Roles

Consider a user looking for an answer in a document collection. In the **Output** setting, a retriever ranks documents and the user reads the results. In the **Context** setting, the retrieval pipeline supplies passages to a language model, which uses them to answer the question.

In the **Tool** setting, the model decides when to search and what to request. The underlying retriever matches each request against the corpus and selects candidates. With **test-time compute (TTC)**, the model decides which operations to run on accessible corpus material and how to combine the results. These roles can coexist. A model can use an index to find documents and then use code to filter, read, and compare their contents.

### Shifting Responsibilities in the Last Mile of Retrieval

<!-- Match both comparisons to the survey table titled "Defining capabilities and relative reliance across the four retrieval roles". -->

**Defining capabilities.** A check mark (✓) indicates a capability typically associated with the role. A cross (×) means the role does not require that capability.

| Retrieval role | Answer generation | Retrieval agency | Corpus interaction |
| -------------- | :---------------: | :--------------: | :----------------: |
| **Output**     |         ×         |        ×         |         ×          |
| **Context**    |         ✓         |        ×         |         ×          |
| **Tool**       |         ✓         |        ✓         |         ×          |
| **TTC**        |         ✓         |        ✓         |         ✓          |

**Relative reliance.** High, Medium, and Low are illustrative levels of reliance across the four roles.

| Retrieval role | Human users | Retrieval systems | Language models |
| -------------- | :---------: | :---------------: | :-------------: |
| **Output**     |    High     |       High        |       Low       |
| **Context**    |     Low     |       High        |     Medium      |
| **Tool**       |     Low     |      Medium       |      High       |
| **TTC**        |     Low     |        Low        |      High       |

**Shifts in responsibility.** LLMs increasingly take on work previously left to users. In TTC, the last mile extends to work traditionally handled by specialized retrieval systems.

| Retrieval role | User → LLM | Retrieval system → LLM |
| --- | --- | --- |
| **Output** | — | — |
| **Context** | Answer generation | — |
| **Tool** | Answer generation + retrieval agency | — |
| **TTC** | Answer generation + retrieval agency | **Corpus interaction** |

### Evaluation Protocols by Role

The Output example evaluates a ranked list. In the other three examples, the model answers using supplied passages (Context), a search tool (Tool), or a corpus workspace (TTC). On small screens, scroll across wide comparison tables to see every column.

<!-- Match the columns and row values to the survey table titled "Evaluation protocols by retrieval role". -->

| Retrieval role | Example abilities assessed | Information access           | Input                    | Evaluated output |
| -------------- | -------------------------- | ---------------------------- | ------------------------ | ---------------- |
| **Output**     | Relevance ranking          | Rank items by relevance      | Query + candidate set    | Ranked list      |
| **Context**    | Context utilization        | Use supplied context         | Query + supplied context | Answer           |
| **Tool**       | Retrieval decisions        | Retrieve via a search tool   | Query + search interface | Answer           |
| **TTC**        | Corpus interaction         | Compute over corpus material | Query + corpus workspace | Answer           |

<a name="tool-vs-ttc"></a>
<a name="one-benchmark-two-retrieval-protocols"></a>

### Tool vs. TTC

BrowseComp-Plus pairs challenging factual questions with a fixed document corpus. The original search-agent experiments and the Direct Corpus Interaction (DCI) study illustrate two ways an agent can access that corpus.

- **Tool.** The agent submits a query to a retriever. In the default search-only setup, the retriever returns the top five results, each containing up to 512 tokens from the beginning of its document. The agent can use these previews to formulate a new query, which the retriever runs against the same corpus to return the top five results for that query. [BrowseComp-Plus](https://aclanthology.org/2026.acl-long.1023/)
- **Test-Time Compute (TTC).** In the DCI study, the agent searches the corpus files directly through a terminal. It can search for a name, inspect the lines around a match, and use what it finds to decide which file or passage to read next. [Direct Corpus Interaction](https://arxiv.org/abs/2605.05242)


<a name="retrieval-systems-under-growing-llm-agency"></a>

## ⚙️ Retrieval Systems under Growing LLM Agency

Seven retrieval components span four stages, from corpus preparation to post-retrieval processing. In a system-centric design, the retrieval pipeline selects the evidence the model receives. In an LLM-centric design, the model directs the next search or reading operation. An index can narrow the search space in either design.

<a href="assets/simplifying-retrieval-systems.png"><img src="assets/simplifying-retrieval-systems.png" width="640" alt="A system-centric pipeline prepares evidence for an LLM. In an LLM-centric workspace, the model searches, filters, reads, and verifies corpus material with optional indexing."></a>

_The left panel shows a retrieval pipeline selecting evidence for the model. The right panel shows the model searching, filtering, and verifying evidence in a corpus workspace._

| Stage                     | Common Components                                            | How to Simplify                                              |
| ------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| Corpus preparation        | Document preprocessing, chunking, representation and indexing | DCI searches raw corpus files at test time. Preparing those files can still require parsing and cleaning. [DCI](https://arxiv.org/abs/2605.05242) |
| Pre-retrieval processing  | Query optimization through rewriting, expansion, decomposition, or routing | The model formulates a search query during reasoning and uses the results to decide what to ask next. [Search-R1](https://arxiv.org/abs/2503.09516) |
| Retrieval                 | Sparse or dense first-stage retrieval                        | RISE uses BM25 to bring candidate documents into a workspace. The model searches the files and reads selected lines. [RISE](https://arxiv.org/abs/2606.06880) |
| Post-retrieval processing | Reranking, context selection and compression                 | An RLM keeps text in an external environment where it can use code to select and process relevant spans. [Recursive Language Models](https://arxiv.org/abs/2512.24601v3) |

<a name="papers"></a>

<a name="reading-list"></a>

## 📚 Reading List

[Output](#output) · [Context](#context) · [Tool](#tool) · [TTC](#ttc)

<!-- Follow the survey's method taxonomy and four role chapters. List the verified paper title followed by linked resource badges. A paper may appear in two topics when the taxonomy uses both settings. -->

### Output

**Query transformation**

- **Precise Zero-Shot Dense Retrieval without Relevance Labels** [![ACL 2023.07](https://img.shields.io/badge/ACL-2023.07-blue)](https://aclanthology.org/2023.acl-long.99/) [![GitHub repository](https://img.shields.io/github/stars/texttron/hyde.svg?style=social)](https://github.com/texttron/hyde)
- **Query2doc: Query Expansion with Large Language Models** [![EMNLP 2023.12](https://img.shields.io/badge/EMNLP-2023.12-blue)](https://aclanthology.org/2023.emnlp-main.585/)
- **Query Rewriting in Retrieval-Augmented Large Language Models** [![EMNLP 2023.12](https://img.shields.io/badge/EMNLP-2023.12-blue)](https://aclanthology.org/2023.emnlp-main.322/) [![GitHub repository](https://img.shields.io/github/stars/xbmxb/RAG-query-rewriting.svg?style=social)](https://github.com/xbmxb/RAG-query-rewriting)
- **Take a Step Back: Evoking Reasoning via Abstraction in Large Language Models** [![ICLR 2024.05](https://img.shields.io/badge/ICLR-2024.05-blue)](https://proceedings.iclr.cc/paper_files/paper/2024/hash/592da1445a51e54a3987958b5831948f-Abstract-Conference.html)

**Dense and sparse retrieval**

- **Dense Passage Retrieval for Open-Domain Question Answering** [![EMNLP 2020.11](https://img.shields.io/badge/EMNLP-2020.11-blue)](https://aclanthology.org/2020.emnlp-main.550/) [![GitHub repository](https://img.shields.io/github/stars/facebookresearch/DPR.svg?style=social)](https://github.com/facebookresearch/DPR)
- **Approximate Nearest Neighbor Negative Contrastive Learning for Dense Text Retrieval** [![arXiv 2020.07](https://img.shields.io/badge/arXiv-2020.07-red)](https://arxiv.org/abs/2007.00808) [![GitHub repository](https://img.shields.io/github/stars/microsoft/ANCE.svg?style=social)](https://github.com/microsoft/ANCE)
- **Unsupervised Dense Information Retrieval with Contrastive Learning** [![arXiv 2021.12](https://img.shields.io/badge/arXiv-2021.12-red)](https://arxiv.org/abs/2112.09118) [![GitHub repository](https://img.shields.io/github/stars/facebookresearch/contriever.svg?style=social)](https://github.com/facebookresearch/contriever)
- **Text Embeddings by Weakly-Supervised Contrastive Pre-training** [![arXiv 2022.12](https://img.shields.io/badge/arXiv-2022.12-red)](https://arxiv.org/abs/2212.03533v1) [![GitHub code](https://img.shields.io/badge/GitHub-white)](https://github.com/microsoft/unilm/tree/master/e5)
- **ColBERT: Efficient and Effective Passage Search via Contextualized Late Interaction over BERT** [![arXiv 2020.04](https://img.shields.io/badge/arXiv-2020.04-red)](https://arxiv.org/abs/2004.12832) [![GitHub repository](https://img.shields.io/github/stars/stanford-futuredata/ColBERT.svg?style=social)](https://github.com/stanford-futuredata/ColBERT/tree/colbertv1)
- **NV-Embed: Improved Techniques for Training LLMs as Generalist Embedding Models** [![ICLR 2025.04](https://img.shields.io/badge/ICLR-2025.04-blue)](https://proceedings.iclr.cc/paper_files/paper/2025/hash/c4bf73386022473a652a18941e9ea6f8-Abstract-Conference.html) [![Hugging Face](https://img.shields.io/badge/Hugging%20Face-yellow)](https://huggingface.co/nvidia/NV-Embed-v2)
- **Qwen3 Embedding: Advancing Text Embedding and Reranking Through Foundation Models** [![arXiv 2025.06](https://img.shields.io/badge/arXiv-2025.06-red)](https://arxiv.org/abs/2506.05176v3) [![GitHub repository](https://img.shields.io/github/stars/QwenLM/Qwen3-Embedding.svg?style=social)](https://github.com/QwenLM/Qwen3-Embedding)
- **KaLM-Embedding: Superior Training Data Brings A Stronger Embedding Model** [![arXiv 2025.01](https://img.shields.io/badge/arXiv-2025.01-red)](https://arxiv.org/abs/2501.01028v4) [![Hugging Face](https://img.shields.io/badge/Hugging%20Face-yellow)](https://huggingface.co/HIT-TMG/KaLM-embedding-multilingual-mini-instruct-v1.5)
- **KaLM-Embedding-V2: Superior Training Techniques and Data Inspire A Versatile Embedding Model** [![ICLR 2026.04](https://img.shields.io/badge/ICLR-2026.04-blue)](https://proceedings.iclr.cc/paper_files/paper/2026/hash/6082359ffba504842a41da0d6a3cffe2-Abstract-Conference.html) [![Hugging Face](https://img.shields.io/badge/Hugging%20Face-yellow)](https://huggingface.co/collections/KaLM-Embedding/lychee-kalm-embedding)
- **The Probabilistic Relevance Framework: BM25 and Beyond** [![FnT IR 2009](https://img.shields.io/badge/FnT%20IR-2009-blue)](https://www.staff.city.ac.uk/~sbrp622/papers/foundations_bm25_review.pdf)
- **SPLADE: Sparse Lexical and Expansion Model for First Stage Ranking** [![arXiv 2021.07](https://img.shields.io/badge/arXiv-2021.07-red)](https://arxiv.org/abs/2107.05720) [![GitHub repository](https://img.shields.io/github/stars/naver/splade.svg?style=social)](https://github.com/naver/splade)

**Language-model reranking**

- **Passage Re-ranking with BERT** [![arXiv 2019.01](https://img.shields.io/badge/arXiv-2019.01-red)](https://arxiv.org/abs/1901.04085v1) [![GitHub repository](https://img.shields.io/github/stars/nyu-dl/dl4marco-bert.svg?style=social)](https://github.com/nyu-dl/dl4marco-bert)
- **Document Ranking with a Pretrained Sequence-to-Sequence Model** [![EMNLP Findings 2020.11](https://img.shields.io/badge/EMNLP%20Findings-2020.11-blue)](https://aclanthology.org/2020.findings-emnlp.63/) [![GitHub repository](https://img.shields.io/github/stars/castorini/pygaggle.svg?style=social)](https://github.com/castorini/pygaggle)
- **Improving Passage Retrieval with Zero-Shot Question Generation** [![EMNLP 2022.12](https://img.shields.io/badge/EMNLP-2022.12-blue)](https://aclanthology.org/2022.emnlp-main.249/) [![GitHub repository](https://img.shields.io/github/stars/DevSinghSachan/unsupervised-passage-reranking.svg?style=social)](https://github.com/DevSinghSachan/unsupervised-passage-reranking)
- **Lychee-Reranker: Fast but Not Late Interaction for Compressed Document Reranking** [![arXiv 2026.06](https://img.shields.io/badge/arXiv-2026.06-red)](https://arxiv.org/abs/2606.22807) [![GitHub repository](https://img.shields.io/github/stars/HITsz-TMG/Lychee-Reranker.svg?style=social)](https://github.com/HITsz-TMG/Lychee-Reranker)
- **Large Language Models are Effective Text Rankers with Pairwise Ranking Prompting** [![NAACL Findings 2024.06](https://img.shields.io/badge/NAACL%20Findings-2024.06-blue)](https://aclanthology.org/2024.findings-naacl.97/)
- **Is ChatGPT Good at Search? Investigating Large Language Models as Re-Ranking Agents** [![EMNLP 2023.12](https://img.shields.io/badge/EMNLP-2023.12-blue)](https://aclanthology.org/2023.emnlp-main.923/) [![GitHub repository](https://img.shields.io/github/stars/sunnweiwei/RankGPT.svg?style=social)](https://github.com/sunnweiwei/RankGPT)
- **RankZephyr: Effective and Robust Zero-Shot Listwise Reranking is a Breeze!** [![arXiv 2023.12](https://img.shields.io/badge/arXiv-2023.12-red)](https://arxiv.org/abs/2312.02724) [![GitHub repository](https://img.shields.io/github/stars/castorini/rank_llm.svg?style=social)](https://github.com/castorini/rank_llm)

**User interaction**

- **The design of browsing and berrypicking techniques for the online search interface** [![Online Review 1989](https://img.shields.io/badge/Online%20Review-1989-blue)](https://doi.org/10.1108/eb024320)

### Context

**Context input**

- **Reading Wikipedia to Answer Open-Domain Questions** [![ACL 2017.07](https://img.shields.io/badge/ACL-2017.07-blue)](https://aclanthology.org/P17-1171/) [![GitHub repository](https://img.shields.io/github/stars/facebookresearch/DrQA.svg?style=social)](https://github.com/facebookresearch/DrQA)
- **Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks** [![arXiv 2020.05](https://img.shields.io/badge/arXiv-2020.05-red)](https://arxiv.org/abs/2005.11401) [![GitHub code](https://img.shields.io/badge/GitHub-white)](https://github.com/huggingface/transformers/tree/main/src/transformers/models/rag)
- **Leveraging Passage Retrieval with Generative Models for Open Domain Question Answering** [![EACL 2021.04](https://img.shields.io/badge/EACL-2021.04-blue)](https://aclanthology.org/2021.eacl-main.74/) [![GitHub repository](https://img.shields.io/github/stars/facebookresearch/FiD.svg?style=social)](https://github.com/facebookresearch/FiD)
- **In-Context Retrieval-Augmented Language Models** [![TACL 2023](https://img.shields.io/badge/TACL-2023-blue)](https://aclanthology.org/2023.tacl-1.75/) [![GitHub repository](https://img.shields.io/github/stars/AI21Labs/in-context-ralm.svg?style=social)](https://github.com/AI21Labs/in-context-ralm)
- **REPLUG: Retrieval-Augmented Black-Box Language Models** [![NAACL 2024.06](https://img.shields.io/badge/NAACL-2024.06-blue)](https://aclanthology.org/2024.naacl-long.463/)
- **FiE: Building a Global Probability Space by Leveraging Early Fusion in Encoder for Open-Domain Question Answering** [![EMNLP 2022.12](https://img.shields.io/badge/EMNLP-2022.12-blue)](https://aclanthology.org/2022.emnlp-main.285/)
- **Latent Retrieval for Weakly Supervised Open Domain Question Answering** [![ACL 2019.07](https://img.shields.io/badge/ACL-2019.07-blue)](https://aclanthology.org/P19-1612/) [![GitHub code](https://img.shields.io/badge/GitHub-white)](https://github.com/google-research/language/tree/master/language/orqa)

**RAG training**

- **Retrieval Augmented Language Model Pre-Training** [![ICML 2020](https://img.shields.io/badge/ICML-2020-blue)](https://proceedings.mlr.press/v119/guu20a.html) [![GitHub code](https://img.shields.io/badge/GitHub-white)](https://github.com/google-research/language/tree/master/language/realm)
- **Atlas: Few-shot Learning with Retrieval Augmented Language Models** [![JMLR 2023](https://img.shields.io/badge/JMLR-2023-blue)](https://jmlr.org/papers/v24/23-0037.html) [![GitHub repository](https://img.shields.io/github/stars/facebookresearch/atlas.svg?style=social)](https://github.com/facebookresearch/atlas)
- **Unsupervised Information Refinement Training of Large Language Models for Retrieval-Augmented Generation** [![ACL 2024.08](https://img.shields.io/badge/ACL-2024.08-blue)](https://aclanthology.org/2024.acl-long.9/) [![GitHub repository](https://img.shields.io/github/stars/xsc1234/INFO-RAG.svg?style=social)](https://github.com/xsc1234/INFO-RAG)
- **Improving Language Models by Retrieving from Trillions of Tokens** [![ICML 2022](https://img.shields.io/badge/ICML-2022-blue)](https://proceedings.mlr.press/v162/borgeaud22a.html)
- **RA-DIT: Retrieval-Augmented Dual Instruction Tuning** [![ICLR 2024.05](https://img.shields.io/badge/ICLR-2024.05-blue)](https://proceedings.iclr.cc/paper_files/paper/2024/hash/536d18fbb454f80221465f1a42c6f389-Abstract-Conference.html) [![GitHub repository](https://img.shields.io/github/stars/facebookresearch/RA-DIT.svg?style=social)](https://github.com/facebookresearch/RA-DIT)

**Context filtering**

- **Learning to Filter Context for Retrieval-Augmented Generation** [![arXiv 2023.11](https://img.shields.io/badge/arXiv-2023.11-red)](https://arxiv.org/abs/2311.08377) [![GitHub repository](https://img.shields.io/github/stars/zorazrw/filco.svg?style=social)](https://github.com/zorazrw/filco)
- **SEER: Self-Aligned Evidence Extraction for Retrieval-Augmented Generation** [![EMNLP 2024.11](https://img.shields.io/badge/EMNLP-2024.11-blue)](https://aclanthology.org/2024.emnlp-main.178/)
- **Learning to Extract Rational Evidence via Reinforcement Learning for Retrieval-Augmented Generation** [![ACL Findings 2026.07](https://img.shields.io/badge/ACL%20Findings-2026.07-blue)](https://aclanthology.org/2026.findings-acl.782/)
- **EXIT: Context-Aware Extractive Compression for Enhancing Retrieval-Augmented Generation** [![ACL Findings 2025.07](https://img.shields.io/badge/ACL%20Findings-2025.07-blue)](https://aclanthology.org/2025.findings-acl.253/) [![GitHub repository](https://img.shields.io/github/stars/ThisIsHwang/EXIT.svg?style=social)](https://github.com/ThisIsHwang/EXIT)
- **An Information Bottleneck Perspective for Effective Noise Filtering on Retrieval-Augmented Generation** [![ACL 2024.08](https://img.shields.io/badge/ACL-2024.08-blue)](https://aclanthology.org/2024.acl-long.59/) [![GitHub repository](https://img.shields.io/github/stars/zhukun1020/NoiseFilter_IB.svg?style=social)](https://github.com/zhukun1020/NoiseFilter_IB)

**Context compression**

- **RECOMP: Improving Retrieval-Augmented LMs with Context Compression and Selective Augmentation** [![ICLR 2024.05](https://img.shields.io/badge/ICLR-2024.05-blue)](https://proceedings.iclr.cc/paper_files/paper/2024/hash/bda88ed2892f5e61c9a9bf215c566913-Abstract-Conference.html) [![arXiv 2023.10](https://img.shields.io/badge/arXiv-2023.10-red)](https://arxiv.org/abs/2310.04408) [![GitHub repository](https://img.shields.io/github/stars/carriex/recomp.svg?style=social)](https://github.com/carriex/recomp)
- **LLMLingua: Compressing Prompts for Accelerated Inference of Large Language Models** [![EMNLP 2023.12](https://img.shields.io/badge/EMNLP-2023.12-blue)](https://aclanthology.org/2023.emnlp-main.825/) [![GitHub repository](https://img.shields.io/github/stars/microsoft/LLMLingua.svg?style=social)](https://github.com/microsoft/LLMLingua)
- **LongLLMLingua: Accelerating and Enhancing LLMs in Long Context Scenarios via Prompt Compression** [![ACL 2024.08](https://img.shields.io/badge/ACL-2024.08-blue)](https://aclanthology.org/2024.acl-long.91/) [![GitHub repository](https://img.shields.io/github/stars/microsoft/LLMLingua.svg?style=social)](https://github.com/microsoft/LLMLingua)
- **LLMLingua-2: Data Distillation for Efficient and Faithful Task-Agnostic Prompt Compression** [![ACL Findings 2024.08](https://img.shields.io/badge/ACL%20Findings-2024.08-blue)](https://aclanthology.org/2024.findings-acl.57/) [![GitHub repository](https://img.shields.io/github/stars/microsoft/LLMLingua.svg?style=social)](https://github.com/microsoft/LLMLingua)

**Retrieval granularity**

- **LongRAG: Enhancing Retrieval-Augmented Generation with Long-context LLMs** [![arXiv 2024.06](https://img.shields.io/badge/arXiv-2024.06-red)](https://arxiv.org/abs/2406.15319) [![GitHub repository](https://img.shields.io/github/stars/TIGER-AI-Lab/LongRAG.svg?style=social)](https://github.com/TIGER-AI-Lab/LongRAG)
- **FunnelRAG: A Coarse-to-Fine Progressive Retrieval Paradigm for RAG** [![NAACL Findings 2025.04](https://img.shields.io/badge/NAACL%20Findings-2025.04-blue)](https://aclanthology.org/2025.findings-naacl.165/)
- **RAPTOR: Recursive Abstractive Processing for Tree-Organized Retrieval** [![arXiv 2024.01](https://img.shields.io/badge/arXiv-2024.01-red)](https://arxiv.org/abs/2401.18059) [![GitHub repository](https://img.shields.io/github/stars/parthsarthi03/raptor.svg?style=social)](https://github.com/parthsarthi03/raptor)
- **Dense X Retrieval: What Retrieval Granularity Should We Use?** [![EMNLP 2024.11](https://img.shields.io/badge/EMNLP-2024.11-blue)](https://aclanthology.org/2024.emnlp-main.845/) [![GitHub repository](https://img.shields.io/badge/GitHub-white)](https://github.com/chentong0/factoid-wiki)
- **Mix-of-Granularity: Optimize the Chunking Granularity for Retrieval-Augmented Generation** [![COLING 2025.01](https://img.shields.io/badge/COLING-2025.01-blue)](https://aclanthology.org/2025.coling-main.384/) [![GitHub repository](https://img.shields.io/github/stars/ZGChung/Mix-of-Granularity.svg?style=social)](https://github.com/ZGChung/Mix-of-Granularity)

### Tool

**Iterative retrieval and generation**

- **Measuring and Narrowing the Compositionality Gap in Language Models** [![EMNLP Findings 2023.12](https://img.shields.io/badge/EMNLP%20Findings-2023.12-blue)](https://aclanthology.org/2023.findings-emnlp.378/) [![GitHub repository](https://img.shields.io/github/stars/ofirpress/self-ask.svg?style=social)](https://github.com/ofirpress/self-ask)
- **ReAct: Synergizing Reasoning and Acting in Language Models** [![arXiv 2022.10](https://img.shields.io/badge/arXiv-2022.10-red)](https://arxiv.org/abs/2210.03629) [![GitHub repository](https://img.shields.io/github/stars/ysymyth/ReAct.svg?style=social)](https://github.com/ysymyth/ReAct)
- **Interleaving Retrieval with Chain-of-Thought Reasoning for Knowledge-Intensive Multi-Step Questions** [![ACL 2023.07](https://img.shields.io/badge/ACL-2023.07-blue)](https://aclanthology.org/2023.acl-long.557/) [![GitHub repository](https://img.shields.io/github/stars/StonyBrookNLP/ircot.svg?style=social)](https://github.com/StonyBrookNLP/ircot)
- **Enhancing Retrieval-Augmented Large Language Models with Iterative Retrieval-Generation Synergy** [![EMNLP Findings 2023.12](https://img.shields.io/badge/EMNLP%20Findings-2023.12-blue)](https://aclanthology.org/2023.findings-emnlp.620/)
- **Search-o1: Agentic Search-Enhanced Large Reasoning Models** [![EMNLP 2025.11](https://img.shields.io/badge/EMNLP-2025.11-blue)](https://aclanthology.org/2025.emnlp-main.276/) [![GitHub repository](https://img.shields.io/github/stars/RUC-NLPIR/Search-o1.svg?style=social)](https://github.com/RUC-NLPIR/Search-o1)
- **RAG-Star: Enhancing Deliberative Reasoning with Retrieval Augmented Verification and Refinement** [![NAACL 2025.04](https://img.shields.io/badge/NAACL-2025.04-blue)](https://aclanthology.org/2025.naacl-long.361/)
- **Auto-RAG: Autonomous Retrieval-Augmented Generation for Large Language Models** [![arXiv 2024.11](https://img.shields.io/badge/arXiv-2024.11-red)](https://arxiv.org/abs/2411.19443) [![GitHub repository](https://img.shields.io/github/stars/ictnlp/Auto-RAG.svg?style=social)](https://github.com/ictnlp/Auto-RAG)

**Adaptive retrieval control**

- **Active Retrieval Augmented Generation** [![EMNLP 2023.12](https://img.shields.io/badge/EMNLP-2023.12-blue)](https://aclanthology.org/2023.emnlp-main.495/) [![GitHub repository](https://img.shields.io/github/stars/jzbjyb/FLARE.svg?style=social)](https://github.com/jzbjyb/FLARE)
- **Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection** [![arXiv 2023.10](https://img.shields.io/badge/arXiv-2023.10-red)](https://arxiv.org/abs/2310.11511) [![GitHub repository](https://img.shields.io/github/stars/AkariAsai/self-rag.svg?style=social)](https://github.com/AkariAsai/self-rag)
- **Adaptive-RAG: Learning to Adapt Retrieval-Augmented Large Language Models through Question Complexity** [![NAACL 2024.06](https://img.shields.io/badge/NAACL-2024.06-blue)](https://aclanthology.org/2024.naacl-long.389/) [![GitHub repository](https://img.shields.io/github/stars/starsuzi/Adaptive-RAG.svg?style=social)](https://github.com/starsuzi/Adaptive-RAG)
- **Corrective Retrieval Augmented Generation** [![arXiv 2024.01](https://img.shields.io/badge/arXiv-2024.01-red)](https://arxiv.org/abs/2401.15884v3) [![GitHub repository](https://img.shields.io/github/stars/HuskyInSalt/CRAG.svg?style=social)](https://github.com/HuskyInSalt/CRAG)
- **DRAGIN: Dynamic Retrieval Augmented Generation based on the Real-time Information Needs of Large Language Models** [![ACL 2024.08](https://img.shields.io/badge/ACL-2024.08-blue)](https://aclanthology.org/2024.acl-long.702/) [![GitHub repository](https://img.shields.io/github/stars/oneal2000/DRAGIN.svg?style=social)](https://github.com/oneal2000/DRAGIN)

**Search policy learning**

- **Search-R1: Training LLMs to Reason and Leverage Search Engines with Reinforcement Learning** [![arXiv 2025.03](https://img.shields.io/badge/arXiv-2025.03-red)](https://arxiv.org/abs/2503.09516) [![GitHub repository](https://img.shields.io/github/stars/PeterGriffinJin/Search-R1.svg?style=social)](https://github.com/PeterGriffinJin/Search-R1)
- **Chain-of-Retrieval Augmented Generation** [![NeurIPS 2025](https://img.shields.io/badge/NeurIPS-2025-blue)](https://proceedings.neurips.cc/paper_files/paper/2025/hash/566aad4fac1acf17fd1ae8c3aef75326-Abstract-Conference.html) [![GitHub code](https://img.shields.io/badge/GitHub-white)](https://github.com/microsoft/LMOps/tree/main/corag)
- **Supervising the search process produces reliable and generalizable information-seeking agents** [![Nature Communications 2026.10](https://img.shields.io/badge/Nat%20Commun-2026.10-blue)](https://doi.org/10.1038/s41467-026-78807-z) [![arXiv v3 2026.05](https://img.shields.io/badge/arXiv%20v3-2026.05-red)](https://arxiv.org/abs/2502.13957v3) [![GitHub repository](https://img.shields.io/github/stars/RAG-Gym/RAG-Gym.svg?style=social)](https://github.com/RAG-Gym/RAG-Gym)
- **R1-Searcher: Incentivizing the Search Capability in LLMs via Reinforcement Learning** [![arXiv 2025.03](https://img.shields.io/badge/arXiv-2025.03-red)](https://arxiv.org/abs/2503.05592) [![GitHub repository](https://img.shields.io/github/stars/RUCAIBox/R1-Searcher.svg?style=social)](https://github.com/RUCAIBox/R1-Searcher)

**Web research**

- **WebGPT: Browser-assisted question-answering with human feedback** [![arXiv 2021.12](https://img.shields.io/badge/arXiv-2021.12-red)](https://arxiv.org/abs/2112.09332v1)
- **Assisting in Writing Wikipedia-like Articles From Scratch with Large Language Models** [![NAACL 2024.06](https://img.shields.io/badge/NAACL-2024.06-blue)](https://aclanthology.org/2024.naacl-long.347/) [![GitHub repository](https://img.shields.io/github/stars/stanford-oval/storm.svg?style=social)](https://github.com/stanford-oval/storm)
- **DeepResearcher: Scaling Deep Research via Reinforcement Learning in Real-world Environments** [![EMNLP 2025.11](https://img.shields.io/badge/EMNLP-2025.11-blue)](https://aclanthology.org/2025.emnlp-main.22/) [![GitHub repository](https://img.shields.io/github/stars/GAIR-NLP/DeepResearcher.svg?style=social)](https://github.com/GAIR-NLP/DeepResearcher)
- **WebThinker: Empowering Large Reasoning Models with Deep Research Capability** [![NeurIPS 2025](https://img.shields.io/badge/NeurIPS-2025-blue)](https://proceedings.neurips.cc/paper_files/paper/2025/hash/ae03bdef276132fae089692445725635-Abstract-Conference.html) [![GitHub repository](https://img.shields.io/github/stars/RUC-NLPIR/WebThinker.svg?style=social)](https://github.com/RUC-NLPIR/WebThinker)

**Retrieval-guided revision**

- **RARR: Researching and Revising What Language Models Say, Using Language Models** [![ACL 2023.07](https://img.shields.io/badge/ACL-2023.07-blue)](https://aclanthology.org/2023.acl-long.910/) [![GitHub repository](https://img.shields.io/github/stars/anthonywchen/RARR.svg?style=social)](https://github.com/anthonywchen/RARR)
- **Verify-and-Edit: A Knowledge-Enhanced Chain-of-Thought Framework** [![ACL 2023.07](https://img.shields.io/badge/ACL-2023.07-blue)](https://aclanthology.org/2023.acl-long.320/) [![GitHub repository](https://img.shields.io/github/stars/RuochenZhao/Verify-and-Edit.svg?style=social)](https://github.com/RuochenZhao/Verify-and-Edit)
- **CRITIC: Large Language Models Can Self-Correct with Tool-Interactive Critiquing** [![ICLR 2024.05](https://img.shields.io/badge/ICLR-2024.05-blue)](https://proceedings.iclr.cc/paper_files/paper/2024/hash/fef126561bbf9d4467dbb8d27334b8fe-Abstract-Conference.html) [![GitHub code](https://img.shields.io/badge/GitHub-white)](https://github.com/microsoft/ProphetNet/tree/master/CRITIC)
- **Chain-of-Knowledge: Grounding Large Language Models via Dynamic Knowledge Adapting over Heterogeneous Sources** [![ICLR 2024.05](https://img.shields.io/badge/ICLR-2024.05-blue)](https://proceedings.iclr.cc/paper_files/paper/2024/hash/285ba60a67a66d2efeeb7cb25c5067fe-Abstract-Conference.html) [![GitHub repository](https://img.shields.io/github/stars/DAMO-NLP-SG/chain-of-knowledge.svg?style=social)](https://github.com/DAMO-NLP-SG/chain-of-knowledge)
- **Improving Language Models via Plug-and-Play Retrieval Feedback** [![arXiv 2023.05](https://img.shields.io/badge/arXiv-2023.05-red)](https://arxiv.org/abs/2305.14002)

### TTC

**Direct corpus interaction**

- **Beyond Semantic Similarity: Rethinking Retrieval for Agentic Search via Direct Corpus Interaction** [![arXiv 2026.05](https://img.shields.io/badge/arXiv-2026.05-red)](https://arxiv.org/abs/2605.05242) [![GitHub repository](https://img.shields.io/github/stars/DCI-Agent/DCI-Agent-Lite.svg?style=social)](https://github.com/DCI-Agent/DCI-Agent-Lite)
- **GrepSeek: Training Search Agents for Direct Corpus Interaction** [![arXiv 2026.05](https://img.shields.io/badge/arXiv-2026.05-red)](https://arxiv.org/abs/2605.29307) [![GitHub repository](https://img.shields.io/github/stars/alirezasalemi7/grepseek.svg?style=social)](https://github.com/alirezasalemi7/grepseek)
- **Is Grep All You Need? How Agent Harnesses Reshape Agentic Search** [![arXiv 2026.05](https://img.shields.io/badge/arXiv-2026.05-red)](https://arxiv.org/abs/2605.15184v1)
- **Filesystem-Based Memory for LLM Agents: Organization, Evolution, and Sustainability** [![arXiv 2026.07](https://img.shields.io/badge/arXiv-2026.07-red)](https://arxiv.org/abs/2607.26637v1)

**Programmatic context processing**

- **Recursive Language Models** [![arXiv 2025.12](https://img.shields.io/badge/arXiv-2025.12-red)](https://arxiv.org/abs/2512.24601v3) [![GitHub repository](https://img.shields.io/github/stars/alexzhang13/rlm.svg?style=social)](https://github.com/alexzhang13/rlm)
- **Coding Agents are Effective Long-Context Processors** [![arXiv 2026.03](https://img.shields.io/badge/arXiv-2026.03-red)](https://arxiv.org/abs/2603.20432v1) [![GitHub repository](https://img.shields.io/github/stars/weilicao/Coding_Agents_are_Effective_Long_Context_Processors.svg?style=social)](https://github.com/weilicao/Coding_Agents_are_Effective_Long_Context_Processors)
- **Programmatic Search Agents: Extending Agentic Search Beyond Query Reformulation** [![arXiv 2026.10](https://img.shields.io/badge/arXiv-2026.10-red)](https://arxiv.org/abs/2610.06689v1)
- **Freehand: The Bitter Lesson Comes to Agent Harnesses** [![arXiv 2026.12](https://img.shields.io/badge/arXiv-2026.12-red)](https://arxiv.org/abs/2612.02442) [![GitHub repository](https://img.shields.io/github/stars/microsoft/FreeHand.svg?style=social)](https://github.com/microsoft/FreeHand)

**Retrieval-guided interaction**

- **Dr-DCI: Scaling Direct Corpus Interaction via Dynamic Workspace Expansion** [![arXiv 2026.06](https://img.shields.io/badge/arXiv-2026.06-red)](https://arxiv.org/abs/2606.14885) [![GitHub repository](https://img.shields.io/github/stars/EigenTom/DR-DCI.svg?style=social)](https://github.com/EigenTom/DR-DCI)
- **Towards Retrieving Interaction Spaces for Agentic Search** [![arXiv 2026.06](https://img.shields.io/badge/arXiv-2026.06-red)](https://arxiv.org/abs/2606.06880) [![GitHub repository](https://img.shields.io/github/stars/texttron/RISE.svg?style=social)](https://github.com/texttron/RISE)
- **A New Role for Relevance: Guiding Corpus Interaction in Agentic Search** [![arXiv 2026.07](https://img.shields.io/badge/arXiv-2026.07-red)](https://arxiv.org/abs/2607.24223) [![GitHub repository](https://img.shields.io/github/stars/LeqsNaN/RARG.svg?style=social)](https://github.com/LeqsNaN/RARG)
- **DR Tulu 2: Scaling Simulated Environments for Deep Research Agents** [![arXiv 2026.12](https://img.shields.io/badge/arXiv-2026.12-red)](https://arxiv.org/abs/2612.02821) [![GitHub repository](https://img.shields.io/github/stars/allenai/dr-tulu2.svg?style=social)](https://github.com/allenai/dr-tulu2)


**Structured corpus navigation**

- **AtlasNav: Mitigating Evidence Blindness with Persistent Corpus Navigation** [![arXiv 2026.08](https://img.shields.io/badge/arXiv-2026.08-red)](https://arxiv.org/abs/2608.24764v2) [![GitHub repository](https://img.shields.io/github/stars/fresnellll/AtlasNav.svg?style=social)](https://github.com/fresnellll/AtlasNav)
- **Corpus2Skill: Distilling Enterprise Knowledge into Navigable Agent Skills for QA and RAG** [![arXiv 2026.04](https://img.shields.io/badge/arXiv-2026.04-red)](https://arxiv.org/abs/2604.14572v4) [![GitHub repository](https://img.shields.io/github/stars/dukesun99/Corpus2Skill.svg?style=social)](https://github.com/dukesun99/Corpus2Skill)
- **Knowledge-as-Skill: A Structural Design for Autonomous Knowledge-Base Use by LLM Agents** [![arXiv 2026.09](https://img.shields.io/badge/arXiv-2026.09-red)](https://arxiv.org/abs/2609.25991v1) [![GitHub repository](https://img.shields.io/github/stars/wjx-git/knowledge-as-skill.svg?style=social)](https://github.com/wjx-git/knowledge-as-skill)
- **ByteRover: Agent-Native Memory Through LLM-Curated Hierarchical Context** [![arXiv 2026.04](https://img.shields.io/badge/arXiv-2026.04-red)](https://arxiv.org/abs/2604.01599v1) [![GitHub repository](https://img.shields.io/github/stars/campfirein/byterover-cli.svg?style=social)](https://github.com/campfirein/byterover-cli)

**Interactive code search**

- **CodeGrep: An RL-Trained Retrieval Agent for LLM Coding Agents** [![REALM 2026.10](https://img.shields.io/badge/REALM-2026.10-blue)](https://aclanthology.org/2026.realm-1.80/)
- **FuseSearch: Learning Adaptive Parallel Execution for Efficient Code Localization** [![ACL Findings 2026.07](https://img.shields.io/badge/ACL%20Findings-2026.07-blue)](https://aclanthology.org/2026.findings-acl.143/) [![GitHub repository](https://img.shields.io/github/stars/sxthunder/FuseSearch.svg?style=social)](https://github.com/sxthunder/FuseSearch)
- **Empowering RepoQA-Agent based on Reinforcement Learning Driven by Monte-carlo Tree Search** [![arXiv 2025.10](https://img.shields.io/badge/arXiv-2025.10-red)](https://arxiv.org/abs/2510.26287v1) [![GitHub code](https://img.shields.io/badge/GitHub-white)](https://github.com/LingmaTongyi/RepoSearch-R1/tree/194090b932dfddac6a1b59607cacb1a7bd2b303f)
- **DeepRepoQA: Code Repository Question Answering with Deep Agent Exploration** [![arXiv 2026.08](https://img.shields.io/badge/arXiv-2026.08-red)](https://arxiv.org/abs/2608.24221v1) [![GitHub repository](https://img.shields.io/github/stars/peng-weihan/DeepRepoQA.svg?style=social)](https://github.com/peng-weihan/DeepRepoQA)
- **Deep Agentic Search for Repository-Level Code Question Answering: An Empirical Study** [![arXiv 2026.08](https://img.shields.io/badge/arXiv-2026.08-red)](https://arxiv.org/abs/2608.01507v1) [![GitHub repository](https://img.shields.io/github/stars/borailci/deep-agent-backend.svg?style=social)](https://github.com/borailci/deep-agent-backend)
- **LocAgent: Graph-Guided LLM Agents for Code Localization** [![ACL 2025.07](https://img.shields.io/badge/ACL-2025.07-blue)](https://aclanthology.org/2025.acl-long.426/) [![GitHub repository](https://img.shields.io/github/stars/gersteinlab/LocAgent.svg?style=social)](https://github.com/gersteinlab/LocAgent)
- **Agentic-Grep: Grep-Centric Context Management with Feedback-Trained Reranking for Software Issue Localization** [![arXiv 2026.12](https://img.shields.io/badge/arXiv-2026.12-red)](https://arxiv.org/abs/2612.13150)

<a name="ttc-methods"></a>

## 🛠️ TTC Methods

The workflow separates what is prepared before a task from what the model does at test time. The harness runs the model's operations, returns observations, and manages state between steps.

[![TTC workflow showing the prepared corpus, access operations, agent harness, optimization, and budget controls](assets/ttc-workflow.png)](assets/ttc-workflow.png)

_The TTC workflow connects corpus preparation and access to the agent harness, with separate choices for optimization and budget control._

### Comparison Dimensions

- **Corpus preparation** — How the material is organized before the task, for example as raw files, a search index, or a hierarchy.
- **Corpus access** — What the model can reach and which operations it can run, such as search, file reads, or code execution.
- **Agent harness** — How actions are executed, observations are returned, and intermediate results are kept for later steps.
- **Optimization** — How the model's behavior is guided, for example by prompting, supervised fine-tuning (SFT), or reinforcement learning (RL).
- **Budget control** — What limits or stops the run, such as turn or time caps and triggers that ask the model to finalize.

### TTC Method Index

The families follow the survey's *Comparison of Retrieval as TTC*. Each reported budget applies to a specific experiment or code configuration. A turn can include several tool calls, recursion depth is not a call count, and a finalization trigger is not necessarily a hard cap. **NR** means no numerical limit was reported for the specified setting.

[Direct corpus interaction](#direct-corpus-interaction) · [Programmatic context processing](#programmatic-context-processing) · [Retrieval-guided interaction](#retrieval-guided-interaction) · [Structured corpus navigation](#structured-corpus-navigation) · [Interactive code search](#interactive-code-search)

<!-- For each method, keep the five field names and their order fixed. Cite a specific experiment or code configuration for numeric budget values. -->

#### Direct corpus interaction

The model searches and reads corpus files, choosing which results to inspect and what to do next.

| Method                                                       | Corpus preparation                           | Corpus access                                                | Agent harness                                                | Optimization | Budget control                                               |
| ------------------------------------------------------------ | -------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------ | ------------------------------------------------------------ |
| **DCI**<br>[Paper](https://arxiv.org/abs/2605.05242) · [Code](https://github.com/DCI-Agent/DCI-Agent-Lite) | Raw files                                    | Shell and file reads                                         | Terminal loop with result truncation and history compaction in Lite | Prompting    | ≤300 turns per task for both DCI-Agent-Lite and DCI-Agent-ClaudeCode in the reported evaluations. |
| **GrepSeek**<br>[Paper](https://arxiv.org/abs/2605.29307) · [Code](https://github.com/alirezasalemi7/grepseek) | Raw files, optional search index             | Shell                                                        | Agent iterates through shell observations                    | SFT + RL     | ≤6 turns per task in the FlashRAG evaluation and ≤16 in the BrowseComp-Plus evaluation. |
| **Is Grep All You Need?**<br>[Paper](https://arxiv.org/abs/2605.15184v1) | Turn or event files and a vector index       | Grep or vector search, CLI wrappers, file reads              | Inline or file-based delivery of tool results. Chronos starts with 15 vector search results in both retrieval modes. | Prompting    | On the 116-question LongMemEval-S subset, Chronos stops when the model gives a final answer. Turn cap NR. |
| **Filesystem-Based Memory**<br>[Paper](https://arxiv.org/abs/2607.26637v1) | Markdown memory, skill files or episode logs | File reads, regex and TOC navigation, with BM25 or shell variants | File-backed memory for iterative access                      | Prompting    | Long-memory QA search caps are 40 rounds for curated or reorganized stores and 20 for other variants. The ALFWorld execution agent is capped at 50 environment steps per episode. |

#### Programmatic context processing

The model runs code to inspect long inputs, combine operations, or reuse intermediate results.

| Method                                                       | Corpus preparation               | Corpus access                                             | Agent harness                                                | Optimization                           | Budget control                                               |
| ------------------------------------------------------------ | -------------------------------- | --------------------------------------------------------- | ------------------------------------------------------------ | -------------------------------------- | ------------------------------------------------------------ |
| **RLM**<br>[Paper](https://arxiv.org/abs/2512.24601v3) · [Code](https://github.com/alexzhang13/rlm) | Long input stored as a variable  | Code execution                                            | Persistent REPL with intermediate variables and optional model subcalls | Prompting, with a Qwen3-8B SFT variant | Maximum recursion depths of 0, 1, 2, and 3 are tested in the reported long-context experiments, including CodeQA and BrowseComp-Plus. Depth does not bound total model calls. |
| **Coding agents for long context**<br>[Paper](https://arxiv.org/abs/2603.20432v1) · [Code](https://github.com/weilicao/Coding_Agents_are_Effective_Long_Context_Processors) | Raw files, optional search index | Shell, code execution, navigation, optional retriever CLI | Codex or Claude Code harness                                 | Prompting                              | Turn and call caps NR for the Codex and Claude Code long-context settings in the survey comparison. |
| **PSA**<br>[Paper](https://arxiv.org/abs/2610.06689v1)       | Search index                     | Restricted Python cells with search primitives            | Persistent candidate sets across cells, with dependent operations within a cell | Prompting                              | The InfoSeek-Eval and BrowseComp-Plus experiments cap each task at 50 policy decisions, with a separate tools-disabled finalization call if needed. Per call, retrieve returns ≤20 documents, rerank keeps ≤10, and extract returns ≤1 passage per document from up to 10 inputs. |
| **Freehand**<br>[Paper](https://arxiv.org/abs/2612.02442v1) · [Code](https://github.com/microsoft/FreeHand) | No corpus-specific preparation described | Bash access to task files and the session transcript | Minimal agent loop with an editable JSON transcript | Prompting | Model-set command timeouts; benchmark-level time limits; per-turn reporting of context size, cumulative token use and cost, and elapsed time. |

#### Retrieval-guided interaction

A retriever helps identify material that the model can then explore or process in greater detail.

| Method                                                       | Corpus preparation            | Corpus access                             | Agent harness                                                | Optimization | Budget control                                               |
| ------------------------------------------------------------ | ----------------------------- | ----------------------------------------- | ------------------------------------------------------------ | ------------ | ------------------------------------------------------------ |
| **DR-DCI**<br>[Paper](https://arxiv.org/abs/2606.14885) · [Code](https://github.com/EigenTom/DR-DCI) | Search index                  | Pull, shell, file reads                   | Retrieved documents persist in an expandable local workspace | Prompting    | The reported ablations cap each run at 300 turns. The Dynamic Pull experiments on BrowseComp-Plus and Wiki-18 use a budget of 300–600 documents per pull. |
| **RISE**<br>[Paper](https://arxiv.org/abs/2606.06880) · [Code](https://github.com/texttron/RISE) | Search and navigation indexes | Shell, file reads, search API, navigation | Each subquery adds retrieved documents to the same workspace for the current question | Prompting    | The BrowseComp-Plus experiments cap each query at 100 model calls and 1 hour. The retrieval default is top-k of 1,000 per subquery. |
| **RARG / RARG+ / RARG++**<br>[Paper](https://arxiv.org/abs/2607.24223) · [Code](https://github.com/LeqsNaN/RARG) | Search index                  | Shell, file reads, search API             | Relevance signals steer exploration within a document scope  | Prompting    | The survey reports ≤100 turns per task and up to 10,000 document paths per scope. The reported experiments cap returned `rg` matches per search at 30 on BrowseComp-Plus and 60 on BRIGHT. |
| **DR Tulu 2**<br>[Paper](https://arxiv.org/abs/2612.02821) · [Code](https://github.com/allenai/dr-tulu2) | Search index | Top-10 search snippets and terminal commands over document text | Iterative search and terminal loop | RL | Up to 150 tool calls per question on BrowseComp-Plus. |

#### Structured corpus navigation

A prepared hierarchy, atlas, or file structure guides the model toward relevant evidence and source material.

| Method                                                       | Corpus preparation                        | Corpus access                                    | Agent harness                                                | Optimization                             | Budget control                                               |
| ------------------------------------------------------------ | ----------------------------------------- | ------------------------------------------------ | ------------------------------------------------------------ | ---------------------------------------- | ------------------------------------------------------------ |
| **AtlasNav**<br>[Paper](https://arxiv.org/abs/2608.24764v2) · [Code](https://github.com/fresnellll/AtlasNav) | Multi-view Atlas and search index         | Shell, file reads, search API, navigation        | Region-based exploration with cross-region links and source access | Prompting and supervised router training | In the reported evaluation, a backbone-specific inference-cost trigger prompts finalization. It is not a hard spending cap. |
| **Corpus2Skill**<br>[Paper](https://arxiv.org/abs/2604.14572v4) · [Code](https://github.com/dukesun99/Corpus2Skill) | Hierarchical skill files and entity index | Shell-based skill navigation and document lookup | Agent follows a topic hierarchy and inspects sources         | Prompting                                | The reported serving cap is 20 rounds per query. The WixQA exploration ablation tests caps of 5, 10, and 20 rounds. |
| **Knowledge-as-Skill**<br>[Paper](https://arxiv.org/abs/2609.25991v1) · [Code](https://github.com/wjx-git/knowledge-as-skill) | Hierarchical skills                       | File reads and navigation                        | Agent traverses skill files                                  | Prompting                                | The WixQA agent trajectory is capped at 15 turns per task.   |
| **ByteRover**<br>[Paper](https://arxiv.org/abs/2604.01599v1) · [Code](https://github.com/campfirein/byterover-cli) | Structured files                          | File reads, code execution, navigation           | Agent works over a hierarchy of memory files                 | Prompting                                | The LongMemEval-S Tier 4 setup allows up to 50 iterations per query and 2,048 output tokens per generation. |

#### Interactive code search

The model searches and navigates a code repository, inspecting source files or their relationships as the task requires.

| Method                                                       | Corpus preparation            | Corpus access                      | Agent harness                                                | Optimization                                       | Budget control                                               |
| ------------------------------------------------------------ | ----------------------------- | ---------------------------------- | ------------------------------------------------------------ | -------------------------------------------------- | ------------------------------------------------------------ |
| **CodeGrep**<br>[Paper](https://aclanthology.org/2026.realm-1.80/) | Repository worktrees          | File reads and search API          | Retrieval agent selects files for a separate frozen coding agent | RL for retrieval                                   | In the reported retrieval-agent setup, up to 3 tool-use turns plus 1 answer turn are allowed. At most 8 calls can run in parallel per tool-use turn, for up to 24 calls in total. |
| **FuseSearch**<br>[Paper](https://aclanthology.org/2026.findings-acl.143/) · [Code](https://github.com/sxthunder/FuseSearch) | Repository worktrees          | File reads and search API          | Agent groups independent search operations for parallel execution | Prompting, with SFT + RL for trained Qwen variants | The [released runner](https://github.com/sxthunder/FuseSearch/blob/190eea14749b5260cd7b0a535fa77ddf95b7f9ee/run.py#L25) defaults to 10 tool-enabled rounds, followed by a tools-disabled answer call if needed. Glob results are capped at 100 paths per call and file reads at 1,000 lines per call. |
| **RepoSearch-R1**<br>[Paper](https://arxiv.org/abs/2510.26287v1) · [Code](https://github.com/LingmaTongyi/RepoSearch-R1/tree/194090b932dfddac6a1b59607cacb1a7bd2b303f) | Repository files              | File reads, search API, navigation | Sequential tool-use loop                                     | RL                                                 | CoReQA allows one tool call per round. The [released rollout configuration](https://github.com/LingmaTongyi/RepoSearch-R1/blob/194090b932dfddac6a1b59607cacb1a7bd2b303f/examples/repoqa/config/repoqa_multiturn_grpo.yaml#L23-L29) sets a maximum of 10 assistant turns. |
| **DeepRepoQA**<br>[Paper](https://arxiv.org/abs/2608.24221v1) · [Code](https://github.com/peng-weihan/DeepRepoQA) | Search and structural indexes | File reads and search API          | Monte Carlo tree search tracks values and visits across exploration steps | Prompting                                          | The main SWE-QA and SWE-QA Java results use at most 15 MCTS iterations per task and 3 expanded children per node. |
| **Deep Agentic Search**<br>[Paper](https://arxiv.org/abs/2608.01507v1) · [Code](https://github.com/borailci/deep-agent-backend) | Repository files              | File reads, search API, navigation | Planner delegates repository exploration to an isolated subagent | Prompting                                          | The SWE-QA evaluation caps runs at 900 seconds per question and 80 graph steps. Runs that hit either bound count as failures. |
| **LocAgent**<br>[Paper](https://aclanthology.org/2025.acl-long.426/) · [Code](https://github.com/gersteinlab/LocAgent) | Search and structural indexes | File reads, search API, navigation | Graph-guided exploration and source inspection               | Prompting, with SFT for Qwen variants              | The released runner defaults specify 2 trajectories per query and a 900-second timeout per attempt. The runner prompts for finalization at iteration 20. |
| **Agentic-Grep**<br>[Paper](https://arxiv.org/abs/2612.13150) | Repository worktrees | Grep search API, with file reads on SWE-bench Verified | Trajectory-aware reranking of grep matches with optional expansion and cross-turn deduplication | Prompting and supervised reranker training | Each grep call reranks up to 200 matches and returns the top 8 by default or 16 on request. The agent is limited to 20 steps on LocBench and 50 turns on SWE-bench Verified. |

<a name="benchmarks"></a>
<a name="evaluation-protocols"></a>
<a name="benchmark-index"></a>

## 🎯 Benchmark Index

[Output](#output-benchmarks) · [Context](#context-benchmarks) · [Tool](#tool-benchmarks) · [TTC](#ttc-benchmarks)

Each table groups benchmarks by retrieval role. Benchmark names link to the paper or original release. For benchmarks with multiple protocols, **Task / setting** summarizes the setups and links to their sources.

**Eval. cases** counts queries or tasks, and **Data sets** counts the named subsets or shows 1 for a single set. Counts and core metrics refer to the selected setting. Paired counts follow the order of MTEB / MMTEB, NQ / NQ-Open, and TriviaQA Wiki / Open. **Other roles** lists additional roles identified in the survey. EM means exact match.

<!-- Keep one index row per entry in the survey's benchmark overview. Link the study in Task / setting when an adaptation changes model access or scoring. -->

### Output benchmarks

| Benchmark                                                    | Task / setting                                        | Corpus scope                           |      Eval. cases | Data sets | Core metrics                      | Other roles        | Links                                                        |
| ------------------------------------------------------------ | ----------------------------------------------------- | -------------------------------------- | ---------------: | --------: | --------------------------------- | ------------------ | ------------------------------------------------------------ |
| **[MS MARCO/TREC DL](https://arxiv.org/abs/2003.07820v2)**   | TREC DL 2019 passage ranking (judged queries)         | MS MARCO passages                      |               43 |         1 | nDCG@10                           | Context, Tool      | [Track data](https://trec.nist.gov/data/deep2019.html)       |
| **[BEIR][bm-beir]**                                          | Zero-shot document ranking across domains             | English text across domains            |           47,282 |        18 | nDCG@10                           | Tool, TTC          | [Data / Code][bm-beir-release]                               |
| **[MTEB](https://aclanthology.org/2023.eacl-main.148/) / [MMTEB](https://proceedings.iclr.cc/paper_files/paper/2025/hash/fc0e3f908a2116ba529ad0a1530a3675-Abstract-Conference.html)** | Text-embedding retrieval                              | English / multilingual text            | 53,359 / 564,180 |   15 / 18 | nDCG@10                           | —                  | [Code](https://github.com/embeddings-benchmark/mteb)         |
| **[MIRACL](https://aclanthology.org/2023.tacl-1.63/)**       | Multilingual passage retrieval (Test-B)               | Wikipedia                              |           17,362 |         1 | nDCG@10                           | Context            | [Data](https://huggingface.co/datasets/miracl/miracl)        |
| **[BRIGHT][bm-bright]**                                      | Reasoning-intensive document ranking                  | Texts across subject areas             |            1,384 |        12 | nDCG@10                           | Context, Tool, TTC | [Data][bm-bright-release]                                    |
| **[FollowIR](https://aclanthology.org/2025.naacl-long.597/)** | Instruction-following retrieval                       | TREC news collections                  |              104 |         3 | p-MRR                             | —                  | [Data / Code](https://github.com/orionw/FollowIR)            |
| **[LMEB](https://arxiv.org/abs/2603.12572v6)**               | Long-horizon memory retrieval                         | Memory records                         |          159,011 |        22 | nDCG@10                           | TTC                | [Data / Code](https://github.com/KaLM-Embedding/LMEB)        |
| **[TREC CAsT](https://trec.nist.gov/pubs/trec31/papers/Overview_cast.pdf)** | TREC CAsT 2022 passage ranking (judged user turns)    | Web pages, Wikipedia, and news         |              163 |         1 | nDCG@3                            | Context            | [Track data](https://trec.nist.gov/data/cast2022.html)       |
| **[LongEmbed](https://aclanthology.org/2024.emnlp-main.47/)** | Long-document retrieval                               | Long documents                         |           13,412 |         6 | Accuracy@1, nDCG@10               | —                  | [Data / Code](https://github.com/dwzhu-pku/LongEmbed)        |
| **[AIR-Bench 24.05](https://aclanthology.org/2025.acl-long.982/)** | Multilingual QA and long-document retrieval           | Multilingual text collections          |           76,185 |        64 | nDCG@10, Recall@10                | —                  | [Data / Code](https://github.com/AIR-Bench/AIR-Bench)        |
| **[CodeSearchNet](https://arxiv.org/abs/1909.09436v3)**      | Semantic code search                                  | Open-source functions                  |               99 |         1 | nDCG                              | Context            | [Data / Code](https://github.com/github/CodeSearchNet)       |
| **[CoIR](https://aclanthology.org/2025.acl-long.1072/)**     | Text and code retrieval                               | Text and code                          |          162,216 |        10 | nDCG@10                           | —                  | [Data / Code](https://github.com/CoIR-team/coir)             |
| **[RepoQA (SNF)](https://arxiv.org/abs/2406.06025)**         | Function retrieval from natural-language descriptions | Code repositories                      |              500 |         1 | Accuracy                          | TTC                | [Data / Code](https://github.com/evalplus/repoqa)            |
| **[Q2D-Web](https://arxiv.org/abs/2609.08887v2)**            | First-stage retrieval for agent queries               | Multilingual web pages                 |           69,721 |         1 | Recall@1000                       | —                  | [Results](https://huggingface.co/spaces/perplexity-ai/q2d-web-leaderboard) |
| **[STaRK](https://proceedings.neurips.cc/paper_files/paper/2024/hash/e607b1419e9ae7cd5cb5b5bb60c2ad5c-Abstract-Datasets_and_Benchmarks_Track.html)** | Joint text and relation retrieval                     | Textual and relational knowledge bases |            7,108 |         3 | Hit@1, Recall@20                  | Tool, TTC          | [Data / Code](https://github.com/snap-stanford/stark)        |
| **[FreshStack](https://proceedings.neurips.cc/paper_files/paper/2025/hash/e6b5bcc872666d37c469e5c5ba723669-Abstract-Datasets_and_Benchmarks_Track.html)** | Document retrieval with nugget-level judgments        | Technical docs and code                |              672 |         5 | α-nDCG@10, Coverage@20, Recall@50 | Context, Tool      | [Data / Code](https://github.com/fresh-stack/freshstack)     |
| **[TREC RAG 2025](https://trec.nist.gov/pubs/trec34/papers/Overview_rag.pdf)** | Multi-aspect narrative retrieval                      | Web-document segments                  |               22 |         1 | nDCG@30                           | Context, Tool      | [Track data](https://trec.nist.gov/data/rag.html)            |
| **[C-MTEB](https://arxiv.org/abs/2309.07597)**               | Chinese text-embedding retrieval                      | Chinese text collections               |           39,740 |         8 | nDCG@10                           | —                  | [Project](https://github.com/FlagOpen/FlagEmbedding)         |


### Context benchmarks

| Benchmark                                                    | Task / setting                                               | Corpus scope                     |    Eval. cases |                        Data sets | Core metrics                                      | Other roles       | Links                                                        |
| ------------------------------------------------------------ | ------------------------------------------------------------ | -------------------------------- | -------------: | -------------------------------: | ------------------------------------------------- | ----------------- | ------------------------------------------------------------ |
| **[NQ](https://aclanthology.org/Q19-1026/) / [NQ-Open](https://aclanthology.org/P19-1612/)** | Reading comprehension / open-domain QA                       | Wikipedia                        |  7,842 / 3,610 |                            1 / 1 | F1, EM                                            | Output, Tool, TTC | [NQ data](https://github.com/google-research-datasets/natural-questions) |
| **[TriviaQA](https://aclanthology.org/P17-1147/)**           | Reading comprehension / open-domain QA                       | Wikipedia                        | 7,701 / 11,313 |                            1 / 1 | EM, F1                                            | Output, Tool, TTC | [Data](https://nlp.cs.washington.edu/triviaqa/)              |
| **[KILT](https://aclanthology.org/2021.naacl-main.200/)**    | Knowledge-intensive tasks with provenance                    | Wikipedia (2019)                 |         50,591 |                               11 | Task-specific KILT scores                         | Output, Tool      | [Data / Code](https://github.com/facebookresearch/KILT)      |
| **[CRAG](https://proceedings.neurips.cc/paper_files/paper/2024/hash/1435d2d0fca85a84d83ddcb754f58c29-Abstract-Datasets_and_Benchmarks_Track.html)** | QA on static and dynamic facts (public test set)             | Web pages and a knowledge graph  |          1,335 |                                1 | Truthfulness score                                | Tool              | [Data / Code](https://github.com/facebookresearch/CRAG)      |
| **[HotpotQA][bm-hotpot]**                                    | Multi-hop QA<br>[Original][bm-hotpot] scores answers and supporting facts. The reader receives supplied paragraphs in the distractor setting and retrieved paragraphs in the full-wiki baseline.<br>[ReAct][bm-react] uses Wikipedia search and lookup (Tool) and reports answer EM. | Wikipedia                        |          7,405 |                                1 | EM, F1                                            | Output, Tool, TTC | [Data][bm-hotpot-release] · [ReAct code][bm-react-code]      |
| **[2WikiMultiHopQA](https://aclanthology.org/2020.coling-main.580/)** | Multi-hop QA                                                 | Wikipedia                        |         12,576 |                                1 | EM, F1                                            | Output, Tool, TTC | [Data / Code](https://github.com/Alab-NII/2wikimultihop)     |
| **[MuSiQue-Ans](https://aclanthology.org/2022.tacl-1.31/)**  | Compositional multihop QA                                    | Wikipedia                        |          2,459 |                                1 | Answer F1, support F1                             | Output, Tool, TTC | [Data / Code](https://github.com/StonyBrookNLP/musique)      |
| **[ALCE][bm-alce]**                                          | Answers with citations from retrieved passages. The original study also assesses fluency. | Wikipedia and web documents      |          2,948 |                                3 | Answer correctness, citation precision and recall | Output, Tool      | [Data / Code][bm-alce-release]                               |
| **[SWE-QA](https://aclanthology.org/2026.findings-acl.402/)** | Repository-level code QA                                     | Code repositories                |            720 |                                1 | LLM-judged score (0–100)                          | TTC               | [Data / Code](https://github.com/peng-weihan/SWE-QA-Bench)   |
| **[RGB](https://arxiv.org/abs/2309.01431)**                  | Noise robustness in QA                                       | English and Chinese web passages |            600 |                                1 | Accuracy                                          | —                 | [Data / Code](https://github.com/chen700564/RGB)             |
| **[FaithEval](https://proceedings.iclr.cc/paper_files/paper/2025/hash/48404cd9ce03946c6b7177691f3267a1-Abstract-Conference.html)** | QA with unanswerable, inconsistent, or counterfactual contexts | Multi-domain QA passages         |          4,992 | 1 in survey / 3 released subsets | Accuracy                                          | —                 | [Data / Code](https://github.com/SalesforceAIResearch/FaithEval) |
| **[CRUD-RAG (QA)](https://arxiv.org/abs/2401.17043)**        | Single- and multi-document QA                                | Chinese news                     |          2,394 |                                1 | RAGQuestEval precision and recall                 | Output            | [Data / Code](https://github.com/IAAR-Shanghai/CRUD_RAG)     |
| **[MultiHop-RAG](https://arxiv.org/abs/2401.15391)**         | Cross-document multi-hop QA                                  | English news                     |          2,556 |                                1 | Accuracy                                          | Output, Tool      | [Data / Code](https://github.com/yixuantt/MultiHop-RAG)      |
| **[FinanceBench](https://arxiv.org/abs/2311.11944v1)**       | Financial QA with supporting evidence                        | Corporate filings                |            150 |                                1 | Accuracy                                          | Tool, TTC         | [Data](https://huggingface.co/datasets/PatronusAI/financebench) |


### Tool benchmarks

| Benchmark                                                    | Task / setting                                               | Corpus scope                                    | Eval. cases | Data sets | Core metrics                                      | Other roles          | Links                                                        |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ----------------------------------------------- | ----------: | --------: | ------------------------------------------------- | -------------------- | ------------------------------------------------------------ |
| **[FRAMES](https://aclanthology.org/2025.naacl-long.243/)**  | Multi-hop factual QA                                         | Wikipedia                                       |         824 |         1 | Accuracy                                          | Context, TTC         | [Data](https://huggingface.co/datasets/google/frames-benchmark) |
| **[BrowseComp][bm-browsecomp]**                              | Web search and browsing for short answers to hard-to-find factual questions | Live web                                        |       1,266 |         1 | Accuracy                                          | Output, Context, TTC | [Release][bm-browsecomp-release]                             |
| **[WebWalkerQA](https://aclanthology.org/2025.acl-long.508/)** | QA via web traversal                                         | Official websites and subpages                  |         680 |         1 | Accuracy                                          | Context, TTC         | [Data / Code](https://github.com/Alibaba-NLP/DeepResearch/tree/main/WebAgent/WebWalker) |
| **[DeepResearch Bench](https://proceedings.iclr.cc/paper_files/paper/2026/hash/465f22be10e07b301c6ed58f0472f704-Abstract-Conference.html)** | Long-form research report                                    | Live web                                        |         100 |         1 | RACE, citation accuracy, effective citation count | Context, TTC         | [Project](https://deepresearch-bench.github.io/)             |
| **[FanOutQA](https://aclanthology.org/2024.acl-short.2/)**   | Multi-hop QA across many entities                            | Wikipedia                                       |         724 |         1 | Loose accuracy, GPT-judged score                  | Output, Context, TTC | [Project](https://fanoutqa.com/)                             |
| **[Mind2Web 2](https://arxiv.org/abs/2506.21506v1)**         | Long-horizon web search and synthesis                        | Live web                                        |         120 |         1 | Partial completion, success rate                  | Output               | [Data / Code](https://github.com/OSU-NLP-Group/Mind2Web-2)   |
| **[DeepSearchQA](https://arxiv.org/abs/2601.20975v1)**       | Multi-step search for complete answers                       | Live web                                        |         900 |         1 | F1                                                | TTC                  | [Data](https://huggingface.co/datasets/google/deepsearchqa)  |
| **[DRB (FutureSearch)](https://arxiv.org/abs/2506.06287v1)** | Multi-step web research                                      | Archived web pages                              |          89 |         1 | Task score                                        | Output               | [Results](https://drb.futuresearch.ai/)                      |
| **[DRBench](https://arxiv.org/abs/2510.00172v2)**            | Cross-source enterprise research                             | Synthetic company data + web                    |         100 |         1 | Insight Recall, factuality                        | —                    | [Data / Code](https://github.com/ServiceNow/drbench)         |
| **[ResearcherBench](https://arxiv.org/abs/2507.16280v1)**    | Frontier AI research questions                               | Open web                                        |          65 |         1 | Coverage, faithfulness, groundedness              | —                    | [Data / Code](https://github.com/GAIR-NLP/ResearcherBench)   |
| **[AssistantBench](https://aclanthology.org/2024.emnlp-main.505/)** | Realistic, time-consuming web tasks                          | Live web                                        |         181 |         1 | Accuracy                                          | Output               | [Project](https://assistantbench.github.io/)                 |
| **[WideSearch][bm-wide]**                                    | Multi-entity table construction from web search. The original study also reports Row F1 and Item F1. | Live web                                        |         200 |         1 | Success rate                                      | TTC                  | [Data / Code][bm-wide-release]                               |
| **[SealQA](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a0e0f9c39b7f6d07a266a3326216ec40-Abstract-Conference.html)** | QA with noisy or conflicting search results (SEAL-0 split)   | Live web                                        |         111 |         1 | Accuracy                                          | Context, TTC         | [Data](https://huggingface.co/datasets/vtllms/sealqa)        |
| **[LoHoSearch](https://arxiv.org/abs/2606.12837)**           | Entity search under multiple constraints                     | Live web                                        |         544 |         1 | Accuracy                                          | —                    | [Data](https://huggingface.co/datasets/meituan-longcat/LoHoSearch) |
| **[AISE-Bench](https://arxiv.org/abs/2607.20498)**           | Multi-step academic information seeking                      | Academic knowledge graphs                       |         150 |         1 | F1-LM                                             | —                    | [Project](https://aise-bench.github.io/)                     |
| **[DeepWeb-Bench](https://arxiv.org/abs/2605.21482)**        | Cross-source quantitative research                           | Web pages and PDFs                              |         100 |         1 | Mean rubric score                                 | TTC                  | [Project](https://sixiongxie1001-dot.github.io/deep-research-benchmark2.0) |
| **[WorkSurface-Bench](https://arxiv.org/abs/2607.25765v1)**  | Knowledge routing and QA across sources                      | Enterprise documents, tables, and other sources |       1,151 |         1 | Route-F1, answer score                            | Context, TTC         | [Data / Code](https://github.com/haolpku/WorkSurface-Bench)  |


### TTC benchmarks

| Benchmark                                                    | Task / setting                                               | Corpus scope                | Eval. cases | Data sets | Core metrics                                  | Other roles           | Links                                                        |
| ------------------------------------------------------------ | ------------------------------------------------------------ | --------------------------- | ----------: | --------: | --------------------------------------------- | --------------------- | ------------------------------------------------------------ |
| **[LongBench v2 (CodeQA)][bm-longbench]**                    | Code repository understanding<br>[Original CodeQA][bm-longbench] (Context) supplies repository text with the question and answer choices.<br>[RLM][bm-rlm] (TTC) places the repository text in a Python REPL variable. | Code repositories           |          50 |         1 | Accuracy                                      | Context               | [Data][bm-longbench-release] · [RLM code][bm-rlm-code]       |
| **[LongMemEval-V2][bm-longmem]**                             | Long-term memory QA<br>In the [original study][bm-longmem], AgentRunbook-R retrieves evidence (Context) and AgentRunbook-C uses a coding agent to gather evidence from trajectory files (TTC). The study compares both on the Small and Medium tiers with a fixed reader and reports memory-query latency. The case count covers the full benchmark. | Web-agent trajectories      |         451 |         1 | Accuracy                                      | Context               | [Data / Code][bm-longmem-release]                            |
| **[BrowseComp-Plus][bm-bcplus]**                             | Multi-step QA<br>[Original study][bm-bcplus] scores document ranking (Output) with nDCG@10 and Recall@5/100/1000. Its Tool setting scores answers from agents that query a fixed-corpus retriever.<br>[DCI][bm-dci] (TTC) scores answers after terminal search and file reads. | Fixed web documents         |         830 |         1 | Accuracy                                      | Output, Context, Tool | [Data / Code][bm-bcplus-release] · [DCI code][bm-dci-code] · [Tool and TTC example](#tool-and-ttc-on-browsecomp-plus) |
| **[MADQA](https://arxiv.org/abs/2603.12180)**                | Multimodal document QA with page citations                   | Heterogeneous PDFs          |         500 |         1 | Accuracy, page F1                             | Context, Tool         | [Data / Code](https://github.com/OxRML/MADQA)                |
| **[EnterpriseRAG-Bench](https://arxiv.org/abs/2605.05253v1)** | QA over internal company knowledge                           | Synthetic company documents |         500 |         1 | Correctness, completeness, document Recall@10 | Output, Context       | [Data / Code](https://github.com/onyx-dot-app/EnterpriseRAG-Bench) |
| **[Agent Retrieval Bench](https://arxiv.org/abs/2607.24882)** | Repository context retrieval (closed-tool diagnostic)        | Code repositories           |         287 |         1 | File F1                                       | Output                | [Data / Code](https://github.com/eyuansu62/agent-retrieval-bench) |
| **[Bamboogle](https://aclanthology.org/2023.findings-emnlp.378/)** | Two-hop compositional QA ([IndexAct setup][bm-indexact])     | Wikipedia passages (2018)   |         125 |         1 | Accuracy                                      | Context, Tool         | [Data](https://github.com/ofirpress/self-ask)                |
| **[OfficeQA Pro](https://arxiv.org/abs/2603.08655v1)**       | Document-grounded numerical QA                               | US Treasury reports and web |         133 |         1 | Accuracy                                      | Context, Tool         | [Data](https://huggingface.co/datasets/databricks/officeqa)  |
| **[Context-Bench (Filesystem)](https://www.letta.com/blog/context-bench/)** | Multi-step retrieval across files                            | Synthetic entity files      |         100 |         1 | Rubric score                                  | —                     | [Results](https://leaderboard.letta.com/)                    |
| **[τ-Knowledge](https://arxiv.org/abs/2603.04370v1)**        | Policy-compliant banking tasks                               | Banking knowledge files     |          97 |         1 | pass<sup>k</sup>                              | Context, Tool         | [Code](https://github.com/sierra-research/tau2-bench)        |
| **[HippoCamp](https://arxiv.org/abs/2604.01221)**            | Factual recall and user profiling                            | Personal multimodal files   |         581 |         1 | Accuracy, file F1                             | Context, Tool         | [Project](https://hippocamp-ai.github.io/)                   |
| **[LoCoMo](https://aclanthology.org/2024.acl-long.747/)**    | Long-term dialogue QA on one held-out conversation ([non-adversarial subset](https://arxiv.org/abs/2607.26637v1)) | Dialogue session files      |         158 |         1 | Correctness, attribution                      | Output, Context, Tool | [Data / Code](https://github.com/snap-research/locomo)       |
| **[WixQA](https://arxiv.org/abs/2505.08643v1)**              | Customer-support QA on WixQA-ExpertWritten ([Corpus2Skill evaluation](https://arxiv.org/abs/2604.14572v4)) | Wix Help Center articles    |         200 |         1 | Token F1                                      | Context, Tool         | [Data](https://huggingface.co/datasets/Wix/WixQA)            |

<!-- Shared sources for benchmark entries and evaluation settings. -->

[bm-beir]: https://arxiv.org/abs/2104.08663
[bm-beir-release]: https://github.com/beir-cellar/beir
[bm-bright]: https://arxiv.org/abs/2407.12883
[bm-bright-release]: https://huggingface.co/datasets/xlangai/BRIGHT
[bm-hotpot]: https://aclanthology.org/D18-1259/
[bm-hotpot-release]: https://hotpotqa.github.io/
[bm-alce]: https://aclanthology.org/2023.emnlp-main.398/
[bm-alce-release]: https://github.com/princeton-nlp/ALCE
[bm-browsecomp]: https://arxiv.org/abs/2504.12516v1
[bm-browsecomp-release]: https://openai.com/index/browsecomp/
[bm-wide]: https://arxiv.org/abs/2508.07999v2
[bm-wide-release]: https://github.com/ByteDance-Seed/WideSearch
[bm-bcplus]: https://aclanthology.org/2026.acl-long.1023/
[bm-bcplus-release]: https://github.com/texttron/BrowseComp-Plus
[bm-longbench]: https://arxiv.org/abs/2412.15204
[bm-longbench-release]: https://huggingface.co/datasets/zai-org/LongBench-v2
[bm-longmem]: https://arxiv.org/abs/2605.12493v1
[bm-longmem-release]: https://github.com/xiaowu0162/LongMemEval-V2
[bm-react]: https://arxiv.org/abs/2210.03629
[bm-react-code]: https://github.com/ysymyth/ReAct
[bm-rlm]: https://arxiv.org/abs/2512.24601v3
[bm-rlm-code]: https://github.com/alexzhang13/rlm
[bm-dci]: https://arxiv.org/abs/2605.05242
[bm-dci-code]: https://github.com/DCI-Agent/DCI-Agent-Lite
[bm-indexact]: https://arxiv.org/abs/2610.07960

<a name="retrieval-trends"></a>

## 📈 Retrieval Trends

Each heatmap cell shows the percentage of arXiv cs.IR papers in a given period that mention a term from the group in their title or abstract. These percentages measure **term mentions**, not how often a method is used.

The period totals include all **27,280 papers**. Of these, **27,279** had a title and abstract available for matching. The collection cutoff was **2026-10-10**, and the latest first submission was **2026-10-08**, so coverage for 2026 is partial.

<a href="assets/retrieval-term-mentions.png"><img src="assets/retrieval-term-mentions.png" width="500" alt="Heatmap of retrieval term mention rates by arXiv cs.IR submission period, with partial 2026 coverage"><br>View full-size heatmap</a>

_Papers are grouped by first submission. The analysis uses the titles and abstracts available at collection time._

<a name="limitations-and-future-directions"></a>

## 🔮 Limitations and Future Directions

### Current Limitations

- **Coverage.** The rapid emergence of new work, particularly on retrieval as TTC, makes it difficult to provide exhaustive coverage.
- **Depth across roles.** We focus mainly on retrieval as TTC. Our discussion of retrieval as output, context, and tool is relatively concise, as these areas have been extensively reviewed in prior surveys.
- **Empirical findings.** Our empirical synthesis draws on experiments reported in prior studies. The effects of workspace design, information organization, and computational budgets may vary across models, tasks, and corpora.

### Future Research Directions

- **Agent-friendly retrieval environments.** Organize heterogeneous sources so agents can find and inspect evidence efficiently.
- **Long-horizon retrieval.** Preserve task state across sessions and context windows while reducing repeated work and accumulated errors.
- **Recursive test-time compute.** Allocate a fixed budget across subproblems and decide when to branch, combine results, or stop.
- **Self-improving agents.** Learn from past retrieval decisions and test whether those strategies transfer to new tasks and corpora.
- **Retriever–LLM co-evolution.** Coordinate retriever and model updates as search behavior changes, tracking both quality and cost.
- **TTC scaling laws.** Measure how task performance changes with corpus size and the compute spent searching, reading, and reasoning.

<a name="contributing"></a>

## 🤝 Contributing

We welcome papers, corrections, and benchmark updates.

1. **Fork** the repository.
2. **Create** a feature branch.
3. **Add** the paper under its retrieval role and topic using the format below.
4. **Submit** a pull request with a short description and links to the sources you checked.

### Paper Formatting Guidelines

Bold the paper title, then add a source badge and badges for verified code, data, or models.

```markdown
- **KaLM-Embedding-V2: Superior Training Techniques and Data Inspire A Versatile Embedding Model** [![ICLR 2026.04](https://img.shields.io/badge/ICLR-2026.04-blue)](https://proceedings.iclr.cc/paper_files/paper/2026/hash/6082359ffba504842a41da0d6a3cffe2-Abstract-Conference.html) [![Hugging Face](https://img.shields.io/badge/Hugging%20Face-yellow)](https://huggingface.co/collections/KaLM-Embedding/lychee-kalm-embedding)
```

### Badge Colors

- ![arXiv badge](https://img.shields.io/badge/arXiv-red) Red for arXiv papers.
- ![PDF badge](https://img.shields.io/badge/PDF-blue) Blue for conference or journal papers.
- ![GitHub badge](https://img.shields.io/badge/GitHub-white) White for GitHub repositories.
- ![Hugging Face badge](https://img.shields.io/badge/Hugging%20Face-yellow) Yellow for Hugging Face resources.

---

<a name="license"></a>

## 📄 License

Original materials in this repository are licensed under the [MIT License](LICENSE).

---

<a name="contact"></a>

## 📧 Contact

We welcome questions about the survey, suggestions, and collaboration inquiries.

**Xinping Zhao**<br>
📧 **Email** · [zhaoxinping.cn@gmail.com](mailto:zhaoxinping.cn@gmail.com)

For general discussion or suggestions, you can also [open an issue in this repository](https://github.com/HITsz-TMG/last-mile-of-retrieval/issues).

---

<a name="our-paper"></a>

## 📖 Our Paper

**The Last Mile of Retrieval: A Survey of Evolving Retrieval Roles in the LLM Era**

- **alphaarXiv** · [`https://www.alphaxiv.org/abs/2611.retrieval-roles-llm-era`](https://www.alphaxiv.org/abs/2611.retrieval-roles-llm-era)
- **Preprints.org** · [`https://www.preprints.org/manuscript/202612.0134`](https://www.preprints.org/manuscript/202612.0134)

This comprehensive survey provides a four-role framework for understanding how LLMs are reshaping the work between retrieval and task completion, reviews representative methods and benchmarks, and compares emerging approaches in which models compute over corpus material at test time.

---

<a name="citation"></a>

## 📑 Citation

If you find this survey helpful in your research, please consider citing:

```bibtex
@misc{2611.retrieval-roles-llm-era,
      title={The Last Mile of Retrieval: A Survey of Evolving Retrieval Roles in the LLM Era},
      author={Xinping Zhao and Jiaxin Xu and Xin Zhang and Xianhao Xiong and Mengjia Zhou and Jiachen Wang and Huiyao Chen and Zhipeng Yin and Guohong Fu and Meishan Zhang and Baotian Hu},
      year={2026},
      publisher={alphaXiv},
      url={https://www.alphaxiv.org/abs/2611.retrieval-roles-llm-era},
}
```
