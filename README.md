Created a simple end-to-end notebook for a stock-price-predictor (linear regression) that downloads previous datasets of historical prices with yfinance. Trains a scikit-learn LinearRegression model to predict the following day's closing stock price from today's. Creates a visualization of the model's performance (available in stock_predictor.ipynb).

Data: yf.download (ticker, start, end); TSLA (default), 01/01/2020 - 01/01/2024
Target: Target = Close (t + 1)
Model: LinearRegression() trained on Close to Target
Model Evaluation: Prints MSE, MAE, R^2, and visualization of Actual vs Predicted

Requirements: Python 3.9+, pandas, numpy, matplotlib, scikit-learn, yfinance, joblib

Quick Start: pip install pandas numpy matplotlib scikit-learn yfinance joblib
OR
Open stock_predictor.ipynb in Jupyter/VS Code and (optional) change the ticker and date range. 

Next Planned Additions: 
1. Technical features (e.g. SMA/EMA, momentum, volatility)
2. Compare models (Ridge/Lasso, RandomForest, XGBoost)
3. Save and run as a script and log results to see performance




