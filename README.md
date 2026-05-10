# Coffee Shop Sales Analytics Dashboard
### Microsoft Power BI | Business Intelligence | Data Analysis

---

## Project Overview

This project analyzes **149,116 sales transactions** from a New York City coffee shop chain across 3 locations over 6 months (January–June 2023). Built as a commissioned analytics engagement, the dashboard provides actionable insights to help the business increase revenue and reduce costs.

The final deliverable is a **6-page interactive Power BI report** covering performance overview, customer behavior, product analysis, location analysis, inventory & COGS, and a 6-month revenue forecast.

---

## Business Questions Answered

- Which products and categories drive the most revenue and profit?
- When do customers shop — and which hours/days are most valuable?
- How do the 3 store locations compare in performance?
- Where are the biggest cost reduction opportunities?
- What does revenue look like for the rest of 2023?

---

## Key Findings

| Metric | Value |
|--------|-------|
| Total Revenue (Jan–Jun 2023) | $698,812 |
| Total Gross Profit | $349,406 |
| Gross Margin | 50% |
| Total Transactions | 149,116 |
| Revenue Growth (Jan→Jun) | +103.8% |
| Peak Hour | 10am |
| Peak Day | Monday |
| Top Product | Sustainably Grown Organic Lg ($21,152) |
| Top Category | Coffee (38.6% of revenue) |

---

## Dashboard Pages

### Page 1 — Performance Overview
- KPI cards: Total Revenue, Gross Profit, COGS, Quantity Sold
- Revenue by month (line chart)
- Revenue by store location (donut chart)
- Revenue by product type and category (treemap)
- Gross Margin % gauge
- Date range slicer and store location slicer

### Page 2 — Customer Behavior by Time & Day
- Peak Hour and Peak Day KPI cards
- Transaction quantity by hour (bar chart)
- Daily Revenue by Hour of Day (matrix with conditional formatting)
- Revenue by Day of Week (bar chart, descending)
- Month and store location slicers

### Page 3 — Product & Pricing Performance
- Gross Profit and Revenue by product category (bar chart)
- Price vs. Demand by product category (bubble chart)
- Revenue by product type (treemap)
- Product performance table with conditional formatting
- Product category slicer

### Page 4 — Store / Location Analysis
- Revenue by store location (map)
- Revenue by product category and store location (stacked bar)
- Average transaction size by store (bar chart)
- Key insight and recommendation text box

### Page 5 — Inventory & COGS View
- Total quantity sold trend (line chart)
- COGS vs Gross Profit by product category (combo chart)
- MoM Growth % by month (line chart with 0% reference line)
- Demand vs Cost vs Profit table (with conditional formatting)

### Page 6 — Forecast & Opportunities
- Revenue by day of week (multi-color bar chart)
- Revenue trend & forecast (line chart with 95% confidence band)
- Category vs Type vs Revenue (decomposition tree)
- Data-backed recommendations

---

## Data-Backed Recommendations

1. **Staff 8–10am peak window** — drives $88,673 (12.7% of all revenue)
2. **Upsell Small → Large sizes** — +60% revenue per unit sold
3. **Promote Coffee Beans** — avg $21 unit price but only 1,753 transactions
4. **Investigate February dip** — only negative growth month at -6.8% MoM
5. **Replicate Lower Manhattan product mix** — highest avg transaction at $4.81 vs $4.59 at Astoria
6. **Reduce evening staffing after 11am** — revenue drops 50% from peak
7. **Revenue forecast** — +$19,597/month growth rate, projecting $283K by December 2023

---

## Technical Details

### Tools & Technologies
- **Microsoft Power BI Desktop**
- **DAX** (Data Analysis Expressions)
- **Power Query** (data transformation)
- **Microsoft Bing Maps** (geospatial visualization)

### DAX Measures Created
```dax
Total Revenue = SUM(Transactions[Revenue])
Total Transactions = COUNTROWS(Transactions)
Gross Margin % = DIVIDE([Total Revenue] - [Total COGS], [Total Revenue], 0)
MoM Growth % = 
    VAR CurrentMonth = [Total Revenue]
    VAR PrevMonth = CALCULATE([Total Revenue], DATEADD(Transactions[transaction_date], -1, MONTH))
    RETURN DIVIDE(CurrentMonth - PrevMonth, PrevMonth, 0)
Labor Cost = [Total COGS] * 0.30
Avg Transaction Size = DIVIDE([Total Revenue], [Total Transactions], 0)
Peak Hour = MAXX(TOPN(1, SUMMARIZE(Transactions, Transactions[hour], "Rev", [Total Revenue]), [Rev], DESC), Transactions[hour])
```

### Calculated Columns Created
```dax
Revenue = Transactions[unit_price] * Transactions[transaction_qty]
day_name = FORMAT(Transactions[transaction_date], "DDDD")
day_number = WEEKDAY(Transactions[transaction_date], 2)
month_name = FORMAT(Transactions[transaction_date], "MMMM")
month_number = MONTH(Transactions[transaction_date])
hour = HOUR(Transactions[transaction_time])
FullAddress = Transactions[store_location] & ", New York, NY"
```

### Dataset
| Field | Description |
|-------|-------------|
| transaction_id | Unique transaction identifier |
| transaction_date | Date of transaction (Jan–Jun 2023) |
| transaction_time | Time of transaction |
| transaction_qty | Number of items purchased |
| store_id | Store identifier |
| store_location | Store name (Astoria, Hell's Kitchen, Lower Manhattan) |
| product_id | Product identifier |
| unit_price | Price per unit |
| product_category | High-level category (Coffee, Tea, Bakery, etc.) |
| product_type | Mid-level product type |
| product_detail | Specific product name and size |

---

## Skills Demonstrated

- Data cleaning and transformation
- DAX measure and calculated column development
- Interactive dashboard design
- Business intelligence storytelling
- Statistical forecasting
- Geospatial visualization
- Conditional formatting and UX design
- Data-driven business recommendations

---

## Author

**SM** — Accounting, Finance and Data Analytics  
Connect on [LinkedIn](#) | [GitHub](#)

---

*This project was completed as part of ISOM 845 – Business Intelligence & Analytics, Spring 2026*
