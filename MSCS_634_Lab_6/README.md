# MSCS 634 Lab 6: Association Rule Mining with Apriori and FP-Growth

## 1. Project overview
This project completes Lab 6 for MSCS 634 using association rule mining on the UCI Online Retail dataset. I cleaned retail transaction data, transformed it into invoice-level baskets, compared Apriori and FP-Growth, generated association rules, and interpreted practical business use cases.

## 2. Student and course information
- Student: Corey Hyde
- Course: MSCS 634 – Advanced Big Data and Data Mining
- Assignment: Lab 6: Association Rule Mining with Apriori and FP-Growth

## 3. Dataset description and source
- Dataset: UCI Online Retail (`Online Retail.xlsx`)
- Scope used: United Kingdom transactions
- Official dataset link: https://archive.ics.uci.edu/dataset/352/online+retail

## 4. Repository structure
- `MSCS_634_Lab_6.ipynb` — full notebook with code, analysis, and outputs
- `README.md` — documentation and final results summary
- `requirements.txt` — required Python dependencies
- `.gitignore` — excludes virtual env, local datasets, and temp artifacts

## 5. Installation and execution instructions
1. Create and activate a virtual environment.
2. Install dependencies:
	- `python -m pip install -r requirements.txt`
3. Execute the notebook from a fresh kernel (or run):
	- `python -m jupyter nbconvert --to notebook --execute --inplace MSCS_634_Lab_6.ipynb`
4. If `Online Retail.xlsx` is missing, the notebook downloads it from UCI automatically.

## 6. Data preprocessing methodology
I used this preprocessing pipeline:
- Removed rows missing essential values: `InvoiceNo`, `StockCode`, `Description`, `Country`, `Quantity`, `UnitPrice`
- Filtered to United Kingdom only
- Removed canceled invoices (`InvoiceNo` starting with `C`)
- Removed nonpositive quantities and unit prices
- Removed non-product administrative codes
- Removed exact duplicate records
- Used `InvoiceNo` as transaction id and `StockCode` as product id
- Built a Boolean basket matrix for frequent pattern mining

Actual dataset size summary from executed notebook:
- Rows before cleaning: **541,909**
- Rows after cleaning: **478,902**
- Transactions after cleaning: **17,901**
- Unique products after cleaning: **3,797**

## 7. Apriori and FP-Growth methodology
- Minimum support: **0.02**
- Selected confidence threshold: **0.50**
- Runtime measurement: `time.perf_counter()`
- Each algorithm run 3 times; median runtime reported
- Support-based singleton prefiltering used to reduce mining memory while preserving the original transaction denominator
- Apriori and FP-Growth both used the same basket matrix and thresholds
- Programmatic equivalence checks applied for itemsets and rules

## 8. Key findings and actual numerical results
From the executed notebook outputs:
- Apriori frequent itemsets: **414**
- FP-Growth frequent itemsets: **414**
- Apriori association rules: **77**
- FP-Growth association rules: **77**
- Frequent itemset/support equivalence: **True**
- Rule/metric equivalence: **True**

## 9. Meaningful association rules and their business implications
Three meaningful rules from the executed notebook:
1. **WOODEN STAR CHRISTMAS SCANDINAVIAN [22578] → WOODEN HEART CHRISTMAS SCANDINAVIAN [22577]**
	- Support: **2.06%**, Confidence: **76.83%**, Lift: **27.019**
2. **GREEN REGENCY TEACUP AND SAUCER [22697] + ROSES REGENCY TEACUP AND SAUCER [22699] → PINK REGENCY TEACUP AND SAUCER [22698]**
	- Support: **2.75%**, Confidence: **70.29%**, Lift: **17.923**
3. **PINK REGENCY TEACUP AND SAUCER [22698] + ROSES REGENCY TEACUP AND SAUCER [22699] → GREEN REGENCY TEACUP AND SAUCER [22697]**
	- Support: **2.75%**, Confidence: **90.28%**, Lift: **17.339**

Practical implications tied to these products:
- The two Scandinavian Christmas decorations can be bundled or co-promoted because they repeatedly appear together on invoices.
- The Regency teacup combinations support a targeted recommendation flow: when two color variants appear in an invoice, the third color can be promoted immediately.
- Inventory planning can group these related decorative and teacup products together during replenishment windows to reduce stock mismatches.

Association does not prove causation.

## 10. Algorithm performance comparison
Median execution time from notebook (3-run median):
- Apriori: **0.293447 seconds**
- FP-Growth: **2.011720 seconds**

In this execution, Apriori had a **85.41% reduction in execution time** relative to FP-Growth.

## 11. Challenges and decisions
The raw transactional data included cancellations, administrative lines, missing essential fields, duplicate lines, and many very low-frequency products. If these were left in place, the basket matrix would include non-product behavior and unnecessary sparsity. I addressed this by filtering to valid UK invoices, removing cancellations and administrative stock codes, dropping exact duplicates, and enforcing positive quantity and price. I also filtered singleton products below the support threshold for mining to reduce candidate pressure while keeping the full transaction denominator for support calculations.

## 12. Conclusion
On this cleaned UK subset, Apriori and FP-Growth produced equivalent frequent itemsets and association rules under the same thresholds. In this measured run, Apriori completed in less time, with a substantial execution-time reduction relative to FP-Growth after low-support products were filtered from the mining matrix. The strongest rules were product-specific and operationally useful, especially for Scandinavian seasonal decorations and Regency teacup color combinations. These patterns are best treated as testable signals for merchandising and recommendation strategy rather than causal claims.
