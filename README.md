# Dispatch Strategist: Forecasting Zonal Bike Taxi Demand

## About the Project
This project aims to forecast hourly bike taxi demand for a specific zone (Grand Central, Zone ID 107) in New York City using historical trip data and synthetic weather features. 

## Dataset
- **Source:** NYC Yellow Taxi Trip Data (2024)
- **Files:** 12 monthly `.parquet` files for 2024, downloaded from [NYC TLC](https://d37ci6vzurychx.cloudfront.net/trip-data/)
- **Features Used:**
  - Pickup datetime (`tpep_pickup_datetime`)
  - Pickup location ID (`PULocationID`)
  - Synthetic weather data (temperature, precipitation, windspeed)
  - Time-based features (hour, day of week, holidays, etc.)

## Objective
- Predict hourly demand for bike taxis in the Grand Central zone.
- Enable better dispatch and resource allocation for bike taxi services.

## Approach
1. **Data Acquisition:**
   - Downloaded all 2024 monthly trip data files.
   - Filtered trips for Grand Central zone.
   - Aggregated hourly demand and filled missing hours with zero.
2. **Feature Engineering:**
   - Generated synthetic weather data for each hour of 2024.
   - Created time-based, cyclical, lag, rolling, and holiday features.
   - Merged weather and demand data into a single DataFrame.
3. **Modeling:**
   - Used LightGBM regression to forecast demand.
   - Chronological train-test split: first 11 months for training, December for testing.
   - Early stopping to prevent overfitting.
4. **Evaluation & Visualization:**
   - Assessed model performance using MAE and RMSE.
   - Plotted actual vs. predicted demand and feature importance.
   - Detected anomalies (unexpected surges) in demand.

## Results
- **Model Performance (December 2024):**
  - Mean Absolute Error (MAE): Reported in notebook output
  - Root Mean Squared Error (RMSE): Reported in notebook output
- **Visualizations:**
  - Seasonality and demand trends
  - Forecast vs. actuals for December
  - Feature importance
  - Anomaly detection (unexpected surges)

## Key Features
- End-to-end pipeline: data download, preprocessing, feature engineering, modeling, and evaluation
- Synthetic weather data generation for robust feature engineering
- Time-series specific train-test split and lag/rolling features
- LightGBM model with early stopping
- Anomaly detection for operational insights
- Clear visualizations for demand trends and model results

## How to Run
1. Download the notebook and required data files.
2. Install dependencies: pandas, numpy, matplotlib, seaborn, lightgbm, scikit-learn.
3. Run all cells in order for full pipeline execution.

