# Restaurant Sales Analysis

This project aims to analyze restaurant sales data using Excel, focusing on extracting actionable insights about product performance, categories, regions, and sales trends over time. An interactive dashboard was created to visualize the results in an organized and accessible way.

---

## Project Structure

The Excel file contains multiple worksheets, each focusing on a specific aspect of the analysis:

### 1. `Restaurant_Sales`
Raw sales data, including:
- **ID**
- **Order_Date**
- **Product**
- **Category**
- **Region**
- **Sales**
- **Quantity**
- **Payment_Method**
- **Derived columns:** day, month, year, weekday, sales level (Low / Medium / High)

### 2. `Descriptive Analysis`
Descriptive summary of sales:
- Total sales and overall average
- Best and worst performing products, categories, and regions
- Summary tables by product, category, and region

### 3. `Product & Category Analysis`
In-depth analysis of products and categories:
- Total sales and quantity by product and category
- Top-selling and highest-quantity products
- Category performance comparison

### 4. `Regional Analysis`
Sales breakdown by region:
- Total sales per region
- Average sales per region
- Payment method analysis (Cash vs. Electronic) by region
- Regional payment preferences

### 5. `Time Series Analysis`
Temporal sales analysis:
- Total sales by month
- Daily sales breakdown
- Best and worst sales days

### 6. `pivots-charts`
Pivot tables supporting the dashboard:
- Product sales
- Average product sales
- Regional and category sales
- Monthly sales

### 7. `Final-Dashboard`
Main interactive dashboard:
- Dynamically displays total sales
- Can be used as a starting point for key performance indicators (KPIs)

---

## Key Insights

### Products
- **Top-selling product:** Shawarma (759)
- **Lowest-selling product:** Dessert (252)
- **Highest quantity product:** Shawarma (62)

### Categories
- **Top-selling category:** Fast Food (1,362)
- **Lowest-selling category:** Sweets (252)
- **Highest quantity category:** Arabic (108)

### Regions
- **Top-selling region:** South (1,440)
- **Lowest-selling region:** North (566)
- **Highest average sales:** Center (45.35)
- **Lowest average sales:** East (33.96)

### Payment Methods
- All regions rely more on **electronic payments** than cash.

### Time Analysis
- **Highest sales month:** Month 3 (March) with 1,391
- **Lowest sales month:** Month 4 (April) with 884
- **Best sales day:** February 18th (249)
- **Worst sales days:** March 7th & April 15th (6 each)

---

## Tools Used
- **Microsoft Excel**:
  - PivotTables
  - Statistical functions (SUM, AVERAGE, IF)
  - Date functions (DAY, MONTH, YEAR, TEXT)
  - Interactive dashboard creation

---

## How to Use
1. Download the file `Restaurant_Sales_Data.xlsx`.
2. Open it using **Microsoft Excel** (2016 or later recommended).
3. Browse through the different sheets to explore the analyses.
4. Use the dashboard (`Final-Dashboard`) for a quick overview of overall performance.


## 📄 License
This project is available for educational and demonstration purposes.
