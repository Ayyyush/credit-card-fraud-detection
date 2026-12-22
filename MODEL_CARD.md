# Model Card — Credit Card Fraud Detection

**Date:** 2026-12-21  ·  **Model:** XGBoost (probability-calibrated)

## Intended use
Flag potentially fraudulent card transactions for review/decline in a payments pipeline.
Decision support, not a sole automated authority over a customer's funds.

## Data
- Source: ULB Credit Card Fraud dataset (anonymized PCA features V1–V28, plus Time, Amount).
- 283,726 transactions after cleaning; 473 fraud (0.167%) — highly imbalanced.

## Performance
- Model selection: stratified 3-fold cross-validated PR-AUC.
- Test PR-AUC 0.858 (ROC-AUC 0.981)  |  **Out-of-time PR-AUC 0.807** (realistic).
- Operating point (cost-optimal threshold 0.43): precision 0.974, recall 0.789 —
  75 fraud caught, 20 missed, 2 false declines on the test set.
- Calibration verified (Brier 0.0005); decisions use calibrated probabilities.
- Decision policy: threshold minimizes expected dollar cost (FP_COST=$5); on this data
  the cost-optimal threshold is near the default, confirming 0.5 is already close to optimal.

## Explainability
Per-transaction SHAP reason codes are produced for every flagged transaction (§7).

## Limitations & ethical considerations
- Features are anonymized PCA components, so reason codes are not yet human-readable; in
  production they would map to raw signals (device, geo, velocity, merchant).
- No demographic attributes are present, so fairness across protected groups could not be
  audited here; it would be required before deployment.
- Fraud patterns drift (see §8); scheduled monitoring and periodic retraining are required.
- Thresholds encode a business cost policy (FP_COST) and should be owned by risk stakeholders.
