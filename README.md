# Shop Sales Data Analysis
## Problem
Which month had the most sales, and which shop earned the most?
## Data
The file has 7 rows and 3 columns. It has 1 duplicate row, 1 missing amount, and order dates stored as text. After cleaning it has 6 rows.
## Cleaning steps
1. Remove 1 duplicated row
2. The missing amount (South, 1 Dec) was filled with 0
3. Convert order_date column object to datetime64 and made the new column named month
## Findings
- North has the highest total sales, 500 and East has the lowest, 200 and October has the highest monthly total, 400 but November is close at 350.
## Tools used
Python, Pandas, Matplotlib
## Limits
The missing amount was filled with 0, which is an assumption. The data has only 7 rows. December has data only up to 4 Dec, so it is not a full month.
