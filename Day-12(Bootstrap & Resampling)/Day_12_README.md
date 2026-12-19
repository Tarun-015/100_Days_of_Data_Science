# Day 12 — Bootstrap and Resampling Methods

## The central idea

Formulas for standard errors and confidence intervals exist for only a few statistics (a mean, a proportion), and they lean on assumptions such as Normality. The **bootstrap** estimates uncertainty for almost any statistic by **resampling the data you already have**:

> Treat the sample as a stand-in for the population, draw many new samples from it **with replacement**, recompute the statistic each time, and use the spread of those values as the uncertainty.

## Learning objectives

- Explain the bootstrap principle and why sampling is done with replacement.
- Estimate a standard error and build percentile and BCa confidence intervals.
- Bootstrap statistics that have no simple formula: medians, percentiles, correlations, ratio metrics.
- Build a bootstrap CI for an A/B test difference on heavy-tailed revenue data.
- Separate the bootstrap (estimation) from the permutation test (hypothesis testing).
- Know when the bootstrap fails.

## 1. The algorithm

1. Start from the observed sample \(x_1, \dots, x_n\) and statistic \(\hat\theta\).
2. Draw a **bootstrap sample** of size \(n\) **with replacement**.
3. Compute the statistic on it: \(\hat\theta^*_b\).
4. Repeat \(B\) times (typically 2,000–10,000).
5. Use the distribution of \(\hat\theta^*_1, \dots, \hat\theta^*_B\):
   - **Standard error:** the standard deviation of the \(\hat\theta^*_b\).
   - **Confidence interval:** see below.

Sampling with replacement mimics drawing fresh samples from the population: each bootstrap sample leaves out about 37% of the original observations and repeats others.

## 2. Bootstrap confidence intervals

| Method | How | When |
|---|---|---|
| **Percentile** | 2.5th and 97.5th percentiles of \(\hat\theta^*\) | Simple; fine when the bootstrap distribution is roughly symmetric |
| **Basic** | \(2\hat\theta - \) percentiles | Corrects some bias, rarely better in practice |
| **BCa** (bias-corrected and accelerated) | Adjusts percentiles for bias and skewness | Best general default, especially for skewed statistics |

`scipy.stats.bootstrap` implements all three.

## 3. Where the bootstrap shines

- **Medians and percentiles** (p90 latency, median order value): no simple SE formula.
- **Ratio metrics** such as revenue per session or click-through rate per page view, where numerator and denominator are both random.
- **Correlations and model metrics** (AUC, RMSE, feature importances).
- **Heavy-tailed data** like revenue, where Normal-based intervals are unreliable for small samples.

For A/B tests, resample **within each group**, compute the difference each time, and read off the CI of the difference.

## 4. Bootstrap vs permutation test

| | Bootstrap | Permutation test |
|---|---|---|
| Question | How uncertain is my estimate? | Is there any effect at all? |
| Resamples | With replacement, within groups | Without replacement, shuffling group labels |
| Output | Standard error, confidence interval | p-value under \(H_0\) |

## 5. When the bootstrap fails

- **Very small samples:** the sample is a poor stand-in for the population.
- **Extreme statistics** such as the maximum or minimum: the bootstrap cannot produce a value beyond the observed range.
- **Dependent data** (time series, repeated users, clustered data): plain resampling breaks the dependence. Use block bootstrap or resample whole clusters (users, not sessions).
- **Biased samples:** resampling a biased sample reproduces the bias.

## 6. Notebook experiments

1. Bootstrap the mean and compare its SE with the formula \(s/\sqrt n\).
2. Percentile vs BCa intervals for the median of skewed data.
3. Coverage simulation: t-interval vs percentile vs BCa on small skewed samples.
4. Bootstrap a p90, a correlation and a ratio metric.
5. A/B test on heavy-tailed revenue: bootstrap CI of the difference vs Welch.
6. Clustered data: resampling sessions vs resampling users.
7. Where it fails: the sample maximum.

## 7. Common mistakes

- Resampling without replacement (that just reshuffles the data).
- Using too few resamples (B = 100) for a CI's tails.
- Resampling sessions when users are the independent unit.
- Expecting the bootstrap to rescue a tiny or biased sample.
- Using the bootstrap CI of each group separately to judge a difference, instead of bootstrapping the difference.

## 8. Interview questions

1. Explain the bootstrap to a non-technical stakeholder.
2. Why do we sample with replacement?
3. How would you get a confidence interval for median order value?
4. Your A/B test metric is revenue per user, heavily skewed. How do you get a CI for the lift?
5. What is the difference between a bootstrap and a permutation test?
6. When does the bootstrap give misleading results?
7. Each user has many sessions. What do you resample, and why?

## Key takeaway

The bootstrap replaces formulas with computation: resample the data with replacement, recompute the statistic, and read the uncertainty off the results. Use BCa intervals as a default, resample the truly independent unit, and remember that no amount of resampling fixes a tiny or biased sample.

**Next:** Correlation vs Causation.
