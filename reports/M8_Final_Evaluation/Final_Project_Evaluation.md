
# Final Project Evaluation
## Climate-Sensitive Mortality Classification and Environmental Surveillance in Uganda

### 1. Project overview
This project developed an exploratory supervised binary classification workflow to predict the supplied `is_climate_sensitive` label in Uganda mortality records. The work followed the PACE lifecycle and progressed through business understanding, data understanding, preprocessing, baseline modelling, algorithm comparison, hyperparameter tuning, robust validation, error analysis and final documentation.

### 2. Data and modelling scope
The source training table contained 3,146 records and 13 columns. The target was `is_climate_sensitive`. The modelling workflow excluded the record identifier `ID` and `deathdate` from predictors. The predictor set included age, environmental measurements, coordinates, zone, gender and location. Environmental feature definitions, units, provenance and prediction-time availability still require authoritative confirmation.

### 3. Model comparison and selection
M6 compared Logistic Regression, Decision Tree and Random Forest using location-grouped cross-validation. The tuned Decision Tree achieved mean grouped-CV balanced accuracy of 0.7288, narrowly ahead of Random Forest at 0.7269. The Decision Tree was therefore retained as the provisional candidate, not as a conclusively superior or production-ready model.

### 4. M7 evaluation
Grouped out-of-fold evaluation produced ROC-AUC 0.7641 and Average Precision 0.8354. At threshold 0.50, balanced accuracy was 0.7219. The highest balanced accuracy in the explored threshold table was 0.7287 at threshold 0.65. This threshold was not approved for operational use because stakeholder-defined consequences of false positives and false negatives were not available.

The internal random holdout evaluation reported accuracy 0.7571, balanced accuracy 0.7186, macro F1 0.7245 and ROC-AUC 0.7830. This random holdout is not a substitute for independent external validation.

### 5. Error analysis
At threshold 0.50, grouped out-of-fold evaluation recorded 549 true negatives, 330 false positives, 296 false negatives and 1,341 true positives. Error patterns varied across some observed groups. These are descriptive diagnostics and do not establish why the differences occurred or prove discriminatory impact.

### 6. Feature importance
The fitted Decision Tree's impurity-based importance was dominated by age (approximately 93.97%), followed by gender (3.22%), precipitation (1.82%) and minimum temperature (approximately 1.00%). These values describe the fitted tree's split behaviour. They are not causal effects and do not demonstrate that climate caused an individual death.

### 7. Limitations and responsible use
The model predicts a supplied recorded label and does not establish individual climate causation. The dataset does not provide a population-at-risk denominator, so population mortality risk cannot be estimated. The target-label construction, environmental-feature provenance, measurement units, temporal alignment and prediction-time availability require domain review. The model has not undergone independent external validation, formal privacy/fairness review or operational approval. No operational threshold has been selected.

### 8. Conclusion
The project demonstrates an end-to-end educational classification workflow and a provisional candidate model with measurable performance under the validation design used. The Decision Tree is retained as the leading candidate for academic reporting because it achieved the highest mean location-grouped cross-validation balanced accuracy in M6, although Random Forest was a close alternative. Further domain validation, independent evaluation and stakeholder review are required before any use beyond this capstone.

### 9. Submission status
This report should be submitted together with the final approved notebook(s), required supporting documentation and any programme-mandated files. Confirm the official submission instructions before including raw data, model binaries or sensitive record-level outputs.
