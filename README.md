# GARP Stock Screener and Backtest

Does a "growth at a reasonable price" strategy beat the market? I wanted to find out, so I built a backtest in Python that tests a simple GARP strategy on S&P 500 stocks from 2015 to 2026.

**Short answer: not this simple version.** After fixing a stock-split bug, the strategy returned 15.1% a year vs. 13.0% for the S&P 500. But a random portfolio from the same stocks usually did better, the strategy was a lot riskier, and almost all of its extra return came from one year (the rebound after the COVID crash).

## How the strategy works

Every April from 2015 to 2025, the backtest:

1. Looks at every S&P 500 company
2. Keeps the ones with earnings growth between 5% and 50% and a PEG ratio of 1.5 or lower
3. Buys the 25 stocks with the lowest PEG, with the same amount of money in each
4. Holds them for a year, then starts over

The PEG ratio is the P/E ratio divided by the earnings growth rate. It's a quick way to check whether a stock's price is fair for how fast the company is growing.

## Avoiding look-ahead bias

A backtest can only use information people actually had at the time. Companies file their annual reports a couple of months after their year ends, so I pulled earnings from the SEC's EDGAR database along with the date each number was filed. Each year's screen only uses filings that were public by that date.

## Results (April 2015 to April 2026)

| | $1 grows to | Per year | Volatility | Sharpe | Worst year |
|---|---|---|---|---|---|
| GARP screen | $4.71 | 15.1% | 33.0% | 0.50 | -25.7% |
| S&P 500 (SPY) | $3.83 | 13.0% | 20.6% | 0.61 | -12.1% |
| Equal-weight S&P 500 (RSP) | $2.87 | 10.1% | 26.0% | 0.40 | -22.7% |
| 25 random stocks, same list (median) | $5.31 | about 16.4% | | | |

- The screen beat the S&P 500 in 7 of 11 years, but only beat 28% of 200 random portfolios.
- Leaving out the 2020 rebound year, $1 grows to about $2.29 with the screen and $2.32 with SPY.

## The bug

My first version mixed Yahoo's split-adjusted prices with SEC earnings that weren't adjusted for splits. That made companies that split their stock later look much cheaper than they really were. Since companies usually split after their stock has gone up a lot, the bug was quietly picking future winners. Before the fix, the backtest showed $1 growing to $7.05 and beating 86% of random portfolios.

## Limitations

- **Survivorship bias:** the stock list is today's S&P 500, which leans toward companies that did well.
- **Small sample:** 11 years isn't enough to prove or disprove an edge with real confidence.
- **No trading costs or taxes.**
- **Earnings only:** the backtest doesn't use a revenue growth filter.

## How to run it

1. Open `Dillon_Baker_GARP_Backtest.ipynb` in [Google Colab](https://colab.research.google.com) (File, then Upload notebook).
2. In Section 3, replace the placeholder in the `HEADERS` line with your own name and email. The SEC requires this.
3. Click Runtime, then Run all. It takes about 15 to 20 minutes.

**Built with:** Python, pandas, NumPy, yfinance, SEC EDGAR API

Dillon Baker, Illinois Wesleyan University (Finance major, Data Science minor)
