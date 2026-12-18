# Day 11 — Multiple Testing and False Discovery Rate

## The central idea

One test at \(\alpha = 0.05\) has a 5% false-positive rate. Run 20 tests where nothing is going on and the chance of at least one "significant" result is about **64%**. Run 1,000 and you expect about 50 false discoveries.

Data science runs many tests all the time: many metrics in an A/B test, many user segments, many features, many genes or many model variants. **Multiple-testing corrections** keep the error rate under control when you do.

## Learning objectives

- Explain why the false-positive rate grows with the number of tests.
- Separate the family-wise error rate (FWER) from the false discovery rate (FDR).
- Apply Bonferroni, Holm and Benjamini–Hochberg corrections.
- Choose a correction based on the cost of false positives versus missed effects.
- Recognise hidden multiple testing: segments, metrics, peeking and forking paths.

## 1. Why errors pile up

With \(m\) independent tests where every null is true:

\[
P(\text{at least one false positive}) = 1 - (1-\alpha)^m
\]

| Tests \(m\) | P(at least one false positive) at \(\alpha = 0.05\) |
|---|---|
| 1 | 5% |
| 5 | 23% |
| 20 | 64% |
| 100 | 99.4% |

## 2. Two kinds of error rate

| Outcome | Null true | Null false |
|---|---|---|
| Declared significant | \(V\) false discoveries | \(S\) true discoveries |
| Not significant | \(U\) | \(T\) missed effects |

- **FWER** \(= P(V \ge 1)\): the probability of **any** false positive. Strict; for when one false claim is costly.
- **FDR** \(= E[V / R]\), where \(R = V + S\) is the number of discoveries: the expected **share** of discoveries that are false. Less strict; for screening many hypotheses.

## 3. Corrections

**Bonferroni (controls FWER):** reject when \(p_i \le \alpha / m\). Simple and valid under any dependence, but very conservative with many tests.

**Holm (controls FWER, always at least as powerful as Bonferroni):**

1. Sort the p-values \(p_{(1)} \le \dots \le p_{(m)}\).
2. Compare \(p_{(k)}\) with \(\alpha / (m - k + 1)\), starting from the smallest.
3. Stop at the first one that fails; reject all before it.

**Benjamini–Hochberg (controls FDR at level \(q\)):**

1. Sort the p-values.
2. Find the largest \(k\) with \(p_{(k)} \le \frac{k}{m} q\).
3. Reject the hypotheses with the \(k\) smallest p-values.

BH assumes independent or positively dependent tests. The Benjamini–Yekutieli variant works under any dependence but is more conservative.

**Adjusted p-values** let you report one number per test and compare it directly with \(\alpha\) or \(q\).

## 4. Which correction to use

| Situation | Suggested approach |
|---|---|
| A few pre-planned comparisons, a false claim is costly (a launch decision, a medical claim) | Holm |
| Many hypotheses, screening for follow-up (features, segments, genes) | Benjamini–Hochberg |
| One pre-registered primary metric, other metrics exploratory | No correction on the primary; label the rest as exploratory |

## 5. Hidden multiple testing

- **Many metrics:** testing 15 metrics and reporting whichever moved.
- **Segments:** "no overall effect, but it works for Android users in Tier-2 cities."
- **Peeking:** checking an A/B test every day and stopping when \(p < 0.05\). Each look is another test.
- **Forking paths:** trying different outlier rules, transformations or models until something is significant.

The fix is to decide the primary metric, the analysis and the stopping rule **before** looking at the data, and to correct for, or clearly label, everything else.

## 6. Notebook experiments

1. Simulate the chance of at least one false positive as the number of tests grows.
2. Implement Bonferroni, Holm and BH from scratch and check them against SciPy.
3. Compare discoveries, false discoveries and the false discovery proportion on 1,000 tests with 100 real effects.
4. Read a p-value histogram to estimate how many effects are real.
5. Show segment-mining producing a "significant" segment by chance.
6. Show how peeking inflates the false-positive rate of an A/B test.

## 7. Common mistakes

- Running many tests and reporting only the significant ones.
- Using Bonferroni for thousands of exploratory tests (almost nothing survives).
- Assuming FDR control means each individual discovery has a 5% chance of being false.
- Forgetting that peeking and segment-mining are multiple testing too.
- Correcting secondary metrics but presenting them as confirmed results.

## 8. Interview questions

1. Why does testing many metrics increase false positives?
2. What is the difference between FWER and FDR?
3. How does Holm improve on Bonferroni?
4. Walk through the Benjamini–Hochberg procedure.
5. An A/B test shows no overall effect but a significant effect in one of 12 segments. What do you conclude?
6. Why is peeking at an A/B test a problem? What can you do instead?
7. When would you choose FDR over FWER control?

## Key takeaway

Every extra test is another chance for a false positive. Control the FWER (Holm) when any false claim is costly, and the FDR (Benjamini–Hochberg) when screening many hypotheses. Above all, decide the primary metric, the analysis and the stopping rule before looking at the data.

**Next:** Bootstrap and Resampling Methods.
