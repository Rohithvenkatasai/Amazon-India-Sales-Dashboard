# Business Insights — Amazon India Dashboard

## Executive summary
The source contains **10,000 order records**, from **2024-01-01 through 2026-08-30**, and 10,000 distinct order IDs.

- Recorded sales: **₹155,789,893.89**.
- Recorded profit: **₹33,167,008.49**.
- Profit margin: **21.29%**.
- Units recorded: **24,926**.
- Average order value: **₹15,578.99**.

## 1. Sales and Profit
Monthly performance is charted to reveal variation in recorded sales and profit throughout the supplied period. Compare months within each selected year, and consider seasonality rather than treating all month-to-month movement as structural growth.

## 2. Category and Product Performance
- Largest sales category: **Electronics & Mobiles**, with **₹123,569,507.07** in recorded sales (79.32% of the dataset total).
- Top product by recorded sales: **Laptop Backpack** at **₹26,529,187.41**.
- The dashboard additionally compares category profit and units sold to distinguish high-value categories from high-volume categories.

## 3. Order Status and Revenue Risk
- Delivered: **8,147**; shipped: **868**; returned: **485**; cancelled: **500**.
- Return rate: **4.85%**; cancellation rate: **5.00%**.
- Returned and cancelled order records together account for **₹15,648,742.64** of recorded order value, a potential exposure rather than a confirmed revenue loss.

### Management action
Investigate categories with a higher share of returned and cancelled orders, and break down their order outcomes by fulfillment method and state using the filters.

## 4. Payment, Fulfillment and Geographic Performance
- Highest recorded sales by payment method: **UPI**, **₹78,515,436.26**.
- Highest recorded sales by fulfillment method: **Amazon (FBA)**, **₹107,528,288.07**.
- Highest recorded state-wise sales: **Maharashtra**, **₹29,554,237.21**.

### Management action
Compare payment methods and fulfillment channels by both sales and profit rather than solely by order volume. Prioritize deeper analysis in high-sales states without assuming higher sales automatically mean higher margin.

## Interpretation caveat
`Total_Sales_INR` is nonzero for some Returned and Cancelled records. Sales and profit values in the source are aggregated without assuming refunds, reversals, fees, realized revenue, or inventory valuation. Neither confirmed net revenue loss nor refund expense can be derived from the provided 13 columns alone.

## Dashboard filters
All calculations and charts respond to year, category, ship state, and order status. Filtering to only returned or cancelled orders changes the denominator of rates to the selected subset; reset filters for the full-dataset rates above.