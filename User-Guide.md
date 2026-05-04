# HealthML Clinical User Guide

Welcome to the HealthML User Guide. This document walks you through the 7-step process of training, evaluating, and auditing a machine learning model from a clinical perspective.

---

## Step 1: Clinical Context
**Goal:** Define the medical specialty for your model.
- Click on one of the **20 clinical domains** (e.g., Cardiology, Oncology, Neurology).
- This selection sets the clinical context and informs the final compliance certificate.
- *Tip:* You cannot proceed to Step 2 until a domain is selected.

## Step 2: Data Exploration
**Goal:** Upload your patient data and assign roles to columns.
- **Upload CSV:** Click to browse or drag-and-drop a CSV dataset. The system parses it instantly in the browser.
- **Column Mapping:** You will see a table of your columns. You must select:
  - **Feature:** Variables used to predict the outcome (e.g., age, blood pressure, test results).
  - **Target:** The variable you are trying to predict (must be binary, e.g., 0=Healthy, 1=Disease).
  - **Sensitive Attribute:** The variable used for the fairness audit (e.g., gender, race, age band).
- *Validation:* The system will warn you if you have missing Target or Sensitive columns.

## Step 3: Data Preparation
**Goal:** Clean and balance the dataset for ML training.
- Click **"Run Preparation Pipeline"**. The backend will automatically:
  1. Handle missing values using median imputation.
  2. Normalize numerical features using Standard Scaling.
  3. Apply **SMOTE** (Synthetic Minority Over-sampling Technique) to the training data to ensure rare diseases have enough representation.
- You will see a summary of how many rows were dropped or added synthetically.

## Step 4: Model & Parameters
**Goal:** Select an algorithm and configure its hyperparameters.
- Choose from 6 models: Logistic Regression, KNN, SVM, Decision Tree, Random Forest, or Naive Bayes.
- Adjust sliders for hyperparameters (e.g., Max Depth for trees, K-Neighbors for KNN).
- Click **"Train Model"** to send the request to the Python ML Service.

## Step 5: Results
**Goal:** Evaluate the clinical accuracy of the model.
- **Metrics Table:** Review Accuracy, Sensitivity (Recall), Specificity, and AUC.
  - *Clinical Note:* High Sensitivity is crucial for screening tests (few false negatives).
- **Confusion Matrix:** See exact counts of True Positives, False Positives, True Negatives, and False Negatives.
- **ROC Curve:** Visualizes the trade-off between sensitivity and specificity.

## Step 6: Explainability
**Goal:** Understand *why* the model makes its predictions.
- **Feature Importance:** A ranked list of which clinical variables impacted the model the most.
- **Patient Waterfall:** Select a specific patient ID. The Ablation chart shows exactly how much each variable contributed to pushing the probability toward "Healthy" or "Disease".

## Step 7: Ethics & Bias
**Goal:** Audit the model for algorithmic bias and generate a compliance certificate.
- **Fairness Audit:** The system evaluates the model's sensitivity across different groups defined by your Sensitive Attribute (from Step 2).
  - If the gap between groups is >10 percentage points, a **Bias Alert** is triggered.
- **EU AI Act Checklist:** Review human oversight, data governance, and transparency requirements.
- **Download Certificate:** Click the button to download a PDF report summarizing the model, metrics, and compliance status.
