# Amazon India Sales Dashboard

**Sapphire IQ | Data Analyst Internship Project**

An interactive, responsive business-intelligence dashboard built using the supplied **Amazon Sales Data India.xlsx** dataset. The dashboard provides management-level insights across sales, profitability, product performance, order outcomes, payments, fulfillment, and Indian states.

## Launch the dashboard

1. Open **`index.html`** in Chrome, Edge, Firefox, or Safari. It works offline and does not require Python, Tableau, or a database.
2. Use the **Year**, **Category**, **State**, and **Order Status** filters.
3. Navigate between **Overview**, **Categories & Products**, **Order Status & Loss**, and **Payments, Fulfillment & States**.
4. To publish online, enable **GitHub Pages** with the repository's root folder as the source.

## KPIs — full dataset (unfiltered)

| KPI | Value |
|---|---:|
| Total recorded sales | ₹155,789,893.89 |
| Total recorded profit | ₹33,167,008.49 |
| Distinct orders | 10,000 |
| Units sold | 24,926 |
| Average order value | ₹15,578.99 |
| Profit margin | 21.29% |
| Delivered orders | 8,147 |
| Shipped orders | 868 |
| Returned orders | 485 |
| Cancelled orders | 500 |
| Return rate | 4.85% |
| Cancellation rate | 5.00% |

**Date range:** 2024-01-01 to 2026-08-30. **Source records:** 10,000.

## Features mapped to requirements

1. **Overall Sales & Profit Performance:** six KPI cards, monthly sales and profit trend.
2. **Category & Product Performance:** category sales, profit, units, and top 10 products.
3. **Order Status & Revenue Loss:** delivered/shipped/returned/cancelled counts, return/cancellation rates, category losses, and affected recorded order values.
4. **Payment, Fulfillment & Geographic Performance:** payment and fulfillment sales/profit, state sales/profit/orders.

## Repository contents

- `index.html` — complete interactive dashboard with locally embedded dataset; no third-party JavaScript dependency.
- `data/amazon_india_sales_clean.csv` — source data exported to a clean, readable CSV (same 10,000 records and 13 columns).
- `docs/business_insights.md` — business findings, calculation definitions, and caveats.
- `docs/data_quality.md` — inspection notes and assumptions.
- `screenshots/` — optional screenshots for the GitHub README once captured from your browser.

## Data interpretation

The dataset includes positive `Total_Sales_INR` values on **Returned** and **Cancelled** orders. The dashboard therefore describes this column as **recorded order value**, not verified realized or net revenue, and presents the value for returned/cancelled orders as **at-risk recorded order value**, not independently verified loss. Similarly, `Profit_INR` values are summed exactly as supplied.

If desired, filter Order Status to **Delivered** to inspect delivered-order financials only.

## Calculations

- Total Sales = SUM(`Total_Sales_INR`)
- Total Profit = SUM(`Profit_INR`)
- Total Orders = COUNT DISTINCT(`Order_ID`)
- Total Units = SUM(`Quantity`)
- Average Order Value = Total Sales / Total Orders
- Profit Margin % = 100 × Total Profit / Total Sales
- Return Rate % = 100 × distinct returned orders / distinct orders
- Cancellation Rate % = 100 × distinct cancelled orders / distinct orders

These order rates are calculated **within the currently selected filters**.

## Tech stack

HTML5, CSS3, JavaScript, SVG visualization, CSV, Excel (input). No installation is required for viewing the dashboard.

## GitHub Pages deployment

1. Create a **public** GitHub repository named `Amazon-India-Sales-Dashboard`.
2. Upload **the contents** of this project folder (keep `index.html` at the repository root).
3. Open **Settings → Pages**, select **Deploy from a branch**, set branch to `main` and folder to `/(root)`, then save.
4. After GitHub Pages publishes, use the URL displayed on its Pages settings screen as the live dashboard link.
5. Submit the repository URL in the Sapphire IQ project form.

**Dataset sharing:** Publish the CSV only if sharing is permitted under the internship's policies. Otherwise omit `data/` from a public repo. Note that `index.html` itself embeds the underlying dataset, so a public live dashboard also publicly exposes the data. Obtain permission before publishing either.

## Project acknowledgements

Created for the Sapphire IQ Data Analyst Internship based on the internship-provided project requirements and Excel dataset.