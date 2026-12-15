# Machine Learning | Airbnb Price Prediction

> Applied supervised learning, feature engineering and model evaluation on real-world rental data.

**Academic project — KeepCoding Full Stack AI program, Machine Learning module.**

## Problem

Predict nightly Airbnb listing prices as a regression task, focusing on Madrid listings. The objective is to compare interpretable regularized linear models with tree-based ensembles and understand the drivers of rental prices.

## Technical approach

- Exploratory data analysis: missing values, distributions, correlations and outliers.
- Feature engineering: amenity and verification counts, categorical target encoding and numerical scaling.
- Train/test separation, cross-validation and hyperparameter search with GridSearchCV.
- Lasso regression, gradient boosting and random forest regression.
- Model comparison using mean squared error, coefficients and permutation importance.

## Findings

The notebook identifies accommodation capacity, bedrooms, bathrooms and property type as important price drivers. Lasso was the preferred model in the reported experiments, illustrating that a simpler regularized baseline can be competitive with more complex ensembles.

## Repository and execution

- [Experiment notebook](practicaML_Jaime.ipynb) — data analysis, preprocessing, training and conclusions.
- [Data](data/) — input datasets.

Open the notebook in Jupyter or a compatible environment. Install the dependencies imported in the notebook (NumPy, pandas, scikit-learn, category-encoders, matplotlib and seaborn) and check the relative data paths.

## Engineering takeaways

This project demonstrates the supervised ML workflow, model selection and interpretability. A production extension would put all preprocessing inside cross-validation pipelines, audit potential data leakage and measure performance on new geographic or temporal splits.

The original coursework and experimental results are preserved in the notebook; this is not a production pricing service.
