# 📊 Accenture HR Analytics Dashboard | Power BI

An interactive **Human Resources (HR) Analytics Dashboard** built using Microsoft Power BI to analyze workforce demographics, employee attrition, compensation, performance, recruitment, promotions, and training.

This project transforms HR data into meaningful insights through interactive visualizations, KPI cards, department-level analysis, and employee analytics. It helps HR professionals and management understand workforce trends and make data-driven decisions.

---

## 📌 Project Overview

The Accenture HR Analytics Dashboard provides a comprehensive view of an organization's workforce and HR operations.

The dashboard focuses on understanding employee distribution, monitoring attrition and retention, analyzing salary patterns, evaluating employee performance, and tracking recruitment and training activities.

It is designed to help management identify workforce trends, evaluate HR performance, and make informed strategic decisions.

## 🎯 Project Objectives

- Analyze the overall employee workforce and demographics.
- Monitor employee attrition and retention rates.
- Understand salary distribution across departments and job levels.
- Evaluate employee performance and promotion trends.
- Analyze recruitment pipeline and candidate stages.
- Track employee training and course participation.
- Identify department-wise and location-wise workforce patterns.
- Support data-driven HR decision-making.

## 🛠️ Tools & Technologies Used

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and visualization |
| Power Query | Data transformation and preparation |
| DAX | Calculations and KPI development |
| Data Modeling | Connecting fact and dimension tables |
| Excel / Source Data | HR data input |

*Note: The exact original data source and transformation workflow are not independently established from the PBIX report structure.*

## 📊 Dashboard Pages & Features

The project contains five interactive dashboard pages.

### 1. Workforce Overview

Provides an overview of the organization's workforce and employee demographics.

**Key Insights:**
- Total Employees
- Active Employees
- Average Tenure
- Attrition Rate
- Gender Ratio
- Department-wise employee distribution
- Employee distribution by location
- Monthly hiring trends
- Employee distribution by job level

### 2. Attrition & Retention

Focuses on understanding employee turnover and workforce retention.

**Key Insights:**
- Total Attritions
- Attrition Rate
- Retention Rate
- Average Exit Tenure
- Department-wise attrition
- Attrition by gender
- Attrition reasons
- Job-level attrition analysis
- Location-wise attrition distribution

### 3. Compensation Analytics

Analyzes employee compensation and salary distribution across the organization.

**Key Insights:**
- Average Salary (LPA)
- Median Salary (LPA)
- Highest Salary (LPA)
- Total Payroll (Cr)
- Salary distribution by department
- Salary comparison across job levels
- Gender-wise salary analysis
- Salary band distribution
- Location-wise salary analysis

### 4. Performance & Promotion

Evaluates employee performance, training participation, and career progression.

**Key Insights:**
- High Performers
- Average Performance Rating
- Total Promotions
- Promotion Rate
- Department-wise promotion analysis
- Employee performance ratings
- Training participation by course category
- Training completion rate
- Job-level performance analysis

### 5. Executive Summary

Provides management with a consolidated overview of important HR metrics.

**Key Insights:**
- Total Employees
- Average Salary (LPA)
- Attrition Rate
- Promotion Rate
- High Performers
- Recruitment pipeline and candidate stages
- Department-wise payroll
- Department-level workforce analysis
- Overall HR performance indicators

---

## 📐 Data Model

The project uses a structured data model consisting of fact tables, dimension tables, and a dedicated measures table.

### Dimension Tables

| Table Name | Purpose |
|---|---|
| DimEmployee | Employee-related information |
| DimDepartment | Department information |
| DimJobLevel | Employee job-level information |
| DimLocation | Location-related information |
| DimDate | Date-related information |

### Fact Tables

| Table Name | Purpose |
|---|---|
| FactWorkforce | Workforce-related analysis |
| FactAttrition | Employee attrition analysis |
| FactCompensation | Employee compensation analysis |
| FactPerformance | Employee performance analysis |
| FactRecruitment | Recruitment and candidate pipeline analysis |
| FactTraining | Employee training analysis |

### Measures Table

- `_Measures` – Dedicated table for organizing analytical measures used throughout the dashboard.

This structure separates descriptive employee information from transactional and analytical HR data, supporting organized reporting and analysis.

## 📈 Key Performance Indicators (KPIs)

The dashboard includes several important HR performance indicators:

| KPI | Description |
|---|---|
| Total Employees | Overall employee count |
| Active Employees | Employees currently active |
| Attrition Rate | Percentage of employees leaving the organization |
| Retention Rate | Percentage of employees retained |
| Average Tenure | Average employee service duration |
| Average Salary | Average employee compensation |
| Total Payroll | Overall employee payroll |
| Promotion Rate | Percentage of employees promoted |
| High Performers | Number of high-performing employees |
| Training Completion Rate | Employee training completion indicator |

## 🔍 Interactive Features

The dashboard includes interactive elements to improve the analytical experience:

- **Department Filters:** Analyze individual departments.
- **Gender Filters:** Compare workforce metrics by gender.
- **Job Level Filters:** Explore employee distribution across job levels.
- **Location Filters:** Analyze HR metrics by geographical location.
- **Employee Filters:** Explore employee-level information.
- **Interactive Visualizations:** Explore patterns through charts, maps, and tables.
- **Page Navigation:** Navigate between the five dashboard pages.

## 💡 Business Insights & Applications

This dashboard can help HR teams and organizational management:

1. Understand workforce composition and employee distribution.
2. Identify departments experiencing higher employee attrition.
3. Monitor employee retention and tenure patterns.
4. Evaluate compensation differences across job levels and departments.
5. Identify high-performing employees and promotion trends.
6. Monitor recruitment pipeline activity.
7. Understand employee training participation and completion.
8. Make informed workforce planning and HR strategy decisions.

## 📂 Project Structure

```text
Accenture-HR-Analytics/
│
├── accenture_prince.pbix
│
└── README.md
```

## 🚀 How to Use This Project

1. Clone or download this repository.
2. Download and install Microsoft Power BI Desktop.
3. Open the `accenture_prince.pbix` file.
4. Explore the five dashboard pages.
5. Use the available slicers to filter and analyze HR data.
6. Interact with the charts, tables, and KPIs to explore workforce insights.

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Building interactive dashboards using Power BI.
- Understanding HR analytics and workforce KPIs.
- Working with fact and dimension tables.
- Developing analytical reports using DAX measures.
- Designing interactive visualizations.
- Analyzing employee attrition, compensation, and performance.
- Presenting complex HR information through meaningful visual reports.

## 👨‍💻 Author

**Prince Desai**

Data Analytics | Power BI | SQL | Python | Excel

---

⭐ If you find this project useful, feel free to explore the dashboard and provide feedback.

**Thank you for visiting this project!**

# Screenshots of the project is given below:
<img width="1366" height="768" alt="Screenshot (573)" src="https://github.com/user-attachments/assets/c8effec0-8725-4bcd-8495-4c527601d7e0" />
<img width="1366" height="768" alt="Screenshot (574)" src="https://github.com/user-attachments/assets/ccb2368d-41b2-41c5-9fdd-dab5652932ae" />
<img width="1366" height="768" alt="Screenshot (575)" src="https://github.com/user-attachments/assets/996b6d05-e5ff-45f5-89a2-59f124b6a111" />
<img width="1366" height="768" alt="Screenshot (576)" src="https://github.com/user-attachments/assets/8bfd88f2-c93f-4d22-8850-d51c6268948b" />
<img width="1366" height="768" alt="Screenshot (577)" src="https://github.com/user-attachments/assets/a9e05c21-9ca4-4bb3-8b61-338273b3ed09" />

# Video of the project is given below:



https://github.com/user-attachments/assets/d4f02d2c-4eb6-44f0-8045-75785a90be30





