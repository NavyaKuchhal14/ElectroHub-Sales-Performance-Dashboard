# ElectroHub Sales Performance Dashboard — Power BI

## Project Overview

Every electronics retailer tracks revenue. Very few track where they're actually losing money.

I built a 5-page interactive Power BI dashboard analyzing 3,500+ orders across 14 Indian cities from 2020–2024, covering ₹122M in total sales. The dashboard doesn't just show what sold — it reveals which promotions are eroding profit, which cities underperform, and which products sit at the bottom while draining inventory costs.

## The Business Problem

ElectroHub needed answers to three questions:
1. Which cities and products are driving revenue vs. draining margins?
2. Are promotional discounts actually increasing profit or just inflating sales volume?
3. How do sales trends shift across years, and where should the business focus next?

## Key Insights

→ **₹122M total sales, ₹12.2M total profit, 7,100+ units sold** across 2020–2024

→ **Apple iPhone 14 dominates everything** — #1 in sales (₹21.4M), quantity (281 units), and profit (₹2.14M)

→ **Weekend Flash Sales generated ₹23K average discount** — highest of all promotions — but also highest volume. Needs margin analysis to justify continuation

→ **Festive Diwali promotions show near-zero discount impact** — either underutilized or ineffective

→ **Bottom 5 products (Colgate, Dove, Nivea, L'Oreal, Tupperware)** collectively generate under ₹0.6M — potential candidates for delisting

→ **Geographic concentration risk** — Delhi, Mumbai, Bangalore, and Kolkata show the largest bubbles on the sales map, while cities like Patna and Bhopal lag significantly

→ **2023 showed a sales spike to ₹0.65M peak** followed by decline — seasonal or structural?

## Dashboard Pages

### Page 1 — Geographic & Promotional Analysis
- Interactive India map showing sales by city (bubble size = volume)
- Average discount by promotion category (bar chart)
- Profit vs Net Sales scatter plot (correlation analysis)
- Sales trends by period (2020–2024 time series)
- KPI card: 3,510 total orders

### Page 2 — Product Performance Rankings
- Top 5 and Bottom 5 products by Sales, Quantity, and Profit
- Side-by-side comparison revealing which products drive revenue vs. which drain resources

### Page 3 — Comparative Analysis (Dual Date Filter)
- Two independent date range filters for period-over-period comparison
- Total Sales, Total Profit, Total Quantity — side by side
- Enables year-over-year and quarter-over-quarter analysis

### Page 4 — KPI Summary View
- Clean executive summary with Total Sales (₹122M), Total Profit (₹12.2M), Total Quantity (7.1K)
- Dual date filtering for flexible time-range analysis

### Page 5 — Raw Data Explorer
- Full transaction-level data table with filters
- CustomerID, OrderID, ProductID, Date, Discount, Net Sales, Profit, Total Sales
- Slicers: Date, Customer Name, Product Name, Promotion Name

## Tools & Technologies

- **Power BI Desktop** — Dashboard design and visualization
- **DAX** — KPI measures, calculated columns, profit margins
- **Power Query** — Data cleaning, transformation, type formatting
- **Excel** — Source data preparation

## Dataset

- **Records:** 3,500+ orders
- **Time period:** January 2020 – December 2024
- **Columns:** CustomerID, OrderID, ProductID, PromotionID, Date, Discount, Discount%, Net Sales, Price Per Unit, Profit, Total Sales, Units
- **Cities covered:** 14 (Delhi, Mumbai, Bangalore, Chennai, Kolkata, Pune, Jaipur, Lucknow, Kanpur, Bhopal, Indore, Nagpur, Patna, Visakhapatnam)
- **Products:** 30 (electronics, fashion, FMCG, home appliances)
- **Promotions:** 5 types (Weekend Flash Sale, Clearance Sale, Summer Sale, New Year Special, Festive Diwali)

## How to Use

1. Download the `.pbix` file
2. Open in Power BI Desktop
3. Use slicers to filter by date range, city, product, or promotion
4. Page 3 enables dual-date comparison for period analysis

## Screenshots
<img width="820" height="466" alt="S1" src="https://github.com/user-attachments/assets/60a569f6-bd34-4961-bc26-14159b091a71" />
<img width="818" height="466" alt="S2" src="https://github.com/user-attachments/assets/ed94cfa0-1e28-4bb7-b5ba-7e576eece3b7" />
<img width="820" height="466" alt="S3" src="https://github.com/user-attachments/assets/a8d7c187-81b6-42e1-bd1c-273077cd825d" />
<img width="818" height="464" alt="S4" src="https://github.com/user-attachments/assets/963a0b04-f1e5-4eb5-b4d6-f3839e30745a" />
<img width="818" height="464" alt="S5" src="https://github.com/user-attachments/assets/b0b8f87d-df4c-4132-99f2-a2e82944dd2b" />



