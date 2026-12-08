# RiskLens: Banking Fraud Analytics Using Machine Learning and Power BI

Senior Seminar II (CSCI 412-01) project by Prashant Tiwari, Fall 2026. Instructor: Dr. Ning Zhang.

RiskLens compares Logistic Regression, Random Forest, and XGBoost for finding fraudulent
payments in the BankSim synthetic dataset. It also presents the results in a six-page
Power BI dashboard. Every modeling choice was made on validation data and frozen in this
repository before the test data was scored.

> BankSim is simulated. These results describe the simulator, not how the models would
> perform in a real bank.

## Status (final)
- [x] Data preparation, chronological split, exploration
- [x] SQLite database with verified SQL queries (Python and SQL totals match, 29 of 29)
- [x] Logistic Regression baseline with threshold analysis
- [x] Random Forest and XGBoost comparison on validation data
- [x] Frozen, one-time test of the base models (amount and category)
- [x] Extended models (more fields), frozen with a written analysis plan, then tested
- [x] Statistical tests (day-block bootstrap, McNemar with Holm correction)
- [x] Error analysis by amount and category, and a fairness check by gender
- [x] Power BI dashboard (six pages)
- [x] Final report and presentation
- [ ] Dashboard user test (moved to future work)

## Data and evaluation design
- **Dataset:** BankSim synthetic payments (`bs140513_032310.csv`). It has 594,643 payments,
  of which 7,200 (1.21%) are fraud. The raw file is not stored here. Save it as
  `data_raw/bs140513_032310.csv`.
- **Chronological split by day (step):**
  - train: days 0–107
  - validation: days 108–143
  - test: days 144–179 (133,231 payments, 1,440 fraud)
- **Base fields:** amount and category.
- **Extended fields:** amount, category, merchant, age group, and gender. The two ZIP-code
  columns hold a single value, so they are excluded.
- **Fitting and choices:**
  - Preprocessing and models are fitted on training data only.
  - Model settings and thresholds are chosen on validation data. The threshold is the one
    with the highest F1 on validation data.
- **Freezing:** before each use of the test data, the settings, thresholds, and SHA-256
  fingerprints of the model files were committed.
  - Base models: commit `ea799f0`.
  - Extended models: commit `4da4ea8`. This was the second use of the test data, with the
    analysis plan written into the freeze.

## Test results (36 test days)
| Model | Fields | Precision | Recall | F1 | Fraud caught | False alarms | Fraud money caught |
|---|---|---|---|---|---|---|---|
| Category-only rule | 1 | 0.551 | 0.501 | 0.525 | 722 | 589 | 69.0% |
| Logistic Regression | base | 0.834 | 0.611 | 0.705 | 880 | 175 | 90.0% |
| Logistic Regression | extended | 0.847 | 0.798 | 0.822 | 1,149 | 207 | 96.4% |
| Random Forest | base | 0.903 | 0.607 | 0.726 | 874 | 94 | 89.8% |
| Random Forest | extended | 0.844 | 0.796 | 0.819 | 1,146 | 212 | 96.0% |
| XGBoost | base | 0.872 | 0.635 | 0.735 | 915 | 134 | 91.7% |
| XGBoost | extended | 0.919 | 0.730 | 0.813 | 1,051 | 93 | 94.4% |

**Is the gain real?** Extended minus base F1, with 95% day-block bootstrap ranges:

| Model | F1 change | 95% range |
|---|---|---|
| Logistic Regression | +0.116 | +0.099 to +0.134 |
| Random Forest | +0.093 | +0.076 to +0.112 |
| XGBoost | +0.078 | +0.064 to +0.092 |

- All three gains are above zero, and the extra fraud caught is significant (McNemar, Holm-corrected, p < 0.001).
- Merchant gives almost all of the gain.
- With the same five fields, the three models are not clearly different from each other.

## Main findings
- **Small fraud:** even the extended models miss 75–81% of fraud under 100.
- **Gender gap:** the extended Logistic Regression and Random Forest flag women's
  legitimate payments 2.0 and 1.75 times as often as men's. On validation data, most
  of this gap comes from the gender field itself.
- **Recommended field set:** amount, category, and merchant, with no gender or age. On
  validation data it scored F1 0.813–0.827 with a much smaller gap. It has not been
  tested on the test data, because that would be a third use.

## How to reproduce
1. Use Python 3.11 and run `pip install -r requirements.txt`.
2. Put the BankSim CSV in `data_raw/`.
3. Run the notebooks in `notebooks/` in order:
   1. `RiskLens_01_Data_Preparation.ipynb`: cleaning, split, exploration, SQLite database
   2. `RiskLens_02_Modeling_Optimized.ipynb`: Logistic Regression and threshold choice
   3. `RiskLens_03_Model_Comparison.ipynb`: Random Forest and XGBoost on validation data
   4. `RiskLens_04_Freeze_and_Test.ipynb`: freeze and one-time test of the base models
   5. `RiskLens_05_Dashboard_Data.ipynb`: dashboard tables and Python/SQL check
   6. `RiskLens_06_Extended_Models.ipynb`: extended models, freeze, and second test
   7. `RiskLens_07_Statistics.ipynb`: bootstrap, McNemar, error and fairness analysis
   8. `RiskLens_08_Final_Dashboard_Data.ipynb`: tables for the final dashboard pages
4. Open `powerbi/RiskLens_Final.pbix` in Power BI Desktop. If the file paths differ on
   your computer, point the data sources to `outputs/R4/dashboard_data/` and
   `outputs/Final/dashboard_data/`.

The folders `data_raw/`, `data_processed/`, `database/`, and `models/`, and the large
prediction files, are generated by the notebooks and are not stored in this repository.

Tested with Python 3.11.18, pandas 2.3.3, numpy 2.3.3, scikit-learn 1.7.2,
xgboost 3.2.0, and scipy 1.17.1.

## Repository layout
- `notebooks/`: the eight notebooks
- `outputs/`: exploration charts and summaries
  - `outputs/R2/`: SQL results and the Logistic Regression baseline
  - `outputs/Midterm/`: comparison of the three models on validation data
  - `outputs/R3/`: freeze file and test results for the base models
  - `outputs/R4/`: steadiness, amount, and Python/SQL checks, plus `dashboard_data/` (11 tables)
  - `outputs/Final/`: extended models, freeze, statistics, fairness check, plus
    `dashboard_data/` (7 tables)
- `powerbi/`: the dashboard. `RiskLens_Final.pbix` is the final version, with six pages:
  Fraud Overview, Model Comparison, Prediction Review, Feature Importance,
  Final Results, and Final Checks.

## Limitations
- BankSim is simulated.
- The test data was used twice, and the recommended three-field model is untested.
- McNemar's test treats payments as independent, and 36 test days is a small sample
  for the bootstrap.
- The dashboard has not been tested with real users.
