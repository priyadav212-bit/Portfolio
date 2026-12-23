# Heart Disease Risk Dashboard — UCI Cleveland

End-to-end Excel / Power BI healthcare analytics project by Priyanka Yadav.

![Heart Disease visual dashboard — KPI cards, prevalence by chest-pain type and age group, mean clinical values, diagnosis donut](https://priyanka-yadav-portfolio-phi.vercel.app/heart-disease-dashboard/dashboard.jpg)

## Problem statement
Which clinical factors are most associated with angiographic heart disease, and how would a healthcare analyst present that risk pattern to a non-clinical manager?

## Dataset (labelled source)
- **Source:** UCI Machine Learning Repository — [Heart Disease dataset](https://archive.ics.uci.edu/dataset/45/heart+disease), Cleveland subset.
- **Size:** 303 patients, 13 clinical features + target (`num` 0–4; binarised here as disease present when `num > 0`).
- **Files:** `heart_disease_cleveland.csv` (cleaned, labelled), `excel_dashboard.xlsx` (Dashboard + Data + README, downloadable from the live portfolio), `dashboard.jpg` (visual dashboard).
- This is a real public research dataset, not synthetic data. It is old (1980s), single-centre and referral-based.

## Cleaning & measures
- `?` treated as missing: `ca` 4 missing, `thal` 2 missing — kept blank, not imputed.
- Added readable labels: sex, chest-pain type, age group, diagnosis.
- Excel KPIs are live formulas (`COUNTA`, `SUM`, `AVERAGE`, `COUNTIF`/`COUNTIFS`) linked to the Data sheet, with native bar and line charts.
- Power BI rebuild: import the CSV; DAX — `Patients = COUNTROWS(Data)`, `Cases = SUM(Data[heart_disease])`, `Prevalence = DIVIDE([Cases],[Patients])`; slicers on chest-pain type, age group and sex.

## Findings (computed from the data)
- 139 of 303 patients (45.9%) had disease present; mean age 54.4 years.
- **Asymptomatic chest pain is the strongest signal:** 72.9% prevalence (105/144), vs atypical angina 18.0%, non-anginal 20.9%, typical angina 30.4%.
- Prevalence rises with age: 26.7% (<40) → 30.6% (40–49) → 48.0% (50–59) → 60.5% (60–69); 70+ is 40.0% but only n=10.
- Exercise-induced angina: 76.8% prevalence vs 30.9% without.
- Disease group has lower mean maximum heart rate (139 vs 158 bpm), higher ST depression (1.6 vs 0.6), slightly higher cholesterol (252 vs 243 mg/dL) and resting BP (135 vs 129 mm Hg).
- Male prevalence 55.3% (114/206) vs female 25.8% (25/97) in this referred cohort.

## Interview talking points
1. **Question first:** I framed it as risk stratification for managers, not diagnosis.
2. **Cleaning:** handled `?` missing values honestly instead of deleting rows or inventing values.
3. **Excel proof:** every KPI is a formula, so filtering/replacing data updates the dashboard; charts are native Excel charts.
4. **Insight:** absence of chest pain did not mean low risk here — asymptomatic patients were the highest-prevalence group, which changes how you would triage follow-up.
5. **Limitation:** 303 referred patients from one centre decades ago; associations are not causal, prevalence is not population risk, and this is not a diagnostic model.
6. **Next step:** validate on a larger, current, multi-centre cohort; add calibration/fairness checks by sex and age before any screening use.

## Other UCI healthcare datasets considered
Diabetes 130-US Hospitals (101,766 encounters, readmission), CDC Diabetes Health Indicators, Chronic Kidney Disease (400 rows), Heart Failure Clinical Records (299 rows), ILPD Indian Liver Patient (583 rows). Heart Disease Cleveland was chosen first because it is a trending benchmark, small enough to audit end-to-end in Excel, and clinically rich (symptoms, vitals, ECG/exercise test).
