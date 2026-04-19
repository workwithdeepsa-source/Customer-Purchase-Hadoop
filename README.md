# 🛍️ Customer Purchase Analysis using Hadoop MapReduce

## 📌 Project Overview
This project demonstrates the use of Hadoop and MapReduce to analyze customer purchase data.  
The system processes transaction data stored in HDFS and calculates the number of purchases made by each customer.

---

## ⚙️ Technologies Used
- Ubuntu Operating System  
- Apache Hadoop (HDFS & MapReduce)  
- Java (JDK 11)  
- VirtualBox  
- SSH  

---

## 📂 Dataset
The dataset contains customer IDs where each line represents a single purchase:

C001  
C002  
C001  
C003  
C002  
C001  

---

## 🚀 Steps Performed

1. Created dataset (`purchase.txt`)
2. Uploaded dataset to HDFS:hdfs dfs -put purchase.txt /project
3. Executed MapReduce job:hadoop jar $HADOOP_HOME/share/hadoop/mapreduce/hadoop-mapreduce-examples-*.jar wordcount /project /output
4. Viewed output:hdfs dfs -cat /output/part-r-00000

---

## 🧠 MapReduce Working

- **Mapper:** Emits (CustomerID, 1) for each purchase  
- **Reducer:** Aggregates values to calculate total purchases per customer  

---

## 📊 Output

C001 3  
C002 2  
C003 1  

---

## 📸 Screenshots
Screenshots of HDFS operations, MapReduce execution, and output are included in the `screenshots` folder.

---

## 💡 Conclusion
This project demonstrates how Hadoop MapReduce can be used to process and analyze large datasets efficiently. It highlights the use of distributed computing for extracting meaningful insights from raw data.

---

## 🔮 Future Scope
- Customer segmentation  
- Recommendation systems  
- Integration with Apache Spark  
- Real-time analytics  

---