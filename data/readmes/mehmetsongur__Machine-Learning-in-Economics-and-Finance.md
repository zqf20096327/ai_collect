# Machine Learning in Economics and Finance

![Machine Learning in Economics and Finance: 14-week course](assets/social-preview.png)

Weekly materials for the 14-week course **Machine Learning in Economics and Finance** at Dicle University: slides, lecture videos and code. The course is taught in Turkish.

**Course page (Turkish):** https://www.songurmehmet.com/dersler/ekonomi-ve-finansta-makine-ogrenmesi.html

🇹🇷 *Dersin Türkçe sayfası için yukarıdaki bağlantıya tıklayın; slaytlar ve videolar Türkçedir.*

**Format:** a theory block (weeks 1–8) followed by an applied block in Google Colab (weeks 9–14). Slides, videos and code are added to each week as they are published.

**Before each class:** the lecture videos are pre-class material. Students are expected to watch the week's video before coming to class.

🇹🇷 *Videolar ders öncesi izlenmesi gereken materyallerdir; öğrencilerin her haftanın videosunu derse gelmeden önce izlemesi beklenir.*

**Code for the theory weeks:** each notebook reproduces the simulations behind the figures and tables in that week's lecture notes and slides (simulated data, fixed random seeds, so the numbers match the course materials). The notebooks are in Turkish and run in Google Colab with no installation; locally they need `numpy`, `pandas`, `matplotlib` and `scikit-learn` (Week 6 also uses `shap`, which the notebook installs if missing).

**Self-study lab:** [ML Lab](https://mehmetsongur.github.io/ml-lab/) is a no-install, in-browser companion for students who have never written code: have AI write the code, audit it and interpret the result (source and Colab notebooks: [ml-lab](https://github.com/mehmetsongur/ml-lab)).

🇹🇷 *Kod yazmaya yeni başlayanlar için tarayıcıda çalışan, kurulumsuz bir öz çalışma ortamı: [ML Laboratuvarı](https://mehmetsongur.github.io/ml-lab/?lang=tr).*

*Last updated: 31 December 2026*

## Theory block

| Week | Topic | Slides | Video | Code |
|:--:|---|:--:|:--:|:--:|
| 1 | Artificial intelligence, machine learning and deep learning; how they differ from econometrics (prediction vs. causality) | [PDF](https://www.songurmehmet.com/assets/dersler/ml/Hafta01_Slaytlar.pdf) | [Watch](https://youtu.be/NK_xTGsUph8) | [Notebook](code/Hafta01_Katsayi_ve_Ongoru.ipynb) · [Colab](https://colab.research.google.com/github/mehmetsongur/Machine-Learning-in-Economics-and-Finance/blob/main/code/Hafta01_Katsayi_ve_Ongoru.ipynb) |
| 2 | Types of learning, features and target, data types, data preparation concepts | [PDF](https://www.songurmehmet.com/assets/dersler/ml/Hafta02_Slaytlar.pdf) | [Watch](https://www.youtube.com/watch?v=epkgrEX1N7Q) | [Notebook](code/Hafta02_Veri_Hazirlama.ipynb) · [Colab](https://colab.research.google.com/github/mehmetsongur/Machine-Learning-in-Economics-and-Finance/blob/main/code/Hafta02_Veri_Hazirlama.ipynb) |
| 3 | Model performance: overfitting, bias–variance, cross-validation, data leakage | [PDF](https://www.songurmehmet.com/assets/dersler/ml/Hafta03_Slaytlar.pdf) | [Watch](https://youtu.be/TzWIzMklU9Q) | [Notebook](code/Hafta03_Model_Basarisi.ipynb) · [Colab](https://colab.research.google.com/github/mehmetsongur/Machine-Learning-in-Economics-and-Finance/blob/main/code/Hafta03_Model_Basarisi.ipynb) |
| 4 | Regression and regularization: OLS, Ridge, Lasso | [PDF](https://www.songurmehmet.com/assets/dersler/ml/Hafta04_Slaytlar.pdf) | [Watch](https://youtu.be/ikeSm14HldU) | [Notebook](code/Hafta04_Ridge_ve_Lasso.ipynb) · [Colab](https://colab.research.google.com/github/mehmetsongur/Machine-Learning-in-Economics-and-Finance/blob/main/code/Hafta04_Ridge_ve_Lasso.ipynb) |
| 5 | Classification: logistic regression, confusion matrix, ROC-AUC, imbalanced data | [PDF](https://www.songurmehmet.com/assets/dersler/ml/Hafta05_Slaytlar.pdf) | [Watch](https://youtu.be/I_KFG54WLYQ) | [Notebook](code/Hafta05_Siniflandirma.ipynb) · [Colab](https://colab.research.google.com/github/mehmetsongur/Machine-Learning-in-Economics-and-Finance/blob/main/code/Hafta05_Siniflandirma.ipynb) |
| 6 | Trees and ensemble methods (random forest, boosting); interpretability (SHAP) | [PDF](https://www.songurmehmet.com/assets/dersler/ml/Hafta06_Slaytlar.pdf) | [Watch](https://youtu.be/vVVAFPZKVwg) | [Notebook](code/Hafta06_Agaclar_ve_SHAP.ipynb) · [Colab](https://colab.research.google.com/github/mehmetsongur/Machine-Learning-in-Economics-and-Finance/blob/main/code/Hafta06_Agaclar_ve_SHAP.ipynb) |
| 7 | Unsupervised learning and an introduction to text: k-means, PCA; turning text into numbers (bag of words, TF-IDF), dictionary-based tone measurement | [PDF](https://www.songurmehmet.com/assets/dersler/ml/Hafta07_Slaytlar.pdf) | [Watch](https://youtu.be/2def3WYU5s0) | [Notebook](code/Hafta07_Denetimsiz_Ogrenme.ipynb) · [Colab](https://colab.research.google.com/github/mehmetsongur/Machine-Learning-in-Economics-and-Finance/blob/main/code/Hafta07_Denetimsiz_Ogrenme.ipynb) |
| 8 | Midterm exam | | | |

## Applied block (Google Colab)

| Week | Topic | Slides | Video | Code |
|:--:|---|:--:|:--:|:--:|
| 9 | Introduction to Colab and Python; pulling data from FRED and EVDS (CBRT); checking a new series; reviewing AI-written code | [PDF](https://www.songurmehmet.com/assets/dersler/ml/Hafta09_Slaytlar.pdf) | No video · pre-class: [ML Lab, Module 0](https://mehmetsongur.github.io/ml-lab/?lang=tr) | [Notebook](code/Hafta09_Colab_ve_Veri_Cekme.ipynb) · [Colab](https://colab.research.google.com/github/mehmetsongur/Machine-Learning-in-Economics-and-Finance/blob/main/code/Hafta09_Colab_ve_Veri_Cekme.ipynb) |
| 10 | Inflation forecasting: random-walk benchmark, OLS, Ridge and Lasso; expanding-window evaluation | [PDF](https://www.songurmehmet.com/assets/dersler/ml/Hafta10_Slaytlar.pdf) | No video · pre-class: [ML Lab, Module 3](https://mehmetsongur.github.io/ml-lab/?lang=tr) | [Notebook](code/Hafta10_Enflasyon_Tahmini.ipynb) · [Colab](https://colab.research.google.com/github/mehmetsongur/Machine-Learning-in-Economics-and-Finance/blob/main/code/Hafta10_Enflasyon_Tahmini.ipynb) |
| 11 | Credit risk on real bank data: logistic regression, random forest and boosting; interpretation with SHAP | [PDF](https://www.songurmehmet.com/assets/dersler/ml/Hafta11_Slaytlar.pdf) | No video · pre-class: [ML Lab, Module 4](https://mehmetsongur.github.io/ml-lab/?lang=tr) | [Notebook](code/Hafta11_Kredi_Riski.ipynb) · [Colab](https://colab.research.google.com/github/mehmetsongur/Machine-Learning-in-Economics-and-Finance/blob/main/code/Hafta11_Kredi_Riski.ipynb) |
| 12 | Financial time series: yen/dollar returns and volatility; walk-forward validation, overlapping targets and data snooping | [PDF](https://www.songurmehmet.com/assets/dersler/ml/Hafta12_Slaytlar.pdf) | No video · pre-class: [ML Lab, Module 6](https://mehmetsongur.github.io/ml-lab/?lang=tr) | [Notebook](code/Hafta12_Finansal_Zaman_Serileri.ipynb) · [Colab](https://colab.research.google.com/github/mehmetsongur/Machine-Learning-in-Economics-and-Finance/blob/main/code/Hafta12_Finansal_Zaman_Serileri.ipynb) |
| 13 | Central bank texts: 201 FOMC statements; TF-IDF similarity, dictionary tone, LLM labels vs. dictionary and hand coding; look-ahead bias | [PDF](https://www.songurmehmet.com/assets/dersler/ml/Hafta13_Slaytlar.pdf) | No video · pre-class: [ML Lab, Module 7](https://mehmetsongur.github.io/ml-lab/?lang=tr) | [Notebook](code/Hafta13_Merkez_Bankasi_Metinleri.ipynb) · [Colab](https://colab.research.google.com/github/mehmetsongur/Machine-Learning-in-Economics-and-Finance/blob/main/code/Hafta13_Merkez_Bankasi_Metinleri.ipynb) |
| 14 | Project presentations | | | |

## Author

**Prof. Dr. Mehmet Songur**<br>
Department of Economics, Faculty of Economics and Administrative Sciences<br>
Dicle University · Diyarbakır, Türkiye<br>
Areas of specialisation: economics, macroeconomics, econometrics, applied AI

### Academic Profiles

- <img src="https://cdn.simpleicons.org/googlescholar/4285F4" width="16" height="16" alt=""> [Google Scholar](https://scholar.google.com.tr/citations?user=aIydQBUAAAAJ&hl=en)
- <img src="https://cdn.simpleicons.org/orcid/A6CE39" width="16" height="16" alt=""> [ORCID](https://orcid.org/0000-0003-4763-9314)
- <img src="https://cdn.simpleicons.org/scopus/E9711C" width="16" height="16" alt=""> [Scopus](https://www.scopus.com/authid/detail.uri?authorId=57211849417)
- <img src="https://cdn.simpleicons.org/clarivate/9D2B6B" width="16" height="16" alt=""> [Web of Science](https://www.webofscience.com/wos/author/record/ABI-2540-2020)

### Links

- 🌐 [songurmehmet.com](https://songurmehmet.com)
- 𝕏 [X](https://x.com/mehmetsongur_)
- <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/linkedin/linkedin-original.svg" width="16" height="16" alt=""> [LinkedIn](https://tr.linkedin.com/in/mehmetsongur)
- <img src="https://cdn.simpleicons.org/youtube/FF0000" width="16" height="16" alt=""> [YouTube](https://www.youtube.com/channel/UCfeckeM1sASHHl5ZmQ7lqDQ)
- <img src="https://cdn.simpleicons.org/instagram/E4405F" width="16" height="16" alt=""> [Instagram](https://www.instagram.com/mmtsngr/)
- <img src="https://cdn.simpleicons.org/medium/00AB6C" width="16" height="16" alt=""> [Medium](https://medium.com/@mmtsngr)

## License

© 2026 Mehmet Songur. The course materials in this repository are licensed under [Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0)](https://creativecommons.org/licenses/by-nc-nd/4.0/).

You may share and link to them in teaching, with attribution to the author. Commercial use and modified versions are not permitted.

Third-party material included in the slides (figures, tables, data) is excluded from this license and remains subject to its own terms.

The code in the [`code/`](code/) folder (Jupyter notebooks) is licensed separately under the [MIT License](code/LICENSE): you may use, adapt and redistribute it, including in your own courses, provided the copyright notice is kept.
