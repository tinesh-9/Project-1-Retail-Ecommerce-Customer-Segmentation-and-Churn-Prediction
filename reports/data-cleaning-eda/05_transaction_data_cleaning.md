
# Transaction Data Cleaning Report

## 1. Dataset Overview
- Dataset: Transactions
- Total records: 10,000
- Total columns: 14

## 2. Data Cleaning Activities

### Missing Values
- Discount percentage: 60 missing values retained as NA.
- Payment method: 120 missing values replaced with Unknown.
- Delivery days: 80 missing values retained as NA.

### Data Validation
- Checked transaction ID uniqueness.
- Validated transaction dates.
- Checked quantity and unit price values.
- Corrected 6 gross amount mismatches.
- Reviewed net amount calculation mismatches.
- Validated order status and sales channel categories.

## 3. Revenue Validation
- Revenue was recognized only for Delivered orders.
- Returned and Cancelled orders had zero net revenue.
- No mismatches were found in net revenue validation.

## 4. Data Retention
- All 10,000 transaction records were retained.
- No records were dropped.

## 5. Important Observation
The net_amount_inr calculation showed 9,857 mismatches.
These values were preserved pending confirmation of the
correct calculation rule.

## 6. Conclusion
Transaction cleaning and validation were performed.
The remaining net amount issue was documented for review.
