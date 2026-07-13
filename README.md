# 📈 Stock Price Prediction

A machine learning project that predicts stock closing prices using historical market data, comparing five different models to find the best performer.

## Overview
Good stock price prediction systems help traders, investors, and analysts by giving supportive information about the likely future direction of the market. This project builds and compares five ML models — from simple linear regression to a deep learning LSTM — on real historical stock data.

## Dataset
Historical OHLCV (Open, High, Low, Close, Volume) data fetched live via the `yfinance` Python library. Default ticker: `TCS.NS` — easily changeable to any NSE or global stock symbol.

## Models Compared
- Linear Regression
- Random Forest Regressor
- Support Vector Regression (SVR)
- XGBoost Regressor
- LSTM (Deep Learning)

## Tech Stack
Python, pandas, NumPy, scikit-learn, XGBoost, TensorFlow/Keras, Matplotlib, Seaborn, yfinance

## How to Run
1. Open `Stock_Price_Prediction.ipynb` in Google Colab
2. Runtime → Run all
3. (Optional) Change `STOCK_TICKER` in the Configuration cell to predict a different company

## Results
Each model is evaluated using RMSE, MAE, and R². See the notebook for the full comparison table and charts.

## Limitations
Stock prices are influenced by news, earnings, macroeconomic events, and sentiment — none of which this model sees. This project is for learning ML/time-series techniques, not for real trading decision
