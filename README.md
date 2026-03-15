📊 Customer Churn & Netflix Data Analysis
Skybrisk Internship – Month 3 Project
📌 Project Overview

This project was completed as part of the Skybrisk Internship (Month 3).
The objective of this project is to perform data preparation, feature engineering, and exploratory data analysis (EDA) on real-world datasets.

Two datasets were analyzed:

1️⃣ Telecom Customer Churn Dataset
2️⃣ Netflix Titles Dataset

The goal is to extract meaningful insights from data and understand patterns that influence customer behavior and content trends.

📂 Project Structure
project
│
├── churn_analysis.ipynb
├── netflix_analysis.ipynb
├── cleaned_churn_dataset.csv
├── README.md
🧰 Technologies Used

Python

Pandas

NumPy

Seaborn

Matplotlib

Jupyter Notebook

📊 Project 1: Customer Churn Analysis
Objective

The objective of this analysis is to explore customer data and identify factors that contribute to customer churn in a telecom company.

Customer churn refers to customers leaving a service provider.

Understanding churn patterns helps companies improve customer retention strategies.

Dataset Description

The dataset contains customer information such as:

Feature	Description
customerID	Unique customer identifier
gender	Customer gender
tenure	Number of months customer stayed
MonthlyCharges	Monthly service charge
TotalCharges	Total amount paid
Contract	Contract type
InternetService	Internet service type
Churn	Whether customer left the company
🔧 Data Preparation Steps

Several preprocessing steps were performed to clean and prepare the dataset:

1. Handling Missing Values

The TotalCharges column contained blank values.

df["TotalCharges"] = pd.to_numeric(df["TotalCharges"], errors="coerce")
df["TotalCharges"].fillna(df["TotalCharges"].median(), inplace=True)

Blank values were converted into numeric values and missing entries were filled using the median.

2. Feature Engineering

A new feature called Tenure Group was created to categorize customers based on how long they stayed with the company.

def tenure_group(tenure):
    if tenure <= 12:
        return "0-12 months"
    elif tenure <= 24:
        return "13-24 months"
    elif tenure <= 48:
        return "25-48 months"
    else:
        return "48+ months"

This helps analyze churn behavior across different customer durations.

3. Binary Encoding

Some categorical variables such as Yes/No were converted into numerical format.

Example:

Yes → 1  
No → 0

This makes the dataset easier to analyze and prepare for machine learning models.

📈 Exploratory Data Analysis (EDA)

EDA was performed to understand patterns and relationships between features.

Visualizations created:

Churn distribution

Contract type vs churn

Monthly charges vs churn

Correlation heatmap

Example visualization:

sns.countplot(x="Churn", data=df)

This shows how many customers stayed versus those who left.

📊 Key Insights from Churn Analysis

Several insights were discovered during the analysis:

1️⃣ Customers with month-to-month contracts have the highest churn rate.

2️⃣ Customers with higher monthly charges are more likely to leave.

3️⃣ Customers with longer tenure rarely churn, indicating strong customer loyalty.

4️⃣ Fiber optic internet users show a higher churn tendency.

5️⃣ Customers using paperless billing show slightly higher churn behavior.

These insights help telecom companies improve retention strategies.

🎬 Project 2: Netflix Data Analysis
Objective

The goal of this analysis is to explore the Netflix titles dataset to understand content trends, genre distribution, and country-wise production.

Dataset Features
Column	Description
show_id	Unique ID
type	Movie or TV Show
title	Content title
director	Director name
cast	Actors
country	Production country
release_year	Release year
rating	Content rating
listed_in	Genre
🔧 Data Cleaning

Missing values were handled for several columns.

Example:

netflix["director"].fillna("Unknown", inplace=True)
netflix["country"].fillna("Unknown", inplace=True)

The date_added column was also converted to datetime format.

📊 Exploratory Analysis

Different visualizations were created to analyze Netflix content.

Examples:

Movie vs TV Shows Distribution
netflix["type"].value_counts().plot.pie(autopct="%1.1f%%")
Content Release Trend
sns.lineplot(x="release_year", data=netflix)
Top Genres
netflix["listed_in"].value_counts().head(10).plot.bar()
📈 Key Insights from Netflix Analysis

Important insights discovered:

1️⃣ Netflix contains more movies than TV shows.

2️⃣ Content production increased significantly after 2015.

3️⃣ The United States produces the most Netflix content.

4️⃣ Drama and Comedy are the most popular genres.

5️⃣ Netflix focuses heavily on modern content released after 2010.

🎯 Project Outcomes

This project demonstrates practical experience in:

Data cleaning

Feature engineering

Exploratory data analysis

Data visualization

Extracting insights from real datasets

The project highlights the importance of data preparation before applying machine learning models.
