# Dataset Documentation: Raw Google Ads Campaign Data

This folder holds the untouched raw dataset used in the **Google Ads Performance & ROI** Power BI project. Keeping the raw file separate from the cleaned model makes every transformation step in Power Query fully reproducible and auditable.

---

## 1. Dataset Overview

| Attribute | Details |
| :--- | :--- |
| **Dataset Name** | Google Ads Campaign Performance (Raw) |
| **Domain** | Performance Marketing / Paid Search (PPC) |
| **Campaign Subject** | Data Analytics Course |
| **Geographic Scope** | Hyderabad |
| **Time Period** | November 1, 2024 to November 30, 2024 (30 days, after date repair) |
| **File Format** | Flat CSV (single table) |
| **Row Count** | 2,600 ad records (`A1000` to `A3599`) |
| **Column Count** | 13 raw columns |
| **Currency** | USD ($) |
| **Source** | Public marketing dataset (Kaggle) |

---

## 2. Raw Schema & Column Descriptions

| # | Column Name | Raw Format | Missing Rows | Description & Notes |
| :---: | :--- | :--- | :---: | :--- |
| 1 | `Ad_ID` | Text | 0 | Unique identifier per ad (`A1000` to `A3599`). |
| 2 | `Campaign_Name` | Text | 0 | Campaign label. Contains 4 casing/spelling variants of `Data Analytics Course`. |
| 3 | `Clicks` | Integer | 112 | Number of ad clicks. |
| 4 | `Impressions` | Integer | 54 | Number of times the ad appeared in search results. |
| 5 | `Cost` | Currency / Text | 97 | Ad spend in USD (observed range: $180.01 to $249.89). |
| 6 | `Leads` | Integer | 48 | Users who submitted contact details after clicking. |
| 7 | `Conversions` | Integer | 74 | Completed course purchases. |
| 8 | `Conversion Rate` | Float / Percentage | 626 | Pre-calculated ratio in the raw file. Unreliable (502 calculation errors); dropped during cleaning. |
| 9 | `Sale_Amount` | Currency / Text | 139 | Attributed revenue in USD (observed range: $1,000 to $2,000). |
| 10 | `Ad_Date` | Mixed (Date + Text) | 0 | Ad run date. Contains mixed UK/US formats and 288 swapped day/month entries. |
| 11 | `Location` | Text | 0 | Target city. Contains 4 casing/spelling variants of `Hyderabad`. |
| 12 | `Device` | Text | 0 | User device category. Contains 9 casing/typo variants of `Desktop`, `Mobile`, and `Tablet`. |
| 13 | `Keyword` | Text | 0 | Search query targeted by the ad. Contains 3 typos across 6 distinct keywords. |

---

## 3. Data Quality Audit (Pre-Cleaning Findings)

Before building any visuals, the raw file went through a full profiling pass in Power Query. Below are the exact issues found and the rules applied to handle them.

### A. Date Formatting & Inversion Trap (`Ad_Date`)
* **Issue:** The column mixed 2,049 standard date cells with 551 UK-formatted text strings (`DD-MM-YYYY`). In addition, 288 rows had their day and month inverted in Excel, causing them to appear on the 11th day of other months (e.g., `2024-06-11`, `2024-12-11`) instead of days 1 to 12 in November.
* **Action:** Removed Power BI's automatic type-conversion step, parsed text vs. date cells conditionally into a new column, flipped the 288 inverted rows back into November 2024, verified 30 clean daily dates (69 to 119 ads per day), and dropped the original column.

### B. Missing Values Policy (`Null` vs. `0`)
* **Issue:** 475 out of 2,600 rows (18.27%) have at least one missing numeric value (row completeness: 81.73%).
* **Evidence:** Missing values represent tracking gaps, not zero activity. For example, row `A1027` logs 10 conversions and $1,688 in sales while `Clicks` is `null`. Similarly, 137 ads carry real ad spend ($29,838.38 total) with `null` in `Sale_Amount`, and 95 ads carry sales ($139,900.00 total) with `null` in `Cost`.
* **Action:** All missing numeric cells were intentionally kept as `null` rather than replaced with `0` or averages. Replacing them with zero would have lowered average ad cost from $215.09 to $207.07 and erased $29.84K in untracked spend from visibility.

### C. Broken Pre-Calculated Ratio (`Conversion Rate`)
* **Issue:** Contains 626 missing values (including 473 rows where both `Clicks` and `Conversions` are present) and 502 rows with math errors (e.g., row `A1000` lists 5.8% when `7 / 104` is 6.7%).
* **Action:** Dropped the raw column completely and rebuilt weighted conversion rate dynamically in DAX (`DIVIDE([Total Conversions], [Total Clicks], 0)` = 4.76%).

### D. Text Standardization & Keyword Preservation
* **Standardized:** `Campaign_Name` (4 variants to 1), `Location` (4 variants to 1), `Device` (9 variants to 3).
* **Keywords:** Corrected 3 spelling errors while keeping all 6 keywords separate (including `Data Analytics Online` vs. `Online Data Analytics`) because word order impacts search intent and ad auction performance in Google Ads.

### E. Integrity Checks Passed
* **Duplicates:** 0 duplicate `Ad_ID` records (2,600 unique IDs).
* **Blank Rows:** 0 completely empty rows.
* **Invalid Numbers:** 0 negative values and 0 zero-value numeric outliers.
* **Funnel Logic:** 0 impossible funnel records (no row has `Clicks > Impressions`, `Leads > Clicks`, or `Conversions > Leads`).

---

## 4. Scope & Known Limitations

* **Single-Month Window:** Because the dataset covers November 2024 only, year-over-year (YoY) and month-over-month (MoM) trends are not applicable; pacing is tracked using Month-to-Date (MTD) cumulative totals instead.
* **No COGS Included:** Course delivery and operational costs (COGS) are not present in this file. Profit figures in the Power BI report reflect ad-level net profit (`Total Sales - Total Ad Spend`).
* **Tracking Attribution:** Because 137 ads lack revenue attribution and 95 lack cost, overall ROAS (6.85x) differs slightly from paired-record ROAS (6.98x across 2,366 complete cost/sales rows).

---

## 5. Related Documentation

* **Cleaned Data Model & KPI Definitions:** See [`02_docs/data_dictionary.md`](../02_docs/data_dictionary.md)
* **DAX Measures Reference:** See [`03_powerbi/dax_measures.md`](../03_powerbi/dax_measures.md)
* **Executive Summary & Dashboard Preview:** See root [`README.md`](../README.md)
صارت 
