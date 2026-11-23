# MSCS 634 – Lab 5: Clustering Techniques Using DBSCAN and Hierarchical Clustering

## Purpose
In this lab, I applied Hierarchical Clustering and DBSCAN to the sklearn Wine dataset. The goal was to compare how both methods group the data and how parameter choices affect the results.

## What I did
- Loaded and explored the Wine dataset (`head`, `info`, `describe`).
- Standardized all features before clustering.
- Ran Agglomerative Hierarchical Clustering with several `n_clusters` values.
- Created a Ward dendrogram and PCA cluster plots.
- Ran DBSCAN with multiple `eps` and `min_samples` combinations.
- Evaluated results with Silhouette, Homogeneity, and Completeness scores (plus ARI as an extra check).

## Key insights
- Hierarchical clustering with `k=3` gave the most balanced result in my tests.
- DBSCAN was very sensitive to parameter settings. Small changes in `eps` and `min_samples` changed cluster count and noise a lot.
- Higher `eps` usually reduced noise by connecting more points, while higher `min_samples` made it harder for points to qualify as part of a cluster.
- The dendrogram helped visualize where major merges happened, and PCA plots made cluster/noise behavior easier to see.

## Challenges and decisions
The biggest challenge was tuning DBSCAN. Some settings labeled too many points as noise, while others merged too much. I kept the process consistent by using standardized features and comparing multiple metrics instead of relying on one score.

## Files in this repository
- `MSCS_634_Lab_5.ipynb` – completed notebook with analysis and visualizations
- `README.md` – lab summary and findings
