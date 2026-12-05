# DataMind

DataMind is an AI-powered analytics, dashboarding, machine learning, and reporting platform for non-technical users. Upload CSV or Excel files (up to 10 MB) to run automated quality scoring, non-destructive data cleaning, exploratory data analysis (EDA), interactive executive dashboards, deterministic bilingual (English & বাংলা) AI querying via LangGraph, scikit-learn/statsmodels ML workflows, and formatted PDF/Excel report exports.

---

## Architecture Overview

```
+-------------------------------------------------------------------------+
|                    Next.js 14 Frontend (App Router)                     |
|  Landing | Auth | Overview | Datasets | Dashboards | Assistant | ML     |
|  Reports | History & Privacy | Admin Console | Bilingual UI (EN / BN)   |
+-------------------------------------------------------------------------+
                                    | HTTPS + Bearer JWT
                                    v
+-------------------------------------------------------------------------+
|                       FastAPI Backend (/api)                            |
|  Routers: auth, datasets, dashboards, assistant, ml, reports,           |
|           history, admin, health                                        |
|  Services: Pandas Quality & Cleaning | Cached EDA Engine |              |
|            LangGraph + Gemini/Fallback Tools | Scikit-Learn/Statsmodels |
|            ReportLab + Matplotlib + OpenPyXL | Audit & Cascade Service  |
+-------------------------------------------------------------------------+
                                    | SQLAlchemy ORM + Alembic
                                    v
+-------------------------------------------------------------------------+
|                  PostgreSQL (Prod) / SQLite (Local Dev)                 |
|  users | datasets | cleaned_datasets | dashboards | chat_messages |     |
|  model_runs | reports | audit_logs                                      |
+-------------------------------------------------------------------------+
```

---

## Project Structure

```text
Data Mind/
├── backend/
│   ├── alembic/
│   │   ├── versions/
│   │   │   ├── 0001_create_users.py
│   │   │   ├── 0002_create_datasets.py
│   │   │   ├── 0003_create_cleaned_datasets.py
│   │   │   ├── 0004_create_dashboards.py
│   │   │   ├── 0005_create_chat_messages.py
│   │   │   ├── 0006_create_model_runs.py
│   │   │   ├── 0007_create_reports.py
│   │   │   └── 0008_user_active_and_audit_logs.py
│   │   └── env.py
│   ├── app/
│   │   ├── core/               # config.py, dependencies.py, security.py
│   │   ├── db/                 # base.py, session.py
│   │   ├── models/             # user, dataset, dashboard, chat_message, model_run, report, audit_log
│   │   ├── routers/            # api, health, auth, datasets, dashboards, assistant, ml, reports, history, admin
│   │   ├── schemas/            # Pydantic request/response contracts
│   │   ├── services/           # auth, dataset, quality, cleaning, eda, dashboard, assistant_tools, assistant_graph, ml, report, audit
│   │   └── main.py
│   ├── evaluation/             # benchmark_dataset.csv, benchmark_questions.json, eval_assistant.py
│   ├── scripts/                # create_admin.py
│   ├── tests/                  # Pytest suites across Modules 1–12
│   ├── alembic.ini
│   ├── pytest.ini
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   │   ├── (app)/          # overview, datasets/[id], dashboards/[id], assistant, predictions, reports, history, profile, admin
│   │   │   ├── login/
│   │   │   ├── register/
│   │   │   └── page.tsx        # Enterprise SaaS Landing Page
│   │   ├── components/         # layout, ui, cleaning, eda, dashboards, assistant, ml, datasets
│   │   ├── context/            # AuthContext, LanguageContext, ToastContext
│   │   ├── lib/                # api, datasets-api, eda-api, dashboards-api, assistant-api, ml-api, reports-api, history-api, admin-api, i18n
│   │   └── types/              # TypeScript interfaces per domain
│   ├── .eslintrc.json
│   ├── next.config.mjs
│   └── package.json
├── API_DOCS.md
├── USER_MANUAL.md
├── TESTING.md
├── DEPLOYMENT.md
├── render.yaml
└── README.md
```

---

## Local Setup

### 1. Backend Setup

Prerequisites: Python 3.11+.

```bash
cd backend
python -m venv venv
# Windows: venv\Scripts\activate
# Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
alembic upgrade head
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### 2. Frontend Setup

Prerequisites: Node.js 20+ and npm.

```bash
cd frontend
cp .env.example .env.local
npm install
npm run dev
```

Open `http://localhost:3000` (API Swagger docs at `http://localhost:8000/docs`).

---

## Environment Variables

### Backend (`backend/.env`)

| Variable | Default | Description |
|---|---|---|
| `PROJECT_NAME` | `DataMind` | Application name shown in API responses |
| `ENVIRONMENT` | `development` | `development` or `production` |
| `DATABASE_URL` | `postgresql+psycopg2://...` | PostgreSQL connection string (`postgres://` normalized automatically) |
| `SECRET_KEY` | *(dev fallback)* | JWT signing secret — **change in production** |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `1440` | JWT expiration lifetime in minutes |
| `ALLOWED_ORIGINS` | `http://localhost:3000` | Comma-separated CORS allowed origins |
| `HOST` | `0.0.0.0` | Uvicorn bind host |
| `PORT` | `8000` | Uvicorn bind port |
| `GEMINI_API_KEY` | *(empty)* | Google AI Studio key for Gemini/LangGraph (app falls back cleanly if unset) |

### Frontend (`frontend/.env.local`)

| Variable | Default | Description |
|---|---|---|
| `NEXT_PUBLIC_API_URL` | `http://localhost:8000` | Backend base URL |

---

## Documentation

- **[API_DOCS.md](./API_DOCS.md)** — Complete REST API summary, auth rules, and rate limits
- **[USER_MANUAL.md](./USER_MANUAL.md)** — End-user guide with screenshot placeholders
- **[TESTING.md](./TESTING.md)** — Automated test & benchmark mapping to requirements
- **[DEPLOYMENT.md](./DEPLOYMENT.md)** — Render Blueprint deployment guide

---

## Data Privacy, Cascade Deletion & Audit Policy

1. **Non-Destructive Raw Data Preservation**:
   - Uploaded CSV/Excel files are stored immutably in `datasets`. Cleaning operations write a separate `cleaned_datasets` copy without altering original raw bytes.
2. **Dataset Cascade Deletion Policy (`DELETE /api/datasets/{id}`)**:
   - Deleting a dataset atomically removes all dependent records across `cleaned_datasets`, `dashboards`, `model_runs`, `chat_messages`, and `reports`.
3. **User Self-Service Data Erasure (`DELETE /api/privacy/my-data`)**:
   - Users can permanently delete all of their datasets, cleaned copies, dashboards, ML runs, assistant chats, and generated report logs from **History & Privacy**.
4. **Audit Logging & Strict Redaction (`audit_logs`)**:
   - Events (`register`, `login`, `login_failed`, `login_blocked_disabled`, `delete_dataset`, `delete_my_data`, `admin_disable_user`, `admin_enable_user`) are recorded with timestamps and actor identifiers.
   - Audit logs **never** store passwords, password hashes, JWT tokens, or raw dataset rows.
5. **Creating the First Administrator**:
   ```bash
   cd backend
   python scripts/create_admin.py --email admin@example.com --name "Platform Admin" --password "YourStrongPassword1"
   ```

---

## Requirement Coverage Table

| Requirement | Status | Implementation Location |
|---|---|---|
| **FR1 — Registration, Login, JWT, Profile** | **Yes** | `backend/app/routers/auth.py`, `backend/app/services/auth_service.py`, `frontend/src/app/login/page.tsx`, `frontend/src/app/register/page.tsx`, `frontend/src/app/(app)/profile/page.tsx` |
| **FR2 — Health Check & Deployment Config** | **Yes** | `backend/app/routers/health.py`, `render.yaml`, `DEPLOYMENT.md` |
| **FR3 — Dataset Upload & Validation (<=10 MB CSV/XLSX)** | **Yes** | `backend/app/routers/datasets.py`, `backend/app/services/dataset_service.py`, `frontend/src/components/datasets/UploadDropzone.tsx` |
| **FR4 — Schema Detection & Paginated Preview** | **Yes** | `backend/app/services/dataset_service.py`, `frontend/src/app/(app)/datasets/[id]/page.tsx` |
| **FR5 — Automated Data Quality Scoring** | **Yes** | `backend/app/services/quality_service.py`, `frontend/src/components/cleaning/QualityOverviewCard.tsx`, `QualityTable.tsx` |
| **FR6 — Non-Destructive Cleaning & Preview Diff** | **Yes** | `backend/app/services/cleaning_service.py`, `frontend/src/components/cleaning/CleaningWizard.tsx`, `CleaningDiffModal.tsx` |
| **FR7 — Exploratory Data Analysis & Interactive Charts** | **Yes** | `backend/app/services/eda_service.py`, `frontend/src/components/eda/EdaWorkspace.tsx`, `ChartBuilderTab.tsx`, `PlotlyChart.tsx` |
| **FR8 — Auto-Generated & Custom Dashboards + Global Filters** | **Yes** | `backend/app/routers/dashboards.py`, `backend/app/services/dashboard_service.py`, `frontend/src/app/(app)/dashboards/[id]/page.tsx` |
| **FR9 — Bilingual UI (English & বাংলা)** | **Yes** | `frontend/src/lib/i18n.ts`, `frontend/src/context/LanguageContext.tsx`, `frontend/src/components/layout/TopBar.tsx` |
| **FR10 — Report Export (PDF with Charts & Multi-Sheet Excel)** | **Yes** | `backend/app/routers/reports.py`, `backend/app/services/report_service.py`, `frontend/src/app/(app)/reports/page.tsx` |
| **FR11 — Bilingual AI Assistant (LangGraph + Pure Pandas Tools)** | **Yes** | `backend/app/routers/assistant.py`, `backend/app/services/assistant_graph.py`, `assistant_tools.py`, `frontend/src/components/assistant/DatasetChatTab.tsx`, `frontend/src/app/(app)/assistant/page.tsx` |
| **FR12 — Plain-Language Automated Insights + Disclaimer** | **Yes** | `backend/app/routers/assistant.py` (`/insights`), `frontend/src/components/assistant/DatasetInsightsTab.tsx` |
| **FR13 — Datetime Trend Analysis** | **Yes** | `backend/app/services/eda_service.py`, `frontend/src/components/eda/TrendsTab.tsx` |
| **FR14 — ML Suitability Checks & Pipeline Preprocessing** | **Yes** | `backend/app/services/ml_service.py`, `frontend/src/components/ml/MLSuitabilityBanner.tsx` |
| **FR15 — Classification, Regression, Clustering, Forecasting & Explainability** | **Yes** | `backend/app/routers/ml.py`, `backend/app/services/ml_service.py`, `frontend/src/app/(app)/predictions/page.tsx`, `frontend/src/components/ml/MLResultsView.tsx` |
| **SRS FR-21 — User Analysis History Timeline** | **Yes** | `backend/app/routers/history.py` (`/api/history`), `frontend/src/app/(app)/history/page.tsx` |
| **SRS FR-22 — Admin Dashboard, User Enable/Disable & Platform Stats** | **Yes** | `backend/app/routers/admin.py`, `backend/scripts/create_admin.py`, `frontend/src/app/(app)/admin/page.tsx` |
| **SRS FR-23 / NFR-13 — Cascade Deletion, Privacy Erasure & Redacted Audit Logs** | **Yes** | `backend/app/services/audit_service.py`, `backend/app/routers/datasets.py`, `backend/app/routers/history.py` (`/api/privacy/my-data`) |
