# SmartCart Segmentation System

## Overview
A machine learning project that groups customers into segments based on their profile and buying behaviour.

## Dataset
2,240 customer records with 22 columns, including income, education, marital status, spending and purchase channels. The dataset is not included in this repository.

## Tools Used
Python, Jupyter, pandas, Matplotlib, Seaborn, scikit-learn, kneed

## Steps
1. Filled missing income values with the median
2. Created new features: age, customer tenure, total spending, total children and living status
3. Removed outliers in age and income
4. Encoded categorical columns and scaled the data
5. Reduced the data to 3 components using PCA
6. Studied the number of clusters with the elbow method and silhouette score
7. Applied K-Means and Agglomerative Clustering with 4 clusters

## Results
Customers were grouped into 4 segments, compared by income, spending, family size and buying habits. See the notebook for the charts and cluster summary.

## How to Run
1. Place `smartcart_customers.csv` in the project folder.
2. Run `pip install -r requirements.txt`
3. Open `smartcart.ipynb` and run all cells.