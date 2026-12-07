# 📊 App User Behavior Segmentation

## Project Overview

The **App User Behavior Segmentation** project aims to identify different groups of mobile application users based on their usage patterns, engagement levels, activity, and churn risk.

The project uses Exploratory Data Analysis (EDA), Feature Engineering, Feature Selection, Standard Scaling, and K-Means Clustering to segment 50,000 users into four meaningful customer groups.


## 🎯 Project Objectives

- Understand application user behaviour and usage patterns.
- Perform data cleaning and exploratory data analysis.
- Engineer meaningful behavioural features.
- Select relevant features for customer segmentation.
- Apply K-Means clustering to identify user segments.
- Analyze customer engagement and churn risk.
- Visualize clusters using Principal Component Analysis (PCA).
- Validate clustering performance and stability.
- Provide actionable business recommendations for each customer segment.


## 📊 Dataset Information

| Description | Details |
|---|---|
| Total Records | 50,000 users |
| Cleaned Dataset | 29 columns |
| Engineered Dataset | 34 columns |
| Final Clustering Features | 7 |
| Number of Clusters | 4 |
| Clustering Algorithm | K-Means |

## ⚙️ Project Workflow

### 1. Data Understanding
- Understand dataset structure, dimensions, and data types.
- Identify numerical and categorical features.
- Analyze the distribution of user attributes.

### 2. Data Cleaning
- Handle missing values.
- Identify and remove duplicate records.
- Check data consistency.
- Perform necessary transformations.

### 3. Exploratory Data Analysis (EDA)
- Univariate analysis.
- Bivariate analysis.
- Numerical feature distributions.
- Correlation analysis.
- Outlier investigation.

### 4. Feature Engineering

Created additional behavioural features:

- `usage_intensity`
- `browsing_activity`
- `interaction_frequency`
- `app_inactivity`
- `app_experience_issues`

### 5. Feature Selection

The final K-Means model uses seven behavioural features:

1. `sessions_per_week`
2. `avg_session_duration_min`
3. `daily_active_minutes`
4. `days_since_last_login`
5. `feature_clicks_per_session`
6. `engagement_score`
7. `churn_risk_score`

### 6. Feature Scaling

StandardScaler was applied to standardize the selected numerical features before clustering.

### 7. K-Means Clustering

- Algorithm: K-Means
- Number of clusters: 4
- Number of features: 7
- Number of users: 50,000

### 8. PCA Visualization

Principal Component Analysis (PCA) was used to reduce the seven-dimensional feature space into two principal components for visualization.

The first two components explain approximately 28.93% of the total variance.

### 9. Cluster Profiling

Four customer segments were identified:

| Cluster | Customer Segment | Percentage |
|---|---|---:|
| 0 | High Engagement Users | 14.25% |
| 1 | Moderate Engagement Users | 32.33% |
| 2 | Low Engagement / At-Risk Users | 26.74% |
| 3 | Occasional Users | 26.67% |

### 10. Categorical Analysis

Analyzed six categorical features:

- Gender
- Country
- Device Type
- App Version
- Subscription Type
- Marketing Source

Chi-square tests were performed to investigate associations between categorical features and cluster membership.

No statistically significant associations were observed at the 0.05 significance level.

### 11. Model Validation

The final clustering model was evaluated using:

| Evaluation Metric | Result |
|---|---:|
| Silhouette Score | 0.1025 |
| Davies-Bouldin Index | 2.1990 |
| Calinski-Harabasz Score | 5109.9121 |
| Mean ARI | 0.9636 |
| ARI Standard Deviation | 0.0103 |

The ARI results indicate high consistency across different random seeds. The relatively low Silhouette Score indicates that some overlap exists between the clusters.

## 💡 Business Insights and Recommendations

### Cluster 0 – High Engagement Users
- Users demonstrate longer average session durations.
- Average session duration: 29.62 minutes.
- Recommended strategy: Loyalty rewards, premium features, and personalized experiences.

### Cluster 1 – Moderate Engagement Users
- Largest customer segment.
- Lowest average churn risk score: 0.20.
- Recommended strategy: Encourage deeper product exploration and feature discovery.

### Cluster 2 – Low Engagement / At-Risk Users
- Highest average inactivity period: 34.56 days.
- Churn risk score: 0.68.
- Recommended strategy: Targeted reactivation campaigns, reminders, and feedback collection.

### Cluster 3 – Occasional Users
- Average inactivity period: 10 days.
- Highest churn risk score: 0.70.
- Recommended strategy: Investigate churn risk despite recent activity and introduce personalized engagement campaigns.


## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Exploratory visualization |
| Plotly | Interactive charts |
| Scikit-learn | Feature scaling, PCA and K-Means |
| SciPy | Statistical testing |
| MySQL | Database management, where used in the project |
| Jupyter Notebook | Development and experimentation |


## 🔮 Future Enhancements

- Implement DBSCAN and Hierarchical Clustering for additional segmentation experiments.
- Improve cluster separation through further feature experimentation.
- Develop user-level churn prediction.
- Build personalized recommendation strategies.
- Integrate live application usage data.
- Deploy the dashboard to a cloud platform.

## 👩‍💻 Author

**Priya Jeyakishore**

Data Science Project | GUVI Data Science Zen Class

## 📌 Conclusion

This project demonstrates an end-to-end customer segmentation workflow using behavioural analytics and unsupervised machine learning.

The final seven-feature K-Means model identifies four customer segments with highly consistent assignments across tested random seeds. The Streamlit dashboard presents the analysis through interactive visualizations and business insights, helping stakeholders understand user behaviour and identify opportunities to improve engagement and retention.