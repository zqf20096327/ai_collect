# Machine Learning with Applications in Power Systems

**ECE 6378 | University of Houston | Fall 2026**  
**Instructor and course developer:** Xingpeng Li, [RPG Lab](https://rpglab.github.io/)

**From grid data and physics to learning models and engineering decisions.**

How can machine learning forecast electricity demand, locate grid faults, and help solve power system optimization problems? This graduate course develops the machine learning methods and power system foundations needed to address these questions. It combines derivations and worked examples with Python assignments, covering data preparation, classical models, deep and graph learning, time-series methods, and learning-assisted and learning-embedded optimization.

**27 lectures · Editable PowerPoint and PDF slides · 4 homework assignments with code and data · 11 quizzes · Course project · YouTube recordings**

- **Forecast:** turn grid measurements, weather, and time features into meaningful predictions.
- **Diagnose:** connect circuit models and available measurements to fault identification and location.
- **Optimize:** use learning models to accelerate grid optimization and represent difficult operating constraints.

[Course homepage](https://rpglab.github.io/resources/ECE6378-ML4PS/) · [Full package (Figshare)](https://doi.org/10.6084/m9.figshare.35302207) · [GitHub](https://github.com/rpglab/ECE6378-ML4PS) · [YouTube playlist](https://www.youtube.com/playlist?list=PLYdJPK0XddvI) · [References](REFERENCES.md)

[Materials](#course-materials) · [Lectures and videos](#lecture-outline-and-videos) · [Assignments](#assignments-quizzes-exams-and-project) · [For instructors](#for-instructors) · [Getting started](#getting-started) · [Related courses](#related-open-courses) · [Acknowledgments](#acknowledgments)

## Course materials

The complete course package contains the materials below. Folder names refer to the package as downloaded from Figshare.

| Material | Folder | Contents |
|---|---|---|
| Syllabus | `Syllabus/` | Fall 2026 syllabus (Word and PDF): course description, learning outcomes, topics, assessments, grading, and course policies. |
| Lecture slides | `Lectures/` | All 27 lectures as editable PowerPoint files; PDF copies in `Lectures/PDF_copies/`. |
| Python demo (Lecture 5) | `Python-Demo_codes_data_env_L05/` | Demo notebooks (Parts 2–4), their data, and the course Conda environment file. |
| Homework | `Homework/HW1/` to `HW4/` | For each assignment: instructions (Word and PDF) and a ZIP file with the notebooks and data. |
| Quizzes | `Quizzes/` | Questions for Quizzes 1–10 and the optional practice Quiz 11 (Word; PDF copies in `Quizzes/PDF_copies/`). |
| Exams | `Exams/` | Exam 1 information sheet (scope, format, and rules) and the Exam 2 question pool (Word and PDF). |
| Course project | `Project/` | Project instructions, the IEEE report template, and the video peer-review score sheet. |
| Research references | package root | `REFERENCES.pdf`: group research papers, datasets, and code used in the course. |

**Where to find the materials.** The complete course package is archived on [Figshare](https://doi.org/10.6084/m9.figshare.35302207). A companion [GitHub repository](https://github.com/rpglab/ECE6378-ML4PS) hosts the public code, notebooks, environment files, and data for direct browsing and reuse. Lecture recordings are on YouTube and linked below. The [course homepage](https://rpglab.github.io/resources/ECE6378-ML4PS/) links to all of them.

## Lecture outline and videos

All 27 lectures were recorded in Fall 2026, and the [YouTube playlist](https://www.youtube.com/playlist?list=PLYdJPK0XddvI) collects the recordings. Follow the lecture order for the complete course, or use the topics below to select material for a particular application.

| Lecture | Topic and focus | Video |
|---|---|---|
| 01 | **Course Introduction: Power Grid & Machine Learning.** Introduces the course, the structure of electric power systems, and the main categories of machine learning. Connects forecasting, monitoring, protection, stability, and optimization applications to a practical ML workflow, emphasizing physical consistency and engineering usefulness. | [Watch](https://youtu.be/gtwOFkVLgvg) |
| 02 | **Electrical Engineering Fundamentals.** Builds the electrical foundation for interpreting grid data: voltage, current, power, energy, and circuit laws. Develops AC waveforms, RMS values, phasors, impedance, complex power, balanced three-phase systems, positive-sequence models, and per-unit quantities. | [Watch](https://youtu.be/WyUfMdlwMTw) |
| 03 | **Transmission Grid Fundamentals.** Explains how generators, transformers, lines, substations, breakers, and power flow control devices form a transmission network. Introduces graph representations, grid operating time scales, wholesale electricity markets, and opportunities for ML in forecasting, screening, and optimization. | [Watch](https://youtu.be/MKtkKyvFMhA) |
| 04 | **Distribution Grid Fundamentals.** Follows electricity from the substation through feeders and laterals to customers. Covers overhead and underground equipment, protection and voltage regulation, radial and reconfigurable networks, microgrids, retail electricity markets, and distribution system applications of ML. | [Watch](https://youtu.be/DAQOMJoNAy0) |
| 05 | **Python Demo: Research Environment, Jupyter Notebook, and a Case Study.** Sets up a Python research workflow with Conda environments and Jupyter Notebook, introduces scientific computing and power system packages, and walks through a neural network wind speed forecasting example from data preparation to evaluation. Demo materials and recording were prepared by Linhan Fang. | [Watch](https://youtu.be/HDARZpooFPs) |
| 06 | **Grid Meters & Data.** Connects grid operating needs to smart meters and AMI, RTUs and SCADA, PMUs, and digital fault recorders. Examines sampling and reporting rates, data center oscillations, and the physical and system context needed to turn measurements into useful ML datasets. | [Watch](https://youtu.be/WxRJFN7eonA) |
| 07 | **Data Preprocessing.** Develops a workflow for diagnosing data quality and preparing training, validation, and test sets without leakage. Covers noise and outliers, missing data treatment, imputation indicators, scaling, categorical and cyclical encoding, and binning, using grid-related examples. | [Watch](https://youtu.be/sfNM8iDzSKI) |
| 08 | **Feature Engineering & PCA.** Explores feature selection and construction, forecasting windows, and chronological or group-aware splits. Derives principal component analysis through centering, covariance, eigenvectors, and explained variance, then shows how to choose components, compute scores, and reconstruct data. | [Watch](https://youtu.be/Sj512b0CYjY) |
| 09 | **Linear Regression.** Develops simple, multiple, and polynomial regression using least squares, with examples from generator cost curves and power system state estimation. Examines residuals, feature selection, overfitting, and the roles of ridge, lasso, and elastic-net regularization. | [Watch](https://youtu.be/abr6pX-T8hM) |
| 10 | **AC Power Flow & N-1 Analysis.** Constructs the nodal admittance matrix and formulates nonlinear power flow equations for different bus types. Explains Newton-Raphson and fast-decoupled solution methods, then uses repeated power flow calculations to assess outages and N-1 operating security. | [Watch](https://youtu.be/jjPgvIZQRVE) |
| 11 | **DC Power Flow, LAC & DistFlow.** Compares DC, linearized AC, and data-driven linearized AC power flow models and their assumptions. Develops distribution system alternatives through backward/forward sweep, DistFlow, and LinDistFlow, including the consequences of radial topology and three-phase imbalance. | [Watch](https://youtu.be/LfSwDSWoEFc) |
| 12 | **Logistic Regression.** Builds binary classification from the sigmoid function, cross-entropy loss, and gradient descent, then extends it with one-vs-rest and softmax models. Uses fault classification and unit commitment prediction to connect probabilistic decisions with power system applications. | [Watch](https://youtu.be/eNZymXwmcpw) |
| 13 | **Support Vector Machine (SVM).** Explains maximum margin classification, hard and soft margins, slack variables, duality, and kernel methods. Extends the approach to support vector regression and illustrates forecasting with ERCOT load, weather, and time features. | [Watch](https://youtu.be/YATzEbUFfr0) |
| 14 | **Evaluation Metrics, Cross Validation, and End-to-End ML Workflow.** Builds a model development workflow around appropriate regression and classification metrics, cross-validation, and fair hyperparameter selection. Links evaluation to deployment through leakage prevention, monitoring, drift detection, retraining, and traceable model versions. | [Watch](https://youtu.be/HKtSnpRB-SE) |
| 15 | **Short Circuit Analysis & Fault Location.** Analyzes balanced and unbalanced faults using equivalent circuits and symmetrical components. Compares impedance and traveling wave fault location methods with a topology-aware learning approach, examining the effects of network models and incomplete measurements. | [Watch](https://youtu.be/skxbRlKLCag) |
| 16 | **DNN Model: MLP & Forward Propagation.** Introduces multilayer perceptrons through neurons, activation functions, network architecture, and forward propagation. Connects universal approximation and loss function choices to a power system example that predicts frequency behavior for frequency-constrained optimal power flow. | [Watch](https://youtu.be/v_f_pPX1u7E) |
| 17 | **DNN Training & Backpropagation.** Works through neural network training step by step: forward prediction, loss calculation, backpropagation with the chain rule, and gradient-based parameter updates. A numerical example and training across epochs make the computation and training curves concrete. | [Watch](https://youtu.be/4HpvsWPb2EY) |
| 18 | **DNN Tuning: Learning Rates, Optimizers & Regularization.** Examines learning rate schedules, vanishing and exploding gradients, gradient clipping, and batch versus stochastic training. Compares adaptive optimizers and practical controls for generalization and stability, including dropout, weight decay, early stopping, BatchNorm, and LayerNorm. | [Watch](https://youtu.be/AaHBRh9ziJ0) |
| 19 | **CNN, GNN, and Network Science.** Moves from convolutions on regular arrays to learning on power grid graphs. Builds message passing, graph convolutions, attention, edge features, and output heads, then connects network science features to examples in inertia estimation, power flow, and reduced optimal power flow. | [Watch](https://youtu.be/xoip9x_TEwY) |
| 20 | **Grid Operations: SCUC and OPF.** Formulates day-ahead unit commitment and real-time dispatch, including commitment logic, reserves, ramping, and network limits. Explains DC optimal power flow, locational marginal prices, contingency analysis, and the energy management workflow that motivates ML-assisted grid operations. | [Watch](https://youtu.be/w6X9wUiw10s) |
| 21 | **ML-Accelerated Grid Optimization.** Shows how ML can help solve grid optimization faster through constraint screening, variable reduction, and warm starts. Studies GNN-based reduced OPF, commitment prediction with feasibility repair, and solver initialization, assessing feasibility, operating cost, and total online time. | [Watch](https://youtu.be/oMJXoPaVs1k) |
| 22 | **Grid Dynamics & Frequency Regulation.** Introduces rotor angle, voltage, and frequency stability through the swing equation, equal area criterion, PV curves, and frequency response measures. Connects inertia and control time scales to low inertia grids, grid-forming resources, and ML-based prediction and estimation. | [Watch](https://youtu.be/6OXX85016Bg) |
| 23 | **ML-Embedded Grid Optimization.** Shows how trained neural networks can become constraints inside scheduling and optimal power flow models. Develops ReLU mixed-integer formulations and applications involving frequency security, grid-forming batteries, and battery degradation, including methods for reducing computational cost. | [Watch](https://youtu.be/MjTpA-tzZ6A) |
| 24 | **Time-Series ML I: Forecasting, ARIMA/SARIMA, and K-Means.** Defines forecast origins, input windows, horizons, and the information available when predictions are made. Develops persistence and seasonal baselines, autocorrelation, ARIMA and SARIMA, and chronological validation, then applies K-means to typical daily load profiles. | [Watch](https://youtu.be/GrH9qAO7EU0) |
| 25 | **Deep Time-Series ML: Recurrent Networks (RNN, LSTM, GRU, Bi-LSTM).** Explains recurrent state, backpropagation through time, and the gates used by LSTM and GRU networks. Covers bidirectional and stacked architectures and forecasting output heads, then compares recurrent models with classical baselines on ERCOT load with and without weather inputs. | [Watch](https://youtu.be/CQU3dRm9Wis) |
| 26 | **KNN, Decision Tree, Bagging, Random Forest.** Develops nearest-neighbor prediction, decision tree splitting and pruning, bootstrap aggregation, and random forests. Uses ERCOT examples to examine scaling, the bias-variance tradeoff, out-of-bag evaluation, class imbalance, feature selection, and practical model comparisons. | [Watch](https://youtu.be/JvLj5Up5SBE) |
| 27 | **Boosting, XGBoost, and Ensemble Learning.** Builds AdaBoost and gradient boosting before developing XGBoost through loss gradients, curvature, regularization, and split gain. Covers quantile forecasts, early stopping, SHAP explanations, voting, averaging, and stacking, with attention to out-of-sample evaluation and leakage. | [Watch](https://youtu.be/IBFWs2GOjs4) |

The released slides include updates from a post-semester review in mid-December 2026, so they may differ slightly from the versions shown in the recordings.

## Assignments, quizzes, exams, and project

The homework connects model development to concrete engineering tasks. Each assignment folder holds the instructions (Word and PDF) and an `HWn_codes_data` folder with the notebooks and data (a ZIP file in the Figshare package). HW3 and HW4 were graded on held-out test sets that are not part of the public package.

| Assignment | Application and main task |
|---|---|
| **HW1: Net-load forecasting** | Set up the Python environment and run FCNN and LSTM notebooks for ERCOT net-load forecasting. |
| **HW2: Regression for power flow** | Fit data-driven linearized AC power flow parameters by least-squares regression using TX-123BT data, and evaluate the fitted model on a separate test case. |
| **HW3: Fault location** | Use an MLP to identify the faulted branch and estimate the fault position in an IEEE 15-bus distribution system; investigate reduced measurement features and bus selections. |
| **HW4: GNN frequency prediction** | Develop a GNN to predict frequency nadir and maximum absolute rate of change of frequency (RoCoF) after a generator trip in the IEEE 39-bus system under operating and topology variations. |

**Quizzes.** Quizzes 1–10, with 10 multiple-choice questions each, cover Lectures 1–25; Quiz 11 is an optional practice quiz on Lectures 26–27. The public files contain the questions only.

**Exams.** Exam 1 covered Lectures 1–13 with multiple-choice questions and worked problems; the public information sheet gives its scope, format, and rules. Exam 2 drew 40 questions at random from the 100 questions of Quizzes 1–10; the public Exam 2 file lists this question pool.

**Course project.** Working individually or in pairs, develop a Python ML application for a defined power system problem. Compare a trained model with a meaningful baseline and conduct an additional investigation, such as feature ablation, noise sensitivity, or generalization. The project includes a proposal, report, code package, video presentation, and peer review.

## For instructors

The following materials are shared separately with instructors: homework reference solutions and grading tools, the held-out test sets for HW3 and HW4, answer keys for Quizzes 1–11, the full Exam 1 (Versions A and B), and the Exam 1 and Exam 2 solutions.

Instructors interested in adopting these materials may contact [Xingpeng Li](mailto:xli83@central.uh.edu) from an institutional email address to request them.

## Getting started

The intended audience includes graduate students, researchers, and instructors interested in machine learning for power systems. Basic electrical circuits, mathematics, and linear algebra are useful preparation. Prior power system coursework is helpful; Lectures 2–4 provide the grid foundations used throughout the course.

The computational materials use **Python 3.12 and Jupyter Notebook**.

- **Environment:** create the course Conda environment (`ML_power_py312`) from `environment_py312.yml`, which is provided in `Python-Demo_codes_data_env_L05/` and in the HW1 ZIP file. `Import_Environment_Instruction.pdf` in the HW1 ZIP file walks through the steps.
- **Python demo:** Lecture 5 introduces the research environment and a first ML example. Its Pyomo example (Part 3) also needs the GLPK solver, available from conda-forge.
- **Homework:** keep the folder structure of each `HWn_codes_data` folder so the notebooks can find their data (in the Figshare package, unzip `HWn_codes_data.zip` first), then follow the assignment instructions.

## Research references and group resources

The course draws on research by the instructor, RPG Lab students, and collaborators. Featured resources include **TX-123BT**, **ERCOT load and net-load forecasting data and code**, and **fast decoupled power flow code in MATLAB**.

The complete bibliography and resource links, covering research used in both the lecture slides and homework, are provided in **[REFERENCES.md](REFERENCES.md)** (`REFERENCES.pdf` in the Figshare package). Each work appears once, even when used in multiple course components.

## Related open courses

Two other graduate courses by the same instructor are also openly available, with editable slides, optimization code in AMPL and Python/Pyomo, and assignments:

| Course | Focus | Links |
|---|---|---|
| **ECE 6379: Power System Operations and Modeling** | Power flow, contingency analysis, state estimation, optimal power flow, economic dispatch, unit commitment, and energy markets, with the optimization methods behind them: linear and mixed-integer programming, Lagrangian relaxation, and duality. | [Course page](https://rpglab.github.io/resources/ECE6379-PSOM/) · [Figshare](https://doi.org/10.6084/m9.figshare.17161805) |
| **ECE 6327: Smart Grid Systems** | Grid operation and the technologies that make the grid smart: optimal power flow and unit commitment, state estimation and cyber-attacks, demand response, data centers, renewable integration, energy storage, microgrids, AMI, and electricity markets. | [Course page](https://rpglab.github.io/resources/ECE6327-SGS/) · [Figshare](https://doi.org/10.6084/m9.figshare.19761268) |

ECE 6379 develops in depth the power flow, unit commitment, and optimal power flow models that Lectures 10–11 and 20–23 build on; ECE 6327 covers the smart grid technologies behind many of the ML applications in this course.

## Acknowledgments

This course was developed as part of the instructor's teaching at the University of Houston. This material is based upon work supported in part by the U.S. National Science Foundation (NSF) under CAREER Grant No. 2337598; partial support was also provided by the Gulf Research Program of the National Academies of Sciences, Engineering, and Medicine through an Early-Career Research Fellowship, and by the U.S. Department of Energy's Office of Energy Efficiency and Renewable Energy through the HACEER project.

I gratefully acknowledge three students for their direct contributions to the course:

- Linhan Fang contributed to HW1 preparation and testing, HW2/HW4 design and implementation, and HW3 code review and validation feedback; created the Lecture 5 Python demo materials and videos; and helped develop part of the slides for Lectures 11 and 19.
- Fan Jiang helped design and implement HW3, including PSCAD simulations, data preparation, and code development; contributed to part of the slides for Lectures 15 and 22; and supported the PSCAD module for HW4.
- Haoxiang Wan helped co-design Lectures 26–27 on kNN, decision trees, random forests, boosting, XGBoost, and ensemble methods.

I also thank Ann Mary Toms, Arun Venkatesh Ramesh, Cunzhi Zhao, Elias Raffoul, Hassan Zahid Butt, Jesus Silva-Rodriguez, Jin Lu, Jonathan Yang, Mingjian Tuo, Oluwafolajimi Samuel Bolusteve, Qiushi Wang, Rida Fatima, Thuan Pham, and Vasudharini Sridharan, whose research papers and other materials, including slides, research presentations, and thesis/defense presentations, have informed this course.

ChatGPT and Claude supported the development and refinement of course materials, including selected illustrative figures and examples.

## Citation and reuse

When reusing the materials, please cite the course and identify the release used. A suggested course citation is:

> Xingpeng Li, *Machine Learning with Applications in Power Systems (ECE 6378): Course Materials*, University of Houston, Fall 2026. figshare. [doi:10.6084/m9.figshare.35302207](https://doi.org/10.6084/m9.figshare.35302207).

Unless otherwise indicated, original course materials are shared under [Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Please retain attribution and the source references included in the materials. Accompanying files and linked resources may provide their own notices.

## Disclaimer

These materials are provided "as is" for educational purposes. The author makes no warranty, express or implied, as to the accuracy, completeness, or usefulness of any information disclosed, including data, code, and results, and assumes no liability or responsibility for any errors or omissions or for any consequences of their use. The materials are not intended to support operational or engineering decisions on real power systems without independent verification. Third-party content is credited to its sources and remains the property of its owners; if you believe any material should be corrected or removed, please contact the author. Any opinions, findings, and conclusions or recommendations expressed in this material are those of the author and do not necessarily reflect the views of the National Science Foundation, the U.S. Department of Energy, or the National Academies of Sciences, Engineering, and Medicine.

## Contact

**Xingpeng Li**  
Department of Electrical and Computer Engineering, University of Houston  
[xli83@central.uh.edu](mailto:xli83@central.uh.edu)

For current contact information, please see the [RPG Lab website](https://rpglab.github.io/).
