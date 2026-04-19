# 📊 IPL Data Analysis & Data Science Pipeline

## 📌 Project Overview

This project focuses on applying **Data Science concepts** on an IPL dataset by building a complete pipeline — from data acquisition to exploratory analysis and profiling.

The objective is to simulate a **real-world data science workflow** using multiple data sources and analytical techniques.

---

## 🎯 Objectives

* Analyze IPL dataset to extract meaningful insights
* Perform data cleaning and preprocessing
* Conduct **Exploratory Data Analysis (EDA)**
* Integrate data from multiple sources (CSV, JSON, SQL, API)
* Generate automated profiling reports

---

## 🧠 Part A: Fundamentals

Covers core theoretical concepts:

* What is Data Analysis
* Steps in a Data Science Project
* Machine Learning Problem Formulation
* Understanding Tensors (NumPy-based examples)

---

## 📥 Part B: Data Acquisition

Data is collected from multiple sources:

* 📄 **CSV File** → IPL dataset
* 🗂 **JSON File** → Dummy player data
* 🗄 **SQL Database** → `orders` table from database
* 🌐 **API** → Public API (Random User API used for demo)

This demonstrates real-world **multi-source data integration**.

---

## 🧹 Part C: Data Understanding & Cleaning

Performed essential preprocessing steps:

* Initial exploration (`head()`, `info()`, `describe()`)
* Handling missing values
* Removing duplicates
* Fixing inconsistent data types

---

## 📊 Part D: Exploratory Data Analysis (EDA)

### 🔹 Univariate Analysis

* Distribution plots of numerical features

### 🔹 Bivariate Analysis

* Relationships between variables (e.g., team vs runs)

### 🔹 Multivariate Analysis

* Correlation heatmap
* Pair plots for feature interaction

---

## 📑 Part E: Data Profiling

Generated an automated report using:

* **ydata-profiling**
* Insights include:

  * Missing values
  * Descriptive statistics
  * Feature correlations
  * Data quality warnings

---

## 🛠️ Tech Stack

* **Python** 🐍
* **Pandas & NumPy**
* **Matplotlib & Seaborn**
* **SQLite3**
* **Requests (API handling)**
* **ydata-profiling**

---

## 📁 Project Structure

```
📦 IPL-Data-Analysis
 ┣ 📜 ipl_dataset.csv
 ┣ 📜 ecommerce.db
 ┣ 📜 dummy_ipl.json
 ┣ 📜 ipl_analysis_notebook.ipynb
 ┣ 📜 ipl_report.html
 ┗ 📜 README.md
```

---

## ▶️ How to Run

1. Clone the repository
2. Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn ydata-profiling requests
```

3. Run the Jupyter Notebook:

```bash
jupyter notebook
```

---

## 📌 Expected Outcomes

By completing this project, you will:

* Gain hands-on experience with **data loading & integration**
* Understand **data preprocessing techniques**
* Perform **EDA (Univariate, Bivariate, Multivariate)**
* Generate **automated data reports**
* Build a strong foundation for **machine learning projects**

---

## 🚀 Future Enhancements

* Add machine learning model (match prediction)
* Build interactive dashboard (Streamlit / Power BI)
* Use real-time IPL APIs

---

## 👨‍💻 Author

**Amit**

---

## ⭐ Acknowledgment

This project is built for learning and academic purposes to strengthen practical data science skills.
