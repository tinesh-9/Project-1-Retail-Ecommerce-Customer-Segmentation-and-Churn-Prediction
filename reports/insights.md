# Axlero Customer Intelligence: Analysis and Business Insights

**Project:** Retail & E-commerce Customer Segmentation and Churn Analysis  
**Data basis:** The workbooks, segmentation notebook, exported segment workbook, model-evaluation workbook, and dashboard included in this repository.  
**Important context:** The source data is synthetic and intended for learning and demonstration. These findings are not verified commercial outcomes from real customers.

## 1. Executive summary

The project analyses a synthetic retail/e-commerce dataset containing 2,500 customer profiles, 120 products, 10,000 transaction records, 6,500 marketing-interaction records, and customer churn labels.

The RFM workflow uses delivered transactions from 1 January 2024 through 31 October 2025. It identifies 2,407 customers with purchase history and keeps 93 customers with no delivered purchase in that window separate from the clustering.

The main segmentation findings are:

- **Loyal Regulars** are the largest group (819 customers; 32.8% of all profiles) and contribute the largest revenue share (41.3%).
- **Champions** represent 14.0% of all profiles but contribute 30.9% of historical revenue. They have the highest average frequency and Monetary value.
- **Developing** customers are a sizeable growth opportunity: 752 customers (30.1%) with an average of 2.3 orders.
- **Lapsed / At-Risk** customers have the longest average inactivity (431.8 days) and the lowest average frequency (1.9 orders).
- Champions and Loyal Regulars together contribute **72.2% of historical purchasing-customer revenue**.

The original-data 60-day churn evaluation does not show useful discrimination from the available RFM features: the Logistic Regression RFM check has a cross-validated ROC-AUC of approximately **0.495**, and the evaluated RFM-based models in the model workbook do not meet the 0.750 target. Customer-level original-data predictions are withheld. The separate synthetic 30-day experiment reaches a holdout ROC-AUC of approximately **0.812**, but this is a generated-data demonstration and must not be treated as original-customer model performance.

## 2. Data and population

The main workbook is `data/interim/cleaned_data1.xlsx`.

| Dataset | Rows |
|---|---:|
| Customers | 2,500 |
| Products | 120 |
| Transactions | 10,000 |
| Marketing interactions | 6,500 |
| Customer churn labels | 2,500 |

The transaction table includes delivered, returned, and cancelled orders. The RFM notebook filters to delivered transactions only and restricts the dates to the defined observation window.

### RFM population

| Population | Customers | Treatment |
|---|---:|---|
| Customers with delivered purchase in the observation window | 2,407 | Included in RFM and K-Means |
| No delivered purchase in the observation window | 93 | Reported separately; not clustered |
| **Total customer profiles** | **2,500** | — |

The segmentation notebook uses a snapshot date of **31 October 2025** and an observation start date of **1 January 2024**. It retains **8,299 delivered transaction rows** in that period.

## 3. Data quality and preparation

The repository includes separate data-cleaning and EDA reports for customers, products, transactions, marketing interactions, and churn labels under `reports/data-cleaning-eda/`.

Important preparation points from the source material and segmentation notebook:

- Transaction status is filtered to `Delivered` for RFM calculations.
- Transactions after the 31 October 2025 snapshot are excluded from RFM feature construction.
- Customer-level Frequency and Monetary values were reconciled against the supplied pre-snapshot churn-label fields; both matched for all joined RFM customers.
- The notebook uses `net_revenue_inr` for Monetary.
- The source data-quality summary flags a pending discrepancy in the `net_amount_inr` calculation. The calculation rule should be confirmed before using that field as a financial source of truth.
- Some data fields, including marketing conversion and the separate synthetic modelling experiment, are simulated. Do not infer causal marketing impact from the simulated conversion field.

## 4. RFM feature engineering

RFM summarises customer purchasing behaviour using three measures:

| Feature | Definition in this project | Business interpretation |
|---|---|---|
| Recency | Days from 31 October 2025 to the customer's latest delivered transaction | Lower is more recent |
| Frequency | Number of unique delivered transaction IDs in the observation window | Higher indicates more repeat orders |
| Monetary | Sum of `net_revenue_inr` across delivered transactions in the observation window | Higher indicates greater historical spend |

### Overall RFM statistics

| Statistic | Recency (days) | Frequency (orders) | Monetary (INR) |
|---|---:|---:|---:|
| Mean | 179.2 | 3.4 | ₹55,439.5 |
| Median | 135.0 | 3.0 | ₹49,385.6 |
| Minimum | 0 | 1 | ₹1,897.4 |
| Maximum | 666 | 11 | ₹203,157.2 |

The observed correlations are:

| Feature pair | Correlation |
|---|---:|
| Recency and Frequency | -0.44 |
| Recency and Monetary | -0.35 |
| Frequency and Monetary | 0.78 |

Frequency and Monetary have a positive relationship: customers who order more often tend to have higher accumulated spend. Recency has a negative relationship with both, meaning more recent purchasers tend to have higher frequency and spend in this dataset.

## 5. Customer segmentation methodology

The implementation is in `notebooks/2_0_rfm_kmeans_segmentation.ipynb` and `src/features.py`.

### 5.1 Outlier treatment and scaling

- Monetary is capped at its 99th percentile, approximately **₹161,808**, for clustering.
- The original, uncapped Monetary field is retained for revenue reporting.
- `StandardScaler` is applied to Recency, Frequency, and capped Monetary. This gives each feature a comparable standardised scale before K-Means distance calculations.

### 5.2 Selecting K

The notebook evaluates K from 2 through 10 using inertia and Silhouette Score.

| K | Inertia | Silhouette |
|---:|---:|---:|
| 2 | 4016.7 | 0.372 |
| 3 | 2650.5 | 0.371 |
| 4 | 2105.7 | 0.319 |
| 5 | 1829.4 | 0.288 |
| 6 | 1560.2 | 0.306 |
| 7 | 1400.1 | 0.296 |
| 8 | 1274.1 | 0.297 |
| 9 | 1186.2 | 0.277 |
| 10 | 1103.0 | 0.275 |

**K = 4** is selected as a compromise for business interpretation and actionability. K = 2 and K = 3 have slightly higher silhouette scores, but produce coarser groupings. K = 4 is therefore not the silhouette-maximising choice. The K = 6 sensitivity check has a lower silhouette (0.306) than K = 4 (0.319).

The final K-Means model uses `n_clusters=4`, `n_init=10`, and `random_state=42`.

### 5.3 Cluster stability

The notebook compares the K = 4 assignments across alternative random seeds using Adjusted Rand Index (ARI):

| Comparison seed | ARI against the seed-42 baseline |
|---:|---:|
| 1 | 0.979 |
| 7 | 0.981 |
| 21 | 0.956 |
| 99 | 0.970 |

These values, all close to 1, indicate that the assignments are highly consistent across the tested random seeds.

### 5.4 Final segment profile

| Cluster | Segment | Customers | % of all 2,500 profiles | Avg. Recency | Avg. Frequency | Avg. Monetary | Total revenue (INR) | Revenue share |
|---:|---|---:|---:|---:|---:|---:|---:|---:|
| 0 | Loyal Regulars | 819 | 32.8% | 113.4 | 4.2 | ₹67,288.0 | ₹55,108,842.1 | 41.3% |
| 1 | Developing (low spend) | 752 | 30.1% | 127.2 | 2.3 | ₹30,483.8 | ₹22,923,806.8 | 17.2% |
| 2 | Champions | 351 | 14.0% | 95.1 | 6.3 | ₹117,523.7 | ₹41,250,806.6 | 30.9% |
| 3 | Lapsed / At-Risk | 485 | 19.4% | 431.8 | 1.9 | ₹29,194.5 | ₹14,159,330.5 | 10.6% |

The segment naming is performed after clustering by examining the cluster profiles. K-Means returns numeric cluster IDs; those IDs are not inherently meaningful customer categories.

The 93 never-purchased customers are an additional reporting group, not a fifth K-Means cluster. They represent 3.7% of the 2,500 profiles.

## 6. Segment-level insights and actions

### 6.1 Champions

- **351 customers** (14.0% of all profiles).
- Highest average frequency: **6.3 orders**.
- Highest average Monetary value: approximately **₹117,524**.
- Contribute **30.9% of historical revenue**.
- Recommended action: retain and reward with VIP benefits, loyalty perks, early access, and referral opportunities.

### 6.2 Loyal Regulars

- **819 customers** (32.8% of all profiles), the largest segment.
- Average frequency: **4.2 orders**.
- Average Monetary value: approximately **₹67,288**.
- Contribute **41.3% of historical revenue**, the largest segment revenue share.
- Recommended action: cross-sell and upsell relevant products, encourage repeat purchases, and build a pathway toward Champion behaviour.

### 6.3 Developing (low spend)

- **752 customers** (30.1% of all profiles).
- Average frequency: **2.3 orders**.
- Average Monetary value: approximately **₹30,484**.
- Contribute **17.2% of historical revenue**.
- The workbook's chart insights indicate that 79% have two or three orders (591 of 752).
- Recommended action: focus on second- and third-purchase conversion using bundles, personalised recommendations, and post-purchase follow-ups.

### 6.4 Lapsed / At-Risk

- **485 customers** (19.4% of all profiles).
- Highest average recency: **431.8 days**.
- Lowest average frequency: **1.9 orders**.
- Average Monetary value: approximately **₹29,194**.
- Contribute **10.6% of historical revenue**.
- The workbook's chart insights report that this segment begins at approximately 266 days of inactivity.
- Recommended action: run targeted win-back campaigns. Most customers can be addressed with low-cost automated journeys, while the 18 high-spend outliers identified in the workbook may merit personal outreach.

### 6.5 Never purchased

- **93 customers** (3.7% of all profiles).
- No delivered purchase in the observation window, so Recency, Frequency, and Monetary cannot be meaningfully used to cluster them.
- Recommended action: onboarding communication, product education, and a first-purchase offer.

## 7. Additional behavioural findings

The segmentation workbook's chart insights report:

- Customers who ordered within the last 100 days have median spend of about **₹59,000**, compared with about **₹28,000** for customers inactive for 300+ days.
- Of 289 customers with spend of at least ₹100,000, 83% ordered within the last 180 days.
- There are 313 one-time buyers (about 13% of purchasing customers): 125 are Developing and 188 are Lapsed. None are Champions.
- Approximately 232 Champions and Loyal Regulars (50 Champions and 182 Loyal Regulars) have been inactive for 180+ days. Their historical spend is estimated at about **₹1.85 crore**. This supports a proactive retention watch-list, although historical spend is not a forecast of future value.
- Median Monetary values by segment are approximately ₹113,000 for Champions, ₹66,000 for Loyal Regulars, ₹29,000 for Developing, and ₹25,000 for Lapsed / At-Risk. Developing and Lapsed overlap in spend; their difference is driven more by recency and repeat-purchase behaviour.

These chart-level findings are descriptive associations in the supplied synthetic dataset, not causal effects.

## 8. Original-data churn analysis: 60-day target

### 8.1 Target distribution

The `churn_60d` target is defined as no delivered purchase during the 60 days after the 31 October 2025 snapshot.

| Label | Meaning | Customers | Share |
|---:|---|---:|---:|
| 1 | No delivered purchase in the next 60 days | 1,760 | 73.1% |
| 0 | At least one delivered purchase in the next 60 days | 647 | 26.9% |

Because the target is imbalanced, a majority-class classifier can reach 73.1% accuracy simply by predicting churn for every customer. Accuracy alone is therefore not sufficient to establish useful model performance.

### 8.2 Churn by RFM segment

| Segment | 60-day churn rate |
|---|---:|
| Champions | 71.2% |
| Loyal Regulars | 72.4% |
| Developing (low spend) | 73.7% |
| Lapsed / At-Risk | 74.8% |
| Overall purchasing-customer base | 73.1% |

The spread between the lowest and highest segment rates is only about 3.6 percentage points. The segment labels should therefore be treated as customer activity/value descriptions, not validated churn-risk categories.

### 8.3 Original-data model evaluation

The model-evaluation workbook reports the following cross-validation summary:

| Model | Mean ROC-AUC | Accuracy | Precision | Recall | F1 | 0.750 ROC-AUC target |
|---|---:|---:|---:|---:|---:|---|
| Logistic Regression | 0.4946 | 51.4% | 73.3% | 53.0% | 0.614 | Not met |
| Random Forest | 0.4821 | 61.3% | 72.7% | 75.4% | 0.740 | Not met |
| Extra Trees | 0.4957 | 55.4% | 73.2% | 61.5% | 0.669 | Not met |
| Gradient Boosting | 0.4831 | 72.2% | 73.1% | 98.1% | 0.838 | Not met |
| Majority-class baseline | 0.5000 | 73.1% | 73.1% | 100.0% | 0.845 | Not met |

The best evaluated model ROC-AUC is approximately **0.496** (Extra Trees), which is close to random discrimination and below the 0.750 target. Some models have apparently high accuracy, recall, or F1 because of the high prevalence of the churn class; these metrics do not establish good ranking performance.

The workbook marks the original-data customer-level predictions as withheld because the models failed validation. They should not be used to create customer-level churn lists or launch targeting campaigns.

### 8.4 Recommended next steps for churn modelling

1. Confirm whether the business target is 30-day or 60-day churn; these are different outcomes.
2. Define historical observation dates and build features using only information available on or before each cutoff.
3. Create labels only from the agreed future window after each cutoff.
4. Exclude future purchase counts, future recency, future segments, and label-derived fields to prevent leakage.
5. Use chronological train, validation, and test splits so the final evaluation reflects future deployment.
6. Add pre-cutoff behavioural features such as 30/60/90/180-day orders and spend, purchase gaps, AOV, trends, returns, cancellations, and engagement.
7. Handle class imbalance only within training folds where justified.
8. Report ROC-AUC, PR-AUC, precision, recall, F1, confusion matrix, and calibration; choose the threshold based on business costs.
9. Evaluate the frozen final model once on an untouched later time period before making performance claims.

## 9. Separate synthetic churn experiment: 30-day target

The model-evaluation workbook and dashboard contain a separate **6,000-customer synthetic experiment** with a simulated 30-day churn target. This population is distinct from the 2,407 purchasing customers used for the original RFM and 60-day churn analysis.

### 9.1 Synthetic model comparison

| Model | 5-fold CV ROC-AUC | Holdout ROC-AUC | Holdout PR-AUC | Accuracy | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Logistic Regression | 0.7966 ± 0.0181 | **0.8117** | 0.7726 | 73.6% | 69.0% | 69.8% | 0.694 |
| Extra Trees | 0.7938 ± 0.0211 | 0.8057 | 0.7658 | 74.2% | 70.4% | 68.6% | 0.695 |
| Gradient Boosting | 0.7888 ± 0.0165 | 0.8032 | 0.7643 | 73.4% | 72.4% | 61.3% | 0.664 |
| Random Forest | 0.7874 ± 0.0170 | 0.8000 | 0.7544 | 73.4% | 70.5% | 65.3% | 0.678 |

Logistic Regression is selected in this synthetic experiment because it has the highest holdout ROC-AUC among the compared models. The methodology sheet explains that the synthetic target is probabilistically generated from behavioural variables also supplied as predictors. The result therefore demonstrates a modelling workflow on generated relationships; it is not validation on real customer behaviour or the original customer dataset.

### 9.2 Synthetic test-set prediction summary

| Measure | Result |
|---|---:|
| Held-out test customers | 1,500 |
| Predicted churn | 651 (43.4%) |
| Mean churn probability | 48.14% |
| High risk (probability ≥75%) | 302 (20.1%) |
| Medium risk (50% to <75%) | 349 (23.3%) |
| Low risk (<50%) | 849 (56.6%) |

Confusion matrix:

| Actual / predicted | Predicted no churn | Predicted churn |
|---|---:|---:|
| Actual no churn | 655 | 202 |
| Actual churn | 194 | 449 |

### 9.3 Synthetic dashboard segment profile

| Segment | Customers | Share | Avg. recency (days) | Avg. frequency | Avg. Monetary (source units) | Revenue share | 30-day synthetic churn |
|---|---:|---:|---:|---:|---:|---:|---:|
| Champions | 435 | 7.25% | 50.26 | 10.89 | 3,506.86 | 25.50% | 34.71% |
| Loyal Regulars | 1,626 | 27.10% | 37.73 | 7.55 | 1,342.95 | 36.51% | 30.63% |
| Developing | 2,783 | 46.38% | 35.41 | 3.02 | 502.38 | 23.37% | 35.11% |
| Lapsed / At-Risk | 1,156 | 19.27% | 105.60 | 4.38 | 756.44 | 14.62% | 82.01% |
| **Total** | **6,000** | **100.00%** | **50.64** | **5.08** | **996.95** | **100.00%** | **42.90%** |

In this separate synthetic population, Lapsed / At-Risk has a higher 30-day churn rate (82.01%) than the other segments (30.63%–35.11%). Loyal Regulars contribute the largest revenue share (36.51%). These findings apply only to the synthetic dashboard experiment and must not be substituted for the original-data 60-day segment rates.

## 10. Consolidated business recommendations

| Priority | Customer group / issue | Recommended action | Evidence / rationale |
|---:|---|---|---|
| 1 | Champions | Protect with VIP rewards, early access, loyalty benefits, and referral opportunities | 14.0% of all profiles contribute 30.9% of historical revenue |
| 2 | Loyal Regulars | Cross-sell, upsell, and encourage additional purchase frequency | Largest segment; contributes 41.3% of revenue |
| 3 | Developing | Improve second- and third-purchase conversion with bundles and follow-ups | 752 customers; workbook reports 79% have two or three orders |
| 4 | Valuable customers inactive for 180+ days | Create a proactive retention watch-list | 232 Champions and Loyal Regulars have 180+ days of inactivity and approximately ₹1.85 crore historical spend |
| 5 | Lapsed / At-Risk | Run low-cost automated win-back journeys; prioritise high-spend outliers for personal outreach | Longest average recency; workbook identifies 18 high-spend outliers |
| 6 | Never purchased | Run onboarding and first-purchase activation | 93 customers have no purchase history in the observation window |
| 7 | Churn modelling | Withhold original-data customer-level scores until the modelling design is corrected and validated | Best original-data ROC-AUC is approximately 0.496 |
| 8 | Data quality | Reconcile the net-amount calculation and confirm the churn horizon | Source workbook flags a pending net-amount discrepancy; materials include 30-day and 60-day targets |

## 11. Limitations and presentation cautions

1. **Synthetic source data:** Do not describe the results as actual commercial performance by real Axlero customers.
2. **Different populations:** Keep the 2,500-profile base, 2,407-customer RFM subset, and 6,000-customer synthetic modelling experiment distinct.
3. **Different churn horizons:** The original label is 60-day churn; the separate synthetic experiment uses 30-day churn.
4. **RFM is not churn prediction:** Original-data segment churn rates are similar, and the RFM-based churn model does not achieve useful discrimination.
5. **Synthetic model metrics are not original-data validation:** The 0.8117 holdout ROC-AUC belongs only to the generated 6,000-record experiment.
6. **Moderate cluster separation:** The K = 4 Silhouette Score is 0.319. Segments are useful summaries, not absolute boundaries between customer types.
7. **K choice is business-led:** K = 2 and K = 3 have higher silhouette scores; K = 4 is retained for more actionable business groupings.
8. **Pending net-amount discrepancy:** The `net_amount_inr` issue should be reconciled before treating it as a financial source of truth.
9. **Simulated marketing conversion:** Avoid causal claims about marketing-channel or campaign effectiveness.
10. **Historical revenue is not a forecast:** Revenue shares describe the observation period and do not guarantee future revenue.

## 12. Conclusion

The RFM analysis indicates that historical revenue is concentrated in Loyal Regulars and Champions, who together account for 72.2% of purchasing-customer revenue. Loyal Regulars are the largest revenue contributor, while Champions have the highest average frequency and spend. Developing customers provide a repeat-purchase growth opportunity, and Lapsed / At-Risk customers are candidates for reactivation efforts. The 93 never-purchased customers should receive a separate first-purchase onboarding journey.

The segmentation is stable across tested random seeds, but its K = 4 silhouette score indicates moderate separation. Most importantly, the original 60-day churn evaluation does not support reliable customer-level churn predictions from the available RFM features. The separate 30-day synthetic experiment is useful as a modelling demonstration only. A production churn model requires a confirmed target definition, leakage-free historical features, time-based validation, and an untouched later test period.

## 13. Source files used

- `data/interim/cleaned_data1.xlsx` — source tables, data dictionary, data-quality summary, and EDA material.
- `data/processed/customer_segments.xlsx` — customer-level RFM and cluster output, segment summary, never-purchased population, and insights.
- `data/processed/FINAL_Axlero_Churn_Analysis.xlsx` — original-data model evaluation, corrected findings, next steps, and separate synthetic experiment.
- `notebooks/2_0_rfm_kmeans_segmentation.ipynb` — executable RFM and K-Means workflow, candidate-K metrics, cluster stability, and churn limitation check.
- `src/features.py` — Python script version of the segmentation workflow.
- `Axlero_Interactive_Dashboard.html` and `reports/Axlero_Interactive_Dashboard.html` — interactive dashboard views and synthetic demonstration.
- `reports/data-cleaning-eda/` — data cleaning and EDA reports.
- `reports/figures/` and `Power_BI_Dashboard/Screenshots/` — analysis charts and dashboard screenshots.
