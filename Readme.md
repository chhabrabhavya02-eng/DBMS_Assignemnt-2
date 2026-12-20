# Assignment 2: Two Business Problems, Analysed With Queries

![MongoDB](https://img.shields.io/badge/Database-MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-blue?style=flat)
![Marks](https://img.shields.io/badge/Weight-15%20Marks-orange?style=flat)

An individual data-analysis project investigating **two distinct business problems** using MongoDB queries and multi-stage aggregation pipelines on the **Telco Customer Churn** dataset.

---

## 📁 Repository Structure

| File | Description |
| :--- | :--- |
| `assignment2_report.pdf` | One-page executive summary report with findings, charts, and interpretations |
| `mongodb_queries.json` | Runnable MongoDB aggregation pipelines for Problem 1, Problem 2, and reconciliation |
| `telco_customer_churn_raw.csv` | Raw source data (starter/template matching the IBM Telco schema) |
| `telco_customer_churn_cleaned.csv` | Cleaned dataset prepared for MongoDB import |
| `chart1_churn_rate_by_contract_payment.png` | Visualisation for Problem 1 (Churn Rate by Contract & Payment Method) |
| `chart2_churned_mrr_by_tenure_internet.png` | Visualisation for Problem 2 (Monthly Recurring Revenue Lost to Churn) |
| `README.md` | Project documentation and reproduction guide |

---

## 1. Dataset & Quality Checklist

* **Source:** Telco Customer Churn (`WA_Fn-UseC_-Telco-Customer-Churn.csv`), IBM Sample Dataset via Kaggle (`blastchar/telco-customer-churn`).
* **License:** CC0 / Public Domain (for educational and portfolio use).
* **Grain:** One document per residential telecom subscriber account at the snapshot date.
* **Key Fields:** `customerID` (primary key), `tenure` (months), `Contract`, `PaymentMethod`, `InternetService`, `MonthlyCharges` (USD), `TotalCharges` (USD), `Churn` (`Yes`/`No`).

### Data Cleaning Evidence
| Quality Check | Raw State | Cleaning Action | Post-Clean State |
| :--- | :--- | :--- | :--- |
| **Duplicate IDs** | 0 duplicate `customerID` values | Verified uniqueness on `customerID` | 7,043 unique accounts |
| **Blank Numeric Strings** | 11 blank values in `TotalCharges` (`tenure = 0`) | Cast strings to float; handled blanks (`0.0` or excluded) | 7,032–7,043 valid records |
| **Data Type Integrity** | `MonthlyCharges` (float), `tenure` (int) | Enforced numeric types & trimmed whitespace | 100% schema compliant |

---

## 2. Business Problems Analysed

### Problem 1: High-Risk Contract & Payment Churn Rate
* **Stakeholder:** VP of Customer Retention
* **Decision:** Which contract and payment segments should receive targeted annual-plan discount offers?
* **Population:** All active and churned residential subscribers.
* **Metric:** $\text{Churn Rate (\%)} = \frac{\text{Churned Customers in Segment}}{\text{Total Customers in Segment}} \times 100$
* **Threshold Justification:** Segments with fewer than 50 customers are excluded (`$match: { totalCustomers: { $gte: 50 } }`) after grouping so small denominators do not distort rate rankings.
* **Key Finding:** **Month-to-month + Electronic check** accounts exhibit the highest churn rate across all segments, making them the primary candidate for annual auto-pay migration incentives.

### Problem 2: Revenue-at-Risk by Tenure Band & Internet Service
* **Stakeholder:** Revenue Operations Lead
* **Decision:** Where should onboarding support and service-bundle upsells be prioritised to protect monthly recurring revenue (MRR)?
* **Population:** Subscribers grouped into lifecycle tenure bands (`0–12m`, `13–24m`, `25–48m`, `49m+`) and internet service type (`Fiber optic`, `DSL`, `No`).
* **Metric:** $\text{Churned MRR Share (\%)} = \frac{\text{Total MonthlyCharges of Churned Users}}{\text{Total MonthlyCharges of Band}} \times 100$
* **Pipeline Order:** `$addFields` (tenure bucketing) $\rightarrow$ `$group` $\rightarrow$ `$project` $\rightarrow$ `$sort` by absolute Churned MRR descending.
* **Key Finding:** **Fiber optic** subscribers account for the largest absolute monthly recurring revenue loss across tenure bands, highlighting the need for targeted technical support bundling and retention outreach.

---

## 3. How to Reproduce in MongoDB

1. **Download the full dataset** from Kaggle (`blastchar/telco-customer-churn`) if running locally.
2. **Import the cleaned CSV** into MongoDB:
   ```bash
   mongoimport --db assignment2 --collection telco_cleaned --type csv --headerline --file telco_customer_churn_cleaned.csv
   ```
3. **Run the pipelines** from `mongodb_queries.json`:
   * Open MongoDB Compass and navigate to `assignment2.telco_cleaned`.
   * Go to the **Aggregations** tab and switch to **`</>` Text Mode**.
   * Paste the array inside `"pipeline"` for:
     * `reconciliation_query`
     * `problem_1_churn_rate_by_contract_and_payment`
     * `problem_2_revenue_at_risk_by_tenure_and_internet`
4. **Verify Reconciliation:** Confirm that the sum of segment customer counts and churned counts matches the independent totals returned by `reconciliation_query`.

---

## 4. Limitations & Assumptions
* **Correlation vs. Causation:** This is an observational snapshot. High churn among month-to-month electronic check users does not prove the payment method *causes* churn without controlled A/B retention testing.
* **Missing Context:** The dataset does not include customer support ticket logs, service outage history, competitor pricing, or historical promotional discounts.

---

*Prepared for Assignment 2 — MongoDB Queries & Business Problem Analysis.*