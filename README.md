# End-to-End-Data-Analytics-Project
End-to-end Netflix Data Analytics project using Excel, Python, SQL, and Power BI to analyze customer behavior, subscriptions, revenue, content preferences, and engagement through interactive dashboards.

# 🎬 Netflix Data Analytics Project | Excel, Python, SQL & Power BI

## 📌 Project Overview

The Netflix Data Analytics project is an end-to-end data analytics project focused on analyzing customer behaviour, subscription preferences, content popularity, viewing patterns, and customer engagement.

The objective of this project is to transform raw customer data into meaningful business insights using Excel, Python, SQL, and Power BI.

This project follows a complete data analytics workflow, starting with raw data exploration and cleaning, followed by data processing, SQL-based business analysis, and interactive dashboard development using Power BI.

**Note:** This project uses a synthetic Netflix-style dataset created for educational and portfolio purposes. It does not contain actual Netflix company or customer data.

---

## 🎯 Problem Statement

Streaming platforms generate large amounts of customer and content-related data. Understanding this data is important for analyzing customer behaviour, subscription preferences, content popularity, and engagement.

However, raw datasets may contain missing values, duplicate records, inconsistent text, incorrect data types, and invalid numerical values.

The objective of this project is to clean, process, analyze, and visualize the available data to answer important business questions.

The analysis focuses on:

- Understanding customer distribution and account status.
- Identifying popular subscription plans.
- Analyzing customer distribution across countries.
- Understanding content preferences and popular genres.
- Comparing Movies vs TV Shows.
- Analyzing device usage patterns.
- Evaluating customer engagement and viewing behaviour.
- Exploring the project-defined revenue metric.
- Developing an interactive dashboard for business analysis.

---

## 🎯 Project Objectives

1. Explore and understand the raw dataset.
2. Identify and handle missing values and duplicate records.
3. Clean and standardize inconsistent data.
4. Perform data type conversions and validation.
5. Create new analytical features using Python.
6. Store the cleaned dataset in a MySQL database.
7. Perform business analysis using SQL queries.
8. Create DAX measures for important KPIs.
9. Develop an interactive Power BI dashboard.
10. Generate meaningful business insights and recommendations.

---

## 🛠️ Tools & Technologies Used

| Tool / Technology | Purpose |
|---|---|
| Microsoft Excel | Raw data exploration and initial data inspection |
| Python | Data cleaning, preprocessing, and feature engineering |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations and handling missing values |
| Jupyter Notebook | Python development environment |
| MySQL | Database creation and data storage |
| MySQL Workbench | SQL query execution and database management |
| SQL | Business analysis and data extraction |
| SQLAlchemy | Connecting Python with MySQL |
| PyMySQL | MySQL database connectivity |
| Power BI Desktop | Interactive dashboard development |
| DAX | Creating KPIs and analytical measures |
| MySQL Connector/NET | Connecting Power BI to MySQL |

---

## 🔄 Project Workflow

The project follows a complete end-to-end data analytics process.

**Raw Dataset → Excel Exploration → Python Data Cleaning → Feature Engineering → MySQL Database → SQL Analysis → Power BI Dashboard → Business Insights**

### 1. Excel – Raw Data Exploration

Used Microsoft Excel to understand the structure and quality of the raw dataset.

**Activities performed:**

- Explored rows and columns.
- Identified column names.
- Checked missing values.
- Inspected duplicate records.
- Reviewed data types.
- Identified inconsistent and unusual values.
- Understood the dataset before starting Python processing.

**Purpose:** Understand the raw dataset and identify potential data quality issues.

### 2. Python – Data Cleaning & Preprocessing

Used Python with Pandas and NumPy to clean and prepare the dataset.

**Activities performed:**

- Imported the Excel dataset using Pandas.
- Checked dataset dimensions and column information.
- Identified missing values.
- Detected and removed duplicate records.
- Handled dirty values such as NULL, N/A, and empty strings.
- Removed extra spaces from text columns.
- Standardized categorical values.
- Converted numerical columns into appropriate data types.
- Identified invalid age values.
- Handled negative numerical values.
- Converted date columns into datetime format.
- Handled missing categorical values.
- Performed final data quality checks.
- Exported the cleaned dataset into Excel and CSV formats.

**Purpose:** Improve data quality and prepare the dataset for further analysis.

### 3. Python – Feature Engineering

Created additional analytical columns to improve the analysis.

| Feature | Description |
|---|---|
| Customer_Revenue | Calculated using Monthly_Fee × Monthly_Sessions |
| Engagement_Score | Calculated using Watch_Hours + Monthly_Sessions + Download_Count |
| Watch_Category | Categorized customers based on viewing hours |
| Age_Group | Grouped customers into different age categories |
| Active_Flag | Assigned 1 to active customers and 0 to other account statuses |

**Purpose:** Create additional variables to support customer segmentation and engagement analysis.

**Note:** Customer_Revenue is a project-defined activity-weighted metric, not actual subscription revenue.

### 4. MySQL – Database Management

Created a MySQL database to store the cleaned dataset.

**Database created:**

```sql
CREATE DATABASE netflix_db;

USE netflix_db;
```

**Table created:** `netflix_customers`

Imported the cleaned dataset from Python into MySQL using SQLAlchemy and PyMySQL.

**Activities performed:**

- Created the MySQL database.
- Connected Python to MySQL.
- Uploaded the cleaned dataset.
- Verified table creation.
- Checked records and column structures.
- Executed SQL queries for business analysis.

**Purpose:** Store structured data and perform database-level analysis.

### 5. SQL – Business Analysis

Used MySQL queries to answer business-related questions.

**SQL concepts used:**

- SELECT
- WHERE
- GROUP BY
- ORDER BY
- COUNT
- DISTINCT
- SUM
- AVG
- ROUND
- LIMIT
- Aggregate functions

**Business analysis performed:**

| No. | Analysis | Objective |
|---|---|---|
| 1 | Total Customers | Calculate the total unique customer count |
| 2 | Active Customers | Identify customers with active accounts |
| 3 | Subscription Plan Analysis | Identify the most popular subscription plan |
| 4 | Revenue by Subscription Plan | Compare the project revenue metric across plans |
| 5 | Popular Genres | Identify the most represented genres |
| 6 | Country-wise Customers | Analyze customer distribution by country |
| 7 | Device Usage | Understand customer device preferences |
| 8 | Average Watch Hours by Plan | Compare viewing activity across subscription plans |
| 9 | Top 10 Customers by Revenue Metric | Identify customers with the highest calculated metric |
| 10 | Movies vs TV Shows | Compare content types |
| 11 | Average Rating by Genre | Analyze average ratings across genres |
| 12 | Account Status Analysis | Compare active, cancelled, and paused accounts |

**Purpose:** Extract useful information from the database and answer business questions using SQL.

### 6. Power BI – Dashboard Development

Imported the cleaned dataset into Power BI and developed an interactive Netflix Data Analysis dashboard.

**Activities performed:**

- Imported data from MySQL.
- Checked and assigned appropriate data types.
- Created a separate DAX Measures table.
- Developed DAX measures.
- Created KPI cards.
- Developed charts for customer and content analysis.
- Added interactive slicers.
- Created geographical map visualization.
- Designed a separate report-page tooltip.
- Connected the tooltip page to dashboard visuals.
- Applied dashboard formatting and design.

**Purpose:** Convert analytical results into an interactive and understandable visual dashboard.

---

## 📊 Power BI Dashboard

The final dashboard provides an overview of customer behaviour, subscription performance, content preferences, and engagement.

### Dashboard Preview

![Netflix Data Analysis Dashboard](Images/Netflix_Dashboard.png)

### Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Customers | 975 |
| Active Customers | 691 |
| Total Revenue* | 7,127,088 |
| Average Watch Hours | 42.61 |
| Average Rating | 3.75 |

### Dashboard Visualizations

| Visualization | Purpose |
|---|---|
| KPI Cards | Display important business metrics |
| Customers by Subscription Plan | Compare customer distribution across plans |
| Account Status Distribution | Analyze Active, Cancelled, and Paused accounts |
| Customer Distribution by Device | Understand device usage |
| Content Type Distribution | Compare Movies and TV Shows |
| Watch Hours by Subscription Plan | Analyze viewing activity |
| Customers by Subscription Plan | Compare subscription popularity |
| Customers by Genre | Identify popular genres |
| Top 10 Titles | Identify the most represented titles |
| Country Map | Visualize geographical distribution |

### Interactive Slicers

The dashboard includes nine interactive slicers:

1. Country
2. Subscription Plan
3. Content Type
4. Genre
5. Device
6. Payment Method
7. Account Status
8. Age Group
9. Watch Category

These slicers allow users to filter the dashboard and explore different customer segments.

### Report Page Tooltip

Created a separate tooltip page to display additional information when users hover over dashboard visualizations.

This improves dashboard interactivity and allows users to explore additional details without navigating away from the main dashboard.

---

## 📈 Key Business Insights

The following insights are based on the dashboard with all slicers set to their default values.

### 1. Customer Analysis

- Total customer count is 975.
- Active customers account for 691, approximately 70.87%.
- Cancelled customers account for 193, approximately 19.79%.
- Paused customers account for 91, approximately 9.33%.

**Insight:** Approximately 29.13% of customers have either cancelled or paused their accounts, indicating an opportunity to investigate customer retention.

### 2. Subscription Analysis

- Premium has the highest customer count.
- Standard and Basic have relatively similar customer counts.
- Premium also records the highest total monthly sessions.

**Insight:** Premium represents the most popular subscription plan in this dataset and has the highest overall session activity.

### 3. Revenue Analysis

- Total calculated revenue metric: 7,127,088.
- TV Shows contribute approximately 52.56%.
- Movies contribute approximately 47.44%.

**Insight:** TV Shows account for a slightly higher share of the displayed revenue metric than Movies.

**Important:** The revenue metric is calculated using Monthly_Fee × Monthly_Sessions. It is not actual subscription revenue.

### 4. Genre Analysis

The leading genres displayed in the dashboard include:

- Romance
- Thriller
- Sci-Fi
- Drama
- Comedy
- Action
- Crime
- Documentary
- Horror
- Animation

**Insight:** Romance and Thriller have the highest representation in the displayed genre analysis.

### 5. Content Analysis

The leading titles displayed in the dashboard include:

1. Wednesday
2. You
3. Peaky Blinders
4. Sex Education
5. The Umbrella Academy
6. The Crown
7. Squid Game
8. The Witcher
9. The Queen's Gambit
10. Stranger Things

**Insight:** These titles have the highest representation in the displayed customer-count analysis.

### 6. Device Analysis

| Device | Customers |
|---|---:|
| Gaming Console | 213 |
| Smart TV | 211 |
| Tablet | 196 |
| Laptop | 182 |
| Mobile | 169 |
| Unknown | 4 |

**Insight:** Gaming Consoles have the highest customer count, closely followed by Smart TVs.

### 7. Customer Engagement

- Average Watch Hours: 42.61.
- Average Rating: 3.75.

**Insight:** The average watch hours and ratings provide an overview of viewing activity and recorded content ratings in the dataset.

---

## 💡 Business Recommendations

| Area | Recommendation |
|---|---|
| Customer Retention | Investigate cancellation patterns and identify reasons for customer churn. |
| Subscription Growth | Study Premium customer preferences and identify opportunities for plan upgrades. |
| Content Strategy | Focus on understanding popular genres and customer content preferences. |
| Content Performance | Analyze the performance of popular titles to understand customer interests. |
| Device Experience | Improve streaming experiences across Gaming Consoles and Smart TVs. |
| Customer Engagement | Identify customers with lower viewing activity and explore ways to improve engagement. |
| Geographical Analysis | Study countries with lower customer representation to identify potential growth opportunities. |
| Revenue Analysis | Use actual subscription billing records to calculate accurate subscription revenue. |

---

## 📚 What I Learned from This Project

This project helped me develop practical knowledge of the complete data analytics workflow.

### Excel

- Raw dataset exploration.
- Understanding data structure.
- Identifying data quality issues.
- Initial data inspection.

### Python

- Loading Excel datasets using Pandas.
- Data cleaning and preprocessing.
- Handling missing values.
- Removing duplicate records.
- Standardizing categorical data.
- Converting data types.
- Handling invalid numerical values.
- Working with datetime columns.
- Feature engineering.
- Exporting cleaned datasets.

### SQL

- Creating databases and tables.
- Connecting Python with MySQL.
- Importing cleaned datasets.
- Writing SQL queries.
- Applying aggregate functions.
- Grouping and sorting records.
- Performing business analysis.
- Extracting meaningful insights.

### Power BI

- Importing data from MySQL.
- Creating DAX measures.
- Building KPI cards.
- Creating different chart visualizations.
- Using slicers for interactive filtering.
- Developing geographical visualizations.
- Creating report-page tooltips.
- Designing interactive dashboards.

### Business & Analytical Skills

- Understanding business requirements.
- Translating business questions into analytical queries.
- Interpreting analytical results.
- Identifying customer behaviour patterns.
- Generating business insights.
- Presenting findings through data visualization.

---

## ⚠️ Data Limitations

- This project uses a synthetic dataset and does not represent actual Netflix business data.
- Customer counts are calculated using unique Customer_ID values where appropriate.
- The Customer_Revenue column represents an activity-weighted project metric rather than actual subscription revenue.
- Genre and title popularity are based on the available dataset records, not verified streaming-event counts.
- Business insights should be interpreted within the context of the synthetic dataset.

---

## 🏁 Project Conclusion

The Netflix Data Analytics project demonstrates a complete end-to-end data analytics workflow using Excel, Python, SQL, and Power BI.

The project started with raw data exploration and quality assessment in Excel, followed by data cleaning, preprocessing, and feature engineering using Python.

The cleaned dataset was then stored in MySQL, where SQL queries were used to perform business analysis and extract meaningful information.

Finally, Power BI was used to create an interactive dashboard with KPI cards, charts, slicers, geographical analysis, and report-page tooltips.

The analysis provided insights into customer distribution, subscription preferences, account status, content popularity, device usage, and customer engagement.

**Overall, this project helped me understand how to transform raw data into meaningful business insights and present analytical findings through interactive dashboards to support data-driven decision-making.**

---

## 📁 Project Structure

```text
Netflix-Data-Analytics/
│
├── Dataset/
│   ├── Netflix_Unclean_Project.xlsx
│   ├── Netflix_Clean_Data.xlsx
│   └── Netflix_Clean_Data.csv
│
├── Python/
│   └── Netflix_Data_Cleaning.ipynb
│
├── SQL/
│   └── Netflix_SQL_Analysis.sql
│
├── PowerBI/
│   └── Netflix_Dashboard.pbix
│
├── Images/
│   └── Netflix_Dashboard.png
│
└── README.md
```

---

## 📦 Project Deliverables

- Raw Netflix dataset.
- Cleaned Excel dataset.
- Cleaned CSV dataset.
- Python data-cleaning notebook.
- MySQL database and customer table.
- SQL business analysis queries.
- Power BI dashboard file (`.pbix`).
- Dashboard screenshot.
- DAX measures table.
- Project documentation.

---

## 👨‍💻 Author

**Vishal Khashimpure**

Computer Science Graduate | Aspiring Data Analyst

**Technical Skills:** Excel | Python | SQL | Power BI | Data Analytics

---

⭐ If you find this project useful, consider giving the repository a star!
