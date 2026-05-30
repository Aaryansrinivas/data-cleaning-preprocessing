
# Data Cleaning & Preprocessing using Titanic Dataset

## Overview

This project demonstrates the complete data cleaning and preprocessing workflow used in Machine Learning. The Titanic dataset was used to perform data exploration, handle missing values, encode categorical variables, detect and remove outliers, scale numerical features, and visualize the processed data.

## Objectives

- Understand raw dataset structure
- Handle missing values effectively
- Convert categorical data into numerical format
- Detect and remove outliers
- Normalize/standardize numerical features
- Visualize data distributions and correlations
- Prepare data for Machine Learning models

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Jupyter Notebook

## Dataset

Titanic Passenger Dataset

Dataset contains information such as:
- Passenger ID
- Survival Status
- Passenger Class
- Name
- Sex
- Age
- Fare
- Cabin
- Embarkation Port

## Tasks Performed

### 1. Data Exploration
- Loaded dataset using Pandas
- Checked dataset dimensions
- Examined data types and statistics
- Identified missing values

### 2. Missing Value Handling
- Filled missing Age values using Median
- Filled missing Embarked values using Mode
- Removed Cabin column due to excessive missing values

### 3. Categorical Data Encoding
- Applied Label Encoding on Sex column
- Applied One-Hot Encoding on Embarked column

### 4. Feature Selection
- Removed irrelevant columns:
  - PassengerId
  - Name
  - Ticket

### 5. Outlier Detection
- Used Boxplots for visualization
- Applied IQR (Interquartile Range) method

### 6. Outlier Removal
- Removed records containing Fare outliers

### 7. Feature Scaling
- Applied StandardScaler on:
  - Age
  - Fare

### 8. Data Visualization
- Missing Value Heatmap
- Boxplots
- Histograms
- Correlation Heatmap

## Project Structure



Data-Cleaning-Preprocessing/
│
├── titanic.csv
├── cleaned_titanic.csv
├── preprocessing.ipynb
├── README.md
└── screenshots/



## Results

Successfully completed:
- Data Cleaning
- Missing Value Treatment
- Categorical Encoding
- Outlier Detection & Removal
- Feature Scaling
- Data Visualization

The final cleaned dataset is stored as:



cleaned_titanic.csv



## Key Learning Outcomes

- Data preprocessing is essential before training ML models.
- Missing values can significantly impact model performance.
- Categorical features must be converted into numerical form.
- Outliers can skew model predictions.
- Feature scaling improves model efficiency and accuracy.


