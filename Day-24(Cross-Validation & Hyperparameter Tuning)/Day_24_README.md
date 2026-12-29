# Day 24 — Cross-Validation and Hyperparameter Tuning

## The central idea

Every model so far has had settings to choose: k in kNN, depth in trees, λ in ridge, the learning rate in boosting. Choosing them well, and then **honestly** estimating how the final model will perform, is where many real projects go wrong. Cross-validation gives a more reliable estimate than a single split, but only if the folds respect how the data was generated (groups, time) and **every** data-dependent step happens inside the folds.

## Learning objectives

- Explain why a single train/test split is noisy and how k-fold cross-validation helps.
- Choose the right splitter: stratified, grouped or time-based.
- Spot data leakage, especially preprocessing or feature selection done outside the folds.
- Tune hyperparameters with grid search, random search and successive halving.
- Understand why the best cross-validation score is optimistic, and fix it with nested CV.
- Follow a sound end-to-end workflow.

## 1. Train, validation and test

| Split | Used for |
|---|---|
| Training data | Fitting model parameters |
| Validation data (or CV folds) | Choosing hyperparameters and models |
| Test data | **One** final, honest estimate, touched once |

## 2. k-fold cross-validation

Split the training data into \(k\) folds (5 or 10 is common). Train on \(k-1\) folds, score on the remaining one, rotate, and average. Every row is used for validation exactly once. Report the mean **and** the spread.

## 3. Choosing the splitter

| Data | Splitter | Why |
|---|---|---|
| Independent rows, balanced classes | `KFold(shuffle=True)` | Default |
| Imbalanced classes | `StratifiedKFold` | Keeps the class ratio in every fold |
| Several rows per user, patient, store... | `GroupKFold` | The same group must not appear in both train and validation |
| Time-ordered data | `TimeSeriesSplit` | Always train on the past, validate on the future |

Using the wrong splitter usually gives an estimate that is **too optimistic**, sometimes wildly so.

## 4. Data leakage

Leakage happens when information from the validation data reaches the training step. Common causes:

- Scaling, imputing, encoding or **selecting features** on the full dataset before splitting.
- Duplicate or near-duplicate rows (or the same user) in both train and validation.
- Features that are only known after the outcome (for example "refund issued" when predicting churn).
- Random splits of time series.

The fix for preprocessing leaks is a scikit-learn `Pipeline`: every step is refitted inside each fold.

## 5. Searching hyperparameters

| Method | How | When |
|---|---|---|
| Grid search | Try every combination | Few parameters, few values |
| Random search | Sample combinations at random | Many parameters; usually finds good settings with far fewer fits |
| Successive halving | Start many candidates on little data, keep the best, give them more | Large search spaces, expensive models |
| Bayesian optimisation (e.g. Optuna) | Use past results to pick the next candidate | Expensive models, many parameters |

Sample learning rates and regularisation strengths on a **log scale**.

## 6. The best CV score is optimistic

If you try 100 configurations, the best one's CV score is partly luck. That score is a biased estimate of real performance. Report it from a separate test set, or use **nested cross-validation**: an inner CV picks the hyperparameters, an outer CV scores the whole tuning procedure.

## 7. A sound workflow

1. Split off a test set (by group or time if needed) and lock it away.
2. Build a `Pipeline` containing all preprocessing and the model.
3. Choose a splitter that matches the data, and a metric that matches the business goal.
4. Search hyperparameters with cross-validation on the training data.
5. Refit the best pipeline on all training data.
6. Score once on the test set; report the score with a confidence interval.

## 8. Notebook experiments

1. How much a single train/test split varies.
2. Stratified vs plain k-fold on imbalanced data.
3. GroupKFold: repeated customers leak through plain k-fold.
4. TimeSeriesSplit vs shuffled k-fold on trending data.
5. The classic leak: selecting features before cross-validation on pure noise.
6. Grid search vs random search vs successive halving.
7. The optimism of the best score, and nested cross-validation.

## 9. Common mistakes

- Scaling or selecting features before splitting.
- Shuffled k-fold on time series or grouped data.
- Tuning on the test set, or looking at it many times.
- Reporting the best CV score from a large search as the expected performance.
- Using accuracy for tuning on imbalanced data.
- Grid-searching a learning rate on a linear scale.

## 10. Interview questions

1. Why use k-fold cross-validation instead of a single split?
2. When would you use stratified, grouped or time-series splits?
3. Give three examples of data leakage.
4. Why is random search often better than grid search?
5. Why is the best cross-validation score optimistic? What is nested cross-validation?
6. How do you prevent preprocessing from leaking information?
7. Describe your full model selection workflow.

## Key takeaway

Cross-validation is only as honest as its folds. Match the splitter to the data (stratified, grouped, time-ordered), put every preprocessing step inside a pipeline, search hyperparameters with random search or successive halving, and keep one untouched test set (or nested CV) for the final estimate.

**Next:** Support Vector Machines.
