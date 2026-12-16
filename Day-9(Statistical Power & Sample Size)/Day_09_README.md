# Day 09 — Statistical Power and Sample Size

## The central idea

Before running an experiment you should know whether it can actually detect the effect you care about. **Power** is the probability that a test rejects \(H_0\) when a real effect of a given size exists. **Sample-size planning** chooses \(n\) so that power is high enough, usually 80% or 90%.

A test that is too small wastes time: it usually misses real effects, and when it does find one it overstates its size.

## Learning objectives

- Name the four quantities that determine power.
- Measure effect sizes with Cohen's d and Cohen's h.
- Compute the sample size for comparing means and proportions.
- Find the minimum detectable effect (MDE) for a fixed sample.
- Explain why underpowered studies exaggerate effects.
- See how unequal group sizes cost power.

## 1. The four linked quantities

| Quantity | Symbol | Effect of increasing it on power |
|---|---|---|
| Sample size | \(n\) | Increases power |
| Effect size | \(\delta\) | Increases power |
| Significance level | \(\alpha\) | Increases power (but more false positives) |
| Noise (standard deviation) | \(\sigma\) | Decreases power |

Fix any three and the fourth is determined. In practice you fix \(\alpha\), the power you want and the smallest effect worth detecting, then solve for \(n\).

## 2. Effect sizes

**Cohen's d** (difference in means, in SD units):

\[
d = \frac{\mu_B - \mu_A}{\sigma}
\]

Rough guide: 0.2 small, 0.5 medium, 0.8 large. These are conventions, not rules. Choose the effect size from what matters to the business or the science.

**Cohen's h** (difference between two proportions):

\[
h = 2\arcsin\sqrt{p_B} - 2\arcsin\sqrt{p_A}
\]

## 3. Sample size for two means

For a two-sided test with equal groups:

\[
n_{\text{per group}} = \frac{2\,(z_{1-\alpha/2} + z_{1-\beta})^2\,\sigma^2}{\delta^2} = \frac{2\,(z_{1-\alpha/2} + z_{1-\beta})^2}{d^2}
\]

With \(\alpha = 0.05\) and 80% power, \((1.96 + 0.84)^2 \approx 7.85\), so \(n \approx 15.7 / d^2\) per group.

| Effect size d | n per group (80% power) |
|---|---|
| 0.2 | ≈ 393 |
| 0.5 | ≈ 63 |
| 0.8 | ≈ 25 |

**Halving the effect size needs four times the sample.**

## 4. Sample size for two proportions (A/B tests)

\[
n_{\text{per group}} = \frac{(z_{1-\alpha/2} + z_{1-\beta})^2\,[p_A(1-p_A) + p_B(1-p_B)]}{(p_B - p_A)^2}
\]

Small baseline rates and small lifts need very large samples. Detecting a 10% → 11% change (a 10% relative lift) at 80% power needs roughly **14,700 users per group**.

## 5. Minimum detectable effect (MDE)

Often traffic is fixed. Rearranging the formula gives the smallest effect the test can reliably detect:

\[
\text{MDE} \approx (z_{1-\alpha/2} + z_{1-\beta}) \cdot \text{SE}
\]

If the MDE is larger than any effect you could realistically achieve, the test is not worth running as designed.

## 6. Why underpowered studies mislead

When power is low, only estimates that happen to be unusually large reach significance. So significant results from small studies **overestimate** the true effect (a Type M or "magnitude" error, also called the winner's curse) and sometimes even get the **sign** wrong (a Type S error). This is one reason many published findings fail to replicate.

## 7. Unequal allocation

For a fixed total sample, a 50/50 split gives the most power. A 90/10 split needs roughly \(1/(4 \cdot 0.9 \cdot 0.1) \approx 2.8\times\) the total sample for the same power.

## 8. Practical checklist before an experiment

1. Define the primary metric and the smallest effect worth acting on.
2. Estimate the baseline rate or SD from historical data.
3. Fix \(\alpha\) and target power (and one- or two-sided) in advance.
4. Compute \(n\), then convert it into days of traffic.
5. If the duration is unrealistic, change the metric, the MDE or the design. Don't run an underpowered test.
6. Do not stop early when the result "looks significant" (peeking inflates false positives).

## 9. Notebook experiments

1. Visualise \(\alpha\), \(\beta\) and power with the null and alternative distributions.
2. Compute sample sizes for means and check them by simulation.
3. Build a sample-size table for conversion-rate A/B tests.
4. Plot the MDE against the available sample size.
5. Show the winner's curse in underpowered studies.
6. Compare equal and unequal allocation.

## 10. Common mistakes

- Choosing the effect size because it makes the required \(n\) small.
- Computing power after the test ("post-hoc power") to explain a non-significant result. It adds nothing beyond the p-value.
- Ignoring the baseline variance, or estimating it from a tiny pilot.
- Treating an underpowered null result as evidence of no effect.
- Forgetting that testing several metrics or variants changes the required \(n\).

## 11. Interview questions

1. What is statistical power?
2. Which four quantities determine power, and how are they related?
3. How many users do you need to detect a 10% relative lift on a 10% conversion rate?
4. What is the minimum detectable effect?
5. Why do significant results from small studies tend to overestimate effects?
6. Why is post-hoc power not useful?
7. Why is a 50/50 split usually best?

## Key takeaway

Plan the sample size before collecting data. Decide the smallest effect that matters, estimate the noise, then compute the \(n\) that gives enough power. An underpowered test usually misses real effects, and the effects it does find are exaggerated.

**Next:** Common Statistical Tests (t-tests, chi-square and ANOVA).
