# Customer Segmentation Analysis (RFM and K-Means)

**Intern:** Salamatu Adams
**Track:** Data Analytics
**Task:** Level 1, Task 2: Customer Segmentation Analysis
**Internship:** Oasis Infobyte (OIBSIP)

## Project Overview
This project segments an online retailer's customers into distinct groups based on purchasing behaviour, using RFM analysis (Recency, Frequency, Monetary) and K-Means clustering. The segments support targeted marketing strategies.

## Dataset
Online Retail dataset (UCI Machine Learning Repository): https://archive.ics.uci.edu/dataset/352/online-retail

It contains 541,909 transactions from a UK-based online retailer between December 2010 and December 2011.

## Tools Used
Python, pandas, NumPy, scikit-learn (KMeans, StandardScaler), matplotlib, seaborn, Jupyter Notebook

## What the Notebook Covers
- Data loading, inspection and cleaning (missing customer IDs, cancelled orders, invalid quantities and prices, duplicates)
- Descriptive statistics: average purchase value, purchase frequency and customer lifetime value
- Feature selection with RFM analysis
- Data standardisation with StandardScaler
- K-Means clustering with the Elbow Method to choose K
- Cluster visualisation with scatter plots (Recency vs Monetary, Frequency vs Monetary)
- Cluster profiling and a bar chart of customers per segment
- Marketing recommendations for each segment

## Key Results
After cleaning, the data covers **4,338 customers**, **18,532 orders** and about £8.89 million in revenue.
- Average purchase value: about £479.56
- Purchase frequency: about 4.27 orders per customer
- Customer lifetime value: about £2,048.69

K-Means with K = 4 produced these segments:

| Segment | Customers | Avg Recency (days) | Avg Frequency | Avg Monetary (£) |
|---|---|---|---|---|
| Champions | 713 | 12.2 | 13.8 | 8,088 |
| Loyal Regulars | 1,166 | 71.6 | 4.1 | 1,802 |
| New / Recent Customers | 837 | 17.7 | 2.2 | 557 |
| Lapsed Customers | 1,622 | 181.5 | 1.3 | 341 |

## Main Insight
Revenue is highly concentrated: Champions are only 16% of customers but bring in most of the revenue. 

The largest segment (Lapsed Customers, 37%) contributes little, so retention and win-back campaigns should be targeted differently by segment.
