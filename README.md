## AI-Powered Demand Forecasting System

## Overview
A production-ready Demand Forecasting System built in Google Colab. This project leverages Machine Learning and Time-Series analysis to predict future product demand based on historical sales data.

## Key Features
- **Automated Preprocessing**: Handles missing values, outliers, and data type conversions.
- **Multiple Model Comparison**: Evaluates Linear Regression, Random Forest, and Facebook Prophet.
- **Auto-Selection**: Automatically selects the best-performing model based on RMSE.
- **Interactive Dashboards**: Visualizes historical trends and future forecasts using Plotly.
- **Business Insights**: Generates recommendations for safety stock and inventory risk.
- **Exportable Assets**: Saves results as CSV, a Joblib model, and a PDF summary report.

## Tech Stack
- **Languages**: Python
- **Libraries**: Pandas, NumPy, Scikit-Learn, Prophet, Plotly, ReportLab, Joblib

## Usage
1. Open the notebook in Google Colab.
2. Run the 'Setup and Installation' cell to install dependencies.
3. Upload your sales data (CSV format) when prompted.
4. The system will automatically clean the data, train models, and display the forecast dashboard.
5. Download the generated `Forecasting_Report.pdf` and `final_demand_forecast.csv` for your records.
