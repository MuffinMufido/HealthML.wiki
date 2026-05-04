# HealthML Project Wiki

> **Group:** KaraKartallar  
> **Course:** SENG 430 — Software Quality Assurance Laboratory  
> **Instructor:** Dr. Sevgi KOYUNCU TUNÇ, Öğr. Gör.  
> **Assistant:** Dr. Buse EROL ESİRİK, Arş. Gör.  
> **University:** Çankaya University — Spring 2026  
> **Live App:** [healthml.com.tr](http://www.healthml.com.tr/)  
> **Repository:** [github.com/MuffinMufido/HealthML](https://github.com/MuffinMufido/HealthML)

---

## Project Overview

HealthML is an end-to-end clinical machine learning pipeline visualizer designed to teach healthcare professionals how ML works — from data to diagnosis — with real models, real metrics, and real fairness auditing.

### 7-Step Clinical ML Pipeline

| Step | Name | Description |
|------|------|-------------|
| 1 | Clinical Context | Select one of 20 medical specialties |
| 2 | Data Exploration | Upload CSV, map columns to roles (feature/target/sensitive) |
| 3 | Data Preparation | Handle missing values, normalize, apply SMOTE (train-only) |
| 4 | Model & Parameters | Choose from 6 ML algorithms, tune hyperparameters |
| 5 | Results | View accuracy, sensitivity, specificity, AUC, confusion matrix, ROC |
| 6 | Explainability | Feature importance ranking + per-patient ablation waterfall |
| 7 | Ethics & Bias | Subgroup fairness audit + EU AI Act checklist + PDF certificate |

Users cannot skip steps — each step enforces prerequisite completion, mirroring real clinical ML workflow constraints.

---

## Tech Stack

| Layer | Technology | Port |
|-------|-----------|------|
| **Frontend** | React 19, Vite 8, TailwindCSS 4, shadcn/ui, Recharts, Framer Motion | :80 (Nginx) |
| **Backend API** | Node.js, Express 5, TypeScript, Multer, PapaParse | :3001 |
| **ML Service** | Python 3.11, FastAPI, scikit-learn, SMOTE, fpdf2, pandas | :8000 |
| **Deployment** | Docker Compose (3 containers), GCP Compute Engine | — |

**ML Models:** KNN · SVM · Decision Tree · Random Forest · Logistic Regression · Naive Bayes

---

## Team Members and Roles

| Name | Role |
|------|------|
| Mustafa Faruk Ekşi | Product Owner |
| Şahin Erşan | QA / Documentation Lead, Developer |
| Özgün Soykök | UX Designer, Developer |
| Ceren Tekin | Lead Developer |
| İsmail Doğan | Scrum Master |

### Role Responsibilities

| Role | Responsibilities |
|------|-----------------|
| Product Owner | Writes and refines user stories, prioritizes the backlog, approves completion criteria |
| UX Designer | Designs user interface layouts and interaction flows |
| Lead Developer | Defines technical architecture decisions, performs code review, approves GitHub merges |
| Scrum Master | Runs stand-ups, maintains the Jira board, removes blockers, coordinates sprint progress |
| Developer | Reviews user stories, estimates tasks, and implements features |
| QA / Documentation Lead | Writes test cases, performs manual testing, maintains GitHub Wiki, and prepares documentation |

---

## Key Features

- **20 Clinical Domains** — Cardiology, Oncology, Endocrinology, Neurology, Pulmonology, and 15 more
- **Real Model Training** — Actual scikit-learn training, not simulated; metrics vary with data and hyperparameters
- **Ablation Explainability** — Per-patient waterfall charts showing feature impact without SHAP/LIME dependency
- **Fairness Audit** — Subgroup sensitivity analysis by gender and age; bias alert at >10pp gap
- **EU AI Act Compliance** — 8-item checklist with human oversight, transparency, and audit trail
- **PDF Certificate** — Downloadable compliance certificate with model metadata and metrics
- **ML Glossary** — 20 key ML terms explained in plain language for clinicians
- **Step Gating** — Enforced prerequisite completion prevents skipping steps

---

## Delivery Artifacts

| Artifact | Format |
|----------|--------|
| Sprint Reports (1–5) | PDF |
| Architecture Diagram | draw.io / PDF |
| User Testing Report (Sprint 5) | PDF |
| Signed Consent Forms | PDF |
| Lighthouse Report Screenshot | JPEG |
| 2-Page Project Report | PDF |
| Final Presentation | PDF |
| Playwright E2E Tests | TypeScript |
