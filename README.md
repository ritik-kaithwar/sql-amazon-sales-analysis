### Case Study: Amazon Sales Data Analysis

This repository contains a comprehensive SQL-based data analysis project focused on understanding the sales performance of Amazon's branches. The project was executed using MySQL Workbench to clean, analyze, and derive actionable insights from a transactional sales dataset.

---

### Project Scope & Objectives

The primary objective of this project is to gain insights into the sales data of Amazon to understand the various factors that influence sales across different branches. By analyzing transactional-level data, this project aims to answer key business questions related to:

* **Product Performance:** Identifying the best-performing product lines and those that need improvement.
* **Sales Trends:** Understanding sales patterns over time to measure the effectiveness of sales strategies.
* **Customer Behavior:** Uncovering different customer segments, their purchase trends, and profitability.
* **Operational Effectiveness:** Assessing branch and payment method performance.

---

### Dataset

The analysis is based on a dataset containing 1,000 sales transactions from three Amazon branches located in Mandalay, Yangon, and Naypyitaw. The dataset includes 17 columns with details such as `invoice_id`, `product_line`, `quantity`, `total`, `customer_type`, `gender`, `date`, `time`, and `rating`.

---

### Methodology

The project followed a structured data analysis workflow:

1.  **Data Wrangling & Setup:**
    * A database named `Amazondb` was built in MySQL.
    * A table was created with the specified schema, and data was inserted.
    * Data inspection was performed to ensure data quality, with `NOT NULL` constraints applied to each field to handle any missing values.

2.  **Feature Engineering:**
    * A `timeofday` column was added to categorize sales into 'Morning', 'Afternoon', and 'Evening' to provide insights into sales at different times of the day.
    * A `dayname` column was created to extract the day of the week, helping to identify the busiest days for each branch.
    * A `monthname` column was added to determine which months had the most sales and profit.

3.  **Exploratory Data Analysis (EDA):**
    * SQL queries were executed to answer 28 specific business questions. The analysis was categorized into key areas to provide comprehensive insights.

---

### Key Findings & Insights

The analysis yielded several key insights into Amazon's sales operations:

* **Sales & Financials:**
    * The highest total revenue was generated in the month of March and the city of Naypyitaw.
    * 'Food and beverages' generated the highest revenue among all product lines.
    * The most frequently used payment method is 'Ewallet', indicating a preference for digital transactions.
* **Product & Branch Performance:**
    * 'Health and beauty' was the product line with the highest quantity of products sold.
    * 'Electronic accessories' incurred the highest Value Added Tax (VAT).
    * Branch B had the highest quantity of products sold, exceeding the average across all branches.
    * 'Home and lifestyle' received the highest average customer rating.
* **Customer Insights:**
    * The 'Normal' customer type occurs most frequently and also has the highest purchase frequency.
    * Male customers slightly outnumber females in terms of total purchases.
    * Female customers most frequently purchased 'Fashion accessories'.
    * Most customer ratings were provided during the 'Noon' time slot (12 PM–4 PM).

---

### Tools Used

* **MySQL Workbench**
* **SQL**

---

### Queries & Documentation

* The `analysis-queries.sql` file contains all the SQL queries used for data wrangling, feature engineering, and exploratory data analysis.
* The `analysis-report.pdf` file provides a detailed overview of the project, including the objectives, dataset description, schema design, and a summary of all key insights.

---

## Author

**Ritik Kaithwar**
