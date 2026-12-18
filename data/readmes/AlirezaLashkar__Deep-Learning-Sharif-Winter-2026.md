<div align="center">

# Deep-Learning-Sharif-Winter-2026

### Graduate Deep Learning Coursework (HW1–HW5 Practical & Theory), Lecture Slides & Exams — From NumPy MLPs to LLMs, VAEs, Diffusion & Vision-Language Models

[![Course](https://img.shields.io/badge/Course-Deep%20Learning%20(Winter%202026)-0F4C81?style=flat-square)](https://github.com/AlirezaLashkar/Deep-Learning-Sharif-Winter-2026)
[![University](https://img.shields.io/badge/Sharif%20University%20of%20Technology-CE%20Dept.-0D9488?style=flat-square)](https://github.com/AlirezaLashkar/Deep-Learning-Sharif-Winter-2026)
[![Framework](https://img.shields.io/badge/PyTorch%20%7C%20NumPy%20%7C%20HF%20Diffusers-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Contents](https://img.shields.io/badge/23%20Slides%20%C2%B7%2015%20Notebooks%20%C2%B7%205%20Theory%20HWs%20%C2%B7%206%20Exams-16A34A?style=flat-square)](https://github.com/AlirezaLashkar/Deep-Learning-Sharif-Winter-2026)

*Graduate Coursework, Lecture Slides & Examinations for **Deep Learning** — Instructed by **Dr. Mahdieh Soleymani Baghshah***  
*Department of Computer Engineering, Sharif University of Technology · Winter 2026*

</div>

---

## Overview

This repository brings together the complete curriculum archive for the graduate **Deep Learning** course at **Sharif University of Technology**, instructed by **Dr. Mahdieh Soleymani Baghshah**: **23 ordered lecture slide decks** (`slides/`), **5 practical homeworks across 15 implementation notebooks and modular utilities** (`HW1`–`HW5`), **5 theoretical assignment sets with detailed analytical solutions** (`theory/`), and **6 official course quiz & exam papers** (`exams/`).

The course progresses systematically across the modern deep learning stack:
- **Foundations & Optimization (`HW1`):** Tensor memory semantics, NumPy-only backpropagation verified by finite-difference gradient checks, and first-order adaptive optimizers from scratch.
- **Vision & Sequence Models (`HW2`):** Custom CNNs, two-stage noisy CAPTCHA segmentation, and gated recurrent architectures (RNN / LSTM) on IMDB.
- **Large Language Models (`HW3`):** Parameter-efficient fine-tuning (`LoRA` / `QLoRA`), inference-time reasoning (`CoT`, `Self-Consistency`, `Self-Refinement`), and conversational `FLAN-T5` RAG.
- **Deep Generative Models (`HW4`):** `CelebA-HQ` VAEs (`Core`, `U-Net Skip`, `Latent Skip`), `DDPM` with Classifier-Free Guidance, and hierarchical `VQ-VAE-2`.
- **Self-Supervised & Multimodal Diffusion (`HW5`):** `SimCLR` contrastive pretraining ablations, `CLIP` LoRA adaptation + `FAISS` retrieval + `Stable Diffusion` text-encoder swapping, and latent-diffusion image editing (`InstructPix2Pix` & 9-channel inpainting).

---

## Repository Structure

```text
Deep-Learning-Sharif-Winter-2026/
├── slides/                                      # 23 ordered lecture slide decks (01–23)
│   ├── 01_Introduction.pdf
│   ├── ...
│   └── 23_Text_and_Image.pdf
├── HW1-Foundations-MLP-Optimizers/
│   ├── part1-pytorch-basics/                    # 1-Basics.ipynb, pytorch_basic.py
│   ├── part2-mlp-from-scratch/                  # 2-NN_Scratch.ipynb + NumPy utils/
│   └── part3-optimizers/                        # 3-OPTM.ipynb (SGD, Momentum, AdaGrad, RMSProp, Adam)
├── HW2-CNN-Segmentation-RNN/
│   ├── part1-emoji-cnn/                         # EmojiClassification.ipynb
│   ├── part2-captcha-segmentation/              # CAPTCHASegmantation.ipynb
│   └── part3-rnn-lstm-sentiment/                # RNNImplementation.ipynb
├── HW3-LLM-PEFT-Reasoning-RAG/
│   ├── part1-peft-lora-qlora/                   # dl-hw3-peft.ipynb
│   ├── part2-inference-reasoning/               # inference_techniques.ipynb + results/
│   └── part3-rag-pipeline/                      # Notebook3-RAG.ipynb
├── HW4-Generative-Models-VAE-DDPM-VQVAE2/
│   ├── part1-vae-celeba/                        # P1_VAE.ipynb
│   ├── part2-ddpm-diffusion/                    # P2_DDPM.ipynb
│   └── part3-vqvae2-omniglot/                   # P3_VQVAE.ipynb
├── HW5-SSL-CLIP-Diffusion-Editing/
│   ├── part1-simclr-ssl/                        # P1_SimCLR.ipynb
│   ├── part2-clip-lora-retrieval-sd/            # P2_CLIP_LoRA_SD.ipynb
│   └── part3-diffusion-editing/                 # P3_Diffusion_Editing.ipynb
├── theory/
│   ├── HW1_Theory_Questions_and_Solutions.pdf   # HW1 Questions + Solutions (Jacobians, Backprop, Optimizers, Newton, Lipschitz, Lasso/Ridge)
│   ├── HW2_Theory_Questions_and_Solutions.pdf   # HW2 Questions + Solutions (Conv Equivariance, ShuffleNet, RepVGG, BPTT, LSTM/GRU/MGU)
│   ├── HW3_Theory_Questions_and_Solutions.pdf   # HW3 Questions + Solutions (MHA Pruning, Pre/Post-LN, LoRA, MACs, ViT/Swin/DETR, RoPE)
│   ├── HW4_Theory_Questions_and_Solutions.pdf   # HW4 Questions + Solutions (LVAE, f-GAN/WGAN, DDPM ELBO, Score ODE/DDIM, SGLD & CFG)
│   └── HW5_Theory_Solutions.pdf                 # HW5 Analytical Solutions (CLIP/CoOp, BLIP-2/LLaVA, MoCo/BYOL/DINO/MAE, InfoNCE/SimCLR)
├── exams/
│   ├── Quiz1_Solutions.pdf                      # Quiz 1 full solution key
│   ├── Quiz2.pdf                                # Quiz 2
│   ├── Quiz3.pdf                                # Quiz 3
│   ├── Quiz4_Solutions.pdf                      # Quiz 4 full solution key
│   ├── Midterm_Exam.pdf                         # Midterm Exam
│   └── Final_Exam.pdf                           # Final Exam
├── .gitignore
└── README.md
```

---

## Projects by Technical Domain

| Technical Domain | Included Projects & Modules | Core Scope & Highlights |
| :--- | :--- | :--- |
| **Computer Vision & Segmentation** | [Emoji CNN](HW2-CNN-Segmentation-RNN/part1-emoji-cnn) · [CAPTCHA Segmentation](HW2-CNN-Segmentation-RNN/part2-captcha-segmentation) | Custom CNN classification and two-stage noisy 5-digit CAPTCHA segmentation & reader |
| **Generative Models & Diffusion** | [CelebA-HQ VAEs](HW4-Generative-Models-VAE-DDPM-VQVAE2/part1-vae-celeba) · [DDPM + CFG](HW4-Generative-Models-VAE-DDPM-VQVAE2/part2-ddpm-diffusion) · [VQ-VAE-2](HW4-Generative-Models-VAE-DDPM-VQVAE2/part3-vqvae2-omniglot) · [SD2 Image Editing](HW5-SSL-CLIP-Diffusion-Editing/part3-diffusion-editing) | Continuous & discrete latent autoencoders, ancestral DDPM + CFG, ODE/CFG sweeps, InstructPix2Pix & 9-channel inpainting |
| **Self-Supervised & Vision-Language** | [SimCLR (STL-10)](HW5-SSL-CLIP-Diffusion-Editing/part1-simclr-ssl) · [CLIP LoRA + FAISS + SD](HW5-SSL-CLIP-Diffusion-Editing/part2-clip-lora-retrieval-sd) | Contrastive ResNet-18 pretraining + linear eval, CLIP LoRA domain adaptation on RESISC45, FAISS retrieval & SD swap |
| **LLMs, Reasoning & RAG** | [QLoRA / LoRA Transfer](HW3-LLM-PEFT-Reasoning-RAG/part1-peft-lora-qlora) · [GSM8K Reasoning](HW3-LLM-PEFT-Reasoning-RAG/part2-inference-reasoning) · [FLAN-T5 RAG](HW3-LLM-PEFT-Reasoning-RAG/part3-rag-pipeline) | Cross-task LoRA/QLoRA adaptation, test-time compute scaling on GSM8K, and conversational RAG |
| **Sequence Modeling & NLP** | [IMDB RNN & LSTM](HW2-CNN-Segmentation-RNN/part3-rnn-lstm-sentiment) | Recurrent vs. gated LSTM sentiment modeling on IMDB |
| **Neural Foundations & Optimizers** | [PyTorch Basics](HW1-Foundations-MLP-Optimizers/part1-pytorch-basics) · [NumPy MLP](HW1-Foundations-MLP-Optimizers/part2-mlp-from-scratch) · [Optimizers](HW1-Foundations-MLP-Optimizers/part3-optimizers) | Tensor storage semantics, finite-difference-verified pure-NumPy MLP, and first-order optimizers from scratch |
| **Lecture Slides** | [`slides/`](slides) | All `23` ordered lecture decks covering foundations, CNNs, RNNs, Transformers, LLMs, SSMs, Generative Models, SSL & Multimodal AI |
| **Theoretical Assignments** | [`theory/`](theory) | `HW1–HW4` Questions & Solutions + `HW5` Analytical Solutions |
| **Course Exams & Quizzes** | [`exams/`](exams) | `Quiz1_Solutions.pdf`, `Quiz2.pdf`, `Quiz3.pdf`, `Quiz4_Solutions.pdf`, `Midterm_Exam.pdf`, `Final_Exam.pdf` |

---

## Curriculum Summary at a Glance

| Homework | Core Theme | Key Modules & Practical Focus |
| :--- | :--- | :--- |
| **[HW1](#hw1--pytorch-foundations-mlp-from-scratch--optimizers)** | Foundations, NumPy MLP & Optimizers | PyTorch tensor semantics, pure-NumPy backpropagation verified by gradient checks, and SGD/Momentum/AdaGrad/RMSProp/Adam from scratch |
| **[HW2](#hw2--convolutional--recurrent-architectures)** | CNNs, Segmentation & RNN/LSTM | Facial-emoji CNNs, two-stage 5-digit CAPTCHA segmentation & reader, and IMDB RNN/LSTM sentiment classification |
| **[HW3](#hw3--llms-peft-reasoning--rag)** | PEFT (LoRA/QLoRA), Reasoning & RAG | Cross-task LoRA/QLoRA transfer, GSM8K test-time reasoning strategies, and conversational FLAN-T5 RAG |
| **[HW4](#hw4--deep-generative-models-vaes-ddpm--vq-vae-2)** | VAEs, Diffusion & Vector Quantization | CelebA-HQ VAE variants & latent geometry, DDPM + Classifier-Free Guidance, and Hierarchical VQ-VAE-2 on Omniglot |
| **[HW5](#hw5--self-supervised-learning-clip--diffusion-editing)** | SimCLR, CLIP+SD & Diffusion Editing | SimCLR contrastive ablations on STL-10, CLIP LoRA + FAISS + SD v1.5 swap on RESISC45, and SD2.1 latent editing mechanics |

---

## Lecture Slides (`slides/`)

All **23 official course slide decks** are archived in exact lecture order in [`slides/`](slides):

| # | Slide Deck | Topic Overview |
| :-: | :--- | :--- |
| `01` | [`01_Introduction.pdf`](slides/01_Introduction.pdf) | Course introduction and deep learning foundations |
| `02` | [`02_Deep_Networks.pdf`](slides/02_Deep_Networks.pdf) | Deep feed-forward networks and representation depth |
| `03` | [`03_MLP_and_Backprop.pdf`](slides/03_MLP_and_Backprop.pdf) | Multilayer Perceptrons and backpropagation |
| `04` | [`04_Optimization.pdf`](slides/04_Optimization.pdf) | Optimization foundations and gradient descent |
| `05` | [`05_Optimization_II.pdf`](slides/05_Optimization_II.pdf) | Momentum, adaptive learning rates, and curvature methods |
| `06` | [`06_Generalization.pdf`](slides/06_Generalization.pdf) | Regularization, generalization, and capacity control |
| `07` | [`07_Training_Neural_Networks_Practical_Issues.pdf`](slides/07_Training_Neural_Networks_Practical_Issues.pdf) | Initialization, gradient flow diagnostics, and training stability |
| `08` | [`08_CNN.pdf`](slides/08_CNN.pdf) | Convolutional Neural Networks, receptive fields, and pooling |
| `09` | [`09_Batch_Normalization.pdf`](slides/09_Batch_Normalization.pdf) | Batch Normalization and normalization layers |
| `10` | [`10_CNN_Case_Studies.pdf`](slides/10_CNN_Case_Studies.pdf) | Classic and modern CNN architectural case studies |
| `11` | [`11_CNN_Vision_Applications.pdf`](slides/11_CNN_Vision_Applications.pdf) | Object detection, segmentation, and vision applications |
| `12` | [`12_RNN_I.pdf`](slides/12_RNN_I.pdf) | Recurrent Neural Networks and backpropagation through time |
| `13` | [`13_RNN_II.pdf`](slides/13_RNN_II.pdf) | Gated sequence models (`LSTM`, `GRU`) and long-range dependencies |
| `14` | [`14_Attention_and_Transformer_I.pdf`](slides/14_Attention_and_Transformer_I.pdf) | Attention mechanisms and core Transformer blocks |
| `15` | [`15_Transformer_II.pdf`](slides/15_Transformer_II.pdf) | Transformer variants, positional encodings, and Vision Transformers |
| `16` | [`16_LLMs_I.pdf`](slides/16_LLMs_I.pdf) | Large Language Models: pretraining and scaling |
| `17` | [`17_LLMs_II.pdf`](slides/17_LLMs_II.pdf) | Instruction tuning, PEFT, alignment, RAG, and reasoning |
| `18` | [`18_SSMs.pdf`](slides/18_SSMs.pdf) | State Space Models (`S4`, `Mamba`) for sequence modeling |
| `19` | [`19_Generative_Models_I.pdf`](slides/19_Generative_Models_I.pdf) | Deep generative modeling and Variational Autoencoders (`VAE`) |
| `20` | [`20_Generative_Models_II.pdf`](slides/20_Generative_Models_II.pdf) | Generative Adversarial Networks (`GAN`, `f-GAN`, `WGAN`) |
| `21` | [`21_Diffusion_Models.pdf`](slides/21_Diffusion_Models.pdf) | Score-based models, `DDPM`, `DDIM`, and guidance |
| `22` | [`22_Self_Supervised.pdf`](slides/22_Self_Supervised.pdf) | Self-supervised learning (`SimCLR`, `MoCo`, `BYOL`, `DINO`, `MAE`) |
| `23` | [`23_Text_and_Image.pdf`](slides/23_Text_and_Image.pdf) | Multimodal Vision-Language models (`CLIP`, `BLIP-2`, `LLaVA`) & text-to-image diffusion |

---

## Detailed Homework Breakdown

### HW1 — PyTorch Foundations, MLP from Scratch & Optimizers
[`HW1-Foundations-MLP-Optimizers/`](HW1-Foundations-MLP-Optimizers)

1. **PyTorch Tensor Mechanics & MNIST Training** ([`part1-pytorch-basics/`](HW1-Foundations-MLP-Optimizers/part1-pytorch-basics))
   - Covers rank-`N` tensor indexing, slicing, broadcasting, contiguous storage semantics, GPU/CPU interop, custom `nn.Module` design, and MNIST training with t-SNE embedding visualization (`1-Basics.ipynb`, `pytorch_basic.py`).
2. **Modular MLP Framework in Pure NumPy** ([`part2-mlp-from-scratch/`](HW1-Foundations-MLP-Optimizers/part2-mlp-from-scratch))
   - Implements affine layers, `ReLU`, `Sigmoid`, `Softmax`, and Cross-Entropy forward/backward passes solely in NumPy (`2-NN_Scratch.ipynb` + `utils/{data.py, gradient_check.py, optim.py, solver.py}`). Analytical gradients match finite-difference checks (`next_w error = 8.88e-09`), and the custom `Solver` was trained on `15,640` tabular samples.
3. **Optimization Algorithms & Curvature Dynamics** ([`part3-optimizers/`](HW1-Foundations-MLP-Optimizers/part3-optimizers))
   - Implements Gradient Descent, Momentum, AdaGrad, RMSProp, and Adam update rules from scratch (`3-OPTM.ipynb`) and compares trajectories across ill-conditioned and non-convex surfaces.

---

### HW2 — Convolutional & Recurrent Architectures
[`HW2-CNN-Segmentation-RNN/`](HW2-CNN-Segmentation-RNN)

1. **Facial Expression Emoji Classification (`BaselineCNN` vs. `BetterCNN`)** ([`part1-emoji-cnn/`](HW2-CNN-Segmentation-RNN/part1-emoji-cnn))
   - Custom CNN architectures built from scratch to classify facial expression emojis, analyzing loss curves, confusion matrices, and clean vs. hard-sample accuracy (`EmojiClassification.ipynb`), reaching **`93.60%` test accuracy** and **`0.9343` macro F1**.
2. **Multi-Digit Noisy CAPTCHA Segmentation & Recognition** ([`part2-captcha-segmentation/`](HW2-CNN-Segmentation-RNN/part2-captcha-segmentation))
   - Two-stage pipeline pairing a segmentation proposal network (`Avg Summed Loss = 0.1710` at epoch 10) with a digit classifier, benchmarked against an end-to-end 5-head baseline on `500` unseen 5-digit CAPTCHAs (`2,500` digits; `CAPTCHASegmantation.ipynb`).
3. **Sentiment Analysis with RNNs & LSTMs** ([`part3-rnn-lstm-sentiment/`](HW2-CNN-Segmentation-RNN/part3-rnn-lstm-sentiment))
   - Implemented and evaluated vanilla RNN vs. gated LSTM models on the IMDB sentiment benchmark (`RNNImplementation.ipynb`), achieving **`86.23%` test accuracy**.

---

### HW3 — LLMs: PEFT, Inference-Time Reasoning & RAG
[`HW3-LLM-PEFT-Reasoning-RAG/`](HW3-LLM-PEFT-Reasoning-RAG)

1. **Cross-Task Transfer with LoRA / QLoRA** ([`part1-peft-lora-qlora/`](HW3-LLM-PEFT-Reasoning-RAG/part1-peft-lora-qlora))
   - Fine-tuned an instruction LLM using QLoRA / LoRA across GSM8K, CommonsenseQA, and AG News in `dl-hw3-peft.ipynb`. The **General Matched** adapter trained on a balanced `900`-example mixed dataset achieved **`0.597` mean Exact Match** across the three tasks, substantially outperforming both the zero-shot base model (`0.393`) and task-specific adapters trained individually on AG News (`0.373`), CommonsenseQA (`0.367`), or GSM8K (`0.317`).
2. **Inference-Time Reasoning on GSM8K** ([`part2-inference-reasoning/`](HW3-LLM-PEFT-Reasoning-RAG/part2-inference-reasoning))
   - Evaluated six reasoning strategies on a clean `64`-sample GSM8K benchmark (`inference_techniques.ipynb` + full CSV logs in `results/`). Accuracy progressed from Direct `/no_think` (`9.38%`, `47.5` avg tokens, `0.78s` latency) through CoT `/think` (`26.56%`, `512.0` tokens, `6.42s`), CoT `/no_think` (`45.31%`, `256.0` tokens, `3.19s`), and Few-shot `k = 1` (`46.88%`, `183.4` tokens, `2.19s`), peaking at **`51.56%`** with both **Self-Consistency (`N = 5`)** (`1,266.3` tokens, `16.83s`) and **Self-Refinement** (`489.8` tokens, `6.49s`).
3. **Conversational RAG Pipeline** ([`part3-rag-pipeline/`](HW3-LLM-PEFT-Reasoning-RAG/part3-rag-pipeline))
   - End-to-end Retrieval-Augmented Generation (RAG) system combining document chunking, dense retrieval, and FLAN-T5 with persistent conversation history (`Notebook3-RAG.ipynb`).

---

### HW4 — Deep Generative Models: VAEs, DDPM & VQ-VAE-2
[`HW4-Generative-Models-VAE-DDPM-VQVAE2/`](HW4-Generative-Models-VAE-DDPM-VQVAE2)

1. **Variational Autoencoders & Latent Geometry on CelebA-HQ** ([`part1-vae-celeba/`](HW4-Generative-Models-VAE-DDPM-VQVAE2/part1-vae-celeba))
   - Benchmarked `Core`, `U-Net Skip`, `Latent Skip`, and `vae_se` (Squeeze-and-Excitation) architectures in `P1_VAE.ipynb`, where `U-Net Skip` reached **`28.91` PSNR** and **`0.92` SSIM**. Also explores SLERP interpolations, latent attribute traversal, PCA/t-SNE/UMAP projections (`45/64` components capturing 90% variance), and posterior-bootstrap unconditional generation.
2. **Denoising Diffusion Probabilistic Models (DDPM) & Classifier-Free Guidance** ([`part2-ddpm-diffusion/`](HW4-Generative-Models-VAE-DDPM-VQVAE2/part2-ddpm-diffusion))
   - Implemented forward noising schedules, U-Net noise prediction, ancestral sampling, and Classifier-Free Guidance (CFG) in `P2_DDPM.ipynb`, reaching **`FID = 0.3397`** over `500` generated samples.
3. **Hierarchical VQ-VAE-2 on Omniglot** ([`part3-vqvae2-omniglot/`](HW4-Generative-Models-VAE-DDPM-VQVAE2/part3-vqvae2-omniglot))
   - Two-level hierarchical VQ-VAE-2 (`64×64`) with residual stacks, straight-through discrete codebook quantization, and perplexity/utilization diagnostics (`P3_VQVAE.ipynb`).

---

### HW5 — Self-Supervised Learning, CLIP & Diffusion Editing
[`HW5-SSL-CLIP-Diffusion-Editing/`](HW5-SSL-CLIP-Diffusion-Editing)

1. **Contrastive Self-Supervised Learning with SimCLR** ([`part1-simclr-ssl/`](HW5-SSL-CLIP-Diffusion-Editing/part1-simclr-ssl))
   - Implemented SimCLR (ResNet-18 + MLP projection head + NT-Xent loss) on STL-10 with frozen linear evaluation (`P1_SimCLR.ipynb`). With full augmentations, SimCLR reached **`62.30%` Top-1 / `97.33%` Top-5** accuracy, compared to **`55.85%` Top-1 / `96.15%` Top-5** when disabling color jitter (`-6.45` pts) and **`28.00%` Top-1 / `79.54%` Top-5** from random initialization (`-34.30` pts).
2. **CLIP Zero-Shot, LoRA Fine-Tuning, FAISS Retrieval & Stable Diffusion Conditioning** ([`part2-clip-lora-retrieval-sd/`](HW5-SSL-CLIP-Diffusion-Editing/part2-clip-lora-retrieval-sd))
   - Evaluated CLIP on the 45-class RESISC45 remote-sensing dataset (`P2_CLIP_LoRA_SD.ipynb`), raising zero-shot Top-1 accuracy from **`67.79%`** to **`95.17%`** (`+27.38` pts) via LoRA fine-tuning, building a FAISS text-to-image retrieval gallery, and swapping the adapted text encoder directly into Stable Diffusion v1.5.
3. **Mechanics of Latent Diffusion Image Editing** ([`part3-diffusion-editing/`](HW5-SSL-CLIP-Diffusion-Editing/part3-diffusion-editing))
   - Dissected Stable Diffusion 2.1 (`P3_Diffusion_Editing.ipynb`): **`48.00×`** VAE latent compression (`PSNR = 25.67 dB`), forward noise schedule & log-SNR curves, ODE step (`4–50`) and CFG scale (`1.0–25.0`) sweeps, CLIP embedding interpolation (`0.9941` cat/kitten cosine similarity), iterative InstructPix2Pix editing, and `9`-channel SD2 Inpainting.

---

## Theory Assignments — Questions & Analytical Solutions (`theory/`)

All five theoretical problem sets and step-by-step analytical derivations (Persian, **Sharif CE Deep Learning**) are organized in [`theory/`](theory):

| Document | Scope & Core Derivations Covered |
| :--- | :--- |
| [`HW1_Theory_Questions_and_Solutions.pdf`](theory/HW1_Theory_Questions_and_Solutions.pdf) | **Math, Backprop, Optimization & Regularization (21 pp., Q&A):** Chain rule Jacobians (`ReLU` diagonal, `Softmax` `sᵢ(δᵢⱼ − sⱼ)`), vectorized 2-layer `tanh` MLP backprop, `GD` on `50x² + y²`, `AdaGrad`/`RMSProp`/`Adam` bias correction, Newton's method quadratic convergence proof, Lipschitz bounds (`Lₖ ≤ L_σ ‖Wₖ‖₂`), and Lasso (`ℓ₁`) soft-thresholding vs. Ridge (`ℓ₂`) sparsity on whitened data |
| [`HW2_Theory_Questions_and_Solutions.pdf`](theory/HW2_Theory_Questions_and_Solutions.pdf) | **CNNs, Efficient Vision, Re-Param & RNNs (26 pp., Q&A):** Convolution translation equivariance & Toeplitz equivalence (`MLP` parameter sharing), exact `5×5` conv forward/backward (`stride = 2, pad = 1`), `ShuffleNet` (Depthwise Separable FLOPs & SVD rank-1 bound, Group Conv, Channel Shuffle), `RepVGG` structural re-parameterization (`Conv+BN` fusion, `1×1 → 3×3`, ResNet block fusion, `-10.03%` FLOPs, `1.8×` Arithmetic Intensity), RNN `BPTT` vanishing/exploding gradients, `LSTM` vs. `GRU` equivalence, Constant Error Carousel (`CEC`) & `MGU` |
| [`HW3_Theory_Questions_and_Solutions.pdf`](theory/HW3_Theory_Questions_and_Solutions.pdf) | **Transformers, PEFT, Inference Scaling, Vision ViT/DETR & RoPE (47 pp., Q&A):** Multi-Head Attention degeneracy & gated head pruning, `Post-LN` vs. `Pre-LN` gradient flow & `T-Fixup`, `LoRA` parameter reduction (`99.61%` at `d = k = 4096, r = 8`), dynamic vs. merged serving & inference-time verifier scaling (`6,000`-token budget), `Full Attention` (`206.16 GMAC`) vs. `Local Causal` (`73.01 GMAC`) vs. `Causal Conv` (`2,199.02 GMAC`), `Prompt Tuning` (`6,836×`) vs. `Prefix Tuning` (`712×`), `ViT` convolutional stem, `Swin` shifted windows, `DETR` Hungarian matching (`L1 + GIoU + no-object`), and Sinusoidal PE vs. `RoPE` (`qₘᵀ kₙ = qᵀ R((n − m)θ) k`) |
| [`HW4_Theory_Questions_and_Solutions.pdf`](theory/HW4_Theory_Questions_and_Solutions.pdf) | **Hierarchical VAEs, f-GANs, DDPM & Guided Diffusion (29 pp., Q&A):** Ladder VAE (`LVAE`) top-down inference, hierarchical `KL` ELBO decomposition, precision-weighted Gaussian posterior fusion & `β` warm-up; `f`-GANs (Fenchel conjugates, forward vs. reverse `KL`, `L_D* = −log 4 + 2 D_JS`, Dirac `W₁` vs. `JS` saturation, Precision/Recall); `DDPM` closed-form reverse posterior, `L_VLB`-to-MSE derivation & `L_simple`; Tweedie's formula, Probability Flow `ODE` vs. `SDE`, deterministic `DDIM`; `SGLD`, Annealed Langevin, Classifier Guidance & Classifier-Free Guidance (`CFG`) |
| [`HW5_Theory_Solutions.pdf`](theory/HW5_Theory_Solutions.pdf) | **CLIP, VLMs & Self-Supervised Learning (7 pp., Solutions):** `CLIP` contrastive objective vs. compositionality ("bag-of-concepts" & easy-negative dominance), `CoOp`/`CoCoOp` bias-variance & `λ_c L_CLIP + λ_g L_gen`; `MLP` projector vs. `Q-Former` (`BLIP-2` vs. `CLIP` vs. `LLaVA`); `MoCo` (`m = 0.999`), `BYOL` stop-gradient/predictor collapse avoidance, `DINO` centering vs. sharpening, `MAE` (`75%` masking = `93.75%` encoder savings); `InfoNCE` mutual information bound (`MI ≥ log N − L`) & `SimCLR` `2N × 2N` affinity memory (`1 GiB` at `N = 8192`) |

---

## Course Exams & Quizzes (`exams/`)

All six official course quizzes and exams (including complete analytical solutions for Quiz 1 & Quiz 4) are archived in [`exams/`](exams):

| Document | Scope & Core Theoretical Topics Covered |
| :--- | :--- |
| [`Quiz1_Solutions.pdf`](exams/Quiz1_Solutions.pdf) | Non-linearity necessity & saddle points in high dimensions; ill-conditioned curvature vs. RMSProp; overparameterized memorization; full backprop derivation & sigmoid saturation (`~10⁻²` damping); Taylor stability bound `0 < η < 2/λ_max` |
| [`Quiz2.pdf`](exams/Quiz2.pdf) | Conv vs. FC layers & receptive fields (`4×4` stack); Inception vs. Residual blocks; Faster R-CNN RPN & bbox regression; unidirectional RNN recency bias; U-Net shape table; RNN vanishing gradient & LSTM cell partial derivatives |
| [`Quiz3.pdf`](exams/Quiz3.pdf) | Self-Attention structural power (`W_V = X` bottleneck & `O(TD²)` associativity vs. Softmax `O(T²D)`), `LoRA` matrix gradients (`∂L/∂A`, `∂L/∂B`) & asymmetric zero/Gaussian init, and `LayerNorm` affine invariance + `Pre-LN` vs. `Post-LN` residual Jacobian (`I + J_F`) |
| [`Quiz4_Solutions.pdf`](exams/Quiz4_Solutions.pdf) | `GAN` `min_G max_D` game, mode collapse, vanishing gradients, `WGAN` Wasserstein distance fix & `GAN` vs. `VAE` likelihood-vs.-sharpness trade-off; `ELBO` gradient variance (Reparameterization Trick vs. Score-Function / `REINFORCE`); Implicit Score Matching (`ISM`), manifold/low-density Langevin failure & denoising noise-prediction equivalence |
| [`Midterm_Exam.pdf`](exams/Midterm_Exam.pdf) | Second-order Newton vs. first-order optimization, BatchNorm, Dropout as ensembling, Attention in Seq2Seq, Permutation-invariant Set Aggregation, 1D-CNN + AvgPool backprop, RPN anchor generation (`20×15×9`), ViT-style Transformer Image Captioning MLE, ICL vs. Full Fine-Tuning & RLHF |
| [`Final_Exam.pdf`](exams/Final_Exam.pdf) | BERT `[MASK]` 80/10/10 trade-off, Classifier-Free Guidance (`w = 0, 1, >0`), RLHF KL penalty, LoRA asymmetric initialization (`B=0, A~N(0,σ²)`), shared `W_Q = W_K` attention symmetry, DDPM step-compression vs. DDIM, `β`-VAE disentanglement vs. posterior collapse, VLM connector warmup, cGAN objective (`D_adv + D_class`), SimCLR NT-Xent collapse prevention & BYOL predictor/EMA collapse analysis, Linear Attention as implicit Gradient Descent in In-Context Learning, and DDPM KL-to-`L_simple` equivalence |

---

## Author & Course Details

- **Author:** **Alireza Lashkarbolooki** — M.Sc. Student in Bioinformatics, Sharif University of Technology  
  [Portfolio](https://alirezalashkar.github.io/) · [GitHub](https://github.com/AlirezaLashkar) · [LinkedIn](https://www.linkedin.com/in/alireza-lashkarbolooki)
- **Course:** Deep Learning (Winter 2026)  
  Instructed by **Dr. Mahdieh Soleymani Baghshah**, Department of Computer Engineering, Sharif University of Technology.
