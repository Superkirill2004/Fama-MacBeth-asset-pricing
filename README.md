# Fama–MacBeth: Market Beta and Downside Risk in US Industry Portfolios

An empirical asset-pricing project comparing market-beta and downside/upside-beta specifications using monthly US industry portfolio returns and Fama–French factors.

## Research question

Is market beta priced in the cross-section of US industry portfolio returns? Do asymmetric exposures to low- and high-market-return regimes change the estimated risk premia?

## Specifications

Specifications with rolling betas use a common second-stage sample, beginning after the initial 60-month estimation window.

| Model | First-stage betas | Regime threshold |
| --- | --- | --- |
| M1 | One constant market beta, estimated over the full sample | Not applicable |
| M2 | Constant downside and upside betas, estimated over the full sample | Full-sample mean of Mkt-RF |
| M3 | One rolling market beta, estimated over the preceding 60 months | Not applicable |
| M4 | Rolling downside and upside betas, estimated over the preceding 60 months | **Mean Mkt-RF within each preceding 60-month window** |

The first stage estimates betas separately for each industry. Each month of the second stage regresses the industry's excess return on its betas. Monthly cross-sectional slope estimates are averaged over time. The notebook reports conventional Fama–MacBeth and Newey–West t-statistics and tests the difference between downside and upside premia.

For two-beta models, a regime indicator is also included in first-stage regressions to allow different intercepts between low- and high-market-return states.

**Important:** the full-sample betas in M1/M2 are used for historical association, not real-time forecasting. In M4, the beta and regime threshold for month *t* use only months *t-60* through *t-1*. Changing M4's threshold can change the previously reported results; rerun the notebook before quoting estimates or statistical significance.

## Input data

Download monthly CSV datasets from [Kenneth French's Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html):

- `49_Industry_Portfolios.csv` — 49 industry portfolios, monthly value-weighted returns.
- `F-F_Research_Data_Factors.csv` — monthly Fama–French factors including `Mkt-RF` and `RF`.

Place the two CSV files in the directory from which you launch Jupyter, alongside the notebook. The notebook matches monthly dates, removes portfolios with missing observations, and subtracts the monthly risk-free rate to compute excess returns. The selection was 40 industries for the original analysis; the actual number depends on the downloaded data and sample.

If your downloaded data has a different filename or CSV layout, adjust `FILE_IND` / `FILE_FF` or preprocess the files to match the notebook's expected CSV format (monthly dates as the first column).

## Reproduce

```bash
python -m pip install -r requirements.txt
jupyter notebook fama_macbeth.ipynb
```

Run the analysis cell after preparing the two CSV files. Tables (`.xlsx`, `.csv`) and figures (`.png`) are written to `presentation_outputs/` next to the data. The file output directory is ignored by Git.

## Interpretation and limitations

- Statistical significance of first-stage betas does not imply that beta commands a cross-sectional risk premium.
- M1/M2 use full-sample betas and thus must not be described as an out-of-sample predictive exercise.
- M2's regime definition and M4's rolling regime definition differ; this is an intentional methodological choice, so comparisons also reflect threshold choice.
- The standard Fama–MacBeth test does not correct for estimated-beta error (Shanken correction). Newey–West is a robustness check for serial correlation in the time series of estimated risk premia, not a substitute for the Shanken correction.
- The rolling-threshold variant has not been rerun against the actual source datasets in this package. No new numeric results are asserted here.

## Files

- `fama_macbeth.ipynb` — full analysis notebook with the rolling threshold update.
- `requirements.txt` — dependencies.
- `.gitignore` — excludes notebook checkpoints and generated presentation files.
