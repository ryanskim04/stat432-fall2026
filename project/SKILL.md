---
name: skill
description: "Perform reusable PCA and K-means analysis for a large tabular dataset, with reproducible preprocessing, component and cluster selection, cluster validation, and evidence-based interpretation."
disable-model-invocation: true
---

# PCA and K-means analysis

Use this skill only when the user explicitly invokes it. The user must supply or identify the data and the available predictors. Do not assume a response variable, target definition, or results.

## Analysis

1. Briefly introduce the analysis question and explain the available observations, predictors, identifier fields, and any relevant domain context. Inspect sample size, predictor types, missingness, duplicates, constant columns, skew, and outliers. Disclose excluded variables and transformations.
2. Identify identifiers and target or outcome-like variables. Exclude identifiers from PCA unless explicitly requested. Exclude known targets and variables derived directly from them when the goal is unsupervised structure discovery. Do not silently include raw text, IDs, codes, or list-valued fields; give high-cardinality text data a separate, justified encoding or exclude it.
3. Prepare a numeric feature matrix. Convert suitable logical or categorical fields to numerical indicators only when their meaning is clear. Replace invalid values and source-specific sentinels with missing values, and use missingness indicators when the absence may be informative. Transform suitable skewed count variables, median-impute numeric missing values when appropriate, remove constant columns, and standardize predictors.
4. Fit PCA on the standardized feature matrix. State the observations and features entering PCA, missingness handling, transformations, removed columns, and standardization. Select a prespecified variance threshold, such as 80% or 90%, or a justified scree-based rule before comparing clusters. Report the component count and cumulative variance.
5. Inspect PCA loading tables or the strongest loadings for representative components. Explain that signs are arbitrary and interpret components by relative loading magnitude and domain meaning. Do not claim that components measure hidden constructs beyond the available evidence.
6. Choose a small, justified set of candidate cluster counts. State the range, such as `k = 2` through `8`, the seed, number of starts, maximum iterations, and any subsample used. Run K-means in the selected PCA score space, not on raw unstandardized variables.
7. For large datasets, evaluate candidates on a reproducible random sample if full pairwise silhouette calculation is impractical. State the sample size and explain that it is a computational aid, not a replacement for fitting the final model to the full dataset.
8. Compare candidate `k` values using average silhouette width as the primary metric and inertia or an elbow diagnostic as secondary evidence. Use a stated primary selection rule, such as the largest silhouette value, with a clear tie-breaking or complexity rule. Keep preprocessing and the PCA score space fixed across candidates.
9. Refit the selected model to the complete PCA-score dataset. Report the final `k`, seeds, starts, iteration limit, convergence status, cluster sizes, and failed or degenerate candidates. Avoid silently changing the selected model after viewing descriptive outcome validation.
10. Preferably repeat the fit under multiple seeds or repeated subsamples and compare assignment stability or silhouette variability. Check for empty, tiny, or highly unbalanced clusters and report instability rather than hiding it.
11. Interpret clusters descriptively using cluster sizes, PCA profiles, loadings, and feature summaries in original or transformed units. Name clusters only as hypotheses or concise descriptions. If outcome-like variables are available, use them only for post-analysis validation; do not include them in cluster construction or claim causality.
12. Report numerical validity and limitations, including source-range or sentinel handling, skew transformations, missing-data strategy, outlier retention, feature-selection sensitivity, and omitted high-cardinality text variables. Distinguish a cluster-separation result from predictive performance and from established real-world categories.
13. End with a plain-language conclusion that names the selected cluster count and explains why the PCA retention rule and measured separation support the description. State limitations and distinguish cluster-selection evidence from post-clustering outcome comparisons.

## Required report

Produce a readable report of **no more than one printed page at 11-point font**. Prioritize evidence needed to justify the final PCA and K-means description:

- A brief context statement and the descriptive analysis question.
- A concise preprocessing summary listing exclusions, transformations, missing-data handling, and standardization.
- A compact PCA variance or scree figure and a clear statement of the retained components.
- A compact table of candidate `k` values and silhouette scores, with the selected cluster count marked.
- Cluster sizes and concise key cluster summaries in original or transformed units.
- A plain-language conclusion, principal numerical results, and material limitations.

Keep figures and tables legible and consistent with the reported calculations; exclude nonessential output. Verify rendered pagination when possible, and disclose if it cannot be checked.

