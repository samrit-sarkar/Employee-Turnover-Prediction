# Employee Turnover Prediction

A supervised machine learning project that predicts whether an employee is likely to leave a company based on various job-related and personal factors.

## Project Overview

Employee turnover can increase recruitment costs, cause project delays and lead to the loss of skilled employees. This project uses Logistic Regression and regularization techniques to predict employee turnover and compare model performance.

## Objectives

- Perform data cleaning and preprocessing.
- Build a baseline Logistic Regression model.
- Implement L1 (Lasso) and L2 (Ridge) regularization.
- Evaluate models using Accuracy and Precision.
- Compare model performance through data visualization.
- Recommend the best-performing model.

## Dataset

The dataset contains 1,350 initial records, reduced to 900 unique records after preprocessing, with 15 input features and one target variable.

### Input Features

- Job Satisfaction
- Performance Rating
- Years at Company
- Work-Life Balance
- Distance from Home
- Monthly Income
- Education Level
- Age
- Number of Companies Worked
- Employee Role
- Annual Bonus
- Training Hours
- Department
- Annual Bonus Squared
- Annual Bonus and Training Hours Interaction

### Target Variable

**Employee_Turnover**

- 0 — Employee Stayed
- 1 — Employee Left

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Machine Learning Models

| Model | Regularization |
|---|---|
| Baseline Logistic Regression | None |
| L1 Logistic Regression | Lasso |
| L2 Logistic Regression | Ridge |

## Model Performance

| Model | Accuracy | Precision |
|---|---:|---:|
| Baseline | 85.00% | 91.14% |
| L1 (Lasso) | 83.33% | 90.79% |
| L2 (Ridge) | 83.89% | 90.91% |

## Conclusion

The Baseline Logistic Regression achieved the highest accuracy and precision in the current evaluation. Among the regularized models, L2 (Ridge) performed better than L1 (Lasso).

Regularization helps reduce the risk of overfitting and improve model generalization. Further hyperparameter tuning and cross-validation may help improve predictive performance.

## Future Improvements

- Hyperparameter tuning using GridSearchCV.
- Cross-validation.
- Feature importance analysis.
- Interactive prediction dashboard.
- Model deployment.

## Installation

Clone the repository and install the required dependencies:

```bash
pip install -r requirements.txt
```

Open `Employee_Turnover.ipynb` using Jupyter Notebook and execute all cells.
