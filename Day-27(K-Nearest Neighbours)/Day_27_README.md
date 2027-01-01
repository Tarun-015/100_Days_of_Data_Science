# Day 27 — K-Nearest Neighbours

## The central idea

K-nearest neighbours (KNN) makes no model at all. To predict a new point, it finds the **k training points closest to it** and lets them vote (classification) or averages their values (regression). All the work happens at prediction time, so KNN is called a **lazy** or **instance-based** learner. Its behaviour depends entirely on what "close" means, which makes **feature scaling and the choice of distance** the most important decisions.

## Learning objectives

- Implement KNN classification and regression from scratch and match scikit-learn.
- Choose k using cross-validation and relate it to bias and variance.
- Explain why scaling matters and compare distance metrics and weighting.
- Understand the curse of dimensionality.
- Know KNN's cost at prediction time and when tree-based indexes help.

## 1. The algorithm

For a query point \(x\):

1. Compute the distance from \(x\) to every training point.
2. Take the \(k\) nearest.
3. **Classification:** majority vote (optionally weighted by \(1/\text{distance}\)). **Regression:** the mean (or weighted mean) of their targets.

| Distance | Formula | Notes |
|---|---|---|
| Euclidean (L2) | \(\sqrt{\sum_j (x_j - x'_j)^2}\) | Default; sensitive to large differences |
| Manhattan (L1) | \(\sum_j \lvert x_j - x'_j \rvert\) | Less affected by a single large difference |
| Minkowski | \((\sum_j \lvert x_j - x'_j \rvert^p)^{1/p}\) | p = 1 is Manhattan, p = 2 is Euclidean |
| Cosine | \(1 - \frac{x \cdot x'}{\lVert x \rVert \lVert x' \rVert}\) | Direction only; common for text and embeddings |

## 2. Choosing k

| k | Behaviour |
|---|---|
| 1 | Memorises the training set: 100% training accuracy, jagged boundary, high variance |
| Moderate | Smooths out noise |
| Very large | Drifts towards predicting the majority class everywhere: high bias |

Pick k with cross-validation. For two classes, an odd k avoids ties.

## 3. Scaling

A feature measured in thousands swamps one measured in fractions, because distance adds raw differences. **Always standardise (or otherwise scale) features before KNN**, inside a pipeline so the scaler is fitted on training folds only.

## 4. The curse of dimensionality

As the number of dimensions grows, the distances from a point to its nearest and farthest neighbours become almost equal, so "nearest" stops meaning much. Irrelevant features make this worse, because each adds noise to every distance. KNN needs few, relevant features, or a dimensionality-reduction step first.

## 5. Cost

| Step | Brute force | k-d tree / ball tree |
|---|---|---|
| Training | Just store the data | Build the index, about \(O(n \log n)\) |
| One prediction | \(O(n \cdot d)\) | Roughly \(O(\log n)\) in low dimensions; in high dimensions it can be far slower than brute force |
| Memory | The whole training set | The whole training set plus the index |

For large-scale similarity search (for example embeddings), approximate nearest-neighbour libraries such as FAISS or HNSW-based indexes are used instead.

## 6. Notebook experiments

1. KNN classification from scratch, matched against scikit-learn.
2. Choosing k: training vs cross-validated accuracy and decision boundaries.
3. Scaling on the Wine dataset.
4. Distance metrics and distance weighting.
5. The curse of dimensionality: distance concentration and irrelevant features.
6. KNN regression from scratch.
7. Prediction cost: brute force vs k-d tree.
8. KNN vs logistic regression and gradient boosting on the Breast Cancer dataset.

## 7. Common mistakes

- Forgetting to scale features.
- Fitting the scaler on all the data before cross-validation.
- Judging k by training accuracy, where k = 1 always looks perfect.
- Using KNN with many irrelevant or high-dimensional features.
- Deploying KNN where predictions must be fast over millions of stored rows.

## 8. Interview questions

1. Why is KNN called a lazy learner?
2. How does k affect bias and variance?
3. Why must features be scaled for KNN?
4. What is the curse of dimensionality and how does it affect KNN?
5. When would you use Manhattan or cosine distance instead of Euclidean?
6. How can KNN be made faster at prediction time?
7. How does KNN regression differ from KNN classification?

## Key takeaway

KNN predicts from the closest training examples. It works well with few, scaled, relevant features and enough data, but it is slow at prediction time and breaks down in high dimensions. Tune k with cross-validation and always scale inside a pipeline.

**Next:** K-Means Clustering.
