📖 Project Overview

This project performs exploratory data analysis, dimensionality reduction using PCA, and unsupervised clustering using K-Means on the Red Wine Quality dataset (Cortez et al., 2009).

The goal is to:

⭐ Reduce noise & redundancy in 11 chemical wine features

⭐ Visualize high-dimensional wine data in 2D using PCA

⭐ Discover natural groups (clusters) of wine samples

⭐ Study how clusters relate to wine quality

This project is ideal for ML beginners and serves as a complete, end-to-end unsupervised learning workflow.

📁 Dataset Information

Source: Red Wine Quality Dataset
Instances: 1599 samples
Features: 11 physicochemical properties
Target: Quality score (0–10)

Input Variables

Fixed acidity

Volatile acidity

Citric acid

Residual sugar

Chlorides

Free sulfur dioxide

Total sulfur dioxide

Density

pH

Sulphates

Alcohol

Output Variable

Quality (sensory rating)

🧪 Methods Used
🔹 1. Data Cleaning

Handling missing values

Removing unnecessary columns (e.g., unnamed index column)

Basic descriptive statistics

🔹 2. Standardization

Scaling performed with StandardScaler() to give all features equal importance before PCA.

🔻 3. Principal Component Analysis (PCA)

Steps performed:

✔ Compute explained variance
✔ Generate scree plot
✔ Reduce dimensionality
✔ Visualize PCA-transformed data

PCA helps identify the most important components while reducing multicollinearity.

🔷 4. K-Means Clustering

✔ Elbow method used to determine optimal k
✔ K-Means applied on PCA-reduced features (2 PCs)
✔ Clusters visualized in 2D PCA space
✔ Cluster labels added to dataset

📊 Visualizations Included

Scree plot (PCA explained variance)

Elbow curve (optimal number of clusters)

2D PCA scatter plot colored by clusters