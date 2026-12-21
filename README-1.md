# Predicting COVID-19 Mortality

**Can demographic characteristics and pre-existing medical conditions predict mortality among patients with COVID-19?**

A supervised binary-classification project on a Mexican COVID-19 surveillance dataset (~1 million patient records).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yuvalbc/COVID19_Mortality_Prediction/blob/main/COVID19_Mortality_Prediction.ipynb)

## Key results (held-out test set, 117,039 patients)

| Metric | Value |
|---|---|
| ROC-AUC | 0.866 |
| Recall (deaths) | 0.824 |
| Precision (deaths) | 0.349 |
| F1 (deaths) | 0.490 |
| Accuracy | 0.770 |

The final model identifies about 82% of recorded deaths, at the cost of many false positives. This is a deliberate trade-off for an imbalanced outcome (13.4% mortality).

## Data

- **Source:** [COVID-19 Dataset on Kaggle](https://www.kaggle.com/datasets/meirnizri/covid19-dataset). The notebook downloads it with `kagglehub`; the data is not stored in this repository.
- **Cohort:** 1,048,575 records → 390,128 confirmed COVID-19 patients (classifications 1 and 3). Classification 2 (committee-confirmed after death) was excluded to avoid outcome-dependent selection bias.
- **Target:** `MORTALITY`, derived from `DATE_DIED` (`9999-99-99` = no recorded death). 52,385 recorded deaths (13.43%).
- **Predictors (15):** age, sex, pregnancy, 10 comorbidities (diabetes, COPD, asthma, immunosuppression, hypertension, other disease, cardiovascular, obesity, chronic renal disease, tobacco), USMER (surveillance unit) and medical institution type.

## Approach

1. **Missing data, handled variable by variable**
   - Codes 97/98/99 recoded as missing.
   - `ICU` and `INTUBED` dropped: ~72% missing (structural, outpatients) and they occur after presentation.
   - `PNEUMONIA` dropped: uncertain timing, risk of data leakage.
   - `PREGNANT`: mode imputation for females, "not applicable" for males.
   - Comorbidities (<1% missing): KNN imputation plus a `COMORBIDITY_MISSING` indicator.
2. **Exploratory analysis:** distributions, age outliers (IQR, z-score, percentiles), correlations.
3. **Validation design:** stratified 70/30 train/test split and stratified 5-fold cross-validation. All preprocessing is fitted on the training fold only.
4. **Models:** Decision Tree, Logistic Regression and Random Forest, followed by Random Forest tuning, a sensitivity analysis of the missingness indicator, and permutation feature importance.

### Cross-validation results (mean validation scores, 5 folds)

| Model | ROC-AUC | Recall | Precision | F1 |
|---|---|---|---|---|
| Decision Tree | 0.850 | 0.821 | 0.325 | 0.466 |
| Logistic Regression | 0.863 | 0.793 | 0.361 | 0.496 |
| Random Forest | 0.865 | 0.808 | 0.354 | 0.492 |
| **Random Forest, tuned** (200 trees, max depth 15, min samples leaf 10) | **0.868** | **0.819** | **0.352** | **0.493** |

## Main findings

- **Age** is by far the strongest predictor (permutation importance: ROC-AUC drop of 0.166), followed by USMER, diabetes and medical institution type.
- Mean age was 61.5 among patients with a recorded death versus 42.6 among those without.

## Limitations

- `0` means *no recorded death*, not confirmed survival over a defined follow-up period.
- The model is predictive, not causal.
- Data from a single country and dataset; external validation would be required before any clinical use.

## Repository contents

| File | Description |
|---|---|
| `COVID19_Mortality_Prediction.ipynb` | Full analysis: cleaning, EDA, modeling, evaluation |
| `COVID19_Mortality_Prediction_English.pptx` | Project presentation |
| `requirements.txt` | Python dependencies |

## How to run

Open the notebook in Google Colab (badge above) or in Jupyter, install the dependencies with `pip install -r requirements.txt`, and run all cells. The dataset is downloaded inside the notebook with `kagglehub`.
