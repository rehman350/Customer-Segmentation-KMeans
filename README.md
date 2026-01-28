# Customer Segmentation Using K-Means Clustering

## Project Overview

This project applies K Means clustering on a real world mall customers dataset to identify meaningful customer segments based on purchasing behavior. The objective is to group customers using unsupervised learning and evaluate cluster quality using multiple validation techniques.

---

## Objectives

- Perform Exploratory Data Analysis (EDA) to understand customer behavior.
- Apply feature preprocessing and scaling.
- Implement K-Means clustering with different values of K.
- Use Elbow Method and Silhouette Analysis to determine optimal clusters.
- Evaluate clustering performance using Silhouette Score and Davies–Bouldin Index.
- Interpret results for business decision making.

---

## Dataset Information

**Dataset:** Mall Customers Dataset  
**Source:** Kaggle  

### Features:
- CustomerID  
- Gender  
- Age  
- Annual Income (k$)  
- Spending Score (1–100)

For clustering, the following numerical features were selected:

- Age  
- Annual Income (k$)  
- Spending Score (1–100)

CustomerID was removed as it is only an identifier. Gender was excluded as K Means requires numerical inputs.

---

## Exploratory Data Analysis (EDA)

EDA was performed to understand data distribution and relationships:

- Dataset contains 200 customers with no missing values.
- Age ranges from 18 to 70 years.
- Annual Income varies widely from 15k$ to 137k$.
- Spending Score spans the full range (1–100), indicating diverse spending behavior.
- Scatter plots revealed visible groupings between income and spending.
- Correlation analysis showed weak relationships among selected features.
- Gender did not significantly separate customers.

### Key Decisions from EDA:
- Selected features: Age, Annual Income, Spending Score
- Dropped CustomerID
- Applied feature scaling before clustering

---

## Data Preprocessing

Since K-Means is distance-based, Standard Scaling was applied to normalize feature values.

This ensures:
- Equal contribution of all features
- No dominance by high range variables (e.g., income)

---

## Model Selection

### Elbow Method

WCSS was plotted for K = 1 to 10.  
A clear elbow appeared at **K = 5**, indicating diminishing returns beyond this point.

### Silhouette Analysis

Silhouette scores were computed for multiple K values.  
The highest score appeared at K = 6, while K = 5 showed a comparable value.

Final choice: **K = 5**, balancing simplicity and cluster quality.

---

## Final K-Means Clustering

K-Means was applied with **K = 5**, producing five customer segments based on income and spending behavior.

### Cluster Evaluation:

- **Silhouette Score:** 0.408  
- **Davies–Bouldin Index:** 0.889  

These results indicate reasonably well separated and compact clusters.

---

## Cluster Validation & Business Interpretation

### Which configuration performs better?

K = 5 performs best as it provides balanced separation and compactness, supported by both Elbow Method and Silhouette Analysis.

### Can a high silhouette score still lead to poor business interpretation?

Yes. Silhouette score measures mathematical separation, not business relevance. Clusters may be numerically distinct but may not represent actionable customer groups. Therefore, domain knowledge is essential for meaningful interpretation.

---

## Critical Analysis

### Limitation of K-Means

- Requires pre-defining K
- Sensitive to outliers
- Assumes spherical cluster shapes

### Alternative Algorithms

- **Hierarchical Clustering:** Does not require predefined K and provides dendrogram visualization.
- **DBSCAN:** Handles noise and identifies arbitrarily shaped clusters.

---

## Technologies Used

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  

---

## Project Structure

ML_Assignment_3/
│
├── Data/
│ ├── Mall_Customers.csv
│ └── scaled_data.csv
│
├── eda.ipynb
├── preprocessing.ipynb
├── clustering.ipynb
└── README.md


---

## Conclusion

This project demonstrates an end to end clustering pipeline including EDA, preprocessing, model selection, evaluation, and interpretation. K-Means successfully identified meaningful customer segments that can support targeted marketing strategies and business decision making.

---

## Author

Abdul Rehman  
Machine Learning Student