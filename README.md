<div align="center">

# 📊 HR Analytics Dashboard
### Employee Attrition & Workforce Insights

**Turning employee data into actionable HR insights with Microsoft Power BI**

<p>
  <img src="https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/Power%20Query-Data%20Preparation-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white" alt="Power Query">
  <img src="https://img.shields.io/badge/DAX-Analytics-5C2D91?style=for-the-badge" alt="DAX">
  <img src="https://img.shields.io/badge/HR-Analytics-0A7EA4?style=for-the-badge" alt="HR Analytics">
</p>

[Overview](#-project-overview) ·
[Dashboard](#-dashboard-preview) ·
[Insights](#-key-dashboard-metrics) ·
[Workflow](#-project-workflow) ·
[Run the project](#-how-to-use)

</div>

---

## 📌 Project Overview

The **HR Analytics Dashboard** is an interactive Power BI report designed to explore employee attrition, workforce demographics, department distribution, compensation, job roles, performance, employee satisfaction, and work-life balance.

The dashboard transforms employee-level HR data into a set of visual reports that help users understand workforce composition and explore patterns across key HR dimensions.

The project follows an end-to-end analytics workflow:

**Raw HR Data → Data Preparation → Data Modeling → DAX Measures → Interactive Visualizations → Workforce Insights**

## 🎯 Business Problem

HR teams need clear, accessible information to understand their workforce and identify areas that may require further investigation.

This dashboard is designed to help answer questions such as:

- How many employees are represented in the workforce?
- What is the overall attrition rate?
- How are employees distributed across departments and job roles?
- Which age groups make up the largest share of the workforce?
- How is monthly income distributed across salary bands?
- How do job satisfaction and work-life balance vary by department?
- How do performance ratings compare across departments?

## 📊 Dashboard Preview

The report is organized into three analytical sections.

### 1. Executive Overview

A high-level view of workforce composition and key HR indicators.

**Key areas:**
- Total employees
- Attrition rate
- Average monthly income
- Average tenure and age
- Employee distribution by gender and age group
- Department-level employee counts
- Attrition by department
- Monthly income by department

![Executive Overview](screenshots/ececutive_overview.png)

### 2. Workforce Analysis

Explores the structure and demographics of the organization.

**Key areas:**
- Department distribution
- Education field distribution
- Salary slab distribution
- Job role distribution
- Gender and marital status
- Age groups
- Job level

![Workforce Analysis](screenshots/workforce_analysis.png)

### 3. Performance & Employee Experience

Examines employee experience indicators and performance across departments.

**Key areas:**
- Average performance rating by department
- Job satisfaction
- Environment satisfaction
- Work-life balance
- Department-level comparisons

![Performance & Employee Experience](screenshots/performance.png)

> **Screenshot note:** The image paths above use the filenames listed in the reference project structure. If your repository uses different filenames, update the paths to match your `screenshots/` folder.

## 🔢 Key Dashboard Metrics

The completed report presents the following headline indicators:

| KPI | Dashboard value |
|---|---:|
| Total Employees | 1.47K |
| Attrition Rate | 16.1% |
| Average Monthly Income | 6.50K |
| Average Tenure | 7.01 years |
| Average Age | 37 |
| Average Job Level | 2 |
| Average Performance Rating | 3.15 |
| Average Work-Life Balance | 2.76 |
| Average Environment Satisfaction | 2.72 |
| Average Job Satisfaction | 2.68 |

*Values are reported as displayed in the referenced dashboard. Average satisfaction and rating figures use the scale represented in the source report.*

## 👥 Workforce Demographics

### Department distribution

| Department | Employees |
|---|---:|
| Research & Development | 961 |
| Sales | 446 |
| Human Resources | 63 |

### Age distribution

The dashboard groups employees into the following age bands:

- 18–25
- 26–35
- 36–45
- 46–55
- 55+

The largest displayed age group is **26–35**, with **606 employees**.

### Gender distribution

The report shows the following workforce split:

- Male: 882 employees (approximately 60%)
- Female: 588 employees (approximately 40%)

## 💼 Compensation & Job Structure

The dashboard explores compensation and role distribution through monthly income, salary slabs, job roles, and job levels.

### Salary slab distribution

| Salary slab | Employees |
|---|---:|
| Up to 5K | 749 |
| 5K–10K | 440 |
| 10K–15K | 148 |
| 15K+ | 133 |

Job-role analysis includes roles such as Sales Executive, Research Scientist, Laboratory Technician, Manufacturing Director, Healthcare Representative, Manager, and other positions represented in the dataset.

## 📈 Performance & Employee Experience

The report compares performance and employee-experience indicators across departments.

### Average performance rating

| Department | Average performance rating |
|---|---:|
| Research & Development | 3.16 |
| Human Resources | 3.14 |
| Sales | 3.14 |

### Satisfaction and work-life balance

| Department | Job satisfaction | Environment satisfaction | Work-life balance |
|---|---:|---:|---:|
| Research & Development | 2.73 | 2.74 | 2.73 |
| Sales | 2.75 | 2.68 | 2.82 |
| Human Resources | 2.60 | 2.68 | 2.92 |

These comparisons help explore how employee experience indicators differ across departments. They should be interpreted as descriptive patterns, not proof that one factor causes attrition or performance differences.

## 🧹 Data Preparation

The project uses employee-level HR data with demographic, employment, compensation, performance, and satisfaction attributes.

The source data includes fields such as:

- Employee ID and Age
- Attrition and Business Travel
- Department and Job Role
- Education and Education Field
- Gender and Marital Status
- Job Level and Monthly Income
- Salary Slab and Overtime
- Job Involvement and Job Satisfaction
- Environment Satisfaction and Work-Life Balance
- Performance Rating
- Total Working Years and Years at Company
- Years in Current Role
- Years Since Last Promotion
- Years With Current Manager

The Power Query preparation stage is documented with a screenshot:

![Power Query Data Preparation](screenshots/power_query.png)

## 🧮 DAX & Analytical Measures

DAX is used to calculate and present the key indicators in the report, including:

- Employee count
- Attrition rate
- Average monthly income
- Average age
- Average tenure
- Average job level
- Average performance rating
- Average satisfaction indicators
- Department-level comparisons

The dashboard uses these calculations to support KPI cards, department comparisons, and workforce distribution visuals.

If available in your repository, add the detailed measure definitions to `documentation/dax_measures.md`.

## 🏗️ Data Model

The report is centered on the employee-level `HR_Analytics` table. Its columns support several analytical perspectives:

```text
                         HR_Analytics
                              |
          +-------------------+-------------------+
          |                   |                   |
     Demographics          Employment        Compensation
          |                   |                   |
       Age                 Department        Monthly Income
       Gender              Job Role          Salary Slab
       Education           Job Level         Overtime
       Marital Status      Tenure
                              |
                              v
                    Employee Experience
                              |
              +---------------+---------------+
              |               |               |
          Job Satisfaction  Environment   Work-Life Balance
                            Satisfaction
```

This is a conceptual view of the analytical dimensions represented in the report, not a claim that the PBIX contains a multi-table star schema.

## 📊 Visualizations & Interactivity

The Power BI report uses visual elements to make workforce patterns easier to explore, including:

- KPI cards
- Bar and column charts
- Category distribution charts
- Department comparisons
- Tables and matrix-style analysis
- Interactive report navigation and filtering

## 🔄 Project Workflow

```mermaid
flowchart TD
    A["HR Employee Dataset"] --> B["Data Preparation in Power Query"]
    B --> C["Power BI Data Model"]
    C --> D["DAX Measures and KPIs"]
    D --> E["Interactive Dashboard Pages"]
    E --> F["Workforce and Attrition Analysis"]
    F --> G["HR Insights"]
```

## 🛠️ Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| Microsoft Power BI Desktop | Dashboard development and reporting |
| Power Query | Data cleaning and transformation |
| DAX | Measures, KPIs, and analytical calculations |
| CSV | Source data format |
| Data modeling | Organizing employee-level analytical data |
| Data visualization | Communicating workforce patterns |

## 📁 Repository Structure

The reference repository is organized as follows. Keep the names aligned with the files actually committed to your own repository.

```text
HR-Analytics-PowerBI-Dashboard/
│
├── data/
│   └── HR_Analytive.csv
│
├── documentation/
│   ├── data_preparation.md
│   ├── data_model.md
│   └── dax_measures.md
│
├── powerbi/
│   └── HR_Analytics_Dashboard.pbix
│
├── report/
│   └── HR_Analytics_Dashboard.pdf
│
├── screenshots/
│   ├── ececutive_overview.png
│   ├── workforce_analysis.png
│   ├── performance.png
│   └── power_query.png
│
├── LICENSE
└── README.md
```

## ▶️ How to Use

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

### 2. Open the project

Open the repository folder and locate the Power BI report:

```text
powerbi/HR_Analytics_Dashboard.pbix
```

### 3. Open in Power BI Desktop

Open the `.pbix` file using Microsoft Power BI Desktop.

### 4. Check the data source

If Power BI asks for the source file location, update the data source path to the CSV file included in the repository:

```text
data/HR_Analytive.csv
```

### 5. Explore the dashboard

Navigate through the report pages:

1. Executive Overview
2. Workforce Analysis
3. Performance & Employee Experience

Use the available report filters and visual interactions to explore the workforce data.

## 💡 Key Analytical Areas

| Analytical area | What it explores |
|---|---|
| Workforce analytics | Employee counts, demographics, departments, and job roles |
| Attrition analytics | Overall attrition and department-level patterns |
| Compensation analytics | Monthly income and salary slab distribution |
| Performance analytics | Performance ratings and department comparisons |
| Employee experience | Job, environment, and work-life satisfaction |

## 🎓 Skills Demonstrated

- Microsoft Power BI
- Power Query
- DAX
- Data cleaning and transformation
- Data modeling
- KPI development
- HR and workforce analytics
- Attrition analysis
- Data visualization
- Dashboard design
- Business-oriented reporting
- Analytical storytelling

## 🔐 Data & Privacy

This project is intended for educational and portfolio demonstration. Review the source dataset and its license or usage terms before redistributing the data. Avoid publishing real employee personal information.

## 📌 Project Takeaway

This project demonstrates how employee-level data can be transformed into an interactive HR analytics report. By combining data preparation, modeling, DAX calculations, and visualization, the dashboard provides multiple ways to explore workforce composition, attrition, compensation, performance, and employee experience.

---

## 👤 Author

**Muhammad Ahsan**

- GitHub: [Your GitHub profile](https://github.com/YOUR-USERNAME)
- Project: [HR Analytics Power BI Dashboard](https://github.com/YOUR-USERNAME/YOUR-REPOSITORY)

> Replace the GitHub placeholders above with your actual repository and profile links before publishing.

<div align="center">

**Built with Microsoft Power BI · Power Query · DAX**

</div>
