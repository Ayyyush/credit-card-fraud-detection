# Credit Card Fraud Detection

End-to-end fraud detection treated as a **decision system**, not just a classifier:
cross-validated model selection, probability calibration, **cost-based thresholding**,
SHAP reason codes, out-of-time validation, and drift monitoring.

## Headline results (XGBoost, full ULB dataset)
| Metric | Value |
|---|---|
| Out-of-time PR-AUC (realistic) | 0.807 |
| Test PR-AUC / ROC-AUC (random split) | 0.858 / 0.981 |
| Precision / Recall @ chosen threshold | 0.974 / 0.789 |
| Fraud caught / missed (test) | 75 / 20 |
| False declines (test) | 2 |

## Methods
- **Imbalance** handled with cost-sensitive learning (class weights / scale_pos_weight).
- **Model selection** by stratified cross-validated PR-AUC (not accuracy/ROC-AUC).
- **Calibration** (Platt) so cost decisions use trustworthy probabilities.
- **Decisioning** by minimizing expected dollar loss; threshold is a tunable risk lever.
- **Explainability** via SHAP global + per-transaction reason codes.
- **Robustness** via out-of-time validation and a PSI drift monitor.

## Run
1. Download `creditcard.csv` from Kaggle (ULB dataset) into this folder.
2. `pip install -r requirements.txt`
3. Open and run `Credit_Card_Fraud_Detection.ipynb` top to bottom.

## Tech
Python, scikit-learn, XGBoost, LightGBM, SHAP, pandas, matplotlib.

*Keywords: data science, machine learning, fraud detection, imbalanced classification,
model calibration, SHAP, explainable AI, cost-sensitive learning, model monitoring, Python.*
