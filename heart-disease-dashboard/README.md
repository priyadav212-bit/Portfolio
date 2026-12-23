# Heart Disease dashboard — UCI Cleveland data

An Excel practice project by me, Priyanka Yadav, using a public UCI dataset.

![Heart Disease visual dashboard — KPI cards, prevalence by chest-pain type and age group, mean clinical values, diagnosis donut](https://priyanka-yadav-portfolio-phi.vercel.app/heart-disease-dashboard/dashboard.jpg)

## What I wanted to answer
Which clinical factors show up most in patients with heart disease in this dataset, and how would I explain that pattern to someone who is not a clinician?

## Where the data came from
- **Source:** UCI Machine Learning Repository — [Heart Disease dataset](https://archive.ics.uci.edu/dataset/45/heart+disease), Cleveland subset.
- **Size:** 303 patients, 13 clinical features + target (`num` 0–4; binarised here as disease present when `num > 0`).
- **Files:** `heart_disease_cleveland.csv` in this folder (cleaned, labelled); [download the Excel workbook](https://priyanka-yadav-portfolio-phi.vercel.app/heart-disease-dashboard/excel_dashboard.xlsx) (Dashboard + Data + README sheets); visual dashboard shown above.
- This is real public research data, not made-up data. But it is old (1980s), from one centre, and these were referred patients — so I would not treat the percentages as general population risk.

## Cleaning and calculations
- Where the file had `?`, I treated it as missing (`ca`: 4 missing, `thal`: 2 missing) and left it blank instead of guessing a value.
- I added plain labels for sex, chest-pain type, age group and diagnosis so the charts are readable.
- Excel KPIs are live formulas (`COUNTA`, `SUM`, `AVERAGE`, `COUNTIF`/`COUNTIFS`) linked to the Data sheet, with native bar and line charts.
- Power BI rebuild: import the CSV; DAX — `Patients = COUNTROWS(Data)`, `Cases = SUM(Data[heart_disease])`, `Prevalence = DIVIDE([Cases],[Patients])`; slicers on chest-pain type, age group and sex.

## What I found
- 139 of 303 patients (45.9%) had disease present; mean age 54.4 years.
- **Asymptomatic chest pain is the strongest signal:** 72.9% prevalence (105/144), vs atypical angina 18.0%, non-anginal 20.9%, typical angina 30.4%.
- Prevalence rises with age: 26.7% (<40) → 30.6% (40–49) → 48.0% (50–59) → 60.5% (60–69); 70+ is 40.0% but only n=10.
- Exercise-induced angina: 76.8% prevalence vs 30.9% without.
- Disease group has lower mean maximum heart rate (139 vs 158 bpm), higher ST depression (1.6 vs 0.6), slightly higher cholesterol (252 vs 243 mg/dL) and resting BP (135 vs 129 mm Hg).
- Male prevalence 55.3% (114/206) vs female 25.8% (25/97) in this referred cohort.

## How I would explain this in an interview
1. I started with a question, not a chart: which factors go with heart disease in these 303 patients?
2. For missing values I left blanks rather than deleting patients or inventing numbers.
3. Every KPI in the Excel file is a formula linked to the data, so the dashboard updates if the data changes.
4. The finding that surprised me: patients with no chest pain symptoms had the highest disease rate here (72.9%). No symptoms did not mean low risk in this group.
5. The limit I would state clearly: 303 referred patients, one centre, decades ago. This shows association, not cause, and it is not a diagnostic tool.
6. If I took it further, I would want newer data from more than one hospital, and I would check the results separately for men and women and for each age group.

## Other UCI datasets I looked at
Diabetes 130-US Hospitals (101,766 encounters, readmission), CDC Diabetes Health Indicators, Chronic Kidney Disease (400 rows), Heart Failure Clinical Records (299 rows), ILPD Indian Liver Patient (583 rows). I picked the Cleveland heart disease data first because 303 rows is small enough to check properly in Excel, and the columns — symptoms, blood pressure, cholesterol, ECG and exercise test — are things I understand from my background.
