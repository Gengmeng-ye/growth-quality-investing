# Growth and Quality in U.S. Equity Investing

An end-to-end quantitative equity research project testing whether financial quality improves growth-stock selection and adds value beyond standalone quality and standard risk factors.

**Research scope:** 432 monthly return observations from 1990–2025 and 632,313 eligible stock-month observations in the recorded project run.

**Tools:** Python, SQL, pandas, NumPy, statsmodels, WRDS, and Jupyter.

[View notebook](notebooks/growth_quality_investing.ipynb) · [Read report](docs/report.pdf) · [View presentation](docs/presentation.pdf) · [Open in Colab](https://colab.research.google.com/github/Gengmeng-ye/growth-quality-investing/blob/main/notebooks/growth_quality_investing.ipynb)

The notebook includes saved aggregate results and figures, so the research can be reviewed without a WRDS account. Regenerating the analysis requires authorized data access.

## Main findings

- **Portfolio selection:** the quality screen raises the value-weighted growth portfolio's annualized arithmetic mean from **13.29% to 14.06%**, but Sharpe changes only from **0.54 to 0.55** and maximum drawdown worsens.
- **Implementation costs:** at a one-sided trading cost of 50 bps, the quality-within-growth long–short spread falls to **0.51% per year under value weighting** and **−0.38% under equal weighting**.
- **Incremental value:** after controlling for FF5, momentum, and standalone quality, the value-weighted quality-within-growth long–short alpha is **0.40% per year, t = 0.30**. The tests do not establish significant incremental alpha for that spread.

The Growth–Quality interaction is also sensitive to weighting, functional form, and sample period. The results distinguish a useful stock-selection signal from evidence for a separate alpha source.

### Portfolio comparison

Gross performance, January 1990–December 2025:

| Value-weighted portfolio | Annualized arithmetic mean | Sharpe ratio | Maximum drawdown |
|---|---:|---:|---:|
| High-quality growth, G3Q3 | 14.06% | 0.55 | −69.73% |
| All high-growth stocks, G3 | 13.29% | 0.54 | −67.49% |
| Standalone quality, Q3 | 12.24% | 0.63 | −54.40% |
| CRSP market | 11.00% | 0.55 | −51.48% |

Annualized arithmetic mean is 12 times the average monthly return, not CAGR. Sharpe ratios use monthly excess returns. Results are measured before trading costs unless otherwise stated.

![Quality premiums across growth groups](assets/quality_premia.png)

## Research workflow

| Stage | Implemented analysis |
|---|---|
| Data preparation | SQL extraction of CRSP CIZ, Compustat, and CCM data; historical identifier linking; accounting-availability lags; sample and missing-data checks |
| Signal construction | Three-year revenue CAGR; a financial-quality composite from profitability, cash flow, ROA stability, and leverage; monthly winsorization and standardization |
| Portfolio backtesting | Independent monthly 3 × 3 sorts; value- and equal-weighted portfolios; growth, quality, and market benchmarks; forward-return alignment |
| Implementation analysis | Turnover from return-drifted holdings; 10/25/50 bps trading costs; long-only and long–short comparisons; valuation screens within quality-growth stocks |
| Statistical validation | Fama–MacBeth regressions; characteristic controls and industry fixed effects; CAPM, FF3/FF5 plus momentum; spanning tests against standalone quality |
| Robustness | Industry-adjusted signals, missing-return conventions, market-cap weighted regressions, and subperiod analysis |

See [methodology and interpretation](docs/methodology.md) for definitions, timing conventions, diagnostics, and the boundaries of the findings.

<details>
<summary>Cumulative returns and drawdowns</summary>

![Cumulative returns and drawdowns](assets/cumulative_returns_and_drawdowns.png)

</details>

## Run the analysis

Python 3.12 was used for the submitted notebook. From the repository root:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter lab notebooks/growth_quality_investing.ipynb
```

Run all cells in order. Authorized WRDS access to CRSP, Compustat, and CCM, plus an internet connection, is required. The workflow creates its own `Data/` inputs and `results/` outputs; pre-existing portfolio return files are not required for a full run.

See [data access and reproduction](docs/data_access.md) for Windows/Colab setup, data sources, and reproducibility details. Licensed datasets and stock-level panels are not distributed.

## Research scope and limitations

This is a historical research study. It does not establish a live or out-of-sample trading edge. Interpretation depends on missing-return assumptions, accounting-data revisions, transaction-cost assumptions, and exploratory specifications. Exact historical package builds and data releases are not locked. The [methodology notes](docs/methodology.md#limitations-and-further-validation) separate completed analysis from further validation.

## Repository guide

| Material | Location |
|---|---|
| Research notebook and saved aggregate results | [Notebook](notebooks/growth_quality_investing.ipynb) |
| Full report | [Report PDF](docs/report.pdf) |
| Presentation | [PDF](docs/presentation.pdf), [PowerPoint](docs/presentation.pptx) |
| Research design and limitations | [Methodology](docs/methodology.md) |
| Data sources and execution instructions | [Data access](docs/data_access.md) |
| Python dependencies | [requirements.txt](requirements.txt) |

## Team and project origin

**Gengmeng Ye · Ruida Liu · Boyang Miao**

Developed as the Group H final project for **USC FBE 551, Fall 2026**. Team attribution is retained in the notebook, report, and presentation.
