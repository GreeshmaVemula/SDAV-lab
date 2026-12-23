# Lab Program 7: Student's t-Test & Chi-Square Test

## Aim
Apply Student's t-distribution to small-sample tests (one-sample, two-sample and paired), and the chi-square test for goodness of fit and for independence.

## Theory
| Test | Statistic | df |
|---|---|---|
| One-sample t | t = (x̄ − μ₀) / (s/√n) | n − 1 |
| Two-sample t (pooled) | t = (x̄₁ − x̄₂) / (s_p √(1/n₁ + 1/n₂)) | n₁ + n₂ − 2 |
| Paired t | t = d̄ / (s_d/√n) | n − 1 |
| χ² goodness of fit | χ² = Σ (O − E)² / E | k − 1 |
| χ² independence | χ² = Σ (O − E)² / E, with E = row total × column total / N | (r−1)(c−1) |

## Files
* [`Lab_Program_7.ipynb`](Lab_Program_7.ipynb): program with outputs and a Results & Inference section.

## Results (α = 0.05)
| Test | Statistic | p-value | Decision | Meaning |
|---|---|---|---|---|
| One-sample t (μ₀ = 70) | t = 2.1009, df = 11 | 0.0595 | Fail to reject H₀ | Mean score of 72.67 is not significantly different from 70 |
| Two-sample t | t = 2.8649, df = 18 | 0.0103 | **Reject H₀** | Group A (83.4) scores significantly higher than group B (76.9) |
| Paired t (one-tailed) | t = −22.578, df = 9 | < 0.0001 | **Reject H₀** | Treatment lowered blood pressure by 7.1 mmHg on average |
| χ² GoF (dice) | χ² = 5.16 < 11.07 (critical value) | 0.3967 | Fail to reject H₀ | The die is fair |
| χ² independence (vaccine × infection) | χ² = 20.28, df = 1 | < 0.0001 | **Reject H₀** | Vaccination and infection are associated, Cramér's V = 0.225 |

![](images/plot_1.png)

## Conclusions
* The t-distribution has heavier tails than the normal for small df and approaches Z as df grows, so it is the right choice when σ is unknown and n is small.
* A paired design removes differences between subjects, which gives a very powerful test (t = −22.6).
* χ² tests work on **counts**: goodness of fit compares observed counts with a theoretical distribution, and the independence test checks for an association between two categorical variables.
