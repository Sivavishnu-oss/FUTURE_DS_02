# Superstore Sales & Profit Dashboard

**Author:** Sivavishnu M · 
**Tool:** Power BI Desktop (Power Query + DAX)
**Dataset:** Sample – Superstore (`Sample_-_Superstore.csv`, 9,994 order lines)

---

## 1. Project Overview

An interactive Power BI report that analyses sales, profit and discounting for a retail store. It shows which regions, categories and customer segments drive revenue, and where discounts are hurting profit.

**Questions answered**
- How are sales and profit trending month by month?
- Which regions, states and categories perform best and worst?
- Which customer segments contribute the most?
- How do discounts affect profit margin?

---

## 2. Dataset

| Group | Columns |
|---|---|
| Order | Row ID, Order ID, Order Date, Ship Date, Ship Mode |
| Customer | Customer ID, Customer Name, Segment |
| Location | Country, City, State, Postal Code, Region |
| Product | Product ID, Category, Sub-Category, Product Name |
| Measures | Sales, Quantity, Discount, Profit |

---

## 3. Data Preparation (Power Query)

1. Loaded the CSV and promoted headers.
2. Set data types: dates to Date, Sales/Profit/Discount to Decimal, Quantity to Whole Number.
3. Changed Postal Code to Text.
4. Checked for duplicates and null values.
5. Created a `Date` table (CALENDAR) and related it to `Order Date`.

---

## 4. Data Model

```
Date (1) ───► (*) Superstore [Order Date]
```

A single fact table with a date dimension (star schema).

---

## 5. Key Measures (DAX)

```DAX
Total Sales    = SUM(Superstore[Sales])
Total Profit   = SUM(Superstore[Profit])
Total Quantity = SUM(Superstore[Quantity])
Total Orders   = DISTINCTCOUNT(Superstore[Order ID])
Profit Margin %= DIVIDE([Total Profit], [Total Sales])
Avg Discount   = AVERAGE(Superstore[Discount])
Sales LY       = CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[Date]))
Sales YoY %    = DIVIDE([Total Sales] - [Sales LY], [Sales LY])
```

---

## 6. Dashboard Layout

| Visual | Fields |
|---|---|
| KPI cards | Total Sales, Total Profit, Profit Margin %, Total Quantity |
| Ribbon / line chart | Month vs Sales and Profit |
| Treemap | Category > Sub-Category by Sales |
| Table or funnel | Region / State by Sales |
| Pie chart | Segment by Sales |
| Gauge | Profit Margin % |
| Slicers | Year, Region, Category, Segment |

---

## 7. Key Insights

> Fill in after building the report, for example:
> - Region with the highest sales:
> - Most and least profitable sub-category:
> - Effect of high discounts on profit:
> - Segment contributing the most revenue:

---

## 8. Skills Demonstrated

Data cleaning · Data modelling · DAX · Dashboard design · Business storytelling

---

## 9. How to Use

1. Open `Superstore_Dashboard.pbix` in Power BI Desktop.
2. If prompted, update the CSV path under **Transform data > Data source settings**.
3. Use the slicers to filter the report.
