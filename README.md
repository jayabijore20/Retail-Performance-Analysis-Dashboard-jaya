
### Project Title:

**Retail Performance Analysis Using Power BI**

### Project Summary:

This project aims to visualize retail performance using a comprehensive and interactive Power BI dashboard. It uses the "Retail Dataset " consisting of customer transactions, store information, employee details, product categories, and discounts. The dashboard allows stakeholders to monitor KPIs such as Total Revenue, Total Orders, Customer Demographics, Category Sales, and Store Performance.

---
### Dataset Resource-  
[Sourced from Kaggle: Global Fashion Retail Stores Dataset](https://www.kaggle.com/datasets/ricgomes/global-fashion-retail-stores-dataset/data)

### Objective:

To build a dynamic and visually engaging dashboard that:

- Provides insights into overall business performance.
- Helps analyze revenue trends across various dimensions.
- Assists stakeholders in making data-driven decisions.

---

### Tools & Technologies Used:

- Power BI Desktop
- DAX (Data Analysis Expressions)
- Power Query (M Language)

---

### Dataset Used:

**Retail Dataset , which includes:

- Customers
- Stores
- Employees
- Products
- Discounts
- Transactions

---

### Steps Followed:

#### 1. **Data Import and Cleaning:**

- Imported CSV files into Power BI.
- Verified datatypes (dates, numbers, text fields).
- Handled missing/null values.
- Ensured column names were clear and cleaned.

#### 2. **Data Model and Relationships:**

- Created relationships between tables:
  - `transactions[Customer ID]` → `customers[Customer ID]`
  - `transactions[Store ID]` → `stores[Store ID]`
  - `transactions[Employee ID]` → `employees[Employee ID]`
  - `transactions[Product ID]` → `products[Product ID]`
  - `transactions[Discount]` → `discounts[Discount]`
- Confirmed cardinality (one-to-many) and cross-filter directions.

#### 3. **Calculated Columns and Measures:**

- Created DAX measures for:
  - `Total Revenue` = SUM(transactions[Invoice Total])
  - `Total Orders` = COUNT(transactions[Invoice ID])
  - `Average Order Value` = [Total Revenue] / [Total Orders]
  - `Total Customers` = DISTINCTCOUNT(customers[Customer ID])
  - `Total Discount` = SUM(transactions[Discount])
  - `Revenue % by Gender` = DIVIDE(SUM(transactions[Invoice Total]), CALCULATE(SUM(transactions[Invoice Total]), ALL(customers[Gender])))

#### 4. **Visualizations Created:**

- KPI Cards for:

  - Total Revenue
  - Total Orders
  - Average Order Value
  - Total Customers
  - Total Discount

- Charts:

  - Line Chart: Total Revenue by Month
  - Bar Chart: Total Revenue by Product Category
  - Donut Chart: Revenue by Country (from Store)
  - Map: Revenue by Store Location (Latitude & Longitude)
  - Stacked Bar Chart: Revenue by Gender
  - Table: Employee-wise Revenue and Orders

#### 5. **Data Merging:**

- Used **Power Query** to merge `customer` and `transaction` tables when necessary.
- Ensured `Store ID` and `Customer ID` acted as proper bridge keys between tables.

#### 6. **Data Filtering and Interactivity:**

- Added Slicers for:

  - Gender
  - Category
  - Date Range
  - Store Name
  - Country
  - Discount

- Used sync slicers to allow dynamic filtering across all visuals.

#### 7. **Storytelling and Insight Generation:**

- Analyzed key findings:

  - United States had the highest revenue share (24.42%).
  - Store Chicago contributed the most among employees (Adam Long: ₹9.15M).
  - Revenue by Female customers exceeded Male by a significant margin.
  - Categories like "Gents" and "Formals" had top revenue contributions.

- Applied storytelling format with:

  - Comparative analysis by Gender
  - Regional analysis via maps
  - Employee-wise performance tracking

#### 8. **Design and Aesthetics:**

- Used consistent color themes (blue gradient background with white fonts).
- Aligned visual placement for better readability.
- Added company name and project title on top.

---

### Key Insights:

1. **Adam Long (Chicago)** was the top employee in revenue and order fulfillment.
2. **Female customers generated over ₹44.74B**, which is nearly double the male segment.
3. **The USA accounted for 24.42% of total revenue** across all stores.
4. **Revenue by Sub-Category** indicates "Gents" and "Formals" were high performers.

---

### Author:

**Jaya Bijore**  
Aspiring Data Analyst | Power BI Developer | Python | SQL

---

### License:

Open-source project for learning and presentation purposes only.
"""
