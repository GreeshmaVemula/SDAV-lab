# Lab Program 5: Correlation Analysis & Lines of Regression

## Aim
Compute the Pearson correlation coefficient and the Spearman rank correlation, build the lines of regression, and interpret them. Then apply these ideas to the **EV driving-range prediction** exercise.

## Theory
| Concept | Formula |
|---|---|
| Pearson r | r = Σ(x−x̄)(y−ȳ) / √(Σ(x−x̄)² Σ(y−ȳ)²) |
| Spearman ρ | ρ = 1 − 6Σd² / (n(n²−1)), where d is the difference in ranks |
| Regression of Y on X | y − ȳ = b_yx (x − x̄), b_yx = r·σy/σx |
| Regression of X on Y | x − x̄ = b_xy (y − ȳ), b_xy = r·σx/σy |
| Property | r² = b_yx · b_xy, and both lines meet at (x̄, ȳ) |

## Files
* [`Lab_Program_5.ipynb`](Lab_Program_5.ipynb): program plus the full exercise solution.
* [`Lab_Pgm_5_Exercise_Question.pdf`](Lab_Pgm_5_Exercise_Question.pdf): the exercise question.

## Results of the main program (study hours vs exam marks)
* Pearson r = **0.9988** (manual and SciPy agree)
* b_yx = 4.6703, b_xy = 0.2136, and b_yx·b_xy = r² ✔
* Y on X: **y = 4.6703x + 36.4066**. X on Y: x = 0.2136y − 7.7600
* Predicted marks for 7.5 hours = **71.43**
* Spearman ρ between two judges' rankings = **0.8424** (strong agreement)

![](images/plot_1.png)

## Exercise: predicting EV range using linear regression
Data: battery charge (10–100 %) vs driving range (28–302 km), 10 observations.

| Task | Answer |
|---|---|
| 1. Pearson correlation | **r = 0.9996** (p = 1.6 × 10⁻¹³) |
| 2. Spearman rank correlation | **ρ = 1.0000** |
| 3. Interpretation | An extremely strong, positive, linear and perfectly monotonic relationship: more charge always means more range |
| 4. Train the model | `sklearn.linear_model.LinearRegression` fitted on X = charge, Y = range |
| 5. Slope and intercept | **Slope = 3.0224 km per %**, **intercept = −0.9333 km**, so Range = 3.0224 × Charge − 0.9333 |
| 6. Prediction at 75 % | **225.75 km** |
| 7. Visualisation | Scatter of the actual data, the regression line and the 75 % prediction (below) |
| 8. Evaluation | **MSE = 6.5952 km²**, RMSE = 2.57 km, **R² = 0.9991** |

![EV regression](images/plot_2.png)

## Conclusions
* Both regression lines pass through (x̄, ȳ), and the product of the regression coefficients equals r².
* Spearman's ρ uses ranks, so it measures **monotonic** association and is robust to outliers. Pearson measures **linear** association.
* EV model: each extra 1 % of charge adds about **3.02 km** of range. The model explains 99.9 % of the variance with a typical error of only 2.6 km, so it is reliable **inside the observed range of 10–100 %**.
