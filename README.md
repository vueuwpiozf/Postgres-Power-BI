
# 📊 HR Analytics Dashboard with PostgreSQL & Power BI

An end-to-end HR Analytics project demonstrating data modeling, ETL, SQL querying, and interactive dashboard development using PostgreSQL and Power BI.

---

## 📌 Project Overview

The objective of this project is to transform raw HR employee data into a clean star schema in PostgreSQL and build an interactive Power BI dashboard that provides actionable insights into workforce demographics, salary distribution, and employee attrition.

This project follows a complete analytics workflow:

Raw Data → ETL → Star Schema → PostgreSQL → Power BI Dashboard

---

## 🛠️ Technologies Used

- PostgreSQL
- SQL
- Power BI
- ETL
- Data Modeling
- Star Schema

---

## 📂 Database Design

The database follows a Star Schema architecture.

### Fact Table

**fact_employees_v2**

Contains employee metrics including:

- Employee Number
- Age
- Monthly Income
- Attrition
- Department ID
- Job Role ID

### Dimension Tables

#### dim_department

- Department ID
- Department Name

#### dim_jobrole

- Job Role ID
- Job Role

---

## ⭐ Star Schema

```
                 dim_department
                      |
                      |
                      |
fact_employees_v2 -------- dim_jobrole
```

---

## 📈 Dashboard Features

The Power BI dashboard includes:

- Total Employees
- Average Salary
- Attrition Count
- Attrition Rate
- Retention Rate
- Average Salary by Department
- Employee Count by Department
- Employee Count by Job Role
- Attrition by Department
- Department Slicer for interactive filtering

---

## 📷 Dashboard Preview

> Add your dashboard screenshots here.

Example:

```
images/dashboard.png
```

---

## 🔍 Key Insights

- Research & Development has the largest workforce.
- Sales has the highest average salary among departments.
- Attrition can be analyzed interactively by department.
- HR metrics update dynamically using slicers.

---

## 🧹 ETL Process

The project includes:

- Cleaning the HR dataset
- Creating dimension tables
- Generating surrogate keys
- Building the fact table
- Loading data into PostgreSQL
- Connecting PostgreSQL to Power BI

---

## 🐞 Challenges & Lessons Learned

One of the most valuable parts of this project was debugging an incorrect star schema.

Initially:

- The Department dimension contained **1,470 rows** instead of **3**.
- The fact table expanded from **1,470** rows to over **1.1 million** rows due to an incorrect join.
- Dashboard metrics became inaccurate.

### Root Cause

A surrogate key (`SERIAL`) was assigned before removing duplicate department values.

### Solution

The dimension table was rebuilt using:

```sql
SELECT DISTINCT department
FROM hr_employees_etl;
```

before assigning surrogate keys.

This restored:

- 3 unique departments
- 1,470 fact records
- Correct salary calculations
- Proper one-to-many relationships

This experience reinforced the importance of correct dimensional modeling and ETL design.

---

## 📊 Sample SQL Query

Average Salary by Department

```sql
SELECT
    d.department,
    ROUND(AVG(f.monthlyincome), 2) AS avg_salary
FROM fact_employees_v2 f
JOIN dim_department d
    ON f.department_id = d.department_id
GROUP BY d.department;



## 📁 Repository Structure


HR-Analytics-Dashboard/
│
├── SQL/
│   ├── create_dimensions.sql
│   ├── create_fact_table.sql
│   ├── analysis_queries.sql
│
├── Dashboard/
│   └── HR_Analytics.pbix
│
├── Images/
│   ├── dashboard.png
│   ├── star_schema.png
│
├── README.md


## 🚀 Skills Demonstrated

- SQL Querying
- PostgreSQL
- ETL
- Data Cleaning
- Data Modeling
- Star Schema Design
- Power BI
- DAX
- Dashboard Design
- Business Intelligence
- Data Visualization
- Problem Solving
- Debugging



## 📬 Contact

**Bassirou Sagna**

- LinkedIn: *(Add your LinkedIn profile URL)*
- GitHub: *(Add your GitHub profile URL)*



## ⭐ If you found this project interesting

Feel free to ⭐ the repository or connect with me on LinkedIn.


## 📁 I also recommend this GitHub structure

```
HR-Analytics-Dashboard/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── data/
│   └── hr_dataset.csv   (optional, if sharing is allowed)
│
├── sql/
│   ├── 01_create_dimensions.sql
│   ├── 02_create_fact_table.sql
│   ├── 03_analysis_queries.sql
│
├── powerbi/
│   └── HR_Analytics.pbix
│
└── images/
    ├── dashboard_overview.png
    ├── star_schema.png
    ├── postgresql_tables.png
    └── powerbi_model.png

