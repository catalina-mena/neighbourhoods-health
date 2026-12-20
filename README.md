# Neighbourhoods & Health: Predicting Municipality-Level Mental-Health Risk

A group machine-learning project exploring whether access to everyday services adds predictive value beyond socioeconomic indicators and urban density for modeled anxiety and depression risk across 342 Dutch municipalities.

## Research question

Do distances to general practitioners, supermarkets, schools, and daycare centers improve predictions of municipality-level high anxiety/depression risk beyond socioeconomic characteristics and address density?

## Approach

- Joined 2024 neighborhood characteristics from Statistics Netherlands (CBS) with modeled health estimates from the National Institute for Public Health and the Environment (RIVM).
- Compared three feature sets: socioeconomic indicators, those indicators plus address density, and those indicators plus density and service distances.
- Evaluated Ridge Regression and Random Forest models using training-only imputation pipelines and 5-fold cross-validation; compared with a mean-prediction baseline.
- Examined residuals and prediction behavior, then evaluated the selected model on a held-out validation split.

## Results

The full-feature Ridge model achieved a mean cross-validated R² of **0.795** and validation R² of **0.781** (RMSE **0.741**). The mean baseline achieved validation R² of **-0.002** (RMSE **1.584**). The Random Forest model had validation R² of **0.741** (RMSE **0.806**).

Adding service-distance features did not improve every municipality's prediction. Interpret these scores cautiously: the outcome is a municipality-level modeled estimate, not an individual diagnosis, and predictive associations do not establish causation. The project is exploratory and based on a single held-out split.

## Notebook

- [Open the analysis notebook](ML_Group_Project.ipynb)
- [Open in Google Colab](https://colab.research.google.com/github/catalina-mena/neighbourhoods-health/blob/main/ML_Group_Project.ipynb)

## Tools

Python, pandas, NumPy, scikit-learn, Matplotlib, and Seaborn.

## Collaboration and attribution

This was completed as a **group project**. The notebook builds on the course starter notebook and data files made available by [MLwPython-labs](https://github.com/batuatas/MLwPython-labs). Credit and contributions should be understood as shared among the project group; this portfolio page does not claim sole authorship.
