# 🛒 SmartCart – Customer Segmentation Using Machine Learning

## 📌 Project Overview

SmartCart is a Customer Segmentation project built using Unsupervised Machine Learning techniques. The project aims to group customers based on their purchasing behaviour, income, spending patterns, and demographic characteristics.

It uses K-Means and Agglomerative Clustering to identify different customer segments, helping businesses better understand their customers and develop targeted marketing strategies.

## 🎯 Project Objectives

- Analyze customer demographics and purchasing behaviour.
- Perform data cleaning and preprocessing.
- Handle missing values and outliers.
- Perform feature engineering.
- Apply dimensionality reduction using PCA.
- Identify an appropriate number of customer clusters.
- Implement K-Means and Agglomerative Clustering.
- Visualize and interpret customer segments.

## 🛠️ Technologies & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 🧠 Machine Learning Techniques

### 1. Data Preprocessing
- Missing value treatment
- Feature engineering
- Outlier removal
- One-Hot Encoding
- Feature scaling using StandardScaler

### 2. Dimensionality Reduction
**Principal Component Analysis (PCA)** is used to reduce the dimensionality of the dataset and represent customer data using three principal components.

### 3. Optimal Cluster Selection

- **Elbow Method:** Used to analyze Within-Cluster Sum of Squares (WCSS) and identify a suitable number of clusters.
- **Silhouette Score:** Used to evaluate the quality of customer clusters.

### 4. Clustering Algorithms

**K-Means Clustering**
- Groups customers based on similarity.
- Assigns customers to clusters using cluster centroids.

**Agglomerative Clustering**
- Uses a hierarchical clustering approach.
- Groups similar customers by progressively merging clusters.

## 🔄 Project Workflow

1. Import required libraries.
2. Load and explore the dataset.
3. Perform data cleaning.
4. Handle missing values.
5. Perform feature engineering.
6. Remove outliers.
7. Encode categorical variables.
8. Standardize numerical features.
9. Apply PCA.
10. Determine the suitable number of clusters.
11. Implement K-Means Clustering.
12. Implement Agglomerative Clustering.
13. Visualize and analyze customer segments.

## 📊 Results & Visualizations

The project includes the following visualizations:

- PCA-based 3D cluster visualization.
- Elbow Method graph.
- Silhouette Score comparison.
- Customer distribution across clusters.
- Income vs. Total Spending analysis.
- Cluster-wise customer summary.

These visualizations help identify patterns in customer purchasing behaviour and understand differences between customer groups.

## 📁 Repository Structure

```text
SmartCart-Customer-Segmentation/
│
├── Smartcart_customers.ipynb
├── README.md
└── requirements.txt
```

## 💻 How to Run the Project

**Step 1: Clone the repository**

```bash
git clone https://github.com/YOUR-USERNAME/SmartCart-Customer-Segmentation.git
```

**Step 2: Navigate to the project folder**

```bash
cd SmartCart-Customer-Segmentation
```

**Step 3: Install dependencies**

```bash
pip install -r requirements.txt
```

**Step 4: Add the dataset**

Place the dataset file `smartcart_customers.csv` in the project folder.

**Step 5: Open Jupyter Notebook**

```bash
jupyter notebook
```

Open `Smartcart_customers.ipynb` and run the notebook cells.

## 🚀 Future Improvements

- Experiment with additional clustering algorithms such as DBSCAN.
- Improve clustering evaluation and comparison.
- Develop an interactive customer segmentation dashboard.
- Generate personalized marketing recommendations.
- Deploy the project as a web application.

## 📚 Key Learnings

- Practical understanding of Unsupervised Machine Learning.
- Customer behaviour analysis.
- Data cleaning and feature engineering.
- Dimensionality reduction using PCA.
- Implementation of K-Means and Agglomerative Clustering.
- Model evaluation and data visualization.

## 👩‍💻 Author

**Muskan Rana**

B.Tech – Computer Science Engineering (AI)

GitHub: [YOUR-GITHUB-USERNAME](https://github.com/YOUR-GITHUB-USERNAME)

---

⭐ If you find this project useful, consider giving it a star!
