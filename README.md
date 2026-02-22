# Bike Sharing Demand Prediction with AutoGluon

## Project Overview

This project tackles the [Bike Sharing Demand](https://www.kaggle.com/c/bike-sharing-demand) competition on Kaggle
using the [AutoGluon](https://auto.gluon.ai/) library. The goal is to predict the number of bikes rented per hour
based on environmental and seasonal factors, using automated machine learning with Tabular Prediction.

The project demonstrates iterative model improvement through feature engineering and hyperparameter tuning,
with each iteration submitted to Kaggle to track performance gains.

---

## Background

Bike-sharing demand prediction is highly relevant to real-world logistics problems faced by companies like
Uber, Lyft, and DoorDash. Accurately forecasting demand helps businesses:

- Prepare for spikes in service usage
- Optimize resource allocation
- Improve customer experience by reducing delays

---

## Project Steps

1. **Data Loading** — Load training and test CSV data provided by the Kaggle competition
2. **Exploratory Data Analysis (EDA)** — Understand feature distributions, correlations, and missing values
3. **Feature Engineering** — Extract and create new features (e.g. hour, day, month from datetime) to improve model performance
4. **Initial Model Training** — Train a baseline AutoGluon TabularPredictor on raw data
5. **Iterative Improvement** — Re-train with engineered features and hyperparameter tuning across multiple iterations
6. **Kaggle Submissions** — Submit predictions and track leaderboard scores across iterations
7. **Report** — Document findings, performance improvements, and insights

---

## Tech Stack

- Python
- [AutoGluon](https://auto.gluon.ai/) — Tabular Prediction
- Pandas, Matplotlib
- Kaggle API

---

## Results Summary

you can see the full results on the table.png image

---

## How to Run

```bash
# Install dependencies
pip install autogluon pandas matplotlib

# Run the notebook
jupyter notebook project_notebook.ipynb
```

---

## Report

You can see the full report on the report template md file.
