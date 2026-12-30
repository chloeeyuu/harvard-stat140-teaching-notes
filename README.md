# Harvard STAT 140: Design of Experiments — Teaching Notes

Weekly teaching notes written and taught by **[Chloe Yu](https://www.linkedin.com/in/chloekefanyu/)** as Graduate Teaching Fellow for
**STAT 140: Design of Experiments** at Harvard University, Spring 2026.

Course instructor: [Marie-Abèle Bind, PhD](https://biostatistics.massgeneral.org/faculty/marie-abele-bind-phd/).
The notes follow the structure, notation and content of her lectures for the course.

Each week came with a worksheet built around a running example, worked derivations and
practice problems. Several sections also have a full solution set. The notes follow the course's
potential-outcomes approach to causal inference, from randomization tests through
factorial designs.

## Sections

| # | Date | Topic | Worksheet | Solution |
|---|------|-------|-----------|----------|
| 1 | Feb 2, 2026 | Foundations and assignment mechanisms: potential outcomes, SUTVA, Fisher's three principles | [PDF](sections/Section-01_2026-02-02_Worksheet.pdf) | — |
| 2 | Feb 9, 2026 | Fisherian inference: sharp null hypotheses and Fisher randomization tests | [PDF](sections/Section-02_2026-02-09_Worksheet.pdf) | — |
| 3 | Feb 18, 2026 | Neymanian inference: difference-in-means estimator, conservative variance, CLT-based intervals | [PDF](sections/Section-03_2026-02-18_Worksheet.pdf) | [PDF](sections/Section-03_2026-02-18_Solution.pdf) |
| 4 | Feb 23, 2026 | Bayesian inference: multiple imputation, bootstrap variants, the Bayesian causal model | [PDF](sections/Section-04_2026-02-23_Worksheet.pdf) | — |
| 5 | Mar 2, 2026 | Rerandomization: Mahalanobis distance, choosing the threshold, inference after rerandomization | [PDF](sections/Section-05_2026-03-02_Worksheet.pdf) | [PDF](sections/Section-05_2026-03-02_Solution.pdf) |
| 6 | Mar 9, 2026 | Matched pair randomized experiments: Fisherian and Neymanian inference within pairs | [PDF](sections/Section-06_2026-03-09_Worksheet.pdf) | [PDF](sections/Section-06_2026-03-09_Solution.pdf) |
| 7 | Mar 23, 2026 | Completely randomized designs with more than two treatments: ANOVA decomposition, F-test | [PDF](sections/Section-07_2026-03-23_Worksheet.pdf) | [PDF](sections/Section-07_2026-03-23_Solution.pdf) |
| 8 | Mar 30, 2026 | Crossover and block randomized experiments | [PDF](sections/Section-08_2026-03-30_Worksheet.pdf) | — |
| 9 | Apr 6, 2026 | Two-factor (2²) factorial designs: main effects and interactions | [PDF](sections/Section-09_2026-04-06_Worksheet.pdf) | [PDF](sections/Section-09_2026-04-06_Solution.pdf) |
| 10 | Apr 13, 2026 | Full factorial designs (2^K): contrast vectors and effect estimation | [PDF](sections/Section-10_2026-04-13_Worksheet.pdf) | [PDF](sections/Section-10_2026-04-13_Solution.pdf) |
| 11 | Apr 22, 2026 | Midterm review: completely randomized, matched pair, block and factorial designs | [PDF](sections/Section-11_2026-04-22_Worksheet.pdf) | — |

## Topics covered

- Potential outcomes framework, SUTVA and assignment mechanisms
- Fisher randomization tests and Neymanian inference for the average causal effect
- Bayesian and imputation-based approaches to causal inference
- Rerandomization and covariate balance
- Matched pair, block, crossover and multi-arm completely randomized designs
- 2² and 2^K full factorial designs

## Repository layout

```
sections/
  Section-NN_YYYY-MM-DD_Worksheet.pdf   # worksheet handed out in section
  Section-NN_YYYY-MM-DD_Solution.pdf    # solutions, where provided
```

## Credits

- **Teaching notes:** [Chloe Yu](https://www.linkedin.com/in/chloekefanyu/), Graduate Teaching Fellow, STAT 140 (Spring 2026), Harvard University.
- **Course instructor:** [Marie-Abèle Bind, PhD](https://biostatistics.massgeneral.org/faculty/marie-abele-bind-phd/), who designed and taught STAT 140. Thanks to her for the course material these notes are built on.
