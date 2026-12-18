# 🛒 Blinkit Grocery Sales Analysis — End-to-End Data Analytics Project

An end-to-end Data Analytics capstone project completed as part of the **SWYNEX Technologies Data Analyst Internship**, covering raw data cleaning, exploratory data analysis (EDA), interactive Tableau dashboarding, and actionable business recommendations.

- **Live Tableau Dashboard:** [View Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/rutt.postiwala/viz/Blinkit_17971868978350/Dashboard12)
- **Tools & Technologies:** Python (`pandas`, `numpy`), Jupyter Notebook, Tableau Public, GitHub

---

## 1. Problem Statement
Blinkit manages a wide catalog of grocery and household products across multiple outlet formats and city tiers. However, the raw sales records contain missing values, inconsistent category labels, and zero-visibility anomalies that obscure true performance drivers.

The goal of this project is to:
1. Clean and standardize the raw dataset for reliable analysis.
2. Identify key sales trends, outliers, and relationships across items, pricing (MRP), and outlet characteristics.
3. Build an interactive BI dashboard to help stakeholders monitor KPIs and explore performance drivers dynamically.
4. Translate data findings into clear, actionable business recommendations.

---

## 2. Dataset Information
- **Source File:** `raw_blinkit_data.csv` (Cleaned output: `cleaned_blinkit_data.csv`)
- **Scope:** 8,523 product-outlet records across **1,559 unique items** and **10 outlets** (12 columns).
- **Key Features:**
  - *Product Attributes:* `item_identifier`, `item_weight`, `item_fat_content`, `item_visibility`, `item_type`, `item_mrp`
  - *Outlet Attributes:* `outlet_identifier`, `outlet_establishment_year`, `outlet_size`, `outlet_location_type`, `outlet_type`
  - *Target Metric:* `item_outlet_sales`

---

## 3. Data Cleaning Process (Task 1)
Performed in Python using **`blinkit_data_cleaning.ipynb`**:
1. **Duplicate Records:** Checked and removed exact duplicate rows using `.drop_duplicates()`.
2. **Missing Values:** Imputed missing `item_weight` values using the median weight per `item_type` (with an overall median fallback), and imputed missing `outlet_size` values with the mode.
3. **Inconsistent Values:** Standardized `item_fat_content` labels (`LF`, `low fat` → `Low Fat`; `reg` → `Regular`), stripped whitespace across text columns, normalized column headers to `snake_case`, and replaced zero `item_visibility` values with the median non-zero visibility.
4. **Data Types:** Explicitly converted numeric columns with `pd.to_numeric()`, cast `outlet_establishment_year` to `Int64`, and converted repeating categorical fields to `category`.

---

## 4. Exploratory Data Analysis (Task 2)
Performed in Python using **`blinkit_eda.ipynb`** with saved visualizations (`chart1_sales_distribution.png` to `chart6_correlation_heatmap.png`):

### Key Metrics
- **Total Sales:** $1,201,681.48
- **Average Sales:** $140.99
- **Median Sales:** $143.01
- **Sales Std Dev:** $62.28
- **Average Rating:** 3.97 / 5.0
- **Unique Items / Outlets:** 1,559 / 10

### Summary Visualizations
- **Sales Distribution:** `chart1_sales_distribution.png`
- **Fat Content Breakdown:** `chart2_fat_content_donut.png`
- **Sales by Outlet Type:** `chart3_sales_by_outlet_type.png`
- **Sales by Establishment Year:** `chart4_sales_by_year.png`
- **Visibility vs. Sales:** `chart5_visibility_vs_sales.png`
- **Correlation Heatmap:** `chart6_correlation_heatmap.png`

---

## 5. Interactive Tableau Dashboard (Task 3)
Built in Tableau Public (**`Blinkit.twbx`**) — [Explore Live Dashboard](https://public.tableau.com/app/profile/rutt.postiwala/viz/Blinkit_17971868978350/Dashboard12)

![Blinkit Interactive Tableau Dashboard](Dashboard%201%20(2).png)

### Dashboard Features
- **Executive KPIs:** Total Sales, Average MRP, Number of Items, and Total Outlets with custom icon indicators.
- **Interactive Cross-Filtering:** Clickable charts (*Top N* Item Types, Outlet Type Lollipop Chart, Fat Content Donut, and Location Tier Funnel) plus a dedicated **Filter Panel** for *Year*, *Outlet Type*, and *Outlet Location Type*.
- **Dynamic Top N Parameter:** Adjustable slider to inspect Top 1 to Top 15 selling item types by total sales.
- **Summary View:** Color-coded `Outlet Type Summary Table` comparing Total Sales, Total Items, Avg Sales, Avg MRP, and Visibility across all formats.

---

## 6. Key Business Insights & Recommendations

### Key Findings
- **Outlet Format Performance:** `Supermarket Type1` generates the highest total sales volume, while `Supermarket Type3` achieves the highest average sales per item; `Grocery Stores` trail on both total and average sales.
- **Location Tier Impact:** `Tier 3` locations contribute the largest share of overall sales, followed by `Tier 2` and `Tier 1`.
- **Category Demand:** Daily essentials—led by **Fruits & Vegetables** and **Snack Foods**—drive the largest share of revenue across outlets.
- **Fat Content Mix:** `Low Fat` items dominate catalog inventory (5,517 items vs. 3,006 `Regular` items) after cleaning label inconsistencies.
- **Pricing vs. Visibility:** Higher item MRP aligns with higher sales value, while item-level sales remain relatively balanced without extreme skew.

### Actionable Recommendations
1. **Expand Supermarket Type3 Playbook:** Replicate `Supermarket Type3`'s product assortment and fulfillment practices across high-traffic `Tier 2` and `Tier 3` outlets to lift average sales per item.
2. **Optimize Low-Performing Grocery Stores:** Focus small-format `Grocery Stores` on fast-moving essentials (Fruits & Vegetables, Snack Foods, Household staples) and higher-MRP items to improve revenue per store.
3. **Prioritize Low Fat & High-Demand SKUs:** Maintain strong stock availability and promotional placement for top-performing `Low Fat` SKUs across all city tiers.

---

## 7. Project Files
| File | Description |
| :--- | :--- |
| `raw_blinkit_data.csv` | Original unmodified dataset |
| `cleaned_blinkit_data.csv` | Cleaned, analysis-ready dataset |
| `blinkit_data_cleaning.ipynb` | Task 1 Python data cleaning notebook |
| `blinkit_eda.ipynb` | Task 2 Python EDA notebook |
| `chart1_*.png` – `chart6_*.png` | Saved EDA charts |
| `Blinkit.twbx` | Task 3 Tableau packaged workbook |
| `Dashboard 1 (2).png` | Exported Tableau dashboard preview image |
| `README.md` | Complete project documentation & final report |
