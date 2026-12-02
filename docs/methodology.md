# Methodology and interpretation

## Research questions

1. Is the quality return spread positive within high-growth stocks?
2. Is that spread larger among high-growth than low-growth firms?
3. Do the portfolio spreads retain significant alpha beyond standard risk factors and standalone quality?

A positive high-growth quality spread alone does not establish a Growth–Quality interaction. A positive raw interaction spread also does not establish factor-adjusted alpha.

## Data and information timing

The recorded analysis covers 432 holding months from January 1990 through December 2025. Earlier observations provide the history required to construct signals.

- CRSP CIZ supplies monthly security returns and historical security attributes. Its monthly returns are used without adding a separate legacy delisting return.
- Compustat supplies annual financial statements. A record becomes eligible no earlier than six months after fiscal year-end, or a later reported announcement date when available. Records older than 18 months are excluded.
- Historical CCM LC/LU and P/C links are checked at formation. Ambiguous matches are removed, and the largest eligible share class is retained per company and month.
- The universe consists of eligible U.S. common stocks on NYSE, AMEX, and NASDAQ. Financial firms with SIC 6000–6999 and securities below the monthly NYSE 20th-percentile size threshold are excluded.
- Portfolios formed at month-end t earn returns in month t+1. Portfolio RF and factor returns are aligned to the realized return month.

These rules address timing and matching, but they do not make subsequently downloaded Compustat data a guaranteed historical vintage.

## Growth and quality signals

Growth is the three-year revenue compound annual growth rate, with positive endpoint sales, consecutive fiscal years, and a valid calendar span.

Quality is the equal-weighted average of four signed standardized components:

| Component | Definition | Preferred direction |
|---|---|---|
| Operating profitability | OIADP / SALE | Higher |
| Operating cash flow margin | OANCF / SALE | Higher |
| Earnings variability | Three-year sample standard deviation of NI / AT | Lower |
| Leverage | (DLTT + DLC) / AT | Lower |

All five raw characteristics, including Growth, are winsorized at monthly 1st/99th percentiles on the complete-signal sample. Baseline components are standardized within each month. Growth is excluded from the Quality composite.

The industry-adjusted variant standardizes the clipped components within month × FF12 industry cells containing at least ten observations, then rebuilds the composite. Industry adjustment is applied to the underlying characteristics rather than only to the completed Quality score. Portfolio industry weights are not constrained to be neutral.

The stock momentum control compounds formation-month t−11 through t−1 returns, excluding formation month t. It is distinct from the downloaded momentum factor used in time-series regressions.

## Portfolio construction and performance

Growth and Quality are ranked independently into monthly terciles. Their intersections form G1Q1 through G3Q3. Ranking uses formation-date information, with stable security-ID ordering to resolve ties.

| Series | Construction |
|---|---|
| High-Quality Growth | G3Q3 |
| Unconditional Growth | All G3 stocks, reweighted across the pooled group |
| Standalone Quality | All Q3 stocks, reweighted across the pooled group |
| Quality Within Growth | G3Q3 − G3Q1 |
| Standalone Quality L/S | All Q3 stocks − all Q1 stocks |
| Interaction Spread | (G3Q3 − G3Q1) − (G1Q3 − G1Q1) |

Value weights use security market equity at formation; equal weights provide an alternative. The market benchmark is CRSP's value-weighted return in both comparisons.

Performance measures include annualized arithmetic means, volatility, excess-return Sharpe ratios, CAGR, and maximum drawdown. Annualized mean is 12 times the monthly mean. Volatility is monthly sample standard deviation times the square root of 12. Long–short spreads are used directly rather than subtracting RF again. CAGR and drawdown comparisons use the long-only total-return series and include the initial wealth level in the running peak.

## Missing returns and implementation costs

Observed stock returns remain missing in the panel. The main portfolio specification assigns zero to missing next-month outcomes while retaining formation weights; stock-level regressions exclude missing outcomes. Observed-weight renormalization and complete-case portfolio returns provide sensitivity checks. Neither convention recovers missing exit-month outcomes.

Turnover compares target holdings with holdings drifted by realized stock returns and accounts for entries and exits. One-way turnover for long-only portfolios is half total absolute traded weight. One-sided cost rates of 10, 25, and 50 bps are applied to purchases and sales, including initial formation.

The long–short implementation resets one dollar long and one dollar short per dollar of equity each month, with cash assumed to earn RF. Costs cover both legs. These are modeled trading-cost deductions; stock borrowing fees, additional financing charges, and a detailed market-impact model are not included.

Valuation screens select the highest Book-to-Market tercile or lowest EV-to-Sales tercile within G3Q3. Each screen is compared with a reference drawn from the same eligible sample.

## Statistical tests

### Portfolio mean tests

Portfolio spread tests use constant-only regressions with six-lag Newey–West standard errors. The equal-weighted interaction is 0.297% per month with p = 0.020, while the value-weighted interaction is 0.184% with p = 0.370. These are tests of raw mean spreads, not risk-adjusted alpha.

### Fama–MacBeth regressions

Monthly cross-sectional regressions use next-month observed excess returns. Growth and Quality are re-standardized within the monthly regression sample; Size, Book-to-Market, and Momentum are rank-standardized. The main specification includes controls and FF12 industry fixed effects. Monthly coefficients are averaged and evaluated with twelve-lag Newey–West standard errors and a small-sample correction.

All main regression specifications use a common complete-case sample of 605,228 stock-months. The main z-score interaction is insignificant. Rank-based and tercile specifications are exploratory diagnostics, added after examining the main result. Their complete-case sample and tercile boundaries differ from those of the broader portfolio sorts.

### Factor and spanning regressions

CAPM, FF3 + momentum, FF5 + momentum, and FF5 + momentum + standalone quality are estimated with twelve-lag Newey–West standard errors and a small-sample correction. Long-only dependent variables subtract RF; long–short and interaction spreads do not subtract it again. QLS uses the matching portfolio weighting convention.

The value-weighted Quality Within Growth spread has alpha of 0.40% per year (t = 0.30) after FF5 + momentum + QLS. This result concerns the long–short quality spread within growth; it should not be generalized into a claim that every long-only growth portfolio has zero alpha.

Robustness checks cover industry-adjusted signals, market-cap weighted Fama–MacBeth regressions, and subperiods 1990–2007 and 2008–2025. A significant result in one specification is not treated as evidence that it generalizes across all of them.

## Limitations and further validation

### Limitations of the completed study

- The zero-return convention does not resolve potential exit or delisting bias in missing stock outcomes.
- Downloaded Compustat records may contain later restatements. Six-month lags alone do not guarantee historical data vintages.
- Complete-signal and complete-case requirements affect the sample represented by each test.
- Rank-based and tercile diagnostics are exploratory, and reported significance tests are unadjusted for multiple comparisons.
- Cost assumptions do not include borrowing fees, a detailed liquidity/market-impact model, or additional financing charges.
- Dependence on weighting and period limits the evidence for a general Growth–Quality interaction. The study does not claim live or out-of-sample validation.
- Exact historical data releases and package builds are not locked. Repository preparation included structural, path, and publication checks, not an independent fresh WRDS execution.

### Further validation, not claimed as completed

Stronger deployment claims would require historical-vintage fundamentals, improved recovery or explicit stress bounds for missing exit returns, a pre-defined holdout or walk-forward evaluation, and a more complete liquidity and shorting-cost model. Formal paired tests of performance improvements would also be needed before claiming significant gains in Sharpe or alpha over a benchmark.
