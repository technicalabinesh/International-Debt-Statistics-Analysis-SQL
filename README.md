# 🌍 International Debt Statistics Analysis (SQL)

![SQL](https://img.shields.io/badge/Language-SQL-blue?logo=postgresql&logoColor=white)
![Data Analysis](https://img.shields.io/badge/Focus-Economic%20%26%20Debt%20Analytics-informational)
![License](https://img.shields.io/badge/License-Apache%202.0-green)

## 📌 Project Overview
This repository contains an **SQL-based exploratory and statistical analysis** of global sovereign debt using the World Bank's **International Debt Statistics** dataset (`International_debt dataset.csv`). The objective is to evaluate debt burdens across developing nations, identify the largest debtor economies, and break down debt obligations by financial indicator categories.

---

## 🎯 Key Objectives
* **Global Debt Quantification:** Calculate the total international debt held across all reporting countries and identify the number of distinct economies represented.
* **Top Debtor Identification:** Rank countries by total external debt and isolate the single highest-indebted nation.
* **Debt Indicator Breakdown:** Analyze specific debt instruments and indicators (e.g., principal repayments, interest payments, bilateral vs. multilateral debt) to determine which categories drive the highest financial obligations.
* **Comparative Country Metrics:** Compute average debt levels per indicator and examine minimum/maximum principal repayment burdens.

---

## 📂 Repository Structure
```text
International-Debt-Statistics-Analysis-SQL/
│
├── International_debt dataset.csv      # Dataset containing country-level debt statistics and indicators
├── global_country_debt_analysis.sql    # SQL queries for aggregation, ranking, and indicator analysis
├── README.md                           # Project documentation
└── LICENSE                             # Apache-2.0 License
```

---

## 📊 Dataset Overview
The `International_debt dataset.csv` dataset tracks external debt metrics across countries, structured around the following core attributes:
* **`country_name`**: Name of the borrowing country.
* **`country_code`**: Standardized 3-letter ISO country code.
* **`indicator_name`**: Descriptive name of the debt metric (e.g., *Principal repayments on external debt, long-term (AMT, current US$)*).
* **`indicator_code`**: Standardized World Bank indicator code.
* **`debt`**: Total monetary value of the debt obligation (in current US$).

---

## 🛠️ Tech Stack & Concepts Used
* **Query Language:** SQL (PostgreSQL / MySQL compatible)
* **Core SQL Techniques:**
  * Aggregate Functions (`SUM`, `AVG`, `MIN`, `MAX`, `COUNT(DISTINCT ...)`)
  * Grouping & Filtering (`GROUP BY`, `HAVING`, `WHERE`)
  * Sorting & Ranking (`ORDER BY`, `LIMIT`, Window Functions)
  * Subqueries & Common Table Expressions (CTEs)

---

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone [https://github.com/technicalabinesh/International-Debt-Statistics-Analysis-SQL.git](https://github.com/technicalabinesh/International-Debt-Statistics-Analysis-SQL.git)
cd International-Debt-Statistics-Analysis-SQL
```

### 2. Set Up the Database
1. Create a database in your preferred SQL environment (e.g., PostgreSQL, MySQL, or SQLite).
2. Create a table matching the schema (`country_name`, `country_code`, `indicator_name`, `indicator_code`, `debt`) and import `International_debt dataset.csv`.

### 3. Execute the Analysis
Open `global_country_debt_analysis.sql` in your SQL client (such as pgAdmin, MySQL Workbench, or DBeaver) and run the queries sequentially to reproduce the findings.

---

## 🔍 Key Analytical Questions Answered
* How many distinct countries are tracked in the international debt dataset?
* What is the combined total external debt across all nations?
* Which country holds the highest overall external debt, and how does it compare to the rest of the top 10?
* What are the distinct debt indicators tracked, and which indicator accounts for the highest global expenditure?
* What is the average debt burden across different debt categories?

---

## 📈 Future Improvements
* Connect the SQL database to **Power BI** or **Tableau** to build an interactive global sovereign debt dashboard.
* Incorporate GDP data to evaluate **Debt-to-GDP ratios** for a more normalized comparison of economic risk.
* Add time-series tracking across multiple years to analyze post-pandemic sovereign debt trends.

---

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to fork this repository and submit a pull request.

## 📄 License
This project is licensed under the **Apache License 2.0** — see the [LICENSE](LICENSE) file for details.

## 👤 Author
**Abinesh M**  
* GitHub: [@technicalabinesh](https://github.com/technicalabinesh)
