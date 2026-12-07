
# 🛍️ Customer Segmentation Analysis using K-Means Clustering

> An End-to-End Machine Learning Project to Analyze Customer Behavior and Identify Meaningful Customer Segments.

## 📌 Project Overview

Customer Segmentation is an important application of Machine Learning that helps businesses understand customer behavior and purchasing patterns.

This project uses **K-Means Clustering**, an unsupervised Machine Learning algorithm, to group mall customers based on their age, annual income, and spending score.

The goal is to identify meaningful customer segments and generate actionable business insights for better marketing strategies and decision-making.

## 🎯 Project Objectives

- Analyze customer demographics and spending behavior.
- Perform Exploratory Data Analysis (EDA).
- Identify patterns in customer purchasing behavior.
- Apply K-Means Clustering.
- Find the optimal number of clusters using the Elbow Method.
- Visualize customer segments.
- Generate business insights.

## 📊 Dataset Description

**Dataset:** Mall Customers Dataset

| Feature | Description |
|---|---|
| CustomerID | Unique customer identifier |
| Gender | Gender of the customer |
| Age | Customer age |
| Annual Income (k$) | Annual income in thousand dollars |
| Spending Score (1–100) | Customer spending score |

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- K-Means Clustering

## ⚙️ Project Workflow

1. Data Loading
2. Data Inspection
3. Data Cleaning
4. Exploratory Data Analysis
5. Data Visualization
6. Outlier Detection
7. Correlation Analysis
8. Feature Selection
9. Feature Scaling
10. Elbow Method
11. K-Means Clustering
12. Customer Segmentation
13. Business Insights

---

# 📈 Data Visualizations

### 1. Age Distribution

![Age Distribution](https://raw.githubusercontent.com/shreyashhingane/Customer_Segmentation_Analysis/main/images/age_distribution.png)

### 2. Gender Distribution

![Gender Distribution](https://raw.githubusercontent.com/shreyashhingane/Customer_Segmentation_Analysis/main/images/gender_distribution.png)

### 3. Annual Income Distribution

![Annual Income Distribution](https://raw.githubusercontent.com/shreyashhingane/Customer_Segmentation_Analysis/main/images/income_distribution.png)

### 4. Spending Score Distribution

![Spending Score Distribution](https://raw.githubusercontent.com/shreyashhingane/Customer_Segmentation_Analysis/main/images/spending_score_distribution.png)

### 5. Age Boxplot

![Age Boxplot](https://raw.githubusercontent.com/shreyashhingane/Customer_Segmentation_Analysis/main/images/age_boxplot.png)

### 6. Income Boxplot

![Income Boxplot](https://raw.githubusercontent.com/shreyashhingane/Customer_Segmentation_Analysis/main/images/income_boxplot.png)

### 7. Spending Score Boxplot

![Spending Boxplot](https://raw.githubusercontent.com/shreyashhingane/Customer_Segmentation_Analysis/main/images/spending_boxplot.png)

### 8. Correlation Heatmap

![Correlation Heatmap](https://raw.githubusercontent.com/shreyashhingane/Customer_Segmentation_Analysis/main/images/correlation_heatmap.png)

### 9. Income vs Spending Score

![Income vs Spending](https://raw.githubusercontent.com/shreyashhingane/Customer_Segmentation_Analysis/main/images/income_vs_spending.png)

### 10. Income vs Spending by Gender

![Income vs Spending by Gender](https://raw.githubusercontent.com/shreyashhingane/Customer_Segmentation_Analysis/main/images/income_vs_spending_gender.png)

### 11. Elbow Method

![Elbow Method](https://raw.githubusercontent.com/shreyashhingane/Customer_Segmentation_Analysis/main/images/elbow_method.png)

### 12. Customer Segments

![Customer Segments](https://raw.githubusercontent.com/shreyashhingane/Customer_Segmentation_Analysis/main/images/customer_segments.png)

### 13. Cluster Distribution

![Cluster Distribution](https://raw.githubusercontent.com/shreyashhingane/Customer_Segmentation_Analysis/main/images/cluster_distribution.png)

### 14. Customer Segment Distribution

![Customer Segment Distribution](https://raw.githubusercontent.com/shreyashhingane/Customer_Segmentation_Analysis/main/images/customer_segment_distribution.png)

---

# 🤖 Machine Learning Algorithm

## K-Means Clustering

K-Means is an unsupervised Machine Learning algorithm that divides data points into K clusters based on similarities.

### Implementation Steps

- Select relevant customer features.
- Apply StandardScaler for feature scaling.
- Determine optimal clusters using the Elbow Method.
- Train the K-Means model.
- Assign cluster labels.
- Visualize customer segments and centroids.

**Optimal Number of Clusters:** K = 5

---

# 💼 Customer Segmentation & Business Insights

The analysis identifies five potential customer categories:

### 1. High Income – High Spending
Premium customers with strong purchasing potential.

**Strategy:** Exclusive offers, VIP memberships, and loyalty rewards.

### 2. High Income – Low Spending
Customers with purchasing potential but relatively low spending.

**Strategy:** Personalized recommendations and targeted promotions.

### 3. Average Income – Average Spending
Customers with moderate income and spending behavior.

**Strategy:** Seasonal offers and loyalty programs.

### 4. Low Income – High Spending
Customers who actively spend despite lower income.

**Strategy:** Value-based offers and attractive shopping deals.

### 5. Low Income – Low Spending
Customers with relatively lower purchasing engagement.

**Strategy:** Budget-friendly products and affordable promotions.

---

# 🚀 Installation & Usage

### 1. Clone the Repository

```bash
git clone https://github.com/shreyashhingane/Customer_Segmentation_Analysis.git
```

### 2. Navigate to Project Folder

```bash
cd Customer_Segmentation_Analysis
```

### 3. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the project notebook and execute the cells sequentially.

---

# 📌 Key Project Highlights

- End-to-End Machine Learning Project
- Exploratory Data Analysis
- Data Cleaning and Preprocessing
- Statistical Visualization
- Feature Scaling
- Elbow Method
- K-Means Clustering
- Customer Segmentation
- Business-Oriented Insights

## 🔮 Future Enhancements

- Implement PCA for dimensionality reduction.
- Evaluate clusters using Silhouette Score.
- Compare K-Means with DBSCAN and Hierarchical Clustering.
- Develop an interactive dashboard.
- Deploy the model using Streamlit.

---

## 👨‍💻 Author

**Shreyash Hingane**

GitHub: [shreyashhingane](https://github.com/shreyashhingane)

---

⭐ If you find this project useful, consider giving the repository a star!

**Turning Customer Data into Business Insights.**
