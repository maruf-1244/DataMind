# DataMind Deployment Guide

## Prerequisites

- A GitHub account with this repository pushed to a public or private repo
- A [Render](https://render.com) account (free tier is sufficient)
- The `main` branch is clean and passing local tests

---

## Step 1 — Push to GitHub

```bash
git add .
git commit -m "Module 3: add render.yaml and deployment config"
git push origin main
```

Confirm the following files are present in the pushed commit:

| File | Purpose |
|---|---|
| `render.yaml` | Render Blueprint (database + 2 services) |
| `backend/requirements.txt` | Python dependencies |
| `backend/alembic.ini` + `backend/alembic/` | Database migration setup |
| `frontend/package.json` | Node dependencies |
| `frontend/.node-version` | Node 20.18.0 version pin |

---

## Step 2 — Create Blueprint on Render

1. Log in to [dashboard.render.com](https://dashboard.render.com)
2. Click **New** → **Blueprint**
3. Connect your GitHub account if not already connected
4. Select the **DataMind** repository
5. Render detects `render.yaml` automatically
6. Click **Apply** — Render will create:
   - `datamind-db` — free PostgreSQL database
   - `datamind-backend` — Python web service
   - `datamind-frontend` — Node.js web service

> **Note:** The first deploy will partially fail — the frontend cannot build without `NEXT_PUBLIC_API_URL` and the backend CORS will reject the frontend origin. This is expected. Follow Steps 3–4 to complete the bootstrap.

---

## Step 3 — Set Environment Variables

After the Blueprint is applied, the two service URLs are known. Set them now.

### 3a — Note your service URLs

From the Render dashboard, copy:
- **Backend URL:** `https://datamind-backend.onrender.com` (or similar)
- **Frontend URL:** `https://datamind-frontend.onrender.com` (or similar)

### 3b — Set backend `ALLOWED_ORIGINS`

1. Go to **datamind-backend** → **Environment**
2. Find `ALLOWED_ORIGINS` (currently empty)
3. Set value to your frontend URL — e.g. `https://datamind-frontend.onrender.com`
4. Click **Save Changes**

### 3c — Set frontend `NEXT_PUBLIC_API_URL`

1. Go to **datamind-frontend** → **Environment**
2. Find `NEXT_PUBLIC_API_URL` (currently empty)
3. Set value to your backend URL — e.g. `https://datamind-backend.onrender.com`
4. Click **Save Changes**

### 3d — Set `GEMINI_API_KEY` (optional for now)

1. Go to **datamind-backend** → **Environment**
2. Set `GEMINI_API_KEY` to your Google AI Studio key
3. Click **Save Changes**

---

## Step 4 — Trigger Redeployments

Both services need a fresh deploy to pick up the new environment variables.

1. Go to **datamind-frontend** → **Deploys** → **Deploy latest commit**
2. Go to **datamind-backend** → **Deploys** → **Deploy latest commit**
3. Wait for both to show **Live** status (3–5 minutes each)

> The backend start command runs `alembic upgrade head` automatically before the server starts, so the database schema is always current.

---

## Step 5 — Verify the Backend Health Endpoint

Open in your browser or run with curl:

```bash
curl https://datamind-backend.onrender.com/api/health
```

Expected response:

```json
{
  "status": "ok",
  "project": "DataMind",
  "environment": "production"
}
```

Also verify Swagger UI is accessible at:
```
https://datamind-backend.onrender.com/docs
```

---

## Step 6 — Test Register and Login on the Live Site

1. Open `https://datamind-frontend.onrender.com`
2. Click **Get Started Free** → fill in name, email, and a strong password → submit
3. You should see a success toast and be redirected to `/app/overview`
4. Click the user menu (top right) → **Sign Out**
5. Click **Sign In** → enter your credentials → confirm you reach the dashboard
6. Navigate to **Profile** → update your name → confirm the success toast appears

---

## Environment Variable Reference

### Backend (`datamind-backend`)

| Variable | Required | Source | Description |
|---|---|---|---|
| `DATABASE_URL` | Yes | Auto (Render DB) | PostgreSQL connection string — `postgres://` prefix is normalised automatically |
| `SECRET_KEY` | Yes | Auto (generated) | 32-char random secret for JWT signing — set once, never rotated without logging everyone out |
| `ALLOWED_ORIGINS` | Yes | Manual | Comma-separated list of allowed frontend origins, e.g. `https://datamind-frontend.onrender.com` |
| `GEMINI_API_KEY` | For AI features | Manual | Google AI Studio key for LangGraph/Gemini integration |
| `ENVIRONMENT` | Yes | Blueprint (`production`) | Controls debug mode and logging verbosity |
| `PYTHON_VERSION` | Yes | Blueprint (`3.11.9`) | Pins the Python runtime Render provisions |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Yes | Blueprint (`1440`) | JWT lifetime in minutes (1440 = 24 hours) |

### Frontend (`datamind-frontend`)

| Variable | Required | Source | Description |
|---|---|---|---|
| `NEXT_PUBLIC_API_URL` | Yes | Manual | Full backend URL including scheme — baked into the Next.js bundle at build time |

> **Local development:** Copy `backend/.env.example` to `backend/.env` and `frontend/.env.example` to `frontend/.env.local`. Never commit `.env` or `.env.local` files.

---

## Known Free-Tier Limitations

### Cold Starts
Free Render web services spin down after **15 minutes of inactivity**. The first request after inactivity can take **20–40 seconds** to respond while the container restarts. This affects both the backend and frontend.

**Mitigation:** Accept this for development and early testing. Upgrade to a paid instance ($7/month) to eliminate cold starts before sharing with real users.

### PostgreSQL Expiry
Free Render PostgreSQL databases are **automatically deleted after 90 days**. You will receive email warnings at 60 and 85 days.

**Mitigation:** Before the 90-day mark, export your data:
```bash
pg_dump "$(render db connection-string datamind-db)" > datamind_backup.sql
```
Then create a new free database and re-run migrations.

### RAM and CPU
Each free service has **512 MB RAM** and shared CPU. Large pandas operations on big datasets (e.g. EDA on a 10 MB CSV) may hit the memory limit and cause the process to restart.

**Mitigation:** The 10 MB upload cap in the project rules keeps most operations within limits. Monitor memory in the Render dashboard under **Metrics**.

### Build Hours
Free accounts receive a shared pool of build minutes. Avoid unnecessary commits that trigger rebuilds. Use `[skip ci]` in commit messages to suppress deploys when only editing documentation.

### No Persistent Disk
Free services have no writable filesystem that persists across deploys. This is by design — DataMind stores all uploaded files as PostgreSQL `LargeBinary`, so no disk is needed.

### HTTPS Only
Render provides HTTPS automatically. All URLs in production are `https://`. Do not hardcode `http://` in `NEXT_PUBLIC_API_URL` or `ALLOWED_ORIGINS` for production values.
