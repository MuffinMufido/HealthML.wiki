# ML Glossary for Healthcare Professionals

This glossary provides plain-language definitions for the machine learning terminology used throughout the HealthML platform.

## General Concepts
- **Machine Learning (ML):** A subset of artificial intelligence where algorithms learn patterns from data rather than being explicitly programmed with rules.
- **Algorithm / Model:** The mathematical engine that processes the data. "Algorithm" refers to the method (e.g., Random Forest), while "Model" refers to the specific algorithm trained on your specific data.
- **Hyperparameters:** Settings that control how the algorithm learns. These must be set *before* training begins (unlike standard parameters, which the model learns automatically during training).
- **Epoch / Iteration:** One complete pass of the algorithm over the training dataset.

## Data Concepts
- **Feature:** An input variable used to make predictions (e.g., patient age, blood pressure, lab results).
- **Target Variable (Label):** The outcome the model is trying to predict (e.g., "Disease Present" or "Healthy").
- **Sensitive Attribute:** A demographic feature (like gender, race, or age group) that should not improperly bias the model's decisions.
- **Normalization:** Scaling numerical data to a standard range (often 0 to 1) so that variables with large numbers don't unfairly dominate variables with small numbers.
- **SMOTE (Synthetic Minority Over-sampling Technique):** A method used to balance datasets when one outcome is very rare. It generates artificial, realistic examples of the rare class (e.g., the disease) so the model has enough examples to learn from.

## Evaluation Metrics
- **Accuracy:** The total percentage of correct predictions (both healthy and sick). *Warning:* Can be misleading in medicine if the disease is very rare.
- **Sensitivity (Recall / True Positive Rate):** Of all the patients who actually *have* the disease, what percentage did the model correctly catch? Crucial for screening tests to minimize false negatives.
- **Specificity (True Negative Rate):** Of all the patients who are actually *healthy*, what percentage did the model correctly identify as healthy? Crucial for confirmatory tests to minimize false positives.
- **Confusion Matrix:** A 2x2 table showing True Positives, True Negatives, False Positives, and False Negatives.
- **ROC Curve (Receiver Operating Characteristic):** A graph showing the trade-off between Sensitivity and Specificity at different thresholds.
- **AUC (Area Under the Curve):** A single score from 0.0 to 1.0 representing the ROC curve. 0.5 is random guessing; 1.0 is a perfect model.

## Explainability and Ethics
- **Ablation Explainability:** A technique to figure out how a model makes decisions by temporarily removing or altering one feature at a time and measuring how much the prediction changes.
- **Feature Importance:** A ranking of which input variables had the strongest influence on the model's overall predictions.
- **Disparate Impact:** When a model performs significantly worse for one demographic group compared to another (e.g., missing diagnoses in older patients more often than younger patients).
- **Subgroup Fairness:** Auditing the model by slicing the performance metrics (usually Sensitivity) by the Sensitive Attribute to detect disparate impact.
- **EU AI Act:** European legislation that categorizes healthcare AI as "High-Risk," requiring strict transparency, human oversight, and bias auditing before deployment.
