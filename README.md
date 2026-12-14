# Group 43
## DSA Data Science and Machine Learning
### Capstone Project 1
### Climate-Sensitive Mortality Classification and Environmental Surveillance in Uganda

**Programme track:** DSN AI+ Incubator

**Group Leader:** Pam Sani George  
**Group Member:** Ayanwu Samuel Chika

**Project status:** Academic machine learning project — M1–M8 completed; M9 submission packaging, final execution and quality assurance in progress.

---

## 1. Project Overview

This project explores supervised binary classification using mortality records from Uganda. The objective is to build and evaluate machine learning models that predict the supplied `is_climate_sensitive` target label.

The project follows a structured data science workflow, progressing from business understanding and data exploration through preprocessing, feature engineering, model development, validation, evaluation and documentation.

The work is conducted as an academic and exploratory exercise. The predictions must not be interpreted as proof that climate conditions caused an individual death.

## 2. Business Problem and Objectives

The project investigates whether the supplied demographic, geographic and environmental features can help classify records according to the dataset's existing climate-sensitive mortality label.

The objectives are to:

- Understand the business and analytical problem.
- Examine the supplied datasets and their limitations.
- Prepare the data for supervised machine learning.
- Develop and compare multiple classification algorithms.
- Evaluate generalisation using internal validation.
- Examine prediction errors and threshold trade-offs.
- Document reproducibility, limitations and responsible-use considerations.

## 3. Dataset and Target Variable

The supplied training dataset contains 3,146 records and 13 columns. The test dataset contains 1,030 records and 12 columns.

The target variable is:

`is_climate_sensitive`

The target is a binary label:

- `0`: Not labelled climate-sensitive.
- `1`: Labelled climate-sensitive.

These descriptions refer to the supplied dataset label. They do not independently establish the scientific or medical validity of the classification.

### Features considered

The modelling workflow considered:

- Zone
- Gender
- Age
- Average temperature
- Maximum temperature
- Minimum temperature
- Precipitation
- Latitude
- Longitude
- Location

The identifier `ID` was excluded from modelling. `deathdate` was also excluded because its availability and appropriateness at prediction time had not been established.

The project does not assume that the data dictionary alone proves the provenance, measurement units, observation period or spatial and temporal alignment of environmental variables.

## 4. Machine Learning Approach

The project explored multiple classification algorithms, including:

- Logistic Regression
- Decision Tree
- Random Forest
- Extra Trees

Model development included:

- Data preprocessing and categorical encoding.
- Feature engineering.
- Baseline modelling.
- Model comparison.
- Hyperparameter tuning.
- Location-grouped cross-validation.
- Out-of-fold prediction evaluation.
- Error analysis.
- Exploratory classification-threshold analysis.

### Provisional model selection

The tuned Decision Tree was retained as the provisional candidate based on its grouped cross-validation balanced accuracy.

| Model | Grouped CV balanced accuracy |
|---|---:|
| Decision Tree | 0.7288 |
| Random Forest | 0.7269 |
| Logistic Regression | 0.7055 |

The difference between Decision Tree and Random Forest is small. This does not establish that the Decision Tree is universally superior.

### Selected Decision Tree configuration

- Criterion: `entropy`
- Maximum depth: `3`
- Minimum samples per leaf: `5`
- Minimum samples to split: `5`

### M7 grouped out-of-fold evaluation

| Metric | Result |
|---|---:|
| ROC-AUC | 0.7641 |
| Average Precision | 0.8354 |
| Balanced accuracy at threshold 0.50 | 0.7219 |
| Highest explored threshold-table balanced accuracy | 0.7287 |

The highest explored balanced accuracy occurred at threshold 0.65. This was an exploratory result, not an approved operational threshold.

## 5. Project Methodology: PACE

The project uses the PACE framework to organise the data science workflow.

| Stage | Meaning | Project activities |
|---|---|---|
| Plan | Define the problem and intended outcomes | Business understanding, scope and success criteria |
| Analyze | Understand the available data | Data inspection, quality checks and exploratory analysis |
| Construct | Build and test the analytical solution | Preprocessing, feature engineering, modelling and validation |
| Execute | Prepare and communicate the work responsibly | Evaluation, documentation, reproducibility and handover preparation |

Construct means building and testing the solution. Execute means preparing, verifying and communicating the work. It does not automatically mean that a model is approved for operational deployment.

## 6. RACI: Project Responsibility Planning

RACI is used as a planning framework:

- **Responsible:** Performs the assigned work.
- **Accountable:** Owns the outcome.
- **Consulted:** Provides relevant expertise.
- **Informed:** Receives progress updates.

Any supervisor, stakeholder or reviewer roles represented in project planning are placeholders unless formally confirmed. They should not be interpreted as formally appointed project participants.

Official DSN programme instructions and submission requirements take precedence over this illustrative project arrangement.

## 7. Project Structure

The repository is organised around the following project areas:

```text
DSA_Capstone_Project_2/
│
├── data/
│   ├── raw/
│   ├── interim/
│   └── processed/
│
├── docs/
│   └── final/
│
├── models/
│   └── preprocessing/
│
├── notebooks/
│   ├── mentorship/
│   ├── submission/
│   └── final/
│
├── reports/
│   └── M8_Final_Evaluation/
│
├── src/
├── tests/
├── .gitignore
├── README.md
└── requirements.txt
```

This is a structural guide. The presence of a directory in this illustration does not by itself confirm that it contains a completed deliverable.

The mentorship notebooks for M1–M8 are retained separately from the planned submission and final notebooks. Files ending in `_Executed` represent executed copies of their corresponding mentorship notebooks.

## 8. Technology Stack

The project uses:

- Python 3.12
- Anaconda / Conda
- Jupyter Notebook and JupyterLab
- Visual Studio Code
- NumPy
- Pandas
- SciPy
- Scikit-learn
- Matplotlib
- Seaborn
- Joblib
- Git and GitHub

The dedicated Python environment is:

`dsn-ml-capstone-2`

The verified environment requirements are documented in `requirements.txt`.

## 9. Reproducibility and Evaluation Documentation

The M8 evaluation outputs are stored under:

`reports/M8_Final_Evaluation/`

Key documentation includes:

- `Final_Project_Evaluation.md`
- `Model_Card.json`
- `Environment_and_Reproducibility.json`
- `Artifact_Audit.csv`
- `Project_Artifact_Inventory.csv`

The final evaluation addendum is located at:

`docs/final/README_Final_Evaluation_Addendum.md`

These records document the evaluation performed during the mentorship milestones. They do not replace a fresh independent reproduction of the complete workflow.

## 10. Limitations and Responsible Use

The following limitations are important:

1. **Target-label definition:** The scientific and operational definition and construction of `is_climate_sensitive` require confirmation from the dataset provider or an appropriate domain authority.

2. **Potential label leakage:** If variables used as predictors contributed to constructing the target label, the model may learn the labelling process rather than an independently meaningful relationship.

3. **Environmental data provenance:** The sources, measurement units, spatial resolution, temporal alignment and availability of environmental features at prediction time require authoritative confirmation.

4. **No population denominator:** The dataset does not provide the population-at-risk denominator required to estimate population mortality rates or individual population-level mortality risk.

5. **No causal attribution:** Feature importance and model predictions do not demonstrate that climate conditions caused an individual death.

6. **No external validation:** The reported evaluation is internal. Independent external validation remains outstanding.

7. **Subgroup analysis:** Differences in subgroup error patterns are descriptive. They do not, on their own, establish discrimination, unfair treatment or causation.

8. **Feature importance:** Tree-based feature importance describes how the fitted model used features. It is not a causal explanation.

9. **Threshold selection:** No operational classification threshold has been approved because stakeholder costs and consequences of false-positive and false-negative predictions have not been established.

10. **Deployment:** The model is not approved for clinical, public-health, policy or other operational decisions.

Formal privacy, fairness, domain and governance reviews remain necessary before any consideration of real-world use.

## 11. Final Project Status

The technical mentorship workflow M1–M8 has been completed and the M8 documentation outputs have been generated.

However, technical milestone completion must be distinguished from final submission readiness.

The following remain subject to verification:

- Official DSN submission requirements and rubric.
- Review of the final submission notebook.
- Independent reproduction of the workflow.
- Final project quality assurance.
- Confirmation of domain definitions and environmental feature provenance.
- External validation, if appropriate and feasible.
- Repository cleanup and release preparation.

## 12. Group 43 Project Team

**Group Leader:** Pam Sani George  
**Group Member:** Ayanwu Samuel Chika

**Programme:** DSA Data Science and Machine Learning  
**Programme Track:** DSN AI+ Incubator  
**Project:** Capstone Project 1

This document records the group's academic and exploratory machine learning project.