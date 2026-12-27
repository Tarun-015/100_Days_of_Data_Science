# Day 20 — k-Nearest Neighbours

## The central idea

k-nearest neighbours (kNN) makes a prediction for a new point by looking at the **k most similar points** in the training data: a majority vote for classification, an average for regression. There is no training step. The model *is* the data, plus a definition of "similar".

It is simple, makes no assumptions about the shape of the decision boundary, and is a strong baseline. It also exposes two ideas that matter across machine learning: **feature scaling** and the **curse of dimensionality**.

## Learning objectives

- Implement kNN from scratch.
- Choose k using validation data and understand its bias–variance effect.
- Explain why features must be scaled.
- Compare distance metrics and distance weighting.
- Use kNN for regression.
- Explain the curse of dimensionality and kNN's computational cost.

## 1. The algorithm

To predict for a point \(x\):

1. Compute the distance from \(x\) to every training point.
2. Take the \(k\) closest.
3. **Classification:** majority vote (or class shares as probabilities). **Regression:** mean of their targets.

## 2. Distance metrics

| Metric | Formula | Notes |
|---|---|---|
| Euclidean | \(\sqrt{\sum (a_i - b_i)^2}\) | Default; sensitive to large differences |
| Manhattan | \(\sum |a_i - b_i|\) | More robust to single large differences |
| Cosine distance | \(1 - \frac{a\cdot b}{\|a\|\|b\|}\) | Compares direction, not size; common for text and embeddings |

## 3. Choosing k

| k | Behaviour |
|---|---|
| Small (k = 1) | Very flexible, jagged boundary, memorises noise: **low bias, high variance** |
| Large | Smooth boundary, ignores local structure: **high bias, low variance** |

Pick k with cross-validation. An odd k avoids ties in two-class problems. **Distance weighting** (closer neighbours count more) often helps.

## 4. Scaling is essential

Distances add up differences across features. A feature measured in rupees (range 0–1,00,000) will swamp one measured in years (0–40). **Standardise** features (fit the scaler on training data only) before using kNN.

## 5. The curse of dimensionality

In high dimensions, all points become roughly equally far apart, so "nearest" stops meaning "similar". Irrelevant features add noise to every distance. kNN works best with a modest number of informative, scaled features. Feature selection or dimensionality reduction (PCA) helps.

## 6. Cost

There is no training cost, but each prediction compares against every training point: \(O(n \cdot d)\). Tree structures (KD-tree, ball tree) speed this up in low dimensions; approximate nearest-neighbour indexes are used for large embedding databases.

## 7. Where kNN is used

- Baselines for classification and regression.
- Recommendation ("users similar to you").
- Missing-value imputation (KNNImputer).
- Search over embeddings (semantic search, retrieval-augmented generation).
- Anomaly detection (points far from their neighbours).

## 8. Notebook experiments

1. kNN from scratch, checked against scikit-learn.
2. Decision boundaries for k = 1, 15 and 150.
3. Choosing k with training vs cross-validation accuracy.
4. What happens without scaling.
5. Distance weighting and different metrics.
6. kNN regression.
7. The curse of dimensionality, measured.
8. Prediction time: brute force vs KD-tree.

## 9. Common mistakes

- Forgetting to scale features, or fitting the scaler on all data.
- Choosing k on the test set.
- Using kNN with many irrelevant features.
- Ignoring prediction cost on large datasets.
- Using even k for binary problems without a tie-breaking rule.

## 10. Interview questions

1. How does kNN make a prediction? Does it have a training phase?
2. What happens as k goes from 1 to n?
3. Why is feature scaling necessary for kNN?
4. What is the curse of dimensionality?
5. How would you speed up kNN on millions of points?
6. When would you use cosine distance instead of Euclidean?
7. How can kNN be used for missing-value imputation?

## Key takeaway

kNN predicts from the most similar training examples. Scale features, choose k by cross-validation, keep the feature set small and informative, and watch prediction cost. It is a strong, honest baseline and the idea behind modern embedding search.

**Next:** Decision Trees.
