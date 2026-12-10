# Machine Learning & Deep Learning Portfolio

A comprehensive collection of Jupyter Notebooks covering foundational Machine Learning algorithms, optimization techniques, ensemble methods, clustering, hyperparameter tuning, and Deep Learning with PyTorch.

---

## Repository Structure

### 1. Foundations & Exploratory Data Analysis (EDA)
* `day1.ipynb` – Python & numerical computing fundamentals for ML.
* `day2.ipynb` – Data manipulation, preprocessing, and visualization workflows.
* `pandas_profilling.ipynb` – Automated exploratory data analysis using Pandas Profiling (`ydata-profiling`).
* `output.html` – Generated interactive HTML data profiling report.
* `revision.ipynb` – Core ML concepts and data preprocessing review.
* `data.csv` – Sample dataset used across exploratory and modeling notebooks.

### 2. Optimization & Gradient Descent
* `gradient_descent.ipynb` – Mathematical intuition and implementation of vanilla Gradient Descent.
* `Batch_gradient_descent.ipynb` – Full-batch gradient descent updates and convergence behavior.
* `schostic_gradient_descent.ipynb` – Stochastic Gradient Descent (SGD) for faster, noisy updates on large datasets.
* `mini_batch_gradient_descent.ipynb` – Mini-batch gradient descent balancing stability and computational speed.

### 3. Linear Models (Regression & Classification)
* `simple_regression.ipynb` – Simple Linear Regression from scratch and with Scikit-Learn.
* `ridge_regression.ipynb` – L2 regularization (Ridge) to prevent overfitting and handle multicollinearity.
* `logistic_regression.ipynb` – Binary classification using the sigmoid function and log-loss.
* `softmax_regression.ipynb` – Multi-class classification using Softmax probabilities and cross-entropy loss.

### 4. Classical & Margin-Based Classifiers
* `knn.ipynb` – K-Nearest Neighbors (KNN) distance metrics and classification.
* `knn1.ipynb` – Extended KNN experiments and decision boundary analysis.
* `naive_based_classifier.ipynb` – Probabilistic classification using Naive Bayes (Gaussian / Multinomial).
* `svm.ipynb` – Support Vector Machines (SVM), margin maximization, and kernel tricks.

### 5. Decision Trees
* `decision_tree.ipynb` – Classification trees using Gini Impurity and Entropy / Information Gain.
* `regression_tree.ipynb` – Decision trees for continuous target prediction (MSE reduction).
* `dtree_viz.ipynb` – Visualizing tree splits, thresholds, and leaf distributions.

### 6. Ensemble Learning (Bagging, Boosting & Stacking)
* `voting_ensemble.ipynb` – Hard and soft voting classifiers combining diverse models.
* `bagging classifier.ipynb` – Bootstrap Aggregating (Bagging) to reduce model variance.
* `random forest.ipynb` – Random Forest classifier with feature subsampling.
* `adaboost.ipynb` – Adaptive Boosting focusing sequentially on misclassified samples.
* `Gradient_boosting.ipynb` – Gradient Boosted Decision Trees (GBDT) fitting residual errors.
* `xgboost.ipynb` – Extreme Gradient Boosting (XGBoost) for high-performance tabular modeling.
* `stacking.ipynb` – Stacked generalization using a meta-learner over base estimators.

### 7. Unsupervised Learning (Clustering)
* `knn_agglomerative.ipynb` – Hierarchical / Agglomerative clustering and dendrograms.
* `dbscan.ipynb` – Density-Based Spatial Clustering of Applications with Noise (DBSCAN) for arbitrary-shaped clusters and outlier detection.

### 8. Hyperparameter Tuning & Deep Learning
* `optuna.ipynb` – Automated hyperparameter optimization using Bayesian search (Optuna).
* `pytorch/` – Deep Learning fundamentals, tensor operations, GPU acceleration (CUDA / Apple Silicon MPS), and neural networks in PyTorch.

---

## Tech Stack & Libraries

* **Core Data Science:** Python 3.12, NumPy, Pandas, Matplotlib, Seaborn
* **Machine Learning:** Scikit-Learn, XGBoost, Optuna, Pandas Profiling
* **Deep Learning:** PyTorch (CPU / CUDA / Apple MPS)

---

## Getting Started

1. **Clone the repository:**
   
   git clone <your-repo-url>
   cd <your-repo-folder>
 

2. **Install dependencies:**
  
   pip install numpy pandas matplotlib seaborn scikit-learn xgboost optuna torch jupyterlab
  

3. **Launch JupyterLab:**
 
   jupyter lab
