# 🧑‍💼 HR Analytics Dashboard

An interactive HR analytics dashboard built with SQL and Power BI to track employee performance, workforce distribution, retention, and attrition trends. Raw HR data is cleaned and transformed in SQL, then visualized through dynamic Power BI dashboards with KPI-focused insights.

---

### ⚡ Technologies

- SQL (MySQL / PostgreSQL)
- Power BI
- DAX
- Power Query

---

### 🚀 Features

- SQL data manipulation to clean, transform, and prepare HR datasets for analysis
- Interactive Power BI dashboards tracking employee performance, workforce distribution, retention, and attrition trends
- Visual KPI insights including employee turnover, hiring rate, promotion rate, and absenteeism
- Dynamic slicers for filtering by department, role, tenure, and performance band
- Clean multi-page layout with bookmark navigation for seamless exploration

---

### 🧠 The Process

HR data is messy — inconsistent entries, missing fields, and no structure out of the box. I started by writing SQL queries to clean and transform the raw dataset: standardizing formats, handling nulls, and joining tables to build a complete employee view.

Once the data was ready, I brought it into Power BI and started building. The goal was to answer the questions HR teams actually care about — who's leaving, why, and when? I built KPI cards for turnover and hiring rates, attrition trend lines over time, and workforce distribution charts by department and seniority. DAX measures handled the calculated fields like retention rate and absenteeism percentage. The result is a dashboard that gives a clear picture of the workforce at a glance.

---

### 🛠 Running the Project

1. Run the SQL scripts to clean and prepare the dataset
   ```sql
   -- Import your raw HR data into MySQL or PostgreSQL first
   -- Then run hr_queries.sql to transform and export the final table
   ```
2. Export the cleaned data as a `.csv` or connect Power BI directly to your database
3. Open `hr_dashboard.pbix` in Power BI Desktop
4. Update the data source connection if needed, then click **Refresh**
5. Use slicers and bookmark buttons to explore the dashboard

---
### 📁 Preview
<img width="939" height="521" alt="image" src="https://github.com/user-attachments/assets/42eacbd1-2b30-4797-bcbc-5a6765c98a3e" />
