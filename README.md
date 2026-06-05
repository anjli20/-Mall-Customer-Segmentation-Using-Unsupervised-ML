# Mall Customer Segmentation Using Unsupervised ML

Shopping malls serve hundreds of customers daily, but treat them all the same way. This is inefficient and misses revenue opportunities. 
This project uses **Unsupervised Machine Learning** to automatically discover **5 natural customer segments** from 200 customers — with no 
pre-defined labels — and builds a complete **marketing intelligence system** around them.

##  Dataset

| Detail | Information |
|--------|-------------|
| File | `Mall_Customers.csv` |
| Source | Kaggle — Customer Segmentation Tutorial |
| Records | 200 |
| Features | 5 columns |
| Labels | None (Unsupervised problem) |

### Columns

| Column | Type | Description |
|--------|------|-------------|
| `CustomerID` | Integer | Unique customer ID |
| `Gender` | Categorical | Male / Female |
| `Age` | Integer | Age (18 to 70) |
| `Annual Income (k$)` | Integer | Annual income in thousands |
| `Spending Score (1-100)` | Integer | Mall-assigned spending behavior score |

## Algorithms Used

### Clustering Algorithms

| Algorithm | Type | Silhouette | Purpose |
|-----------|------|------------|---------|
| **K-Means (K=5)** | Hard | **0.5547** | Main segmentation |
| Hierarchical | Hard | 0.5538 | Validate with dendrogram |
| DBSCAN | Density | 0.3876 | Outlier detection |
| **Gaussian Mixture** | Soft | 0.5537 | Probabilistic assignments |
| Mean Shift | Density | 0.4641 | Auto K discovery |

### Methods to Find Optimal K

| Method | Result | Agreed K=5? |
|--------|--------|-------------|
| Elbow (WCSS) | Clear bend at K=5 | Yes |
| Silhouette Score | Peak at K=5 (0.5547) | Yes |
| Davies-Bouldin | Lowest at K=5 (0.5722) | Yes |
| GMM BIC Score | Lowest at K=5 (1058.65) | Yes |
| Calinski-Harabasz | Peak at K=9 | Partial |


##  Key Results

### 5 Customer Segments

| Segment | Count | % | Avg Income | Avg Score | CLV Score | Priority |
|---------|-------|---|------------|-----------|-----------|----------|
|  **VIP Customers** | 39 | 19.5% | $86,540 | 82.1 | **69.2** | ⭐⭐⭐⭐⭐ |
|  **Careful Savers** | 35 | 17.5% | $88,200 | 17.1 | 44.8 | ⭐⭐⭐⭐ |
|  **Average Customers** | 81 | 40.5% | $55,300 | 49.5 | 47.1 | ⭐⭐⭐ |
|  **Reckless Spenders** | 22 | 11.0% | $25,730 | 79.4 | 46.2 | ⭐⭐⭐ |
|  **Budget Customers** | 23 | 11.5% | $26,300 | 20.9 | 26.9 | ⭐⭐ |

### Final Metrics

  K-Means Silhouette  : 0.5547  (well separated)         
  GMM Silhouette      : 0.5537  (confirms K-Means)       
  Cluster Stability   : 0.0000  std (perfectly stable)   
  Classifier Accuracy : 95.0%   (new customer pred)      
  Outliers Found      : 8       (Ultra-VIP + Ultra-Saver) 

## Key Findings

### Segment Transition Roadmap

| From | To | CLV Gain | Priority |
|------|----|----------|----------|
| Budget Customers | Average Customers | **+20.2** | Medium |
| Average Customers | VIP Customers | **+22.2** | High |
| Reckless Spenders | Average Customers | +0.8 | Low |
| **Careful Savers** | **VIP Customers** | **+24.4** | **Highest** |
| VIP Customers | Retain as VIP | — | Maintain |

### Special Outlier Finding

| Group | Count | Avg Income | Avg Score | Recommended Action |
|-------|-------|------------|-----------|-------------------|
| Ultra-VIP | 4 | $121,500 | 76.3 | Dedicated account manager |
| **Ultra-Saver** | **4** | **$124,000** | **17.5** | **Top priority conversion** |

> **Ultra-Savers earn more than any other group but spend almost nothing.**
> These 4 customers represent the biggest single revenue opportunity.

### Marketing Strategy by Segment

| Segment | Action | Key Offer |
|---------|--------|-----------|
|  VIP | Retain with exclusivity | VIP lounge, personal shopper |
|  Careful Savers | Convert high income to spending | Quality guarantee, luxury previews |
|  Average | Loyalty to grow spending | Points system, VIP upgrade path |
|  Reckless | Sustainable spending habits | Payment plans, budget tools |
|  Budget | Volume through affordability | Bundle deals, clearance sales |

##  Limitations

| Limitation | Details |
|------------|---------|
| No transaction history | CLV is proxy-based not actual purchase data |
| 200 records only | Larger dataset would give more reliable segments |
| 3 features used | Real-world segmentation uses purchase history, visit frequency |
| Static data | No time-series component, cannot track segment changes over time |
| 3 cities only | Dataset limited to one mall — not generalizable across locations |
