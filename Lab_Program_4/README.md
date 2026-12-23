# Lab Program 4: Curve Fitting by the Method of Least Squares

## Aim
Fit linear, quadratic, exponential and power curves to data using the **principle of least squares**, and evaluate the goodness of fit with **R²**.

## Theory
Least squares chooses the parameters that minimise **S = Σ (yᵢ − ŷᵢ)²**.

| Curve | Model | How it is fitted |
|---|---|---|
| Linear | y = ax + b | Normal equations: a = (nΣxy − ΣxΣy)/(nΣx² − (Σx)²), b = (Σy − aΣx)/n |
| Quadratic | y = ax² + bx + c | `np.polyfit(x, y, 2)` |
| Exponential | y = a·e^(bx) | Linearise: ln y = ln a + bx |
| Power | y = a·x^b | Linearise: ln y = ln a + b·ln x |

**R² = 1 − SS_res / SS_tot**: the fraction of the variation in y that the model explains (1 = perfect, 0 = no better than the mean).

## Files
* [`Lab_Program_4.ipynb`](Lab_Program_4.ipynb): program plus solutions to all 7 lab exercise experiments.

## Results of the main program
| Fit | Fitted equation | R² |
|---|---|---|
| Linear | y = 2.1847x + 3.2771 | 0.9667 |
| Quadratic | y = 1.5108x² − 2.0773x + 2.7127 | 0.9765 |
| Exponential | y = 1.8999·e^(0.8231x) | 0.9943 |
| Power | y = 2.0010·x^2.0478 | 0.9831 |

![Four fits](images/plot_1.png)

## Exercise experiments: answers
| # | Modification | Result obtained | Observation |
|---|---|---|---|
| 1 | Linear noise 1.5 → 5 | R² 0.9694 → **0.7661**, slope moves from 2.58 to 2.77 | More scatter, lower R² |
| 2 | Linear noise 1.5 → 0 | y = 2.5000x + 1.8000, **R² = 1.0000** | Perfect fit, true line recovered exactly |
| 3 | Polynomial degree 2 → 1 | R² 0.9792 → **0.3962** | **Underfitting**: a straight line can't follow the U-shape |
| 4 | Polynomial degree 2 → 15 | Training R² → **0.9936**, wiggly curve | **Overfitting**: it fits the noise and won't generalise |
| 5 | Exponential coefficient 0.8 → −0.8 | y = 1.9768·e^(−0.7913x), R² = 0.9937 | **Exponential decay** instead of growth |
| 6 | Power exponent 2.3 → 1 | y = 1.4863·x^1.0063 ≈ linear fit (R² 0.998) | The relationship becomes **linear** |
| 7 | Train/test split (70/30), degree 1–15 | Test R² is highest at **degree 2 (0.9815)** and falls to 0.933 at degree 15. Test RMSE 0.63 → 1.20 | Training R² always rises, so **generalisation must be judged on test data** |

| Exp 1 & 2: noise | Exp 3 & 4: degree |
|---|---|
| ![](images/plot_2.png) | ![](images/plot_3.png) |

| Exp 5: decay | Exp 6: power exponent 1 | Exp 7: train vs test |
|---|---|---|
| ![](images/plot_4.png) | ![](images/plot_5.png) | ![](images/plot_6.png) |

## Conclusions
* Non-linear curves (exponential, power) can be fitted with linear least squares after a **log transformation**.
* R² measures fit quality, but a high **training** R² can hide overfitting. Model complexity should match the true shape of the data (here degree 2), chosen using held-out test data.
* More noise in the data always lowers R², even when the underlying model is correct.
