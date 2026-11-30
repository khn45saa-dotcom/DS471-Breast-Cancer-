# DS-471 Machine Learning Project — Breast Cancer Classification

Binary classification (0 = malignant, 1 = benign) on the UCI Breast Cancer Wisconsin (Diagnostic) dataset (569 samples, 30 features).
Models: **SVM**, **Random Forest**, **Neural Network (Keras)**. Split: stratified 70/15/15 (398/85/86).

## Contents
| Path | Description |
|---|---|
| `DS471_Breast_Cancer_Final.ipynb` | Complete notebook: Part A (Stages 1–2), Part B (Stages 3–4), Part C (Stage 5 evaluation) |
| `*_original.csv`, `*_scaled.csv`, `standard_scaler.pkl` | Prepared train / validation / test data and the scaler (fitted on train only) |
| `models/` | `svm_model.pkl`, `random_forest_model.pkl`, `nn_best_model.keras` |
| `results/` | Validation and test results, CV results, `test_results.csv`, bootstrap CIs, error analysis |
| `figures/` | All figures, incl. `nn_training_validation_curves.png` and `test_*.png` |
| `report/` | Final project report (`.docx`, `.pdf`) |

## Test-set results (n = 86)
| Model | Accuracy | Recall (M) | F1 (M) | ROC-AUC |
|---|---|---|---|---|
| SVM | 0.942 | 0.844 | 0.915 | 0.991 |
| Random Forest | 0.884 | 0.844 | 0.844 | 0.980 |
| **Neural Network** | **0.953** | **0.938** | **0.938** | **0.992** |

## Run
`pip install -r requirements.txt`, then run the notebook top to bottom (Part C can run alone).
The test set is used only in Part C.
