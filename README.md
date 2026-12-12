# Predicting Victory from Early-Game Performance: A Random Forest Analysis of T1's 2024–2025 Matches

A Random Forest classifier that predicts the likelihood of professional League of Legends team **T1** winning a game from its statistics at the **14-minute mark**, using 345 tournament games from the 2024 and 2025 seasons. Two hyperparameter optimization strategies, **RandomizedSearchCV** and **Optuna**, are applied and compared.

Submitted in partial fulfilment of the requirements for CSE02 (CS Elective 2 - Machine Learning), First Semester, A.Y. 2025–2026, San Beda University.

**Authors:** Mikko Erron C. Briones, Althea Louise B. Ocomen, Donn Ronniel G. Salapong (ACS3) · **Professor:** Jerome Alves

📄 **Full report:** [`report/Predicting_Victory_from_Early-Game_Performance_T1_RF_Analysis.pdf`](report/Predicting_Victory_from_Early-Game_Performance_T1_RF_Analysis.pdf)

## Results

Test set of 52 games (70% train / 15% validation / 15% test, stratified, `random_state=42`).

| Tuning method | Accuracy | Precision | Recall |
|---|---|---|---|
| RandomizedSearchCV | 78.85% | 82.35% | 84.85% |
| Optuna | 80.77% | 81.08% | 90.91% |

- Optuna is slightly better in accuracy and recall; RandomizedSearchCV is slightly better in precision.
- `golddiff14` and `killdiff14` are the two most influential features in both models.
- T1's win rate in the dataset is 63.48%.

| Search method | Best hyperparameters (100 iterations or trials, 5-fold CV) |
|---|---|
| RandomizedSearchCV | `n_estimators=211`, `max_depth=6`, `min_samples_split=9`, `min_samples_leaf=4`, `max_features='sqrt'` |
| Optuna | `n_estimators=258`, `max_depth=14`, `min_samples_split=2`, `min_samples_leaf=5`, `max_features='sqrt'` (best CV accuracy 74.25%) |

| | Confusion matrix | Feature importance |
|---|---|---|
| **RandomizedSearchCV** | ![RandomizedSearchCV confusion matrix](images/randomsearchcv_confusion_matrix.png) | ![RandomizedSearchCV feature importance](images/randomsearchcv_feature_importance.png) |
| **Optuna** | ![Optuna confusion matrix](images/optuna_confusion_matrix.png) | ![Optuna feature importance](images/optuna_feature_importance.png) |

![Sample decision tree](images/sample_tree.png)

## Repository structure

```
rf-analysis-lol-t1-24-25/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── finalt1_model_dataset.csv                  # 345 games x 42 columns (39 features)
├── notebooks/
│   ├── final_t1winprobab_rf_withrandomsearchcv.ipynb   # baseline + RandomizedSearchCV
│   └── final_t1winprobab_rf_withoptuna.ipynb           # baseline + Optuna
├── images/                                        # figures from the notebooks and the report
└── report/
    └── Predicting_Victory_from_Early-Game_Performance_T1_RF_Analysis.pdf
```

## Data

Early-game statistics at 14:00 were encoded manually from VODs and match histories on [lol.fandom.com](https://lol.fandom.com). Each row is one T1 game, ordered by date, with the binary target `win` (1 = win, 0 = loss). Column descriptions are in Table 1 of the report.

## How to run

The notebooks were written for **Google Colab** and read `finalt1_model_dataset.csv` from the working directory.

1. Open a notebook in Colab and run all cells.
2. When the upload cell appears, select `data/finalt1_model_dataset.csv`.

To run locally, install the packages in `requirements.txt`, copy `data/finalt1_model_dataset.csv` into the same folder as the notebook, and skip the cell that imports `google.colab`.

Each notebook trains an untuned baseline forest, tunes the model (RandomizedSearchCV or Optuna), and then reports test accuracy, precision and recall, a confusion matrix, feature importances and sample decision trees. The metrics printed in the saved notebook outputs are the ones reported in the paper. Exact numbers can differ on a rerun because of library versions, and the Optuna study and the untuned baseline are not seeded.

## Limitations

- Small sample (345 games, 52 in the test set), one team, and a single time cut-off (14:00).
- The split is random and stratified, so games from the same period and series can appear in both the training and test sets. A time-based hold-out would be a stricter test.
- No draft, roster or patch information is included.
- Predictions are probabilistic and cannot capture mid- or late-game comebacks.
