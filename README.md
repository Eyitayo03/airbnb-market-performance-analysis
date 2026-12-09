# Global Airbnb Market Performance & Review Analytics

End-to-end data engineering and business intelligence project built with **SQL Server** and **Power BI**, featuring data validation, Star Schema modeling, local-currency pricing analysis, and multi-year review reporting across **279,712 listings** and **5.37M+ reviews**.

---

## Project Overview
Global Airbnb Market Performance & Review Analytics evaluates short-term rental supply, local-currency pricing dynamics, host responsiveness, and historical guest review trends across **10 major international cities**.

Because the updated `Reviews` dataset contains **5,373,143 records**—exceeding Microsoft Excel's 1,048,576-row limit—a reproducible ETL pipeline was built in SQL Server to validate key integrity, isolate local currencies, and pre-aggregate monthly review activity before connecting to Power BI for executive reporting.

---

## Business Problem
Raw Airbnb listing prices are recorded in local currencies without an explicit currency column, while multi-million-row review logs exceed spreadsheet limits and contain repeated IDs across batch exports.

The objective of this project is to build a scalable, currency-accurate analytical model that uncovers supply concentration, true median pricing benchmarks, host service drivers, and seasonal demand shifts to guide platform growth and host onboarding decisions.

---

## Tools and Technology
* **SQL Server Express & SSMS:** Raw data staging, validation checks, deduplication, and Star Schema ETL
* **Microsoft Power BI Desktop:** Interactive 4-page dashboard development and data modeling
* **DAX:** Custom KPI measures, median/mean comparisons, and dynamic currency isolation
* **GitHub:** Version control, reproducible SQL scripts, and project documentation

---

## Project Deliverables

### 1. Airbnb Market Overview
Examines global supply distribution across **279,712 active listings** and **10 cities**, highlighting market dominance in Paris (~64.7K) and New York (~37.0K), whole-property share (65% Entire home/apt), and Top 10 property types.

<img width="3075" height="1763" alt="Africalab_Airbnb_SQL pbix_images-extracted-0001" src="https://github.com/user-attachments/assets/c073197c-ff30-41c3-a819-044b4c80057f" />


---

### 2. Pricing and Property Analysis
Evaluates nightly price distributions segmented strictly within single `local_currency` slices (`EUR €`, `USD $`, `HKD $`, `THB ฿`, `TRY ₺`, etc.) across room types and guest accommodation capacities.

<img width="3075" height="1763" alt="Africalab_Airbnb_SQL pbix_images-extracted-0002" src="https://github.com/user-attachments/assets/a2587b93-4535-46f4-a4c0-c4b696556375" />


---

### 3. Host Performance Analysis
Analyzes host portfolio concentration, response rates (**86.6%**), acceptance rates (**82.7%**), sub-one-hour response tiers (~151K listings), and the Superhost satisfaction advantage (**~97.0** vs. **~92.2** rating).

<img width="3075" height="1763" alt="Africalab_Airbnb_SQL pbix_images-extracted-0003" src="https://github.com/user-attachments/assets/bbfd7da8-72f2-40d8-b9ce-bfbece0be70e" />



---

### 4. Review Activity and Listing Scores
Tracks **5,373,143 validated guest reviews** from 2010–2020, highlighting exponential pre-2020 growth, summer seasonal peaks, early-2020 COVID-19 travel contraction, and top-rated high-volume listings.

<img width="3075" height="1763" alt="Africalab_Airbnb_SQL pbix_images-extracted-0004" src="https://github.com/user-attachments/assets/1edd474b-3c38-4f7f-9bb9-e477c01333dc" />



---

## Key Data & Analytical Findings

The table below summarizes core dataset validation and market performance benchmarks:

| Metric / Indicator | Value / Finding | Analytical Significance |
| :--- | :--- | :--- |
| **Total Active Listings** | `279,712` (across `10` cities) | `0` duplicate `listing_id`s; Paris (~64.7K) leads global supply |
| **Total Validated Reviews** | `5,373,143` (`2,123,729` monthly rows) | `160` repeated `review_id`s resolved via composite deduplication; `0` orphans |
| **Dominant Room Type** | `65.0%` Entire home/apt (`~181.9K`) | Whole-unit apartments (`~139K`) form the core inventory backbone |
| **HKD Pricing Skewness** | `386.00 HKD` Median vs. `746.17 HKD` Mean | Luxury outliers skew averages 2x–4x across all currencies |
| **Host Responsiveness** | `86.6%` Response \| `82.7%` Acceptance | `~151K` listings respond within an hour |
| **Superhost Rating Lift** | `~97.0` Superhost vs. `~92.2` Standard | Fast communication drives a `+4.8`-point guest satisfaction lift |

---

## Strategic Recommendations
1. **Launch Fast-Response Onboarding:** Provide automated quick-reply templates and sub-one-hour response nudges for standard hosts to close the ~4.8-point guest rating gap with Superhosts.
2. **Target Supply Growth in Under-Penetrated Asian Hubs:** Focus host acquisition campaigns on lower-density markets like Hong Kong (~7.1K listings) and Bangkok (~19.4K listings) where competition and regulatory caps are lower than in Paris or New York.
3. **Enforce Currency-Isolated Median Pricing & Minimum Review Thresholds:** Anchor host pricing tools to local-currency **Median Price** (rather than luxury-skewed averages) and require `>= 20` validated reviews before featuring properties in "Top Rated" rankings.

---

## Project Skills Demonstrated
* SQL Server database design, ETL scripting, and data quality auditing
* Composite deduplication and Star Schema dimensional modeling (`dim_Listings` & `fact_Reviews_Summary`)
* Local-currency data isolation and Unicode character handling (`N'THB (฿)'`, `N'TRY (₺)'`)
* DAX measure development and interactive Power BI dashboard design
* Executive data storytelling and actionable business recommendations

---

## Repository Structure & Setup
```text
Timilehin_Airbnb_Market_Analysis/
├── README.md                                        # Project documentation & visual walkthrough
├── Airbnb_Market_Analysis.pbix                      # Interactive 4-page Power BI report
├── 01_SQL_Scripts/
│   ├── 01_Validation.sql                            # Row counts, PK checks, duplicates & orphan audit
│   └── 02_Transformations.sql                       # Cleaning, currency mapping & Star Schema build
├── 02_Dashboard_Screenshots/                        # High-resolution PNG exports of report pages
└── 03_Documentation/                                # Data quality, KPI sheet, validation log & summary
```

1. Create `Airbnb_Analytics` in SQL Server and import raw CSVs into `[dbo].[raw.newListings]` and `[dbo].[raw.newReviews]`.
2. Run `01_SQL_Scripts/01_Validation.sql` followed by `01_SQL_Scripts/02_Transformations.sql`.
3. Open `Airbnb_Market_Analysis.pbix` in Power BI Desktop and click **Refresh**.
** Disabled background *Auto date/time* tables and pre-aggregated monthly reviews in SQL to ensure smooth interactive filtering.
