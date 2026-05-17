# E-Commerce Sales & Supply Chain Logistics Dashboard

A Power BI dashboard analyzing **$33.9M+ in sales across 1,465 orders**, designed to convert raw e-commerce and supply chain data into actionable business intelligence for inventory optimization, logistics efficiency, and profitability improvement.

---

## Business Problem & Objective

E-commerce operations generate high volumes of transactional and logistical data that, without proper analysis, obscure critical inefficiencies — overstocked low-performing SKUs, supply chain bottlenecks, and missed seasonal demand peaks.

**Objective:** Transform raw sales and order data into a structured decision-support tool that enables management to:
- Optimize inventory allocation based on product performance tiers
- Monitor and reduce order cancellation and rejection rates
- Identify revenue trends across territories and time periods

---

## Key Insights & KPIs

| KPI | Value |
|---|---|
| Total Sales Revenue | $33.9M+ |
| Total Orders | 1,465 |
| Territories Covered | Canada, Northwest, France, UK |
| Order Statuses Tracked | Approved, In Process, Shipped, Cancelled, Rejected, Backordered |

- **Top & Bottom 10 Products:** Identifies which SKUs drive revenue vs. which consume inventory capital with minimal return
- **YoY Monthly Sales Trend:** Pinpoints peak seasons and growth/decline cycles for demand forecasting
- **Geographical Distribution:** Breaks down sales volume and order concentration by territory
- **Supply Chain Bottleneck Monitoring:** Order status breakdown exposes where fulfillment failures occur (cancellations, rejections, backorders)

---

## Dashboard Structure

### View 1 — Sales Performance
Covers revenue totals, geographical territory breakdown, top/bottom product rankings, and time-series YoY sales comparison.

![Sales View](screenshots/sales-performance.png)

### View 2 — Operations & Logistics Efficiency
Covers order status distribution across the fulfillment pipeline, supply chain bottleneck identification, and cancellation/rejection rate monitoring.

![Operations View](screenshots/operations-efficiency.png)
---

## Technical Stack & Process

**Tools:** Power BI · Power Query · DAX

### ETL Pipeline (Power Query)
- Ingested and merged raw sales and logistics tables from source files
- Handled null values, data type normalization, and column standardization
- Built a clean, query-folded data model optimized for reporting performance

### Data Modeling & DAX
- Designed a star schema with clearly defined fact and dimension tables
- Authored advanced DAX measures including:
  - YoY Sales Growth %
  - Order Cancellation Rate
  - Territory-level Revenue Share
  - Rolling Monthly Sales Aggregations

---

## Repository Contents

```
├── /screenshots           # Dashboard screenshots
├── dashboard.pbix         # Power BI project file
└── README.md
```