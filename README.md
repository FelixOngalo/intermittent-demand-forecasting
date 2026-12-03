# Forecasting Intermittent Demand in R

## Question
Spare-parts and slow-moving SKUs sell in a few weeks and not in others. Which forecasting method (naive, moving average, SES, Croston, SBA, TSB) works best, what happens when a SKU becomes obsolete, and do the usual safety-stock rules hit a 95% service target?

## Key findings
*(Fill in from your own run — see `reports/report.qmd`.)*

## What is in it
- 400 simulated SKUs over 156 weeks with known true demand rates, including SKUs that go obsolete
- Realistic messy sales log: only weeks with sales have rows, plus duplicates, lower-case codes, missing units and returns, with a cleaning log
- Syntetos-Boylan classification (smooth, erratic, intermittent, lumpy) from ADI and CV²
- Naive, moving average, SES, Croston, SBA and TSB written from scratch, as one-step-ahead rolling forecasts
- Accuracy measured against both realised demand and the TRUE demand rate
- Paired bootstrap over SKUs for the method comparisons
- Safety-stock rules (normal approximation vs empirical quantile) judged by achieved service level on held-out weeks

## Tools
R, dplyr, tibble, tidyr, Quarto.

## Reproduce
```r
install.packages(c("dplyr", "tibble", "tidyr", "knitr"))
source("R/00_simulate_data.R"); source("R/01_clean_explore.R")
source("R/02_forecast_accuracy.R"); source("R/03_inventory_service.R")
# then render reports/report.qmd
```

## Project structure
```
R/            functions and numbered scripts 00-03
data/raw/     simulated sales log
data/clean/   cleaned demand matrix and results (.rds)
reports/      report.qmd
```

## Limitations
Simulated data; fixed smoothing parameters; no seasonality or stock-out censoring.
