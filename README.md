# 📊 Sales Data Analysis Project

## 📌 Objective

The goal of this project is to analyze sales data to identify trends, top-performing categories, and regional performance, and to extract meaningful business insights.

---

## 🛠 Tools & Technologies

* Python (Pandas, Matplotlib)
* SQL (SQLite)
* Jupyter Notebook

---

## 📂 Dataset Overview

The dataset contains information about:

* Orders
* Sales
* Product categories
* Regions

⚠️ **Note:** Around 60% of the `Order Date` values were missing. Time-based analysis was performed only on valid records.

---

## 🔍 Data Cleaning

* Handled missing values in `Order Date`
* Filtered dataset for time-based analysis
* Converted date columns into proper datetime format

---

## 📊 Key Analysis

### 1. Year-wise Sales Trend

* Analyzed total sales across different years

### 2. Monthly Sales Trend by Category

* Identified seasonal patterns
* Compared category performance over time

### 3. Region-wise Performance

* Evaluated which regions generate the highest sales

### 4. Category-wise Sales

* Compared overall performance of product categories

### 5. Top-performing Products

* Identified products contributing most to revenue

---

## 📈 Key Insights

* The **West region** generates the highest sales, indicating strong regional demand.
* **Technology** is the leading category but shows high volatility with sharp spikes.
* **Furniture** sales fluctuate, suggesting inconsistent demand.
* **Office Supplies** show stable but relatively lower sales.
* A major spike in Technology sales suggests bulk orders or anomalies.

---

## 📉 Limitations

* Missing `Order Date` values reduced the dataset available for time-based analysis.
* No profit or discount data available, limiting deeper business insights.

---

## 📌 Conclusion

This analysis highlights key revenue drivers, seasonal trends, and regional performance. The findings can help in understanding customer demand patterns and improving business decision-making.

---

## 🚀 Future Improvements

* Add profit-based analysis (if data available)
* Build an interactive dashboard using Power BI or Tableau
* Perform customer segmentation analysis
