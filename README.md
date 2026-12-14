
# Earnings Post College
### An Analysis of Institutional Characteristics and Post-College Earnings

## Project Overview

This project examines the relationship between institutional characteristics, college costs, student outcomes, and median earnings at bachelor's-degree-granting institutions in the United States.

Using data from the U.S. Department of Education's College Scorecard, the analysis explores whether factors such as attendance costs, institutional ownership, Pell Grant participation, student debt, and degree completion are associated with differences in earnings.

The project also applies machine learning techniques to predict institutional median earnings based on selected characteristics.

## Research Questions

This project investigates four primary questions:

1. Is a higher cost of attendance associated with higher median earnings ten years after students enter an institution?
2. How do student outcomes differ across public, private nonprofit, and private for-profit institutions?
3. How is institutional Pell Grant participation associated with student debt, completion rates, and median earnings?
4. Which institutional characteristics best predict median earnings, and how accurately can they be predicted?

## Dataset

The dataset comes from the [U.S. Department of Education College Scorecard](https://collegescorecard.ed.gov/data/).

**Source file:** `Most-Recent-Cohorts-Institution.csv`

For this project, the data was filtered to bachelor's-degree-granting institutions (`PREDDEG = 3`). Institutions without reported median earnings were excluded.

| Dataset Detail | Description |
|---|---|
| Original observations | 6,272 institutions |
| Final observations | 1,805 institutions |
| Predictors | 33 institutional characteristics |
| Target variable | `MD_EARN_WNE_P10` |
| Data source | U.S. Department of Education |

The target variable represents median earnings **10 years after students enter an institution**, not 10 years after graduation.

See [`data/README.md`](data/README.md) for additional information about the dataset, variables, and preprocessing.

## Methods and Technologies

The project uses Python for data cleaning, exploratory analysis, statistical analysis, and predictive modeling.

**Libraries and tools:**
- Python 3
- Google Colab
- Google Drive
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

**Analysis techniques:**
- Data cleaning and preprocessing
- Feature engineering
- Pearson correlation analysis
- Descriptive statistical analysis
- Linear Regression
- Random Forest Regression
- Model evaluation using R², MAE, RMSE, and cross-validation

## Requirements

This project uses Python 3 and the following libraries:

| Package | Purpose |
|---|---|
| NumPy | Numerical operations |
| Pandas | Data manipulation and analysis |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Regression modeling and model evaluation |

### Installation

Clone the repository:

```bash
git clone https://github.com/altikritimatwit/Earnings_post_college.git
cd Earnings_post_college
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

### Environment

The notebook was developed using Google Colab and Google Drive. Users running it locally may need to modify the Google Drive mounting and file-loading cells.

## Key Findings

### Cost and Earnings

- Attendance cost and median earnings have a moderate positive correlation across all institutions (`r = 0.52`).
- The relationship is strongest among private nonprofit institutions (`r = 0.71`).

### Institutional Ownership

- Public and private nonprofit institutions have similar median earnings.
- Private for-profit institutions have lower median earnings and higher median graduate debt among the three ownership categories.

### Pell Grant Participation

- The percentage of Pell Grant recipients has a negative association with both institutional median earnings (`r = -0.52`) and completion rates (`r = -0.54`).
- The relationship with median graduate debt is weakly positive (`r = 0.09`).
- These relationships describe institutional-level patterns and do not represent individual student outcomes.

### Predictive Modeling

Two regression models were evaluated:

| Model | Test R² | MAE | RMSE |
|---|---:|---:|---:|
| Linear Regression | 0.72 | $6,903 | $9,770 |
| Random Forest | 0.80 | $5,346 | $8,295 |

Random Forest outperformed Linear Regression on the test set. Average faculty salary (`AVGFACSAL`) was the most important feature in the Random Forest model.

## Repository Structure

```text
Earnings_post_college/
│
├── README.md
├── requirements.txt
│
├── data/
│   └── README.md
│
├── docs/
│   ├── methodology.md
│   └── data_dictionary.md
│
├── final report/
│   └── Earnings_Post_College_Report.pdf
│
├── notebooks/
│   ├── README.md
│   └── Earnings_post_college_DSF.ipynb
│
├── results/
│   ├── key_findings.md
│   └── model_performance.csv
│
└── visualizations/
    ├── cost_vs_earnings.png
    ├── ownership_comparison.png
    ├── pell_earnings.png
    ├── pell_completion.png
    └── feature_importance.png
```

*The structure above describes the intended organization of the project.*

## How to Run

1. Clone the repository.
2. Install the dependencies using `pip install -r requirements.txt`.
3. Download the College Scorecard institutional dataset from the [official data source](https://collegescorecard.ed.gov/data/).
4. Place `Most-Recent-Cohorts-Institution.csv` in the appropriate `data/` directory.
5. Open the notebook in the `notebooks/` directory using Google Colab or Jupyter Notebook.
6. Update the dataset file path and Google Drive mounting cells if necessary.
7. Run the notebook cells sequentially.

## Limitations

- The analysis uses institution-level data rather than individual student records.
- Correlations and descriptive comparisons do not establish causation.
- Missing predictor values are handled through median imputation.
- Model performance may vary with different train-test splits and model configurations.
- Random Forest feature importance indicates predictive contribution, not causal influence.

## Author

**Mina Al Tikriti**  
Computer Science Student  
Wentworth Institute of Technology
