# Day 17 — Regularisation: Ridge and Lasso

## The central idea

Ordinary least squares picks the coefficients that fit the **training** data best. With many predictors, correlated predictors or little data, that best fit chases noise: coefficients become large and unstable, and test error rises (Day 15). **Regularisation** adds a penalty for large coefficients, trading a little bias for a large cut in variance.

\[
\text{Ridge: } \min_\beta \sum (y_i - x_i^\top\beta)^2 + \lambda \sum_j \beta_j^2
\qquad
\text{Lasso: } \min_\beta \sum (y_i - x_i^\top\beta)^2 + \lambda \sum_j |\beta_j|
\]

## Learning objectives

- Explain the bias–variance trade-off that regularisation exploits.
- Fit ridge regression from its closed-form solution.
- See why lasso sets coefficients exactly to zero and ridge does not.
- Read coefficient paths as \(\lambda\) changes.
- Choose \(\lambda\) by cross-validation.
- Know why features must be standardised first.
- Handle correlated features: ridge vs lasso vs elastic net.

## 1. Bias–variance trade-off

Expected test error = bias² + variance + irreducible noise. OLS is unbiased but can have huge variance. Shrinking coefficients toward zero adds some bias but can reduce variance much more, lowering total error.

## 2. Ridge (L2)

\[
\hat\beta_{\text{ridge}} = (X^\top X + \lambda I)^{-1} X^\top y
\]

- Shrinks all coefficients smoothly toward zero; none become exactly zero.
- Adding \(\lambda I\) makes \(X^\top X\) invertible even with collinear features or \(p > n\).
- Correlated features share the weight between them.

## 3. Lasso (L1)

- No closed form; solved by coordinate descent.
- The absolute-value penalty sets many coefficients **exactly to zero**, so lasso also performs **feature selection**.
- With highly correlated features, it tends to pick one somewhat arbitrarily, and the choice can change between samples.

## 4. Elastic net

Combines both penalties: \(\lambda[\alpha \sum |\beta_j| + (1-\alpha) \sum \beta_j^2 / 2]\). It keeps lasso's sparsity while sharing weight across correlated groups like ridge.

## 5. Practical rules

| Rule | Why |
|---|---|
| **Standardise features** before fitting | The penalty treats all coefficients equally, so a feature measured in rupees would be penalised differently from one in lakhs |
| **Do not penalise the intercept** | It just sets the average level |
| **Choose \(\lambda\) by cross-validation** | Too small: overfits; too large: underfits |
| **Fit the scaler inside each CV fold** | Otherwise information leaks from the validation fold |

## 6. Which to use

| Situation | Choice |
|---|---|
| Many small effects, correlated predictors, prediction is the goal | Ridge |
| You expect only a few predictors to matter, want a simpler model | Lasso |
| Correlated groups of predictors and you want sparsity | Elastic net |

## 7. Geometric intuition

Ridge constrains coefficients to a circle (sphere), lasso to a diamond. The best-fit contours usually touch the diamond at a corner, where some coefficients are exactly zero; a circle has no corners.

## 8. Notebook experiments

1. A setting where OLS overfits: 40 predictors, 8 that matter, 100 training rows.
2. Ridge from its closed form, checked against scikit-learn.
3. Coefficient paths for ridge and lasso.
4. Choosing \(\lambda\) with 5-fold cross-validation.
5. Test error of OLS, ridge, lasso and elastic net.
6. How well lasso recovers the 8 true predictors.
7. Correlated twin features: OLS vs ridge vs lasso.
8. Why standardisation matters.
9. Bias–variance in action: coefficient spread across repeated samples.

## 9. Common mistakes

- Regularising without standardising.
- Choosing \(\lambda\) on the test set.
- Reading lasso's selected features as "the causes" or as stable.
- Comparing coefficient sizes across models fitted on different scales.
- Penalising the intercept.

## 10. Interview questions

1. Why does regularisation reduce test error even though it increases training error?
2. What is the difference between L1 and L2 regularisation?
3. Why does lasso produce exact zeros?
4. Why must features be standardised before ridge or lasso?
5. How do you choose the regularisation strength?
6. Two features are almost identical. What do OLS, ridge and lasso do?
7. When would you use elastic net?

## Key takeaway

Regularisation deliberately accepts a little bias to cut variance. Standardise features, choose \(\lambda\) by cross-validation, use ridge when many correlated predictors each contribute, lasso when you want a sparse model, and elastic net when you want both.

**Next:** Logistic Regression.
