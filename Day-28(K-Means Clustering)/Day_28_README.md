# Day 28 — K-Means Clustering

## The central idea

K-Means is **unsupervised**: there are no labels. It splits the data into \(k\) groups so that each point is close to the centre (**centroid**) of its group. It alternates two steps until nothing changes: assign each point to its nearest centroid, then move each centroid to the mean of its points. It is fast and simple, but it assumes clusters are roughly round, similar in size and spread, and it needs you to choose \(k\).

## Learning objectives

- Implement Lloyd's algorithm and k-means++ initialisation from scratch and match scikit-learn.
- Understand the objective (inertia), local minima and why `n_init` matters.
- Choose \(k\) with the elbow method and the silhouette score, and know their limits.
- Know why scaling matters and where K-Means fails.
- Use K-Means in practice: colour quantisation and Mini-Batch K-Means for large data.

## 1. The objective

K-Means minimises the **inertia**, the within-cluster sum of squared distances:

\[
J = \sum_{i=1}^{n} \lVert x_i - \mu_{c(i)} \rVert^2
\]

where \(c(i)\) is the cluster of point \(i\) and \(\mu_c\) is the centroid of cluster \(c\).

## 2. Lloyd's algorithm

1. Choose \(k\) initial centroids.
2. **Assign:** give each point to its nearest centroid.
3. **Update:** move each centroid to the mean of its assigned points.
4. Repeat steps 2–3 until the assignments stop changing.

Each step can only lower \(J\), so the algorithm always converges, but only to a **local** minimum. **k-means++** spreads the initial centroids out (each new one is chosen with probability proportional to its squared distance from the nearest existing centroid), and `n_init` reruns the algorithm and keeps the best result.

## 3. Choosing k

| Method | Idea | Limitation |
|---|---|---|
| Elbow | Plot inertia against \(k\) and look for the bend | Inertia always falls as \(k\) grows; the bend is often unclear |
| Silhouette | For each point, \((b - a)/\max(a, b)\), where \(a\) is the mean distance to its own cluster and \(b\) to the nearest other cluster | Favours round, well-separated clusters |
| Domain need | The number of segments the business can act on | Not a statistical answer, but often the right one |

## 4. Assumptions and failure modes

| K-Means assumes | Fails on | Alternative |
|---|---|---|
| Round (spherical) clusters | Elongated or curved shapes | Gaussian mixtures, DBSCAN, spectral clustering |
| Similar spread | One tight and one wide cluster | Gaussian mixtures (DBSCAN also struggles when densities differ) |
| Scaled features | Features on different units | Standardise first |
| No outliers | A few extreme points drag centroids | K-Medoids, DBSCAN |

## 5. Evaluating clusters

- **Without labels:** inertia, silhouette score and, above all, whether the clusters are useful and stable.
- **With known labels** (for learning only): the **Adjusted Rand Index (ARI)**, which is 1 for a perfect match and about 0 for random assignments, whatever the cluster numbering.

## 6. Notebook experiments

1. K-Means from scratch (Lloyd's algorithm with k-means++), matched against scikit-learn.
2. Watching the algorithm converge.
3. Local minima: random vs k-means++ initialisation.
4. Choosing k with the elbow and silhouette methods.
5. Scaling on the Wine dataset.
6. Failure modes compared with Gaussian mixtures and DBSCAN.
7. Colour quantisation of a photo.
8. Mini-Batch K-Means on 1,000,000 points.

## 7. Common mistakes

- Forgetting to scale features.
- Trusting one run with random initialisation.
- Reading too much into an elbow plot.
- Treating clusters as real groups without checking they are stable and useful.
- Using K-Means on categorical data (use K-Modes, or encode thoughtfully).

## 8. Interview questions

1. What does K-Means minimise?
2. Why does K-Means converge, and why only to a local minimum?
3. What does k-means++ do?
4. How do you choose k?
5. What shapes of clusters does K-Means handle badly, and what would you use instead?
6. Why does scaling matter?
7. How would you cluster 100 million points?

## Key takeaway

K-Means finds \(k\) round groups by alternately assigning points and moving centroids. Scale features, use k-means++ with several restarts, treat the elbow and silhouette as guides rather than answers, and switch to Gaussian mixtures or DBSCAN when clusters are not round.

**Next:** Hierarchical Clustering and DBSCAN.
