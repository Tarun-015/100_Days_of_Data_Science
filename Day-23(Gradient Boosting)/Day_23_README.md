# Day 23 — Gradient Boosting

## The central idea

A random forest builds many deep trees **independently** and averages them to cut variance (Day 22). **Gradient boosting** builds small trees **one after another**, each one trained to fix the errors the ensemble is still making. Every new tree takes a small step in the direction that most reduces the loss. Done carefully (small steps, shallow trees, early stopping), this is usually the most accurate approach for tabular data, and it is what XGBoost, LightGBM and CatBoost implement.

## Learning objectives

- Implement gradient boosting for regression from scratch.
- Explain the role of the learning rate, the number of trees and tree depth.
- See why boosting, unlike a random forest, can overfit as trees are added, and use early stopping.
- Compare boosting with random forests on the same data.
- Use histogram-based boosting, including its native handling of missing values.
- Know how XGBoost, LightGBM and CatBoost differ.

## 1. The algorithm (squared error)

1. Start with a constant prediction \(F_0(x) = \bar y\).
2. For \(m = 1, \dots, M\):
   - compute the residuals \(r_i = y_i - F_{m-1}(x_i)\) (the negative gradient of squared error),
   - fit a small tree \(h_m\) to the residuals,
   - update \(F_m(x) = F_{m-1}(x) + \eta \, h_m(x)\), where \(\eta\) is the **learning rate**.
3. Predict with \(F_M(x)\).

For other losses (log loss for classification, absolute error, quantile loss), the trees fit the **negative gradient** of that loss, hence "gradient" boosting.

## 2. Key hyperparameters

| Parameter | Effect | Typical range |
|---|---|---|
| `learning_rate` (η) | Size of each step. Smaller = needs more trees, usually generalises better | 0.01–0.1 |
| `n_estimators` / `max_iter` | Number of trees. Too many **can overfit** | Set high, then early-stop |
| `max_depth` / `max_leaf_nodes` | Complexity of each tree; depth controls which interactions can be learned | depth 1–6, or 15–63 leaves |
| `subsample` | Fraction of rows per tree (stochastic boosting); adds randomness, reduces variance | 0.5–1.0 |
| `min_samples_leaf` | Smoothness of each tree | 20+ for large data |
| L2 regularisation | Shrinks leaf values (XGBoost `lambda`, scikit-learn `l2_regularization`) | 0–10 |

The learning rate and the number of trees trade off: halving η roughly doubles the trees needed.

## 3. Boosting vs random forests

| | Random forest | Gradient boosting |
|---|---|---|
| Trees | Deep, independent | Shallow, sequential |
| Main effect | Reduces variance | Reduces bias |
| More trees | Never hurts | Can overfit; use early stopping |
| Tuning | Works well with defaults | Needs tuning, especially η and trees |
| Parallel training | Easy | Harder (trees depend on each other) |
| Typical accuracy on tabular data | Strong | Usually a little stronger |

## 4. Histogram-based boosting and the big libraries

Modern implementations bin each feature into at most 255 buckets, which makes split finding much faster on large data.

| Library | Notable features |
|---|---|
| scikit-learn `HistGradientBoosting*` | Built in, native missing-value and categorical support, early stopping |
| XGBoost | Regularised objective, very widely used, GPU support |
| LightGBM | Leaf-wise growth, very fast on large data |
| CatBoost | Strong handling of categorical features, ordered boosting to reduce leakage |

All of them follow the same core algorithm shown here.

## 5. Notebook experiments

1. Gradient boosting from scratch for regression, checked against scikit-learn.
2. Watching the ensemble improve stage by stage.
3. Learning rate vs number of trees.
4. Overfitting as trees are added, and early stopping.
5. Tree depth: why depth 1 cannot learn interactions.
6. Boosting vs random forest on the Day 22 churn data.
7. Stochastic boosting with `subsample`.
8. Missing values handled natively.
9. Partial dependence: what the model learned about each feature.

## 6. Common mistakes

- A high learning rate with many trees (fast overfitting).
- Fixing `n_estimators` without early stopping.
- Deep trees in boosting (that is a random forest's job).
- Tuning on the test set.
- Comparing an untuned boosting model with a random forest and concluding boosting is worse.
- Reading impurity-based feature importances as truth (use permutation importance or SHAP values).

## 7. Interview questions

1. How does gradient boosting differ from a random forest?
2. Why is it called *gradient* boosting?
3. What does the learning rate do, and how does it interact with the number of trees?
4. Can gradient boosting overfit as you add trees? How do you prevent it?
5. Why are boosting trees usually shallow?
6. What is stochastic gradient boosting?
7. How do XGBoost, LightGBM and CatBoost differ?

## Key takeaway

Gradient boosting adds small trees one at a time, each correcting the current errors. Use a small learning rate, shallow trees and early stopping on validation data. Tuned well, it is usually the strongest model for tabular data; tuned badly, it overfits.

**Next:** Cross-Validation and Hyperparameter Tuning.
