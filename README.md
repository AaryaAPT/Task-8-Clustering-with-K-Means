Task 8 — K-Means Clustering

This project applies unsupervised learning using K-Means clustering with Python, using the Mall Customers dataset as an example.

📌 Steps Performed

Load Dataset — Mall Customers data from CSV

Select Features — Annual Income and Spending Score

Scale Features — StandardScaler to normalize values

Elbow Method — Visualize inertia vs K to guess optimal clusters

Silhouette Score — Quantitatively pick best K

Fit Final Model — Assign cluster labels

Cluster Profiling — Check mean values of each cluster

Visualization — PCA 2D scatter plot of clusters

📂 Files

kmeans_task8.py — Python code (step-by-step)

Mall_Customers.csv — Dataset (place in same folder)

▶️ How to Run
pip install pandas numpy scikit-learn matplotlib
python kmeans_task8.py

📊 Output

Elbow plot — Helps decide K visually

Silhouette scores — Best K based on score

Cluster means — Profile of each cluster

PCA scatter plot — 2D visualization of clusters
