# Data access and reproduction

## Sources

| Source | Data used | Access |
|---|---|---|
| WRDS CRSP CIZ | Monthly security returns, prices, shares, and historical security attributes | Authorized institutional CRSP access |
| WRDS Compustat | Annual financial statements | Authorized institutional Compustat access |
| WRDS CCM | Historical CRSP–Compustat links | Appropriate WRDS subscription |
| Kenneth French Data Library | Five factors, RF, momentum, and FF12 SIC definitions | Public download |

The notebook contains the SQL queries, date ranges, filters, and public factor URLs. The return evaluation period is January 1990–December 2025; earlier observations provide signal history.

- [WRDS Python package](https://pypi.org/project/wrds/)
- [WRDS data download and analysis policy](https://wrds-www.wharton.upenn.edu/pages/about/data-download-and-analysis-policy/)
- [Kenneth French Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html)

No licensed source dataset or stock-level derived panel is distributed. WRDS guidance requires respecting vendor agreements and storing downloaded data privately. Access through WRDS does not itself authorize public redistribution.

## Files generated locally

```text
Data/
  raw/
    crsp.parquet
    funda.parquet
    links.parquet
    siccodes12.zip
  stock_monthly_panel.parquet
  crsp_market_monthly_returns.csv
  fama_french_5_factors_monthly.csv
  fama_french_momentum_monthly.csv
  data_dictionary.csv
results/
  baseline_vw_monthly_returns.csv
  ... other portfolio and validation outputs
  portfolio_analysis/
```

These folders and their datasets are ignored by Git. The baseline CSV used by Sections 7 and 15 is generated in Section 5 of the same full run. It is not a required pre-existing input for end-to-end execution.

## Execution checks

The notebook checks stock-month uniqueness, information timing, score coverage, portfolio weights, and agreement between independently constructed returns. It preserves observed missing stock returns and labels the portfolio-level zero-return assumption explicitly.

For a fresh environment, install `requirements.txt`, supply authorized WRDS credentials at the connection prompt, and run all cells in order. Do not commit login outputs, stock-level previews, downloaded datasets, or credential files after rerunning. The saved public outputs are aggregate summaries from the project run.

The data release and exact original package builds are not locked. A fresh download can produce slightly different counts or estimates. Reproducing results without WRDS/network access is not currently supported by the notebook's default download workflow.
