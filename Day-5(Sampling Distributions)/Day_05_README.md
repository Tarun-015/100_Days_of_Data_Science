# Day 05 — Sampling Distributions

## The central idea

A sample statistic changes from sample to sample. If we repeatedly draw samples of the same size from a population and calculate a statistic for each sample, the distribution of those statistics is called a **sampling distribution**.

A sampling distribution is not the distribution of individual observations. It describes the behaviour of a statistic across repeated samples.

## Learning objectives

- Distinguish population, sample, parameter and statistic.
- Distinguish population, sample and sampling distributions.
- Understand sampling variability and standard error.
- Describe sampling distributions of means and proportions.
- Understand how sample size affects precision.
- Distinguish bias from variance.
- Recognize finite population correction.

## 1. Population, sample, parameter and statistic

- **Population:** complete group of interest.
- **Sample:** subset selected from the population.
- **Parameter:** numerical population characteristic, such as mean \\(\\mu\\) or proportion \\(p\\).
- **Statistic:** quantity calculated from a sample, such as mean \\(\\bar X\\) or proportion \\(\\hat p\\).

A statistic is random before the sample is observed because another random sample can produce another value.

## 2. Three distributions to distinguish

1. **Population distribution:** values of the variable across the population.
2. **Sample distribution:** observed values in one particular sample.
3. **Sampling distribution:** values of a statistic across repeated samples of the same size.

## 3. Sampling distribution of the sample mean

For independent observations from a population with mean \\(\\mu\\) and finite variance \\(\\sigma^2\\):

\\[
E[\\bar X]=\\mu, \\qquad Var(\\bar X)=\\frac{\\sigma^2}{n}
\\]

The standard error is:

\\[
SE(\\bar X)=\\frac{\\sigma}{\\sqrt n}
\\]

When population standard deviation is unknown, estimate it with the sample standard deviation \\(s\\):

\\[
\\widehat{SE}(\\bar X)=\\frac{s}{\\sqrt n}
\\]

Standard error measures variability of the estimator across repeated samples. It is not the standard deviation of individual observations.

## 4. Sampling distribution of a sample proportion

For independent Bernoulli observations with success probability \\(p\\):

\\[
\\hat p=\\frac{X}{n}, \\qquad E[\\hat p]=p
\\]

\\[
SE(\\hat p)=\\sqrt{\\frac{p(1-p)}{n}}
\\]

The estimated standard error substitutes \\(\\hat p\\) for \\(p\\).

## 5. Effect of sample size

Standard error decreases proportionally to \\(1/\\sqrt n\\).

- 4 times the sample size gives about half the standard error.
- 9 times the sample size gives about one-third the standard error.

A larger sample improves precision under the sampling design, but does not automatically remove selection bias, measurement error or other systematic problems.

## 6. Bias and variance

For an estimator \\(\\hat\\theta\\):

\\[
Bias(\\hat\\theta)=E[\\hat\\theta]-\\theta
\\]

Variance describes how much the estimator varies across repeated samples.

\\[
MSE(\\hat\\theta)=Var(\\hat\\theta)+Bias(\\hat\\theta)^2
\\]

An estimator can have low variance but be biased, or be unbiased but have high variance.

## 7. Finite population correction

When sampling without replacement from a finite population of size \\(N\\), the standard error of the sample mean includes:

\\[
SE(\\bar X)=\\frac{\\sigma}{\\sqrt n}\\sqrt{\\frac{N-n}{N-1}}
\\]

This correction matters when the sample is a substantial fraction of the population.

## 8. Notebook experiments

1. Create a known, right-skewed population.
2. Draw repeated samples and compare the population distribution, one sample distribution and sampling distribution of sample means.
3. Compare empirical standard error with the theoretical value.
4. Study how sample size affects standard error.
5. Simulate sample proportions.
6. Demonstrate bias and variance using repeated estimates.
7. Explore finite population correction.

## 9. Common mistakes

- Confusing the sampling distribution with the population distribution.
- Treating standard error as the standard deviation of raw observations.
- Assuming a large sample automatically fixes biased sampling.
- Assuming every sampling distribution is exactly Normal.
- Forgetting that standard error depends on sample size and sampling design.

## 10. Interview questions

1. What is a sampling distribution?
2. How is it different from a sample distribution?
3. What is standard error?
4. What happens to standard error when sample size becomes four times larger?
5. Can a large sample still produce a biased estimate?
6. What is the difference between standard deviation and standard error?
7. When is finite population correction needed?
8. What is the difference between bias and variance?

## Key takeaway

A sample statistic is not fixed across samples. Sampling distributions describe that variability, and standard errors quantify it. This is the bridge between descriptive statistics and statistical inference.

**Next:** The Central Limit Theorem.
