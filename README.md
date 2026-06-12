# volatility-forecasting-nifty50
# Nifty 50 Volatility Forecasting
## Quantitative Finance + Machine Learning

Forecasted Nifty 50 market volatility using three 
models — Historical baseline, GARCH(1,1), and LSTM 
Neural Network — on 6 years of NSE data (2018–2024).

## Models Built
- Historical 21-day rolling volatility (baseline)
- GARCH(1,1) — statistical volatility model
- LSTM Neural Network — deep learning approach

## Key Results
- LSTM RMSE: 0.00885 (48% better than GARCH)
- GARCH RMSE: 0.01714
- VaR Backtest at 99% confidence level completed
- VaR violations identified and plotted

## What This Demonstrates
- Time series analysis on real NSE market data
- Statistical modelling — GARCH implementation
- Deep learning — LSTM for financial forecasting
- Model evaluation — RMSE, VaR backtesting
- Risk metric calculation — annualised volatility

## Tools
Python · pandas · numpy · matplotlib · 
arch (GARCH) · TensorFlow/Keras (LSTM) · yfinance

## Files
- 1_data_overview.png — price, returns, volatility
- 2_garch_forecast.png — GARCH vs actual
- 3_lstm_comparison.png — all models comparison  
- 4_final_dashboard.png — RMSE + VaR backtest
- 4_evaluate.py — model evaluation script
