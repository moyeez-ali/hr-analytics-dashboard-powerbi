# 👥 HR Analytics Dashboard (Power BI)

An interactive Power BI dashboard analyzing employee attrition across 1,417 employees — built with Power Query for data cleaning, DAX for measures, and interactive visuals and slicers to show who is leaving, and where.

## 📌 Table of Contents
- [Overview](#overview)
- [Business Problem](#business-problem)
- [Dataset](#dataset)
- [Tools & Technologies](#tools--technologies)
- [Project Structure](#project-structure)
- [Data Cleaning & Preparation](#data-cleaning--preparation)
- [DAX Measures](#dax-measures)
- [Exploratory Data Analysis (EDA)](#exploratory-data-analysis-eda)
- [Research Questions & Key Findings](#research-questions--key-findings)
- [Dashboard](#dashboard)
- [Key Learnings](#key-learnings)
- [How to Run This Project](#how-to-run-this-project)
- [Final Recommendations](#final-recommendations)
- [Future Improvements](#future-improvements)
- [Author & Contact](#author--contact)

---

## Overview
This is my **first Power BI project** and a step up from my Excel dashboards. It analyzes HR data to understand employee attrition: how many employees leave, which departments, age groups, job roles and salary bands are affected most, and how attrition changes with experience and job satisfaction. It was built as a guided learning project to practice the full Power BI workflow: importing data, cleaning it in Power Query, writing DAX measures, and designing a professional dashboard.

## Business Problem
Employee attrition is expensive: it means lost knowledge, hiring costs, and disrupted teams. An HR team needs to know **where attrition is concentrated and what patterns sit behind it**, so retention efforts can target the right groups instead of guessing. This dashboard answers that using employee-level data.

## Dataset
- **Raw records:** 1,480 employees
- **Records after cleaning:** 1,417 employees
- **Columns:** 37 (demographics, department, job role, salary slab, satisfaction ratings, experience, tenure, attrition status, and more)
- **Departments:** Operations, Administration, Sales, IT, Marketing, Human Resources, Finance
- **Source file:** `data/hr_analytics_data.csv`

## Tools & Technologies
- Microsoft Power BI Desktop
- Power Query (data cleaning & transformation)
- DAX (measures)
- Slicers, KPI cards, and interactive visuals

## Project Structure
```
hr-analytics-dashboard-powerbi/
├── data/
│   └── hr_analytics_data.csv               — raw HR dataset (1,480 records)
├── dashboard/
│   └── hr_analytics_dashboard.pbix         — final Power BI dashboard
├── images/
│   └── dashboard_screenshot.png            — dashboard preview image
└── README.md
```

## Data Cleaning & Preparation
All cleaning was done in **Power Query** before building any visuals:

- **Imported** the CSV and set correct data types for all 37 columns
- **Removed null values:** 61 records had a missing `YearsWithCurrManager` value and were removed
- **Removed duplicate records:** 2 fully duplicated rows were dropped
- **Fixed inconsistent text values:** the `BusinessTravel` column contained both `Travel_Rarely` and `TravelRarely` for the same category, so they were standardized into one value
- **Created a custom column:** `Attrition Count` (1 if `Attrition = "Yes"`, otherwise 0) so attrition could be summed and used in DAX

**Result:** 1,480 raw records → **1,417 clean records**.

## DAX Measures
```DAX
Attrition Rate % =
DIVIDE(
    SUM('HR_Analytics-4'[Attrition Count]),
    SUM('HR_Analytics-4'[EmployeeCount]),
    0
)
```
The measure divides total leavers by total headcount and returns 0 instead of an error when the denominator is empty.

## Exploratory Data Analysis (EDA)
Analysis focused on **where attrition is concentrated** across department, age group, salary slab, job role, gender, job satisfaction, and total experience, and on how big each group is, so that high attrition *counts* and high attrition *rates* are not confused.

## Research Questions & Key Findings

**What does overall attrition look like?**
Of 1,417 employees, 231 have left, an attrition rate of **16.3%**, leaving 1,186 active employees. Average employee age is 36.94 years and average tenure is 7.04 years.

**Which departments lose the most people?**
Administration has the most leavers (84, about 36% of all attrition), followed by Sales (52) and Operations (43). By rate, Sales is highest among the large departments at 25.1%, while Operations is the lowest at 8.4% despite being the biggest department (512 employees). Human Resources (23.1%) and Finance (13.0%) have very small headcounts (39 and 23), so their rates should be read with caution.

**Which age group is most at risk?**
Employees aged 18–25 leave at a rate of **37.6%**, the highest of any age group. The 26–35 group contributes the most leavers in absolute terms (111, nearly half of all attrition), while the 36–45 group is the most stable at 9.2%.

**Does experience affect attrition?**
Yes. Attrition peaks sharply at **1 year of total experience (40 employees)** and stays much lower at every other experience level, which points to early-career employees leaving soon after joining.

**Which job roles are most affected?**
Sales Representatives have the highest attrition rate by far (41.0%, 34 of 83), while Laboratory Technicians have the most leavers by count (59, a 23.9% rate). Senior roles such as Research Director (2.6%) and Manager (5.0%) rarely leave.

**Does salary explain attrition?**
Not on its own. The 10+ LPA slab has the *highest* attrition rate (19.8%), while the 3–6 LPA slab has the lowest (14.3%), so higher pay does not automatically mean higher retention.

**Does job satisfaction matter?**
Strongly. Employees with the lowest job satisfaction rating (1) leave at 23.0%, compared with 11.2% for those with the highest rating (4), roughly half the rate.

**Is there a gender difference?**
A small one: 146 male employees left (17.2% of male employees) versus 85 female employees (15.0%), so men make up about 63% of leavers.

## Dashboard
![Dashboard Preview](images/dashboard_screenshot.png)

The dashboard is a single page with 6 KPI cards, 7 visuals, and a department slicer:

- **KPI cards:** Total Employees, Active Employees, Attrition Count, Attrition Rate %, Average Age, Average Experience
- **Attrition by Department** (donut chart)
- **Attrition by Salary Slab** (clustered bar chart)
- **Attrition by Job Role & Job Satisfaction** (matrix)
- **Age Group Distribution** (column chart)
- **Attrition by Gender** (pie chart)
- **Attrition Trend by Experience** (area chart)
- **Department-wise Employee Count** (funnel chart)
- **Department slicer** to filter the whole page interactively

## Key Learnings
This project was my introduction to the Power BI workflow. Through it I practiced:

- Importing HR data into Power BI
- Cleaning and transforming data using Power Query
- Removing null values and duplicate records
- Fixing inconsistent text values
- Creating KPI cards
- Building DAX measures such as Attrition Rate %
- Designing interactive visuals and slicers
- Creating a complete, professional dashboard layout

## How to Run This Project
1. Install **Power BI Desktop** (free, Windows only) from Microsoft
2. Download `dashboard/hr_analytics_dashboard.pbix` and open it in Power BI Desktop
3. Use the **Department slicer** and click on chart elements to filter the dashboard interactively
4. *(Optional)* To refresh the data, go to **Transform data → Data source settings** and point the source to `data/hr_analytics_data.csv` on your computer

## Final Recommendations
- **Prioritize retention in Sales and Administration.** Sales has the highest attrition rate among large departments (25.1%) and Administration accounts for about 36% of all leavers. Sales Representatives (41.0%) are the most urgent role to address.
- **Invest in early-career employees.** Employees aged 18–25 leave at 37.6% and attrition peaks at 1 year of experience, so stronger onboarding, mentoring, and visible growth paths in the first two years would likely help most.
- **Don't rely on pay alone.** Attrition is highest in the top salary slab (19.8%), so career growth, workload, and engagement deserve equal attention.
- **Act on job satisfaction.** Attrition is roughly twice as high at the lowest satisfaction level (23.0%) as at the highest (11.2%), so regular satisfaction pulse surveys, especially for high-attrition roles like Laboratory Technicians, would give an early warning.
- **Learn from Operations.** It has the lowest attrition rate (8.4%) despite being the largest department; its management and working practices may be worth replicating elsewhere.

## Future Improvements
- Add **OverTime** and **BusinessTravel** to the dashboard: a quick check of the dataset shows attrition of 31.5% for employees working overtime versus 10.2% for those who don't, and 25.8% for frequent travelers versus 8.1% for non-travelers
- Add an **Age Group slicer** and a **Marital Status** breakdown
- Build a second page with tenure and promotion analysis (`YearsSincePromotion`, `YearsWithCurrManager`)

## Author & Contact
**Syed Moyeez Ali**
Aspiring Data Analyst | Data Science Student at Dawood University of Engineering and Technology

[LinkedIn](https://www.linkedin.com/in/moyeez-ali/) · [GitHub](https://github.com/moyeez-ali) · [Email](mailto:moyeezali5@gmail.com)
