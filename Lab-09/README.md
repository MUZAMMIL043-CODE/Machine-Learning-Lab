# Lab 09 — K-Means Clustering

**Student:** Muhammad Muzammil
**Class:** BSDS-VI-A (M)
**Instructor:** Hassan Raza

## Track
Track A — Wholesale Customers

## Key Decisions
- Preprocessing: log1p + StandardScaler (skewness 2.6–11.2)
- K = 3 (silhouette peak at 2–3, bootstrap ARI 0.795)
- Segments: Retail stockists (~80), Big all-rounders (~147), Fresh caterers (~213)

## Files
- `ML_Lab09_Notebook_Student.ipynb` — notebook with outputs
- `Lab09_Report_YourName.pdf` — written report
- Datasets: wholesale_customers.csv, Mall_Customers.csv, pima_diabetes.csv

## Level-up
- Agglomerative ARI 0.449, GMM ARI 0.346 vs K-Means
- DBSCAN eps=0.9 flagged 56.4% noise (eps too tight — honest limitation)
- MiniBatchKMeans 0.030s vs KMeans 0.039s
