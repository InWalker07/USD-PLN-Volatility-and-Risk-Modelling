# USD/PLN Exchange Rate Volatility Analysis and Risk Modelling

## Project Overview

This project focuses on the statistical and econometric analysis of USD/PLN exchange rate volatility, with particular emphasis on financial time series modelling, volatility forecasting, and foreign exchange risk assessment.

The analysis is based on 405 monthly logarithmic returns covering the period from January 1993 to October 2026, using historical exchange rate data obtained from Stooq.

The primary objective is to investigate the statistical properties of exchange rate returns, identify volatility clustering, and estimate potential extreme annual exchange rate movements using parametric distributions and Monte Carlo simulations.

## Methodology

- **Exploratory Data Analysis (EDA)** — descriptive statistics, empirical quantiles, and comparison of different data frequencies.
- **Maximum Likelihood Estimation (MLE)** — fitting Normal and Student's t-distributions to logarithmic returns.
- **Goodness-of-Fit Testing** — Jarque–Bera, Lilliefors, and Kolmogorov–Smirnov tests.
- **Stationarity Testing** — Augmented Dickey–Fuller (ADF) and KPSS tests.
- **Time Series Diagnostics** — autocorrelation function (ACF) analysis and Ljung–Box tests for returns and squared returns.
- **Volatility Modelling** — estimation of a GARCH(1,1) model with a constant conditional mean.
- **Volatility Forecasting** — analytical 12-month conditional volatility forecast.
- **Monte Carlo Simulation** — generation of 100,000 twelve-month scenarios.
- **Financial Risk Assessment** — estimation of extreme annual exchange rate shocks at the 0.5th and 99.5th percentiles.

## Key Findings

- Monthly logarithmic returns exhibit stationarity, positive skewness, and heavy tails.
- Student's t-distribution provides a better fit to the empirical distribution than the Normal distribution.
- Returns exhibit no statistically significant overall linear autocorrelation, while squared returns display significant autocorrelation, indicating volatility clustering.
- The estimated GARCH(1,1) model reveals high volatility persistence, with α + β approximately equal to 0.9745.
- Forecasted monthly conditional volatility gradually increases from 2.64% to 2.86% over the 12-month forecast horizon.

## Annual Exchange Rate Shock Estimates

| Model | Lower Shock (0.5%) | Upper Shock (99.5%) |
|---|---:|---:|
| Normal Distribution | −24.44% | +39.71% |
| Student's t-Distribution | −28.85% | +45.17% |
| GARCH(1,1) Monte Carlo | −19.33% | +36.09% |

## Conclusion

The results highlight the importance of accounting for heavy-tailed distributions and time-varying volatility when modelling foreign exchange risk. The comparison of traditional parametric approaches with GARCH-based Monte Carlo simulations demonstrates how different modelling assumptions influence extreme risk estimates.

The project illustrates practical applications of financial econometrics, quantitative risk management, stochastic simulation, and financial time series analysis.

## Authors

- Maciej Blicharz
- Dymitr Tustanowski

## Data Source

[Stooq](https://stooq.com/)

