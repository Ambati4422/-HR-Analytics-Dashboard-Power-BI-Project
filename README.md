<div align="center">

<img src="https://raw.githubusercontent.com/Ambati4422/Ambati4422/main/assets/project-hr.svg" alt="Project banner with sample dashboard" width="100%" />

</div>

# 💼 HR Analytics Dashboard — Power BI Project

**Interactive Power BI dashboard on employee attrition, satisfaction, and salary trends — built to help HR reduce turnover with data.**

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-302b63?style=for-the-badge)

---

## 📌 Objective

Build an interactive Power BI dashboard that enables HR teams to:

- Analyse employee attrition trends
- Understand job satisfaction by role and department
- Visualise salary distributions and workforce demographics
- Take data-driven decisions to reduce turnover

## 🎥 Live Demo

▶️ [Watch the dashboard demo video](hr_analytics_live_demo.mp4)

## 📊 Dataset

- **File:** [HR_Analytics.csv](HR_Analytics.csv)
- **Rows:** ~1,400 employee records
- **Columns include:** Age, Gender, Marital Status, Years at Company, Job Role, Job / Environment / Relationship Satisfaction, Monthly Income, Education, Business Travel, Attrition

## 🛠️ Tools & Skills

Power BI Desktop · DAX (KPIs & measures) · Data Modeling · Data Cleaning & Transformation · Visualisation Design · Interactive Slicers

## ✅ Work Completed

### 1. Data Preparation
- Imported HR data and renamed columns for readability (e.g. `Monthly_Income` → `Monthly Income`)
- Corrected data types, removed duplicates
- Handled nulls with context-aware techniques (e.g. mean imputation for `YearsWithCurrentManager`)

### 2. KPI Creation (DAX)
- **Total Employees** = COUNT(EmployeeNumber)
- **Attrition Rate** = (Employees Left / Total Employees) × 100
- **Average Monthly Income** = AVERAGE(Monthly Income)

### 3. Dashboard Visualisations

| Visualisation | Description |
|---|---|
| Donut Chart | Attrition rate by education field |
| Clustered Column Chart | Attrition by age group |
| Bar Chart | Attrition by salary slab |
| Matrix | Job role vs job satisfaction |
| Line Chart | Years at company vs attrition count |
| Column Chart | Department vs employees left |
| Slicers | Gender & department filters |

## 🔍 Key Insights

- **Most attrition is in early career stages (age 26–35)** — retention effort should focus here first
- HR and Technical education fields show higher attrition rates
- **Monthly income and job satisfaction are major drivers of retention**

## 📁 Repository Structure

| File | Description |
|---|---|
| `HR Analytics Dashboard.pbix` | Power BI dashboard |
| `HR_Analytics.csv` | Source dataset |
| `hr_analytics_live_demo.mp4` | Dashboard demo video |

---

**Author:** Jagan Ambati — Junior Data Analyst
🌐 [Portfolio](https://bucolic-bavarois-e06cf7.netlify.app) · 💼 [LinkedIn](https://www.linkedin.com/in/ambati-jagan2002/)

---

<div align="center">

**Built by [Jagan Ambati](https://github.com/Ambati4422)** · Junior Data Analyst @ iLogitek Business Solutions

[![Portfolio](https://img.shields.io/badge/PORTFOLIO-F5C518?style=for-the-badge&logo=netlify&logoColor=071426)](https://bucolic-bavarois-e06cf7.netlify.app)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-123B6D?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ambati-jagan2002/)
[![WhatsApp](https://img.shields.io/badge/WHATSAPP-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/919032763795)

</div>
