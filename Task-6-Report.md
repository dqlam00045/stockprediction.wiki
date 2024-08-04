# This task implements a new SARIMA model into the code to predict with the previous model and create an ensemble prediction

## fit_sarima_model function

train_data: A DataFrame containing historical data used to train the SARIMA model.

test_data: A DataFrame containing data used to evaluate the model's predictions.

## Extracting Series

train_series: The 'Close' price series from the training data.

test_series: The 'Close' price series from the test data.

## Setting Frequency

Checks if the time series data has a frequency set (e.g., daily, monthly). If not, it sets the frequency to daily ('D').

This ensures the SARIMA model can properly handle the time series data.

## Model Creation and Fitting

SARIMAX:

order=(5, 1, 0): Specifies the non-seasonal components of the SARIMA model:

p=5: Number of autoregressive terms.

d=1: Number of differences to make the series stationary.

q=0: Number of lagged forecast errors to include in the model.

seasonal_order=(1, 1, 1, 12): Specifies the seasonal components:

P=1: Number of seasonal autoregressive terms.

D=1: Number of seasonal differences.

Q=1: Number of seasonal moving average terms.

s=12: Length of the seasonal cycle (e.g., 12 for monthly data with yearly seasonality).

model.fit(disp=False): Fits the model to the training data, with disp=False suppressing output during fitting.

## Making Predictions

get_forecast(steps=len(test_series)): Forecasts the future values for the number of steps equal to the length of the test series.

predicted_mean: Extracts the predicted mean values from the forecast results.

pd.Series(sarima_predictions, index=test_series.index): Converts the forecasted values into a pandas Series with the same index as the test data, making it easier to compare predictions with actual values.