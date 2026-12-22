# Gold Price Analysis (1979-2021)

Monthly gold prices in 18 currencies, taken from a raw CSV to a cleaned SQL Server table, analysed in SQL and Python, and visualised in an interactive Power BI dashboard.

## Dataset
- One CSV of monthly gold prices: 511 monthly observations, Jan 1979 to Jul 2021
- 18 currency columns, one per currency. Prices are per ounce
- Coverage varies by currency: China 439 values, Turkey 464, Vietnam 380, Egypt 392 (Dec 1988 to Jul 2021). The other 14 currencies have all 511
- 2021 is incomplete (7 months), so yearly comparisons use complete 12-month years only

## What I did

### 1. SQL Server (SSMS)
- Imported the CSV as text first, then converted the scrambled two-digit-year dates into real dates with an explicit century rule (79-99 means 19xx, 00-21 means 20xx) and stored the result once as a clean table, leaving the raw table untouched
- Checked data quality: missing months per currency, duplicate dates
- Calculated averages, the minimum and maximum with their dates, yearly averages for complete years, and yearly price ranges
- Used the LAG window function to compare each year with the year before, then a CTE to find the largest rise and the largest drop

### 2. Python (pandas, plotly)
- Reproduced the yearly averages and the year-over-year change in pandas, and confirmed the same 32 complete years (1989-2020) and the same extremes as SQL
- Built charts with matplotlib and plotly: the yearly average line, yearly change bars (green for rises, red for falls), and an indexed comparison of Egypt, Saudi Arabia and the UAE, each starting at 100 in its first complete year

### 3. Power BI
- Loaded the clean table from SQL Server and unpivoted the 18 currency columns in Power Query into a long table, so a single Currency slicer drives every visual
- Built KPI cards, a monthly price trend, average annual price and annual price range, with single-select currency and date slicers
- Verified every figure against the SQL results

## Key findings (Egypt, EGP)
- All-time average: 6,759.58 across 392 monthly observations
- Average since 2000: 9,646.33 over 259 months
- Lowest month: 870.10 in Aug 1999. Highest: 31,379.50 in Jul 2020
- Highest yearly average: 28,110.53 in 2020
- Widest yearly range: 12,235.20 in 2016
- Largest rise in the yearly average: +9,877.11 in 2017
- Largest drop in the yearly average: -704.35 in 2014

## Tools
SQL Server (SSMS), Python (pandas, matplotlib, plotly), Power BI (Power Query, DAX)