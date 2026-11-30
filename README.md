# Home Depot Equity Research

**Letter H of the A–Z Equity Research series · Valuation date: 27 November 2026**

This Python notebook compares Home Depot (HD) with Lowe’s (LOW) and uses SPY as a market benchmark. It asks two questions: **How much of a premium did Home Depot trade at relative to Lowe’s, and how fast would its cash flow need to grow to support its own market valuation?**

## Key findings

| Trailing valuation measure | Home Depot | Lowe’s |
|---|---:|---:|
| P/E | 25.15× | 19.84× |
| EV/EBITDA | 16.15× | 12.84× |
| Free cash flow yield | 4.18% | 6.02% |

Home Depot traded at about a **27% P/E premium** and a **26% EV/EBITDA premium** to Lowe’s, while producing less trailing free cash flow per dollar of market cap. In the first nine months of FY2026, Home Depot’s sales grew **5.17%** versus **9.27%** for Lowe’s. Home Depot’s free cash flow grew faster (**23.75%** versus **5.07%**), even as operating margins fell at both companies.

At **8.40% WACC** and **2.50% terminal growth**, the reverse DCF solves for **12.82% annual FCFF growth** over five years to match Home Depot’s **$411.89 billion** enterprise value. Historical FCFF declined at a **4.59% annual rate** from FY2020 to FY2025. If sales grow at their historical **4.51%** annual pace, the FCFF margin would need to rise from **8.96%** to **13.14%** by Year 5. These are model-implied requirements under stated assumptions, not forecasts.

## What the notebook covers

| Section | Outputs |
|---|---|
| Stock performance | Historical CAGR, 2026 YTD return, annualized volatility, maximum drawdown, tracking error and information ratio versus SPY, plus rebased performance charts |
| Financial performance | Home Depot FY2020–FY2025 operating history, nine-month peer comparison and trailing twelve-month calculations |
| Relative valuation | Market cap, enterprise value, trailing P/E, EV/EBITDA and FCF yield |
| Reverse DCF | Historical FCFF, cost of capital, implied five-year FCFF growth, a 3×3 WACC and terminal growth sensitivity table, and the required Year 5 FCFF margin |

The historical stock comparison covers 2020–2025. The 2026 YTD period runs through 27 November. Each window uses the previous year-end close as its starting point. Financial periods follow each company’s fiscal calendar.

## Run locally

1. Install the dependencies in your Python environment:

   ```bash
   python -m pip install notebook pandas numpy matplotlib seaborn yfinance mplfinance scipy
   ```

2. Launch Jupyter:

   ```bash
   jupyter notebook
   ```

3. Open [HomeDepot(1).ipynb](HomeDepot%281%29.ipynb) and run the cells from top to bottom. The price download requires internet access. Filing inputs are entered directly in the notebook.

## Valuation conventions

- **Trailing twelve months:** FY2025 + 9M FY2026 − 9M FY2025. Ratios are calculated after combining their underlying amounts. The diluted EPS bridge is an estimate.
- **FCF yield:** (Operating cash flow − capital expenditure) ÷ market capitalization.
- **Reverse DCF:** FCFF = NOPAT + depreciation and amortization − capital expenditure + the signed working capital cash impact. The solver adjusts Years 1–5 FCFF growth until modeled enterprise value matches market enterprise value. Terminal growth applies from Year 6 onward.
- **Price data:** Use adjusted prices for return analysis and unadjusted cutoff closes for valuation. Before refreshing the analysis, check the notebook’s `yfinance` adjustment settings and verify the raw closing prices used for market cap and P/E.

## Data sources

- Market prices: Yahoo Finance via `yfinance`.
- Home Depot: [FY2022 Form 10-K](https://www.sec.gov/Archives/edgar/data/354950/000035495023000059/hd-20230129.htm), [FY2025 Form 10-K](https://www.sec.gov/Archives/edgar/data/354950/000162828026019436/hd-20260201.htm), and [Q3 FY2026 Form 10-Q](https://www.sec.gov/Archives/edgar/data/354950/000162828026075287/hd-20261101.htm).
- Lowe’s: [FY2025 results](https://www.sec.gov/Archives/edgar/data/60667/000006066726000020/exhibit991-01302026.htm) and [Q3 FY2026 Form 10-Q](https://www.sec.gov/Archives/edgar/data/60667/000006066726000130/low-20261030.htm).
- Cost of capital: [U.S. Treasury daily yield curve](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?field_tdr_date_value_month=202611&type=daily_treasury_yield_curve) and [Aswath Damodaran’s implied equity risk premium](https://pages.stern.nyu.edu/~adamodar/New_Home_Page/home.htm).

**Author:** Olalekan Akinola
