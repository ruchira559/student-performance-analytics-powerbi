# 🎓 Student Performance Analytics Dashboard

![Dashboard Preview](dashboard.png)

## 📌 Project Overview
This Power BI project analyzes the drivers of student success in secondary education. Using data from two Portuguese schools, the dashboard explores how demographic factors, study habits, and social behaviors (such as alcohol consumption and internet access) impact final grades in Math and Portuguese courses.

**Live Interaction:** [Link to Power BI Service if published] *(Optional: Add link here)*

## 📂 Files Included
* **Student Performance Analysis.pbix**: The complete Power BI project file (Source).
* **student-mat.csv**: Dataset for Math course performance.
* **student-por.csv**: Dataset for Portuguese language course performance.
* **dashboard.png**: Static preview of the final dashboard.

## 📊 Key Insights
Based on the analysis of 1,044 student records:
1.  **Higher Education Intent:** The strongest predictor of success. Students aiming for college scored **39% higher** on average than those who did not.
2.  **The "Effort Gap":** Increasing study time yields a significantly higher grade return in Portuguese (+30%) compared to Math (+14%), suggesting Math requires more intensive academic intervention.
3.  **Risk Factors:** A strong negative correlation exists between **past failures** and final grades. Frequent weekend alcohol consumption also correlates with lower academic performance.
4.  **Demographics:** Students with mothers who have higher education levels consistently outperformed peers with less educated parents.

## 🛠️ Tech Stack
* **Tool:** Microsoft Power BI Desktop
* **Data Transformation:** Power Query (M Language) for appending datasets and creating conditional columns.
* **Analysis:** DAX for measures (Pass Rate, Average Grade, Risk Ratios).
* **Visuals:** Decomposition Tree, Ribbon Chart, Gauge Chart, Smart Narrative.

## ⚙️ How to Use
1.  Download the `Student Performance Analysis.pbix` file.
2.  Open it in **Power BI Desktop**.
3.  If the data does not load, go to **Transform Data > Data Source Settings** and point the CSV file paths to the location where you saved `student-mat.csv` and `student-por.csv` on your machine.
4.  Interact with the slicers to filter by School, Gender, or Subject.

## 📝 Data Source
The data used in this analysis is the "Student Performance Data Set" from the UCI Machine Learning Repository. It includes student grades, demographic, social, and school-related features.

---
*Created by Ruchir Agrawal*

*[LinkedIN](https://www.linkedin.com/in/ruchir-a-308240128/)*
