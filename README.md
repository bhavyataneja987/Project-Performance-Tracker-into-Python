# 📊 Performance Tracker - Python Project

## 🚀 Project Overview
The **Performance Tracker** is a Python-based analytical project designed to monitor, analyze, and visualize performance metrics over a given period.  
It leverages **data analysis techniques** to identify trends, highlight top/bottom performers, and present actionable insights in a clear and structured format.

The project is built using **Python**, focusing on **data cleaning, transformation, and visualization**.

---

## 🎯 Project Objectives
- Track and measure performance over time.
- Identify key improvement areas based on historical data.
- Present insights using visualizations for better decision-making.
- Automate reporting for faster analysis.

---

## 🛠 Tech Stack
**Languages & Tools**
- 🐍 Python
- 📓 Jupyter Notebook
- 📦 Pandas, NumPy
- 📊 Matplotlib, Seaborn
- 🗄 CSV/Excel Data Handling
- 🐍 Anaconda (Environment Management)

---

## 📂 Dataset

<img width="970" height="682" alt="Screenshot 2025-08-12 184935" src="https://github.com/user-attachments/assets/e8b63870-6407-41c5-9029-11f37f9ed099" />

---

## 📌 Tasks Performed

### 1️⃣ **Data Collection & Loading**
- Imported raw CSV/Excel data into Jupyter Notebook using `pandas`.
- Checked for missing and duplicate values.

### 2️⃣ **Data Cleaning**
- Removed duplicates.
- Filled or dropped missing values.
- Converted date columns to `datetime` format.
- Standardized column names.

### 3️⃣ **Data Transformation**
- Created new calculated fields like **Performance %**:
  ```python
  df['Performance %'] = (df['Achieved'] / df['Target']) * 100
