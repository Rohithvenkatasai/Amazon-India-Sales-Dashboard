# Amazon India Sales Dashboard

**Student:** Mankena Rohith Venkata Sai | **Tool used:** Microsoft Excel (.xlsx) | Sapphire IQ Data Analyst Internship

## 1. Project overview
This dashboard helps management monitor recorded order value, profitability, products, order outcomes and channel performance without reviewing individual transactions. It brings the key measures and four areas of the project brief into a single interactive Excel dashboard.

## 2. Dataset
The original internship dataset, [Amazon_Sales_Data_India.xlsx](data/Amazon_Sales_Data_India.xlsx), contains 10,000 rows and 13 columns from 1 January 2024 through 30 August 2026. Each row has a unique order ID. The four objectives are overall sales/profit, categories/products, order statuses and returns/cancellations, and payment/fulfillment/state performance.

## 3. Data preparation
- Preserved the source Excel file byte for byte; calculations use the separate Data worksheet.
- Checked all 13 source fields for blanks, full-row duplicates, and duplicate order IDs; found none. Reviewed numeric fields and parsed ISO order dates as dates. No source records were rejected or imputed.
- Created Year and Month (YYYY-MM) fields for filtering and monthly aggregation; retained the supplied sales, profit, quantity and status values.
- Reported sales and profit exactly as supplied for all statuses. Returned and cancelled orders carry positive recorded values, so their combined recorded value is shown as at risk, not verified realized revenue loss. Filtering to Delivered isolates completed orders.

## 4. KPI definitions
- Total recorded sales = SUM of Total_Sales_INR for matching records.
- Total recorded profit = SUM of Profit_INR for matching records.
- Unique orders = count of matching order IDs (verified unique at source).
- Units sold = SUM of Quantity for matching records.
- Average order value = recorded sales / unique orders.
- Profit margin = recorded profit / recorded sales.
- Status orders = count of matching orders for each status. Return and cancellation rates = returned or cancelled orders / all selected orders, respectively.
- At-risk recorded value = sum of recorded sales of returned and cancelled orders.
- All grouping totals use SUMIFS and COUNTIFS. The denominator excludes orders outside the filters; undefined ratios display n.a. The top 10 products use filtered sales rank, with ties resolved by source product list order.

## 5. Dashboard preview
![Dashboard](screenshots/dashboard.png)

[Excel dashboard](dashboard/Amazon_India_Dashboard.xlsx) | [Dashboard PDF](screenshots/dashboard.pdf)

## 6. Key findings
1. Total recorded sales were ₹15.58 crore and profit ₹3.32 crore, yielding a 21.29% margin across 10,000 orders. This is a recorded-value measure rather than net revenue.
2. Electronics & Mobiles accounted for about 79.32% of sales (₹12.36 crore). The concentration makes performance sensitive to changes in high-value electronics orders; the five categories merit separate monitoring.
3. Returned and cancelled orders account for 985 orders (9.85%) and approximately ₹1.56 crore of recorded value at risk. Apparel & Fashion and Electronics & Mobiles had 258 and 300 such orders respectively.
4. UPI led payments with ₹7.85 crore recorded sales (50.4% of total). Amazon FBA generated ₹2.29 crore recorded profit. These are the leading payment and fulfillment channels, not evidence of comparative cost efficiency.
5. Maharashtra led state recorded sales at ₹2.96 crore, followed by Karnataka (₹2.44 crore) and Delhi (₹2.24 crore), giving management priority markets to review.

## 7. Recommendations
1. Prioritize investigation of return and cancellation reasons by category, starting with Electronics & Mobiles and Apparel & Fashion. Track confirmed refunded amounts before treating order value as lost revenue.
2. Monitor electronics inventory availability and supplier risk closely given the category's sales concentration; compare category margin and order reliability before changing assortment.
3. Review UPI payment reliability and Amazon FBA service cost alongside state demand, then target improvements in the highest-volume markets rather than allocating resources purely by revenue.

## 8. How to use the dashboard
Open the workbook in Microsoft Excel. On the Dashboard sheet, choose a Year, Category, State or Status from the yellow dropdown filter cells; select All to clear any filter. The native Excel formulas drive the KPI cards, tables and editable charts. Use the Analysis tab for full monthly and group calculations, Data for prepared records, and Checks for the independent all-source total reconciliation. The dropdown controls are formula-based filters, not native PivotTable slicers.

## 9. Limitations
The dataset is historical and does not include refund amounts, fulfilment cost, order-level customer identifiers, inventory, or independent confirmation of revenue recognition. Positive sales and profit on returned/cancelled orders prevent calculating actual realized revenue losses. The last year ends in August 2026 and is not directly comparable to full years without accounting for the partial period. The screenshot/PDF show the unfiltered saved view; Excel is required for interactive filtering.
