# Ski Resort Market Segmentation with K-Means Clustering

Segmenting 375 U.S. and Canadian ski resorts into actionable market tiers using unsupervised machine learning.

## Business Problem

A travel-analytics company wants to understand the structure of the North American ski-resort market: which resorts compete with which, how pricing relates to mountain size, and how to target marketing by segment. There are no pre-defined categories, so this is an **unsupervised learning** problem — the goal is to let the data reveal its own natural groups.

## Data

375 ski resorts across the U.S. and Canada, each described by 11 attributes: location, peak/base elevation, vertical drop, skiable acres, number of trails and lifts, average annual snowfall, and adult lift-ticket price. *(Dataset provided for educational use.)*

## Approach

1. **Explore & profile** the data — structure, summary statistics, missing-value check
2. **Encode** categorical fields and **standardize** all features (essential for distance-based clustering)
3. **Correlation analysis** with a scatter-plot matrix and heatmap to understand feature relationships
4. Choose the number of clusters with the **elbow method** (k = 4)
5. Fit **K-Means**, interpret the cluster centroids on the original measurement scale
6. Visualize the segments in 2-D with **Principal Component Analysis (PCA)**

## Key Findings

The market naturally splits into **four business-meaningful tiers** along a size-and-price spectrum:

| Segment | Profile | Example resorts |
|---|---|---|
| **Small local hills** (205 resorts) | ~150 acres, ~29 trails, ~$57 tickets | Cloudmont, Hilltop |
| **Large premium mountains** (66) | ~1,870 acres, ~91 trails, ~$99 tickets | Alyeska, Lake Louise |
| **Destination mega-resorts** (18) | ~4,240 acres, ~171 trails, ~$166 tickets | Whistler Blackcomb, Heavenly |
| **High-base, modest-vertical** (86) | High elevation but smaller terrain, ~$59 tickets | Mt. Norquay, Eaglecrest |

**Business value:** the segments support tier-specific marketing (family/value messaging for local hills vs. destination packages for mega-resorts) and let analysts benchmark prices against true competitors within a segment rather than across a very heterogeneous market. Ticket price correlates strongly with mountain size (r ≈ 0.7), confirming that the market prices resorts on scale.

## Tools & Skills

**Python** · pandas · NumPy · scikit-learn (KMeans, StandardScaler, LabelEncoder, PCA) · Matplotlib · Seaborn

Feature scaling, elbow-method model selection, cluster interpretation, dimensionality reduction (PCA), correlation analysis, data visualization.

## How to Run

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook ski_resort_segmentation_kmeans.ipynb
```
