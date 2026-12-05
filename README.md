# 👥 Human Resources Dataset Analysis

### Power BI • Power Query • DAX

---

# 📌 Project Name

**Employee Performance & Satisfaction Analysis: Human Resources Dataset Analysis**

---

# 💡 Project Idea

This project analyzes Human Resources (HR) data using **Power BI** to understand employee attrition, performance, satisfaction, and training. It is the final project of the **Digital Egypt Pioneers Initiative (DEPI)** data analysis track.

The project focuses on:

- Employee attrition and the groups most likely to leave
- Performance ratings, comparing employees' self ratings with their managers' ratings
- Job, environment, and relationship satisfaction
- Training offered versus training used
- Workforce demographics and hiring trends

---

# 🎯 Project Objective

- Clean and prepare the HR dataset for analysis
- Define analysis questions that matter to HR decision makers
- Answer these questions through an interactive four-page Power BI dashboard
- Provide insights and recommendations to support data-driven decisions

### Analysis Questions

1. What is the overall attrition rate, and how does it vary by department?
2. Does attrition differ by gender?
3. Is there a relationship between education level and attrition?
4. Which job roles have the highest attrition?
5. How does employee age relate to attrition?
6. How do job and environment satisfaction differ across departments?
7. Is there a gap between self ratings and manager ratings, and how has it changed over time?
8. Is the training offered to employees being used?
9. How has hiring changed from 2012 to 2022?

---

# 👨‍🏫 Instructor

## **Mohamed Assem**

---

# 📂 Project Resources

| Resource | Link |
| -------- | ---- |
| Dataset Source | [Google Drive - Data Folder](https://drive.google.com/drive/folders/1iKGkAH_9yPngDTW43Y2QekH7GvbMGHwh?usp=sharing) |
| Final Project File (Power BI + Report + Presentation) | [Google Drive - Project Folder](https://drive.google.com/drive/folders/1HGlISq8RyCLSPHgI2hfITCYgrmNan-Qv?usp=sharing) |

---

# 🛠️ Tools & Technologies

| Tool | Purpose |
| ---- | ------- |
| Power Query | Data cleaning and transformation (ETL) |
| Power BI | Data modeling, dashboard development |
| DAX | KPIs and calculated measures |
| PowerPoint | Final presentation |

---

# 🗓️ Work Plan

### Project Workflow

```mermaid
graph TD
A[📥 Data Collection] --> B[🔍 Data Understanding]
B --> C[🧹 Data Cleaning & Preprocessing]
C --> D[❓ Defining Analysis Questions]
D --> E[📐 Data Modeling & DAX Measures]
E --> F[📊 Dashboard Development]
F --> G[📖 Final Report & Presentation]
style A fill:#c8e6c9,stroke:#2e7d32,color:#1b5e20
style B fill:#c8e6c9,stroke:#2e7d32,color:#1b5e20
style C fill:#c8e6c9,stroke:#2e7d32,color:#1b5e20
style D fill:#c8e6c9,stroke:#2e7d32,color:#1b5e20
style E fill:#c8e6c9,stroke:#2e7d32,color:#1b5e20
style F fill:#c8e6c9,stroke:#2e7d32,color:#1b5e20
style G fill:#c8e6c9,stroke:#2e7d32,color:#1b5e20
```

### Project Timeline

| Phase | Duration | Status |
| ----- | -------- | ------ |
| 🧹 Data Cleaning & Preprocessing | Week 1 | ✅ Done |
| ❓ Analysis Questions | Week 2 | ✅ Done |
| 📊 Dashboard Development | Week 3 | ✅ Done |
| 📖 Final Report & Presentation | Week 4 | ✅ Done |

All four weeks were completed by 1 December 2026.

---

# 👥 Team Members & Roles

| Name | Role | Responsibilities |
| ---- | ---- | ---------------- |
| Mahmoud Abdel Moaty | Dashboard & DAX Lead | Designed the four dashboard pages, wrote the DAX measures, and built the KPI cards and visuals |
| Khalid Khalifa | Data Cleaning & Data Model | Cleaned and transformed the dataset in Power Query, and built the data model and relationships |
| Mohamed Rageh | Final Report & Presentation | Wrote the final report and prepared the PowerPoint presentation |

---

# 🧹 Data Cleaning & Preprocessing

> ✅ Completed in Week 1 using Power Query.

### Dataset Overview

| File | Rows | Columns | Description |
| ---- | ---- | ------- | ----------- |
| Employee | 1,470 | 23 | One row per employee: demographics, department, job role, salary, attrition status, hire date |
| PerformanceRating | 6,709 | 11 | One row per performance review: self and manager ratings, satisfaction scores, training offered and taken |
| EducationLevel | 5 | 2 | Lookup: education codes to labels |
| RatingLevel | 5 | 2 | Lookup: rating codes to labels |
| SatisfiedLevel | 5 | 2 | Lookup: satisfaction codes to labels |

Review dates range from 2013 to 2022, hire dates from 2012 to 2022, and each employee has between 1 and 10 reviews. 190 employees have no review record, and the reviews cover 1,280 employees.

### Data Quality Checks

- No null values and no fully duplicated rows in any file
- Primary keys are unique (EmployeeID, PerformanceID, and lookup IDs)
- Every EmployeeID in PerformanceRating exists in Employee, and every lookup code is valid

### Cleaning Steps

- **Whitespace:** Leading and trailing spaces removed from all text columns (for example "Marketing ", "Sales ", and "High School ").
- **Date formats:** HireDate and ReviewDate converted to a standard YYYY-MM-DD format.
- **Training inconsistency:** 823 reviews (12.3%) have more training taken than training offered. The original values were kept, and a flag column named TrainingTakenExceedsOffered was added so these records can be filtered without changing the source data.
- **Employees without reviews:** Kept in the Employee table, so they count in headcount.
- **Salary outliers:** 124 employees flagged by the 1.5 x IQR rule. Kept, as they are likely senior roles.
- **No rows were deleted.**

---

# 📐 Data Model

The model follows a star-style design:

| From (one side) | To (many side) | Key |
| --------------- | -------------- | --- |
| Employee | Performance Rating | EmployeeID |
| Education Level | Employee | Education |
| Rating Level | Performance Rating | SelfRating, ManagerRating |
| Satisfied Level | Performance Rating | Satisfaction columns |
| Calendar | Performance Rating | Date = ReviewDate (active) |
| Calendar | Employee | Date = HireDate (inactive, activated with USERELATIONSHIP) |

The Calendar table covers 2012-01-01 to 2022-12-31 and is marked as the date table. All measures are stored in a dedicated `_Measures` table.

![Data Model](data-model.png)

---

# 🧮 DAX Measures

| Measure | Purpose |
| ------- | ------- |
| Employee Count | Total headcount |
| Attrition Count | Employees who left |
| Attrition Rate | Share of employees who left |
| Avg Salary | Average salary |
| Avg Age | Average employee age |
| Hires | Hires by year |
| Avg Self Rating / Avg Manager Rating | Average performance ratings |
| Avg Job Satisfaction / Avg Environment Satisfaction / Avg Relationship Satisfaction | Average satisfaction scores |
| Training Taken / Training Offered | Training used and available |
| Training Utilization | Training Taken ÷ Training Offered |
| Total Reviews | Number of performance reviews |

---

# 📈 KPIs

| KPI | Value |
| --- | ----- |
| Employee Count | 1,470 |
| Attrition Count | 237 |
| Attrition Rate | 16.12% |
| Avg Salary | 112.96K |
| Avg Age | 28.99 |
| Total Reviews | 6,709 |
| Avg Self Rating | 3.98 |
| Avg Manager Rating | 3.47 |
| Avg Job Satisfaction | 3.43 |
| Avg Environment Satisfaction | 3.87 |
| Avg Relationship Satisfaction | 3.43 |
| Training Taken | 6,825 |
| Training Offered | 13,505 |
| Training Utilization | 50.54% |

---

# 📊 Dashboard

### Project Overview
![Project Overview](project-overview.png)

### Employee Overview
![Employee Overview](employee-overview.png)

### Performance & Satisfaction
![Performance & Satisfaction](performance-satisfaction.png)

### Attrition Analysis
![Attrition Analysis](attrition-analysis.png)

| Page | Description |
| ---- | ----------- |
| Project Overview | Project introduction, headline KPIs, and navigation buttons |
| Employee Overview | Attrition rate by department, gender, and education level, hires by year, with Gender, EducationLevel, Department, and JobRole slicers |
| Performance & Satisfaction | Self vs manager ratings by year and department, job satisfaction by department, and training KPIs, with a Department slicer |
| Attrition Analysis | Attrition rate by job role, with a Department slicer and key insights |

---

# 📄 Key Findings

| Area | Result |
| ---- | ------ |
| Overall attrition | 16.12% (237 of 1,470 employees) |
| Department | Sales 20.63%, Human Resources 19.05%, Technology 13.84% |
| Gender | Male 17.51%, Female 15.41%, Non-Binary 15.32% |
| Education | No Formal Qualifications 18.24%, Doctorate 10.42% |
| Job role | Sales Representative 39.76%, Recruiter 37.50%, Data Scientist 23.75% |
| Age | Under 25: 18.43%, 25–34: 19.80%, 35–44: 6.84%, 45–54: 5.56% |
| Ratings | Self 3.98 vs Manager 3.47, a gap of about half a point in every department |
| Satisfaction | Job 3.43, Environment 3.87, Relationship 3.43 |
| Training | 6,825 of 13,505 used (50.54%) |
| Additional analysis | Overtime: 30.53% attrition vs 10.44% without overtime |

---

# 📖 Final Report & Presentation

The final report and presentation cover:

- Project problem, analysis questions, and data preparation
- Dashboard walkthrough
- Key findings
- Recommendations
- Limitations of the data

The full report is available in the project folder linked above.

---

# ⚠️ Limitations

- Ratings and satisfaction are 1-to-5 ordinal scales, so averages are a summary rather than a precise measurement.
- The training inconsistency (12.3% of reviews) may affect Training Utilization and should be confirmed with the data owner.
- Some groups are small (Human Resources has 63 employees; "Prefer Not To Say" has 20).
- The analysis shows associations, not direct causes.

---

# ⭐ Project Status

**Completed:** All four phases (data cleaning, analysis questions, dashboard development, and final report and presentation), finished by 1 December 2026.
