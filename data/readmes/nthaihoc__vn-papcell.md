<div align="center">

<img src="src/figures/vn-papcell.png" alt="Representative single-cell cervical cytology samples across the five Bethesda classes in VN-PapCell">

<h1>🔬 VN-PapCell</h1>

<p>
  <strong>A Large-Scale Vietnamese Single-Cell Cervical Cytology Dataset</strong><br>
  <em>(Formerly released on Kaggle as <code>CC-VN2025</code>)</em>
</p>

<p>
  <a href="https://www.kaggle.com/datasets/nguyenthaihoc/datasets-iast"><img src="https://img.shields.io/badge/Kaggle-v2.0-0284C7?style=flat-square&logo=kaggle&logoColor=white&labelColor=1E293B" alt="Kaggle v2.0"></a>
  <a href="https://www.ncbi.nlm.nih.gov/books/NBK2670/"><img src="https://img.shields.io/badge/Bethesda-5%20Classes-0D9488?style=flat-square&logo=pubmed&logoColor=white&labelColor=1E293B" alt="Bethesda 5 Classes"></a>
  <a href="https://link.springer.com/chapter/10.1007/978-3-031-80943-9_19"><img src="https://img.shields.io/badge/Springer-ICTA-2563EB?style=flat-square&logo=springer&logoColor=white&labelColor=1E293B" alt="Springer ICTA 2024"></a>
  <a href="https://ictu.edu.vn/"><img src="https://img.shields.io/badge/IAST-ICTU-4F46E5?style=flat-square&logo=academia&logoColor=white&labelColor=1E293B" alt="IAST ICTU"></a>
  <a href="https://creativecommons.org/licenses/by/4.0/"><img src="https://img.shields.io/badge/License-CC%20BY%204.0-475569?style=flat-square&logo=creativecommons&logoColor=white&labelColor=1E293B" alt="CC BY 4.0"></a>
</p>

<p>
  🌐 <strong>English</strong> &nbsp;|&nbsp; <a href="README.vi.md">Tiếng Việt</a>
</p>

</div>

## Introduction

**VN-PapCell** (initially published on [Kaggle](https://www.kaggle.com/datasets/nguyenthaihoc/datasets-iast) as `CC-VN2025`) is an open-source medical imaging dataset of single-cell cervical cytology images collected in Vietnam. Developed collaboratively by the [Institute of Applied Science and Technology](https://ictu.edu.vn/) (IAST) at the [University of Information and Communication Technology](https://ictu.edu.vn/) (ICTU), and the Department of Pathology at **Hospital A Thai Nguyen**, it provides a clinically verified resource for automated Computer Vision and Deep Learning research in cervical cancer screening.

## Sampling and Annotation Protocol

Cytological specimens were collected during routine gynecological screenings at the **Department of Pathology, Hospital A Thai Nguyen**, Vietnam, using the conventional [Papanicolaou test (Pap smear)](https://en.wikipedia.org/wiki/Pap_test). Exfoliated cervical cells were smeared onto glass slides, fixed, and stained using the [Papanicolaou stain](https://en.wikipedia.org/wiki/Papanicolaou_stain) to highlight nuclear and cytoplasmic morphology.

Glass slides were digitized under clinical optical microscopy, after which individual abnormal squamous cells were manually cropped at their native spatial resolutions and independently annotated by board-certified pathologists in accordance with [The Bethesda System](https://en.wikipedia.org/wiki/Bethesda_system). Prior to public release, all images and metadata were de-identified to remove [Personally Identifiable Information (PII)](https://en.wikipedia.org/wiki/Personally_identifiable_information) in compliance with Vietnamese biomedical research ethics regulations.

## Dataset Overview and Partitioning

### Versioning

| Version | Status | Total Images | Description |
| :--- | :--- | :---: | :--- |
| **`v2.0`** | **Current Public Release** ([Kaggle](https://www.kaggle.com/datasets/nguyenthaihoc/datasets-iast)) | **22,434** | Expanded release adding $\approx 6{,}789$ single-cell patches collected and annotated under the identical clinical protocol. |
| **`v1.0`** | Initial Cohort (Archived) | 15,645 | Preliminary subset used in our 2024 studies ([Tran et al., 2024a](https://link.springer.com/chapter/10.1007/978-3-031-80943-9_19); [Tran et al., 2024b](https://link.springer.com/chapter/10.1007/978-3-031-80943-9_18)); merged into `v2.0` and no longer distributed separately. |

### Class Distribution

The current `v2.0` release is partitioned via a fixed-seed [stratified random split](https://scikit-learn.org/stable/modules/cross_validation.html#stratification) into **70% training** ($15{,}704$), **15% validation** ($3{,}365$), and **15% test** ($3{,}365$) subsets, preserving class proportions across all five [Bethesda System](https://www.ncbi.nlm.nih.gov/books/NBK2670/) categories (associated with [Human Papillomavirus (HPV)](https://www.who.int/news-room/fact-sheets/detail/human-papilloma-virus-and-cancer) progression):

| Class Label | Full Diagnostic Terminology | Total |
| :--- | :--- | :---: |
| **ASC-US** | Atypical Squamous Cells of Undetermined Significance | 3,869 |
| **ASC-H** | Atypical Squamous Cells, Cannot Exclude HSIL | 5,669 |
| **LSIL** | Low-Grade Squamous Intraepithelial Lesion | 4,780 |
| **HSIL** | High-Grade Squamous Intraepithelial Lesion | 6,355 |
| **SCC** | Squamous Cell Carcinoma | 1,761 |
| **Total** | | **22,434** |

## Usage

**Step 1 - Install the Kaggle API.** 

Install the official [Kaggle API](https://github.com/Kaggle/kaggle-api) command-line client via `pip`:

```bash
pip install kaggle
```

**Step 2 - Configure API Credentials.** 

Sign in to your Kaggle account, go to (Settings $\rightarrow$ API $\rightarrow$ Create New Token). This automatically downloads `kaggle.json` to your `Downloads` folder.
Create the `.kaggle` configuration directory and move `kaggle.json` into it using the commands below for your operating system:

- **Linux / macOS (Bash / Zsh):**

    ```bash
    mkdir -p ~/.kaggle
    mv ~/Downloads/kaggle.json ~/.kaggle/
    chmod 600 ~/.kaggle/kaggle.json
    ```
- **Windows (PowerShell):**

   ```powershell
   New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.kaggle"
   Move-Item -Path "$env:USERPROFILE\Downloads\kaggle.json" -Destination "$env:USERPROFILE\.kaggle\kaggle.json" -Force
   ```

**Step 3 - Download and Extract the Dataset.**

Run the following command to download `VN-PapCell v2.0` from [Kaggle](https://www.kaggle.com/datasets/nguyenthaihoc/datasets-iast) and automatically extract it into `data/`:

```bash
kaggle datasets download -d nguyenthaihoc/datasets-iast -p data/ --unzip
```

Once extracted, `data/vn-papcell/` follows the full stratified directory tree below:

```text
data/vn-papcell/
├── train/              
│   ├── ASC_H/
│   ├── ASC_US/
│   ├── HSIL/
│   ├── LSIL/
│   └── SCC/
├── dev/                 
│   ├── ASC_H/
│   ├── ASC_US/
│   ├── HSIL/
│   ├── LSIL/
│   └── SCC/
├── test/ 
│   ├── ASC_H/
│   ├── ASC_US/
│   ├── HSIL/
│   ├── LSIL/
│   └── SCC/
├── metadata.csv
└── metadata.json
```

## Related Work

Because `v1.0` was merged into `v2.0`, the results below serve as historical reference baselines on the initial $15{,}645$-image cohort rather than direct comparisons against the `v2.0` test set.

**Ensemble Learning Across Input Resolutions.** In [Tran et al. (2024a)](https://link.springer.com/chapter/10.1007/978-3-031-80943-9_19), six ImageNet-pretrained backbones (MobileNetV2, InceptionV3, InceptionResNetV2, VGG16, ResNet101, and Xception) and seven stacking ensemble pooling methods (Majority Voting, Fuzzy Distance, KNN, Naive Bayes, Decision Tree, SVM, and Logistic Regression) were evaluated on `v1.0` ($80/10/10$ split) at resolutions of $128 \times 128$, $224 \times 224$, and $256 \times 256$.

<div align="center">

<img src="src/figures/model-per-inputsize.png" alt="Single Backbone Results v1.0" width="70%"><br>
<sub><b>Figure 1:</b> Single-model classification performance on <code>v1.0</code> across input resolutions (Source: <a href="https://link.springer.com/chapter/10.1007/978-3-031-80943-9_19">Tran et al., 2024a</a>).</sub>

<br>

<img src="src/figures/ensemble-per-inputsize.png" alt="Ensemble Learning Results v1.0" width="70%"><br>
<sub><b>Figure 2:</b> Heterogeneous stacking ensemble performance on <code>v1.0</code> across pooling strategies (Source: <a href="https://link.springer.com/chapter/10.1007/978-3-031-80943-9_19">Tran et al., 2024a</a>).</sub>

</div>

**Transfer Learning and Fine-Tuning Strategies.** In [Tran et al. (2024b)](https://link.springer.com/chapter/10.1007/978-3-031-80943-9_18), frozen feature extraction and end-to-end fine-tuning with dual fully connected heads were compared on `v1.0` across VGG19, InceptionV3, ResNet101, DenseNet201, ViT, and FasterViT.

<div align="center">

<img src="src/figures/finetune-2fullyconnected.png" alt="Fine-tuning with 2 fully connected layers on v1.0" width="70%"><br>
<sub><b>Figure 3:</b> Fine-tuning strategy with two fully connected layers on <code>v1.0</code> (Source: <a href="https://link.springer.com/chapter/10.1007/978-3-031-80943-9_18">Tran et al., 2024b</a>).</sub>

</div>

## Acknowledgments

This work was supported by **Project No. ĐT/YD/08/2021** at the **Department of Pathology, Hospital A Thai Nguyen**, Vietnam. We thank the clinical pathologists and laboratory staff at Hospital A Thai Nguyen for slide preparation and Bethesda labeling, and the research team at [IAST](https://ictu.edu.vn/), [ICTU](https://ictu.edu.vn/), for dataset curation and experimental validation.

If you find **VN-PapCell** helpful for your research, please consider giving this repository a **Star ⭐** to support its visibility in the open-source medical imaging community!

## License

The **VN-PapCell** dataset and documentation are released under the [Creative Commons Attribution 4.0 International License](LICENSE) (CC BY 4.0).

## Citation

If you use **VN-PapCell** in your research or publications, please cite our foundational papers:

```bibtex
@inproceedings{tran2024ensemble_cervical,
  author    = {Tran, Van-Khanh and Nguyen, Thai-Hoc and Dinh, Xuan-Lam and Nghiem, Chi-Cuong},
  title     = {A Study on Ensemble Learning for Cervical Cytology Classification},
  booktitle = {Advances in Information and Communication Technology (ICTA 2024)},
  series    = {Lecture Notes in Networks and Systems},
  publisher = {Springer},
  year      = {2024},
  pages     = {178--186},
  doi       = {10.1007/978-3-031-80943-9_19}
}

@inproceedings{tran2024transfer,
  author    = {Tran, Van-Khanh and Do, Duy-Thanh and Dinh, Xuan-Lam and Nghiem, Chi-Cuong},
  title     = {Transfer Learning for Cervical Cancer Multi-Class Classification},
  booktitle = {Advances in Information and Communication Technology (ICTA 2024)},
  series    = {Lecture Notes in Networks and Systems},
  publisher = {Springer},
  year      = {2024},
  pages     = {169--177},
  doi       = {10.1007/978-3-031-80943-9_18}
}
```