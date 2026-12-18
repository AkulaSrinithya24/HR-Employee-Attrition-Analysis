# HR Analytics & Employee Attrition Dashboard

## Project Overview
This project analyzes employee attrition using a Power BI dashboard built from an HR employee dataset. It helps HR teams explore employee turnover patterns and compare attrition across departments, job roles, overtime status, gender and job satisfaction.

The dashboard is descriptive and exploratory. It summarizes historical employee data.
## Business Objective
- Understand the overall employee attrition rate.
- Identify departments and job roles with higher numbers of employees who left.
- Explore how overtime, gender and job satisfaction relate to employee attrition.
- Review employee age and monthly income patterns.
- Provide interactive filters to support HR analysis.

## Dataset
**File:** `WA_Fn-UseC_-HR-Employee-Attrition.xlsx`  
**Records:** 1,470 employees  
**Columns:** 35  
**Missing values:** 0 in the supplied dataset  
**Target/analysis field:** `Attrition` (`Yes` / `No`)

The dataset includes employee demographics, department, job role, income, overtime, satisfaction ratings, tenure and other HR attributes.

## Tools Used
- Microsoft Power BI
- Power Query (for data import and preparation, where applicable)
- DAX (for dashboard measures)
- Microsoft Excel

## Dashboard Contents
The uploaded Power BI file contains one report page with 17 visual elements, including:
- KPI cards for Total Employees, Employees Left, Attrition Rate, Average Age, Average Years at Company and Average Monthly Income.
- Employees Left by Department.
- Employees Left by Job Role.
- Employees Left by Overtime.
- Employees Left by Gender.
- Employee distribution by Job Satisfaction.
- Age versus Monthly Income scatter chart.
- Slicers for Department, Job Role, Gender and Overtime.

## Key Dataset Findings
Calculated from the supplied Excel dataset:
- Total employees: 1,470.
- Employees who left: 237.
- Employees who stayed: 1,233.
- Overall attrition rate: 16.12%.
- Average age: 36.92 years.
- Average years at company: 7.01 years.
- Average monthly income: 6,502.93 (dataset units).
- Employees who left by department: Research & Development 133, Sales 92, Human Resources 12.
- Attrition rate by overtime status: 30.53% for employees with overtime marked Yes and 10.44% for employees with overtime marked No.

These are descriptive statistics from this dataset, not evidence that a particular factor causes attrition.

## DAX Measures
The report references the following measures:
- Total Employees
- Employees Left
- Attrition Rate %
- Average Age
- Average Years at Company
- Average Monthly Income

Example DAX definitions (adjust table/column names if your model uses different names):

```DAX
Total Employees = COUNTROWS(Employees)

Employees Left =
CALCULATE(
    COUNTROWS(Employees),
    Employees[Attrition] = "Yes"
)

Attrition Rate % =
DIVIDE([Employees Left], [Total Employees], 0)

Average Age = AVERAGE(Employees[Age])

Average Years at Company = AVERAGE(Employees[YearsAtCompany])

Average Monthly Income = AVERAGE(Employees[MonthlyIncome])
```

## How to Use the Dashboard
1. Download the `.pbix` file from this repository.
2. Open it using Microsoft Power BI Desktop.
3. Use the slicers to filter by department, job role, gender and overtime.
4. Review KPI cards and charts to explore employee attrition patterns.

## Repository Structure
```text
HR-Employee-Attrition-Analysis/
├── data/
│   └── WA_Fn-UseC_-HR-Employee-Attrition.xlsx
├── dashboard/
│   └── HR Analytics & Employee Attrition Dashboard.pbix
├── documentation/
│   └── HR_Employee_Attrition_Project_Documentation.pdf
└── README.md
```

## Conclusion
The Power BI dashboard provides an interactive view of employee attrition and workforce characteristics. It summarizes key HR indicators and allows users to explore employee exits across departments, roles and selected employee attributes.
