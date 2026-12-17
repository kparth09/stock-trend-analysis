# Stock Price & Moving Average Trend Analysis (Time Series EDA)

**Day 6** of my December Data Science Challenge: performing **Time Series Exploratory Data Analysis** on `AAPL`, `MSFT`, and `GOOGL` using Python, `yfinance`, Pandas, Matplotlib, and Seaborn.

## What This Notebook Covers
1. **Moving Averages:** 20-day and 50-day Simple Moving Averages (SMA) overlaid on closing prices to spot trend shifts.
2. **Normalized Performance (Base = 100):** Compares cumulative growth fairly across different stock price scales.
3. **Returns & Volatility:** Daily percentage return distribution and 30-day rolling volatility.
4. **Cross-Stock Correlation:** Heatmap of daily return correlations across tech stocks.

## How to Run
1. Open `stock_trend_analysis.ipynb` in **Google Colab** or **Jupyter Notebook**.
2. Click **Runtime → Run all** (fetches live data via `yfinance` with an automatic offline fallback).
