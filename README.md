# AI Powered Customer Segmentation & Recommendation System

## Project Overview

This project is an AI-powered ecommerce customer segmentation and recommendation system built using:

- Python
- Pandas
- Scikit-learn
- KMeans Clustering
- PCA
- Plotly
- Jupyter Notebook / Google Colab

The system performs:

1. Customer preprocessing and feature engineering
2. Customer segmentation using KMeans clustering
3. PCA dimensionality reduction
4. 3D cluster visualization
5. Product recommendation based on customer clusters

---

# Features

- Customer segmentation using KMeans
- PCA visualization in 3D
- Product recommendation engine
- Saved ML models using Joblib
- Interactive Plotly charts
- Google Colab compatible

---

# Dataset

The dataset should contain ecommerce transaction information such as:

- CustomerID
- InvoiceNo
- Description
- Quantity
- InvoiceDate
- UnitPrice
- Country

---

# Project Structure

```text
project/
│
├── customer-segmentation-recommendation-system_modified.ipynb
├── model/
│   ├── kmeans_model.pkl
│   ├── scaler.pkl
│   └── pca.pkl
│
├── data/
│   └── ecommerce.csv
│
└── README.md
```

---

# Run in Google Colab

## Step 1 — Upload Notebook

Open Google Colab:

https://colab.research.google.com/

Upload:

```text
customer-segmentation-recommendation-system_modified.ipynb
```

---

## Step 2 — Upload Dataset

Upload your ecommerce CSV dataset.

Example:

```text
ecommerce.csv
```

---

## Step 3 — Install Dependencies

Run this cell in Colab:

```python
!pip install pandas numpy scikit-learn plotly matplotlib seaborn joblib
```

---

## Step 4 — Run All Cells

In Colab:

```text
Runtime → Run All
```

---

# Model Training

The notebook performs:

1. Data Cleaning
2. Feature Engineering
3. Feature Scaling
4. PCA Transformation
5. KMeans Clustering

---

# Saved Models

The following trained models are saved:

```text
model/kmeans_model.pkl
model/scaler.pkl
model/pca.pkl
```

---

# Load Saved Models

```python
import joblib

loaded_kmeans = joblib.load("model/kmeans_model.pkl")

loaded_scaler = joblib.load("model/scaler.pkl")

loaded_pca = joblib.load("model/pca.pkl")
```

---

# Recommendation System

The recommendation engine:

1. Predicts customer cluster
2. Finds popular products in that cluster
3. Recommends products to similar customers

---

# Example Recommendation Output

```text
WHITE HANGING HEART T-LIGHT HOLDER
JUMBO BAG RED RETROSPOT
LUNCH BAG BLACK SKULL
```

---

# Visualization

Interactive 3D visualization using Plotly:

- PC1
- PC2
- PC3
- Customer Clusters

---

# Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Plotly
- Joblib
- Jupyter Notebook
- Google Colab

---

# Future Improvements

- Deep Learning Recommendation System
- Real-time API deployment
- React Dashboard
- FastAPI Backend
- Collaborative Filtering
- Hybrid Recommendation System

---

# Author

Deep Sen
