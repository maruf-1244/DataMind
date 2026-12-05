# DataMind User Manual

Welcome to **DataMind** — your no-code AI analytics, dashboarding, machine learning, and reporting workspace.

---

## 1. Account Registration & Sign In

1. Open the DataMind landing page and click **Get Started Free** (or **Sign In** if you already have an account).
2. Enter your full name, email address, and a password (at least 8 characters with at least one letter and one number).
3. Switch between **English** and **বাংলা** at any time using the language toggle in the top navigation bar.

> `[Screenshot: Landing Page & Sign-In Screen]`

---

## 2. Uploading Datasets

1. Navigate to **Datasets** from the left sidebar.
2. Drag and drop a `.csv` or `.xlsx` file (maximum **10 MB**) onto the upload area, or click **Select File**.
3. DataMind automatically detects column types (`numeric`, `categorical`, `datetime`, `boolean`, `text`) and displays a paginated **Data Preview**.

> `[Screenshot: Datasets Upload Dropzone & Paginated Preview]`

---

## 3. Data Quality & Non-Destructive Cleaning

1. Open a dataset and switch to the **Data Quality** tab to inspect your **Quality Health Score (0–100)**, missing cells, duplicate rows, and column-level format alerts.
2. Open the **Clean Data** tab to queue cleaning operations:
   - Remove duplicate rows
   - Fill missing values (mean, median, mode, custom value, or drop rows)
   - Trim whitespace and standardize text casing
   - Convert numeric/date strings
3. Click **Preview Changes** to inspect a before/after diff, then click **Apply & Save Cleaned Copy**.
4. Your **Original Data** is never overwritten; toggle between **Original Data** and **Cleaned Copy** at the top of the dataset view.

> `[Screenshot: Data Quality Table & Cleaning Diff Preview Modal]`

---

## 4. Exploratory Data Analysis (EDA) & Chart Studio

1. Open the **EDA Studio** tab to browse:
   - **Summary**: Count, mean, std, min, quartiles, max, skewness, and top category frequencies.
   - **Distributions**: Interactive histograms for numeric columns.
   - **Correlations**: Pearson correlation heatmap (requires 2+ numeric columns).
   - **Outliers**: IQR-based outlier counts and bounds.
   - **Trends**: Daily and monthly aggregations when a datetime column exists.
2. Open the **Chart Studio** tab to build custom Bar, Line, Pie/Donut, Histogram, or Scatter charts with sum/mean/count aggregations.

> `[Screenshot: EDA Correlation Heatmap & Chart Studio]`

---

## 5. Interactive Executive Dashboards

1. Go to **Dashboards** in the sidebar and click **Create Dashboard**, or click **Auto-Generate Dashboard** on any dataset.
2. Customize KPI cards and chart widgets, apply **Global Filters** (category dropdown, numeric range, date range), rename or save your dashboard, and toggle **Presentation Mode** for full-screen reviews.

> `[Screenshot: Executive Dashboard with Global Filters]`

---

## 6. Bilingual AI Assistant & Insights

1. Open **AI Assistant** in the sidebar (or the **AI Assistant** tab inside a dataset).
2. Ask questions in **English** or **বাংলা** (e.g., *"Which category has the highest total sales?"* or *"কোন অঞ্চলে সর্বোচ্চ বিক্রি হয়েছে?"*).
3. Every answer displays the exact **Computed Tool Output** executed via Python/Pandas beside the explanation and renders a chart when helpful.
4. Check the **Insights** tab for automated statistical takeaways (always accompanied by the verification notice: *"AI explanations can contain mistakes"*).

> `[Screenshot: Bilingual AI Assistant Chat & Computed Result Card]`

---

## 7. Machine Learning & Predictions

1. Open **Predictions** in the sidebar (or the **ML & Predictions** tab inside a dataset).
2. Choose an ML task:
   - **Classification** (Logistic Regression, Random Forest)
   - **Regression** (Linear Regression, Random Forest)
   - **Clustering** (K-Means with configurable $k$)
   - **Forecasting** (Linear Trend or Holt-Winters time-series)
3. Review the real-time **Suitability Check Banner** (flags insufficient rows, constant targets, or class imbalance).
4. Click **Train Model**, view evaluation metrics (Accuracy/F1/Confusion Matrix, RMSE/MAE/R², Silhouette, or MAPE) and charts, and click **Explain These Results** for plain-language guidance.

> `[Screenshot: ML Studio Configuration & Confusion Matrix Results]`

---

## 8. Exporting PDF & Excel Reports

1. Go to **Reports** in the sidebar (or click **Export Report** from a dataset page).
2. Select your dataset and check/uncheck sections to include (Summary, Quality, Statistics, Visual Charts, Active Dataset Rows, ML Model Metrics, AI Insights).
3. Click **Download PDF Report** for a formatted report with static charts, or **Download Excel (.xlsx)** for a multi-sheet workbook (`Summary`, `Statistics`, `Quality`, `Cleaned Data`, `Model Metrics`).
4. Re-download or remove past entries from the **Past Generated Reports** table.

> `[Screenshot: Reports & Export Center]`

---

## 9. History, Privacy ("Delete My Data") & Admin Console

1. Open **History & Privacy** in the sidebar to browse your uploaded datasets, dashboards, ML runs, assistant sessions, and reports with timestamps.
2. Use the **Delete My Data** button in the privacy zone to permanently erase all analytical data associated with your account.
3. Platform administrators see an **Admin Console** link in the sidebar to view platform KPIs, enable/disable user accounts, and review the sanitized **Security Audit Log**.

> `[Screenshot: History & Privacy Page and Admin Console]`
