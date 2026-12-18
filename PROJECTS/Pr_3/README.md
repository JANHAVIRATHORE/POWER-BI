# 💙 HDFC Bank Business Intelligence Dashboard

<p align="center">
  **An interactive banking analytics report built with Microsoft Power BI**
  <br>
  <em>Explore deposits, loan portfolios, targets, and branch performance — all in one place. ✨</em>
</p>

---

## 🌷 Project Overview

The **HDFC Bank Business Intelligence Dashboard** is a multi-page Power BI report designed to explore key banking performance indicators. It brings together deposit analysis, loan portfolio information, and branch-level performance in an interactive visual format.

The report contains three pages:

1. **Deposit vs Targets** — compares actual deposits with deposit targets and highlights achievement, growth, product, and branch-level results.
2. **Loan Portfolio** — summarizes the loan book and EMI collections, with comparisons across products and locations.
3. **Branch Performance** — provides a branch and transaction-focused view, including regional comparisons and target achievement.

The dashboard uses KPI cards, charts, a map, slicers, and detail tables to make the information easier to explore.

## 🎯 Project Objectives

- Present banking performance information in a clear, visual report.
- Compare actual deposits with assigned deposit targets.
- Monitor target achievement and deposit growth.
- Explore the loan book and EMI collection measures.
- Compare performance across products, regions, zones, cities, and branches.
- Provide interactive filtering for focused analysis.
- Practice business intelligence reporting and dashboard development with Power BI.

## 📊 Dashboard Pages & Features

### 1. Deposit vs Targets

This page focuses on deposit performance and target tracking.

| Visual / Measure | Purpose |
|---|---|
| **Total Deposits (₹ Cr)** KPI | Shows the total deposit amount in crore units |
| **Total Deposit Targets (₹ Cr)** KPI | Shows the total deposit target in crore units |
| **Deposit Growth %** KPI | Displays the deposit growth percentage |
| **Target Achievement %** KPI | Displays achievement against deposit targets |
| **Deposits vs Targets by Month** | Compares monthly deposits with monthly targets |
| **Deposits by Year / Quarter / Month** | Shows deposit movement over time |
| **Deposits by Product** | Compares deposits across products |
| **Deposit Map** | Displays deposit information by city and geographic hierarchy |
| **Branch Detail Table** | Includes region, zone, city, branch, deposits, targets, variance, achievement, and growth |
| **Insight Cards** | Highlights achievement and top-performing product, region, and branch |
| **Slicers** | Supports filtering of the report |

### 2. Loan Portfolio

This page provides an overview of the loan book and EMI collection.

| Visual / Measure | Purpose |
|---|---|
| **Total Loan Book (₹ Cr)** KPI | Shows the total loan book in crore units |
| **Loan Positions** KPI | Shows the number of loan positions |
| **EMI Collection (₹ Cr)** KPI | Shows EMI collection in crore units |
| **Average Outstanding per Position (₹)** KPI | Shows average outstanding amount per loan position |
| **EMI Collection Trend** | Shows EMI collection over time |
| **Loan Book by Product** | Compares loan book values across products |
| **Product Treemap** | Provides a visual comparison of product contribution |
| **Loan Book Map** | Displays loan book information by city and location hierarchy |
| **Loan Product Distribution** | Shows the distribution of the loan book by product |
| **Loan Detail Table** | Includes region, zone, city, branch, loan book, EMI collection, loan positions, and average outstanding |
| **Insight Cards** | Highlights top-performing product, region, and branch |
| **Slicers** | Supports interactive filtering |

### 3. Branch Performance

This page focuses on branch-level and transaction-related performance.

| Visual / Measure | Purpose |
|---|---|
| **BranchID** KPI | Displays the branch identifier measure used in the report |
| **TransactionID** KPI | Displays the transaction identifier measure used in the report |
| **Amount** KPI | Displays the amount measure |
| **Target Achievement %** KPI | Displays target achievement |
| **Branch / Location Map** | Shows deposit information by city and location hierarchy |
| **Transactions by Location** | Compares transaction identifiers across geographic levels |
| **Transaction Trend** | Shows transaction activity over time |
| **Deposits and Amount by Region** | Compares deposits and amount across regions |
| **Transactions by Type** | Shows the distribution of transactions by transaction type |
| **Branch Performance Table** | Includes region, zone, city, branch, deposits, loan book, transactions, and target achievement |
| **Insight Cards** | Highlights achievement and top-performing product, region, and branch |
| **Slicers** | Supports interactive filtering |

*The descriptions above reflect the fields and visual types configured in the supplied PBIX report. Actual values and business conclusions should be read from the report after opening it in Power BI.*

## 🧭 Interactive Features

The report includes slicer visuals and interactive charts to support exploration. Depending on the configured visual interactions, users can:

- Filter the report by available business dimensions.
- Compare results across regions, zones, cities, and branches.
- Explore product-level deposit and loan information.
- Review trends over time.
- Select chart elements to cross-filter related visuals.
- Inspect detailed figures in the report tables.

To return to an overall view, clear the selected slicer or chart filters.

## 🧰 Tools & Technologies

- **Microsoft Power BI Desktop** — report creation and data visualization.
- **Power Query** — Power BI environment for data import and transformation.
- **DAX (Data Analysis Expressions)** — Power BI formula language used for measures and calculations where configured.
- **Power BI Report Visuals** — KPI cards, column and bar charts, line charts, donut charts, treemaps, maps, and tables.

## 📁 Project Structure

```text
HDFC-Bank-Dashboard/
│
├── HDFC_Bank.pbix
└── README.md
```

- `HDFC_Bank.pbix` — the Power BI report containing the three dashboard pages, visuals, and report configuration.
- `README.md` — project documentation.

> **Data-source note:** The supplied file is the PBIX report. A separate source-data file was not included with the upload, so the original dataset name, row count, column count, and exact source connection are not specified in this documentation.

## 🚀 How to Open the Project

1. Install **Microsoft Power BI Desktop**.
2. Download `HDFC_Bank.pbix`.
3. Open the PBIX file in Power BI Desktop.
4. If Power BI asks for credentials or a data-source location, follow the prompt and reconnect to the original source if required.
5. Refresh the report when the source connection is available and updated data is needed.
6. Open each report page:
   - Deposit vs Targets
   - Loan Portfolio
   - Branch Performance
7. Use slicers, charts, maps, and tables to explore the report.

### 💡 Tips for Exploring

- Start with the KPI cards to understand the selected report view.
- Use the Deposit vs Targets page to compare deposits with targets.
- Use the Loan Portfolio page to explore loan book and EMI collection measures.
- Use the Branch Performance page to examine branch and transaction-related information.
- Clear filters when you want to return to the overall report view.

## 📚 Skills Demonstrated

This project demonstrates practice with:

- Building a multi-page Power BI report.
- Designing KPI cards for banking measures.
- Comparing actual values with target values.
- Visualizing time-based trends.
- Exploring product and geographic performance.
- Creating map-based business views.
- Presenting detailed branch-level information in tables.
- Using slicers and interactive report visuals.
- Organizing banking metrics into a business intelligence dashboard.

## 🌱 Possible Future Enhancements

The report could be extended with:

- Month-over-month and year-over-year comparisons.
- A dedicated deposit variance analysis page.
- Branch ranking by target achievement.
- Loan delinquency or overdue analysis, if suitable data is available.
- Deposit and loan customer segmentation.
- Drill-through pages for individual branches.
- KPI definitions and a data dictionary.
- A written summary of key findings and business recommendations.

These are suggested improvements, not features claimed to be present in the current report.

## 👩‍💻 Author

**JANHAVI RATHORE**

*Data Analytics | Microsoft Power BI | Business Intelligence*

---

<p align="center">
  Made with curiosity, creativity, and a passion for data 💙
  <br>
  **Thank you for exploring this project!**
</p>
