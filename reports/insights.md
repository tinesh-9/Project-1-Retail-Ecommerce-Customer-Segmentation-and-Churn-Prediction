# Axlero Customer Intelligence: Combined Data, Segmentation & Churn Insights

**Prepared from:** `cleaned_data1.xlsx`, `customer_segments.xlsx`, `FINAL_Axlero_Churn_Analysis.xlsx`, and `Axlero_Interactive_Dashboard.html`  
**Purpose:** Consolidate the customer, product, transaction, marketing, RFM segmentation, churn-model, and dashboard findings into one Markdown report.

---

## 1. Executive summary

The supplied workbooks contain a 2,500-customer retail/e-commerce practice dataset with 120 products, 10,000 transaction records, 6,500 marketing interactions, and a forward-looking 60-day churn label. The RFM segmentation workbook covers the **2,407 customers with purchase history**; the other **93 customers who had never purchased** are listed separately and are not assigned to an RFM cluster.

The four RFM segments show a clear difference in customer value and purchasing behaviour:

- **Champions and Loyal Regulars** are 46.8% of all 2,500 customers but contribute 72.2% of historical revenue.
- **Developing and Lapsed / At-Risk** customers are 49.5% of all customers but contribute 27.8% of historical revenue.
- Champions have the highest average monetary value and frequency. Loyal Regulars are the largest revenue-contributing segment.
- Developing customers are the largest growth opportunity by count; Lapsed / At-Risk customers have the longest inactivity and are suitable for low-cost reactivation, with personal outreach reserved for high-spend outliers.

The original 60-day churn analysis does **not** demonstrate useful churn discrimination: the best evaluated RFM model has a mean cross-validation ROC-AUC of about **0.496**, close to random ranking and below the 0.750 benchmark. Its customer-level predictions are correctly withheld in the workbook. A separate synthetic 30-day experiment reaches a holdout ROC-AUC of **0.812**, but that result applies only to simulated data and must not be represented as performance on the supplied 2,407-customer dataset.

## 2. Source files and dataset reconciliation

| Source | Contents found | Population / target | How it is used in this report |
|---|---|---|---|
| `cleaned_data1.xlsx` | Customers, products, transactions, marketing interactions, churn labels, data dictionary, README, EDA and data-quality summary | 2,500 customer profiles; 60-day forward churn label | Base dataset profile, operations, marketing and cleaning context |
| `customer_segments.xlsx` | Customer RFM features, scores, cluster IDs, segment labels, segment summary, never-purchased list and chart insights | 2,407 purchasing customers + 93 never-purchased customers | Main RFM and segment interpretation |
| `FINAL_Axlero_Churn_Analysis.xlsx` | Original-data model evaluation, corrected findings, withheld customer predictions, plus separate synthetic experiment sheets | 2,407 original RFM records; separate 6,000-row synthetic experiment and 1,500-row synthetic test set | Original 60-day model result and separate synthetic-model result |
| `Axlero_Interactive_Dashboard.html` | Interactive overview, RFM, churn, recommendations and prediction pages; data embedded in the HTML | 6,000 synthetic customers; 1,500 test predictions; 30-day synthetic churn | Dashboard-level summary of the separate synthetic experiment |

### Reconciliation checks

- `Customers` and `Customer_churn_labels` in `cleaned_data1.xlsx` each contain 2,500 records.
- `Customer_Segments` contains 2,407 customer records. `Never_Purchased` lists the remaining 93 customers.
- All 2,407 IDs in `Customer_Segments` are present in the 2,500-row churn-label table, and their `churn_60d` values match across the two sources.
- Across all 2,500 profiles, the raw label table contains 1,825 churn labels (73.0%) and 675 non-churn labels (27.0%). Within the 2,407 purchasing-customer subset, the counts are 1,760 and 647 respectively.
- The 93 never-purchased customers have 65 records labelled `churn_60d = 1` and 28 labelled `churn_60d = 0`. The latter can represent customers who made a first purchase during the forward-looking label window.
- `Customer_Predictions` in the churn workbook contains the same 2,407 customer IDs as the segmentation workbook. Predicted classes and probabilities are blank for all 2,407 records because the original-data model failed validation; every row is marked as withheld.
- The HTML dashboard's 1,500 prediction rows match the 1,500 records in `Synthetic_Test_Predictions` for customer ID, predicted class, probability, and synthetic actual label.

**Do not combine the 60-day and 30-day churn metrics.** The RFM workbook and original-data model use `churn_60d`. The HTML dashboard and the separate synthetic experiment use a 30-day synthetic target. They are different populations and different prediction tasks.

## 3. Base dataset overview

### 3.1 Dataset size

| Table / sheet | Records | Notes |
|---|---:|---|
| Customers | 2,500 | Customer profiles |
| Products | 120 | Product catalogue |
| Transactions | 10,000 | Transaction-line records |
| Marketing interactions | 6,500 | Campaign and channel interaction records |
| Customer churn labels | 2,500 | One forward-looking 60-day label per customer |

The README describes transaction history from **1 January 2024 to 30 December 2025**. The churn feature snapshot is **31 October 2025**. For the supplied label, `churn_60d = 1` means no delivered purchase during **1 November 2025 to 30 December 2025**; `churn_60d = 0` means at least one delivered purchase occurred in that period.

### 3.2 Customer profile

| Attribute | Observed result | Insight |
|---|---:|---|
| Average age | 34.54 years | Customer base is concentrated in young and middle adulthood |
| Median age | 34 years | Half of customers are aged 34 or younger |
| Largest age group | 26–35: 939 customers (37.6%) | Largest single age band |
| Next-largest age group | 36–45: 751 (30.0%) | Together, ages 26–45 account for about 67.6% |
| Customer tier | Budget: 1,069 (42.8%); Regular: 1,072 (42.9%); Premium: 359 (14.4%) | Budget and Regular tiers make up 85.6% of profiles |
| Email subscription | 1,777 subscribed (71.1%) | Email is a viable channel to test for lifecycle communication |
| Leading acquisition source | Organic: 702 (28.1%) | Organic is the largest recorded acquisition channel |
| Second acquisition source | Paid Search: 605 (24.2%) | Paid Search is another major acquisition source |

Gender counts in the EDA sheet are: Male 1,205; Female 1,133; Prefer not to say 113; Non-binary 19; Unknown 30. The city distribution is broadly spread across the ten named cities, with 15 records grouped as Unknown.

### 3.3 Product catalogue

There are 120 product records and the product EDA reports no blank cells. The largest categories are:

| Category | Products | Share |
|---|---:|---:|
| Fashion | 28 | 23.3% |
| Home & Kitchen | 25 | 20.8% |
| Electronics | 18 | 15.0% |
| Beauty | 16 | 13.3% |
| Sports | 14 | 11.7% |
| Grocery | 10 | 8.3% |
| Books | 9 | 7.5% |

Average unit cost is ₹5,649.42 and average list price is ₹10,680.86. The average difference between these two fields is ₹5,031.43; this is a catalogue price-cost difference, not a verified realised profit margin.

### 3.4 Transaction and revenue performance

| Metric | Result |
|---|---:|
| Transactions | 10,000 |
| Delivered | 9,082 (90.82%) |
| Returned | 557 (5.57%) |
| Cancelled | 361 (3.61%) |
| Recognised net revenue | ₹146,507,090.53 |
| Gross amount | ₹181,239,333.17 |
| Total quantity sold | 16,971 units |
| Average quantity per transaction | 1.70 units |
| Average discount | 10.26% |
| Average delivery time | 4.27 days |
| Median delivery time | 4 days |

Only Delivered orders contribute to the recognised net revenue shown in the EDA. Returned and Cancelled orders show zero recognised revenue.

**Channel observations:**

- Mobile App accounts for 5,070 transactions (50.7%) and about ₹75.12 million in recognised revenue.
- Website accounts for 3,426 transactions (34.3%) and about ₹49.18 million.
- Marketplace accounts for 1,504 transactions (15.0%) and about ₹22.21 million.
- UPI is the most common payment method, with 3,380 transactions (33.8%) and about ₹49.41 million in recognised revenue.
- 57.5% of recorded deliveries took 4–7 days; 36.37% took 1–3 days. The EDA reports 80 missing delivery-day values.

The Mobile App is the largest transaction and revenue channel in this dataset. This is a descriptive pattern in the synthetic records; it does not by itself establish that the channel caused higher spending or retention.

### 3.5 Marketing interactions

The 6,500 interaction records contain 6,253 delivered messages, 2,416 opens, 864 clicks, and 479 conversions. Derived rates are:

| Measure | Calculation | Rate |
|---|---|---:|
| Delivery rate | 6,253 / 6,500 | 96.2% |
| Open rate among delivered | 2,416 / 6,253 | 38.6% |
| Click rate among delivered | 864 / 6,253 | 13.8% |
| Click-to-open rate | 864 / 2,416 | 35.8% |
| Conversion rate among delivered | 479 / 6,253 | 7.7% |

The README warns that the `converted` field is simulated independently. These rates are useful for practising reporting, but they are not proof of campaign lift or causal marketing effectiveness.

## 4. Data cleaning and quality observations

The `Data_Quality_Summary` records the following treatments and open issue:

| Table / field | Issue recorded | Recorded action / status |
|---|---|---|
| Customers – age | 20 missing values | Replaced with median; completed |
| Customers – gender | 30 missing values | Replaced with `Unknown`; completed |
| Customers – city | 15 missing values | Replaced with `Unknown`; completed |
| Customers – acquisition channel | 25 missing values | Replaced with `Unknown`; completed |
| Transactions – discount percentage | 60 missing values | Replaced with `NA`; completed |
| Transactions – payment method | 120 missing values | Replaced with `Unknown`; completed |
| Transactions – delivery days | 80 missing values | Replaced with `NA`; completed |
| Transactions – gross amount | 6 inconsistent values | Corrected using quantity × unit price; completed |
| Transactions – net amount | 9,857 values do not match the calculated net amount; 83 match; 60 rows have missing discount | Marked pending; investigate the calculation rule before overwriting source values |
| Churn labels – last purchase date | 93 missing dates | Replaced with `NA`; completed |

**Priority data-quality issue:** The net amount reconciliation remains pending. Confirm the correct discount/net-amount calculation rule before using `net_amount_inr` for further analysis. The README also advises using delivered transactions and `net_revenue_inr` for RFM Monetary calculations, and excluding returned/cancelled orders from delivered revenue.

## 5. RFM analysis and customer segmentation

### 5.1 RFM interpretation

The segmentation workbook contains:

- **Recency:** days since the customer's most recent purchase. A lower value means more recent activity.
- **Frequency:** number of orders in the RFM observation period. A higher value means more repeat purchasing.
- **Monetary:** historical customer spend; the workbook also includes a `Monetary_capped` field, apparently intended to cap unusually large spend values.
- **R, F and M scores:** individual scores from 1 to 5. `RFM_score` is the combined score.

The saved `Cluster` column contains four cluster IDs (0–3). In the workbook's final segment labels, each saved cluster ID maps to one segment. The mapping below describes the stored results; the report does not assume a particular scaling method where the workbook does not state one.

### 5.2 Segment profile

The 2,407 customers with purchase history are allocated to four segments. The `Pct_Customers` figures use all 2,500 customer profiles as the denominator, including the 93 never-purchased customers. Revenue shares are based on the purchasing-customer revenue total of ₹133,442,786.00.

| Cluster ID | Segment | Customers | Share of all 2,500 | Avg. recency (days) | Avg. frequency (orders) | Avg. monetary (INR) | Revenue share | 60-day churn rate |
|---:|---|---:|---:|---:|---:|---:|---:|---:|
| 0 | Loyal Regulars | 819 | 32.8% | 113.4 | 4.2 | ₹67,288 | 41.3% | 72.4% |
| 1 | Developing (low spend) | 752 | 30.1% | 127.2 | 2.3 | ₹30,484 | 17.2% | 73.7% |
| 2 | Champions | 351 | 14.0% | 95.1 | 6.3 | ₹117,524 | 30.9% | 71.2% |
| 3 | Lapsed / At-Risk | 485 | 19.4% | 431.8 | 1.9 | ₹29,194 | 10.6% | 74.8% |
| — | Never purchased (not clustered) | 93 | 3.7% | — | 0.0 | ₹0 | 0.0% | Not included in the four-segment summary |

### 5.3 Main segment insights

**Champions — highest individual customer value**

- Champions are 14.0% of all customer profiles and contribute 30.9% of historical revenue.
- They have the highest average frequency (about 6.3 orders) and average monetary value (about ₹1.18 lakh).
- Their average R, F and M scores are approximately 3.75, 4.84 and 4.92, giving an average RFM score of 13.51.
- No Champion in the chart analysis has fewer than three orders; 94% have five or more orders.
- Recommended action: protect this segment with VIP rewards, loyalty benefits, early access and referral opportunities.

**Loyal Regulars — largest revenue contribution**

- Loyal Regulars are the largest segment: 819 customers, or 32.8% of the full customer base.
- They contribute 41.3% of historical revenue, the highest revenue share of any segment.
- Their average frequency is about 4.2 orders and average monetary value is about ₹67.3k.
- 91% have three to five orders (749 of 819), indicating repeat-purchase behaviour with room to increase frequency.
- The workbook estimates the average order value at about ₹16.0k versus about ₹18.7k for Champions, while Champions place about 33% more orders on average.
- Recommended action: cross-sell and upsell relevant products, encourage repeat orders, and build a path from Loyal Regulars to Champions.

**Developing (low spend) — largest growth pool**

- Developing contains 752 customers (30.1% of all profiles), but contributes 17.2% of historical revenue.
- Average frequency is about 2.3 orders and average monetary value is about ₹30.5k.
- 79% have only two or three orders (591 of 752), making follow-up after the second and third order a practical intervention point.
- The segment is generally recent compared with Lapsed / At-Risk, so its lower value should not be interpreted as inactivity alone.
- Recommended action: targeted bundles, second-purchase offers, personalised recommendations and post-purchase follow-ups to increase repeat frequency.

**Lapsed / At-Risk — longest inactivity**

- Lapsed / At-Risk contains 485 customers (19.4% of the full base) and contributes 10.6% of historical revenue.
- It has the highest average recency at about 431.8 days and the lowest average frequency at about 1.9 orders.
- The chart insights report that the Lapsed segment begins at approximately 266 days of inactivity.
- Most Lapsed customers are relatively low value, supporting low-cost automated win-back campaigns. However, the chart analysis identifies 18 high-spend outliers, reaching about ₹1.43 lakh; these customers merit more personal outreach.
- Recommended action: start an automated reactivation journey before customers reach the Lapsed threshold; reserve individual outreach for the high-value outliers.

**Never purchased — first-purchase activation**

- The 93 customers are not assigned an RFM cluster because they have no purchase history.
- Recommended action: welcome/onboarding communication, product education and a first-purchase offer. They should be analysed separately from customers who have lapsed after purchasing.

### 5.4 Behavioural findings from the segmentation charts

- Recency and monetary value have a negative correlation of approximately **−0.35** in the workbook's chart insights: customers who purchased more recently tend to have spent more.
- Customers who ordered within the last 100 days have median spend of about **₹59k**, compared with about **₹28k** for customers inactive for 300+ days.
- Of 289 customers who spent at least ₹1 lakh, 83% ordered within the last 180 days; only 13 had been inactive for 300+ days.
- The workbook identifies 313 one-time buyers (about 13% of purchasing customers): 125 are Developing and 188 are Lapsed. None are Champions.
- About 232 Champions and Loyal Regulars (50 Champions and 182 Loyal Regulars) have not ordered for 180+ days. The workbook estimates their historical spend at about ₹1.85 crore. This is a useful watch-list for proactive retention.
- Median monetary values by segment are approximately ₹1.13 lakh for Champions, ₹66k for Loyal Regulars, ₹29k for Developing, and ₹25k for Lapsed / At-Risk. Developing and Lapsed overlap in spending; their distinction is mainly recency and repeat-purchase behaviour rather than a clean separation by spend alone.

### 5.5 Cluster and validation evidence available in the files

The workbook records four cluster IDs and their final segment mapping, but the supplied files do not include the numeric **Elbow Method (inertia/WCSS) results**, the candidate-K comparison, or a **Silhouette Score**. The files also do not preserve the feature-scaling method or fitted scaler parameters. Therefore:

- The stored four-cluster assignments can be described and interpreted.
- The report cannot independently confirm from the supplied files that K=4 was selected using the Elbow Method or that the clustering quality was validated by a particular Silhouette Score.
- Do not add an Elbow value, Silhouette value, or scaler type to a presentation/report unless the original notebook or output provides it.

## 6. Original-data churn analysis: 60-day target

### 6.1 Target and class distribution

For the 2,407 purchasing customers, the target distribution is:

| Label | Meaning | Customers | Share |
|---:|---|---:|---:|
| 1 | No delivered purchase in the next 60 days | 1,760 | 73.1% |
| 0 | At least one delivered purchase in the next 60 days | 647 | 26.9% |

The high churn-label share creates an accuracy trap: a model that predicts the majority class for everyone can achieve about 73.1% accuracy without identifying which customers are more likely to churn.

### 6.2 Churn by RFM segment

| Segment | 60-day churn rate |
|---|---:|
| Champions | 71.2% |
| Loyal Regulars | 72.4% |
| Developing (low spend) | 73.7% |
| Lapsed / At-Risk | 74.8% |
| Overall purchasing-customer base | 73.1% |

The segment rates are close, with a spread of only about 3.6 percentage points from lowest to highest. The segmentation workbook explicitly cautions that RFM segments describe customer value and activity; they should **not** be presented as validated churn-risk groups. Prioritise retention using value and recency rather than claiming the segment label itself predicts churn.

### 6.3 Original-data model evaluation

The churn workbook compares four classifiers using 5-fold stratified cross-validation on the available RFM and derived RFM fields.

| Model | Mean ROC-AUC | Accuracy | Precision | Recall | F1 | 0.750 ROC-AUC target met? |
|---|---:|---:|---:|---:|---:|---|
| Logistic Regression | 0.4946 | 51.4% | 73.3% | 53.0% | 0.614 | No |
| Random Forest | 0.4821 | 61.3% | 72.7% | 75.4% | 0.740 | No |
| Extra Trees | 0.4957 | 55.4% | 73.2% | 61.5% | 0.669 | No |
| Gradient Boosting | 0.4831 | 72.2% | 73.1% | 98.1% | 0.838 | No |
| Majority-class baseline | 0.5000 | 73.1% | 73.1% | 100.0% | 0.845 | No |

The best model ROC-AUC among the evaluated RFM models is approximately **0.496** (Extra Trees), while the majority-class baseline is 0.500. This is essentially random discrimination and does not meet the stated 0.750 benchmark. The high accuracy/F1 values of some models are not sufficient evidence of useful churn ranking because the target is imbalanced.

**Prediction safety:** The workbook blanks the original-data predicted classes and churn probabilities for all 2,407 customers and marks the records `WITHHELD - model failed validation; do not use for customer targeting`. Do not use those rows to create a customer-level high-risk list or launch targeted campaigns.

### 6.4 Recommended next steps for a valid real-data churn model

The churn workbook recommends the following corrections before a new model is deployed:

1. Confirm whether the project requirement is **no purchase in the next 30 days** or **no purchase in the next 60 days**. These definitions are not interchangeable.
2. Define a historical observation date `T` and calculate all model features using only information available on or before `T`.
3. Create the future churn label using the agreed window after `T` and a clearly documented eligibility rule.
4. Prevent leakage by excluding future purchase counts, future recency, future segment assignments and any label-derived features.
5. Use time-based train/validation/test splits, training on earlier periods and testing on later periods.
6. Add behavioural features from pre-cutoff data where available: order counts and spend in 30/60/90/180-day windows, days since last order, average order value, purchase-gap statistics, spend/frequency trends, returns/cancellations, and engagement signals.
7. Handle class imbalance inside the training process. Apply oversampling only within training folds if justified; do not oversample before splitting.
8. Report ROC-AUC, PR-AUC, precision, recall, F1, confusion matrix and calibration. Choose the operating threshold based on business costs rather than accuracy alone.
9. Freeze the final model and evaluate once on an untouched later time period. Claim the 0.750 benchmark only if that final test result reaches it.

## 7. Separate synthetic experiment and HTML dashboard: 30-day target

This section summarises a **different** 6,000-customer synthetic experiment. The `Synthetic_Methodology` sheet states that all `SYN` records are generated for demonstration, and the HTML header labels its data as a synthetic demonstration dataset with 30-day churn. It is not the same as the 2,407-customer RFM/60-day dataset.

### 7.1 Synthetic model evaluation

The workbook records a 75% training / 25% held-out test split, stratified by the synthetic label, with 5-fold stratified cross-validation on the training partition. The selected model is Logistic Regression because it has the highest held-out ROC-AUC among the compared models.

| Model | 5-fold CV ROC-AUC | Holdout ROC-AUC | Holdout PR-AUC | Accuracy | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Logistic Regression | 0.7966 ± 0.0181 | **0.8117** | 0.7726 | 73.6% | 69.0% | 69.8% | 0.694 |
| Extra Trees | 0.7938 ± 0.0211 | 0.8057 | 0.7658 | 74.2% | 70.4% | 68.6% | 0.695 |
| Gradient Boosting | 0.7888 ± 0.0165 | 0.8032 | 0.7643 | 73.4% | 72.4% | 61.3% | 0.664 |
| Random Forest | 0.7874 ± 0.0170 | 0.8000 | 0.7544 | 73.4% | 70.5% | 65.3% | 0.678 |

All four models exceed the 0.750 ROC-AUC benchmark **on this synthetic experiment only**. The methodology sheet explains that the synthetic target was generated probabilistically from behavioural variables also supplied as model predictors. The result measures how well the model recovers a simulated relationship; it is not evidence of predictive performance on real customer behaviour.

### 7.2 Synthetic test-set prediction summary in the HTML dashboard

| Test-set measure | Result |
|---|---:|
| Held-out test customers | 1,500 |
| Predicted churn | 651 (43.4%) |
| Mean churn probability | 48.14% |
| High risk (probability ≥75%) | 302 (20.1%) |
| Medium risk (50% to <75%) | 349 (23.3%) |
| Low risk (<50%) | 849 (56.6%) |

The synthetic test confusion matrix is:

| Actual / predicted | Predicted no churn | Predicted churn |
|---|---:|---:|
| Actual no churn | 655 | 202 |
| Actual churn | 194 | 449 |

The HTML dashboard applies model evaluation to the full 1,500-row test set; its segment filter affects customer-level prediction displays, not the fixed overall model evaluation.

### 7.3 Synthetic dashboard segment profile

| Segment | Customers | Share of 6,000 | Avg. recency (days) | Avg. frequency | Avg. monetary (source units) | Revenue share | 30-day synthetic churn |
|---|---:|---:|---:|---:|---:|---:|---:|
| Champions | 435 | 7.25% | 50.26 | 10.89 | 3,506.86 | 25.50% | 34.71% |
| Loyal Regulars | 1,626 | 27.10% | 37.73 | 7.55 | 1,342.95 | 36.51% | 30.63% |
| Developing | 2,783 | 46.38% | 35.41 | 3.02 | 502.38 | 23.37% | 35.11% |
| Lapsed / At-Risk | 1,156 | 19.27% | 105.60 | 4.38 | 756.44 | 14.62% | 82.01% |
| **Total** | **6,000** | **100.00%** | **50.64 overall** | **5.08 overall** | **996.95 overall** | **100.00%** | **42.90% overall** |

In this separate synthetic dataset, Lapsed / At-Risk has a much higher 30-day churn rate (82.0%) than the other segments (30.6%–35.1%). Loyal Regulars contribute the largest revenue share (36.5%), while Champions account for 7.25% of customers and 25.5% of revenue. These observations belong to the synthetic dashboard population only and should not be substituted for the 60-day segment churn findings in Section 6.

## 8. Consolidated business recommendations

| Priority | Customer group / issue | Recommended action | Reason from the supplied analysis |
|---|---|---|---|
| 1 | Champions | Protect with VIP rewards, early access, loyalty benefits and referral asks | 14.0% of the base produces 30.9% of historical revenue |
| 2 | Loyal Regulars | Cross-sell, upsell and encourage additional purchase frequency | Largest segment and revenue contributor; average frequency is lower than Champions |
| 3 | Developing | Focus on second- and third-purchase conversion, bundles and post-purchase follow-ups | 752 customers; 79% have only two or three orders |
| 4 | Customers inactive for 180+ days in Champions / Loyal Regulars | Create a proactive watch-list and contact before the Lapsed threshold | 232 higher-value customers have 180+ days of inactivity and about ₹1.85 crore in historical spend |
| 5 | Lapsed / At-Risk | Use low-cost automated win-back campaigns; reserve personal outreach for the 18 high-spend outliers | Low average value overall, but a small group has substantial previous spend |
| 6 | Never purchased | Run an onboarding and first-purchase journey | 93 customers have no purchase history and are not RFM-clustered |
| 7 | Churn modelling | Keep original-data individual scores withheld until the target and validation design are corrected | Original-data ROC-AUC is about 0.496 and does not meet the benchmark |
| 8 | Data quality | Resolve the net-amount calculation discrepancy and confirm the churn horizon | Net amount validation is still pending; project materials refer to both 30-day and 60-day churn |

## 9. Key limitations and presentation cautions

1. **Synthetic source data:** The base workbook README states that the customer, product, transaction and marketing records are generated for learning. Do not describe these patterns as observed commercial outcomes for real Axlero customers.
2. **Different datasets:** The 2,500-profile dataset, 2,407-customer RFM subset, and 6,000-customer dashboard experiment must be reported separately.
3. **Different churn horizons:** The RFM/base dataset uses a forward-looking 60-day label. The dashboard experiment uses a 30-day synthetic target. Confirm the business requirement before any final churn-model claim.
4. **RFM segment is not churn risk:** In the original 60-day data, segment churn rates are all around 71%–75%. The segments are primarily value/activity groups.
5. **Original model is not deployable:** Customer-level predicted classes and probabilities are withheld for the 2,407 original RFM records. Do not use these for targeting.
6. **Synthetic model scores are not real-world validation:** The 0.812 holdout ROC-AUC is from a generated target and generated records. It is a method demonstration, not proof that the original-data churn task meets the 0.750 benchmark.
7. **Clustering validation evidence is incomplete:** The uploaded files do not include an Elbow curve/inertia table, Silhouette Score, or documented feature-scaling procedure. Add these only from the actual notebook/output if available.
8. **Transaction net amount needs reconciliation:** The data-quality sheet marks the net amount issue as pending. Confirm the calculation rule before relying on that field for further analysis.
9. **Marketing conversion is simulated:** The README says the conversion field is simulated independently; avoid claiming that a campaign/channel caused conversions.
10. **Historical revenue is not forecast revenue:** Segment revenue shares describe the historical dataset period and do not represent future revenue projections.

## 10. Final conclusion

The strongest business finding from the 2,407-customer RFM analysis is the concentration of historical value in **Champions and Loyal Regulars**, who together contribute 72.2% of revenue. The clearest growth opportunity is to increase repeat purchases among **Developing** customers, while a proactive inactivity watch-list can help protect valuable customers before they enter the Lapsed segment. Low-cost automation is appropriate for most Lapsed customers, with individual attention reserved for historically high-spend outliers.

The original 60-day churn model has not demonstrated useful predictive discrimination and its customer-level outputs remain withheld. The separate 30-day synthetic experiment demonstrates a modelling workflow and reaches the benchmark on simulated data, but its performance must be clearly separated from the original RFM analysis. Before a production churn model is claimed, the business must confirm the churn horizon, build leakage-free historical features and evaluate the final model on a later untouched time period.

---

## Source inventory

- `cleaned_data1.xlsx` — workbook README, data dictionary, EDA sheets, source tables and `Data_Quality_Summary`.
- `customer_segments.xlsx` — `Customer_Segments`, `Segment_Summary`, `Never_Purchased` and `Insights` sheets.
- `FINAL_Axlero_Churn_Analysis.xlsx` — `START_HERE`, `Model_Evaluation`, `Corrected_Findings`, `Next_Steps_for_0.75`, `Synthetic_Model_Evaluation`, `Synthetic_Test_Confusion`, `Synthetic_Test_Predictions` and `Synthetic_Methodology` sheets.
- `Axlero_Interactive_Dashboard.html` — embedded dashboard data and the Customer Overview, RFM Analysis, Customer Churn Analysis, Business Recommendations and Churn Prediction Analysis views.
