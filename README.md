# Media Trust by Political Ideology

## Overview

This project examines how the relationship between political ideology
and confidence in the American press has changed over time using
General Social Survey (GSS) data through 2024.

The analysis extends Hmielowski et al. (2025) by using linear probability
models with demographic controls, survey year fixed effects, and
ideology–time interactions.

## Data

- General Social Survey (1972–2024), Release 3a.
- Source: [NORC General Social Survey](https://gss.norc.org/).
- Main variables: CONPRESS, POLVIEWS, AGE, EDUC, and YEAR.

## Methodology

Three linear probability models are estimated using OLS with
heteroskedasticity-robust standard errors:

- M1: Baseline model.
- M2: Demographic controls and survey year fixed effects.
- M3: Ideology–time interactions.

A Wald test evaluates whether the liberal–conservative confidence
gap changes over time.

## Reproduction

1. Download the cumulative GSS Stata dataset.
2. Place the dataset in the `data/` directory according to the notebook path.
3. Install the required R packages.
4. Run all cells in the Jupyter notebook using the R kernel.

## Main Finding

The estimated liberal–conservative confidence gap increases by
approximately 0.85 percentage points per decade, with a p-value
of approximately 0.0018.

## Reference

Hmielowski, J. D., Heffron, E., Ma, Y., & Munroe, M. A. (2025).
You've lost that trusting feeling: Diminishing trust in the news media 
in rural versus urban US communities.
The Social Science Journal, 62(3), 850–864.

## Author

Ricky S. Tran  
University of Pennsylvania  
STAT 5200