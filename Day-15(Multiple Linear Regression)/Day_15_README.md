# Day 15 — Multiple Linear Regression

## The central idea

Real outcomes depend on many things at once. **Multiple linear regression** models \(y\) with several predictors:

\[
y = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \dots + \beta_p x_p + \varepsilon
\]

Each coefficient now means the expected change in \(y\) for a one-unit change in that predictor **with all other predictors held constant**. That "holding constant" is what lets regression separate overlapping effects, and also what makes it easy to misread.

## Learning objectives

- Fit multiple regression in matrix form and get standard errors for each coefficient.
- Interpret coefficients "holding other variables constant".
- See how omitting a variable biases the others.
- Encode categorical variables with dummy variables.
- Add and interpret interaction terms.
- Detect multicollinearity with the variance inflation factor (VIF).
- Use adjusted \(R^2\) and held-out data to avoid overfitting.

## 1. Matrix form

Stack the data into a design matrix \(X\) (a column of 1s for the intercept, then one column per predictor):

\[
\hat\beta = (X^\top X)^{-1} X^\top y,
\qquad
\widehat{\text{Var}}(\hat\beta) = s^2 (X^\top X)^{-1},
\qquad
s^2 = \frac{\sum e_i^2}{n - p - 1}
\]

The square roots of the diagonal of \(\widehat{\text{Var}}(\hat\beta)\) are the standard errors. Each coefficient gets a t-test on \(n - p - 1\) degrees of freedom. In practice, solve with `np.linalg.lstsq` rather than inverting \(X^\top X\), which is numerically safer.

## 2. Interpreting coefficients

In a model of house price on area and age, \(\hat\beta_{\text{area}} = 4.8\) means: among houses of the **same age**, each extra 100 sq ft is associated with 4.8 lakhs more. The simple-regression slope on area alone would answer a different question.

## 3. Omitted variable bias

If a variable that affects \(y\) and is correlated with \(x_1\) is left out, \(\hat\beta_1\) absorbs part of its effect:

\[
\text{bias in } \hat\beta_1 = \beta_2 \times \frac{\text{Cov}(x_1, x_2)}{\text{Var}(x_1)}
\]

This is confounding (Day 13) written as a regression formula.

## 4. Categorical predictors

Encode a category with \(k\) levels as \(k - 1\) **dummy variables** (0/1 columns). The left-out level is the **baseline**; each dummy coefficient is the difference from it. Including all \(k\) dummies plus an intercept makes \(X^\top X\) singular (the "dummy variable trap").

## 5. Interactions

An interaction term \(x_1 \times x_2\) lets the effect of \(x_1\) depend on \(x_2\). For example, the value of extra area may be higher in a city than in a town. With an interaction, the "main effect" of \(x_1\) is its effect when \(x_2 = 0\).

## 6. Multicollinearity

When predictors are highly correlated, the model cannot tell their effects apart. Coefficients become unstable and their standard errors blow up, even though predictions can still be fine.

\[
\text{VIF}_j = \frac{1}{1 - R_j^2}
\]

where \(R_j^2\) comes from regressing \(x_j\) on the other predictors. A VIF above about 5–10 signals a problem. Remedies: drop or combine predictors, collect more varied data, or use regularisation.

## 7. Model fit and overfitting

- \(R^2\) **never decreases** when you add a predictor, even pure noise.
- **Adjusted \(R^2\)** penalises extra predictors:
  \(\bar R^2 = 1 - (1 - R^2)\frac{n-1}{n-p-1}\)
- The honest check is performance on **held-out data** (a test set or cross-validation).

## 8. Notebook experiments

1. Fit a house-price model by hand and check it against `np.linalg.lstsq`, with standard errors and t-tests.
2. Compare simple and multiple regression slopes, and show omitted variable bias.
3. Add a categorical "location" variable with dummy encoding, and hit the dummy trap.
4. Fit an interaction between area and location.
5. Create multicollinearity and measure it with VIF.
6. Add noise predictors and compare \(R^2\), adjusted \(R^2\) and test error.

## 9. Common mistakes

- Interpreting a coefficient without the "holding others constant" qualifier.
- Comparing raw coefficients of variables measured in different units.
- Including every category as a dummy plus an intercept.
- Reading the main effect of a variable as its overall effect when an interaction is present.
- Dropping a significant-looking variable because its p-value changed after adding a correlated one.
- Judging a model by training \(R^2\).

## 10. Interview questions

1. How do you interpret a coefficient in multiple regression?
2. Why can a coefficient change sign when another variable is added?
3. What is omitted variable bias?
4. How do you include a categorical variable? What is the dummy variable trap?
5. What is an interaction term and when would you use one?
6. What is multicollinearity, how do you detect it, and does it hurt prediction?
7. Why use adjusted \(R^2\) or a test set instead of \(R^2\)?

## Key takeaway

Multiple regression separates the effects of several predictors by holding the others constant. Interpret each coefficient with that condition, encode categories with \(k - 1\) dummies, use interactions when effects depend on each other, check VIF for collinearity, and judge the model on data it has not seen.

**Next:** Regression Diagnostics and Regularisation (Ridge and Lasso).
