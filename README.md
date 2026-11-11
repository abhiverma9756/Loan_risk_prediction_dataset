# 💳 Credit Risk & Loan Approval Analysis

> An end-to-end data analysis and machine learning workflow for exploring loan application patterns, understanding applicant characteristics, and identifying factors associated with loan approval decisions.

---

## 📌 Project Overview

This project focuses on analyzing loan application data to understand the patterns and characteristics associated with loan approval decisions.

Using a dataset containing **5,000 loan application records**, the project performs comprehensive data exploration, data quality assessment, preprocessing, statistical analysis, and visualization.

The analysis examines financial, demographic, and professional attributes such as:

- 💰 Income
- 💵 Loan Amount
- 📊 Credit Score
- 🎂 Age
- 💼 Years of Experience
- 🎓 Education
- 🏙️ City
- 👤 Gender
- 💼 Employment Type
- ✅ Loan Approval Status

The primary objective is to transform raw loan application data into meaningful insights that can support better understanding of credit-related decision patterns.

---

## 🎯 Project Objectives

The main objectives of this project are:

- Perform comprehensive data quality assessment.
- Understand the structure and characteristics of loan application data.
- Identify and handle missing values.
- Detect and analyze duplicate records.
- Perform Exploratory Data Analysis (EDA).
- Analyze relationships between applicant attributes and loan approval.
- Study numerical and categorical feature distributions.
- Visualize important patterns and trends.
- Prepare the dataset for machine learning workflows.
- Develop practical experience with real-world financial data analysis.

---

## 🗂️ Dataset Overview

The dataset contains **5,000 loan application records** and includes financial, demographic, and professional information about applicants.

### Key Features

| Feature | Description |
|--------|-------------|
| `Income` | Applicant's income |
| `LoanAmount` | Amount of loan requested |
| `CreditScore` | Applicant's credit score |
| `Age` | Applicant's age |
| `YearsExperience` | Applicant's years of professional experience |
| `Education` | Applicant's education level |
| `City` | Applicant's city |
| `Gender` | Applicant's gender |
| `EmploymentType` | Applicant's employment category |
| `LoanApproved` | Loan approval status / target variable |

---

## 🔍 Exploratory Data Analysis

The project performs detailed EDA to understand the dataset from multiple perspectives.

### Analysis Areas

#### 📊 Univariate Analysis
- Distribution of numerical variables.
- Frequency of categorical variables.
- Income distribution.
- Loan amount distribution.
- Credit score distribution.
- Applicant age distribution.

#### 🔄 Bivariate Analysis
- Income vs. Loan Amount.
- Credit Score vs. Loan Approval.
- Employment Type vs. Loan Approval.
- Education vs. Loan Approval.
- Age vs. Loan Approval.
- Other relevant feature relationships.

#### 📈 Multivariate Analysis
- Relationships among multiple financial and demographic attributes.
- Correlation analysis between numerical variables.
- Identification of potential patterns related to loan approval.

---

## 🧹 Data Cleaning & Preprocessing

A structured data preprocessing workflow was followed to improve the quality and reliability of the dataset.

### Data Quality Checks

The following checks were performed:

- Dataset shape and dimensions.
- Data type verification.
- Missing-value analysis.
- Duplicate record detection.
- Unique-value analysis.
- Categorical feature inspection.
- Target variable distribution analysis.

### Missing Value Treatment

Missing values were handled using appropriate imputation strategies:

- **Numerical Features:** Median imputation.
- **Categorical Features:** Mode imputation.

This approach helps preserve the dataset while reducing the impact of missing observations.

---

## 📊 Loan Approval Analysis

The target variable `LoanApproved` was analyzed to understand the overall distribution of approved and non-approved applications.

The analysis identified an imbalanced target distribution, making it important to consider class distribution when developing future predictive machine learning models.

### Key Analysis Questions

The project explores questions such as:

- Does income influence loan approval?
- How does credit score relate to approval decisions?
- Is loan amount associated with approval outcomes?
- Does employment type affect approval patterns?
- Does education level show differences in approval rates?
- Are there meaningful relationships between applicant demographics and loan approval?

---

## 📉 Data Visualization

Visualizations were created to make patterns and relationships easier to understand.

### Visualization Tools

- **Matplotlib**
- **Seaborn**
- **Plotely**

### Visual Analysis Includes

- Histograms
- Count plots
- Box plots
- Scatter plots
- Correlation heatmaps
- Distribution plots
- Categorical comparisons

These visualizations help convert complex numerical information into clear, interpretable insights.

---

## 🤖 Machine Learning Workflow

The project incorporates **Scikit-learn** into the analytical workflow and prepares the dataset for machine learning experimentation.

The workflow includes:

```text
Raw Dataset
     │
     ▼
Data Loading
     │
     ▼
Data Quality Assessment
     │
     ▼
Missing Value Analysis
     │
     ▼
Data Cleaning
     │
     ▼
Exploratory Data Analysis
     │
     ▼
Feature Analysis
     │
     ▼
Data Preprocessing
     │
     ▼
Train-Test Split
     │
     ▼
Machine Learning Workflow

## 👨‍💻 Author

**Abhishek Kumar**

B.Tech (Computer Science & Engineering)

Aspiring Data Analyst | Machine Learning Enthusiast

LinkedIn: www.linkedin.com/in/abhishek-kumar-780872299

---

⭐ If you found this project useful, don't forget to **Star** this repository!
