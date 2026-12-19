# Awesome Source‑Free Domain Adaptation (SFDA) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[![Verify citations](https://github.com/PrasannaPulakurthi/really-awesome-sfda/actions/workflows/verify-citations.yml/badge.svg)](https://github.com/PrasannaPulakurthi/really-awesome-sfda/actions/workflows/verify-citations.yml)
[![Link check](https://github.com/PrasannaPulakurthi/really-awesome-sfda/actions/workflows/link-check.yml/badge.svg)](https://github.com/PrasannaPulakurthi/really-awesome-sfda/actions/workflows/link-check.yml)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**Source-free domain adaptation** adapts a model to a new domain using only the
trained source model — no source data, because it is often private, proprietary
or simply too large to ship. This list covers SFDA and its neighbours:
test-time adaptation, open-set and continual variants, federated settings, and
the applications they are actually deployed in.

**Every citation here is machine-verified.** Each pull request resolves the
entry's identifiers against publisher records — arXiv, Crossref, and the
proceedings pages of CVF, PMLR, NeurIPS, AAAI and IJCAI — and checks that the
venue, the year and the linked repository all match what the record says. An
entry nothing can confirm is reported as unverified rather than quietly
accepted. Wrong venues and dead links are the usual failure of a paper list, and
this one is built to catch them.

Papers are listed newest first, tagged with venue and year, and linked to code
wherever it exists.

<!--lint disable awesome-github repo-url -->

## Contents
- [Surveys & Theory](#surveys--theory)
- [Applications](#applications)
  - [Image Classification](#image-classification)
  - [Object Detection](#object-detection)
  - [Semantic Segmentation (2D)](#semantic-segmentation-2d)
  - [Remote Sensing](#remote-sensing)
  - [Landmine Detection](#landmine-detection)
  - [3D / Point Cloud](#3d--point-cloud)
  - [Medical Imaging](#medical-imaging)
  - [Video / Action Recognition](#video--action-recognition)
  - [Person Re-Identification](#person-re-identification)
  - [Face Anti-Spoofing](#face-anti-spoofing)
  - [Facial Expression / Emotion Recognition](#facial-expression--emotion-recognition)
  - [Human Pose Estimation](#human-pose-estimation)
  - [Image Super-Resolution](#image-super-resolution)
  - [Time Series & Signals](#time-series--signals)
  - [Fault Diagnosis & Prognostics](#fault-diagnosis--prognostics)
  - [Speech & Audio](#speech--audio)
  - [Natural Language Processing](#natural-language-processing)
  - [Graphs](#graphs)
  - [Other Applications](#other-applications)
- [Settings & Extensions](#settings--extensions)
  - [Test-Time Adaptation (TTA)](#test-time-adaptation-tta)
  - [Open-Set / Class Distribution Shift](#open-set--class-distribution-shift)
  - [Continual / Class-Incremental SFDA](#continual--class-incremental-sfda)
  - [Multi-Source SFDA](#multi-source-sfda)
  - [Federated SFDA](#federated-sfda)
  - [Active SFDA](#active-sfda)
  - [Cross-Domain Few-Shot](#cross-domain-few-shot)
  - [Cross-Modal SFDA](#cross-modal-sfda)
  - [Foundation Models / VLM-based](#foundation-models--vlm-based)
  - [Noisy Labels in SFDA](#noisy-labels-in-sfda)
  - [Security / Privacy](#security--privacy)
  - [Black-Box Adaptation](#black-box-adaptation)
  - [Related Settings](#related-settings)
- [Datasets & Benchmarks](#datasets--benchmarks)
- [Contribution](#contribution)

Within each section, entries are sorted by year (descending) and then alphabetically by title.

## Surveys & Theory

#### 2026

- CLIP-Powered Domain Generalization and Domain Adaptation: A Comprehensive Survey [`paper`](https://doi.org/10.1109/tpami.2026.3651700) [`arxiv`](https://arxiv.org/abs/2504.14280) `TPAMI'26`
- On the Learnability of Test-Time Adaptation: A Recovery Complexity Perspective [`paper`](https://proceedings.mlr.press/v306/zhou26be.html) [`code`](https://github.com/WNJXYK/TTA-Learnability) `ICML'26` [![Stars](https://img.shields.io/github/stars/WNJXYK/TTA-Learnability?style=social)](https://github.com/WNJXYK/TTA-Learnability)
- Vicinal Gaussian Transform: Rethinking Source-Free Domain Adaptation Through Source-Informed Label Consistency [`paper`](https://doi.org/10.1109/TPAMI.2025.3621631) `TPAMI'26`

#### 2025

- Unraveling the Mysteries of Label Noise in Source-Free Domain Adaptation: Theory and Practice [`paper`](https://doi.org/10.1109/tpami.2025.3536845) [`code`](https://github.com/xugezheng/labelNoiseInSFDA) `TPAMI'25` [![Stars](https://img.shields.io/github/stars/xugezheng/labelNoiseInSFDA?style=social)](https://github.com/xugezheng/labelNoiseInSFDA)

#### 2024

- A Comprehensive Survey on Source-Free Domain Adaptation [`paper`](https://ieeexplore.ieee.org/document/10452835) [`arxiv`](https://arxiv.org/abs/2302.11803) `TPAMI'24`
- Understanding and Improving Source-free Domain Adaptation from a Theoretical Perspective [`paper`](https://openaccess.thecvf.com/content/CVPR2024/html/Mitsuzumi_Understanding_and_Improving_Source-free_Domain_Adaptation_from_a_Theoretical_Perspective_CVPR_2024_paper.html) [`code`](https://github.com/nttcslab/improved_sfda) `CVPR'24` [![Stars](https://img.shields.io/github/stars/nttcslab/improved_sfda?style=social)](https://github.com/nttcslab/improved_sfda)
- Unveiling the Superior Paradigm: A Comparative Study of Source-Free Domain Adaptation and Unsupervised Domain Adaptation [`arxiv`](https://arxiv.org/abs/2411.15844) `arXiv'24`

## Applications

### Image Classification

#### 2026

- A Source-Free Approach for Domain Adaptation via Multiview Image Transformation and Latent Space Consistency [`arxiv`](https://arxiv.org/abs/2601.20284) `arXiv'26`
- Attention Residual Fusion Network with Contrast for Source-Free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2510.22142) `TCSVT'26`
- CCST: Cross-Modal and Consistency-Aware Self-Training for Source-Free Unsupervised Domain Adaptation in Speech Recognition [`paper`](https://ieeexplore.ieee.org/abstract/document/11461841) `ICASSP'26`
- COSMO: Consensus-Driven Shift Modulation for Source-Free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2608.04604) `arXiv'26`
- Discretized Density-Guided Source-Free Domain Adaptation for Regression [`paper`](https://proceedings.mlr.press/v306/xu26i.html) [`code`](https://github.com/xugezheng/MERCI_SFDAR) `ICML'26` [![Stars](https://img.shields.io/github/stars/xugezheng/MERCI_SFDAR?style=social)](https://github.com/xugezheng/MERCI_SFDAR)
- Measure The Feature Universe: Topology-based Pseudo Labeling and Gravity Consistency for Source-Free Domain Adaptation [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/Lee_Measure_The_Feature_Universe_Topology-based_Pseudo_Labeling_and_Gravity_Consistency_CVPR_2026_paper.html) `CVPR'26`
- ME-SFDA: Marginal Exploration with Pyramidal Atkinson-Shiffrin Memory for Source-Free Domain Adaptation [`paper`](https://doi.org/10.1609/aaai.v40i28.39539) `AAAI'26`
- ProCal: Probability Calibration for Neighborhood-Guided Source-Free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2603.18764) `arXiv'26`
- Robust Source-Free Domain Adaptation From Non-Robust Source Models [`paper`](https://doi.org/10.1109/TIP.2026.3661392) `TIP'26`
- SfMamba: Efficient Source-Free Domain Adaptation via Selective Scan Modeling [`arxiv`](https://arxiv.org/abs/2601.08608) `Expert Systems with Applications'26`
- Source-Free Domain Adaptation by Optimizing Batch-Wise Cosine Similarity [`arxiv`](https://arxiv.org/abs/2601.17408) `arXiv'26`
- Source-Free Domain Adaptation via Multi-view Contrastive Learning [`paper`](https://doi.org/10.1007/s11227-026-08460-2) [`arxiv`](https://arxiv.org/abs/2507.03321) `J. Supercomputing'26`
- Target-Oriented Multi-Granular Semantic-Aware Network for Source-Free Domain Adaptation [`paper`](https://doi.org/10.1109/tpami.2026.3729205) `TPAMI'26`

#### 2025

- A Tale of Two Experts: Cooperative Learning for Source-Free Unsupervised Domain Adaptation [`arxiv`](https://arxiv.org/abs/2509.22229) `arXiv'25`
- Adaptive pseudo-label threshold for source-free domain adaptation [`paper`](https://doi.org/10.1007/s00521-024-10697-y) `Neural Computing and Applications'25`
- An Entropy-Based Pseudo-Label Mixup Method for Source-Free Domain Adaptation [`paper`](https://doi.org/10.1007/978-981-97-8490-5_8) `PRCV'25`
- Consistent Assistant Domains Transformer for Source-Free Domain Adaptation [`paper`](https://doi.org/10.1109/TIP.2025.3611799) [`arxiv`](https://arxiv.org/abs/2510.01559) `TIP'25`
- Contrastive prototype source-free adaptation boosted by inherent data structure [`paper`](https://doi.org/10.1007/s10115-025-02385-7) `Knowledge and Information Systems'25`
- Controlled Visual Hallucination via Thalamus-Driven Decoupling Network for Domain Adaptation of Black-Box Predictors [`paper`](https://proceedings.neurips.cc/paper_files/paper/2025/hash/ce406fcba6401cd90cbded79567e2cf5-Abstract-Conference.html) [`code`](https://github.com/ushengvv/CVH-TDN) `NeurIPS'25` [![Stars](https://img.shields.io/github/stars/ushengvv/CVH-TDN?style=social)](https://github.com/ushengvv/CVH-TDN)
- Diffusion-Driven Progressive Target Manipulation for Source-Free Domain Adaptation [`paper`](https://papers.nips.cc/paper_files/paper/2025/hash/9cf6139382f98623d08cc595622f3fb1-Abstract-Conference.html) [`arxiv`](https://arxiv.org/abs/2510.25279) `NeurIPS'25`
- Domain-Division Based Progressive Learning for Source-Free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2607.29202) `TMM'25`
- DUET: Dual-Perspective Pseudo Labeling and Uncertainty-aware Exploration & Exploitation Training for Source-Free Domain Adaptation [`paper`](https://papers.nips.cc/paper_files/paper/2025/hash/6c8dfbbd1ba3e22339e58a336cbed52b-Abstract-Conference.html) `NeurIPS'25`
- Effective dual-region augmentation for reduced reliance on large amounts of labeled data (2025) [`paper`](https://doi.org/10.1117/12.3058627) [`arxiv`](https://arxiv.org/abs/2504.13077) [`code`](https://github.com/PrasannaPulakurthi/Foreground-Background-Augmentation) [![Stars](https://img.shields.io/github/stars/PrasannaPulakurthi/Foreground-Background-Augmentation?style=social)](https://github.com/PrasannaPulakurthi/Foreground-Background-Augmentation)
- Energy-Based Pseudo-Label Refining for Source-free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2504.16692) [`code`](https://github.com/Sthen111/EBPR) `Pattern Recognition Letters'25` [![Stars](https://img.shields.io/github/stars/Sthen111/EBPR?style=social)](https://github.com/Sthen111/EBPR)
- Exploring Relational Knowledge for Source-Free Domain Adaptation [`paper`](https://doi.org/10.1109/tcsvt.2024.3484761) `TCSVT'25`
- Fuzzy Domain Adaptation From Heterogeneous Source Teacher Models [`paper`](https://doi.org/10.1109/tfuzz.2025.3541001) `IEEE Transactions on Fuzzy Systems'25`
- General Class-Balanced Multicentric Dynamic Prototype Pseudo-Labeling for Source-Free Domain Adaptation [`paper`](https://doi.org/10.1007/s11263-024-02335-w) `IJCV'25`
- Grad-CL: Source Free Domain Adaptation with Gradient Guided Feature Disalignment [`arxiv`](https://arxiv.org/abs/2509.10134) `BMVC'25`
- Incorporating Pre-training Data Matters in Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1109/tpami.2025.3572963) [`arxiv`](https://arxiv.org/abs/2308.03097) `TPAMI'25`
- Intrinsic Consistency Preservation With Adaptively Reliable Samples for Source-Free Domain Adaptation [`paper`](https://doi.org/10.1109/tnnls.2024.3362948) [`code`](https://github.com/CFM-MSG/Code_ICPR) `TNNLS'25` [![Stars](https://img.shields.io/github/stars/CFM-MSG/Code_ICPR?style=social)](https://github.com/CFM-MSG/Code_ICPR)
- Label Calibration in Source Free Domain Adaptation [`paper`](https://openaccess.thecvf.com/content/WACV2025/html/Rai_Label_Calibration_in_Source_Free_Domain_Adaptation_WACV_2025_paper.html) [`arxiv`](https://arxiv.org/abs/2501.07072) `WACV'25`
- Leveraging Frozen Batch Normalization for Co-Training in Source-Free Domain Adaptation [`paper`](https://proceedings.mlr.press/v258/deng25c.html) [`code`](https://github.com/SJTU-dxw/BN-SFDA) `AISTATS'25` [![Stars](https://img.shields.io/github/stars/SJTU-dxw/BN-SFDA?style=social)](https://github.com/SJTU-dxw/BN-SFDA)
- Model adaptation via credible local context representation [`paper`](https://doi.org/10.1049/cit2.12228) `CAAI Transactions on Intelligence Technology'25`
- Optimized Category Relation and category individuation for source-free domain adaptation [`paper`](https://doi.org/10.1016/j.neucom.2025.130465) `Neurocomputing'25`
- Overcoming learning bias via Prototypical Feature Compensation for source-free domain adaptation [`paper`](https://doi.org/10.1016/j.patcog.2024.111025) `Pattern Recognition'25`
- Proxy Denoising for Source-Free Domain Adaptation [`paper`](https://openreview.net/forum?id=FIj9IEPCKr) [`arxiv`](https://arxiv.org/abs/2406.01658) `ICLR'25`
- Real-World Coarse to Fine-Grained Source-Free Multidomain Adaptation [`paper`](https://doi.org/10.1007/978-3-031-78122-3_29) `ICPR'25`
- Revisiting Source-Free Domain Adaptation: a New Perspective via Uncertainty Control [`paper`](https://iclr.cc/virtual/2025/poster/28386) [`code`](https://github.com/xugezheng/UCon_SFDA) `ICLR'25` [![Stars](https://img.shields.io/github/stars/xugezheng/UCon_SFDA?style=social)](https://github.com/xugezheng/UCon_SFDA)
- Revisiting Source-Free Domain Adaptation: Insights into Representativeness, Generalization, and Variety [`paper`](https://openaccess.thecvf.com/content/CVPR2025/html/Zhu_Revisiting_Source-Free_Domain_Adaptation_Insights_into_Representativeness_Generalization_and_Variety_CVPR_2025_paper.html) `CVPR'25`
- RrED: Black-box Unsupervised Domain Adaptation via Rectifying-reasoning Errors of Diffusion [`paper`](https://proceedings.neurips.cc/paper_files/paper/2025/hash/d6520fa7f71dc8e09ed5939a60a64218-Abstract-Conference.html) `NeurIPS'25`
- Shuffle PatchMix Augmentation with Confidence-Margin Weighted Pseudo-Labels for Enhanced Source-Free Domain Adaptation [`paper`](https://ieeexplore.ieee.org/document/11084606) [`arxiv`](https://arxiv.org/abs/2505.24216) [`code`](https://github.com/PrasannaPulakurthi/SPM) `ICIP'25` [![Stars](https://img.shields.io/github/stars/PrasannaPulakurthi/SPM?style=social)](https://github.com/PrasannaPulakurthi/SPM)
- Source-free Domain Adaptation Requires Penalized Diversity [`paper`](https://doi.org/10.1007/s10994-025-06863-5) [`arxiv`](https://arxiv.org/abs/2304.02798) `Machine Learning'25`
- Source-Free Unsupervised Domain Adaptation through Trust-Guided Partitioning and Worst-Case Aligning [`paper`](https://doi.org/10.1016/j.knosys.2025.113493) `Knowledge-Based Systems'25`
- What Has Been Overlooked in Contrastive Source-Free Domain Adaptation: Leveraging Source-Informed Latent Augmentation within Neighborhood Context [`arxiv`](https://arxiv.org/abs/2412.14301) `ICLR'25`

#### 2024

- Aligning Non-Causal Factors for Transformer-Based Source-Free Domain Adaptation [`paper`](https://openaccess.thecvf.com/content/WACV2024/html/Sanyal_Aligning_Non-Causal_Factors_for_Transformer-Based_Source-Free_Domain_Adaptation_WACV_2024_paper.html) `WACV'24`
- Consistency regularization-based mutual alignment for source-free domain adaptation [`paper`](https://doi.org/10.1016/j.eswa.2023.122577) `Expert Systems with Applications'24`
- Cross-domain knowledge collaboration for blending-target domain adaptation [`paper`](https://doi.org/10.1016/j.ipm.2024.103730) `Information Processing & Management'24`
- DCL: Dipolar Confidence Learning for Source-Free Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1109/tcsvt.2023.3332353) `TCSVT'24`
- Direct Distillation between Different Domains [`arxiv`](https://arxiv.org/abs/2401.06826) `arXiv'24`
- Discriminative Pattern Calibration Mechanism for Source-Free Domain Adaptation [`paper`](https://openaccess.thecvf.com/content/CVPR2024/html/Xia_Discriminative_Pattern_Calibration_Mechanism_for_Source-Free_Domain_Adaptation_CVPR_2024_paper.html) `CVPR'24`
- Dual Classifier Adaptation: Source-Free UDA via Adaptive Pseudo-Labels Learning [`paper`](https://doi.org/10.1007/s11063-024-11627-8) [`code`](https://github.com/MALA-NJUPT/DCA) `Neural Processing Letters'24` [![Stars](https://img.shields.io/github/stars/MALA-NJUPT/DCA?style=social)](https://github.com/MALA-NJUPT/DCA)
- EIANet: A Novel Domain Adaptation Approach to Maximize Class Distinction with Neural Collapse Principles [`arxiv`](https://arxiv.org/abs/2407.16189) [`code`](https://github.com/zichengpan/EIANet) `arXiv'24` [![Stars](https://img.shields.io/github/stars/zichengpan/EIANet?style=social)](https://github.com/zichengpan/EIANet)
- Evidential Graph Contrastive Alignment for Source-Free Blending-Target Domain Adaptation [`arxiv`](https://arxiv.org/abs/2408.07527) `arXiv'24`
- Exploiting multi-level consistency learning for source-free domain adaptation [`paper`](https://doi.org/10.1007/s00530-024-01444-3) [`code`](https://github.com/zzj94/MLCL) `Multimedia Systems'24` [![Stars](https://img.shields.io/github/stars/zzj94/MLCL?style=social)](https://github.com/zzj94/MLCL)
- Feed-Forward Latent Domain Adaptation [`paper`](https://openaccess.thecvf.com/content/WACV2024/html/Bohdal_Feed-Forward_Latent_Domain_Adaptation_WACV_2024_paper.html) `WACV'24`
- GALA: Graph Diffusion-based Alignment with Jigsaw for Source-free Domain Adaptation [`paper`](https://ieeexplore.ieee.org/document/10561561) `TPAMI'24`
- Generation, augmentation, and alignment: A pseudo-source domain based method for source-free domain adaptation [`paper`](https://doi.org/10.1007/s10994-023-06432-8) [`arxiv`](https://arxiv.org/abs/2109.04015) `Machine Learning'24`
- Generation, division and training: A promising method for source-free unsupervised domain adaptation [`paper`](https://doi.org/10.1016/j.neunet.2024.106142) `Neural Networks'24`
- Global self-sustaining and local inheritance for source-free unsupervised domain adaptation [`paper`](https://doi.org/10.1016/j.patcog.2024.110679) `Pattern Recognition'24`
- Hierarchical Unsupervised Relation Distillation for Source-Free Domain Adaptation [`paper`](https://eccv.ecva.net/virtual/2024/poster/1198) `ECCV'24`
- High-order Neighborhoods Know More: HyperGraph Learning Meets Source-free Unsupervised Domain Adaptation [`arxiv`](https://arxiv.org/abs/2405.06916) `arXiv'24`
- Is user feedback always informative? Retrieval Latent Defending for Semi-Supervised Domain Adaptation without Source Data [`paper`](https://doi.org/10.1007/978-3-031-72698-9_5) [`arxiv`](https://arxiv.org/abs/2407.15383) `ECCV'24`
- Key Design Choices in Source-Free Unsupervised Domain Adaptation: An In-depth Empirical Analysis [`arxiv`](https://arxiv.org/abs/2402.16090) `arXiv'24`
- Learning Invariant Representation with Consistency and Diversity for Semi-supervised Source Hypothesis Transfer [`paper`](https://doi.org/10.1109/icassp48485.2024.10446948) [`arxiv`](https://arxiv.org/abs/2107.03008) [`code`](https://github.com/Wang-Xiaodong1899/SSHT) `ICASSP'24` [![Stars](https://img.shields.io/github/stars/Wang-Xiaodong1899/SSHT?style=social)](https://github.com/Wang-Xiaodong1899/SSHT)
- Making the best of what we have: Novel strategies for training neural networks under restricted labeling information [`paper`](https://keep.lib.asu.edu/items/193841) `PhD Thesis'24`
- Neighborhood-Aware Mutual Information Maximization for Source-Free Domain Adaptation [`paper`](https://doi.org/10.1109/tmm.2024.3394971) `TMM'24`
- One Fits Many: Class Confusion Loss for Versatile Domain Adaptation [`paper`](https://doi.org/10.1109/tpami.2024.3392565) [`code`](https://github.com/thuml/Transfer-Learning-Library) `TPAMI'24` [![Stars](https://img.shields.io/github/stars/thuml/Transfer-Learning-Library?style=social)](https://github.com/thuml/Transfer-Learning-Library)
- Progressive Source-Aware Transformer for Generalized Source-Free Domain Adaptation [`paper`](https://doi.org/10.1109/tmm.2023.3321421) `TMM'24`
- Pseudo-label refinement via hierarchical contrastive learning for source-free unsupervised domain adaptation [`paper`](https://doi.org/10.1016/j.patrec.2024.10.006) `Pattern Recognition Letters'24`
- Rectifying self-training with neighborhood consistency and proximity for source-free domain adaptation [`paper`](https://doi.org/10.1016/j.neucom.2024.128425) `Neurocomputing'24`
- Rethinking confidence scores for source-free unsupervised domain adaptation [`paper`](https://doi.org/10.1007/s00521-024-09867-9) `Neural Computing and Applications'24`
- Robot Vision over CosGANs to Enhance Performance with Source-Free Domain Adaptation Using Advanced Loss Function [`paper`](https://doi.org/10.32604/iasc.2024.055074) `Intelligent Automation & Soft Computing'24`
- Semisupervised Transfer Boosting (SS-TrBoosting) [`paper`](https://doi.org/10.1109/tai.2024.3350543) `TAI'24`
- SF(DA)²: Source-free Domain Adaptation Through the Lens of Data Augmentation [`paper`](https://openreview.net/pdf?id=kUCgHbmO11) [`arxiv`](https://arxiv.org/abs/2312.08566) [`code`](https://github.com/shinyflight/SFDA2) `ICLR'24` [![Stars](https://img.shields.io/github/stars/shinyflight/SFDA2?style=social)](https://github.com/shinyflight/SFDA2)
- SFDA with Diffusion-Guided Source Data Generation [`paper`](https://arxiv.org/abs/2402.04929) `arXiv'24`
- Shift happens: How can machine learning systems be best prepared? [`paper`](https://era.ed.ac.uk/handle/1842/41628) `PhD Thesis'24`
- Source bias reduction for source-free domain adaptation [`paper`](https://doi.org/10.1007/s11760-024-03200-6) `Signal, Image and Video Processing'24`
- Source Free Domain Adaptation via Adapting to the Enhanced Style [`paper`](https://doi.org/10.1109/cscwd61410.2024.10580674) `CSCWD'24`
- Source-free domain adaptation via dynamic pseudo labeling and Self-supervision [`paper`](https://doi.org/10.1016/j.patcog.2024.110793) [`code`](https://github.com/meowpass/DPLS) `Pattern Recognition'24` [![Stars](https://img.shields.io/github/stars/meowpass/DPLS?style=social)](https://github.com/meowpass/DPLS)
- Source-free domain adaptation with Class Prototype Discovery [`paper`](https://doi.org/10.1016/j.patcog.2023.109974) `Pattern Recognition'24`
- Source-free domain adaptation with unrestricted source hypothesis [`paper`](https://doi.org/10.1016/j.patcog.2023.110246) [`code`](https://github.com/tiggers23/SFADA-main) `Pattern Recognition'24` [![Stars](https://img.shields.io/github/stars/tiggers23/SFADA-main?style=social)](https://github.com/tiggers23/SFADA-main)
- Source-Free Unsupervised Domain Adaptation with Hypothesis Consolidation of Prediction Rationale [`arxiv`](https://arxiv.org/abs/2402.01157) [`code`](https://github.com/GANPerf/HCPR) `arXiv'24` [![Stars](https://img.shields.io/github/stars/GANPerf/HCPR?style=social)](https://github.com/GANPerf/HCPR)
- Towards regression-free and source-free online domain adaptation [`paper`](https://mspace.lib.umanitoba.ca/items/d9190005-e89a-4b46-b2de-f12042436094) `Master Thesis'24`
- Towards Trustworthy Unsupervised Domain Adaptation: A Representation Learning Perspective for Enhancing Robustness, Discrimination, and Generalization [`arxiv`](https://arxiv.org/abs/2406.13180) `arXiv'24`
- Trust And Balance: Few Trusted Samples Pseudo-Labeling and Temperature Scaled Loss for Effective Source-Free Unsupervised Domain Adaptation [`arxiv`](https://arxiv.org/abs/2409.00741) `arXiv'24`
- Uncertainty-Aware Pseudo-Label Filtering for Source-Free Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1016/j.neucom.2023.127190) [`arxiv`](https://arxiv.org/abs/2403.11256) [`code`](https://github.com/chenxi52/UPA) `Neurocomputing'24` [![Stars](https://img.shields.io/github/stars/chenxi52/UPA?style=social)](https://github.com/chenxi52/UPA)
- Unified multi-level neighbor clustering for Source-Free Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1016/j.patcog.2024.110533) `Pattern Recognition'24`
- Unified Source-Free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2403.07601) [`code`](https://github.com/tntek/source-free-domain-adaptation) `arXiv'24` [![Stars](https://img.shields.io/github/stars/tntek/source-free-domain-adaptation?style=social)](https://github.com/tntek/source-free-domain-adaptation)
- Unleashing Knowledge Potential of Source Hypothesis for Source-Free Domain Adaptation [`paper`](https://doi.org/10.1109/tmm.2023.3333190) `TMM'24`
- Visually Source-Free Domain Adaptation via Adversarial Style Matching [`paper`](https://ieeexplore.ieee.org/document/10410236) `TIP'24`

#### 2023

- A source-free unsupervised domain adaptation method based on feature consistency [`paper`](https://doi.org/10.1117/12.2666906) `IWAIT'23`
- Chaos to Order: A Label Propagation Perspective on Source-Free Domain Adaptation [`paper`](https://doi.org/10.1145/3581783.3613821) `ACM MM'23`
- Class Relationship Embedded Learning for Source-Free Unsupervised Domain Adaptation [`paper`](https://openaccess.thecvf.com/content/CVPR2023/html/Zhang_Class_Relationship_Embedded_Learning_for_Source-Free_Unsupervised_Domain_Adaptation_CVPR_2023_paper.html) [`code`](https://github.com/zhyx12/CRCo) `CVPR'23` [![Stars](https://img.shields.io/github/stars/zhyx12/CRCo?style=social)](https://github.com/zhyx12/CRCo)
- CODA: Generalizing to Open and Unseen Domains with Compaction and Disambiguation [`paper`](https://doi.org/10.52202/075280-0560) [`code`](https://github.com/yuan-yin/CoDA) `NeurIPS'23` [![Stars](https://img.shields.io/github/stars/yuan-yin/CoDA?style=social)](https://github.com/yuan-yin/CoDA)
- CoNMix for Source-free Single and Multi-target Domain Adaptation [`paper`](https://doi.org/10.1109/wacv56688.2023.00416) [`arxiv`](https://arxiv.org/abs/2211.03876) [`code`](https://github.com/vcl-iisc/CoNMix) `WACV'23` [![Stars](https://img.shields.io/github/stars/vcl-iisc/CoNMix?style=social)](https://github.com/vcl-iisc/CoNMix)
- Consistency Regularization for Generalizable Source-free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2308.01587) `ICCV Workshops'23`
- Contrast and Clustering: Learning Neighborhood Pair Representation for Source-free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2301.13428) [`code`](https://github.com/yukilulu/CaC) `arXiv'23` [![Stars](https://img.shields.io/github/stars/yukilulu/CaC?style=social)](https://github.com/yukilulu/CaC)
- Cross-Inferential Networks for Source-free Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1109/icip49359.2023.10222707) [`arxiv`](https://arxiv.org/abs/2306.16957) `ICIP'23`
- C-SFDA: A Curriculum Learning Aided Self-Training Framework for Efficient Source Free Domain Adaptation [`paper`](https://doi.org/10.1109/cvpr52729.2023.02310) `CVPR'23`
- Curriculum Guided Domain Adaptation in the Dark [`arxiv`](https://arxiv.org/abs/2308.00956) `arXiv'23`
- DandelionNet: Domain Composition with Instance Adaptive Classification for Domain Generalization [`paper`](https://openaccess.thecvf.com/content/ICCV2023/html/Hu_DandelionNet_Domain_Composition_with_Instance_Adaptive_Classification_for_Domain_Generalization_ICCV_2023_paper.html) `ICCV'23`
- Do Machine Learning Models Learn Statistical Rules Inferred from Data? [`paper`](https://openreview.net/forum?id=CtKKqTZFuV) [`arxiv`](https://arxiv.org/abs/2303.01433) `ICML'23`
- Domain-Specificity Inducing Transformers for Source-Free Domain Adaptation (DSiT) [`arxiv`](https://arxiv.org/abs/2308.14023) `ICCV'23`
- Feature Alignment by Uncertainty and Self-Training for Source-Free Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1016/j.neunet.2023.02.009) [`arxiv`](https://arxiv.org/abs/2208.14888) `Neural Networks'23`
- Generative Alignment of Posterior Probabilities for Source-Free Domain Adaptation [`paper`](https://openaccess.thecvf.com/content/WACV2023/html/Chhabra_Generative_Alignment_of_Posterior_Probabilities_for_Source-Free_Domain_Adaptation_WACV_2023_paper.html) `WACV'23`
- Guiding Pseudo-Labels with Uncertainty Estimation for Source-Free Unsupervised Domain Adaptation (PLUE) [`paper`](https://openaccess.thecvf.com/content/CVPR2023/html/Litrico_Guiding_Pseudo-Labels_With_Uncertainty_Estimation_for_Source-Free_Unsupervised_Domain_Adaptation_CVPR_2023_paper.html) `CVPR'23`
- Imbalance-Agnostic Source-Free Domain Adaptation via Avatar Prototype Alignment [`arxiv`](https://arxiv.org/abs/2305.12649) `arXiv'23`
- Improving Source-Free Target Adaptation with Vision Transformers Leveraging Domain Representation Images [`arxiv`](https://arxiv.org/abs/2311.12589) `arXiv'23`
- Key Design Choices for Double-Transfer in Source-Free Unsupervised Domain Adaptation [`arxiv`](https://arxiv.org/abs/2302.05379) `arXiv'23`
- Nasty-SFDA: Source Free Domain Adaptation from a Nasty Model [`paper`](https://doi.org/10.1109/icassp49357.2023.10094977) `ICASSP'23`
- On the Importance of Attention and Augmentations for Hypothesis Transfer in Domain Adaptation and Generalization [`paper`](https://doi.org/10.3390/s23208409) `Sensors'23`
- ProxyMix: Proxy-based Mixup Training with Label Refinery for Source-Free Domain Adaptation [`paper`](https://doi.org/10.1016/j.neunet.2023.08.005) [`arxiv`](https://arxiv.org/abs/2205.14566) [`code`](https://github.com/YuheD/ProxyMix) `Neural Networks'23` [![Stars](https://img.shields.io/github/stars/YuheD/ProxyMix?style=social)](https://github.com/YuheD/ProxyMix)
- Rethinking the Role of Pre-Trained Networks in Source-Free Domain Adaptation [`paper`](https://openaccess.thecvf.com/content/ICCV2023/html/Zhang_Rethinking_the_Role_of_Pre-Trained_Networks_in_Source-Free_Domain_Adaptation_ICCV_2023_paper.html) `ICCV'23`
- Robust self-supervised learning for source-free domain adaptation [`paper`](https://doi.org/10.1007/s11760-022-02457-z) `Signal, Image and Video Processing'23`
- Self-training solutions for the ICCV 2023 GeoNet Challenge [`arxiv`](https://arxiv.org/abs/2311.16843) `ICCV'23`
- Self-training transformer for source-free domain adaptation [`paper`](https://doi.org/10.1007/s10489-022-04364-9) [`code`](https://github.com/ygjwd12345/TransDA) `Applied Intelligence'23` [![Stars](https://img.shields.io/github/stars/ygjwd12345/TransDA?style=social)](https://github.com/ygjwd12345/TransDA)
- Semi-Supervised Generalized Source-Free Domain Adaptation (SSG-SFDA) [`paper`](https://doi.org/10.1109/ijcnn54540.2023.10191761) `IJCNN'23`
- SIDE: Self-supervised Intermediate Domain Exploration for Source-free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2310.08928) [`code`](https://github.com/se111/SIDE) `arXiv'23` [![Stars](https://img.shields.io/github/stars/se111/SIDE?style=social)](https://github.com/se111/SIDE)
- Source Free Domain Adaptation Based on Latent Dirichlet Allocation [`paper`](https://doi.org/10.1109/iccwamtip60502.2023.10387035) `ICCWAMTIP'23`
- Source-Free Domain Adaptation via Target Prediction Distribution Searching (TPDS) [`paper`](https://link.springer.com/article/10.1007/s11263-023-01892-w) `IJCV'23`
- Source-Free Multidomain Adaptation With Fuzzy Rule-Based Deep Neural Networks [`paper`](https://doi.org/10.1109/tfuzz.2023.3276978) `IEEE Transactions on Fuzzy Systems'23`
- Source-free semi-supervised domain adaptation via progressive Mixup [`paper`](https://doi.org/10.1016/j.knosys.2022.110208) `Knowledge-Based Systems'23`
- Source-free unsupervised domain adaptation via bi-classifier confidence score weighting [`paper`](https://doi.org/10.1016/j.compeleceng.2023.108927) `Computers and Electrical Engineering'23`
- Source-free Unsupervised Domain Adaptation with Trusted Pseudo Samples [`paper`](https://doi.org/10.1145/3570510) `ACM Transactions on Intelligent Systems and Technology'23`
- Teacher–Student Mutual Learning for efficient source-free unsupervised domain adaptation [`paper`](https://doi.org/10.1016/j.knosys.2022.110204) `Knowledge-Based Systems'23`
- Transcending Domains through Text-to-Image Diffusion: A Source-Free Approach to Domain Adaptation [`arxiv`](https://arxiv.org/abs/2310.01701) `arXiv'23`
- Trust your Good Friends: Source-free Domain Adaptation by Reciprocal Neighborhood Clustering [`paper`](https://doi.org/10.1109/tpami.2023.3310791) [`arxiv`](https://arxiv.org/abs/2309.00528) `TPAMI'23`
- Two-stage structural information enhancement for source-free domain adaptation [`paper`](https://doi.org/10.1007/s00138-023-01472-5) `Machine Vision and Applications'23`
- UC-SFDA: Source-free domain adaptation via uncertainty prediction and evidence-based contrastive learning [`paper`](https://doi.org/10.1016/j.knosys.2023.110728) [`code`](https://github.com/oolown/UC-SFDA) `Knowledge-Based Systems'23` [![Stars](https://img.shields.io/github/stars/oolown/UC-SFDA?style=social)](https://github.com/oolown/UC-SFDA)
- Uncertainty-Induced Transferability Representation for Source-Free Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1109/tip.2023.3258753) [`arxiv`](https://arxiv.org/abs/2208.13986) [`code`](https://github.com/SPIresearch/UTR) `TIP'23` [![Stars](https://img.shields.io/github/stars/SPIresearch/UTR?style=social)](https://github.com/SPIresearch/UTR)
- Upcycling Models under Domain and Category Shift [`paper`](https://doi.org/10.1109/cvpr52729.2023.01917) [`arxiv`](https://arxiv.org/abs/2303.07110) [`code`](https://github.com/ispc-lab/GLC) `CVPR'23` [![Stars](https://img.shields.io/github/stars/ispc-lab/GLC?style=social)](https://github.com/ispc-lab/GLC)

#### 2022

- Adaptive Contrastive Learning with Label Consistency for Source Data Free Unsupervised Domain Adaptation [`paper`](https://pmc.ncbi.nlm.nih.gov/articles/PMC9185254/) `Sensors'22`
- Attracting and Dispersing: A Simple Approach for Source-free Domain Adaptation (AaD) [`arxiv`](https://arxiv.org/abs/2205.04183) [`code`](https://github.com/Albert0147/AaD_SFDA) `NeurIPS'22` [![Stars](https://img.shields.io/github/stars/Albert0147/AaD_SFDA?style=social)](https://github.com/Albert0147/AaD_SFDA)
- Balancing Discriminability and Transferability for Source-Free Domain Adaptation [`paper`](https://proceedings.mlr.press/v162/kundu22a.html) `ICML'22`
- BMD: A General Class-Balanced Multicentric Dynamic Prototype Strategy for Source-Free Domain Adaptation [`paper`](https://doi.org/10.1007/978-3-031-19830-4_10) [`code`](https://github.com/ispc-lab/BMD) `ECCV'22` [![Stars](https://img.shields.io/github/stars/ispc-lab/BMD?style=social)](https://github.com/ispc-lab/BMD)
- Boosting Source-free Domain Adaptation via Confidence-based Subsets Feature Alignment [`paper`](https://doi.org/10.1109/icpr56361.2022.9956719) `ICPR'22`
- Concurrent Subsidiary Supervision for Unsupervised Source-Free Domain Adaptation [`paper`](https://doi.org/10.1007/978-3-031-20056-4_11) [`code`](https://github.com/val-iisc/StickerDA) `ECCV'22` [![Stars](https://img.shields.io/github/stars/val-iisc/StickerDA?style=social)](https://github.com/val-iisc/StickerDA)
- Confidence Score for Source-Free Unsupervised Domain Adaptation (CoWA) [`paper`](https://proceedings.mlr.press/v162/lee22c.html) `ICML'22`
- Context-guided entropy minimization for semi-supervised domain adaptation [`paper`](https://doi.org/10.1016/j.neunet.2022.07.011) [`code`](https://github.com/NingMa-AI/DEEM) `Neural Networks'22` [![Stars](https://img.shields.io/github/stars/NingMa-AI/DEEM?style=social)](https://github.com/NingMa-AI/DEEM)
- Denoised Maximum Classiﬁer Discrepancy for Source-Free Unsupervised Domain Adaptation [`paper`](https://ojs.aaai.org/index.php/AAAI/article/view/19925) `AAAI'22`
- Divide and Contrast: Source-free Domain Adaptation via Adaptive Contrastive Learning (DaC) [`arxiv`](https://arxiv.org/abs/2211.06612) [`code`](https://github.com/ZyeZhang/DaC) `NeurIPS'22` [![Stars](https://img.shields.io/github/stars/ZyeZhang/DaC?style=social)](https://github.com/ZyeZhang/DaC)
- Domain adaptation based on source category prototypes [`paper`](https://doi.org/10.1007/s00521-022-07601-x) `Neural Computing and Applications'22`
- Domain Gap Estimation for Source Free Unsupervised Domain Adaptation with Many Classifiers [`arxiv`](https://arxiv.org/abs/2207.05785) [`code`](https://github.com/hejunzz/damc) `arXiv'22` [![Stars](https://img.shields.io/github/stars/hejunzz/damc?style=social)](https://github.com/hejunzz/damc)
- Dual Moving Average Pseudo-Labeling for Source-Free Inductive Domain Adaptation [`arxiv`](https://arxiv.org/abs/2212.08187) [`code`](https://github.com/cnyanhao/dmapl) `BMVC'22` [![Stars](https://img.shields.io/github/stars/cnyanhao/dmapl?style=social)](https://github.com/cnyanhao/dmapl)
- Exploring Domain-Invariant Parameters for Source Free Domain Adaptation [`paper`](https://openaccess.thecvf.com/content/CVPR2022/html/Wang_Exploring_Domain-Invariant_Parameters_for_Source_Free_Domain_Adaptation_CVPR_2022_paper.html) `CVPR'22`
- Feed-Forward Source-Free Domain Adaptation via Class Prototypes [`arxiv`](https://arxiv.org/abs/2307.10787) `ECCV Workshops'22`
- Jacobian Norm for Unsupervised Source-Free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2204.03467) `arXiv'22`
- Model Adaptation: Historical Contrastive Learning for Unsupervised Domain Adaptation without Source Data (HCL) [`arxiv`](https://arxiv.org/abs/2110.03374) `NeurIPS'22`
- Model-Induced Generalization Error Bound for Information-Theoretic Representation Learning in Source-Data-Free Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1109/tip.2021.3130530) `TIP'22`
- Polycentric Clustering and Structural Regularization for Source-free Unsupervised Domain Adaptation [`arxiv`](https://arxiv.org/abs/2210.07463) [`code`](https://github.com/Gxinuu/PCSR) `arXiv'22` [![Stars](https://img.shields.io/github/stars/Gxinuu/PCSR?style=social)](https://github.com/Gxinuu/PCSR)
- Prior Knowledge Guided Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1007/978-3-031-19827-4_37) [`code`](https://github.com/tsun/KUDA) `ECCV'22` [![Stars](https://img.shields.io/github/stars/tsun/KUDA?style=social)](https://github.com/tsun/KUDA)
- Reconciling a Centroid-Hypothesis Conflict in Source-Free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2212.03795) [`code`](https://github.com/ssi-research/SFDA-RCHC) `arXiv'22` [![Stars](https://img.shields.io/github/stars/ssi-research/SFDA-RCHC?style=social)](https://github.com/ssi-research/SFDA-RCHC)
- Semantic Consistency Learning on Manifold for Source Data-Free Unsupervised Domain Adaptation (SCLM) [`paper`](https://www.sciencedirect.com/science/article/pii/S0893608022001897) `Neural Networks'22`
- Source-Free Adaptation to Measurement Shift via Bottom-Up Feature Restoration [`arxiv`](https://arxiv.org/abs/2107.05446) [`code`](https://github.com/cianeastwood/bufr) `ICLR'22` [![Stars](https://img.shields.io/github/stars/cianeastwood/bufr?style=social)](https://github.com/cianeastwood/bufr)
- Source-Free Domain Adaptation via Distribution Estimation (SFDA-DE) [`arxiv`](https://arxiv.org/abs/2204.11257) `CVPR'22`
- Source-Free Implicit Semantic Augmentation for Domain Adaptation [`paper`](https://doi.org/10.1007/978-3-031-20865-2_2) `PRICAI'22`
- Source-Free Multi-Domain Adaptation with Generally Auxiliary Model Training [`paper`](https://doi.org/10.1109/ijcnn55064.2022.9892718) `IJCNN'22`
- Source-Free Unsupervised Domain Adaptation in Imbalanced Datasets [`paper`](https://doi.org/10.1109/dsit55514.2022.9943839) [`code`](https://github.com/zju-SWJ/DEB) `DSIT'22` [![Stars](https://img.shields.io/github/stars/zju-SWJ/DEB?style=social)](https://github.com/zju-SWJ/DEB)
- Source-Free Unsupervised Domain Adaptation via Denoising Mutual Learning [`paper`](https://doi.org/10.1109/iccwamtip56608.2022.10016534) `ICCWAMTIP'22`
- Source-free unsupervised domain adaptation with maintaining model balance and diversity [`paper`](https://doi.org/10.1016/j.compeleceng.2022.108408) `Computers and Electrical Engineering'22`
- SS8: Source Data-free Domain Adaptation via Deep Clustering with Weighted Self-labelling [`paper`](https://doi.org/10.1109/icnsc55942.2022.10004109) `ICNSC'22`
- Uncertainty-guided Source-free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2208.07591) [`code`](https://github.com/roysubhankar/uncertainty-sfda) `ECCV'22` [![Stars](https://img.shields.io/github/stars/roysubhankar/uncertainty-sfda?style=social)](https://github.com/roysubhankar/uncertainty-sfda)
- Unsupervised Robust Domain Adaptation Without Source Data [`paper`](https://openaccess.thecvf.com/content/WACV2022/html/Agarwal_Unsupervised_Robust_Domain_Adaptation_Without_Source_Data_WACV_2022_paper.html) `WACV'22`
- Variational Model Perturbation for Source-Free Domain Adaptation (VMP) [`arxiv`](https://arxiv.org/abs/2210.10378) `NeurIPS'22`
- VDM-DA: Virtual Domain Modeling for Source Data-Free Domain Adaptation [`paper`](https://doi.org/10.1109/tcsvt.2021.3111034) `TCSVT'22`

#### 2021

- A Prototype-Oriented Framework for Unsupervised Domain Adaptation [`paper`](https://proceedings.neurips.cc/paper/2021/hash/8edd72158ccd2a879f79cb2538568fdc-Abstract.html) [`code`](https://github.com/korawat-tanwisuth/Proto_DA) `NeurIPS'21` [![Stars](https://img.shields.io/github/stars/korawat-tanwisuth/Proto_DA?style=social)](https://github.com/korawat-tanwisuth/Proto_DA)
- Adaptive Adversarial Network for Source-Free Domain Adaptation (A2Net) [`paper`](https://openaccess.thecvf.com/content/ICCV2021/html/Xia_Adaptive_Adversarial_Network_for_Source-Free_Domain_Adaptation_ICCV_2021_paper.html) `ICCV'21`
- Casting a BAIT for Offline and Online Source-free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2010.12427) `CVIU'21`
- Cross-domain Contrastive Learning for Unsupervised Domain Adaptation [`arxiv`](https://arxiv.org/abs/2106.05528) `TMM'21`
- Domain Adaptation without Model Transferring [`arxiv`](https://arxiv.org/abs/2107.10174) `arXiv'21`
- Domain Impression: A Source Data Free Domain Adaptation Method [`paper`](https://openaccess.thecvf.com/content/WACV2021/html/Kurmi_Domain_Impression_A_Source_Data_Free_Domain_Adaptation_Method_WACV_2021_paper.html) `WACV'21`
- Exploiting the Intrinsic Neighborhood Structure for Source-free Domain Adaptation (NRC) [`arxiv`](https://arxiv.org/abs/2110.04202) [`code`](https://github.com/Albert0147/NRC_SFDA) `NeurIPS'21` [![Stars](https://img.shields.io/github/stars/Albert0147/NRC_SFDA?style=social)](https://github.com/Albert0147/NRC_SFDA)
- Generalized Source-Free Domain Adaptation (G-SFDA) [`paper`](https://openaccess.thecvf.com/content/ICCV2021/html/Yang_Generalized_Source-Free_Domain_Adaptation_ICCV_2021_paper.html) [`arxiv`](https://arxiv.org/abs/2108.01614) `ICCV'21`
- Hypothesis Disparity Regularized Mutual Information Maximization [`paper`](https://ojs.aaai.org/index.php/AAAI/article/view/17003) `AAAI'21`
- If your data distribution shifts, use self-learning [`paper`](https://openreview.net/forum?id=vqRzLv6POg) [`arxiv`](https://arxiv.org/abs/2104.12928) [`code`](https://github.com/bethgelab/robustness) `TMLR'21` [![Stars](https://img.shields.io/github/stars/bethgelab/robustness?style=social)](https://github.com/bethgelab/robustness)
- Imbalanced Source-free Domain Adaptation [`paper`](https://doi.org/10.1145/3474085.3475487) [`code`](https://github.com/LeoXinhaoLee/Imbalanced-Source-free-Domain-Adaptation) `ACM MM'21` [![Stars](https://img.shields.io/github/stars/LeoXinhaoLee/Imbalanced-Source-free-Domain-Adaptation?style=social)](https://github.com/LeoXinhaoLee/Imbalanced-Source-free-Domain-Adaptation)
- Mining Data Impressions from Deep Models as Substitute for the Unavailable Training Data [`paper`](https://doi.org/10.1109/tpami.2021.3112816) [`arxiv`](https://arxiv.org/abs/2101.06069) `TPAMI'21`
- Model Adaptation through Hypothesis Transfer with Gradual Knowledge Distillation (GKD) [`paper`](https://ieeexplore.ieee.org/abstract/document/9636206) `IROS'21`
- Nearest Neighborhood-Based Deep Clustering for Source Data-absent Unsupervised Domain Adaptation [`arxiv`](https://arxiv.org/abs/2107.12585) [`code`](https://github.com/tntek/N2DCX) `arXiv'21` [![Stars](https://img.shields.io/github/stars/tntek/N2DCX?style=social)](https://github.com/tntek/N2DCX)
- On-target Adaptation [`arxiv`](https://arxiv.org/abs/2109.01087) `arXiv'21`
- SoFA: Source-Data-Free Feature Alignment for Unsupervised Domain Adaptation [`paper`](http://openaccess.thecvf.com/content/WACV2021/html/Yeh_SoFA_Source-Data-Free_Feature_Alignment_for_Unsupervised_Domain_Adaptation_WACV_2021_paper.html) `WACV'21`
- Source Data-absent Unsupervised Domain Adaptation through Hypothesis Transfer and Labeling Transfer (SHOT++) [`paper`](https://ieeexplore.ieee.org/abstract/document/9512429) [`arxiv`](https://arxiv.org/abs/2012.07297) [`code`](https://github.com/tim-learn/SHOT-plus) `TPAMI'21` [![Stars](https://img.shields.io/github/stars/tim-learn/SHOT-plus?style=social)](https://github.com/tim-learn/SHOT-plus)
- Source Free Domain Adaptation by Deep Embedding Clustering [`paper`](https://doi.org/10.1109/iccwamtip53232.2021.9674068) `ICCWAMTIP'21`
- Source-free Domain Adaptation via Avatar Prototype Generation and Adaptation (CPGA) [`arxiv`](https://arxiv.org/abs/2106.15326) `IJCAI'21`
- Source-free Domain Adaptation via Distributional Alignment by Matching Batch Normalization Statistics [`arxiv`](https://arxiv.org/abs/2101.10842) `arXiv'21`
- Source-Free Unsupervised Domain Adaptation with Sample Transport Learning [`paper`](https://doi.org/10.1007/s11390-021-1106-5) `Journal of Computer Science and Technology'21`
- Source-free Unsupervised Domain Adaptation with Surrogate Data Generation [`paper`](https://doi.org/10.5244/c.35.324) `BMVC'21`
- Visualizing Adapted Knowledge in Domain Transfer [`paper`](https://openaccess.thecvf.com/content/CVPR2021/html/Hou_Visualizing_Adapted_Knowledge_in_Domain_Transfer_CVPR_2021_paper.html) [`code`](https://github.com/hou-yz/DA_visualization) `CVPR'21` [![Stars](https://img.shields.io/github/stars/hou-yz/DA_visualization?style=social)](https://github.com/hou-yz/DA_visualization)

#### 2020

- Do We Really Need to Access the Source Data? Source Hypothesis Transfer for Unsupervised Domain Adaptation (SHOT) [`paper`](http://proceedings.mlr.press/v119/liang20a/liang20a.pdf) [`arxiv`](https://arxiv.org/abs/2002.08546) [`code`](https://github.com/tim-learn/SHOT) `ICML'20` [![Stars](https://img.shields.io/github/stars/tim-learn/SHOT?style=social)](https://github.com/tim-learn/SHOT)
- Domain Adaptation without Source Data [`arxiv`](https://arxiv.org/abs/2007.01524) `arXiv'20`
- Generative Pseudo-label Refinement for Unsupervised Domain Adaptation [`paper`](http://openaccess.thecvf.com/content_WACV_2020/html/Morerio_Generative_Pseudo-label_Refinement_for_Unsupervised_Domain_Adaptation_WACV_2020_paper.html) `WACV'20`
- Model Adaptation: Unsupervised Domain Adaptation Without Source Data [`paper`](https://openaccess.thecvf.com/content_CVPR_2020/html/Li_Model_Adaptation_Unsupervised_Domain_Adaptation_Without_Source_Data_CVPR_2020_paper.html) `CVPR'20`
- Source Free Domain Adaptation with Image Translation [`arxiv`](https://arxiv.org/abs/2008.07514) `arXiv'20`
- Unsupervised Domain Adaptation in the Absence of Source Data [`arxiv`](https://arxiv.org/abs/2007.10233) `arXiv'20`

#### 2019

- Distant Supervised Centroid Shift: A Simple and Efficient Approach to Visual Domain Adaptation [`paper`](https://openaccess.thecvf.com/content_CVPR_2019/html/Liang_Distant_Supervised_Centroid_Shift_A_Simple_and_Efficient_Approach_to_CVPR_2019_paper.html) [`code`](http://liangjian.xyz/publications.html) `CVPR'19`

#### 2018

- Source Free Domain Adaptation Using an Off-the-Shelf Classifier [`paper`](https://doi.org/10.1109/bigdata.2018.8622112) `Big Data'18`

#### 2017

- Unsupervised Domain Adaptation with Random Walks on Target Labelings [`arxiv`](https://arxiv.org/abs/1706.05335) [`code`](https://github.com/twanvl/rwa-da) `arXiv'17` [![Stars](https://img.shields.io/github/stars/twanvl/rwa-da?style=social)](https://github.com/twanvl/rwa-da)

#### 2016

- Domain Adaptation in the Absence of Source Domain Data [`paper`](https://doi.org/10.1145/2939672.2939716) `KDD'16`

### Object Detection

#### 2026

- Adapting with an Open Mind: Leveraging Open-Vocabulary Detectors for Closed Set Source-Free Domain Adaptive Object Detection (CVPR 2026 Findings) [`paper`](https://openaccess.thecvf.com/content/CVPR2026F/html/Borgavi_Adapting_with_an_Open_Mind_Leveraging_Open-Vocabulary_Detectors_for_Closed_CVPRF_2026_paper.html)
- Beyond Boundaries: Leveraging Vision Foundation Models for Source-Free Object Detection [`arxiv`](https://arxiv.org/abs/2511.07301) `AAAI'26`
- Black-Box Domain Adaptation for Object Detection with Retention-Driven Knowledge Compression [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_Black-Box_Domain_Adaptation_for_Object_Detection_with_Retention-Driven_Knowledge_Compression_CVPR_2026_paper.html) `CVPR'26`
- CD-Buffer: Complementary Dual-Buffer Framework for Test-Time Adaptation in Adverse Weather Object Detection [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/Song_CD-Buffer_Complementary_Dual-Buffer_Framework_for_Test-Time_Adaptation_in_Adverse_Weather_CVPR_2026_paper.html) [`code`](https://github.com/wkfsksdl99/cd_buffer) `CVPR'26` [![Stars](https://img.shields.io/github/stars/wkfsksdl99/cd_buffer?style=social)](https://github.com/wkfsksdl99/cd_buffer)
- CGSA: Class-Guided Slot-Aware Adaptation for Source-Free Object Detection [`paper`](https://iclr.cc/virtual/2026/poster/10006534) [`arxiv`](https://arxiv.org/abs/2602.22621) `ICLR'26`
- Foundation Model Priors Enhance Object Focus in Feature Space for Source-Free Object Detection [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/VCR_Foundation_Model_Priors_Enhance_Object_Focus_in_Feature_Space_for_CVPR_2026_paper.html) [`arxiv`](https://arxiv.org/abs/2512.17514) `CVPR'26`
- InsCal: Calibrated Multi-Source Fully Test-Time Prompt Tuning for Object Detection [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/Que_InsCal_Calibrated_Multi-Source_Fully_Test-Time_Prompt_Tuning_for_Object_Detection_CVPR_2026_paper.html) [`code`](https://github.com/wdr123/InsCal) `CVPR'26` [![Stars](https://img.shields.io/github/stars/wdr123/InsCal?style=social)](https://github.com/wdr123/InsCal)
- Real-Time Source-Free Object Detection [`arxiv`](https://arxiv.org/abs/2606.31834) `ECCV'26`
- SFDATrack: Generalized Source-Free Domain Adaptive Tracking Under Adverse Weather Conditions [`arxiv`](https://arxiv.org/abs/2607.00369) `ECCV'26`
- Towards Unbiased Source-Free Object Detection via Vision Foundation Models [`arxiv`](https://arxiv.org/abs/2601.12765) `arXiv'26`
- VLOD-TTA: Test-Time Adaptation of Vision-Language Object Detectors [`paper`](https://eccv.ecva.net/virtual/2026/poster/3853) [`arxiv`](https://arxiv.org/abs/2510.00458) [`code`](https://github.com/imatif17/VLOD-TTA) `ECCV'26` [![Stars](https://img.shields.io/github/stars/imatif17/VLOD-TTA?style=social)](https://github.com/imatif17/VLOD-TTA)

#### 2025

- A relation-enhanced mean-teacher framework for source-free domain adaptation of object detection [`paper`](https://doi.org/10.1016/j.aej.2024.12.051) `Alexandria Engineering Journal'25`
- Adaptive Dual Uncertainty Optimization: Boosting Monocular 3D Object Detection under Test-Time Shifts [`paper`](https://openaccess.thecvf.com/content/ICCV2025/html/Hu_Adaptive_Dual_Uncertainty_Optimization_Boosting_Monocular_3D_Object_Detection_under_ICCV_2025_paper.html) [`dataset`](https://huggingface.co/datasets/hzcar/duo) [`code`](https://github.com/hzcar/DUO) `ICCV'25` [![Stars](https://img.shields.io/github/stars/hzcar/DUO?style=social)](https://github.com/hzcar/DUO)
- Context Aware Grounded Teacher for Source Free Object Detection [`arxiv`](https://arxiv.org/abs/2504.15404) [`project`](https://tajamul21.github.io/Grounded_Teacher/) `IJCV'25`
- Dual-Rate Dynamic Teacher for Source-Free Domain Adaptive Object Detection [`paper`](https://openaccess.thecvf.com/content/ICCV2025/html/He_Dual-Rate_Dynamic_Teacher_for_Source-Free_Domain_Adaptive_Object_Detection_ICCV_2025_paper.html) `ICCV'25`
- Efficient Test-time Adaptive Object Detection via Sensitivity-Guided Pruning [`paper`](https://openaccess.thecvf.com/content/CVPR2025/html/Wang_Efficient_Test-time_Adaptive_Object_Detection_via_Sensitivity-Guided_Pruning_CVPR_2025_paper.html) `CVPR'25`
- Leveraging Confident Image Regions for Source-Free Domain-Adaptive Object Detection [`arxiv`](https://arxiv.org/abs/2501.10081) `arXiv'25`
- MIAdapt: Source-free Few-shot Domain Adaptive Object Detection for Microscopic Images [`arxiv`](https://arxiv.org/abs/2503.03370) `arXiv'25`
- Multi-Level Guided Discrepancy Learning for Source-Free Object Detection in Hazy Conditions [`paper`](https://doi.org/10.1109/tits.2025.3559384) `TITS'25`
- Proposal-level reliable feature-guided contrastive learning for SFOD [`paper`](https://doi.org/10.1007/s11227-024-06773-8) `The Journal of Supercomputing'25`
- SFUOD: Source-Free Unknown Object Detection [`paper`](https://openaccess.thecvf.com/content/ICCV2025/html/Park_SFUOD_Source-Free_Unknown_Object_Detection_ICCV_2025_paper.html) [`arxiv`](https://arxiv.org/abs/2507.17373) `ICCV'25`
- Source-Free Object Detection with Detection Transformer [`arxiv`](https://arxiv.org/abs/2510.11090) `TIP'25`
- Test-Time Adaptive Object Detection with Foundation Model [`paper`](https://proceedings.neurips.cc/paper_files/paper/2025/hash/88c3c482430a62d35e03926a22e4b67e-Abstract-Conference.html) [`code`](https://github.com/gaoyingjay/TTAOD-F) `NeurIPS'25` [![Stars](https://img.shields.io/github/stars/gaoyingjay/TTAOD-F?style=social)](https://github.com/gaoyingjay/TTAOD-F)
- TITAN: Query-Token based Domain Adaptive Adversarial Learning [`paper`](https://doi.org/10.1109/iccv51701.2025.00031) [`arxiv`](https://arxiv.org/abs/2506.21484) `ICCV'25`

#### 2024

- Balanced Teacher for Source-Free Object Detection [`paper`](https://doi.org/10.1109/tcsvt.2024.3376380) `TCSVT'24`
- Dynamic Retraining-Updating Mean Teacher for Source-Free Object Detection [`paper`](https://doi.org/10.1007/978-3-031-72943-0_19) [`arxiv`](https://arxiv.org/abs/2407.16497) [`code`](https://github.com/lbktrinh/DRU) `ECCV'24` [![Stars](https://img.shields.io/github/stars/lbktrinh/DRU?style=social)](https://github.com/lbktrinh/DRU)
- Enhancing Source-Free Domain Adaptive Object Detection with Low-confidence Pseudo Label Distillation [`paper`](https://doi.org/10.1007/978-3-031-72907-2_20) [`arxiv`](https://arxiv.org/abs/2407.13524) [`code`](https://github.com/junia3/LPLD) `ECCV'24` [![Stars](https://img.shields.io/github/stars/junia3/LPLD?style=social)](https://github.com/junia3/LPLD)
- Improving Online Source-free Domain Adaptation for Object Detection by Unsupervised Data Acquisition [`arxiv`](https://arxiv.org/abs/2310.19258) `ECCV Workshops'24`
- Multi-Prototype Guided Source-Free Domain Adaptive Object Detection for Autonomous Driving [`paper`](https://doi.org/10.1109/tiv.2023.3337795) `IEEE Transactions on Intelligent Vehicles'24`
- Multi-source-free Domain Adaptive Object Detection [`paper`](https://doi.org/10.1007/s11263-024-02170-z) `IJCV'24`
- S 3 AHI: Source-Free Domain Adaptive Small Object Detection with Slicing Aided Hyper Inference [`paper`](https://doi.org/10.1109/ijcnn60899.2024.10651365) `IJCNN'24`
- Simplifying Source-Free Domain Adaptation for Object Detection [`paper`](https://link.springer.com/chapter/10.1007/978-3-031-72949-2_12) [`arxiv`](https://arxiv.org/abs/2407.07586) [`code`](https://github.com/EPFL-IMOS/simple-SFOD) `ECCV'24` [![Stars](https://img.shields.io/github/stars/EPFL-IMOS/simple-SFOD?style=social)](https://github.com/EPFL-IMOS/simple-SFOD)
- Source-free Domain Adaptation for Video Object Detection Under Adverse Image Conditions [`paper`](https://doi.org/10.1109/cvprw63382.2024.00507) [`arxiv`](https://arxiv.org/abs/2404.15252) `CVPR Workshops'24`
- Source-Free Domain Adaptation for YOLO Object Detection [`paper`](https://dl.acm.org/doi/10.1007/978-3-031-91672-4_14) [`arxiv`](https://arxiv.org/pdf/2409.16538) [`code`](https://github.com/vs-cv/sf-yolo) `ECCV'24` [![Stars](https://img.shields.io/github/stars/vs-cv/sf-yolo?style=social)](https://github.com/vs-cv/sf-yolo)

#### 2023

- 1st Place Solution for ECCV 2022 OOD-CV Challenge Object Detection Track [`arxiv`](https://arxiv.org/abs/2301.04796) `arXiv'23`
- Adversarial Alignment for Source Free Object Detection [`arxiv`](https://arxiv.org/abs/2301.04265) `arXiv'23`
- Entropy-minimization Mean Teacher for Source-Free Domain Adaptive Object Detection [`paper`](https://doi.org/10.1007/978-3-031-30105-6_43) `ICONIP'23`
- Exploiting Low-confidence Pseudo-labels for Source-free Object Detection [`paper`](https://doi.org/10.1145/3581783.3612273) [`arxiv`](https://arxiv.org/abs/2310.12705) `ACM MM'23`
- Gradient Adjusted and Weight Rectified Mean Teacher for Source-Free Object Detection [`paper`](https://doi.org/10.1007/978-3-031-44195-0_9) `ICANN'23`
- Periodically Exchange Teacher-Student for Source-Free Object Detection [`paper`](https://openaccess.thecvf.com/content/ICCV2023/html/Liu_Periodically_Exchange_Teacher-Student_for_Source-Free_Object_Detection_ICCV_2023_paper.html) `ICCV'23`
- Refined Pseudo labeling for Source-free Domain Adaptive Object Detection [`paper`](https://doi.org/10.1109/icassp49357.2023.10096635) [`arxiv`](https://arxiv.org/abs/2303.03728) `ICASSP'23`
- Run and Chase: Towards Accurate Source-Free Domain Adaptive Object Detection [`paper`](https://doi.org/10.1109/icme55011.2023.00418) `ICME'23`
- SF-FSDA: Source-Free Few-Shot Domain Adaptive Object Detection with Efficient Labeled Data Factory [`arxiv`](https://arxiv.org/abs/2306.04385) `arXiv'23`
- Source-Free Domain Adaptive Detection of Concealed Objects in Passive Millimeter-Wave Images [`paper`](https://doi.org/10.1109/tim.2023.3237816) `TIM'23`
- TeST: Test-time Self-Training under Distribution Shift [`paper`](https://doi.org/10.1109/wacv56688.2023.00278) [`arxiv`](https://arxiv.org/abs/2209.11459) `WACV'23`
- Towards Online Domain Adaptive Object Detection [`paper`](https://openaccess.thecvf.com/content/WACV2023/html/VS_Towards_Online_Domain_Adaptive_Object_Detection_WACV_2023_paper.html) `WACV'23`

#### 2022

- Instance Relation Graph Guided Source-Free Domain Adaptive Object Detection [`arxiv`](https://arxiv.org/abs/2203.15793) [`code`](https://github.com/Vibashan/irg-sfda) `CVPR'22` [![Stars](https://img.shields.io/github/stars/Vibashan/irg-sfda?style=social)](https://github.com/Vibashan/irg-sfda)
- Learning Domain Adaptive Object Detection with Probabilistic Teacher [`paper`](https://proceedings.mlr.press/v162/chen22b.html) [`code`](https://github.com/hikvision-research/ProbabilisticTeacher) `ICML'22` [![Stars](https://img.shields.io/github/stars/hikvision-research/ProbabilisticTeacher?style=social)](https://github.com/hikvision-research/ProbabilisticTeacher)
- Mixture of Teacher Experts for Source-Free Domain Adaptive Object Detection [`paper`](https://doi.org/10.1109/icip46576.2022.9897795) `ICIP'22`
- Simulation-and-Mining: Towards Accurate Source-Free Unsupervised Domain Adaptive Object Detection [`paper`](https://doi.org/10.1109/icassp43922.2022.9746269) `ICASSP'22`
- Source data-free domain adaptation for a faster R-CNN [`paper`](https://doi.org/10.1016/j.patcog.2021.108436) [`code`](https://github.com/xiong233/Source-Data-free-Domain-Adaptation-for-a-Faster-R-CNN) `Pattern Recognition'22` [![Stars](https://img.shields.io/github/stars/xiong233/Source-Data-free-Domain-Adaptation-for-a-Faster-R-CNN?style=social)](https://github.com/xiong233/Source-Data-free-Domain-Adaptation-for-a-Faster-R-CNN)
- Source-Free Object Detection by Learning To Overlook Domain Style (LODS) [`paper`](https://openaccess.thecvf.com/content/CVPR2022/html/Li_Source-Free_Object_Detection_by_Learning_To_Overlook_Domain_Style_CVPR_2022_paper.html) `CVPR'22`
- Source-Free Unsupervised Cross-Domain Pedestrian Detection via Pseudo Label Mining and Screening [`paper`](https://doi.org/10.1109/icme52920.2022.9859707) `ICME'22`

#### 2021

- A Free Lunch for Unsupervised Domain Adaptive Object Detection without Source Data [`paper`](https://ojs.aaai.org/index.php/AAAI/article/view/17029) `AAAI'21`
- Source data‐free domain adaptation of object detector through domain‐specific perturbation [`paper`](https://doi.org/10.1002/int.22434) `International Journal of Intelligent Systems'21`
- Source-Style Transferred Mean Teacher for Source-data Free Object Detection [`paper`](https://doi.org/10.1145/3469877.3490584) `ACM Multimedia Asia'21`

#### 2019

- Automatic Adaptation of Object Detectors to New Domains Using Self-Training [`paper`](https://openaccess.thecvf.com/content_CVPR_2019/html/RoyChowdhury_Automatic_Adaptation_of_Object_Detectors_to_New_Domains_Using_Self-Training_CVPR_2019_paper.html) [`code`](https://github.com/AruniRC/detectron-self-train) `CVPR'19` [![Stars](https://img.shields.io/github/stars/AruniRC/detectron-self-train?style=social)](https://github.com/AruniRC/detectron-self-train)

#### 2018

- Deep Face Detector Adaptation Without Negative Transfer or Catastrophic Forgetting [`paper`](https://openaccess.thecvf.com/content_cvpr_2018/html/Jamal_Deep_Face_Detector_CVPR_2018_paper.html) `CVPR'18`

### Semantic Segmentation (2D)

#### 2026

- Bootstrapping Video Semantic Segmentation Model via Distillation-assisted Test-Time Adaptation [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/Kim_Bootstrapping_Video_Semantic_Segmentation_Model_via_Distillation-assisted_Test-Time_Adaptation_CVPR_2026_paper.html) [`code`](https://github.com/jihun1998/DiTTA) `CVPR'26` [![Stars](https://img.shields.io/github/stars/jihun1998/DiTTA?style=social)](https://github.com/jihun1998/DiTTA)
- Denoise and Align: Towards Source-Free UDA for Robust Panoramic Semantic Segmentation [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/Chang_Denoise_and_Align_Towards_Source-Free_UDA_for_Robust_Panoramic_Semantic_CVPR_2026_paper.html) [`arxiv`](https://arxiv.org/abs/2603.25131) `CVPR'26`
- Hyperbolic Prototype Learning with Uncertainty-Aware Consistency for Continual Test-Time Segmentation [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/Gole_Hyperbolic_Prototype_Learning_with_Uncertainty-Aware_Consistency_for_Continual_Test-Time_Segmentation_CVPR_2026_paper.html) `CVPR'26`
- Mixture of Prototypes for Test-time Adaptive Segmentation [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Mixture_of_Prototypes_for_Test-time_Adaptive_Segmentation_CVPR_2026_paper.html) `CVPR'26`
- Towards Stable Source-Free Domain Adaptive Semantic Segmentation [`paper`](https://doi.org/10.1007/s11263-026-02929-6) `IJCV'26`

#### 2025

- 360SFUDA++: Towards Source-Free UDA for Panoramic Segmentation by Learning Reliable Category Prototypes [`paper`](https://doi.org/10.1109/TPAMI.2024.3490619) `TPAMI'25`
- DC-TTA: Divide-and-Conquer Framework for Test-Time Adaptation of Interactive Segmentation [`paper`](https://openaccess.thecvf.com/content/ICCV2025/html/Kim_DC-TTA_Divide-and-Conquer_Framework_for_Test-Time_Adaptation_of_Interactive_Segmentation_ICCV_2025_paper.html) [`code`](https://github.com/jihun1998/DCTTA) `ICCV'25` [![Stars](https://img.shields.io/github/stars/jihun1998/DCTTA?style=social)](https://github.com/jihun1998/DCTTA)
- Lost in Translation? Vocabulary Alignment for Source-Free Adaptation in Open-Vocabulary Semantic Segmentation [`arxiv`](https://arxiv.org/abs/2509.15225) [`code`](https://github.com/Sisso16/VocAlign) `BMVC'25` [![Stars](https://img.shields.io/github/stars/Sisso16/VocAlign?style=social)](https://github.com/Sisso16/VocAlign)
- Mutual Learning for SAM Adaptation: A Dual Collaborative Network Framework for Source-Free Domain Transfer [`paper`](https://proceedings.mlr.press/v267/liu25ca.html) `ICML'25`
- Supportive Negatives Spectral Augmentation for Source-Free Cross-Domain Segmentation [`paper`](https://doi.org/10.1609/aaai.v39i10.33148) `AAAI'25`
- Test-Time Adaptation of Vision-Language Models for Open-Vocabulary Semantic Segmentation [`paper`](https://proceedings.neurips.cc/paper_files/paper/2025/hash/6c5b82193c5d8e6aa5806239676ddc97-Abstract-Conference.html) [`code`](https://github.com/dosowiechi/MLMP) `NeurIPS'25` [![Stars](https://img.shields.io/github/stars/dosowiechi/MLMP?style=social)](https://github.com/dosowiechi/MLMP)
- Towards Source-free Domain Adaptive Semantic Segmentation via Importance-aware and Prototype-contrast Learning [`paper`](https://doi.org/10.1109/tiv.2024.3383157) [`arxiv`](https://arxiv.org/abs/2306.01598) [`code`](https://github.com/yihong-97/Source-free_IAPC) `IEEE Transactions on Intelligent Vehicles'25` [![Stars](https://img.shields.io/github/stars/yihong-97/Source-free_IAPC?style=social)](https://github.com/yihong-97/Source-free_IAPC)
- Unlocking Constraints: Source-Free Occlusion-Aware Seamless Segmentation [`paper`](https://openaccess.thecvf.com/content/ICCV2025/html/Cao_Unlocking_Constraints_Source-Free_Occlusion-Aware_Seamless_Segmentation_ICCV_2025_paper.html) [`arxiv`](https://arxiv.org/abs/2506.21198) [`code`](https://github.com/yihong-97/UNLOCK) `ICCV'25` [![Stars](https://img.shields.io/github/stars/yihong-97/UNLOCK?style=social)](https://github.com/yihong-97/UNLOCK)

#### 2024

- A Curriculum-style Self-training Approach for Source-Free Semantic Segmentation [`paper`](https://doi.org/10.1109/tpami.2024.3432168) [`arxiv`](https://arxiv.org/abs/2106.11653) [`code`](https://github.com/yxiwang/ATP) `TPAMI'24` [![Stars](https://img.shields.io/github/stars/yxiwang/ATP?style=social)](https://github.com/yxiwang/ATP)
- Black-box model adaptation for semantic segmentation [`paper`](https://doi.org/10.1016/j.imavis.2024.105233) `Image and Vision Computing'24`
- CONDA: Continual Unsupervised Domain Adaptation Learning in Visual Perception for Self-Driving Cars [`arxiv`](https://arxiv.org/abs/2212.00621) `CVPR Workshops'24`
- Crots: Cross-Domain Teacher–Student Learning for Source-Free Domain Adaptive Semantic Segmentation [`paper`](https://doi.org/10.1007/s11263-023-01863-1) `IJCV'24`
- Exploring Prototype-Anchor Contrast for Semantic Segmentation [`paper`](https://doi.org/10.1109/tcsvt.2024.3370570) `TCSVT'24`
- FREST: Feature RESToration for Semantic Segmentation under Multiple Adverse Conditions [`paper`](https://doi.org/10.1007/978-3-031-73397-0_1) [`arxiv`](https://arxiv.org/abs/2407.13437) `ECCV'24`
- Generalized Source-Free Domain-adaptive Segmentation via Reliable Knowledge Propagation [`paper`](https://doi.org/10.1145/3664647.3680567) `ACM MM'24`
- Online Continual Domain Adaptation for Semantic Image Segmentation Using Internal Representations [`arxiv`](https://arxiv.org/abs/2401.01035) `arXiv'24`
- PIG: Prompt Images Guidance for Night-Time Scene Parsing [`paper`](https://doi.org/10.1109/tip.2024.3415963) [`arxiv`](https://arxiv.org/abs/2406.10531) [`code`](https://github.com/qiurui4shu/PIG) `TIP'24` [![Stars](https://img.shields.io/github/stars/qiurui4shu/PIG?style=social)](https://github.com/qiurui4shu/PIG)
- SAM-guided contrast based self-training for source-free cross-domain semantic segmentation [`paper`](https://doi.org/10.1007/s00530-024-01426-5) `Multimedia Systems'24`
- Self-Mining the Confident Prototypes for Source-Free Unsupervised Domain Adaptation in Image Segmentation [`paper`](https://doi.org/10.1109/tmm.2024.3370678) `TMM'24`
- Semantics, Distortion, and Style Matter: Towards Source-free UDA for Panoramic Segmentation [`paper`](https://doi.org/10.1109/cvpr52733.2024.02634) [`arxiv`](https://arxiv.org/abs/2403.12505) [`code`](https://github.com/zhengxujosh/360SFUDA) `CVPR'24` [![Stars](https://img.shields.io/github/stars/zhengxujosh/360SFUDA?style=social)](https://github.com/zhengxujosh/360SFUDA)
- SFDA for RGB-D Semantic Segmentation with Vision Transformers [`paper`](https://arxiv.org/abs/2305.14269) `arXiv'24`
- Source-free domain adaptation for semantic image segmentation using internal representations [`paper`](https://www.frontiersin.org/journals/big-data/articles/10.3389/fdata.2024.1359317/full) `Frontiers in Big Data'24`
- Stable Neighbor Denoising for Source-free Domain Adaptive Segmentation [`paper`](https://openaccess.thecvf.com/content/CVPR2024/papers/Zhao_Stable_Neighbor_Denoising_for_Source-free_Domain_Adaptive_Segmentation_CVPR_2024_paper.pdf) [`arxiv`](https://arxiv.org/abs/2406.06813) [`code`](https://github.com/DZhaoXd/SND) `CVPR'24` [![Stars](https://img.shields.io/github/stars/DZhaoXd/SND?style=social)](https://github.com/DZhaoXd/SND)

#### 2023

- Bootstrap The Original Latent: Learning a Private Model from a Black-box Model [`arxiv`](https://arxiv.org/abs/2303.03709) `arXiv'23`
- Cal-SFDA: Source-Free Domain-adaptive Semantic Segmentation with Differentiable Expected Calibration Error [`paper`](https://doi.org/10.1145/3581783.3611808) [`arxiv`](https://arxiv.org/abs/2308.03003) [`code`](https://github.com/Jo-wang/Cal-SFDA) `ACM MM'23` [![Stars](https://img.shields.io/github/stars/Jo-wang/Cal-SFDA?style=social)](https://github.com/Jo-wang/Cal-SFDA)
- Contrastive Model Adaptation for Cross-Condition Robustness in Semantic Segmentation [`arxiv`](https://arxiv.org/abs/2303.05194) [`code`](https://github.com/brdav/cma) `ICCV'23` [![Stars](https://img.shields.io/github/stars/brdav/cma?style=social)](https://github.com/brdav/cma)
- Cross-Domain Transfer Learning with CoRTe: Consistent and Reliable Transfer from Black-Box to Lightweight Segmentation Model [`paper`](https://openaccess.thecvf.com/content/ICCV2023W/RCV/html/Cuttano_Cross-Domain_Transfer_Learning_with_CoRTe_Consistent_and_Reliable_Transfer_from_ICCVW_2023_paper.html) `ICCV Workshops'23`
- CrossMatch: Source-Free Domain Adaptive Semantic Segmentation via Cross-Modal Consistency Training [`paper`](https://openaccess.thecvf.com/content/ICCV2023/html/Yin_CrossMatch_Source-Free_Domain_Adaptive_Semantic_Segmentation_via_Cross-Modal_Consistency_Training_ICCV_2023_paper.html) `ICCV'23`
- Generating Reliable Pixel-Level Labels for Source Free Domain Adaptation [`arxiv`](https://arxiv.org/abs/2307.00893) `arXiv'23`
- Improving the Generalization of Segmentation Foundation Model under Distribution Shift via Weakly Supervised Adaptation [`arxiv`](https://arxiv.org/abs/2312.03502) [`code`](https://github.com/Zhang-Haojie/WeSAM) `arXiv'23` [![Stars](https://img.shields.io/github/stars/Zhang-Haojie/WeSAM?style=social)](https://github.com/Zhang-Haojie/WeSAM)
- Iterative Loop Method Combining Active and Semi-Supervised Learning for Domain Adaptive Semantic Segmentation [`arxiv`](https://arxiv.org/abs/2301.13361) [`code`](https://github.com/licongguan/STAL) `arXiv'23` [![Stars](https://img.shields.io/github/stars/licongguan/STAL?style=social)](https://github.com/licongguan/STAL)
- Label Calibration for Semantic Segmentation Under Domain Shift [`arxiv`](https://arxiv.org/abs/2307.10842) `ICLR Workshops'23`
- Prompting Diffusion Representations for Cross-Domain Semantic Segmentation [`arxiv`](https://arxiv.org/abs/2307.02138) `arXiv'23`
- Spatio-Temporal Pixel-Level Contrastive Learning-based Source-Free Domain Adaptation for Video Semantic Segmentation [`paper`](https://doi.org/10.1109/cvpr52729.2023.01015) [`arxiv`](https://arxiv.org/abs/2303.14361) `CVPR'23`
- Towards Better Stability and Adaptability: Improve Online Self-Training for Model Adaptation in Semantic Segmentation [`paper`](https://doi.org/10.1109/cvpr52729.2023.01129) `CVPR'23`
- Uncertainty-Aware Source-Free Domain Adaptive Semantic Segmentation [`paper`](https://doi.org/10.1109/tip.2023.3295929) `TIP'23`
- Unsupervised Continual Semantic Adaptation Through Neural Rendering [`paper`](https://openaccess.thecvf.com/content/CVPR2023/html/Liu_Unsupervised_Continual_Semantic_Adaptation_Through_Neural_Rendering_CVPR_2023_paper.html) `CVPR'23`
- When Masked Image Modeling Meets Source-free Unsupervised Domain Adaptation: Dual-Level Masked Network for Semantic Segmentation [`paper`](https://doi.org/10.1145/3581783.3612521) `ACM MM'23`
- When Visual Prompt Tuning Meets Source-Free Domain Adaptive Semantic Segmentation [`paper`](https://doi.org/10.52202/075280-0293) `NeurIPS'23`

#### 2022

- Improving Model Adaptation for Semantic Segmentation by Learning Model-Invariant Features with Multiple Source-Domain Models [`paper`](https://doi.org/10.1109/icip46576.2022.9897487) `ICIP'22`
- Multi-Level Consistency Learning for Source-Free Model Adaptation [`paper`](https://doi.org/10.1109/lra.2022.3216997) `IEEE Robotics and Automation Letters'22`
- Online Domain Adaptation for Semantic Segmentation in Ever-Changing Conditions [`paper`](https://doi.org/10.1007/978-3-031-19830-4_8) [`code`](https://github.com/theo2021/OnDA) `ECCV'22` [![Stars](https://img.shields.io/github/stars/theo2021/OnDA?style=social)](https://github.com/theo2021/OnDA)
- Revealing Task-Relevant Model Memorization for Source-Protected Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1109/tifs.2022.3149397) `TIFS'22`
- Self-training via Metric Learning for Source-Free Domain Adaptation of Semantic Segmentation [`arxiv`](https://arxiv.org/abs/2212.04227) `arXiv'22`
- SimT: Handling Open-Set Noise for Domain Adaptive Semantic Segmentation [`paper`](https://openaccess.thecvf.com/content/CVPR2022/html/Guo_SimT_Handling_Open-Set_Noise_for_Domain_Adaptive_Semantic_Segmentation_CVPR_2022_paper.html) [`code`](https://github.com/CUHK-AIM-Group/SimT) `CVPR'22` [![Stars](https://img.shields.io/github/stars/CUHK-AIM-Group/SimT?style=social)](https://github.com/CUHK-AIM-Group/SimT)
- Source Free Domain Adaptation for Semantic Segmentation via Distribution Transfer and Adaptive Class-Balanced Self-Training [`paper`](https://doi.org/10.1109/icme52920.2022.9859581) `ICME'22`
- Source-Free Open Compound Domain Adaptation in Semantic Segmentation [`paper`](https://doi.org/10.1109/tcsvt.2022.3179021) [`code`](https://github.com/HeliosZhao/SFOCDA) `TCSVT'22` [![Stars](https://img.shields.io/github/stars/HeliosZhao/SFOCDA?style=social)](https://github.com/HeliosZhao/SFOCDA)
- Towards Fewer Annotations: Active Learning via Region Impurity and Prediction Uncertainty for Domain Adaptive Semantic Segmentation [`paper`](https://openaccess.thecvf.com/content/CVPR2022/html/Xie_Towards_Fewer_Annotations_Active_Learning_via_Region_Impurity_and_Prediction_CVPR_2022_paper.html) [`code`](https://github.com/BIT-DA/RIPU) `CVPR'22` [![Stars](https://img.shields.io/github/stars/BIT-DA/RIPU?style=social)](https://github.com/BIT-DA/RIPU)
- Union-Set Multi-source Model Adaptation for Semantic Segmentation [`paper`](https://doi.org/10.1007/978-3-031-19818-2_33) [`code`](https://github.com/lzy7976/union-set-model-adaptation) `ECCV'22` [![Stars](https://img.shields.io/github/stars/lzy7976/union-set-model-adaptation?style=social)](https://github.com/lzy7976/union-set-model-adaptation)
- Unsupervised BatchNorm Adaptation (UBNA): A Domain Adaptation Method for Semantic Segmentation Without Using Source Domain Representations [`paper`](https://openaccess.thecvf.com/content/WACV2022W/DNOW/html/Klingner_Unsupervised_BatchNorm_Adaptation_UBNA_A_Domain_Adaptation_Method_for_Semantic_WACVW_2022_paper.html) [`code`](https://github.com/ifnspaml/UBNA) `WACV Workshops'22` [![Stars](https://img.shields.io/github/stars/ifnspaml/UBNA?style=social)](https://github.com/ifnspaml/UBNA)

#### 2021

- AUGCO: Augmentation Consistency-guided Self-training for Source-free Domain Adaptive Semantic Segmentation [`arxiv`](https://arxiv.org/abs/2107.10140) `arXiv'21`
- Domain Adaptive Semantic Segmentation without Source Data [`paper`](https://doi.org/10.1145/3474085.3475482) [`arxiv`](https://arxiv.org/abs/2110.06484) [`code`](https://github.com/fumyou13/LDBE) `ACM MM'21` [![Stars](https://img.shields.io/github/stars/fumyou13/LDBE?style=social)](https://github.com/fumyou13/LDBE)
- Exploiting Negative Learning for Implicit Pseudo Label Rectification in Source-Free Domain Adaptive Semantic Segmentation [`arxiv`](https://arxiv.org/abs/2106.12123) `arXiv'21`
- Generalize Then Adapt: Source-Free Domain Adaptive Semantic Segmentation [`paper`](https://openaccess.thecvf.com/content/ICCV2021/html/Kundu_Generalize_Then_Adapt_Source-Free_Domain_Adaptive_Semantic_Segmentation_ICCV_2021_paper.html) `ICCV'21`
- Source Data-free Unsupervised Domain Adaptation for Semantic Segmentation [`paper`](https://doi.org/10.1145/3474085.3475384) `ACM MM'21`
- Source-Free Domain Adaptation for Semantic Segmentation [`paper`](https://openaccess.thecvf.com/content/CVPR2021/html/Liu_Source-Free_Domain_Adaptation_for_Semantic_Segmentation_CVPR_2021_paper.html) `CVPR'21`
- Uncertainty Reduction for Model Adaptation in Semantic Segmentation [`paper`](https://openaccess.thecvf.com/content/CVPR2021/html/S_Uncertainty_Reduction_for_Model_Adaptation_in_Semantic_Segmentation_CVPR_2021_paper.html?ref=https://githubhelp.com) [`code`](https://github.com/idiap/model-uncertainty-for-adaptation) `CVPR'21` [![Stars](https://img.shields.io/github/stars/idiap/model-uncertainty-for-adaptation?style=social)](https://github.com/idiap/model-uncertainty-for-adaptation)
- Unsupervised Adaptation of Semantic Segmentation Models without Source Data [`arxiv`](https://arxiv.org/abs/2112.02359) `arXiv'21`
- Unsupervised Model Adaptation for Continual Semantic Segmentation [`paper`](https://ojs.aaai.org/index.php/AAAI/article/view/16362) [`code`](https://github.com/serbanstan/mas3-continual) `AAAI'21` [![Stars](https://img.shields.io/github/stars/serbanstan/mas3-continual?style=social)](https://github.com/serbanstan/mas3-continual)

### Remote Sensing

#### 2026

- Prototype-Based Pseudo-Label Denoising for Source-Free Domain Adaptation in Remote Sensing Semantic Segmentation [`paper`](https://doi.org/10.1109/icassp55912.2026.11464091) [`arxiv`](https://arxiv.org/abs/2509.16942) `ICASSP'26`
- Source-Free Domain Adaptive Semantic Segmentation of Remote Sensing Images with Diffusion-Guided Label Enrichment [`paper`](https://doi.org/10.1109/jstars.2026.3693002) [`arxiv`](https://arxiv.org/abs/2509.18502) `JSTARS'26`
- VFM-Guided Semi-Supervised Detection Transformer under Source-Free Constraints for Remote Sensing Object Detection [`paper`](https://doi.org/10.1109/jstars.2026.3689075) [`arxiv`](https://arxiv.org/abs/2508.11167) `JSTARS'26`

#### 2025

- Machine Unlearning for Source-Free Unsupervised Partial-Domain Adaptation in Remote Sensing [`paper`](https://doi.org/10.1109/TGRS.2025.3637240) `TGRS'25`
- Multi-level domain perturbation for source-free object detection in remote sensing images [`paper`](https://doi.org/10.1080/10095020.2024.2378920) `Geo-spatial Information Science'25`
- Ship Detection in SAR Images via Source-Free Domain Adaptation From Optical Image Domain [`paper`](https://doi.org/10.1109/lgrs.2025.3542495) `GRSL'25`
- Source-Free Cross-Domain Scene Classification of Remote Sensing Images via Statistics Matching and Noise Adaptation [`paper`](https://doi.org/10.1109/TGRS.2025.3590697) `TGRS'25`
- Source-Free Domain Adaptation for Remote Sensing Object Detection Using Low-Confidence Pseudolabels [`paper`](https://doi.org/10.1109/LGRS.2025.3557816) `GRSL'25`

#### 2024

- A source-free unsupervised domain adaptation method for cross-regional and cross-time crop mapping from satellite image time series [`paper`](https://doi.org/10.1016/j.rse.2024.114385) [`code`](https://github.com/Sina-Mohammadi/SFUDA-CropMapping) `Remote Sensing of Environment'24` [![Stars](https://img.shields.io/github/stars/Sina-Mohammadi/SFUDA-CropMapping?style=social)](https://github.com/Sina-Mohammadi/SFUDA-CropMapping)
- Attention Prompt-Driven Source-Free Adaptation for Remote Sensing Images Semantic Segmentation [`paper`](https://doi.org/10.1109/lgrs.2024.3422805) `GRSL'24`
- CLIP-Guided Source-Free Object Detection in Aerial Images [`paper`](https://doi.org/10.1109/igarss53475.2024.10642376) [`arxiv`](https://arxiv.org/abs/2401.05168) `IGARSS'24`
- SFDA-CD: A Source-Free Unsupervised Domain Adaptation for VHR Image Change Detection [`paper`](https://doi.org/10.3390/rs16071274) `Remote Sensing'24`
- Source-free Domain Adaptive Object Detection in Remote Sensing Images [`arxiv`](https://arxiv.org/abs/2401.17916) `arXiv'24`
- Taking it further: leveraging pseudo labels for field delineation across label-scarce smallholder regions [`paper`](https://doi.org/10.1016/j.jag.2024.104149) [`arxiv`](https://arxiv.org/abs/2312.08384) `International Journal of Applied Earth Observation and Geoinformation'24`

#### 2023

- MViT-PCD: A Lightweight ViT-Based Network for Martian Surface Topographic Change Detection [`paper`](https://doi.org/10.1109/lgrs.2023.3234645) `GRSL'23`
- Open-Set Black-Box Domain Adaptation for Remote Sensing Image Scene Classification [`paper`](https://doi.org/10.1109/lgrs.2023.3303084) `GRSL'23`
- Universal Domain Adaptation for Remote Sensing Image Scene Classification [`paper`](https://doi.org/10.1109/tgrs.2023.3235988) [`arxiv`](https://arxiv.org/abs/2301.11387) [`code`](https://github.com/zhu-xlab/UniDA) `TGRS'23` [![Stars](https://img.shields.io/github/stars/zhu-xlab/UniDA?style=social)](https://github.com/zhu-xlab/UniDA)

#### 2022

- Source-Free Domain Adaptation for Cross-Scene Hyperspectral Image Classification [`paper`](https://doi.org/10.1109/igarss46834.2022.9883053) `IGARSS'22`

### Landmine Detection

#### 2026

- SULAND v2: A Refined RGB Dataset and Deep Learning Object Detection Benchmark for UAV/UGV-Based SUrface LANDmine Detection Under Domain Shift [`arxiv`](https://arxiv.org/abs/2607.28996) [`dataset`](https://huggingface.co/datasets/SagarLekhak/SULAND_v2_RGB_Surface_Landmine_Dataset) [`code`](https://github.com/PrasannaPulakurthi/SULAND_v2) `arXiv'26` [![Stars](https://img.shields.io/github/stars/PrasannaPulakurthi/SULAND_v2?style=social)](https://github.com/PrasannaPulakurthi/SULAND_v2)

### 3D / Point Cloud

#### 2026

- GOOD: Geometry-guided Out-of-Distribution Modeling for Open-set Test-time Adaptation in Point Cloud Semantic Segmentation [`paper`](https://iclr.cc/virtual/2026/poster/10010350) `ICLR'26`
- Source-Free Domain Adaptation for Geospatial Point Cloud Semantic Segmentation [`arxiv`](https://arxiv.org/abs/2601.08375) `arXiv'26`

#### 2025

- 3D Test-time Adaptation via Graph Spectral Driven Point Shift [`paper`](https://openaccess.thecvf.com/content/ICCV2025/html/Wei_3D_Test-time_Adaptation_via_Graph_Spectral_Driven_Point_Shift_ICCV_2025_paper.html) `ICCV'25`
- CodeMerge: Codebook-Guided Model Merging for Robust Test-Time Adaptation in Autonomous Driving [`paper`](https://proceedings.neurips.cc/paper_files/paper/2025/hash/463a91da3c832bd28912cd0d1b8d9974-Abstract-Conference.html) [`code`](https://github.com/UQHTy/CodeMerge) `NeurIPS'25` [![Stars](https://img.shields.io/github/stars/UQHTy/CodeMerge?style=social)](https://github.com/UQHTy/CodeMerge)
- D^3CTTA: Domain-Dependent Decorrelation for Continual Test-Time Adaption of 3D LiDAR Segmentation [`paper`](https://openaccess.thecvf.com/content/CVPR2025/html/Zhao_D3CTTA_Domain-Dependent_Decorrelation_for_Continual_Test-Time_Adaption_of_3D_LiDAR_CVPR_2025_paper.html) [`code`](https://github.com/ZhaoJichun1/D3CTTA) `CVPR'25` [![Stars](https://img.shields.io/github/stars/ZhaoJichun1/D3CTTA?style=social)](https://github.com/ZhaoJichun1/D3CTTA)
- DSPF: Dual-Stage Preservation and Fusion for Source-Free Domain Adaptive Point Cloud Completion [`paper`](https://doi.org/10.1145/3746027.3755493) `ACM MM'25`
- MOS: Model Synergy for Test-Time Adaptation on LiDAR-Based 3D Object Detection [`paper`](https://iclr.cc/virtual/2025/poster/29272) [`code`](https://github.com/zhuoxiao-chen/MOS) `ICLR'25` [![Stars](https://img.shields.io/github/stars/zhuoxiao-chen/MOS?style=social)](https://github.com/zhuoxiao-chen/MOS)
- Omni-Query Active Learning for Source-Free Domain Adaptive Cross-Modality 3D Semantic Segmentation [`paper`](https://doi.org/10.1609/aaai.v39i8.32941) `AAAI'25`
- Point-Cache: Test-time Dynamic and Hierarchical Cache for Robust and Generalizable Point Cloud Analysis [`paper`](https://openaccess.thecvf.com/content/CVPR2025/html/Sun_Point-Cache_Test-time_Dynamic_and_Hierarchical_Cache_for_Robust_and_Generalizable_CVPR_2025_paper.html) [`dataset`](https://huggingface.co/datasets/auniquesun/Point-Cache) [`code`](https://github.com/auniquesun/Point-Cache) `CVPR'25` [![Stars](https://img.shields.io/github/stars/auniquesun/Point-Cache?style=social)](https://github.com/auniquesun/Point-Cache)
- PointSFDA: Source-free Domain Adaptation for Point Cloud Completion [`arxiv`](https://arxiv.org/abs/2503.15144) [`code`](https://github.com/Starak-x/PointSFDA) `arXiv'25` [![Stars](https://img.shields.io/github/stars/Starak-x/PointSFDA?style=social)](https://github.com/Starak-x/PointSFDA)

#### 2024

- Attentive Prototypes for Source-free Unsupervised Domain Adaptive 3D Object Detection [`paper`](https://doi.org/10.1109/wacv57701.2024.00304) [`arxiv`](https://arxiv.org/abs/2111.15656) [`code`](https://github.com/deeptibhegde/AttentivePrototypeSFUDA) `WACV'24` [![Stars](https://img.shields.io/github/stars/deeptibhegde/AttentivePrototypeSFUDA?style=social)](https://github.com/deeptibhegde/AttentivePrototypeSFUDA)
- GeoAdapt: Self-Supervised Test-Time Adaptation in LiDAR Place Recognition Using Geometric Priors [`paper`](https://doi.org/10.1109/lra.2023.3337698) [`arxiv`](https://arxiv.org/abs/2308.04638) `IEEE Robotics and Automation Letters'24`
- Source-Free Domain Adaptation for Point Cloud Semantic Segmentation [`paper`](https://doi.org/10.1109/icme57554.2024.10687489) `ICME'24`
- Train Till You Drop: Towards Stable and Robust Source-free Unsupervised 3D Domain Adaptation [`paper`](https://doi.org/10.1007/978-3-031-72661-3_1) [`arxiv`](https://arxiv.org/abs/2409.04409) [`code`](https://github.com/valeoai/TTYD) `ECCV'24` [![Stars](https://img.shields.io/github/stars/valeoai/TTYD?style=social)](https://github.com/valeoai/TTYD)

#### 2023

- LiDAR-UDA: Self-ensembling Through Time for Unsupervised LiDAR Domain Adaptation [`paper`](https://doi.org/10.1109/iccv51070.2023.01812) [`arxiv`](https://arxiv.org/abs/2309.13523) [`code`](https://github.com/JHLee0513/LiDARUDA) `ICCV'23` [![Stars](https://img.shields.io/github/stars/JHLee0513/LiDARUDA?style=social)](https://github.com/JHLee0513/LiDARUDA)
- Source-free Unsupervised Domain Adaptation for 3D Object Detection in Adverse Weather [`paper`](https://doi.org/10.1109/icra48891.2023.10161341) [`code`](https://github.com/deeptibhegde/UncertaintyAwareMeanTeacher) `ICRA'23` [![Stars](https://img.shields.io/github/stars/deeptibhegde/UncertaintyAwareMeanTeacher?style=social)](https://github.com/deeptibhegde/UncertaintyAwareMeanTeacher)

#### 2022

- Exploiting Playbacks in Unsupervised Domain Adaptation for 3D Object Detection in Self-Driving Cars [`paper`](https://doi.org/10.1109/icra46639.2022.9811722) `ICRA'22`
- GIPSO: Geometrically Informed Propagation for Online Adaptation in 3D LiDAR Segmentation [`paper`](https://doi.org/10.1007/978-3-031-19827-4_33) [`code`](https://github.com/saltoricristiano/gipso-sfouda) `ECCV'22` [![Stars](https://img.shields.io/github/stars/saltoricristiano/gipso-sfouda?style=social)](https://github.com/saltoricristiano/gipso-sfouda)

#### 2021

- ST3D: Self-Training for Unsupervised Domain Adaptation on 3D Object Detection [`paper`](https://openaccess.thecvf.com/content/CVPR2021/html/Yang_ST3D_Self-Training_for_Unsupervised_Domain_Adaptation_on_3D_Object_Detection_CVPR_2021_paper.html) [`code`](https://github.com/CVMI-Lab/ST3D) `CVPR'21` [![Stars](https://img.shields.io/github/stars/CVMI-Lab/ST3D?style=social)](https://github.com/CVMI-Lab/ST3D)

#### 2020

- SF-UDA$^{3D}$: Source-Free Unsupervised Domain Adaptation for LiDAR-Based 3D Object Detection [`paper`](https://doi.org/10.1109/3dv50981.2020.00087) [`arxiv`](https://arxiv.org/abs/2010.08243) [`code`](https://github.com/saltoricristiano/SF-UDA-3DV) `3DV'20` [![Stars](https://img.shields.io/github/stars/saltoricristiano/SF-UDA-3DV?style=social)](https://github.com/saltoricristiano/SF-UDA-3DV)

### Medical Imaging

#### 2026

- Active Source-Free Domain Adaptation in Open-Set Medical Image Segmentation via Decomposed Uncertainty and Prototype Discrepancy [`paper`](https://doi.org/10.1007/978-3-032-38072-2_1) `MICCAI'26`
- Adapting Without Access: Black-Box Bayesian Adaptation for Trustworthy Cross-Center Medical Image Segmentation [`paper`](https://doi.org/10.1007/978-3-032-38079-1_1) `MICCAI'26`
- Aligning What You Separate: Denoised Patch Mixing for Source-Free Domain Adaptation in Medical Image Segmentation [`paper`](https://doi.org/10.1109/icassp55912.2026.11463987) [`arxiv`](https://arxiv.org/abs/2510.25227) `ICASSP'26`
- Anatomy-Texture Aware Safe Gradient Guidance for Source-Free Domain Adaptive Echocardiography Video Segmentation [`paper`](https://doi.org/10.1007/978-3-032-38072-2_4) `MICCAI'26`
- BrainRiem: Riemannian Prototype Learning for Source-Free Cross-Site Brain Network Diagnosis [`paper`](https://eccv.ecva.net/virtual/2026/poster/5246) [`arxiv`](https://arxiv.org/abs/2606.29200) `ECCV'26`
- Cross-Domain Distribution Alignment for Segmentation of Private Unannotated 3D Medical Images [`paper`](https://doi.org/10.1145/3822597) [`arxiv`](https://arxiv.org/abs/2410.09210) `ACM Transactions on Computing for Healthcare'26`
- DiffuSAM: Diffusion-Based Prompt-Free SAM2 for Few-Shot and Source-Free Medical Image Segmentation [`arxiv`](https://arxiv.org/abs/2604.24719) `arXiv'26`
- Federated Spatial Prior-Based Source-Free Domain Adaptation for White Matter Hyperintensities Segmentation [`paper`](https://doi.org/10.1109/JBHI.2025.3612029) `JBHI'26`
- Forgetting-Resistant and Lesion-Aware Source-Free Domain Adaptive Fundus Image Analysis with Vision-Language Model [`arxiv`](https://arxiv.org/abs/2602.19471) `arXiv'26`
- Geometric Correspondence Constrained Pseudo-Label Alignment for Source-Free Domain Adaptive Fundus Image Segmentation [`paper`](https://doi.org/10.1609/aaai.v40i6.42502) `AAAI'26`
- Memory-Supported Synergistic Adaptation for Training-Free Test-Time Medical Image Segmentation [`paper`](https://eccv.ecva.net/virtual/2026/poster/3417) [`arxiv`](https://arxiv.org/abs/2607.17693) [`code`](https://github.com/LinGrayy/MSSA-code) `ECCV'26` [![Stars](https://img.shields.io/github/stars/LinGrayy/MSSA-code?style=social)](https://github.com/LinGrayy/MSSA-code)
- Protocol-Manifold Coverage Learning (PMCL): Source-Free Active Adaptation for Multi-center Nasopharyngeal Carcinoma MRI Segmentation [`paper`](https://doi.org/10.1007/978-3-032-38072-2_43) [`code`](https://github.com/seatrees104/PMCL2026) `MICCAI'26` [![Stars](https://img.shields.io/github/stars/seatrees104/PMCL2026?style=social)](https://github.com/seatrees104/PMCL2026)
- Source-Free Active Domain Adaptation via Influential-Points-Guided Progressive Teacher for Medical Image Segmentation [`paper`](https://doi.org/10.1109/TMI.2025.3619837) `TMI'26`
- Source-Free Domain Adaptation for Medical Image Segmentation Via LLM-Agent Collaboration [`paper`](https://doi.org/10.1007/978-3-032-38072-2_50) [`code`](https://github.com/TianyuZhang-hdu/RaMA) `MICCAI'26` [![Stars](https://img.shields.io/github/stars/TianyuZhang-hdu/RaMA?style=social)](https://github.com/TianyuZhang-hdu/RaMA)
- SPEGC: Continual Test-Time Adaptation via Semantic-Prompt-Enhanced Graph Clustering for Medical Image Segmentation [`paper`](https://openaccess.thecvf.com/content/CVPR2026/html/Du_SPEGC_Continual_Test-Time_Adaptation_via_Semantic-Prompt-Enhanced_Graph_Clustering_for_Medical_CVPR_2026_paper.html) [`code`](https://github.com/Jwei-Z/SPEGC-for-MIS) `CVPR'26` [![Stars](https://img.shields.io/github/stars/Jwei-Z/SPEGC-for-MIS?style=social)](https://github.com/Jwei-Z/SPEGC-for-MIS)
- Tri-KA: Tri-level Knowledge Anchoring Test-Time Adaptation for Source-Free Cross-Site MRI Rectal Cancer Segmentation [`paper`](https://doi.org/10.1007/978-3-032-38072-2_56) [`code`](https://github.com/WayneBo98/Tri-KA) `MICCAI'26` [![Stars](https://img.shields.io/github/stars/WayneBo98/Tri-KA?style=social)](https://github.com/WayneBo98/Tri-KA)
- Versatile Source-Free Active Domain Adaptation for multi-center and multi-rater medical image segmentation [`paper`](https://doi.org/10.1016/j.inffus.2025.103586) `Information Fusion'26`
- Zero-LEAD: Source-Free Universal Domain Adaptation for Abdominal Multi-Organ Segmentation [`paper`](https://openaccess.thecvf.com/content/WACV2026/html/El-Sayed_Zero-LEAD_Source-Free_Universal_Domain_Adaptation_for_Abdominal_Multi-Organ_Segmentation_WACV_2026_paper.html) `WACV'26`

#### 2025

- Active Source-Free Cross-Domain and Cross-Modality Adaptation for Volumetric Medical Image Segmentation by Image Sensitivity and Organ Heterogeneity Sampling [`paper`](https://doi.org/10.1007/978-3-032-04978-0_1) `MICCAI'25`
- AIF-SFDA: Autonomous Information Filter-driven Source-Free Domain Adaptation for Medical Image Segmentation [`arxiv`](https://arxiv.org/abs/2501.03074) [`code`](https://github.com/JingHuaMan/AIF-SFDA) `AAAI'25` [![Stars](https://img.shields.io/github/stars/JingHuaMan/AIF-SFDA?style=social)](https://github.com/JingHuaMan/AIF-SFDA)
- C$$^2$$MAL: cascaded network-guided class-balanced multi-prototype auxiliary learning for source-free domain adaptive medical image segmentation [`paper`](https://doi.org/10.1007/s11517-025-03287-0) `Medical & Biological Engineering & Computing'25`
- Continual source-free active domain adaptation for nasopharyngeal carcinoma tumor segmentation across multiple hospitals [`paper`](https://doi.org/10.1016/j.neunet.2025.107869) `Neural Networks'25`
- Cross-center Model Adaptive Tooth segmentation [`paper`](https://doi.org/10.1016/j.media.2024.103443) `MIA'25`
- D2SA: Dual-Stage Distribution and Slice Adaptation for Efficient Test-Time Adaptation in MRI Reconstruction [`paper`](https://proceedings.neurips.cc/paper_files/paper/2025/hash/a41a0bb8185ddb8cf37c29ef9c83e5ac-Abstract-Conference.html) [`code`](https://github.com/uceclz0/D2SA-MRI-Recon) `NeurIPS'25` [![Stars](https://img.shields.io/github/stars/uceclz0/D2SA-MRI-Recon?style=social)](https://github.com/uceclz0/D2SA-MRI-Recon)
- DDFP: Data-dependent Frequency Prompt for Source Free Domain Adaptation of Medical Image Segmentation [`arxiv`](https://arxiv.org/abs/2505.09927) `arXiv'25`
- DiT-SFDA: A source-free domain adaptation method for intelligent diagnosis of cardiovascular diseases with limited heart sound samples [`paper`](https://doi.org/10.1016/j.eswa.2025.128118) `Expert Systems with Applications'25`
- Domain Adaptive Diabetic Retinopathy Grading with Model Absence and Flowing Data [`paper`](https://openaccess.thecvf.com/content/CVPR2025/html/Su_Domain_Adaptive_Diabetic_Retinopathy_Grading_with_Model_Absence_and_Flowing_CVPR_2025_paper.html) [`code`](https://github.com/tntek/GUES) `CVPR'25` [![Stars](https://img.shields.io/github/stars/tntek/GUES?style=social)](https://github.com/tntek/GUES)
- Dual Knowledge-Aware Guidance for Source-Free Domain Adaptive Fundus Image Segmentation [`paper`](https://doi.org/10.1007/978-3-032-04978-0_18) `MICCAI'25`
- Enhancing source-free domain adaptation in Medical Image Segmentation via regulated model self-training [`paper`](https://doi.org/10.1016/j.media.2025.103543) `MIA'25`
- Gradient Alignment Improves Test-Time Adaptation for Medical Image Segmentation [`paper`](https://doi.org/10.1609/aaai.v39i3.32244) [`code`](https://github.com/Chen-Ziyang/GraTa) `AAAI'25` [![Stars](https://img.shields.io/github/stars/Chen-Ziyang/GraTa?style=social)](https://github.com/Chen-Ziyang/GraTa)
- GrInAdapt: Source-Free Multi-target Domain Adaptation for Retinal Vessel Segmentation [`paper`](https://doi.org/10.1007/978-3-032-04971-1_21) [`arxiv`](https://arxiv.org/abs/2503.05991) `MICCAI'25`
- HEAL: Learning-Free Source Free Unsupervised Domain Adaptation for Cross-Modality Medical Image Segmentation [`arxiv`](https://arxiv.org/abs/2511.17958) `BMVC'25`
- HyDA: Hypernetworks for Test Time Domain Adaptation in Medical Imaging Analysis [`paper`](https://doi.org/10.1007/978-3-032-04971-1_24) [`code`](https://github.com/doronser/hyda) `MICCAI'25` [![Stars](https://img.shields.io/github/stars/doronser/hyda?style=social)](https://github.com/doronser/hyda)
- IPLC+: SAM-Guided Iterative Pseudo Label Correction for Source-Free Domain Adaptation in Medical Image Segmentation [`paper`](https://doi.org/10.1109/jbhi.2025.3613497) [`code`](https://github.com/HiLab-git/IPLC) `JBHI'25` [![Stars](https://img.shields.io/github/stars/HiLab-git/IPLC?style=social)](https://github.com/HiLab-git/IPLC)
- Leveraging Anatomical Consistency for Multi-Object Detection in Ultrasound Images via Source-free Unsupervised Domain Adaptation [`paper`](https://doi.org/10.1609/aaai.v39i6.32700) [`code`](https://github.com/xmed-lab/AATS) `AAAI'25` [![Stars](https://img.shields.io/github/stars/xmed-lab/AATS?style=social)](https://github.com/xmed-lab/AATS)
- Leveraging Diffusion Models for Continual Test-Time Adaptation in Fundus Image Classification [`paper`](https://doi.org/10.1007/978-3-032-04971-1_32) [`code`](https://github.com/mingsiliu557/DiffCTA) `MICCAI'25` [![Stars](https://img.shields.io/github/stars/mingsiliu557/DiffCTA?style=social)](https://github.com/mingsiliu557/DiffCTA)
- Leveraging Segment Anything Model for Source-Free Domain Adaptation via Dual Feature Guided Auto-Prompting [`arxiv`](https://arxiv.org/abs/2505.08527) `TMI'25`
- Migration of Deep Learning Models Across Ultrasound Scanners [`paper`](https://doi.org/10.1109/tbme.2025.3564567) `IEEE Transactions on Biomedical Engineering'25`
- Multicentric prototype and pseudo-labeling based source-free domain adaptation for Alzheimer’s disease classification [`paper`](https://doi.org/10.1016/j.bspc.2024.107483) `Biomedical Signal Processing and Control'25`
- Progressive pseudo-labels enhancement for source-free domain adaptation medical image segmentation [`paper`](https://doi.org/10.1016/j.bspc.2025.108053) [`code`](https://github.com/ggllllll/ESFDA) `Biomedical Signal Processing and Control'25` [![Stars](https://img.shields.io/github/stars/ggllllll/ESFDA?style=social)](https://github.com/ggllllll/ESFDA)
- Progressive Test Time Energy Adaptation for Medical Image Segmentation [`paper`](https://openaccess.thecvf.com/content/ICCV2025/html/Zhang_Progressive_Test_Time_Energy_Adaptation_for_Medical_Image_Segmentation_ICCV_2025_paper.html) `ICCV'25`
- ProSFDA: Source-free Domain Adaptation Using Prompt Learning for Medical Image Segmentation [`paper`](https://doi.org/10.1016/j.patcog.2025.112290) [`code`](https://github.com/ShishuaiHu/ProSFDA) `Pattern Recognition'25` [![Stars](https://img.shields.io/github/stars/ShishuaiHu/ProSFDA?style=social)](https://github.com/ShishuaiHu/ProSFDA)
- RIOG: Rectify-to-Match Gradient for Source-Free Domain Adaptive Medical Image Segmentation [`paper`](https://doi.org/10.1109/jsen.2025.3563683) [`code`](https://github.com/dogeONE-bit/RIOG) `IEEE Sensors Journal'25` [![Stars](https://img.shields.io/github/stars/dogeONE-bit/RIOG?style=social)](https://github.com/dogeONE-bit/RIOG)
- Robust Source-Free Domain Adaptation for Medical Image Segmentation based on Curriculum Learning [`arxiv`](https://arxiv.org/abs/2510.08393) `arXiv'25`
- Sequence-Independent Continual Test-Time Adaptation with Mixture of Incremental Experts for Cross-Domain Segmentation [`paper`](https://doi.org/10.1007/978-3-032-05325-1_48) [`code`](https://github.com/dyxu-cuhkcse/MoIE) `MICCAI'25` [![Stars](https://img.shields.io/github/stars/dyxu-cuhkcse/MoIE?style=social)](https://github.com/dyxu-cuhkcse/MoIE)
- Single Image Test-Time Adaptation via Multi-View Co-Training [`paper`](https://doi.org/10.1007/978-3-032-04978-0_59) [`code`](https://github.com/smriti-joshi/muvi) `MICCAI'25` [![Stars](https://img.shields.io/github/stars/smriti-joshi/muvi?style=social)](https://github.com/smriti-joshi/muvi)
- Source Free Domain Adaptation with Pseudo-Labeling Quality Assessed by Sam in Fundus Image Segmentation [`paper`](https://doi.org/10.1109/isbi60581.2025.10981183) `ISBI'25`
- Source-Free Active Domain Adaptation for Efficient Medical Video Polyp Segmentation [`paper`](https://doi.org/10.1007/978-3-032-05127-1_48) `MICCAI'25`
- Source-Free Collaborative Domain Adaptation via Multi-Perspective Feature Enrichment for Functional MRI Analysis [`paper`](https://doi.org/10.1016/j.patcog.2024.110912) [`arxiv`](https://arxiv.org/abs/2308.12495) `Pattern Recognition'25`
- Source-Free Domain Adaptation for Cross-Modality Cardiac Image Segmentation with Contrastive Class Relationship Consistency [`paper`](https://doi.org/10.1007/978-3-032-04971-1_54) `MICCAI'25`
- Source-free domain adaptation framework based on confidence constrained mean teacher for fundus image segmentation [`paper`](https://doi.org/10.1016/j.neucom.2024.129262) `Neurocomputing'25`
- SRPL-SFDA: SAM-Guided Reliable Pseudo-Labels for Source-Free Domain Adaptation in Medical Image Segmentation [`arxiv`](https://arxiv.org/abs/2506.09403) `Neurocomputing'25`
- Strict source-free domain adaptation with simple assumptions for cardiac segmentation [`paper`](https://doi.org/10.1117/12.3057249) `IWAIT'25`
- TEGDA: Test-Time Evaluation-Guided Dynamic Adaptation for Medical Image Segmentation [`paper`](https://doi.org/10.1007/978-3-032-04978-0_60) [`code`](https://github.com/HiLab-git/TEGDA) `MICCAI'25` [![Stars](https://img.shields.io/github/stars/HiLab-git/TEGDA?style=social)](https://github.com/HiLab-git/TEGDA)
- Test-time Adaptation for Foundation Medical Segmentation Model Without Parametric Updates [`paper`](https://openaccess.thecvf.com/content/ICCV2025/html/Chen_Test-time_Adaptation_for_Foundation_Medical_Segmentation_Model_Without_Parametric_Updates_ICCV_2025_paper.html) `ICCV'25`
- TopoTTA: Topology-Enhanced Test-Time Adaptation for Tubular Structure Segmentation [`paper`](https://openaccess.thecvf.com/content/ICCV2025/html/Zhou_TopoTTA_Topology-Enhanced_Test-Time_Adaptation_for_Tubular_Structure_Segmentation_ICCV_2025_paper.html) `ICCV'25`
- VP-SFDA: Visual Prompt Source-Free Domain Adaptation for Cross-Modal Medical Image Segmentation [`paper`](https://spj.science.org/doi/10.34133/hds.0143) `Health Data Science'25`

#### 2024

- Asymmetric Source-Free Unsupervised Domain Adaptation for Medical Image Diagnosis [`paper`](https://doi.org/10.1109/cai59869.2024.00051) `CAI'24`
- Black-Box Unsupervised Domain Adaptation for Medical Image Segmentation [`paper`](https://doi.org/10.1007/978-3-031-45857-6_3) `MICCAI Workshops'24`
- Cross-domain additive learning of new knowledge rather than replacement [`paper`](https://doi.org/10.10