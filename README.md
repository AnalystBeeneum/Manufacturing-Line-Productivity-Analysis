# Manufacturing Line Productivity Analysis

## Project Overview

This project analyses manufacturing production data from a soda-bottling
operation to evaluate production efficiency, identify the main causes of
downtime, compare operator performance and assess product-level
production performance.

Using Python and Pandas for data preparation and Power BI for analysis
and visualization, the project transforms raw production records into an
interactive dashboard designed to support operational decision-making.

## Business Objectives

The analysis focuses on four key areas:

-   **Production Overview:** Evaluate production volume, actual
    production time and efficiency against minimum batch-time standards.
-   **Downtime Analysis:** Identify the leading causes of downtime and
    examine their contribution to production delays.
-   **Operator Performance:** Compare operator productivity, production
    efficiency and operator-related downtime.
-   **Product Performance:** Assess differences in production time,
    efficiency and downtime across products.

## Tools and Technologies

-   **Python:** Data preparation and transformation.
-   **Pandas:** Data cleaning, reshaping, merging and validation.
-   **Power BI:** Data modelling, DAX measures, interactive analysis and
    dashboard development.
-   **Microsoft Excel:** Source data.

## Data Preparation

The original workbook contained production records, product standards,
downtime factors and batch-level downtime information.

The preparation process involved:

1.  Inspecting the source datasets and their structures.
2.  Correcting column headers and data types.
3.  Handling missing downtime values.
4.  Reshaping downtime data from a wide format into a long format.
5.  Combining production dates and times into valid timestamps.
6.  Correcting batch durations that crossed midnight.
7.  Calculating actual batch duration and excess production time.
8.  Comparing actual production time against minimum batch-time
    standards.
9.  Merging downtime descriptions and classifications.
10. Validating the relationship between production excess time and
    recorded downtime.

The final datasets were exported for use in Power BI.

## Key Findings

  Metric                              Result
  -------------------------- ---------------
  Total batches                           38
  Actual production time       3,858 minutes
  Standard production time     2,470 minutes
  Production efficiency               64.02%
  Total excess time            1,388 minutes
  Total recorded downtime      1,388 minutes
  Average batch duration       101.5 minutes
  Batches meeting standard                 3

### Downtime Analysis

The five leading downtime factors were:

-   Machine adjustment: 332 minutes
-   Machine failure: 254 minutes
-   Inventory shortage: 225 minutes
-   Batch change: 160 minutes
-   Batch coding error: 145 minutes

Together, these factors accounted for approximately 80.4% of recorded
downtime.

### Operator Performance

Operator-related downtime totalled 776 minutes. Operator comparisons
considered batch volumes, production efficiency and average excess
production time.

### Product Performance

CO-2L recorded the highest average actual batch duration at 153.4
minutes, against an average standard of 98 minutes.

OR-600 recorded the lowest production efficiency at 44.44%. However,
this result was based on only one batch and should be interpreted
cautiously.

## Power BI Dashboard

The interactive dashboard is organised into four analytical pages:

1.  Production Overview
2.  Downtime Analysis
3.  Operator Performance
4.  Product Performance

The dashboard includes KPI cards, comparative charts, downtime
breakdowns and interactive slicers to support exploration of the
production data.

## Recommendations

Based on the findings:

-   Strengthen preventive maintenance to reduce machine-related delays.
-   Improve inventory planning to minimise material shortages.
-   Review batch-change procedures to reduce changeover time.
-   Strengthen coding and quality-control checks to prevent avoidable
    production interruptions.
-   Investigate products with consistently high excess production time.
-   Monitor operator performance using both productivity measures and
    production context.

## Project Conclusion

The analysis established that actual production time exceeded the
combined minimum production standards by 1,388 minutes. This difference
matched the total recorded downtime across all 38 batches.

The findings highlight opportunities to improve equipment reliability,
inventory coordination, production procedures and operational
monitoring.

The Power BI dashboard provides an interactive view of these findings,
helping translate production records into practical operational
insights.

------------------------------------------------------------------------

**Project Focus:** Manufacturing Analytics \| Production Efficiency \|
Downtime Analysis \| Operational Performance
