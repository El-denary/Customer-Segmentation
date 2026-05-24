# Customer Segmentation with KMeans Clustering

## Overview
This notebook segments mall customers into distinct groups based on their **Annual Income** and **Spending Score** using the KMeans clustering algorithm. The goal is to help businesses understand their customer base and target each segment more effectively.

## Dataset
**Mall_Customers.csv** — 200 customers with the following features:
- `Gender`
- `Age`
- `Annual Income (k$)`
- `Spending Score (1-100)`

## What the Notebook Does
1. **Data Loading & Cleaning** — Loads the dataset, checks for nulls, and drops the irrelevant `CustomerID` column
2. **Exploratory Data Analysis (EDA)** — Visualizes gender distribution, age distribution, spending score distribution, and income vs spending scatter plot
3. **KMeans Clustering** — Clusters customers using Annual Income and Spending Score as features
4. **Elbow Method** — Tests k from 2 to 10; the inertia curve confirms **k=5** as the optimal number of clusters
5. **Silhouette Score** — Validates cluster quality; k=5 produces a strong silhouette score
6. **Full-Feature Clustering** — Re-runs clustering using all 4 features (including Age and Gender) for a richer segmentation

## Key Results
- **5 distinct customer segments** identified, including:
  - High income, high spending (target VIP customers)
  - High income, low spending (potential to upsell)
  - Low income, high spending (budget-conscious but active buyers)
  - Average income, average spending (the general majority)
  - Low income, low spending (least engaged segment)
- Elbow method and silhouette scores both confirm k=5 is optimal

## Libraries Used
- `pandas`, `numpy` — data handling
- `matplotlib`, `seaborn` — visualization
- `scikit-learn` — StandardScaler, KMeans, silhouette_score

## How to Run
1. Install dependencies: `pip install pandas numpy matplotlib seaborn scikit-learn`
2. Place `Mall_Customers.csv` in the same directory
3. Run all cells top to bottom
