Stock Price Prediction Using ARIMA and Gradient Boosting

Invsto – Data Science Internship Assignment

Candidate: Madhav Dembla
Duration Covered: 2018–2024
Tools: Python, Pandas, NumPy, yFinance, Statsmodels, XGBoost, Matplotlib

1. Problem Statement

The objective of this project is to build a robust data science pipeline capable of processing historical stock market data and developing predictive models for stock prices.
The project focuses on comparing a statistical time-series model (ARIMA) with a machine learning model (Gradient Boosting) to understand their effectiveness in financial forecasting.

This approach reflects real-world hedge fund workflows where baseline statistical models are often compared against feature-driven machine learning models.

2. Dataset Description

The dataset consists of daily OHLCV (Open, High, Low, Close, Volume) data for multiple equities retrieved from Yahoo Finance using the yfinance API.

Stocks Used:

Apple (AAPL)

Microsoft (MSFT)

JPMorgan Chase (JPM)

Tesla (TSLA)

NVIDIA (NVDA)

Each dataset contains:

Date (index)

Open, High, Low, Close prices

Trading volume

3. Data Preparation and Cleaning
3.1 Standardization

All datasets were standardized into a common schema and indexed by date to ensure compatibility across models.

3.2 Handling Missing Values

Forward-fill (ffill) was applied to handle missing trading days.

Remaining null values were removed.

4. Exploratory Data Analysis (EDA)

Exploratory analysis was performed to understand price behavior, volatility, and market dynamics.

Key Observations:

Stock prices exhibit non-stationary behavior with long-term trends.

<img width="831" height="374" alt="image" src="https://github.com/user-attachments/assets/48bbffdb-8636-4c2c-96db-d90b9340e077" />


Log returns show volatility clustering, a common characteristic in financial markets.

Volume spikes often align with large price movements.

Visualizations Included:

Closing price trends

Log returns

Rolling means and rolling volatility

Volume analysis

<img width="847" height="374" alt="image" src="https://github.com/user-attachments/assets/cbdc846a-2b6e-44f2-ada5-8df84a35acdd" />


These findings motivated the use of returns and rolling statistics as model features.

5. Feature Engineering

To prepare the dataset for machine learning models, the following features were engineered:

Price-based Features:

Daily returns

5-day and 10-day moving averages

Rolling volatility (10-day)

Volume-based Features:

Percentage change in volume

Target Variable:

Next-day return (t+1)

Predicting returns instead of absolute prices improves stationarity and aligns better with trading strategies.

6. ARIMA Model
6.1 Model Selection

The ARIMA model was applied to JPMorgan Chase (JPM) as a representative stock.

Steps followed:

Stationarity testing using the Augmented Dickey-Fuller (ADF) test

Differencing to remove trend components

Identification of AR and MA terms using ACF and PACF plots

<img width="568" height="435" alt="image" src="https://github.com/user-attachments/assets/3a24466f-97a1-4701-ae31-172cab321f56" />

<img width="568" height="435" alt="image" src="https://github.com/user-attachments/assets/6efcc525-a97c-4a1d-ae8f-1cfc627e26af" />



Model fitting using an ARIMA(p, d, q) configuration

6.2 Forecasting

The dataset was split using a time-based split

The last 30 days were used for testing

Forecasts were compared against actual closing prices

<img width="831" height="351" alt="image" src="https://github.com/user-attachments/assets/8bec39a7-2c34-40d5-a0c3-18157a2ec8ac" />


Observations:

ARIMA captures short-term temporal dependencies

Performance degrades during volatile or regime-changing periods

ARIMA serves as a strong baseline statistical model, but lacks flexibility in handling nonlinear patterns.

7. Gradient Boosting Model
7.1 Model Choice

A Gradient Boosting Regressor (XGBoost) was used to model nonlinear relationships using engineered features.

7.2 Training Strategy

Combined data from all stocks into a single dataset

Used time-aware train-test split (no random shuffling)

Tuned hyperparameters such as:

Number of estimators

Tree depth

Learning rate

7.3 Feature Importance

Feature importance analysis showed that:

Lagged returns

Moving averages


Rolling volatility
were among the most influential predictors.
<img width="734" height="374" alt="image" src="https://github.com/user-attachments/assets/5044375a-6cce-400e-8f2a-019d3b7deb1f" />


8. Model Evaluation

Both models were evaluated using standard regression metrics:

RMSE (Root Mean Squared Error)

MAE (Mean Absolute Error)

Performance Comparison:
Model	RMSE	MAE
0	ARIMA	5.364582	4.207364
1	Gradient Boosting	0.033774	0.024787


The Gradient Boosting model outperformed ARIMA due to its ability to:

Leverage multiple features

Capture nonlinear relationships

Adapt better to market volatility

9. Trading Implications

ARIMA is suitable as a baseline or risk-monitoring model due to its interpretability.

Gradient Boosting is better suited for short-term signal generation and predictive tasks.

In practice, ARIMA can be used alongside ML models to validate signals and manage model risk.

10. Limitations and Future Work
Limitations:

Market efficiency limits predictive power

No macroeconomic or sentiment features included

Transaction costs and slippage not modeled

Future Enhancements:

ARIMAX / SARIMA models

LSTM or Transformer-based time series models

Incorporation of macroeconomic indicators

News and sentiment analysis

11. Conclusion

This project demonstrates a complete end-to-end data science pipeline for financial time-series modeling.
The comparison between ARIMA and Gradient Boosting highlights the importance of combining statistical rigor with machine learning flexibility when building trading models.

The work reflects practical considerations relevant to hedge fund environments, including data validation, feature engineering, and model evaluation.

12. References

Yahoo Finance

Statsmodels Documentation

XGBoost Documentation
