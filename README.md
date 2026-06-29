<div align="center">

# 📊 HR Workforce Analytics Dashboard

### End-to-End Power BI Solution for Workforce, Attrition & Compensation Intelligence

[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/DAX-512BD4?style=for-the-badge&logo=microsoft&logoColor=white)](https://learn.microsoft.com/en-us/dax/)
[![Data Modeling](https://img.shields.io/badge/Data%20Modeling-Star%20Schema-0078D4?style=for-the-badge)](#-data-model)
[![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)](#)

**A 3-page interactive dashboard analyzing 50,000 employee records across headcount, attrition, performance, and compensation.**

[Overview](#-project-overview) •
[Dashboard Pages](#-dashboard-pages) •
[Data Model](#-data-model) •
[Key Metrics](#-key-metrics--dax-measures) •
[Insights](#-key-insights) •
[Tech Stack](#-tech-stack) •
[Setup](#-how-to-use) •
[Author](#-author)

</div>

---

## 📌 Project Overview

**HR Workforce Analytics** is a multi-page Power BI dashboard built to give HR leadership a single, interactive view into the full employee lifecycle — from **recruitment** and **onboarding**, through **performance and engagement**, to **attrition and compensation cost**.

The model integrates **five independent HR datasets** (employee master records, performance reviews, engagement surveys, recruitment pipeline, and training & development logs) into a unified semantic model, with custom DAX measures driving every KPI card, chart, and table across **3 report pages**.

> 💡 The goal: replace static HR spreadsheets with a live, filterable, executive-ready analytics tool — built entirely from raw transactional data using Power Query + DAX.

---

## 🖼️ Dashboard Pages

### 1️⃣ Workforce Overview

The landing page — a real-time snapshot of organizational headcount, structure, and hiring trends.

![Workforce Overview](Screenshots/Page1.png)

**Highlights:**
- 🏢 **6 departments** tracked: Production, IT/IS, Sales, Software Engineering, Admin Offices, Executive Office
- 👥 **41,054 active employees** out of **50,000** total records
- 🎯 Breakdown by **Career Level Band** (Entry / Mid / Senior) via interactive donut chart
- 📈 **New Hires YoY** trend line showing hiring momentum across the dataset's full date range
- 💰 Company-wide **Average Salary** and **Attrition Rate** front and center as headline KPIs
- 🔎 Slicers for **Department**, **Career Level Band**, and **Year** drive every visual on the page

---

### 2️⃣ Attrition Analysis

A deep dive into employee performance, tenure, and turnover patterns by department and year.

![Attrition Analysis](Screenshots/Page2.png)

**Highlights:**
- ⭐ **Average Performance Rating** of 2.97 / 5 across the active workforce
- ⏳ **Average Tenure** of 4.69 years company-wide
- 🏆 **11,359 High Performers** identified (top-rated employees)
- 🎓 **Average Training Cost** per employee at $558.63
- 📊 **Employee Rating** trend bar chart across review years (2018–2023)
- 📋 **Department Performance Summary** table cross-referencing headcount, rating, tenure, and training spend in a single matrix — sortable by any column

| Department | Active Headcount | Avg. Rating | Avg. Tenure | Avg. Training Cost |
|---|---|---|---|---|
| Executive Office | 357 | 2.83 | 5.85 yrs | $558.63 |
| Admin Offices | 1,316 | 3.02 | 5.47 yrs | $558.63 |
| Sales | 4,921 | 2.92 | 5.05 yrs | $558.63 |
| IT/IS | 6,214 | 2.95 | 4.92 yrs | $558.63 |
| Production | 26,737 | 2.98 | 4.55 yrs | $558.63 |
| Software Engineering | 1,509 | 2.89 | 4.42 yrs | $558.63 |
| **Total** | **41,054** | **2.97** | **4.69 yrs** | **$558.63** |

---

### 3️⃣ Compensation & Cost Analysis

The financial lens on the workforce — salary structure, training investment, and departmental cost ranking.

![Compensation & Cost Analysis](Screenshots/Page3.png)

**Highlights:**
- 💵 **Total Salary Cost** across the organization: **$3,492.68M**
- 📚 **Total Training Cost** invested: **$27.93M**
- 🍩 **Employee Salary Band** distribution (Bands A–D) visualized as a donut chart
- 📊 **Avg. Salary by Department** — Software Engineering leads at ~$71.7K, followed by Sales and Production
- 🏅 **Department Salary Ranking** table with DAX-powered rank logic (`Salary_Rank_Dept`)
- 📈 **Total Training Cost by Department**, enabling cost-per-headcount comparisons

| Department | Avg. Salary | Salary Rank | Total Training Cost |
|---|---|---|---|
| Software Engineering | $71,684.99 | 🥇 1 | $2,79,31,625.56 |
| Sales | $70,255.02 | 🥈 2 | $2,79,31,625.56 |
| Production | $69,882.77 | 🥉 3 | $2,79,31,625.56 |
| IT/IS | $69,515.46 | 4 | $2,79,31,625.56 |
| Admin Offices | $67,384.67 | 5 | $2,79,31,625.56 |
| Executive Office | $67,354.78 | 6 | $2,79,31,625.56 |
| **Total** | **$69,853.64** | — | **$2,79,31,625.56** |

Every page includes **in-canvas navigation buttons**, letting users jump between *Workforce Overview*, *Attrition Analysis*, and *Compensation & Training* without touching the page tabs — designed for a clean, app-like click-through experience.

---

## 🗂️ Data Model

The semantic model follows a **star-schema-style design**, anchored on the employee master table and a dedicated date dimension, with a hidden `_Measures` table holding every DAX calculation used across all three pages.

```
                         ┌────────────────────┐
                         │      DimDate        │
                         │  (Date dimension)   │
                         └─────────┬───────────┘
                                   │
              ┌────────────────────┼────────────────────┐
              │                    │                    │
   ┌──────────▼─────────┐  ┌───────▼────────┐  ┌────────▼────────┐
   │   EmployeeMaster    │  │  Performance   │  │  Recruitment    │
   │  (50,000 employees) │  │ (50,000 rows)  │  │  (50,000 rows)  │
   └──────────┬───────────┘  └────────────────┘  └─────────────────┘
              │
     ┌────────┴─────────┐
     │                   │
┌────▼──────┐    ┌───────▼────────┐
│ Training  │    │ EngagementSurvey│
│(50,000 rows)│   │  (50,000 rows)  │
└───────────┘    └─────────────────┘

              ┌───────────────────┐
              │     _Measures      │  ← Hidden DAX measure table
              │  (calculation hub) │
              └───────────────────┘
```

### Source Tables

| Table | Rows | Description |
|---|---|---|
| `EmployeeMaster` | 50,000 | Core HR record — salary, dates, department, title, performance score, demographics |
| `EngagementSurvey` | 50,000 | Engagement, satisfaction & work-life balance scores per survey response |
| `Performance` | 50,000 | Quarterly performance rating history (2022–2026) |
| `Recruitment` | 50,000 | Applicant pipeline — status, experience, desired salary, job title |
| `Training` | 50,000 | Training program logs — type, outcome, cost, duration |
| `DimDate` | — | Standalone date dimension for time intelligence (Year/Quarter slicers) |
| `_Measures` | — | Hidden table hosting all calculated DAX measures |

### Derived / Calculated Columns

| Column | Logic |
|---|---|
| `Career_Level_Band` | Job title parsed into **Entry / Mid / Senior** level bands |
| `Salary_Band` | Salary bucketed into quartile-based bands **A–D** |
| `DepartmentType` | Cleaned & trimmed department category (6 standardized values) |

---

## 🧮 Key Metrics & DAX Measures

All calculations live inside the `_Measures` table for a clean, centralized measure hub. Below are the core measures powering the report:

| Measure | Purpose | Sample Value |
|---|---|---|
| `Total_Headcount` | Count of all employee records | 50,000 |
| `Active_Headcount` | Count of employees with `EmployeeStatus = "Active"` | 41,054 |
| `Attrition_Rate_%` | Share of workforce that has exited the organization | 17.89% |
| `Avg_Salary` | Average salary across filtered employees | $69,853.64 |
| `Avg_Tenure` | Average years between joining date and current/term date | 4.69 yrs |
| `Avg_Performance_Rating` | Average of `Current Employee Rating` | 2.97 |
| `High_Performers_Count` | Count of employees rated above a performance threshold | 11,359 |
| `Avg_Training_Cost` | Average training spend per employee | $558.63 |
| `Total_Training_Cost` | Sum of all training costs incurred | $27.93M |
| `Total_Salary_Cost` | Sum of all active salaries | $3,492.68M |
| `Salary_Rank_Dept` | `RANKX` of departments by `Avg_Salary` | 1–6 |
| `Distinct_Departments` | Distinct count of `DepartmentType` | 6 |
| `New_Hires_YoY_%` | Year-over-year % change in new hire count | Trend line |

**Example DAX pattern** used for the attrition calculation:

```dax
Attrition_Rate_% = 
DIVIDE(
    CALCULATE(
        COUNTROWS(EmployeeMaster),
        EmployeeMaster[EmployeeStatus] IN { "Voluntarily Terminated", "Terminated for Cause" }
    ),
    [Total_Headcount],
    0
)
```

```dax
Salary_Rank_Dept = 
RANKX(
    ALL(EmployeeMaster[DepartmentType]),
    [Avg_Salary],
    ,
    DESC
)
```

---

## 🔍 Key Insights

- 📉 **Production dominates headcount** (26.7K active employees, ~65% of the workforce) but ranks **3rd in average pay** — a classic high-volume, mid-pay-scale operational department.
- 💻 **Software Engineering pays the most** ($71.7K avg) despite being one of the smallest departments by headcount (1.5K) — reflecting specialized-skill compensation.
- 🧓 **Executive Office has the longest average tenure** (5.85 yrs) but the **lowest performance rating** (2.83) among all departments — worth a closer look at performance review calibration at senior levels.
- ⚖️ **67% of the workforce sits at Senior Level** career bands vs. ~33% at Mid Level, suggesting a top-heavy seniority distribution.
- 💸 **Training investment is flat across departments** at the company average (~$558/employee), meaning training spend isn't yet being prioritized toward high-attrition or low-performance teams.
- 📈 **New hire volume peaked early** in the observed period and has been **declining** in recent years — a trend worth monitoring against attrition.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| **Power BI Desktop** | Data modeling, DAX measures, report design |
| **Power Query (M)** | Data cleaning, transformation, and merging of 5 source files |
| **DAX** | All KPIs, ranking logic, time intelligence, and derived columns |
| **CSV** | Raw source data (employee, performance, engagement, recruitment, training) |

---

## 📁 Repository Structure

```
HR-Workforce-Analytics/
│
├── pr4.pbix                                   # Power BI report file (3-page dashboard)
├── README.md                                  # Project documentation (this file)
│
├── Dataset/
│   ├── employee_data.csv                      # Core employee master records (50,000 rows)
│   ├── employee_engagement_survey_data.csv     # Engagement & satisfaction scores (50,000 rows)
│   ├── performance_data.csv                    # Quarterly performance ratings (50,000 rows)
│   ├── recruitment_data.csv                    # Applicant/recruitment pipeline (50,000 rows)
│   └── training_and_development_data.csv       # Training logs & costs (50,000 rows)
│
└── Screenshots/
    ├── Page1.png                               # Workforce Overview
    ├── Page2.png                               # Attrition Analysis
    └── Page3.png                               # Compensation & Cost Analysis
```

---

## 🚀 How to Use

1. **Clone or download** this repository.
2. Open **`pr4.pbix`** in [Power BI Desktop](https://powerbi.microsoft.com/en-us/desktop/) (free).
3. If prompted, **update the data source paths** to point to the CSV files inside the `Dataset/` folder on your machine.
4. Use the slicers (**Department**, **Career Level Band**, **Year**) on each page to filter the entire report.
5. Click the in-report navigation buttons to move between **Workforce Overview → Attrition Analysis → Compensation & Cost Analysis**.

> 🔧 No installation beyond Power BI Desktop is required — the report is fully self-contained once the data paths are refreshed.

---

## 📈 Possible Future Enhancements

- [ ] Add a **Recruitment Funnel** page tracking applicant status (Applied → Interviewing → Offered → Hired)
- [ ] Bring in **Engagement Survey** trends as a dedicated page (Engagement / Satisfaction / Work-Life Balance over time)
- [ ] Add **predictive attrition risk scoring** using Power BI's built-in AI visuals or a Python/R integration
- [ ] Build a **manager-level drill-through** page for 1:1 performance reviews

---

## 👤 Author

**Devan Patel**


[![GitHub](https://img.shields.io/badge/GitHub-Devan7705-181717?style=for-the-badge&logo=github)](https://github.com/Devan7705)

---

<div align="center">

⭐ If you found this project useful, consider giving the repository a star!

</div>