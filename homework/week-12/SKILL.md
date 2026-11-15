---
name: unsupervised-learning
description: "Use for an explicitly invoked unsupervised clustering analysis: compare methods, select and interpret one final clustering, and prepare a concise report."
user-invocable: true
disable-model-invocation: true
---

# Unsupervised clustering analysis

Use only when explicitly invoked. The user supplies the data, observational unit, identifier, clustering variables, optional known labels, and requested report destination separately. Do not assume a dataset or variable names.

## Workflow

1. Validate row/column roles, numeric inputs, sample and feature counts, missing or non-finite values, constants, and duplicates. Exclude identifiers and known labels from every preprocessing, fitting, tuning, and selection step. State any exclusions or justified imputation.
2. Choose a defensible distance and preprocessing plan for the measurement scale. Center/scale features when appropriate; explain choices for already normalized or sparse data. Fit learned preprocessing on the clustering matrix only. For many features and few observations, consider unsupervised variance filtering and/or PCA; tune the retained features/components without labels. Dimension reduction is preprocessing/visualization, not a clustering algorithm.
3. Compare at least three distinct algorithms on the same observations and comparable preprocessing: K-means (multiple starts), agglomerative hierarchical clustering (e.g., Ward), and spectral clustering (state graph/affinity and tune a small, justified neighbor/scale range). Include cluster counts over a reasonable range (normally 2–6, bounded by sample size); record seeds and settings. Report failed or degenerate fits rather than hiding them.
4. Select using clustering evidence only. Compare mean silhouette (higher is better), at least one other internal criterion (e.g., Calinski–Harabasz higher or Davies–Bouldin lower), cluster-size balance, and stability under repeated starts or modest resampling (e.g., adjusted Rand index on shared observations). Prefer coherent, reproducible, nontrivial clusters over a tiny gain in one score; state the primary criterion, trade-offs, and tie-break rule. Do not use labels, label agreement, or downstream prediction to choose features, preprocessing, algorithm, settings, or cluster count.
5. Refit the chosen configuration on all observations. Present results for that method only: cluster sizes and a legible two-dimensional PCA scatterplot colored by its cluster assignment (show that the axes are a projection, and do not imply the fit used only two dimensions). Do not show a comparison plot or results/table of the unselected clusterings.
6. Only after selection, use any supplied known labels to interpret the chosen clusters (e.g., a compact cluster-by-label count or agreement statistic). Clearly identify this as post-hoc interpretation, not validation or proof of biological meaning. Discuss overlap, uncertain cases, small sample/high-dimensional limitations, preprocessing and tuning sensitivity, and lack of causal inference.

## Report constraint

Limit the generated analysis report to **one printed page total**, including all text, figures, and tables. Present clustering results from **only one selected method**. The other algorithms may be named briefly, with concise selection criteria and rationale, but must not have their clustering results presented. Prioritize a brief data/method statement, the selected method and settings, its compact figure and key group interpretation, and material limitations. Check printed pagination; keep any requested skill appendix after the report and outside its one-page limit.
