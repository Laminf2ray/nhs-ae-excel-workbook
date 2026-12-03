# nhs-ae-excel-workbook
## NHS A&E Type 1 4-hour performance – North West trusts (Nov 2025 – Oct 2026)
Author: Lamin Touray | Built Dec 2026 | Excel 365

## PURPOSE
Compare Type 1 (major ED) 4-hour performance across 18 North West acute trusts and 3 ICBs, and test whether changes are real (SPC) or normal variation.

## Source

NHS England, Monthly A&E Attendances and Emergency Admissions (provider level):

- [A&E Attendances and Emergency Admissions 2025-26](https://www.england.nhs.uk/statistics/statistical-work-areas/ae-waiting-times-and-activity/ae-attendances-and-emergency-admissions-2025-26/) – Nov 2025 to Mar 2026
- [A&E Attendances and Emergency Admissions 2026-27](https://www.england.nhs.uk/statistics/statistical-work-areas/ae-waiting-times-and-activity/ae-attendances-and-emergency-admissions-2026-27/) – Apr 2026 to Oct 2026

Data downloaded 30 Nov 2026. Several months had been revised by NHS England (files marked "revised"); the latest versions were used.

## SHEETS
- **Data** – Power Query combine of 12 files (tblData, 2,325 rows) plus ICB/ShortName XLOOKUPs and Type 1 4-hour %
- **Lookup** – tblLookup: 18 trusts mapped to ICB and short name (list built with FILTER/UNIQUE/SORT)
- **Summary** – ICB and North West performance by month from SUMIFS on summed counts; unweighted average for comparison; COUNTIFS of trusts below target (input cell H2)
- **Pivot** – pivot table with calculated field (4hr % from summed counts) and ICB/Month slicers
- **Ranking** – dynamic top/bottom 5 for a selected month (LET, FILTER, HSTACK, SORTBY, TAKE)
- **SPC** – XmR chart for a selected trust: mean, UCL/LCL (mean ± 2.66 × average moving range), special cause flag, dynamic title
- **Check_RowsPerMonth** – row count per month (validation)

## DATA QUALITY NOTES
- Source files are Excel workbooks with differently named single sheets; the query selects the sheet by position.
- Month derived from the Period column, not file names (file names inconsistent).
- 11 of 12 files contained a national TOTAL row, which was removed; Feb 2026 had none.
- Providers per month range 190–199 (sites open, close or merge); no duplicate or missing months.
- Numeric columns first loaded as text, so `"0">0` returned TRUE and filters let every row through; fixed with an explicit Whole Number type step (checked with COUNT = 2,325).
- Scope: North West, Type 1 attendances > 0, giving 18 general acute trusts. ICB mapping entered manually and checked against trust sources.

## FINDINGS
- Weighted North West performance runs 1–1.8 points above the unweighted trust average every month, because larger trusts perform slightly better.
- Lancashire & South Cumbria is consistently highest; all five lowest trusts in Mar 2026 were in Cheshire & Merseyside.
- Alder Hey (children's ED) is the only trust at or above 78% in every month.
- Blackpool, Mar 2026 (64.1%) is a special cause above the UCL; performance returned towards the mean by Oct 2026.

![SPC chart](spc.png)
![Summary](summary.png)
![Ranking](ranking.png)

## CAVEATS
- The 78% target applies to all A&E types; comparing Type 1 only overstates the gap.
- SPC limits are indicative: 12 points, against the 15–20+ preferred in Making Data Count. The March spike also widens the limits.

## REFRESH
Add new monthly files to the source folder, then **Data → Refresh All**. Keep the workbook outside the source folder. 

