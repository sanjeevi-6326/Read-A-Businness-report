# Lesson 17: Read a Business Report

## What I did
- Cleaned a practice sales file with deliberately added problems (4 duplicate rows, messy region names) using a Python script.
- Built a one-page Excel report: totals, three breakdown tables and charts.
- Wrote down a Power BI model and DAX measures for the same data.
- Read the report and noted what a manager should know.

## Reading the report (Jan-Jun 2026, practice data)
1. **Headline:** revenue was ₹7,33,040 from 5,580 units.
2. **Value vs volume:** backpacks were only 7.1% of units but 48.4% of revenue. Notebooks were 62.4% of units but 23.8% of revenue.
3. **The May dip:** backpack revenue fell by ₹13,500 while notebooks and pen sets rose, so total revenue fell by ₹4,950.
4. **Regions:** all four are close (24.1% to 25.9%), so product matters more than region here.
5. **Next step:** check why backpack sales dropped in May (stock, price or demand). This data cannot tell which.

## What I learned
- Read a report in order: total, trend, breakdown, then the reason for any change.
- The product that sells most units is not always the one that earns most.
- A report shows what happened. Explaining why often needs more data.

## Files
- `sales_report.xlsx`: report and data
- `sales_raw.csv`, `sales_clean.csv`, `products.csv`
- `powerbi_dax.txt`: Power BI steps and measures (not yet built or tested in Power BI)
- `report_snapshot.png`: one-image summary
