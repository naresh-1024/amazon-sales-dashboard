# Amazon India Sales Dashboard

An Excel dashboard that analyses 10,000 Amazon India orders (Jan 2024 – Aug 2026) to show how the business is performing across sales, products, order outcomes, payments, fulfillment and states.

## Files

| File | Description |
|------|-------------|
| `Amazon_Sales_Dashboard.xlsx` | The workbook with the raw data and the dashboard |

## Workbook structure

- **Data** – the raw order data (10,000 rows, 13 columns).
- **Dashboard** – KPI cards and charts. The small summary tables that feed the charts are on the right side of this sheet (from column V onward).

## Data columns

`Order_ID`, `Order_Date`, `Category`, `Product`, `Quantity`, `Unit_Price_INR`, `Discount_Pct`, `Total_Sales_INR`, `Profit_INR`, `Payment_Method`, `Fulfillment`, `Order_Status`, `Ship_State`

## Dashboard sections

### 1. Overall Sales & Profit Performance
*How is the business performing overall?*
- KPI cards: Total Sales, Total Profit, Total Orders, Total Units Sold, Average Order Value, Profit Margin %
- Monthly Sales & Profit trend chart

### 2. Category & Product Performance
*Which products and categories are driving the business?*
- Category-wise Sales, Profit and Units Sold
- Top 10 Products by Sales

### 3. Order Status & Revenue Loss
*How many orders are completed and how many are being lost?*
- Delivered, Shipped, Returned and Cancelled orders
- Return Rate % and Cancellation Rate %
- Order status chart and category-wise returns & cancellations

### 4. Payment, Fulfillment & Geographic Performance
*Which payment methods, fulfillment methods and states generate business?*
- Sales and Profit by Payment Method
- Sales and Profit by Fulfillment Method
- State-wise Sales, Profit and Orders

## Key figures

| Metric | Value |
|--------|-------|
| Total Sales | ₹15,57,89,893.89 |
| Total Profit | ₹3,31,67,008.49 |
| Total Orders | 10,000 |
| Total Units Sold | 24,926 |
| Average Order Value | ₹15,578.99 |
| Profit Margin | 21.29% |
| Return Rate | 4.85% |
| Cancellation Rate | 5.00% |

Totals include all order statuses (Delivered, Shipped, Returned, Cancelled).

## How it works

- Dashboard figures are Excel formulas (`SUMIFS`, `COUNTIFS`, `SUM`, `INDEX/MATCH`, `LARGE`) that read from the **Data** sheet, so they update if the data changes.
- Chart values are shown in **₹ Lakhs** (1 Lakh = 1,00,000).
- The Top 10 Products table re-ranks itself automatically.

## How to use

1. Download `Amazon_Sales_Dashboard.xlsx`.
2. Open it in Microsoft Excel (or LibreOffice Calc).
3. Go to the **Dashboard** sheet.

> GitHub shows `.xlsx` files as a download only, so charts will not preview in the browser. See the screenshots below (add yours to an `images` folder).

## Screenshots

<!-- ![Dashboard](images/dashboard.png) -->

## Tools

Microsoft Excel
