# HealthML Project Wiki

Welcome to the documentation page of the **HealthML – Healthcare Machine Learning Platform** project.

This wiki contains the project overview, team structure, and weekly meeting notes.

---

## Project Overview

HealthML is a machine learning platform designed to analyze healthcare datasets and support early disease detection using interpretable machine learning models.

The system allows users to:

- Select a clinical domain
- Upload patient datasets (CSV)
- Configure preprocessing strategies
- Train machine learning models
- Evaluate model performance
- Generate a downloadable report

---

## System Architecture

The system consists of four main layers.

**Client Layer**  
React 18 + Vite user interface responsible for domain selection, dataset upload, configuration, and visualization.

**Backend Layer**  
FastAPI REST API responsible for dataset handling, preprocessing configuration, model training, and prediction endpoints.

**ML Engine**  
Machine learning models implemented using scikit-learn including:

- KNN  
- SVM  
- Decision Tree  
- Random Forest  
- Logistic Regression  
- Naive Bayes  

**Data & Artifacts**

The system stores:

- Temporary CSV datasets  
- Trained model artifacts  
- Generated PDF reports  

---

# Team Members and Roles

| Name | Role |
|-----|-----|
| Mustafa Faruk Ekşi | Product Owner |
| Şahin Erşan | QA / Documentation Lead, Developer |
| Özgün Soykök | UX Designer, Developer |
| Ceren Tekin | Lead Developer |
| İsmail Doğan | Scrum Master |

---

## Role Responsibilities

| Role | Responsibilities |
|-----|-----|
| Product Owner | Writes and refines user stories, prioritizes the backlog, approves completion criteria |
| UX Designer | Designs user interface layouts and interaction flows |
| Lead Developer | Defines technical architecture decisions, performs code review, approves GitHub merges |
| Scrum Master | Runs stand-ups, maintains the Jira board, removes blockers, coordinates sprint progress |
| Developer | Reviews user stories, estimates tasks, and implements features |
| QA / Documentation Lead | Writes test cases, performs manual testing, maintains GitHub Wiki, and prepares documentation |

---

# Sprint 1 Meeting Notes

**Date:** 19 February 2026 - 4 March 2026

## Topics Discussed

- Review of project requirements defined by the course
- Understanding the healthcare machine learning pipeline
- Definition of the system architecture
- Creation of Jira backlog and sprint structure
- Definition of the 20 healthcare domains
- Planning of UI wireframes

## Course Constraints

The following technologies and structure are defined by the course project requirements and must be used in the implementation:

- FastAPI for backend API
- React + Vite for frontend interface
- scikit-learn for machine learning models
- Jira Scrum board for project management
- GitHub repository and wiki for documentation

## Sprint 1 Deliverables

- System architecture diagram  
- Domain coverage plan  
- Jira backlog with user stories and story points  
- GitHub repository and GitHub Wiki  
- Figma UI wireframes

# Sprint 2 Meeting Notes
**Date:** 4 March 2026 - 18 March 2026

## Topics Discussed

- Step 1–3 demo-ready kapsamı netleştirildi
- Column Mapper validate→save ve Step 3 gate kuralları kesinleştirildi
- CSV upload valid/invalid + friendly errors kabul kriterleri yazıldı
- Step 3 preprocessing: split + missing values + normalization + SMOTE (training only) doğrulandı
- Screenshot-based PDF report formatı netleştirildi (cover + Step 1/2/3)

## Sprint 2 Deliverables

- Working Steps 1–3 (UI + backend)
- Screenshot-based PDF report (Steps 1–3)
- Test report + weekly progress report 

# Sprint 3 Meeting Notes

**Date:** 18 March 2026 – 1 April 2026

## Topics Discussed

- Locked Steps 4–5 scope: model choice, parameters, train, metrics, ROC, confusion matrix, comparison.
- Backend: Train API for six models; returns metrics, ROC, confusion matrix, latency, clinical flags (simulated pipeline).
- Frontend: Live train results (no mocks), thresholds/colours, comparison table, auto-retrain debounce, KNN redraw timing.
- Evidence: Sprint 3 screenshots + PDF report; automated UI/API checks.
- Docs: README/SETUP match actual Node/Express + React/Vite stack; repo tidy for clone-and-run.

## Sprint 3 Deliverables

- Working Steps 4–5 (UI + API).
- Screenshot PDF (Steps 4–5).
- Test/evidence (scripts or run log; Wiki if required).
- Run instructions (+ demo link if deployed).
