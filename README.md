# Heart Disease Prediction

> Comparing machine-learning models to screen for heart disease, with a focus on **catching patients who have it**.

![Python](https://img.shields.io/badge/Python-3.x-blue) ![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange) ![Google Colab](https://img.shields.io/badge/Google-Colab-F9AB00) ![Supervised Learning](https://img.shields.io/badge/ML-supervised_learning-blueviolet) ![Status](https://img.shields.io/badge/status-complete-brightgreen)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Sabah5552/Heart_Disease_Prediction/blob/main/Heart_Disease_Prediction.ipynb)

## Overview

Heart disease is one of the leading causes of death worldwide, and early screening helps doctors decide who needs further tests. This **supervised learning** project trains and compares three classifiers on labelled clinical data to predict whether a patient has heart disease.

In screening, the costly mistake is **missing a patient who is sick** (a false negative). So besides accuracy, the models were compared on **recall**, precision, F1-score and ROC-AUC.

## Key Results

| Model | Accuracy | Recall (disease) | Precision (disease) | F1 (disease) | ROC-AUC |
|---|---|---|---|---|---|
| **Logistic Regression** | **87%** | **93%** | 81% | 0.87 | **0.96** |
| Random Forest | 87% | 89% | 83% | 0.86 | 0.93 |
| Decision Tree | 74% | 86% | 67% | 0.75 | 0.75 |

**Logistic Regression performed best overall.** On the 61-patient test set it correctly identified **26 of the 28 patients with heart disease**, missing only 2:

| | Predicted: No disease | Predicted: Disease |
|---|---|---|
| **Actual: No disease** | 27 | 6 |
| **Actual: Disease** | 2 | **26** |

For a screening tool, this is the right trade-off: a few extra false alarms (6) in exchange for missing very few sick patients (2).

<p align="center">
  <img src="images/roc_curve.png" alt="ROC curves for Logistic Regression, Random Forest and Decision Tree" width="560">
</p>

The simplest model beat the more complex ones here, a useful reminder that on small, clean clinical datasets, an interpretable linear model can be the strongest choice.

### Most important features (Random Forest)

The strongest predictors were **`ca`** (number of major vessels coloured by fluoroscopy), **`thalach`** (maximum heart rate achieved), **`thal`** (thalassemia test result), **`oldpeak`** (exercise-induced ST depression) and **`chol`** (serum cholesterol). These are all clinically recognised indicators of heart disease.

All other charts (confusion matrices, feature importance and class distribution) are in the notebook.

## Data

**Source:** [UCI Machine Learning Repository: Heart Disease dataset](https://archive.ics.uci.edu/dataset/45/heart+disease), Cleveland Clinic subset (`processed.cleveland.data`).

| | |
|---|---|
| Patients | 303 |
| Features | 13 clinical attributes (age, sex, chest pain type, resting blood pressure, cholesterol, max heart rate, ECG results and others) |
| Target | Presence of heart disease |

The notebook loads the data directly from UCI, so no download is needed.

## Methodology

1. **Exploration:** checked data types, missing values and class balance.
2. **Missing values:** `ca` and `thal` contained `?` entries (4 and 2 rows), which were filled with each column's most common value.
3. **Reframing the target:** the original target has five levels (0 = no disease, 1–4 = increasing severity). A first Logistic Regression on all five classes reached only **59% accuracy**, because the severity classes are small (as few as 3 test patients) and hard to separate. The task was therefore reframed as **binary: disease present (1–4) vs. absent (0)**, which matches the real screening question and raised accuracy to 87%.
4. **Encoding:** one-hot encoding for the categorical features `cp`, `restecg`, `slope` and `thal`.
5. **Train/test split:** 80/20 stratified split (242 training, 61 test patients).
6. **Scaling:** `StandardScaler` on the numerical features (`age`, `trestbps`, `chol`, `thalach`, `oldpeak`), fitted on the training set only.
7. **Models:** Logistic Regression, Decision Tree and Random Forest (100 trees).
8. **Evaluation:** accuracy, precision, recall, F1-score, confusion matrices and ROC-AUC.

## Limitations

- **Small dataset:** 303 patients and a 61-patient test set, so results can shift with a different split. Cross-validation would give more stable estimates.
- **Single hospital:** all patients come from one clinic, so performance on other populations is untested.
- **Default thresholds and hyperparameters:** the models used a 0.5 decision threshold and default settings.

## Future Work

- **Cross-hospital validation:** the UCI dataset also includes patients from Hungary, Switzerland and Long Beach (VA). Training on Cleveland and testing on these would show whether the model generalises to new hospitals.
- **Threshold tuning** to push recall even higher for screening.
- **Explainability with SHAP**, to show why the model flags each patient.
- **Cross-validation and hyperparameter tuning.**

## Repository Contents

| File | Description |
|---|---|
| `Heart_Disease_Prediction.ipynb` | Complete analysis with all outputs and charts |
| `requirements.txt` | Python libraries needed to run the notebook |
| `images/` | Figures used in this README |
| `README.md` | Project documentation |

## How to Run

Click the **Open in Colab** badge above and choose **Runtime → Run all**, or run it locally:

```bash
git clone https://github.com/Sabah5552/Heart_Disease_Prediction.git
cd Heart_Disease_Prediction
pip install -r requirements.txt
jupyter notebook Heart_Disease_Prediction.ipynb
```

## Tech Stack

Python · pandas · NumPy · scikit-learn (Logistic Regression, Decision Tree, Random Forest) · Matplotlib · Google Colab

## Acknowledgements

Dataset: Janosi, A., Steinbrunn, W., Pfisterer, M. and Detrano, R. (1989). *Heart Disease*. UCI Machine Learning Repository.

## Author

**Sabah Azrin Karim**
[LinkedIn](https://www.linkedin.com/in/sabah-azrin-karim-387bb4215) · [GitHub](https://github.com/Sabah5552)
