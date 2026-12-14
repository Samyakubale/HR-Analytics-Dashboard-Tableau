# Tableau HR Analytics Dashboard | Employee Attrition Analysis

A **Tableau** project that turns HR data on **1,470 employees** into an interactive dashboard on employee attrition.

**Skills demonstrated:** Tableau, calculated fields, KPI reporting, interactive filtering, dashboard design, data analysis

---

## 📊 Dashboard Preview

<img width="1630" height="916" alt="HR Analytics Dashboard preview 1" src="https://github.com/user-attachments/assets/2418b4d6-3ffe-44f5-9810-3e1bcc9782d0" />

<img width="1630" height="917" alt="HR Analytics Dashboard preview 2" src="https://github.com/user-attachments/assets/1426864a-5912-4d26-877e-9a9b234b616e" />

---

## 🎯 Objective

Give HR teams a **single view of workforce size and attrition**, so they can see which employee groups account for the most exits and decide where to look further.

## 📌 Key Metrics

| Metric | Value |
|---|---|
| Employee count | **1,470** |
| Attrition count | **237** |
| Attrition rate | **16.12%** |
| Active employees | **1,233** |

The KPI strip also shows **average employee age**.

## 📈 Dashboard Visuals

| Visual | Chart Type | What It Shows |
|---|---|---|
| **Department wise Attrition** | Pie | Share of exits by department |
| **No. of Employees by Age Group** | Histogram | Age distribution, with an adjustable bin size |
| **Job Satisfaction Rating** | Heatmap | Employee count by job role and satisfaction rating (1–4) |
| **Education Field wise Attrition** | Bar | Exits by education field |
| **Attrition by Gender** | Bar | Exits split by gender |
| **Attrition by Gender and Age Group** | Donut | Exits by gender within each age band |

Clicking a value in a chart **filters the other visuals**.

## 💡 Key Insights

- **R&D accounts for the most exits:** 133 of 237 (56.12%), followed by Sales with 92 (38.82%) and HR with 12 (5.06%).
- **Life Sciences (89) and Medical (63)** are the education fields with the most exits.
- **Male employees left more often in absolute numbers:** 150, compared with 87 female employees.
- **The 25–34 age band has the most exits:** 112, about 47% of the total.

> **Note:** These are counts and shares of total exits, not attrition rates within each group. A larger group can have more exits simply because it has more employees.

## 🧮 Calculated Fields

```
Attrition count  = IF [Attrition] = 'Yes' THEN 1 ELSE 0 END
Attrition Rate   = SUM([Attrition count]) / SUM([Employee Count])
Active Employees = SUM([Employee Count]) - SUM([Attrition count])
```

## 🛠️ Tools Used

- **Tableau** (workbook saved in version 2026.2)
- **Microsoft Excel** (data source: `HR Data.xlsx`)

## 📁 Repository Structure

```
├── Dashboard.twbx        # Packaged Tableau workbook
├── Dataset/
│   └── HR Data.xlsx      # Source data
├── images/
│   └── dashboard.png     # Dashboard screenshot
└── README.md
```

## 🚀 How to Use

1. Clone or download this repository.
2. Open `Dashboard.twbx` in **Tableau Desktop** or **Tableau Public**.
3. Click any chart element to filter the dashboard. Click it again to clear the filter.

## 👤 Author

**Samyak Gautam Ubale**
