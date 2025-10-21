# Titanic EDA - Task 2 (Synthetic dataset)

This repository contains an Exploratory Data Analysis (EDA) project for a Titanic-like dataset.
**Note:** Network access was not available in the execution environment, so a synthetic Titanic-like dataset was generated to perform EDA. The structure and distributions mimic the original Titanic dataset.

## Contents
- `titanic_eda.ipynb` - Jupyter Notebook with step-by-step EDA.
- `dataset/titanic.csv` - Synthetic Titanic-like dataset.
- `dataset/summary_statistics.csv` - Summary statistics for the dataset.
- `dataset/missing_values.csv` - Missing value counts per column.
- `images/` - Generated plots:
  - `histogram_age.png`
  - `boxplot_fare.png`
  - `correlation_heatmap.png`
  - `scatter_matrix.png`
  - `survivors_by_sex.png`
- `requirements.txt` - Python packages used.

## How to run
1. Clone the repository.
2. (Optional) Create a Python virtual environment.
3. Install dependencies:
```
pip install -r requirements.txt
```
4. Open `titanic_eda.ipynb` in Jupyter Notebook or JupyterLab and run cells.

## Key insights (from synthetic data)
- Age distribution is roughly centered around 30 with some missing values.
- Fare distribution shows many low fares with some higher-valued outliers.
- Sex shows a strong relationship with survival in this synthetic sample (females have higher survival probability).
