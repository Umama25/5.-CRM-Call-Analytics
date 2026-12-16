# CRM Call Analytics Dashboard \| Excel

## Project Overview

This project analyzes CRM call center data using Microsoft Excel to
evaluate call performance, agent activity, customer interactions, and
call outcomes.

The objective is to transform raw CRM records into useful business
insights through data cleaning, KPI calculations, and an Excel
dashboard.

## Business Problem

Call centers generate large volumes of customer interaction data.
Without organized analysis, it can be difficult to monitor call
handling, identify missed and unanswered calls, compare agent activity,
and understand customer interaction outcomes.

This project uses Excel to organize and analyze call records and present
key performance indicators (KPIs) in a dashboard that supports
operational decision-making.

## Tools & Skills

-   Microsoft Excel
-   Excel formulas
-   Pivot tables
-   Charts and data visualization
-   Data cleaning and analysis
-   KPI reporting

## Dataset Overview

The dataset covers CRM call records from **January 1 to March 31,
2026**.

Fields include: - Call ID - Call date - Customer - Agent - Call type -
Call duration - Call status - Call outcome - Call reason

### Dataset Summary

  Metric                                Value
  --------------------------- ---------------
  Original records                      5,035
  Duplicate records removed                35
  Final unique call records             5,000
  Unique customers                      1,181
  Reporting period              Jan--Mar 2026

## Data Cleaning & Preparation

The following preparation steps were performed:

1.  Removed 35 duplicate call records.
2.  Standardized inconsistent call-status entries, including
    capitalization differences.
3.  Reviewed date and time formats.
4.  Checked call-duration values for blanks, negative values, and
    inconsistencies.
5.  Preserved missing source information as `Unknown` rather than
    inventing values.
6.  Prepared the cleaned data for analysis.

## Key Performance Indicators (KPIs)

  KPI                               Result
  ----------------------- ----------------
  Total Calls                        5,000
  Answered Calls                     3,894
  Missed Calls                         381
  Unanswered Calls                     725
  Answer Rate                       77.88%
  Average Call Duration     234.89 seconds

## Dashboard & Visualizations

The Excel dashboard provides an overview of call center performance
through:

-   **Calls by Agent:** compares call volumes handled by agents.
-   **Calls by Outcome:** shows how customer interactions were
    categorized.
-   **Calls by Reason:** highlights the reasons for customer contact.
-   **Daily Call Volume:** displays call activity over time.
-   **KPI Cards:** summarize overall call performance.

## Key Business Findings

-   The cleaned dataset contains 5,000 unique call records.
-   The overall answer rate is 77.88%.
-   A total of 3,894 calls were answered.
-   There were 381 missed calls and 725 unanswered calls.
-   Average call duration was approximately 235 seconds.
-   `Resolved` was the most frequent recorded call outcome, with 1,406
    records.
-   The dataset includes both inbound and outbound calls, enabling
    analysis by call type.

## Project Files

``` text
CRM-Call-Analytics/
├── CRM_Call_Analytics.xlsx
├── Dashboard_Screenshot.png
└── README.md
```

*Replace the example filenames above with the exact filenames you upload
to this repository.*

## Skills Demonstrated

-   Data cleaning and preparation
-   Exploratory data analysis
-   Excel formulas and KPI calculations
-   Pivot tables
-   Data visualization
-   Business reporting
-   Translating data into business insights

## Conclusion

This project demonstrates how Microsoft Excel can be used to clean CRM
data, calculate performance metrics, and present findings in a clear
dashboard. The analysis provides a starting point for monitoring call
center activity and identifying areas for further operational review.

------------------------------------------------------------------------

**Project Category:** Data Analytics\
**Tool:** Microsoft Excel\
**Reporting Period:** January--March 2026
