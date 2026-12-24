# Amazon India Sales Dashboard

**Student:** Komma Shika | **Tool used:** Excel

## 1. Project overview
This dashboard evaluates sales performance, order fulfilment, profitability, and customer return behavior for Amazon India. It is designed for regional operations and category managers to track revenue trends, identify high-performing states and products, and reduce revenue leakage from returns and cancellations.

## 2. Dataset
The dataset (`Amazon_Sales_Data_India.xlsx`) contains **10,000** rows and **13** columns covering orders from **January 1,2024** to **August 30, 2026**. It supports all brief requirements: overall revenue and profit KPIs with a monthly sales trend, category and top-product performance, order status breakdown and state-wise performance.

## 3. Data preparation
- **Checks done:** Checked for duplicate Order IDs, verified missing/null values across key fields, confirmed numeric formatting for sales/profit columns, and preserved original order dates without modification.
- **Fields I created:** Month-Year, Net Sales / Profit Margin %, and Order Status flags for completed vs. returned/cancelled orders.
- **How I treated cancelled and returned orders:** **Tracked cancelled and returned orders separately using the Order_Status column to calculate accurate cancellation (5.00%) and return (4.85%) rates. Retained these transactions in the overall sales analysis while identifying their potential impact on realized revenue and profitability.** 

## 4. KPI definitions
- **Total Sales** = `=SUM(SalesData[Total_Sales_INR])` 
- **Profit Margin %** = `=SUM(SalesData[Profit_INR])/SUM(SalesData[Total_Sales_INR])`
- **Return Rate %** = `=COUNTIF(SalesData[Order_Status],"Returned")/COUNTA(SalesData[Order_ID])`
- **Cancellation Rate %** = `=COUNTIF(SalesData[Order_Status],"Cancelled")/COUNTA(SalesData[Order_ID])`
## 5. Dashboard preview
![Dashboard](screenshots/dashboard.png)

## 6. Key findings
1. **Overall & Monthly Trend:** Total sales reached **₹15.58Cr** with an overall profit margin of **21.29%**, peaking in **July 2026** at **₹64,43,679**.
2. **Category & Product Performance:** **Electronics & Mobiles** is the top-performing category, contributing **79.32%** of total revenue, led by **Laptop Backpack** as the highest-selling product, generating **₹2,65,29,187.41**.
3. **Order Status & Returns:** Out of **10,000** total orders, **81.47%** were delivered, while returns accounted for **4.85%**, cancellations for **5.00%** and shipped for **8.68%**.
4. **Payment, Fulfilment & State Insights:** **UPI** is the most preferred payment method for **49.72%** of orders, **Amazon** handles the majority of fulfilments **70.54%**, and **Maharashtra** leads all states in total sales **₹2,95,54,237.21**.

## 7. Recommendations
1. **Reduce Return & Cancellation Leakage:** Target quality checks and clearer product descriptions in **Telangana** , where the return rate is **5.74%**, to protect net profit margins.
2. **Scale High-Margin Categories & Top States:** Increase inventory allocation and promotional focus for **Electronics & Mobiles** in top-performing states like **Maharashtra** and **Karnataka** during peak demand months.
3. **Optimize Payment & Fulfilment Mix:** Encourage digital/prepaid payment adoption over **Cash On Delivery** where commercially beneficial. COD has a cancellation rate of approximately **5.42%**, compared with **5.01%** for UPI.
 
## 8. How to use the dashboard
Use the interactive slicers on the dashboard **Month-Year,Category,Ship_State,Payment_method,Fulfillment** to dynamically filter all KPI cards and charts. Click the clear-filter icon on any slicer to reset the view back to overall totals.

## 9. Limitations
The dataset does not include customer acquisition costs, marketing spend, or granular product-level review ratings, so profitability reflects order-level margins rather than full net operating profit.
