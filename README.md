# Customer Segmentation using K-Means Clustering

Grouping mall customers into segments based on their annual income and spending behavior, using K-Means clustering in Python.

## Problem

A business can't treat all customers the same way. This project finds natural groups of customers so that marketing and offers can be matched to each group.

## Dataset

**Mall Customers dataset** (200 customers, 5 columns): `CustomerID`, `Gender`, `Age`, `Annual Income (k$)`, `Spending Score (1-100)`. There are no missing values. The dataset is available on Kaggle as "Mall Customer Segmentation Data".

## Approach

1. Loaded the data with Pandas and checked its shape, data types and missing values.
2. Selected two features for clustering: **Annual Income** and **Spending Score**.
3. Used the **elbow method** (WCSS for K = 1 to 10) to choose the number of clusters.
4. Trained a **K-Means** model (`k-means++` initialization) with **K = 5**.
5. Visualized the 5 customer groups and their centroids on a scatter plot.

## Results

The model found **5 customer segments** based on income and spending score. Typical segments for this kind of data are:

- High income, high spending
- High income, low spending
- Average income, average spending
- Low income, high spending
- Low income, low spending

## Tools

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

## How to run

1. Clone the repo or download the files.
2. Keep `Mall_Customers.csv` in the same folder as the notebook.
3. In the notebook, set the file path to `pd.read_csv('Mall_Customers.csv')`.
4. Install the libraries: `pip install numpy pandas matplotlib seaborn scikit-learn`
5. Open `customer_segmentation_kmeans.ipynb` in Jupyter Notebook or Google Colab and run all cells.

## Files

- `customer_segmentation_kmeans.ipynb`: full analysis and code
- `Mall_Customers.csv`: dataset

## What I learned

- Preparing and exploring a dataset before modeling
- Choosing K with the elbow method
- Turning clustering results into customer segments a business can act on
