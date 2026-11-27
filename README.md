# Employee Turnover Prediction

A supervised machine learning project that predicts employee turnover using Logistic Regression and regularization techniques.

## Project Overview

The objective of this project is to predict whether an employee is likely to leave a company based on various job-related and personal factors.

## Objectives

- Perform data cleaning and preprocessing.
- Implement baseline Logistic Regression.
- Implement L1 (Lasso) and L2 (Ridge) regularization.
- Evaluate models using accuracy and precision.
- Visualize and compare model performance.
- Recommend the best-performing model.

## Dataset

- Original records: 1,350
- Records after preprocessing: 900
- Input features: 15
- Target variable: Employee_Turnover
- Training and testing ratio: 80:20

### Target Classes

- 0 — Employee Stayed
- 1 — Employee Left

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Models Implemented

- Baseline Logistic Regression
- L1 Regularization (Lasso)
- L2 Regularization (Ridge)

## Model Performance

| Model | Accuracy | Precision |
|---|---:|---:|
| Baseline | 85.00% | 91.14% |
| L1 (Lasso) | 83.33% | 90.79% |
| L2 (Ridge) | 83.89% | 90.91% |

## Conclusion

Baseline Logistic Regression achieved the highest accuracy and precision in the current evaluation. Among the regularized models, L2 regularization performed better than L1 regularization.

## Installation

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open Employee_Turnover.ipynb and execute all cells.

## Future Improvements

- Hyperparameter tuning
- Cross-validation
- Feature importance analysis
- Model deployment
