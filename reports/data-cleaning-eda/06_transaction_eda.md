# Transaction Exploratory Data Analysis Report

## 1. Dataset Overview
- Dataset: Transactions
- Total records: 10,000
- Total columns: 14

## 2. Transaction Data Analysis
- Reviewed transaction dates and order status.
- Examined sales channels and payment methods.
- Analyzed quantity, unit price, gross amount and net revenue.
- Reviewed delivery days and discount percentages.

## 3. Order and Revenue Validation
- Revenue was recognized only for Delivered orders.
- Returned and Cancelled orders had zero net revenue.
- No mismatches were found in net revenue validation.

## 4. Data Quality Observations
- 120 missing payment methods were replaced with Unknown.
- 60 missing discount values and 80 missing delivery-day values were retained as NA.
- Six gross amount mismatches were corrected.
- Net amount calculation differences were documented for further review.

## 5. Conclusion
Transaction data was reviewed to understand transaction attributes,
order status and revenue-related information. Data quality observations
were documented for further analysis.
