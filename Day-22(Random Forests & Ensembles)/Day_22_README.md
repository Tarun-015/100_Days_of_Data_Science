# Day 22 — Random Forests and Ensembles

## The central idea

A single decision tree is flexible but unstable: small changes in the data change its predictions (Day 21). An **ensemble** combines many models so that their individual errors partly cancel out. A **random forest** averages hundreds of deep trees, each trained on a bootstrap sample of the rows and choosing splits from a random subset of the features. The result keeps the tree's flexibility while cutting most of its variance.

## Learning objectives

- Explain why averaging reduces variance, and why the models must not be too correlated.
- Implement bagging from scratch.
- Explain how random feature subsets make random forests better than plain bagging.
- Use out-of-bag (OOB) error as a free validation estimate.
- Tune the main random forest hyperparameters.
- Interpret feature importance correctly.
- Combine different model types with voting.

## 1. Why averaging works

If \(B\) models each have variance \(\sigma^2\) and pairwise correlation \(\rho\), their average has variance

\[
\rho\,\sigma^2 + \frac{1-\rho}{B}\,\sigma^2
\]

Adding more models shrinks the second term towards zero, but the first term stays. **Lowering the correlation between models** is what really helps, and that is exactly what random forests do.

## 2. Bagging (bootstrap aggregating)

1. Draw \(B\) bootstrap samples of the training rows (Day 12).
2. Fit a deep tree on each.
3. Predict by majority vote (classification) or average (regression).

Each bootstrap sample leaves out about 37% of the rows. Those **out-of-bag** rows give a validation estimate without a separate hold-out set.

## 3. Random forests

Random forests add one more source of randomness: at each split, a tree may only choose from a random subset of `max_features` features (often \(\sqrt{p}\) for classification). Strong features can no longer dominate every tree, so the trees become less correlated and the average improves.

## 4. Key hyperparameters

| Parameter | Effect | Typical starting point |
|---|---|---|
| `n_estimators` | More trees: more stable, never overfits by itself, slower | 200–500 |
| `max_features` | Fewer: less correlated trees, more bias per tree | `"sqrt"` (classification), 1.0 or 1/3 (regression) |
| `max_depth` / `min_samples_leaf` | Limit each tree's complexity | Fully grown, or `min_samples_leaf` 1–5 |
| `max_samples` | Size of each bootstrap sample | All rows |
| `class_weight` | Handle imbalance | `None` or `"balanced"` |

## 5. Feature importance

- **Impurity-based** importance (`feature_importances_`) is fast but biased toward high-cardinality and continuous features, and is computed on training data.
- **Permutation importance** on held-out data measures how much the score drops when a feature is shuffled. Prefer it.
- Correlated features share importance, so one can look unimportant while the pair matters a lot.

## 6. Strengths and weaknesses

| Strengths | Weaknesses |
|---|---|
| Strong accuracy with little tuning | Less interpretable than one tree |
| Handles non-linearity and interactions | Cannot extrapolate (still trees) |
| Little overfitting as trees are added | Large models; slower predictions |
| OOB error for free | Probabilities can be poorly calibrated near 0 and 1 |
| No scaling needed | Usually beaten slightly by tuned gradient boosting |

## 7. Other ensembles

- **Extra trees:** also randomise the split thresholds; even less correlated, faster.
- **Voting:** combine different model types (logistic regression, kNN, trees) by majority vote or averaged probabilities.
- **Stacking:** train a second model on the predictions of the first ones.
- **Boosting** (next day): build trees sequentially, each fixing the previous ones' mistakes.

## 8. Notebook experiments

1. Averaging correlated estimates: checking the variance formula.
2. Bagging from scratch, checked against scikit-learn.
3. Single tree vs bagging vs random forest vs extra trees.
4. Test and OOB error as trees are added.
5. `max_features`: tree correlation vs accuracy.
6. OOB estimate vs cross-validation.
7. Feature importance with a fake ID column.
8. Prediction stability: one tree vs a forest.
9. A voting ensemble of different models.

## 9. Common mistakes

- Believing more trees will overfit (they don't; they just cost time).
- Trusting impurity-based importance for high-cardinality features.
- Reporting OOB accuracy and test accuracy as if they were different evidence of the same thing without understanding each.
- Using random forests for extrapolation, such as forecasting beyond the training range.
- Tuning `max_depth` heavily before trying `max_features` and `min_samples_leaf`.

## 10. Interview questions

1. Why does a random forest generalise better than a single decision tree?
2. What is the difference between bagging and a random forest?
3. What is out-of-bag error?
4. Can adding more trees cause overfitting?
5. What does `max_features` control, and why does it help?
6. How would you measure feature importance in a random forest?
7. Random forest vs gradient boosting: what is the main difference?

## Key takeaway

Random forests average many deep, decorrelated trees: bootstrap rows plus random feature subsets. They are a strong default for tabular data. Use OOB or cross-validation to tune `max_features` and `min_samples_leaf`, use permutation importance on held-out data, and remember they still cannot extrapolate.

**Next:** Gradient Boosting.
