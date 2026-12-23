# Breast Cancer Wisconsin — my Excel dashboard

I used the UCI Breast Cancer Wisconsin (Diagnostic) dataset for this practice project.
Dataset: UCI Machine Learning Repository, Breast Cancer Wisconsin (Diagnostic), 569 cases, 30 features, no missing values.
Source: https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic

## What I found
- Benign: 357 cases (62.7%); Malignant: 212 cases (37.3%)
- Mean radius: benign 12.15 vs malignant 17.46
- Mean texture: benign 17.91 vs malignant 21.60
- Mean area: benign 462.79 vs malignant 978.38
- The malignant cells are larger and less regular, so radius, perimeter, area and concave points already separate the two groups quite well.

## If I rebuild this in Power BI
Load wdbc.csv, clean it in Power Query, then DAX: Malignant % = DIVIDE(CALCULATE(COUNTROWS(Data),Data[diagnosis]="M"),COUNTROWS(Data)); visuals KPI cards, donut diagnosis, bar mean features by diagnosis, scatter radius vs area, slicers.

## Excel dashboard
[Download the Excel workbook](https://priyanka-yadav-portfolio-phi.vercel.app/breast-cancer-dashboard/excel_dashboard.xlsx) — it has a Dashboard sheet with the KPI table and bar chart, and a Data sheet with all 569 cases. The dataset CSV (`wdbc.csv`) and an interactive dashboard page (`dashboard.html`) are in this folder.

![Breast Cancer Wisconsin visual dashboard — diagnosis pie chart, mean radius and texture bar chart, radius vs area scatter plot, radius distribution histogram](https://priyanka-yadav-portfolio-phi.vercel.app/breast-cancer-dashboard/dashboard.jpg)
