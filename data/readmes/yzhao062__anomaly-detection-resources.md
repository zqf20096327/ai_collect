Anomaly Detection Learning Resources
====================================

.. image:: https://img.shields.io/github/stars/yzhao062/anomaly-detection-resources.svg
   :target: https://github.com/yzhao062/anomaly-detection-resources
   :alt: GitHub stars


.. image:: https://img.shields.io/github/forks/yzhao062/anomaly-detection-resources.svg?color=blue
   :target: https://github.com/yzhao062/anomaly-detection-resources/network
   :alt: GitHub forks


.. image:: https://img.shields.io/github/license/yzhao062/anomaly-detection-resources.svg?color=blue
   :target: https://github.com/yzhao062/anomaly-detection-resources/blob/master/LICENSE
   :alt: License


.. image:: https://awesome.re/badge-flat2.svg
   :target: https://awesome.re/badge-flat2.svg
   :alt: Awesome


.. image:: https://img.shields.io/badge/ADBench-benchmark_results-pink
   :target: https://github.com/Minqi824/ADBench
   :alt: Benchmark


----

`Outlier Detection <https://en.wikipedia.org/wiki/Anomaly_detection>`_
(also known as *Anomaly Detection*) is an exciting yet challenging field,
which aims to identify outlying objects that are deviant from the general data distribution.
Outlier detection has been proven critical in many fields, such as credit card
fraud analytics, network intrusion detection, and mechanical unit defect detection.

**This repository collects**:


#. LLM and Agent Work on Anomaly Detection
#. Books & Academic Papers
#. Online Courses and Videos
#. Outlier Datasets
#. Open-source and Commercial Libraries/Toolkits
#. Key Conferences & Journals


**More items will be added to the repository**.
Please feel free to suggest other key resources by opening an issue report,
submitting a pull request, or dropping me an email @ (yzhao010@usc.edu).
Enjoy reading!

You may also find my `[GitHub] <https://github.com/yzhao062>`_, `[USC FORTIS Lab] <https://github.com/USC-FORTIS>`_, and
`[Google Scholar] <https://scholar.google.com/citations?user=zoGDYsoAAAAJ&hl=en>`_ relevant,
especially `PyOD 3 <https://github.com/yzhao062/pyod>`_, `AD-AGENT <https://github.com/USC-FORTIS/AD-AGENT>`_, `ADBench <https://github.com/Minqi824/ADBench>`_, and `NLP-ADBench <https://github.com/USC-FORTIS/NLP-ADBench>`_.

**Last refresh**: December 2026.

----

Table of Contents
-----------------

* `1. LLMs and Agents for Anomaly Detection <#1-llms-and-agents-for-anomaly-detection>`_

  * `1.1. From Our Group (USC FORTIS Lab and PyOD) <#11-from-our-group-usc-fortis-lab-and-pyod>`_
  * `1.2. LLMs and Foundation Models for Anomaly Detection <#12-llms-and-foundation-models-for-anomaly-detection>`_
  * `1.3. Detecting Anomalies and Failures in LLM Agents <#13-detecting-anomalies-and-failures-in-llm-agents>`_

* `2. Toolbox & Datasets <#2-toolbox--datasets>`_

  * `2.1. Multivariate Data <#21-multivariate-data>`_
  * `2.2. Time Series Outlier Detection <#22-time-series-outlier-detection>`_
  * `2.3. Graph Outlier Detection <#23-graph-outlier-detection>`_
  * `2.4. Image Anomaly Detection <#24-image-anomaly-detection>`_
  * `2.5. Streaming and Real-time Detection <#25-streaming-and-real-time-detection>`_
  * `2.6. Datasets <#26-datasets>`_

* `3. Benchmarks, Tutorials, Books & Courses <#3-benchmarks-tutorials-books--courses>`_

  * `3.1. Benchmarks <#31-benchmarks>`_
  * `3.2. Tutorials <#32-tutorials>`_
  * `3.3. Books <#33-books>`_
  * `3.4. Courses/Seminars/Videos <#34-coursesseminarsvideos>`_

* `4. Papers by Topic <#4-papers-by-topic>`_

  * `4.1. Overview & Survey Papers <#41-overview--survey-papers>`_
  * `4.2. Key Algorithms <#42-key-algorithms>`_
  * `4.3. Outlier Detection with Neural Networks <#43-outlier-detection-with-neural-networks>`_
  * `4.4. Automated Outlier Detection <#44-automated-outlier-detection>`_
  * `4.5. Weakly-Supervised Methods <#45-weakly-supervised-methods>`_
  * `4.6. Time Series Outlier Detection <#46-time-series-outlier-detection>`_
  * `4.7. Graph & Network Outlier Detection <#47-graph--network-outlier-detection>`_
  * `4.8. Image and Video Anomaly Detection <#48-image-and-video-anomaly-detection>`_
  * `4.9. Machine Learning Systems for Outlier Detection <#49-machine-learning-systems-for-outlier-detection>`_
  * `4.10. Interpretability <#410-interpretability>`_
  * `4.11. Outlier Detection in Evolving Data <#411-outlier-detection-in-evolving-data>`_
  * `4.12. Emerging and Interesting Topics <#412-emerging-and-interesting-topics>`_
  * `4.13. Outlier Detection Applications <#413-outlier-detection-applications>`_
  * `4.14. Outlier Detection in Other fields <#414-outlier-detection-in-other-fields>`_
  * `4.15. Fairness and Bias in Outlier Detection <#415-fairness-and-bias-in-outlier-detection>`_
  * `4.16. Active Anomaly Detection <#416-active-anomaly-detection>`_
  * `4.17. Interactive Outlier Detection <#417-interactive-outlier-detection>`_
  * `4.18. Isolation-Based Methods <#418-isolation-based-methods>`_
  * `4.19. Representation Learning in Outlier Detection <#419-representation-learning-in-outlier-detection>`_
  * `4.20. Outlier Ensembles <#420-outlier-ensembles>`_
  * `4.21. High-dimensional & Subspace Outliers <#421-high-dimensional--subspace-outliers>`_
  * `4.22. Feature Selection in Outlier Detection <#422-feature-selection-in-outlier-detection>`_

* `5. Key Conferences/Workshops/Journals <#5-key-conferencesworkshopsjournals>`_

  * `5.1. Conferences & Workshops <#51-conferences--workshops>`_
  * `5.2. Journals <#52-journals>`_

----

1. LLMs and Agents for Anomaly Detection
----------------------------------------

Large language models and agents are changing how anomaly detection is done, and LLM agents are themselves a new thing to monitor.

1.1. From Our Group (USC FORTIS Lab and PyOD)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Tools, benchmarks, and papers by the maintainer of this list and collaborators. `PyOD 3 <https://github.com/yzhao062/pyod>`_ lets agents such as Claude Code and Codex run detection through its ``od-expert`` skill and MCP server; `AD-AGENT <https://github.com/USC-FORTIS/AD-AGENT>`_ builds full detection pipelines from a natural-language request.

==============================================================================================================  ============================  =====  ============================  =====================================================================================================================================================================================
Paper Title                                                                                                     Venue                         Year   Ref                           Materials
==============================================================================================================  ============================  =====  ============================  =====================================================================================================================================================================================
AD-AGENT: A Multi-agent Framework for End-to-end Anomaly Detection                                              IJCNLP-AACL Findings          2025   [#Yang2025ADAGENT]_           `[PDF] <https://arxiv.org/abs/2505.12594>`_, `[Code] <https://github.com/USC-FORTIS/AD-AGENT>`_
AD-LLM: Benchmarking Large Language Models for Anomaly Detection                                                ACL Findings                  2025   [#Yang2024ADLLM]_             `[PDF] <https://arxiv.org/abs/2412.11142>`_, `[Code] <https://github.com/USC-FORTIS/AD-LLM>`_
NLP-ADBench: NLP Anomaly Detection Benchmark                                                                    EMNLP Findings                2025   [#Li2024NLPADBench]_          `[PDF] <https://arxiv.org/abs/2412.04784>`_, `[Code] <https://github.com/USC-FORTIS/NLP-ADBench>`_
PyOD 2: A Python Library for Outlier Detection with LLM-powered Model Selection                                 WWW Demo                      2025   [#Chen2025PyOD2]_             `[PDF] <https://arxiv.org/abs/2412.12154>`_, `[Code] <https://github.com/yzhao062/pyod>`_
Can Multimodal LLMs Perform Time Series Anomaly Detection?                                                      WWW                           2026   [#Xu2026VisualTimeAnomaly]_   `[PDF] <https://arxiv.org/abs/2502.17812>`_, `[Code] <https://github.com/mllm-ts/VisualTimeAnomaly>`_
LLM-Powered Text-Attributed Graph Anomaly Detection via Retrieval-Augmented Reasoning                           Preprint                      2025   [#Xu2025TAGAD]_               `[PDF] <https://arxiv.org/abs/2511.17584>`_, `[Code] <https://github.com/Flanders1914/TAG_AD>`_
==============================================================================================================  ============================  =====  ============================  =====================================================================================================================================================================================


1.2. LLMs and Foundation Models for Anomaly Detection
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

==============================================================================================================  ============================  =====  ============================  =====================================================================================================================================================================================
Paper Title                                                                                                     Venue                         Year   Ref                           Materials
==============================================================================================================  ============================  =====  ============================  =====================================================================================================================================================================================
From Zero to Hero: Advancing Zero-Shot Foundation Models for Tabular Outlier Detection                          ICML                          2026   [#Ding2026From]_              `[PDF] <https://arxiv.org/abs/2602.03018>`_, `[Code] <https://github.com/psorus/Outformer>`_
Time-RA: Towards Time Series Reasoning for Anomaly Diagnosis with LLM Feedback                                  ACL Findings                  2026   [#Yang2026TimeRA]_            `[HTML] <https://aclanthology.org/2026.findings-acl.562/>`_, `[Code] <https://github.com/yyysjz1997/Time-RA>`_
LogLLM: Log-based Anomaly Detection Using Large Language Models                                                 TSE                           2026   [#Guan2026LogLLM]_            `[PDF] <https://arxiv.org/abs/2411.08561>`_, `[Code] <https://github.com/guanwei49/LogLLM>`_
When Foundation Models are One-Liners: Limitations and Future Directions for Time Series Anomaly Detection      ICLR                          2026   [#Zhu2026When]_               `[HTML] <https://proceedings.iclr.cc/paper_files/paper/2026/hash/cf70320e93c08b39b1b29a348097a376-Abstract-Conference.html>`_
AnomSeer: Reinforcing Multimodal LLMs to Reason for Time-Series Anomaly Detection                               ICML                          2026   [#Zhang2026AnomSeer]_         `[HTML] <https://proceedings.mlr.press/v306/zhang26aw.html>`_, `[Code] <https://github.com/jrzhang33/AnomSeer>`_
Towards Training-free Anomaly Detection with Vision and Language Foundation Models (LogSAD)                     CVPR                          2025   [#Zhang2025LogSAD]_           `[PDF] <https://arxiv.org/abs/2503.18325>`_, `[Code] <https://github.com/zhang0jhon/LogSAD>`_
MMAD: A Comprehensive Benchmark for Multimodal Large Language Models in Industrial Anomaly Detection            ICLR                          2025   [#Jiang2025MMAD]_             `[PDF] <https://arxiv.org/abs/2410.09453>`_, `[Code] <https://github.com/jam-cc/MMAD>`_
Delving into Large Language Models for Effective Time-Series Anomaly Detection                                  NeurIPS                       2025   [#Park2025LLMTSAD]_           `[PDF] <https://openreview.net/pdf?id=6rpy7X1Of8>`_, `[Code] <https://github.com/junwoopark92/LLM-TSAD>`_
Towards Zero-Shot Anomaly Detection and Reasoning with Multimodal Large Language Models                         CVPR                          2025   [#Xu2025ZeroShot]_            `[PDF] <https://arxiv.org/abs/2502.07601>`_, `[Code] <https://github.com/honda-research-institute/Anomaly-OneVision>`_
MoniTor: Exploiting Large Language Models with Instruction for Online Video Anomaly Detection                   NeurIPS                       2025   [#Yang2025MoniTor]_           `[HTML] <https://proceedings.neurips.cc/paper_files/paper/2025/hash/333e67fc4728f147d31608db3ca78e09-Abstract-Conference.html>`_, `[Code] <https://github.com/YsTvT/MoniTor>`_
AnoLLM: Large Language Models for Tabular Anomaly Detection                                                     ICLR                          2025   [#Tsai2025AnoLLM]_            `[HTML] <https://proceedings.iclr.cc/paper_files/paper/2025/hash/165bbd0a0a1b9470ec34d5afec582d2e-Abstract-Conference.html>`_, `[Code] <https://github.com/amazon-science/AnoLLM-large-language-models-for-tabular-anomaly-detection>`_
Can LLMs Understand Time Series Anomalies?                                                                      ICLR                          2025   [#Zhou2025Can]_               `[HTML] <https://proceedings.iclr.cc/paper_files/paper/2025/hash/05774fb74e863308c4b460c9f49f6918-Abstract-Conference.html>`_, `[Code] <https://github.com/Rose-STL-Lab/AnomLLM>`_
AnomalyGFM: Graph Foundation Model for Zero/Few-shot Anomaly Detection                                          KDD                           2025   [#Qiao2025AnomalyGFM]_        `[PDF] <https://arxiv.org/abs/2502.09254>`_, `[Code] <https://github.com/mala-lab/AnomalyGFM>`_
Do LVLMs Truly Understand Video Anomalies? Revealing Hallucination via Co-Occurrence Patterns                   NeurIPS                       2025   [#Zhang2025Do]_               `[HTML] <https://proceedings.neurips.cc/paper_files/paper/2025/hash/99b419554537c66bf27e5eb7a74c7de4-Abstract-Conference.html>`_
Large Language Models for Anomaly and Out-of-Distribution Detection: A Survey                                   NAACL Findings                2025   [#Xu2024LLMsurvey]_           `[PDF] <https://arxiv.org/abs/2409.01980>`_
AnomalyCLIP: Object-agnostic Prompt Learning for Zero-shot Anomaly Detection                                    ICLR                          2024   [#Zhou2024AnomalyCLIP]_       `[HTML] <https://proceedings.iclr.cc/paper_files/paper/2024/hash/d7b50b8ac2c781a12f26155f48310d8d-Abstract-Conference.html>`_, `[Code] <https://github.com/zqhang/AnomalyCLIP>`_
Harnessing Large Language Models for Training-free Video Anomaly Detection                                      CVPR                          2024   [#Zanella2024Harnessing]_     `[PDF] <https://arxiv.org/abs/2404.01014>`_, `[Code] <https://github.com/lucazanella/lavad>`_
AnomalyGPT: Detecting Industrial Anomalies Using Large Vision-Language Models                                   AAAI                          2024   [#Gu2024AnomalyGPT]_          `[PDF] <https://arxiv.org/abs/2308.15366>`_, `[Code] <https://github.com/CASIA-LMC-Lab/AnomalyGPT>`_
==============================================================================================================  ============================  =====  ============================  =====================================================================================================================================================================================


1.3. Detecting Anomalies and Failures in LLM Agents
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

==============================================================================================================  ============================  =====  ============================  =====================================================================================================================================================================================
Paper Title                                                                                                     Venue                         Year   Ref                           Materials
==============================================================================================================  ============================  =====  ============================  =====================================================================================================================================================================================
AgentRx: Diagnosing AI Agent Failures from Execution Trajectories                                               EMNLP Findings                2026   [#Barke2026AgentRx]_          `[HTML] <https://aclanthology.org/2026.findings-emnlp.598/>`_, `[Code] <https://github.com/microsoft/AgentRx>`_
AgentForesight: Online Auditing for Early Failure Prediction in Multi-Agent Systems                             NeurIPS                       2026   [#Zhang2026AgentForesight]_   `[PDF] <https://arxiv.org/abs/2605.08715>`_, `[Code] <https://github.com/ZBox1005/AgentForesight>`_
Explainable and Fine-Grained Safeguarding of LLM Multi-Agent Systems via Bi-Level Graph Anomaly Detection       ACL                           2026   [#Pan2026Explainable]_        `[HTML] <https://aclanthology.org/2026.acl-long.1407/>`_, `[Code] <https://github.com/CampanulaBells/XG-Guard>`_
==============================================================================================================  ============================  =====  ============================  =====================================================================================================================================================================================


----

2. Toolbox & Datasets
---------------------

[**Python**, **LLM Agent**] `PyOD 3 <https://github.com/yzhao062/pyod>`_\ : 61 detectors for tabular, time series, graph, text, image, and audio data behind one API. Its ADEngine plans, runs, and compares detectors, and agents can drive it through the ``od-expert`` skill (Claude Code, Codex) or an MCP server.

[**Python**, **LLM Agent**] `AD-AGENT (OpenAD) <https://github.com/USC-FORTIS/AD-AGENT>`_\ : A multi-agent framework that turns natural-language instructions into executable anomaly detection pipelines, using libraries such as PyOD and PyGOD.

2.1. Multivariate Data
^^^^^^^^^^^^^^^^^^^^^^

[**Python**, **GPU**] `TOD: Tensor-based Outlier Detection (PyTOD) <https://github.com/yzhao062/pytod>`_: A general GPU-accelerated framework for outlier detection.

[**Python**] `Python Streaming Anomaly Detection (PySAD) <https://github.com/selimfirat/pysad>`_\ : A streaming anomaly detection framework with more than 50 online multivariate and univariate detectors, calibrated alerts, and drift handling. It can also wrap PyOD detectors.

[**Python**] `Scikit-learn Novelty and Outlier Detection <http://scikit-learn.org/stable/modules/outlier_detection.html>`_. It supports some popular algorithms like LOF, Isolation Forest, and One-class SVM.

[**Python**] `Scalable Unsupervised Outlier Detection (SUOD) <https://github.com/yzhao062/suod>`_\ : SUOD (Scalable Unsupervised Outlier Detection) is an acceleration framework for large-scale unsupervised outlier detector training and prediction, on top of PyOD.

[**Julia**] `OutlierDetection.jl <https://github.com/OutlierDetectionJL/OutlierDetection.jl>`_\ : OutlierDetection.jl is a Julia toolkit for detecting outlying objects, also known as anomalies.

[**Java**] `ELKI: Environment for Developing KDD-Applications Supported by Index-Structures <https://elki-project.github.io/>`_\ :
ELKI is an open source (AGPLv3) data mining software written in Java. The focus of ELKI is research in algorithms, with an emphasis on unsupervised methods in cluster analysis and outlier detection.

[**Java**] `RapidMiner Anomaly Detection Extension <https://github.com/Markus-Go/rapidminer-anomalydetection>`_\ : The Anomaly Detection Extension for RapidMiner comprises the most well know unsupervised anomaly detection algorithms, assigning individual anomaly scores to data rows of example sets. It allows you to find data, which is significantly different from the normal, without the need for the data being labeled.

[**R**] `CRAN Task View: Anomaly Detection with R <https://cran.r-project.org/web/views/AnomalyDetection.html>`_\ : This CRAN task view contains a list of packages that can be used for anomaly detection with R.

[**R**] `outliers package <https://cran.r-project.org/web/packages/outliers/index.html>`_\ : A collection of some tests commonly used for identifying outliers in R.

[**Matlab**] `Anomaly Detection Toolbox - Beta <http://dsmi-lab-ntust.github.io/AnomalyDetectionToolbox/>`_\ : A collection of popular outlier detection algorithms in Matlab.


2.2. Time Series Outlier Detection
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

[**Python**] `TODS <https://github.com/datamllab/tods>`_\ : TODS is a full-stack automated machine learning system for outlier detection on multivariate time-series data.

[**Python**] `skyline <https://github.com/earthgecko/skyline>`_\ : Skyline is a near real time anomaly detection system.

[**Python**] `banpei <https://github.com/tsurubee/banpei>`_\ : Banpei is a Python package of the anomaly detection.

[**Python**] `telemanom <https://github.com/khundman/telemanom>`_\ : A framework for using LSTMs to detect anomalies in multivariate time series data.

[**Python**] `DeepADoTS <https://github.com/KDD-OpenSource/DeepADoTS>`_\ : A benchmarking pipeline for anomaly detection on time series data for multiple state-of-the-art deep learning methods.

[**Python**] `NAB: The Numenta Anomaly Benchmark <https://github.com/numenta/NAB>`_\ : NAB is a novel benchmark for evaluating algorithms for anomaly detection in streaming, real-time applications.

[**Python**] `TimeEval <https://github.com/TimeEval/TimeEval>`_\ : An evaluation tool for time series anomaly detection algorithms. Its collection of more than 700 benchmark datasets is a separate download.

[**Python**] `CueObserve <https://github.com/cuebook/CueObserve>`_\ : Anomaly detection on SQL data warehouses and databases.

[**Python**] `Chaos Genius <https://github.com/chaos-genius/chaos_genius>`_\ : ML powered analytics engine for outlier/anomaly detection and root cause analysis. The repository is archived.

[**R**] `CRAN Task View: Anomaly Detection with R <https://cran.r-project.org/web/views/AnomalyDetection.html>`_\ : This CRAN task view contains a list of packages that can be used for anomaly detection with R.

[**R**] `AnomalyDetection <https://github.com/twitter/AnomalyDetection>`_\ : AnomalyDetection is an open-source R package to detect anomalies which is robust, from a statistical standpoint, in the presence of seasonality and an underlying trend. The repository is archived.

[**R**] `anomalize <https://cran.r-project.org/web/packages/anomalize/>`_\ : A "tidy" workflow for detecting anomalies in data. Its authors now recommend ``timetk::anomalize()``.


2.3. Graph Outlier Detection
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

[**Python**] `Python Graph Outlier Detection (PyGOD) <https://github.com/pygod-team/pygod/>`_\ : PyGOD is a Python library for graph outlier detection (anomaly detection). It includes more than 10 latest graph-based detection algorithms


2.4. Image Anomaly Detection
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

[**Python**] `Anomalib <https://github.com/open-edge-platform/anomalib>`_\ : A library of image anomaly detection algorithms with training, benchmarking, and edge inference.


2.5. Streaming and Real-time Detection
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

[**Python**] `River <https://github.com/online-ml/river>`_\ : An online machine learning library whose anomaly module includes streaming detectors such as Half-Space Trees and LODA.

[**Java**] `OpenSearch Anomaly Detection <https://github.com/opensearch-project/anomaly-detection>`_\ : The successor of the Open Distro for Elasticsearch plugin. It builds on Amazon's `Random Cut Forest <https://github.com/aws/random-cut-forest-by-aws>`_ library.


2.6. Datasets
^^^^^^^^^^^^^

**ADBench**\ : 57 tabular datasets with 30 algorithms: https://github.com/Minqi824/ADBench

**TSB-AD**\ : 1,070 curated time series from 40 datasets: https://github.com/TheDatumOrg/TSB-AD

**Loghub**\ : System log datasets for log analytics and anomaly detection: https://github.com/logpai/loghub

**NLP-ADBench**\ : NLP anomaly detection benchmark and datasets: https://github.com/USC-FORTIS/NLP-ADBench

**ELKI Outlier Datasets**\ : https://elki-project.github.io/datasets/outlier

**Outlier Detection DataSets (ODDS)**\ : https://shebuti.com/outlier-detection-datasets-odds/

**Unsupervised Anomaly Detection Dataverse**\ : https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/OPQMVF

**Anomaly Detection Meta-Analysis Benchmarks**\ : https://ir.library.oregonstate.edu/concern/datasets/47429f155

**Skoltech Anomaly Benchmark (SKAB)**\ : https://github.com/waico/skab


----

3. Benchmarks, Tutorials, Books & Courses
-----------------------------------------

3.1. Benchmarks
^^^^^^^^^^^^^^^

=============  ======================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================
Data Types     Paper Title                                                                                             Venue                         Year   Ref                           Materials
=============  ======================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================
Graph          DyGADBench: A Comprehensive Benchmark for Anomaly Detection in Dynamic Graphs                           KDD                           2026   [#Mezhoudi2026DyGADBench]_    `[HTML] <https://fin-ai-lab.telecom-paris.fr/en/publications/dygadbench-a-comprehensive-benchmark-for-anomaly-detection-in-dyn/>`_, `[Code] <https://github.com/Dastamn/dgadb>`_
Tabular        ReTabAD: A Benchmark for Restoring Semantic Context in Tabular Anomaly Detection                        ICLR                          2026   [#Yoon2026ReTabAD]_           `[HTML] <https://proceedings.iclr.cc/paper_files/paper/2026/hash/19ba2b9448d5de25826f6eb408dab194-Abstract-Conference.html>`_, `[Code] <https://github.com/yoonsanghyu/ReTabAD>`_
Tabular        Rethinking Weak Supervision in Anomaly Detection: A Comprehensive Benchmark                             KDD                           2026   [#Yao2026Rethinking]_         `[PDF] <https://arxiv.org/abs/2605.26068>`_, `[Code] <https://github.com/SUFE-AILAB/WSADBench>`_
Time-series    mTSBench: Benchmarking Multivariate Time Series Anomaly Detection and Model Selection at Scale          TMLR                          2026   [#Zhou2026mTSBench]_          `[PDF] <https://arxiv.org/abs/2506.21550>`_, `[Code] <https://github.com/PLAN-Lab/mTSBench>`_
Time-series    European Space Agency Dataset and Benchmark for Real-World Anomaly Detection in Spacecraft Time Series  DMLR                          2026   [#Kotowski2026European]_      `[PDF] <https://data.mlr.press/assets/pdf/v03-23.pdf>`_, `[Code] <https://github.com/kplabs-pl/ESA-ADB>`_
NLP            Text-ADBench: Text Anomaly Detection Benchmark Based on LLM Embeddings                                  TNNLS                         2026   [#Xiao2026TextADBench]_       `[PDF] <https://arxiv.org/abs/2507.12295>`_, `[Code] <https://github.com/jicongfan/Text-Anomaly-Detection-Benchmark>`_
Image          The MVTec AD 2 Dataset: Advanced Scenarios for Unsupervised Anomaly Detection                           IJCV                          2026   [#HecklerKram2026MVTec]_      `[PDF] <https://arxiv.org/abs/2503.21622>`_
NLP            NLP-ADBench: NLP Anomaly Detection Benchmark                                                            EMNLP Findings                2025   [#Li2024NLPADBench]_          `[PDF] <https://arxiv.org/abs/2412.04784>`_, `[Code] <https://github.com/USC-FORTIS/NLP-ADBench>`_
NLP            AD-LLM: Benchmarking Large Language Models for Anomaly Detection                                        ACL Findings                  2025   [#Yang2024ADLLM]_             `[PDF] <https://arxiv.org/abs/2412.11142>`_, `[Code] <https://github.com/USC-FORTIS/AD-LLM>`_
Graph          Unifying Unsupervised Graph-Level Anomaly Detection and Out-of-Distribution Detection: A Benchmark      ICLR                          2025   [#Wang2025Unifying]_          `[HTML] <https://proceedings.iclr.cc/paper_files/paper/2025/hash/e58fa42d4b7a798eef8d0d75098f87ad-Abstract-Conference.html>`_, `[Code] <https://github.com/UB-GOLD/UB-GOLD>`_
Time-series    TAB: Unified Benchmarking of Time Series Anomaly Detection Methods                                      VLDB                          2025   [#Qiu2025TAB]_                `[PDF] <https://arxiv.org/abs/2506.18046>`_, `[Code] <https://github.com/decisionintelligence/TAB>`_
Time-series    The Elephant in the Room: Towards A Reliable Time-Series Anomaly Detection Benchmark                    NeurIPS D&B                   2024   [#Liu2024Elephant]_           `[Homepage] <https://nips.cc/virtual/2024/poster/97690>`_, `[PDF] <https://papers.nips.cc/paper_files/paper/2024/file/c3f3c690b7a99fba16d0efd35cb83b2c-Paper-Datasets_and_Benchmarks_Track.pdf>`_, `[Code] <https://github.com/TheDatumOrg/TSB-AD>`_
Graph          GADBench: Revisiting and Benchmarking Supervised Graph Anomaly Detection                                NeurIPS                       2023   [#Tang2023GADBench]_          `[PDF] <https://arxiv.org/abs/2306.12251>`_, `[Code] <https://github.com/squareRoot3/GADBench>`_
Tabular        ADGym: Design Choices for Deep Anomaly Detection                                                        NeurIPS                       2023   [#Jiang2023adgym]_            `[PDF] <https://arxiv.org/abs/2309.15376>`_, `[Code] <https://github.com/Minqi824/ADGym>`_
Graph          BOND: Benchmarking Unsupervised Outlier Node Detection on Static Attributed Graphs                      NeurIPS                       2022   [#Liu2022Benchmarking]_       `[PDF] <https://arxiv.org/abs/2206.10071>`_, `[Code] <https://github.com/pygod-team/pygod/tree/main/benchmark>`_
Tabular        ADBench: Anomaly Detection Benchmark                                                                    NeurIPS                       2022   [#Han2022Adbench]_            `[PDF] <https://arxiv.org/abs/2206.09426>`_, `[Code] <https://github.com/Minqi824/ADBench>`_
Time-series    Revisiting Time Series Outlier Detection: Definitions and Benchmarks                                    NeurIPS                       2021   [#Lai2021Revisiting]_         `[PDF] <https://openreview.net/pdf?id=r8IvOsnHchr>`_, `[Code] <https://github.com/datamllab/tods/tree/benchmark>`_
Image          MVTec AD — A Comprehensive Real-World Dataset for Unsupervised Anomaly Detection                        CVPR                          2019   [#Bergmann2019MVTec]_         `[PDF] <https://www.mvtec.com/fileadmin/Redaktion/mvtec.com/05_research_teaching/datasets/mvtec_ad.pdf>`_
=============  ======================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================


3.2. Tutorials
^^^^^^^^^^^^^^

==========================================================================================  ============================================  =====  ============================  ==========================================================================================================================================================================
Tutorial Title                                                                              Venue                                         Year   Ref                           Materials
==========================================================================================  ============================================  =====  ============================  ==========================================================================================================================================================================
Foundation Models in Visual Anomaly Detection: Advances, Challenges, and Applications       ICCV                                          2025   [#Zhu2025Foundation]_         `[HTML] <https://sites.google.com/view/iccv2025-tutorial-fm-driven-ad/home>`_
Deep Learning for Graph Anomaly Detection                                                   IJCAI                                         2025   [#Qiao2025Deep]_              `[HTML] <https://sites.google.com/view/ijcai-tutorial-on-ad/home>`_, `[Code] <https://github.com/mala-lab/Awesome-Deep-Graph-Anomaly-Detection>`_
Advances in Time-Series Anomaly Detection: Algorithms, Benchmarks, and Evaluation Measures  KDD                                           2025   [#Paparrizos2025Advances]_    `[HTML] <https://thedatumorg.github.io/TSAD-Tutorial/>`_, `[Code] <https://github.com/thedatumorg/TSAD-Tutorial>`_
Trustworthy Anomaly Detection                                                               SDM                                           2024   [#Yuan2024Trustworthy]_       `[HTML] <https://yuan.shuhan.org/talks/SDM24/>`_
Recent Advances in Anomaly Detection                                                        CVPR                                          2023   [#Pang2023recent]_            `[HTML] <https://sites.google.com/view/cvpr2023-tutorial-on-ad/>`_, `[Video] <https://www.youtube.com/watch?v=dXxrzWeybBo&feature=youtu.be>`_
Deep Learning for Anomaly Detection                                                         WSDM                                          2021   [#Pang2021Deep]_              `[HTML] <https://sites.google.com/site/gspangsite/wsdm21_tutorial>`_
Toward Explainable Deep Anomaly Detection                                                   KDD                                           2021   [#Pang2021Toward]_            `[HTML] <https://sites.google.com/site/gspangsite/kdd21_tutorial>`_
Deep Learning for Anomaly Detection                                                         KDD                                           2020   [#Wang2020Deep]_              `[HTML] <https://sites.google.com/view/kdd2020deepeye/home>`_, `[Video] <https://www.youtube.com/watch?v=Fn0qDbKL3UI&list=PLn0nrSd4xjja7AD3aY9Jxmr820gx59EQC&index=66>`_
Which Outlier Detector Should I use?                                                        ICDM                                          2018   [#Ting2018Which]_             `[PDF] <https://ieeexplore.ieee.org/document/8594824>`_
Outlier detection techniques                                                                ACM SIGKDD                                    2010   [#Kriegel2010Outlier]_        `[PDF] <https://imada.sdu.dk/~zimek/publications/KDD2010/kdd10-outlier-tutorial.pdf>`_
Data mining for anomaly detection                                                           PKDD                                          2008   [#Lazarevic2008Data]_         `[Video] <http://videolectures.net/ecmlpkdd08_lazarevic_dmfa/>`_
==========================================================================================  ============================================  =====  ============================  ==========================================================================================================================================================================


3.3. Books
^^^^^^^^^^

`Outlier Analysis <https://link.springer.com/book/10.1007/978-3-319-47578-3>`_
by Charu Aggarwal: Classical text book covering most of the outlier analysis techniques.
A **must-read** for people in the field of outlier detection. `[Preview.pdf] <http://charuaggarwal.net/outlierbook.pdf>`_

`Outlier Ensembles: An Introduction <https://www.springer.com/gp/book/9783319547640>`_
by Charu Aggarwal and Saket Sathe: Great intro book for ensemble learning in outlier analysis.

`Data Mining: Concepts and Techniques (3rd) <https://www.elsevier.com/books/data-mining-concepts-and-techniques/han/978-0-12-381479-1>`_
by Jiawei Han and Micheline Kamber and Jian Pei: Chapter 12 discusses outlier detection with many key points. `[Google Search] <https://www.google.ca/search?&q=data+mining+jiawei+han&oq=data+ming+jiawei>`_


3.4. Courses/Seminars/Videos
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

**Get started with the Anomaly Detection API (by IBM)**\ :
`[See Website] <https://developer.ibm.com/learningpaths/get-started-anomaly-detection-api/>`_

**Practical Anomaly Detection by appliedAI Institute**\:
`[See Website] <https://transferlab.ai/trainings/practical-anomaly-detection/>`_, `[See Video] <https://www.youtube.com/watch?v=sEoMIDARpJ0&list=PLz6xKPm1Bnd6cDDgct3MDhNWJuPXzsmyW>`_, `[See GitHub] <https://github.com/aai-institute/tfl-training-practical-anomaly-detection>`_

**Coursera Real-Time Cyber Threat Detection and Mitigation partly covers the topic**\ :
`[See Video] <https://www.coursera.org/learn/real-time-cyber-threat-detection>`_

**Machine Learning Specialization, Course 3, by Andrew Ng covers anomaly detection**\ :
`[See Website] <https://www.coursera.org/learn/unsupervised-learning-recommenders-reinforcement-learning>`_

**Udemy Outlier Detection Algorithms in Data Mining and Data Science**\ :
`[See Video] <https://www.udemy.com/outlier-detection-techniques/>`_

**Stanford Data Mining for Cyber Security** also covers part of anomaly detection techniques\ :
`[See Video] <http://web.stanford.edu/class/cs259d/>`_

**UIUC CS 598MCC Network Security (Spring 2013)** includes an introductory anomaly detection lecture by Anupam Das that draws on the survey by Chandola et al.\ :
`[See Website] <https://caesar.web.engr.illinois.edu/courses/CS598.S13/syllabus.html>`_, `[See Slides] <https://caesar.web.engr.illinois.edu/courses/CS598.S13/slides/anupam_anomalydt.ppt>`_


----

4. Papers by Topic
------------------

Papers are listed newest first in each table. Applications are grouped by field, and the key algorithms in 4.2 keep their own order.

4.1. Overview & Survey Papers
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

======================================================================================================================  ==================================  =====  ============================  ==========================================================================================================================================================================
Paper Title                                                                                                             Venue                               Year   Ref                           Materials
======================================================================================================================  ==================================  =====  ============================  ==========================================================================================================================================================================
Anomaly Detection and Generation with Diffusion Models: A Survey                                                        TPAMI                               2026   [#Liu2026Anomaly]_            `[PDF] <https://arxiv.org/abs/2506.09368>`_
Foundation Models and Transformers for Anomaly Detection: A Survey                                                      Information Fusion                  2026   [#Ammar2026Foundation]_       `[PDF] <https://arxiv.org/abs/2507.15905>`_
Multi-Modal Anomaly Detection: A Survey                                                                                 IEEE TBD                            2026   [#Mou2026MultiModal]_         `[PDF] <https://arxiv.org/abs/2608.24937>`_
Deep Learning for Video Anomaly Detection: A Review                                                                     TNNLS                               2026   [#Wu2026Deep]_                `[PDF] <https://arxiv.org/abs/2409.05383>`_, `[Code] <https://github.com/Roc-Ng/DeepVAD>`_
AD-LLM: Benchmarking Large Language Models for Anomaly Detection                                                        ACL Findings                        2025   [#Yang2024ADLLM]_             `[PDF] <https://arxiv.org/abs/2412.11142>`_, `[Code] <https://github.com/USC-FORTIS/AD-LLM>`_
Large Language Models for Anomaly and Out-of-Distribution Detection: A Survey                                           NAACL Findings                      2025   [#Xu2024LLMsurvey]_           `[PDF] <https://arxiv.org/abs/2409.01980>`_
Deep Learning Advancements in Anomaly Detection: A Comprehensive Survey                                                 IEEE IoTJ                           2025   [#Huang2025Deep]_             `[PDF] <https://arxiv.org/abs/2503.13195>`_
Graph Anomaly Detection in Time Series: A Survey                                                                        TPAMI                               2025   [#Ho2025Graph]_               `[PDF] <https://arxiv.org/abs/2302.00058>`_
Deep Graph Anomaly Detection: A Survey and New Perspectives                                                             TKDE                                2025   [#Qiao2025DeepGraph]_         `[PDF] <https://arxiv.org/abs/2409.09957>`_, `[Code] <https://github.com/mala-lab/Awesome-Deep-Graph-Anomaly-Detection>`_
A Survey on RGB, 3D, and Multimodal Approaches for Unsupervised Industrial Image Anomaly Detection                      Information Fusion                  2025   [#Lin2025Survey]_             `[PDF] <https://arxiv.org/abs/2410.21982>`_, `[Code] <https://github.com/Sunny5250/Awesome-Multi-Setting-UIAD>`_
Generalized Out-of-Distribution Detection and Beyond in Vision Language Model Era: A Survey                             TMLR                                2025   [#Miyai2025Generalized]_      `[PDF] <https://arxiv.org/abs/2407.21794>`_
Self-Supervised Anomaly Detection in Computer Vision and Beyond: A Survey and Outlook                                   Neural Networks                     2024   [#Hojjati2022Self]_           `[PDF] <https://arxiv.org/pdf/2205.05173.pdf>`_
Deep Learning for Time Series Anomaly Detection: A Survey                                                               CSUR                                2024   [#Darban2024Deep]_            `[PDF] <https://arxiv.org/abs/2211.05244>`_, `[Code] <https://github.com/zamanzadeh/ts-anomaly-benchmark>`_
Deep Industrial Image Anomaly Detection: A Survey                                                                       Machine Intelligence Research       2024   [#Liu2024Deep]_               `[PDF] <https://arxiv.org/abs/2301.11514>`_, `[Code] <https://github.com/M-3LAB/awesome-industrial-anomaly-detection>`_
Generalized Out-of-Distribution Detection: A Survey                                                                     IJCV                                2024   [#Yang2024Generalized]_       `[PDF] <https://arxiv.org/abs/2110.11334>`_
Weakly supervised anomaly detection: A survey                                                                           Preprint                            2023   [#Jiang2023weakly]_           `[PDF] <https://arxiv.org/abs/2302.04549>`_, `[PDF] <https://github.com/yzhao062/wsad>`_
Deep Learning for Anomaly Detection in Log Data: A Survey                                                               Machine Learning with Applications  2023   [#Landauer2023Deep]_          `[PDF] <https://arxiv.org/abs/2207.03820>`_
A Unified Survey on Anomaly, Novelty, Open-Set, and Out-of-Distribution Detection: Solutions and Future Challenges      TMLR                                2022   [#Salehi2021A]_               `[PDF] <https://arxiv.org/pdf/2110.14051.pdf>`_
Deep Learning for Anomaly Detection: A Review                                                                           CSUR                                2021   [#Pang2020Deep]_              `[PDF] <https://arxiv.org/pdf/2007.02500.pdf>`_
A Comprehensive Survey on Graph Anomaly Detection with Deep Learning                                                    TKDE                                2021   [#Ma2021A]_                   `[PDF] <https://arxiv.org/pdf/2106.07178.pdf>`_
Revisiting Time Series Outlier Detection: Definitions and Benchmarks                                                    NeurIPS                             2021   [#Lai2021Revisiting]_         `[PDF] <https://openreview.net/pdf?id=r8IvOsnHchr>`_, `[Code] <https://github.com/datamllab/tods/tree/benchmark>`_
A review on outlier/anomaly detection in time series data                                                               CSUR                                2021   [#BlazquezGarcia2021review]_  `[PDF] <https://arxiv.org/abs/2002.04236>`_
Anomalous Example Detection in Deep Learning: A Survey                                                                  IEEE Access                         2020   [#Bulusu2020Deep]_            `[PDF] <https://arxiv.org/pdf/2003.06979.pdf>`_
Anomaly detection in univariate time-series: A survey on the state-of-the-art                                           Preprint                            2020   [#Braei2020Anomaly]_          `[PDF] <https://arxiv.org/pdf/2004.00433.pdf>`_
Research Issues in Outlier Detection                                                                                    Book Chapter                        2019   [#Suri2019Research]_          `[HTML] <https://link.springer.com/chapter/10.1007/978-3-030-05127-3_3>`_
Quantitative comparison of unsupervised anomaly detection algorithms for intrusion detection                            SAC                                 2019   [#Falcao2019Quantitative]_    `[HTML] <https://dl.acm.org/citation.cfm?id=3297314>`_
Progress in Outlier Detection Techniques: A Survey                                                                      IEEE Access                         2019   [#Wang2019Progress]_          `[PDF] <https://ieeexplore.ieee.org/iel7/6287639/8600701/08786096.pdf>`_
Deep learning for anomaly detection: A survey                                                                           Preprint                            2019   [#Chalapathy2019Deep]_        `[PDF] <https://arxiv.org/pdf/1901.03407.pdf>`_
A comparative evaluation of outlier detection algorithms: Experiments and analyses                                      Pattern Recognition                 2018   [#Domingues2018A]_            `[PDF] <https://www.researchgate.net/publication/320025854_A_comparative_evaluation_of_outlier_detection_algorithms_Experiments_and_analyses>`_
On the evaluation of unsupervised outlier detection: measures, datasets, and an empirical study                         DMKD                                2016   [#Campos2016On]_              `[HTML] <https://link.springer.com/article/10.1007/s10618-015-0444-8>`_, `[SLIDES] <https://imada.sdu.dk/~zimek/InvitedTalks/TUVienna-2016-05-18-outlier-evaluation.pdf>`_
A comparative evaluation of unsupervised anomaly detection algorithms for multivariate data                             PLOS ONE                            2016   [#Goldstein2016A]_            `[PDF] <http://journals.plos.org/plosone/article/file?id=10.1371/journal.pone.0152173&type=printable>`_
A meta-analysis of the anomaly detection problem                                                                        Preprint                            2015   [#Emmott2015A]_               `[PDF] <https://arxiv.org/pdf/1503.01158.pdf>`_
Anomaly detection: A survey                                                                                             CSUR                                2009   [#Chandola2009Anomaly]_       `[PDF] <https://www.vs.inf.ethz.ch/edu/HS2011/CPS/papers/chandola09_anomaly-detection-survey.pdf>`_
A survey of outlier detection methodologies                                                                             ARTIF INTELL REV                    2004   [#Hodge2004A]_                `[PDF] <https://www-users.cs.york.ac.uk/vicky/myPapers/Hodge+Austin_OutlierDetection_AIRE381.pdf>`_
======================================================================================================================  ==================================  =====  ============================  ==========================================================================================================================================================================


4.2. Key Algorithms
^^^^^^^^^^^^^^^^^^^

`Python Outlier Detection (PyOD) <https://github.com/yzhao062/pyod>`_ implements these algorithms, with a single autoencoder in place of the autoencoder ensemble.

====================  =================================================================================================  =================================  =====  ===========================  ==============================================================================================================================================================================================
Abbreviation          Paper Title                                                                                        Venue                              Year   Ref                          Materials
====================  =================================================================================================  =================================  =====  ===========================  ==============================================================================================================================================================================================
kNN                   Efficient algorithms for mining outliers from large data sets                                      ACM SIGMOD Record                  2000   [#Ramaswamy2000Efficient]_   `[HTML] <https://doi.org/10.1145/342009.335437>`_
KNN                   Fast outlier detection in high dimensional spaces                                                  PKDD                               2002   [#Angiulli2002Fast]_         `[PDF] <https://www.researchgate.net/profile/Clara_Pizzuti/publication/220699183_Fast_Outlier_Detection_in_High_Dimensional_Spaces/links/542ea6a60cf27e39fa9635c6.pdf>`_
LOF                   LOF: identifying density-based local outliers                                                      ACM SIGMOD Record                  2000   [#Breunig2000LOF]_           `[PDF] <http://www.dbs.ifi.lmu.de/Publikationen/Papers/LOF.pdf>`_
IForest               Isolation forest                                                                                   ICDM                               2008   [#Liu2008Isolation]_         `[PDF] <https://cs.nju.edu.cn/zhouzh/zhouzh.files/publication/icdm08b.pdf>`_
OCSVM                 Estimating the support of a high-dimensional distribution                                          Neural Computation                 2001   [#Scholkopf2001Estimating]_  `[PDF] <https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/tr-99-87.pdf>`_
AutoEncoder Ensemble  Outlier detection with autoencoder ensembles                                                       SDM                                2017   [#Chen2017Outlier]_          `[PDF] <http://saketsathe.net/downloads/autoencode.pdf>`_
COPOD                 COPOD: Copula-Based Outlier Detection                                                              ICDM                               2020   [#Li2020COPOD]_              `[PDF] <https://arxiv.org/abs/2009.09463>`_
ECOD                  ECOD: Unsupervised Outlier Detection Using Empirical Cumulative Distribution Functions             TKDE                               2022   [#Li2021ECOD]_               `[PDF] <https://arxiv.org/abs/2201.00382>`_
====================  =================================================================================================  =================================  =====  ===========================  ==============================================================================================================================================================================================


4.3. Outlier Detection with Neural Networks
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

==================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================
Paper Title                                                                                         Venue                         Year   Ref                           Materials
==================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================
Denoising without Diffusion: Fixed-Noise Denoiser Anomaly Detection in Tabular Data                 ICML                          2026   [#Hirth2026Denoising]_        `[HTML] <https://proceedings.mlr.press/v306/hirth26a.html>`_
Towards One-for-All Anomaly Detection for Tabular Data                                              ICML                          2026   [#Li2026OneforAll]_           `[HTML] <https://proceedings.mlr.press/v306/li26du.html>`_, `[Code] <https://github.com/Shiy-Li/OFA-TAD>`_
Scalable, Explainable and Provably Robust Anomaly Detection with One-Step Flow Matching             NeurIPS                       2025   [#Li2025Scalable]_            `[HTML] <https://papers.nips.cc/paper_files/paper/2025/hash/7f2223201858b6ff4cc1832d8856459b-Abstract-Conference.html>`_, `[Code] <https://github.com/ZhongLIFR/TCCM-NIPS>`_
On Diffusion Modeling for Anomaly Detection                                                         ICLR                          2024   [#Livernoche2024Diffusion]_   `[HTML] <https://proceedings.iclr.cc/paper_files/paper/2024/hash/6dfd16ff880a63fee9f6469fee58a496-Abstract-Conference.html>`_, `[Code] <https://github.com/vicliv/DTE>`_
Fascinating Supervisory Signals and Where to Find Them: Deep Anomaly Detection with Scale Learning  ICML                          2023   [#Xu2023Fascinating]_         `[PDF] <https://arxiv.org/abs/2305.16114>`_, `[Code] <https://github.com/xuhongzuo/scale-learning>`_
MAD-GAN: Multivariate Anomaly Detection for Time Series Data with Generative Adversarial Networks   ICANN                         2019   [#Li2019MAD]_                 `[PDF] <https://arxiv.org/pdf/1901.04997.pdf>`_, `[Code] <https://github.com/LiDan456/MAD-GANs>`_
Generative Adversarial Active Learning for Unsupervised Outlier Detection                           TKDE                          2019   [#Liu2019Generative]_         `[PDF] <https://arxiv.org/pdf/1809.10816.pdf>`_, `[Code] <https://github.com/leibinghe/GAAL-based-outlier-detection>`_
Deep Anomaly Detection with Outlier Exposure                                                        ICLR                          2019   [#Hendrycks2019Deep]_         `[PDF] <https://arxiv.org/pdf/1812.04606.pdf>`_, `[Code] <https://github.com/hendrycks/outlier-exposure>`_
Unsupervised Anomaly Detection With LSTM Neural Networks                                            TNNLS                         2019   [#Ergen2019Unsupervised]_     `[PDF] <https://arxiv.org/pdf/1710.09207.pdf>`_, `[IEEE] <https://ieeexplore.ieee.org/document/8836638>`_,
Effective End-to-end Unsupervised Outlier Detection via Inlier Priority of Discriminative Network   NeurIPS                       2019   [#Wang2019Effective]_         `[PDF] <https://papers.nips.cc/paper/8830-effective-end-to-end-unsupervised-outlier-detection-via-inlier-priority-of-discriminative-network.pdf>`_ `[Code] <https://github.com/demonzyj56/E3Outlier>`_
Detecting spacecraft anomalies using lstms and nonparametric dynamic thresholding                   KDD                           2018   [#Hundman2018Detecting]_      `[PDF] <https://arxiv.org/pdf/1802.04431.pdf>`_, `[Code] <https://github.com/khundman/telemanom>`_
Deep Autoencoding Gaussian Mixture Model for Unsupervised Anomaly Detection                         ICLR                          2018   [#Zong2018Deep]_              `[PDF] <http://www.cs.ucsb.edu/~bzong/doc/iclr18-dagmm.pdf>`_, `[Code] <https://github.com/danieltan07/dagmm>`_
==================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================


4.4. Automated Outlier Detection
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

============================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================
Paper Title                                                                                                   Venue                         Year   Ref                           Materials
============================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================
Automatic Unsupervised Ensemble Outlier Model Selection                                                       ICML                          2026   [#Phan2026Automatic]_         `[HTML] <https://proceedings.mlr.press/v306/phan26a.html>`_, `[Code] <https://github.com/ph-phuc/MetaEns>`_
Fast Unsupervised Deep Outlier Model Selection with Hypernetworks                                             KDD                           2024   [#Ding2024HYPER]_             `[PDF] <https://arxiv.org/abs/2307.10529>`_, `[Code] <https://github.com/xyvivian/HYPER>`_
HPOD: Hyperparameter Optimization for Unsupervised Outlier Detection                                          AutoML                        2024   [#Zhao2024HPOD]_              `[PDF] <https://arxiv.org/abs/2208.11727>`_, `[Code] <https://github.com/yzhao062/HPOD>`_
DSV: An Alignment Validation Loss for Self-supervised Outlier Model Selection                                 ECML-PKDD                     2023   [#Yoo2023DSV]_                `[PDF] <https://arxiv.org/abs/2307.06534>`_, `[Code] <https://github.com/jaeminyoo/DSV>`_
The Need for Unsupervised Outlier Model Selection: A Review and Evaluation of Internal Evaluation Strategies  SIGKDD Explorations           2023   [#Ma2023UOMS]_                `[HTML] <https://dl.acm.org/doi/abs/10.1145/3606274.3606277>`_, `[Code] <https://github.com/yzhao062/UOMS>`_
AutoML: state of the art with a focus on anomaly detection, challenges, and research directions               Int J Data Sci Anal           2022   [#Bahri2022automl]_           `[PDF] <https://www.researchgate.net/publication/358364044_AutoML_state_of_the_art_with_a_focus_on_anomaly_detection_challenges_and_research_directions>`_
Toward Unsupervised Outlier Model Selection                                                                   ICDM                          2022   [#Zhao2022ELECT]_             `[PDF] <https://arxiv.org/abs/2211.01834>`_, `[Code] <https://github.com/yzhao062/ELECT>`_
Automated Anomaly Detection via Curiosity-Guided Search and Self-Imitation Learning                           TNNLS                         2022   [#Li2020AutoOD]_              `[PDF] <https://arxiv.org/pdf/2006.11321.pdf>`_
Automatic Unsupervised Outlier Model Selection                                                                NeurIPS                       2021   [#Zhao2020Automating]_        `[PDF] <https://openreview.net/forum?id=KCd-3Pz8VjM>`_, `[Code] <https://github.com/yzhao062/MetaOD>`_
============================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================


4.5. Weakly-Supervised Methods
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

=================================================================================================  ============================  =====  =============================  ==============================================================================================================================================================================================
Paper Title                                                                                        Venue                         Year   Ref                            Materials
=================================================================================================  ============================  =====  =============================  ==============================================================================================================================================================================================
Weakly Supervised Anomaly Detection via Dual-Tailed Kernel                                         ICML                          2025   [#Durani2025Weakly]_           `[HTML] <https://proceedings.mlr.press/v267/durani25a.html>`_
NNG-Mix: Improving Semi-supervised Anomaly Detection with Pseudo-anomaly Generation                TNNLS                         2024   [#Dong2024NNGMix]_             `[PDF] <https://arxiv.org/abs/2311.11961>`_, `[Code] <https://github.com/donghao51/NNG-Mix>`_
ADMoE: Anomaly Detection with Mixture-of-Experts from Noisy Labels                                 AAAI                          2023   [#Zhao2023ADMoE]_              `[PDF] <https://arxiv.org/abs/2208.11290>`_
Feature Encoding With Autoencoders for Weakly Supervised Anomaly Detection                         TNNLS                         2021   [#Zhou2021Feature]_            `[PDF] <https://arxiv.org/pdf/2105.10500.pdf>`_, `[Code] <https://github.com/yj-zhou/Feature_Encoding_with_AutoEncoders_for_Weakly-supervised_Anomaly_Detection>`_
XGBOD: improving supervised outlier detection with unsupervised representation learning            IJCNN                         2018   [#Zhao2018Xgbod]_              `[PDF] <https://arxiv.org/abs/1912.00290>`_
=================================================================================================  ============================  =====  =============================  ==============================================================================================================================================================================================


4.6. Time Series Outlier Detection
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

=====================================================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================
Paper Title                                                                                                                            Venue                         Year   Ref                           Materials
=====================================================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================
Formally Exploring Time-Series Anomaly Detection Evaluation Metrics                                                                    AISTATS                       2026   [#Wagner2026Formally]_        `[HTML] <https://proceedings.mlr.press/v300/wagner26a.html>`_
Complexity- and Statistics-Guided Anomaly Detection in Time Series Foundation Models                                                   ICLR                          2026   [#Kim2026Complexity]_         `[HTML] <https://proceedings.iclr.cc/paper_files/paper/2026/hash/d06768735ce7d11ade5baef7099b4e05-Abstract-Conference.html>`_
VUS: Effective and Efficient Accuracy Measures for Time-Series Anomaly Detection                                                       VLDB Journal                  2025   [#Boniol2025VUS]_             `[PDF] <https://arxiv.org/abs/2502.13318>`_, `[Code] <https://github.com/TheDatumOrg/VUS>`_
MSAD: A Deep Dive into Model Selection for Time series Anomaly Detection                                                               VLDB Journal                  2025   [#Sylligardos2025MSAD]_       `[PDF] <https://arxiv.org/abs/2510.26643>`_, `[Code] <https://github.com/sylligardos/MSADv2>`_
PATE: Proximity-Aware Time series anomaly Evaluation                                                                                   KDD                           2024   [#Ghorbani2024PATE]_          `[PDF] <https://arxiv.org/abs/2405.12096>`_, `[Code] <https://github.com/Raminghorbanii/PATE>`_
Drift doesn't matter: dynamic decomposition with diffusion reconstruction for unstable multivariate time series anomaly detection      NeurIPS                       2023   [#Wang2023Drift]_             `[PDF] <https://openreview.net/pdf?id=aW5bSuduF1>`_, `[Code] <https://github.com/ForestsKing/D3R>`_
Graph-Augmented Normalizing Flows for Anomaly Detection of Multiple Time Series                                                        ICLR                          2022   [#Dai2022Graph]_              `[PDF] <https://openreview.net/pdf?id=45L_dgP48Vd>`_, `[Code] <https://github.com/EnyanDai/GANF>`_
Revisiting Time Series Outlier Detection: Definitions and Benchmarks                                                                   NeurIPS                       2021   [#Lai2021Revisiting]_         `[PDF] <https://openreview.net/pdf?id=r8IvOsnHchr>`_, `[Code] <https://github.com/datamllab/tods/tree/benchmark>`_
Time-Series Anomaly Detection Service at Microsoft                                                                                     KDD                           2019   [#Ren2019Time]_               `[PDF] <https://arxiv.org/pdf/1906.03821.pdf>`_
Detecting spacecraft anomalies using lstms and nonparametric dynamic thresholding                                                      KDD                           2018   [#Hundman2018Detecting]_      `[PDF] <https://arxiv.org/pdf/1802.04431.pdf>`_, `[Code] <https://github.com/khundman/telemanom>`_
Outlier detection for temporal data: A survey                                                                                          TKDE                          2014   [#Gupta2014Outlier]_          `[PDF] <https://www.microsoft.com/en-us/research/wp-content/uploads/2014/01/gupta14_tkde.pdf>`_
=====================================================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================


4.7. Graph & Network Outlier Detection
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

=================================================================================================  ==============================  =====  =============================  ==========================================================================================================================================================================
Paper Title                                                                                        Venue                           Year   Ref                            Materials
=================================================================================================  ==============================  =====  =============================  ==========================================================================================================================================================================
OwlEye: Zero-Shot Learner for Cross-Domain Graph Data Anomaly Detection                            ICLR                            2026   [#Zheng2026OwlEye]_            `[HTML] <https://proceedings.iclr.cc/paper_files/paper/2026/hash/387982dbf23d9975c7fc45813dd3dabc-Abstract-Conference.html>`_, `[Code] <https://github.com/zhenglecheng/ICLR-2026-OWLEYE>`_
Generalist Graph Anomaly Detection via Prototype-Based Distillation                                ICML                            2026   [#Xu2026Generalist]_           `[HTML] <https://proceedings.mlr.press/v306/xu26g.html>`_, `[Code] <https://github.com/yimingxu24/ProMoS>`_
DP-DGAD: A Generalist Dynamic Graph Anomaly Detector with Dynamic Prototypes                       WWW                             2026   [#Zheng2026DPDGAD]_            `[PDF] <https://arxiv.org/abs/2508.00664>`_, `[Code] <https://github.com/Jackmeory/WWW2026-DP-DGAD>`_
Association-Focused Path Aggregation for Graph Fraud Detection                                     NeurIPS                         2025   [#Qiu2025AssociationFocused]_  `[HTML] <https://proceedings.neurips.cc/paper_files/paper/2025/hash/09265e2568cf7a6ff47b506acbc2c6eb-Abstract-Conference.html>`_, `[Code] <https://github.com/horrible-dong/GPA>`_
UniGAD: Unifying Multi-level Graph Anomaly Detection                                               NeurIPS                         2024   [#Lin2024UniGAD]_              `[HTML] <https://proceedings.neurips.cc/paper_files/paper/2024/hash/f57de20ab7bb1540bcac55266ebb5401-Abstract-Conference.html>`_, `[Code] <https://github.com/lllyyq1121/UniGAD>`_
ARC: A Generalist Graph Anomaly Detector with In-Context Learning                                  NeurIPS                         2024   [#Liu2024ARC]_                 `[HTML] <https://proceedings.neurips.cc/paper_files/paper/2024/hash/5acb720a361eecb34ee62d356859d246-Abstract-Conference.html>`_, `[Code] <https://github.com/yixinliu233/ARC>`_
A Comprehensive Survey on Graph Anomaly Detection with Deep Learning                               TKDE                            2021   [#Ma2021A]_                    `[PDF] <https://arxiv.org/pdf/2106.07178.pdf>`_
Outlier Detection in Graphs: A Study on the Impact of Multiple Graph Models                        ComSIS                          2019   [#Campos2019Outlier]_          `[PDF] <http://www.comsis.org/pdf.php?id=wims-8671>`_
Graph based anomaly detection and description: a survey                                            DMKD                            2015   [#Akoglu2015Graph]_            `[PDF] <https://arxiv.org/pdf/1404.4679.pdf>`_
Anomaly detection in dynamic networks: a survey                                                    WIREs Computational Statistics  2015   [#Ranshous2015Anomaly]_        `[PDF] <https://onlinelibrary.wiley.com/doi/pdf/10.1002/wics.1347>`_
=================================================================================================  ==============================  =====  =============================  ==========================================================================================================================================================================


4.8. Image and Video Anomaly Detection
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

==============================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================
Paper Title                                                                                                     Venue                         Year   Ref                           Materials
==============================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================
The MVTec AD 2 Dataset: Advanced Scenarios for Unsupervised Anomaly Detection                                   IJCV                          2026   [#HecklerKram2026MVTec]_      `[PDF] <https://arxiv.org/abs/2503.21622>`_
Dinomaly: The Less Is More Philosophy in Multi-Class Unsupervised Anomaly Detection                             CVPR                          2025   [#Guo2025Dinomaly]_           `[PDF] <https://arxiv.org/abs/2405.14325>`_, `[Code] <https://github.com/guojiajeremy/Dinomaly>`_
AnomalyDINO: Boosting Patch-based Few-shot Anomaly Detection with DINOv2                                        WACV                          2025   [#Damm2025AnomalyDINO]_       `[PDF] <https://arxiv.org/abs/2405.14529>`_, `[Code] <https://github.com/dammsi/AnomalyDINO>`_
MedIAnomaly: A comparative study of anomaly detection in medical images                                         Medical Image Analysis        2025   [#Cai2025MedIAnomaly]_        `[PDF] <https://arxiv.org/abs/2404.04518>`_, `[Code] <https://github.com/caiyu6666/MedIAnomaly>`_
Real-IAD: A Real-World Multi-View Dataset for Benchmarking Versatile Industrial Anomaly Detection               CVPR                          2024   [#Wang2024RealIAD]_           `[PDF] <https://arxiv.org/abs/2403.12580>`_, `[Code] <https://github.com/Tencent/AnomalyDetection_Real-IAD>`_
MuSc: Zero-Shot Industrial Anomaly Classification and Segmentation with Mutual Scoring of the Unlabeled Images  ICLR                          2024   [#Li2024MuSc]_                `[PDF] <https://arxiv.org/abs/2401.16753>`_, `[Code] <https://github.com/xrli-U/MuSc>`_
Advancing Video Anomaly Detection: A Concise Review and a New Dataset                                           NeurIPS                       2024   [#Zhu2024Advancing]_          `[PDF] <https://arxiv.org/abs/2402.04857>`_, `[Code] <https://github.com/Tom-roujiang/MSAD>`_
Real3D-AD: A Dataset of Point Cloud Anomaly Detection                                                           NeurIPS                       2023   [#Liu2023Real3DAD]_           `[PDF] <https://arxiv.org/abs/2309.13226>`_, `[Code] <https://github.com/M-3LAB/Real3D-AD>`_
SPot-the-Difference Self-Supervised Pre-training for Anomaly Detection and Segmentation                         ECCV                          2022   [#Zou2022SPottheDifference]_  `[PDF] <https://arxiv.org/abs/2207.14315>`_, `[Code] <https://github.com/amazon-science/spot-diff>`_
Towards Total Recall in Industrial Anomaly Detection                                                            CVPR                          2022   [#Roth2022Total]_             `[PDF] <https://arxiv.org/abs/2106.08265>`_, `[Code] <https://github.com/amazon-science/patchcore-inspection>`_
A Unified Model for Multi-class Anomaly Detection                                                               NeurIPS                       2022   [#You2022Unified]_            `[PDF] <https://arxiv.org/abs/2206.03687>`_, `[Code] <https://github.com/zhiyuanyou/UniAD>`_
Weakly-supervised Video Anomaly Detection with Robust Temporal Feature Magnitude Learning                       ICCV                          2021   [#Tian2021Weaklysupervised]_  `[PDF] <https://arxiv.org/abs/2101.10030>`_, `[Code] <https://github.com/tianyu0207/RTFM>`_
Not only Look, but also Listen: Learning Multimodal Violence Detection under Weak Supervision                   ECCV                          2020   [#Wu2020Not]_                 `[PDF] <https://arxiv.org/abs/2007.04687>`_, `[Code] <https://github.com/Roc-Ng/XDVioDet>`_
MVTec AD — A Comprehensive Real-World Dataset for Unsupervised Anomaly Detection                                CVPR                          2019   [#Bergmann2019MVTec]_         `[PDF] <https://www.mvtec.com/fileadmin/Redaktion/mvtec.com/05_research_teaching/datasets/mvtec_ad.pdf>`_
==============================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================


4.9. Machine Learning Systems for Outlier Detection
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This section summarizes a list of systems for outlier detection, which may
overlap with the section of tools and libraries.

=================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================
Paper Title                                                                                        Venue                         Year   Ref                           Materials
=================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================
TOD: GPU-accelerated Outlier Detection via Tensor Operations                                       VLDB                          2023   [#Zhao2021TOD]_               `[PDF] <https://arxiv.org/pdf/2110.14007.pdf>`_, `[Code] <https://github.com/yzhao062/pytod>`_
SUOD: Accelerating Large-Scale Unsupervised Heterogeneous Outlier Detection                        MLSys                         2021   [#Zhao2021SUOD]_              `[PDF] <https://arxiv.org/pdf/2003.05731.pdf>`_, `[Code] <https://github.com/yzhao062/suod>`_
TODS: An Automated Time Series Outlier Detection System                                            AAAI Demo                     2021   [#Lai2021TODS]_               `[PDF] <https://arxiv.org/abs/2009.09822>`_, `[Code] <https://github.com/datamllab/tods>`_
PyOD: A Python Toolbox for Scalable Outlier Detection                                              JMLR                          2019   [#Zhao2019PYOD]_              `[PDF] <https://www.jmlr.org/papers/volume20/19-011/19-011.pdf>`_, `[Code] <https://github.com/yzhao062/pyod>`_
=================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================


4.10. Interpretability
^^^^^^^^^^^^^^^^^^^^^^

=================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================
Paper Title                                                                                        Venue                         Year   Ref                           Materials
=================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================
DCFO: Density-Based Counterfactuals for Outliers                                                   KDD                           2026   [#Amico2026DCFO]_             `[PDF] <https://arxiv.org/abs/2512.10659>`_
A Survey on Explainable Anomaly Detection                                                          TKDD                          2023   [#Li2023XAD]_                 `[HTML] <https://dl.acm.org/doi/10.1145/3609333>`_
Explainable Contextual Anomaly Detection Using Quantile Regression Forests                         DMKD                          2023   [#Li2023QCAD]_                `[HTML] <https://link.springer.com/article/10.1007/s10618-023-00967-z>`_
A survey on outlier explanations                                                                   VLDB Journal                  2022   [#Panjei2022survey]_          `[HTML] <https://pmc.ncbi.nlm.nih.gov/articles/PMC8789379/>`_
Beyond Outlier Detection: Outlier Interpretation by Attention-Guided Triplet Deviation Network     WWW                           2021   [#Xu2021Beyond]_              `[PDF] <https://jiansonglei.github.io/files/21WWW.pdf>`_
Explainable Deep One-Class Classification                                                          ICLR                          2021   [#Liznerski2021Explainable]_  `[PDF] <https://arxiv.org/abs/2007.01760>`_, `[Code] <https://github.com/liznerski/fcdd>`_
Sequential Feature Explanations for Anomaly Detection                                              TKDD                          2019   [#Siddiqui2019Sequential]_    `[HTML] <https://dl.acm.org/citation.cfm?id=3230666>`_
Explaining Anomalies in Groups with Characterizing Subspace Rules                                  DMKD                          2018   [#Macha2018Explaining]_       `[PDF] <https://arxiv.org/abs/1708.05929>`_
Beyond Outlier Detection: LookOut for Pictorial Explanation                                        ECML-PKDD                     2018   [#Gupta2018Beyond]_           `[HTML] <https://research.snap.com/publications/beyond-outlier-detection-lookout-for-pictorial-explanation.html>`_
Contextual outlier interpretation                                                                  IJCAI                         2018   [#Liu2018Contextual]_         `[PDF] <https://arxiv.org/pdf/1711.10589.pdf>`_
Mining multidimensional contextual outliers from categorical relational data                       IDA                           2015   [#Tang2015Mining]_            `[PDF] <http://www.cs.sfu.ca/~jpei/publications/Contextual%20outliers.pdf>`_
Discriminative features for identifying and interpreting outliers                                  ICDE                          2014   [#Dang2014Discriminative]_    `[PDF] <https://ieeexplore.ieee.org/abstract/document/6816642>`_
=================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================


4.11. Outlier Detection in Evolving Data
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

==================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================
Paper Title                                                                                         Venue                         Year   Ref                           Materials
==================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================
SEAD: Unsupervised Ensemble of Streaming Anomaly Detectors                                          ICML                          2025   [#Shah2025SEAD]_              `[HTML] <https://proceedings.mlr.press/v267/shah25c.html>`_
Online Isolation Forest                                                                             ICML                          2024   [#Leveni2024Online]_          `[HTML] <https://proceedings.mlr.press/v235/leveni24a.html>`_, `[Code] <https://github.com/ineveLoppiliF/Online-Isolation-Forest>`_
Adaptive Model Pooling for Online Deep Anomaly Detection from a Complex Evolving Data Stream        KDD                           2022   [#Yoon2022ARCUS]_             `[PDF] <https://dl.acm.org/doi/pdf/10.1145/3534678.3539348>`_, `[Github] <https://github.com/kaist-dmlab/ARCUS>`_, `[Slide] <https://drive.google.com/file/d/1JhrnEj1vScqGy69cfNUpfTjQYZh-vj_D/view>`_
Multiple Dynamic Outlier-Detection from a Data Stream by Exploiting Duality of Data and Queries     SIGMOD                        2021   [#Yoon2021MDUAL]_             `[PDF] <https://dl.acm.org/doi/pdf/10.1145/3448016.3452810>`_, `[Github] <https://github.com/kaist-dmlab/MDUAL>`_, `[Slide] <https://drive.google.com/file/d/1wmkkKCAcF9Dk8Wg49WnJF4U--lbtWy9J/view>`_
MIDAS: Microcluster-Based Detector of Anomalies in Edge Streams                                     AAAI                          2020   [#Bhatia2020MIDAS]_           `[PDF] <https://arxiv.org/abs/1911.04464>`_, `[Github] <https://github.com/bhatiasiddharth/MIDAS>`_
Ultrafast Local Outlier Detection from a Data Stream with Stationary Region Skipping                KDD                           2020   [#Yoon2020STARE]_             `[PDF] <https://dl.acm.org/doi/pdf/10.1145/3394486.3403171>`_, `[Github] <https://github.com/kaist-dmlab/STARE>`_, `[Slide] <https://drive.google.com/file/d/11y7Gs703SKJBkPZ4nKKgua__dHXXMbkV/view?usp=sharing>`_
NETS: Extremely Fast Outlier Detection from a Data Stream via Set-Based Processing                  VLDB                          2019   [#Yoon2019NETS]_              `[PDF] <http://www.vldb.org/pvldb/vol12/p1303-yoon.pdf>`_, `[Github] <https://github.com/kaist-dmlab/NETS>`_
A Survey on Anomaly detection in Evolving Data: [with Application to Forest Fire Risk Prediction]   SIGKDD Explorations           2018   [#Salehi2018A]_               `[PDF] <http://www.kdd.org/exploration_files/20-1-Article2.pdf>`_
xStream: Outlier Detection in Feature-Evolving Data Streams                                         SIGKDD                        2018   [#Manzoor2018Outlier]_        `[HTML] <https://doi.org/10.1145/3219819.3220107>`_, `[Github] <https://cmuxstream.github.io/>`_
Unsupervised real-time anomaly detection for streaming data                                         Neurocomputing                2017   [#Ahmad2017Unsupervised]_     `[PDF] <https://www.researchgate.net/publication/317325599_Unsupervised_real-time_anomaly_detection_for_streaming_data>`_
Evaluating Real-Time Anomaly Detection Algorithms--The Numenta Anomaly Benchmark                    ICMLA                         2015   [#Lavin2015Evaluating]_       `[PDF] <https://arxiv.org/pdf/1510.03336.pdf>`_, `[Github] <https://github.com/numenta/NAB>`_
==================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================


4.12. Emerging and Interesting Topics
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

=================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================
Paper Title                                                                                        Venue                         Year   Ref                           Materials
=================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================
AD-LLM: Benchmarking Large Language Models for Anomaly Detection                                   ACL Findings                  2025   [#Yang2024ADLLM]_             `[PDF] <https://arxiv.org/abs/2412.11142>`_, `[Code] <https://github.com/USC-FORTIS/AD-LLM>`_
Robust Conformal Outlier Detection under Contaminated Reference Data                               ICML                          2025   [#Bashari2025Robust]_         `[PDF] <https://arxiv.org/abs/2502.04807>`_, `[Code] <https://github.com/Meshiba/robust-conformal-od>`_
Testing for Outliers with Conformal p-values                                                       Annals of Statistics          2023   [#Bates2023Testing]_          `[PDF] <https://arxiv.org/abs/2104.08279>`_, `[Code] <https://github.com/msesia/conditional-conformal-pvalues>`_
Latent Outlier Exposure for Anomaly Detection with Contaminated Data                               ICML                          2022   [#Qiu2022Latent]_             `[PDF] <https://arxiv.org/abs/2202.08088>`_, `[Code] <https://github.com/boschresearch/LatentOE-AD>`_
SSD: A Unified Framework for Self-Supervised Outlier Detection                                     ICLR                          2021   [#Sehwag2021SSD]_             `[PDF] <https://openreview.net/pdf?id=v5gjXpmR8J>`_, `[Code] <https://github.com/inspire-group/SSD>`_
Real-World Anomaly Detection by using Digital Twin Systems and Weakly-Supervised Learning          IEEE Trans. Ind. Informat.    2020   [#Castellani2020Siamese]_     `[PDF] <https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=9179030>`_
Clustering with Outlier Removal                                                                    TKDE                          2019   [#Liu2018Clustering]_         `[PDF] <https://arxiv.org/pdf/1801.01899.pdf>`_
=================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================


4.13. Outlier Detection Applications
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

========================  ======================================================================================================================  ==============================  =====  ============================  ==========================================================================================================================================================================
Field                     Paper Title                                                                                                             Venue                           Year   Ref                           Materials
========================  ======================================================================================================================  ==============================  =====  ============================  ==========================================================================================================================================================================
**Security**              CAShift: Benchmarking Log-Based Cloud Attack Detection under Normality Shift                                            FSE                             2025   [#Yu2025CAShift]_             `[PDF] <https://arxiv.org/abs/2504.09115>`_, `[Code] <https://github.com/fish98/CAShift>`_
**Security**              Sometimes Simpler is Better: A Comprehensive Analysis of State-of-the-Art Provenance-Based Intrusion Detection Systems  USENIX Security                 2025   [#Bilot2025Sometimes]_        `[PDF] <https://www.usenix.org/system/files/usenixsecurity25-bilot.pdf>`_, `[Code] <https://github.com/ubc-provenance/PIDSMaker>`_
**Security**              A survey of distance and similarity measures used within network intrusion anomaly detection                            IEEE Commun. Surv. Tutor.       2015   [#WellerFahy2015A]_           `[PDF] <https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=6853338>`_
**Security**              Anomaly-based network intrusion detection: Techniques, systems and challenges                                           Computers & Security            2009   [#GarciaTeodoro2009Anomaly]_  `[PDF] <https://www2.cs.uh.edu/~acl/cs6397/Doc/2009-Elsevier-Anomaly-based%20network%20intrusion%20detection.pdf>`_
**Finance**               A survey of anomaly detection techniques in financial domain                                                            Future Gener Comput Syst        2016   [#Ahmed2016A]_                `[PDF] <https://www.sciencedirect.com/science/article/abs/pii/S0167739X15000023>`_
**Traffic**               Outlier Detection in Urban Traffic Data                                                                                 WIMS                            2018   [#Djenouri2018Outlier]_       `[PDF] <http://dss.sdu.dk/assets/fpd-lof/outlier-detection-urban.pdf>`_
**Social Media**          A survey on social media anomaly detection                                                                              SIGKDD Explorations             2016   [#Yu2016A]_                   `[PDF] <https://arxiv.org/pdf/1601.01102.pdf>`_
**Social Media**          GLAD: group anomaly detection in social media analysis                                                                  TKDD                            2015   [#Yu2015Glad]_                `[PDF] <https://arxiv.org/pdf/1410.1940.pdf>`_
**Machine Failure**       Detecting the Onset of Machine Failure Using Anomaly Detection Methods                                                  DAWAK                           2019   [#Riazi2019Detecting]_        `[PDF] <https://webdocs.cs.ualberta.ca/~zaiane/postscript/DAWAK19.pdf>`_
**Video Surveillance**    AnomalyNet: An anomaly detection network for video surveillance                                                         TIFS                            2019   [#Zhou2019AnomalyNet]_        `[IEEE] <https://ieeexplore.ieee.org/document/8649753>`_, `Code <https://github.com/joeyzhouty/AnomalyNet>`_
**Logs**                  A Critical Review of Common Log Data Sets Used for Evaluation of Sequence-based Anomaly Detection Techniques            FSE                             2024   [#Landauer2024Critical]_      `[PDF] <https://arxiv.org/abs/2309.02854>`_, `[Code] <https://github.com/ait-aecid/anomaly-detection-log-datasets>`_
**Logs**                  Try with Simpler -- An Evaluation of Improved Principal Component Analysis in Log-based Anomaly Detection               TOSEM                           2024   [#Yang2024Try]_               `[PDF] <https://arxiv.org/abs/2308.12612>`_, `[Code] <https://github.com/LeonYang95/SemPCA>`_
**Logs**                  Impact of Log Parsing on Deep Learning-Based Anomaly Detection                                                          Empirical Software Engineering  2024   [#Khan2024Impact]_            `[PDF] <https://arxiv.org/abs/2305.15897>`_
**Healthcare**            Deep unsupervised anomaly detection in structural brain MRI: large-scale benchmarking and bias analysis                 npj Digital Medicine            2026   [#Frotscher2026Deep]_         `[PDF] <https://arxiv.org/abs/2512.01534>`_, `[Code] <https://github.com/AlexanderFrotscher/UAD-IMAG>`_
**Physics**               Machine Learning for Anomaly Detection in Particle Physics                                                              Reviews in Physics              2024   [#Belis2024Machine]_          `[PDF] <https://arxiv.org/abs/2312.14190>`_
========================  ======================================================================================================================  ==============================  =====  ============================  ==========================================================================================================================================================================


4.14. Outlier Detection in Other fields
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

==============  =================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================
Field           Paper Title                                                                                        Venue                         Year   Ref                           Materials
==============  =================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================
**Text**        Text-ADBench: Text Anomaly Detection Benchmark Based on LLM Embeddings                             TNNLS                         2026   [#Xiao2026TextADBench]_       `[PDF] <https://arxiv.org/abs/2507.12295>`_, `[Code] <https://github.com/jicongfan/Text-Anomaly-Detection-Benchmark>`_
**Text**        From Zero to Hero: Cold-Start Anomaly Detection                                                    ACL Findings                  2024   [#Reiss2024From]_             `[PDF] <https://arxiv.org/abs/2405.20341>`_, `[Code] <https://github.com/talreiss/ColdFusion>`_
**Text**        Outlier detection for text data                                                                    SDM                           2017   [#Kannan2017Outlier]_         `[PDF] <https://epubs.siam.org/doi/pdf/10.1137/1.9781611974973.55>`_
==============  =================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================


4.15. Fairness and Bias in Outlier Detection
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

=================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================
Paper Title                                                                                        Venue                         Year   Ref                           Materials
=================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================
Fairness-aware Anomaly Detection via Fair Projection                                               NeurIPS                       2025   [#Xiao2025Fairnessaware]_     `[PDF] <https://arxiv.org/abs/2505.11132>`_
FAIROD: Fairness-aware Outlier Detection                                                           AIES                          2021   [#Shekhar2021FAIROD]_         `[PDF] <https://arxiv.org/pdf/2012.03063.pdf>`_
A Framework for Determining the Fairness of Outlier Detection                                      ECAI                          2020   [#Davidson2020A]_             `[PDF] <https://web.cs.ucdavis.edu/~davidson/Publications/TR.pdf>`_
=================================================================================================  ============================  =====  ============================  ==========================================================================================================================================================================


4.16. Active Anomaly Detection
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

==========================================================================================================  ============================  =====  =====