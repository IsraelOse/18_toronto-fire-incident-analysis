# Toronto Fire Incident Analysis: Demand, Response Time, and Financial Loss

A predictive analytics project analysing Toronto Fire Services incident data (2011-2024) to model response times, classify high-loss events, and forecast weekly demand.

## Overview

This project applies the CRISP-DM methodology to 36,564 fire incident records from the City of Toronto Open Data portal, combined with Statistics Canada CPI data for inflation adjustment. Built as group coursework for **DAMO 510 - Predictive Analytics** (University of Niagara Falls Canada, Winter 2026).

## Objectives

1. **Response Time Regression:** Predict fire service response times using incident characteristics, location, and temporal features
2. **High-Loss Classification:** Binary classification of incidents with estimated dollar loss >= CAD 100,000
3. **Weekly Demand Forecasting:** Time-series forecasting of weekly incident volume for resource planning

## Dataset

| File | Records | Description |
|------|---------|-------------|
| `Toronto_Fire_Incidents_2011_2024_Original.csv` | 36,564 | Raw incident records from City of Toronto Open Data |
| `StatCan_CPI_Table_18-10-0005-01_Original.csv` | - | Statistics Canada CPI table for inflation adjustment |
| `Toronto_Fire_Cleaned_Analytical.csv` | 36,564 | Cleaned and feature-engineered analytical dataset |

## Methodology

- **Data Preparation:** Missing value imputation, outlier treatment, CPI-based inflation adjustment, feature engineering (time-of-day, day-of-week, ward-level aggregations)
- **Regression:** Multiple linear regression and regularized models for response time prediction
- **Classification:** Logistic regression and tree-based models for high-loss event detection
- **Forecasting:** Time-series decomposition and forecasting for weekly incident demand

## Files

| File | Description |
|------|-------------|
| `Toronto_Fire_Full_Analysis.ipynb` | Complete Jupyter notebook with all analysis |
| `Toronto_Fire_Final_Report.docx` | Written project report |
| `Toronto_Fire_Final_Presentation.pptx` | Project presentation slides |
| `*.csv` | Data files (see Dataset table above) |

## Tools

- **Language:** Python
- **Libraries:** `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`, `statsmodels`
- **Methodology:** CRISP-DM
