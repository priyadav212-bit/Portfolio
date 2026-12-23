# Breast Cancer Diagnostic Dashboard

By Priyanka Yadav — Life Sciences & Healthcare Analysis

An interactive diagnostic-analytics dashboard built on the UCI Breast Cancer Wisconsin (Diagnostic) dataset: 569 samples, each described by 30 measurements of cell nuclei. Built for learning and portfolio use; it is not a clinical tool.

**Open the dashboard:** [`dashboard.html`](dashboard.html) — download it and open it in a browser, or view it through GitHub Pages / an HTML preview. It works like a Power BI health-data dashboard, with filters and slicer-style controls.

![Breast Cancer Wisconsin visual dashboard — diagnosis pie chart, mean radius and texture bar chart, radius vs area scatter plot, radius distribution histogram](https://priyanka-yadav-portfolio-phi.vercel.app/breast-cancer-dashboard/dashboard.png)

## What it shows
- **Overview** — diagnosis split (benign 357 / 62.7%, malignant 212 / 37.3%) and samples by tumour size band, filterable by diagnosis and size.
- **What separates the groups** — the most discriminating cell-nucleus features (rank test on all 569 samples) and a two-feature comparison scatter. Malignant nuclei are larger and more irregular: mean radius 17.46 vs 12.15, mean area 978 vs 463.
- **Model performance** — models fitted on 455 samples and scored on 114 held-out samples they had never seen; best model (logistic regression on 6 features, threshold tuned for about 95% sensitivity) shown as a confusion matrix, with permutation feature importance.
- **Threshold explorer** — drag a test cut-off and watch sensitivity trade off against specificity. A single-feature test showed 86.8% sensitivity on the data used to set its threshold but only 81.0% on held-out samples: judge a test on data it has not seen.

## Honest limitations
- The held-out set is small (42 malignant cases), so one missed case moves sensitivity by about 2.4 points.
- The data dates from the 1990s, comes from one source, and has no patient or clinical context.
- The 6 model features were chosen after exploring all the data, so that result is slightly optimistic.
- Validate on an independent, larger dataset before any real-world use.

## Data
- UCI Machine Learning Repository, Breast Cancer Wisconsin (Diagnostic): https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic
- `wdbc.csv` in this folder is the dataset used (569 cases, 30 features, no missing values).

## Skills demonstrated
Healthcare data analysis, KPI/dashboard design, feature comparison, train/test validation, sensitivity–specificity trade-offs, and clear communication of limitations for a non-technical audience. The same analysis can be rebuilt in Power BI (Power Query + DAX) or Excel from `wdbc.csv`.
