automobile-analysis-hive/
│
├── data/
│   └── automobiles.csv
│
├── hive_queries/
│   ├── create_table.hql
│   ├── analysis_queries.hql
│   └── insights_queries.hql
│
├── docs/
│   └── automobile_report.pdf
│
├── README.md
└── requirements.txt
# 🚗 Automobile Data Analysis using Apache Hive

## 📖 Project Overview
This project demonstrates how to perform **big data analytics** on an automobile dataset using **Apache Hive** in a **Hadoop (Cloudera)** environment.  
It explores how Hive’s SQL-like querying can be leveraged to extract key automotive insights such as company performance, fuel efficiency, pricing trends, and market distribution.

---

## 📊 Objectives
- Import and store structured CSV automobile data into Hive tables.
- Perform analytical queries to extract meaningful business insights.
- Visualize automotive trends like:
  - Most popular manufacturers
  - Average car price by company/fuel type
  - Horsepower vs. mileage correlation
  - Price variations across engine sizes

---

## 🧰 Technologies Used
- **Apache Hive**
- **Hadoop (Cloudera)**
- **HiveQL (SQL-like language)**
- **HDFS**
- **CSV ingestion**

---

## ⚙️ Steps Performed
1. Created a Hive database and defined table schema for the automobile dataset.  
2. Loaded `automobiles.csv` data from local/HDFS into the Hive table.  
3. Executed analytical queries such as:
   - `SELECT COUNT(*)` → total records.
   - `GROUP BY` → fuel type, company, and body style analysis.
   - `AVG()` and `MAX()` → price and performance metrics.
   - `ORDER BY` and `LIMIT` → top car brands and models.

---

## 💡 Key Insights
- Identified **Top 5 manufacturers** by model count.  
- Found **pricing variations across fuel types**.  
- Observed **relationship between engine power and fuel efficiency**.  
- Highlighted **dominant body styles and market share**.

---

## 🏁 Conclusion
This project showcases how **Apache Hive** can handle large-scale automobile data for **business intelligence and analytics**.  
It reflects a real-world workflow for **data ingestion, querying, and trend visualization** on distributed systems.

---

## 📂 Folder Structure


---

## 👨‍💻 Author
**Shivam Gogia**  
Big Data & Analytics Enthusiast  
📧 [shivamgogia732@gmail.com]  
🔗 [www.linkedin.com/in/shivam-gogia]  

---

## 🏷️ Tags
`#BigData` `#ApacheHive` `#Hadoop` `#HiveQL` `#DataAnalytics` `#Cloudera` `#AutomobileInsights`

