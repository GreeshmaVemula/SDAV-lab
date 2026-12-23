# Lab Program 3: Interactive Web Application (Vibe Coding)
## Continuous Probability Distributions: Industry Applications

## Aim
Use AI-assisted ("vibe") coding with the prompts in [`PROMPTS.md`](PROMPTS.md) to build an interactive educational web application that explains continuous probability distributions through industry problems.

## How to run
No installation is needed. Download [`index.html`](index.html) and **open it in any web browser** (Chrome, Edge, Firefox).
It is a single file of plain HTML, CSS and JavaScript with no external libraries or internet connection required.

## Modules
Each module includes an **industry problem statement, input parameters, mathematical formulas, an interactive calculation section, a dynamic visualisation and an interpretation of the results**. Everything updates instantly when an input changes, and invalid inputs are rejected with a message.

### 1. Normal Distribution: Manufacturing Quality Control
Shaft diameter X ~ N(μ = 10 mm, σ = 0.05 mm), specification limits 9.90–10.10 mm.

| Output | Default result |
|---|---|
| Z-scores of the limits | −2, +2 |
| Density f(10.02 mm) | 7.3654 per mm |
| P(9.90 ≤ X ≤ 10.10), acceptable | 0.9545 (95.45 %) |
| P(X < 9.90), undersize | 0.02275 (2.275 %) |
| P(X > 10.10), oversize | 0.02275 (2.275 %) |
| **Expected defective** | **4.55 %** (≈ 45,500 per million) |

The bell curve shades the acceptable region in green and the two defective tails in red. Validation: σ > 0 and LSL < USL.

![Normal module](images/normal.png)

### 2. Exponential Distribution: Cloud Request Inter-arrival Time
Requests arrive as a **constant-rate Poisson process** with λ = 12 requests/min, so λ = 0.2 requests/s after converting units. The inter-arrival time T ~ Exp(λ). T is **not** the server's response time.

| Output | Default result (t = 5 s, t₁ = 5 s, t₂ = 10 s) |
|---|---|
| Mean 1/λ | 5 s (0.0833 min) |
| Variance 1/λ² | 25 s² (0.00694 min²) |
| P(T ≤ 5 s) = 1 − e^(−λt) | 0.6321 |
| P(T > 5 s) = e^(−λt) | 0.3679 |
| P(T > 10 s \| T > 5 s) | 0.3679, the same as P(T > 5 s): **memoryless** |

![Exponential module](images/expo.png)

### 3. Central Limit Theorem: Warehouse Processing Time
A single order's processing time is right-skewed (Exponential, mean μ = 4 min, so σ = 4 min). The app simulates thousands of batches of n orders and compares the histogram of batch averages with the CLT normal curve N(μ, σ²/n).

| Output (n = 30) | Result |
|---|---|
| Standard error σ/√n | 0.730 min |
| P(batch average > 5 min), CLT | ≈ 8.6 % (the simulation agrees) |
| P(single order > 5 min) | 28.7 % |
| 95 % range for a batch average | 2.57 – 5.43 min |

Moving the **batch size slider** shows the histogram turning from skewed (n = 1–5) to bell-shaped (n ≥ 30).

![CLT module](images/clt.png)

## Conclusions
* **Normal:** defect rates come from tail areas. Centring the process and reducing σ are the two ways to cut scrap.
* **Exponential:** under a Poisson arrival assumption, gaps between requests are exponential and **memoryless**: the time already waited does not change the chance of the remaining wait.
* **CLT:** averages of many skewed observations are approximately normal with spread σ/√n. This is what lets supervisors set targets for batch averages.
