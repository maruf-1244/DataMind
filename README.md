# DataMind

**An AI-Powered Analytics and Prediction Platform for Businesses**

Course: CSE4104, AI-Based Software Project Development | Section: 7B | Team: CSE4104-7B-T03

Submitted to: Md. Riaz Mahmud, Assistant Professor, Department of Computer Science and Engineering, Northern University of Business and Technology, Khulna.

## Important notice

DataMind supports decisions, it does not replace them. Predictions and AI-generated insights depend on the quality and suitability of the uploaded data, so users should always review the results before acting on them.

## Team

| Name | Student ID | Role |
|---|---|---|
| Maruf Billah (Team Leader) | 11230321244 | Team Leader |
| Turjoy Mondal | 11230321256 | Team Member |
| Kazi Nazmul Hassan | 11230321278 | Team Member |
| Niloy Shoumo Dhar | 11230321236 | Team Member |

## Project description

DataMind is an AI-powered data analytics and prediction platform designed to help individuals, businesses and organizations turn raw data into meaningful insights and informed decisions. It combines data preprocessing, exploratory data analysis, interactive dashboards, machine learning prediction and AI-driven recommendations in one platform.

**Data preparation.** Users upload datasets such as CSV and Excel files. DataMind analyzes the data, identifies missing values, detects duplicate records, handles inconsistent formats and prepares the dataset for further analysis.

**Exploration and dashboards.** After preprocessing, the platform runs Exploratory Data Analysis (EDA) to find patterns, trends, relationships, statistical summaries and correlations. It then generates interactive dashboards with charts, Key Performance Indicators (KPIs), filters and visual reports.

**Machine learning.** Depending on the dataset and the use case, users can run regression, classification, clustering and forecasting.

**AI insights.** An AI assistant explains the findings in simple language, highlights important trends, points out potential issues and gives data-driven recommendations. This makes complex results easier to understand, even for users without technical or statistical knowledge.

The goal of DataMind is to make data analytics smarter, faster, more accessible and more actionable.

## Objectives

1. Build a secure web application with registration, login and private dataset management
2. Accept CSV and Excel files, show a preview and detect column and data types automatically
3. Analyze data quality and clean the data, with a preview of the changes
4. Provide exploratory data analysis and interactive dashboards
5. Answer natural-language questions with an AI assistant that gives insights and chart recommendations
6. Offer basic machine learning: classification, regression, forecasting and clustering, where the dataset is suitable
7. Export results as PDF and Excel reports
8. Deploy, test and document the system

## Features and status

| Feature | Priority | Status |
|---|---|---|
| Registration, login and private accounts | Must | Planned |
| Private dataset management | Must | Planned |
| CSV and Excel upload with preview | Must | Planned |
| Automatic column and data-type detection | Must | Planned |
| Data-quality analysis and cleaning with preview | Must | Planned |
| Exploratory data analysis | Must | Planned |
| Interactive dashboards with KPIs and filters | Must | Planned |
| AI assistant for questions, insights and chart recommendations | Should | Planned |
| Classification and regression | Should | Planned |
| Forecasting and clustering | Could | Planned |
| PDF and Excel report export | Should | Planned |
| Deployment, testing and documentation | Must | Planned |

## Technology stack

| Area | Technology |
|---|---|
| Frontend | Next.js, TypeScript |
| UI styling | Tailwind CSS |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Data processing | Pandas, NumPy |
| Data visualization | Plotly |
| Machine learning | Scikit-learn |
| AI agent framework | LangGraph |
| AI model integration | LLM API |
| Authentication | JWT |
| Version control | Git and GitHub |
| Frontend deployment | Vercel |
| Backend deployment | Render or a similar platform |

## Repository structure

```text
DataMind/
|-- frontend/         Next.js application
|-- backend/          FastAPI application
|-- database/         schema, migrations, seed data
|-- documentation/    proposal, SRS, system design, UI and UX design
|-- design/           wireframes and user flow
`-- README.md
```

## Getting started

Setup commands will be finalized as each module is built.

```bash
# frontend
cd frontend
npm install
npm run dev

# backend
cd backend
python -m venv venv
pip install -r requirements.txt
uvicorn main:app --reload
```

Create a `.env` file in `backend/` and `frontend/` with the database URL, the JWT secret and the LLM API key. Never commit `.env` files.

## Roadmap

| Week | Milestone | Status |
|---|---|---|
| 1 | Team formation and idea | Completed |
| 2 | Proposal | Completed |
| 3 | SRS | Completed |
| 4 | System design | Completed |
| 5 | UI and UX design, development plan | Completed |
| 6 | Backend development | Planned |
| 7 | Frontend development | Planned |
| 8 | AI integration | Planned |
| 9 | Feature completion | Planned |
| 10 | Testing and debugging | Planned |
| 11 | Deployment | Planned |
| 12 | Documentation | Planned |
| 13 | Presentation preparation | Planned |
| 14 | Final presentation and viva | Planned |

## Documentation

- Project Proposal
- Software Requirements Specification (SRS)
- System Design Document
- UI and UX Design and Development Planning

All documents are kept in the `documentation/` folder.

## Branching and contribution

- `main` holds stable, demo-ready code and `dev` is used for integration.
- Every task has its own branch, named `feature/<module>-<name>`.
- Another team member reviews every pull request before it is merged into `dev`.
