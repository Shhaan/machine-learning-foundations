Ecommerce Customer Analysis – Linear Regression Project
Project Overview

In this project, I worked on a contract-style task for an Ecommerce company based in New York City. The company sells clothing online and also offers in-store styling sessions.

Customers visit the store for advice from a personal stylist and later purchase clothes either through the mobile app or the website.

The goal of this project was to analyze customer data and help the company decide whether they should focus more on improving their mobile app or their website.

What I Did
1. Data Cleaning

Loaded the dataset from CSV

Checked for missing values

Verified data types

Removed unnecessary columns (like email, address, avatar)

Prepared the dataset for model training

2. Data Visualization

Used:

Pandas

Matplotlib

Seaborn

Performed:

Pairplots to understand relationships

Correlation heatmap

Scatter plots between features and yearly amount spent

Distribution plots

This helped understand which features influence customer spending.

3. Model Training

Split data into training and testing sets

Trained a Linear Regression model using Scikit-Learn

Checked coefficients to understand feature impact

Evaluated the model using:

MAE

MSE

RMSE

4. Business Insight

Based on the coefficient analysis, I compared:

Time on App

Time on Website

Length of Membership

Session Length

From the model results, I identified which platform has a stronger impact on yearly spending and suggested where the company should focus its improvement efforts.

Final Output

Cleaned dataset

Trained Linear Regression model

Evaluation metrics

Business recommendation based on model coefficients

Technologies Used

Python

NumPy

Pandas

Matplotlib

Seaborn

Scikit-Learn

What I Learned

How to clean real-world style data

How to visualize relationships between features

How to interpret Linear Regression coefficients

How to connect ML results with business decisions