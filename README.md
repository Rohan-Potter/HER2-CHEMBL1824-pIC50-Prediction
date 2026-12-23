# HER2 (CHEMBL1824) Bioactivity (`pIC50`) Prediction

End-to-end QSAR regression workflow predicting **HER2 (`CHEMBL1824`)** `pIC50` values from ChEMBL bioactivity data using **RDKit** molecular descriptors, **Morgan fingerprints**, and **scikit-learn** pipelines.

## Dataset & Preprocessing
- **Source:** ChEMBL (`CHEMBL1824`), filtered for binding assays (`Assay Type == 'B'`), nanomolar units (`Standard Units == 'nM'`), and exact relations (`Standard Relation == '='`).
- **Deduplication:** Median `Standard Value` aggregation by `SMILES` → **2,363 unique molecules**.
- **Target Transformation:** $\text{pIC}_{50} = 9 - \log_{10}(\text{IC}_{50}\text{ in nM})$.
- **Feature Engineering:**
  - **Descriptors only:** Top 10 RDKit descriptors selected via Mutual Information (`top10_mi`) on the training split.
  - **Fingerprints only:** 1,024-bit Morgan fingerprints (`radius=2`, `fpSize=1024`).
  - **Combined:** Concatenated descriptors + Morgan fingerprints preprocessed via `make_column_transformer` (median imputation + standard scaling for continuous descriptors; raw pass-through for binary fingerprint bits).

## Model Comparison (Held-Out Test Set)

| Feature Set | Model | R² (↑) | MAE (↓) | RMSE (↓) | MSE (↓) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Top 10 Descriptors (`top10_mi`) | Random Forest (default) | 0.6832 | 0.4998 | 0.6788 | 0.4608 |
| Morgan Fingerprints Only | Random Forest (default) | 0.7378 | 0.4435 | 0.6175 | 0.3813 |
| Morgan Fingerprints Only | SVR (default) | 0.7402 | 0.4471 | 0.6147 | 0.3778 |
| Combined (Desc + FP) | SVR (default) | 0.7422 | 0.4456 | 0.6123 | 0.3749 |
| **Combined (Desc + FP)** | **Random Forest (default)** | **0.7570** | **0.4406** | **0.5945** | **0.3534** |

## Repository Structure
- `HER2_CHEMBL1824_pIC50_Prediction.ipynb` — Full data cleaning, feature selection, 5-fold cross-validation, and test-set evaluation notebook.
- `requirements.txt` — Python dependencies.

## Key Takeaway
Combining the top 10 Mutual Information RDKit descriptors with 1,024-bit Morgan fingerprints improved Random Forest test-set performance by **+0.0738 R²** and **-0.0843 RMSE** compared to descriptors alone, achieving a sub-0.60 `pIC50` RMSE (`0.5945`) with default hyperparameters.

## Tech Stack
`Python` · `pandas` · `NumPy` · `RDKit` · `scikit-learn` · `matplotlib` · `seaborn` · `matplotlib-venn`
