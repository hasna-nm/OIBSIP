# Customer Segmentation Analysis

## Project Overview

This project focuses on segmenting e-commerce customers based on their purchasing behaviour using RFM (Recency, Frequency and Monetary) Analysis and K-Means Clustering.

The main objective is to identify different customer groups, understand their purchasing patterns and provide business recommendations to improve customer relationships and marketing strategies.

## Objectives

- Understand customer purchasing behaviour.
- Perform Recency, Frequency and Monetary (RFM) analysis.
- Apply data cleaning and preprocessing.
- Standardize RFM values using StandardScaler.
- Determine the optimal number of clusters using the Elbow Method.
- Apply K-Means clustering for customer segmentation.
- Analyze customer groups and provide business recommendations.

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

1. Dataset Loading and Exploration
2. Data Cleaning and Preprocessing
3. RFM Analysis
4. Log Transformation and Feature Scaling
5. Optimal Cluster Selection using Elbow Method
6. K-Means Clustering
7. Silhouette Score Evaluation
8. Customer Segmentation Visualization
9. Findings and Business Recommendations

## Dataset

The project uses the Online Retail dataset from the UCI Machine Learning Repository.

- **Dataset Source:** [Download Online Retail Dataset](https://archive.ics.uci.edu/dataset/352/online+retail)
- The dataset contains customer IDs, invoice dates, quantities, unit prices and transaction details.

Note: The dataset is not included in this repository due to its large file size. Please download it from the original source.
## Visualizations

### 1. RFM Distribution

<img width="4470" height="1166" alt="rfm_distribution" src="https://github.com/user-attachments/assets/df35f139-bd77-4189-b36d-7a0c72856cf1" />


### 2. Elbow Method

<img width="2113" height="1407" alt="elbow_method" src="https://github.com/user-attachments/assets/24828cae-7f56-48ec-aedd-af983b166400" />


### 3. Customer Segmentation

<img width="2399" height="1638" alt="customer_segmentation (1)" src="https://github.com/user-attachments/assets/15810910-a444-4e5e-9a19-69e7a2c1c379" />

### 4. RFM Comparison Across Customer Clusters

<img width="3570" height="1765" alt="cluster_comparison" src="https://github.com/user-attachments/assets/025454b2-2f4a-44ea-977f-bb653d400d8d" />

## Customer Segmentation Results

A total of **4,338 customers** were divided into four clusters using the K-Means algorithm.

| Cluster | Recency | Frequency | Monetary | Customer Count |
|:---:|---:|---:|---:|---:|
| 0 | 12.17 | 13.75 | 8,088.02 | 713 |
| 1 | 181.51 | 1.32 | 341.00 | 1,622 |
| 2 | 17.70 | 2.19 | 557.32 | 837 |
| 3 | 71.64 | 4.08 | 1,801.78 | 1,166 |

**Silhouette Score:** 0.3375

**Number of Clusters:** 4

## Findings

1. **Customer Segmentation:** A total of 4,338 customers were successfully grouped into four different clusters based on their Recency, Frequency and Monetary values.

2. **High-Value Customers – Cluster 0:** This cluster contains 713 customers with the highest average monetary value of 8,088.02 and the highest purchase frequency of 13.75. Their low average Recency of 12.17 indicates recent purchasing activity. These are the most valuable customers.

3. **At-Risk Customers – Cluster 1:** This is the largest cluster, containing 1,622 customers. It has the highest average Recency of 181.51, the lowest purchase frequency of 1.32 and the lowest monetary value of 341.00. This indicates low engagement and a need for customer reactivation.

4. **Recent Low-Value Customers – Cluster 2:** This cluster contains 837 customers with an average Recency of 17.70, Frequency of 2.19 and Monetary value of 557.32. These customers have purchased recently but show relatively low purchasing frequency and spending.

5. **Regular Customers – Cluster 3:** This cluster contains 1,166 customers with an average Frequency of 4.08 and Monetary value of 1,801.78. Their average Recency of 71.64 indicates moderate purchasing activity and spending.

6. **Model Evaluation:** The Elbow Method supported using four clusters as a reasonable choice. The Silhouette Score of 0.3375 indicates some separation between customer groups, although some overlap may remain.

## Recommendations

1. **Reward High-Value Customers:** Provide loyalty rewards, exclusive discounts and special benefits to Cluster 0 customers to maintain their loyalty and encourage repeat purchases.

2. **Re-engage At-Risk Customers:** Focus on Cluster 1 by sending personalized emails, special discounts and promotional offers to encourage customers to return.

3. **Increase Purchase Frequency:** Target Cluster 2 with product recommendations, bundle offers and limited-time promotions to encourage more frequent purchases.

4. **Improve Customer Retention:** Provide loyalty programs and personalized offers to Cluster 3 to strengthen customer relationships and encourage repeat purchases.

5. **Targeted Marketing Strategies:** Develop separate marketing campaigns for each customer segment based on purchasing behaviour, spending patterns and customer activity.

## Conclusion

This Customer Segmentation Analysis project helped me understand how businesses can use customer transaction data to identify different customer groups.

By applying RFM analysis and K-Means clustering, I identified four customer segments with different purchasing behaviours. The analysis highlighted high-value customers, at-risk customers, recent low-value customers and regular customers.

This project improved my practical knowledge of Python, data cleaning, data preprocessing, feature scaling, machine learning and data visualization. The findings can help businesses develop targeted marketing strategies, improve customer retention and make better data-driven decisions.
