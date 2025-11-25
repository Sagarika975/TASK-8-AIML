K-Means Clustering – Customer Segmentation

A simple and effective implementation of K-Means Clustering using the Mall Customers Dataset to identify customer segments based on spending behavior and annual income.

📁 Dataset

Mall Customers Dataset Download: https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial

Features used:

Annual Income (k$)

Spending Score (1–100)

🛠️ Tools & Libraries

Python

Pandas

Matplotlib

Scikit-learn

StandardScaler

KMeans

Silhouette Score

🎯 Project Objective

Apply K-Means for unsupervised clustering

Determine optimal number of clusters (K)

Visualize clusters in 2D

Evaluate clustering quality

📦 Installation pip install numpy pandas matplotlib scikit-learn

🚀 Steps Performed

Load dataset

Select numerical features

Scale data using StandardScaler

Use Elbow Method (K = 1 to 10)

Fit K-Means with optimal K

Compute Silhouette Score

Visualize final clusters

Results

Optimal K: 5

Silhouette Score: indicates good cluster separation

Clear segmentation based on spending behavior & income


How K-Means works

What is the Elbow Method

Limitations of K-Means

Role of initialization

Inertia meaning

Silhouette Score

Choosing K

Clustering vs Classification

📝 Conclusion

This project demonstrates customer segmentation using K-Means with proper evaluation using the Elbow method and Silhouette Score.
