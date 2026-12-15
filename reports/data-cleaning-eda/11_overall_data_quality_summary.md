# Overall Data Quality Summary

## 1. Project Overview
This report summarizes the data cleaning activities performed
on the five datasets used in the Retail and E-commerce
Customer Segmentation and Churn Prediction project.

## 2. Dataset Summary

| Dataset | Total Records |
|---|---:|
| Customers | 2,500 |
| Products | 120 |
| Transactions | 10,000 |
| Marketing Interactions | 6,500 |
| Customer Churn Labels | 2,500 |

## 3. Data Cleaning Summary

### Customers
- Handled missing values in Age, Gender, City and Acquisition Channel.
- Retained all 2,500 records.

### Products
- Checked missing values, duplicates and invalid price values.
- Retained all 120 records.

### Transactions
- Retained missing discount and delivery-day values as NA.
- Replaced missing payment methods with Unknown.
- Corrected six gross amount mismatches.
- Documented net amount calculation differences for further review.
- Retained all 10,000 records.

### Marketing Interactions
- No missing values or duplicate records were identified.
- No orphan customer IDs were identified.
- Retained all 6,500 records.

### Customer Churn Labels
- Retained 93 missing last purchase dates as NA.
- Retained all 2,500 records.

## 4. Overall Conclusion
Data cleaning and validation activities were performed across
all five datasets. No records were dropped. Data quality
observations and unresolved issues were documented for
further analysis.
