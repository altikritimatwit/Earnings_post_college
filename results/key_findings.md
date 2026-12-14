
# Key Findings

This document summarizes the main findings from the Earnings Post College analysis.

## 1. Cost of Attendance and Earnings

- Overall correlation: 0.52
- Public institutions: 0.46
- Private nonprofit institutions: 0.71
- Private for-profit institutions: 0.47

Attendance costs had a moderate positive association with median earnings across institutions.

## 2. Institutional Ownership

| Ownership | Median Earnings | Median Graduate Debt | Median Completion |
|---|---:|---:|---:|
| Public | $59,509 | $19,500 | 51% |
| Private Nonprofit | $59,055 | $23,250 | 58% |
| Private For-Profit | $44,016 | $28,791 | 36% |

Private for-profit institutions had the lowest median earnings and completion rates, as well as the highest median graduate debt.

## 3. Pell Grant Participation

The percentage of Pell Grant recipients had the following correlations:

- Median earnings: -0.52
- Completion rates: -0.54
- Graduate debt: 0.09

Institutions with higher Pell Grant participation generally had lower median earnings and completion rates.

These are institutional-level associations and should not be interpreted as individual student outcomes.

## 4. Predictive Modeling

| Model | R² | MAE | RMSE |
|---|---:|---:|---:|
| Linear Regression | 0.72 | $6,903 | $9,770 |
| Random Forest | 0.80 | $5,346 | $8,295 |

Random Forest performed better than Linear Regression across all three test-set evaluation metrics.

Average faculty salary (`AVGFACSAL`) was the most important feature in the Random Forest model.
