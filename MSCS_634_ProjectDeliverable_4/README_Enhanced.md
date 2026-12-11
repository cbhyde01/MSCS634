# MSCS 634 — Final Project: Online Retail Analytics

**Student:** Corey Hyde  
**University:** University of the Cumberlands  
**Course:** MSCS-634-A01 — Advanced Big Data and Data Mining  
**Deliverable:** Project Deliverable 4 — Final Insights, Recommendations, and Presentation

## Project overview

This project brings together the data preparation, exploratory analysis, predictive modeling, customer segmentation, and pattern mining completed throughout the course. I selected the Online Retail dataset because a single source of transaction data supports several different data mining techniques and provides opportunities to connect analytical results to real-world retail decisions.

The main objectives were to estimate product unit prices, predict repeat purchases, identify customer segments, and discover products that are frequently purchased together. The final phase combines these findings into practical recommendations while evaluating model limitations and ethical concerns.

## Dataset and preparation

The [UCI Online Retail dataset](https://archive.ics.uci.edu/dataset/352/online+retail) contains 541,909 transaction lines from a UK-based online retailer between December 2010 and early December 2011. Its eight original fields are `InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, and `Country`. Prices are recorded in pounds sterling (£). An invoice may contain multiple transaction lines.

| Data preparation finding | Result |
| --- | ---: |
| Original transaction lines | 541,909 |
| Clean positive-sales lines | 524,878 |
| Clean sales lines missing CustomerID | 132,186 (25.2%) |
| UK share of gross sales | 84.6% |
| Highest gross-sales month | November 2011 |

I removed exact duplicates, standardized relevant fields, and excluded cancellations and nonpositive quantities or prices from positive-sales analysis. Missing customer identifiers were not imputed: anonymous purchases remain useful for transaction and basket analysis but are excluded from customer-level models. Legitimate high-value purchases were retained; percentile limits were used for visualization rather than automatic outlier deletion.

Engineered features include line-item revenue (`TotalPrice`), calendar attributes, log-transformed quantity, product-code prefix, and customer behavioral measures such as recency, order frequency, spending, product diversity, and average order value.

## Project workflow

| Phase | Methods and outputs |
| --- | --- |
| Deliverable 1 | Data cleaning, exploratory data analysis (EDA), feature engineering, sales trends, distributions, and correlations |
| Deliverable 2 | Multiple Linear, Ridge, and Lasso Regression; holdout testing and five-fold cross-validation |
| Deliverable 3 | Logistic Regression, Decision Tree, GridSearchCV, K-Means, PCA, and Apriori |
| Deliverable 4 | Consolidated notebook, reproducibility checks, exploratory geographic audit, final report, recommendations, and presentation |

## Key findings

The numerical results below come from the previously executed Deliverables 1–3. The enhanced consolidated notebook preserves their methodology and includes additional checks. Its fresh end-to-end execution has not yet been verified.

### 1. Exploratory data analysis

November 2011 recorded the highest gross sales, suggesting a potential seasonal demand pattern. December 2011 is incomplete, so it should not be directly compared with full months. UK transactions account for most revenue, limiting how confidently the findings can be transferred to other markets. The distributions also show substantial skew and extreme transaction values, which are important when selecting evaluation metrics.

### 2. Regression — unit-price prediction

The regression models predict `UnitPrice` rather than `TotalPrice`, avoiding a direct target-formula shortcut. The predictors include log quantity, month, day of week, hour, country, and a two-character stock-code prefix. Preprocessing is fitted inside model pipelines. An 80/20 transaction-row split is used for holdout evaluation, with five-fold cross-validation on a reproducible training-only subset of 60,000 rows.

| Model | Test MAE | Test RMSE | Test R² |
| --- | ---: | ---: | ---: |
| Ridge (alpha=10) | **2.8829** | **37.7750** | **0.1269** |
| Lasso (alpha=0.1) | 2.9180 | 38.7524 | 0.0812 |
| Multiple Linear Regression | 2.9679 | 55.6977 | -0.8980 |

Ridge had the lowest test RMSE and the lowest mean cross-validation RMSE (15.1471). Its test RMSE was approximately 32% lower than Multiple Linear Regression, but its R² indicates that only about 12.7% of the test-set price variation is explained. Therefore, I would not recommend automated pricing based on this model. Rare expensive products and limited product-specific predictors remain important limitations.

### 3. Classification — repeat-purchase prediction

Historical purchases before October 1, 2011 are used to build six customer-level predictors. The target indicates whether an identified historical customer made a positive-sales purchase from October 1 through November 30, 2011. Customers are separated using an 80/20 stratified split. Future purchases are used only to define the outcome, not the predictors.

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
| --- | ---: | ---: | ---: | ---: | ---: |
| Logistic Regression | **69.06%** | **0.6933** | 0.6290 | 0.6596 | **0.7489** |
| Tuned Decision Tree | 66.30% | 0.6319 | **0.7014** | **0.6648** | 0.7244 |
| Decision Tree | 62.85% | 0.6033 | 0.6435 | 0.6227 | 0.6291 |
| Majority baseline | 52.35% | 0.0000 | 0.0000 | 0.0000 | 0.5000 |

The Decision Tree was tuned using GridSearchCV with five-fold stratified cross-validation and F1 scoring. The search evaluated 72 combinations of maximum depth, minimum samples per split, minimum samples per leaf, and class weighting using only training customers.

Tuning improved the tree's F1 from 0.6227 to 0.6648. Logistic Regression achieved the highest accuracy and ROC-AUC, while the tuned tree identified more actual repeat purchasers. Model selection and decision thresholds should depend on campaign objectives and the costs of incorrect predictions.

### 4. Clustering — customer segmentation

K-Means was evaluated for two through six clusters using standardized, log-transformed historical customer features. The repeat-purchase outcome was excluded from clustering and used afterward to describe the groups. Two clusters were selected using silhouette analysis, and PCA was used for visualization.

| Customer profile | Higher engagement | Lower engagement |
| --- | ---: | ---: |
| Customers | 1,624 | 1,992 |
| Median orders | 4 | 1 |
| Median spending | £1,604.53 | £304.28 |
| Median recency (days) | 23.5 | 122.4 |
| Observed future repeat-purchase rate | 66.69% | 32.23% |

The selected silhouette score of 0.3525 indicates overlapping groups rather than perfectly separated customer types. The segments can help design loyalty and re-engagement experiments, but membership should not be treated as a permanent customer characteristic.

### 5. Association rule mining — market-basket analysis

Apriori was applied to 19,960 positive-sales invoices. Products are counted once per invoice, with a merchandise stock-code filter and the original invoice denominator retained. Itemsets are limited to three products, with minimum support of 2%, minimum confidence of 50%, and lift greater than 1.

The analysis identified **382 frequent itemsets and 61 qualifying association rules**. One of the highest-lift rules was:

**Pink Regency Teacup and Saucer → Green Regency Teacup and Saucer + Roses Regency Teacup and Saucer**

| Rule metric | Value |
| --- | ---: |
| Support | 2.71% |
| Confidence | 70.72% |
| Lift | 18.40 |

This pattern suggests a potential complementary-product recommendation or coordinated bundle. Association does not establish that offering the bundle will increase sales; a controlled experiment is needed.

## Practical recommendations

| Recommendation | How to evaluate it |
| --- | --- |
| Test targeted retention outreach for customers at risk of not returning | Incremental repeat purchases and campaign profit compared with a control group |
| Test loyalty incentives and re-engagement campaigns by customer segment | Retention lift, incentive cost, and customer opt-outs |
| Test coordinated product bundles and cross-selling | Incremental attachment rate, basket value, and gross margin |
| Improve pricing models using richer product attributes and stronger validation | Holdout MAE, RMSE, and R² on later periods and unseen products |

## Challenges, ethics, and limitations

- **Privacy:** Customer identifiers are pseudonymous, not necessarily anonymous. The public-ready package excludes the raw workbook and individual customer histories. Customer-level previews and exports were removed from the enhanced notebook.
- **Missing identifiers and geographic bias:** About one quarter of clean sales lines lack a customer ID, and UK revenue dominates the dataset. Identified customers and UK purchasing patterns may not represent all customers or markets.
- **Fairness:** Protected demographic characteristics are unavailable, so demographic fairness cannot be established. The enhanced notebook adds an exploratory UK versus non-UK Logistic Regression performance audit using each customer's most recent historical country. Groups with fewer than 30 held-out customers are suppressed. Audit results are pending a verified run.
- **Data leakage and generalization:** The enhanced notebook checks historical and future windows and customer split overlap. Regression's random row split can still place the same invoice or product in both partitions; classification evaluates distinct customers within a shared calendar period. Later-period and grouped validation would strengthen future evaluation.
- **Skew and computational cost:** Log transforms, scaling, regularization, a training-only CV subset, and Apriori's three-item limit help manage these issues without claiming to eliminate them.
- **Responsible use:** Historical associations are not causal. Marketing should respect consent and opt-outs, monitor model drift and group-level outcomes, and avoid automatic decisions based solely on predicted customer value.

## Repository structure

```text
MSCS_634_Project/
├── Final_Project.ipynb
├── Final_Report.pdf
├── Final_Presentation.pptx
├── Final_Presentation.pdf
├── Presentation_Script.md
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── README.md
└── outputs/
    ├── model_results.csv
    ├── cross_validation_results.csv
    ├── classification_results.csv
    ├── tuning_results.csv
    ├── clustering_scores.csv
    ├── cluster_profiles.csv
    ├── frequent_itemsets.csv
    └── association_rules.csv
```

The notebook contains the consolidated code, comments, tables, and visualizations, including sales trends, regression comparisons, confusion matrices, ROC curves, PCA clustering, and association-rule plots. The report provides detailed interpretation; the presentation and narration summarize the project for a 5–7-minute recording. The enhanced notebook also generates `outputs/geographic_audit.csv` when its audit cell runs successfully.

## Setup and reproduction

1. Download or clone this repository and open its root directory in VS Code.
2. Download `Online Retail.xlsx` from the [UCI dataset page](https://archive.ics.uci.edu/dataset/352/online+retail) and place it at `data/Online Retail.xlsx`. Create the `data` directory if needed.
3. Install dependencies in your Python environment:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Open [Final_Project.ipynb](Final_Project.ipynb) in VS Code with the Jupyter extension, select the Python environment used above, restart the kernel, and run all cells in order from the repository root. Alternatively, launch `jupyter notebook` from that directory.
5. Review the generated tables, plots, assertions, and aggregate CSV files in `outputs/`. Compare regenerated metrics with the saved results before committing any changes.

The notebook uses a fixed random seed of 42 for the main stochastic modeling steps. Runtime and small numerical differences may vary by computer and library version. The raw dataset and private customer-level outputs should remain excluded from Git; review generated files before publishing.

**Reproducibility status:** The enhanced notebook has passed syntax and notebook-structure validation, but a full execution was interrupted before completion. The metrics in this README and the existing aggregate outputs are from the executed earlier deliverables, not a newly verified final run. The geographic audit has no verified numerical results yet.


## Conclusion

This project demonstrated how different data mining techniques can answer complementary business questions using the same retail dataset. Classification and clustering provided useful starting points for retention strategies, while association rule mining uncovered opportunities for complementary-product recommendations. Regression illustrated why even the best-performing model may not be suitable for deployment. The overall findings support further validation and controlled business experiments rather than immediate automated decision-making.

## References

Chen, D. (2015). *Online Retail* [Data set]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33

Han, J., Pei, J., & Tong, H. (2022). *Data mining* (4th ed.). Elsevier.

Wu, D. (2024). *Data mining with Python*. Taylor & Francis.
