# Week 4: Write the Insights Report — Tamil Nadu District Rainfall (2018–2019)

**Program:** Data Analytics Winter Internship (Yuva Intern)  
**Intern:** Rishiraj Roy  
**Tools Used:** Microsoft Excel / Google Sheets / Microsoft Word  

---

## Executive Summary
This capstone insights report synthesizes four weeks of data cleaning (Week 1), formula-driven statistical analysis (Week 2), and visual dashboarding (Week 3) on official **data.gov.in** meteorological records (`rainfall_by_districts_2020.csv`) covering **32 administrative districts of Tamil Nadu** from **June 2018 to May 2019**.

- **Average Annual Actual Rainfall:** `698.8 mm` (vs. `960.0 mm` Normal; Median: `637.2 mm`; Std Dev: `247.0 mm`)
- **Statewide Deficit:** `-27.2%` (`-261.2 mm` per district; **29 of 32 districts** below normal)
- **Severe Deficit Districts (≤ -30%):** `19 of 32` (`59.4%`) | **Moderate Deficit:** `10` (`31.2%`) | **Surplus:** `3` (`9.4%`)

---

## Six Key Findings
1. **Systemic Statewide Deficit & Right-Skewed Outliers:** `90.6%` (29/32 districts) fell below normal; the Mean (`698.8 mm`) exceeds the Median (`637.2 mm`) by `+61.6 mm` (`CV = 35.3%`), showing wet hill districts mask how dry the typical district was.
2. **Severe Deficit Dominance:** `19 districts` (`59.4%`) crossed the `-30%` Severe Deficit threshold (averaging `571.6 mm`, `-38.6%`), while only **Coimbatore** (`+51.1%`), **Theni** (`+25.3%`), and **Tirunelveli** (`+14.6%`) achieved Surplus.
3. **North East Monsoon Volume Collapse:** Every season trailed normal—led in volume by NE Monsoon (`351.8` vs. `468.0 mm`, `-116.3 mm` / `-24.8%`) and in relative drop by Winter (`-86.1%`) and Hot Weather (`-61.6%`).
4. **4.3× Hill-to-Interior Disparity:** A `1,166.2 mm` spread separated **The Nilgiris** (`1,516.7 mm`, `-0.4%`) from **Karur** (`350.5 mm`, `-46.5%`), while high-volume coastal districts like **Nagapattinam** (`984.6 mm`) still suffered `-29.3%` deficits.
5. **Monsoon Regime Vulnerability:** `19 NE-dominant districts` averaged `671.6 mm` (`-29.9%` deficit) vs. `738.5 mm` (`-22.2%`) across `13 SW-dominant districts`; SW rainfall correlated far more strongly with annual totals (`r = 0.806` vs. `r = 0.581`; Total Actual vs. Normal `r = 0.676`).
6. **Compounded Dry-Season & Urban Crisis:** Six central/northern districts recorded `0.0 mm` Winter rain (including **Tiruchirappalli** `-53.2%`, **Karur** `-46.5%`, and **Perambalur** `-43.6%`), while **Chennai** recorded both the steepest absolute shortfall (`-574.4 mm`) and `0.0 mm` Hot Weather rain.

---

## Three Prioritized Recommendations
1. **Deploy Targeted Drought Mitigation & Micro-Irrigation (Tier-1 Red Zone):** Prioritize drip/sprinkler subsidies, check-dam desilting, and drought-tolerant seeds across the 19 Severe Deficit districts—starting with Tiruchirappalli, Dharmapuri, Karur, and Perambalur.
2. **Build Urban Water Resilience & Early Contingency Triggers:** Enforce rainwater harvesting audits, lake restoration, and automated desalination/inter-basin supply triggers for Chennai and the 19 NE-dominant districts whenever Oct–Dec rain falls `>20%` below normal.
3. **Expand Inter-District Catchment Capture from Western Surplus Basins:** Scale watershed storage and canal conveyance in Coimbatore (`+352.2 mm`), Theni (`+182.5 mm`), and Tirunelveli (`+123.8 mm`) to stabilize adjacent dry-belt irrigation.

---

## Key Limitations
- **Single-Year Scope (2018–2019):** Multi-year data (5–10 years) is needed to separate isolated monsoon shocks from long-term climate trends.
- **Seasonal Aggregation:** Quarterly totals conceal daily rainfall intensity, cloudburst runoff, and mid-season dry spells.
- **Missing Covariates:** Reservoir storage, groundwater depth, population, and crop-yield figures are needed to quantify direct economic loss.
- **Boundary Changes (32 vs. 38 Districts):** Data reflects Tamil Nadu's pre-2019 32-district structure prior to the creation of 6 new districts.

---

## Repository Contents
| File | Description |
| :--- | :--- |
| `Week4_Insights_Report.docx` | Full 4-page executive Insights Report (About the Data, Questions Asked, 6 Key Findings + Charts, 3 Recommendations, Limitations) |
| `Week4_Insights_Executive_Summary.xlsx` | 3-tab Excel workbook (`Executive_Insights_Summary`, `District_Priority_Matrix`, `Recommendations_&_Limits`) |

---

## Links
- **Dataset Source:** [data.gov.in — Rainfall by Districts : SHB 2020](https://www.data.gov.in/resource/rainfall-districts-shb-2020)
- **Analysis & Priority Matrix Sheet:** [View Week 4 Executive Sheet](#paste-your-week4-google-sheets-link-here)
- **Executive Dashboard (Week 3):** [View Week 3 Dashboard Sheet](#paste-your-week3-google-sheets-link-here)
