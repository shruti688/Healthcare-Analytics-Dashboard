# 🏥 Healthcare Analytics Dashboard | Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-blue)
![SQL](https://img.shields.io/badge/SQL-MySQL-orange)
![Excel](https://img.shields.io/badge/Excel-Advanced-green)

An end-to-end Power BI project that turns raw hospital data into interactive insights on patient admissions, demographics and treatments.

## 📌 Table of Contents
- [Problem Statement](#-problem-statement)
- [Objectives](#-objectives)
- [Data Source](#-data-source)
- [Project Workflow](#-project-workflow)
- [Dashboard Pages](#-dashboard-pages)
- [Key DAX Measures](#-key-dax-measures)
- [Key Insights](#-key-insights)
- [Recommendations](#-recommendations)
- [Tools Used](#-tools-used)
- [Future Scope](#-future-scope)
- [Author](#-author)

## ❓ Problem Statement
Hospital management often has patient and treatment data spread across raw tables, which makes it hard to track patient load, length of stay, billing and demographic trends. This project builds a single interactive dashboard so decision-makers can answer these questions quickly.

## 🎯 Objectives
- Track total patients, average length of stay and billing at a glance
- Analyze patients by age group, gender and admission type
- Identify admission trends over time
- Understand treatment and medical condition patterns
- Give management insights for capacity and resource planning

## 📂 Data Source
- Healthcare / hospital dataset (CSV / Excel)
- Key fields: Patient Age, Gender, Admission Type, Admission Date, Discharge Date, Medical Condition, Treatment, Billing Amount

## 🔄 Project Workflow
1. **Data Collection:** imported the dataset into Power BI
2. **Data Cleaning (Power Query):** removed duplicates and nulls, fixed data types, created Length of Stay and Age Group columns
3. **Data Exploration (SQL):** validated numbers using SQL aggregation queries
4. **Data Modeling:** built relationships and a date table
5. **DAX Measures:** created KPI measures
6. **Visualization:** designed a 3-page interactive report with slicers
7. **Insights:** derived findings and recommendations

## 📊 Dashboard Pages

### 1️⃣ Hospital Page
Overview of hospital performance: total patients, admission types, monthly admission trend and billing.

![Hospital Page](Hospital%20Page.png)

### 2️⃣ Patient Page
Patient demographics: age group distribution, gender split and admission type analysis.

![Patient Page](Patient%20page.png)

### 3️⃣ Treatment Page
Treatment and medical condition analysis: most common conditions and treatment-wise patterns.

![Treatment Page](Treatment%20page.png)

**Interactive features:** slicers for Admission Type, Gender and Age Group that filter every visual on the page, plus KPI cards for quick summary.

## 🧮 Key DAX Measures

| Measure | Purpose |
|---|---|
| `Total Patients` | Count of all patient records |
| `Avg Age` | Average patient age |
| `Avg Length of Stay` | Average days between admission and discharge |
| `Total Billing` / `Avg Billing` | Revenue and billing per patient |
| `Emergency %` | Share of emergency admissions |

```DAX
Total Patients = COUNTROWS(Hospital)

Length of Stay =
DATEDIFF(Hospital[Date of Admission], Hospital[Discharge Date], DAY)

Avg Length of Stay = AVERAGE(Hospital[Length of Stay])

Emergency % =
DIVIDE(
    CALCULATE(COUNTROWS(Hospital), Hospital[Admission Type] = "Emergency"),
    [Total Patients],
    0
)
```

## 🔍 Key Insights
> Replace these with your real findings from the dashboard.
- Admission type with the highest patient count: **(add)**
- Age group with the most admissions: **(add)**
- Medical condition with the highest billing: **(add)**
- Month with peak admissions: **(add)**

## 💡 Recommendations
- Plan staff and bed capacity around peak admission months
- Focus resources on the age groups with the highest patient load
- Review high-cost conditions to improve billing and treatment planning

## 🛠️ Tools Used
- **Power BI:** dashboard design and visualization
- **Power Query:** data cleaning and transformation
- **DAX:** KPI and calculated measures
- **SQL / MySQL:** data exploration and validation
- **Advanced Excel:** initial data review

## 🚀 Future Scope
- Add forecasting for patient admissions
- Add readmission analysis
- Connect to a live database for real-time refresh
- Publish to Power BI Service with scheduled refresh

## 👩‍💻 Author
**Shruti Homkar**
Aspiring Data Analyst | Power BI | SQL | DAX | Excel

[LinkedIn](https://linkedin.com/in/shruti-homkar-041587252) | [GitHub](https://github.com/shruti688)
