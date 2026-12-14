# Day 07 — Confidence Intervals

## The central idea

A point estimate (a sample mean, a conversion rate) is almost never exactly equal to the true value. A **confidence interval (CI)** gives a range of plausible values for the parameter, together with a confidence level describing how often the *procedure* captures the true value over repeated samples.

## Learning objectives

- Build CIs for a mean (z and t) and for a proportion (Wald and Wilson).
- Interpret a 95% CI correctly.
- Understand how sample size and confidence level change the width.
- Build a CI for the difference between two groups.
- Use the bootstrap when formulas are unreliable.

## 1. General form

\[
\text{estimate} \pm \text{critical value} \times \text{standard error}
\]

For a 95% CI with the Normal distribution, the critical value is \(z_{0.975} \approx 1.96\).

## 2. CI for a mean

**Known \(\sigma\) (rare in practice):**

\[
\bar x \pm z_{1-\alpha/2} \frac{\sigma}{\sqrt n}
\]

**Unknown \(\sigma\) (the usual case):** use the sample SD \(s\) and the t distribution with \(n-1\) degrees of freedom:

\[
\bar x \pm t_{1-\alpha/2,\, n-1} \frac{s}{\sqrt n}
\]

The t distribution has heavier tails, which accounts for the extra uncertainty from estimating \(\sigma\). For large \(n\), \(t \approx z\).

## 3. CI for a proportion

**Wald interval:**

\[
\hat p \pm z \sqrt{\frac{\hat p (1-\hat p)}{n}}
\]

Simple, but it undercovers badly for small \(n\) or \(p\) near 0 or 1, and it can go below 0.

**Wilson interval:** better coverage and always stays inside [0, 1]. Prefer it for conversion rates.

## 4. The correct interpretation

> If we repeated the sampling many times and built a 95% CI each time, about 95% of those intervals would contain the true parameter.

**Wrong:** "There is a 95% probability that the true mean is in this interval." Once computed, a specific interval either contains the fixed parameter or it does not. That probability statement belongs to Bayesian credible intervals.

## 5. What controls the width

| Change | Effect on width |
|---|---|
| Larger sample size \(n\) | Narrower (proportional to \(1/\sqrt n\)) |
| Higher confidence (99% vs 95%) | Wider |
| More variable data (larger \(s\)) | Wider |

To halve the width you need **four times** the sample size.

Required sample size for a margin of error \(E\) on a mean:

\[
n = \left(\frac{z_{1-\alpha/2}\, \sigma}{E}\right)^2
\]

## 6. CI for a difference (A/B tests)

For two independent proportions:

\[
(\hat p_B - \hat p_A) \pm z \sqrt{\frac{\hat p_A(1-\hat p_A)}{n_A} + \frac{\hat p_B(1-\hat p_B)}{n_B}}
\]

If the interval excludes 0, the difference is significant at the matching level. The interval is more useful than a p-value because it also shows the plausible **size** of the effect.

## 7. Bootstrap confidence intervals

When the statistic has no simple formula (median, ratio metrics, revenue per user with heavy skew):

1. Resample the data **with replacement** many times.
2. Compute the statistic on each resample.
3. Take the 2.5th and 97.5th percentiles (percentile bootstrap).

The bootstrap still assumes independent observations and a sample that represents the population.

## 8. Notebook experiments

1. Simulate 100 confidence intervals and count how many capture the true mean.
2. Compare z and t intervals for small samples.
3. Compare the coverage of Wald and Wilson intervals for rare events.
4. Show how width changes with n and with confidence level.
5. Build a CI for the difference in conversion rates.
6. Use the bootstrap for the median of a skewed distribution.

## 9. Common mistakes

- Saying there is a 95% probability the parameter is inside a computed interval.
- Using z instead of t for small samples with unknown \(\sigma\).
- Using the Wald interval for rare events.
- Concluding "no difference" just because two separate CIs overlap. Overlapping CIs can still have a significant difference; use a CI for the difference itself.
- Reporting a CI from a biased sample as if it were reliable.

## 10. Interview questions

1. What does a 95% confidence interval mean?
2. Why do we use the t distribution instead of z?
3. How do you make a CI half as wide?
4. Why is the Wald interval a poor choice for rare events?
5. If two CIs overlap, can the difference still be significant?
6. How does a CI relate to a hypothesis test?
7. When would you use a bootstrap CI?

## Key takeaway

A confidence interval reports both the estimate and its uncertainty. The confidence level describes the long-run reliability of the method, not the probability for one interval. Report CIs alongside point estimates, especially for A/B test effects.

**Next:** Hypothesis Testing and p-values.
