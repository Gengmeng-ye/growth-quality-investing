# Growth and Quality in U.S. Equity Investing

An empirical study of whether financial quality helps distinguish sustainable growth from financially weak expansion in U.S. equities over **1990–2025**.

The project combines Growth–Quality portfolio sorts, transaction-cost analysis, valuation screens, Fama–MacBeth regressions, and factor-spanning tests. Quality improves average growth-portfolio returns in the sample, but the interaction evidence is sensitive to weighting and period. The quality-within-growth spread has no significant incremental alpha after controlling for standalone quality.

[Research report](docs/report.pdf) · [Presentation PDF](docs/presentation.pdf) · [PowerPoint slides](docs/presentation.pptx) · [Research notebook](notebooks/growth_quality_investing.ipynb) · [Open in Colab](https://colab.research.google.com/github/Gengmeng-ye/growth-quality-investing/blob/main/notebooks/growth_quality_investing.ipynb)

## Research question

Does financial quality improve growth-stock selection, and is the quality premium larger among high-growth firms than among low-growth firms? Do the resulting spreads add alpha beyond standard factors and standalone quality?

Growth is three-year revenue CAGR. Quality averages signed monthly standardized measures of operating profitability, operating cash flow margins, ROA stability, and leverage. Growth is excluded from the quality score. Independent monthly tercile sorts form nine portfolios.

## Selected findings

Gross portfolio performance, January 1990–December 2025:

| Value-weighted portfolio | Annualized arithmetic mean | Sharpe ratio | Maximum drawdown |
|---|---:|---:|---:|
| High-quality growth, G3Q3 | 14.06% | 0.55 | −69.73% |
| All high-growth stocks, G3 | 13.29% | 0.54 | −67.49% |
| Standalone quality, Q3 | 12.24% | 0.63 | −54.40% |
| CRSP market | 11.00% | 0.55 | −51.48% |

- The quality screen raises the value-weighted growth portfolio's average annual return by approximately 0.77 percentage points, with little Sharpe improvement and a deeper maximum drawdown.
- The equal-weighted interaction spread is 0.297% per month (six-lag Newey–West p = 0.020); the value-weighted interaction is not significant (p = 0.370).
- At a one-sided trading cost of 50 bps, the quality-within-growth long–short spread falls to 0.51% per year under value weighting and −0.38% under equal weighting.
- Adding standalone quality to FF5 + momentum reduces the value-weighted quality-within-growth alpha to 0.40% per year (t = 0.30).

![Quality premiums across growth groups](assets/quality_premia.png)

![Cumulative returns and drawdowns](assets/cumulative_returns_and_drawdowns.png)

## Repository structure

```text
notebooks/growth_quality_investing.ipynb   Research workflow and recorded aggregate results
docs/report.pdf                          Research report
docs/presentation.pdf                    Presentation for viewing
docs/presentation.pptx                   Editable presentation
docs/data_access.md                      Data sources and reproduction instructions
assets/                                  Selected aggregate research figures
requirements.txt                         Python dependencies
```

## Run the analysis

Python 3.12 was used for the submitted notebook. From the repository root:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter lab notebooks/growth_quality_investing.ipynb
```

On Windows, activate the environment with `.venv\Scripts\activate` before installing dependencies.

Run the notebook from the first code cell. The WRDS connection prompts for credentials. Authorized CRSP/Compustat access and an internet connection are required. The notebook downloads the source data, builds signals and the stock-month panel, calculates portfolio returns, and runs the regressions. It creates `Data/` and `results/` automatically; no previously generated result files are required when running the full workflow.

In Colab, first install the packages listed in `requirements.txt`, then run the notebook from the top. If opened without cloning the repository, generated folders use the Colab working directory.

The public notebook retains the project's recorded aggregate outputs. It has not been rerun against WRDS as part of repository packaging. Stock-level record previews and the saved WRDS login transcript have been removed; `SHOW_STOCK_LEVEL_PREVIEWS` is disabled by default. Data paths have been made relative to the project root without changing the financial calculations.

## Data access and reproducibility

CRSP CIZ, Compustat, and CCM data are accessed through WRDS. Monthly factors and industry definitions come from Kenneth French's Data Library. **Downloaded datasets, stock-level panels, data ZIP files, and personal peer evaluations are excluded from this repository.** Obtain vendor data through your institution's authorized access. See [data access instructions](docs/data_access.md).

The dependencies are listed with minimum versions, rather than an exact historical environment lock. WRDS records can be revised and factor releases can change, so a later download may differ from the archived project run. No forward or out-of-sample validation is claimed.

## Interpretation and limitations

- Portfolio calculations retain formation weights and assign zero to missing next-month outcomes; stock-level Fama–MacBeth regressions exclude missing outcomes. Neither approach recovers missing exit returns.
- Portfolio mean tests use six Newey–West lags. Section 15 uses twelve lags with a small-sample correction.
- Trading-cost scenarios exclude stock borrowing fees and additional financing charges.
- Rank-based and tercile regression diagnostics are exploratory, and significance tests are unadjusted for multiple comparisons.
- Lagged Compustat data are not guaranteed to be historical data vintages; restatements can affect the analysis.

## Team and project origin

**Gengmeng Ye · Ruida Liu · Boyang Miao**

Developed as the Group H final project for **USC FBE 551, Fall 2026**. The original team attribution is retained in the notebook, report, and presentation.
