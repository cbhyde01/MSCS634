# MSCS 634 — Lab 4: Regression Analysis with Regularization Techniques

## Purpose
Compare simple linear regression, multiple linear regression, polynomial regression, Ridge, and Lasso on scikit-learn's Diabetes dataset (442 observations and 10 baseline features). The goal is to predict a quantitative diabetes progression score and understand model complexity and regularization.

## Method
- Inspect the dataset for missing values, duplicates, and distributions.
- Use a reproducible 80/20 train/test split (`random_state=42`).
- Compare models using MAE, MSE, RMSE, R², and training R².
- Test BMI-only polynomial models of degrees 1, 2, 3, 5, and 10.
- Choose Ridge and Lasso alpha values with five-fold cross-validation on the training set.
- Visualize predictions, coefficients, complexity, and alpha sensitivity.

## Key insights
- Multiple baseline variables can explain more progression variation than BMI alone.
- A high-degree polynomial can overfit training data and generalize poorly.
- Ridge shrinks coefficients; Lasso can shrink some coefficients to zero.
- The notebook reports the best test-set RMSE for the fixed split when run; model rankings can change with different splits.
- These are predictive associations, not causal or clinical conclusions.

## Challenges and decisions
The dataset needs no missing-value imputation. All methods use the same held-out test set for comparison. Polynomial modeling uses BMI alone to make complexity effects understandable. Pipelines and training-only cross-validation reduce data leakage during scaling and regularization tuning.

## How to run
1. Install Python 3.10+ and VS Code's Python/Jupyter extensions (or Jupyter Notebook).
2. Run `pip install -r requirements.txt`.
3. Open `MSCS_634_Lab_4.ipynb` and select the Python environment.
4. Run **All Cells** to reproduce tables, plots, and conclusions.

## References
- Han, J., Pei, J., & Tong, H. (2022). *Data mining* (4th ed.). Elsevier.
- Wu, D. (2024). *Data mining with Python*. Taylor & Francis.
- [scikit-learn Diabetes dataset](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_diabetes.html)
- [scikit-learn Linear Models](https://scikit-learn.org/stable/modules/linear_model.html)
