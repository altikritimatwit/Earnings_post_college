
# Dataset

This directory contains information about the dataset used in the Earnings Post College project, including its source, preprocessing steps, and relevant variables.

## Data Source

The dataset was obtained from the U.S. Department of Education's [College Scorecard](https://collegescorecard.ed.gov/data/).

**Original file:** `Most-Recent-Cohorts-Institution.csv`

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

1. Selected relevant institutional variables for the analysis.
2. Filtered institutions to those predominantly granting bachelor's degrees (`PREDDEG = 3`).
3. Converted numeric variables to appropriate data types.
4. Treated suppressed or unavailable values as missing.
5. Removed institutions without reported median earnings.
6. Applied median imputation to missing predictor values during predictive modeling, using medians calculated from the training data.
7. Created additional features, including debt-to-earnings ratios and categorical groupings.

After filtering, 1,946 bachelor's-degree-granting institutions remained. Of these, **1,805 institutions** had reported median earnings and were retained for the final analysis.

The final dataset contains 33 predictor variables, one target variable, and three identifying columns.

## Target Variable

`MD_EARN_WNE_P10` represents the median earnings of former students **10 years after entering an institution**, not 10 years after graduation.

This variable serves as the target for the predictive modeling portion of the project.

## Important Notes

- The dataset contains institution-level information rather than individual student records.
- Pell Grant participation represents the percentage of an institution's undergraduate students receiving Pell Grants.
- Suppressed values are treated as missing rather than as actual numeric values.
- Median imputation is applied to predictor variables during predictive modeling.
- The analysis uses the institutional dataset without merging it with external datasets.

## Data Availability

The original dataset is publicly available through the U.S. Department of Education's [College Scorecard data portal](https://collegescorecard.ed.gov/data/).
