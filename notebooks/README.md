
# Notebooks

This directory contains the Colab Notebook used to perform the data analysis for the Earnings Post College project.

## Notebook Overview

The notebook contains the complete workflow, from loading and preprocessing the College Scorecard dataset to statistical analysis and predictive modeling.

### 1. Data Loading and Preprocessing

- Importing the College Scorecard dataset
- Selecting relevant variables
- Filtering bachelor's-degree-granting institutions
- Handling missing and suppressed values
- Creating additional analytical features

### 2. Exploratory Data Analysis

Explores the distributions and relationships among institutional characteristics, attendance costs, student outcomes, and earnings.

### 3. Data Cleaning 

- Converting numeric columns to appropriate type
- Handling missing values
- Checking for Outliers
- Checking for Duplicates

### 4. Feature Engineering

- Creating 4 new features
- Using data's dictionary to decipher variable encoding
- Dividing existing features into quartiles for more detailed analysis

### 5. Predictive Modeling

Develops and evaluates two regression models:

- Linear Regression
- Random Forest Regression

The models predict institutional median earnings using selected institutional characteristics.

Model performance is evaluated using:
- R²
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Five-fold cross-validation

## Requirements

The notebook was developed using Google Colab and uses the following Python libraries:

- `google.colab` — Google Drive integration
- `numpy` — Numerical operations
- `pandas` — Data manipulation and analysis
- `matplotlib` — Data visualization
- `seaborn` — Statistical visualization
- `scikit-learn` — Regression modeling, data splitting, cross-validation, and model evaluation

These libraries can be imported in Google Colab without manually installing them in most cases.

For a local Python environment, install the required packages using:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

## Running the Notebook

1. Download or clone the project repository.
2. Download the College Scorecard institutional dataset if it is not already included.
3. Ensure the dataset is placed in the appropriate `data/` directory.
4. Open the notebook using Jupyter Notebook or Google Colab.
5. Run the cells sequentially, starting with the imports and data-loading sections.

**Note:** File paths may need to be adjusted depending on whether the notebook is executed locally or through Google Colab.

## Outputs

The notebook generates statistical summaries, visualizations, and predictive modeling results.

Generated figures and other saved outputs are organized in the repository's `visualizations/` and `results/` directories.
