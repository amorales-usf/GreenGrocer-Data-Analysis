
# 🥬 GreenGrocer Business Analytics

A comprehensive business analytics project using **Python**, **Pandas**, and **Matplotlib** to analyze retail performance, customer behavior, and operational efficiency for a fictional grocery chain.

---

## 📌 Project Overview

This project simulates a real-world analytics workflow for **GreenGrocer**, a multi-location grocery retailer. It applies:

* Descriptive analytics (what happened)
* Diagnostic analytics (why it happened)
* Predictive analytics (what might happen)
* Prescriptive insights (what to do next)

The goal is to transform raw data into actionable business insights.

---

## 🗂️ Dataset Description

The project generates synthetic datasets for:

### 🏬 Store Data (`store_df`)

* Store location, size, staffing, years open, and marketing spend

### 💰 Sales Data (`sales_df`)

* Daily sales across:

  * Stores
  * Departments (Produce, Dairy, Bakery, etc.)
  * Categories
* Includes profit and profit margins

### 👥 Customer Data (`customer_df`)

* Demographics (age, gender, income)
* Segments (e.g., Family Shopper, Gourmet Cook)
* Spending behavior and loyalty tiers

### ⚙️ Operational Data (`operational_df`)

* Performance metrics:

  * Sales per square foot
  * Sales per staff
  * Inventory turnover
  * Customer satisfaction

---

## ⚙️ Features & Analysis

### 🔍 1. Descriptive Analytics

* Total sales and profit
* Average profit margin
* Sales breakdown by store and department
* Customer segment analysis

### 🔗 2. Diagnostic Analytics

* Correlation analysis between store features and performance
* Store efficiency comparisons
* Seasonal sales trends (monthly & day-of-week)

### 📈 3. Predictive Analytics

* Linear regression model to predict store sales
* Department-level sales trend forecasting

### 💡 4. Business Insights

* Identification of:

  * Top-performing store-department combinations
  * Underperforming areas
* Opportunity scoring by store

### 📊 5. Data Visualization

* Bar charts (store & department performance)
* Time series plots (monthly sales)
* Correlation heatmap
* Scatter plot (actual vs predicted sales)
* Trend analysis charts

---

## 🧠 Key Insights

* High-performing stores (e.g., Miami, Tampa) drive the majority of revenue
* **Prepared Foods** and **Produce** deliver strong margins
* Customer segments significantly influence spending behavior
* Sales increase during:

  * Summer months
  * December holidays
  * Weekends
* Store efficiency varies widely based on staffing and size

---

## 🚀 Recommendations

* Increase marketing investment in top-performing locations
* Expand high-margin departments (Prepared Foods)
* Target high-value customer segments with personalized offers
* Optimize staffing and operations in underperforming stores
* Align inventory and staffing with seasonal demand patterns

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* SciPy

---

## ▶️ How to Run

1. Install dependencies:

   ```bash
   pip install pandas numpy matplotlib scikit-learn scipy
   ```

2. Run the script:

   ```bash
   python greengrocer_analysis.py
   ```

3. The program will:

   * Generate datasets
   * Perform analysis
   * Display visualizations
   * Print an executive summary

---

## 📊 Output

* Console-based analytics report
* Multiple data visualizations
* Executive summary with business recommendations

---

## 📁 Project Structure

```
greengrocer-analysis/
│
├── greengrocer_analysis.py   # Main script
├── README.md                 # Project documentation
```

---

## 🎯 Learning Outcomes

* Data analysis with Pandas
* Data visualization with Matplotlib
* Business analytics frameworks
* Regression modeling
* Turning data into actionable insights

---

## 📌 Notes

* All data is **synthetically generated** for educational purposes
* No external datasets are required

