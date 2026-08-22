# 🦠 COVID-19 Global Health Data Analysis

> A Python-based exploratory analysis of global COVID-19 data covering cases, recoveries, deaths, active cases, and WHO regional patterns.

## Overview

This project demonstrates how public health data can be cleaned, transformed, aggregated, and visualized to identify descriptive patterns across countries and WHO regions.

## Analytical Workflow

```text
COVID-19 Dataset
      ↓
Data Cleaning & Type Validation
      ↓
Metric Engineering
      ↓
Correlation Analysis
      ↓
WHO Regional Aggregation
      ↓
Visualization & Interpretation
```

## Metrics Engineered

- Deaths per 100 confirmed cases
- Recovered per 100 confirmed cases
- Deaths per 100 recovered cases
- Active-case comparisons
- One-week percentage changes

## Key Analysis Areas

- Standardized data across 15 features.
- Handled missing values before analysis.
- Compared confirmed, recovered, active, and death metrics.
- Analyzed relationships between major numeric indicators.
- Aggregated outcomes by WHO region.

## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 🚀 Run Locally

```bash
git clone https://github.com/Saikiranpoluka/COVID19-Data-Analysis.git
cd COVID19-Data-Analysis
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook covid_analysis.ipynb
```

## ⚠️ Interpretation Note

This is an exploratory analysis of historical pandemic data. Reported ratios are descriptive statistics and should not be interpreted as causal or clinical conclusions.

## 🎯 Portfolio Position

This is a supporting exploratory-data-analysis project. It demonstrates foundational **Python, Pandas, data cleaning, metric engineering, correlation analysis, and visualization** skills.

## 🔮 Future Improvements

- Add an interactive dashboard.
- Add time-series analysis where dated observations are available.
- Add statistical confidence intervals.
- Automate data validation and reporting.
