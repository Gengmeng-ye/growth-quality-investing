# Data access and reproduction

## Review results without a data account

The [notebook](../notebooks/growth_quality_investing.ipynb) includes recorded aggregate tables and figures. The [report](report.pdf) and [presentation](presentation.pdf) can be read without executing code or obtaining a WRDS account.

## Sources

| Source | Data used | Access |
|---|---|---|
| WRDS CRSP CIZ | Monthly security returns, prices, shares, and historical security attributes | Authorized institutional CRSP access |
| WRDS Compustat | Annual financial statements | Authorized institutional Compustat access |
| WRDS CCM | Historical CRSP–Compustat links | Appropriate WRDS subscription |
| Kenneth French Data Library | Five factors, RF, momentum, and FF12 SIC definitions | Public download |

The notebook contains the SQL queries, date ranges, filters, and public factor URLs. The evaluation period is January 1990–December 2025; earlier observations provide signal history.

- [WRDS Python package](https://pypi.org/project/wrds/)
- [WRDS data download and analysis policy](https://wrds-www.wharton.upenn.edu/pages/about/data-download-and-analysis-policy/)
- [Kenneth French Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html)

No licensed source dataset or stock-level derived panel is distributed. Vendor agreements determine permitted access and redistribution.

## Local setup

Python 3.12 was used for the submitted notebook. From the repository root:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter lab notebooks/growth_quality_investing.ipynb
```

On Windows, activate the environment with `.venv\Scripts\activate` before installing dependencies. Run all notebook cells in order and enter authorized WRDS credentials when prompted. Internet access is required for the database queries and public factor downloads.

## Colab setup

Open the notebook using its Colab link. In a setup cell before the imports, run:

```python
%pip install -q numpy pandas pyarrow matplotlib wrds statsmodels ipython
```

Then run the research notebook from its first code cell. Without a repository clone, generated folders are created under the Colab working directory. With a local clone, paths resolve to the repository root when launched from either the root or `notebooks/`.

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

These folders and their datasets are ignored by Git. The baseline CSV read by Sections 7 and 15 is generated in Section 5 of the same full run. It is not a required pre-existing input for end-to-end execution. Running only later sections requires the earlier sections' generated files.

## Recorded outputs and publication handling

The public notebook retains aggregate results from the project run. Repository preparation did not include a new WRDS execution. Financial calculations follow the submitted project; publication changes resolve paths from the project root, disable stock-level previews by default, and remove saved stock-record examples and the WRDS login transcript.

`SHOW_STOCK_LEVEL_PREVIEWS` is false by default. Do not commit credentials, downloaded datasets, stock-level previews, or login outputs after rerunning. The report and slides retain the original team attribution.

## Reproducibility boundaries

`requirements.txt` lists minimum direct dependency versions rather than an exact environment lock. WRDS records and factor releases can be revised; a later download may produce different counts or estimates. The default workflow requires WRDS/network access and does not automatically reload the submitted raw-data snapshots for an offline run.

The notebook checks stock-month uniqueness, information timing, score coverage, portfolio weights, and agreement between independently constructed returns. These checks do not eliminate missing-return or restatement bias. See [methodology and limitations](methodology.md) for the research assumptions and further validation needed.
