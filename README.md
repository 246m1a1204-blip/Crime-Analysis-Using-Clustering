# 🚔 Crime Analysis Using Clustering

A Machine Learning project that analyzes crime patterns across different US states using **Unsupervised Learning** techniques. This project applies **K-Means Clustering** and **Agglomerative Hierarchical Clustering** to group states based on crime statistics.

---

## 📌 Project Overview

Crime rates vary significantly across different states. By applying clustering algorithms, we can identify groups of states with similar crime characteristics.

This project uses the **US Arrests Dataset** containing statistics on:

- Murder
- Assault
- Urban Population
- Rape

The goal is to discover hidden patterns without using labeled data.

---

## 📂 Dataset

**Dataset:** US Arrests Dataset

### Features

| Feature  | Description                            |
| -------- | -------------------------------------- |
| Murder   | Murder arrests per 100,000 population  |
| Assault  | Assault arrests per 100,000 population |
| UrbanPop | Percentage of urban population         |
| Rape     | Rape arrests per 100,000 population    |

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn
- SciPy
- Jupyter Notebook

---

## 📁 Project Structure

```
Crime_Analysis_Using_Clustering/
│
├── Code/
│   └── Cluster.ipynb
│
├── Data/
│   └── us_arrest.csv
│
├── requirements.txt
│
└── README.md

```

---

## ⚙️ Machine Learning Workflow

- Load Dataset
- Data Preprocessing
- Feature Selection
- Feature Scaling
- Elbow Method
- K-Means Clustering
- Hierarchical Clustering
- Silhouette Score Evaluation
- Cluster Visualization
- Cluster Interpretation

---

# 📊 K-Means Clustering

K-Means groups similar states into clusters based on crime statistics.

### Steps

- Data Scaling
- Elbow Method
- Model Training
- Cluster Prediction
- Visualization

---

# 🌳 Hierarchical Clustering

Agglomerative Hierarchical Clustering creates clusters by progressively merging similar data points.

### Steps

- Linkage Matrix
- Dendrogram
- Agglomerative Clustering
- Cluster Prediction
- Visualization

---

## 📈 Model Evaluation

Evaluation Metric:

- Silhouette Score

Example:

```
Silhouette Score = 0.5765
```

A score above **0.5** indicates good cluster separation.

---

## 📷 Project Output

## Dataset

![Dataset](images/Dataset.png)

## Scaling Result

![Scaling](images/Scaling_Result.png)

## Dendrogram

![Dendrogram](images/DendroGram_Graph.png)

## Hierarchical Clustering Model

![Hierarchical](images/Model_Trained.png)

## Silhouette Score

![Silhouette](images/Score.png)

## Model Visualization

![Visual](images/Visualization.png)

## ▶️ Installation

Clone the repository

```bash
git clone https://github.com/246M1A1204-blip/Crime_Analysis_Using_Clustering.git
```

Move into project

```bash
cd Crime_Analysis_Using_Clustering
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run Jupyter Notebook

```bash
jupyter notebook
```

Open

```
Code/Cluster.ipynb
```

---

## 📚 Algorithms Used

- Agglomerative Hierarchical Clustering
- StandardScaler
- Silhouette Score

---

## 📌 Future Improvements

- Interactive Dashboard
- PCA Visualization
- DBSCAN Clustering
- Gaussian Mixture Models
- Real-world Crime Dataset Integration

---

## 👨‍💻 Author

**A. Srinu**

B.Tech Information Technology

Machine Learning Enthusiast

---
