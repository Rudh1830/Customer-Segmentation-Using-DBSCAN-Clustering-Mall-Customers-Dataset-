# 🛍️ Customer Segmentation Using DBSCAN Clustering

## 📌 Overview
This project applies the **DBSCAN (Density-Based Spatial Clustering of Applications with Noise)** algorithm to the Mall Customers dataset to identify **natural customer segments** and **outliers** without predefining the number of clusters.

Unlike K-Means, DBSCAN can discover clusters of arbitrary shape and automatically detect noise points, making it useful for real-world customer data.

---

## 📂 Dataset
- Mall_Customers.csv
- Features used:
  - Annual Income
  - Spending Score
  - (optionally Age)

---

## ⚙️ Algorithm Used
### DBSCAN (Density-Based Clustering)
- Groups data based on density
- No need to specify number of clusters
- Identifies noise/outliers
- Works well with non-spherical clusters

---

## 🧪 Methodology
1. Load dataset
2. Feature selection
3. Standardization (important for DBSCAN)
4. Apply DBSCAN
5. Identify clusters and noise
6. Visualize customer segments

---

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib / Seaborn
- Jupyter Notebook / Kaggle

---

## 🚀 How to Run
from sklearn.cluster import DBSCAN
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)

dbscan = DBSCAN(eps=0.5, min_samples=5)
labels = dbscan.fit_predict(X_scaled)

---
📊 Results
---
Identified multiple customer clusters

Detected outlier customers (noise points)

Revealed natural customer groupings based on behavior

Improved understanding of customer segments

📈 Visualizations
---
Scatter plot of clusters

Noise points highlighted

Cluster-wise distribution of customers

---
# **Conclusion**

DBSCAN provides a powerful alternative to centroid-based clustering by identifying dense regions and outliers, making it ideal for real-world customer segmentation problems.

---
