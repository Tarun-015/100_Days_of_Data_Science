# Day 21 — Decision Trees

## The central idea

A decision tree makes predictions by asking a sequence of yes/no questions about the features ("tenure < 12 months?", "support calls ≥ 3?"), following the answers down to a **leaf** that holds the prediction. It learns the questions by repeatedly choosing the split that makes the resulting groups as **pure** as possible.

Trees handle non-linear patterns and interactions automatically, need no feature scaling, and are easy to explain. On their own they overfit easily and are unstable, which is why they are usually combined into ensembles (random forests, gradient boosting).

## Learning objectives

- Compute Gini impurity, entropy and information gain by hand.
- Find the best split on a feature and check it against scikit-learn.
- See how depth controls overfitting.
- Read a fitted tree and its decision rules.
- Prune with cost-complexity pruning chosen by cross-validation.
- Build regression trees.
- Recognise trees' weaknesses: instability, axis-aligned boundaries and biased feature importances.

## 1. Measuring impurity

For a node with class proportions \(p_k\):

\[
\text{Gini} = 1 - \sum_k p_k^2,
\qquad
\text{Entropy} = -\sum_k p_k \log_2 p_k
\]

Both are 0 for a pure node and largest for an even mix. A split's quality is the drop in weighted impurity:

\[
\text{Gain} = I(\text{parent}) - \frac{n_L}{n} I(\text{left}) - \frac{n_R}{n} I(\text{right})
\]

For **regression trees**, impurity is the variance (MSE) in the node, and each leaf predicts the mean of its training targets.

## 2. Growing a tree

1. For every feature and every candidate threshold, compute the gain.
2. Split on the best one.
3. Repeat in each child until a stopping rule is met.

This is **greedy**: each split is the best one available at that moment, not necessarily the best tree overall.

## 3. Controlling complexity

| Parameter | Effect |
|---|---|
| `max_depth` | Limits the number of questions on any path |
| `min_samples_leaf` | Every leaf must contain at least this many training points |
| `min_samples_split` | A node needs this many points to be split |
| `ccp_alpha` | Cost-complexity pruning: removes branches whose gain is not worth their size |

A fully grown tree reaches near-100% training accuracy by memorising noise. Choose these settings by cross-validation.

## 4. Strengths

- Captures non-linear effects and interactions without feature engineering.
- No scaling needed; handles mixed feature types.
- Readable rules for small trees.
- Fast to predict.

## 5. Weaknesses

| Weakness | Why |
|---|---|
| Overfitting | Deep trees memorise the training data |
| Instability | A small change in the data can change the top split and the whole tree |
| Axis-aligned boundaries | Diagonal or curved boundaries need many small steps |
| Step-function predictions | Regression trees cannot extrapolate beyond the training range |
| Biased impurity-based importance | Features with many unique values (IDs, continuous noise) get inflated importance; use permutation importance instead |

Averaging many trees (Day 22) fixes most of these.

## 6. Notebook experiments

1. Gini, entropy and information gain by hand.
2. Best split found by brute force, checked against a scikit-learn stump.
3. Train and test accuracy as depth grows.
4. Plotting a depth-3 tree and printing its rules.
5. Cost-complexity pruning with cross-validation.
6. Regression trees as step functions, and no extrapolation.
7. Instability across bootstrap samples.
8. Impurity importance vs permutation importance with a fake ID column.
9. A diagonal boundary that trees approximate with staircases.

## 7. Common mistakes

- Using a fully grown tree.
- Trusting impurity-based feature importances for high-cardinality features.
- Treating the tree's structure as stable or causal.
- Using a regression tree to extrapolate.
- Tuning depth on the test set.

## 8. Interview questions

1. How does a decision tree choose a split?
2. What is the difference between Gini impurity and entropy?
3. Why do decision trees overfit, and how do you prevent it?
4. Do decision trees need feature scaling? Why or why not?
5. Why are decision trees unstable?
6. Why can impurity-based feature importance be misleading?
7. Can a regression tree predict values outside the training range?

## Key takeaway

Decision trees split the data into purer and purer groups with simple questions. They capture non-linearity and interactions for free, but a single tree overfits and is unstable. Limit its depth or prune it by cross-validation, use permutation importance, and remember that ensembles of trees usually work far better.

**Next:** Random Forests and Ensembles.
