# Financial Analysis Methodology and Caveats

This guide explains the interpretation boundaries for the NSE stock-analysis project covering six stocks from January 2015 to July 2018. It supplements the README and the claim–evidence–caveat structure used in the insights report.

## 1. Price series and corporate actions

The project reports both raw and bonus-adjusted percentage changes for TCS and Infosys. A bonus issue changes the number of shares held and mechanically changes the quoted per-share price; an unadjusted price series can therefore show a large one-day fall that is not an equivalent loss in shareholder value.

- Distinguish raw quoted-price changes from corporate-action-adjusted changes.
- Do not interpret the two identified approximately 50% one-day price drops as ordinary market declines without considering the documented bonus issues.
- State whether a result uses raw or adjusted prices, and describe the adjustment method.
- The project does not claim to provide a complete total-return series including dividends and every possible corporate action.

## 2. Trading signals are descriptive rules

The SQL tasks generate Buy/Sell signals from price-based rules. These labels are outputs of the project's chosen rule definitions, not independently validated investment recommendations.

- A signal count is not a measure of strategy profitability.
- The number of Buy and Sell labels does not establish predictive accuracy.
- A rule that classifies historical observations may not generalise to future market regimes.
- The project does not establish risk-adjusted returns, transaction costs, slippage, liquidity constraints, or executable portfolio performance.

Do not describe the 56 Buy and 57 Sell labels as evidence that the strategy would have made money.

## 3. Time range and sample scope

The analysis covers six selected NSE stocks over January 2015–July 2018, with 889 rows per table according to the README. This is a limited historical sample, not a current market view or a representative model of all listed securities.

Avoid extrapolating the results to other stocks, exchanges, sectors, or later periods without a separate validation exercise. Historical patterns can change as market conditions and company fundamentals change.

## 4. Reproducibility and SQL dialects

The repository's Python runner executes the SQLite analysis and compares outputs against documented checkpoints. The README also reports a MySQL 8 run and output file.

- Keep the SQL dialect explicit: SQLite and MySQL differ in date functions, quoting, user-defined functions, and loading syntax.
- For a new environment, update local CSV paths and required MySQL settings as documented in the README.
- Re-run the checkpoints after changing source data, SQL logic, or database configuration.
- Treat a successful run as evidence of reproducibility for that environment and dataset, not proof that the analytical assumptions are universally valid.

## 5. Reporting checklist

Before presenting a finding:

1. State the stock, period, price basis (raw or adjusted), and SQL dialect.
2. Check for relevant corporate actions before interpreting large price moves.
3. Explain the exact rule behind every Buy/Sell label.
4. Separate descriptive signal counts from backtested investment performance.
5. Disclose the six-stock and historical-period scope.
6. Include transaction costs, risk, and out-of-sample validation before making performance claims.
7. Preserve the claim–evidence–caveat format used in the insights report.

---

*Documentation-only supplement based on the repository README. It does not change stock-price data, SQL scripts, Python execution, generated results, charts, or the PDF report.*