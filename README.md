Customer Churn Prediction
Project Overview

This project focuses on predicting customer churn using machine learning techniques. Customer churn refers to customers who stop using a company's services. By analyzing customer data, this model helps identify customers who are likely to leave so that businesses can take preventive actions.
The project includes data preprocessing, exploratory analysis, feature encoding, model training, and evaluation using multiple machine learning algorithms.
Dataset

The dataset contains customer information such as:
Customer tenure
Monthly charges
Total charges
Contract type
Internet service
Payment method
Churn status (Target variable)
The target variable Churn indicates whether a customer has left the service.

Project Workflow
1. Data Loading
The dataset is loaded using Pandas for analysis and preprocessing.

2. Data Cleaning
Converted TotalCharges column to numeric values
Handled missing values
Removed unnecessary columns like customerID

3. Data Preprocessing
Encoded categorical variables using Label Encoding
Split the dataset into training and testing sets

4. Exploratory Data Analysis
Boxplots were used to detect outliers
Data distribution was visualized using Seaborn and Matplotlib

5. Model Building
Multiple machine learning models were implemented:
Logistic Regression
Decision Tree Classifier
Random Forest Classifier

6. Model Evaluation
Models were evaluated using Accuracy Score to compare performance.

Technologies Used
Python
NumPy
Pandas
Seaborn
Matplotlib
Scikit-learn

Machine Learning Models Used
Logistic Regression
Decision Tree
Random Forest

Project Goal
The main objective of this project is to build a machine learning model that can predict whether a customer will churn, helping companies improve customer retention strategies.
