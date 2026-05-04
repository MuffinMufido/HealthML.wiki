# Sprint Meeting Notes

All sprint meeting notes for the HealthML project (SENG 430, Spring 2026).

---

## Sprint 1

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

## Sprint 2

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

## Sprint 3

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

## Sprint 4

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

## Sprint 5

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
