
# Prediction with Multiple Regression

## Overview
This repository contains end-to-end Machine Learning projects implemented using **Multiple Linear Regression** techniques.
The projects follow the complete Machine Learning Life Cycle including data understanding, EDA, model building, evaluation,
visualization, and business impact analysis.

---

## Project: 50 Startups Profit Prediction

### Objective
To predict the **profit of startups** based on historical spending data such as:
- R&D Spend
- Administration Spend
- Marketing Spend
- State

The goal is to identify which type of investment contributes most to startup profitability and support data-driven decisions.

---

### Solution Approach
- Loaded and validated the 50 Startups dataset
- Performed Exploratory Data Analysis (EDA) using Seaborn
- Applied One-Hot Encoding on the State column
- Built a **Multiple Linear Regression model**
- Evaluated the model using:
  - R² Score
  - Mean Absolute Error (MAE)
  - Root Mean Squared Error (RMSE)
- Interpreted results for business insights

---

### Key Insights
- R&D Spend has the strongest impact on Profit
- Marketing Spend has a moderate influence on Profit
- Administration Spend has minimal impact
- Profit varies slightly across different states

---

### Business Impact
- Helps startups allocate budgets efficiently
- Encourages strategic investment in R&D
- Improves financial forecasting accuracy
- Supports long-term growth planning

---

## Tools & Technologies Used
- Python
- Pandas, NumPy
- Seaborn, Matplotlib
- Scikit-learn
- Google Colab
- GitHub

---

## Repository Structure
Prediction-with-Multiple-Regression/
│
├── 50 Startups Profit Prediction/
│   ├── 50_startups_dataset.zip
│   ├── graphs.zip
│   ├── 50_startups_prj3.ipynb
│   ├── 50_Startups_Profit_Prediction_Presentation.pptx
│   └── 50_Startups_Profit_Prediction_Report.docx
│
└── README.md

---

## Keywords
multiple-linear-regression, startup-profit-prediction, machine-learning, data-science, eda,
regression, python, business-analytics, end-to-end-ml
