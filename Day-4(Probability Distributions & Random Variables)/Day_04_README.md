# Day 04 — Probability Distributions & Random Variables

## Why does this matter?

Descriptive statistics help us summarize observed data. Probability distributions help us describe uncertainty and reason about outcomes that have not yet occurred.

A probability distribution describes the possible values of a random variable and how probability is assigned to those values.

## Learning objectives

By the end of this lesson, you should be able to:

- distinguish random variables from observed values
- distinguish discrete and continuous random variables
- explain PMF, PDF and CDF
- calculate expectation, variance and standard deviation
- recognize Bernoulli, Binomial, Poisson, Uniform, Normal and Exponential distributions
- simulate random processes and compare empirical results with theoretical expectations
- choose a plausible distribution based on the process and assumptions

## 1. Random variables

A random variable assigns a numerical value to the outcome of a random process.

- **Discrete:** takes countable values, such as the number of customers arriving in an hour.
- **Continuous:** can take any value in an interval, such as waiting time or a person's height.

Do not confuse a random variable with a particular observation. The variable describes the possible outcomes; an observation is one realized value.

## 2. PMF, PDF and CDF

### Probability mass function (PMF)

For a discrete random variable, the PMF gives the probability of each possible value:

\\[
p_X(x) = P(X=x)
\\]

Each probability is between 0 and 1, and the probabilities across all possible values sum to 1.

### Probability density function (PDF)

For a continuous random variable, the PDF describes probability density. Probability over an interval is the area under the density curve:

\\[
P(a \\leq X \\leq b)=\\int_a^b f_X(x)\\,dx
\\]

A PDF value is not itself the probability that a continuous variable equals that exact value. For a continuous variable, the probability at one exact point is zero.

### Cumulative distribution function (CDF)

For either type of random variable:

\\[
F_X(x)=P(X\\leq x)
\\]

The CDF accumulates probability up to a value.

## 3. Expectation and variance

The expected value is the probability-weighted long-run average:

\\[
E[X]=\\sum_x x p_X(x)
\\]

for a discrete variable, and

\\[
E[X]=\\int_{-\\infty}^{\\infty}x f_X(x)\\,dx
\\]

for a continuous variable.

Variance measures squared spread around the expectation:

\\[
Var(X)=E[(X-E[X])^2]=E[X^2]-(E[X])^2
\\]

Standard deviation is the square root of variance and is expressed in the original units.

Expectation is not necessarily the most likely outcome, nor does it have to be a value that can actually occur.

## 4. Important discrete distributions

### Bernoulli

One trial with two outcomes, conventionally 1 (success) and 0 (failure), with success probability \\(p\\).

- Mean: \\(p\\)
- Variance: \\(p(1-p)\\)

Example: whether one visitor clicks an advertisement.

### Binomial

The number of successes in \\(n\\) independent Bernoulli trials, each with the same success probability \\(p\\).

- Mean: \\(np\\)
- Variance: \\(np(1-p)\\)

Example: number of clicks among a fixed number of visitors, assuming a common click probability and independent trials.

### Poisson

A count of events in a fixed interval under a constant-rate, independent-events model.

- Parameter: \\(\\lambda\\), the expected event count in the interval
- Mean: \\(\\lambda\\)
- Variance: \\(\\lambda\\)

Example: number of support tickets arriving in an hour, if the Poisson assumptions are reasonable.

## 5. Important continuous distributions

### Uniform

All values in an interval \\([a,b]\\) have equal density.

- Mean: \\((a+b)/2\\)
- Variance: \\((b-a)^2/12\\)

### Normal

A symmetric, bell-shaped distribution described by mean \\(\\mu\\) and standard deviation \\(\\sigma\\).

- Mean: \\(\\mu\\)
- Variance: \\(\\sigma^2\\)

The 68–95–99.7 rule is an approximation: about 68%, 95% and 99.7% of values lie within 1, 2 and 3 standard deviations of the mean, respectively, when the distribution is normal.

### Exponential

A model for waiting time between events in a Poisson process with rate \\(\\lambda\\).

- Mean: \\(1/\\lambda\\)
- Variance: \\(1/\\lambda^2\\)

The exponential distribution has the memoryless property: conditional on having waited already, the distribution of additional waiting time is unchanged.

## 6. Statistical experiments

The notebook uses simulations to explore:

1. Bernoulli trials and the Binomial count of successes.
2. Poisson event counts.
3. Uniform, Normal and Exponential continuous outcomes.
4. Empirical histograms and theoretical probability/density curves.
5. Empirical means and variances compared with theoretical values.
6. CDFs and interval probabilities.

Simulation results fluctuate. A simulated mean will generally not equal the theoretical expectation exactly, especially with a small sample. Larger simulations often get closer, but this is not a guarantee for every individual run.

## 7. Common mistakes

- Treating a PDF height as the probability at an exact point.
- Assuming every count follows a Poisson distribution.
- Using a Binomial model when trials are dependent or success probabilities differ substantially.
- Assuming data are Normal merely because a histogram looks vaguely bell-shaped.
- Confusing expected value with the most likely outcome.
- Forgetting that distribution assumptions should be checked against the data-generating process.

## 8. Interview questions

1. What is the difference between a discrete and continuous random variable?
2. How do PMF, PDF and CDF differ?
3. Why is the probability at one exact point zero for a continuous random variable?
4. When would you use a Binomial distribution rather than a Poisson distribution?
5. What do the mean and variance represent in a probability distribution?
6. What assumptions make a Normal model appropriate?
7. What does the memoryless property of the Exponential distribution mean?

## Key takeaway

A probability distribution is a mathematical model of uncertainty. Learn the process that generates the data, identify the assumptions, and only then decide whether a distribution is appropriate.

**Next:** Sampling Distributions and the Central Limit Theorem.
