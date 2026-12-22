# Pathway plan: Foundations

- **Slug:** `foundations`
- **Goal:** Solve probability and statistics problems, explain and evaluate the main learning algorithms, and code common patterns against the clock.
- **Depth:** solid · **Level:** intermediate · **Time:** ~24 h
- **Audience:** a computer science graduate who has trained models before and wants to solve problems quickly and explain the reasoning.
- **Entry knowledge (`entry_assumes`):** `python-basics`, `calculus`, `matrix-algebra`, `ml-vocabulary`
- **Strands:** Probability & statistics, Machine learning, Code
- **Notation:** $\mathbb{E}$, $\operatorname{Var}$, $\operatorname{Cov}$; $\hat\theta$ for an estimate; $X$ is $n\times d$ with one row per example; $\ln$ is the natural log.
- **Approved:** delegated. The owner asked for a reasonable set of pathways without reviewing each plan.
- **Deviation from the guidelines:** courses are 5 to 7 hours and not 8 to 20, so that a pathway fits into a few weeks. Breadth inside a topic was cut before exercises and tests.

## Status

| Step | Course | Strand | Hours | Status | Shared with |
| --- | --- | --- | --- | --- | --- |
| 1 | `probability-problems` | maths | 7 | verified | — |
| 2 | `statistical-inference` | maths | 6 | verified | — |
| 3 | `machine-learning-foundations` | ml | 6 | verified | — |
| 4 | `coding-under-time-pressure` | code | 5 | verified | — |

## Courses

### 1. `probability-problems`: Probability for Problem Solving
- **Why here:** Everything later is a statement about random quantities, so start with the problems themselves.
- **Prerequisites:** none
- **Teaches:** `counting-methods`, `conditional-probability`, `bayes-rule`, `expectation`, `conditional-expectation`, `variance-covariance`, `first-step-analysis`, `random-walks`, `common-distributions`, `normal-and-clt`, `bivariate-normal`, `order-statistics`
- **Assumes:** `python-basics`, `calculus`
- **Modules:** Counting and conditioning; Expectation and random walks; Distributions you should know cold
- **Tests:** Check: counting and conditioning, Check: distributions, Check: expectation and random walks, Mock test: probability
- **Course plan:** `course-plans/courses/probability-problems.md`

### 2. `statistical-inference`: Statistical Inference and Regression
- **Why here:** Turns probability around: given data, what can you claim, and how sure are you?
- **Prerequisites:** `probability-problems`
- **Teaches:** `estimators`, `confidence-intervals`, `hypothesis-tests`, `multiple-testing`, `ols-regression`, `regression-diagnostics`, `regularised-regression`, `experiment-design`, `experiment-pitfalls`
- **Assumes:** `expectation`, `variance-covariance`, `normal-and-clt`, `conditional-probability`, `matrix-algebra`, `python-basics`
- **Modules:** Estimation and testing; Linear regression; Experiments
- **Tests:** Check: estimation and testing, Check: regression, Mock test: statistics and regression
- **Course plan:** `course-plans/courses/statistical-inference.md`

### 3. `machine-learning-foundations`: Machine Learning Foundations
- **Why here:** Regression extends to flexible models once you can measure their error honestly.
- **Prerequisites:** `statistical-inference`
- **Teaches:** `eigenvalues-svd`, `pca`, `gradient-descent`, `bias-variance`, `logistic-regression`, `trees-and-forests`, `gradient-boosting`, `validation-and-leakage`, `classification-metrics`
- **Assumes:** `estimators`, `ols-regression`, `regularised-regression`, `variance-covariance`, `conditional-probability`, `matrix-algebra`, `calculus`, `python-basics`, `ml-vocabulary`
- **Modules:** The maths underneath; Models worth knowing by heart; Evaluation that holds up
- **Tests:** Check: the maths underneath, Mock test: machine learning foundations, Check: models
- **Course plan:** `course-plans/courses/machine-learning-foundations.md`

### 4. `coding-under-time-pressure`: Coding Under Time Pressure
- **Why here:** Independent of the rest. Do one lesson between the others, not all at the end.
- **Prerequisites:** none
- **Teaches:** `complexity-and-hashing`, `windows-and-pointers`, `binary-search`, `heaps`, `graph-search`, `dynamic-programming`, `array-programming`
- **Assumes:** `python-basics`
- **Modules:** Sequences and lookups; Graphs, states and arrays
- **Tests:** Mock test: patterns, Check: sequences
- **Course plan:** `course-plans/courses/coding-under-time-pressure.md`

## Ledger check

| Step | Assumes / revisits | Satisfied by |
| --- | --- | --- |
| 1 | `python-basics` | entry |
| 1 | `calculus` | entry |
| 2 | `expectation` | step 1 |
| 2 | `variance-covariance` | step 1 |
| 2 | `normal-and-clt` | step 1 |
| 2 | `conditional-probability` | step 1 |
| 2 | `matrix-algebra` | entry |
| 2 | `python-basics` | entry |
| 2 | `bayes-rule` | step 1 |
| 3 | `estimators` | step 2 |
| 3 | `ols-regression` | step 2 |
| 3 | `regularised-regression` | step 2 |
| 3 | `variance-covariance` | step 1 |
| 3 | `conditional-probability` | step 1 |
| 3 | `matrix-algebra` | entry |
| 3 | `calculus` | entry |
| 3 | `python-basics` | entry |
| 3 | `ml-vocabulary` | entry |
| 3 | `confidence-intervals` | step 2 |
| 4 | `python-basics` | entry |

No concept is taught twice.

## Coverage

| Source | Used for | Left out |
| --- | --- | --- |
| Introduction to Probability | Scope of the probability material. | Measure theory is not covered; generating functions skipped |
| The Elements of Statistical Learning | Scope and order of the regression and learning material. | Splines, kernels, undirected graphs |

## Sources

- Charles M. Grinstead & J. Laurie Snell, *Introduction to Probability*: https://math.dartmouth.edu/~prob/prob/prob.pdf
- Trevor Hastie, Robert Tibshirani & Jerome Friedman, *The Elements of Statistical Learning*: https://hastie.su.domains/ElemStatLearn/
