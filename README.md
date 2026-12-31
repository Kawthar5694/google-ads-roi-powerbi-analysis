# Google Ads Performance, Funnel & Budget Reallocation Analysis (Power BI)

An end-to-end marketing analytics project auditing a raw 2,600-ad Google Ads dataset ($3.69M in sales, $538.37K in ad spend, 6.85x ROAS) for a Data Analytics course campaign in Hyderabad during November 2024.

Instead of jumping straight to charts, this project starts with a strict data quality audit in Power Query, builds a Galaxy Schema data model, and delivers a 3-page interactive decision system in Power BI with a live budget reallocation simulator.

## Business Questions Answered

1. Is the campaign genuinely profitable, and how is revenue pacing across the month?
2. Where is the biggest drop-off in the conversion funnel, and is it a marketing issue or a sales closing issue?
3. Which Keyword x Device segments drive the highest return, and which ones quietly drain budget?
4. Is ad spend balanced across days of the week?
5. How much profit can we recover from the existing budget without adding extra ad spend?

## Dashboard Preview

### Page 1: Executive Overview
Tracks headline financial KPIs ($3.69M sales, $538.37K spend, $3.15M ad-level net profit, 6.85x ROAS), cumulative MTD pacing, daily performance with a metric switcher (Sales / Spend / Conversions), and a 4-stage conversion funnel toggled via bookmarks with Top 5 Keywords.

![Executive Overview](04_assets/01_executive_overview.png)

### Page 2: Optimization Lab
Diagnoses efficiency and financial risk side by side: CPA vs. ROAS scatter analysis, a 18-cell Keyword x Device ROAS heatmap, CPA by keyword, and two risk cards exposing $209.56K in underperforming spend (<6.5x ROAS) and $29.84K in untracked spend.

![Optimization Lab](04_assets/02_optimization_lab.png)

### Page 3: Action Plan & Budget Simulator
Translates diagnostics into specific segment-level actions (Scale Budget, Maintain & Watch CPA, Fix Ad Copy, Optimize Landing Page / Bid) alongside an isolated What-If budget reallocation slider and transparent modeling assumptions.

![Action Plan](04_assets/03_action_plan.png)

## Data Quality Audit & Cleaning Decisions (Power Query)

Auditing the raw flat file (2,600 rows, 13 columns) exposed three silent issues that would have broken downstream reporting if handled blindly:

* **288 Inverted Dates (`Ad_Date`):** The date column mixed 2,049 true date cells with 551 UK text strings (`DD-MM-YYYY`). Worse, 288 rows had their day and month swapped in Excel, placing them on the 11th of other months instead of different days in November. I removed the automatic type-change step, parsed text vs. date values conditionally in a new column, corrected the 288 swapped rows to recover all 30 days of November 2024, and dropped the original column.
* **Why Nulls Were Kept as Nulls (Not Replaced with 0):** 475 rows (18.27%) contained missing numeric metrics. Row `A1027`, for example, recorded 10 conversions and $1,688 in sales with `null` clicks, proving these blanks are tracking gaps rather than zero activity. Replacing nulls with zero would have artificially lowered average ad cost from $215.09 to $207.07 and hidden $29.84K in untracked ad spend.
* **Dropped Raw `Conversion Rate` Column:** The raw percentage column had 626 blanks and 502 miscalculated rows (e.g., row `A1000` showed 5.8% instead of 6.7%). I removed it and recalculated weighted conversion rates dynamically in DAX.
* **Text & Keyword Standardization:** Unified casing and typos across `Campaign_Name`, `Location`, and `Device` (9 variants into 3). Fixed 3 spelling errors in `Keyword` while intentionally keeping all 6 keywords distinct (e.g., `Data Analytics Online` vs. `Online Data Analytics`) to preserve search intent differences.

## Data Modeling (Galaxy Schema)

Rather than reporting off a flat table, I split the cleaned dataset into a **Galaxy Schema** with 4 conformed dimensions and 2 fact tables connected through 8 clean `1:*` single-direction relationships:

* **Dimension Tables:** `Dim_Date` (30 days, marked as date table, sorted Mon to Sun), `Dim_Device` (3 rows), `Dim_Keyword` (6 rows, enriched with `Search_intent`), and `Dim_Campaign` (1 row, retained for future scalability).
* **Fact Tables:**
  * `Fact_Ads_Performance` (2,600 rows, grain: 1 row per ad) for financial and ratio calculations.
  * `Fact_Funnel` (10,112 rows, grain: 1 row per ad x funnel stage) created via `Unpivot Only Selected Columns` on Impressions, Clicks, Leads, and Conversions (which automatically dropped 288 null cells) with a `Stage_Order` helper column.
* **Model Hygiene:** Zero fact-to-fact links, zero bi-directional filters, all `_Key` columns hidden from Report View, and all DAX measures organized in a dedicated `The Measures` table.

![Data Model](04_assets/04_data_model.png)

## Key Insights & Recommendations

| Finding | Metric / Evidence | Recommended Action |
| :--- | :--- | :--- |
| **Tracking Gap** | $29.84K spent across 137 ads with missing sales (81.73% row completeness) | Fix UTM parameters and conversion tracking before scaling budget. |
| **Funnel Bottleneck** | Sales closes 32.26% of leads, while Click-to-Lead is 14.77% | Focus CRO efforts on landing page speed and form friction instead of pressuring sales. |
| **Segment Variance** | `Data Analytics Course x Desktop` hits 7.22x ROAS vs. `Online Data Analytics x Desktop` at 6.29x | Run A/B copy tests on low-CTR segments and shift budget gradually toward top segments. |
| **Day-of-Week Pacing** | Friday has the lowest ROAS (6.65x); Saturday (7.07x) and Thursday (6.96x) lead | Test a small 5% to 10% bid shift from Friday toward Saturday and Thursday. |
| **Budget Reallocation** | $209.56K sits in ads below 6.5x ROAS (5.53x weighted avg) | Pilot a 10% to 15% reallocation first (20% theoretical model ceiling: +$61.44K profit). |

*Note on Scope & Limitations:* Data covers a single month (November 2024) without course delivery costs (COGS), so Net Profit represents ad-level profit. Reallocation projections assume constant ROAS and stable CPC with no diminishing returns.

## Repository Structure

```text
google-ads-roi-powerbi-analysis/
├── 01_datasets/          # Raw Google Ads dataset
├── 02_docs/              # Data dictionary (data_dictionary.md) & interactive HTML report
├── 03_powerbi/           # Power BI file (.pbix) & DAX measures documentation (dax_measures.md)
├── 04_assets/            # Dashboard page screenshots & Galaxy Schema model image
└── README.md             # Project overview and executive summary
```

## Tech Stack

* **Power BI Desktop** (Data Modeling, Bookmarks, What-If Parameters, Dynamic SVG Badges)
* **Power Query (M)** (Conditional Date Parsing, Unpivot, Surrogate Keys)
* **DAX** (Weighted Ratios, Time Intelligence, Risk & Scenario Modeling)
* **HTML / CSS / JS** (Interactive Executive Report)

## Author

**Kawthar Ahmad**
Telecommunications Engineer | Data Analyst & Marketing Specialist
