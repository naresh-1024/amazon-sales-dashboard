# Amazon India Sales Dashboard
**Student:** Naresh Kumar N | **Tool used:** Excel

## 1. Project overview
This dashboard analyses Amazon India sales to show what drives revenue and profit, and where sales are lost. It is meant for sales and operations managers deciding where to focus.

## 2. Dataset
10,000 orders and 13 columns, from 1 Jan 2024 to 30 Aug 2026. The dashboard covers overall performance with a monthly trend, categories and top products, order status, and payment, fulfilment and state performance.

## 3. Data preparation
- Checks done: no missing values or duplicate rows found; Order_Date is stored as a date.
- Fields created: Month (for the monthly trend) and Net Sales.
- Cancelled and returned orders: included in Gross Sales and excluded from Net Sales. Charts show all orders.

## 4. KPI definitions
- Gross Sales = sum of Total_Sales_INR
- Net Sales = Gross Sales − cancelled sales − returned sales
- Profit Margin % = Total Profit / Gross Sales
- Net Profit Margin % = Total Profit / Net Sales
- Average Order Value = Gross Sales / Total Orders
- Return Rate % = Returned Orders / Total Orders
- Cancellation Rate % = Cancelled Orders / Total Orders

## 5. Dashboard preview
![Dashboard](screenshots/dashboard.png)

## 6. Key findings
1. Gross sales are ₹15.58 Cr and net sales ₹14.01 Cr. Cancellations and returns account for about 10% of sales value.
2. Electronics & Mobiles gives about 79% of gross sales, so the business depends heavily on one category.
3. July 2026 was the best month at ₹64.44 lakhs, against a monthly average of ₹48.68 lakhs. July was also strong in 2024 and 2025.
4. Apparel & Fashion has the highest cancellation rate (5.74%), while Electronics & Mobiles has the highest return rate (5.39%).
5. UPI brings about 50% of sales, Amazon (FBA) about 69%, and Maharashtra leads the states with ₹2.96 Cr.

## 7. Recommendations
1. Check product descriptions, quality and packaging for Electronics, because returns in the biggest category affect the most revenue.
2. Review why Apparel orders are cancelled, such as size, stock or delivery delays, and improve size guides and stock updates.
3. Plan stock and offers ahead of July, and grow Home & Kitchen to reduce dependence on Electronics.

## 8. How to use the dashboard
Use the Category, State, Payment and Fulfillment drop-downs at the top. Choose "All" to reset.

## 9. Limitations
2026 data runs only to August. The data does not give reasons for returns or cancellations. Filters are drop-downs, not Excel slicers.
