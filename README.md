# airbnb-market-performance-analysis
End-to-end SQL Server ETL &amp; Power BI analytics across 279K Airbnb listings and 5.37M guest reviews.


**Tools:** Microsoft SQL Server Express (`AYO\SQLEXPRESS`), SQL Server Management Studio (SSMS), Microsoft Power BI Desktop  

---

## 1. Project Purpose
This project delivers an end-to-end data engineering and business intelligence solution analyzing global Airbnb supply, local-currency pricing behavior, host responsiveness, and multi-year guest review activity across **279,712 active listings** and **5,373,143 validated guest reviews** in **10 international cities**.

Because the updated `Reviews` dataset contains over 5.37 million records—exceeding Microsoft Excel's 1,048,576-row limit—a reproducible **SQL Server ETL pipeline and Star Schema** were built to validate, clean, and pre-aggregate the raw data before connecting to **Power BI Desktop** for interactive reporting.

---

## 2. Repository & Folder Structure
```text
Timilehin_Airbnb_Market_Analysis/
│
├── README.md                                        # Project overview, setup & methodology
├── Airbnb_Market_Analysis.pbix                      # Interactive 4-page Power BI report
│
├── 01_SQL_Scripts/                                  # Reproducible SQL Server ETL scripts
│   ├── 01_Validation.sql                            # Row counts, PK checks, duplicates & orphan audit
│   └── 02_Transformations.sql                       # Cleaning, currency mapping & Star Schema build
│
├── 02_Dashboard_Screenshots/                        # High-resolution PNG exports of report pages
│   ├── Page1_Airbnb_Market_Overview.png
│   ├── Page2_Pricing_and_Property_Analysis.png
│   ├── Page3_Host_Performance_Analysis.png
│   └── Page4_Review_Activity_and_Listing_Scores.png
│
└── 03_Documentation/                                # Analytical reports & audit logs
    ├── 01_Data_Quality_Assessment.pdf               # Field-level profiling & cleaning resolutions
    ├── 02_KPI_Definition_Sheet.pdf                  # DAX formulas & business definitions
    ├── 03_Validation_Evidence.pdf                   # SSMS execution screenshots & test results
    └── 04_Executive_Summary_Findings_Recs.pdf       # Task 2 analytical findings & recommendations
```

---

## 3. Setup & Reproduction Instructions
To reproduce the entire database pipeline and Power BI report from scratch:

1. **Extract Raw Files:** Unzip the source data archive containing `Listings.csv` and `Reviews.csv` into a local directory (raw CSVs are excluded from this submission archive to keep file size lightweight).
2. **Create the Database:** Open SSMS, connect to your local SQL Server instance, and execute:
   ```sql
   CREATE DATABASE Airbnb_Analytics;
   ```
3. **Stage Raw Data:** Using SSMS **Tasks > Import Flat File**, import `Listings.csv` into `[dbo].[raw.newListings]` and `Reviews.csv` into `[dbo].[raw.newReviews]`. Set staging columns to `nvarchar(MAX)` with `Allow Nulls` enabled to prevent truncation or overflow errors during ingestion.
4. **Run Data Validation:** Open and execute `01_SQL_Scripts/01_Validation.sql` (`F5`) to verify row counts, primary key uniqueness, duplicate IDs, and referential integrity.
5. **Run Data Transformations:** Open and execute `01_SQL_Scripts/02_Transformations.sql` (`F5`) to build the clean Star Schema tables (`dim_Listings` and `fact_Reviews_Summary`).
6. **Open Power BI Report:** Open `Airbnb_Market_Analysis.pbix` in Power BI Desktop. If connecting to a different local SQL Server instance name, update the server path via **Transform data > Data source settings** and click **Refresh**.

---

## 4. Methodology & Data Engineering Decisions
* **Preservation of Raw Sources:** Original staging tables (`raw.Listings` with 279,712 rows; `raw.Reviews` with 1,048,575 rows) and updated staging tables (`raw.newListings` with 279,712 rows; `raw.newReviews` with 5,373,143 rows) were preserved untouched.
* **Primary Key Validation (`listing_id`):** Confirmed **279,712** total rows, **279,712** non-null values, **279,712** unique IDs, and **0 duplicates**.
* **Duplicate Review Investigation (`review_id`):** Identified **160 repeated `review_id` values** across 5,373,143 records. Composite inspection across `(review_id, listing_id, date, reviewer_id)` proved these were distinct guest review events across separate city/batch exports rather than identical row duplicates. Composite `SELECT DISTINCT` preserved **100% of the 5,373,143 genuine reviews**.
* **Referential Integrity:** A `LEFT JOIN` between `raw.newReviews` and `raw.newListings` confirmed **0 orphaned reviews**.
* **Star Schema & Pre-Aggregation:**
  * `dim_Listings` (**279,712 rows**): Casts numeric fields, standardizes `'t'`/`'f'` flags to `'Yes'`/`'No'`, strips `%` strings from host rates, maps each market to its Unicode `local_currency` (`N'THB (฿)'`, `N'TRY (₺)'`, `EUR (€)`, `USD ($)`, etc.), and enforces `PK_dim_Listings`.
  * `fact_Reviews_Summary` (**2,123,729 rows**): Aggregates the 5.37M reviews by `listing_id` and `review_month_start` (Year-Month) with Foreign Key `FK_Reviews_Listings`, compressing fact table volume by ~60% for fast Power BI rendering.

---

## 5. Key Assumptions & Limitations
* **Local Currency Isolation:** The raw `Listings` table contains no explicit currency column. Each city is mapped to its official national currency and analyzed strictly within single-currency slices (`local_currency`) rather than combining raw prices across currencies or applying unverified historical exchange rates.
* **Advertised vs. Realized Revenue:** Nightly prices represent host-advertised base rates and exclude cleaning fees, taxes, dynamic seasonal pricing, and actual occupancy rates.
* **Missing Host & Location Fields:** `NULL` values in `host_response_rate`, `host_acceptance_rate`, `district`, and `review_scores_*` (for unreviewed properties) were preserved as SQL `NULL`s rather than imputed as zeros so averages remain unbiased.

---

## 6. Key Improvements Made During Development
1. **Full Dataset Migration:** Upgraded pipeline from the initial 1.05M-row review sample to the full 5.37M-row updated release while preserving audit comparisons.
2. **Unicode Currency Symbol Encoding:** Resolved `?` character rendering on Thai Baht (`฿`) and Turkish Lira (`₺`) labels using Unicode `N'...'` literals in SQL Server.
3. **Dual-Axis Superhost Comparison:** Upgraded Page 3's Superhost chart to a *Line and Clustered Column Chart* so `Avg Review Score` (0–100) and `Total Listings` (228K vs. 51K) display clearly on independent axes.
4. **Power BI Memory Optimization:** Disabled background *Auto date/time* tables and pre-aggregated monthly reviews in SQL to ensure smooth interactive filtering.
