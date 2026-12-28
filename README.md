# Customer_behavior_analysis

# 📊 Customer Shopping Behavior Analysis

## 📌 Project Overview
An end-to-end data analytics project on 3,900 retail purchases. It examines spending patterns, customer segments, product preferences and subscription behavior using Python, SQL Server and Power BI, and turns the findings into business recommendations.

## 📁 Dataset
- **File:** `customer_shopping_behavior.csv`
- **Source:** [Add dataset link]
- **Size:** 3,900 rows, 18 columns
- **Customer details:** age, gender, location, subscription status
- **Purchase details:** item, category, amount, season, size, color
- **Shopping behavior:** discounts, promo codes, previous purchases, purchase frequency, review rating, shipping type
- **Missing data:** 37 values in Review Rating

## 🛠️ Tools & Technologies
| Tool | Purpose |
|---|---|
| Python (pandas), Jupyter | Data loading, EDA and cleaning |
| SQLAlchemy, pyodbc | Loading data into the database |
| Microsoft SQL Server | Business analysis in T-SQL |
| Power BI | Interactive dashboard |
| PowerPoint | Stakeholder presentation |

## ❓ Business Problem
How can a retail company use shopping data to identify trends, improve customer engagement, and optimize marketing and product strategies?

## 🔄 Project Workflow
### 1. Data Loading and EDA
Loaded the data with pandas, checked its structure with `df.info()` and reviewed summary statistics with `describe()`.

### 2. Data Cleaning and Preprocessing
- Filled missing review ratings with the median of each product category.
- Renamed columns to snake_case.
- Created `age_group` (age quartiles) and `purchase_frequency_days`.
- Dropped `promo_code_used`, which was identical to `discount_applied`.

### 3. SQL Analysis
Loaded the cleaned data into SQL Server and analyzed:
1. Revenue by gender
2. High-spending discount users
3. Top 5 products by rating
4. Standard vs Express shipping
5. Subscribers vs non-subscribers
6. Discount-dependent products
7. Customer segmentation (New, Returning, Loyal)
8. Top 3 products per category
9. Repeat buyers and subscriptions
10. Revenue by age group

### 4. Dashboard, Report and Presentation
- **Dashboard:** built in Power BI with KPIs, charts and filters.
- **Report:** documents the process, query results and recommendations.
- **Presentation:** communicates the insights to stakeholders.

## 📊 Dashboard Preview
Shows customer count, average purchase amount, average rating, subscription split, and revenue and sales by category and age group.

![Dashboard](dashboard.png)

## 📈 Key Results & Insights
| Area | Finding |
|---|---|
| Revenue by gender | Male $157,890 (68%), Female $75,191 (32%) |
| Top age group | Young Adult, $62,143 |
| Subscriptions | 27% of customers; average spend $59.49 vs $59.87 for non-subscribers |
| Segments (previous purchases) | New (1): 83, Returning (2–10): 701, Loyal (over 10): 3,116 |
| Top rated | Gloves (3.86), Sandals (3.84), Boots (3.82) |
| Most discounted | Hat (50%), Sneakers (49.66%), Coat (49.07%) |
| Shipping | Average purchase: Express $60.48, Standard $58.46 |

## 💡 Business Recommendations
- Promote exclusive subscriber benefits.
- Reward repeat buyers through a loyalty program.
- Review the discount policy to protect margins.
- Feature top-rated and best-selling products in campaigns.
- Target high-revenue age groups and express-shipping users.

## 📂 Project Files
| File | Description |
|---|---|
| `Business Problem Document.pdf` | Problem statement and deliverables |
| `customer_shopping_behavior.csv` | Raw dataset |
| `Customer_shopping_behavior.ipynb` | Python EDA, cleaning and database load |
| `Customer_behavior_sql_queries.sql` | SQL business queries |
| `Customer_behavior_dashboard.pbix` | Power BI dashboard |
| `Customer Shopping Behavior Analysis Report.pdf` | Project report |
| `Customer_Shoping_behavior_analysis.pptx` | Presentation |

## 🚀 How to Run
**Requirements:** Python, SQL Server (Express works), ODBC Driver 18 for SQL Server and Power BI Desktop.

1. Clone the repository:
   ```bash
   git clone [Your repository URL]
   cd [Your repository folder]
   ```
2. Install the libraries:
   ```bash
   pip install pandas sqlalchemy pyodbc jupyter
   ```
3. In SQL Server, run `CREATE DATABASE Customer_behavior;`
4. Open the notebook, replace the server name in the connection string with your own, and run all cells. It uses Windows authentication and creates the `customer` table.
5. Run the `.sql` file against the `Customer_behavior` database in SQL Server Management Studio.
6. Open the `.pbix` file in Power BI Desktop and update the data source if needed.

## 🎯 Skills Demonstrated
Data cleaning · EDA · Feature engineering · SQL · Data visualization · Business reporting

## 👨‍💻 Author
**[Your Name]**

GitHub: [Your profile URL] · LinkedIn: [Your profile URL]
