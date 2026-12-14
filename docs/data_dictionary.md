
# Data Dictionary

This document describes the primary variables used in the Earnings Post College analysis.

| Variable | Description |
|---|---|
| `MD_EARN_WNE_P10` | Median earnings 10 years after students enter an institution |
| `COSTT4_A` | Average cost of attendance |
| `TUITIONFEE_IN` | In-state tuition and fees |
| `TUITIONFEE_OUT` | Out-of-state tuition and fees |
| `CONTROL` | Institutional ownership category |
| `PREDDEG` | Predominant degree awarded |
| `PCTPELL` | Percentage of undergraduate students receiving Pell Grants |
| `GRAD_DEBT_MDN` | Median graduate debt |
| `C150_4` | Four-year completion rate |
| `AVGFACSAL` | Average faculty salary |
| `MD_FAMINC` | Median family income |
| `ADM_RATE` | Admission rate |
| `SAT_AVG` | Average SAT score |
| `UGDS` | Undergraduate enrollment |
| `RET_FT4` | First-year retention rate for full-time students at four-year institutions |

## Additional Engineered Features

| Feature | Description |
|---|---|
| `debt_to_earnings` | Ratio of median graduate debt to median earnings |
| Pell Grant quartile | Institution grouped by percentage of Pell Grant recipients |
| Cost quartile | Institution grouped by average cost of attendance |
| Ownership category | Public, private nonprofit, or private for-profit |

**Note:** These variables describe institutions rather than individual students. Definitions and measurement details are based on the College Scorecard dataset.
