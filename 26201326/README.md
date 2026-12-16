# Machine Learning Laboratory Examination 2026 — Roll Number: 26201326

M.Tech Artificial Intelligence (2026 Batch) | Centre for Artificial Intelligence, NIT Jalandhar.

## Repository Structure
- `easy.ipynb` — Q1 (DS04: Housing Prices): OLS regression on `area` and `parking`, residual diagnostics vs. `area`, and high-error case analysis.
- `moderate.ipynb` — Q2 (DS09: Red Wine Quality): Standardization, engineered `alcohol × density`, 2-component PCA, K-Means comparison (`k=2..5`), and cluster profiling in original units.
- `hard.ipynb` — Q3 (DS01: Medical Cost Personal): Scaled KNN (3-fold CV tuned `k`) vs. OLS on all predictors + `age × BMI`, with holdout error reported by smoker subgroup.
- `requirements.txt` — Python package dependencies.
- `README.md` — Setup, dataset retrieval, execution, and result summary.

## Dataset Sources & Retrieval Instructions
Datasets are excluded from version control. Download the CSV files from Kaggle and place them in `26201326/data/`:
1. **DS04 — Housing Prices (`Housing.csv`):** https://www.kaggle.com/datasets/yasserh/housing-prices-dataset
2. **DS09 — Red Wine Quality (`winequality-red.csv`):** https://www.kaggle.com/datasets/uciml/red-wine-quality-cortez-et-al-2009
3. **DS01 — Medical Cost Personal (`insurance.csv`, saved as `insurance_medical_cost_personal.csv`):** https://www.kaggle.com/datasets/mirichoi0218/insurance

## Setup & Run Instructions
```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
jupyter notebook