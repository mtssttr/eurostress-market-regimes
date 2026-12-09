# EuroStress

A Python and DuckDB study of European market regimes, volatility forecasts, and one-day Value at Risk (VaR) and Expected Shortfall (ES). The data cover equities, EUR/USD, interest rates, sovereign spreads, and financial stress from 2007 to 2025.

The main question is whether hidden market regimes improve next-week volatility forecasts over simple benchmarks. A later extension examines how well conventional daily risk models capture realised losses.

## Results

| Analysis | Finding |
|---|---|
| Weekly volatility, 312 test weeks | EWMA had the lowest mean QLIKE loss (0.5530). No HMM established an improvement over it. |
| Daily 99% VaR, 1,510 forecasts | The four original models recorded 26–39 exceptions against 15.1 expected. All failed unconditional coverage at the 5% level. |
| Exploratory GARCH comparison | Monthly Student t GARCH recorded 25 exceptions versus 37 for its matched fixed Gaussian comparator. Coverage was still rejected (p = 0.019). |

The exploratory comparison uses its own estimation window; its 37-exception comparator is different from the original Gaussian GARCH model, which recorded 34 exceptions. ES results are severity diagnostics, not a formal joint VaR/ES backtest.

![99% VaR exceptions by model and market regime](reports/figures/risk_validation_regimes.png)

- [Weekly forecast study](reports/final_project_report.md)
- [Daily risk backtests](reports/risk_validation_report.md)
- [Exploratory tail-model comparison](reports/tail_extension/report.md)
- [Risk-model equations and test definitions](docs/risk_validation_methods.md)
- [Numerical reference checks](reports/numerical_validation/report.md)

## Study design

| Sample | Dates | Use |
|---|---|---|
| Training | 30 Mar 2007–31 Dec 2015 | Fit transformations and candidate models |
| Validation | 1 Jan 2016–31 Dec 2019 | Apply stability rules and select candidates |
| Locked test | 1 Jan 2020–26 Dec 2025 | Evaluate 312 weekly forecasts |
| Daily risk extension | 3 Jan 2020–30 Dec 2025 | Backtest 1,510 VaR and ES forecasts |

Weekly forecasts use a Friday information cut-off. Scaling is fitted on training data only, and targets start after the information date. Daily forecasts exclude the current day's return.

The original cross-asset HMM failed the pre-specified admissibility rules. A volatility-only HMM proceeded as a secondary confirmatory comparison; PCA and seed-ensemble variants remain exploratory. The daily risk and later tail-model extensions are post-hoc analyses, not fresh confirmatory tests.

The exploratory PCA state probability correlated 0.746 with ECB New CISS, which was kept outside the forecasting inputs. This is contemporaneous stress alignment, not evidence of crisis prediction or trading profitability.

## Run the offline checks

Requires Python 3.11 or newer. From the repository root:

```bash
make setup
make test
make demo numerical-validation
```

After dependencies are installed, these checks need no market-data downloads. The synthetic demo tests duplicate observations, missing values, stale data, and inconsistent units. It records corrections and reruns the controls. GitHub Actions runs the offline checks on a clean checkout.

See the [demo instructions](reports/demo/README.md) for the individual scenarios.

## Work with market data

Raw third-party observations are not included. Review the relevant Yahoo Finance and ECB terms before downloading data locally.

```bash
make data
make coverage data-gate
make init-db
make features
make benchmarks
make models
make exploratory
```

These commands build inputs and models; they do not independently reproduce the original locked evaluation. That requires matching local artifacts, the original lock, and the [evaluation procedure](docs/final_evaluation_specification.md).

For an existing local dataset and the required evaluation artifacts:

```bash
make risk-validation
make tail-extension
make case-study
```

`make risk-validation` requires the existing weekly regime evaluation artifact. `make case-study` also requires the demo, numerical-validation, data-gate, and tail-extension reports. Neither risk extension modifies the original evaluation lock.

The input checks cover source hashes, dates, finite values, duplicates, freshness, declared units, and weekly coverage. Six unit-metadata warnings remain in the original manifests. Historical revision vintages have not been fully reconstructed, and new downloads can change source hashes.

## Repository structure

| Directory | Contents |
|---|---|
| `src/eurostress/` | Data processing, models, and validation code |
| `config/` | Source and model configuration |
| `tests/` | Unit and information-leakage tests |
| `docs/` | Methods, data definitions, and evaluation procedures |
| `protocol/` | Original protocol, amendments, and evaluation lock |
| `reports/` | Results, figures, and numerical checks |
| `data/` | Local data and model artifacts, excluded from Git |

## References

- Bollerslev (1986), [Generalized Autoregressive Conditional Heteroskedasticity](https://doi.org/10.1016/0304-4076(86)90063-1).
- Kupiec (1995), [Techniques for Verifying the Accuracy of Risk Measurement Models](https://www.fedinprint.org/item/fedgfe/34596/original).
- Christoffersen (1998), [Evaluating Interval Forecasts](https://doi.org/10.2307/2527341).
- McNeil and Frey (2000), [Estimation of Tail-Related Risk Measures for Heteroscedastic Financial Time Series](https://doi.org/10.1016/S0927-5398(00)00012-8).
