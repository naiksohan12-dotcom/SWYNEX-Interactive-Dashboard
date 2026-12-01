# SWYNEX Task 3 - Interactive Dashboard

## Overview
Interactive Power BI dashboard built on the cleaned Student Depression dataset
from Task 1 (4,464 students).

## Tool
Power BI Desktop

## Files
- `SWYNEX-Interactive-Dashboard.pbix`: Power BI report (open with Power BI Desktop)
- `data/cleaned_student_depression.csv`: data source
- `screenshots/`: dashboard previews

## Dashboard Contents

### KPIs
- Total Students: 4,464
- Depression Rate: 26.9%
- Avg CGPA: 3.41
- Friend Circle %: 72.0%

### Charts (Depression Rate by...)
- Health condition
- Relationship status
- Friend circle (Yes/No)
- Age group
- Family background

### Filters (slicers)
Gender, Age group, Family background, Relationship status.
All KPIs and charts update when a slicer is used.

## DAX measures
- `Total Students = COUNTROWS(cleaned_student_depression)`
- `Depressed Students = SUM(cleaned_student_depression[depression])`
- `Depression Rate = DIVIDE([Depressed Students], [Total Students])`
- `Avg CGPA`, `Avg Age`, `Friend Circle %` (averages)
- Calculated column `Has Friend Circle` (Yes/No) from `friend_circle`

## Key Findings
- Health condition shows an extreme split: Critical 100%, Good 0%. This is an
  anomaly and may mean the column is closely tied to the depression label.
- Single students: 35.9% vs 11.5% for students in a relationship.
- No friend circle: 34.3% vs 24.0% with one.
- Upper class: 17.6% vs Lower Middle class: 30.6%.
- Findings show association, not causation.

## Screenshots
![Overview](screenshots/dashboard_overview.png)
![Filtered](screenshots/dashboard_filtered-1.png)
![Filtered](screenshots/dashboard_filtered-2.png)
![Filtered](screenshots/dashboard_filtered-3.png)