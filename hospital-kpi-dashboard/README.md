# Hospital KPI Dashboard — Excel (Power BI Build Guide)

**By Priyanka Yadav, Analysis Consultant**

A healthcare operations dashboard answering one manager's question: *where is patient volume creating turnaround risk, and where should capacity go first?*

> Data note: synthetic practice dataset (12 months × 5 departments = 60 rows), built to demonstrate dashboard design and KPI analysis. It is not data from any real hospital.

![Hospital KPI visual dashboard — KPI cards, patient volume by department, monthly trend, workload-share donut, turnaround and positivity charts, and manager insights](dashboard.png)

## Headline KPIs

- **105,582** total patients across Microbiology, Pathology, Biochemistry, Radiology and Emergency
- **15.3 hrs** average turnaround time (patient-weighted)
- **22.7%** overall positivity rate (patient-weighted)
- **March** is the peak month (10,686 patients); **July** is the trough (6,333)

## Findings

| Department | Patients | Workload share | Avg turnaround (hrs) | Positivity |
|---|---:|---:|---:|---:|
| Microbiology | 19,737 | 18.7% | 12.7 | 22.0% |
| Pathology | 23,712 | 22.5% | 18.9 | 21.7% |
| Biochemistry | 22,972 | 21.8% | 15.9 | 22.7% |
| Radiology | 20,082 | 19.0% | 14.0 | 25.3% |
| Emergency | 19,079 | 18.1% | 14.2 | 22.1% |

Turnaround and positivity are patient-weighted averages, so busy months count more than quiet ones.

1. **Pathology is the bottleneck:** highest volume (22.5% of workload) *and* slowest turnaround (18.9 hrs vs 15.3 overall). Capacity or process improvement there moves the whole hospital's KPI.
2. **Radiology positivity is highest (25.3%)** with mid-range turnaround (14.0 hrs) — a case-mix / referral-pattern question, not a speed problem.
3. **Demand is seasonal:** March volume is 69% higher than July. Rostering to the annual average understaffs the peak and overstaffs the trough.

## Files

- `dashboard.png` — visual dashboard (KPI cards, bar, line, donut and insight panel)
- `excel_dashboard.xlsx` — Excel workbook: Dashboard sheet with KPI table and charts, Monthly trend sheet, and the full Data sheet with filters
- `hospital_kpi.csv` — source dataset (month, department, patients, turnaround_hours, positivity_pct)

## Power BI build guide (rebuild steps)

1. **Get Data → Text/CSV** → load `hospital_kpi.csv`; in Power Query set month/patients to whole number, turnaround/positivity to decimal.
2. Add a department dimension table and a month table; relate both to the fact table (star schema).
3. DAX measures:

```dax
Total Patients = SUM ( hospital_kpi[patients] )

Avg Turnaround Hrs =
DIVIDE (
    SUMX ( hospital_kpi, hospital_kpi[turnaround_hours] * hospital_kpi[patients] ),
    [Total Patients]
)

Positivity % =
DIVIDE (
    SUMX ( hospital_kpi, hospital_kpi[positivity_pct] * hospital_kpi[patients] ),
    [Total Patients]
)

Workload Share % =
DIVIDE ( [Total Patients], CALCULATE ( [Total Patients], ALL ( hospital_kpi[department] ) ) )
```

4. Visuals: KPI cards (total patients, turnaround, positivity), clustered bar (volume by department), line (monthly trend), donut (workload share), bar (turnaround and positivity by department), slicers for department and month.

## Excel build

- PivotTable from the Data sheet: rows = department, values = sum of patients; weighted turnaround/positivity via `SUMPRODUCT` so busy months are not under-counted.
- KPI table with workload-share formulas, bar charts for volume and turnaround, line chart for monthly trend (see `excel_dashboard.xlsx`).

## Interview talking points

- Why patient-weighted averages instead of simple averages for turnaround and positivity.
- How the dashboard separates a *capacity* problem (Pathology: volume + slow TAT) from a *case-mix* signal (Radiology: high positivity, normal TAT).
- What I would add with real data: target/threshold lines for TAT, drill-down by test type, and alerts when a department crosses its TAT target — moving from a passive dashboard to a decision tool.
