# HistoricalData.net

[HistoricalData.net](https://historicaldata.net/) provides historical US stock and options data in CSV files for research and backtesting.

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
