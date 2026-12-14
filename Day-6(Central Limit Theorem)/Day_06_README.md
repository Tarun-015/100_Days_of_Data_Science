# Day 06 — The Central Limit Theorem

## The central idea

The **Central Limit Theorem (CLT)** says that, under mild conditions, the sampling distribution of the sample mean becomes approximately Normal as the sample size grows, whatever the shape of the population distribution.

This is why so much of inference (confidence intervals, z-tests, t-tests, A/B tests) works with Normal approximations even when the raw data is skewed.

## Learning objectives

- State the CLT and its conditions.
- Separate what the CLT says about the sampling distribution from what it says (nothing) about the data itself.
- See how population skewness affects the sample size needed.
- Apply the CLT to sample proportions and sums.
- Recognize where the CLT fails: heavy tails, infinite variance and dependent data.

## 1. Statement

Let \(X_1, \dots, X_n\) be independent and identically distributed with mean \(\mu\) and finite variance \(\sigma^2\). Then as \(n \to \infty\):

\[
\frac{\bar X - \mu}{\sigma / \sqrt n} \xrightarrow{d} N(0, 1)
\]

In practice: for large enough \(n\),

\[
\bar X \approx N\left(\mu, \frac{\sigma^2}{n}\right)
\]

## 2. Conditions

1. **Independence:** observations do not influence each other (random sampling, or under 10% of a finite population when sampling without replacement).
2. **Identical distribution:** all observations come from the same population. Versions such as Lindeberg's relax this.
3. **Finite variance:** the population must have \(\sigma^2 < \infty\).

## 3. What the CLT does NOT say

- It does **not** say the data becomes Normal with more data. A larger sample of skewed incomes is still skewed.
- It does **not** give a universal "\(n \ge 30\)" rule. Thirty is enough for mildly skewed data and too few for highly skewed data.
- It does **not** fix biased sampling. The sample mean is still centred on the wrong value if the sample is biased.

## 4. How fast does it converge?

Speed depends on the population's skewness and tails. The **Berry–Esseen theorem** bounds the error of the Normal approximation by a term proportional to

\[
\frac{E|X-\mu|^3}{\sigma^3 \sqrt n}
\]

so more skewness means a larger \(n\) is needed.

| Population | Rough \(n\) for a good approximation |
|---|---|
| Symmetric (uniform, normal) | 5–15 |
| Moderately skewed (exponential) | 30–50 |
| Highly skewed (lognormal with large sigma, revenue per user) | hundreds or more |

## 5. CLT for proportions and sums

A sample proportion is the mean of 0/1 values, so

\[
\hat p \approx N\left(p, \frac{p(1-p)}{n}\right)
\]

A common rule of thumb: \(np \ge 10\) and \(n(1-p) \ge 10\).

Sums also become approximately Normal: \(\sum X_i \approx N(n\mu, n\sigma^2)\).

## 6. When the CLT fails

- **Infinite variance:** the Cauchy distribution has no finite mean or variance. The mean of \(n\) Cauchy values is still Cauchy, whatever \(n\) is.
- **Very heavy tails:** Pareto with tail index \(\alpha \le 2\) has infinite variance, so convergence fails or is extremely slow.
- **Dependent data:** time series with autocorrelation have a larger true standard error than \(\sigma/\sqrt n\).

## 7. Why it matters in data science

- A/B tests on conversion rates use the Normal approximation for \(\hat p_A - \hat p_B\).
- Revenue-per-user metrics are heavily skewed, so they need large samples, trimming or bootstrap methods.
- Confidence intervals (Day 07) are built directly on the CLT.

## 8. Notebook experiments

1. Draw sample means from uniform, exponential and lognormal populations and watch them become Normal as \(n\) grows.
2. Measure skewness of the sampling distribution against \(n\).
3. Check Normal approximation quality with Q-Q plots.
4. Apply the CLT to sample proportions.
5. Show the CLT failing for the Cauchy distribution.
6. Show how autocorrelation makes the naive standard error too small.

## 9. Common mistakes

- Saying "the data is Normal because \(n > 30\)."
- Applying the CLT to heavy-tailed metrics without checking.
- Ignoring dependence (repeated users, time series, clustered data).
- Using the CLT to justify a biased sample.

## 10. Interview questions

1. State the Central Limit Theorem.
2. Does the CLT make the data Normal?
3. Why is \(n \ge 30\) not a universal rule?
4. Which distributions break the CLT and why?
5. How does skewness affect the required sample size?
6. Why does the CLT matter for A/B testing?
7. What happens to the CLT with autocorrelated data?

## Key takeaway

The CLT is about the **behaviour of averages**, not the data. It makes Normal-based inference possible for many populations, but only with independent observations, finite variance and a sample size suited to how skewed the data is.

**Next:** Confidence Intervals.
