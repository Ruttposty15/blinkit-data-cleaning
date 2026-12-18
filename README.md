<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/18b0762c-5ebc-466f-9936-9562f86c1a5d" /># Blinkit Grocery Store Data Cleaning Project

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

---

## 📊 Task 3: Interactive Tableau Dashboard

An interactive Tableau dashboard built on the cleaned Blinkit Grocery Sales dataset to track sales performance, outlet efficiency, category mix, and pricing trends.

- **Live Dashboard:** [View Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/rutt.postiwala/viz/Blinkit_17971868978350/Dashboard12)
- **Workbook File:** `Blinkit.twbx`

### Dashboard Preview
![Blinkit Interactive Tableau Dashboard](Dashboard%201%20(2).png)

### Key Dashboard Features
- **Executive KPIs:** Total Sales, Average MRP, Number of Items, and Total Outlets with custom icon indicators.
- **Interactive Cross-Filtering:** Clickable charts (`Top N` Item Types, Outlet Type Lollipop Chart, Fat Content Donut, and Location Tier Funnel) plus a **Filter Panel** for *Year*, *Outlet Type*, and *Outlet Location Type*.
- **Dynamic Top N Parameter:** Adjust the slider to view anywhere from the Top 1 to Top 15 selling item types by total sales.
- **Summary View:** Color-coded `Outlet Type Summary Table` comparing Total Sales, Total Items, Avg Sales, Avg MRP, and Visibility across all outlet formats.

### Key Findings
- **Outlet Type Performance:** Supermarket Type1 drives the highest share of total sales volume, while Supermarket Type3 leads in average sales per item; Grocery Stores trail on both volume and average sales.
- **Location Tier Breakdown:** Tier 3 locations generate the largest share of overall sales, followed by Tier 2 and Tier 1.
- **Top Product Categories:** Daily essentials—especially Fruits & Vegetables and Snack Foods—dominate total sales across outlets.
- **Fat Content Distribution:** Low Fat items account for the larger share of the catalog compared to Regular items after standardizing inconsistent labels (`LF`, `low fat`, `reg`).
