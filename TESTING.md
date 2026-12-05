# DataMind Testing & Verification Matrix

This document maps automated backend tests, AI evaluation benchmarks, and frontend verification checks to DataMind's functional and non-functional requirements.

---

## Running All Checks

```bash
# 1. Backend Full Test Suite (Modules 1-12)
cd backend
python -m pytest tests/ -v

# 2. AI Assistant Accuracy Benchmark (20 EN/BN Questions)
cd backend
python evaluation/eval_assistant.py

# 3. Python Syntax Check
cd backend
python -m compileall -q app tests evaluation scripts

# 4. Frontend TypeScript, ESLint & Production Build
cd frontend
npx tsc --noEmit
npm run lint
npm run build
```

---

## Test Suite Mapping to Requirements

| Requirement ID | Requirement Description | Test File | Verified Cases |
|---|---|---|---|
| **FR1 / SRS FR-1, FR-2** | Registration, Login, JWT auth, profile update, validation | `backend/tests/test_auth.py` | Password complexity, duplicate email `409`, invalid login `401`, `/auth/me` update, rate limiting |
| **FR2 / NFR-1** | Health check & deployment readiness | `backend/tests/test_health.py` | `GET /api/health` returns `status=ok` and environment metadata |
| **FR3, FR4 / SRS FR-3, FR-4** | CSV/XLSX upload (<= 10 MB), schema type detection, pagination | `backend/tests/test_datasets.py` | CSV & XLSX upload, sheet selection, duplicate/blank header rejection `422`, paginated preview, `413` size rejection |
| **FR5, FR6 / SRS FR-5 to FR-10** | Quality scoring & non-destructive cleaning | `backend/tests/test_cleaning.py` | Missing/duplicate/format detection, cleaning preview diff, non-destructive `CleanedDataset` persistence, original copy preserved |
| **FR7, FR13 / SRS FR-11, FR-12** | EDA summary, distributions, correlations, outliers, trends, charts | `backend/tests/test_eda.py` | Exact numeric/categorical/correlation/IQR outlier match against independent Pandas checks, trend analysis, unsuitable chart warnings |
| **FR8 / SRS FR-13, FR-14** | Auto-generated & custom dashboards, CRUD, global filters | `backend/tests/test_dashboards.py` | Auto-dashboard generation from column types, CRUD, global filters (`category`, numeric range, date range), ownership checks |
| **FR11, FR12 / SRS FR-19** | Bilingual LangGraph AI assistant (EN/BN) & deterministic Python tools | `backend/tests/test_assistant.py`, `backend/evaluation/eval_assistant.py` | Pure Pandas tool accuracy, zero raw-row leakage, EN/BN responses, chat history persistence, insights disclaimer, **20/20** tool & answer accuracy |
| **FR14, FR15 / SRS FR-15 to FR-18** | ML suitability check, classification, regression, clustering, forecasting, AI explanation | `backend/tests/test_ml.py` | Unsuitable dataset rejection reasons, RandomForest/LogisticRegression classification, LinearRegression regression, KMeans clustering, time-series forecasting, background run status & explanation |
| **FR10 / SRS FR-20** | PDF & Excel report export, history & ownership | `backend/tests/test_reports.py` | PDF structure/headers/decompressed section verification, OpenPyXL sheet & Pandas value match, section filtering, cleaned version preference |
| **SRS FR-21, FR-22, FR-23, NFR-13** | Cascade delete, user history, `Delete my data`, RBAC admin, audit logs | `backend/tests/test_admin_history_privacy.py` | 5-table dataset cascade deletion, history aggregation, `/privacy/my-data`, admin `403` RBAC, user disable blocking login & JWT, redacted audit logs |
| **NFR-Security** | Cross-user isolation (`404`), JWT expiry, upload cap, AI rate limit | `backend/tests/test_security_audit.py` | Two-account `404` audit across every dataset/dashboard/ML/assistant/report route, expired/malformed JWT `401`, `>10MB` `413`, `429` rate limits |
| **NFR-Performance** | 10 MB CSV handling, EDA caching, bounded browser payloads | `backend/tests/test_performance.py` | ~9.5 MB CSV upload, 50-row preview cap, cold vs cached EDA speedup (`<0.25s`), bounded scatter payload (`<=1000` points) |
