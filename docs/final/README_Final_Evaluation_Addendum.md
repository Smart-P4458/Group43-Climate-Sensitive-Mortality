# Final Project Evaluation Addendum

## DSN AI+ Incubator — Machine Learning Capstone Project 2

**Project:** Climate-Sensitive Mortality Classification and Environmental Surveillance in Uganda

**Organisation:** Group 43 — DSA Data Science and Machine Learning

**Evaluation stage:** M8 — Final Project Evaluation and Documentation

---

## 1. Purpose of This Addendum

This document supplements the main project README with a consolidated account of the final technical evaluation, model selection, reproducibility records and limitations.

It records the status of the work completed during the mentorship milestones. It does not claim that every submission, governance or external-validation requirement has been fulfilled.

## 2. Project Objective

The project developed supervised binary classification models to predict the supplied `is_climate_sensitive` target label in mortality records from Uganda.

The analysis investigated whether the available demographic, geographic and environmental predictors could distinguish records carrying the supplied label.

The target is an existing dataset label. The modelling exercise does not establish that climate caused any individual death.

## 3. Final Model Selection

The tuned Decision Tree was retained as the provisional candidate following location-grouped cross-validation.

| Candidate model | Grouped CV balanced accuracy |
|---|---:|
| Decision Tree | 0.728813 |
| Random Forest | 0.726936 |
| Logistic Regression | 0.705457 |

The Decision Tree achieved the highest mean balanced accuracy among these candidates. Its advantage over Random Forest was narrow and should not be interpreted as conclusive evidence of superiority.

### Selected hyperparameters

- `criterion`: `entropy`
- `max_depth`: `3`
- `min_samples_leaf`: `5`
- `min_samples_split`: `5`

The model selection is provisional and is limited to the supplied data and internal evaluation design.

## 4. Out-of-Fold Evaluation

The M7 grouped out-of-fold evaluation produced the following results:

| Metric | Result |
|---|---:|
| ROC-AUC | 0.7641 |
| Average Precision | 0.8354 |
| Balanced accuracy at threshold 0.50 | 0.7219 |

The highest balanced accuracy in the explored threshold table was 0.7287 at threshold 0.65.

This threshold result is exploratory. No operational threshold was approved because the costs and consequences of false-positive and false-negative predictions have not been established with relevant stakeholders.

The M7 internal random holdout results were:

| Metric | Result |
|---|---:|
| Accuracy | 0.7571 |
| Balanced accuracy | 0.7186 |
| Macro F1 | 0.7245 |
| ROC-AUC | 0.7830 |

These results describe internal evaluation. They are not evidence of independent external validity.

## 5. Error Analysis and Feature Importance

The project examined classification errors, location-related error patterns and subgroup results.

Subgroup error differences are descriptive observations. They do not independently establish discrimination, unfairness or a causal explanation.

The fitted tree's impurity-based feature importance was dominated by age, with smaller contributions from gender and environmental features.

Feature importance describes the behaviour of the fitted model. It does not establish causal relationships between environmental conditions and mortality.

## 6. Data and Scientific Limitations

The following issues remain unresolved or require external confirmation:

### 6.1 Target definition

The exact scientific and operational definition of `is_climate_sensitive`, including how the label was assigned, requires confirmation.

If predictors contributed to label construction, the model could learn the labelling procedure rather than an independently validated relationship.

### 6.2 Environmental feature provenance

The original sources, measurement units, observation periods, spatial resolution, temporal alignment and prediction-time availability of environmental features require authoritative confirmation.

The presence of temperature or precipitation columns does not by itself establish how those measurements were collected or linked to mortality records.

### 6.3 Population denominator

The supplied data do not provide a population-at-risk denominator. The project therefore cannot estimate population mortality rates or individual population-level mortality risk.

### 6.4 Causality

The model predicts a supplied classification label. It does not establish that climate conditions caused an individual death.

### 6.5 External validation

Independent external validation remains outstanding. Internal cross-validation and holdout results should not be represented as external validation.

## 7. Responsible-Use Statement

This work is an academic and exploratory machine learning exercise.

The model must not be used as a standalone basis for:

- Clinical decisions.
- Public-health interventions.
- Individual mortality-risk assessment.
- Government policy decisions.
- Resource allocation.
- Decisions affecting individuals or communities.

Any future consideration of real-world use would require appropriate domain review, data-provenance verification, independent validation, privacy assessment, fairness evaluation, stakeholder consultation and governance approval.

No operational threshold or deployment approval has been established.

## 8. Reproducibility and Technical Documentation

The project uses Python 3.12 in the dedicated Conda environment:

`dsn-ml-capstone-2`

The verified package versions are recorded in:

`requirements.txt`

The M8 evaluation folder contains:

- `Final_Project_Evaluation.md`
- `Model_Card.json`
- `Environment_and_Reproducibility.json`
- `Artifact_Audit.csv`
- `Project_Artifact_Inventory.csv`

The artifact inventory was generated during the M8 audit. Because it reflects the state of the project at the time of execution, it may not include documents generated or modified afterwards.

A verified package list is not the same as a complete dependency lockfile. A clean-environment installation and independent end-to-end reproduction have not yet been confirmed.

## 9. PACE Framework Summary

The project was organised around the PACE workflow:

| Stage | Project interpretation |
|---|---|
| Plan | Define the problem, scope, objectives and success criteria. |
| Analyze | Understand the data, its quality, structure and limitations. |
| Construct | Prepare the data, develop models and evaluate their performance. |
| Execute | Document, verify, communicate and prepare the work for responsible handover. |

The Execute stage does not imply permission to deploy the model.

## 10. RACI Planning Note

RACI was used as a project-planning framework to distinguish work responsibilities, accountability, consultation and communication.

Any placeholder roles in the mentorship materials are planning assumptions, not evidence that specific stakeholders or supervisors formally accepted those responsibilities.

Official DSN programme instructions take precedence over illustrative project-planning arrangements.

## 11. Final Assessment

The M1–M8 technical mentorship workflow has been completed, and the M8 evaluation and documentation outputs were generated.

The technical evaluation provides an internally assessed, provisional Decision Tree candidate. Its performance, limitations and unresolved domain questions are documented.

The project should be described as **technically evaluated with submission-readiness activities still requiring verification**.

The following remain outstanding or conditional:

1. Confirm the official DSN submission instructions and assessment rubric.
2. Review and approve the final submission notebook.
3. Independently reproduce the workflow.
4. Complete final quality assurance.
5. Confirm the target-label definition and environmental feature provenance.
6. Assess whether external validation is feasible and appropriate.
7. Complete repository cleanup and release preparation.
8. Assemble the final submission and portfolio evidence.

Completion of these activities must be recorded separately from the completion of the M1–M8 mentorship milestones.

---

**Prepared by:** Group 43

*Climate-Sensitive Mortality Classification and Environmental Surveillance in Uganda — Capstone Project 1.*
