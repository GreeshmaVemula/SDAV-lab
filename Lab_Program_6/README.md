# Lab Program 6: Sampling Distributions, Z-Test & Confidence Intervals

## Aim
Study sampling distributions, compute the standard error, construct confidence intervals, and apply large-sample Z-tests for means and proportions.

## Theory
| Concept | Formula |
|---|---|
| Standard error of the mean | SE = σ / √n |
| Confidence interval | x̄ ± z_(α/2) · σ/√n (z = 1.645, 1.960, 2.576 for 90/95/99 %) |
| Z-test for a mean | Z = (x̄ − μ₀) / (σ/√n) |
| Z-test for a proportion | Z = (p̂ − p₀) / √(p₀(1−p₀)/n) |
| Decision rule | Reject H₀ if p-value < α (0.05) |

## Files
* [`Lab_Program_6.ipynb`](Lab_Program_6.ipynb): program with outputs and a Results & Inference section.

## Results
**Sampling distribution (population μ = 50, σ = 10)**
| n | Theoretical SE | Simulated SE |
|---|---|---|
| 5 | 4.4721 | 4.4094 |
| 10 | 3.1623 | 3.1898 |
| 30 | 1.8257 | 1.8487 |
| 50 | 1.4142 | 1.4160 |
| 100 | 1.0000 | 1.0141 |

**Confidence intervals** (x̄ = 49.37, n = 100)
| Level | Interval | Width |
|---|---|---|
| 90 % | (47.72, 51.01) | 3.29 |
| 95 % | (47.41, 51.33) | 3.92 |
| 99 % | (46.79, 51.95) | 5.15 |

**Hypothesis tests**
| Test | Statistic | p-value | Decision |
|---|---|---|---|
| One-sample Z (H₀: μ = 50) | Z = 0.4579 | 0.6470 | Fail to reject H₀ |
| Proportion Z (H₀: p = 0.40, p̂ = 0.45, n = 200) | Z = 1.4434 | 0.1489 | Fail to reject H₀ |

![](images/plot_1.png)

## Conclusions
* The simulated SE matches σ/√n. Making the sample 4 times bigger halves the SE.
* Higher confidence levels give wider intervals. All three intervals contain the true mean of 50.
* The one-sample test failed to detect the true shift (data drawn from μ = 52) because the effect is small compared with σ/√n. This illustrates a **Type II error** and the role of sample size in test power.
* Used in ML for A/B testing, confidence intervals on model accuracy, and checking whether a performance gain is significant.
