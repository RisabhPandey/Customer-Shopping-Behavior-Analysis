# Customer Shopping Behavior Analysis 🛒📊

[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-orange.svg)](https://www.postgresql.org/)
[![Power BI](https://img.shields.io/badge/Power_BI-Dashboard-yellow.svg)](https://powerbi.microsoft.com/)

An end-to-end data analysis project exploring customer shopping behavior using transactional data from 3,900 retail purchases across various product categories. The primary goal is to uncover actionable insights into spending patterns, customer segments, product preferences, and subscription behaviors to drive strategic business decisions.

---

## 🚀 Project Workflow

### 1. Data Preparation & Cleaning (Python)
* **Data Loading & Exploration:** Imported and inspected the dataset (3,900 rows, 18 columns) using `pandas`, checking dataset structure and summary statistics.
* **Missing Value Handling:** Handled missing data in the `review_rating` column by imputing values using the median rating of each product category.
* **Column Standardization:** Cleaned and formatted column names into standard snake case for improved documentation and readability.
* **Feature Engineering:** 
  * Created an `age_group` column by binning customer ages.
  * Formulated a `purchase_frequency_days` column.
* **Data Consistency:** Checked redundancies between `discount_applied` and `promo_code_used`, dropping the redundant column.
* **Database Integration:** Exported the cleaned DataFrame into **PostgreSQL** for relational database querying.

### 2. Business Analysis (SQL / PostgreSQL)
Structured queries were executed in PostgreSQL to answer critical business questions, including:
* **Revenue by Gender:** Comparison of total spending between male and female shoppers.
* **High-Spending Discount Users:** Identification of customers utilizing discounts while still spending above average.
* **Top Products & Categories:** Determination of top-rated products by review scores and top-selling products per category.
* **Shipping Type Comparison:** Evaluating average purchase amounts across standard and express options.
* **Subscribers vs. Non-Subscribers:** Analyzing spending behavior and revenue contributions of subscribed vs. non-subscribed customers.
* **Customer Segmentation:** Classifying shoppers into *New*, *Returning*, and *Loyal* segments based on purchase history.

### 3. Interactive Visualization (Power BI)
An interactive dashboard was built in Power BI to visually present core metrics:
* **Key Performance Indicators (KPIs):** Total Customers (3.9K), Average Purchase Amount ($59.76), and Average Review Rating (3.75).
* **Visual Breakdown:** Revenue and sales trends by category, age group, subscription status, and shipping methods.

---

## 💡 Key Business Recommendations

* **Boost Subscriptions:** Promote exclusive perks and benefits to grow the subscriber base (currently at 27%).
* **Customer Loyalty Programs:** Implement tailored reward systems for repeat buyers to transition them into the "Loyal" segment.
* **Review Discount Policy:** Carefully balance sales volume lifts against margin controls for discount-dependent products (e.g., hats, sneakers, coats).
* **Product Positioning:** Highlight top-rated and best-selling items prominently in marketing campaigns.
* **Targeted Marketing:** Direct promotional efforts toward high-revenue age groups and express-shipping users.

---

## 🛠️ Technologies Used
* **Python** (Pandas, NumPy)
* **PostgreSQL**
* **Power BI**

---

## 📁 Repository Structure
```text
├── data/                  # Raw and cleaned datasets
├── scripts/               # Python scripts for data cleaning & preprocessing
├── sql/                   # PostgreSQL queries for business analysis
├── dashboard/             # Power BI dashboard files (.pbix)
└── README.md              # Project documentation
```
