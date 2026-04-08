🏠 House Price Prediction using Machine Learning
📌 Project Overview

This project aims to predict house prices based on various property features such as area, number of bedrooms, bathrooms, age of property, location, and property type. The goal is to build a machine learning model that can help real estate stakeholders make data-driven pricing decisions.

This project demonstrates a complete end-to-end data science workflow including data preprocessing, exploratory data analysis, model building, evaluation, and prediction.

🎯 Problem Statement

Real estate companies need accurate price estimation to:

Help buyers make informed decisions
Assist sellers in pricing properties correctly
Improve market analysis
Reduce manual estimation errors

This project solves this problem using machine learning.

📊 Dataset Description

The dataset contains the following features:

Column Name	Description
Property_ID	Unique property identifier
Area	Property area in square feet
Bedrooms	Number of bedrooms
Bathrooms	Number of bathrooms
Age	Age of property (years)
Location	Rural / Suburb / City Center
Property_Type	Apartment / House / Villa
Price	Property price (Target variable)
⚙️ Technologies Used
Python 🐍
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
Jupyter Notebook
🔄 Machine Learning Workflow
Data Collection
Data Cleaning
Exploratory Data Analysis
Feature Encoding
Train-Test Split
Model Training
Model Evaluation
Prediction
Model Saving
📈 Exploratory Data Analysis

Key visualizations performed:

Area vs Price scatter plot
Location vs Price box plot
Property Type vs Price comparison
Correlation analysis
🤖 Model Used

Linear Regression

The model was trained using:

80% Training data
20% Testing data
📊 Model Evaluation Metrics
Mean Absolute Error (MAE)
Mean Squared Error (MSE)
R² Score

These metrics help evaluate prediction accuracy.

🔮 Prediction Example

Input:

Area = 3000  
Bedrooms = 3  
Bathrooms = 2  
Age = 10  
Location = Suburb  
Property Type = House  

Output:

Predicted Price = ₹ (Model Prediction)