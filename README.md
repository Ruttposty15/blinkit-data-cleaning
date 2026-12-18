# Blinkit Grocery Store Data Cleaning Project

## Overview
This project cleans the public **Blinkit Grocery Dataset** using Python (`pandas`) inside a Jupyter Notebook.

## Files Included
* `blinkit_data_cleaning.ipynb`: Jupyter Notebook containing the audit, cleaning steps, and verification outputs.
* `raw_blinkit_data.csv`: Original unmodified dataset.
* `cleaned_blinkit_data.csv`: Final cleaned, analysis-ready dataset.

## Issues Identified & Fixed
1. **Duplicate Records:** Checked and removed exact duplicate rows using `.drop_duplicates()`.
2. **Missing Values:** Imputed missing `item_weight` values with the median weight per `item_type` (with an overall median fallback) and missing `outlet_size` values with the mode.
3. **Inconsistent Values:** Standardized `item_fat_content` labels (`LF`, `low fat` -> `Low Fat`; `reg` -> `Regular`), stripped whitespace across text fields, normalized column headers to `snake_case`, and replaced zero `item_visibility` values with the median non-zero visibility.
4. **Incorrect Data Types:** Converted numeric columns explicitly with `pd.to_numeric()`, cast `outlet_establishment_year` to `Int64`, and converted repeating categorical fields to `category`.

---

## Task 2: Exploratory Data Analysis (EDA)

### Files Added
* `blinkit_eda.ipynb`: Jupyter Notebook containing KPI calculations, groupby tables, IQR outlier detection, charts, and 5+ written insights.
* `chart1_sales_distribution.png` to `chart6_correlation_heatmap.png`: Saved high-resolution visualizations.

### Key Metrics
* **Total Sales:** $1,201,681.48
* **Average Sales:** $140.99
* **Median Sales:** $143.01
* **Sales Std Dev:** $62.28
* **Average Rating:** 3.97 / 5.0
* **Unique Items / Outlets:** 1,559 / 10

### Key Insights
1. **Low Fat vs. Regular Demand:** Low Fat products dominate inventory (5,517 items vs. 3,006 Regular items), driving a higher share of overall transaction volume across Blinkit outlets.
2. **Outlet Format Performance:** Supermarket formats (`Type1`, `Type2`, `Type3`) account for the bulk of total revenue compared to smaller Grocery Stores, making supermarkets the primary growth channel.
3. **Top & Bottom Categories:** Essential daily categories like Fruits and Vegetables and Snack Foods lead sales, whereas niche categories contribute much less to overall turnover.
4. **Tier Location Trend:** Tier 3 and Tier 2 cities generate strong combined revenue alongside Tier 1, highlighting solid demand outside metro centers.
5. **Establishment Year Pattern:** Store performance varies across establishment cohorts, showing how mature outlets balance against newer additions in total revenue.
6. **Sales Spread & Balance:** With Average Sales ($140.99) very close to Median Sales ($143.01) and a standard deviation of $62.28, overall item-level sales are fairly balanced without extreme skew.
