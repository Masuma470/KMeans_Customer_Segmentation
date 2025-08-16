Customer Segmentation Using K-Means Clustering
Project Overview

This project demonstrates customer segmentation using the K-Means clustering algorithm. The goal is to group customers based on their Age, Annual Income, and Spending Score, which can help businesses target marketing strategies effectively.

Dataset

The dataset contains the following columns:

Age: Customer’s age

Annual Income (k$): Customer’s annual income in thousand dollars

Spending Score (1-100): A score assigned based on customer behavior and spending patterns

Approach

Data Preprocessing

Checked for missing values and outliers

Selected relevant features for clustering

K-Means Clustering

Used Elbow Method to determine the optimal number of clusters

Fitted K-Means with the selected number of clusters

Assigned cluster labels to each customer

Cluster Profiling

Calculated the average Age, Annual Income, and Spending Score for each cluster

Interpreted clusters to identify different customer segments

Cluster Profiles
Cluster	Age	Income (k$)	Spending Score
0	42.72	55.30	49.52
1	32.69	86.54	82.13
2	25.27	25.73	79.36
3	41.11	88.20	17.11
4	45.22	26.30	20.91

Insights:

Cluster 0: Moderate age and income, medium spending

Cluster 1: Younger, high income, high spending

Cluster 2: Young, low income, high spending

Cluster 3: Middle-aged, high income, low spending

Cluster 4: Older, low income, low spending

Visualizations

Scatter plots of clusters for Age vs. Spending Score, Income vs. Spending Score

Pair plots to observe feature distribution across clusters

(Include screenshots of your plots in the repository for reference)

Next Steps

Experiment with different numbers of clusters and compare results using Elbow Method or Silhouette Score

Apply other clustering algorithms such as Hierarchical Clustering or DBSCAN for comparison

Use insights from clusters for targeted marketing campaigns

How to Run

1. Clone the repository:

git clone <repository-url>


2. Install required packages:

pip install pandas numpy matplotlib seaborn scikit-learn


3. Run the Jupyter notebook:

jupyter notebook kmeans_clustering.ipynb

Author

Syeda Masuma Fatima