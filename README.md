# 📚 Machine Learning Practicals Notebooks

A structured collection of Machine Learning algorithm implementations using Python, covering Supervised and Unsupervised learning techniques.

---

## 📁 Folder Structure

```
Notebooks/
└── Machine_Learning/
    ├── Supervised_Learning/
    │   ├── classification/
    │   │   ├── decision_tree/
    │   │   │   ├── decision_tree_classifier.ipynb
    │   │   │   └── heart.csv
    │   │   ├── knn/
    │   │   │   ├── knn.ipynb
    │   │   │   └── heart.csv
    │   │   ├── logistic_regresssion/
    │   │   │   ├── logistic_regression.ipynb
    │   │   │   └── Social_Network_Ads.csv
    │   │   ├── naive_bayes/
    │   │   │   ├── naive_bayes.ipynb
    │   │   │   └── heart.csv
    │   │   ├── random_forest/
    │   │   │   ├── random_forest_classifier.ipynb
    │   │   │   └── heart.csv
    │   │   └── svm/
    │   │       └── svc.ipynb
    │   └── regression/
    │       ├── decision_tree/
    │       │   ├── decision_tree_regressor.ipynb
    │       │   └── Salary.csv
    │       ├── knn/
    │       │   ├── knn_regressor.ipynb
    │       │   └── Salary.csv
    │       ├── linear_regression/
    │       │   ├── linear_regression.ipynb
    │       │   ├── Salary.csv
    │       │   └── Salary_dataset.csv
    │       └── regularization/
    │           ├── linear_regression_regularized.ipynb
    │           └── Salary.csv
    └── Unsupervised_Learning/
        ├── clustering/
        │   ├── Centroid_based/
        │   │   ├── K_means/
        │   │   │   ├── kmeans.ipynb
        │   │   │   └── driver_data.csv
        │   │   └── K_medoids/
        │   │       ├── K_Medoids.ipynb
        │   │       └── driver_data.csv
        │   ├── Density_based/
        │   │   ├── dbscan.ipynb
        │   │   └── driver_data.csv
        │   └── Hierarchy_based/
        │       ├── agglomerative.ipynb
        │       ├── divisive.ipynb
        │       └── driver_data.csv
        └── dimentionality_reduction/
            ├── PCA.ipynb
            └── data.csv
```

---

## 🤖 Algorithms Implemented

### 🏷️ Supervised Learning — Classification

| Algorithm                        | Notebook                                                        | Definition                                                                                                           |
| -------------------------------- | --------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **Decision Tree Classifier**     | `classification/decision_tree/decision_tree_classifier.ipynb`   | A tree-structured model that splits data based on feature thresholds to classify samples into target categories.     |
| **K-Nearest Neighbors (KNN)**    | `classification/knn/knn.ipynb`                                  | Classifies a data point by majority vote among its K closest neighbors in feature space.                             |
| **Logistic Regression**          | `classification/logistic_regresssion/logistic_regression.ipynb` | A linear model that uses the sigmoid function to estimate the probability of a binary class outcome.                 |
| **Naive Bayes**                  | `classification/naive_bayes/naive_bayes.ipynb`                  | A probabilistic classifier based on Bayes' theorem that assumes feature independence to compute class probabilities. |
| **Random Forest Classifier**     | `classification/random_forest/random_forest_classifier.ipynb`   | An ensemble of decision trees trained on random data subsets whose majority vote forms the final classification.     |
| **Support Vector Machine (SVM)** | `classification/svm/svc.ipynb`                                  | Finds the optimal hyperplane that maximally separates classes in a high-dimensional feature space.                   |

### 📈 Supervised Learning — Regression

| Algorithm                         | Notebook                                                        | Definition                                                                                                         |
| --------------------------------- | --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| **Decision Tree Regressor**       | `regression/decision_tree/decision_tree_regressor.ipynb`        | A tree-based model that partitions the feature space into regions and predicts a continuous mean value per region. |
| **KNN Regressor**                 | `regression/knn/knn_regressor.ipynb`                            | Predicts a continuous value by averaging the target values of the K nearest training neighbors.                    |
| **Linear Regression**             | `regression/linear_regression/linear_regression.ipynb`          | Models the linear relationship between one or more input features and a continuous output variable.                |
| **Regularized Linear Regression** | `regression/regularization/linear_regression_regularized.ipynb` | Extends linear regression with L1 (Lasso), L2 (Ridge), or combined (ElasticNet) penalties to prevent overfitting.  |

### 🔍 Unsupervised Learning — Clustering

| Algorithm                    | Notebook                                              | Definition                                                                                                                    |
| ---------------------------- | ----------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **K-Means**                  | `clustering/Centroid_based/K_means/kmeans.ipynb`      | Partitions data into K clusters by iteratively assigning points to the nearest centroid and updating centroids.               |
| **K-Medoids**                | `clustering/Centroid_based/K_medoids/K_Medoids.ipynb` | Similar to K-Means but uses actual data points (medoids) as cluster centers, making it more robust to outliers.               |
| **DBSCAN**                   | `clustering/Density_based/dbscan.ipynb`               | Groups points that are densely packed together and labels isolated points as noise, without requiring a preset K.             |
| **Agglomerative Clustering** | `clustering/Hierarchy_based/agglomerative.ipynb`      | A bottom-up hierarchical approach that starts with each point as its own cluster and merges the closest pairs iteratively.    |
| **Divisive Clustering**      | `clustering/Hierarchy_based/divisive.ipynb`           | A top-down hierarchical approach that starts with all points in one cluster and recursively splits until each point is alone. |

### 📉 Unsupervised Learning — Dimensionality Reduction

| Algorithm | Notebook                             | Definition                                                                                                                  |
| --------- | ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| **PCA**   | `dimentionality_reduction/PCA.ipynb` | Projects high-dimensional data onto a lower-dimensional subspace of maximum variance using orthogonal principal components. |
