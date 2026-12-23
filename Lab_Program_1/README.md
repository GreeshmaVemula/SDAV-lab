# Lab Program 1: Probability Computation, Conditional Probability & Bayes' Theorem (CO1)

## Aim
Simulate and visualise probability experiments, verify the addition and multiplication rules, compute conditional probabilities, and apply Bayes' Theorem to real-world classification problems.

## Theory
| Concept | Formula |
|---|---|
| Classical probability | P(E) = favourable outcomes / total outcomes |
| Addition rule | P(A ∪ B) = P(A) + P(B) − P(A ∩ B) |
| Conditional probability | P(A \| B) = P(A ∩ B) / P(B) |
| Total probability | P(+) = P(+\|D)P(D) + P(+\|D′)P(D′) |
| Bayes' theorem | P(D \| +) = P(+\|D)P(D) / P(+) |
| Law of Large Numbers | The empirical proportion → the true probability as n → ∞ |

## Files
* [`Lab_Program_1.ipynb`](Lab_Program_1.ipynb): lab program plus the solutions to all 8 exercise questions, each placed right after its question.

## Exercise answers
| Q | Question | Answer |
|---|---|---|
| 1 | Three coin tosses (8 outcomes) | P(3H) = 1/8 = **0.125**, P(2H) = 3/8 = **0.375**, P(≥1H) = 7/8 = **0.875** |
| 2 | Single die | P(even) = **0.5**, P(odd) = **0.5**, P(>4) = 2/6 = **0.3333**, P(≤3) = **0.5** |
| 3 | Two dice (36 outcomes) | P(sum=7) = 6/36 = **0.1667**, P(sum>8) = 10/36 = **0.2778**, P(doubles) = 6/36 = **0.1667**, P(at least one 6) = 11/36 = **0.3056** |
| 4 | Addition rule (A = even, B = >3) | P(A) = 0.5, P(B) = 0.5, P(A∩B) = 0.3333, P(A∪B) = **0.6667** = 0.5 + 0.5 − 0.3333 ✔ |
| 5 | Law of Large Numbers, 10,000 tosses | Cumulative P(H) swings widely at first and settles at about 0.5 (plot below) |
| 6 | P(A\|B), A = even, B = >3 | P(A∩B)/P(B) = 0.3333/0.5 = **0.6667**. Manual check: in B = {4,5,6} the even numbers are {4,6}, so 2/3 ✔ |
| 7 | Bayes, disease 2 %, sensitivity 95 %, FPR 4 % | P(D\|+) = 0.019 / 0.0582 = **32.65 %** |
| 8 | Spam filter, P(S) = 20 %, P(offer\|S) = 80 %, P(offer\|not S) = 10 % | P(S\|offer) = 0.16 / 0.24 = **66.67 %** |

## Results of the main program
* P(2 heads in 2 tosses) = 0.25
* Dice addition rule: P(A∪B) = 0.6667
* Empirical P(H): n=10 → 0.60, n=100 → 0.45, n=1000 → 0.505, n=10000 → 0.494
* Medical test (prevalence 1 %, sensitivity 99 %, FPR 5 %): **P(Disease | Positive) = 16.67 %**

## Plots
| Law of Large Numbers (program) | Q5: cumulative P(H) over 10,000 tosses |
|---|---|
| ![LLN](images/plot_1.png) | ![Q5](images/plot_2.png) |

## Conclusions
* Simple probabilities can be computed exactly by listing the sample space with `itertools.product`.
* The addition rule subtracts P(A∩B) so that shared outcomes are not counted twice.
* Simulated probabilities approach the theoretical value as the number of trials grows (Law of Large Numbers).
* **Base rates matter:** even an accurate test gives a low P(disease | positive) when the disease is rare (16.67 % and 32.65 %). The same Bayes reasoning drives Naive Bayes spam filters (Q8).
