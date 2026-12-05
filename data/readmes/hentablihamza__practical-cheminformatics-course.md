# Practical Cheminformatics Course

A hands-on course in 12 notebooks, from Python basics to building and validating QSAR models and running virtual screens. Everything runs in the browser on Google Colab.

[![CI](https://github.com/hentablihamza/practical-cheminformatics-course/actions/workflows/ci.yml/badge.svg)](https://github.com/hentablihamza/practical-cheminformatics-course/actions/workflows/ci.yml)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%20%7C%203.11-blue.svg)](https://www.python.org)
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hentablihamza/practical-cheminformatics-course/blob/main/notebooks/01_python_pandas_for_chemists.ipynb)

This is part 2 of a pair. Part 1, the [Practical Biopython Course](https://github.com/hentablihamza/practical-biopython-course), follows EGFR from gene and sequence to the drug-bound crystal structure. This half picks up the same target from the chemistry side: 6,871 EGFR inhibitors curated from ChEMBL 37, carried through descriptors, fingerprints, 3D conformers, clustering, QSAR and a final screen. Either one can be taken first.

![Top 20 compounds from the capstone screen](docs/top20_egfr_screen.png)

*The last cell of Notebook 12: the top 20 compounds from a screen of 2,763 held-out molecules whose scaffolds the model never saw. Nineteen of the twenty are measured actives, against a 53 % active rate in the library as a whole.*

📄 **[One-page RDKit cheat sheet (PDF)](docs/rdkit_cheatsheet.pdf)**, covering every operation the course uses: parsing, descriptors, fingerprints, SMARTS, scaffolds, conformers and 3D, drawing, file I/O. The markdown source is in [`docs/rdkit_cheatsheet.md`](docs/rdkit_cheatsheet.md), and `scripts/build_cheatsheet.py` rebuilds the PDF.

Each notebook runs end to end on free [Google Colab](https://colab.research.google.com), so there is nothing to install. The datasets are small public ones (curated ChEMBL bioactivity, Delaney ESOL solubility), close to what you meet in real projects.

## Who this is for

- Chemistry and biology students, and Ph.D. researchers, who are starting out in computational drug discovery.
- Experimental chemists who want to analyze their own compound and assay data.
- Programmers moving into cheminformatics who want a tour of RDKit and scikit-learn with real chemistry attached.

Basic Python is enough. Notebook 01 covers the pandas you need, and everything else is explained when it first shows up.

## Syllabus

Click a badge to open a notebook in Colab, or browse the [`notebooks/`](notebooks) folder.

| # | Notebook | You will learn to… | Colab |
|---|----------|--------------------|-------|
| 01 | Python & pandas for chemists | load, filter, group, and plot a molecular dataset | [![Open](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hentablihamza/practical-cheminformatics-course/blob/main/notebooks/01_python_pandas_for_chemists.ipynb) |
| 02 | RDKit basics | turn SMILES into molecules, inspect atoms/bonds, draw, canonicalize | [![Open](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hentablihamza/practical-cheminformatics-course/blob/main/notebooks/02_rdkit_basics.ipynb) |
| 03 | Descriptors & drug-likeness | compute MW/logP/TPSA, apply Lipinski and Veber, read QED, LE and LLE | [![Open](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hentablihamza/practical-cheminformatics-course/blob/main/notebooks/03_descriptors_druglikeness.ipynb) |
| 04 | Fingerprints & similarity | Morgan/MACCS fingerprints, Tanimoto, similarity search | [![Open](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hentablihamza/practical-cheminformatics-course/blob/main/notebooks/04_fingerprints_similarity.ipynb) |
| 05 | Conformers, 3D & shape | ETKDG conformers, MMFF minimisation, O3A alignment, shape similarity | [![Open](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hentablihamza/practical-cheminformatics-course/blob/main/notebooks/05_conformers_3d_shape.ipynb) |
| 06 | Substructure search & SMARTS | match substructures, write SMARTS, flag PAINS | [![Open](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hentablihamza/practical-cheminformatics-course/blob/main/notebooks/06_substructure_smarts.ipynb) |
| 07 | Standardization & curation | clean structures, harmonize units, deduplicate, aggregate replicates | [![Open](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hentablihamza/practical-cheminformatics-course/blob/main/notebooks/07_standardization_curation.ipynb) |
| 08 | Getting data from ChEMBL | query the ChEMBL REST API, paginate, handle failures | [![Open](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hentablihamza/practical-cheminformatics-course/blob/main/notebooks/08_chembl_data_access.ipynb) |
| 09 | Chemical space, clustering & scaffolds | PCA, t-SNE, UMAP, Murcko scaffolds, Butina clusters, diverse subsets | [![Open](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hentablihamza/practical-cheminformatics-course/blob/main/notebooks/09_chemical_space_clustering.ipynb) |
| 10 | Your first QSAR model | train and evaluate a random forest, baselines, parity plots | [![Open](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hentablihamza/practical-cheminformatics-course/blob/main/notebooks/10_first_qsar_model.ipynb) |
| 11 | Honest validation | random vs scaffold vs cluster splits, data leakage | [![Open](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hentablihamza/practical-cheminformatics-course/blob/main/notebooks/11_honest_validation_splits.ipynb) |
| 12 | Capstone: end-to-end EGFR screen | curate, split on scaffolds, screen, measure enrichment, rank a shortlist | [![Open](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hentablihamza/practical-cheminformatics-course/blob/main/notebooks/12_capstone_egfr_screen.ipynb) |

Every notebook lists its learning objectives, explains things in Markdown next to the code, and ends with exercises that have collapsible solutions. It is best to go in order, since later notebooks reuse ideas and data from earlier ones.

![Random vs scaffold vs cluster splits](docs/split_comparison.png)

*From Notebook 11: on a 2,500-compound subsample, a random split reports a mean test R² of 0.64, a scaffold split 0.55, and a Butina-cluster split 0.31. The split strategy moves the headline number more than most modelling choices do. Honest validation comes up again and again in the course.*

## How to use it

### Option 1: Google Colab (recommended)

Click any Open in Colab badge above. The first cell of each notebook installs the dependencies and pulls the course data.

### Option 2: run locally

```bash
git clone https://github.com/hentablihamza/practical-cheminformatics-course.git
cd practical-cheminformatics-course

# with conda
conda env create -f environment.yml
conda activate practical-cheminformatics-course

# or with pip
pip install -r requirements.txt

jupyter notebook   # open the notebooks/ folder
```

All notebooks work offline except Notebook 08, which queries the live ChEMBL API and falls back to a cached copy in [`data/chembl_cache/`](data/chembl_cache) when there is no internet.

## Datasets

The datasets are small and public. They are committed under [`data/`](data), and their provenance is described in [`data/README.md`](data/README.md):

- **Curated EGFR inhibitors** from ChEMBL 37 (6,871 compounds), the running example in notebooks 02–12.
- **Delaney ESOL** aqueous solubility (1,128 compounds), used in notebook 01 as a warm-up.
- A small **ChEMBL acetylcholinesterase** extract for the offline cache, used in notebooks 07–08.

ChEMBL data are used under CC BY-SA 3.0; see [`data/README.md`](data/README.md) for the citations.

## Related repositories

Three smaller repos grew out of material in this course:

- [chem-curate](https://github.com/hentablihamza/chem-curate): reproducible bioactivity and structure curation (the ideas behind Notebook 07).
- [chembl-easy](https://github.com/hentablihamza/chembl-easy): command-line download of cleaned, ML-ready ChEMBL data (the ideas behind Notebook 08).
- [qsar-split-bench](https://github.com/hentablihamza/qsar-split-bench): benchmarks random, scaffold, cluster, and time splits (the ideas behind Notebook 11).

## Author

Hamza Hentabli, Ph.D., works on AI/ML for drug discovery and cheminformatics. He is a former university teacher who has mentored Ph.D. and master's students, and this course comes out of that teaching.

- GitHub: [@hentablihamza](https://github.com/hentablihamza)
- Google Scholar: [publications](https://scholar.google.com/citations?user=-7dUlnMAAAAJ)
- ORCID: [0000-0002-9530-2815](https://orcid.org/0000-0002-9530-2815)
- LinkedIn: [hentabli-hamza](https://www.linkedin.com/in/hentabli-hamza/)

If you use these materials in your work or teaching, please cite them (see [`CITATION.cff`](CITATION.cff)). Issues and suggestions are welcome.
