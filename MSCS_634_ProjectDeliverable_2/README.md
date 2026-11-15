# MSCS 634 — Project Deliverable 2: Regression Modeling and Performance Evaluation

**Student:** Corey Hyde  
**Student ID:** 003044072  
**Course:** MSCS-634-A01

## Project overview and dataset
This deliverable builds on Project Deliverable 1 using the UCI Online Retail dataset (Chen, 2015). The provided original Excel dataset contains **541,909 rows and 8 fields**. After removing exact duplicates, canceled invoices, missing essential values and records with nonpositive quantity or unit price, **524,878 rows** remained. The objective is to predict the transaction-line **UnitPrice**. Unlike predicting `TotalPrice` from its component values (`Quantity × UnitPrice`), this avoids a trivial target-formula shortcut.

## Feature engineering and modeling
Engineered inputs were **log(1 + Quantity)**, invoice **Month**, **DayOfWeek**, **Hour**, and a two-character **StockPrefix**; **Country** was also included. We omitted `TotalPrice`, full product description and other direct price-derived fields. Numeric inputs were median-imputed and standardized; categorical inputs were mode-imputed and one-hot encoded. All preprocessing occurred inside scikit-learn pipelines.

We compared **Multiple Linear Regression**, **Ridge Regression (alpha=10)** and **Lasso Regression (alpha=0.1)** using an **80/20 random train/test split** (random_state=42): 419,902 training rows and 104,976 held-out test rows. **Five-fold shuffled cross-validation** used a reproducible **60,000-row training-only subset** for practical execution on a typical computer. The test rows never enter preprocessing fits or cross-validation.

## Actual held-out test results

| Model | MAE | MSE | RMSE | R² |
|---|---:|---:|---:|---:|
| **Ridge (alpha=10)** | **2.8829** | **1426.9526** | **37.7750** | **0.1269** |
| Lasso (alpha=0.1) | 2.9180 | 1501.7516 | 38.7524 | 0.0812 |
| Multiple Linear Regression | 2.9679 | 3102.2326 | 55.6977 | -0.8980 |

RMSE and MAE are in the currency units recorded by the source data. **Smaller MAE/MSE/RMSE and higher R² are better.** The unregularized linear model's negative test R² means it was worse than predicting the test-set mean of `UnitPrice`.

## Five-fold cross-validation (training-only 60,000-row subset)

| Model | Mean RMSE | RMSE SD | Mean MAE | Mean R² |
|---|---:|---:|---:|---:|
| **Ridge (alpha=10)** | **15.1471** | 4.0948 | 2.5308 | **0.3427** |
| Multiple Linear Regression | 15.1798 | 3.8400 | **2.5268** | 0.3318 |
| Lasso (alpha=0.1) | 15.5050 | 4.1963 | 2.5837 | 0.3118 |

Ridge had the lowest mean CV RMSE and the best held-out test RMSE. The CV error is much lower than the test error. This is not evidence that the test set was used in tuning; the subset uses fewer training records and the data contain rare, high-priced items, so the distribution of extreme outcomes can vary considerably across splits. Five-fold averages should not be equated to holdout scores.

## Key findings
Ridge Regression performed best overall. Regularization appears to improve stability for these sparse, one-hot-encoded predictors. Despite the improvement, Ridge's held-out R² of **0.1269** indicates that approximately **12.7%** of price variation is explained, so this is not an accurate pricing tool. The selected time, country and broad product-prefix features capture relatively little of the product-level price information. The difference between RMSE and MAE suggests that a small number of very large errors significantly influence squared-error metrics.

## Challenges and how I addressed them
- **Data quality:** Removed cancellations, exact duplicates, invalid quantities/prices, and missing required values.
- **Potential leakage:** Avoided using the `TotalPrice` calculation and other target-derived predictors.
- **Different feature scales and categories:** Added a log quantity feature, scaling, imputation and one-hot encoding inside cross-validation-safe pipelines.
- **Dataset size:** Used all clean observations for model fitting and testing, and a fixed training-only 60,000-row sample for five-fold CV.
- **Outliers and limited predictive power:** Reported MAE alongside RMSE and R², plotted residuals and actual versus predicted prices, and discussed these limitations rather than overstating accuracy.

## Repository files
- `Project_Deliverable_2.ipynb` — executed notebook with comments, tables, plots and conclusions.
- `model_results.csv` — actual holdout metrics from the execution.
- `cross_validation_results.csv` — actual training-only CV summary.
- `requirements.txt` — Python dependencies.
- `data/README.md` — dataset acquisition instructions.
- `data/Online Retail.xlsx` — supplied **in the downloadable project ZIP** for convenient rerunning; excluded from Git commits by `.gitignore`.

## Running in VS Code
1. Extract the project ZIP, open the folder in VS Code, and select a Python environment.
2. Install packages: `pip install -r requirements.txt`.
3. Make sure `data/Online Retail.xlsx` is present (included in ZIP; alternatively download it from UCI).
4. Open `Project_Deliverable_2.ipynb` and select **Run All** to reproduce the outputs.
5. Create a public GitHub repository named `MSCS_634_ProjectDeliverable_2`, push the project files (the large Excel source is excluded by default), and submit its link to the instructor.

## References
Chen, D. (2015). *Online Retail* [Data set]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33  
Han, J., Pei, J., & Tong, H. (2022). *Data Mining* (4th ed.). Elsevier.  
Wu, D. (2024). *Data Mining with Python*. Taylor & Francis.
