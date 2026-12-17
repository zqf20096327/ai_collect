# Generalized Deep Learning for Histopathology Image Classification Using Supervised Contrastive Learning

## Team Members

| Name | Section |
| --- | --- |
| محمد تامر عطوه السيد | 3 |
| محمد ايهاب عبدالعزيز ابو ورده | 3 |
| محمد جمال السيد علي | 3 |
| احمد اسامه سعيد | 1 |

## Paper & Journal Metadata

| Field | Value |
| --- | --- |
| **Title of the paper** | Generalized deep learning for histopathology image classification using supervised contrastive learning |
| **Journal** | *Journal of Advanced Research* (Elsevier) |
| **Publication year** | 2025 (Vol. 75, pp. 389–404) |
| **SJR quartile** | Q1 (SJR 2025 = 3.148, H-index = 122) |
| **WoS / JCR** | Q1 in SCIE (JIF 2025 = 17.1) |
| **Paper accuracy (MHIST, 2-class)** | 90.257% ± 0.919% (5-fold CV) |
| **Paper accuracy (EBHI, 5-class)** | 91.930% ± 0.828% (5-fold CV) |
| **Paper accuracy (all datasets)** | 78.938% (BRACS 7-class) to 99.916% (In-House 2-class) |
| **Paper link** | [ScienceDirect Article Page](https://sciencedirect.com) |
| **SJR link** | [SCImago Journal Profile](https://scimagojr.com) |

**LC25000 = Lung and Colon Cancer Histopathological Image Dataset**

- Total images: 25,000
- Image resolution: 768 × 768
- Image format: JPEG
- Tissue types: Lung and colon.
- Classification: 5 classes.

| **Class** | **Meaning** |
| :--- | :--- |
| `colon_aca` | Colon Adenocarcinoma |
| `colon_n` | Benign Colon Tissue |
| `lung_aca` | Lung Adenocarcinoma |
| `lung_n` | Benign Lung Tissue |
| `lung_scc` | Lung Squamous Cell Carcinoma |

## Direct Comparison

| Feature | MHIST | LC25000 |
| :--- | :--- | :--- |
| **Total images** | 3,152 | 25,000 |
| **Classes** | 2 | 5 |
| **Image size** | 224×224 | 768×768 |
| **Tissue** | Colon | Colon & Lung |
| **Task** | Polyp classification | Cancer/tissue classification |
| **Format** | PNG | JPEG |
| **Class distribution** | Not equally balanced | 5,000 per class |

## Performance Comparison

| Metric | Original Result (Paper — MHIST, 2-Class) | Our Simplified Run (LC25000, 5-Class) |
| --- | --- | --- |
| **Accuracy** | 90.257% (± 0.919%) | **96.38%** (0.9638) |
| **Precision** | 88.816% (± 1.072%) | **96.46%** (Macro: 0.9646) |
| **Recall** | 88.627% (± 1.158%) | **96.39%** (Macro: 0.9639) |
| **F1-score** | 88.679% (± 1.124%) | **96.38%** (Macro: 0.9638 / Weighted: 0.9637) |

### Training Summary (LC25000)

- **Best Epoch:** 10
- **Best Validation Loss:** 0.0534
- **Best Validation Accuracy:** 98.12% (0.9812)
- **Test Accuracy:** 96.38% (0.9638)

![Colon](/Colon.png)

![SJR](/SJR.png)

![Chart](/chart.png)

![Confusion matrix](/Confusionmatrix.png)

![Accurcy](/Accurcy.png)
