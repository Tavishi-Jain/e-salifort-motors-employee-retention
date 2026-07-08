# Salifort Motors Employee Retention — Capstone Project

Predicting employee attrition for Salifort Motors' HR department using a
tuned Decision Tree and Random Forest, with a full EDA-to-executive-summary
pipeline. Final capstone for the Google Advanced Data Analytics Professional
Certificate.

## Problem

Salifort Motors' HR department collected employee data but didn't know what
to do with it. This project answers their question: **what's likely to make
an employee leave the company?** — and builds a model to predict it.

## Dataset

[HR Analytics dataset](https://www.kaggle.com/datasets/mfaisalqureshi/hr-analytics-and-job-prediction) (Kaggle) — 14,999 employee records, 10 features:
`satisfaction_level`, `last_evaluation`, `number_project`, `average_monthly_hours`,
`tenure`, `work_accident`, `left` (target), `promotion_last_5years`, `department`, `salary`.

## Approach

1. **Clean** — standardized column names, dropped 3,008 true duplicate rows, checked outliers (IQR on tenure)
2. **EDA** — univariate/bivariate visualizations, correlation heatmap
3. **Model** — Decision Tree and Random Forest, both tuned via 5-fold `GridSearchCV`
4. **Evaluate** — accuracy, precision, recall, F1, ROC-AUC, confusion matrices
5. **Communicate** — 1-page executive summary for non-technical stakeholders

## Results

| Metric | Decision Tree | Random Forest |
|---|---|---|
| Accuracy | 98.3% | 98.6% |
| Precision | 97.1% | 99.1% |
| Recall | 92.8% | 92.4% |
| F1 | 94.9% | 95.6% |
| ROC-AUC | 0.976 | 0.978 |

**Random Forest** is the champion model. Top predictors of attrition:
`satisfaction_level`, `number_project`, `tenure`, `average_monthly_hours`,
`last_evaluation` — department and salary contribute comparatively little.

## Key insight

Attrition clusters in two distinct groups: overworked employees on 5-7
concurrent projects, and under-assigned employees on just 2. Every employee
with 7 projects in this sample left. Satisfaction also drops sharply at the
4-year tenure mark.

## Recommendations

- Cap the number of concurrent projects per employee
- Investigate the 4-year tenure dissatisfaction drop
- Fairly compensate or reduce overtime hours
- Run stay interviews for employees flagged as high-risk, as a diagnostic tool, not a punitive one

## Repo contents

| File | Description |
|---|---|
| `Salifort_Motors_HR_Attrition_Capstone.ipynb` | Full analysis notebook (EDA → modeling → evaluation) |
| `Salifort_Motors_Executive_Summary.pptx` | 1-page stakeholder summary |
| `PACE_Strategy_Document_Salifort_Motors.docx` | PACE-framework project reflection |
| `HR_capstone_dataset.csv` | Source dataset |

## Stack

Python · pandas · scikit-learn · matplotlib · seaborn

## Ethical note

This model surfaces systemic drivers of attrition to inform HR policy. It is
not intended to flag or act on individual employees.
