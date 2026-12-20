# Day 14 — Simple Linear Regression

## The central idea

Correlation (Day 13) measures how strongly two variables move together. **Simple linear regression** goes further: it fits the line that best predicts \(y\) from \(x\),

\[
y = \beta_0 + \beta_1 x + \varepsilon
\]

so you can predict, quantify "how much \(y\) changes per unit of \(x\)", and attach uncertainty to both. It is also the foundation for multiple regression, logistic regression and much of machine learning.

## Learning objectives

- Derive and compute the ordinary least squares (OLS) estimates.
- Interpret the slope, intercept and \(R^2\).
- Check the model's assumptions with residual plots.
- Build confidence intervals for the slope and for predictions.
- Separate a confidence interval for the mean from a prediction interval.
- Recognise outliers, leverage and the danger of extrapolation.

## 1. Ordinary least squares

OLS chooses \(\beta_0, \beta_1\) to minimise the sum of squared residuals \(\sum (y_i - \hat y_i)^2\). The solution:

\[
\hat\beta_1 = \frac{\sum (x_i - \bar x)(y_i - \bar y)}{\sum (x_i - \bar x)^2} = r \frac{s_y}{s_x},
\qquad
\hat\beta_0 = \bar y - \hat\beta_1 \bar x
\]

The fitted line always passes through \((\bar x, \bar y)\).

## 2. Interpretation

- **Slope \(\hat\beta_1\):** the expected change in \(y\) for a one-unit increase in \(x\). This is an association, not a causal effect, unless \(x\) was randomised (Day 13).
- **Intercept \(\hat\beta_0\):** the predicted \(y\) when \(x = 0\). Often meaningless if \(x = 0\) is outside the data.
- **\(R^2\):** share of the variance in \(y\) explained by the line. In simple regression, \(R^2 = r^2\). A high \(R^2\) does not mean the model is correct or useful.

## 3. Assumptions (LINE)

| Assumption | What it means | How to check |
|---|---|---|
| **L**inearity | The mean of \(y\) is a straight-line function of \(x\) | Residuals vs fitted: no curve |
| **I**ndependence | Errors are independent | Study design; no time or cluster structure |
| **N**ormality | Errors are roughly Normal | Q-Q plot of residuals (matters most for small n) |
| **E**qual variance | Spread of errors is constant | Residuals vs fitted: no funnel shape |

Violations do not stop the line being computed. They make the standard errors, intervals and p-values unreliable.

## 4. Inference on the slope

\[
SE(\hat\beta_1) = \frac{s}{\sqrt{\sum (x_i - \bar x)^2}}, \qquad s = \sqrt{\frac{\sum e_i^2}{n-2}}
\]

Test \(H_0: \beta_1 = 0\) with \(t = \hat\beta_1 / SE(\hat\beta_1)\) on \(n-2\) degrees of freedom, and report the confidence interval \(\hat\beta_1 \pm t_{n-2}\, SE(\hat\beta_1)\).

## 5. Confidence vs prediction intervals

At a new value \(x_0\):

- **Confidence interval for the mean** \(E[y \mid x_0]\): narrow, shrinks as \(n\) grows.
- **Prediction interval for a single new observation**: wide, because it also includes the scatter of individual points. It never shrinks below roughly \(\pm 2s\).

\[
\text{PI: } \hat y_0 \pm t_{n-2}\, s \sqrt{1 + \frac{1}{n} + \frac{(x_0 - \bar x)^2}{\sum (x_i - \bar x)^2}}
\]

Both widen as \(x_0\) moves away from \(\bar x\).

## 6. Outliers, leverage and extrapolation

- An **outlier** has an unusual \(y\) for its \(x\) (a large residual).
- A **high-leverage** point has an unusual \(x\). If it is also off the line, it can pull the whole fit (an **influential** point).
- **Extrapolation** beyond the range of \(x\) assumes the line continues, which the data cannot confirm.

## 7. Transformations

When the relationship curves or the spread grows with \(x\), a transformation often helps. For example, \(\log(y)\) turns multiplicative growth into a straight line, and the slope then reads as an approximate percentage change.

## 8. Notebook experiments

1. Fit a line by hand with the OLS formulas and check it against SciPy.
2. Interpret the slope, intercept and \(R^2\).
3. Residual plots: a good fit, a curved pattern and a funnel.
4. Inference on the slope and its confidence interval.
5. Confidence vs prediction bands.
6. One influential point changing the slope.
7. Extrapolation gone wrong, and a log transformation.

## 9. Common mistakes

- Reading the slope as causal when \(x\) was not randomised.
- Judging a model by \(R^2\) alone.
- Skipping residual plots.
- Using a confidence interval when a prediction interval is needed.
- Extrapolating far beyond the data.
- Deleting outliers just because they are inconvenient.

## 10. Interview questions

1. How does OLS choose the line?
2. Interpret a slope of 2.5 in a model of sales (lakhs) on ad spend (lakhs).
3. What does \(R^2\) measure, and what doesn't it tell you?
4. What are the assumptions of linear regression, and how do you check them?
5. What is the difference between a confidence interval and a prediction interval?
6. What is leverage? What is an influential point?
7. Why is extrapolation risky?

## Key takeaway

Simple linear regression fits the line that minimises squared errors, gives an interpretable slope and quantifies uncertainty. Always check the residuals, use prediction intervals for individual forecasts, watch for influential points, and stay inside the range of the data.

**Next:** Multiple Linear Regression.
