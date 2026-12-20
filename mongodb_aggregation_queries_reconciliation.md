{
  "assignment": "Assignment 2 - Two Business Problems, Analysed With Queries",
  "dataset": "Telco Customer Churn (IBM Sample Dataset, CC0 / Public Domain)",
  "collection_raw": "telco_raw",
  "collection_cleaned": "telco_cleaned",
  "queries": {
    "reconciliation_check": {
      "description": "Independent total count and churn count against cleaned collection to verify segment sums.",
      "pipeline": [
        {
          "$group": {
            "_id": null,
            "totalCustomers": { "$sum": 1 },
            "totalChurned": {
              "$sum": { "$cond": [{ "$eq": ["$Churn", "Yes"] }, 1, 0] }
            },
            "totalMRR": { "$sum": "$MonthlyCharges" }
          }
        },
        {
          "$project": {
            "_id": 0,
            "totalCustomers": 1,
            "totalChurned": 1,
            "totalMRR": { "$round": ["$totalMRR", 2] }
          }
        }
      ]
    },
    "problem_1_churn_rate_by_contract_and_payment": {
      "stakeholder": "VP of Customer Retention",
      "metric": "Churn Rate (%) = (Churned Customers / Total Customers) * 100",
      "threshold": "totalCustomers >= 50",
      "pipeline": [
        {
          "$group": {
            "_id": {
              "contract": "$Contract",
              "paymentMethod": "$PaymentMethod"
            },
            "totalCustomers": { "$sum": 1 },
            "churnedCustomers": {
              "$sum": { "$cond": [{ "$eq": ["$Churn", "Yes"] }, 1, 0] }
            },
            "avgMonthlyCharge": { "$avg": "$MonthlyCharges" }
          }
        },
        {
          "$match": {
            "totalCustomers": { "$gte": 50 }
          }
        },
        {
          "$project": {
            "_id": 0,
            "contract": "$_id.contract",
            "paymentMethod": "$_id.paymentMethod",
            "totalCustomers": 1,
            "churnedCustomers": 1,
            "churnRatePct": {
              "$round": [
                {
                  "$multiply": [
                    { "$divide": ["$churnedCustomers", "$totalCustomers"] },
                    100
                  ]
                },
                2
              ]
            },
            "avgMonthlyCharge": { "$round": ["$avgMonthlyCharge", 2] }
          }
        },
        {
          "$sort": { "churnRatePct": -1 }
        }
      ]
    },
    "problem_2_revenue_at_risk_by_tenure_and_service": {
      "stakeholder": "Revenue Operations Lead",
      "metric": "Churned MRR Share (%) = (Churned MonthlyCharges / Total MonthlyCharges) * 100",
      "pipeline": [
        {
          "$addFields": {
            "tenureBand": {
              "$switch": {
                "branches": [
                  { "case": { "$lte": ["$tenure", 12] }, "then": "0-12m" },
                  { "case": { "$lte": ["$tenure", 24] }, "then": "13-24m" },
                  { "case": { "$lte": ["$tenure", 48] }, "then": "25-48m" }
                ],
                "default": "49m+"
              }
            }
          }
        },
        {
          "$group": {
            "_id": {
              "tenureBand": "$tenureBand",
              "internetService": "$InternetService"
            },
            "customerCount": { "$sum": 1 },
            "totalMRR": { "$sum": "$MonthlyCharges" },
            "churnedMRR": {
              "$sum": { "$cond": [{ "$eq": ["$Churn", "Yes"] }, "$MonthlyCharges", 0] }
            }
          }
        },
        {
          "$project": {
            "_id": 0,
            "tenureBand": "$_id.tenureBand",
            "internetService": "$_id.internetService",
            "customerCount": 1,
            "totalMRR": { "$round": ["$totalMRR", 2] },
            "churnedMRR": { "$round": ["$churnedMRR", 2] },
            "churnedMRRSharePct": {
              "$round": [
                {
                  "$multiply": [
                    { "$divide": ["$churnedMRR", "$totalMRR"] },
                    100
                  ]
                },
                2
              ]
            }
          }
        },
        {
          "$sort": { "churnedMRR": -1 }
        }
      ]
    }
  }
}