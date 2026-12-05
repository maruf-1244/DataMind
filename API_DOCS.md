# DataMind API Reference

Base URL: `/api`  
Interactive OpenAPI / Swagger Docs: `GET /docs`

All protected routes require `Authorization: Bearer <JWT>` in the request header. Dataset-owned endpoints enforce strict ownership isolation (`404 Not Found` if the resource does not belong to the authenticated user). Admin endpoints enforce `role === "admin"` (`403 Forbidden` for regular users). Disabled user accounts receive `403 Forbidden`.

---

## 1. Health & Authentication

| Method | Path | Auth | Rate Limit | Description |
|---|---|---|---|---|
| `GET` | `/api/health` | Public | — | Returns service status, environment, version, and UTC timestamp |
| `POST` | `/api/auth/register` | Public | `5/minute` | Registers a new user (`email`, `name`, `password`) and writes `register` audit log |
| `POST` | `/api/auth/login` | Public | `5/minute` | Authenticates user, blocks disabled accounts (`403`), returns JWT bearer token |
| `GET` | `/api/auth/me` | Bearer | — | Returns current user profile (`id`, `email`, `name`, `role`, `is_active`, `created_at`) |
| `PATCH` | `/api/auth/me` | Bearer | — | Updates authenticated user's display name |

---

## 2. Datasets, Quality & Non-Destructive Cleaning

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/api/datasets` | Bearer | Uploads `.csv` or `.xlsx` (capped at `10 MB`, `413` if exceeded); parses schema metadata |
| `GET` | `/api/datasets` | Bearer | Lists datasets owned by caller (`has_cleaned` indicator included) |
| `GET` | `/api/datasets/{id}` | Owner (`404`) | Returns dataset metadata and column schema |
| `GET` | `/api/datasets/{id}/preview` | Owner (`404`) | Paginated preview (`page >= 1`, `page_size <= 200`, `version=original\|cleaned`) |
| `GET` | `/api/datasets/{id}/quality` | Owner (`404`) | Computes quality score, missing cells, duplicates, and format alerts |
| `POST` | `/api/datasets/{id}/clean/preview` | Owner (`404`) | Previews cleaning operations (`before`/`after` stats and row diffs) without saving |
| `POST` | `/api/datasets/{id}/clean` | Owner (`404`) | Saves a separate `CleanedDataset` copy (original raw file unchanged); invalidates EDA cache |
| `GET` | `/api/datasets/{id}/history` | Owner (`404`) | Returns applied cleaning operations history |
| `DELETE` | `/api/datasets/{id}` | Owner (`404`) | Cascade-deletes dataset, cleaned copy, dashboards, ML runs, chats, and reports; logs `delete_dataset` |

---

## 3. Exploratory Data Analysis (EDA) & Charts

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/api/datasets/{id}/eda` | Owner (`404`) | Computes (or returns cached) descriptive stats, categorical summaries, correlations, histograms, IQR outliers, and datetime trends |
| `POST` | `/api/datasets/{id}/chart-data` | Owner (`404`) | Generates aggregated or sampled chart series (`bar`, `line`, `pie`, `donut`, `scatter`, `histogram`; `limit <= 2000`) |

---

## 4. Dashboards

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/api/datasets/{id}/dashboard/auto` | Owner (`404`) | Auto-generates sensible KPI cards and 2–4 charts from column types |
| `POST` | `/api/dashboards` | Owner (`404`) | Creates and saves a dashboard linked to an owned dataset |
| `GET` | `/api/dashboards` | Bearer | Lists dashboards owned by caller |
| `GET` | `/api/dashboards/{id}` | Owner (`404`) | Returns dashboard definition and widget/filter config |
| `PATCH` | `/api/dashboards/{id}` | Owner (`404`) | Renames dashboard or updates widget/filter config |
| `DELETE` | `/api/dashboards/{id}` | Owner (`404`) | Deletes a saved dashboard |
| `POST` | `/api/dashboards/{id}/evaluate` | Owner (`404`) | Evaluates KPI cards and chart widgets with active global filters |

---

## 5. Bilingual AI Assistant & Insights

| Method | Path | Auth | Rate Limit | Description |
|---|---|---|---|---|
| `POST` | `/api/datasets/{id}/ask` | Owner (`404`) | `20/minute` | LangGraph agent selects deterministic Pandas tool, executes query, and explains in English or Bangla |
| `GET` | `/api/datasets/{id}/chat/history` | Owner (`404`) | — | Retrieves stored conversation history (`ChatMessage`) for dataset |
| `POST` | `/api/datasets/{id}/insights` | Owner (`404`) | `20/minute` | Generates plain-language insights from computed statistics with disclaimer |

---

## 6. Machine Learning Workflows

| Method | Path | Auth | Rate Limit | Description |
|---|---|---|---|---|
| `POST` | `/api/datasets/{id}/ml/check` | Owner (`404`) | — | Checks suitability (`classification`, `regression`, `clustering`, `forecasting`) and returns blockers/warnings |
| `POST` | `/api/datasets/{id}/ml/run` | Owner (`404`) | `30/minute` | Launches background scikit-learn/statsmodels training (`202 Accepted`) with `random_state=42` |
| `GET` | `/api/datasets/{id}/ml/runs` | Owner (`404`) | — | Lists past ML model runs for the dataset |
| `GET` | `/api/datasets/{id}/ml/runs/{run_id}` | Owner (`404`) | — | Polls run status (`pending`, `running`, `completed`, `failed`), metrics, and chart payloads |
| `POST` | `/api/datasets/{id}/ml/runs/{run_id}/explain` | Owner (`404`) | `20/minute` | Generates plain-language explanation of completed model metrics with disclaimer |

---

## 7. Report Exports

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/api/datasets/{id}/report` | Owner (`404`) | Exports `format=pdf\|xlsx` with optional `sections=...`; records `Report` entry |
| `GET` | `/api/reports` | Bearer | Lists previously generated reports owned by caller |
| `DELETE` | `/api/reports/{report_id}` | Owner (`404`) | Deletes a report history entry |

---

## 8. Analysis History, Privacy & Admin

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/api/history` | Bearer | Unified timeline of user's datasets, dashboards, ML runs, reports, and chat activity |
| `DELETE` | `/api/privacy/my-data` | Bearer | Permanently erases all user datasets, cleaned versions, dashboards, ML runs, chats, and reports (`delete_account=false\|true`) |
| `GET` | `/api/admin/stats` | Admin (`403`) | Returns platform totals (users, active/disabled, datasets, cleaned copies, dashboards, ML runs, reports) |
| `GET` | `/api/admin/users` | Admin (`403`) | Lists all registered users with status and usage counts |
| `PATCH` | `/api/admin/users/{user_id}/disable` | Admin (`403`) | Disables a user account (prevents login and API access); logs `admin_disable_user` |
| `PATCH` | `/api/admin/users/{user_id}/enable` | Admin (`403`) | Re-enables a disabled user account; logs `admin_enable_user` |
| `GET` | `/api/admin/audit-logs` | Admin (`403`) | Lists sanitized audit events (`action` filter, `limit <= 500`) |
