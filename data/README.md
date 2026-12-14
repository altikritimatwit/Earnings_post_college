
# Dataset

This directory contains the data used in the Earnings Post College project.

## Data Source

The dataset was obtained from the U.S. Department of Education's [College Scorecard](https://collegescorecard.ed.gov/data/).

**File:** `Most-Recent-Cohorts-Institution.csv`

The institutional dataset contains information about postsecondary institutions in the United States, including:
- Institutional characteristics and ownership
- Admissions and selectivity
- Attendance costs and tuition
- Student demographics
- Financial aid and student debt
- Retention and completion rates
- Degree program distributions
- Median earnings

## Data Processing

The original dataset contains 6,272 institutions and 3,379 columns.

The following preprocessing steps were performed:

1. Selected relevant institutional features for the analysis.
2. Filtered institutions to those predominantly granting bachelor's degrees (`PREDDEG = 3`).
3. Converted numeric variables to appropriate data types.
4. Treated suppressed or unavailable values as missing.
5. Removed institutions without reported median earnings.
6. Applied median imputation to missing predictor values during predictive modeling.
7. Created additional features, including debt-to-earnings ratios and categorical groupings.

After filtering, the final dataset contained **1,805 institutions**.

## Target Variable

`MD_EARN_WNE_P10` represents median earnings 10 years after students enter an institution.

This variable is used as the target for the predictive modeling portion of the project.

## Important Notes

- The data represents institutions, not individual students.
- Pell Grant participation represents the percentage of an institution's undergraduate students receiving Pell Grants.
- Suppressed values are treated as missing rather than as actual numeric values.
- The analysis does not combine the institutional dataset with any external datasets.

## Data Availability

The original dataset is publicly available through the U.S. Department of Education's College Scorecard website:

https://collegescorecard.ed.gov/data/
