# Hospital KPI dashboard — Excel practice project

I built this to answer one simple question: *which department is overloaded, and where would extra capacity help first?*

> Please note: this is practice data I made up (12 months × 5 departments = 60 rows). It is not from any real hospital.

![Hospital KPI visual dashboard — KPI cards, patient volume by department, monthly trend, workload-share donut, turnaround and positivity charts, and manager insights](https://priyanka-yadav-portfolio-phi.vercel.app/hospital-kpi-dashboard/dashboard.jpg)

## The main numbers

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

I weighted turnaround and positivity by patient numbers, so a busy month counts more than a quiet one. A plain average would treat March and July the same, which did not seem right.

1. **Pathology is the busiest and slowest:** most patients (22.5% of the total) and 18.9 hours turnaround against 15.3 overall. If I could add capacity in one place, it would be there.
2. **Radiology has the highest positivity (25.3%)** but normal turnaround (14.0 hrs). That looks like a different kind of patient coming in, not a speed problem.
3. **March is much busier than July** (69% more patients). Planning staff on the yearly average would leave March short.

## Files

- Visual dashboard — shown above (KPI cards, bar, line, donut and insight panel)
- [Download the Excel workbook](https://priyanka-yadav-portfolio-phi.vercel.app/hospital-kpi-dashboard/excel_dashboard.xlsx) — Dashboard sheet with KPI table and charts, Monthly trend sheet, and the full Data sheet with filters
- `hospital_kpi.csv` — source dataset in this folder (month, department, patients, turnaround_hours, positivity_pct)

## If I rebuild this in Power BI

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

## How the Excel file works

- A PivotTable from the Data sheet: departments in rows, patient totals as values. For turnaround and positivity I used `SUMPRODUCT` so busy months are not under-counted.
- A KPI table with workload-share formulas, bar charts for volume and turnaround, and a line chart for the monthly trend (see the [Excel workbook](https://priyanka-yadav-portfolio-phi.vercel.app/hospital-kpi-dashboard/excel_dashboard.xlsx)).

## How I would explain this in an interview

- Why I weighted the averages by patient numbers instead of taking a simple average.
- How the charts separate two different problems: Pathology has too much volume and slow turnaround, while Radiology just has more positive results with normal turnaround.
- What I would add with real hospital data: a target line for turnaround time, a break-down by test type, and a flag when a department goes past its target.
