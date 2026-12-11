# Supply Chain & Delivery Performance Dashboard (Power BI)

### 1. Executive Overview
![Executive Overview](executive_overview.png)

### 2. Logistics & Delivery Bottlenecks
![Logistics & Bottlenecks](logistics_bottlenecks.png)

## Project Overview
An interactive two-page Power BI report analyzing **180,000+ orders** from the DataCo Smart Supply Chain dataset to evaluate revenue performance, profit margins, and shipping SLA bottlenecks across global markets and shipping tiers.

## Data Modeling & Technical Highlights
* **Star Schema Architecture:** Built a dedicated `Dim_Date` dimension table with custom chronological sorting keys (`Year-Month Sort`) linked to the cleaned `DataCoSupplyChainDataset` fact table.
* **Custom DAX Measures:** Created centralized KPIs in a `_Measures` table including `Total Sales`, `Total Profit`, `Profit Margin %`, `On-Time Delivery %`, `Late Delivery Risk %`, and `Avg Shipping Delay Days`.
* **Interactive Filtering:** Configured cross-filtering slicers across `Shipping Mode` and `Market` to isolate operational bottlenecks.

## Key Analytical Findings
* **Overall Performance:** Generated **$5.0M** in total sales and **$511K** in profit (**10.9%** profit margin) across **21K** orders, with an overall **On-Time Delivery rate of 17.6%**[cite: 4].
* **Shipping Tier vs. Geography:** **54.3%** of orders carry late-delivery risk, and this rate remains consistent across all global markets (`Africa`, `Europe`, `LATAM`, `Pacific Asia`, `USCA`)—indicating that delays stem from **shipping tier execution** rather than regional geography[cite: 5].
* **Tier Bottlenecks:** **Second Class** averages ~2.0 days behind schedule and **First Class** exhibits ~95% late-delivery risk due to tight SLA windows, whereas **Standard Class** reliably meets its scheduled delivery window[cite: 5].

## Files in This Repository
* `Supply_Chain_Portfolio.pbix` — Complete Power BI Desktop file (Data Model, DAX measures, and visuals)
* `Supply_Chain_Dashboard.pdf` — Exported static PDF report
* `executive_overview.png` & `logistics_bottlenecks.png` — Dashboard page previews
