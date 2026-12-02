# Retail Sales Dashboard in Power BI

A four-page Power BI report for a fictional multichannel retailer (NOVA STORE) that sells through its own stores, Shopify, Mercado Libre and Amazon. It answers the questions a store owner or sales manager asks every month: how sales and profit compare with last year, which products carry the business, which customers are worth keeping, and what needs to be reordered.

The project is saved in **PBIP format**, so the data model, the DAX measures and every report page are plain text files that can be read and reviewed here on GitHub.

Tools: Power BI Desktop, Power Query, DAX. Every calculation is checked against the source data.

> The data is synthetic sample data created for this portfolio. All customer and product names are fictional.

---

## Report pages

### 1. Sales Summary
Year-to-date sales, net profit, net margin and average order value against the same period of the prior year, with monthly trend lines, sales by channel and the top 10 products with their gross margin.

![Sales Summary](assets/01_sales_summary.png)

### 2. Product Performance
Buttons switch every chart between sales, profit and units (field parameter). A Pareto chart shows how many products make up 80% of the selected metric, and the detail table classifies each product as A, B or C.

![Product Performance](assets/02_product_performance.png)

### 3. Customer Insights
Active, new and returning customers, repeat purchase rate and revenue per customer. Customers are scored 1 to 5 on recency, frequency and monetary value (RFM) and grouped into Champions, Loyal, Potential, At Risk and Lost.

![Customer Insights](assets/03_customer_insights.png)

### 4. Inventory Health
Inventory value at cost, days of supply based on the last 90 days of demand, products below minimum stock and overstock value. The reorder list is sorted by urgency and suggests a quantity that covers the next 60 days.

![Inventory Health](assets/04_inventory_health.png)

---

## What is inside

**Data model**
- Star schema with a fact table of sales lines and dimensions for customers, products and a calendar table, plus inventory and accounts receivable tables.
- Power Query steps that clean the source workbook and translate its Spanish values into English for the report.

**DAX (about 110 measures)**
- Time intelligence: year-to-date and prior-year comparisons that stop at the last date with data, so partial months are compared fairly.
- Dynamic text and colors for variance labels (green up, red down) and conditional formatting.
- Pareto cumulative percentage and ABC classification that respond to the selected metric.
- RFM scoring by quintiles and customer segmentation using a disconnected segment table.
- Inventory metrics: days of supply, status (reorder now, healthy, overstock) and suggested reorder quantity.

**Report design**
- Custom JSON theme, left navigation bar with icon buttons, bookmarks and a reset-filters button.
- Custom report-page tooltip that shows product details on hover.
- Field parameter to switch metrics on the Product Performance page.
- A short definition for every KPI in its tooltip.

---

## How to open it

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. Clone or download this repository.
3. Copy `data/sample_data.xlsx` to `C:\Dashboards\Datos_Ejemplo_Plantilla_Dashboard.xlsx`, or update the file path in Power Query (Transform data → each table's `Origen` step).
4. Open `Ventas.pbip` and click **Refresh**.

## Structure

```
powerbi-retail-sales-dashboard/
├── Ventas.pbip                 # open this file in Power BI Desktop
├── Ventas.Report/              # report pages, visuals, bookmarks and theme (PBIR)
├── Ventas.SemanticModel/       # tables, relationships and DAX measures (TMDL)
│   └── definition/tables/Medidas.tmdl   # all DAX measures
├── data/sample_data.xlsx       # synthetic source data
└── assets/                     # screenshots used in this README
```

## Author

Carlos Daniel Torres Pillado · Data Analyst & Power BI Developer · [github.com/cdtorrespi](https://github.com/cdtorrespi)
