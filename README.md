# Titanic-EDA-Analysis
Exploratory Data Analysis (EDA) of the Titanic dataset using Python. Includes data cleaning, feature engineering, correlation analysis, and professional visualizations to identify key factors influencing passenger survival.

# 🚢 Titanic EDA Analysis

## 📌 Project Overview

This project performs **Exploratory Data Analysis (EDA)** on the Titanic dataset to identify the factors that influenced passenger survival. The analysis includes data cleaning, feature engineering, correlation analysis, and multiple visualizations to uncover meaningful patterns and insights.

The project was completed using **Python, Pandas, Matplotlib, and Seaborn** as part of a Data Science internship task.

## 🎯 Objectives

* Clean and preprocess the Titanic dataset
* Handle missing values
* Perform exploratory data analysis
* Create meaningful visualizations
* Discover factors affecting passenger survival
* Present insights using professional charts

## 🛠 Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Google Colab
* GitHub

## 📂 Dataset

The Titanic dataset contains information about passengers, including:

* Passenger Class (Pclass)
* Gender (Sex)
* Age
* Fare
* Embarkation Port
* Family Information
* Survival Status

Dataset Source: Titanic Dataset

## 🧹 Data Preprocessing

The following preprocessing steps were performed:

* Filled missing Age values using the mean age
* Filled missing Embarked values using the most frequent port
* Removed the Cabin column due to excessive missing values
* Created a new feature called FamilySize
* Created Age Groups for survival analysis

## 📊 Visualizations

The project includes:
 1. Survival Rate by Gender
 Shows the significant difference in survival rates between male and female passengers.
 2. Survival Rate by Passenger Class
 Analyzes how ticket class affected survival chances.
 3. Survival Rate by Family Size
 Explores the relationship between family size and survival.
 4. Survival Rate by Embarkation Port
 Compares survival rates across different boarding ports.
 5. Correlation Heatmap
 Visualizes relationships among numerical features.
 6. Fare Distribution by Survival
 Examines how ticket fare influenced survival outcomes.
 7. Passenger Class Distribution by Gender
 Provides additional demographic insights.

## 🔍 Key Findings

* Female passengers had a significantly higher survival rate (74.2%) than male passengers (18.9%).
* First-class passengers had the highest survival rate (63%).
* Third-class passengers had the lowest survival rate (24.2%).
* Passengers embarking from Cherbourg showed the highest survival rate.
* Families with 2–4 members had better chances of survival.
* Higher ticket fares were generally associated with higher survival rates.
* Passenger class, gender, fare, and family size were important factors influencing survival.

## 📈 Conclusion

This analysis demonstrates how exploratory data analysis can uncover meaningful patterns in historical datasets. The results show that socioeconomic status, gender, family structure, and travel class played a major role in determining survival outcomes during the Titanic disaster.

