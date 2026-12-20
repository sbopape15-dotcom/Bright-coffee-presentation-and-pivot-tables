# Bright-coffee-presentation-and-pivot-tables
# Bright Coffee – Business Performance Analysis

## Project Overview

This project analyses the Bright Coffee dataset using Microsoft Power BI to understand business performance, identify transaction patterns and evaluate performance across different store locations, time periods and product categories.

The objective is to transform raw business data into meaningful insights that can support better decision-making, improve operational efficiency and identify opportunities for business growth.

## Objectives

The project focuses on answering the following business questions:

- How does business performance change over time?
- How does recorded sales activity differ between store locations?
- Which product types contribute most to transaction activity?
- What patterns can be identified across different months?
- How can the findings support better business decisions?

## Tools and Technologies

- **Microsoft Power BI:** Data visualisation and dashboard development.
- **Power BI Data Model:** Data organisation and aggregation.
- **DAX / Power BI Measures:** Data calculations and performance analysis.

## Dataset Analysis

The analysis focuses on the following dimensions:

### 1. Time-Based Analysis
Uses the transaction date hierarchy to investigate performance across:
- Year
- Quarter
- Month
- Day

This allows the business to investigate potential seasonal patterns and changes in activity over time.

### 2. Store Location Analysis
Uses `store_location` to compare recorded revenue entries across different locations.

This can help identify differences in recorded activity between stores and highlight areas requiring further investigation.

### 3. Product-Type Analysis
Uses `product_type` and `Total_transactions` to evaluate transaction activity across product categories.

This can help identify customer purchasing patterns and support product and inventory decisions.

### 4. Revenue Analysis
Uses `Total_Revenue` as the revenue-related field.

**Important:** The report includes visuals using a count of non-empty `Total_Revenue` records. This measures the number of recorded entries, not the total monetary revenue. A SUM aggregation is required for actual revenue comparisons.

## Key Findings and Conclusions

The Power BI report provides a framework for understanding business performance through three main dimensions:

1. **Time:** Performance can be examined across different periods to investigate changes in business activity.
2. **Location:** Store-level comparisons can help evaluate the distribution of recorded sales activity.
3. **Product:** Transaction totals can be compared across product types to understand purchasing activity.

The available report structure identifies the measures and dimensions used, but numerical rankings and peak periods require validation against the underlying dataset.

## Recommendations

Based on the analysis structure, the following improvements are recommended:

- Use `SUM(Total_Revenue)` to calculate actual revenue.
- Include total transaction counts and average transaction value.
- Compare revenue performance across store locations.
- Identify the highest- and lowest-performing product categories.
- Investigate monthly and seasonal performance trends.
- Use validated results to support inventory and promotional decisions.

## Project Deliverables

| File | Description |
|---|---|
| `Bright learn.pbix` | Original Power BI report |
| `Bright_Coffee_Dataset_Conclusions.pptx` | Presentation containing the analysis conclusions |

## Final Conclusion

The Bright Coffee project demonstrates how business intelligence and data visualisation can be used to investigate business performance.

By analysing transaction activity, store locations, product types and time-based patterns, the business can develop a better understanding of its operations.

The next step is to validate the underlying numerical results and ensure that revenue calculations use the correct aggregation. This will allow the business to move from descriptive analysis towards more reliable, data-driven decision-making.

---

**Project:** Bright Coffee Business Performance Analysis  
**Tool:** Microsoft Power BI  
**Focus:** Business Intelligence | Data Analytics | Performance Reporting
