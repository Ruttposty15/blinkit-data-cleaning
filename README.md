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