# Supply Chain & Logistics SLA Tracker

An interactive Excel MIS dashboard built on the **DataCo Smart Supply Chain** dataset to monitor order volume, revenue, profitability, and On-Time vs. Late delivery SLA performance across markets, regions, and shipping modes.

![Supply Chain & Logistics SLA Tracker Dashboard](dashboard-overview.png)

## Executive KPIs
- **Total Orders:** 180,519
- **Total Sales:** 36,784,735
- **Total Profit:** 3,966,903
- **Late Delivery %:** 55%

## Key Dashboard Components
- **KPI Header Row:** Dynamic cards linked to PivotTable summary cells (`Total Orders`, `Total Sales`, `Total Profit`, `Late Delivery %`).
- **On-Time vs. Late Delivery % by Shipping Mode:** Stacked 100% comparison highlighting SLA trade-offs across First Class, Same Day, Second Class, and Standard Class.
- **Late Deliveries by Region:** Reverse-ordered horizontal bar chart surfacing high-volume delay regions (led by Central America and South America).
- **Monthly Order Volume Trend:** Clean monthly line chart tracking order flow from Jan–Dec with 1,000-separator axis formatting.
- **Interactive Slicers:** Connected `Market`, `Shipping Mode`, and `Order Status` slicers wired via Report Connections across PivotTable sources.

## Data Preparation & Modeling (Power Query)
- Cleaned and transformed raw DataCo records in **Power Query**.
- Engineered SLA flags (`OTD Flag`) and calendar bucketing (`Start of Month`) to support consistent PivotTable aggregations.
- Separated raw/cleaned data (`Clean Data`), calculation layers (`Pivot Workings`), and presentation (`Dashboard`).

## How to Use
1. Download `Supply_Chain_SLA_Tracker.xlsx`.
2. Open the **Dashboard** tab.
3. Use **Market**, **Shipping Mode**, and **Order Status** slicers to filter views; click **Clear Filter** on each slicer to reset.
