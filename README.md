# ServicePulse -- Customer Complaint Analysis Dashboard

## Project Overview

ServicePulse is an interactive Microsoft Excel dashboard built to
analyze customer complaints, monitor resolution performance, and
identify operational trends. It transforms complaint records into clear
summaries and visual insights that can support customer-service
decision-making.

## Project Objectives

-   Understand overall complaint volume and status.
-   Measure complaint resolution performance.
-   Compare complaint outcomes across priority levels and communication
    channels.
-   Review agent-wise and category-wise complaint patterns.
-   Present findings through an interactive Excel dashboard.

## Tools and Techniques

-   Microsoft Excel
-   Data cleaning and quality checks
-   Excel formulas and KPI calculations
-   PivotTables and PivotCharts
-   Interactive slicers
-   Dashboard design and data visualization

## Dataset and Data Preparation

-   Original records: **1,208**
-   Cleaned records: **1,200**
-   Duplicate Complaint IDs removed: **8**
-   Missing City values addressed: **8**
-   Missing Agent values addressed: **6**
-   Missing CSAT values: **375** (retained as blanks rather than
    replaced with zero to avoid distorting satisfaction calculations)

## Key Performance Indicators

  Metric                           Result
  ------------------------- -------------
  Total complaints                  1,200
  Resolved complaints                 835
  Pending complaints                  134
  In-progress complaints              160
  Escalated complaints                 71
  Resolution rate                  69.58%
  Average resolution time     20.51 hours

## Key Findings

-   **Phone** had the highest channel resolution rate at **73.31%**.
-   **Web Form** had the lowest channel resolution rate at **67.15%**.
-   **Electronics** had the highest complaint volume, with **417
    complaints**.
-   **Fashion** had the highest category resolution rate at **72.10%**.
-   **Diya Shah** recorded the highest agent resolution rate at
    **80.56%** among the agents in the dataset.
-   **Live Chat** had the highest complaint volume (**323**) and 104
    complaints that were not resolved.

Agent-level rates should be interpreted with care because workload, case
complexity, and assignment patterns may differ.

## Dashboard Features

-   Complaint status distribution
-   Priority-wise complaint status analysis
-   Channel-wise complaint analysis
-   Agent-wise complaint performance
-   Category-wise complaint analysis
-   Four KPI cards
-   Interactive slicers for Priority, Channel, Category, and Agent Name

## Data Notes and Limitations

-   Missing CSAT values were kept blank, not treated as zero. CSAT-based
    conclusions should therefore account for the 375 missing values.
-   The findings describe the supplied dataset and should not be treated
    as proof of the causes of performance differences.
-   The workbook contains interactive Excel elements; open it in
    Microsoft Excel for the best experience.

## Project Files

-   `ServicePulse.xlsx` -- Excel workbook containing the cleaned data,
    calculations, analysis, PivotTables, charts, and dashboard.
-   `Dashboard.png` -- screenshot of the dashboard (add this image
    before publishing).

## Project Outcome

This project demonstrates an end-to-end Excel analysis workflow:
preparing complaint data, calculating operational KPIs, exploring
patterns with PivotTables, and communicating findings through an
interactive dashboard.

------------------------------------------------------------------------

**Created as a hands-on portfolio project to practise Excel-based data
analysis and visualization.**
