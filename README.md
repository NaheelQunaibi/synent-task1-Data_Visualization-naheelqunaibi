# synent-task1-Data_Visualization-naheelqunaibi
# Task 2: Data Visualization

## Overview

This project focuses on visualizing the classic **Iris Dataset** to uncover patterns and relationships among its features. Using Python’s data visualization libraries (Matplotlib and Seaborn), we create clear and meaningful plots that help us understand the structure of the data and the differences between the three Iris species.

The goal is to answer questions like:
- How are the samples distributed across species?
- What are the distributions of each numerical feature?
- Which features best separate the species?

---

## Dataset Description

The Iris dataset consists of 150 samples of iris flowers, with 50 samples from each of three species:
- **Setosa**
- **Versicolor**
- **Virginica**

Each sample has four numerical features:
- **Sepal Length (cm)**
- **Sepal Width (cm)**
- **Petal Length (cm)**
- **Petal Width (cm)**

The dataset contains **no missing values** and is clean, making it ideal for visualization and pattern discovery.

---

## Visualizations Created

### 1. Bar Chart – Distribution of Samples per Species
- Shows that the dataset is perfectly balanced: **50 samples per species**.
- This balance ensures that our analysis is not biased toward any species.

### 2. Histograms – Feature Distributions
- Four histograms (one per feature) with Kernel Density Estimation (KDE) overlays.
- **Key insight:** Petal Length and Petal Width show **clear separation** between species, while Sepal Length and Sepal Width overlap significantly.

### 3. Scatter Plots – Pairwise Feature Relationships
- **Petal Length vs. Petal Width:** Displays **distinct clusters** for each species, with a strong positive correlation.
- **Petal Length vs. Sepal Length:** Also shows good separation, though Versicolor and Virginica overlap more than in the previous plot.

---

## Tools & Libraries Used

| Tool | Purpose |
|------|---------|
| **Python** | Core programming language |
| **Pandas** | Data loading and manipulation |
| **Matplotlib** | Basic plotting (subplots, customization) |
| **Seaborn** | Advanced statistical visualizations (histograms, scatter plots) |
| **KaggleHub** | Dataset download from Kaggle |
| **Jupyter Notebook** | Interactive development environment |

---

## Files in This Repository

| File | Description |
|------|-------------|
| `Data_Visualization.ipynb` | Main Jupyter notebook with all visualizations |
| `Data_Visualization.html` | Exported HTML version of the notebook |
| `Iris.csv` | Original Iris dataset (downloaded from Kaggle) |
