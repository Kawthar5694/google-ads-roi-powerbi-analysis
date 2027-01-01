# Data Dictionary & Model Documentation

This document describes the tables, columns, data types, null-handling policies, relationships, and KPI definitions used in the **Google Ads Performance & ROI** Power BI model.

---

## 1. Model Overview (Galaxy Schema)

| Table Name | Role | Row Count | Grain (1 Row Represents) | Source / Creation Method |
| :--- | :--- | :---: | :--- | :--- |
| `Fact_Ads_Performance` | Fact Table | 2,600 | One individual Google Ad (`Ad_ID`) | Cleaned raw file merged with dimension keys |
| `Fact_Funnel` | Fact Table | 10,112 | One Ad x One Funnel Stage | Reference from `Fact_Ads_Performance` + `Unpivot Only Selected Columns` |
| `Dim_Date` | Dimension | 30 | One calendar day (Nov 1 to Nov 30, 2024) | Calculated DAX date table (`Mark as Date Table`) |
| `Dim_Device` | Dimension | 3 | One device category | Extracted from cleaned data + Index Key |
| `Dim_Keyword` | Dimension | 6 | One search keyword + search intent group | Extracted from cleaned data + Index Key + `Search_intent` |
| `Dim_Campaign` | Dimension | 1 | One campaign + location | Extracted from cleaned data + Index Key (kept for scalability) |
| `Reallocate %` | Parameter Table | 11 | One What-If reallocation step (0% to 50%, step 5%) | Power BI Numeric Range Parameter (isolated to Page 3) |
| `The Measures` | Measure Table | N/A | Container for all explicit DAX measures | Empty table holding organized KPI measures |

---

## 2. Relationships (8 Active Relationships)

All relationships are **One-to-Many (`1:*`)** with **Single** cross-filter direction flowing from Dimensions to Facts. There is no direct link between `Fact_Ads_Performance` and `Fact_Funnel`; both synchronize cleanly through the four conformed dimensions.

| From (One Side) | To (Many Side) | Cardinality | Cross-Filter |
| :--- | :--- | :---: | :---: |
| `Dim_Date[Date]` | `Fact_Ads_Performance[Ad_Date]` | `1:*` | Single |
| `Dim_Device[Device_Key]` | `Fact_Ads_Performance[Device_Key]` | `1:*` | Single |
| `Dim_Keyword[Keyword_Key]` | `Fact_Ads_Performance[Keyword_Key]` | `1:*` | Single |
| `Dim_Campaign[Campaign_Key]` | `Fact_Ads_Performance[Campaign_Key]` | `1:*` | Single |
| `Dim_Date[Date]` | `Fact_Funnel[Ad_Date]` | `1:*` | Single |
| `Dim_Device[Device_Key]` | `Fact_Funnel[Device_Key]` | `1:*` | Single |
| `Dim_Keyword[Keyword_Key]` | `Fact_Funnel[Keyword_Key]` | `1:*` | Single |
| `Dim_Campaign[Campaign_Key]` | `Fact_Funnel[Campaign_Key]` | `1:*` | Single |

### Design Rationale: Why No Bridge Table or Fact-to-Fact Link?

* **Conformed Dimensions Are Sufficient:** All dashboard visuals slice metrics by Date, Device, Keyword, and Campaign. Because these four dimensions connect to both `Fact_Ads_Performance` and `Fact_Funnel` via `1:*` single-direction relationships, any filter automatically propagates to both fact tables in sync.
* **No Many-to-Many or Ad-Level Cross-Filtering:** A Bridge Table (such as a dedicated `Dim_Ad` table on `Ad_ID`) is only necessary when resolving a true Many-to-Many relationship or when a visual requires displaying financial metrics and funnel stages side by side for an individual `Ad_ID`. Neither case exists in this report.
* **Avoiding Ambiguous Filter Paths:** Connecting `Fact_Ads_Performance` directly to `Fact_Funnel` or enabling bi-directional cross-filtering would introduce ambiguous filter paths in the VertiPaq engine, degrading performance and risking incorrect DAX evaluations.

---

## 3. Column-Level Dictionary

### `Fact_Ads_Performance` (2,600 rows)

| Column Name | Data Type | Visibility | Description | Null / Cleaning Policy |
| :--- | :--- | :---: | :--- | :--- |
| `Ad_ID` | Text | Visible | Unique ad identifier (`A1000` to `A3599`) | 0 nulls, 0 duplicates verified |
| `Ad_Date` | Date | Hidden (FK) | Standardized ad run date in Nov 2024 | Fixed 551 UK text dates and 288 swapped day/month rows |
| `Campaign_Key` | Whole Number | Hidden (FK) | Surrogate foreign key to `Dim_Campaign` | 0 nulls |
| `Device_Key` | Whole Number | Hidden (FK) | Surrogate foreign key to `Dim_Device` | 0 nulls |
| `Keyword_Key` | Whole Number | Hidden (FK) | Surrogate foreign key to `Dim_Keyword` | 0 nulls |
| `Impressions` | Whole Number | Visible | Number of times the ad was shown | 54 nulls kept as `null` |
| `Clicks` | Whole Number | Visible | Number of ad clicks | 112 nulls kept as `null` |
| `Leads` | Whole Number | Visible | Number of submitted leads | 48 nulls kept as `null` |
| `Conversions` | Whole Number | Visible | Number of completed course purchases | 74 nulls kept as `null` |
| `Cost` | Fixed Decimal ($) | Visible | Ad spend in USD | 97 nulls kept as `null` (2,503 non-null rows) |
| `Sale_Amount` | Fixed Decimal ($) | Visible | Attributed revenue in USD | 139 nulls kept as `null` (2,461 non-null rows) |

*Dropped raw column:* `Conversion Rate` was removed in Power Query due to 626 missing values and 502 calculation errors.

### `Fact_Funnel` (10,112 rows)

| Column Name | Data Type | Visibility | Description | Notes |
| :--- | :--- | :---: | :--- | :--- |
| `Ad_ID` | Text | Visible | Ad identifier | Repeats up to 4 times per ad |
| `Ad_Date` | Date | Hidden (FK) | Foreign key to `Dim_Date` | Links funnel metrics to time filters |
| `Campaign_Key` | Whole Number | Hidden (FK) | Foreign key to `Dim_Campaign` | Links funnel metrics to campaign |
| `Device_Key` | Whole Number | Hidden (FK) | Foreign key to `Dim_Device` | Links funnel metrics to device |
| `Keyword_Key` | Whole Number | Hidden (FK) | Foreign key to `Dim_Keyword` | Links funnel metrics to keyword |
| `Funnel_Stage` | Text | Visible | Stage name: `Impressions`, `Clicks`, `Leads`, `Conversions` | Sorted by `Stage_Order` |
| `Stage_Count` | Whole Number | Visible | Numeric count for the stage | 288 null cells dropped automatically during Unpivot |
| `Stage_Order` | Whole Number | Hidden | Numeric sort key (`1` to `4`) | Prevents alphabetical sorting of funnel stages |

### Dimension Tables

| Table | Column | Data Type | Description |
| :--- | :--- | :--- | :--- |
| `Dim_Date` | `Date`, `Day Name`, `Day of Week`, `Week Number` | Date / Text / Int | Calendar attributes covering Nov 1 to Nov 30, 2024; `Day Name` sorted Mon (1) to Sun (7) |
| `Dim_Device` | `Device_Key`, `Device` | Int / Text | Standardized values: `Desktop`, `Mobile`, `Tablet` |
| `Dim_Keyword` | `Keyword_Key`, `Keyword`, `Search_intent` | Int / Text | 6 cleaned keywords grouped into 3 intent categories (2 keywords per intent) |
| `Dim_Campaign` | `Campaign_Key`, `Campaign_Name`, `Location` | Int / Text | Standardized to `Data Analytics Course` and `Hyderabad` |

---

## 4. Business KPI Glossary

| KPI | Full Name | Formula / Logic | Project Baseline | Business Purpose |
| :--- | :--- | :--- | :---: | :--- |
| **Total Sales** | Total Attributed Revenue | `SUM(Sale_Amount)` | $3.69M | Measures gross revenue generated by tracked ads |
| **Total Ad Spend** | Total Advertising Cost | `SUM(Cost)` | $538.37K | Measures total paid media outlay |
| **Net Profit** | Ad-Level Net Profit | `Total Sales - Total Ad Spend` | $3.15M | Ad contribution before course delivery costs (COGS) |
| **ROAS** | Return on Ad Spend | `Total Sales / Total Ad Spend` | 6.85x (Paired: 6.98x) | Revenue generated per $1 spent on ads |
| **CTR %** | Click-Through Rate | `Total Clicks / Total Impressions` | 3.00% | Evaluates ad copy relevance and search intent match |
| **C2L %** | Click-to-Lead Rate | `Total Leads / Total Clicks` | 14.77% | Evaluates landing page and lead-form conversion |
| **L2S %** | Lead-to-Sale Rate | `Total Conversions / Total Leads` | 32.26% | Evaluates sales team closing efficiency |
| **CVR %** | Conversion Rate | `Total Conversions / Total Clicks` | 4.76% | End-to-end click-to-purchase efficiency |
| **CPC** | Cost Per Click | `Total Ad Spend / Total Clicks` | $1.56 | Average cost paid per click |
| **CPA** | Cost Per Acquisition | `Total Ad Spend / Total Conversions` | $32.69 | Ad cost required to acquire one paying student |
| **Untracked Ad Spend** | Unattributed Spend | Spend where `Sale_Amount` is `BLANK` | $29.84K | Quantifies financial exposure from broken tracking |
| **Underperforming Spend** | Sub-Threshold Spend | Spend on complete rows with `ROAS < 6.5x` | $209.56K | Isolates budget pool eligible for reallocation |
| **Data Completeness %** | Complete Record Ratio | Complete rows / Total rows (`2,125 / 2,600`) | 81.73% | Tracks overall dataset reliability |
