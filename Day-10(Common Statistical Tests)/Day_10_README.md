# Day 10 — Common Statistical Tests: t-tests, Chi-square and ANOVA

## The central idea

Days 08 and 09 covered the logic of testing and how much data you need. Today is about **choosing the right test**. The choice depends on three questions:

1. What type of data is the outcome: **numerical** or **categorical**?
2. How many groups are compared, and are they **independent** or **paired**?
3. Do the test's **assumptions** hold, or do you need a non-parametric alternative?

## Learning objectives

- Choose between one-sample, two-sample (Welch) and paired t-tests.
- Use chi-square tests for goodness of fit and for independence.
- Run a one-way ANOVA and follow it with a post-hoc test.
- Check assumptions and switch to non-parametric tests when needed.
- Report an effect size with every test.

## 1. Test selection guide

| Outcome | Groups | Design | Parametric test | Non-parametric alternative |
|---|---|---|---|---|
| Numerical | 1 vs a value | — | One-sample t-test | Wilcoxon signed-rank |
| Numerical | 2 | Independent | Welch's t-test | Mann–Whitney U |
| Numerical | 2 | Paired | Paired t-test | Wilcoxon signed-rank |
| Numerical | 3+ | Independent | One-way ANOVA | Kruskal–Wallis |
| Categorical | 1 variable vs expected | — | Chi-square goodness of fit | Exact multinomial test |
| Categorical | 2 variables | Independent | Chi-square test of independence | Fisher's exact test (small counts) |

## 2. t-tests

**One-sample:** is the mean different from a reference value \(\mu_0\)?

\[
t = \frac{\bar x - \mu_0}{s/\sqrt n}
\]

**Two-sample (Welch):** are two independent means different? Welch's version does not assume equal variances, so use it by default.

**Paired:** the same units measured twice (before and after). Test the differences \(d_i = x_{i,\text{after}} - x_{i,\text{before}}\) with a one-sample t-test. Pairing removes between-subject variation and is often much more powerful.

**Assumptions:** independent observations, and roughly Normal means (the CLT helps with large \(n\)).

**Effect size:** Cohen's \(d\).

## 3. Chi-square tests

For counts in categories:

\[
\chi^2 = \sum \frac{(O - E)^2}{E}
\]

- **Goodness of fit:** do observed counts match an expected distribution (for example, are orders equally likely on every weekday)?
- **Independence:** are two categorical variables related (for example, device type and whether a user converts)? Expected counts come from the row and column totals.

**Assumptions:** independent observations; expected counts of at least about 5 per cell. Otherwise use Fisher's exact test.

**Effect size:** Cramér's V, from 0 (no association) to 1.

## 4. One-way ANOVA

Compares the means of **three or more** groups at once:

\[
F = \frac{\text{variance between groups}}{\text{variance within groups}}
\]

Why not run many t-tests? With 5 groups there are 10 pairs, and the chance of at least one false positive grows to about 40%.

A significant ANOVA only says that **at least one** mean differs. A **post-hoc test** such as Tukey's HSD then finds which pairs differ, while controlling the overall error rate.

**Assumptions:** independence, roughly Normal residuals, similar variances (Levene's test checks this; Welch's ANOVA relaxes it).

**Effect size:** \(\eta^2 = SS_\text{between} / SS_\text{total}\).

## 5. Checking assumptions

- **Normality:** Q-Q plots are more useful than the Shapiro–Wilk test. With large samples Shapiro flags trivial departures, and with small ones it has little power.
- **Equal variances:** Levene's test, or simply use Welch's versions.
- **Independence:** comes from the study design; no test can fix dependent data.

## 6. Non-parametric tests

Mann–Whitney, Wilcoxon and Kruskal–Wallis work on **ranks**, so they are robust to outliers and skew. They test whether one group tends to have larger values, which is not exactly the same as comparing means. Use them for ordinal data, small skewed samples, or data with heavy outliers.

## 7. Notebook experiments

1. One-sample, Welch and paired t-tests on realistic data.
2. Why pairing matters: the same data analysed as paired and as independent.
3. Chi-square goodness of fit for weekday orders.
4. Chi-square test of independence for device and conversion, with Cramér's V.
5. One-way ANOVA with Tukey's HSD, and the false-positive problem of many t-tests.
6. Assumption checks, and t-test vs Mann–Whitney on skewed data with outliers.

## 8. Common mistakes

- Using an independent t-test on paired data (losing power).
- Running many pairwise t-tests instead of ANOVA plus post-hoc tests.
- Running chi-square on percentages instead of raw counts.
- Using chi-square when expected counts are small.
- Relying on Shapiro–Wilk p-values instead of looking at the data.
- Reporting "significant" with no effect size.

## 9. Interview questions

1. When would you use a paired t-test instead of a two-sample t-test?
2. Why is Welch's t-test usually preferred over Student's t-test?
3. What does a chi-square test of independence test? What are its assumptions?
4. Why use ANOVA instead of several t-tests?
5. ANOVA is significant. What do you do next?
6. When would you choose Mann–Whitney over a t-test?
7. How would you test whether conversion rate depends on device type?

## Key takeaway

Pick the test from the data type, the number of groups and the design (independent or paired). Check assumptions by looking at the data, use a non-parametric test when they fail, and always report an effect size with the p-value.

**Next:** Multiple Testing and False Discovery Rate.
