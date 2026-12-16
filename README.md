# Macro Factor Decomposition

Reduce monthly changes in seven US macro series to three principal components, measure how five ETFs load on them, and size a TLT hedge for the first component.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/diegoramfin/Macro-Factor-Decomposition/blob/main/macro_factor_decomp.ipynb)

## Data

Monthly, 2006 to 2024: unemployment, yields, credit spread, CPI, oil and the dollar from FRED; SPY, TLT, GLD, HYG and EEM from Yahoo Finance.

## What is inside

- PCA on standardised monthly changes in the macro series
- OLS of each ETF's monthly return on the three components
- A TLT hedge that zeroes a 40/30/10/10/10 portfolio's exposure to the first component

## Results from the saved run

The three components explain 67% of macro variance. They explain 20% (gold) to 61% (EEM) of monthly ETF returns. Neutralising the first component takes a 0.17 TLT position per $1 of portfolio.

## Running it

Open the notebook in Colab and run all cells; the first cell installs what it needs (yfinance, statsmodels, scikit-learn, seaborn). Locally, install the same packages with pip and run it in Jupyter. Data downloads need an internet connection and no API key.

## Known limitations

- Loadings are fitted in-sample over the whole period.
- Macro data is used as of month-end with no publication lag.

## License

MIT
