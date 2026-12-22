# Pathway plan: Applied ML and computer vision

- **Slug:** `applied-ml-and-vision`
- **Goal:** Build and evaluate vision and ranking systems, find out why one fails after launch, and lead an open-ended ML design discussion.
- **Depth:** solid · **Level:** intermediate · **Time:** ~43 h
- **Audience:** a computer science graduate who has trained models before and wants to solve problems quickly and explain the reasoning.
- **Entry knowledge (`entry_assumes`):** `python-basics`, `calculus`, `matrix-algebra`, `ml-vocabulary`
- **Strands:** Statistics, Machine learning, Systems, Code
- **Notation:** $\mathbb{E}$, $\operatorname{Var}$, $\operatorname{Cov}$; $\hat\theta$ for an estimate; $X$ is $n\times d$ with one row per example; $\ln$ is the natural log.
- **Approved:** delegated. The owner asked for a reasonable set of pathways without reviewing each plan.
- **Deviation from the guidelines:** courses are 5 to 7 hours and not 8 to 20, so that a pathway fits into a few weeks. Breadth inside a topic was cut before exercises and tests.

## Status

| Step | Course | Strand | Hours | Status | Shared with |
| --- | --- | --- | --- | --- | --- |
| 1 | `probability-problems` | maths | 7 | verified | quantitative-research, machine-learning-research |
| 2 | `statistical-inference` | maths | 6 | verified | quantitative-research, machine-learning-research |
| 3 | `machine-learning-foundations` | ml | 6 | verified | quantitative-research, machine-learning-research |
| 4 | `deep-learning-in-depth` | ml | 7 | verified | machine-learning-research |
| 5 | `computer-vision-systems` | systems | 6 | verified | — |
| 6 | `ranking-and-production-ml` | systems | 6 | verified | — |
| 7 | `coding-under-time-pressure` | code | 5 | verified | quantitative-research, machine-learning-research |

## Courses

### 1. `probability-problems`: Probability for Problem Solving
- **Why here:** Skim it if the mock test goes well. Bayes, expectation and variance are used throughout.
- **Prerequisites:** none
- **Teaches:** `counting-methods`, `conditional-probability`, `bayes-rule`, `expectation`, `conditional-expectation`, `variance-covariance`, `first-step-analysis`, `random-walks`, `common-distributions`, `normal-and-clt`, `bivariate-normal`, `order-statistics`
- **Assumes:** `python-basics`, `calculus`
- **Modules:** Counting and conditioning; Expectation and random walks; Distributions you should know cold
- **Tests:** Check: counting and conditioning, Check: distributions, Check: expectation and random walks, Mock test: probability
- **Course plan:** `course-plans/courses/probability-problems.md`

### 2. `statistical-inference`: Statistical Inference and Regression
- **Why here:** Controlled experiments decide which model ships.
- **Prerequisites:** `probability-problems`
- **Teaches:** `estimators`, `confidence-intervals`, `hypothesis-tests`, `multiple-testing`, `ols-regression`, `regression-diagnostics`, `regularised-regression`, `experiment-design`, `experiment-pitfalls`
- **Assumes:** `expectation`, `variance-covariance`, `normal-and-clt`, `conditional-probability`, `matrix-algebra`, `python-basics`
- **Modules:** Estimation and testing; Linear regression; Experiments
- **Tests:** Check: estimation and testing, Check: regression, Mock test: statistics and regression
- **Course plan:** `course-plans/courses/statistical-inference.md`

### 3. `machine-learning-foundations`: Machine Learning Foundations
- **Why here:** Metrics, leakage and boosted trees come up in every applied system.
- **Prerequisites:** `statistical-inference`
- **Teaches:** `eigenvalues-svd`, `pca`, `gradient-descent`, `bias-variance`, `logistic-regression`, `trees-and-forests`, `gradient-boosting`, `validation-and-leakage`, `classification-metrics`
- **Assumes:** `estimators`, `ols-regression`, `regularised-regression`, `variance-covariance`, `conditional-probability`, `matrix-algebra`, `calculus`, `python-basics`, `ml-vocabulary`
- **Modules:** The maths underneath; Models worth knowing by heart; Evaluation that holds up
- **Tests:** Check: the maths underneath, Mock test: machine learning foundations, Check: models
- **Course plan:** `course-plans/courses/machine-learning-foundations.md`

### 4. `deep-learning-in-depth`: Deep Learning in Depth
- **Why here:** Attention and embeddings are the parts that detectors and rankers are built from.
- **Prerequisites:** `machine-learning-foundations`
- **Teaches:** `backpropagation`, `optimisers`, `normalisation-residuals`, `attention`, `transformers`, `sequence-models`, `self-supervised-learning`, `diffusion-models`, `reinforcement-learning`
- **Assumes:** `gradient-descent`, `logistic-regression`, `bias-variance`, `eigenvalues-svd`, `expectation`, `variance-covariance`, `matrix-algebra`, `calculus`, `python-basics`, `ml-vocabulary`
- **Modules:** Why training works, or doesn't; Attention and sequence models; Learning without labels
- **Tests:** Check: attention and sequences, Mock test: deep learning, Check: training dynamics
- **Course plan:** `course-plans/courses/deep-learning-in-depth.md`

### 5. `computer-vision-systems`: Computer Vision Systems
- **Why here:** Pixels to decisions: detection, geometry, tracking and a latency budget.
- **Prerequisites:** `machine-learning-foundations`, `deep-learning-in-depth`
- **Teaches:** `box-overlap`, `detection-metrics`, `detector-design`, `vision-data`, `camera-models`, `homographies`, `state-estimation`, `multi-object-tracking`, `edge-deployment`
- **Assumes:** `classification-metrics`, `validation-and-leakage`, `logistic-regression`, `matrix-algebra`, `bivariate-normal`, `attention`, `python-basics`, `ml-vocabulary`
- **Modules:** Detection; From pixels to the world; Tracking and deployment
- **Tests:** Check: detection, Check: geometry and tracking, Mock test: computer vision systems
- **Course plan:** `course-plans/courses/computer-vision-systems.md`

### 6. `ranking-and-production-ml`: Ranking and Production ML
- **Why here:** A second family of systems, plus the pipelines and monitoring that every one needs.
- **Prerequisites:** `statistical-inference`, `machine-learning-foundations`, `deep-learning-in-depth`
- **Teaches:** `embedding-retrieval`, `ranking-metrics`, `learning-to-rank`, `feedback-bias`, `ml-pipelines`, `drift-monitoring`, `safe-rollout`, `ml-system-design`
- **Assumes:** `logistic-regression`, `gradient-boosting`, `classification-metrics`, `validation-and-leakage`, `eigenvalues-svd`, `experiment-design`, `experiment-pitfalls`, `self-supervised-learning`, `python-basics`, `ml-vocabulary`
- **Modules:** Recommendation and ranking; Keep it working; System design
- **Tests:** Check: production, Mock test: ranking and production ML, Check: ranking
- **Course plan:** `course-plans/courses/ranking-and-production-ml.md`

### 7. `coding-under-time-pressure`: Coding Under Time Pressure
- **Why here:** Independent of the rest. Do one lesson between other courses, not all at the end.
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
| 4 | `gradient-descent` | step 3 |
| 4 | `logistic-regression` | step 3 |
| 4 | `bias-variance` | step 3 |
| 4 | `eigenvalues-svd` | step 3 |
| 4 | `expectation` | step 1 |
| 4 | `variance-covariance` | step 1 |
| 4 | `matrix-algebra` | entry |
| 4 | `calculus` | entry |
| 4 | `python-basics` | entry |
| 4 | `ml-vocabulary` | entry |
| 4 | `validation-and-leakage` | step 3 |
| 5 | `classification-metrics` | step 3 |
| 5 | `validation-and-leakage` | step 3 |
| 5 | `logistic-regression` | step 3 |
| 5 | `matrix-algebra` | entry |
| 5 | `bivariate-normal` | step 1 |
| 5 | `attention` | step 4 |
| 5 | `python-basics` | entry |
| 5 | `ml-vocabulary` | entry |
| 5 | `bias-variance` | step 3 |
| 6 | `logistic-regression` | step 3 |
| 6 | `gradient-boosting` | step 3 |
| 6 | `classification-metrics` | step 3 |
| 6 | `validation-and-leakage` | step 3 |
| 6 | `eigenvalues-svd` | step 3 |
| 6 | `experiment-design` | step 2 |
| 6 | `experiment-pitfalls` | step 2 |
| 6 | `self-supervised-learning` | step 4 |
| 6 | `python-basics` | entry |
| 6 | `ml-vocabulary` | entry |
| 6 | `hypothesis-tests` | step 2 |
| 7 | `python-basics` | entry |

No concept is taught twice.

## Coverage

| Source | Used for | Left out |
| --- | --- | --- |
| The Elements of Statistical Learning | Scope and order of the regression and learning material. | Splines, kernels, undirected graphs |
| Understanding Deep Learning | Scope and order of the deep learning material. | GANs, normalising flows, graph networks |
| Computer Vision: Algorithms and Applications | Scope of the geometry material. | Stereo matching, structure from motion, rendering |
| Recommendation Systems | Scope of the ranking material. | Product-specific APIs |

## Sources

- Trevor Hastie, Robert Tibshirani & Jerome Friedman, *The Elements of Statistical Learning*: https://hastie.su.domains/ElemStatLearn/
- Simon J. D. Prince, *Understanding Deep Learning*: https://udlbook.github.io/udlbook/
- Richard Szeliski, *Computer Vision: Algorithms and Applications*: https://szeliski.org/Book/
- Google for Developers, *Recommendation Systems*: https://developers.google.com/machine-learning/recommendation
