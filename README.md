# 🌸 Iris Dataset Analysis

**Task 1 — Exploring and Visualizing a Simple Dataset**  
A beginner-friendly data science project covering data loading, inspection, and visualization using pandas, matplotlib, and seaborn.

---

## 📋 Overview

This project walks through the fundamental steps of exploratory data analysis (EDA) using the classic **Iris dataset** — 150 samples across 3 flower species (*setosa*, *versicolor*, *virginica*) with 4 numeric features each.

---

## 📁 Project Structure

```
iris-analysis/
├── iris_analysis.py        # Main analysis script
├── scatter_matrix.png      # Scatter plot matrix (4×4 pairwise grid)
├── histograms.png          # Feature distributions per species
├── boxplots.png            # Box plots for outlier detection
└── README.md               # This file
```

---

## 🗂️ Dataset

| Property       | Value                                          |
|----------------|------------------------------------------------|
| Source         | `sklearn.datasets.load_iris`                   |
| Rows           | 150                                            |
| Features       | sepal_length, sepal_width, petal_length, petal_width |
| Target         | species (setosa, versicolor, virginica)        |
| Missing values | None                                           |

### Descriptive Statistics

| Feature        | Min  | Mean | Max  | Std  |
|----------------|------|------|------|------|
| sepal_length   | 4.3  | 5.84 | 7.9  | 0.83 |
| sepal_width    | 2.0  | 3.06 | 4.4  | 0.44 |
| petal_length   | 1.0  | 3.76 | 6.9  | 1.77 |
| petal_width    | 0.1  | 1.20 | 2.5  | 0.76 |

---

## 📊 Visualizations

### 1. Scatter Plot Matrix (`scatter_matrix.png`)
A 4×4 grid where diagonal cells show per-species histograms and off-diagonal cells show pairwise scatter plots for every combination of features. Useful for spotting linear separability and correlations at a glance.

### 2. Histograms (`histograms.png`)
One histogram per feature showing overlapping distributions for each species, with dashed mean lines. Petal features reveal the clearest separation between species.

### 3. Box Plots (`boxplots.png`)
Notched box plots per feature grouped by species. Outliers are highlighted in purple. Useful for identifying spread, skew, and anomalous data points.

---

## ⚙️ Requirements

```
python >= 3.8
pandas
matplotlib
scikit-learn
```

Install dependencies:
```bash
pip install pandas matplotlib scikit-learn
```

---

## 🚀 Usage

```bash
python iris_analysis.py
```

The script will:
1. Load and print dataset shape, columns, and first 5 rows
2. Run `.info()` and `.describe()` for summary statistics
3. Save three chart PNGs to the current directory

---

## 🔍 Key Findings

- **Petal features** are far more discriminative than sepal features for separating species.
- **Setosa** is linearly separable from the other two species using any petal measurement alone.
- **Versicolor vs. Virginica** overlap slightly — a non-linear classifier would be needed to fully distinguish them.
- **Sepal width** has the most outliers across all three species.

---

## 🧠 Skills Demonstrated

- Data loading and inspection with **pandas**
- Descriptive statistics (`.head()`, `.info()`, `.describe()`)
- Scatter plots, histograms, and box plots with **matplotlib**
- Multi-species color-coded visualization
- Outlier detection via box plots
