# HR-Attrition-Analysis-Dashboard
Built an end-to-end HR analytics pipeline
# 🔍 HR Attrition Analysis Dashboard
### End-to-End Data Analytics Project | Python · SQL (MySQL) · Power BI

![Project Banner](dashboard/dashboard_screenshot.png)

---

## 📌 Project Overview

This project performs a complete end-to-end HR Attrition Analysis on the IBM HR Analytics dataset containing **1,470 employee records**. The goal is to identify the key factors driving employee attrition and deliver actionable business recommendations to the HR team.

The project follows a full data pipeline:
**Python (Data Cleaning & EDA)** → **MySQL (Business Queries)** → **Power BI (Interactive Dashboard)**

---

## 🎯 Key Business Insight

> **Overtime employees have 31% attrition compared to 10% for non-overtime employees — 3x higher risk.**
> Sales department has the highest attrition rate at 20.6%.
> Employees who left earned 30% less on average ($4,787 vs $6,833/month).

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| Python (Pandas, Matplotlib, Seaborn) | Data cleaning, EDA, feature engineering, visualisation |
| Google Colab | Python notebook environment |
| MySQL Workbench | Database creation, SQL business queries |
| Power BI Desktop | Interactive dashboard, DAX measures |

---

## 📊 Dataset

- **Source:** [IBM HR Analytics Employee Attrition Dataset](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset) — Kaggle
- **Size:** 1,470 rows × 35 columns (38 after feature engineering)
- **Target Variable:** Attrition (Yes/No)
- **Key Columns:** Age, Department, MonthlyIncome, OverTime, JobRole, WorkLifeBalance, YearsAtCompany

---

## 📁 Project Structure

```
hr-attrition-analysis/
│
├── data/
│   └── hr_clean.csv                    ← Cleaned dataset (exported from Python)
│
├── notebook/
│   └── hr_attrition_eda.ipynb          ← Python EDA notebook (Google Colab)
│
├── sql/
│   └── hr_attrition_queries.sql        ← All 5 MySQL business queries
│
├── dashboard/
│   ├── HR_Attrition_Dashboard.pbix     ← Power BI source file
│   ├── HR_Attrition_Dashboard.pdf      ← Exported dashboard PDF
│   └── dashboard_screenshot.png        ← Dashboard screenshot
│
└── README.md
```

---

## 🐍 Step 1 — Python (Data Cleaning & EDA)

### What I did
- Loaded IBM HR dataset (1,470 rows × 35 columns) using Pandas
- Performed EDA — checked shape, data types, missing values (zero found), and basic statistics
- **Dropped 3 zero-variance columns:** EmployeeCount, Over18, StandardHours
- **Encoded Attrition:** Yes → 1, No → 0 (Attrition_Flag) for mathematical calculations
- **Feature Engineering using pd.cut():**
  - Age → AgeGroup (18-25, 26-35, 36-45, 46-60)
  - MonthlyIncome → SalaryBand (Low, Medium, High, Very High)
  - TotalWorkingYears → ExperienceLevel (Fresher, Junior, Mid, Senior)
- Created 4 EDA visualisations using Matplotlib and Seaborn
- Exported cleaned dataset as `hr_clean.csv` for MySQL and Power BI

### EDA Charts
| Chart | Finding |
|-------|---------|
| Attrition by Department | Sales: 20.6% (highest) |
| Attrition by OverTime | Yes: 31% vs No: 10% — 3x difference |
| Attrition by Age Group | 26-35 group has highest attrition count (116) |
| Attrition by Salary Band | Low salary band: 30% attrition rate |

---

## 🗄️ Step 2 — MySQL (Business Queries)

### What I did
- Created `hr_db` database in MySQL Workbench
- Imported `hr_clean.csv` using Table Data Import Wizard
- Wrote **5 SQL business queries** to extract KPIs

### SQL Queries

**Query 1 — Attrition Rate by Department**
```sql
SELECT
    Department,
    COUNT(*) AS Total_Employees,
    SUM(Attrition_Flag) AS Employees_Left,
    ROUND(AVG(Attrition_Flag) * 100, 2) AS Attrition_Rate_Pct
FROM employees
GROUP BY Department
ORDER BY Attrition_Rate_Pct DESC;
```
> Result: Sales 20.6%, Human Resources 19.0%, R&D 13.8%

**Query 2 — Avg Salary: Left vs Stayed**
```sql
SELECT
    Attrition,
    COUNT(*) AS Total_Count,
    ROUND(AVG(MonthlyIncome), 0) AS Avg_Monthly_Income
FROM employees
GROUP BY Attrition
ORDER BY Attrition DESC;
```
> Result: Stayed avg $6,833 vs Left avg $4,787 — 30% gap

**Query 3 — OverTime Impact on Attrition**
```sql
SELECT
    OverTime,
    COUNT(*) AS Total_Employees,
    SUM(Attrition_Flag) AS Employees_Left,
    ROUND(AVG(Attrition_Flag) * 100, 2) AS Attrition_Pct,
    CASE
        WHEN AVG(Attrition_Flag) * 100 > 20 THEN 'HIGH RISK'
        ELSE 'NORMAL'
    END AS Risk_Level
FROM employees
GROUP BY OverTime
ORDER BY Attrition_Pct DESC;
```
> Result: OverTime Yes = 31% (HIGH RISK) vs No = 10% (NORMAL)

**Query 4 — Top 5 Job Roles by Attrition**
```sql
SELECT
    JobRole,
    COUNT(*) AS Total_Employees,
    SUM(Attrition_Flag) AS Employees_Left,
    ROUND(AVG(Attrition_Flag) * 100, 2) AS Attrition_Pct,
    ROUND(AVG(MonthlyIncome), 0) AS Avg_Salary
FROM employees
GROUP BY JobRole
ORDER BY Attrition_Pct DESC
LIMIT 5;
```
> Result: Sales Representative 39.76% (highest)

**Query 5 — Work-Life Balance vs Attrition**
```sql
SELECT
    WorkLifeBalance,
    CASE WorkLifeBalance
        WHEN 1 THEN 'Bad'
        WHEN 2 THEN 'Good'
        WHEN 3 THEN 'Better'
        WHEN 4 THEN 'Best'
    END AS WLB_Label,
    COUNT(*) AS Total_Employees,
    ROUND(AVG(Attrition_Flag) * 100, 2) AS Attrition_Pct
FROM employees
GROUP BY WorkLifeBalance
ORDER BY WorkLifeBalance ASC;
```
> Result: Rating 1 (Bad) = 31% attrition vs Rating 3 (Better) = 14%

---

## 📈 Step 3 — Power BI Dashboard

### What I built
- Imported `hr_clean.csv` into Power BI Desktop
- Created **5 DAX measures:**

```dax
Total Employees = COUNTROWS('hr_clean')

Attrition Count =
CALCULATE(
    COUNTROWS('hr_clean'),
    'hr_clean'[Attrition] = "Yes"
)

Attrition Rate % =
DIVIDE([Attrition Count], [Total Employees]) * 100

Avg Monthly Income = AVERAGE('hr_clean'[MonthlyIncome])

Avg Years At Company = AVERAGE('hr_clean'[YearsAtCompany])
```

- Built **6 visuals:**

| Visual | Type | Fields |
|--------|------|--------|
| KPI Cards (×5) | Card | Total Employees, Attrition Count, Attrition Rate %, Avg Income, Avg Years |
| Attrition by Department | Clustered Bar Chart | Department vs Attrition Count |
| OverTime vs Attrition | Stacked Bar Chart | OverTime, Total Employees, Attrition |
| Attrition by Gender | Donut Chart | Gender vs Attrition Count |
| Attrition by Age Group | Bar Chart | AgeGroup vs Sum of Attrition_Flag |
| Job Role Breakdown | Matrix Table | JobRole, Attrition Count, Attrition Rate % |

- Added **4 Slicers:** Department · Gender · OverTime · JobRole
- Added **Reset Filter** bookmark button for interactive demos

---

## 💡 Key Business Insights

| # | Insight | Data Evidence |
|---|---------|--------------|
| 1 | **Overtime = 3x attrition risk** | 31% vs 10% — highest impact factor |
| 2 | **Low salary drives attrition** | Left earned 30% less ($4,787 vs $6,833) |
| 3 | **Sales needs urgent attention** | 20.6% dept rate, Sales Rep role 39.76% |
| 4 | **Young professionals leave most** | 26-35 age group: 116 employees left |
| 5 | **Poor work-life balance doubles risk** | Rating 1 (Bad) = 31% vs Rating 3 = 14% |

---

## ✅ Business Recommendations

1. **Reduce overtime in Sales and HR departments** — overtime employees leave 3x more often. Hire additional staff or redistribute workload to reduce burnout.

2. **Review compensation for low salary band roles** — employees earning below average are 2x more likely to leave. Targeted salary review for Sales Representatives and Laboratory Technicians.

3. **Create career growth programmes for 26-35 age group** — structured mentorship, promotion pathways and skill development to retain early-career professionals.

---

## 📊 Dashboard Preview

> Open `dashboard/HR_Attrition_Dashboard.pdf` to view the full dashboard.
> Open `dashboard/HR_Attrition_Dashboard.pbix` in Power BI Desktop to interact with it.

---

