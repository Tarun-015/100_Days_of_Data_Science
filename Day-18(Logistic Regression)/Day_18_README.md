# Day 18 — Logistic Regression

## The central idea

Many questions have a yes/no answer: will this customer churn, is this transaction fraud, will this user click? Linear regression is a poor fit, because it predicts values outside 0–1 and assumes a constant effect. **Logistic regression** models the **probability** of the positive class by passing a linear score through the sigmoid function:

\[
P(y = 1 \mid x) = \sigma(\beta_0 + \beta^\top x) = \frac{1}{1 + e^{-(\beta_0 + \beta^\top x)}}
\]

It is the standard baseline for classification: fast, interpretable and well calibrated when its assumptions hold.

## Learning objectives

- Explain the sigmoid, odds and log-odds.
- Fit logistic regression from scratch by minimising log loss with gradient descent.
- Interpret coefficients as odds ratios, with standard errors.
- Draw the decision boundary and understand the role of the threshold.
- Check whether predicted probabilities are calibrated.
- Handle class imbalance and regularisation.

## 1. From probability to log-odds

| Quantity | Formula | Range |
|---|---|---|
| Probability | \(p\) | 0 to 1 |
| Odds | \(p / (1-p)\) | 0 to ∞ |
| Log-odds (logit) | \(\log \frac{p}{1-p} = \beta_0 + \beta^\top x\) | −∞ to ∞ |

The model is **linear in the log-odds**, not in the probability.

## 2. Fitting: maximum likelihood and log loss

The coefficients maximise the likelihood of the observed labels, which is the same as minimising **log loss** (binary cross-entropy):

\[
\mathcal{L}(\beta) = -\frac{1}{n}\sum \left[ y_i \log \hat p_i + (1-y_i)\log(1-\hat p_i) \right]
\]

There is no closed form, but the loss is convex, so gradient descent (or Newton's method) finds the global minimum. The gradient is simple:

\[
\nabla \mathcal{L} = \frac{1}{n} X^\top (\hat p - y)
\]

## 3. Interpreting coefficients

- \(\beta_j\) is the change in **log-odds** for a one-unit increase in \(x_j\), holding the others constant.
- \(e^{\beta_j}\) is the **odds ratio**: the factor by which the odds multiply. \(e^{0.4} = 1.49\) means 49% higher odds.
- The effect on **probability** is not constant: it is largest near \(p = 0.5\) and small near 0 or 1.
- Standard errors come from the inverse of the Hessian \(X^\top W X\), where \(W = \text{diag}(\hat p_i(1-\hat p_i))\).

## 4. Decision boundary and threshold

Predict class 1 when \(\hat p \ge t\). With \(t = 0.5\), the boundary is where \(\beta_0 + \beta^\top x = 0\): a straight line (hyperplane) in feature space. The threshold is a **business decision**: lower it to catch more positives at the cost of more false alarms. (Choosing and evaluating thresholds is Day 19.)

## 5. Calibration

A model is **calibrated** if, among cases where it predicts 30%, about 30% are positive. Logistic regression is usually well calibrated on data like its training data, which makes its probabilities directly usable for expected-value decisions. Check with a reliability (calibration) curve.

## 6. Practical issues

| Issue | What to do |
|---|---|
| Features on different scales | Standardise (needed for regularisation and faster convergence) |
| Many or correlated features | L2 (default in scikit-learn) or L1 regularisation; `C` = 1/λ |
| Class imbalance | Keep probabilities and move the threshold, or use `class_weight="balanced"` (which shifts probabilities) |
| Perfect separation | Coefficients diverge to infinity; regularisation fixes it |
| Non-linear effects | Add transformed features or interactions |

## 7. More than two classes

**Multinomial (softmax) regression** generalises the model to \(K\) classes: each class gets its own linear score and the softmax turns scores into probabilities that sum to 1.

## 8. Notebook experiments

1. Why linear regression fails for a 0/1 target.
2. Logistic regression from scratch with gradient descent, checked against scikit-learn.
3. Standard errors, p-values and odds ratios.
4. How the effect on probability depends on the starting point.
5. Decision boundary for two features.
6. Calibration curve.
7. Class imbalance: `class_weight` vs moving the threshold.
8. Perfect separation and regularisation.
9. Softmax for three classes.

## 9. Common mistakes

- Reading a coefficient as a change in probability.
- Treating 0.5 as the only threshold.
- Using `class_weight="balanced"` and then reading the output as true probabilities.
- Forgetting to standardise before regularising.
- Reporting accuracy on imbalanced data (Day 19).

## 10. Interview questions

1. Why not use linear regression for a binary target?
2. What does a logistic regression coefficient mean? What is an odds ratio?
3. What loss does logistic regression minimise, and why is it convex?
4. What is the decision boundary of logistic regression?
5. How would you handle a dataset with 2% positives?
6. What happens with perfectly separable data?
7. How do you check that predicted probabilities are reliable?

## Key takeaway

Logistic regression is a linear model for the log-odds. Fit it by minimising log loss, read coefficients as odds ratios, choose the threshold from the cost of errors, check calibration, and regularise when features are many, correlated or separate the classes perfectly.

**Next:** Classification Metrics.
