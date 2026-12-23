# AMR Dashboard Project — Antimicrobial Resistance in Diabetic Foot Ulcers

By Priyanka Yadav, Analysis Consultant (Life Sciences & Healthcare)

## Business question
Which organisms and resistance patterns should guide empirical antibiotic therapy for diabetic foot ulcer patients?

## Data
Synthetic patient-level dataset modelled on my MSc thesis (96 patients, SSG Hospital Vadodara): Pseudomonas 35%, Klebsiella 23%, multidrug resistance 51.4%.
File: `amr_dashboard_data.csv`

## Power BI build guide (rebuild steps)
1. Get Data → Text/CSV → load `amr_dashboard_data.csv`
2. Clean in Power Query: check types, trim organism names
3. DAX measures: Total Patients = COUNTROWS(Data); MDR % = DIVIDE(CALCULATE(COUNTROWS(Data),Data[resistance]="MDR"),[Total Patients])
4. Visuals: KPI cards (patients, MDR %, male %), bar chart organism share, donut resistance, column age group, slicers sex/organism
5. Publish and screenshot for portfolio/LinkedIn once built

## Insights
- Pseudomonas dominates Gram-negative isolates; S. aureus leads Gram-positive
- Over half of isolates are multidrug-resistant
- Carbapenems / piperacillin-tazobactam and vancomycin / linezolid guide empirical choices

Portfolio: https://priyanka-yadav-portfolio-phi.vercel.app
