# Telecom Churn Prediction

This project contains two Jupyter notebooks for analyzing and modeling customer churn in a telecom dataset.

## Files

- `Telecom_Churn_EDA.ipynb` — Exploratory data analysis and churn insights.
- `Telecom_churn_model.ipynb` — Data cleaning, feature engineering, model training, and evaluation.

## Dataset

The notebooks use data files located at `/datasets/final_provider/`:
- `contract.csv`
- `personal.csv`
- `internet.csv`
- `phone.csv`

These files are merged using `customerID`.

## Key workflows

### EDA Notebook

- Loads the contract, personal, internet, and phone datasets.
- Checks for duplicates and missing values.
- Converts `TotalCharges` to numeric and inspects basic statistics.
- Merges all sources into a single `full_df`.
- Creates a churn target: `Churn = (EndDate != 'No')`.
- Fills missing service categories with `no_internet`, `no_phone`, or `no internet`.
- Engineers tenure and charge categories for analysis.
- Visualizes churn across contract type, payment method, service usage, internet service, tenure, and other customer segments.
- Summarizes business insights such as higher churn for month-to-month contracts and electronic check payments.

### Model Notebook

- Loads and merges the same dataset files.
- Cleans missing values consistently with the EDA notebook.
- Builds features including:
  - churn target
  - tenure in days/months and tenure groups
  - charge quartiles
  - customer lifetime value (CLV) segments
  - service count and high-risk flags
  - commitment score for contract type
- Splits data into training, validation, and test sets with stratified churn sampling.
- Encodes categorical columns with label encoding and one-hot encoding.
- Trains and compares several models:
  - Dummy classifier baseline
  - Logistic Regression
  - Random Forest with randomized search
  - CatBoost with randomized search
  - LightGBM with randomized search
  - Gradient Boosting with randomized search
- Selects a final CatBoost model and evaluates it on the test set.

## Dependencies

The notebooks use these Python libraries:

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `catboost`
- `lightgbm`

## Notes

- The project expects external dataset files at `/datasets/final_provider/`.
- Data files are not included in this repository.
- Run the notebooks in Jupyter or VS Code to reproduce the analysis and model results.

## .gitignore

A `.gitignore` is included to exclude common Python, Jupyter, environment, and temporary files.
