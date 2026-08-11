# 🛍️ Customer Shopping Behavior Analysis

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-blue?logo=postgresql)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow?logo=powerbi)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green?logo=pandas)
![Status](https://img.shields.io/badge/Status-Completed-success)

An end-to-end data analytics project that analyzes **3,900 customer transactions** to uncover insights into spending patterns, customer segments, product preferences, and subscription behavior. The project leverages **Python**, **PostgreSQL**, and **Power BI** to deliver actionable business recommendations.

---

## 📑 Table of Contents
- [Project Overview](#-project-overview)
- [Dataset Summary](#-dataset-summary)
- [Tech Stack](#-tech-stack)
- [Project Workflow](#-project-workflow)
- [Exploratory Data Analysis (Python)](#-exploratory-data-analysis-python)
- [SQL Business Analysis](#-sql-business-analysis)
- [Power BI Dashboard](#-power-bi-dashboard)
- [Key Insights](#-key-insights)
- [Business Recommendations](#-business-recommendations)
- [Project Structure](#-project-structure)
- [How to Run](#-how-to-run)
- [Author](#-author)

---

## 🎯 Project Overview

This project analyzes customer shopping behavior using transactional data to help businesses make data-driven decisions. The analysis focuses on:

- 💰 Revenue trends across demographics
- 👥 Customer segmentation (New, Returning, Loyal)
- 🏷️ Impact of discounts and promo codes
- 📦 Shipping type preferences
- ⭐ Product ratings and top performers
- 🔄 Subscription behavior analysis

---

## 📊 Dataset Summary

| Attribute | Details |
|-----------|---------|
| **Total Records** | 3,900 purchases |
| **Total Columns** | 18 features |
| **Missing Values** | 37 values in `Review Rating` |

### Key Features:
- **Customer Demographics:** Age, Gender, Location, Subscription Status
- **Purchase Details:** Item Purchased, Category, Purchase Amount, Season, Size, Color
- **Shopping Behavior:** Discount Applied, Promo Code Used, Previous Purchases, Frequency of Purchases, Review Rating, Shipping Type

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| 🐍 **Python** | Data cleaning, EDA, feature engineering |
| 🐼 **Pandas** | Data manipulation and analysis |
| 🐘 **PostgreSQL** | SQL-based business analysis |
| 📊 **Power BI** | Interactive dashboard & visualization |
| 📓 **Jupyter Notebook** | Development environment |

---

## 🔄 Project Workflow

---

## 🐍 Exploratory Data Analysis (Python)

### Data Preparation Steps:
1. **Data Loading** – Imported dataset using `pandas`
2. **Initial Exploration** – Used `df.info()` and `df.describe()`
3. **Missing Data Handling** – Imputed 37 missing values in `Review Rating` using the **median rating per product category**
4. **Column Standardization** – Renamed columns to `snake_case` format
5. **Feature Engineering:**
   - Created `age_group` column by binning customer ages
   - Created `purchase_frequency_days` from purchase data
6. **Data Consistency Check** – Verified redundancy between `discount_applied` and `promo_code_used`, then dropped `promo_code_used`
7. **Database Integration** – Connected Python to PostgreSQL and loaded the cleaned DataFrame

---

## 🐘 SQL Business Analysis

10 key business questions answered using PostgreSQL:

| # | Analysis | Objective |
|---|----------|-----------|
| 1 | Revenue by Gender | Compare total revenue: Male vs. Female |
| 2 | High-Spending Discount Users | Find discount users spending above average |
| 3 | Top 5 Products by Rating | Identify highest-rated products |
| 4 | Shipping Type Comparison | Compare avg. purchase: Standard vs. Express |
| 5 | Subscribers vs. Non-Subscribers | Compare avg. spend & total revenue |
| 6 | Discount-Dependent Products | Top 5 products with most discounts applied |
| 7 | Customer Segmentation | Classify into New, Returning, Loyal |
| 8 | Top 3 Products per Category | Best-selling products in each category |
| 9 | Repeat Buyers & Subscriptions | Are frequent buyers more likely to subscribe? |
| 10 | Revenue by Age Group | Total revenue contribution per age group |

---

## 📊 Power BI Dashboard

Built an **interactive dashboard** to visualize key insights with:
- 📈 Revenue trends by demographics
- 🎯 Customer segment distribution
- 🏆 Top-performing products & categories
- 🚚 Shipping type analysis
- 💳 Subscription behavior patterns
- ⭐ Rating distributions

---

## 💡 Key Insights

- 🔹 **Subscription Impact** – Subscribers tend to have higher average spend
- 🔹 **Discount Strategy** – A small group of discount users still spend above average
- 🔹 **Loyal Customers** – Repeat buyers form a significant portion of revenue
- 🔹 **Top Categories** – Certain product categories dominate sales volume
- 🔹 **Age Demographics** – Specific age groups contribute the most revenue

---

## 🎯 Business Recommendations

| # | Recommendation | Description |
|---|----------------|-------------|
| 1️⃣ | **Boost Subscriptions** | Promote exclusive benefits for subscribers |
| 2️⃣ | **Customer Loyalty Programs** | Reward repeat buyers to move them into "Loyal" segment |
| 3️⃣ | **Review Discount Policy** | Balance sales boosts with margin control |
| 4️⃣ | **Product Positioning** | Highlight top-rated and best-selling products in campaigns |
| 5️⃣ | **Targeted Marketing** | Focus on high-revenue age groups and express-shipping users |

---

## 📁 Project Structure
Customer-Shopping-Behavior-Analysis/ │ ├── 📂 data/ │ └── shopping_behavior.csv # Raw dataset │ ├── 📂 notebooks/ │ └── Customer_Shopping_Analysis.ipynb # Python EDA & cleaning │ ├── 📂 sql/ │ └── business_analysis.sql # SQL queries for business questions │ ├── 📂 dashboard/ │ └── customer_shopping_dashboard.pbix # Power BI dashboard │ ├── 📂 images/ │ └── dashboard_preview.png # Dashboard screenshots │ ├── 📄 README.md

---

## 🚀 How to Run

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/your-username/customer-shopping-behavior-analysis.git
cd customer-shopping-behavior-analysis

pip install pandas numpy sqlalchemy psycopg2 matplotlib seaborn jupyter

jupyter notebook notebooks/Customer_Shopping_Analysis.ipynb

 Set Up PostgreSQL
Create a database in PostgreSQL
Update connection credentials in the notebook
Run queries from sql/business_analysis.sql

Open Power BI Dashboard
Open dashboard/customer_shopping_dashboard.pbix in Power BI Desktop

📌 Prerequisites
✅ Python 3.x
✅ PostgreSQL 12+
✅ Power BI Desktop
✅ Jupyter Notebook



👨‍💻 Author
Your Name

🌐 GitHub: vinayak9739
💼 LinkedIn: www.linkedin.com/in/vinayak-kavalikai-006939327
📧 Email: vinayakkavalikai2004@gmail.com


