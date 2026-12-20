# Day 13 — Correlation vs Causation

## The central idea

A **correlation** says two variables move together. It does **not** say one causes the other. Between "X and Y are correlated" and "X causes Y" sit several other explanations: chance, a confounder, reverse causation, selection effects and shared trends. Confusing the two is one of the most expensive mistakes in data science, because decisions are made on the causal story.

## Learning objectives

- Compute and interpret Pearson, Spearman and Kendall correlations.
- Recognise when a correlation coefficient misleads (non-linearity, outliers).
- Explain confounding, reverse causation, selection bias and spurious trends.
- Work through Simpson's paradox.
- Know which designs can support causal claims.

## 1. Measuring correlation

| Coefficient | Measures | Robust to outliers? |
|---|---|---|
| **Pearson r** | Strength of a **linear** relationship | No |
| **Spearman ρ** | Monotonic relationship (Pearson on ranks) | Yes |
| **Kendall τ** | Share of concordant vs discordant pairs | Yes |

\[
r = \frac{\sum (x_i - \bar x)(y_i - \bar y)}{\sqrt{\sum (x_i - \bar x)^2}\sqrt{\sum (y_i - \bar y)^2}}
\]

All range from −1 to 1. \(r^2\) is the share of variance in \(y\) explained by a linear fit on \(x\).

## 2. When the number misleads

- **Non-linear relationships:** a perfect U-shape can have \(r \approx 0\).
- **Outliers:** one point can create or destroy a strong correlation.
- **Restricted range:** looking only at top students hides the link between study time and marks.
- **Always plot the data.** Very different datasets can share the same \(r\).

## 3. Why correlation is not causation

| Explanation | Example |
|---|---|
| **Confounding** | Ice-cream sales and drownings both rise with temperature. |
| **Reverse causation** | Hospitals have sicker patients; hospitals don't cause sickness. |
| **Selection bias / colliders** | Among celebrities, talent and looks seem negatively correlated, because people need one or the other to become famous. |
| **Spurious trends** | Any two series that both grow over time look correlated. |
| **Chance** | Test enough variable pairs and some will correlate (Day 11). |

## 4. Confounding and adjustment

A **confounder** \(Z\) causes both \(X\) and \(Y\). Controlling for it (stratifying, regression, partial correlation) can remove the misleading association, **if** you measured the right confounders. Unmeasured confounders cannot be adjusted away.

## 5. Simpson's paradox

A trend in every subgroup can **reverse** when the groups are combined. The classic kidney-stone study:

| Treatment | Small stones | Large stones | Overall |
|---|---|---|---|
| A | 93% (81/87) | 73% (192/263) | **78%** (273/350) |
| B | 87% (234/270) | 69% (55/80) | **83%** (289/350) |

A is better for both small and large stones, yet B looks better overall, because A was given mostly to the harder large-stone cases. The right answer depends on the causal structure, not on the arithmetic.

## 6. Getting to causation

- **Randomised experiments (A/B tests, RCTs):** randomisation breaks every confounding path. The gold standard.
- **Natural experiments:** differences-in-differences, regression discontinuity, instrumental variables.
- **Careful observational analysis:** adjust for confounders drawn from a causal diagram (DAG), and never adjust for colliders or mediators by mistake.
- **Bradford Hill considerations:** strength, consistency, temporality, dose-response, plausibility.

## 7. Notebook experiments

1. Pearson vs Spearman vs Kendall, with and without an outlier.
2. A perfect relationship with \(r \approx 0\).
3. Confounding: ice cream and drownings, and partial correlation.
4. Simpson's paradox with the kidney-stone data.
5. Collider bias: talent and looks among celebrities.
6. Spurious correlation between two independent random walks.

## 8. Common mistakes

- Reporting \(r\) without looking at a scatter plot.
- Reading a correlation as an effect size for a decision ("increase X to increase Y").
- Adjusting for a variable that is caused by the treatment (a mediator or collider).
- Correlating two trending time series without differencing.
- Assuming "we controlled for everything we could" means "no confounding".

## 9. Interview questions

1. What is the difference between Pearson and Spearman correlation?
2. Give three reasons two variables can be correlated without one causing the other.
3. Explain Simpson's paradox with an example.
4. What is a confounder? How can you deal with one?
5. What is collider bias?
6. Users who use feature X retain better. Should we push everyone to use feature X?
7. How would you establish that a new feature causes higher retention?

## Key takeaway

Correlation is a starting point, not a conclusion. Plot the data, choose the right coefficient, and before drawing a causal conclusion rule out chance, confounding, reverse causation, selection effects and shared trends. When the decision matters, run an experiment.

**Next:** Simple Linear Regression.
