# Day 16 — Regression Metrics

## The central idea

A regression model is only as good as the way you measure it. Every metric answers a slightly different question: how far off are we on average, how bad are the worst misses, how much better are we than a naive guess, how wrong are we in percentage terms? Choosing the wrong metric can make a bad model look good, or optimise for an error the business does not care about.

## Learning objectives

- Compute MAE, MSE, RMSE, R², MAPE, WAPE, RMSLE and MedAE from scratch.
- Know what each metric rewards and penalises.
- Always compare against a baseline.
- Understand sensitivity to outliers, scale and near-zero targets.
- Evaluate on held-out data with cross-validation.
- Match the metric to the business cost of errors, including asymmetric costs.

## 1. The core metrics

With actual values \(y_i\), predictions \(\hat y_i\) and errors \(e_i = y_i - \hat y_i\):

| Metric | Formula | Units | Notes |
|---|---|---|---|
| **MAE** | \(\frac1n \sum |e_i|\) | Same as \(y\) | Average miss; robust to outliers |
| **MSE** | \(\frac1n \sum e_i^2\) | Squared units | Punishes large errors heavily |
| **RMSE** | \(\sqrt{\text{MSE}}\) | Same as \(y\) | Typical miss, weighted toward big errors |
| **MedAE** | median \(|e_i|\) | Same as \(y\) | Typical miss, ignores outliers |
| **R²** | \(1 - \frac{\sum e_i^2}{\sum (y_i - \bar y)^2}\) | None | Improvement over predicting the mean |

Always \(\text{MAE} \le \text{RMSE}\). A large gap between them means a few big errors dominate.

## 2. What each loss is minimised by

If you predict one constant for everyone:

- The constant that minimises **MSE** is the **mean**.
- The constant that minimises **MAE** is the **median**.

So a model trained on squared error aims at the conditional mean, and one trained on absolute error aims at the conditional median. With skewed targets (prices, revenue) they differ.

## 3. R², baselines and negative R²

R² compares the model with the simplest baseline, predicting \(\bar y\). On **test data**, R² can be **negative**: the model does worse than that baseline. Always report a baseline (mean, median, last value, or a simple rule) next to your model.

R² does **not** measure whether predictions are accurate enough for the task, and it depends on how spread out the test set is.

## 4. Percentage and relative metrics

| Metric | Formula | Watch out for |
|---|---|---|
| **MAPE** | \(\frac{100}{n} \sum \left|\frac{e_i}{y_i}\right|\) | Undefined at \(y = 0\); explodes for small \(y\); favours under-prediction |
| **sMAPE** | \(\frac{100}{n} \sum \frac{2|e_i|}{|y_i| + |\hat y_i|}\) | Bounded, but still odd near zero |
| **WAPE** | \(100 \cdot \frac{\sum |e_i|}{\sum |y_i|}\) | Stable; preferred for demand forecasting |
| **RMSLE** | \(\sqrt{\frac1n \sum (\log(1+\hat y_i) - \log(1+y_i))^2}\) | Measures relative error; good for skewed targets |

## 5. Scale dependence

MAE, RMSE and MSE depend on units: an RMSE of 6 lakhs equals 600,000 rupees. They cannot be compared across datasets with different scales. R², MAPE and WAPE are unit-free.

## 6. Evaluate honestly

- Compute metrics on data the model has **not** seen (test set or cross-validation).
- Report the spread across folds, not just a single number.
- Break the metric down by segment: a good overall RMSE can hide large errors for expensive houses or small stores.

## 7. Choosing a metric

| Situation | Good choice |
|---|---|
| Errors cost the same per unit, outliers are real noise | MAE |
| Large errors are disproportionately costly | RMSE |
| Stakeholders think in percentages, no zeros | MAPE or WAPE |
| Demand with zeros or intermittent sales | WAPE |
| Skewed target, relative error matters (prices, revenue) | RMSLE / error on log scale |
| Under- and over-prediction cost differently | Pinball (quantile) loss or a custom cost |

## 8. Notebook experiments

1. Every metric from scratch, checked against scikit-learn.
2. Mean and median baselines, and a model with negative test R².
3. A few outliers: how RMSE, MAE and MedAE react.
4. Grid search showing that MSE picks the mean and MAE picks the median.
5. MAPE breaking down with small actual values; WAPE and sMAPE instead.
6. Unit changes: what moves and what doesn't.
7. 5-fold cross-validated metrics with their spread.
8. Asymmetric costs with pinball loss.
9. Metrics by segment.

## 9. Common mistakes

- Reporting training metrics as model performance.
- Reporting R² without a baseline or the RMSE in real units.
- Using MAPE when actual values can be zero or very small.
- Comparing RMSE across datasets in different units.
- Picking the metric after looking at which one makes the model look best.
- Ignoring segment-level errors.

## 10. Interview questions

1. What is the difference between MAE and RMSE? When would you prefer each?
2. Can R² be negative? What does it mean?
3. Why is MAPE problematic? What would you use instead?
4. Your model's RMSE is 50,000. Is that good?
5. Which constant prediction minimises MSE, and which minimises MAE?
6. Under-predicting demand costs 3× more than over-predicting. How should you evaluate and train the model?
7. How do you know your test metric is reliable?

## Key takeaway

Pick the metric from the business cost of errors, compute it on held-out data, compare it with a baseline, report it in real units with its spread, and check it by segment. No single number tells the whole story; RMSE, MAE and a baseline together usually do.

**Next:** Regularisation: Ridge and Lasso.
