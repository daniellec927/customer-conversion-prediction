# Customer Conversion Prediction

> Case study from the MIT IDSS Data Science & Machine Learning program.

A machine-learning project that predicts which sales leads are most likely to convert
into paid customers for **ExtraaLearn**, an EdTech startup. Identifying high-potential
leads lets the business allocate its sales and marketing resources more effectively.

## Objective

- Build a classification model to identify leads likely to convert to paid customers.
- Find the factors that drive lead conversion.
- Build a profile of the leads most likely to convert.

## Approach

- **EDA** — univariate and bivariate analysis of lead attributes and conversion.
- **Preprocessing** — encoding categorical features and preparing the model matrix.
- **Models** — a Decision Tree and a Random Forest classifier, with pruning / tuning
  and a comparison of their performance.
- **Interpretation** — feature importances driving conversion, plus actionable insights
  and business recommendations.

## Tech stack

Python · scikit-learn · pandas · NumPy · matplotlib · seaborn

## Dataset

`ExtraaLearn.csv` — 4,612 leads with 15 attributes (interaction source, time spent on
the website, activity level, and more) and a binary conversion target. The dataset is
**not tracked** in this repository. To try it yourself, download it from
[Kaggle](https://www.kaggle.com/datasets/ajinkyachouthai/extraalearn) and place it at
`data/ExtraaLearn.csv`.

## Getting started

```bash
pip install -r requirements.txt
jupyter notebook "Potential Customers Prediction.ipynb"
```
