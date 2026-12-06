<div align="center">

# Awesome Medical & Multilingual <br> QA/RAG Research Papers

**352 papers, datasets, and benchmarks** on retrieval-augmented generation (RAG) and multilingual question answering (QA) in medicine.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![GitHub stars](https://img.shields.io/github/stars/justin-marian/awesome-medical-rag?style=flat&color=yellow&label=Stars)](https://github.com/justin-marian/awesome-medical-rag/stargazers) [![CC BY 4.0](https://img.shields.io/badge/license-CC%20BY%204.0-lightgrey)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](CONTRIBUTING.md)

[![Medical RAG](https://img.shields.io/badge/Medical%20RAG-b31b1b)](papers/medical-rag.md) [![GraphRAG](https://img.shields.io/badge/GraphRAG-6f42c1)](papers/graph-rag.md#medical-graphrag) [![Multilingual QA](https://img.shields.io/badge/Multilingual%20QA-008080)](papers/multilingual-qa.md) [![Clinical Safety](https://img.shields.io/badge/Clinical%20Safety-22863a)](papers/safety-evaluation.md)

[📜 Table of Contents](#table-of-contents) · [🧭 Research Map](#research-map)

</div>

> [!TIP]
> **Medical RAG, Multilingual QA & Complex Reasoning**
>
> Explore how external clinical evidence grounds answers, how QA systems work across languages and healthcare settings, and how knowledge graphs support multi-hop reasoning.

> [!NOTE]
> **How to Navigate**
>
> - **By method** · [GraphRAG](papers/graph-rag.md#medical-graphrag), [parameter-efficient fine-tuning (PEFT)](papers/clinical-models.md#medical-models-and-adaptation), or [visual QA](papers/multimodal-qa.md).
> - **By domain** · [Mental health](papers/related-work.md#mental-health), [radiology and other clinical specialties](papers/clinical-rag.md#guidelines-and-clinical-decision-support), or [legal and finance](papers/related-work.md#finance-legal-and-other-domains).
>
> Use the [**Table of Contents**](#table-of-contents) to jump to a topic.

<a name="table-of-contents"></a>

## 📜 Table of Contents

- [🧭 Research Map](#research-map)
- [🧬 Medical & Clinical LLMs](papers/clinical-models.md)
- [📚 Multilingual & Cross-Lingual QA](papers/multilingual-qa.md)
- [🔗 Knowledge Graphs & Reasoning](papers/graph-rag.md#knowledge-graphs-and-reasoning)
- [🧲 RAG & Retrieval Systems](papers/medical-rag.md)
  - [Medical RAG Surveys, Benchmarks & Toolkits](papers/medical-rag.md#medical-rag-surveys-benchmarks-and-toolkits)
  - [Medical GraphRAG & KG-Enhanced RAG](papers/graph-rag.md#medical-graphrag)
  - [Clinical, EHR & Patient-Specific RAG](papers/clinical-rag.md)
  - [Reliability, Safety & Evaluation](papers/safety-evaluation.md)
  - [Retrieval Optimization & General RAG Methods](papers/medical-rag.md#retrieval-optimization-and-general-rag-methods)
- [🧠 Specialized Domains (Mental Health, Finance, Legal)](papers/related-work.md)
- [🏆 Benchmarks & Datasets](papers/benchmarks-datasets.md)
- [📷 Multimodal & Visual QA](papers/multimodal-qa.md)
- [🔭 Future Horizons](#future-horizons)
- [🌟 Contributing & Star Guide](#contributing--star-guide)

<a name="research-map"></a>

## 🧭 Research Map

> [!IMPORTANT]
> **Recommended Reading Path for Medical RAG**
>
> Start with the [surveys, benchmarks, and toolkits](papers/medical-rag.md#medical-rag-surveys-benchmarks-and-toolkits). Then read about [medical GraphRAG](papers/graph-rag.md#medical-graphrag), move on to [clinical and EHR retrieval](papers/clinical-rag.md), and finish with [safety and evaluation](papers/safety-evaluation.md).

| If you want to… | Read |
| --- | --- |
| Build a medical RAG baseline | **MIRAGE and the MedRAG toolkit** compare corpora, retrievers, and generators. [Surveys and reference systems](papers/medical-rag.md#medical-rag-surveys-benchmarks-and-toolkits) |
| Test whether your retriever finds the right evidence | **R2MED** evaluates reference, clinical evidence, and case retrieval. [Biomedical retrievers and benchmarks](papers/medical-rag.md#biomedical-retrievers-and-benchmarks) |
| Ground answers in a knowledge graph | **Medical Graph RAG** is an entry point for graph-based retrieval. [Medical GraphRAG](papers/graph-rag.md#medical-graphrag) |
| Evaluate questions beyond English | **cpgQA-DE** uses German clinical guidelines, and **BRIDGE** covers nine languages. [QA, retrieval, and clinical benchmarks](papers/multilingual-qa.md#qa-retrieval-and-clinical-benchmarks) |
| Assess what the evidence actually supports | Explore studies of citation quality, conflicting sources, and follow-up reliability. [Grounding, uncertainty, and robustness](papers/safety-evaluation.md#grounding-uncertainty-and-robustness) |

<a name="future-horizons"></a>

## 🔭 Future Horizons

- **Agentic clinical workflows** · [MedAgents and related work](papers/clinical-models.md#reasoning-and-question-answering) explore planning and collaboration for multi-step medical QA.
- **Multimodal evidence** · [Multimodal and visual QA](papers/multimodal-qa.md) examines how models connect findings in X-rays, CT scans, and pathology slides with reports, guidelines, or patient records.
- **Privacy and linguistic equity** · Explore [privacy-aware health QA](papers/related-work.md#mental-health) and [multilingual evaluation](papers/multilingual-qa.md#qa-retrieval-and-clinical-benchmarks) across healthcare settings and languages.

<a name="contributing--star-guide"></a>

## 🌟 Contributing & Star Guide

> [!TIP]
> **Help This List Grow**
>
> Contributions are welcome, especially for medical RAG, GraphRAG, multilingual clinical QA, safety evaluation, and open-source implementations. See the [contribution guide](CONTRIBUTING.md) or [open an issue](https://github.com/justin-marian/awesome-medical-rag/issues/new).

⭐ If the catalog helps your research, [star the repository on GitHub](https://github.com/justin-marian/awesome-medical-rag) so other researchers can find it.

The catalog is licensed under [CC BY 4.0](LICENSE). Linked papers, datasets, and code have their own licenses.
