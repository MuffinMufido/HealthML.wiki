# System Architecture

HealthML follows a layered architecture consisting of four main components.

## Client Layer

The client interface is implemented using **React 18 + Vite**.

Responsibilities:

- domain selection
- dataset upload
- configuration of preprocessing
- visualization of results

## Backend Layer

The backend is implemented using **FastAPI**.

Responsibilities:

- dataset handling
- preprocessing configuration
- model training endpoints
- prediction and evaluation

## ML Engine

The machine learning engine is built using **scikit-learn**.

Models supported:

- KNN
- SVM
- Decision Tree
- Random Forest
- Logistic Regression
- Naive Bayes

## Data & Artifacts

The system stores the following artifacts:

- temporary CSV datasets
- trained model artifacts
- generated PDF reports