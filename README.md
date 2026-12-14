# Time Series Diagnostics and Decomposition

## Objective
I examined seasonal patterns, stationarity, trend uncertainty, and structural breaks in economic time series.

## Methodology
- Applied STL decomposition to U.S. retail sales data from FRED (RSXFSN) from 2000 to June 2026.
- Corrected the decomposition by applying a logarithmic transformation to account for proportional seasonality.
- Conducted ADF and KPSS tests on real GDP (GDPC1) using appropriate trend specifications.
- Applied MSTL to separate daily and weekly seasonal patterns in simulated hourly electricity demand.
- Used moving block bootstrap to estimate uncertainty around the log GDP trend while preserving serial dependence.
- Applied PELT to detect structural breaks in GDP growth and tested stationarity within each regime.
- Implemented and tested the `decompose.py` module for time series decomposition, stationarity testing, and structural break detection.

## Key Findings
- After applying the logarithmic transformation, the ratio of the 2025 seasonal swing to the 2000 seasonal swing decreased from 2.18 to 0.90.
- The corrected ADF and KPSS tests identified log GDP as non-stationary and GDP growth as stationary.
- MSTL successfully separated daily and weekly seasonal patterns, although some random noise was absorbed into the estimated seasonal components.
- The moving block bootstrap produced a confidence band with an average width of 0.0072 log points.
- PELT identified structural breaks after October 1983 and January 2000.
- All three GDP growth regimes were classified as stationary, despite differences in their means and standard deviations.
- The `regime_tests` function passed all automated checks, and the `decompose.py` module reproduced the lab's results.

I found that appropriate transformations and test specifications are important for reliable time series analysis. Structural break detection also revealed changes in GDP growth that conventional stationarity tests did not identify.
