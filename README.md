# Anomaly Detection System with Explainable AI

An intelligent decision-support platform for identifying, explaining, validating, and reviewing statistically unusual records in public administrative datasets.

The system combines statistical anomaly detection, hierarchy-aware peer-group baselines, forensic tests, explainability, grounded validation, experiment tracking, and role-based human review. It is designed for datasets such as Census, MGNREGA, and election records.

> Anomalies indicate statistically unusual patterns that require human review. They do not prove misconduct or fraud.

## Highlights

- Dataset upload, profiling, schema mapping, and feature engineering
- Point, temporal, peer-group, and multivariate anomaly detection
- Conformal calibration, p-value fusion, and priority scoring
- Benford, last-digit, digit-heaping, turnout, and vote-share forensics
- SHAP-based explanations, stability analysis, and counterfactual records
- Multi-agent validation with statistical, forensic, domain, and claim-verifier evidence
- Human review queue and adaptive detector-weight configuration
- Reproducible benchmark and synthetic experiment lab
- Hash-chained audit logging and role-based access control
- Dark/light responsive interface for desktop and mobile

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 18, React Router, Tailwind CSS, Webpack, Axios, Recharts, Lucide React |
| Backend | Node.js, Express, Mongoose, MongoDB, JWT, bcrypt, Multer, Helmet |
| ML service | Python 3, FastAPI, pandas, NumPy, SciPy, scikit-learn, SHAP, pytest |
| Deployment | Docker, Docker Compose, Nginx |

## Architecture

```text
React Frontend
      |
      | REST API
      v
Express / Node.js Backend ---- MongoDB
      |
      | Internal HTTP API
      v
FastAPI ML Microservice
```

The browser communicates only with the Node.js backend. Heavy analysis runs in the Python ML service, and the backend stores datasets, jobs, results, explanations, audit events, and review records in MongoDB.

## Data Classification

Every dataset and benchmark must be identified as one of:

- **REAL** - data supplied by the operator
- **SYNTHETIC/DEMO** - generated demonstration data
- **BENCHMARK** - controlled, labeled data for reproducible evaluation

The repository includes synthetic/demo and benchmark datasets under [data/demo](data/demo) and [data/test_samples](data/test_samples).

Benchmark labels are ground truth for generated or test records only. They must not be interpreted as accuracy evidence for unlabeled real-world datasets.

## Roles

| Role | Intended access |
|---|---|
| `ADMIN` | Full platform administration, configuration, processing, review, and reporting |
| `ANALYST` | Upload datasets, run processing/detection, inspect explanations, and generate reports |
| `REVIEWER` | View findings, inspect evidence, and submit human review feedback |

Role-specific backend endpoints are protected with JWT authentication.

## Quick Start with Docker

Prerequisites:

- Docker Desktop or Docker Engine
- Docker Compose

```bash
git clone https://github.com/jadhavkaran6352/Anomaly-Detection-System-with-Explainable-AI.git
cd Anomaly-Detection-System-with-Explainable-AI
docker compose up -d --build
```

Open [http://localhost:3000](http://localhost:3000).

Service ports:

| Service | URL |
|---|---|
| Frontend | http://localhost:3000 |
| Backend API | http://localhost:5000 |
| Backend health | http://localhost:5000/api/health |
| ML health | http://localhost:8000/health |

Stop the stack:

```bash
docker compose down
```

To remove the persistent MongoDB and uploaded-file volumes:

```bash
docker compose down -v
```

## Local Development on Windows

### 1. Install prerequisites

- Node.js 20 or later
- Python 3.10 or later
- MongoDB Community Server
- npm

### 2. Start MongoDB

Ensure MongoDB is running on `127.0.0.1:27017`.

### 3. Configure environment files

```powershell
Copy-Item .env.example .env
Copy-Item backend\.env.example backend\.env
Copy-Item frontend\.env.example frontend\.env
```

The development defaults use:

- MongoDB: `mongodb://127.0.0.1:27017/anomaly_detection`
- Backend: `http://127.0.0.1:5000`
- ML service: `http://127.0.0.1:8000`
- Frontend: `http://localhost:3000`

Never use a development JWT secret or seeded passwords in production.

### 4. Install dependencies

```powershell
cd backend
npm install

cd ..\frontend
npm install

cd ..\ml-service
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 5. Start the services

From the repository root, the included Windows launcher starts MongoDB, FastAPI, Express, and the frontend:

```powershell
.\start_system.bat
```

Or start each service in a separate terminal:

```powershell
cd ml-service
.venv\Scripts\Activate.ps1
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

```powershell
cd backend
npm run dev
```

```powershell
cd frontend
npm start
```

## Default Development Accounts

| Role | Email | Password |
|---|---|---|
| Admin | `admin@anomalydetection.internal` | `AdminPassword@123` |
| Analyst | `analyst@anomalydetection.internal` | `AnalystPassword@123` |
| Reviewer | `reviewer@anomalydetection.internal` | `ReviewerPassword@123` |

These accounts are for local development only. Replace or disable them before deployment.

The backend also automatically creates missing seed users at startup.

## Load Demo Data

With MongoDB and the backend dependencies available, run:

```powershell
node scripts\load_demo_data.js
```

This loads the repository's synthetic Census, MGNREGA, and Election benchmarks through the normal dataset-upload pipeline and labels them `SYNTHETIC/DEMO`.

## Repository Layout

```text
frontend/src/
  components/       reusable interface components
  pages/            routed application screens
  layouts/          navigation and application shell
  services/         REST API clients
  charts/           data visualizations
backend/src/
  config/           database configuration
  controllers/      HTTP request handlers
  middleware/       auth and error handling
  models/           Mongoose schemas
  routes/           Express routes
  services/         ML, job, audit, and experiment orchestration
  utils/            response and file helpers
ml-service/app/
  api/              FastAPI endpoints
  preprocessing/    profiling and preprocessing
  schema_mapping/   schema inference
  feature_engineering/
  peer_groups/      hierarchy-aware baselines
  anomaly_detection/
  calibration/      conformal and score-fusion logic
  forensics/        statistical forensic tests
  explainability/   attribution and stability logic
  validation/       evidence-based validation agents
  evaluation/       metrics and experiment exports
data/
  demo/             synthetic demonstration datasets
  benchmarks/       benchmark datasets and reports
  test_samples/     paired baseline/anomaly test datasets
tests/
  backend/          Express and integration tests
  ml/               FastAPI and ML unit tests
  frontend/         frontend test assets
```

## Testing

Backend tests:

```powershell
cd backend
npm test
```

ML tests:

```powershell
cd ml-service
pytest -q ..\tests\ml
```

Production frontend build:

```powershell
cd frontend
npm run build
```

Run the smallest relevant test suite while developing, then run the complete suite before finalizing a change.

## API Response Format

Backend success and error responses use the platform-wide structure:

```json
{
  "success": true,
  "message": "Operation completed",
  "data": {},
  "error": null
}
```

## Security and Deployment Notes

- Change `JWT_SECRET` and all development credentials before deployment.
- Keep secrets in environment variables; do not expose them to React.
- Restrict CORS origins and rate limits for production.
- Use HTTPS and a managed MongoDB deployment for real datasets.
- Review file-size, upload, and storage controls before accepting large public datasets.
- Do not use seeded benchmark ground-truth labels to assert accuracy on unrelated real data.
- Human reviewers remain responsible for interpreting statistically unusual patterns.

## License

No license has been added to this repository yet. All rights remain with the repository owner until a license is chosen.
