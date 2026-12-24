# # 🪔 Diwali Sales Analysis

## 📌 Project Overview

This project focuses on Exploratory Data Analysis (EDA) of Diwali sales data to understand customer purchasing behaviour and identify patterns in sales.

The analysis is performed using Python libraries such as NumPy, Pandas and Matplotlib.

## 🎯 Objectives

- Understand customer purchasing behaviour.
- Analyse sales based on gender and age groups.
- Explore purchasing patterns across different states and zones.
- Analyse sales across different occupations.
- Identify popular product categories and products.
- Extract meaningful insights from the dataset.

## 🛠️ Technologies Used

- **Python** – Programming language
- **NumPy** – Numerical operations
- **Pandas** – Data manipulation and analysis
- **Matplotlib** – Data visualization
- **Google Colab** – Development environment

## 📂 Dataset Information

The dataset contains customer and purchase-related information.

- Total records: 11,251
- Total columns: 15

Some important columns include:

| Column | Description |
|---|---|
| User_ID | Unique customer identifier |
| Gender | Customer gender |
| Age | Customer age |
| Age Group | Customer age category |
| State | Customer's state |
| Zone | Geographical zone |
| Occupation | Customer occupation |
| Product_Category | Purchased product category |
| Orders | Number of orders |
| Amount | Purchase amount |

## 🔍 Data Cleaning

The following preprocessing steps were performed:

- Inspected the dataset using `head()`, `tail()`, `shape` and `info()`.
- Removed unnecessary columns.
- Identified missing values.
- Removed rows containing missing values.
- Converted the Amount column to integer datatype.

After cleaning, the dataset contained **11,239 records and 13 columns**.

## 📊 Exploratory Data Analysis

The project explores different aspects of customer purchasing behaviour:

1. Gender-wise customer distribution and purchasing patterns.
2. Age-group-wise sales analysis.
3. Marital-status-based purchasing behaviour.
4. State-wise and zone-wise sales analysis.
5. Occupation-wise purchasing patterns.
6. Product-category-wise sales analysis.
7. Product-wise order counts and purchase amounts.

Pandas operations such as `groupby()`, `agg()`, `value_counts()` and `sort_values()` were used to analyse the data.

Matplotlib was used to visualize the findings through graphs and charts.

## 💡 Key Observations

- Female customers account for a larger proportion of purchases than male customers.
- Female customers also have a slightly higher average purchase amount.
- Clothing and Apparel, Food, and Electronics and Gadgets are among the major product categories in the sales analysis.

## 📚 Learning Outcomes

Through this project, I practised:

- Data inspection and cleaning using Pandas.
- Handling missing values.
- Working with numerical and categorical data.
- Grouping and aggregating datasets.
- Sorting and filtering data.
- Creating visualizations using Matplotlib.
- Extracting insights from real-world datasets.

## 🚀 Conclusion

This project helped me gain practical experience in Exploratory Data Analysis and understand how Python libraries can be used to analyse datasets and extract meaningful business insights.

---

**Project Status:** Completed – Exploratory Data Analysis

**Author:** Ajith Kumar K S
