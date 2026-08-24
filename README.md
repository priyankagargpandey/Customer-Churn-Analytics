# 📊 Customer Churn Analytics

![Customer Churn Analytics with Python & Pandas](project_banner.png)

### Exploratory Data Analysis using Python, Pandas, NumPy, Matplotlib & Seaborn

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-purple?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Analysis-blue?logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-lightblue)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)

---

## 📌 Project Overview

Customer churn is an important business problem for subscription-based companies.

This project performs **Exploratory Data Analysis (EDA)** on customer churn data to understand customer behavior and identify patterns associated with churn.

Using **Python, Pandas, NumPy, Matplotlib, and Seaborn**, the project analyzes customer demographics, tenure, contracts, services, and payment methods to understand which customer groups are more likely to churn.

---

## 🎯 Project Objectives

- Understand the structure of the customer dataset
- Clean and prepare the data for analysis
- Handle missing and blank values
- Check duplicate customer records
- Perform Exploratory Data Analysis
- Analyze customer churn distribution
- Study churn based on customer demographics
- Analyze churn by contract type
- Analyze churn based on customer tenure
- Analyze churn across different services
- Analyze churn by payment method
- Generate meaningful business insights

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| 🐍 Python | Programming & Analysis |
| 🐼 Pandas | Data Cleaning & Manipulation |
| 🔢 NumPy | Numerical Operations |
| 📊 Matplotlib | Data Visualization |
| 📈 Seaborn | Statistical Visualization |
| 📓 Jupyter Notebook | Development Environment |

---

## 📂 Dataset

The dataset contains customer information related to a telecommunications service.

### Dataset Details

- **Records:** 7,043 customers
- **Features:** 21 columns
- **Target Variable:** `Churn`

### Important Features

- CustomerID
- Gender
- SeniorCitizen
- Partner
- Dependents
- Tenure
- PhoneService
- MultipleLines
- InternetService
- OnlineSecurity
- OnlineBackup
- DeviceProtection
- TechSupport
- StreamingTV
- StreamingMovies
- Contract
- PaperlessBilling
- PaymentMethod
- MonthlyCharges
- TotalCharges
- Churn

---

## 🔄 Project Workflow

```text
Dataset
   ↓
Data Loading
   ↓
Data Understanding
   ↓
Data Cleaning
   ↓
Data Validation
   ↓
Exploratory Data Analysis
   ↓
Data Visualization
   ↓
Pattern Identification
   ↓
Business Insights
   ↓
Conclusion
```

# 🧹 Data Cleaning

The following data-preprocessing steps were performed:

Loaded the dataset using Pandas
Checked the number of rows and columns
Inspected column names and data types
Checked missing values
Identified blank values in TotalCharges
Replaced blank TotalCharges values
Converted TotalCharges into numeric format
Checked duplicate customerID values
Generated descriptive statistics
Converted SeniorCitizen values from 0/1 into No/Yes

# 📊 Exploratory Data Analysis

## 1. Customer Churn Distribution

 The first analysis examines how many customers stayed with the company and how many customers churned.

 ![Customer Churn Distribution](churn_distribution.png)


## Key Insight

The majority of customers stayed with the company, while a smaller proportion of customers churned.

## 2. Churn Percentage

![Churn Percentage](churn_percentage.png)

## Key Insight

 The analysis shows that approximately 26.54% of customers churned.
 This indicates that customer retention is an important area for the business.

## 3. Churn by Gender

![Churn by Gender](churn_by_gender.png)

 The analysis compares customer churn between male and female customers.

## Key Insight

The difference in churn between male and female customers is relatively small compared with other factors such as contract type and tenure.

## 4. Churn by Senior Citizen Status

![Churn by Senior Citizen](churn_rate_senior_citizen.png)

## Key Insight

 Senior-citizen customers show a comparatively higher churn percentage than non-senior customers.

## 5. Churn by Tenure

![Churn by Tenure](churn_by_tenure.png)

## Key Insight

 Customers with shorter tenure show a higher tendency to churn.
 Long-term customers are more likely to remain with the company.

## 6. Churn by Contract Type

![Churn by Contract](churn_by_contract.png)

## Key Insight

 Customers with month-to-month contracts show the highest churn.
 Customers with longer-term contracts are significantly more likely to stay.

## 7. Churn by Services

![Churn by Services](churn_by_services.png)

 The project analyzes churn across multiple services:

  ### Phone Service
  ### Multiple Lines
  ### Internet Service
  ### Online Security
  ### Online Backup
  ### Device Protection
  ### Tech Support
  ### Streaming TV
  ### Streaming Movies

## Key Insight

 Customers without additional services such as Online Security, Online Backup, Device Protection, and Tech Support show higher churn in the analysis.

## 8. Churn by Payment Method

![Churn by Payment Method](churn_by_payment_method.png)

## Key Insight

 Customers using Electronic Check show the highest churn compared with other payment methods.

# 🔍 Key Findings


  Factor	Observation
  Overall Churn	Approximately 26.54% customers churned
  Tenure	Short-tenure customers show higher churn
  Contract	Month-to-month customers have the highest churn
  Senior Citizen	Higher churn percentage is observed
  Services	Customers without several additional services show higher churn
  Payment Method	Electronic Check users show higher churn
  Gender	Churn difference between genders is relatively small


# 💡 Business Insights

 Based on the analysis, businesses can consider the following strategies:

## 1. Focus on New Customers

 Customers with shorter tenure are more likely to churn.
 Retention programs can be introduced during the early stages of the customer relationship.

## 2. Encourage Long-Term Contracts

 Month-to-month customers have higher churn.
 Companies can provide incentives for customers to choose one-year or two-year contracts.

## 3. Improve Additional Service Adoption

Customers using additional services may have stronger engagement with the company.

Businesses can promote services such as:

Online Security
Online Backup
Device Protection
Tech Support


## 4. Investigate Payment Experience

Electronic Check customers show higher churn.

The company can investigate whether payment experience, convenience, or customer preferences are contributing to this pattern.

# 📚 Python & Pandas Concepts Practiced

This project helped practice several important Data Analytics concepts:

Python
Variables
Functions
Conditional statements
Loops
Lambda functions
apply()
Pandas
read_csv()
head()
tail()
shape
info()
describe()
isnull()
sum()
value_counts()
groupby()
crosstab()
astype()
drop_duplicates()
fillna()
apply()
Visualization
Count plots
Pie charts
Histograms
Bar charts
Stacked bar charts
Subplots


# 📁 Project Structure

    customer-churn-analytics/
    │
    ├── 📓 Customer_Churn_Analysis.ipynb
    ├── 📊 customer_churn.csv
    ├── 📄 README.md
    │
    └── 📁 assets/
        │
        ├── project_banner.png
        ├── churn_distribution.png
        ├── churn_percentage.png
        ├── churn_by_gender.png
        ├── churn_rate_senior_citizen.png
        ├── churn_by_tenure.png
        ├── churn_by_contract.png
        ├── churn_by_services.png
        └── churn_by_payment_method.png

    
# ▶️ How to Run the Project
1. Clone the repository
git clone https://github.com/yourusername/customer-churn-analytics.git
2. Navigate to the project
cd customer-churn-analytics
3. Install required libraries
pip install pandas numpy matplotlib seaborn jupyter
4. Start Jupyter Notebook
jupyter notebook
5. Open the notebook
Customer_Churn_Analysis.ipynb

Make sure the dataset is placed in the same directory as the notebook.



## 🎓 Project Learning Outcome

Through this project, I developed practical experience in:

Data Cleaning
Data Manipulation
Exploratory Data Analysis
Data Visualization
Customer Behavior Analysis
Business Insight Generation
Python Programming
Pandas

This project strengthened my foundation in Python-based Data Analytics and provided practical experience in converting raw customer data into meaningful insights.
