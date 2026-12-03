# Axlero — Retail & E-commerce Customer Analytics

## Project overview

This project uses a synthetic retail and e-commerce dataset to practise customer data preparation, exploratory analysis, RFM analysis, customer segmentation, churn evaluation, and dashboard-based reporting. It is intended as an analytics demonstration; the records do not represent real customers or commercial activity.

## Project files

| File | Description |
|---|---|
| `cleaned_data1.xlsx` | Base workbook containing customer, product, transaction, marketing-interaction, churn-label, data-dictionary, and data-quality sheets. |
| `customer_segments.xlsx` | Customer-level RFM features and scores, cluster labels, interpreted segments, segment summaries, visualisation data, and business insights. |
| `FINAL_Axlero_Churn_Analysis.xlsx` | Evaluation of churn models on the supplied customer summary, plus a separately labelled synthetic modelling experiment and methodology. |
| `Axlero_Interactive_Dashboard.html` | Self-contained offline dashboard for customer overview, RFM, churn, recommendations, and synthetic churn-prediction analysis. Open it in a modern browser. |

## Analysis workflow

1. Review the customer, product, transaction, and marketing data; check data quality and field definitions.
2. Build customer-level Recency, Frequency, and Monetary (RFM) features from delivered-purchase activity.
3. Scale/score RFM features and use the segmentation workbook's cluster assignments to interpret customer groups.
4. Compare segment size, purchasing behaviour, revenue contribution, and churn-label distribution.
5. Evaluate churn models and document whether the validation results support customer-level predictions.
6. Present the findings and recommended actions in the interactive HTML dashboard and the Markdown insights report.

## Segment snapshot

The segmentation workbook contains 2,407 customers with purchase history and 93 customers who had never purchased (2,500 customers in total).

| Segment | Customers | Share of all customers | Share of revenue |
|---|---:|---:|---:|
| Loyal Regulars | 819 | 32.8% | 41.3% |
| Champions | 351 | 14.0% | 30.9% |
| Developing (low spend) | 752 | 30.1% | 17.2% |
| Lapsed / At-Risk | 485 | 19.4% | 10.6% |
| Never purchased (not clustered) | 93 | 3.7% | No purchase revenue |

## Important modelling notes

- The supplied customer-level churn label is `churn_60d`, based on whether a customer made a delivered purchase during the 60 days after the 2025-10-31 snapshot (2025-11-01 to 2025-12-30).
- In the original 2,407-customer summary, churn is common (1,760 churn labels; 73.1%). The RFM-based models did not meet the stated 0.750 ROC-AUC benchmark (best cross-validation mean is approximately 0.496). Individual predictions are therefore withheld and should not be used for customer targeting.
- The 6,000-record experiment in `FINAL_Axlero_Churn_Analysis.xlsx` and the HTML dashboard is a separate synthetic demonstration with a simulated 30-day churn outcome. Its best holdout ROC-AUC (approximately 0.812) is not evidence of model performance on the original customer data.
- The segmentation workbook's churn rates are similar across segments (approximately 71.2%–74.8%). Treat the segments as value/activity groups, not as proven churn-risk classes.
- Confirm the business's required churn definition before building a production model. A forward-looking 30-day target and the supplied forward-looking 60-day target are different outcomes.


Start with this README, review `reports/customer-intelligence-insights.md` for the detailed interpretation, then explore `Axlero_Interactive_Dashboard.html` for the interactive views. Use the workbooks to trace the underlying fields and calculations.
