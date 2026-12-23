# Lab Program 2: Discrete Probability Distributions (Binomial, Poisson & Geometric)

## Aim
Model discrete random variables with the Binomial, Poisson and Geometric distributions. Compute their PMF, CDF, mean, variance, moments and skewness, check them by simulation, and visualise how the parameters change their shape.

## Theory
| Distribution | Models | PMF | Mean | Variance |
|---|---|---|---|---|
| Binomial(n, p) | Number of successes in n independent trials | C(n,x) pˣ (1−p)ⁿ⁻ˣ | np | np(1−p) |
| Poisson(λ) | Number of events in a fixed interval | e^(−λ) λˣ / x! | λ | λ |
| Geometric(p) | Number of trials until the first success | (1−p)ˣ⁻¹ p | 1/p | (1−p)/p² |

## Files
* [`Lab_Program_2.ipynb`](Lab_Program_2.ipynb): program with outputs and a Results & Inference section.

## Results
**Binomial (n = 20, p = 0.35)**
| Quantity | Value |
|---|---|
| Mean = np | 7.0 |
| Variance = np(1−p) | 4.55 |
| E[X²] | 53.55 |
| Skewness | 0.1406 (slight right skew) |
| P(X = 7) | 0.1844 |
| P(X ≤ 10) | 0.9468 |

**Poisson: theoretical vs simulated mean (5,000 draws)**: λ = 1, 3, 5, 10 → simulated means of about 0.98, 3.00, 5.01, 9.99.

**Geometric (p = 0.3)**: mean = 1/p = 3.333, P(X = 1) = 0.30, P(X > 5) = 0.7⁵ = 0.1681.

## Plots
| Binomial PMF | Poisson PMF for different λ | Geometric PMF |
|---|---|---|
| ![](images/plot_1.png) | ![](images/plot_2.png) | ![](images/plot_3.png) |

## Conclusions
* The binomial PMF peaks at its mean (7). With p < 0.5 it has a slightly longer right tail.
* Simulated Poisson means match λ, which confirms E[X] = λ. As λ grows the distribution shifts right, spreads out and looks more and more normal.
* The geometric PMF always decreases: the first trial is the single most likely place for the first success, but there is still a 16.8 % chance of needing more than 5 trials.
* **Applications:** defective items in a batch (Binomial), server requests or calls per minute (Poisson), attempts until the first success (Geometric).
