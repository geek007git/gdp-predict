# Country GDP Forecasting Baseline

A small, notebook-oriented Python project that fits a separate linear trend for each country in [`gdp.csv`](gdp.csv) and extrapolates GDP values for **2026–2030**. It provides an interactive chart for comparing each country’s historical data against its fitted forecast.

## How it works

1. Reshape the dataset from one column per year into `Country`, `Year`, and `Value` columns.
2. Interpolate missing GDP values within each country and drop rows still missing a value.
3. Fit scikit-learn’s `LinearRegression` per country with year as the only feature.
4. Display the forecast and historical observations in a matplotlib chart controlled by an ipywidgets country selector.

## Run in Google Colab

1. Open the [original notebook](https://colab.research.google.com/gist/geek007git/5d1d714b90a2bf185f28dc0fc3ccd48f/country-forecast-model.ipynb).
2. Upload [`gdp.csv`](gdp.csv) to the Colab session so it is available at `/content/gdp.csv`.
3. Run the notebook cells and select a country in the chart’s dropdown.

[`country_forecast_model.py`](country_forecast_model.py) is the Colab-exported Python source. For local Jupyter, install [`requirements.txt`](requirements.txt) and use a copy of the source in a notebook; update the CSV path to your local copy. The checked-in source uses Colab’s absolute path.

## Limitations

This is a trend-extrapolation baseline, not an economic forecast for decision-making. It does not account for shocks, macroeconomic variables, uncertainty intervals, or out-of-sample validation.

See [LICENSE](LICENSE) for licensing terms and [SECURITY.md](SECURITY.md) for security reporting.
