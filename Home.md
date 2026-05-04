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

The system guides users through a **7-step pipeline**:

| Step | Name | Description |
|------|------|-------------|
| 1 | Clinical Context | Select one of 20 medical specialties |
| 2 | Data Exploration | Upload CSV, map columns to roles (feature/target/sensitive) |
| 3 | Data Preparation | Handle missing values, normalize, apply SMOTE (train-only) |
| 4 | Model & Parameters | Choose from 6 ML algorithms, tune hyperparameters |
| 5 | Results | View accuracy, sensitivity, specificity, AUC, confusion matrix, ROC |
| 6 | Explainability | Feature importance ranking + per-patient ablation waterfall |
| 7 | Ethics & Bias | Subgroup fairness audit + EU AI Act checklist + PDF certificate |

Users cannot skip steps — schema must be validated before Step 3, data prepared before Step 4, and model trained before Step 5.

---

## Tech Stack

| Layer | Technology | Port |
|-------|-----------|------|
| **Frontend** | React 19, Vite 8, TailwindCSS 4, shadcn/ui, Recharts, Framer Motion | :80 (Nginx) |
| **Backend API** | Node.js, Express 5, TypeScript, Multer, PapaParse | :3001 |
| **ML Service** | Python 3.11, FastAPI, scikit-learn, SMOTE, fpdf2, pandas | :8000 |
| **Deployment** | Docker Compose (3 containers), GCP Compute Engine | — |

**ML Models Supported:** KNN · SVM · Decision Tree · Random Forest · Logistic Regression · Naive Bayes

For detailed architecture information, see the **[Architecture](Architecture)** page.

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

## Wiki Pages

- **[Home](Home)** — Project overview, team, and sprint notes (this page)
- **[Architecture](Architecture)** — Three-tier microservice design, Docker deployment, data flow

---

## Sprint 1 Meeting Notes

**Date:** 19 February 2026 – 4 March 2026

### Topics Discussed

- Review of project requirements defined by the course
- Understanding the healthcare machine learning pipeline
- Definition of the system architecture
- Creation of Jira backlog and sprint structure
- Definition of the 20 healthcare domains
- Planning of UI wireframes

### Course Constraints

The following technologies and structure are defined by the course project requirements:

- FastAPI for ML service API
- React + Vite for frontend interface
- scikit-learn for machine learning models
- Jira Scrum board for project management
- GitHub repository and wiki for documentation

### Sprint 1 Deliverables

- System architecture diagram
- Domain coverage plan
- Jira backlog with user stories and story points
- GitHub repository and GitHub Wiki
- Figma UI wireframes

---

## Sprint 2 Meeting Notes

**Date:** 4 March 2026 – 18 March 2026

### Topics Discussed

- Step 1–3 demo-ready scope finalized
- Column Mapper validate→save and Step 3 gate rules confirmed
- CSV upload valid/invalid + friendly error acceptance criteria written
- Step 3 preprocessing: split + missing values + normalization + SMOTE (training only) validated
- Screenshot-based PDF report format finalized (cover + Step 1/2/3)

### Sprint 2 Deliverables

- Working Steps 1–3 (UI + backend)
- Screenshot-based PDF report (Steps 1–3)
- Test report + weekly progress report

---

## Sprint 3 Meeting Notes

**Date:** 18 March 2026 – 1 April 2026

### Topics Discussed

- Locked Steps 4–5 scope: model choice, parameters, train, metrics, ROC, confusion matrix, comparison
- Backend: Train API for six models; returns metrics, ROC, confusion matrix, latency, clinical flags
- Frontend: Live train results (no mocks), thresholds/colours, comparison table, auto-retrain debounce
- Evidence: Sprint 3 screenshots + PDF report; automated UI/API checks
- Docs: README/SETUP match actual Node/Express + React/Vite stack; repo tidy for clone-and-run

### Sprint 3 Deliverables

- Working Steps 4–5 (UI + API)
- Screenshot PDF (Steps 4–5)
- Test/evidence (scripts or run log)
- Run instructions (+ demo link if deployed)

---

## Sprint 4 Meeting Notes

**Date:** 1 April 2026 – 15 April 2026

### Topics Discussed

- Sprint 4 scope finalized: Step 6 (Explainability) and Step 7 (Ethics & Bias)
- Clinical sense-check logic and domain mapping reviewed for multi-domain consistency
- Fairness/bias thresholds and subgroup table behavior aligned with acceptance criteria
- Certificate generation flow validated end-to-end (frontend → backend → ML service → PDF)
- Sprint 4 acceptance tests reviewed and stabilized against real product behavior

### Sprint 4 Deliverables

- Working Steps 6–7 integrated into the full pipeline
- Sprint 4 report package with evidence screenshots
- Acceptance/regression test evidence for explainability, ethics, and certificate generation
- Jira updates for closure of Sprint 4 findings and fixes

---

## Sprint 5 Meeting Notes

**Date:** 15 April 2026 – 29 April 2026

### Topics Discussed

- Final sprint objective defined: polish, usability, accessibility, performance, and delivery readiness
- Week 10 deliverables checklist mapped to owners and Jira stories/tasks
- User testing protocol (T1-T7), participant criteria, and success criteria reviewed
- Lighthouse and live demo evidence requirements aligned with showcase expectations
- Submission traceability workflow finalized: Jira issue → proof artifact → closure note

### Sprint 5 Deliverables

- Sprint 5 Backlog (Jira): remaining bugs, polish tasks, user testing stories, Docker story, documentation stories
- User Testing Report (PDF): participant profile, 7-task completion, observations, SUS score
- Signed Consent Forms (PDF): participant consent for video/observation
- Usability Test Video (MP4): one participant completing Tasks T1-T7
- Lighthouse Report Screenshot (PNG/PDF): performance, accessibility, best practices, SEO
- Accessibility Fix Log (GitHub Wiki): violation-by-violation fix record
- Bug Fix Log (Jira/Wiki): Sprint 4 retrospective bugs closed or documented
- Week Progress Report (PDF/Wiki): burndown, testing status, performance scores, Docker status

### Sprint 5 Status Summary

- Jira Sprint 5 backlog is structured under all 8 epics with story points and owners
- Core delivery artifacts are collected in the Sprint 5 submission folder
- Final documentation closure focuses on Accessibility Fix Log, Bug Fix Log, and progress report traceability
