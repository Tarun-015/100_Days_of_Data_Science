# Day 19 — Classification Metrics

## The central idea

A classifier produces scores or probabilities; a **threshold** turns them into decisions. Metrics answer different questions about that process: How often are decisions right? Of the cases we flag, how many are real? Of the real cases, how many do we catch? How well does the model **rank** cases, regardless of threshold? Are the **probabilities** themselves trustworthy? On imbalanced data, picking the wrong metric can make a useless model look excellent.

## Learning objectives

- Build a confusion matrix and derive accuracy, precision, recall, specificity and F1 from it.
- Explain why accuracy misleads on imbalanced data.
- Choose a threshold from the cost of errors, on validation data.
- Read ROC and precision–recall curves, and know when each is informative.
- Evaluate probabilities with log loss and the Brier score.
- Average metrics across classes (macro, micro, weighted).
- Put confidence intervals on metrics.

## 1. The confusion matrix

| | Predicted positive | Predicted negative |
|---|---|---|
| **Actually positive** | True positive (TP) | False negative (FN) |
| **Actually negative** | False positive (FP) | True negative (TN) |

| Metric | Formula | Question it answers |
|---|---|---|
| Accuracy | (TP + TN) / all | How often is the decision right? |
| Precision | TP / (TP + FP) | Of the cases we flagged, how many were real? |
| Recall (sensitivity, TPR) | TP / (TP + FN) | Of the real cases, how many did we catch? |
| Specificity (TNR) | TN / (TN + FP) | Of the negatives, how many did we correctly leave alone? |
| False positive rate | FP / (FP + TN) | 1 − specificity |
| F1 | 2PR / (P + R) | Harmonic mean of precision and recall |
| F-beta | \((1+\beta^2)PR / (\beta^2 P + R)\) | F1 weighted toward recall (\(\beta > 1\)) or precision (\(\beta < 1\)) |
| Balanced accuracy | (TPR + TNR) / 2 | Accuracy that is fair to both classes |
| MCC | \(\frac{TP\cdot TN - FP\cdot FN}{\sqrt{(TP+FP)(TP+FN)(TN+FP)(TN+FN)}}\) | Correlation between predictions and truth, from −1 to 1 |

## 2. The accuracy paradox

With 2% fraud, a model that says "never fraud" is 98% accurate and catches nothing. On imbalanced data, report precision, recall, F1, balanced accuracy, MCC or PR-AUC instead.

## 3. Thresholds are business decisions

Lowering the threshold raises recall and lowers precision. Choose it by:

- **Expected cost:** minimise \(c_{FN} \cdot FN + c_{FP} \cdot FP\). If the costs are known and probabilities are calibrated, the optimal threshold is \(c_{FP} / (c_{FP} + c_{FN})\).
- **Constraint:** for example, "recall at least 90%" or "at most 500 alerts a day".

Always pick the threshold on **validation** data, then report the test metrics once.

## 4. Ranking metrics: ROC-AUC and PR-AUC

- The **ROC curve** plots TPR against FPR across all thresholds. **ROC-AUC** is the probability that a random positive gets a higher score than a random negative. 0.5 = random, 1 = perfect.
- The **precision–recall curve** plots precision against recall. Its area (**average precision**) has a baseline equal to the positive rate, not 0.5.
- With rare positives, ROC-AUC can look excellent while precision is poor, because FPR stays tiny even with many false alarms. PR curves expose this.

Both are threshold-free and do not depend on calibration.

## 5. Probability metrics

| Metric | Formula | Notes |
|---|---|---|
| Log loss | \(-\frac1n \sum [y \log \hat p + (1-y)\log(1-\hat p)]\) | Punishes confident mistakes heavily |
| Brier score | \(\frac1n \sum (\hat p - y)^2\) | MSE of probabilities; easier to interpret |

Two models can have the **same ROC-AUC** (same ranking) but very different log loss if one's probabilities are miscalibrated.

## 6. More than two classes

| Average | How | Use when |
|---|---|---|
| Macro | Mean of per-class metrics | Every class matters equally |
| Weighted | Per-class metrics weighted by class size | You want a size-aware summary |
| Micro | Pool all TP/FP/FN first | Overall performance (equals accuracy for single-label problems) |

## 7. Uncertainty

With few positives, metrics like precision and F1 are noisy. Bootstrap the test set (Day 12) to put a confidence interval on them before claiming one model is better.

## 8. Notebook experiments

1. Confusion matrix and every metric from scratch, checked against scikit-learn.
2. The accuracy paradox with 2% positives.
3. Precision, recall and F1 as the threshold moves.
4. Picking a cost-optimal threshold on validation data.
5. ROC vs PR curves on imbalanced data, and AUC as a ranking probability.
6. Same ranking, different calibration: AUC vs log loss vs Brier score.
7. Macro, micro and weighted averages for three classes.
8. Bootstrap confidence intervals for F1 and ROC-AUC.

## 9. Common mistakes

- Reporting accuracy on imbalanced data.
- Using a 0.5 threshold without thinking about costs.
- Tuning the threshold on the test set.
- Reporting ROC-AUC alone when positives are rare.
- Comparing models on F1 without confidence intervals when positives are few.
- Using a metric that the business does not care about.

## 10. Interview questions

1. What are precision and recall? Give a case where each matters more.
2. Why is accuracy misleading for fraud detection?
3. What does a ROC-AUC of 0.85 mean?
4. When would you prefer a precision–recall curve to a ROC curve?
5. How would you choose a classification threshold?
6. What is the difference between macro and micro F1?
7. Two models have the same AUC but different log loss. What does that tell you?

## Key takeaway

Separate three questions: how well the model **ranks** (ROC-AUC, PR-AUC), how good its **probabilities** are (log loss, Brier), and how good its **decisions** are at a chosen threshold (precision, recall, F1, cost). Pick the threshold from the business cost on validation data, use PR curves when positives are rare, and attach confidence intervals.

**Next:** k-Nearest Neighbours.
