# Employee Attrition Analysis — Telecoms Company

![Dashboard](powerbi_screenshots/dashboard.png)

**Author:** Oloyede Abiodun Ayomide
**Tools:** Microsoft Excel | Power BI | DAX
**Dataset:** 200 employee records
**Industry:** Telecoms
**Period:** 2023 – 2024

---

## Project Overview

This project analyses employee attrition across seven departments in a telecoms company. The goal is to identify which departments, salary bands, satisfaction levels, and age groups are most at risk of losing staff, and to provide HR leadership with clear, data-driven insights to support retention decisions.

---

## Repository Structure

```
employee-attrition-telecoms/
│
├── Employee_Attrition_Analysis.xlsx     ← Main Excel workbook
│
├── data/
│   └── employee_attrition_cleaned.csv   ← Cleaned dataset (CSV format)
│
├── powerbi_screenshots/
│   └── dashboard.png                    ← Full dashboard preview
│
└── README.md
```

---

## What the Excel File Contains

| Sheet | Description |
|---|---|
| Raw Data | 200 employee records with department, salary, performance score, satisfaction, and attrition status — including deliberate data quality issues |
| Cleaned Data | Transformed data with age groups, salary bands, and derived categories applied |
| Summary & KPIs | Key metrics using COUNTIF, COUNTIFS, and AVERAGE formulas |
| Power BI Guide | Step-by-step instructions with DAX measures to build the dashboard |

---

## Dashboard Preview

The dashboard above was built to replicate what a Power BI dashboard looks like, showing:

- KPI cards: Total Employees, Employees Left, Attrition Rate, Active Employees, Avg Tenure
- Attrition rate by Department (horizontal bar)
- Attrition rate by Job Satisfaction level (bar)
- Attrition rate by Salary Band (bar)
- Attrition by Gender (donut chart)
- Top reasons for leaving (horizontal bar)
- Attrition rate by Age Group (bar)
- Key findings summary panel

---

## Key Findings

1. The overall attrition rate is approximately 30% — above the industry average of 15–20%.
2. Sales and Customer Service departments have the highest attrition rates.
3. Employees with Low job satisfaction leave at significantly higher rates than those with High satisfaction.
4. Employees in the Entry salary band show the highest attrition risk.
5. Better Offer and Low Salary are the top two stated reasons for leaving.
6. Employees in the 20–29 age group have the highest attrition rate.
7. Gender distribution of attrition is roughly equal — no significant gender-specific driver.

---

## DAX Measures Used (Power BI)

```dax
-- Attrition Rate
Attrition Rate % =
VAR Leavers = CALCULATE( COUNTROWS('Cleaned Data'), 'Cleaned Data'[Left Company] = "Yes" )
VAR Total   = COUNTROWS( 'Cleaned Data' )
RETURN DIVIDE( Leavers, Total, 0 )

-- Attrition by Department
Dept Attrition Rate =
    DIVIDE(
        CALCULATE( COUNTROWS('Cleaned Data'), 'Cleaned Data'[Left Company] = "Yes" ),
        COUNTROWS( 'Cleaned Data' ),
        0
    )

-- Avg Tenure
Avg Tenure Years =
    AVERAGE( 'Cleaned Data'[Years at Company] )
```

---

## Skills Demonstrated

- Data cleaning and categorical transformation in Excel
- COUNTIF, COUNTIFS, AVERAGE, and SUMPRODUCT formulas
- HR analytics thinking — identifying root causes of attrition
- Power BI dashboard design and DAX measure writing
- Data storytelling through visualisation

---

## How to Use This Project

1. Download `Employee_Attrition_Analysis.xlsx`
2. Open the **Raw Data** sheet to see the original dataset
3. Open the **Cleaned Data** sheet to see the transformed data
4. Open the **Summary & KPIs** sheet for calculated metrics
5. Open the **Power BI Guide** sheet and follow the steps to rebuild the dashboard in Power BI Desktop
6. Load `data/employee_attrition_cleaned.csv` directly into Power BI as an alternative

---

## Connect

**Oloyede Abiodun Ayomide**
Email: ayomideakintayooloyede@gmail.com
Location: Lagos, Nigeria
GitHub: [github.com/AbiodunAyomideOloyede](https://github.com/AbiodunAyomideOloyede)
