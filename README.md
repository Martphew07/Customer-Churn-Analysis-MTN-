# MTN Customer Churn Analysis

## Project Overview
This project analyzes customer churn within a telecom dataset to identify key factors influencing customer attrition and retention. The goal is to generate actionable insights that support data-driven decision-making and improve customer retention strategies.

## Business Context
MTN (a telecom company) wants to understand:
- Why customers are leaving (churn)?
- Which customers are at risk?
- How to reduce churn and improve retention?

## Key Columns & What They Mean
- Customer_ID → Unique user
- Age / Gender / State → Customer segmentation
- Subscription Plan → Pricing tier (important for churn)
- Tenure → How long customer has stayed
- Data Usage → Engagement level
- Number of Purchases → Activity level
- Revenue → Value of customer
- Satisfaction Rate → Experience indicator
- Churn Status → Target variable (Yes/No)
- Churn Reason → WHY they left 

## Methodology

### Data Cleaning & Preparation
- Removed irrelevant and unnamed columns  
- Handled duplicate records (noticed repeated Customer IDs)
- Treated missing values  (e.g. churn status, revenue)
- Standardized data formats (dates, revenue, gender [Male/M])

### Exploratory Data Analysis (EDA)
- Overall Churn Rate: % of customers who churned
- Churn by Subscription Plan: Which plan loses the most customers?
- 

### Churn Analysis
- Calculated overall churn rate  
- Analyzed churn across:
  - Subscription plans  
  - Satisfaction rate
  - Customer tenure  
  - Data usage

### Data Visualization
- Developed dashboards to present:
  - Churn rate KPI  
  - Revenue insights  
  - Customer segmentation  
  - Behavioral trends  

## Tools and Technologies
- Excel (data cleaning, data visualization and dashboarding)  

## Key Insights
- Customers with low satisfaction levels are more likely to churn  
- New customers show higher churn rates  
- Certain subscription plans experience higher churn  
- Lower engagement (data usage) correlates with higher churn  

## Recommendations
- Improve experience for low-satisfaction customers  
- Implement retention strategies for new customers  
- Optimize underperforming subscription plans  
- Increase engagement for low-usage users  

## Dashboard Preview
<img width="1563" height="706" alt="image" src="https://github.com/user-attachments/assets/4a0f7a29-c7f7-4cc8-8780-6f0c878c40c4" />

## Author
**Matthew Oyeleye**  
Data Analyst
