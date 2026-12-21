##Amazon India Sales Dashboard

Student: Pranitha S
Tool Used: Microsoft Power BI Desktop

---

##1. Project Overview

This project analyses Amazon India sales data using Microsoft Power BI.

The dashboard provides insights into sales, profit, product performance, orders, customer order status, payment methods, fulfilment methods and geographical performance.

The main objective is to develop an interactive and easy-to-understand dashboard that helps management monitor business performance, identify trends and make data-driven decisions.

##2. Dataset

- Dataset: Amazon Sales Data India.xlsx
- Number of Rows: 10,000
- Number of Columns: 13
- Unique Orders: 10,000
- Date Range: 1 January 2024 – 30 August 2026
- Product Categories: 5
- Unique Products: 25
- Indian States: 10

Dataset Columns

1. Order_ID
2. Order_Date
3. Category
4. Product
5. Quantity
6. Unit_Price_INR
7. Discount_Pct
8. Total_Sales_INR
9. Profit_INR
10. Payment_Method
11. Fulfillment
12. Order_Status
13. Ship_State

##3. Data Preparation

The following data preparation activities were performed using Power BI:

- Imported the Amazon India sales dataset from Excel.
- Checked missing values and duplicate records.
- Verified and corrected column data types.
- Converted Order_Date into the Date data type.
- Created a separate Calendar table for date-based analysis.
- Established a relationship between Calendar[Date] and SalesData[Order_Date].
- Marked the Calendar table as a date table.
- Created DAX measures for sales, profit, orders, units sold and percentages.
- Created calculated measures for order status, return rate and cancellation rate.

Data Quality Results

- Missing Values: 0
- Duplicate Rows: 0
- Unique Order IDs: 10,000

Treatment of Cancelled and Returned Orders

Cancelled and returned orders were retained in the dataset for order-status analysis.

The dataset contains sales amounts for all four order statuses, while the recorded profit for cancelled and returned orders is zero.

Therefore, the overall sales and profit measures represent the sums of the supplied dataset columns, including recorded sales amounts associated with non-delivered statuses. These values should not automatically be interpreted as completed or realized revenue.

##4. KPI Definitions

The following DAX measures were created in Power BI.

Total Sales

Total Sales =
SUM(SalesData[Total_Sales_INR])

Result: ₹15,57,89,893.89

Total Profit

Total Profit =
SUM(SalesData[Profit_INR])

Result: ₹3,31,67,008.49

Total Orders

Total Orders =
DISTINCTCOUNT(SalesData[Order_ID])

Result: 10,000

Total Units Sold

Total Units Sold =
SUM(SalesData[Quantity])

Result: 24,926

Average Order Value (AOV)

Average Order Value =
DIVIDE([Total Sales], [Total Orders], 0)

Result: ₹15,578.99

Profit Margin %

Profit Margin % =
DIVIDE([Total Profit], [Total Sales], 0)

Result: 21.29%

Return Rate %

Return Rate % =
DIVIDE([Returned Orders], [Total Orders], 0)

Result: 4.85%

Cancellation Rate %

Cancellation Rate % =
DIVIDE([Cancelled Orders], [Total Orders], 0)

Result: 5.00%

##5. Dashboard Preview

The Power BI dashboard consists of four interactive pages designed to provide a complete overview of Amazon India sales performance.

Page 1: Overall Sales and Profit Performance

This page presents the main business KPIs, including Total Sales, Total Profit, Total Orders, Total Units Sold, Average Order Value and Profit Margin.

"Overall Sales and Profit Performance" (<img width="963" height="545" alt="Objective-1" src="https://github.com/user-attachments/assets/1294ccc1-9987-4429-b920-a67fa808114a" />
)

Page 2: Category and Product Performance

This page analyses sales and profit across different product categories and individual products to identify high-performing and low-performing products.

"Category and Product Performance" (<img width="963" height="544" alt="Objective-2" src="https://github.com/user-attachments/assets/d5e41345-fe50-4a63-9ca4-4e9e27a1c939" />
)

Page 3: Order Status and Revenue Loss

This page provides insights into delivered, shipped, returned and cancelled orders, including return rate and cancellation rate.

"Order Status and Revenue Loss" (<img width="959" height="541" alt="Objective-3" src="https://github.com/user-attachments/assets/7b556b9b-f458-417b-bc19-68a4deff09d9" />
)

Page 4: Payment, Fulfilment and Geographic Performance

This page analyses payment methods, fulfilment methods and state-wise sales performance.

"Payment, Fulfilment and Geographic Performance" (<img width="963" height="543" alt="Objective-4" src="https://github.com/user-attachments/assets/dbe5dea6-3642-421e-aade-3057a22ffff0" />
)

##6. Key Findings

Finding 1: Overall Business Performance

- Total sales amounted to approximately ₹15.58 crore.
- Total profit was approximately ₹3.32 crore.
- Overall profit margin was 21.29%.
- The dataset recorded 10,000 orders and 24,926 units sold.

Finding 2: Category Performance

- Electronics & Mobiles generated the highest sales of approximately ₹12.36 crore.
- It contributed 79.32% of total sales.
- Pantry & Groceries generated the lowest sales of approximately ₹15.27 lakh.
- Its contribution was only 0.98% of total sales.

Finding 3: Order Status Performance

- Delivered Orders: 8,147
- Shipped Orders: 868
- Returned Orders: 485
- Cancelled Orders: 500
- Return Rate: 4.85%
- Cancellation Rate: 5.00%

Finding 4: Payment, Fulfilment and Geographic Performance

- UPI generated the highest sales of approximately ₹7.85 crore.
- Amazon (FBA) was the leading fulfilment method, generating approximately ₹10.75 crore.
- Maharashtra generated the highest state-wise sales of approximately ₹2.96 crore.
- Karnataka ranked second, followed by Delhi.

##7. Recommendations

1. Improve Category Performance: Investigate the low sales contribution of Pantry & Groceries and Beauty & Personal Care and identify opportunities to improve their product performance.

2. Monitor Order Status: Regularly monitor returned and cancelled orders to identify possible operational issues and improve order completion.

3. Strengthen High-Performing Channels: Continue monitoring UPI and Amazon FBA performance while evaluating opportunities across other payment and fulfilment methods.

##8. How to Use the Dashboard

The dashboard is interactive and allows users to explore business performance using slicers and visual filters.

Users can:

- Select different years to analyse sales over time.
- Filter sales by product category.
- Select individual states to compare geographical performance.
- Compare payment methods based on sales and profit.
- Analyse different fulfilment methods.
- View the distribution of delivered, shipped, returned and cancelled orders.
- Select individual chart elements to cross-filter other visuals on the same page.

These interactive features help management explore the dataset without manually examining individual records.

##9. Limitations

- The analysis is based only on the available 10,000 order records.
- The dataset covers only 10 Indian states and 25 unique products.
- Customer-level information is not available.
- Marketing expenses, shipping costs and detailed operational expenses are not provided.
- The dataset does not provide separate confirmed realized-revenue information for returned and cancelled orders.
- The analysis is limited to the available period from January 2024 to August 2026.

Therefore, the findings represent the available dataset and should not be treated as a complete representation of all Amazon India operations.

##10. Conclusion

The Amazon India Sales Dashboard provides an interactive overview of sales, profit, product categories, order status, payment methods, fulfilment methods and geographical performance.

By using Power BI visualizations, KPIs and interactive filters, this project converts raw sales data into meaningful business insights that help management understand performance, identify trends and recognize areas requiring attention.

---

Project Developed Using: Microsoft Power BI Desktop
Project: Amazon India Sales Dashboard
