# Customer Shopping Behavior Analysis

## 📊 Project Overview

This project analyzes customer shopping behavior using transactional data from **3,900 purchases** across various product categories. The goal is to uncover insights into spending patterns, customer segments, product preferences, and subscription behavior to guide strategic business decisions.

## 🛠️ Technical Stack

- **Python** (Pandas, NumPy) - Data cleaning and preprocessing
- **PostgreSQL** - Data storage and SQL analysis
- **Power BI** - Data visualization and dashboard creation

## 📁 Dataset Information

- **Rows**: 3,900 purchases
- **Columns**: 18 features
- **Key Features**:
  - Customer demographics (Age, Gender, Location, Subscription Status)
  - Purchase details (Item Purchased, Category, Purchase Amount, Season, Size, Color)
  - Shopping behavior (Discount Applied, Promo Code Used, Previous Purchases, Frequency of Purchases, Review Rating, Shipping Type)

## 🔍 Analysis Workflow

### 1. Data Preparation & Cleaning (Python)
- Loaded and explored dataset structure using `pandas`
- Handled missing values in Review Rating column using median imputation
- Standardized column names to snake_case
- Feature engineering:
  - Created `age_group` column by binning customer ages
  - Created `purchase_frequency_days` from purchase data
- Removed redundant columns (`promo_code_used`)
- Integrated with PostgreSQL for SQL analysis

### 2. SQL Business Analysis
Performed comprehensive analysis to answer key business questions:

1. **Revenue by Gender** - Compared total revenue from male vs. female customers
2. **High-Spending Discount Users** - Identified customers using discounts but spending above average
3. **Top 5 Products by Rating** - Found products with highest average review ratings
4. **Shipping Type Comparison** - Compared average purchase amounts between shipping methods
5. **Subscribers vs. Non-Subscribers** - Analyzed spending patterns across subscription status
6. **Discount-Dependent Products** - Identified products with highest discount usage rates
7. **Customer Segmentation** - Classified customers into New, Returning, and Loyal segments
8. **Top 3 Products per Category** - Listed most purchased items in each category
9. **Repeat Buyers & Subscriptions** - Examined correlation between purchase frequency and subscriptions
10. **Revenue by Age Group** - Calculated revenue contribution across different age segments

### 3. Data Visualization (Power BI)
Created an interactive dashboard featuring:
- Key metrics: Customer count, average purchase amount, average rating
- Subscription status distribution
- Revenue and sales by category
- Revenue and sales by age group
- Gender and shipping type breakdowns

## 📊 Dashboard Preview

![Dashboard Screenshot](/Image/Customer_Behavior_Dashboard.png)

## 📈 Key Insights

- **Revenue Distribution**: Male customers generated significantly higher revenue ($157,890) compared to female customers ($75,191)
- **Subscription Impact**: 27% of customers are subscribers, contributing to 27% of total revenue
- **Age Group Performance**: Young Adults generated the highest revenue ($62,143)
- **Product Performance**: Gloves have the highest average rating (3.86), while Hats have the highest discount dependency (50%)
- **Shipping Preference**: Express shipping users have slightly higher average purchase amounts
- **Customer Loyalty**: 80% of customers fall into the "Loyal" segment

## 💡 Business Recommendations

1. **Boost Subscriptions** - Promote exclusive benefits and perks for subscribers
2. **Customer Loyalty Programs** - Implement rewards to strengthen customer retention
3. **Review Discount Policy** - Balance discount strategies with profit margins
4. **Product Positioning** - Highlight top-rated and best-selling products in marketing campaigns
5. **Targeted Marketing** - Focus efforts on high-revenue age groups and express-shipping users

## Conclusion

This analysis successfully uncovered key customer behavior patterns and revenue drivers through comprehensive data exploration. The insights provide actionable strategies for targeted marketing, product optimization, and customer retention. By identifying high-value segments and growth opportunities, this project delivers a clear roadmap for business improvement. The end-to-end analytical approach demonstrates the power of data-driven decision making. Ultimately, these findings enable smarter business strategies to boost revenue and enhance customer engagement.