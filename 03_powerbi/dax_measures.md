# DAX Measures Reference (`The Measures`)

All explicit measures are stored in a dedicated `The Measures` table. Ratios are calculated from aggregated totals (weighted averages) using `DIVIDE()` to protect against division-by-zero errors.

---

## 1. Core Financial & Volume Measures

```dax
Total Sales = SUM ( Fact_Ads_Performance[Sale_Amount] )

Total Ad Spend = SUM ( Fact_Ads_Performance[Cost] )

Net Profit = [Total Sales] - [Total Ad Spend]

Total Impressions = SUM ( Fact_Ads_Performance[Impressions] )

Total Clicks = SUM ( Fact_Ads_Performance[Clicks] )

Total Leads = SUM ( Fact_Ads_Performance[Leads] )

Total Conversions = SUM ( Fact_Ads_Performance[Conversions] )

Funnel Volume = SUM ( Fact_Funnel[Stage_Count] )
```

---

## 2. Weighted Efficiency & Funnel Ratios

```dax
ROAS = DIVIDE ( [Total Sales], [Total Ad Spend], 0 )

CTR % = DIVIDE ( [Total Clicks], [Total Impressions], 0 )

Conversion Rate % = DIVIDE ( [Total Conversions], [Total Clicks], 0 )

Lead to Sale % = DIVIDE ( [Total Conversions], [Total Leads], 0 )

CPC = DIVIDE ( [Total Ad Spend], [Total Clicks], 0 )

CPA = DIVIDE ( [Total Ad Spend], [Total Conversions], 0 )
```

---

## 3. Time Intelligence & Benchmark Measures

```dax
MTD Cumulative Sales = TOTALMTD ( [Total Sales], Dim_Date[Date] )

Overall Avg ROAS =
CALCULATE (
    [ROAS],
    ALL ( Dim_Keyword ),
    ALL ( Dim_Device ),
    ALL ( Dim_Date )
)
```

---

## 4. Data Quality & Financial Risk Measures

```dax
Untracked Ad Spend =
CALCULATE (
    [Total Ad Spend],
    ISBLANK ( Fact_Ads_Performance[Sale_Amount] )
)

Underperforming Spend =
CALCULATE (
    [Total Ad Spend],
    FILTER (
        Fact_Ads_Performance,
        NOT ISBLANK ( Fact_Ads_Performance[Sale_Amount] )
            && NOT ISBLANK ( Fact_Ads_Performance[Cost] )
            && DIVIDE ( Fact_Ads_Performance[Sale_Amount], Fact_Ads_Performance[Cost] ) < 6.5
    )
)
```

*Why `NOT ISBLANK` matters in `Underperforming Spend`:* Without it, the 137 ads missing sales would evaluate to `0x` ROAS (`< 6.5x`) and get double-counted inside both `Untracked Ad Spend` and `Underperforming Spend`.

---

## 5. Decision Rules & Budget Reallocation Simulator

```dax
Diagnostic Action =
VAR AvgROAS = [Overall Avg ROAS]
VAR AvgCPA  = CALCULATE ( [CPA], ALL ( Dim_Keyword ), ALL ( Dim_Device ), ALL ( Dim_Date ) )
VAR AvgCTR  = CALCULATE ( [CTR %], ALL ( Dim_Keyword ), ALL ( Dim_Device ), ALL ( Dim_Date ) )
RETURN
    IF (
        [ROAS] >= AvgROAS && [CPA] <= AvgCPA,
        "Scale Budget",
        IF (
            [ROAS] >= AvgROAS,
            "Maintain & Watch CPA",
            IF ( [CTR %] < AvgCTR, "Fix Ad Copy (Low CTR)", "Optimize Landing Page / Bid" )
        )
    )

Projected Profit Uplift =
VAR Threshold = 6.5
VAR MovedSpend = [Underperforming Spend] * 'Reallocate %'[Reallocate % Value]
VAR TopROAS = MAXX ( ALLSELECTED ( Dim_Keyword ), [ROAS] )
VAR LowROAS =
    CALCULATE (
        [ROAS],
        FILTER (
            Fact_Ads_Performance,
            NOT ISBLANK ( Fact_Ads_Performance[Sale_Amount] )
                && NOT ISBLANK ( Fact_Ads_Performance[Cost] )
                && DIVIDE ( Fact_Ads_Performance[Sale_Amount], Fact_Ads_Performance[Cost] ) < Threshold
        )
    )
RETURN
    IF (
        ISBLANK ( MovedSpend ) || ISBLANK ( LowROAS ),
        0,
        MovedSpend * MAX ( 0, TopROAS - LowROAS )
    )

Projected Net Profit = [Net Profit] + [Projected Profit Uplift]
