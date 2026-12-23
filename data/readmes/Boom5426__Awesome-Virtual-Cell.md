<h1 align="center">Awesome Virtual Cell</h1>


<p align="center">
  <a href="README_CN.md"><img src="https://img.shields.io/badge/%E8%AF%AD%E8%A8%80-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-1BA39C?style=flat-square&amp;logo=googletranslate&amp;logoColor=white" alt="语言：简体中文"></a>
  <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome" /></a>
  <a href="https://github.com/Boom5426/Awesome-Virtual-Cell/stargazers"><img src="https://img.shields.io/github/stars/Boom5426/Awesome-Virtual-Cell?style=flat-square&logo=github&label=Stars" /></a>
  <a href="https://github.com/Boom5426/Awesome-Virtual-Cell/commits/main"><img src="https://img.shields.io/github/last-commit/Boom5426/Awesome-Virtual-Cell?style=flat-square&logo=github&label=Updated" /></a>
</p>

<p align="center"><b>Papers, datasets, benchmarks, and community resources for AI-powered virtual cell research.</b></p>

<p align="center">
  Virtual Cells &nbsp;·&nbsp; Foundation Models &nbsp;·&nbsp; Perturbation Modeling &nbsp;·&nbsp; Multimodal &amp; Spatial &nbsp;·&nbsp; Intervention Design
</p>

<p align="center">
  <a href="https://boom5426.github.io/Awesome-Virtual-Cell/"><img src="https://img.shields.io/badge/Search%20%26%20Filter-Browse%20Catalog-0B6E99?style=for-the-badge" alt="Search and filter the Awesome Virtual Cell catalog" /></a>
  <a href="https://boom5426.github.io/Awesome-Virtual-Cell/landscape.html"><img src="https://img.shields.io/badge/Research%20Landscape-Interactive%20Map-24B6A6?style=for-the-badge" alt="Explore the interactive research landscape" /></a>
</p>

<p align="center">
  <sub>
    <a href="#start-here">Start Here</a> ·
    <a href="#news">Latest Updates</a> ·
    <a href="#research-papers">Papers</a> ·
    <a href="#datasets">Datasets</a> ·
    <a href="#challenges-and-competitions">Challenges</a>
  </sub>
</p>

<a id="start-here"></a>
## 🚀 Start Here

New to virtual cell research? Pick a track instead of reading the full list from top to bottom.

Start with the **bold entry** in your track, then compare the other examples. These are selective reading suggestions, not a leaderboard; see the full catalog for publication status.

| Goal | Recommended entry points |
| --- | --- |
| 🧬 **Understand the field** | **[Cell perspective](https://doi.org/10.1016/j.cell.2024.11.015)** · [Grow AI Virtual Cells](https://www.nature.com/articles/s41422-025-01101-y) · [Nature perspective](https://www.nature.com/articles/s41586-025-08710-y) |
| 🧫 **Predict perturbations** | **[GEARS](https://www.nature.com/articles/s41587-023-01905-6)** · [STATE](https://doi.org/10.1016/j.cell.2026.07.052) · [PIE](https://doi.org/10.64898/2026.10.02.756297) · [MAP](https://doi.org/10.1038/s42256-026-01286-w) · [CellFlow](https://doi.org/10.1101/2025.04.11.648220) · [GENESIS (preprint)](https://doi.org/10.64898/2026.10.30.763081) |
| 🧠 **Cellular foundation models** | **[Geneformer](https://doi.org/10.1038/s41586-023-06139-9)** · [scGPT](https://doi.org/10.1038/s41592-024-02201-0) · [scFoundation](https://doi.org/10.1038/s41592-024-02305-7) · [UCE](https://doi.org/10.1038/s41586-026-10689-z) · [TranscriptFormer](https://doi.org/10.1126/science.aec8514) |
| 🌐 **World models & cell-state transitions** | **[A world model of the virtual cell](https://doi.org/10.1016/j.cell.2026.08.042)** · [CellOS](https://doi.org/10.64898/2026.06.18.733163) · [Chreode](https://arxiv.org/abs/2605.28111) · [MitoWorld (preprint)](https://arxiv.org/abs/2611.23953) |
| 🖼️ **Multimodal & spatial** | **[Nicheformer](https://doi.org/10.1038/s41592-025-02814-z)** · [VirTues](https://doi.org/10.1038/s41586-026-10884-y) · [DePass](https://doi.org/10.1038/s41556-026-02067-8) · [UniPert-G2CP](https://doi.org/10.1016/j.cell.2026.06.005) · [Hist2Prot](https://doi.org/10.1038/s43018-026-01270-8) |
| 🎯 **Intervention design** | **[PDGrapher](https://doi.org/10.1038/s41551-025-01481-x)** · [DrugReflector](https://doi.org/10.1126/science.adi8577) · [LabCompass](https://doi.org/10.64898/2026.10.07.756550) · [CellNavi](https://doi.org/10.1038/s41556-025-01755-1) · [PAIRING](https://doi.org/10.1016/j.cels.2025.101405) · [VCDesign](https://github.com/Boom5426/VCDesign-CED) · [ExPert (preprint)](https://doi.org/10.64898/2026.11.02.762549) |
| 📏 **Evaluation & measurement** | **[Systema](https://doi.org/10.1038/s41587-025-02777-8)** · [SCMBench](https://doi.org/10.1038/s41467-026-72570-x) · [PertResolve](https://github.com/Boom5426/PertResolve) · [Signal, Bounds & Baselines](https://doi.org/10.64898/2026.04.20.719650) · [Principled Evaluation](https://doi.org/10.64898/2026.07.23.740433) · [scFM baselines (preprint)](https://doi.org/10.64898/2026.11.03.763968) |

<a id="news"></a>
## 📰 Latest Updates

Deadlines for the live competitions first, then a dated log of what changed in this list. Competition entries move into the log once they close.

<!-- GENERATED:LIVE-CHALLENGES:START -->

**Live challenges**: none open right now.

<!-- GENERATED:LIVE-CHALLENGES:END -->

**Updates** (latest three; [full update log](docs/updates.md))

| Date | What changed |
| --- | --- |
| `2026-12-22` | 304 curated papers missed by earlier rounds (130 journal, 141 conference, 33 preprints); final Virtual Embryo Challenge results recorded |
| `2026-12-21` | Vitiligo Initiative CellGemma and EmbeddingGemma primary human skin audits added to Related Resources (community PR) |
| `2026-12-13` | Added SAVE (ICLR 2026) with official code, PyPI package, project page, and demo (community PR) |

<a id="research-papers"></a>
## 🔬 Research Papers

Browse the full research collection below; each paper may carry multiple independently assigned tags.

<!-- GENERATED:RESEARCH-PAPERS:START -->

**1041 papers** · [2027 (3)](#2027) · [2026 (740)](#2026) · [2025 (231)](#2025) · [2024 (67)](#2024)

Papers can have multiple topics. [Search and combine topics](https://boom5426.github.io/Awesome-Virtual-Cell/) · [Tag definitions](docs/taxonomy.md)

<a id="2027"></a>
### 🗓️ 2027 — 3 papers

- **[Small-model zero-shot perturbation prediction]** `[Perturbation]` `[Evaluation & Measurement]` A Small-Model Approach to Zero-Shot Perturbation Response Prediction (**AAAI 2027**) [[paper](https://arxiv.org/abs/2612.12026)] [[preprint](https://arxiv.org/abs/2612.12026)] [[code](https://github.com/yusif-mukhtarov/small-model-perturbation)] ![GitHub stars](https://img.shields.io/github/stars/yusif-mukhtarov/small-model-perturbation.svg?logo=github&label=Stars)

- **[DOGMA]** `[Representation Learning]` `[Tool]` DOGMA: Weaving Structural Information into Data-centric Single-cell Transcriptomics Analysis (**AAAI 2027**) [[paper](https://arxiv.org/abs/2602.01839)] [[code](https://github.com/starrynight517/DOGMA)] ![GitHub stars](https://img.shields.io/github/stars/starrynight517/DOGMA.svg?logo=github&label=Stars)

- **[GeneFlow]** `[Spatial]` `[Morphology]` `[Multimodal]` More Genes, Faster Inference: Efficient Large-Panel Spatial Transcriptomics Prediction from Histology (**KDD 2027**) [[paper](https://openreview.net/forum?id=w1eSNwUusO)] [[preprint](https://arxiv.org/abs/2611.17899)] [[code](https://github.com/ZZhangsm/GeneFlow)] ![GitHub stars](https://img.shields.io/github/stars/ZZhangsm/GeneFlow.svg?logo=github&label=Stars) [[models](https://huggingface.co/curlszhang/GeneFlow)]

<a id="2026"></a>
### 🗓️ 2026 — 740 papers

- **[TRIDENT]** `[Perturbation]` `[Morphology]` `[Multimodal]` `[Virtual Cell]` `[Dataset]` TRIDENT: A Trimodal Cascade Generative Framework for Drug and RNA-Conditioned Cellular Morphology Synthesis (**CVPR 2026**) [[paper](https://openaccess.thecvf.com/content/CVPR2026/html/Peng_TRIDENT_A_Trimodal_Cascade_Generative_Framework_for_Drug_and_RNA-Conditioned_CVPR_2026_paper.html)] [[preprint](https://arxiv.org/abs/2511.18287)]

- **[SimuSDB]** `[Perturbation]` `[Morphology]` Steering Where to Diffuse: Generative Modeling of Phenotypic Response Simulation with Steered Diffusion Bridge (**CVPR 2026**) [[paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_Steering_Where_to_Diffuse_Generative_Modeling_of_Phenotypic_Response_Simulation_CVPR_2026_paper.html)]

- **[Cell-MNN]** `[Dynamics]` `[Gene Regulation]` Learning Explicit Single-Cell Dynamics Using ODE Representations (**ICLR 2026**) [[paper](https://iclr.cc/virtual/2026/poster/10010728)] [[preprint](https://arxiv.org/abs/2510.02903)] [[code](https://github.com/czi-ai/cell-mnn)] ![GitHub stars](https://img.shields.io/github/stars/czi-ai/cell-mnn.svg?logo=github&label=Stars)

- **[BranchSBM]** `[Dynamics]` `[Perturbation]` Branched Schrödinger Bridge Matching (**ICLR 2026**) [[paper](https://iclr.cc/virtual/2026/poster/10008461)] [[preprint](https://arxiv.org/abs/2506.09007)] [[code](https://github.com/sophtang/BranchSBM)] ![GitHub stars](https://img.shields.io/github/stars/sophtang/BranchSBM.svg?logo=github&label=Stars)

- **[CHAMMI-75]** `[Dataset]` `[Morphology]` `[Foundation Model]` `[Benchmark]` CHAMMI-75: Pre-training multi-channel models with heterogeneous microscopy images (**ICLR 2026**) [[paper](https://iclr.cc/virtual/2026/poster/10009413)] [[preprint](https://arxiv.org/abs/2512.20833)] [[code](https://github.com/CaicedoLab/CHAMMI-75)] ![GitHub stars](https://img.shields.io/github/stars/CaicedoLab/CHAMMI-75.svg?logo=github&label=Stars) [[dataset](https://huggingface.co/CaicedoLab/MorphEm)]

- **[BioBO]** `[Intervention Design]` `[Perturbation]` BioBO: Biology-informed Bayesian Optimization for Perturbation Design (**ICLR 2026**) [[paper](https://iclr.cc/virtual/2026/poster/10010875)] [[preprint](https://arxiv.org/abs/2509.19988)]

- **[HEIST]** `[Foundation Model]` `[Spatial]` `[Protein]` `[Gene Regulation]` HEIST: A Graph Foundation Model for Spatial Transcriptomics and Proteomics Data (**ICLR 2026**) [[paper](https://iclr.cc/virtual/2026/poster/10007693)] [[preprint](https://arxiv.org/abs/2506.11152)] [[code](https://github.com/Graph-and-Geometric-Learning/HEIST)] ![GitHub stars](https://img.shields.io/github/stars/Graph-and-Geometric-Learning/HEIST.svg?logo=github&label=Stars) [[model](https://huggingface.co/HirenMadhu/HEIST)]

- **[CellDuality]** `[Perturbation]` `[Agent]` CellDuality: Unlocking Biological Reasoning in LLMs with Self-Supervised RLVR (**ICLR 2026**) [[paper](https://iclr.cc/virtual/2026/poster/10010343)]

- **[CP-Agent]** `[Agent]` `[Morphology]` `[Perturbation]` `[Multimodal]` CP-Agent: Context‑Aware Multimodal Reasoning for Cellular Morphological Profiling under Chemical Perturbations (**ICLR 2026**) [[paper](https://iclr.cc/virtual/2026/poster/10011323)] [[preprint](https://arxiv.org/abs/2606.03435)] [[code](https://github.com/letitia-zhang/CP-Agent)] ![GitHub stars](https://img.shields.io/github/stars/letitia-zhang/CP-Agent.svg?logo=github&label=Stars)

- **[SC-Arena]** `[Benchmark]` `[Virtual Cell]` `[Perturbation]` `[Evaluation & Measurement]` SC-Arena: A Natural Language Benchmark for Single-Cell Reasoning with Knowledge-Augmented Evaluation (**ICLR 2026**) [[paper](https://iclr.cc/virtual/2026/poster/10011465)] [[preprint](https://arxiv.org/abs/2602.23199)] [[code](https://github.com/SUAT-AIRI/SC-Arena)] ![GitHub stars](https://img.shields.io/github/stars/SUAT-AIRI/SC-Arena.svg?logo=github&label=Stars)

- **[SP-Mind]** `[Agent]` `[Protein]` `[Spatial]` `[Benchmark]` SP-Mind: An Autonomous Reasoning Agent for Spatial Proteomics Analysis (**ICML 2026**) [[paper](https://icml.cc/virtual/2026/poster/63717)] [[preprint](https://arxiv.org/abs/2606.24235)] [[code](https://github.com/tomtommyyuan/spmind)] ![GitHub stars](https://img.shields.io/github/stars/tomtommyyuan/spmind.svg?logo=github&label=Stars)

- **[LCL]** `[Dynamics]` `[Representation Learning]` Leveraging Lineage Barcodes as Natural Augmentations for Contrastive Learning of Cell Fate in scRNA-seq Data (**ICML 2026**) [[paper](https://icml.cc/virtual/2026/poster/60771)]

- **[DEG-weighted perturbation metrics]** `[Perturbation]` `[Evaluation & Measurement]` Needles in the Haystack: Addressing Signal Dilution Improves scRNA-seq Perturbation Response Modeling and Evaluation (**ICML 2026**) [[paper](https://icml.cc/virtual/2026/poster/63346)]

- **[Temporal Measurement Interval (position)]** `[Perturbation]` `[Dynamics]` `[Review]` `[Evaluation & Measurement]` Position: Temporal Measurement Interval Determines Computational and Model Complexity in Single-Cell Perturbation Analysis (**ICML 2026**) [[paper](https://icml.cc/virtual/2026/poster/67090)] [[code](https://github.com/alireza-jafari/SingleCellPerturbationPrediction-TrackabilityRegimes)] ![GitHub stars](https://img.shields.io/github/stars/alireza-jafari/SingleCellPerturbationPrediction-TrackabilityRegimes.svg?logo=github&label=Stars)

- **[LGP-OT]** `[Dynamics]` `[Perturbation]` Modeling Temporal scRNA-seq Data with Latent Gaussian Process and Optimal Transport (**ICML 2026**) [[paper](https://icml.cc/virtual/2026/poster/65964)] [[preprint](https://arxiv.org/abs/2605.20989)] [[code](https://github.com/YigitBalik/LGP-OT)] ![GitHub stars](https://img.shields.io/github/stars/YigitBalik/LGP-OT.svg?logo=github&label=Stars)

- **[PerturbODE]** `[Perturbation]` `[Gene Regulation]` `[Dynamics]` Interpretable Neural ODEs for Gene Regulatory Network Discovery under Perturbations (**ICML 2026**) [[paper](https://icml.cc/virtual/2026/poster/61747)] [[preprint](https://arxiv.org/abs/2501.02409)] [[code](https://github.com/daklab/PerturbODE)] ![GitHub stars](https://img.shields.io/github/stars/daklab/PerturbODE.svg?logo=github&label=Stars)

- **[SPC]** `[Morphology]` `[Perturbation]` `[Representation Learning]` Asymmetric Contrastive Objectives for Efficient Phenotypic Screening (**ICML 2026**) [[paper](https://icml.cc/virtual/2026/poster/61622)]

- **[CellBRIDGE]** `[Dynamics]` `[Perturbation]` CellBRIDGE: Learning Cellular Trajectories via Interaction-Aware Alignment (**ICML 2026**) [[paper](https://icml.cc/virtual/2026/poster/63547)] [[preprint](https://arxiv.org/abs/2605.30635)] [[code](https://github.com/nicolashuynh/cellbridge)] ![GitHub stars](https://img.shields.io/github/stars/nicolashuynh/cellbridge.svg?logo=github&label=Stars)

- **[scLDM (latent diffusion)]** `[Virtual Cell]` `[Perturbation]` `[Representation Learning]` Scalable Single-Cell Gene Expression Generation with Latent Diffusion Models (**ICML 2026**) [[paper](https://icml.cc/virtual/2026/poster/64942)] [[preprint](https://arxiv.org/abs/2511.02986)] [[code](https://github.com/czi-ai/scldm)] ![GitHub stars](https://img.shields.io/github/stars/czi-ai/scldm.svg?logo=github&label=Stars)

- **[UGRN]** `[Gene Regulation]` `[Foundation Model]` `[Benchmark]` `[Evaluation & Measurement]` Towards Universal Gene Regulatory Network Inference: Unlocking Generalizable Regulatory Knowledge in Single-cell Foundation Models (**ICML 2026**) [[paper](https://icml.cc/virtual/2026/poster/62747)] [[preprint](https://arxiv.org/abs/2605.08128)] [[code](https://github.com/simpleshinobu/UGRN)] ![GitHub stars](https://img.shields.io/github/stars/simpleshinobu/UGRN.svg?logo=github&label=Stars)

- **[Functional KL for trajectory inference]** `[Dynamics]` `[Evaluation & Measurement]` Relative Entropy Estimation in Function Space: Theory and Applications to Trajectory Inference (**ICML 2026**) [[paper](https://icml.cc/virtual/2026/poster/62827)] [[preprint](https://arxiv.org/abs/2604.20775)] [[code](https://github.com/eurecom-probai/functional-kl)] ![GitHub stars](https://img.shields.io/github/stars/eurecom-probai/functional-kl.svg?logo=github&label=Stars)

- **[scCBGM]** `[Perturbation]` `[Representation Learning]` scCBGM: Single-Cell Editing via Concept Bottlenecks (**ICML 2026**) [[paper](https://icml.cc/virtual/2026/poster/62855)] [[preprint](https://arxiv.org/abs/2606.07760)] [[code](https://github.com/almaan/scCBGM)] ![GitHub stars](https://img.shields.io/github/stars/almaan/scCBGM.svg?logo=github&label=Stars)

- **[USB (unbalanced Schrodinger bridge)]** `[Dynamics]` Beyond Continuity: Simulation-free Reconstruction of Discrete Branching Dynamics from Single-cell Snapshots (**ICML 2026**) [[paper](https://icml.cc/virtual/2026/poster/64979)] [[preprint](https://arxiv.org/abs/2605.00545)] [[code](https://github.com/Sirin6/USB)] ![GitHub stars](https://img.shields.io/github/stars/Sirin6/USB.svg?logo=github&label=Stars)

- **[SPATIA]** `[Spatial]` `[Morphology]` `[Multimodal]` `[Foundation Model]` `[Dataset]` SPATIA: Multimodal Generation and Prediction of Spatial Cell Phenotypes (**ICML 2026**) [[paper](https://icml.cc/virtual/2026/poster/65986)] [[preprint](https://arxiv.org/abs/2507.04704)] [[code](https://github.com/mims-harvard/SPATIA)] ![GitHub stars](https://img.shields.io/github/stars/mims-harvard/SPATIA.svg?logo=github&label=Stars)

- **[ScDiVa]** `[Foundation Model]` `[Perturbation]` `[Representation Learning]` ScDiVa: Masked Discrete Diffusion for Joint Modeling of Single-Cell Identity and Expression (**ICML 2026**) [[paper](https://icml.cc/virtual/2026/poster/63890)] [[preprint](https://arxiv.org/abs/2602.03477)] [[code](https://github.com/wangmingxuan666/ScDiVa)] ![GitHub stars](https://img.shields.io/github/stars/wangmingxuan666/ScDiVa.svg?logo=github&label=Stars)

- **[GraphDyNO]** `[Dynamics]` `[Morphology]` Discovering biophysical parameters of simulated multicellular systems from image sequences of cell shapes (**NeurIPS 2026**) [[paper](https://neurips.cc/virtual/2026/poster/151338)] [[code](https://github.com/sgrolab/GraphDyNO)] ![GitHub stars](https://img.shields.io/github/stars/sgrolab/GraphDyNO.svg?logo=github&label=Stars)

- **[TracingFlow]** `[Dynamics]` TracingFlow: A Simulation-Free Trajectory Inference Framework Based on Second-Order Dynamics (**NeurIPS 2026**) [[paper](https://neurips.cc/virtual/2026/poster/152002)] [[preprint](https://arxiv.org/abs/2608.21070)] [[code](https://github.com/ZerooVector/TracingFlow_Review)] ![GitHub stars](https://img.shields.io/github/stars/ZerooVector/TracingFlow_Review.svg?logo=github&label=Stars)

- **[ImmuVis]** `[Foundation Model]` `[Protein]` `[Spatial]` `[Morphology]` `[Dataset]` ImmuVis: Hyperconvolutional Foundation Models for Imaging Mass Cytometry (**NeurIPS 2026**) [[paper](https://neurips.cc/virtual/2026/poster/152450)] [[preprint](https://arxiv.org/abs/2602.04585)] [[code](https://github.com/szczurek-lab/ImmuVis)] ![GitHub stars](https://img.shields.io/github/stars/szczurek-lab/ImmuVis.svg?logo=github&label=Stars)

- **[MUST-FM]** `[Dynamics]` Multiscale Supervised Unbalanced Optimal Transport Flow Matching (**NeurIPS 2026**) [[paper](https://neurips.cc/virtual/2026/poster/156023)] [[preprint](https://arxiv.org/abs/2605.16529)] [[code](https://github.com/QiangweiPeng/MUST-FM)] ![GitHub stars](https://img.shields.io/github/stars/QiangweiPeng/MUST-FM.svg?logo=github&label=Stars)

- **[WFR-MFM]** `[Dynamics]` `[Perturbation]` WFR-MFM: One-Step Inference for Dynamic Unbalanced Optimal Transport (**ICML 2026**) [[paper](https://icml.cc/virtual/2026/poster/60608)] [[preprint](https://arxiv.org/abs/2601.20606)] [[code](https://github.com/Pulsatilla1/WFR-MFM)] ![GitHub stars](https://img.shields.io/github/stars/Pulsatilla1/WFR-MFM.svg?logo=github&label=Stars)

- **[Baselines for microscopy representation learning]** `[Morphology]` `[Evaluation & Measurement]` `[Benchmark]` Deep Learning for BioImaging: What Are We Really Learning? (**ICML 2026**) [[paper](https://icml.cc/virtual/2026/poster/63140)] [[preprint](https://arxiv.org/abs/2603.13377)] [[code](https://github.com/ivsvat/baselines-allyouneed)] ![GitHub stars](https://img.shields.io/github/stars/ivsvat/baselines-allyouneed.svg?logo=github&label=Stars)

- **[ALIGNED]** `[Perturbation]` `[Gene Regulation]` Adaptive Data-Knowledge Alignment in Genetic Perturbation Prediction (**ICLR 2026**) [[paper](https://iclr.cc/virtual/2026/poster/10010815)] [[preprint](https://arxiv.org/abs/2510.00512)] [[code](https://github.com/yfxiang0112/Aligned)] ![GitHub stars](https://img.shields.io/github/stars/yfxiang0112/Aligned.svg?logo=github&label=Stars)

- **[WFR-FM]** `[Dynamics]` WFR-FM: Simulation-Free Dynamic Unbalanced Optimal Transport (**ICLR 2026**) [[paper](https://iclr.cc/virtual/2026/poster/10011800)] [[preprint](https://arxiv.org/abs/2601.06810)] [[code](https://github.com/QiangweiPeng/WFR-FM)] ![GitHub stars](https://img.shields.io/github/stars/QiangweiPeng/WFR-FM.svg?logo=github&label=Stars)

- **[PertAdapt]** `[Perturbation]` `[Foundation Model]` PertAdapt: unlocking single-cell foundation models for genetic perturbation prediction via condition-sensitive adaptation (**Bioinformatics 2026**) [[paper](https://doi.org/10.1093/bioinformatics/btag307)] [[preprint](https://doi.org/10.1101/2025.11.21.689655)] [[code](https://github.com/BaiDing1234/PertAdapt)] ![GitHub stars](https://img.shields.io/github/stars/BaiDing1234/PertAdapt.svg?logo=github&label=Stars)

- **[scTimeBench]** `[Benchmark]` `[Dynamics]` `[Evaluation & Measurement]` `[Tool]` scTimeBench: a streamlined benchmarking platform for single-cell time-series analysis (**Bioinformatics 2026**) [[paper](https://doi.org/10.1093/bioinformatics/btag414)] [[preprint](https://doi.org/10.64898/2026.03.16.712069)] [[code](https://github.com/li-lab-mcgill/scTimeBench)] ![GitHub stars](https://img.shields.io/github/stars/li-lab-mcgill/scTimeBench.svg?logo=github&label=Stars)

- **[BAISBench]** `[Agent]` `[Benchmark]` Benchmarking AI scientists for omics data-driven biological discovery (**Bioinformatics 2026**) [[paper](https://doi.org/10.1093/bioinformatics/btag227)] [[preprint](https://arxiv.org/abs/2505.08341)] [[code](https://github.com/EperLuo/BAISBench)] ![GitHub stars](https://img.shields.io/github/stars/EperLuo/BAISBench.svg?logo=github&label=Stars) [[dataset](https://huggingface.co/datasets/EperLuo/BaisBench)]

- **[CellStream]** `[Dynamics]` `[Representation Learning]` CellStream: Dynamical Optimal Transport Informed Embeddings for Reconstructing Cellular Trajectories from Snapshots Data (**AAAI 2026**) [[paper](https://doi.org/10.1609/aaai.v40i1.37041)] [[preprint](https://arxiv.org/abs/2511.13786)] [[code](https://github.com/PQ-Zhang/CellStream)] ![GitHub stars](https://img.shields.io/github/stars/PQ-Zhang/CellStream.svg?logo=github&label=Stars)

- **[VCAgent]** `[Agent]` `[Virtual Cell]` `[Perturbation]` VCAgent: A Mutation-Guided Self-Reflective Agent Framework for Virtual Cell Modeling (**KDD 2026**) [[paper](https://doi.org/10.1145/3770855.3818989)] [[code](https://github.com/LZYBUPT/VCAgent)] ![GitHub stars](https://img.shields.io/github/stars/LZYBUPT/VCAgent.svg?logo=github&label=Stars)

- **[scMMGPT]** `[Foundation Model]` `[Multimodal]` `[Perturbation]` `[Representation Learning]` Language-Enhanced Representation Learning for Single-Cell Transcriptomics (**KDD 2026**) [[paper](https://doi.org/10.1145/3770855.3819031)] [[preprint](https://arxiv.org/abs/2503.09427)] [[code](https://github.com/segmenttree9/scMMGPT)] ![GitHub stars](https://img.shields.io/github/stars/segmenttree9/scMMGPT.svg?logo=github&label=Stars)

- **[URFPert]** `[Perturbation]` `[Gene Regulation]` URFPert: Unrolled Regulatory Flow Networks for Out-of-Distribution Single-Cell Perturbation Prediction (**IJCAI 2026**) [[paper](https://www.ijcai.org/proceedings/2026/534)] [[code](https://github.com/Jiniretttt/URFPert)] ![GitHub stars](https://img.shields.io/github/stars/Jiniretttt/URFPert.svg?logo=github&label=Stars)

- **[sc2Flow]** `[Perturbation]` sc2Flow: Mitigating Mean Prediction Bias in Single-Cell Perturbation with Dual-Stage Flow Matching (**IJCAI 2026**) [[paper](https://www.ijcai.org/proceedings/2026/757)]

- **[PertDCR]** `[Perturbation]` Predicting Context-Aware Transcriptional Responses to Unseen Genetic Perturbation Subject to Interactome Distance Constraints (**IJCAI 2026**) [[paper](https://www.ijcai.org/proceedings/2026/625)]

- **[HeurekaBench]** `[Agent]` `[Benchmark]` HeurekaBench: A Benchmarking Framework for AI Co-scientist (**ICLR 2026**) [[paper](https://iclr.cc/virtual/2026/poster/10008917)] [[preprint](https://arxiv.org/abs/2601.01678)] [[code](https://github.com/mlbio-epfl/HeurekaBench)] ![GitHub stars](https://img.shields.io/github/stars/mlbio-epfl/HeurekaBench.svg?logo=github&label=Stars)

- **[TarDis]** `[Representation Learning]` `[Perturbation]` TarDis: Achieving robust and structured disentanglement of multiple covariates (**Cell Systems 2026**) [[paper](https://doi.org/10.1016/j.cels.2026.101573)] [[preprint](https://doi.org/10.1101/2024.06.20.599903)] [[code](https://github.com/theislab/tardis)] ![GitHub stars](https://img.shields.io/github/stars/theislab/tardis.svg?logo=github&label=Stars)

- **[BEAR-GRN]** `[Gene Regulation]` `[Benchmark]` `[Evaluation & Measurement]` `[Multimodal]` BEAR-GRN: Systematic assessment of single-cell multi-omics-based gene regulatory network inference methods (**Nature Communications 2026**) [[paper](https://doi.org/10.1038/s41467-026-77838-w)] [[code](https://github.com/UzunLab/BEAR-GRN)] ![GitHub stars](https://img.shields.io/github/stars/UzunLab/BEAR-GRN.svg?logo=github&label=Stars)

- **[CellProphet]** `[Gene Regulation]` `[Perturbation]` `[Dynamics]` `[Virtual Cell]` A virtual-cell engine for dissecting dynamic gene regulatory network and in silico perturbation (**Cell Reports Methods 2026**) [[paper](https://doi.org/10.1016/j.crmeth.2026.101696)] [[code (project)](https://github.com/prsigma/CellProphet)] ![GitHub stars](https://img.shields.io/github/stars/prsigma/CellProphet.svg?logo=github&label=Stars)

- **[CellTRIP]** `[Virtual Cell]` `[World Model]` `[Dynamics]` `[Spatial]` Using multi-agent reinforcement learning to infer virtual cell models representing cell dynamics and interactions with CellTRIP (**Nature Computational Science 2026**) [[paper](https://doi.org/10.1038/s43588-026-01102-w)] [[preprint](https://doi.org/10.1101/2025.11.21.689815)] [[code (project)](https://github.com/Oafish1/CellTRIP)] ![GitHub stars](https://img.shields.io/github/stars/Oafish1/CellTRIP.svg?logo=github&label=Stars)

- **[CIMA]** `[Dataset]` `[Gene Regulation]` `[Foundation Model]` Chinese Immune Multi-Omics Atlas (**Science 2026**) [[paper](https://doi.org/10.1126/science.adt3130)] [[code](https://github.com/CIMA-Project/CIMA)] ![GitHub stars](https://img.shields.io/github/stars/CIMA-Project/CIMA.svg?logo=github&label=Stars)

- **[Co-Scientist]** `[Agent]` `[Related]` Accelerating scientific discovery with Co-Scientist (**Nature 2026**) [[paper](https://doi.org/10.1038/s41586-026-10644-y)]

- **[ERA]** `[Agent]` `[Related]` An AI system to help scientists write expert-level empirical software (**Nature 2026**) [[paper](https://doi.org/10.1038/s41586-026-10658-6)] [[preprint](https://doi.org/10.21203/rs.3.rs-7610233/v1)] [[code](https://github.com/google-research/era)] ![GitHub stars](https://img.shields.io/github/stars/google-research/era.svg?logo=github&label=Stars)

- **[HDMA]** `[Dataset]` `[Gene Regulation]` `[Multimodal]` Multiomics and deep learning dissect regulatory syntax in human development (**Nature 2026**) [[paper](https://doi.org/10.1038/s41586-026-10326-9)] [[code](https://github.com/GreenleafLab/HDMA)] ![GitHub stars](https://img.shields.io/github/stars/GreenleafLab/HDMA.svg?logo=github&label=Stars)

- **[iGOF-Perturb-seq]** `[Perturbation]` `[Dataset]` Mapping transcription factor functions in astrocytes using in vivo gain-of-function Perturb-seq (**Science 2026**) [[paper](https://doi.org/10.1126/science.adw2156)]

- **[PerturbFate]** `[Perturbation]` `[Dataset]` `[Multimodal]` `[Dynamics]` Mapping convergent regulators of melanoma drug resistance by PerturbFate (**Nature 2026**) [[paper](https://doi.org/10.1038/s41586-026-10367-0)] [[code](https://github.com/JunyueCaoLab/PerturbFate)] ![GitHub stars](https://img.shields.io/github/stars/JunyueCaoLab/PerturbFate.svg?logo=github&label=Stars)

- **[Robin]** `[Agent]` `[Related]` A multi-agent system for automating scientific discovery (**Nature 2026**) [[paper](https://doi.org/10.1038/s41586-026-10652-y)] [[code](https://github.com/Future-House/robin)] ![GitHub stars](https://img.shields.io/github/stars/Future-House/robin.svg?logo=github&label=Stars)

- **[Virtual Biotech]** `[Agent]` `[Related]` The Virtual Biotech: A multi-agent AI framework for therapeutic discovery and development (**Science 2026**) [[paper](https://doi.org/10.1126/science.aeg6779)] [[code (project)](https://github.com/harrisongzhang/TheVirtualBiotech)] ![GitHub stars](https://img.shields.io/github/stars/harrisongzhang/TheVirtualBiotech.svg?logo=github&label=Stars)

- **[weMERFISH atlas]** `[Spatial]` `[Dataset]` `[Dynamics]` Whole-embryo spatial transcriptomics at subcellular resolution from gastrulation to organogenesis (**Science 2026**) [[paper](https://doi.org/10.1126/science.adt3439)] [[preprint](https://doi.org/10.1101/2024.08.27.609868)] [[code (project)](https://github.com/yinan-wan0/weMERFISH)] ![GitHub stars](https://img.shields.io/github/stars/yinan-wan0/weMERFISH.svg?logo=github&label=Stars)

- **[PixNet]** `[Spatial]` `[Morphology]` `[Multimodal]` From Spots to Pixels: Dense Spatial Gene Expression Prediction from Histology Images (**CVPR 2026**) [[paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_From_Spots_to_Pixels_Dense_Spatial_Gene_Expression_Prediction_from_CVPR_2026_paper.html)] [[preprint](https://arxiv.org/abs/2503.01347)]

- **[C3R]** `[Morphology]` `[Representation Learning]` Building Robust Vision Encoders for Cross-Dataset Evaluation in Immunofluorescent Microscopy (**CVPR 2026**) [[paper](https://openaccess.thecvf.com/content/CVPR2026/html/Marikkar_Building_Robust_Vision_Encoders_for_Cross-Dataset_Evaluation_in_Immunofluorescent_Microscopy_CVPR_2026_paper.html)] [[preprint](https://arxiv.org/abs/2505.18745)]

- **[BiGMINT]** `[Morphology]` `[Protein]` `[Multimodal]` BiGMINT: Biologically-guided Hierarchical Multimodal Integration for Modeling Multiple Compound Activities in Drug Discovery (**CVPR 2026**) [[paper](https://openaccess.thecvf.com/content/CVPR2026/html/Pati_BiGMINT_Biologically-guided_Hierarchical_Multimodal_Integration_for_Modeling_Multiple_Compound_Activities_CVPR_2026_paper.html)]

- **[HINGE]** `[Spatial]` `[Morphology]` `[Foundation Model]` `[Multimodal]` Adapting a Pre-trained Single-Cell Foundation Model to Spatial Gene Expression Generation from Histology Images (**CVPR 2026**) [[paper](https://openaccess.thecvf.com/content/CVPR2026/html/Fang_Adapting_a_Pre-trained_Single-Cell_Foundation_Model_to_Spatial_Gene_Expression_CVPR_2026_paper.html)] [[preprint](https://arxiv.org/abs/2603.19766)] [[code](https://github.com/donghaifang/HINGE)] ![GitHub stars](https://img.shields.io/github/stars/donghaifang/HINGE.svg?logo=github&label=Stars)

- **[MCToGene]** `[Spatial]` `[Morphology]` `[Multimodal]` Predicting Spatial Transcriptomics from Histology Images via High-Order Multi-Cell Interaction Modeling (**CVPR 2026**) [[paper](https://openaccess.thecvf.com/content/CVPR2026/html/Sun_Predicting_Spatial_Transcriptomics_from_Histology_Images_via_High-Order_Multi-Cell_Interaction_CVPR_2026_paper.html)]

- **[KERNEL]** `[Morphology]` `[Gene Regulation]` `[Multimodal]` `[Perturbation]` Deciphering Genotype-Phenotype Mechanisms from High-Content Profiling via Knowledge-Guided Multi-modal Graph Learning (**CVPR 2026**) [[paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lin_Deciphering_Genotype-Phenotype_Mechanisms_from_High-Content_Profiling_via_Knowledge-Guided_Multi-modal_Graph_CVPR_2026_paper.html)]

- **[MCD]** `[Spatial]` `[Protein]` `[Multimodal]` Controllable diffusion-based generation for multi-channel biological data (**ICLR 2026**) [[paper](https://iclr.cc/virtual/2026/poster/10007005)] [[preprint](https://arxiv.org/abs/2507.02902)] [[code](https://github.com/tansey-lab/MCD)] ![GitHub stars](https://img.shields.io/github/stars/tansey-lab/MCD.svg?logo=github&label=Stars)

- **[CLEF]** `[Dynamics]` `[Perturbation]` Controllable Sequence Editing for Biological and Clinical Trajectories (**ICLR 2026**) [[paper](https://iclr.cc/virtual/2026/poster/10008372)] [[preprint](https://arxiv.org/abs/2502.03569)] [[code](https://github.com/mims-harvard/CLEF)] ![GitHub stars](https://img.shields.io/github/stars/mims-harvard/CLEF.svg?logo=github&label=Stars)

- **[STAMP (spatial pathology)]** `[Spatial]` `[Morphology]` `[Multimodal]` `[Foundation Model]` `[Dataset]` Fusing Pixels and Genes: Spatially-Aware Learning in Computational Pathology (**ICLR 2026**) [[paper](https://iclr.cc/virtual/2026/poster/10006892)] [[preprint](https://arxiv.org/abs/2602.13944)] [[code](https://github.com/Hanminghao/STAMP)] ![GitHub stars](https://img.shields.io/github/stars/Hanminghao/STAMP.svg?logo=github&label=Stars)

- **[HistoPrism]** `[Spatial]` `[Morphology]` `[Multimodal]` `[Benchmark]` HistoPrism: Unlocking Functional Pathway Analysis from Pan-Cancer Histology via Gene Expression Prediction (**ICLR 2026**) [[paper](https://iclr.cc/virtual/2026/poster/10011361)] [[preprint](https://arxiv.org/abs/2601.21560)] [[code](https://github.com/susuhu/HistoPrism)] ![GitHub stars](https://img.shields.io/github/stars/susuhu/HistoPrism.svg?logo=github&label=Stars)

- **[Count Bridges]** `[Spatial]` Count Bridges enable Modeling and Deconvolving Transcriptomic Data (**ICLR 2026**) [[paper](https://iclr.cc/virtual/2026/poster/10011529)] [[preprint](https://arxiv.org/abs/2603.04730)] [[code](https://github.com/njwfish/count_bridges)] ![GitHub stars](https://img.shields.io/github/stars/njwfish/count_bridges.svg?logo=github&label=Stars)

- **[HDTree]** `[Dynamics]` `[Representation Learning]` HDTree: Generative Modeling of Cellular Hierarchies for Robust Lineage Inference (**ICML 2026**) [[paper](https://icml.cc/virtual/2026/poster/61839)] [[preprint](https://arxiv.org/abs/2506.23287)] [[code](https://github.com/zangzelin/code_HDTree_icml)] ![GitHub stars](https://img.shields.io/github/stars/zangzelin/code_HDTree_icml.svg?logo=github&label=Stars)

- **[FLAG]** `[Spatial]` `[Morphology]` `[Foundation Model]` `[Evaluation & Measurement]` FLAG: Foundation model representation with Latent diffusion Alignment via Graph for spatial gene expression prediction (**ICML 2026**) [[paper](https://icml.cc/virtual/2026/poster/60603)] [[preprint](https://arxiv.org/abs/2605.18055)] [[code](https://github.com/darkflash03/FLAG)] ![GitHub stars](https://img.shields.io/github/stars/darkflash03/FLAG.svg?logo=github&label=Stars)

- **[SupGCL]** `[Gene Regulation]` `[Perturbation]` `[Representation Learning]` Supervised Graph Contrastive Learning for Gene Regulatory Networks (**ICML 2026**) [[paper](https://icml.cc/virtual/2026/poster/66761)] [[preprint](https://arxiv.org/abs/2505.17786)] [[code](https://github.com/shobioinfo/SupGCL)] ![GitHub stars](https://img.shields.io/github/stars/shobioinfo/SupGCL.svg?logo=github&label=Stars)

- **[DC-W2S]** `[Perturbation]` `[Evaluation & Measurement]` DC-W2S: Dual-Consensus Weak-to-Strong Training for Reliable Process Reward Modeling in Biological Reasoning (**ICML 2026**) [[paper](https://icml.cc/virtual/2026/poster/64611)] [[preprint](https://arxiv.org/abs/2603.08095)]

- **[MMtSBM]** `[Dynamics]` Multi-marginal temporal Schrödinger Bridge Matching from unpaired data (**ICML 2026**) [[paper](https://icml.cc/virtual/2026/poster/64603)] [[preprint](https://arxiv.org/abs/2510.01894)] [[code](https://github.com/tgravier/MMDSBM-pytorch)] ![GitHub stars](https://img.shields.io/github/stars/tgravier/MMDSBM-pytorch.svg?logo=github&label=Stars)

- **[scDataset]** `[Tool]` scDataset: Scalable Data Loading for Deep Learning on Large-Scale Single-Cell Omics (**ICML 2026**) [[paper](https://icml.cc/virtual/2026/poster/64430)] [[preprint](https://arxiv.org/abs/2506.01883)] [[code](https://github.com/scDataset/scDataset)] ![GitHub stars](https://img.shields.io/github/stars/scDataset/scDataset.svg?logo=github&label=Stars)

- **[Wasserstein residuals (stitching)]** `[Dynamics]` Wasserstein residuals: Learning Gradient Flows from Population Dynamics (**NeurIPS 2026**) [[paper](https://neurips.cc/virtual/2026/poster/149651)] [[preprint](https://arxiv.org/abs/2607.04738)] [[code](https://github.com/BasisResearch/wasserstein-residuals)] ![GitHub stars](https://img.shields.io/github/stars/BasisResearch/wasserstein-residuals.svg?logo=github&label=Stars)

- **[SplineFlow]** `[Dynamics]` SplineFlow: Flow Matching for Dynamical Systems with B-Spline Interpolants (**NeurIPS 2026**) [[paper](https://neurips.cc/virtual/2026/poster/152305)] [[preprint](https://arxiv.org/abs/2601.23072)] [[code](https://github.com/santanurathod/SplineFlow)] ![GitHub stars](https://img.shields.io/github/stars/santanurathod/SplineFlow.svg?logo=github&label=Stars)

- **[scChord]** `[Protein]` `[Multimodal]` scChord: A Probabilistic Manifold Rectification Framework for RNA-to-Protein Translation (**ICML 2026**) [[paper](https://icml.cc/virtual/2026/poster/62160)] [[code](https://github.com/Jave-Zhang/scChord)] ![GitHub stars](https://img.shields.io/github/stars/Jave-Zhang/scChord.svg?logo=github&label=Stars)

- **[WLM (Wasserstein Lagrangian Mechanics)]** `[Dynamics]` A Call to Lagrangian Action: Learning Population Mechanics from Temporal Snapshots (**ICML 2026**) [[paper](https://icml.cc/virtual/2026/poster/64523)] [[preprint](https://arxiv.org/abs/2605.08550)] [[code](https://github.com/guanton/WLM)] ![GitHub stars](https://img.shields.io/github/stars/guanton/WLM.svg?logo=github&label=Stars)

- **[FlowCloud]** `[Spatial]` `[Dynamics]` FlowCloud: Learning Continuous Spatiotemporal Dynamics from Unpaired Sparse Point Cloud Snapshots (**ICML 2026**) [[paper](https://icml.cc/virtual/2026/poster/61921)] [[code](https://github.com/yinboliu-git/FlowCloud)] ![GitHub stars](https://img.shields.io/github/stars/yinboliu-git/FlowCloud.svg?logo=github&label=Stars)

- **[PACER]** `[Gene Regulation]` `[Perturbation]` PACER: Acyclic Causal Discovery from Large-scale Interventional Data (**ICML 2026**) [[paper](https://icml.cc/virtual/2026/poster/65660)] [[preprint](https://arxiv.org/abs/2605.15353)] [[code](https://github.com/mlbio-epfl/PACER)] ![GitHub stars](https://img.shields.io/github/stars/mlbio-epfl/PACER.svg?logo=github&label=Stars)

- **[OTP-FM]** `[Dynamics]` Multimarginal flow matching with optimal transport potentials (**ICML 2026**) [[paper](https://icml.cc/virtual/2026/poster/62108)] [[preprint](https://arxiv.org/abs/2606.05327)] [[code](https://github.com/Bexorg-Inc/OTP-FM)] ![GitHub stars](https://img.shields.io/github/stars/Bexorg-Inc/OTP-FM.svg?logo=github&label=Stars)

- **[ALI-CFM]** `[Dynamics]` `[Spatial]` Multi-Marginal Flow Matching with Adversarially Learnt Interpolants (**ICLR 2026**) [[paper](https://iclr.cc/virtual/2026/poster/10011048)] [[preprint](https://arxiv.org/abs/2510.01159)] [[code](https://github.com/mmacosha/adversarially-learned-interpolants)] ![GitHub stars](https://img.shields.io/github/stars/mmacosha/adversarially-learned-interpolants.svg?logo=github&label=Stars)

- **[FateSens]** `[Dynamics]` `[Gene Regulation]` Sensitivity analysis of cell fate trajectories from single-cell transcriptomics (**Bioinformatics 2026**) [[paper](https://doi.org/10.1093/bioinformatics/btag473)] [[code](https://github.com/sashittal-group/FateSens)] ![GitHub stars](https://img.shields.io/github/stars/sashittal-group/FateSens.svg?logo=github&label=Stars)

- **[spaVelo]** `[Spatial]` `[Dynamics]` A dependency-aware deep generative model for inferring RNA velocity from spatial transcriptomics (**Bioinformatics 2026**) [[paper](https://doi.org/10.1093/bioinformatics/btag270)] [[code](https://github.com/1062638515/spaVelo)] ![GitHub stars](https://img.shields.io/github/stars/1062638515/spaVelo.svg?logo=github&label=Stars)

- **[ARCADIA]** `[Spatial]` `[Protein]` `[Multimodal]` ARCADIA reveals spatially dependent transcriptional programs through integration of scRNA-seq and spatial proteomics (**Bioinformatics 2026**) [[paper](https://doi.org/10.1093/bioinformatics/btag454)] [[preprint](https://doi.org/10.1101/2025.11.20.689521)] [[code](https://github.com/azizilab/ARCADIA_public)] ![GitHub stars](https://img.shields.io/github/stars/azizilab/ARCADIA_public.svg?logo=github&label=Stars)

- **[DRIFT (spatial diffusion)]** `[Spatial]` `[Foundation Model]` `[Representation Learning]` Diffusion-based representation integration for foundation models improves spatial transcriptomics analysis (**Bioinformatics 2026**) [[paper](https://doi.org/10.1093/bioinformatics/btag259)] [[preprint](https://doi.org/10.1101/2025.11.20.689624)] [[code](https://github.com/rsinghlab/DRIFT)] ![GitHub stars](https://img.shields.io/github/stars/rsinghlab/DRIFT.svg?logo=github&label=Stars)

- **[CHMR]** `[Perturbation]` `[Morphology]` `[Multimodal]` `[Representation Learning]` Learning Cell-Aware Hierarchical Multi-Modal Representations for Robust Molecular Modeling (**AAAI 2026**) [[paper](https://doi.org/10.1609/aaai.v40i1.37027)] [[preprint](https://arxiv.org/abs/2511.21120)] [[code](https://github.com/limengran98/CHMR)] ![GitHub stars](https://img.shields.io/github/stars/limengran98/CHMR.svg?logo=github&label=Stars)

- **[CLM-Access]** `[Foundation Model]` `[Representation Learning]` CLM-Access: A Specialized Foundation Model for High-Dimensional Single-Cell ATAC-Seq Analysis (**AAAI 2026**) [[paper](https://doi.org/10.1609/aaai.v40i1.37046)] [[preprint](https://doi.org/10.1101/2025.08.10.669570)] [[code](https://github.com/HIM-AIM/CLM-Access)] ![GitHub stars](https://img.shields.io/github/stars/HIM-AIM/CLM-Access.svg?logo=github&label=Stars)

- **[PanFoMa]** `[Foundation Model]` `[Representation Learning]` `[Benchmark]` `[Dataset]` PanFoMa: A Lightweight Foundation Model and Benchmark for Pan-Cancer (**AAAI 2026**) [[paper](https://doi.org/10.1609/aaai.v40i1.37008)] [[preprint](https://arxiv.org/abs/2512.03111)]

- **[GATTACA]** `[Intervention Design]` `[Gene Regulation]` `[Dynamics]` The GATTACA Framework: Graph Neural Network-Based Reinforcement Learning for Controlling Biological Networks (**AAAI 2026**) [[paper](https://doi.org/10.1609/aaai.v40i2.37055)] [[preprint](https://arxiv.org/abs/2505.02712)] [[code](https://github.com/andrzejmizera/gattaca)] ![GitHub stars](https://img.shields.io/github/stars/andrzejmizera/gattaca.svg?logo=github&label=Stars)

- **[Gene Incremental Learning]** `[Foundation Model]` `[Benchmark]` `[Representation Learning]` Gene Incremental Learning for Single-Cell Transcriptomics (**AAAI 2026**) [[paper](https://doi.org/10.1609/aaai.v40i2.37062)] [[preprint](https://arxiv.org/abs/2511.13762)] [[code](https://github.com/simpleshinobu/scbenchmark)] ![GitHub stars](https://img.shields.io/github/stars/simpleshinobu/scbenchmark.svg?logo=github&label=Stars)

- **[GROVER]** `[Spatial]` `[Multimodal]` `[Morphology]` `[Representation Learning]` GROVER: Graph-guided Representation of Omics and Vision with Expert Regulation for Adaptive Spatial Multi-omics Fusion (**AAAI 2026**) [[paper](https://doi.org/10.1609/aaai.v40i2.37104)] [[preprint](https://arxiv.org/abs/2511.11730)] [[code](https://github.com/Xubin-s-Lab/GROVER)] ![GitHub stars](https://img.shields.io/github/stars/Xubin-s-Lab/GROVER.svg?logo=github&label=Stars)

- **[OrgaCast]** `[Dynamics]` `[Morphology]` `[World Model]` OrgaCast: A Trustworthy Spatiotemporal Diffusion Model for Fluorescence Organoid Forecasting (**AAAI 2026**) [[paper](https://doi.org/10.1609/aaai.v40i6.42405)] [[code](https://github.com/gdw00/OrgaCast-Code)] ![GitHub stars](https://img.shields.io/github/stars/gdw00/OrgaCast-Code.svg?logo=github&label=Stars)

- **[Concord (KDD 2026)]** `[Foundation Model]` `[Representation Learning]` Concord: Building Consensus Representations for Single Cells with Collaborative Random Projection (**KDD 2026**) [[paper](https://doi.org/10.1145/3770855.3818842)] [[code](https://github.com/Catchxu/Concord)] ![GitHub stars](https://img.shields.io/github/stars/Catchxu/Concord.svg?logo=github&label=Stars)

- **[GEARS-Spatial]** `[Spatial]` Geometry-First Generative Spatial Single-Cell Reconstruction (**KDD 2026**) [[paper](https://doi.org/10.1145/3770855.3818141)] [[preprint](https://arxiv.org/abs/2605.28200)] [[code](https://github.com/ehtesam3154/GEARS)] ![GitHub stars](https://img.shields.io/github/stars/ehtesam3154/GEARS.svg?logo=github&label=Stars)

- **[scMultiCRL]** `[Multimodal]` `[Representation Learning]` Hierarchical Causal Model for Multimodal Single-cell Data Integration and Prediction (**KDD 2026**) [[paper](https://doi.org/10.1145/3770855.3818884)] [[code](https://github.com/fdu-wangfeilab/scMultiCRL)] ![GitHub stars](https://img.shields.io/github/stars/fdu-wangfeilab/scMultiCRL.svg?logo=github&label=Stars)

- **[scCotag]** `[Multimodal]` `[Representation Learning]` `[Gene Regulation]` scCotag: Prior-Informed Co-Optimal Transport for Robust Single-Cell Multi-Omics Integration (**KDD 2026**) [[paper](https://doi.org/10.1145/3770855.3818921)] [[preprint](https://doi.org/10.64898/2025.12.11.693589)] [[code](https://github.com/YangLi122/scCotag)] ![GitHub stars](https://img.shields.io/github/stars/YangLi122/scCotag.svg?logo=github&label=Stars)

- **[EpiAwareNet]** `[Gene Regulation]` `[Multimodal]` Prior-Guided Multi-Omic Transformers for Single-Cell Gene Regulatory Network Inference (**KDD 2026**) [[paper](https://doi.org/10.1145/3770855.3818945)] [[preprint](https://arxiv.org/abs/2606.00685)] [[code](https://github.com/tianyang-x/EpiAwareNet_pub)] ![GitHub stars](https://img.shields.io/github/stars/tianyang-x/EpiAwareNet_pub.svg?logo=github&label=Stars)

- **[Active timepoint selection]** `[Dynamics]` `[Intervention Design]` Active Timepoint Selection for Learning Measure-Valued Trajectories (**ICML 2026**) [[paper](https://icml.cc/virtual/2026/poster/63179)] [[preprint](https://arxiv.org/abs/2605.30625)] [[code](https://github.com/nicolashuynh/active_wass)] ![GitHub stars](https://img.shields.io/github/stars/nicolashuynh/active_wass.svg?logo=github&label=Stars)

- **[CycleGRN]** `[Gene Regulation]` `[Dynamics]` CycleGRN: Inferring Gene Regulatory Networks from Cyclic Flow Dynamics in Single-Cell RNA-seq (**RECOMB 2026**) [[paper](https://recomb.org/recomb2026/accepted_papers.html)] [[preprint](https://doi.org/10.1101/2025.11.12.688126)] [[code](https://github.com/WenjunZHAOwO/CycleGRN)] ![GitHub stars](https://img.shields.io/github/stars/WenjunZHAOwO/CycleGRN.svg?logo=github&label=Stars)

- **[GeoAdvAE]** `[Morphology]` `[Multimodal]` `[Representation Learning]` Integrating morphology and gene expression in unpaired single-cell data using GeoAdvAE (**RECOMB 2026**) [[paper](https://recomb.org/recomb2026/accepted_papers.html)] [[preprint](https://doi.org/10.1101/2025.11.19.689368)] [[code](https://github.com/turbodu222/GeoAdVAE)] ![GitHub stars](https://img.shields.io/github/stars/turbodu222/GeoAdVAE.svg?logo=github&label=Stars)

- **[LineageMap]** `[Dynamics]` `[Spatial]` `[Multimodal]` Integrative Inference of Spatially Informed Cell Lineage Trees using LineageMap (**RECOMB 2026**) [[paper](https://recomb.org/recomb2026/accepted_papers.html)] [[preprint](https://doi.org/10.64898/2026.01.19.700383)] [[code](https://github.com/ZhangLabGT/LineageMap)] ![GitHub stars](https://img.shields.io/github/stars/ZhangLabGT/LineageMap.svg?logo=github&label=Stars)

- **[Cilantro-sl]** `[Perturbation]` `[Foundation Model]` Uncertainty-aware synthetic lethality prediction with pretrained foundation models (**RECOMB 2026**) [[paper](https://recomb.org/recomb2026/accepted_papers.html)] [[preprint](https://doi.org/10.64898/2026.02.25.708096)]

- **[Activated Cell Painting]** `[Dataset]` `[Morphology]` `[Perturbation]` Cell Painting in activated cells illuminates phenotypic dark space and drug mechanisms of action (**Nature Communications 2026**) [[paper](https://doi.org/10.1038/s41467-026-76252-6)] [[code](https://github.com/LokeyLab/HistDiff_standalone)] ![GitHub stars](https://img.shields.io/github/stars/LokeyLab/HistDiff_standalone.svg?logo=github&label=Stars) [[quality-control code](https://doi.org/10.5281/zenodo.19410518)]

- **[APOLLO]** `[Multimodal]` `[Representation Learning]` `[Morphology]` Partially shared multi-modal embedding learns holistic representation of cell state (**Nature Computational Science 2026**) [[paper](https://doi.org/10.1038/s43588-025-00948-w)] [[code](https://github.com/uhlerlab/APOLLO)] ![GitHub stars](https://img.shields.io/github/stars/uhlerlab/APOLLO.svg?logo=github&label=Stars)

- **[BioMaster]** `[Agent]` `[Tool]` BioMaster: Multi-agent system for automated bioinformatics analysis workflow (**Patterns 2026**) [[paper](https://doi.org/10.1016/j.patter.2026.101611)] [[code](https://github.com/ai4nucleome/BioMaster)] ![GitHub stars](https://img.shields.io/github/stars/ai4nucleome/BioMaster.svg?logo=github&label=Stars)

- **[BioMedAgent]** `[Agent]` `[Benchmark]` Empowering AI data scientists using a multi-agent LLM framework with self-evolving capabilities for autonomous, tool-aware biomedical data analyses (**Nature Biomedical Engineering 2026**) [[paper](https://doi.org/10.1038/s41551-026-01634-6)] [[code](https://github.com/BOBQWERA/BioMedAgent)] ![GitHub stars](https://img.shields.io/github/stars/BOBQWERA/BioMedAgent.svg?logo=github&label=Stars)

- **[Brieflow]** `[Morphology]` `[Perturbation]` `[Tool]` Brieflow: an integrated computational pipeline for high-throughput analysis of optical pooled screening data (**Nature Communications 2026**) [[paper](https://doi.org/10.1038/s41467-026-73643-7)] [[code](https://github.com/cheeseman-lab/brieflow)] ![GitHub stars](https://img.shields.io/github/stars/cheeseman-lab/brieflow.svg?logo=github&label=Stars)

- **[Cardiopedia-Ligand]** `[Dataset]` `[Perturbation]` Cardiopedia-Ligand: A ligand-receptor perturbation atlas of human cardiac organoid function and transcriptional state (**Cell Stem Cell 2026**) [[paper](https://doi.org/10.1016/j.stem.2026.07.004)]

- **[CREsted]** `[Gene Regulation]` `[Tool]` CREsted: modeling genomic and synthetic cell-type-specific enhancers across tissues and species (**Nature Methods 2026**) [[paper](https://doi.org/10.1038/s41592-026-03057-2)] [[code](https://github.com/aertslab/CREsted)] ![GitHub stars](https://img.shields.io/github/stars/aertslab/CREsted.svg?logo=github&label=Stars)

- **[Deep-Phase]** `[Morphology]` `[Perturbation]` Deep learning of functional perturbations from condensate morphology (**Cell 2026**) [[paper](https://doi.org/10.1016/j.cell.2026.05.010)] [[code (project)](https://github.com/SoftLivingMatter/Deep-Phase)] ![GitHub stars](https://img.shields.io/github/stars/SoftLivingMatter/Deep-Phase.svg?logo=github&label=Stars)

- **[DeepDive]** `[Representation Learning]` `[Perturbation]` Disentangling covariate effects on single-cell-resolved epigenomes with DeepDive (**Patterns 2026**) [[paper](https://doi.org/10.1016/j.patter.2026.101589)] [[code](https://github.com/madsen-lab/DeepDive)] ![GitHub stars](https://img.shields.io/github/stars/madsen-lab/DeepDive.svg?logo=github&label=Stars)

- **[DGAT]** `[Spatial]` `[Protein]` `[Multimodal]` DGAT: a dual-graph attention network for inferring spatial protein landscapes from transcriptomics (**Nature Communications 2026**) [[paper](https://doi.org/10.1038/s41467-026-73114-z)] [[code](https://github.com/osmanbeyoglulab/DGAT)] ![GitHub stars](https://img.shields.io/github/stars/osmanbeyoglulab/DGAT.svg?logo=github&label=Stars)

- **[FineST]** `[Spatial]` `[Morphology]` `[Multimodal]` FineST: contrastive learning integrates histology and spatial transcriptomics for nuclei-resolved ligand-receptor analysis (**Nature Communications 2026**) [[paper](https://doi.org/10.1038/s41467-026-70528-7)] [[code](https://github.com/StatBiomed/FineST)] ![GitHub stars](https://img.shields.io/github/stars/StatBiomed/FineST.svg?logo=github&label=Stars)

- **[Generative cell dynamics review]** `[Review]` `[Dynamics]` Generative models of cell dynamics: from Neural ODEs to flow matching (**Communications Biology 2026**) [[paper](https://doi.org/10.1038/s42003-026-09758-w)]

- **[GenOT]** `[Spatial]` `[Dynamics]` GenOT: generative optimal transport enables spatiotemporal interpolation and generation in cross-platform spatial transcriptomics (**Genome Biology 2026**) [[paper](https://doi.org/10.1186/s13059-026-04166-z)] [[code](https://github.com/wrab12/GenOT)] ![GitHub stars](https://img.shields.io/github/stars/wrab12/GenOT.svg?logo=github&label=Stars)

- **[HESpotEx]** `[Spatial]` `[Morphology]` `[Multimodal]` HESpotEx: a dual-stream deep learning framework for spot-level gene expression prediction from histological images (**Nature Computational Science 2026**) [[paper](https://doi.org/10.1038/s43588-026-00992-0)] [[code (project)](https://github.com/wwYinYin/HESpotEx)] ![GitHub stars](https://img.shields.io/github/stars/wwYinYin/HESpotEx.svg?logo=github&label=Stars)

- **[Image-based profiling review]** `[Review]` `[Morphology]` Progress and new challenges in image-based profiling (**Molecular Systems Biology 2026**) [[paper](https://doi.org/10.1038/s44320-026-00197-7)]

- **[MICON]** `[Morphology]` `[Multimodal]` `[Perturbation]` `[Representation Learning]` Integrating chemical structures as treatments improves representations of microscopy images for morphological profiling (**PLOS Computational Biology 2026**) [[paper](https://doi.org/10.1371/journal.pcbi.1014483)] [[code](https://github.com/microsoft/MICON)] ![GitHub stars](https://img.shields.io/github/stars/microsoft/MICON.svg?logo=github&label=Stars)

- **[MultiSP]** `[Spatial]` `[Multimodal]` `[Representation Learning]` MultiSP deciphers tissue structure and multicellular communication from spatial multi-omics data (**Cell Genomics 2026**) [[paper](https://doi.org/10.1016/j.xgen.2026.101141)] [[code](https://github.com/jinworks/MultiSP)] ![GitHub stars](https://img.shields.io/github/stars/jinworks/MultiSP.svg?logo=github&label=Stars)

- **[NicheTrans]** `[Spatial]` `[Multimodal]` `[Representation Learning]` NicheTrans: spatial-aware cross-omics translation (**Nature Methods 2026**) [[paper](https://doi.org/10.1038/s41592-026-03153-3)] [[code](https://github.com/YSTLab/NicheTrans)] ![GitHub stars](https://img.shields.io/github/stars/YSTLab/NicheTrans.svg?logo=github&label=Stars)

- **[NuSPIRe]** `[Morphology]` `[Spatial]` `[Foundation Model]` Self-supervised pretraining with NuSPIRe unlocks nuclear morphology-driven insights in spatial omics (**Genome Biology 2026**) [[paper](https://doi.org/10.1186/s13059-026-03987-2)] [[code (project)](https://github.com/lee99118/NuSPIRe)] ![GitHub stars](https://img.shields.io/github/stars/lee99118/NuSPIRe.svg?logo=github&label=Stars)

- **[Organoid secretome dictionary]** `[Dataset]` `[Perturbation]` Dictionary of human intestinal organoid responses to secreted niche factors at single cell resolution (**Nature Communications 2026**) [[paper](https://doi.org/10.1038/s41467-025-68247-6)] [[code](https://github.com/Genentech/secretome_dictionary)] ![GitHub stars](https://img.shields.io/github/stars/Genentech/secretome_dictionary.svg?logo=github&label=Stars)

- **[Paper2Agent]** `[Agent]` `[Tool]` `[Related]` Reimagining research papers as interactive and reliable AI agents (**Nature 2026**) [[paper](https://doi.org/10.1038/s41586-026-11044-y)] [[code](https://github.com/jmiao24/Paper2Agent)] ![GitHub stars](https://img.shields.io/github/stars/jmiao24/Paper2Agent.svg?logo=github&label=Stars)

- **[Path2Space]** `[Spatial]` `[Morphology]` `[Multimodal]` AI-predicted spatial transcriptomics unlocks breast cancer biomarkers from pathology (**Cell 2026**) [[paper](https://doi.org/10.1016/j.cell.2026.04.023)] [[code](https://github.com/eldadshulman/path2space-companion)] ![GitHub stars](https://img.shields.io/github/stars/eldadshulman/path2space-companion.svg?logo=github&label=Stars)

- **[Perturb-DBiT]** `[Spatial]` `[Perturbation]` `[Dataset]` Large-scale, spatially resolved panoramic CRISPR screening in native tissue environments using Perturb-DBiT (**Nature Biotechnology 2026**) [[paper](https://doi.org/10.1038/s41587-026-03127-y)] [[preprint](https://doi.org/10.21203/rs.3.rs-6481967/v1)] [[code (project)](https://github.com/abaysoy/Perturb_DBiT)] ![GitHub stars](https://img.shields.io/github/stars/abaysoy/Perturb_DBiT.svg?logo=github&label=Stars)

- **[scE2G]** `[Gene Regulation]` `[Multimodal]` Mapping enhancer–gene regulatory interactions from single-cell data (**Nature Genetics 2026**) [[paper](https://doi.org/10.1038/s41588-026-02695-8)] [[code](https://github.com/EngreitzLab/scE2G)] ![GitHub stars](https://img.shields.io/github/stars/EngreitzLab/scE2G.svg?logo=github&label=Stars)

- **[sCellST]** `[Spatial]` `[Morphology]` sCellST predicts single-cell gene expression from H& E images (**Nature Communications 2026**) [[paper](https://doi.org/10.1038/s41467-025-67965-1)] [[code](https://github.com/sysbio-curie/sCellST)] ![GitHub stars](https://img.shields.io/github/stars/sysbio-curie/sCellST.svg?logo=github&label=Stars)

- **[scMagnify]** `[Gene Regulation]` `[Dynamics]` `[Multimodal]` Decomposing multi-scale dynamic regulation from single-cell multiomics with scMagnify (**Nature Communications 2026**) [[paper](https://doi.org/10.1038/s41467-026-78441-9)] [[code](https://github.com/LiHongCSBLab/scMagnify)] ![GitHub stars](https://img.shields.io/github/stars/LiHongCSBLab/scMagnify.svg?logo=github&label=Stars)

- **[SecAct]** `[Spatial]` `[Protein]` `[Tool]` Inference of secreted protein signaling activities in intercellular communication (**Nature Methods 2026**) [[paper](https://doi.org/10.1038/s41592-026-03172-0)] [[code](https://github.com/data2intelligence/SecAct)] ![GitHub stars](https://img.shields.io/github/stars/data2intelligence/SecAct.svg?logo=github&label=Stars)

- **[SOCS]** `[Spatial]` `[Dynamics]` Accurate trajectory inference in time-series spatial transcriptomics with structurally-constrained optimal transport (**Nature Communications 2026**) [[paper](https://doi.org/10.1038/s41467-026-74927-8)] [[code](https://github.com/algo-bio-lab/SOCS)] ![GitHub stars](https://img.shields.io/github/stars/algo-bio-lab/SOCS.svg?logo=github&label=Stars)

- **[Spatial CCI benchmark]** `[Spatial]` `[Benchmark]` `[Evaluation & Measurement]` Benchmarking tools for deciphering cellular crosstalk in spatially-resolved transcriptomics (**Genome Biology 2026**) [[paper](https://doi.org/10.1186/s13059-026-04063-5)]

- **[STADiffuser]** `[Spatial]` `[Representation Learning]` `[Tool]` STADiffuser: high-fidelity simulation and full-view 3D modeling of spatial transcriptomics (**Nature Communications 2026**) [[paper](https://doi.org/10.1038/s41467-026-76829-1)] [[code](https://github.com/zhanglabtools/STADiffuser)] ![GitHub stars](https://img.shields.io/github/stars/zhanglabtools/STADiffuser.svg?logo=github&label=Stars)

- **[stPainter]** `[Spatial]` `[Representation Learning]` Enhancing pan-cancer spatial transcriptomics at single-cell resolution with stPainter (**Nature Communications 2026**) [[paper](https://doi.org/10.1038/s41467-026-76552-x)] [[code](https://github.com/yyh030806/stPainter)] ![GitHub stars](https://img.shields.io/github/stars/yyh030806/stPainter.svg?logo=github&label=Stars)

- **[XChrom]** `[Gene Regulation]` `[Multimodal]` XChrom: A Cross‐Cell Chromatin Accessibility Prediction Model Integrating Genomic Sequence and Cellular Context (**Advanced Science 2026**) [[paper](https://doi.org/10.1002/advs.78456)] [[code](https://github.com/Miaoyuanyuan777/XChrom)] ![GitHub stars](https://img.shields.io/github/stars/Miaoyuanyuan777/XChrom.svg?logo=github&label=Stars)

- **[4D-CARDIOSPACE]** `[Spatial]` `[Dataset]` `[Multimodal]` `[Dynamics]` 4D Spatiotemporal Multiomic Analyses Reveal Morphogenetic Mechanisms Forming the Early Mammalian Heart (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.12.10.773117)]

- **[Devo]** `[World Model]` `[Dynamics]` `[Perturbation]` `[Virtual Cell]` Devo: A spatiotemporal world model of cell state across development and disease (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.12.13.773672)] [[code](https://github.com/siyuh/Devo)] ![GitHub stars](https://img.shields.io/github/stars/siyuh/Devo.svg?logo=github&label=Stars) [[Arc Institute post](https://arcinstitute.org/news/devo)] [[reproduction pipelines](https://github.com/zhoujt1994/devo_paper)]

- **[HiGPA]** `[Dataset]` `[Perturbation]` `[Gene Regulation]` A genome-scale siRNA perturbation atlas mapped by HiMAP-seq (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.12.07.771289)] [[code (project)](https://github.com/Wang-lab302/HiGPA)] ![GitHub stars](https://img.shields.io/github/stars/Wang-lab302/HiGPA.svg?logo=github&label=Stars)

- **[OPS multimodal atlas]** `[Morphology]` `[Perturbation]` `[Dataset]` `[Multimodal]` A multimodal perturbation atlas defines the phenotypic resolution of cellular morphology (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.06.01.728087)] [[code](https://github.com/czbiohub-sf/ops-paper-analysis)] ![GitHub stars](https://img.shields.io/github/stars/czbiohub-sf/ops-paper-analysis.svg?logo=github&label=Stars)

- **[ReconEval]** `[Benchmark]` `[Evaluation & Measurement]` `[Representation Learning]` `[Perturbation]` `[Foundation Model]` Benchmarking gene expression reconstruction from single-cell latent representations (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.06.15.731445)] [[code](https://github.com/theislab/ReconEval)] ![GitHub stars](https://img.shields.io/github/stars/theislab/ReconEval.svg?logo=github&label=Stars)

- **[X-Cell]** `[Perturbation]` `[Foundation Model]` `[Dataset]` X-Cell: Scaling Causal Perturbation Prediction Across Diverse Cellular Contexts via Diffusion Language Models (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.03.18.712807)] [[code](https://github.com/Xaira-Therapeutics/X-Cell)] ![GitHub stars](https://img.shields.io/github/stars/Xaira-Therapeutics/X-Cell.svg?logo=github&label=Stars) [[project](https://xaira-therapeutics.github.io/X-Cell)]

- **[SPORE]** `[Foundation Model]` `[Representation Learning]` SPORE: Semantic-Aware Global Post-Training for Reusable Single-Cell Representations (**arXiv 2026**) [[preprint](https://arxiv.org/abs/2612.34783)] [[code](https://github.com/ZhuLab-Fudan/SPORE)] ![GitHub stars](https://img.shields.io/github/stars/ZhuLab-Fudan/SPORE.svg?logo=github&label=Stars)

- **[Autism CRISPRi atlas]** `[Dataset]` `[Perturbation]` Systematic CRISPRi perturbation of 1,408 autism risk genes maps multilevel transcriptional convergence in human cortical neurons (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.09.02.748925)]

- **[CompBioBench]** `[Agent]` `[Benchmark]` `[Evaluation & Measurement]` Agentic systems are adept at solving well-scoped, verifiable problems in computational biology (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.04.06.716850)] [[code (project)](https://github.com/Genentech/compbiobench-runner)] ![GitHub stars](https://img.shields.io/github/stars/Genentech/compbiobench-runner.svg?logo=github&label=Stars) [[dataset](https://huggingface.co/collections/Genentech/compbiobench-v1)]

- **[H2O]** `[Spatial]` `[Morphology]` `[Foundation Model]` `[Multimodal]` H2O: A Foundation Model Bridging Histopathology to Spatial Multi-Omics Profiling (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.04.21.717342)] [[code (project)](https://github.com/TencentAILabHealthcare/H2O)] ![GitHub stars](https://img.shields.io/github/stars/TencentAILabHealthcare/H2O.svg?logo=github&label=Stars)

- **[M3A]** `[Agent]` `[Evaluation & Measurement]` `[Multimodal]` Evaluating agentic AI for biological discovery in autonomous and copilot settings (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.06.04.729919)] [[code](https://github.com/vanallenlab/agentic-ai-codebase)] ![GitHub stars](https://img.shields.io/github/stars/vanallenlab/agentic-ai-codebase.svg?logo=github&label=Stars)

- **[MERFISH pooled screen]** `[Spatial]` `[Perturbation]` `[Dataset]` `[Morphology]` MERFISH-based pooled genetic screening reveals cell non-autonomous phenotypes in intact tissue (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.10.06.756924)]

- **[MorphCell]** `[Morphology]` `[Representation Learning]` `[Foundation Model]` MorphCell learns interpretable shape representations of 3D cellular morphology (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.09.17.752374)] [[code](https://github.com/Visytudz/MorphCell)] ![GitHub stars](https://img.shields.io/github/stars/Visytudz/MorphCell.svg?logo=github&label=Stars)

- **[Navigo]** `[Dynamics]` `[Perturbation]` `[World Model]` Generative Modeling of Mouse Embryogenesis for Fate and Disease Prediction (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.06.18.733286)] [[code](https://github.com/aristoteleo/Navigo-release)] ![GitHub stars](https://img.shields.io/github/stars/aristoteleo/Navigo-release.svg?logo=github&label=Stars)

- **[ORBIS]** `[Spatial]` Generative 3D Spatial Reconstruction of Cellular Organization from Single-Cell Expression (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.11.05.764656)] [[code](https://github.com/ehtesam3154/ORBIS)] ![GitHub stars](https://img.shields.io/github/stars/ehtesam3154/ORBIS.svg?logo=github&label=Stars)

- **[Perturb-Tags]** `[Spatial]` `[Perturbation]` `[Dataset]` `[Multimodal]` Spatial multi-omic profiling of non-autonomous transcriptomic and epigenomic responses to genetic perturbation (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.11.12.766149)]

- **[RADF]** `[Spatial]` `[Perturbation]` RADF: Reference-Anchored Dynamic Flow for Spatial Perturbation Profile Completion (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.08.20.745474)]

- **[SpatialDataAgent-DB]** `[Spatial]` `[Dataset]` `[Agent]` `[Morphology]` An agent-built, verified atlas of public spatial transcriptomics shows that breadth across studies drives transfer and reproducibility (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.05.27.727615)] [[code](https://github.com/Biogod2020/spatial-data-agent-db)] ![GitHub stars](https://img.shields.io/github/stars/Biogod2020/spatial-data-agent-db.svg?logo=github&label=Stars)

- **[SpatialFusion]** `[Spatial]` `[Morphology]` `[Foundation Model]` `[Multimodal]` SpatialFusion: A lightweight multimodal foundation model for pathway-informed spatial niche mapping (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.03.16.712056)] [[code](https://github.com/uhlerlab/spatialfusion)] ![GitHub stars](https://img.shields.io/github/stars/uhlerlab/spatialfusion.svg?logo=github&label=Stars)

- **[TMEformer]** `[Spatial]` `[Foundation Model]` `[Perturbation]` Mapping Tumor-Microenvironment dependencies with TMEformer: A spatial foundation framework enabling in silico perturbation (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.05.17.725770)] [[code (project)](https://github.com/lishensuo/tmeformer)] ![GitHub stars](https://img.shields.io/github/stars/lishensuo/tmeformer.svg?logo=github&label=Stars)

- **[VIPerturb-seq]** `[Perturbation]` `[Dataset]` Genome-wide single-cell perturbation screens with VIPerturb-seq (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.02.12.705613)]

- **[SAVE]** `[Perturbation]` `[Representation Learning]` `[Tool]` SAVE: A Generalizable Framework for Multi-Condition Single-Cell Generation with Gene Block Attention (**ICLR 2026**) [[paper](https://openreview.net/forum?id=l7QEoK4uDP)] [[preprint](https://arxiv.org/abs/2604.16776)] [[code](https://github.com/fdu-wangfeilab/sc-save)] ![GitHub stars](https://img.shields.io/github/stars/fdu-wangfeilab/sc-save.svg?logo=github&label=Stars) [[project](https://save.argonx.dev)] [[PyPI](https://pypi.org/project/sc-save/)] [[demo](https://huggingface.co/spaces/ArGoN1/sc-save-demo)]

- **[MetaChat]** `[Spatial]` `[Multimodal]` `[Tool]` Screening spatial metabolic communication of cells from spatial multi-omics with MetaChat (**Molecular Systems Biology 2026**) [[paper](https://doi.org/10.1038/s44320-026-00259-w)] [[code (project)](https://github.com/SonghaoLuo/MetaChat)] ![GitHub stars](https://img.shields.io/github/stars/SonghaoLuo/MetaChat.svg?logo=github&label=Stars)

- **[mirCCC]** `[Gene Regulation]` `[Representation Learning]` mirCCC: Repression-aware graph learning for miRNA-mediated cell-cell communication inference (**PLOS Computational Biology 2026**) [[paper](https://doi.org/10.1371/journal.pcbi.1014494)] [[code (project)](https://github.com/yfchen801/mirCCC)] ![GitHub stars](https://img.shields.io/github/stars/yfchen801/mirCCC.svg?logo=github&label=Stars)

- **[XenoComm]** `[Gene Regulation]` Identifying cross-species communication with XenoComm (**Genome Biology 2026**) [[paper](https://doi.org/10.1186/s13059-026-04381-8)] [[code (project)](https://github.com/bwalker1/xenocomm)] ![GitHub stars](https://img.shields.io/github/stars/bwalker1/xenocomm.svg?logo=github&label=Stars)

- **[HoloTea]** `[Spatial]` `[Morphology]` `[Multimodal]` 3D-Guided Scalable Flow Matching for Generating Volumetric Tissue Spatial Transcriptomics from Serial Histology (**MLCB 2026**) [[paper](https://arxiv.org/abs/2511.14613)] [[code](https://github.com/Lotfollahi-lab/HoloTea)] ![GitHub stars](https://img.shields.io/github/stars/Lotfollahi-lab/HoloTea.svg?logo=github&label=Stars)

- **[IDER]** `[Spatial]` `[Morphology]` `[Multimodal]` `[Evaluation & Measurement]` Preserving DEG Rankings for Gene Discovery in Histology-Based Spatial Gene Expression Prediction (**NeurIPS 2026**) [[paper](https://neurips.cc/virtual/2026/poster/151825)] [[preprint](https://arxiv.org/abs/2609.33928)] [[code](https://github.com/Shiku-Kaito/IDER)] ![GitHub stars](https://img.shields.io/github/stars/Shiku-Kaito/IDER.svg?logo=github&label=Stars) [[project](https://shiku-kaito.github.io/IDER-project-page/)]

- **[tNTK]** `[Perturbation]` `[Intervention Design]` Active Learning of Conditional Generative Models via the Transport Neural Tangent Kernel (**NeurIPS 2026**) [[paper](https://neurips.cc/virtual/2026/poster/151935)] [[preprint](https://arxiv.org/abs/2610.35652)] [[code](https://github.com/biologicalML/transport_ntk)] ![GitHub stars](https://img.shields.io/github/stars/biologicalML/transport_ntk.svg?logo=github&label=Stars)

- **[EntangledSBM]** `[Perturbation]` `[Dynamics]` Entangled Schrödinger Bridge Matching (**NeurIPS 2026**) [[paper](https://neurips.cc/virtual/2026/poster/150910)] [[preprint](https://arxiv.org/abs/2511.07406)] [[code](https://github.com/sophtang/EntangledSBM)] ![GitHub stars](https://img.shields.io/github/stars/sophtang/EntangledSBM.svg?logo=github&label=Stars) [[project](https://sophtang.github.io/entangledsbm/)]

- **[M2M Transformers]** `[Perturbation]` Measure-to-measure Regression with Transformers (**NeurIPS 2026**) [[paper](https://neurips.cc/virtual/2026/poster/153179)] [[preprint](https://arxiv.org/abs/2605.28075)] [[code](https://github.com/Matthew-Vandergrift/m2m-transformers)] ![GitHub stars](https://img.shields.io/github/stars/Matthew-Vandergrift/m2m-transformers.svg?logo=github&label=Stars)

- **[Cross-panel cytometry pretraining]** `[Foundation Model]` `[Protein]` `[Representation Learning]` `[Evaluation & Measurement]` Does Cross-Panel Pretraining Transfer Under Marker Heterogeneity? A Large-Scale Empirical Study in Clinical Flow Cytometry (**NeurIPS 2026**) [[paper](https://neurips.cc/virtual/2026/poster/153804)] [[preprint](https://arxiv.org/abs/2612.01058)] [[code](https://doi.org/10.5281/zenodo.23787478)]

- **[CellFluent]** `[Morphology]` `[Perturbation]` `[Multimodal]` CellFluent: Unifying Cell Image Understanding and Generation (**arXiv 2026**) [[preprint](https://arxiv.org/abs/2612.05394)]

- **[fatescore]** `[Dynamics]` `[Evaluation & Measurement]` `[Benchmark]` Does Agreement with Clonal Fate Measure Inferred Cell Dynamics? (**arXiv 2026**) [[preprint](https://arxiv.org/abs/2611.36326)] [[code](https://github.com/xuanruihuang/fatescore)] ![GitHub stars](https://img.shields.io/github/stars/xuanruihuang/fatescore.svg?logo=github&label=Stars)

- **[ESFM]** `[Dynamics]` ESFM: Reconstructing Unbalanced Dynamics via Reduction and Extended-Space Flow Matching (**arXiv 2026**) [[preprint](https://arxiv.org/abs/2611.36810)]

- **[Tessera]** `[Spatial]` `[Representation Learning]` Spatially Informed and Direction Sensitive Representation Learning for Spatial Transcriptomics (**arXiv 2026**) [[preprint](https://arxiv.org/abs/2610.28579)]

- **[Pathology FMs for single-cell ST]** `[Spatial]` `[Morphology]` `[Multimodal]` `[Foundation Model]` Predicting Single-Cell Spatial Gene Expression from H&E using Pathology Foundation Models (**arXiv 2026**) [[preprint](https://arxiv.org/abs/2611.13649)] [[project](https://he2sc-st.github.io/)]

- **[Phenotype-surrogate encoder audit]** `[Morphology]` `[Perturbation]` `[Evaluation & Measurement]` Can phenotypic activity be predicted without experimental readouts? (**arXiv 2026**) [[preprint](https://arxiv.org/abs/2610.07997)] [[code](https://github.com/cctelio/predicting-phenotypic-activity)] ![GitHub stars](https://img.shields.io/github/stars/cctelio/predicting-phenotypic-activity.svg?logo=github&label=Stars)

- **[Evidence-grounded agent evaluation]** `[Agent]` `[Evaluation & Measurement]` Are We Measuring Scientific Intelligence? Rethinking the Evaluation of AI Scientists (**arXiv 2026**) [[preprint](https://arxiv.org/abs/2610.04915)]

- **[SpatialCell-JEPA]** `[Morphology]` `[Spatial]` `[JEPA]` `[Foundation Model]` `[Evaluation & Measurement]` SpatialCell-JEPA: do pathology foundation-model cell embeddings already encode neighborhood context? (**arXiv 2026**) [[preprint](https://arxiv.org/abs/2612.06501)] [[code](https://github.com/hwanglab/SpatialCell-JEPA)] ![GitHub stars](https://img.shields.io/github/stars/hwanglab/SpatialCell-JEPA.svg?logo=github&label=Stars)

- **[MSC Response Benchmark]** `[Evaluation & Measurement]` `[Foundation Model]` `[Benchmark]` `[Perturbation]` Measured responses outperform an in-context single-cell foundation model in primary human cells (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.12.04.771302)]

- **[RNA Velocity Metric Study]** `[Evaluation & Measurement]` `[Dynamics]` What cross-boundary direction and intra-cluster coherence actually measure in RNA velocity benchmarks (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.12.04.771427)]

- **[KQE-FM]** `[Foundation Model]` `[Representation Learning]` `[Evaluation & Measurement]` KQE-FM: a training-free quantum foundation model for reproducible single-cell discovery (**arXiv 2026**) [[preprint](https://arxiv.org/abs/2612.08567)] [[code](https://github.com/hank08819/QFM)] ![GitHub stars](https://img.shields.io/github/stars/hank08819/QFM.svg?logo=github&label=Stars) [[underlying package (scKQE-2)](https://github.com/hank08819/scKQE-2)]

- **[XChroma]** `[Gene Regulation]` `[Perturbation]` High-resolution prediction and in silico mutagenesis of 3D genome structure in unseen cell types (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.12.04.771483)] [[code](https://github.com/ahansenlab/XChroma)] ![GitHub stars](https://img.shields.io/github/stars/ahansenlab/XChroma.svg?logo=github&label=Stars) [[web server](https://xchroma.ai)]

- **[SpatialCausal]** `[Spatial]` `[Evaluation & Measurement]` `[Tool]` Disentangling the causal roles of cell state and abundance in spatial omics (**arXiv 2026**) [[preprint](https://arxiv.org/abs/2612.11625)] [[code](https://github.com/AsiaeeLab/spatialcausal)] ![GitHub stars](https://img.shields.io/github/stars/AsiaeeLab/spatialcausal.svg?logo=github&label=Stars)

- **[Zo-1]** `[Perturbation]` Retrieval, not pretraining: Zo-1 sets the state of the art in single-cell perturbation prediction (**arXiv 2026**) [[preprint](https://arxiv.org/abs/2612.04139)]

- **[SCAPE]** `[Perturbation]` `[Evaluation & Measurement]` `[Virtual Cell]` Sampling-Calibrated Adjustment of Perturbation Effects harmonizes Perturb-Seq datasets and improves Virtual Cell models (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.11.30.769898)] [[code (project)](https://github.com/turbine-ai/SCAPE-public)] ![GitHub stars](https://img.shields.io/github/stars/turbine-ai/SCAPE-public.svg?logo=github&label=Stars)

- **[COMET]** `[Dynamics]` `[Gene Regulation]` `[Multimodal]` COMET: Inferring Cell-State Transitions and Gene Regulatory Networks from Unpaired Single-Cell Multiomics (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.11.30.770306)] [[code (project)](https://github.com/azizilab/COMET)] ![GitHub stars](https://img.shields.io/github/stars/azizilab/COMET.svg?logo=github&label=Stars)

- **[HeteroST]** `[Spatial]` `[Morphology]` `[Multimodal]` `[Protein]` Uncertainty-Aware Heterogeneous Graph Learning for Spatial Transcriptomics Prediction from Histology (**arXiv 2026**) [[preprint](https://arxiv.org/abs/2612.07070)]

- **[AlphaGemini]** `[Benchmark]` `[Foundation Model]` `[Gene Regulation]` `[Tool]` Advancing gene regulatory network inference with a lightweight genomic foundation model (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.12.02.770952)] [[code (project)](https://github.com/regulatory-genomics/s2fgrn)] ![GitHub stars](https://img.shields.io/github/stars/regulatory-genomics/s2fgrn.svg?logo=github&label=Stars)

- **[TusoAI]** `[Agent]` `[Perturbation]` `[Spatial]` `[Gene Regulation]` Towards automated development of computational biology methods (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.12.01.770660)] [[code (project)](https://github.com/Alistair-Turcan/TusoAI)] ![GitHub stars](https://img.shields.io/github/stars/Alistair-Turcan/TusoAI.svg?logo=github&label=Stars) [[TusoAI-developed methods](https://github.com/Alistair-Turcan/TusoAI-Paper)] [[earlier version (arXiv)](https://arxiv.org/abs/2509.23986)]

- **[STEP]** `[Spatial]` `[Multimodal]` `[Morphology]` `[Protein]` `[Tool]` Mapping whole-tissue spatial multi-omics at single-cell resolution with STEP (**Nature Genetics 2026**) [[paper](https://doi.org/10.1038/s41588-026-02846-x)] [[code](https://github.com/childishHU/STEP)] ![GitHub stars](https://img.shields.io/github/stars/childishHU/STEP.svg?logo=github&label=Stars) [[software archive (Zenodo)](https://doi.org/10.5281/zenodo.23182583)]

- **[Cross-Study Perturbation Transfer]** `[Perturbation]` `[Evaluation & Measurement]` `[Benchmark]` Measurement allocation and limits of transfer in cross-study single-cell perturbation prediction (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.12.03.771076)]

- **[Synthetic Single-Cell Proteomics]** `[Dynamics]` `[Protein]` `[Benchmark]` `[Dataset]` `[Tool]` `[Perturbation]` A Generative Model for Synthesizing Single-Cell Proteomic Datasets for Dynamic Modeling of Cell Signaling Pathways (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.12.02.770530)] [[code](https://github.com/cristiano-campos/scProteomics-GenerativeModel_app)] ![GitHub stars](https://img.shields.io/github/stars/cristiano-campos/scProteomics-GenerativeModel_app.svg?logo=github&label=Stars)

- **[CrispyDrug]** `[Perturbation]` `[Representation Learning]` CrispyDrug: A Causal Framework for Learning Shared Representations of Genetic and Chemical Perturbations (**arXiv 2026**) [[preprint](https://arxiv.org/abs/2612.06605)]

- **[TFuncDB / FuncMap]** `[Perturbation]` `[Dataset]` `[Agent]` Predicting T Cell Function Beyond the Transcriptome (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.12.02.770971)] [[code](https://github.com/zou-group/TFuncDB)] ![GitHub stars](https://img.shields.io/github/stars/zou-group/TFuncDB.svg?logo=github&label=Stars)

- **[perturb-impute]** `[Perturbation]` `[Evaluation & Measurement]` Imputing transcriptome-wide CRISPR perturbation responses from small gene panels (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.12.01.770668)] [[code](https://github.com/huulocmedvnu/perturb-impute)] ![GitHub stars](https://img.shields.io/github/stars/huulocmedvnu/perturb-impute.svg?logo=github&label=Stars)

- **[PAST]** `[Foundation Model]` `[Morphology]` `[Spatial]` `[Multimodal]` `[Representation Learning]` Single-cell morpho-molecular foundation modeling from histopathology with PAST (**Cell Systems 2026**) [[paper](https://doi.org/10.1016/j.cels.2026.101786)] [[preprint](https://arxiv.org/abs/2507.06418)] [[code](https://github.com/Changchun-Yang/past_sc)] ![GitHub stars](https://img.shields.io/github/stars/Changchun-Yang/past_sc.svg?logo=github&label=Stars)

- **[Image-Formation Batch Correction]** `[Morphology]` `[Foundation Model]` `[Evaluation & Measurement]` `[Perturbation]` Batch-effect correction for foundation-model cell profiling with an image formation model (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.11.30.770129)]

- **[PerturbAlign]** `[Perturbation]` PerturbAlign: Adaptive Multi-Reference Learning for Cell Perturbation Response Prediction with LLMs (**arXiv 2026**) [[preprint](https://arxiv.org/abs/2612.01864)]

- **[RNA-ATAC Pairing Sensitivity]** `[Evaluation & Measurement]` `[Gene Regulation]` `[Multimodal]` Single-cell RNA-seq pairing with ATAC-seq in computational multiomic analysis shapes inferred gene regulatory networks and longitudinal AML interpretation (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.11.24.768982)] [[code (project)](https://github.com/czbw/RNA-profile-selection-and-reuse-in-pseudo-multiome-construction-influence-downstream-GRN-inference)] ![GitHub stars](https://img.shields.io/github/stars/czbw/RNA-profile-selection-and-reuse-in-pseudo-multiome-construction-influence-downstream-GRN-inference.svg?logo=github&label=Stars)

- **[Structure-Search Inflation]** `[Evaluation & Measurement]` `[Perturbation]` `[Gene Regulation]` Structure search inflates the apparent performance of interpretable gene regulatory models on genetic perturbation data (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.11.28.769847)]

- **[CellGemma ground-truth audit]** `[Evaluation & Measurement]` `[Perturbation]` `[Foundation Model]` How the ground truth is defined decides the verdict on a cell-perturbation foundation model (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.12.04.771352)]

- **[Sequence-to-function benchmark]** `[Benchmark]` `[Gene Regulation]` `[Evaluation & Measurement]` `[Related]` Benchmarking sequence-to-function models across regulatory genomics tasks and biological contexts (**bioRxiv 2026**) [[preprint](https://doi.org/10.64898/2026.12.02.770709)]

- **[scDORI]** `[Gene Regulation]` `[Multimodal]` `[Dynamics]` `[Perturbation]` Decoding the regulatory programs governing glioblastoma plasticity (**Nature 2026**) [[paper](https://doi.org/10.1038/s41586-026-11177-0)] [[preprint](https://doi.org/10.1101/2025.05.13.653733)] [[code](https://github.com/bioFAM/scDORI)] ![GitHub stars](https://img.shields.io/github/stars/bioFAM/scDORI.svg?logo=github&label=Stars)

- **[CORAL]** `[Spatial]` `[Multimodal]` `[Protein]` `[Representation Learning]` Multiscale multimodal integration of spatial omics through a deep generative model with CORAL (**Nature Genetics 2026**) [[paper](https://doi.org/10.1038/s41588-026-02821-6)] [[preprint](https://doi.org/10.1101/2025.02.01.636038)] [[code](https://github.com/zou-group/CORAL)] ![GitHub stars](https://img.shields.io/github/stars/zou-group/CORAL.svg?logo=github&label=Stars)

- **[TCRi]** `[Dynamics]` `[Multimodal]` An information-theoretic framework for inferring T cell dynamics from single-cell RNA and T cell receptor sequencing (**Nature Genetics 2026**) [[paper](https://doi.org/10.1038/s41588-026-02781-x)] [[preprint](https://doi.org/10.1101/2022.10.01.510457)] [[code](https://github.com/nceglia/tcri)] ![GitHub stars](https://img.shields.io/github/stars/nceglia/tcri.svg?logo=github&label=Stars)

- **[Dynamo protocol]** `[Dynamics]` `[Gene Regulation]` `[Perturbation]` `[Intervention Design]` `[Tool]` Predictive modeling of single-cell transcriptomic dynamics with Dynamo (**Nature Protocols 2026**) [[paper](https://doi.org/10.1038/s41596-026-01458-3)] [[code](https://github.com/aristoteleo/dynamo-release)] ![GitHub stars](https://img.shields.io/github/stars/aristoteleo/dynamo-release.svg?logo=github&label=Stars)

- **[MultiChat]** `[Spatial]` `[Multimodal]` `[Gene Regulation]` MultiChat infers spatially resolved cell–cell communication from multiomics data (**Nature Cell Biology 2026**) [[paper](https://doi.org/10.1038/s41556-026-02127-z)]

- **[scPMMI]** `[Foundation Model]` `[Multimodal]` `[Representation Learning]` Building a pre-trained model for single-cell multi-omics analysis beyond highly variable feature selection (**Nature Communications 2026**) [[paper](https://doi.org/10.1038/s41467-026-78933-8)] [[code](https://github.com/23AIBox/scPMMI)] ![GitHub stars](https://img.shields.io/github/stars/23AIBox/scPMMI.svg?logo=github&label=Stars)

- **[velotest]** `[Evaluation & Measurement]` `[Dynamics]` `[Tool]` velotest: statistical assessment of RNA velocity embeddings reveals quality differences for reliable trajectory visualizations (**Nature Communications 2026**) [[paper](https://doi.org/10.1038/s41467-026-78669-5)] [[preprint](https://doi.org/10.1101/2025.10.26.683064)]

- **[ASTER]** `[Spatial]` `[Representation Learning]` Scalable continuous functional tensor modeling of spatial transcriptomics with ASTER (**Nature Communications 2026**) [[paper](https://doi.org/10.1038/s41467-026-80099-2)]

- **[scMomer]** `[Foundation Model]` `[Multimodal]` `[Representation Learning]` `[Perturbation]` scMomer: a pretraining framework for inferring robust cellular representations from single-cell transcriptomes (**Nature Communications 2026**) [[paper](https://doi.org/10.1038/s41467-026-78811-3)] [[preprint](https://doi.org/10.1101/2025.08.04.668374)] [[code](https://github.com/nobody927/scMomer)] ![GitHub stars](https://img.shields.io/github/stars/nobody927/scMomer.svg?logo=github&label=Stars)

- **[Gastric cancer Perturb-seq]** `[Dataset]` `[Perturbation]` Single-cell pharmacogenomic landscapes of epigenetic therapy revealed by gastric cancer Perturb-seq (**Nature Communications 2026**) [[paper](https://doi.org/10.1038/s41467-026-79125-0)] [[preprint](https://doi.org/10.1101/2025.04.16.649236)]

- **[HuBMAP Data Portal]** `[Dataset]` `[Spatial]` `[Tool]` HuBMAP Data Portal: a resource for multimodal spatial and single-cell data of healthy human tissues (**Nature Communications 2026**) [[paper](https://doi.org/10.1038/s41467-026-77835-z)] [[code (project)](https://github.com/hubmapconsortium/portal-ui)] ![GitHub stars](https://img.shields.io/github/stars/hubmapconsortium/portal-ui.svg?logo=github&label=Stars) [[data portal](https://portal.hubmapconsortium.org/)]

- **[VAETracer]** `[Dynamics]` VAETracer: mutation-guided lineage reconstruction and generational state inference from scRNA-seq (**Nature Communications 2026**) [[paper](https://doi.org/10.1038/s41467-026-78962-3)] [[preprint](https://doi.org/10.64898/2026.01.19.700238)] [[code](https://github.com/Kaiyu-W/VAETracer)] ![GitHub stars](https://img.shields.io/github/stars/Kaiyu-W/VAETracer.svg?logo=github&label=Stars)

- **[Developmental landscape potency]** `[Dynamics]` `[Related]` Measuring developmental information encoded by a dynamical landscape (**PNAS 2026**) [[paper](https://doi.org/10.1073/pnas.2604964123)]

- **[Drug-persistence continuum model]** `[Dynamics]` `[Perturbation]` `[Intervention Design]` `[Related]` Modeling a continuum of drug-induced persistence during targeted cancer therapy (**PNAS 2026**) [[paper](https://doi.org/10.1073/pnas.2617783123)]

- **[scSLIDE]** `[Representation Learning]` `[Dynamics]` `[Tool]` Reconstructing developmental and disease progression with sample-level embeddings (**Cell 2026**) [[paper](https://doi.org/10.1016/j.cell.2026.10.018)] [[preprint](https://doi.org/10.64898/2025.12.10.693462)] [[code](https://github.com/satijalab/seurat)] ![GitHub stars](https://img.shields.io/github/stars/satijalab/seurat.svg?logo=github&label=Stars)

- **[PROFET]** `[Dynamics]` `[Perturbation]` PROFET predicts continuous gene expression dynamics from scRNA-seq data to elucidate heterogeneity of cancer treatment responses (**Cell Systems 2026**) [[paper](https://doi.org/10.1016/j.cels.2026.101710)] [[preprint](https://doi.org/10.1101/2025.06.27.662030)] [[code](https://github.com/HyeminGu/PROFET)] ![GitHub stars](https://img.shields.io/github/stars/HyeminGu/PROFET.svg?logo=github&label=Stars)

- **[ViVAE]** `[Representation Learning]` `[Evaluation & Measurement]` `[Tool]` Interpretable models for scRNA-seq data embedding with multi-scale structure preservation (**Cell Systems 2026**) [[paper](https://doi.org/10.1016/j.cels.2026.101760)] [[preprint](https://doi.org/10.1101/2023.11.23.568428)] [[code](https://github.com/saeyslab/ViVAE)] ![GitHub stars](https://img.shields.io/github/stars/saeyslab/ViVAE.svg?logo=github&label=Stars) [[ViScore](https://github.com/saeyslab/ViScore)]

- **[Cell Potency Methods Review]** `[Review]` `[Dynamics]` Categorization and analysis of 16 computational methods for estimating cell potency from single-cell RNA-seq data (**Cell Systems 2026**) [[paper](https://doi.org/10.1016/j.cels.2026.101762)] [[analysis code and data](https://doi.org/10.5281/zenodo.22785227)]

- **[multiVIB]** `[Multimodal]` `[Representation Learning]` multiVIB: A unified probabilistic contrastive learning framework for atlas-scale integration of single-cell multi-omics data (**Cell Reports Methods 2026**) [[paper](https://doi.org/10.1016/j.crmeth.2026.101664)] [[preprint](https://doi.org/10.1101/2025.11.29.691308)]

- **[scstruc]** `[Gene Regulation]` `[Evaluation & Measurement]` `[Tool]` Causal assessment of Bayesian gene regulatory networks from single-cell transcriptomics (**Cell Reports Methods 2026**) [[paper](https://doi.org/10.1016/j.crmeth.2026.101580)] [[code](https://github.com/noriakis/scstruc)] ![GitHub stars](https://img.shields.io/github/stars/noriakis/scstruc.svg?logo=github&label=Stars)

- **[HSPC scCRISPR Screen]** `[Perturbation]` `[Dataset]` `[Gene Regulation]` Single-cell CRISPR screen maps epigenetic regulators of lineage specification and malignancies in human HSPCs (**Cell Stem Cell 2026**) [[paper](https://doi.org/10.1016/j.stem.2026.09.005)]

- **[CellPatch]** `[Foundation Model]` `[Representation Learning]` CellPatch: a flexible and efficient framework for single-cell foundation models empowered by heuristic gene patching (**Genome Biology 2026**) [[paper](https://doi.org/10.1186/s13059-026-04329-y)] [[preprint](https://doi.org/10.21203/rs.3.rs-7138411/v1)] [[code (project)](https://github.com/HanwenZhu98/CellPatch)] ![GitHub stars](https://img.shields.io/github/stars/HanwenZhu98/CellPatch.svg?logo=github&label=Stars)

- **[ALIAS]** `[Representation Learning]` `[Multimodal]` Adding layers of information to scRNA-seq data using pre-trained language models (**Genome Biology 2026**) [[paper](https://doi.org/10.1186/s13059-026-04353-y)] [[preprint](https://doi.org/10.1101/2025.08.23.671699)] [[code](https://github.com/MariaKrissmer/alias)] ![GitHub stars](https://img.shields.io/github/stars/MariaKrissmer/alias.svg?logo=github&label=Stars)

- **[pLLM Homology Mapping]** `[Representation Learning]` `[Benchmark]` Protein large language model–assisted one-to-one gene homology mapping in cross-species single-cell transcriptome integration (**Genome Research 2026**) [[paper](https://doi.org/10.1101/gr.281566.125)] [[preprint](https://doi.org/10.1101/2025.10.17.683009)]

- **[scPhyloGRN]** `[Gene Regulation]` `[Dynamics]` scPhyloGRN: gene regulatory network inference guided by lineage topology in single-cell developmental data (**Bioinformatics 2026**) [[paper](https://doi.org/10.1093/bioinformatics/btag807)] [[code](https://github.com/Maria0852/scPhyloGRN)] ![GitHub stars](https://img.shields.io/github/stars/Maria0852/scPhyloGRN.svg?logo=github&label=Stars) [[software archive](https://doi.org/10.5281/zenodo.22793831)]

- **[scPriorDiff]** `[Multimodal]` `[Representation Learning]` scPriorDiff: Bridging Single-Cell Modalities through Biological Network Prior-Guided Latent Diffusion (**Bioinformatics 2026**) [[paper](https://doi.org/10.1093/bioinformatics/btag865)]

- **[ProReT]** `[Perturbation]` `[Intervention Design]` `[Representation Learning]` ProReT: Context-dependent transcriptional program spaces for interpretable transcriptomic drug repurposing (**Bioinformatics 2026**) [[paper](https://doi.org/10.1093/bioinformatics/btag866)] [[code](https://github.com/jiazhiren201988/ProReT)] ![GitHub stars](https://img.shields.io/github/stars/jiazhiren201988/ProReT.svg?logo=github&label=Stars)

- **[SAVI]** `[Gene Regulation]` `[Spatial]` `[Multimodal]` `[Dynamics]` Learning spatially varying gene-enhancer interactions from spatial multi-modal data with SAVI (**Bioinformatics 2026**) [[paper](https://doi.org/10.1093/bioinformatics/btag867)] [[code](https://github.com/Shuyang12138/SAVI)] ![GitHub stars](https://img.shields.io/github/stars/Shuyang12138/SAVI.svg?logo=github&label=Stars)

- **[scSAGA]** `[Multimodal]` `[Representation Learning]` scSAGA: Single-cell Sampled Gromov Wasserstein Alignment for Scalable and Memory-efficient Integration of Multi-modal Single Cell Data (**Bioinformatics 2026**) [[paper](https://doi.org/10.1093/bioinformatics/btag883)] [[preprint](https://doi.org/10.64898/2026.03.26.714573)] [[code](https://github.com/AluruLab/scSAGA)] ![GitHub stars](https://img.shields.io/github/stars/AluruLab/scSAGA.svg?logo=github&label=Stars) [[software archive](https://doi.org/10.5281/zenodo.22903413)]

- **[DIGEX-Curve]** `[Perturbation]` DIGEX-Curve: Predicting Drug-Induced Gene Expression Profiles through Continuous Dose-Response Curve Modelling (**Bioinformatics 2026**) [[paper](https://doi.org/10.1093/bioinformatics/btag897)] [[code](https://github.com/GIST-CSBL/DIGEX-Curve)] ![GitHub stars](https://img.shields.io/github/stars/GIST-CSBL/DIGEX-Curve.svg?logo=github&label=Stars)

- **[TRACE]** `[Spatial]` `[Morphology]` `[Multimodal]` TRACE: Topology-Aware Reconstruction through Hierarchical Composition and Expression-Scale Decoupling for Spatial Gene Expression Prediction (**Bioinformatics 2026**) [[paper](https://doi.org/10.1093/bioinformatics/btag907)] [[code](https://github.com/ShineHealing/TRACE)] ![GitHub stars](https://img.shields.io/github/stars/ShineHealing/TRACE.svg?logo=github&label=Stars)

- **[TL-iGeneCombo]** `[Perturbation]` `[Intervention Design]` TL-iGeneCombo: transfer learning for individual sample specific gene combination effect prediction and selection in cancer cells (**Bioinformatics 2026**) [[paper](https://doi.org/10.1093/bioinformatics/btag760)] [[code](https://github.com/BirkanGokbag/TL-iGeneCombo)] ![GitHub stars](https://img.shields.io/github/stars/BirkanGokbag/TL-iGeneCombo.svg?logo=github&label=Stars)

- **[E. coli WCM KO Benchmark]** `[Perturbation]` `[Evaluation & Measurement]` Single-gene knockout analysis in an Escherichia coli whole-cell model reveals medium, temperature, and generational effects on growth (**Briefings in Bioinformatics 2026**) [[paper](https://doi.org/10.1093/bib/bbag344)]

- **[scDRP]** `[Perturbation]` `[Representation Learning]` scDRP: disentangled representation learning for predicting single-cell responses to perturbations and estimating individual treatment effects (**Briefings in Bioinformatics 2026**) [[paper](https://doi.org/10.1093/bib/bbag482)] [[preprint](https://doi.org/10.1101/2025.11.21.689783)] [[code](https://github.com/sjl-sjtu/scDRP)] ![GitHub stars](https://img.shields.io/github/stars/sjl-sjtu/scDRP.svg?logo=github&label=Stars)

- **[MitoLODE]** `[Dynamics]` `[Perturbation]` `[Intervention Design]` `[Virtual Cell]` MitoLODE: a virtual mitochondrion framework with knowledge graph priors for trajectory modeling and mechanistic perturbation analysis (**Briefings in Bioinformatics 2026**) [[paper](https://doi.org/10.1093/bib/bbag536)] [[code](https://github.com/wenhanSong101/MitoLODE)] ![GitHub stars](https://img.shields.io/github/stars/wenhanSong101/MitoLODE.svg?logo=github&label=Stars)

- **[bionSBM]** `[Multimodal]` `[Representation Learning]` Integration of single-cell multi-omic data with graph-based topic modelling (**Briefings in Bioinformatics 2026**) [[paper](https://doi.org/10.1093/bib/bbag608)] [[preprint](https://doi.org/10.64898/2026.02.25.707947)] [[code](https://github.com/gmalagol10/bionsbm)] ![GitHub stars](https://img.shields.io/github/stars/gmalagol10/bionsbm.svg?logo=github&label=Stars)

- **[GLAlign]** `[Multimodal]` `[Representation Learning]` GLAlign integrates single-cell multi-omics data via global manifold and local marker gene alignment (**Briefings in Bioinformatics 2026**) [[paper](https://doi.org/10.1093/bib/bbag633)] [[code](https://github.com/Bateer-Bio/GLAlign)] ![GitHub stars](https://img.shields.io/github/stars/Bateer-Bio/GLAlign.svg?logo=github&label=Stars)

- **[FEV Agentic Bioinformatics]** `[Review]` `[Agent]` `[Evaluation & Measurement]` Evaluating agentic bioinformatics through functionality, evidence, and validation (**Briefings in Bioinformatics 2026**) [[paper](https://doi.org/10.1093/bib/bbag650)] [[code](https://github.com/HySonLab/BioAgent-FEV)] ![GitHub stars](https://img.shields.io/github/stars/HySonLab/BioAgent-FEV.svg?logo=github&label=Stars)

- **[GRaSP]** `[Gene Regulation]` `[Multimodal]` GRaSP: multi-relation gene regulatory network inference from single-cell multi-omics without experimental edge supervision (**Briefings in Bioinformatics 2026**) [[paper](https://doi.org/10.1093/bib/bbag661)] [[code](https://github.com/EdwardCurry/GRaSP)] ![GitHub stars](https://img.shields.io/github/stars/EdwardCurry/GRaSP.svg?logo=github&label=Stars) [[software archive](https://doi.org/10.5281/zenodo.20353444)]

- **[ivcbench]** `[Virtual Cell]` `[Benchmark]` `[Perturbation]` `[Evaluation & Measurement]` Toward immune virtual cells: an immune-aware benchmark of perturbation-prediction generalization (**Briefings in Bioinformatics 2026**) [[paper](https://doi.org/10.1093/bib/bbag664)] [[code](https://github.com/Chan-Hee/ivcbench)] ![GitHub stars](https://img.shields.io/github/stars/Chan-Hee/ivcbench.svg?logo=github&label=Stars) [[software archive](https://doi.org/10.5281/zenodo.20756042)]

- **[NIRD]** `[Gene Regulation]` `[Dynamics]` Inferring large networks with matrix factorization to capture nonlinear dependencies among genes using sparse single-cell profiles (**Briefings in Bioinformatics 2026**) [[paper](https://doi.org/10.1093/bib/bbag673)] [[code](https://github.com/reggenlab/NIRD)] ![GitHub stars](https://img.shields.io/github/stars/reggenlab/NIRD.svg?logo=github&label=Stars)

- **[PRM Downstream Utility]** `[Perturbation]` `[Evaluation & Measurement]` Downstream drug response prediction reveals biological utility of perturbation response models (**Briefings in Bioinformatics 2026**) [[paper](https://doi.org/10.1093/bib/bbag676)] [[code](https://github.com/NiekBrouwer98/drug-response-prediction-with-PRMs-paper)] ![GitHub stars](https://img.shields.io/github/stars/NiekBrouwer98/drug-response-prediction-with-PRMs-paper.svg?logo=github&label=Stars)

- **[TRAFIKK]** `[Perturbation]` TRAFIKK: Systematic prediction and mechanistic interpretation of anticancer drug synergies (**PLOS Computational Biology 2026**) [[paper](https://doi.org/10.1371/journal.pcbi.1014307)] [[preprint](https://doi.org/10.64898/2026.05.08.723755)] [[code](https://github.com/druglogics/trafikk)] ![GitHub stars](https://img.shields.io/github/stars/druglogics/trafikk.svg?logo=github&label=Stars)

- **[MorPhiC Data Resource]** `[Dataset]` `[Perturbation]` The molecular phenotypes of null alleles in cells (MorPhiC) data resource (**Nucleic Acids Research 2026**) [[paper](https://doi.org/10.1093/nar/gkag1238)] [[data portal](https://morphic.bio/data)]

- **[BayesCNet]** `[Gene Regulation]` `[Multimodal]` BayesCNet: Bayesian inference for cell type–specific regulatory networks from single-cell multiome data (**Nucleic Acids Research 2026**) [[paper](https://doi.org/10.1093/nar/gkag1310)] [[preprint](https://doi.org/10.1101/2025.09.11.675686)] [[code](https://github.com/lichen-lab/BayesCNet)] ![GitHub stars](https://img.shields.io/github/stars/lichen-lab/BayesCNet.svg?logo=github&label=Stars)

- **[SNACKKSS]** `[Perturbation]` `[Dataset]` `[Intervention Design]` Transcriptomic data and biomedical literature synergize in finding pharmacologic gene regulators (**Nucleic Acids Research 2026**) [[paper](https://doi.org/10.1093/nar/gkag1188)] [[preprint](https://doi.org/10.64898/2026.03.13.708862)] [[code](https://github.com/coledeisseroth/SNACKKSS)] ![GitHub stars](https://img.shields.io/github/stars/coledeisseroth/SNACKKSS.svg?logo=github&label=Stars)

- **[iGPSC-DB]** `[Dataset]` `[Perturbation]` iGPSC-DB: a comprehensive database for an inferred single-cell genetic perturbation atlas (**Nucleic Acids Research 2026**) [[paper](https://doi.org/10.1093/nar/gkag1079)] [[database](https://bio-bigdata.hrbmu.edu.cn/iGPSC-DB)]

- **[SpatialMuSC]** `[Spatial]` `[Multimodal]` `[Representation Learning]` SpatialMuSC: Spatial Graph-Conditioned Diffusion Refinement for Robust Spatial Multi-Omics Integration (**Bioinformatics 2026**) [[paper](https://doi.org/10.1093/bioinformatics/btag851)] [[code](https://github.com/CSUBioGroup/SpatialMuSC)] ![GitHub stars](https://img.shields.io/github/stars/CSUBioGroup/SpatialMuSC.svg?logo=github&label=Stars)

- **[SPAMO]** `[Spatial]` `[Multimodal]` `[Representation Learning]` SPAMO: Spatial Multi-Omics Integration via Dual-Graph Encoding and Neighborhood-Constrained Cross-Modal Fusion (**Bioinformatics 2026**) [[paper](https://doi.org/10.1093/bioinformatics/btag871)] [[code](https://github.com/ai4nucleome/SPAMO)] ![GitHub stars](https://img.shields.io/github/stars/ai4nucleome/SPAMO.svg?logo=github&label=Stars) [[software archive](https://doi.org/10.5281/zenodo.23411574)]

- **[SpaMEDM]** `[Spatial]` `[Multimodal]` `[Representation Learning]` Identifying multi-omics spatial domains via masked autoencoder and diffusion-based latent regularization with SpaMEDM (**Briefings in Bioinformatics 2026**) [[paper](https://doi.org/10.1093/bib/bbag520)] [[code](https://github.com/Zhouc02/SpaMEDM)] ![GitHub stars](https://img.shields.io/github/stars/Zhouc02/SpaMEDM.svg?logo=github&label=Stars)

- **[CroSP]** `[Spatial]` `[Morphology]` `[Multimodal]` `[Representation Learn