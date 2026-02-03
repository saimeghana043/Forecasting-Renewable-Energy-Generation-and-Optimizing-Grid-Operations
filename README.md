Renewable Energy & Electricity Demand Forecasting

Overview
This project develops short-horizon (5-minute interval) forecasts for solar PV generation, wind power generation, and electricity demand using a data-driven machine learning approach. Accurate short-term forecasting supports renewable integration, net load prediction, and grid operations including energy storage scheduling.

Objectives
• Forecast short-term solar PV and wind power generation
• Forecast electricity demand and net load
• Compare machine learning models with baseline approaches
• Evaluate the impact of forecasting on storage scheduling and peak load reduction

Dataset
Renewable Energy and Electricity Demand Time Series with Exogenous Variables
Source: Mendeley Data (2023)

Key Features:
• 5-minute temporal resolution
• Solar PV, wind generation, electricity demand
• Meteorological and engineered temporal variables

Methodology
• Data preprocessing and feature engineering
• Exploratory time series analysis
• Baseline and ML model development (e.g., XGBoost)
• Evaluation using MAE, RMSE, and MAPE
• Application to net load and storage scheduling

Hypotheses
H1: ML models with climate and temporal features outperform baseline models.
H2: Accurate net load forecasts improve storage scheduling and reduce peak demand.

Tools & Environment
Python, Pandas, NumPy, Scikit-learn, XGBoost, Matplotlib
Jupyter Notebook environment

Project Structure
data/
notebooks/
results/
README.docx

Key Outcomes
• Improved short-horizon forecasting accuracy
• Demonstrated value of weather variables
• Support for forecast-driven grid decisions
