# 🛍️ Customer Shopping Behavior Analysis

A complete **Data Analytics Project** that analyzes customer shopping behavior using **Python, SQL, and Power BI**. This project demonstrates an end-to-end analytics workflow including data cleaning, feature engineering, database integration, SQL analysis, and interactive dashboard creation.

---

## 📌 Project Overview

Understanding customer purchasing behavior helps businesses improve marketing strategies, optimize inventory, and increase customer satisfaction.

In this project, a retail shopping dataset was analyzed to answer important business questions such as:

- Who are the highest spending customers?
- Which product categories generate the most revenue?
- Which payment methods are preferred?
- How do age, gender, and location affect purchasing behavior?
- How frequently do customers purchase products?
- What seasonal trends exist?

---

## 📂 Project Structure

```
Customer-Shopping-Behavior-Analysis/
│
├── customer_shopping_behavior.csv          # Raw Dataset
├── Customer_Shopping_Behavior_Analysis.ipynb
├── customer_behavior_sql_queries.sql
├── customer_behavior_dashboard.pbix
├── README.md
```

---

# 📊 Dataset Information

**Dataset Size**

- Records: **3,900**
- Features: **18**

### Dataset Columns

- Customer ID
- Age
- Gender
- Item Purchased
- Category
- Purchase Amount (USD)
- Location
- Size
- Color
- Season
- Review Rating
- Subscription Status
- Shipping Type
- Discount Applied
- Promo Code Used
- Previous Purchases
- Payment Method
- Frequency of Purchases

---

# 🛠️ Technologies Used

| Tool | Purpose |
|-------|----------|
| Python | Data Cleaning & Analysis |
| Pandas | Data Manipulation |
| NumPy | Numerical Operations |
| SQL | Business Queries |
| PostgreSQL / MySQL / SQL Server | Database Storage |
| SQLAlchemy | Database Connection |
| Power BI | Dashboard & Visualization |
| Jupyter Notebook | Analysis Environment |

---

# 📈 Project Workflow

## 1. Data Loading

- Loaded CSV dataset using Pandas
- Explored dataset structure
- Checked data types
- Generated descriptive statistics

---

## 2. Data Cleaning

Performed:

- Missing value detection
- Null value treatment
- Duplicate checking
- Data consistency verification

### Missing Value Handling

The missing values in **Review Rating** were replaced using the **median review rating of the corresponding product category**, preserving category-specific rating behavior.

---

## 3. Feature Engineering

Created additional features to improve analysis.

### Age Group

Customers were categorized into age groups.

Example:

- Teen
- Young Adult
- Adult
- Senior

---

### Purchase Frequency (Days)

Converted purchase frequency into numerical day values for easier analysis.

Example:

| Original |
|----------|
| Weekly |
| Monthly |
| Quarterly |
| Annually |

↓

Converted into days.

---

## 4. Data Standardization

Improved dataset readability by:

- Renaming columns using **snake_case**
- Standardizing column names
- Removing unnecessary columns

---

## 5. Database Integration

The cleaned dataset was connected to multiple databases using SQLAlchemy.

Supported databases:

- PostgreSQL
- MySQL
- Microsoft SQL Server

This allows SQL-based business analysis on the processed data.

---

## 6. SQL Analysis

Business queries were written to answer analytical questions such as:

- Total Revenue
- Average Purchase Amount
- Highest Spending Customers
- Revenue by Category
- Revenue by Gender
- Revenue by Season
- Most Popular Payment Method
- Purchase Frequency Analysis
- Subscription Analysis
- Customer Segmentation

---

## 7. Power BI Dashboard

Interactive dashboard created to visualize:

- Total Sales
- Customer Distribution
- Category-wise Revenue
- Gender-wise Purchases
- Seasonal Trends
- Purchase Frequency
- Subscription Analysis
- Payment Method Distribution
- Regional Sales Analysis

---

# 📊 Key Business Insights

The analysis provides insights into:

- Customer purchasing patterns
- Product category performance
- Seasonal buying behavior
- Spending trends across demographics
- Customer loyalty indicators
- Payment preferences
- Subscription impact on purchases

---

# 📁 Files Included

### 📓 Customer_Shopping_Behavior_Analysis.ipynb

Contains:

- Data Cleaning
- Data Preprocessing
- Feature Engineering
- Database Connectivity
- Data Export

---

### 🗄️ customer_behavior_sql_queries.sql

Contains SQL queries for:

- Revenue Analysis
- Customer Analysis
- Product Analysis
- Payment Analysis
- Seasonal Trends
- Purchase Frequency

---

### 📊 customer_behavior_dashboard.pbix

Interactive Power BI dashboard with business visualizations.

---

### 📄 customer_shopping_behavior.csv

Raw dataset used for analysis.

---

# 🚀 How to Run

### Clone Repository

```bash
git clone https://github.com/yourusername/customer-shopping-behavior-analysis.git
```

---

### Install Dependencies

```bash
pip install pandas numpy sqlalchemy psycopg2 pymysql pyodbc
```

---

### Run Notebook

```bash
jupyter notebook
```

Open:

```
Customer_Shopping_Behavior_Analysis.ipynb
```

---

# 📷 Dashboard Preview

> Add screenshots of your Power BI dashboard here.

Example:

```
dashboard_images/
    dashboard1.png
    dashboard2.png
```

---

# 📚 Skills Demonstrated

- Data Cleaning
- Data Wrangling
- Feature Engineering
- Exploratory Data Analysis (EDA)
- SQL Query Writing
- Database Integration
- Business Intelligence
- Dashboard Development
- Data Visualization
- Analytical Thinking

---

# 🎯 Learning Outcomes

Through this project, I gained hands-on experience in:

- Cleaning real-world retail datasets
- Handling missing values effectively
- Creating engineered features for analysis
- Writing SQL queries for business insights
- Connecting Python with relational databases
- Building interactive Power BI dashboards
- Translating raw data into actionable business insights

---

## 👨‍💻 Author

**Surya Teja Reddy**

- **LinkedIn:** https://www.linkedin.com/in/surya-teja-reddy-
- **GitHub:** https://github.com/surya241022

---

## ⭐ If you found this project useful, consider giving it a Star!
