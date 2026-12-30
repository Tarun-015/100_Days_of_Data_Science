# Day 25 — Support Vector Machines

## The central idea

Many lines can separate two classes. A **support vector machine (SVM)** picks the one with the **widest margin**: the largest gap between the boundary and the closest points of each class. Only those closest points, the **support vectors**, define the boundary. With the **kernel trick**, the same idea draws curved boundaries by implicitly working in a higher-dimensional feature space.

## Learning objectives

- Explain the maximum-margin classifier and support vectors.
- Understand the soft margin and the role of `C`.
- Compare the hinge loss with logistic regression's log loss.
- Use kernels (linear, polynomial, RBF) and tune `C` and `gamma`.
- Know why scaling is required and how SVMs scale with data size.
- Use SVMs for regression (SVR).

## 1. The maximum-margin classifier

For a linear boundary \(w^\top x + b = 0\), the margin width is \(2 / \lVert w \rVert\). The **hard-margin** SVM finds the widest margin that classifies every training point correctly:

\[
\min_{w,b} \tfrac12 \lVert w \rVert^2 \quad \text{subject to} \quad y_i(w^\top x_i + b) \ge 1
\]

## 2. The soft margin and C

Real data overlaps, so the **soft-margin** SVM lets points sit inside the margin or on the wrong side, at a cost:

\[
\min_{w,b} \tfrac12 \lVert w \rVert^2 + C \sum_i \max\big(0,\ 1 - y_i(w^\top x_i + b)\big)
\]

| C | Behaviour |
|---|---|
| Small | Wide margin, many support vectors, tolerant of errors: more bias, less variance |
| Large | Narrow margin, tries to classify every training point: less bias, more variance |

The term \(\max(0, 1 - y f(x))\) is the **hinge loss**: zero for points safely on the correct side, growing linearly otherwise. Logistic regression's log loss is a smooth version that never quite reaches zero.

## 3. The kernel trick

A kernel \(K(x, x')\) measures similarity as if the data were mapped into a richer feature space, without building that space explicitly.

| Kernel | Formula | Use |
|---|---|---|
| Linear | \(x^\top x'\) | High-dimensional data such as text; fast |
| Polynomial | \((\gamma x^\top x' + r)^d\) | Interactions of a fixed degree |
| RBF (Gaussian) | \(\exp(-\gamma \lVert x - x' \rVert^2)\) | Flexible default for curved boundaries |

For the RBF kernel, **gamma** sets how far each training point's influence reaches: small gamma gives smooth boundaries, large gamma gives wiggly ones that can memorise noise. Tune `C` and `gamma` together, on a log scale, with cross-validation.

## 4. Practical notes

- **Scale features.** The RBF kernel and the margin both depend on distances.
- **Cost:** kernel SVMs need roughly \(O(n^2)\) to \(O(n^3)\) time, so they suit small and medium datasets (up to tens of thousands of rows). For large data use `LinearSVC`, `SGDClassifier`, or gradient boosting.
- **Probabilities:** SVMs output a decision score, not a probability. Wrap them in `CalibratedClassifierCV` (Platt scaling on held-out folds) for probabilities; the result can disagree with the SVM's own `predict` near the boundary. (`SVC(probability=True)` does the same internally but is deprecated from scikit-learn 1.9.)
- **Multiclass:** scikit-learn's `SVC` uses one-vs-one internally.
- **Regression (SVR):** fits a tube of width ε around the data; points inside the tube cost nothing.

## 5. SVM vs logistic regression

| | SVM | Logistic regression |
|---|---|---|
| Loss | Hinge | Log loss |
| Output | Decision score | Probability |
| Uses | Only support vectors define the boundary | Every point contributes |
| Non-linear | Kernels | Feature engineering |
| Large data | Slow with kernels | Fast |

## 6. Notebook experiments

1. A maximum-margin boundary, its support vectors and the margin width.
2. The effect of C on the margin and the number of support vectors.
3. Hinge loss vs log loss.
4. The kernel trick on concentric circles.
5. Tuning C and gamma with a cross-validation heat map.
6. Why scaling matters.
7. Scores vs probabilities.
8. Training time as data grows.
9. Support vector regression.
10. SVM vs logistic regression and gradient boosting on the churn data.

## 7. Common mistakes

- Forgetting to scale features.
- Tuning C and gamma on a linear grid, or one at a time.
- Using kernel SVMs on hundreds of thousands of rows.
- Treating `decision_function` values as probabilities.
- Expecting calibrated probabilities above 0.5 to always match the SVM's `predict`.

## 8. Interview questions

1. What is the margin, and why maximise it?
2. What are support vectors?
3. What does the C parameter control?
4. Explain the kernel trick.
5. What does gamma do in the RBF kernel?
6. When would you choose an SVM over logistic regression or gradient boosting?
7. Why are kernel SVMs slow on large datasets?

## Key takeaway

An SVM finds the widest-margin boundary, defined only by the support vectors. Scale the features, use the RBF kernel for curved boundaries, tune C and gamma together on a log grid, and switch to linear models or boosting when the data gets large.

**Next:** Naive Bayes.
