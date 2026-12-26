# HistoricalData.net

[HistoricalData.net](https://historicaldata.net/) provides historical US stock and options data in CSV files for research and backtesting.

## Run a lesson in Google Colab

Open a notebook and select **Runtime → Run all**. Each lesson reads and verifies the free samples.

- [Build an SPX volatility surface with Python](https://colab.research.google.com/github/HistoricalData-net/option-volatility-research/blob/v1.1.0/spx-surface.ipynb)
- [Backtest a SPY covered call in Python](https://colab.research.google.com/github/HistoricalData-net/option-backtesting/blob/v1.1.0/spy-covered-call.ipynb)
- [Measure survivorship bias in a US stock backtest](https://colab.research.google.com/github/HistoricalData-net/stock-survivorship-bias/blob/v1.1.0/survivorship.ipynb)

[When midpoint IV is missing](https://github.com/HistoricalData-net/option-volatility-research/tree/main/iv-fields) compares all eight midpoint status codes with the availability of fitted estimates.

## Run the tools

- [**Backtest SPY options in Python**](https://github.com/HistoricalData-net/option-backtesting) — Compare covered calls, cash-secured puts, put spreads and iron condors. Change the target delta, expiration and fees, then inspect how next-session fills affect the result.
- [**Connect an AI client through MCP**](https://github.com/HistoricalData-net/historicaldata-mcp) — Check coverage and preview a sample through the public endpoint, or run the local read-only server to summarize a downloaded CSV.

## Reproduce a study

Both studies use the July–December 2022 free samples. Each includes a Python script, a Jupyter notebook, a chart and machine-readable results.

| Study | What the sample shows |
| --- | --- |
| [SPY options · Midpoint IV vs fitted IV](https://github.com/HistoricalData-net/option-volatility-research) | With 1–7 days left, the median absolute gap was **0.1512 volatility points** across all paired strikes and **0.0510** for strikes within 2% of spot. |
| [Stocks · Survivorship bias and TWTR](https://github.com/HistoricalData-net/stock-survivorship-bias) | Screening a three-stock basket using December membership lowered the July 1–October 27 return by **14.79 percentage points** in this example. |

## Try a dataset in Python

Start with the [free sample files](https://historicaldata.net/samples.html) for July–December 2022. Both examples read the ZIP directly using the Python standard library. No account or API key is required.

| Research question | Python example | Dataset |
| --- | --- | --- |
| How far does fitted IV differ from midpoint IV across SPY strikes? | [Compare a single expiration](https://github.com/HistoricalData-net/option-data-examples) | [End-of-day options chains](https://historicaldata.net/options.html) |
| Did TSLA really fall 67% in one session? What happens when TWTR stops trading? | [Handle splits, sessions and delistings](https://github.com/HistoricalData-net/stock-data-examples) | [Daily and 1-minute stock bars](https://historicaldata.net/stocks.html) |

## Check coverage before a backtest

- **Options** — History starts in February 2002. Coverage varies by underlying and field. Check [coverage by year](https://historicaldata.net/historical-options-coverage-by-year.html) and [how to use the two IV fields](https://historicaldata.net/midpoint-iv-vs-fitted-iv.html).
- **Stocks** — History starts in October 2003 and includes delisted securities. Review [delistings by year](https://historicaldata.net/us-stock-delistings-by-year.html) and [survivorship bias](https://historicaldata.net/survivorship.html).

The [options report](https://historicaldata.net/options-data-quality-report.html) compares selected observations with Cboe samples. The [stock report](https://historicaldata.net/stock-data-quality-report.html) compares selected bars with NYSE Daily TAQ. Each report identifies the dates, fields and limits of its comparison.

[Research guides](https://historicaldata.net/research.html) · [Methodology](https://historicaldata.net/methodology.html) · [API and MCP](https://historicaldata.net/api.html) · [Contact us](mailto:info@historicaldata.net)
