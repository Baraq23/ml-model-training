# Data Science & AI Learning Project

A collection of Jupyter notebooks covering fundamental machine learning concepts and implementations using scikit-learn.

## Project Overview

This repository contains hands-on exercises that progressively build understanding of machine learning concepts, from basic metrics to advanced model selection techniques.

## Exercises

### Exercise 1: MSE and Accuracy (`ex01_mse_and_accuracy.ipynb`)
**Topics Covered:**
- Mean Squared Error (MSE) calculation
- Accuracy score computation
- Introduction to scikit-learn metrics

**Key Learning Points:**
- Understanding regression vs classification metrics
- Using `sklearn.metrics` for model evaluation

### Exercise 3: Regression (`ex03_regression.ipynb`)
**Topics Covered:**
- Linear regression implementation
- Data preprocessing with pipelines
- California housing dataset analysis
- Model evaluation metrics (R², MSE, MAE)

**Key Features:**
- Data pipeline with imputation and scaling
- Train/test split methodology
- Comprehensive model evaluation

### Exercise 4: Classification (`ex04_classification.ipynb`)
**Topics Covered:**
- Logistic regression for binary classification
- Breast cancer dataset analysis
- Advanced classification metrics
- ROC curve visualization

**Metrics Implemented:**
- F1-score, Precision, Recall
- Accuracy and AUC-ROC
- Confusion matrix analysis
- ROC curve plotting

### Exercise 5: ML Models Comparison (`ex05_ml_models.ipynb`)
**Topics Covered:**
- Multiple regression algorithms comparison
- Model performance benchmarking
- Hyperparameter optimization with Grid Search

**Models Evaluated:**
- Linear Regression
- Support Vector Regression (SVR)
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor

**Advanced Techniques:**
- Grid Search for hyperparameter tuning
- Custom cross-validation splits
- Model selection best practices

## Requirements

```python
scikit-learn
pandas
numpy
matplotlib
jupyter
```

## Getting Started

1. Install required packages:
```bash
pip install scikit-learn pandas numpy matplotlib jupyter
```

2. Launch Jupyter Notebook:
```bash
jupyter notebook
```

3. Open and run the exercises in order for progressive learning.

## Key Concepts Learned

- **Data Preprocessing**: Imputation, scaling, and pipeline creation
- **Model Evaluation**: Comprehensive metrics for regression and classification
- **Model Selection**: Comparing multiple algorithms and hyperparameter tuning
- **Visualization**: ROC curves and performance plotting
- **Best Practices**: Train/test splits, cross-validation, and model validation

## Project Structure

```
.
├── ex01_mse_and_accuracy.ipynb    # Basic metrics introduction
├── ex03_regression.ipynb          # Linear regression pipeline
├── ex04_classification.ipynb      # Classification with evaluation
├── ex05_ml_models.ipynb          # Model comparison & grid search
└── README.md                     # This file
```

## Datasets Used

- **California Housing Dataset**: For regression exercises
- **Breast Cancer Dataset**: For classification tasks

Both datasets are built into scikit-learn for easy access and reproducibility.

## Skills Demonstrated

- Python programming for data science
- Machine learning model implementation
- Data preprocessing and feature engineering
- Model evaluation and validation
- Hyperparameter optimization
- Data visualization with matplotlib

---

*This project represents a progressive journey through fundamental machine learning concepts, from basic metrics to advanced model selection techniques.*
