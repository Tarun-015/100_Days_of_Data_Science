# Day 08 — Hypothesis Testing and p-values

## The central idea

A **hypothesis test** asks whether the data is surprising enough, assuming no real effect exists, to reject that assumption. The **p-value** measures that surprise: the probability of a result at least as extreme as the one observed, *if the null hypothesis were true*.

p-values are probably the most used and most misread numbers in data science.

## Learning objectives

- Set up null and alternative hypotheses.
- Compute and interpret a p-value correctly.
- Distinguish Type I and Type II errors, significance level and power.
- Choose between one-sided and two-sided tests.
- Run t-tests, z-tests and permutation tests.
- Separate statistical significance from practical significance.

## 1. The framework

1. **Null hypothesis \(H_0\):** no effect or no difference (for example, \(\mu_A = \mu_B\)).
2. **Alternative \(H_1\):** the effect you are looking for (\(\mu_A \ne \mu_B\)).
3. **Test statistic:** how far the data is from \(H_0\), in standard-error units.
4. **Null distribution:** how the statistic behaves if \(H_0\) is true.
5. **p-value:** probability, under \(H_0\), of a statistic at least as extreme as the observed one.
6. **Decision:** reject \(H_0\) if \(p \le \alpha\), where \(\alpha\) is chosen **before** looking at the data (usually 0.05).

## 2. What a p-value is NOT

| Statement | Correct? |
|---|---|
| p = 0.03 means a 3% chance that \(H_0\) is true | ❌ |
| p = 0.03 means a 97% chance the effect is real | ❌ |
| p > 0.05 proves there is no effect | ❌ |
| A smaller p-value means a bigger effect | ❌ |
| p = 0.03 means data this extreme would occur 3% of the time if \(H_0\) were true | ✅ |

The p-value is computed **assuming** \(H_0\) is true, so it cannot be the probability that \(H_0\) is true.

## 3. Errors, significance and power

| | \(H_0\) true | \(H_0\) false |
|---|---|---|
| Reject \(H_0\) | Type I error (false positive), probability \(\alpha\) | Correct (power \(= 1-\beta\)) |
| Fail to reject | Correct | Type II error (false negative), probability \(\beta\) |

**Power** increases with sample size, effect size and \(\alpha\), and decreases with noise. A common target is 80% power.

## 4. Common tests

| Situation | Test |
|---|---|
| One mean vs a value, \(\sigma\) unknown | One-sample t-test |
| Two independent groups, means | Welch's two-sample t-test (does not assume equal variances) |
| Same units measured twice | Paired t-test |
| Two proportions (conversion rates) | Two-proportion z-test |
| Any statistic, few assumptions | Permutation test |

Two-sample t statistic (Welch):

\[
t = \frac{\bar x_A - \bar x_B}{\sqrt{s_A^2/n_A + s_B^2/n_B}}
\]

## 5. One-sided vs two-sided

- **Two-sided:** \(H_1: \mu_A \ne \mu_B\). The default choice.
- **One-sided:** \(H_1: \mu_B > \mu_A\). Only when a change in the other direction truly would not matter, and the direction is decided before seeing the data.

Switching to one-sided after seeing the data halves the p-value and is a form of p-hacking.

## 6. Tests and confidence intervals

A two-sided test at level \(\alpha\) rejects \(H_0: \theta = \theta_0\) exactly when the \((1-\alpha)\) confidence interval excludes \(\theta_0\). Report the CI as well, because it also shows the size of the effect (Day 07).

## 7. Statistical vs practical significance

With a very large sample, tiny effects become "significant". A 0.01% lift with \(p < 0.001\) may not be worth shipping. Always ask: **is the effect large enough to matter?**

## 8. p-values under H0

If \(H_0\) is true and the test's assumptions hold, p-values are **uniformly distributed** between 0 and 1. That is why, at \(\alpha = 0.05\), 5% of tests on pure noise come out "significant". Running many tests or peeking repeatedly inflates false positives. Multiple testing gets its own day later.

## 9. Notebook experiments

1. Run a two-sample t-test by hand and with SciPy.
2. Build the null distribution with a permutation test.
3. Simulate p-values when \(H_0\) is true (uniform) and when it is false.
4. Measure Type I error and power by simulation.
5. Show how power depends on sample size and effect size.
6. Show a tiny effect becoming "significant" with a huge sample.

## 10. Common mistakes

- Reading the p-value as the probability that \(H_0\) is true.
- Treating p > 0.05 as proof of no effect (absence of evidence is not evidence of absence).
- Choosing \(\alpha\), the test or the direction after looking at the data.
- Reporting only p-values without effect sizes and CIs.
- Running many tests and reporting only the significant ones.
- Running an underpowered test and concluding "no effect".

## 11. Interview questions

1. What is a p-value?
2. If p = 0.04, what is the probability that the null hypothesis is true?
3. What are Type I and Type II errors? Give an example of each in an A/B test.
4. What is statistical power and how do you increase it?
5. When would you use a one-sided test?
6. What is the relationship between a confidence interval and a hypothesis test?
7. Your test has p = 0.001 but a 0.02% lift. What do you recommend?
8. Why are p-values uniformly distributed under the null hypothesis?

## Key takeaway

A p-value tells you how surprising the data would be if there were no effect. It does not tell you whether the effect is real, how large it is or whether it matters. Fix the hypotheses and \(\alpha\) in advance, check power, and report effect sizes with confidence intervals.

**Next:** Statistical Power and Sample Size.
