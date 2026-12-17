# Week 4 – Sales Analysis and Prediction Capstone Project

## Project Overview
This project focuses on analyzing sales data, identifying business trends, predicting sales using Machine Learning, and creating an interactive dashboard using Power BI.

## Objectives
- Perform Exploratory Data Analysis (EDA).
- Clean and preprocess the sales dataset.
- Create visualizations to understand sales performance.
- Build a Linear Regression model to predict sales.
- Develop a Power BI dashboard.
- Identify key findings and provide business recommendations.

## Dataset Description
The dataset contains 700 records and 16 columns.

Important columns:
- Segment
- Country
- Product
- Units Sold
- Sale Price
- Gross Sales
- Discounts
- Sales
- COGS
- Profit
- Date
- Month Name
- Year

## Tools and Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Microsoft Excel
- Microsoft Power BI

## Project Workflow

### 1. Data Cleaning
- Checked missing values.
- Checked duplicate records.
- Filled missing Discount Band values with "Unknown".
- Removed duplicate records.
- Cleaned column names.

### 2. Exploratory Data Analysis
Created the following visualizations:
- Total Sales by Country
- Total Profit by Product
- Monthly Sales Trend

### 3. Machine Learning – Linear Regression
- Selected Units Sold, Sale Price, Discounts and COGS as input features.
- Selected Sales as the target variable.
- Split the dataset into 80% training and 20% testing data.
- Trained a Linear Regression model.
- Generated sales predictions.
- Evaluated the model using MAE, MSE, RMSE and R² Score.

### 4. Power BI Dashboard
Created three visualizations:
- Total Sales by Country
- Total Profit by Product
- Monthly Sales Trend

## Key Findings
- The United States has the highest total sales among the countries shown.
- Paseo generates the highest total profit among the products shown.
- Sales vary across different months.
- Linear Regression was used to predict sales.

## Recommendations
- Focus on countries generating higher sales.
- Promote profitable products.
- Analyze monthly sales patterns.
- Use sales predictions to support business planning.

## Project Files
- Python Notebook (`.ipynb`)
- Cleaned Dataset (`.xlsx`)
- Power BI Dashboard (`.pbix`)
- Project Report (`.docx`)

## Conclusion
This capstone project provided practical experience in data cleaning, exploratory data analysis, Machine Learning and data visualization. It demonstrates how Python and Power BI can be used to analyze sales data and support business decisions.

**Project:** Week 4 – Data Visualization and Capstone Project
