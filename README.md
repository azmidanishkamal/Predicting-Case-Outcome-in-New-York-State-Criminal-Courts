# Predicting-Case-Outcome-in-New-York-State-Criminal-Courts
This project develops an early-stage conviction prediction model for New York State criminal courts using only arraignment-time data from the 2025 OCA-STAT Act extract.
We trained and compared multiple classifiers, optimizing for a custom asymmetric cost function (false positive cost = 50, false negative cost = 10) to strongly penalize over-predictions of conviction. The tuned XGBoost model delivered the best performance, achieving:

ROC-AUC ≈ 0.91
Lowest total cost on the test set (≈ 168,000)
Strong discriminative power with a cost-optimized decision threshold
Feature importance analysis revealed that the single strongest predictor is Arrest Type = NYC Summons (importance ≈ 0.172), followed by other arrest types, arresting agencies (e.g., Buffalo, Syracuse, Rochester), and district-specific effects. District workload and certain charge statutes also play significant roles, while demographic factors (race, ethnicity) warrant ongoing fairness monitoring. The model enables prosecutors and defenders to prioritize high-risk cases for intervention while identifying low-risk cases (especially summons-initiated or in high-workload districts) for early resolution or diversion. By using only arraignment-stage information, the tool promotes transparency, resource efficiency, and data-driven decision-making in New York’s criminal justice system.

This project was made in collaboration with: Mohammad Gong, Yuyang Zhai and Tanmay Yenge
