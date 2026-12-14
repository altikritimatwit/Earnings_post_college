
# Notebooks

This directory contains the Jupyter/Google Colab notebook used to analyze the College Scorecard dataset for the Earnings Post College project.

## Notebook Overview

The notebook follows the complete data analysis workflow, from loading and preprocessing the dataset to exploratory analysis and predictive modeling.

### 1. Data Loading and Preprocessing

- Loading the College Scorecard institutional dataset
- Selecting relevant variables for analysis
- Filtering for bachelor's-degree-granting institutions
- Converting variables to appropriate numeric types
- Handling missing and suppressed values
- Checking for duplicate institutions and potential outliers

### 2. Exploratory Data Analysis

Examines the distributions and relationships among institutional characteristics, attendance costs, student outcomes, and median earnings.

### 3. Feature Engineering

Creates additional features to support the analysis, including:

- Grouping institutions by ownership type
- Dividing Pell Grant participation and attendance costs into quartiles
- Calculating the debt-to-earnings ratio

### 4. Predictive Modeling

Develops and evaluates two regression models to predict institutional median earnings:

- Linear Regression
- Random Forest Regression

Model performance is evaluated using:

- R²
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Five-fold cross-validation

## Requirements

The notebook was developed using Google Colab and the following Python libraries:

- `numpy`
- `pandas`
- `matplotlib`
- `seaborn`
- `scikit-learn`

To install the required packages in a local Python environment, run:

```bash
pip install -r requirements.txt
```

Google Colab users can generally access these libraries without additional installation.

## Running the Notebook

1. Clone or download the project repository.
2. Download the College Scorecard institutional dataset if it is not already included.
3. Place the dataset in the appropriate `data/` directory.
4. Open the notebook using Google Colab or Jupyter Notebook.
5. Update any file paths as needed for your environment.
6. Run the notebook cells sequentially, beginning with the imports and data-loading sections.

**Note:** The notebook was originally developed in Google Colab using Google Drive for file access. Some file paths and Drive mounting instructions may need to be adjusted when running locally.

## Outputs

The notebook produces:

- Statistical summaries and correlation analyses
- Exploratory data visualizations
- Regression model performance metrics
- Random Forest feature importance results

Saved figures and other project outputs are organized in the repository's `visualizations/` and `results/` directories, where applicable.
