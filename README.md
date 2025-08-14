# Project Performance Tracker 📊

## 📌 Project Overview
This project is a **Python-based data processing and performance tracking system** for employees and their associated projects. It demonstrates **data cleaning, transformation, business logic application, and analysis** using **Pandas**.

The notebook walks through a series of tasks that progressively clean and enhance datasets, integrate multiple sources, and apply business rules to generate meaningful outputs such as **bonus calculation**, **designation updates**, **project cost summaries**, and **conditional filtering**.

---

## 🎯 Objectives
- Create and manage **employee, seniority, and project datasets**.
- Clean and preprocess missing data (e.g., filling NaN project costs with running averages).
- Split and reformat employee names while removing unnecessary columns.
- Integrate multiple datasets to produce a **Final** performance-tracking file.
- Apply business logic to adjust designation levels based on project outcomes.
- Calculate performance-based bonuses for completed projects.
- Filter, group, and summarize data for reporting purposes.

---

## 🛠 Tools & Libraries Used
- **Python** – Core programming language.
- **Pandas** – Data cleaning, manipulation, and aggregation.
- **NumPy** – Handling numerical data and NaN values.
- **CSV Files** – Storing and retrieving intermediate results.

---

## 📊 Key Features & Logic Implemented
1. **Data Creation** – Generated initial datasets for Employees, Seniority Levels, and Projects.
2. **Data Cleaning** – Filled missing project costs using a running average method.
3. **Name Formatting** – Split employee names into first and last names, added gender-based prefixes.
4. **Designation Adjustments** –  
   - Demoted employees for failed projects.  
   - Removed employees with a designation level above 4.  
   - Promoted employees over age 29.  
5. **Performance Bonuses** – Calculated a 5% bonus for completed projects.
6. **Aggregated Reporting** – Generated a total project cost per employee report.
7. **Conditional Filtering** – Retrieved employees whose city names contain the letter "o".

---

## 📂 File Outputs
- **Employee.csv** – Processed employee details with updated formatting.
- **Seniority.csv** – Seniority levels linked to employees.
- **Project.csv** – Cleaned project data with missing costs filled.
- **Final.csv** – Fully integrated dataset after applying all business rules.
- **TotalProjCost.csv** – Aggregated total project costs by employee.
   <img width="1299" height="808" alt="Screenshot 2025-08-12 181706" src="https://github.com/user-attachments/assets/65818e88-4d7b-4893-aeb3-1029ca034621" />
