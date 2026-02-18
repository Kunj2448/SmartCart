# 🛒 SmartCart Customer Segmentation using Machine Learning

## 📌 Project Overview
This project performs **customer segmentation** on SmartCart customer data using **PCA and Agglomerative Clustering**.  
The goal is to identify different customer groups and provide business insights for targeted marketing.

---

## 🎯 Problem Statement
Businesses often treat all customers the same, which reduces marketing efficiency.  
This project aims to:

- Segment customers based on spending behavior and demographics  
- Identify high-value and low-engagement customers  
- Suggest personalized marketing strategies  

---

## 📂 Dataset
Dataset: `smartcart_customers.csv`

It includes customer information such as:

- Income  
- Year of Birth  
- Purchase amounts  
- Marital Status  
- Education  
- Recency  
- Campaign Response  

---

## ⚙️ Steps Performed

### 1️⃣ Data Preprocessing
- Filled missing values in **Income** using median
- Removed irrelevant columns
- Removed outliers in Age and Income

### 2️⃣ Feature Engineering
Created new features:
- `Age`
- `Customer_Tenure_Days`
- `Total_Spending`
- `Total_Children`
- Simplified Education & Marital Status

### 3️⃣ Encoding & Scaling
- OneHot Encoding for categorical features
- StandardScaler for normalization

### 4️⃣ Dimensionality Reduction
Used **PCA** to reduce noise and improve clustering performance.

### 5️⃣ Clustering
- Used **Elbow Method** and **Silhouette Score** to select optimal clusters
- Compared **KMeans** and **Agglomerative Clustering**
- Selected Agglomerative due to better silhouette score

---

## 📊 Results – Customer Clusters

### 🔹 Cluster 0 – Low Income Families
- Low income, low spending
- More children
- Mostly offline shopping  
👉 Budget customers

---

### 🔹 Cluster 1 – High Income Heavy Shoppers
- High income, very high spending
- Active across all channels  
👉 Premium customers

---

### 🔹 Cluster 2 – Low Engagement Customers
- Low income, very low spending
- Mostly single  
👉 Low-value customers

---

### 🔹 Cluster 3 – High Income Online Buyers
- High income, high spending
- Prefer web/catalog shopping  
👉 Digital high-value customers

---

## 📈 Business Insights

- Target **Cluster 1 & 3** with premium offers and loyalty programs  
- Give **discount campaigns** to Cluster 0  
- Run **re-engagement campaigns** for Cluster 2  
- Focus online marketing on Cluster 3  

This segmentation can help increase revenue and marketing efficiency.

---

## 🛠️ Tech Stack
- Python
- Pandas
- Seaborn & Matplotlib
- Scikit-learn
- PCA
- Agglomerative Clustering

---

## 📷 Sample Visualizations
- PCA Cluster Plot
- Income vs Spending Scatter Plot
- Cluster Summary Table

---

## ✅ Conclusion
Using machine learning clustering techniques, we identified **4 meaningful customer personas** that can help SmartCart optimize marketing strategy and improve customer engagement.

---

## 🚀 Future Improvements
- Streamlit dashboard for live prediction
- Try DBSCAN clustering
- Deploy model for real-time customer segmentation
- Use ML models for spending prediction

---

## 👨‍💻 Author
**Kunj Vaghani**  
B.E. IT Student – LD College of Engineering  
Interested in Data Science & AI/ML

---

⭐ If you like this project, give it a star on GitHub!

