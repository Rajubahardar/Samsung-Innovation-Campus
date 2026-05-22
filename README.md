# Solar PV Power Generation Prediction

A Solar PV power generation analysis and prediction project built for Plant 2 using weather and generation sensor data. The project includes an interactive dashboard (`index.html`) and a full Jupyter notebook workflow (`main_complete.ipynb`).

## Project Overview

- Combines solar generation data and weather sensor data from Plant 2.
- Performs data cleaning, datetime processing, feature engineering, and exploratory data analysis.
- Trains and compares multiple prediction models.
- Provides an interactive web dashboard for model comparison and scenario simulation.

## Files

- `index.html`
  - Interactive dashboard for comparing 6 ML models
  - Adjustable controls for ambient temperature, module temperature, irradiation, and hour
  - Visual metrics for AC/DC power predictions, model performance, and prediction error
- `main_complete.ipynb`
  - End-to-end notebook for data preparation, analysis, modeling, and visualization
- `data/Plant_2_Generation_Data.csv`
- `data/Plant_2_Weather_Sensor_Data.csv`
- `fig1_actual_vs_predicted.png`
- `fig2_residual_distribution.png`
- `fig3_scatter_actual_vs_predicted.png`
- `fig4_model_comparison_metrics.png`
- `fig5_cumulative_error.png`
- `fig6_error_heatmap_by_hour.png`

## Key Features

- Data merge and feature extraction from raw generation and weather datasets
- Correlation analysis and exploratory visualizations
- Six predictive models including:
  - Linear Regression
  - Decision Tree Regression
  - Random Forest
  - XGBoost
  - LSTM
  - ARIMA
- Performance metrics: R², MAE, RMSE
- Dashboard includes:
  - Model selection
  - AC/DC power comparison
  - Time-series prediction sweep
  - Model ranking and error insights

## Usage

1. Open `index.html` in a browser to view the dashboard.
2. Run `main_complete.ipynb` in Jupyter Notebook / JupyterLab for the full analysis and model pipeline.
3. Ensure the `data/` folder remains in place so the notebook can load:
   - `data/Plant_2_Generation_Data.csv`
   - `data/Plant_2_Weather_Sensor_Data.csv`

## Requirements

- Python 3.x
- `pandas`
- `numpy`
- `seaborn`
- `matplotlib`
- `scikit-learn`
- `xgboost`
- `tensorflow-cpu`
- `plotly`

## Notes

- The dashboard is built for Plant 2 and visualizes predictions across 6 ML models.
- The notebook shows the complete workflow: data import, preprocessing, model training, evaluation, and visualization.
