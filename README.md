# Tumor Type Classification from RNA-Seq Gene Expression

A beginner-friendly machine learning project: predicting the tumor type of a patient sample from its gene expression profile.

## Motivation

I am a pharmacy student learning how AI is used in drug discovery and biomedical research. Classifying tumors from gene expression is a classic first step: it shows how high-dimensional omics data (thousands of genes, only hundreds of samples) can be handled with standard machine learning, and how to evaluate models honestly with cross-validation. This repository is my learning log, written so another beginner can reproduce every step.

## Data

- **Dataset:** *gene expression cancer RNA-Seq*, UCI Machine Learning Repository (id 401) — <https://archive.ics.uci.edu/dataset/401/gene+expression+cancer+rna+seq>
- **Source:** a random extraction of TCGA Pan-Cancer (PANCAN) RNA-Seq (Illumina HiSeq) data.
- **Size:** 801 samples x 20,531 genes; 5 tumor types: BRCA (breast, 300), KIRC (kidney, 146), LUAD (lung, 141), PRAD (prostate, 136), COAD (colon, 78).
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **Citation:** Fiorini, S. (2016). gene expression cancer RNA-Seq [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5R88H
- Gene names are anonymized (`gene_0` … `gene_20530`).

Note: `ucimlrepo.fetch_ucirepo(id=401)` does not work for this dataset ("not available for import"), so the notebook downloads the official zip from UCI and reads `data.csv` / `labels.csv`. Raw data is not committed to the repo.

## Methods

1. **Exploration:** class distribution.
2. **Preprocessing:** drop zero-variance genes (20,531 → 20,264), then `StandardScaler`.
3. **Visualization:** PCA to 2 dimensions.
4. **Models:** Logistic Regression (multinomial, L2) and Random Forest (300 trees).
5. **Evaluation:** stratified 5-fold cross-validation (seed 42). Variance filtering and scaling sit *inside* a scikit-learn `Pipeline`, so each fold is preprocessed using its training part only (no data leakage). Metrics: accuracy and macro F1 (mean ± std over folds); confusion matrix from out-of-fold predictions (`cross_val_predict`).
6. **Interpretation:** top 20 genes by mean |coefficient| across classes (LR) and by impurity-based importance (RF).

## Results

| Model | Accuracy (mean ± std) | Macro F1 (mean ± std) |
|---|---|---|
| Logistic Regression | 0.9938 ± 0.0056 | 0.9938 ± 0.0060 |
| Random Forest | 0.9963 ± 0.0050 | 0.9969 ± 0.0042 |

**Class distribution**

![Class distribution](figures/class_distribution.png)

**PCA (PC1 10.5%, PC2 8.8% of variance)** — the tumor types already form clear clusters in two dimensions.

![PCA](figures/pca_2d.png)

**Confusion matrix (Logistic Regression, out-of-fold)** — 5 of 801 samples misclassified.

![Confusion matrix](figures/confusion_matrix.png)

**Top 20 genes** — LR top genes include gene_7964, gene_7896, gene_17801; RF top genes include gene_15895, gene_17801, gene_220. Only 3 genes overlap between the two top-20 lists, which is typical: many genes carry redundant signal, and different models pick different representatives.

![Top 20 genes](figures/top20_genes.png)

**Conclusion:** Gene expression alone separates these five tumor types almost perfectly, and both a linear and a tree-based model reach ~99.5% cross-validated accuracy. The task is easy because the tumors come from very different tissues, so it is a good learning exercise rather than a hard research problem.

## How to reproduce

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace notebook.ipynb
# or open it interactively: jupyter notebook notebook.ipynb
```

The notebook downloads the data (~70 MB) on first run and writes figures to `figures/`. Full run takes about 1 minute on a laptop CPU. A step-by-step walkthrough (in Chinese) is in [STEPS.md](STEPS.md).

## Limitations

- **Small dataset:** 801 samples vs. 20k features; results may not generalize to other cohorts, platforms or batches.
- **Near-perfect accuracy is expected** for this dataset — tissue-of-origin differences are huge. It does not mean the method would work for harder questions (e.g. subtypes, drug response).
- **Anonymized genes:** gene names are hidden, so no biological interpretation of the top genes is possible.
- Feature importances were computed on a model fit to all data and are descriptive, not causal; coefficients of correlated genes are unstable.
- No external validation set and no hyperparameter tuning.

## License

Code: MIT. Data: CC BY 4.0 (UCI / TCGA).
