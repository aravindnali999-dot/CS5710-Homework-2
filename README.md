# CS5710 – Machine Learning
## Homework 2

### Student Information
- Name: Bala Aravind Nali
- Course: CS5710 – Machine Learning

---

## Overview
This assignment focuses on decision trees, k-nearest neighbors (kNN), and model evaluation techniques. It includes both theoretical understanding and practical implementation using Python and scikit-learn.

---

## Part A – Conceptual Questions
Part A includes written solutions related to:
- Decision stumps and training error
- Entropy and information gain
- Confusion matrix metrics
- kNN distance computation
- Cross-validation

These answers are provided in the written assignment document.

---

## Part B – Programming Tasks

### Q7: Decision Tree on Iris Dataset
- Trained decision tree classifiers with max depths 1, 2, and 3
- Compared training and testing accuracy
- Observed underfitting at low depth and improved generalization with higher depth

### Q8: kNN Decision Boundaries
- Used only sepal length and sepal width features
- Visualized decision boundaries for k = 1, 3, 5, and 10
- Observed smoother boundaries as k increased

### Q9: Model Evaluation
- Trained kNN classifier with k = 5
- Computed confusion matrix and classification report
- Plotted ROC curves and calculated AUC for multiclass classification

---

## Files Included
- CS5710_ML_Homework2.ipynb – Complete implementation
- README.md – Project documentation

---

## How to Run
Open the notebook and run all cells sequentially:

```bash
jupyter notebook CS5710_ML_Homework2.ipynb
