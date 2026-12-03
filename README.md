# Breast Cancer Gene Expression Analysis with pandas (TCGA-BRCA)

A hands-on project for learning **pandas** on real bioinformatics data: RNA-seq gene expression from breast cancer patients (TCGA-BRCA) combined with clinical metadata.

## Goals

- Practice core pandas skills: loading, cleaning, merging, grouping, reshaping
- Compare gene expression between tumor and normal tissue and between PAM50 subtypes
- Build standard bioinformatics plots (boxplot, volcano plot, heatmap, PCA)
- (Bonus) Link gene expression to patient survival

## Data

Source: [UCSC Xena](https://xenabrowser.net/datapages/), TCGA Breast Cancer (BRCA) cohort.

- Gene expression matrix (RNA-seq, genes x samples)
- Clinical / phenotype table (samples x clinical features)

Raw data is **not** stored in this repository (see `.gitignore`). Download instructions are in the first notebook.

## Project structure

```
.
├── data/
│   ├── raw/          # downloaded data (git-ignored)
│   └── processed/    # cleaned tables
├── notebooks/
│   └── 01_explore.ipynb
├── results/
│   └── figures/
├── requirements.txt
└── README.md
```

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

## Roadmap

- [ ] 1. Load and explore the data
- [ ] 2. Clean the data (missing values, low-expressed genes)
- [ ] 3. Merge expression with clinical metadata
- [ ] 4. Group and aggregate (expression of key genes by subtype)
- [ ] 5. Simplified differential expression (tumor vs normal)
- [ ] 6. Visualization (boxplot, volcano, heatmap, PCA)
- [ ] 7. Bonus: survival analysis (Kaplan-Meier)

## Results

_To be added as the analysis progresses._

## Tools

Python, pandas, NumPy, SciPy, statsmodels, matplotlib, seaborn, scikit-learn, lifelines
