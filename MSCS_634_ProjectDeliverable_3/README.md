# MSCS 634 — Project Deliverable 3: Classification, Clustering, and Pattern Mining

**Student:** Corey Hyde  
**Course:** MSCS-634-A01 — Advanced Big Data and Data Mining

## Project overview
This deliverable continues my work with the UCI Online Retail dataset. In Deliverable 1, I cleaned and explored the data. In Deliverable 2, I compared regression models to predict UnitPrice. For this deliverable, I focused on predicting customer repeat purchases, identifying customer segments, and finding products frequently purchased together.

The original dataset contains 541,909 rows and eight fields. After removing duplicate records, canceled invoices, invalid quantities and prices, and missing essential transaction information, 524,878 positive-sales rows remained. Of these, 132,186 rows lacked customer IDs; I excluded them only from customer-level analysis, not from basket analysis.

## Classification and hyperparameter tuning
I created six historical customer features: recency, number of orders, total spending, items purchased, unique products, and average order value. I used purchases before October 1, 2011, to predict whether an existing customer made another purchase in October or November 2011. This avoided using future information as a predictor and excluded the incomplete December period from the label.

There were 3,616 historical customers, with an overall repeat-purchase rate of approximately 47.7%. I used a stratified 80/20 customer-level split with 2,892 training customers and 724 test customers. Logistic Regression and Decision Tree models were compared with a majority-class baseline. I used GridSearchCV to evaluate 72 Decision Tree configurations with five stratified training-only folds, optimizing F1. The selected parameters were maximum depth 5, minimum leaf size 15, minimum split size 2, and balanced class weights. Mean cross-validation F1 was 0.6470.

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Majority baseline | 0.5235 | 0.0000 | 0.0000 | 0.0000 | 0.5000 |
| Logistic Regression | **0.6906** | **0.6933** | 0.6290 | 0.6596 | **0.7489** |
| Decision Tree | 0.6285 | 0.6033 | 0.6435 | 0.6227 | 0.6291 |
| Tuned Decision Tree | 0.6630 | 0.6319 | **0.7014** | **0.6648** | 0.7244 |

Tuning improved Decision Tree F1 by 4.21 percentage points and increased recall. Logistic Regression had the best accuracy and ROC-AUC, while the tuned tree had the best F1. The most important tuned-tree feature was historical order count. The notebook includes confusion matrices, ROC curves, model comparison charts and feature importance. These results could support customer retention campaigns, but the models would need later-period validation before being used in production.

## Customer clustering
I applied K-Means to log-transformed, standardized historical customer features without using the classification label. I compared two through six clusters and selected two clusters because they had the highest silhouette score (0.3525). PCA was used only to visualize the clusters.

| Cluster | Customers | Median orders | Median spending | Median recency (days) | Observed future repeat rate |
|---|---:|---:|---:|---:|---:|
| 0 — Higher engagement | 1,624 | 4 | £1,604.53 | 23.5 | 66.69% |
| 1 — Lower engagement | 1,992 | 1 | £304.28 | 122.4 | 32.23% |

Cluster 0 consists of customers with more frequent, recent, and higher-value purchases. Cluster 1 contains customers with fewer purchases and longer periods of inactivity. A retailer could test loyalty rewards for the first group and re-engagement offers for the second. The silhouette score indicates some separation, but the groups are not perfectly distinct.

## Association rule mining
I implemented Apriori with downward-closure pruning on 19,960 positive-sales invoices. To focus on merchandise, I retained five-digit product codes optionally followed by letters, while preserving all invoices in the support denominator. Itemsets were limited to three products. The thresholds were 2% support, 50% confidence, and lift greater than 1.

The analysis produced 382 frequent itemsets and 61 association rules. The top rule by lift was:

**Pink Regency Teacup and Saucer (22698) → Green Regency Teacup and Saucer (22697) + Roses Regency Teacup and Saucer (22699)**

| Support | Confidence | Lift |
|---:|---:|---:|
| 2.71% | 70.72% | 18.40 |

Customers purchasing the pink version frequently bought both matching variants in the same invoice. The retailer could test a matching product bundle or complementary recommendations. Support and confidence help assess how often a pattern occurs, while lift accounts for the overall popularity of the consequent. These associations do not establish that a recommendation would cause an additional purchase.

## Challenges and how I addressed them
- **Data quality:** I followed the cleaning rules from my earlier work and did not fabricate missing customer IDs.
- **Data leakage:** Historical predictors and future outcomes were separated, and tuning used only training customers. The holdout evaluates other customers in the same time window, not a later time period.
- **Skew and outliers:** Log transformations reduced the impact of extreme spending and order quantities without deleting legitimate large orders. Scaling was used for Logistic Regression and K-Means.
- **Model selection:** I considered multiple evaluation metrics rather than relying only on accuracy. The best model depends on whether F1, accuracy, or ROC-AUC is the priority.
- **Clustering limitations:** K-Means assumes relatively compact groups, and two-dimensional PCA may conceal some overlap.
- **Pattern mining efficiency:** Apriori pruning and a three-product limit reduced candidate combinations. The support threshold and merchandise-code filter may exclude niche or unusual products.
- **Generalizability:** The dataset represents one historical retailer; future-period validation and controlled marketing experiments are necessary before deployment.

## Setup
1. Clone or download this repository.
2. Obtain `Online Retail.xlsx` from https://archive.ics.uci.edu/dataset/352/online+retail and place it in `data/` if it is not already present.
3. Install dependencies using `pip install -r requirements.txt`.
4. Open `Project_Deliverable_3.ipynb` in Jupyter or VS Code and run all cells from the repository root.

## Repository files
- `Project_Deliverable_3.ipynb` — executed notebook with code, explanations, charts, and results.
- `outputs/classification_results.csv` — held-out classification metrics.
- `outputs/tuning_results.csv` — full grid-search results.
- `outputs/clustering_scores.csv` — cluster evaluation metrics.
- `outputs/cluster_profiles.csv` — original-scale cluster summaries.
- `outputs/frequent_itemsets.csv` — frequent product itemsets.
- `outputs/association_rules.csv` — qualifying association rules.
- `requirements.txt` — Python dependencies.
- `data/README.md` — dataset acquisition instructions.
- `.gitignore` — excludes raw Excel data and local Python/Jupyter files. The original dataset is included in the downloadable ZIP for convenience.

## References
Chen, D. (2015). *Online Retail* [Data set]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33

Han, J., Pei, J., & Tong, H. (2022). *Data mining* (4th ed.). Elsevier.

Wu, D. (2024). *Data mining with Python*. Taylor & Francis.
