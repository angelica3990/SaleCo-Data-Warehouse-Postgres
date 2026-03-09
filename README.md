# SaleCo-Data-Warehouse-Postgres
---

## Overview

This assignment works with a data warehouse schema built around a daily sales fact table. The database connects customers, regions, products, vendors, and time dimensions. The queries focus on aggregating sales data across different slices and using more advanced SQL features like ROLLUP, CUBE, CTEs, and window functions.

---

## Key Takeaways

**Regional and Customer Sales**
- Total sales across all customers and regions came to $2,252.06.
- The SE region led overall with $816.19 in sales.
- Customer 10014 (NW) and 10015 (SE) were the top performers in their respective regions.
- Customer 10017 (George Williams) spent the most in September at $419.66.

**ROLLUP vs CUBE**
- ROLLUP adds subtotals per region and a grand total at the end. It follows a hierarchy, so you see region-level rollups but not cross-region customer summaries.
- CUBE goes further and generates every possible combination of groupings. This means you also get per-customer totals across all regions, which ROLLUP skips.
- For this dataset, CUBE is more useful if you want to compare individual customers across the full picture, not just within their region.

**Monthly Sales Trends**
- September had more transactions (23 rows) and higher revenue ($1,239.85) compared to October (13 rows, $1,012.21).
- CAT3 was the strongest product category in both months.
- PVC pipe (PVC23DRT) was the best-selling product by units in September and October, and was the top seller in NE, SE, and SW regions.

**Product Performance**
- The chain saw (89-WRE-Q) at $256.99 appeared in sales for both months despite being the highest-priced item.
- Steel matting (WR3/TT3) had strong dollar volume due to its price point of $119.95.
- 6 products had no sales recorded in 2015 at all, which could signal items worth reviewing for discontinuation or reactivation.

**Top Vendors**
- Rubicon Systems led all vendors with $797.60 in product sales.
- ORDVA, Inc. came in second at $733.82.
- The top 5 vendors together account for the bulk of total sales volume.

**Regional Best Sellers**
- PVC pipe dominated NE, SE, and SW.
- The NW region bucked the trend, with Steel matting as its top seller by units.

---

## Notes

Queries were run against a PostgreSQL data warehouse using a star schema. CTEs and ROW_NUMBER() window functions were used in Q14 to rank products within each region without returning duplicates. The NOT EXISTS pattern in Q13 was used instead of a simple LEFT JOIN to correctly exclude products with any 2015 sales activity.
