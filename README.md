# Axlero — Retail & E-commerce Customer Analytics

An end-to-end customer analytics project using a synthetic retail and e-commerce dataset. The repository brings together data cleaning and exploratory analysis, RFM-based customer segmentation, churn-model evaluation, and interactive business reporting.

> **Data note:** The supplied source records are synthetic and intended for learning and analytical demonstration. Findings in this repository should not be presented as verified outcomes from real Axlero customers or a live business.

## Project objectives

- Prepare and assess customer, product, transaction, marketing-interaction, and churn-label data.
- Understand customer purchasing behaviour through exploratory data analysis (EDA).
- Calculate Recency, Frequency, and Monetary (RFM) features and group purchasing customers with K-Means.
- Interpret segment size, customer value, historical revenue contribution, and possible business actions.
- Evaluate whether the available RFM features can discriminate customers with a future churn label.
- Communicate findings through an interactive HTML dashboard, a Power BI report, and a written insights report.

## Project components

| Component | What it contains |
|---|---|
| Data preparation and EDA | Cleaning and EDA reports for customer, product, transaction, marketing-interaction, and churn-label data |
| Customer segmentation | RFM feature engineering, RFM scores, StandardScaler, K-Means clustering, cluster profiling, stability checks, and exported segment workbook |
| Churn evaluation | Evaluation of RFM-based models on the original 60-day churn label and a separately identified synthetic 30-day modelling experiment |
| Reporting | Interactive HTML dashboard, Power BI report, visualisations, and consolidated insights |

## Repository structure

```text
.
├── README.md
├── Axlero_Interactive_Dashboard.html
├── Power_BI_Dashboard/
│   └── Screenshots/
│       ├── Power BI Dashboard.pbix
│       └── *.png
├── data/
│   ├── interim/
│   │   └── cleaned_data1.xlsx
│   ├── processed/
│   │   ├── FINAL_Axlero_Churn_Analysis.xlsx
│   │   ├── customer_segments.xlsx
│   │   ├── cleaned_customer_churn_labels.xlsx
│   │   ├── cleaned_customers.xlsx
│   │   ├── cleaned_marketing_interactions.xlsx
│   │   ├── cleaned_products.xlsx
│   │   └── cleaned_transactions.xlsx
│   └── raw/
│       └── 10000 cleaned Data .xlsx
├── notebooks/
│   └── 2_0_rfm_kmeans_segmentation.ipynb
├── reports/
│   ├── insights.md
│   ├── Axlero_Interactive_Dashboard.html
│   ├── data-cleaning-eda/
│   │   └── 01–12 data cleaning and EDA reports
│   ├── figures/
│   │   └── exported analysis charts
│   └── model-evaluation/
│       └── model-evaluation screenshots
└── src/
    └── features.py
```

The repository also contains `__init__` marker files in selected folders. The HTML dashboard is included at the repository root and under `reports/`.

## Dataset overview

The main workbook is `data/interim/cleaned_data1.xlsx`. Its source README describes the synthetic dataset as containing:

| Dataset | Records |
|---|---:|
| Customer profiles | 2,500 |
| Products | 120 |
| Transaction records | 10,000 |
| Marketing interactions | 6,500 |
| Customer churn labels | 2,500 |

The workbook includes source tables, EDA sheets, a data dictionary, a data-quality summary, and chart data. Processed versions of the customer, product, transaction, marketing, and churn-label tables are stored in `data/processed/`.

## Customer segmentation: RFM + K-Means

The main segmentation workflow is documented in [`notebooks/2_0_rfm_kmeans_segmentation.ipynb`](notebooks/2_0_rfm_kmeans_segmentation.ipynb) and mirrored in [`src/features.py`](src/features.py).

### 1. Observation window and customer population

- Snapshot date: **31 October 2025**
- Observation window: **1 January 2024 to 31 October 2025**
- Only delivered transactions within this period are used.
- The filtered data contains **8,299 delivered transaction rows** from **2,407 purchasing customers**.
- The remaining **93 customers** have no delivered purchase in the observation window and are reported separately rather than clustered.

### 2. RFM features

| Feature | Meaning | Interpretation |
|---|---|---|
| Recency | Days between the snapshot date and the customer's latest delivered purchase | Lower is more recent |
| Frequency | Number of distinct delivered transactions in the observation window | Higher means more repeat purchases |
| Monetary | Sum of `net_revenue_inr` over the customer's delivered transactions | Higher means greater historical spend |

Frequency and Monetary were checked against the supplied pre-snapshot churn-label workbook fields; both matched for all joined purchasing customers.

### 3. Preprocessing and clustering

- Monetary values are capped at the 99th percentile (**₹161,808**) for clustering to reduce the influence of extreme spend values. The uncapped Monetary value is retained for revenue reporting.
- `StandardScaler` standardises Recency, Frequency, and capped Monetary before distance-based clustering.
- Candidate cluster counts from **K = 2 to K = 10** are compared using inertia (Elbow Method) and Silhouette Score.
- **K = 4** is selected as a business-interpretability and actionability compromise. K = 2 and K = 3 have slightly higher silhouette scores, so K = 4 should not be described as the mathematical maximum.
- K-Means uses `n_init=10` and `random_state=42`.

### 4. Final customer groups

The four K-Means clusters are interpreted from their profiles and assigned business-facing names:

| Segment | Customers | Share of all 2,500 profiles | Avg. recency (days) | Avg. frequency | Avg. Monetary | Revenue share |
|---|---:|---:|---:|---:|---:|---:|
| Loyal Regulars | 819 | 32.8% | 113.4 | 4.2 | ₹67,288 | 41.3% |
| Developing (low spend) | 752 | 30.1% | 127.2 | 2.3 | ₹30,484 | 17.2% |
| Champions | 351 | 14.0% | 95.1 | 6.3 | ₹117,524 | 30.9% |
| Lapsed / At-Risk | 485 | 19.4% | 431.8 | 1.9 | ₹29,194 | 10.6% |
| Never purchased (not clustered) | 93 | 3.7% | — | 0.0 | ₹0 | 0.0% |

Customer percentages use all 2,500 profiles. Revenue shares use the purchasing-customer revenue total. Segment names are post-clustering interpretations of cluster profiles; they are not labels used to train K-Means.

### 5. Suggested business actions

- **Champions:** retain and reward with loyalty benefits, early access, and referral opportunities.
- **Loyal Regulars:** cross-sell and upsell relevant products and encourage additional repeat purchases.
- **Developing:** encourage second and third purchases with bundles, personalised recommendations, and follow-up offers.
- **Lapsed / At-Risk:** use targeted win-back campaigns; prioritise personal outreach for historically high-spend customers.
- **Never purchased:** create an onboarding journey and a first-purchase offer.

## Churn evaluation: read the two experiments separately

The repository contains two distinct churn analyses. Their datasets and target horizons must not be combined.

### Original customer dataset — 60-day label

The original churn label is `churn_60d`: no delivered purchase during the 60 days after the 31 October 2025 snapshot. Among the 2,407 purchasing customers, 1,760 (73.1%) have the churn label and 647 (26.9%) do not.

RFM segment churn rates range from approximately **71.2% to 74.8%**. A Logistic Regression check using the scaled RFM features produces a cross-validated ROC-AUC of approximately **0.495**, close to random ranking. The separate model-evaluation workbook also reports that the evaluated RFM-based classifiers do not meet the 0.750 ROC-AUC target. Original-data customer-level predictions are marked as withheld and should not be used for targeting.

**Interpretation:** The four segments describe purchasing activity and historical value; they are not validated churn-risk classes.

### Separate synthetic experiment — 30-day label

`FINAL_Axlero_Churn_Analysis.xlsx` and the HTML dashboard also include a separate **6,000-record synthetic modelling experiment** with a simulated 30-day churn target. Its selected Logistic Regression model has a held-out ROC-AUC of approximately **0.812**.

This is a demonstration on generated data, not evidence that the original 2,407-customer dataset supports a reliable churn model. Keep this result clearly labelled as synthetic whenever it is presented.

## Dashboards and reports

- **Interactive HTML dashboard:** open [`Axlero_Interactive_Dashboard.html`](Axlero_Interactive_Dashboard.html) in a modern web browser. It is a self-contained dashboard with customer overview, RFM, churn, recommendations, and synthetic churn-prediction views.
- **Power BI report:** open [`Power_BI_Dashboard/Screenshots/Power BI Dashboard.pbix`](Power_BI_Dashboard/Screenshots/Power%20BI%20Dashboard.pbix) in Power BI Desktop. The folder also contains dashboard screenshots.
- **Detailed written findings:** see [`reports/insights.md`](reports/insights.md).
- **Data cleaning and EDA documentation:** see the Markdown files under [`reports/data-cleaning-eda/`](reports/data-cleaning-eda/).
- **Model evaluation evidence:** see `data/processed/FINAL_Axlero_Churn_Analysis.xlsx` and `reports/model-evaluation/`.

## Running the segmentation notebook

The notebook uses Python with the following main libraries:

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `openpyxl` (for Excel input/output)

Install the dependencies in a Python environment:

```bash
python -m pip install pandas numpy matplotlib seaborn scikit-learn openpyxl jupyter
```

Then launch Jupyter:

```bash
jupyter notebook
```

Open `notebooks/2_0_rfm_kmeans_segmentation.ipynb`.

**Important path adjustment:** The notebook and `src/features.py` currently set `FILE = "/content/cleaned_data1.xlsx"`, which is a Google Colab-style path. For a local run, update it to the repository-relative workbook path, for example:

```python
FILE = "data/interim/cleaned_data1.xlsx"
```

Run the notebook cells in order. The notebook writes `customer_segments.xlsx` to the current working directory; the repository already includes a processed output at `data/processed/customer_segments.xlsx`.

The HTML dashboard does not require a Python server; open it directly in a browser. The Power BI file requires Power BI Desktop.

## Key limitations and responsible interpretation

1. The source data is synthetic; results are for demonstration and learning.
2. The 60-day original-data churn model does not achieve useful discrimination with the evaluated RFM features. Do not use the withheld customer-level outputs for campaign targeting.
3. The 30-day synthetic model result is a separate experiment and must not be presented as performance on the original dataset.
4. RFM segments are behavioural/value groups, not churn predictions.
5. The segmentation has moderate separation at K = 4 (Silhouette Score approximately 0.319); customer boundaries are not absolute.
6. The 93 never-purchased customers have no RFM history and are handled separately.
7. The source workbook flags a pending discrepancy in the transaction net-amount calculation. The segmentation uses `net_revenue_inr`; the discrepancy should be reconciled before treating revenue as a production financial measure.
8. Marketing conversion fields are simulated; do not infer causal campaign effectiveness from them.

## Author / project context

This repository documents a collaborative retail and e-commerce customer analytics project. The customer segmentation component focuses on RFM feature engineering, K-Means clustering, cluster interpretation, and translating segment profiles into practical business recommendations.
