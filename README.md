# 📊 Financial Loan Analysis Dashboard – Power BI

## 📌 Project Overview

This project is an interactive **Financial Loan Analysis Dashboard** developed using **Microsoft Power BI**. The dashboard analyzes loan data to understand loan performance, customer behavior, loan grades, payment patterns, verification status, and home ownership.

The project transforms raw financial data into meaningful business insights using **Power Query, DAX, data modeling, and interactive Power BI visualizations**.

---

## 🎯 Project Objectives

The main objectives of this project are:

* Analyze overall loan performance.
* Track total loan amount and total payments.
* Understand year-wise loan trends.
* Analyze loan distribution by grade and loan status.
* Identify states with higher loan amounts.
* Compare verified and non-verified loan payments.
* Analyze revolving balance across different loan grades.
* Understand customer behavior based on home ownership.
* Analyze the relationship between home ownership and payment amounts.

---

## 🛠️ Tools & Technologies

* **Microsoft Power BI**
* **Power Query**
* **DAX**
* **Data Modeling**
* **Data Visualization**
* **Microsoft Excel / CSV**

---

# 📑 Dashboard Pages

## 1️⃣ Loan Overview

This page provides a high-level overview of the loan portfolio.

### KPIs

* **Total Loan Amount**
* **Total Payment Amount**
* **Total Customers**
* **Average Loan Amount**

### Visualizations

* Year-wise Loan Amount
* Loan Status Distribution
* Grade-wise Loan Amount
* State-wise Loan Amount

### Purpose

This page helps users quickly understand the overall financial performance and distribution of loans.

---

## 2️⃣ Loan Grade Analysis

This page focuses on the relationship between loan grades and revolving balances.

### Analysis

* Grade vs Revolving Balance
* Grade-wise financial comparison
* Detailed loan-grade information using tables
* Interactive filtering using slicers

### Purpose

The analysis helps identify how revolving balances vary across different loan grades.

---

## 3️⃣ Payment & Verification Analysis

This page analyzes payments based on loan verification status and loan status.

### Visualizations

* Verified vs Non-Verified Payment
* Verification Status vs Loan Amount
* Payment by Loan Status

### Purpose

This page helps evaluate payment behavior and compare financial performance between verified and non-verified customers.

---

## 4️⃣ Customer Analysis

This page focuses on customer characteristics and their relationship with loan and payment information.

### Visualizations

* Home Ownership Distribution
* Home Ownership vs Loan Amount
* Home Ownership vs Last Payment Amount
* Customer-level analysis

### Purpose

The page helps understand how customer home ownership relates to borrowing and repayment behavior.

---

# 📈 Key Business Insights

The dashboard can be used to identify:

* Overall loan portfolio size and payment performance.
* Changes in loan amounts across different years.
* Loan distribution across grades.
* States contributing significantly to the loan portfolio.
* Differences between verified and non-verified customers.
* Loan-grade patterns in revolving balances.
* Customer distribution based on home ownership.
* Relationship between home ownership and payment amounts.

---

# 🧮 DAX & Data Analysis

DAX measures were created to calculate important financial KPIs and support interactive analysis.

Examples of calculations include:

```DAX
Total Loan Amount = SUM('Financials'[loan_amnt])
```

```DAX
Total Payment Amount = SUM('Financials'[total_pymnt])
```

```DAX
Total Customers = DISTINCTCOUNT('Financials'[member_id])
```

```DAX
Average Loan Amount = AVERAGE('Financials'[loan_amnt])
```

> Column names may vary depending on the final dataset/model.

---

# 📊 Dashboard Features

✅ Interactive Power BI dashboard
✅ KPI cards
✅ Slicers and filters
✅ Year-wise analysis
✅ State-wise analysis
✅ Grade-wise analysis
✅ Payment analysis
✅ Customer segmentation
✅ Verification analysis
✅ Drill-down/interactive filtering
✅ Business-focused visualizations

---

# 🏗️ Project Workflow

```text
Raw Financial Data
        ↓
Data Cleaning
        ↓
Power Query Transformation
        ↓
Data Modeling
        ↓
DAX Measures
        ↓
Data Visualization
        ↓
Interactive Dashboard
        ↓
Business Insights
```

---

# 📂 Project Files

```text
Financial-Loan-Analysis/
│
├── Financials data.pbix
├── README.md
└── Dataset/
    └── Financial Dataset
```

---

# 🚀 How to Use

1. Download or clone this repository.
2. Open **Financials data.pbix** using Microsoft Power BI Desktop.
3. Refresh the dataset if required.
4. Navigate through the dashboard pages.
5. Use slicers and visual interactions to explore the data.
6. Analyze the generated business insights.

---

# 💡 Skills Demonstrated

This project demonstrates practical knowledge of:

* Data Cleaning
* Data Transformation
* Power Query
* DAX
* Data Modeling
* KPI Development
* Financial Data Analysis
* Customer Analysis
* Interactive Dashboard Design
* Business Intelligence
* Data Visualization

---

# 👨‍💻 Author

**Mani**

Data Analytics | Power BI | SQL | Data Visualization

---

## ⭐ Project

If you find this project useful, consider giving the repository a **star ⭐** on GitHub.
