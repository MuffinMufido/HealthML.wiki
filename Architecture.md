# System Architecture

HealthML uses a **three-tier microservice architecture** deployed as Docker containers orchestrated by Docker Compose.

---

## Architecture Overview

```
┌─────────────────┐      ┌─────────────────┐      ┌─────────────────┐
│    Frontend      │      │   Backend API   │      │   ML Service    │
│                  │      │                 │      │                 │
│  React 19       │ HTTP │  Node.js        │ HTTP │  Python 3.11    │
│  Vite 8         ├─────►│  Express 5      ├─────►│  FastAPI         │
│  TailwindCSS 4  │      │  TypeScript     │      │  scikit-learn   │
│  shadcn/ui      │      │  Multer         │      │  SMOTE          │
│  Recharts       │      │  PapaParse      │      │  fpdf2          │
│  Framer Motion  │      │                 │      │  pandas         │
│                  │      │                 │      │                 │
│  Port :80       │      │  Port :3001     │      │  Port :8000     │
│  (Nginx)        │      │                 │      │                 │
└─────────────────┘      └─────────────────┘      └─────────────────┘
```

---

## Service Details

### Frontend (Port :80)

| Item | Detail |
|------|--------|
| Framework | React 19 + Vite 8 |
| Styling | TailwindCSS 4 + shadcn/ui |
| Charts | Recharts (metrics, ROC, confusion matrix) |
| Animation | Framer Motion |
| Serving | Nginx reverse proxy |
| State | React Context API (pipeline state across 7 steps) |

The frontend serves the single-page application and reverse-proxies `/api/*` requests to the backend via Nginx.

### Backend API (Port :3001)

| Item | Detail |
|------|--------|
| Runtime | Node.js + Express 5 |
| Language | TypeScript |
| File Upload | Multer (CSV files) |
| CSV Parsing | PapaParse |
| Role | Orchestrates pipeline, proxies ML requests to Python |

The backend handles CSV upload, column mapping validation, and acts as a proxy layer between the frontend and the ML service. It communicates with the ML service using the Docker internal hostname `ml`.

### ML Service (Port :8000)

| Item | Detail |
|------|--------|
| Runtime | Python 3.11 + FastAPI |
| ML Library | scikit-learn |
| Balancing | imbalanced-learn (SMOTE) |
| PDF Generation | fpdf2 |
| Data Processing | pandas, numpy |

**Supported Models:**

| Model | Key Hyperparameters |
|-------|-------------------|
| K-Nearest Neighbors (KNN) | n_neighbors, weights, metric |
| Support Vector Machine (SVM) | C, kernel, gamma |
| Decision Tree | max_depth, min_samples_split, criterion |
| Random Forest | n_estimators, max_depth, min_samples_split |
| Logistic Regression | C, solver, max_iter |
| Naive Bayes (GaussianNB) | var_smoothing |

**Key ML Features:**
- SMOTE synthetic oversampling applied only to training split (sentinel column tags synthetic rows)
- Ablation-based explainability — works across all 6 models without SHAP/LIME dependency
- Subgroup fairness audit — bias alert triggered when sensitivity gap exceeds 10 percentage points
- PDF certificate generation with EU AI Act compliance checklist

---

## Docker Deployment

The application is deployed using Docker Compose with 3 isolated containers:

```yaml
services:
  frontend:
    build: Dockerfile.frontend
    ports: ["80:80"]
    depends_on: [backend]

  backend:
    build: Dockerfile.backend
    ports: ["3001:3001"]
    environment:
      ML_SERVICE_URL: http://ml:8000
    depends_on: [ml]

  ml:
    build: Dockerfile.ml
    ports: ["8000:8000"]
```

**Production:** Deployed on GCP Compute Engine with Nginx serving the frontend and reverse-proxying API requests.

---

## Data Flow

1. **User uploads CSV** → Frontend sends multipart form to Backend (`/api/upload`)
2. **Column mapping** → User assigns columns as feature/target/sensitive attribute
3. **Preprocessing** → Backend sends data to ML Service for cleaning, normalization, SMOTE
4. **Training** → ML Service trains selected model, returns metrics + confusion matrix + ROC data
5. **Explainability** → ML Service computes feature importance + per-patient ablation waterfall
6. **Fairness audit** → ML Service evaluates subgroup sensitivity gaps (gender, age bands)
7. **Certificate** → ML Service generates PDF with model metadata, metrics, and EU AI Act checklist

> **Note:** Models are stored in-memory keyed by UUID. Service restart clears all trained models.

---

## API Endpoints

### Backend API (`/api`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/upload` | Upload CSV dataset |
| POST | `/api/map-columns` | Define column roles (feature/target/sensitive) |
| POST | `/api/prepare` | Trigger preprocessing pipeline |
| POST | `/api/train` | Train selected model with hyperparameters |
| GET | `/api/results/:id` | Get training results and metrics |
| POST | `/api/explain` | Get feature importance + patient waterfall |
| POST | `/api/fairness` | Run subgroup fairness audit |
| GET | `/api/certificate/:id` | Download PDF compliance certificate |

### ML Service (`/ml`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/prepare` | Clean, normalize, split, SMOTE |
| POST | `/train` | Train model and return metrics |
| POST | `/explain` | Compute ablation-based feature importance |
| POST | `/fairness` | Subgroup bias analysis |
| POST | `/certificate` | Generate PDF certificate |
| GET | `/health` | Health check |