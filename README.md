# Power BI Business Intelligence Dashboard: GDP, Customer & Sales Analysis

**Decision Support Systems (2025-26), Project 02: Data Processing and Visualization**
Miray Piyade (51149), IPCA (Instituto Politécnico do Cávado e do Ave), Erasmus

An interactive Power BI dashboard built on the data mart created in Project 01. It analyzes GDP by state, customer behavior, sales performance and product profitability through KPI cards, trend charts, customer segmentation and interactive slicers.

## Repository contents

| File | Description |
|------|-------------|
| [`DSS_P02_G_ERASMUS.pbix`](DSS_P02_G_ERASMUS.pbix) | Power BI report (open with [Power BI Desktop](https://powerbi.microsoft.com/desktop/)) |
| [`P02_MirayPiyade_51149.pdf`](P02_MirayPiyade_51149.pdf) | Project report |
| [`images/`](images) | Dashboard screenshots |

## Dashboard pages

### 1. Executive Dashboard
High-level overview of GDP performance and distribution by state: GDP by state (bar chart), GDP trend over years (line chart), GDP distribution (treemap), KPI cards and a year slicer.

![Executive Dashboard](images/executive-dashboard.jpg)

### 2. Customer Analysis
Customer profitability and segmentation: top customers by profit, revenue by customer category (pie chart), KPI cards and a customer category slicer.

![Customer Analysis](images/customer-analysis.jpg)

### 3. Sales Analysis
Sales performance and product profitability: monthly revenue trend, revenue vs. profit (combo chart), top products by profit, KPI cards and interactive filters.

![Sales Analysis](images/sales-analysis.jpg)

## Data model

Star-schema-oriented model with the sales fact table connected to the customer, date, stock item and other product-related dimensions, plus a state-level GDP table.

Main tables: `public_ft_sales`, `public_dim_customer`, `public_dim_date`, `States_GDP`

### Data preparation (Power Query)
- Data inspection (field names, data types, duplicates)
- Removal of unnecessary columns
- Handling of null and inconsistent values
- Data type conversion (date, decimal/whole number, text)
- Unpivot of year and category columns
- Relationship validation and month-year sort ordering
- Year and month date hierarchies

### DAX measures

| Measure | Formula |
|---------|---------|
| Total Revenue | `SUM(public_ft_sales[total_amount])` |
| Total Profit | `SUM(public_ft_sales[lineprofit])` |
| Total Customers | `DISTINCTCOUNT(public_ft_sales[customerid])` |
| Order Count | `DISTINCTCOUNT(public_ft_sales[orderid])` |
| Average Delivery Days | `AVERAGE(public_ft_sales[deliverydays])` |
| Average GDP | `AVERAGE(States_GDP[GDP])` |
| Max GDP | `MAX(States_GDP[GDP])` |
| Min GDP | `MIN(States_GDP[GDP])` |

## Interactive features
- Cross-filtering between visuals
- Dynamic slicers (year, customer category)
- KPIs that update with selections
- Top N filtering for the most profitable customers and products
- Time-series trend analysis

## Tools
Power BI Desktop, Power Query, DAX
