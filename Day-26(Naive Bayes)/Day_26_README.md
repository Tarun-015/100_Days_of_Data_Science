# Day 26 — Naive Bayes

## The central idea

Naive Bayes classifies with **Bayes' theorem**: it asks which class makes the observed features most likely, weighted by how common each class is. It makes one strong ("naive") assumption: **features are independent given the class**. The assumption is almost always false, yet the classifier is often accurate, very fast and hard to beat with small data or text.

## Learning objectives

- Apply Bayes' theorem to classification.
- Build Gaussian and multinomial Naive Bayes from scratch and match scikit-learn.
- Understand Laplace smoothing and the zero-frequency problem.
- Know why Naive Bayes ranks well but gives overconfident probabilities.
- Know when Naive Bayes beats logistic regression, and when it doesn't.

## 1. Bayes' theorem for classification

\[
P(y \mid x_1, \dots, x_d) = \frac{P(y)\,P(x_1, \dots, x_d \mid y)}{P(x_1, \dots, x_d)}
\]

With the naive independence assumption, the likelihood factorises:

\[
P(y \mid x) \propto P(y) \prod_{j=1}^{d} P(x_j \mid y)
\qquad\Rightarrow\qquad
\hat y = \arg\max_y \Big[\log P(y) + \sum_j \log P(x_j \mid y)\Big]
\]

Work in **log space**: multiplying hundreds of small probabilities underflows to zero.

## 2. The variants

| Variant | Feature type | \(P(x_j \mid y)\) | Typical use |
|---|---|---|---|
| Gaussian | Continuous | Normal with a per-class mean and variance | Sensor and numeric data |
| Multinomial | Counts | Word frequency per class | Text classification with word counts |
| Bernoulli | Binary | Present or absent | Short texts, binary features |
| Complement | Counts | Uses statistics of the other classes | Imbalanced text classes |

## 3. Laplace smoothing

If a word never appears in spam during training, \(P(\text{word} \mid \text{spam}) = 0\), and one such word makes the whole spam probability zero. Smoothing adds a pseudo-count \(\alpha\):

\[
P(w \mid y) = \frac{\text{count}(w, y) + \alpha}{\sum_{w'} \text{count}(w', y) + \alpha V}
\]

where \(V\) is the vocabulary size. \(\alpha = 1\) is Laplace smoothing; tune \(\alpha\) with cross-validation.

## 4. Strengths and weaknesses

| Strengths | Weaknesses |
|---|---|
| Trains in one pass over the data | Independence assumption is rarely true |
| Works with very little data | Probabilities are overconfident when features are correlated |
| Handles thousands of features (text) | Cannot learn feature interactions |
| Few hyperparameters | Usually less accurate than logistic regression when features are correlated |

**Ng and Jordan (2001)** showed that generative models such as Naive Bayes can approach their best error with fewer examples, while discriminative models such as logistic regression usually reach a lower error with more data. In practice this small-data advantage is not guaranteed: in the notebook, regularised logistic regression ties Naive Bayes when features really are independent, and wins at every training size once they are strongly correlated.

## 5. Notebook experiments

1. Bayes' theorem by hand: a spam filter from counts.
2. Gaussian Naive Bayes from scratch, matched against scikit-learn.
3. Multinomial Naive Bayes from scratch on a text corpus.
4. The zero-frequency problem and the effect of alpha.
5. The words that drive each class.
6. Correlated features: correct ranking, overconfident probabilities.
7. Learning curves: Naive Bayes vs logistic regression, with independent and with correlated features.
8. Training speed.

## 6. Common mistakes

- Multiplying probabilities instead of adding log probabilities.
- Forgetting smoothing, so unseen words zero out a class.
- Trusting `predict_proba` as calibrated probabilities.
- Feeding negative values or scaled features to `MultinomialNB`, which expects counts.
- Fitting the vectoriser on the whole dataset before splitting, which leaks the test vocabulary.

## 7. Interview questions

1. What does "naive" mean in Naive Bayes?
2. Why does Naive Bayes work well even when features are dependent?
3. What is Laplace smoothing and why is it needed?
4. Why compute in log space?
5. When would you choose Gaussian, multinomial or Bernoulli Naive Bayes?
6. Why are Naive Bayes probabilities poorly calibrated?
7. When does Naive Bayes beat logistic regression?

## Key takeaway

Naive Bayes is a fast, strong baseline, especially for text and small datasets. Use log probabilities and smoothing, trust its rankings more than its probabilities, and expect logistic regression to win when features are correlated or data is plentiful.

**Next:** K-Nearest Neighbours.
