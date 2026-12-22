# Pathway plan: Applied ML and computer vision

- **Slug:** `applied-ml-and-vision`
- **Goal:** Build and evaluate vision and ranking systems, find out why one fails after launch, and lead an open-ended ML design discussion.
- **Depth:** solid · **Level:** intermediate · **Time:** ~19 h
- **Audience:** a computer science graduate who has trained models before and wants to solve problems quickly and explain the reasoning.
- **Entry knowledge (`entry_assumes`):** `python-basics`, `calculus`, `matrix-algebra`, `ml-vocabulary`
- **Builds on:** `foundations`
- **Strands:** Machine learning, Systems
- **Notation:** $\mathbb{E}$, $\operatorname{Var}$, $\operatorname{Cov}$; $\hat\theta$ for an estimate; $X$ is $n\times d$ with one row per example; $\ln$ is the natural log.
- **Approved:** delegated. The owner asked for a reasonable set of pathways without reviewing each plan.
- **Deviation from the guidelines:** courses are 5 to 7 hours and not 8 to 20, so that a pathway fits into a few weeks. Breadth inside a topic was cut before exercises and tests.

## Status

| Step | Course | Strand | Hours | Status | Shared with |
| --- | --- | --- | --- | --- | --- |
| 1 | `deep-learning-in-depth` | ml | 7 | verified | machine-learning-research |
| 2 | `computer-vision-systems` | systems | 6 | verified | — |
| 3 | `ranking-and-production-ml` | systems | 6 | verified | — |

## Courses

### 1. `deep-learning-in-depth`: Deep Learning in Depth
- **Why here:** Attention and embeddings are the parts that detectors and rankers are built from. Also in Machine learning research.
- **Prerequisites:** `machine-learning-foundations`
- **Teaches:** `backpropagation`, `optimisers`, `normalisation-residuals`, `attention`, `transformers`, `sequence-models`, `self-supervised-learning`, `diffusion-models`, `reinforcement-learning`
- **Assumes:** `gradient-descent`, `logistic-regression`, `bias-variance`, `eigenvalues-svd`, `expectation`, `variance-covariance`, `matrix-algebra`, `calculus`, `python-basics`, `ml-vocabulary`
- **Modules:** Why training works, or doesn't; Attention and sequence models; Learning without labels
- **Tests:** Check: attention and sequences, Mock test: deep learning, Check: training dynamics
- **Course plan:** `course-plans/courses/deep-learning-in-depth.md`

### 2. `computer-vision-systems`: Computer Vision Systems
- **Why here:** Pixels to decisions: detection, geometry, tracking and a latency budget.
- **Prerequisites:** `machine-learning-foundations`, `deep-learning-in-depth`
- **Teaches:** `box-overlap`, `detection-metrics`, `detector-design`, `vision-data`, `camera-models`, `homographies`, `state-estimation`, `multi-object-tracking`, `edge-deployment`
- **Assumes:** `classification-metrics`, `validation-and-leakage`, `logistic-regression`, `matrix-algebra`, `bivariate-normal`, `attention`, `python-basics`, `ml-vocabulary`
- **Modules:** Detection; From pixels to the world; Tracking and deployment
- **Tests:** Check: detection, Check: geometry and tracking, Mock test: computer vision systems
- **Course plan:** `course-plans/courses/computer-vision-systems.md`

### 3. `ranking-and-production-ml`: Ranking and Production ML
- **Why here:** A second family of systems, plus the pipelines and monitoring that every one needs.
- **Prerequisites:** `statistical-inference`, `machine-learning-foundations`, `deep-learning-in-depth`
- **Teaches:** `embedding-retrieval`, `ranking-metrics`, `learning-to-rank`, `feedback-bias`, `ml-pipelines`, `drift-monitoring`, `safe-rollout`, `ml-system-design`
- **Assumes:** `logistic-regression`, `gradient-boosting`, `classification-metrics`, `validation-and-leakage`, `eigenvalues-svd`, `experiment-design`, `experiment-pitfalls`, `self-supervised-learning`, `python-basics`, `ml-vocabulary`
- **Modules:** Recommendation and ranking; Keep it working; System design
- **Tests:** Check: production, Mock test: ranking and production ML, Check: ranking
- **Course plan:** `course-plans/courses/ranking-and-production-ml.md`

## Ledger check

| Step | Assumes / revisits | Satisfied by |
| --- | --- | --- |
| 1 | `gradient-descent` | `foundations` pathway |
| 1 | `logistic-regression` | `foundations` pathway |
| 1 | `bias-variance` | `foundations` pathway |
| 1 | `eigenvalues-svd` | `foundations` pathway |
| 1 | `expectation` | `foundations` pathway |
| 1 | `variance-covariance` | `foundations` pathway |
| 1 | `matrix-algebra` | entry |
| 1 | `calculus` | entry |
| 1 | `python-basics` | entry |
| 1 | `ml-vocabulary` | entry |
| 1 | `validation-and-leakage` | `foundations` pathway |
| 2 | `classification-metrics` | `foundations` pathway |
| 2 | `validation-and-leakage` | `foundations` pathway |
| 2 | `logistic-regression` | `foundations` pathway |
| 2 | `matrix-algebra` | entry |
| 2 | `bivariate-normal` | `foundations` pathway |
| 2 | `attention` | step 1 |
| 2 | `python-basics` | entry |
| 2 | `ml-vocabulary` | entry |
| 2 | `bias-variance` | `foundations` pathway |
| 3 | `logistic-regression` | `foundations` pathway |
| 3 | `gradient-boosting` | `foundations` pathway |
| 3 | `classification-metrics` | `foundations` pathway |
| 3 | `validation-and-leakage` | `foundations` pathway |
| 3 | `eigenvalues-svd` | `foundations` pathway |
| 3 | `experiment-design` | `foundations` pathway |
| 3 | `experiment-pitfalls` | `foundations` pathway |
| 3 | `self-supervised-learning` | step 1 |
| 3 | `python-basics` | entry |
| 3 | `ml-vocabulary` | entry |
| 3 | `hypothesis-tests` | `foundations` pathway |

No concept is taught twice.

## Coverage

| Source | Used for | Left out |
| --- | --- | --- |
| Understanding Deep Learning | Scope and order of the deep learning material. | GANs, normalising flows, graph networks |
| Computer Vision: Algorithms and Applications | Scope of the geometry material. | Stereo matching, structure from motion, rendering |
| Recommendation Systems | Scope of the ranking material. | Product-specific APIs |

## Sources

- Simon J. D. Prince, *Understanding Deep Learning*: https://udlbook.github.io/udlbook/
- Richard Szeliski, *Computer Vision: Algorithms and Applications*: https://szeliski.org/Book/
- Google for Developers, *Recommendation Systems*: https://developers.google.com/machine-learning/recommendation
