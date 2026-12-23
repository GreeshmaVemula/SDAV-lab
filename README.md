# SDAV Lab: Statistics for Data Analysis & Visualization

Solutions to all the **SDAV lab programs**. Every program has:

* a **Jupyter notebook** with the original lab code **and the answers to the exercise / viva questions**, executed so that every output and plot is visible on GitHub
* a **README.md** with the aim, the theory, how to run it, the key results and the conclusions
* an `images/` folder with the generated plots

## Programs

| # | Program | Topics | Exercise answered |
|---|---|---|---|
| 1 | [Probability, Conditional Probability & Bayes' Theorem](Lab_Program_1/) | Sample spaces, addition rule, empirical probability, Law of Large Numbers, Bayes | 8 exercise questions |
| 2 | [Discrete Probability Distributions](Lab_Program_2/) | Binomial, Poisson, Geometric: PMF, CDF, moments, simulation | Results & inference |
| 3 | [Web App: Continuous Distributions in Industry](Lab_Program_3/) | Normal (quality control), Exponential (cloud requests), CLT (warehouse) | Interactive app built from the 3 prompts |
| 4 | [Curve Fitting by Least Squares](Lab_Program_4/) | Linear, quadratic, exponential and power fits, R² | 7 modification experiments |
| 5 | [Correlation & Regression](Lab_Program_5/) | Pearson, Spearman, lines of regression | EV driving-range regression exercise |
| 6 | [Sampling Distributions, Z-test & CIs](Lab_Program_6/) | Standard error, confidence intervals, Z-test for mean and proportion | Results & inference |
| 7 | [t-Test & Chi-Square Test](Lab_Program_7/) | One-sample, two-sample and paired t-tests; χ² goodness of fit and independence | Results & inference |
| 8 | [Time Series Analysis](Lab_Program_8/) | Decomposition, moving average, Holt-Winters, ADF, ACF/PACF, SARIMA | 5 viva questions |

## Repository structure
```
SDAV-lab/
├── README.md
├── requirements.txt
├── Lab_Program_1/   Lab_Program_1.ipynb, README.md, images/
├── Lab_Program_2/   ...
├── Lab_Program_3/   index.html (web app), PROMPTS.md, README.md, images/
├── Lab_Program_4/   ...
├── Lab_Program_5/   ... + Lab_Pgm_5_Exercise_Question.pdf
├── Lab_Program_6/   ...
├── Lab_Program_7/   ...
└── Lab_Program_8/   ...
```

## How to run
```bash
git clone https://github.com/GreeshmaVemula/SDAV-lab.git
cd SDAV-lab
pip install -r requirements.txt
jupyter notebook          # open any Lab_Program_X/Lab_Program_X.ipynb
```
Each notebook also runs directly in **Google Colab** (*File → Upload notebook*).
Program 3 needs no installation: open `Lab_Program_3/index.html` in any web browser.

## Tools
Python 3 · NumPy · SciPy · pandas · Matplotlib · statsmodels · scikit-learn · HTML/CSS/JavaScript
