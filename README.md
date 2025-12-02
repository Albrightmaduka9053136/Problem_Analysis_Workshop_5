# Problem Analysis Workshop 5 — Nonlinear & Logistic Regression

This repository contains the Problem Analysis Workshop 5 on Nonlinear and Logistic Regression.

Contents
--------

- `Albright_9053136_ProblemAnalysis_Workshop5_Non_linear_and_Logistic_Regression.ipynb` — main Jupyter Notebook with analysis, plots, and model code.
- `Albright_9053136_ProblemAnalysis_Workshop5_Non_linear_and_Logistic_Regression.html` — exported HTML version of the notebook.
- `data/` — dataset files used by the notebook:
	- `Crop_recommendationV2.csv`
	- `Soil Nutrients.csv`

Overview
--------

The notebook demonstrates exploratory data analysis and model building for nonlinear regression and logistic regression problems using the provided datasets. It includes data cleaning, visualization, model training (scikit-learn), and evaluation steps.

Dependencies
------------

Install the main Python packages used in the notebook (tested with Python 3.8+):

```
pip install pandas numpy scikit-learn scipy matplotlib seaborn
```

Usage
-----

1. Open the notebook locally with Jupyter:

```
jupyter notebook Albright_9053136_ProblemAnalysis_Workshop5_Non_linear_and_Logistic_Regression.ipynb
```

2. To export the notebook to HTML (already included in the repo):

```
jupyter nbconvert --to html Albright_9053136_ProblemAnalysis_Workshop5_Non_linear_and_Logistic_Regression.ipynb
```

3. The notebook expects the CSV files to remain in the `data/` folder relative to the notebook.

