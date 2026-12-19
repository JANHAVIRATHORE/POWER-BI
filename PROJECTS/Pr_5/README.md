# 🎨 Asian Paints | Business Intelligence Dashboard

<p align="center">
  <strong>A Power BI dashboard for exploring revenue, profitability, regional performance, products, dealers, and business trends.</strong>
</p>

<p align="center">
  📊 <strong>Power BI</strong> &nbsp;·&nbsp; 📈 <strong>Business Analytics</strong> &nbsp;·&nbsp; 🧭 <strong>Interactive Reporting</strong>
</p>

---

## 🌷 Project at a Glance

**Asian Paints Executive Dashboard** is an interactive business intelligence project built in **Microsoft Power BI Desktop**. It brings key business performance indicators together in one report, helping users explore performance across time, geography, product categories, and dealer segments.

The report contains five connected pages, with navigation and slicers to make analysis easier. The report's stated data coverage is **January 2022 – December 2025**.

| Project detail | Information |
|---|---|
| Project name | Asian Paints Executive Dashboard |
| File format | `.pbix` |
| Main tool | Microsoft Power BI Desktop |
| Report pages | 5 |
| Data coverage shown in report | Jan 2022 – Dec 2025 |
| Currency presentation | Indian Rupees (₹), in Crores unless otherwise noted |
| Author | **JANHAVI RATHORE** |

## ✨ Dashboard Highlights

- **Executive overview:** a quick view of revenue, profit, orders, margin, and target achievement.
- **Regional analysis:** compare regions and states using maps, charts, and performance tables.
- **Product analytics:** explore product revenue, profit, margin, and inventory turnover.
- **Dealer analytics:** review dealer revenue, profit, scores, ratings, and activity.
- **Trends & forecasting:** compare current and previous-year performance, review growth trends, and view the six-month outlook visual.
- **Interactive filtering:** narrow the report using fiscal year, region, zone, state, product category, and dealer type filters where available.

## 🗂️ Report Pages

### 1. Executive Overview
The landing page gives a high-level summary of business performance.

**Includes:**
- KPI cards for revenue, profit, orders, profit margin, and achievement.
- Monthly revenue and target comparison.
- Revenue trend over time.
- Revenue distribution by product category.
- Geographic revenue view.
- Filters for fiscal year, region, zone, state, product category, and dealer type.

### 2. Regional Performance
Designed to compare business performance across the geographic hierarchy.

**Includes:**
- Revenue by region and state.
- Revenue versus target and achievement analysis.
- Profit margin comparisons.
- Geographic map visual.
- Regional and state-level comparison charts.
- Filters for fiscal year, region, zone, state, product category, and dealer type.

### 3. Product Analytics
Focuses on product and category-level performance.

**Includes:**
- Product revenue, product profit, and product margin KPIs.
- Revenue and profit comparisons by product.
- Category-level revenue distribution.
- Inventory turnover analysis.
- Product-level detail table.
- Fiscal-year and business-segment filters.

### 4. Dealer Performance
Provides a view of dealer contribution and performance.

**Includes:**
- Dealer revenue, profit, orders, and active-dealer KPIs.
- Average revenue per dealer and dealer score indicators.
- Dealer revenue by city and dealer.
- Dealer-type comparisons.
- Dealer rating distribution and revenue buckets.
- Geographic dealer view and monthly activity trends.

### 5. Trends & Forecasting
Brings together historical comparisons and the report's forward-looking visual.

**Includes:**
- Year-over-year revenue and profit growth.
- Current-year versus previous-year trends.
- Cumulative revenue comparison.
- Year-to-date revenue and profit indicators.
- Actual-versus-target scorecard.
- A six-month revenue outlook visual with upper and lower forecast bands.

## 🎛️ Interacting with the Dashboard

1. Open the **Overview** page to start with the business summary.
2. Use the page navigation menu to move between the five report pages.
3. Select a value in a slicer (for example, a fiscal year, region, or category) to filter the page.
4. Select chart elements to cross-filter or highlight related visuals when supported.
5. Clear slicer selections to return to a broader view.
6. Hover over visuals to view Power BI tooltips, where available.

> **Tip:** Try selecting one region or product category and then compare the results across the other report pages.

## 🧮 Metrics & Business Terms

The report uses a collection of Power BI measures, including:

| Metric / measure family | What it helps analyze |
|---|---|
| Revenue (Cr) | Revenue presented in ₹ Crores |
| Profit (Cr) | Profit presented in ₹ Crores |
| Profit Margin % | Profitability relative to revenue |
| Revenue Achievement % | Revenue performance against target |
| Revenue YoY % | Revenue growth compared with the previous year |
| Profit YoY % | Profit growth compared with the previous year |
| Product Revenue / Product Profit | Product-level contribution |
| Inventory Turnover | Inventory movement relative to average closing stock |
| Dealer Revenue / Dealer Profit | Dealer-level business contribution |
| Dealer Score / Rating | Dealer performance indicators |
| Forecast Revenue (Cr) | Forecast series shown in the outlook visual |

**Reporting notes shown in the dashboard**
- Monetary values are displayed in **₹ Crores**, unless a visual explicitly uses another unit (for example, ₹ Lakh).
- **PY** means *Previous Year*.
- The report includes the note: *“Targets normalized 1:10 from FactTargets.”* Interpret target comparisons with that modelling note in mind.

## 🧱 Data Model

The embedded Power BI model includes a dedicated **`_Measures`** table and dimension tables. The report references fields and tables including:

- `DimCategory`
- `DimCity`
- `DimDate`
- `DimDealer`
- `DimDealerType`
- `DimGeography`
- `DimPriceTier`
- `FactTargets`
- `FactInventory`

The report also uses fields for categories, products, regions, zones, states, dealers, dates, and locations. The exact source-file inventory and full transformation logic are not documented in this README; check the Power Query queries and model view in Power BI Desktop for the complete source and relationship details.

## 🛠️ Tools & Technologies

- **Microsoft Power BI Desktop** — report authoring and dashboard visuals.
- **Power Query** — data connection and preparation within the Power BI project.
- **DAX (Data Analysis Expressions)** — measures and KPI calculations.
- **Power BI data model** — dimensions, facts, and relationships.
- **Custom report theme** — `AsianPaintsTheme`, with a coordinated blue-led palette and supporting accent colours.

## 🚀 How to Open the Project

1. Install and open **Microsoft Power BI Desktop**.
2. Download or copy `AsianPaints_Dashboard.pbix` to your computer.
3. Double-click the `.pbix` file, or use **File → Open report** in Power BI Desktop.
4. Wait for the report and model to load.
5. Navigate through the report pages using the page navigation menu.

### 🔄 If the Data Source Path Needs Updating

If Power BI displays a **DataSource.NotFound** or file-path error, the report is looking for a source file at a location that is not available on your computer.

To resolve it:

1. Open the PBIX file in Power BI Desktop.
2. Select **Home → Transform data** to open Power Query Editor.
3. In the Queries pane, select the query showing the error.
4. Open **Home → Data source settings** or inspect the query's **Source** step.
5. Replace the old file path with the correct location of your dataset.
6. Select **Close & Apply**.
7. Select **Home → Refresh** and confirm that the visuals load correctly.

For example, if a query refers to `C:\AsianPaints\Data\DimProduct.csv`, update it to the actual location of `DimProduct.csv` on your machine. Keep the expected file name and table structure consistent with the query.

> **Important:** The `.pbix` file contains the report and its embedded model, but external source files may still be required for a successful refresh. The PBIX file alone does not guarantee that another computer has access to the original source paths.

## 📁 Suggested Repository Structure

If you are publishing the project to GitHub, you can organize the files like this:

```text
AsianPaints-Dashboard/
│
├── AsianPaints_Dashboard.pbix
├── README.md
│
└── Data/                       # Add source data here if you are permitted to share it
    ├── DimProduct.csv
    ├── ...
```

Only include source datasets if you have permission to redistribute them. If the datasets are private or too large, keep them outside the repository and document how to obtain them.

## 📌 Notes & Limitations

- The reporting period stated in the dashboard is **Jan 2022 – Dec 2025**; this is the report's displayed coverage, not a guarantee that future refreshes will contain the same period.
- Forecast visuals should be treated as analytical estimates, not guaranteed future results.
- KPI values depend on the loaded data, model relationships, filters, and DAX definitions.
- Validate source paths and refresh the model before relying on updated figures.
- This README describes the report structure visible in the supplied PBIX. It does not certify the accuracy of the underlying business data.

## 💡 Possible Future Enhancements

- Add a dedicated data dictionary for every source table and column.
- Document key DAX formulas and business definitions.
- Add a refresh timestamp and data-quality checks.
- Add drill-through pages for deeper product, dealer, and regional investigation.
- Publish the report to Power BI Service with suitable access permissions, if required.

## 👩‍💻 Author

**JANHAVI RATHORE**

*Created with curiosity, data, and a little dashboard creativity.* ✨

---

<p align="center">
  <strong>Thank you for exploring the Asian Paints Executive Dashboard!</strong><br>
  <sub>Turning business data into clearer insights. 💙</sub>
</p>
