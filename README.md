# EuroStress

I built a **Python and DuckDB** pipeline to test volatility forecasts and validate one-day Value at Risk (VaR) and Expected Shortfall (ES) models. It uses European equity, FX, rates, and stress data from 2007–2025 with explicit information cut-offs.

[**Read the two-page case study**](output/pdf/EuroStress_Case_Study.pdf) · [Run the offline data checks](reports/demo/README.md) · [View the presentation](reports/EuroStress_Market_Risk_Portfolio_Deck.pdf)

| Test | Result |
|---|---|
| **312 weekly forecasts** | EWMA had the lowest average forecast loss (QLIKE **0.5530**). The hidden Markov models did not establish an improvement. |
| **1,510 daily risk forecasts** | The four original VaR models recorded **26–39 breaches** at the 99% level versus **15.1 expected**. Each failed the unconditional coverage test at 5%. |
| **Exploratory tail model** | Monthly Student t GARCH recorded **25 breaches versus 37** for its matched fixed Gaussian comparator. Coverage was still rejected (`p = 0.019`). This comparison uses its own estimation window. |
| **Four data quality scenarios** | The offline demo catches duplicate observations, missing values, stale data, and inconsistent units. It records the corrections and then reruns the controls. |

![Observed 99% VaR breaches by risk model and market regime](reports/figures/risk_validation_regimes.png)

For the detailed results, see the [weekly forecast study](reports/final_project_report.md), [daily risk validation](reports/risk_validation_report.md), and [numerical reference checks](reports/numerical_validation/report.md).

## Research questions

> Do latent European cross-asset regimes improve next-week equity-risk forecasts over simple volatility benchmarks?

> How reliable are conventional market-risk models across financial-stress regimes?

The project separates three uses of the same latent-state machinery:

1. **Variance forecasting:** does a regime-weighted forecast reduce next-week realised-variance QLIKE?
2. **Stress monitoring:** does the inferred high-risk probability align with an external systemic-stress measure?
3. **Tail-event screening:** do frozen tail probabilities or shock scores identify unusually negative next-week equity returns?

The first study was specified before the 2020–2025 test was opened. The VaR/ES module is explicitly labelled as a post-hoc extension: it adds practical model-validation work without rewriting the original result.

## Point-in-time design

| Stage | Dates | Purpose |
|---|---|---|
| Training | 30 Mar 2007–31 Dec 2015 | Fit scaling, candidate models and event thresholds |
| Validation | 1 Jan 2016–31 Dec 2019 | Apply admissibility rules and freeze candidate choices |
| Locked test | 1 Jan 2020–26 Dec 2025 | Evaluate once across 312 weekly forecasts |
| Risk-validation extension | 3 Jan 2020–30 Dec 2025 | Backtest 1,510 one-day VaR and ES forecasts |

Every model row uses a Friday information cut-off. Source dates are retained, feature scaling is fit on the training sample only, and next-week targets begin after the information date.

### Weekly feature set

- Euro-area equity return
- Log 20-day equity realised variance
- EUR/USD return
- AAA two-year yield change
- AAA 10y–2y slope change
- Sovereign-fragmentation spread change

ECB New CISS is kept outside the forecasting feature set and used as an external stress-monitoring reference.

## Models and validation design

The benchmark set contains 20-day historical variance and EWMA with fixed `lambda = 0.94`.

The original model family tested two- to four-state diagonal-covariance GMMs and HMMs across 20 deterministic initialisations. The original cross-asset HMM did not pass every frozen admissibility rule, so its confirmatory test comparison was not available.

Two branches proceeded to the locked evaluation:

- **Confirmatory secondary:** a two-state volatility-only HMM that passed the frozen rules.
- **Exploratory:** a train-only PCA HMM and an ensemble over validation-qualified seeds. These were frozen before the test was opened, but they remain labelled exploratory.

The distinction matters because stabilising a model after a failed specification does not retroactively create confirmatory evidence.

## Locked-test results

Lower QLIKE is better.

| Forecast | Mean QLIKE | Effect vs EWMA | Frozen 95% interval | Status |
|---|---:|---:|---:|---|
| EWMA | **0.5530** | — | — | Benchmark winner |
| Cross-asset seed ensemble | 0.6149 | -0.0620 | [-0.1508, 0.0373] | Exploratory |
| Cross-asset PCA HMM | 0.6404 | -0.0874 | [-0.1741, 0.0083] | Exploratory |
| Volatility-only HMM | 0.6442 | -0.0912 | [-0.1768, 0.0015] | Confirmatory secondary |
| Historical variance | 0.6728 | — | — | Benchmark |

Effects are `reference loss − candidate loss`, so a positive value favours the candidate. No HMM established an improvement over EWMA.

### Stress monitoring

![Regime probability and ECB New CISS](reports/figures/regime_stress_monitor.png)

The exploratory PCA model remained structurally coherent in the test period: the lower-risk state occupied 77.3% of weeks, the higher-risk state 22.7%, and their median hard-filtered durations were eight and five weeks. Its high-risk probability correlated 0.746 with New CISS.

This is contemporaneous agreement with a systemic-stress indicator. It is not evidence of prediction, causality or trading profitability.

### Tail-event and sensitivity findings

![Tail-event and feature-sensitivity analysis](reports/figures/failure_analysis.png)

Seven locked-test weeks fell below the training fifth-percentile next-week return threshold of -5.21%. Average precision was low for every model. The strict PCA shock rule fired four times, with four false positives and seven missed events.

In a frozen no-refit ablation, removing equity realised volatility increased mean PCA-model QLIKE by 0.0246. Removing the other cross-asset inputs did not show incremental next-week variance value.

## Market-risk validation extension

The extension compares four one-day 99% VaR and 97.5% Expected Shortfall implementations:

- 250-day historical simulation;
- 250-day rolling Gaussian VaR/ES;
- Gaussian EWMA volatility with `lambda = 0.94`;
- Gaussian GARCH(1,1), estimated through 2019 and held fixed during evaluation.

Every forecast excludes the current return. VaR is assessed with exception rates, the Kupiec unconditional-coverage test, the Christoffersen independence test and their combined conditional-coverage test. Expected Shortfall is accompanied by a clearly labelled severity diagnostic rather than an overstated formal claim.

| Model | 99% exceptions | Exception rate | Kupiec p-value | Independence p-value |
|---|---:|---:|---:|---:|
| Historical simulation | 26 | 1.72% | 0.011 | <0.001 |
| Rolling Gaussian | 37 | 2.45% | <0.001 | <0.001 |
| EWMA Gaussian | 39 | 2.58% | <0.001 | 0.019 |
| GARCH(1,1) Gaussian | 34 | 2.25% | <0.001 | **0.794** |

![Daily VaR forecasts and rolling coverage](reports/figures/risk_validation_coverage.png)

All models underestimated 99% tail frequency over the complete period. GARCH adapted more quickly during the COVID shock—three exceptions versus six for EWMA, eight for historical simulation and eleven for the rolling Gaussian model—but still did not achieve correct unconditional coverage. Regime-conditional results are descriptive: the weekly state can react after a sudden daily shock and is not treated as a causal driver of model failure.

Full results: [`reports/risk_validation_report.md`](reports/risk_validation_report.md).

## What the project demonstrates

- point-in-time financial feature engineering with explicit information dates;
- chronological train, validation and locked-test separation;
- deterministic multi-seed GMM/HMM estimation and stability diagnostics;
- PCA and seed aggregation as clearly labelled exploratory stabilisation;
- benchmark discipline, QLIKE evaluation and block-bootstrap uncertainty;
- one-day historical, Gaussian, EWMA and GARCH VaR/ES implementation;
- Kupiec, Christoffersen and regime-conditional market-risk diagnostics;
- reproducible data lineage, hashes, automated tests and failure reporting.

The appropriate claim is: **simple EWMA remained difficult to beat for weekly variance forecasting, while standard Gaussian tail-risk models materially under-covered realised daily losses—especially during abrupt stress—and required separate coverage and independence diagnostics.**

## Reproduce the pipeline

Python 3.11 or newer is required.

### Offline demonstration and numerical validation

After dependency installation, these commands use synthetic data and require no market-data access:

```bash
make setup
make test
make demo numerical-validation
```

The demo blocks four deliberately corrupted inputs, records the source-verified correction,
and recomputes only after controls pass. JSON reports distinguish data-quality failures
from market-risk breaches. CI runs these offline checks on a clean checkout.

### Existing local market data

```bash
make data-gate
make tail-extension
make case-study
```

The input gate checks hashes, dates, finite values, duplicates, freshness, declared units
and weekly coverage. Material failures stop processing. Feature, benchmark and CLI risk
builds invoke the gate. Original manifests predate unit declarations: six warnings remain
explicitly visible rather than being silently called verified. Dates follow historical
forecast cut-offs; historical revision vintages have not been fully reconstructed.

`make case-study` requires the demo, numerical validation, data-gate and tail-extension
reports. All 2020-2025 extension findings are labelled exploratory because those outcomes
were already inspected. Row-level market observations and forecasts remain local.

### Original research workflow

The steps below build research inputs and models. They do not independently regenerate
the original locked evaluation. That evaluation requires the matching local artifacts,
the original lock and the procedure in `docs/final_evaluation_specification.md`.

```bash
make setup
make audit
make test
make data
make coverage data-gate
make init-db
make features
make benchmarks
make models
make exploratory
```

`make risk-validation` additionally requires the existing local weekly regime evaluation
artifact. Neither that command nor `make tail-extension` opens or modifies the original lock.
New downloads can change source hashes and must not be presented as the identical sealed run.

## Repository map

```text
config/                 Source, model and risk-validation configuration
docs/                   Methods, data definitions and interview material
protocol/               Final original protocol, amendments and evaluation lock
reports/                Main results, aggregate validation tables and figures
reports/model_selection/  Original model-selection diagnostics
reports/exploratory/      Exploratory PCA and ensemble diagnostics
src/eurostress/         Reusable package code
tests/                  Deterministic unit and leakage tests
data/                   Local-only raw, processed, model and evaluation artifacts
```

## Data and licensing

Raw third-party observations are not redistributed. The repository contains source identifiers, transformations, timing rules, tests and hashes. Users should review the relevant Yahoo Finance and ECB terms before downloading data locally.

## Portfolio materials

- [`reports/final_project_report.md`](reports/final_project_report.md): full locked-test report
- [`reports/risk_validation_report.md`](reports/risk_validation_report.md): VaR, ES, GARCH and regime-conditional validation report
- [`docs/portfolio_interview_guide.md`](docs/portfolio_interview_guide.md): CV bullets and interview talking points
- [`docs/risk_validation_defense.md`](docs/risk_validation_defense.md): formulas, test logic and technical interview questions
- [`docs/application_positioning.md`](docs/application_positioning.md): Operations and Quantitative Strats CV wording, interview explanations and claim boundaries
- [`reports/EuroStress_Market_Risk_Portfolio_Deck.pdf`](reports/EuroStress_Market_Risk_Portfolio_Deck.pdf): recruiter-friendly 14-slide presentation
- [`reports/EuroStress_Market_Risk_Portfolio_Deck.pptx`](reports/EuroStress_Market_Risk_Portfolio_Deck.pptx): editable PowerPoint with speaker notes

## Selected methodological references

- Bollerslev (1986), [*Generalized Autoregressive Conditional Heteroskedasticity*](https://doi.org/10.1016/0304-4076(86)90063-1).
- Kupiec (1995), [*Techniques for Verifying the Accuracy of Risk Measurement Models*](https://www.fedinprint.org/item/fedgfe/34596/original).
- Christoffersen (1998), [*Evaluating Interval Forecasts*](https://doi.org/10.2307/2527341).
- McNeil and Frey (2000), [*Estimation of Tail-Related Risk Measures for Heteroscedastic Financial Time Series*](https://doi.org/10.1016/S0927-5398(00)00012-8).
- Basel Committee, [*Basel Framework*, MAR33](https://www.bis.org/baselframework/BaselFramework.pdf).

The project supports no trading-profitability, causal-policy or reliable crash-prediction claim.
