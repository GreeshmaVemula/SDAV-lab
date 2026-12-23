# Lab Program 8: Time Series Analysis (Decomposition, Smoothing & ARIMA)

## Aim
Decompose a time series into its components, smooth it with moving averages and Holt-Winters, test it for stationarity (ADF), read ACF/PACF plots, and forecast with a seasonal ARIMA model.

## Data
72 monthly observations (2018–2023): **yₜ = 100 + 0.8t + 20·sin(2πt/12) + ε**, with ε ~ N(0, 5). This gives a linear trend, a 12-month seasonal pattern and random noise.

## Files
* [`Lab_Program_8.ipynb`](Lab_Program_8.ipynb): program plus answers to all viva questions.

## Results
| Step | Result |
|---|---|
| Additive decomposition | Trend 106.23 → 152.61, seasonal minimum −20.69, residual SD 3.75 |
| Moving average RMSE | MA(3) = 7.81, MA(6) = 14.52, MA(12) = 14.60 |
| Holt-Winters (additive trend + season) | RMSE = **4.10** |
| ADF test, original series | ADF = 1.527, p = 0.998, **not stationary** |
| ADF test, 1st difference | ADF = −8.654, p < 0.001, **stationary**, so d = 1 |
| SARIMA(1,1,1)(1,1,1)₁₂ | AIC = 307.39, BIC = 316.64 |
| 12-month forecast | **RMSE = 4.46, MAPE = 2.48 %** |

| Decomposition | ACF / PACF | Forecast |
|---|---|---|
| ![](images/plot_1.png) | ![](images/plot_2.png) | ![](images/plot_3.png) |

## Viva questions: short answers
1. **Four components:** Trend (long-term growth, for example GDP), Seasonal (fixed-period repetition, for example summer ice-cream sales), Cyclical (multi-year business cycles), Irregular (random shocks, for example a strike or pandemic).
2. **Additive vs multiplicative:** Additive Y = T + S + I has a constant seasonal swing. Multiplicative Y = T × S × I has a seasonal swing proportional to the level, as in growing airline traffic. Taking logs turns multiplicative into additive.
3. **ADF test:** tests H₀ that the series has a unit root (non-stationary). p < 0.05 means reject H₀, so the series is **stationary**.
4. **ACF/PACF:** for an AR(p) model the PACF cuts off after lag p; for an MA(q) model the ACF cuts off after lag q; for ARMA both tail off. Seasonal spikes at lags 12, 24 and so on suggest seasonal terms.
5. **AR / MA / ARMA / ARIMA:** AR uses past values, MA uses past errors, ARMA uses both on a stationary series, and ARIMA adds differencing (d) for trending series. SARIMA adds seasonal terms.

Full answers with examples are in the notebook.

## Conclusions
* Moving averages lag behind and smooth away the seasonality, so they track this series poorly. Holt-Winters models trend and season explicitly and fits much better.
* First differencing removes the trend and makes the series stationary.
* The seasonal ARIMA forecasts the last 12 months with an average error of only about 2.5 %.
