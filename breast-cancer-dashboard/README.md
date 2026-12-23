# Breast Cancer Wisconsin Diagnostic — Excel Dashboard (Power BI Build Guide)

By Priyanka Yadav, Analysis Consultant
Dataset: UCI Machine Learning Repository, Breast Cancer Wisconsin (Diagnostic), 569 cases, 30 features, no missing values.
Source: https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic

## Key findings
- Benign: 357 cases (62.7%); Malignant: 212 cases (37.3%)
- Mean radius: benign 12.15 vs malignant 17.46
- Mean texture: benign 17.91 vs malignant 21.60
- Mean area: benign 462.79 vs malignant 978.38
- Malignant nuclei are larger and more irregular — radius, perimeter, area and concave points separate classes strongly.

## Power BI build guide (rebuild steps)
Load wdbc.csv, clean in Power Query, DAX: Malignant % = DIVIDE(CALCULATE(COUNTROWS(Data),Data[diagnosis]="M"),COUNTROWS(Data)); visuals KPI cards, donut diagnosis, bar mean features by diagnosis, scatter radius vs area, slicers.

## Excel dashboard
Excel dashboard file and visual dashboard image are in this project folder. `excel_dashboard.xlsx` contains Dashboard sheet with KPI table and bar chart, plus Data sheet.

![Visual dashboard](dashboard.png)
