# AMR dashboard — antimicrobial resistance in diabetic foot ulcers

This one is close to my own work: it is based on my MSc thesis.

## The question
Which organisms and resistance patterns should doctors keep in mind when they start antibiotics for a diabetic foot ulcer patient, before the culture report comes?

## Data
The patient-level data here is synthetic — I made it to match my thesis results (96 patients, SSG Hospital, Vadodara): Pseudomonas 35%, Klebsiella 23%, multidrug resistance 51.4%. It is not the original patient data.
File: `amr_dashboard_data.csv` in this folder. Illustrated dashboard page: [`dashboard.html`](dashboard.html).

## If I rebuild this in Power BI
1. Get Data → Text/CSV → load `amr_dashboard_data.csv`
2. Clean in Power Query: check types, trim organism names
3. DAX measures: Total Patients = COUNTROWS(Data); MDR % = DIVIDE(CALCULATE(COUNTROWS(Data),Data[resistance]="MDR"),[Total Patients])
4. Visuals: KPI cards (patients, MDR %, male %), bar chart organism share, donut resistance, column age group, slicers sex/organism
5. Once I have built it in Power BI, I will add a screenshot here

## What the thesis showed
- Pseudomonas was the commonest Gram-negative organism; S. aureus was the commonest Gram-positive one
- More than half the isolates were multidrug-resistant
- Carbapenems and piperacillin-tazobactam worked best for Gram-negative organisms; vancomycin and linezolid for Gram-positive ones

Portfolio: https://priyanka-yadav-portfolio-phi.vercel.app
