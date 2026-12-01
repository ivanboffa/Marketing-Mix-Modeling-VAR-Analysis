# Marketing Mix Modelling with VAR: the Ixmør Case

Time-series analysis of how price and advertising affect weekly sales of an organic food brand, using a vector autoregression (VAR) in R. Individual assignment for the course Statistical Learning (MSc Marketing Analytics & Data Science, University of Groningen, 2026).

## Problem

The brand manager believed that advertising, by the brand and by its competitors, was the main driver of sales. The assignment was to test this with weekly data on sales, prices and advertising for the brand and its competitors, and to estimate how long the effects last over a 13-week horizon.

## Method

- Tested stationarity with ADF, Phillips-Perron and KPSS tests.
- Ran Granger causality tests up to 13 lags to see which variables lead others.
- Estimated a VAR model, with the lag length chosen by BIC, to allow for feedback between sales, prices and advertising.
- Used impulse response functions (68% bootstrap intervals) to trace the effect of a shock over time, and a forecast error variance decomposition to see which variables explain sales.

## Results

- The model explains about 46% of the variance in weekly sales.
- Own price is the main lever, with a short-term elasticity of -1.39.
- The effect of advertising is short-lived: it has disappeared within five weeks.
- Past sales are the strongest predictor of current sales, which points to habitual buying.
- Competitor prices and advertising had no significant effect on the brand's sales in this period.

The brand manager's view is therefore not supported: sales are driven mainly by their own history and by price, not by advertising.

## Recommendations

- Treat price as the main short-term lever.
- Reconsider short advertising bursts, since their effect fades within weeks.
- Invest in keeping existing buyers, as repeat purchasing is what sustains sales.

## Repository

```
code/var_analysis.R   stationarity tests, Granger causality, VAR, IRF and FEVD
docs/report.pdf       written report
```

R packages: vars, lmtest, aTSA, RColorBrewer, gplots.
