# 👥 Retail Customer Personality Segmentation

> **MIT IDSS Data Science & Machine Learning Certification Project**  
> Techniques: K-Means Clustering · PCA · Unsupervised Learning · Customer Profiling  
> Stack: Python · Pandas · NumPy · Scikit-learn · SciPy · Matplotlib · Seaborn

---

## 📌 Business Problem

A retail company with a rapidly growing customer base needs to understand **who their customers actually are** — not as a single homogeneous group, but as distinct segments with different behaviours, needs, and value to the business.

**Goal:** Use unsupervised machine learning to discover natural customer groupings and translate them into actionable marketing and product strategies — without any pre-defined labels.

---

## 📊 Dataset

| Property | Value |
|---|---|
| Total customers | 2,240 |
| Features | 29 |
| Missing values | 24 (Income column — handled via median imputation) |
| Feature types | Demographics, purchasing behaviour, product spend, campaign response, channel usage |

**Feature categories:**
- **Demographics:** Age, education, marital status, income, number of children
- **Spending:** Amount spent on wine, meat, fish, fruits, sweets, gold in last 2 years
- **Behaviour:** Number of purchases via web, catalogue, store; website visits per month
- **Engagement:** Accepted marketing campaigns (1–5), days since last purchase

---

## 🔍 Exploratory Data Analysis — Key Findings

- Income ranges widely (near zero to ~$160K) — significant customer diversity
- Wine and meat are the highest-spend product categories overall
- Customers with higher education levels and income tend to spend more
- Married/partnered customers represent the majority of the high-value segment
- Campaign acceptance rates are low overall — most customers ignore 3–5 campaigns

---

## 🔧 Methodology

### Step 1 — Data Preprocessing
- Handled 24 missing values in `Income` via median imputation
- Created derived features (e.g., customer age from year of birth, total children)
- Outlier detection and treatment using IQR method

### Step 2 — Feature Scaling
StandardScaler applied to all features before clustering — essential for distance-based algorithms like K-Means.

### Step 3 — PCA (Principal Component Analysis)
Dimensionality reduction applied before clustering to:
- Remove multicollinearity between related spending features
- Reduce noise and improve cluster separation
- Speed up computation on high-dimensional data

### Step 4 — K-Means Clustering
**Optimal k selection:**

| Method | Suggested k |
|---|---|
| Elbow Method | k = 2 |
| Silhouette Score | k = 2 (score: 0.247) |
| Tested alternatives | k = 3, 4, 7 |

k=2 consistently outperformed alternatives. Model fit time: 0.04 seconds.

---

## 📈 Cluster Profiles

### Cluster 0 — High-Value Segment 🏆
| Characteristic | Profile |
|---|---|
| Marital status | Married / partnered |
| Income | Higher than average |
| Spending | Highest on wine and meat products |
| Purchase channels | Active across web, catalogue and store |
| Campaign response | More responsive than Cluster 1 |

**Strategy:** Premium product focus, loyalty programmes, wine & gourmet bundles, catalogue campaigns.

### Cluster 1 — Growth Opportunity Segment 🌱
| Characteristic | Profile |
|---|---|
| Marital status | More diverse (divorced, single) |
| Income | Lower than Cluster 0 |
| Spending | Fewer purchases across all categories |
| Purchase channels | Primarily in-store |
| Campaign response | Lower, but untapped potential |

**Strategy:** Targeted promotions, entry-level product lines, special offers, discount campaigns to drive first purchases.

---

## 💡 Business Recommendations

1. **Don't treat all customers the same** — a two-segment strategy outperforms a one-size-fits-all approach
2. **Cluster 0 retention:** Invest in premium loyalty perks; these customers generate disproportionate revenue
3. **Cluster 1 conversion:** Test promotional campaigns with clear price incentives; low hanging fruit for incremental revenue
4. **Channel optimisation:** Cluster 0 is multi-channel; Cluster 1 skews in-store — align campaign delivery accordingly
5. **Next step:** Add RFM (Recency, Frequency, Monetary) analysis to further refine segments over time

---

## 🗂️ Repository Structure

```
retail-customer-segmentation/
│
├── notebook/
│   └── Genadi_Georgiev_Customer_Segmentation.ipynb
│
├── README.md
└── requirements.txt
```

---

## ⚙️ How to Run

```bash
# Clone the repo
git clone https://github.com/genadi1980/retail-customer-segmentation.git
cd retail-customer-segmentation

# Install dependencies
pip install -r requirements.txt

# Open the notebook
jupyter notebook notebook/Genadi_Georgiev_Customer_Segmentation.ipynb
```

---

## 📦 Requirements

```
pandas
numpy
matplotlib
seaborn
scikit-learn
scipy
jupyter
```

---

## 👤 Author

**Genadi Georgiev** — MIT IDSS Data Science & Machine Learning  
[LinkedIn](https://www.linkedin.com/in/genadi-georgiev-45a65261/) · [GitHub](https://github.com/genadi1980)
