# Customer Segmentation with Unsupervised Learning

K-means clustering used to segment retail customers by income and spending behaviour, framed as a case study for **Synclair International**, a fictional electronics retailer, so the analysis reads like a real business engagement.

![Customer Segments — K-Means Clustering](customer_segments.png)

## Key Findings

- **5 distinct customer segments** identified from income x spending behaviour, using K-means with the optimal cluster count (k = 5) selected via the elbow method.
- Clustering quality validated with a **silhouette score of 0.36**.
- Segments range from **high-income/high-spend "premium" customers** (prime targets for loyalty programs) to **high-income/low-spend customers** who may be under-engaged and worth a targeted re-activation campaign.

## Project Overview

The goal is to group customers into meaningful segments using demographic and spending data, so a retailer can run targeted marketing campaigns, personalize product recommendations, and design segment-specific pricing and loyalty programs instead of a one-size-fits-all approach.

## Methodology

1. **Data cleaning & preprocessing** — fix mislabeled columns, encode categorical fields, scale features.
2. **Exploratory data analysis** — univariate and bivariate analysis of age, income, and spending score.
3. **Clustering** — K-means, with the elbow method (WCSS) used to select the optimal number of clusters (**k = 5**), validated with a silhouette score.
4. **Interpretation** — profile each cluster (e.g. high income/high spend, high income/low spend) into actionable customer personas.
5. **Business recommendations** — translate each segment into a targeted marketing or retention strategy.

## Tech Stack

- Python
- pandas, NumPy
- scikit-learn (`KMeans`, `LabelEncoder`, `MinMaxScaler`, `silhouette_score`)
- Matplotlib, Seaborn

## Repository Structure

```
.
├── Customer Segmentation Project.ipynb # Full analysis: EDA → clustering → interpretation
├── customer_segments.png               # Cluster visualization used in this README
└── README.md
```

## Getting Started

The notebook expects a `Customers.csv` file (the classic Mall Customer dataset: `CustomerID`, `Gender`, `Age`, `Annual Income (k$)`, `Spending Score`) in the same folder. **That file isn't included in this repo** — add it before running, e.g. from [Kaggle's Mall Customer Segmentation dataset](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python), or point the `pd.read_csv(...)` call to your own copy.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy
jupyter notebook "Customer Segmentation Project.ipynb"
```

## Results

Five customer segments were identified based on income and spending score, ranging from high-income/high-spend ("premium" customers, ideal for loyalty programs) to high-income/low-spend customers who may be under-engaged and worth targeted re-activation campaigns. Full cluster-by-cluster interpretation and the elbow/silhouette diagnostics are in the notebook.

## Author

**Ezekiel Ebuetse**, Data Scientist — [GitHub](https://github.com/datawithezekiel) · [LinkedIn](https://linkedin.com/in/ezekiel-ebuetse) · [Portfolio](https://ezekielebuetse.com)
