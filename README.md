# ML Pairs Trading: Selection + Forecasting + Walk-Forward Backtesting

This project implements a machine learning oriented pairs trading pipeline:
1) generate candidate pairs
2) engineer time-series and spread features
3) train models to rank/select tradable pairs and/or forecast spread reversion
4) run walk-forward backtests with realistic costs and risk controls

## Why ML for pairs trading

Pairs trading performance depends on regime stability, hedge ratio drift, and mean-reversion strength.
This repo treats pair selection and trade triggering as supervised learning problems and evaluates them
using leakage-safe walk-forward validation.

## Pipeline
- **Candidate generation:** universe filtering and pair screening
- **Feature engineering:** stationarity, half-life, stability, volatility, regime features
- **Labeling:** next-window Sharpe (classification) and/or spread reversion (classification/regression)
- **Models:** baseline cointegration based time series model + tree models 
- **Evaluation:** AUC/PR + Sharpe, drawdown, turnover, hit-rate
- **Backtesting:** walk-forward with transaction costs, exposure limits

## Results


