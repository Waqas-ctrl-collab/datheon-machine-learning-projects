# Task 2 – California House Price Prediction

California Housing Price Prediction using Linear Regression, Ridge and Lasso Regression.

## Project Files
- california_house_price_prediction.ipynb
- requirements.txt

## Project Overview
This project predicts median house values using the California Housing dataset and machine learning regression models.

## Dataset
- California Housing Dataset
- 20,640 records
- 10 original features

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels

## Machine Learning Models
- Linear Regression (OLS)
- Ridge Regression (L2 Regularization)
- Lasso Regression (L1 Regularization)

## Project Workflow
1. Data Loading and Exploration
2. Exploratory Data Analysis (EDA)
3. Feature Engineering
4. Train-Test Split
5. Data Preprocessing
6. Model Training
7. Hyperparameter Tuning using GridSearchCV
8. Model Evaluation
9. Multicollinearity Analysis using VIF
10. Coefficient Comparison

## Evaluation Metrics
- RMSE
- MAE
- R² Score

## Best Model Results

| Metric | Linear Regression |
|---|---:|
| RMSE | 68,917.32 |
| MAE | 49,709.54 |
| R² Score | 0.6375 |

## Key Findings
- Median income showed a strong relationship with house prices.
- Feature engineering slightly improved model performance.
- Ridge and Lasso were used to manage multicollinearity effects.
- Linear Regression achieved the best test results among the evaluated models.

## Project File
`california_house_price_prediction.ipynb`

## Author
Waqas
